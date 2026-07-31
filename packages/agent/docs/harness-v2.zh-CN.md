# 持久化 AgentHarness 设计

> **兼容策略。** 旧版 coding-agent v3 JSONL 会话必须能够打开，并恢复为空闲状态。这是唯一的向后兼容要求。`packages/agent/src/harness` 和 `packages/storage/sqlite-node` 中的其他格式与 API（及其对应测试）都允许破坏性变更。除此之外，我们不会编写迁移、模式版本管理或转换路径。

```mermaid
flowchart TD
    App[Application / UI] -->|prompt, steer, abort, config| Harness
    Harness -->|snapshots + events| App
    Harness -->|hooks + events| Ext[Extensions]
    Harness --> Lanes[Lanes: main, ...<br/>one operation each, parallel]
    Lanes --> Loop[Step primitives<br/>request / tools]
    Loop --> Provider[LLM provider]
    Loop --> Tools[Tools]
    Harness --> Session[Session<br/>tree · lanes · operation logs · global facts]
    Session --> Storage[(memory / JSONL / SQLite)]
    Harness -.->|telemetry| Obs[Observability]
```

Harness 针对一个会话执行运行。会话保存四类状态（第 2 节）。多个 lane 在同一个 Harness 中并行执行（第 3 节）。存储后端负责对会话进行编码（第三部分）。

# 第一部分——概念

## 1. 目标

- **持久运行。** 被接受的提示词是一项持久操作。进程崩溃后，新进程可以恢复会话，并从上一个安全边界继续运行。任何崩溃可能产生的状态都必须可以恢复。
- **Lane（执行通道）。** 一个会话可以承载一个或多个 lane。Lane 是会话树中一个具名位置。每个 lane 同时最多运行一个操作，多个 lane 之间可以并行。一次运行及其排队消息归属于接受它们的 lane。例如，一个 Slack 频道对应一个会话，每条线程对应一个 lane。交互式 Pi 只使用一个 lane，界面中不会暴露这个概念。扩展可以使用完整的 Harness API，包括 lane。例如，子智能体工具可以在父会话的第二个 lane 上运行。
- **不出现半成品结果。** 任何操作——运行、压缩或导航——若在中途崩溃，最终只会留下两种状态之一：操作尚未发生，或者恢复流程能够把它补完。外部永远观察不到介于两者之间的状态。
- **Harness API。** 事件用于观察执行，不能改变执行；钩子用于拦截执行，并能改变上下文、请求、工具和运行边界。扩展建立在事件和钩子之上。
- **可观测性。** 全部执行过程都可以插桩用于日志和链路追踪，一直深入到提供商请求与响应内部。该通道与钩子系统分离。
- **UI 模型。** 客户端先取得一份原子快照，再接收实时事件流。事件不重放；重新连接意味着获取一份新快照。
- **单写者。** 同一时刻只有一个 Harness 写入某个会话，由服务层保证。会话的所有 lane 都位于这个 Harness 中。恢复时若遇到单写者不可能产生的状态，则视为数据损坏。
- **加载 v3 会话。** 旧版 coding-agent v3 JSONL 文件可原样打开，并恢复为空闲状态。

## 非目标

- **不保证钩子副作用只执行一次。** 钩子交给 Harness 的状态在调用完成时即已持久化，例如排队消息和追加条目。钩子自行产生的副作用对 Harness 不可见，例如 HTTP 调用或文件写入。恢复时不会重跑被中断的处理器。需要崩溃安全外部副作用的钩子必须自行保证幂等，例如用操作 ID 作为键。
- **不恢复提供商流。** 部分流式内容绝不持久化。被中断的流式请求只会重试或放弃。延迟请求则不同，且属于设计范围：提供商立即返回句柄，稍后再给出结果（例如 Responses API 的 `background: true` 或批处理 API）。pi-ai 返回一条停止原因是 `deferred`、并携带句柄的助手消息；它像普通助手消息一样持久化。兑换句柄时再追加一条普通助手消息。恢复流程看到尚未兑换的句柄后会取回结果，而不是重新付费发起请求。
- **多个写者。** 两个进程同时写同一会话不在范围内。服务层会把某个会话的全部流量路由到持有其 Harness 的进程。Lane 可以覆盖看起来像多写者的工作负载：多个线程在共享历史之上并行运行。
- **复制。** 一个会话只存在于一个位置。无需协调地同步两个已经分叉的副本属于另一套设计，暂不处理；参见开放问题。

## 2. 会话是什么

会话是由以下四部分组成的持久状态：

1. **树**——对话。条目通过 `parentId` 连接，包括消息、模型/思考/工具启用状态变更、压缩摘要、分支摘要和自定义条目。树由全部 lane 共享，本身是被动数据，不归属于任何 lane。树只会增长，条目永远不会修改或删除。
2. **Lane**——工作发生的位置。Lane 是名称加叶节点，未来工作从该条目继续延伸。每个会话都有 `main` lane。应用可以按外部标识创建更多 lane，例如 Slack 线程 ID 或邮件线程 ID。
3. **Lane 操作日志**——已经发生以及必须发生的工作。每个 lane 都有一条扁平、按时间排列的记录序列，例如操作开始、任务尝试、工具开始、消息入队和操作结束。持久恢复依靠这些记录：进程崩溃后，新进程据此继续该 lane 的工作。正常执行期间不会读取它们。
4. **全局事实**——以最近一次写入为准的会话级值，例如会话名称和条目标签。它们不属于树。历史以只追加方式保留，读取方看到最新值。

四部分的全部写入共用一个单调递增序号。这个序号既给全局事实历史排序，也让 lane 的操作日志可以引用树中的位置。

```text
tree (shared, append-only)          lanes
a ── b ── c ── d                    main            → d   (op log: …)
      └── e ── f                    slack:171943…   → f   (op log: …)

global facts: name = "Refactor auth", label(b) = "checkpoint-1"
```

### 主动与被动

树和全局事实是被动的共享数据，任何组件都可以读取。

Lane 是主动的。它拥有自己的叶节点、操作日志（最多一个未结束操作）、队列和待处理写入。两个 lane 永远不会共享这些内容。Lane 的每个动作都会产生串接到自身叶节点的条目，或者写入自身操作日志的记录。

### 不变量

- 树中只有对话内容。Lane 状态、编排状态和指针都不进入树。
- 条目的父链永远不变。不同分支共享前缀，不复制条目。
- Lane 的叶节点只以两种方式移动：lane 追加条目时，叶节点变成该条目；lane 导航时，叶节点跳到已有条目。
- 操作日志记录永远不会影响树。删除全部操作日志后，对话仍然完整有效。
- 每个 lane 同时最多有一个未结束操作。同一 lane 出现两个未结束操作属于数据损坏。
- 条目共享，记录不共享。两个 lane 的路径可以包含同一条目；一条记录只属于一个 lane。

记录不作为树条目，是因为它们描述的是执行，而不是对话：绝不能进入模型上下文、转录、分支查询或分叉副本。同一 lane 中，记录顺序已经表达了其含义，再增加父链接没有价值。

## 3. Lane

Lane 是树中的一个具名位置，以及在该位置上串行执行的工作。最接近的现有概念，是在独立工作树中检出的 Git 分支：名称附着在某个位置，会随着新工作向前推进，也可以移动到任意条目而不重写历史，并且同一分支不会在两个工作树中重复检出。与 Git 直觉不同的一点是，导航可以把 lane 移到任意条目，而不只是向前移动。

每个会话都有 `main` lane。`main` 不能删除。应用可以用名称和锚点条目创建其他 lane。Lane 名称就是应用键，例如 Slack 线程 ID 或邮件线程 ID。UI 不需要抽象地列出 lane；平台自身的线程列表已经承担了这个角色。

Lane 拥有：

- **叶节点。** 新条目串接到这里，并推动它向前；导航会让它跳到其他位置。
- **操作日志。** 同时最多一个未结束操作。忙碌 lane 收到第二个操作时会拒绝；其他 lane 不受影响。
- **队列。** 引导消息、后续消息和下一次运行消息都以某个 lane 为目标。
- **配置视图。** 模型、思考级别和活动工具都由该 lane 叶节点之前路径中的条目决定。两个 lane 可以使用不同模型，互不知情。工具实现、资源和流选项是 Harness 全局的；只有工具启用状态按 lane 保存。

规则：

- 多个 lane 并行运行操作。Harness 仍然是单写者；不同 lane 的记录和条目会在共享序号中交错。
- 创建 lane 不复制任何内容。删除 lane 只删除名称、队列和操作日志，绝不删除条目。
- 两个 lane 指向同一叶节点时，会在各自下一次追加时分叉。树本身即可处理，不需要协调。
- 未完成操作的 lane 会独立于同级 lane 恢复为挂起状态。挂起原因可能是崩溃，也可能是提供商延迟请求（第 1 节）。

## 4. 工作如何执行

### 操作

操作是 lane 上持久工作的单位，共有三类：

- **运行**——从接受提示词开始，包含所有自动续接：工具调用、引导消息、后续消息和自动压缩。没有待处理内容时结束。
- **压缩**——用摘要条目替换较早上下文。
- **导航**——把 lane 的叶节点移到已有条目，可选生成分支摘要。

操作先被接受，再开始执行。接受本身是持久的：崩溃后，一个已接受操作要么由恢复流程完成，要么被显式关闭。每个操作最终只有一种结果：`completed`、`failed`、`aborted`（由 abort 停止）或 `declined`（钩子在产生任何效果前否决）。

### 运行、步骤与任务

一次运行由一系列步骤组成。一个步骤包括：一项任务产生一条助手消息，以及这条消息要求执行的完整工具批次。

任务是操作内部可重试的工作单位，例如产生助手消息、压缩摘要或分支摘要。一次任务可以发起零次、一次或多次提供商请求。失败的尝试会重试同一任务；尝试次数会持久化，进程重启后不会清零。延迟提供商请求会提前结束本次任务尝试：句柄随助手消息持久化，lane 进入挂起状态，之后兑换句柄时再追加真实结果（第 1 节）。

### 队列与延迟写入

运行中的 lane 可以通过两种机制接收输入，它们在中止时的行为不同：

- **队列**承载对话意图：`steer` 用于纠正当前工作，`followUp` 用于在模型原本将结束时继续工作，`nextRun` 为该 lane 的下一次运行提供初始消息。中止时，steer 和 follow-up 消息失效，载荷返回调用方；next-run 消息保留。
- **延迟写入**承载事实：步骤进行期间请求追加的条目和配置变更。中止后仍会保留，即使处于取消过程中也会应用。

两者都在被接受时持久化：接受调用会把完整载荷写入 lane 的操作日志，然后才完成。真正的树条目稍后才会写入，位置就是模型第一次看到该内容的位置。若进程死在接受与树写入之间，恢复流程会读取记录并完成追加。已经接受的输入绝不会丢失。

### 检查点

每个步骤之间，lane 会经过检查点：

1. 应用待处理的延迟写入。
2. 消费排队的引导消息。
3. 如果下一次请求放不进上下文，则执行压缩。

包含工具调用的步骤一定会强制进入下一步骤，让模型看到工具结果。只有工具续接和引导消息都处理完之后，才会消费后续消息。检查点发现没有任何待处理内容时，运行结束。

### 只在末尾追加的上下文

> 对同一 lane 的连续请求，提供商上下文只会从末尾增长。若在上一次请求末尾之前插入内容，提供商的 KV 缓存会从该位置起失效，并使 token 成本成倍增加。

因此，步骤中途的写入要推迟到检查点：在检查点应用时，它们只会追加到末尾。压缩是唯一有意为之的例外，它用一次完整缓存失效换取更小的上下文。

### Lane 生命周期

```mermaid
stateDiagram-v2
    [*] --> Idle: restored, no open operation
    [*] --> Suspended: restored, open operation
    Idle --> Running: operation accepted
    Running --> Idle: finished
    Running --> Cancelling: abort
    Cancelling --> Idle: reconciled
    Running --> Suspended: deferred handle persisted
    Suspended --> Running: resume continues the open operation
    Suspended --> Cancelling: abort
```

- 状态按 lane 维护。唯一例外是存储写入失败，它会使整个 Harness 进入故障状态。故障 Harness 会停止全部效果并拒绝所有调用；修复原因后重新打开，会按记录恢复每个 lane。
- **Suspended（挂起）**表示：操作尚未结束，但当前不执行任何工作。崩溃后恢复时会进入该状态，持久化延迟句柄时也会主动进入。`resume()` 继续操作；`abort()` 无需进一步执行即可关闭操作。
- **Abort（中止）**会持久记录取消，向运行中的副作用发信号，然后返回。对账在后台完成：未解决的工具调用获得合成结果，转录获得一条结束助手消息。

### 恢复执行

恢复执行会继续已有的未结束操作，绝不创建新操作。入口取决于日志停在哪里：重试未结束任务、兑换延迟句柄、对未完成工具批次进行对账，或从下一检查点继续。崩溃前已接受的排队消息和延迟写入仍处于待处理状态，并按正常规则应用。

# 第二部分——执行如何记录

第二部分与具体后端无关，定义 lane 要写哪些记录、何时写入，以及恢复流程如何读回。

## 5. 记录

### 持久规则

> 产生副作用之前：写一条意图记录，说明将要发生什么，以及会产生哪些 ID。副作用之后：使用完全相同的 ID，把结果追加为条目。

不要求多条记录原子写入，也无需如此。每条记录和每个条目都可以独立持久化。若崩溃发生在意图和结果之间，恢复流程会按意图类型决定补完、重试，还是写入合成结果后关闭。预分配 ID 对应的条目存在，当且仅当该意图已经完成。若相同的预分配 ID 已存在，但内容不同，则视为数据损坏。

### 预分配 ID

意图记录携带尚未存在的条目 ID：

```ts
/** An entry payload with its id pre-allocated. parentId, seq, and timestamp
    are assigned by storage when the entry is appended: it chains to the
    lane's then-current leaf. */
type ProvisionedEntry<T extends Entry = Entry> = Omit<T, "parentId" | "seq" | "timestamp">;
```

### 记录目录

每条记录都属于一个 lane 的操作日志。属于某个操作的记录携带 `runId`，即该操作 `operation_started` 记录的 ID。下一次运行队列的 `queue_enqueued` 是唯一不带 `runId` 的记录；它由该 lane 的下一次运行消费。

```ts
interface RecordBase {
  id: string;
  seq: number;            // shared sequence, section 2
  lane: string;
  timestamp: number;      // Unix ms
}

// Acceptance boundary of an operation. Everything decided before acceptance
// is persisted here. This record's own id IS the runId that all other
// records of the operation carry.
interface OperationStarted extends RecordBase {
  type: "operation_started";
  sourceLeafId: string | null;        // the lane's leaf at acceptance
  intent:
    | {
        kind: "run";
        /** Prompt plus before_run injections. Full payloads, provisioned ids. */
        initialMessages: ProvisionedEntry[];
        /** Present only when a hook overrode the system prompt; fixed for the
            whole run. Absent: the systemPrompt callback runs per request. */
        systemPromptOverride?: string;
        /** Opaque per-extension state, returned to before_resume. */
        resumeData?: Record<string, JsonValue>;
      }
    | {
        kind: "compaction";
        customInstructions?: string;
        resultEntryId: string;          // provisioned compaction entry
      }
    | {
        kind: "navigation";
        targetId: string;               // destination entry; null = root
        summarize: boolean;
        customInstructions?: string;
        label?: string;                 // global fact, written at completion
        summaryEntryId?: string;        // provisioned branch-summary entry
      };
}

// Written when abort() resolves. A request marker, not a terminal state:
// reconciliation follows, then operation_finished with outcome "aborted".
// Kills this operation's steer/follow-up queue items; next-run items survive.
interface AbortRequested extends RecordBase {
  type: "abort_requested";
  runId: string;
  reason: "user" | "shutdown";
}

// Closes the operation. failed = orderly durable failure (for example,
// retries exhausted). aborted = closed by abort. declined = vetoed by a
// hook before any effect.
interface OperationFinished extends RecordBase {
  type: "operation_finished";
  runId: string;
  outcome: "completed" | "aborted" | "failed" | "declined";
  error?: { code: string; message: string };
}

// Written before each attempt at a retryable task. Marks: we are about to
// do this, for the n-th time. Tasks are logged only because they are
// retryable: the durable count caps retries across restarts — a
// crash-restart loop cannot reset it. One record per attempt; one attempt
// may make zero or several provider requests (hook-supplied summaries make
// none, split-turn compaction makes two). Deferred results need no extra
// record: the handle lives in the persisted assistant entry (section 1).
interface TaskAttempt extends RecordBase {
  type: "task_attempt";
  runId: string;
  task: "step" | "compaction" | "branch_summary";
  attempt: number;                     // 1-based within this task
}
// The model of a resumed request is not read from records: the lane's
// effective model is derived from its path, and a deferred handle's model
// is in the persisted assistant entry.

// Written after before_tool and validation pass, before the tool executes.
// assistantEntryId + toolIndex is the durable invocation identity.
interface ToolStarted extends RecordBase {
  type: "tool_started";
  runId: string;
  assistantEntryId: string;
  toolIndex: number;
  toolCallId: string;
  toolName: string;
  effectiveArgs: Record<string, unknown>;   // after before_tool
  resultEntryId: string;                    // provisioned
  /** The tool's declared replay safety, snapshotted at execution time.
      Recovery re-executes an unfinished call only when this field AND the
      current tool declaration both say "safe"; otherwise it writes a
      synthetic "interrupted" result. */
  replay: "never" | "safe";
}

// Queue acceptance. The payload travels here; the entry appears at the
// consumption point.
interface QueueEnqueued extends RecordBase {
  type: "queue_enqueued";
  queue: "steer" | "followUp" | "nextRun";
  runId?: string;                      // absent for nextRun
  target: ProvisionedEntry;
}

// Deferred-write acceptance: an entry or configuration change requested
// while a step was in flight. Applied at the next checkpoint.
interface WriteDeferred extends RecordBase {
  type: "write_deferred";
  runId: string;
  target: ProvisionedEntry;
}
```

被阻止或无效的工具调用不会写入 `tool_started`。外部副作用尚未开始，因此无需意图记录：阻止决定会以 `isError: true` 的工具结果条目持久化，内容中包含阻止原因。若在该条目写入前崩溃，丢失的只是这次判断；恢复时，由于既没有 `tool_started` 也没有结果，会再次运行 `before_tool` 并重新判断。

### 有效性

出现以下任一情况时，恢复流程会把 lane 的日志判定为损坏：

- 同时存在多个未结束操作；
- 记录引用不存在的操作，或出现在该操作结束之后；
- 同一任务内的尝试编号不连续；
- 两条 `tool_started` 记录使用相同的调用标识；
- 已存在的预分配 ID 对应不同内容。

## 6. 各类动作写入什么

下面以存储层轨迹展示。所有轨迹只包含一个 lane。图例：

```text
E   entry appended to the tree (chained to the lane's leaf)
R   record appended to the lane's operation log
G   global fact written
H   hook (awaited; hooks are Part I concepts, their API is Part III)
X   crash site
```

### 一次包含工具调用的运行

```text
    prompt("fix the bug")
H   before_run                        may inject entries, override system prompt
R   operation_started                 kind run; initial messages with provisioned ids
E   user message                      the provisioned id from the intent
R   task_attempt                      task step, attempt 1
E   assistant message [tool call]
H   before_tool                       may change args or block
R   tool_started                      effective args, provisioned result id, replay
E   tool result                       the provisioned result id
R   task_attempt                      next step, attempt 1
E   assistant message "done"
H   before_run_end                    nothing pending, returns nothing
R   operation_finished                completed
```

任何两行之间发生崩溃都可以恢复。通用规则是：只有意图、没有结果条目时，恢复流程会补完、重试，或用合成结果关闭；不存在尚未消费意图、却凭空出现结果条目的情况。

### 重试

```text
R   task_attempt                      attempt 1
    request fails
R   task_attempt                      attempt 2 — durable count
E   assistant message
```

若在退避期间崩溃，恢复时会看到已使用两次尝试，`resume()` 从第 3 次开始。计数永远不会清零。尝试耗尽时，先追加包含错误的助手消息，再写入结果为 `failed` 的 `operation_finished`。

### 工具运行期间加入引导消息

```text
E   assistant message [tool call]
R   tool_started
    steer("focus on the tests")       caller resolves here
R   queue_enqueued                    steer, full payload, provisioned id
E   tool result
E   user message                      checkpoint consumes the queue item; provisioned id
R   task_attempt                      next request sees the steering message
```

在 `queue_enqueued` 前崩溃，表示 steer 从未发生，调用方 Promise 也没有完成。在其后崩溃，恢复流程会找到尚无对应条目的记录，并在检查点原本应该追加的位置完成写入。

### 步骤中途的延迟写入

```text
R   task_attempt                      request in flight, context ends at user message U
    session.appendMessage(M)          caller resolves here
R   write_deferred                    full payload, provisioned id
E   assistant message A               provider cached [.., U, A]
E   message M                         checkpoint applies the write; tail append
```

如果直接追加 M，序列会变成 `[.., U, M, A]`：虽然对提供商而言仍是有效序列，但会从 M 开始让 KV 缓存失效，而且转录会错误地表现为 A 已经看过 M。检查点同时避免了这两个问题（第 4 节“只在末尾追加的上下文”）。

### 工具运行期间中止

```text
E   assistant message [tool call]
R   tool_started
    abort()                           caller resolves here
R   abort_requested                   steer/follow-up queues die; payloads returned
E   tool result                       synthetic "interrupted", or real if it finished
E   assistant message                 closing message, stop reason aborted
R   operation_finished                aborted
```

在 `abort_requested` 后崩溃，恢复流程会完成同一套对账。待处理的延迟写入仍会应用；排队的 steer/follow-up 消息不会应用。

### 工具执行的崩溃位置

```text
E   assistant message, calls c1, c2
X1  before before_tool                nothing durable for c1
H   before_tool(c1)
X2  decision made, nothing written    same as X1
R   tool_started(c1)
X3  tool executing
H   after_tool(c1)
X4  hook interrupted                  same durable state as X3
E   tool result c1
X5  result durable                    c1 finished
```

| 崩溃位置 | 持久状态 | 恢复行为 |
|---|---|---|
| X1、X2 | 无记录、无结果 | 重新走完整正常路径；`before_tool` 会（再次）运行 |
| X3、X4 | 有 `tool_started`，无结果 | 只有记录和当前工具声明都为安全重放时，才用持久化参数重新执行，并在新结果上运行 `after_tool`；否则写入合成的“interrupted”结果，不运行钩子 |
| X5 | 结果条目存在 | 跳过 c1；c2 处于 X1 |

对账按来源顺序逐个处理一个批次中的调用。之后步骤正常结束。

### 检查点自动压缩

```text
E   tool result                       step ends
    checkpoint: next request would not fit
H   before_compaction                 may decline or supply the summary
R   task_attempt                      task compaction — skipped if hook supplied
E   compaction entry
R   task_attempt                      task step; run continues on compacted context
```

自动压缩不会写 `operation_started`，因为它属于当前运行。手动 `compact()` 是独立操作，轨迹为：`operation_started`（kind 为 compaction，带预分配结果 ID）→ 钩子 → 尝试 → 压缩条目 → `operation_finished`。

### 导航

```text
    navigateTree(target, { summarize: true, label: "before-refactor" })
R   operation_started                 kind navigation; target, provisioned summary id
H   before_navigation                 may decline or supply the summary
R   task_attempt                      task branch_summary — skipped if hook supplied
E   branch summary entry              chained to the target
G   label                             from the intent
R   operation_finished                completed; the lane's leaf moves here,
                                      atomically with this record
```

叶节点移动和 `operation_finished` 在一次原子写入中完成。若此前崩溃，lane 仍位于旧位置，恢复流程会完成导航；若此后崩溃，导航已经完成。不会出现移动一半的状态。

### 延迟提供商请求

```text
R   task_attempt                      stream options request deferred execution
E   assistant message                 stop reason deferred, carries the handle
    lane suspends; prompt() resolves with outcome "suspended"
    ... hours pass, maybe a different process ...
    resume()                          newest entry on the lane's path is a deferred
                                      assistant message with no successor
                                      → the attempt is outstanding, redeem it
    fetchDeferred(model, handle)      model and handle from that entry
E   assistant message                 the real result
    run continues normally
```

在存储中，挂起 lane 与崩溃 lane 无法区分：都有一个未结束操作，最新条目都是尚无后继的延迟助手消息。恢复时会把它列为挂起；`resume()` 负责兑换句柄。兑换本身是无副作用的读取，不写记录：结果仍在处理中时，lane 再次挂起（轮询频率由应用决定）；取回期间崩溃也不会留下待补偿的副作用。

若兑换返回终态错误——过期、未知或已消费——则原尝试失败。任务随后用新的 `task_attempt` 记录开始一次新尝试；持久上限约束的是任务尝试次数。与其他失败尝试一样，只有重试上限耗尽时才追加错误助手消息，再写入结果为 `failed` 的 `operation_finished`。

对挂起 lane 调用 `abort()` 时，会写 `abort_requested`，尽力取消提供商句柄，然后完成正常对账，并写入结果为 `aborted` 的 `operation_finished`。延迟消息仍保留在转录中。

延迟助手消息只携带句柄，不携带内容；投影到提供商上下文时不产生任何内容。

## 7. 恢复

### 还原

打开一个会话时，会分别还原每个 lane。还原只读取数据，绝不追加内容或启动副作用。

每个 lane 只回答一个问题：操作日志中是否存在没有匹配 `operation_finished` 的 `operation_started`？若没有，lane 为空闲，只剩待处理的 next-run 队列项。Next-run 消息可以随时入队，但只有运行类型的操作被接受时才会消费；压缩和导航不会消费它们。因此，待处理项就是该 lane 最近一次运行类型 `operation_started` 之后、且预分配条目尚不存在的 `queue_enqueued`；更早的记录不可能仍然待处理。若存在未结束操作，lane 会恢复为挂起，其状态只需两次有界读取即可归并：

1. **该 lane 自 `operation_started` 以来的记录。** 上一个操作结束之前的历史完全无关。
2. **该 lane 自己的条目。** 从叶节点沿父链回溯到操作锚点 `sourceLeafId`；这些正是该操作追加的条目。

两次读取都只受当前未结束操作大小限制，与会话总长度及其他 lane 的活动量无关。

### 归并结果

根据这两组读取，可以得到 lane 状态：

- **正在中止**——存在 `abort_requested`；
- **已使用尝试次数**——位于该 lane 最新自有条目之后的 `task_attempt` 记录；一个条目落盘就结束当前任务，之前的尝试都属于已完成工作；
- **工具批次**——最新一条带工具调用的助手条目，并逐项匹配 `tool_started` 记录和结果条目（第 6 节崩溃位置表）；
- **延迟句柄**——最新自有条目是没有后继的延迟助手消息；
- **待处理队列项**——预分配条目尚不存在的 `queue_enqueued`；
- **待处理写入**——预分配条目尚不存在的 `write_deferred`；
- **缺失初始消息**——运行意图中预分配 ID 尚无对应条目；
- **结构操作目标**——对压缩和导航而言，预分配结果条目是否存在。

实时执行也遵循相同规则：正常运行期间，Harness 在写入时同步更新内存状态；还原流程则从存储重新计算。状态不会与记录不一致，因为状态本身就由这些记录的归并结果定义。

### 恢复执行

`resume()` 从归并状态所指的位置继续未结束操作：

- 缺失初始消息 → 追加，即使正在中止也不能丢失已接受输入；
- 正在中止 → 对账：写入合成工具结果、结束助手消息和结果为 `aborted` 的 `operation_finished`；
- 未解决工具批次 → 逐个调用跳过、重放或合成（第 6 节）；
- 延迟句柄 → 兑换（第 6 节）；
- 未完成任务 → 若尚未达到上限则开始下一次尝试，否则令操作失败；
- 其他情况 → 从下一检查点继续，待处理写入和队列项在那里正常应用。

恢复追加与普通追加完全相同，只多一条规则：预分配 ID 已存在时跳过。恢复过程中再次崩溃，只会留下更少的待恢复工作；再次运行恢复流程总是安全的。恢复绝不会重复执行结果未知的副作用，也不会重跑被中断的钩子处理器（第 1 节）。

旧版 v3 会话没有记录，因此所有 lane 都会恢复为空闲；`main` 位于最后一个条目。

# 第三部分——API 与实现

## 8. 公开 API

### Lane 接口

`AgentLane` 是一个 lane 的操作接口。`AgentHarness` 为 `main` 实现这套接口，因此 `harness.prompt(...)` 就是 main lane 的 prompt。包括 getter 在内，每个方法都是异步的，即使进程内实现可以直接从内存回答；因为接口也必须能由远程代理实现，签名不能承诺只有本地实现才能保证的同步性。同步例外只有 `name` 和监听器注册（`hooks.on`、`events.on`）：服务器会通过自己的传输桥接事件，而不是桥接注册过程。

```ts
interface AgentLane {
  readonly name: string;                 // "main" on the harness itself
  getLeafId(): Promise<string | null>;

  // Operations. Never throw; every call resolves with a result (see below).
  // At most one operation per lane; other lanes are unaffected.
  prompt(text: string, images?: ImageContent[]): Promise<RunResult>;
  prompt(message: AgentMessage | AgentMessage[]): Promise<RunResult>;
  skill(name: string, additionalInstructions?: string): Promise<RunResult>;
  promptFromTemplate(name: string, args?: string[]): Promise<RunResult>;
  compact(options?: { customInstructions?: string }): Promise<CompactionResult>;
  navigateTree(targetId: string, options?: NavigateOptions): Promise<NavigationResult>;
  resume(): Promise<ResumeResult>;       // continue this lane's open operation
  abort(): Promise<AbortResult>;         // durable on resolve; reconciliation runs in background

  // Queues. Durable on resolve (queue_enqueued record). steer/followUp
  // require an active run; nextRun works anytime.
  steer(text: string, images?: ImageContent[]): Promise<QueueResult>;
  steer(message: AgentMessage): Promise<QueueResult>;
  followUp(text: string, images?: ImageContent[]): Promise<QueueResult>;
  followUp(message: AgentMessage): Promise<QueueResult>;
  nextRun(text: string, images?: ImageContent[]): Promise<QueueResult>;
  nextRun(message: AgentMessage): Promise<QueueResult>;

  waitForIdle(): Promise<void>;
  runWhenIdle(callback: () => void | Promise<void>): Promise<void>;   // runtime-only

  // Persisted configuration — entries on the path behind this lane's leaf,
  // resolved by point queries. Setters resolve on durable acceptance;
  // mid-step they become deferred writes on this lane.
  getModel(): Promise<Model>;                 setModel(model: Model): Promise<void>;
  getThinkingLevel(): Promise<ThinkingLevel>; setThinkingLevel(level: ThinkingLevel): Promise<void>;
  getActiveTools(): Promise<string[]>;        setActiveTools(names: string[]): Promise<void>;

  /** This lane's view of the tree: reads default to this lane's leaf,
      appends chain to it (deferred while this lane has a step in flight). */
  session: SessionTree;

  /** Scoped: this lane's transcript, state, queues, and events (section 9). */
  watch(): Promise<{ snapshot: LaneSnapshot; start: (listener) => void; unsubscribe: () => void }>;
}
```

### Harness

```ts
class AgentHarness implements AgentLane {
  /** Opens the session, restores every lane, starts no effects.
      One suspended entry per lane with an open operation. */
  static create(options: AgentHarnessOptions): Promise<{
    harness: AgentHarness;
    suspended: SuspendedOperation[];
  }>;

  // Lane management. Names are application keys ("slack:1719432.0021").
  // Handles are stateless facades bound to the name: any number may exist,
  // all equivalent; identity is the name, never the object. deleteLane
  // invalidates all handles of that name; createLane under the same name
  // rebinds them — names are external identities, so that is the intent.
  lane(name: string): Promise<AgentLane | undefined>;    // lookup, never creates
  createLane(name: string, at: string | null): Promise<LaneResult>;
  /** Rejected while the lane's operation is active or suspended.
      "main" cannot be deleted. */
  deleteLane(name: string): Promise<LaneResult>;
  /** Inventory. Always includes "main". */
  lanes(): Promise<LaneInfo[]>;

  // Harness-global configuration: registries and runtime capabilities.
  // Tool implementations are code and cannot persist; the active set
  // (names) persists per lane.
  getTools(): Promise<AgentTool[]>;      setTools(tools: AgentTool[], activeNames?: string[]): Promise<void>;
  getResources(): Promise<Resources>;    setResources(r: Resources): Promise<void>;
  getStreamOptions(): Promise<StreamOptions>;  setStreamOptions(o: StreamOptions): Promise<void>;
  getRetryPolicy(): Promise<RetryPolicy>;      setRetryPolicy(p: RetryPolicy): Promise<void>;
  getCompactionSettings(): Promise<CompactionSettings>; setCompactionSettings(s): Promise<void>;
  getSteeringMode(): Promise<QueueMode>;       setSteeringMode(m: QueueMode): Promise<void>;
  getFollowUpMode(): Promise<QueueMode>;       setFollowUpMode(m: QueueMode): Promise<void>;

  /** Session-wide observer: lane inventory snapshot plus the unfiltered
      event stream. No transcripts; compose with lane.watch(). */
  watchSession(): Promise<{ snapshot: SessionSnapshot; start; unsubscribe }>;

  // Harness-global. Every hook and event payload carries `lane`.
  hooks: Hooks;
  events: Events;

  /** Detach cleanly. Signals in-flight effects, waits for the append in
      progress, releases the writer claim. Open operations stay resumable;
      no shutdown record is needed. */
  close(): Promise<void>;
}

interface LaneInfo {
  name: string;
  leafId: string | null;
  operation: null | { id: string; kind: "run" | "compaction" | "navigation";
                      status: "running" | "suspended" | "aborting" };
}

type LaneResult = { ok: true; lane: AgentLane } | { ok: false; error: ErrorInfo };
```

### 选项

```ts
interface AgentHarnessOptions {
  // Identity and providers
  session: Session;
  models: Models;                        // provider collection for all requests

  // Initial lane configuration — used when a lane's path has no persisted
  // config entries; persisted config wins otherwise.
  model: Model;
  thinkingLevel?: ThinkingLevel;
  activeToolNames?: string[];

  // Runtime capabilities — harness-global, reconstructed at create()
  tools?: AgentTool[];
  toolContext?: TContext | (() => TContext | Promise<TContext>);
  systemPrompt?: string | ((ctx) => string | Promise<string>);   // evaluated per request
  resources?: Resources;                 // skills, prompt templates

  // Execution policy
  streamOptions?: StreamOptions;         // transport, headers, timeouts, deferred
  retry?: RetryPolicy;                   // task attempt cap; the durable count
  compaction?: CompactionSettings;
  steeringMode?: QueueMode;
  followUpMode?: QueueMode;

  // Projection
  /** AgentMessage → provider messages, before each request. Default handles
      bash executions, custom messages, summaries; validates at acceptance
      that queued/prompted messages convert to user messages. */
  toProviderMessages?: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
  /** Custom entry → context messages, at context build. Entries without a
      projector never enter provider context. */
  entryProjectors?: Record<string, EntryProjector>;
}
```

### 返回结果，不抛异常

操作和队列方法永不抛异常。返回 Promise 被拒绝代表程序缺陷，而不是业务结果。结果均为判别联合：`ok: true` 携带结果数据，`ok: false` 携带 `outcome`。

```ts
interface ErrorInfo { code: string; message: string }

/** Shared failures. rejected: the call never became an operation; no record
    exists. faulted: storage stopped accepting writes; the harness is dead
    until reopened, open operations restore as suspended. */
type Failure =
  | { ok: false; outcome: "rejected"; error: ErrorInfo }
  | { ok: false; outcome: "faulted"; runId?: string; error: ErrorInfo };

type RunResult =
  | { ok: true; runId: string; leafId: string; finalEntryId: string; finalMessage: AssistantMessage }
  | { ok: false; outcome: "aborted";   runId: string; leafId: string; finalEntryId: string; finalMessage: AssistantMessage }
  | { ok: false; outcome: "failed";    runId: string; leafId: string; error: ErrorInfo; finalEntryId?: string; finalMessage?: AssistantMessage }
  | { ok: false; outcome: "suspended"; runId: string; deferred: DeferredHandle }   // parked on a deferred request
  | Failure;

type CompactionResult =
  | { ok: true; runId: string; entry: CompactionEntry }
  | { ok: false; outcome: "declined" | "aborted"; runId: string }
  | { ok: false; outcome: "failed"; runId: string; error: ErrorInfo }
  | Failure;

type NavigationResult =
  | { ok: true; runId: string; newLeafId: string | null; summaryEntry?: BranchSummaryEntry }
  | { ok: false; outcome: "declined" | "aborted"; runId: string }
  | { ok: false; outcome: "failed"; runId: string; error: ErrorInfo }
  | Failure;

type QueueResult = { ok: true } | Failure;

type ResumeResult =
  | ({ kind: "run" } & RunResult)
  | ({ kind: "compaction" } & CompactionResult)
  | ({ kind: "navigation" } & NavigationResult);
```

拒绝代码包括：`busy`（当前 lane 正忙）、`no_active_run`、`nothing_to_resume`、`missing_identities`、`invalid_message`、`unknown_skill`、`unknown_template`、`unknown_target`、`unknown_lane`、`lane_exists`、`invalid_lane`、`nothing_to_compact`、`closed` 和 `faulted`。

`finalMessage` 是本次运行中最新一条可投影为助手消息的条目，`finalEntryId` 是该条目的 ID。`leafId` 是操作结束时 lane 的叶节点，它为分支查询提供无竞态锚点（`findEntriesOnBranch({ start: leafId })`）。如果最终助手消息之后还应用了延迟写入，两者会不同。结果中不重复完整转录；转录保存在会话里，并已通过事件交付。

### 挂起操作

```ts
interface SuspendedOperation {
  lane: string;
  kind: "run" | "compaction" | "navigation";
  id: string;
  startedAt: number;                             // Unix ms, from the operation_started record
  reason: "crash" | "deferred";
  prompt?: (TextContent | ImageContent)[];       // runs: original prompt, for display
  deferred?: DeferredHandle;                     // reason "deferred"
  aborting?: { steer: AgentMessage[]; followUp: AgentMessage[] };  // abort accepted pre-crash;
                                                 // cleared payloads, offered for requeue
  missing: { tools: string[]; models: string[] };  // non-empty: resume() rejects
}
```

### 示例

```ts
// Interactive pi. suspended has 0 or 1 entries, always "main".
const { harness, suspended } = await AgentHarness.create({ session, models, model });
for (const s of suspended) await (await harness.lane(s.lane))!.resume();
await harness.prompt("fix the bug");
await harness.steer("focus on the tests");
await harness.setModel(opus);

// Slack bot. Channel = session + main; thread = lane, keyed by thread id.
const key = `slack:${threadTs}`;
const t = (await harness.lane(key)) ?? (await harness.createLane(key, pingedEntryId)).lane;
await t.prompt("summarize this thread");     // parallel to main and other threads
await t.setModel(haiku);                     // this thread only
await t.session.appendMessage(msg);          // this thread's branch

// Thread renderer: this lane only.
const { snapshot, start } = await t.watch();
render(snapshot.transcript);
start((event) => update(event));

// Deferred run (batch pricing). prompt() parks; a webhook or timer resumes.
const r = await t.prompt("analyze this mailbox");
if (!r.ok && r.outcome === "suspended") schedulePoll(t);
// later: const done = await t.resume();     // suspended again, or the final result

// Dashboard: inventory + firehose, no transcripts.
const s = await harness.watchSession();
for (const lane of s.snapshot.lanes) {
  if (lane.operation?.status === "suspended") await (await harness.lane(lane.name))!.resume();
}
```

## 9. 快照与订阅

UI 需要当前状态，以及从此之后发生的每项变化，中间不能出现空档，包括传输空档。代理 Harness 的服务器必须先把快照发送给客户端，再让事件进入网络。`watch()` 会持续缓冲，直到消费者启用交付：

```ts
const { snapshot, start, unsubscribe } = await lane.watch();   // harness.watch() = main's

await send(client, { kind: "snapshot", snapshot });   // snapshot is on the wire
start((event) => send(client, event));                // flush buffer in order, then live
```

`watch()` 在一个步骤中捕获快照并开始缓冲。`start(listener)` 依次交付缓冲事件，然后切换到实时交付。每项事件恰好到达一次，且顺序不变；不需要序号，也没有注册竞态。`unsubscribe()` 会丢弃订阅和缓冲区。从不调用 `start()` 的 watcher 会无限缓冲。

`watch()` 只观察一个 lane：该 lane 的转录、操作状态、队列、待处理写入和事件。Slack 线程渲染器只会看到自己的线程。`watchSession()` 是会话级观察器：提供 lane 清单，不含转录，事件流不做过滤。仪表盘可组合使用两者：`watchSession()` 展示总览，打开某个线程时再调用 `lane.watch()`。

```ts
interface LaneSnapshot {
  lane: string;
  /** This lane's branch, oldest first: the context window plus its
      compaction entry. Older history is paged via session queries. */
  transcript: Entry[];
  leafId: string | null;

  operation: null | {
    id: string;
    kind: "run" | "compaction" | "navigation";
    status: "running" | "suspended" | "aborting";
    startedAt: number;                   // Unix ms
    /** status "suspended": everything a client needs to offer resume/abort.
        The same data create() returned; a remote UI only sees snapshots. */
    suspended?: SuspendedOperation;
    /** Live progress, when mid-step. What the watcher would have
        accumulated from streaming events. */
    streamingMessage?: AssistantMessage;
    runningTools: {
      toolCallId: string;
      toolName: string;
      args: unknown;
      partialResult?: AgentToolResult;
    }[];
    retry?: { attempt: number; maxAttempts: number; nextAttemptAt: number };
  };

  queues: { steer: AgentMessage[]; followUp: AgentMessage[]; nextRun: AgentMessage[] };
  pendingWrites: { id: string; entry: Entry }[];

  faulted: boolean;                      // harness-wide, mirrored into every snapshot
}

interface SessionSnapshot {
  lanes: (LaneInfo & { suspended?: SuspendedOperation })[];
  faulted: boolean;
}
```

规则：

- 配置不进入快照。Getter 返回当前值；`config_update` 事件（第 10 节）通知 UI 重新读取，保持单一事实来源。
- `streamingMessage` 和 `runningTools` 让步骤中途接入的客户端可以立即渲染，而无需重放事件。
- 重新连接意味着重新调用 `watch()`。连接仍存活的 Harness 时，新快照包含实时进度。只有进程死亡才会丢失流状态；恢复后的 Harness 不再报告部分流，而是在快照中显示挂起操作。持久转录无论哪种情况都保持完整。传输断线后的连接存续由服务层负责。
- Lane watcher 接收第 10 节的完整事件词汇，但只保留本 lane 事件。`watchSession()` 和 `events.on(type, listener)` 接收全部事件；`events.on` 只提供实时事件，没有快照和缓冲。
- 各 watcher 相互独立，各自拥有缓冲区和 `start()` 门槛。

## 10. 事件

事件是一条扁平流。`events.on(type, listener)` 接收全部事件；lane watcher 只接收本 lane 的事件（第 9 节）。

保证：

- 被动。监听器抛出的错误会被捕获，并通过 `handler_error` 事件和遥测报告，绝不影响执行。处理 `handler_error` 的监听器再次抛错时，只进入遥测，不再发事件。
- 有序。Watcher 和 `events.on` 的交付顺序都与进程顺序一致。
- 不持久化、不重放。重新连接时重新调用 `watch()`。
- 报告持久事实的事件只会在该事实提交后发出；事件宣布的内容已经可以查询。
- 事件报告钩子转换后的最终值。
- 载荷可 JSON 序列化且不含秘密，服务器可以原样代理。模型、工具等活动对象只按名称引用，不嵌入载荷。
- 每项事件都携带 `lane: string`（下文省略）。操作范围事件带 `runId`，步骤范围事件带 `stepId`；恢复产生的工作还带 `recovery: true`。

### 目录

```ts
// Run lifecycle
{ type: "run_start";   runId }
{ type: "run_resume";  runId }                       // resume() entered
{ type: "run_suspend"; runId; deferred: DeferredHandle }   // lane parked
{ type: "run_abort";   runId; steer: AgentMessage[]; followUp: AgentMessage[] }  // abort accepted; cleared payloads
{ type: "run_end";     runId; outcome: "completed" | "aborted" | "failed";
                       leafId; finalEntryId?; finalMessage?; error? }
{ type: "fault";       code; message }               // harness-wide
{ type: "handler_error"; error; stack? } & ({ kind: "hook"; hook } | { kind: "event"; event })

// Steps and retries. First-try success emits no retry events.
{ type: "step_start"; runId; stepId }
{ type: "step_end";   runId; stepId; message: AssistantMessage; toolResults: ToolResultMessage[] }
{ type: "retry_scheduled"; runId; task; attempt; maxAttempts; delayMs; errorMessage }
{ type: "retry_start";     runId; task; attempt }
{ type: "retry_end";       runId; task; attempt; success: boolean; finalError? }

// Messages. Every message entering the tree fires these, regardless of
// source. message_end means committed; entryId is the tree entry.
{ type: "message_start";  runId?; message: AgentMessage }
{ type: "message_update"; runId; message: AgentMessage; event: AssistantMessageEvent }  // streaming only
{ type: "message_end";    runId?; message: AgentMessage; entryId: string }

// Tools
{ type: "tool_start";  runId; stepId; toolCallId; toolName; args }      // effective args
{ type: "tool_update"; runId; stepId; toolCallId; toolName; partialResult }
{ type: "tool_end";    runId; stepId; toolCallId; toolName; result; isError }

// Tree, queues, facts
{ type: "entry_added";   entry: Entry }              // non-message entries
{ type: "write_pending"; runId; entryId; entry }     // deferred write accepted; entry_added
                                                     // or message_end follows with the same id
{ type: "queue_update";  steer: AgentMessage[]; followUp: AgentMessage[]; nextRun: AgentMessage[] }
{ type: "fact_update" } & (
  | { fact: "name";  name: string }
  | { fact: "label"; targetId: string; label: string | undefined })

// Configuration. Compact payloads; clients re-read via getters.
{ type: "config_update" } & (
  | { property: "model"; value: { provider; modelId }; previous }
  | { property: "thinkingLevel"; value; previous }
  | { property: "activeTools"; value: string[]; previous: string[] }
  | { property: "tools" | "resources" | "streamOptions" | "retryPolicy"
              | "compactionSettings" | "steeringMode" | "followUpMode" })

// Structural operations. End events mirror operation outcomes.
{ type: "compaction_start"; runId; reason: "manual" | "threshold" | "overflow" }
{ type: "compaction_end";   runId; reason; outcome: "completed" | "declined" | "aborted" | "failed";
                            entry?: CompactionEntry; fromHook: boolean; error? }
{ type: "navigation_start"; runId; targetId }
{ type: "navigation_end";   runId; outcome: "completed" | "declined" | "aborted" | "failed";
                            oldLeafId; newLeafId; summaryEntry?; error? }

// Lanes
{ type: "lane_created"; at: string | null }
{ type: "lane_deleted" }
```

### 嵌套关系

```text
run_start
  step_start
    message_start / message_update* / message_end     assistant committed
    tool_start / tool_update* / tool_end              per call
    message_end                                       tool results, source order
  step_end
  compaction_start ... compaction_end                 auto, at a checkpoint, when needed
  step_start ... step_end                             until nothing is pending
run_end
```

UI 的忙碌指示器覆盖 `run_start` 到 `run_end`，以及独立操作的 `compaction_start`/`navigation_start` 区间。恢复后的结构操作会重新发出开始事件（`recovery: true`），保证区间始终成对。

失败尝试会先发 `retry_scheduled`，重试开始时发 `retry_start`，重试最终成功或失败时发 `retry_end`。`run_suspend` 会结束挂起 lane 当前的事件流，下一次 `run_resume` 再继续。

## 11. 钩子

钩子是需要等待完成的拦截点。注册方式与事件一致：

```ts
const off = harness.hooks.on("before_tool", async (event) => {
  if (event.toolName === "bash") return { block: { reason: "not allowed" } };
});
```

全部钩子采用统一语义：

- 钩子在 Harness 级注册，每个钩子事件都携带 `lane`（下文省略）。处理器可据此限定作用域。是否需要按 lane 注册，留作第 19 节的开放问题。
- 处理器按注册顺序串行运行。每个转换处理器都看到前一个处理器的输出。
- 处理器抛错不会使运行失败：该处理器被跳过，通过 `handler_error` 报告，然后继续执行剩余处理器。唯一例外是 `before_tool`，它会以关闭方式失败——处理器抛错会阻止工具。不能因为策略处理器损坏，就放行它本来可能阻止的工具。
- 进入持久状态的钩子结果必须先持久化再继续执行：`before_run` 的输出写入 `operation_started` 记录，`before_tool` 的有效参数写入 `tool_started` 记录。
- 事件只报告钩子转换后的最终值，观察者不会看到转换前状态。

### 目录

```ts
// Run boundaries ------------------------------------------------------

// Once per run, before acceptance. Not re-run on retry or resume; its
// output is persisted in the operation_started record.
before_run: {
  event:  { prompt: (TextContent | ImageContent)[]; systemPrompt: string; resources };
  result: {
    messages?: AgentMessage[];       // persisted as entries after the prompt
    systemPrompt?: string;           // persisted override, fixed for the run
    resumeData?: JsonValue;          // per extension id; handed to before_resume
  } | undefined;
}

// On resume(), before any effect. Rebuilds process-local extension state.
// Must be idempotent: a crash can rerun it. Cannot rewrite the prompt.
before_resume: {
  event:  { runId; kind; prepared: { prompt; systemPromptOverride? }; resumeData? };
  result: void;
}

// When nothing is pending: no tool continuation, no queued messages.
// Returned or enqueued follow-ups continue the same run. May fire again
// after a crash at the same boundary; handlers that must not double-fire
// keep their own durable marker.
before_run_end: {
  event:  { runId; messages: AgentMessage[] };
  result: { followUp?: string } | undefined;
}

// Request pipeline ----------------------------------------------------

// Per request. AgentMessage level, before toProviderMessages. Pruning,
// injection, custom-message handling. Ephemeral: shapes what the provider
// sees, never what the session contains.
transform_context: {
  event:  { messages: AgentMessage[] };
  result: { messages: AgentMessage[] } | undefined;
}

// Per request. Provider-neutral request options.
before_request: {
  event:  { model: Model; task: "step" | "compaction" | "branch_summary"; attempt; streamOptions };
  result: { streamOptions?: StreamOptionsPatch } | undefined;
}

// Per request. Provider-specific wire payload. Last stop.
before_payload: {
  event:  { model: Model; payload: unknown };
  result: { payload: unknown } | undefined;
}

// Per response, after the stream finishes, before the assistant message
// is committed. The committed message is what events and the session see.
after_response: {
  event:  { status: number; headers: Record<string, string>; message: AssistantMessage };
  result: { message?: AssistantMessage } | undefined;   // must keep role
}

// Tools ---------------------------------------------------------------

// After validation, before execution. Effective args are persisted in the
// tool_started record. Not re-run for a call whose tool_started exists.
before_tool: {
  event:  { toolCallId; toolName; args: Record<string, unknown> };
  result: { args?: Record<string, unknown>; block?: { reason: string } } | undefined;
}

// After execution, before the result entry is committed. Patch semantics,
// field by field. Runs on safe replay; not on synthetic results.
after_tool: {
  event:  { toolCallId; toolName; args; content; details; isError; usage? };
  result: { content?; details?; isError?; usage?; terminate?: boolean } | undefined;
}

// Structural operations ------------------------------------------------

// Decline, adjust, or supply the summary. Runs after operation_started,
// live and on resume alike; not re-run if the result entry exists.
before_compaction: {
  event:  { reason: "manual" | "threshold" | "overflow"; preparation: CompactionPreparation; customInstructions? };
  result: { decline?: boolean; compaction?: CompactResult } | undefined;
}

before_navigation: {
  event:  { targetId; preparation: NavigationPreparation };
  result: {
    decline?: boolean;
    summary?: { summary: string; details?; usage? };
    customInstructions?: string;
    label?: string;
  } | undefined;
}
```

### 重试和恢复时的重放

只有工作本身重新执行时，钩子才会重跑。已经持久化的输出绝不会重新计算。

| 钩子 | 新执行 | 重试 | 恢复 |
|---|---|---|---|
| `before_run` | 一次 | 否 | 否（已持久化） |
| `before_resume` | 否 | 否 | 是，必须幂等 |
| `transform_context`、`before_request`、`before_payload` | 每次请求 | 是 | 是 |
| `after_response` | 每次响应 | 每次响应 | 每次响应 |
| `before_tool` | 每次调用 | — | 已存在 `tool_started` 时不执行 |
| `after_tool` | 每个实际执行结果 | — | 只有安全重放时执行 |
| `before_compaction`、`before_navigation` | 每个操作 | 否 | 结果条目已存在时不执行 |
| `before_run_end` | 每个结束边界 | — | 恢复再次到达该边界时执行，可能重复 |

## 12. Session 与 SessionTree

### 条目

以下是树的全部内容类型。除此以外不存在其他条目类型；指针和全局事实都不是条目（第 2 节）。

```ts
interface EntryBase {
  type: string;
  id: string;
  seq: number;                 // shared sequence; read-side, storage-assigned
  parentId: string | null;     // storage-assigned: the appending lane's leaf
  timestamp: number;           // Unix ms, storage-assigned
}

interface MessageEntry           extends EntryBase { type: "message"; message: AgentMessage }
interface ModelChangeEntry       extends EntryBase { type: "model_change"; provider: string; modelId: string }
interface ThinkingLevelEntry     extends EntryBase { type: "thinking_level_change"; thinkingLevel: string }
interface ActiveToolsEntry       extends EntryBase { type: "active_tools_change"; activeToolNames: string[] }
interface CompactionEntry        extends EntryBase { type: "compaction"; summary: string; firstKeptEntryId?: string;
                                                     tokensBefore: number; details?; usage? }
interface BranchSummaryEntry     extends EntryBase { type: "branch_summary"; fromId: string; summary: string;
                                                     details?; usage? }
interface CustomEntry            extends EntryBase { type: "custom"; customType: string; data? }

type Entry = MessageEntry | ModelChangeEntry | ThinkingLevelEntry | ActiveToolsEntry
           | CompactionEntry | BranchSummaryEntry | CustomEntry;
```

v3 文件还包含 `custom_message`、`label` 和 `session_info` 条目。读取时会转换：`custom_message` 变成自定义智能体消息，另外两类变成全局事实（按文件位置取最新值）。它们的 `parentId` 没有含义，读取时忽略。

### SessionTree

`SessionTree` 是面向树的契约。每个 lane 暴露一个视图（`lane.session`）；`Session` 本身则为 `main` 实现这套接口。读取始终直接通过。Lane 视图上的写入，如果该 lane 正在执行步骤，就会延迟；独立 `Session` 上的写入立即应用。

```ts
interface EntryQuery {
  type?: Entry["type"];
  customType?: string;                     // for type "custom"
  order?: "newestFirst" | "oldestFirst";   // default newestFirst
  limit?: number;
  cursor?: EntryCursor;
}

/** Bounds of a branch scan. Default: the whole path, leaf to root. */
interface BranchBounds {
  start?: string;              // default: the view's lane leaf
  stopAtType?: Entry["type"];  // scan ends after the first match, inclusive
  stopAtId?: string;
}

interface SessionTree {
  getLeafId(): Promise<string | null>;
  getEntry(id: string): Promise<Entry | undefined>;
  getStats(): Promise<SessionStats>;

  // Global facts. Latest wins; not branch-scoped. "set", not "append":
  // append vocabulary is reserved for tree writes.
  getName(): Promise<string | undefined>;
  setName(name: string): Promise<void>;
  getLabel(targetId: string): Promise<string | undefined>;
  setLabel(targetId: string, label: string | undefined): Promise<void>;

  /** Session-wide, all branches, sequence order. */
  findEntries(query?: EntryQuery): Promise<Entry[]>;
  findEntry(query?: EntryQuery): Promise<Entry | undefined>;

  /** Branch-scoped: the path from start toward root. */
  findEntriesOnBranch(query?: EntryQuery & BranchBounds): Promise<Entry[]>;
  findEntryOnBranch(query?: EntryQuery & BranchBounds): Promise<Entry | undefined>;

  // Writes. Resolve on durable acceptance; the returned id is the entry's
  // id (provisioned when the write defers).
  appendMessage(message: AgentMessage): Promise<string>;
  appendCustomEntry(customType: string, data?: unknown): Promise<string>;
}
```

分支扫描会取得从 `start` 到根节点的路径，按 `order` 方向遍历，在首次匹配 `stopAt` 后停止（包含匹配项），然后执行过滤，最后应用 `limit` 和 `cursor`。

- `newestFirst` 配合 `stopAtType: "compaction"` 会停在最新压缩处，也就是当前上下文窗口。
- `type` 和 `customType` 过滤结果；`stopAt` 条目只有通过过滤时才返回。
- 扩展模式：有效状态用 `findEntryOnBranch({ type: "custom", customType })`，集合用 `findEntriesOnBranch(...)`，全局清单用 `findEntries(...)`。
- 构建上下文时，会从分支扫描到最新压缩，再经过 `entryProjectors` 和 `toProviderMessages` 投影。
- `SessionTree` 没有导航方法；移动 lane 应调用 lane 上的 `navigateTree()`。

读取一致性：finder 和 `getEntry` 只返回已提交条目。延迟写入在应用之前不在树中，因此处理器追加后立即查询，看不到自己的写入。快照会显示待处理写入，并可通过预分配 ID 关联。

### Session

`Session` 增加 lane 接口和记录日志。它可以不依赖 Harness 独立使用；Harness 是记录的唯一写者，但 lane、条目和事实都属于 Session 层。

```ts
class Session implements SessionTree {          // bound to "main"
  /** SessionTree bound to a lane: reads default to its leaf, appends chain
      to it and advance it. The only write-binding mechanism; no SessionTree
      method takes a lane parameter. view("main") behaves like the Session. */
  view(lane: string): SessionTree;

  // Lanes — pointer management. Durable via storage (section 13).
  getLanes(): Promise<{ lane: string; leafId: string | null }[]>;
  createLane(lane: string, at: string | null): Promise<void>;   // rejects existing names
  deleteLane(lane: string): Promise<void>;                      // "main" rejected
  moveLane(lane: string, to: string | null): Promise<void>;

  // Records — harness and recovery only. The moveLane option serves
  // navigation: the leaf move and the operation_finished record are one
  // atomic write (section 6).
  appendRecord(record: NewRecord, options?: { moveLane?: { lane: string; to: string | null } }): Promise<Record>;
  findRecords(query?: { lane?: string; type?: Record["type"]; runId?: string;
                        afterSeq?: number; order?; limit? }): Promise<Record[]>;
  /** Full chronological view: entries, records, facts, lane moves,
      merged by seq. Debugging and tests. */
  getLog(options?: { afterSeq?: number; limit?: number }): Promise<LogItem[]>;
}
```

旧 `getStorage()` 逃生舱被删除。全部写入都经过 `Session`，从而维持存储契约所依赖的单写者假设。

## 13. 存储

### 契约

每个存储实例对应一个会话。Storage 负责持久化和查询；`Session` 负责校验与视图绑定。除了作为索引的列以外，Storage 不理解操作、队列和恢复，也不解释记录载荷。

```ts
interface SessionStorage {
  getMetadata(): Promise<SessionMetadata>;

  // Lanes
  getLanes(): Promise<{ lane: string; leafId: string | null }[]>;
  createLane(lane: string, at: string | null): Promise<void>;
  deleteLane(lane: string): Promise<void>;
  moveLane(lane: string, to: string | null): Promise<void>;

  /** Durable on resolve. Input carries no parentId, seq, or timestamp;
      storage assigns all three. parentId is the lane's current leaf; the
      entry becomes the lane's new leaf, in the same transaction. Callers
      cannot pass a stale parent because they never pass one. */
  appendEntry(entry: NewEntry, lane: string): Promise<Entry>;
  appendRecord(record: NewRecord, options?: { moveLane? }): Promise<Record>;
  createEntryId(): Promise<string>;

  // Reads
  getEntry(id: string): Promise<Entry | undefined>;
  findEntries(query?: EntryQuery): Promise<Entry[]>;
  /** start is mandatory here; defaulting to a lane's leaf is view sugar. */
  findEntriesOnBranch(query: EntryQuery & BranchBounds & { start: string }): Promise<Entry[]>;
  findRecords(query?: RecordQuery): Promise<Record[]>;
  getLog(options?): Promise<LogItem[]>;

  // Global facts
  getName(): Promise<string | undefined>;      setName(name: string): Promise<void>;
  getLabel(id: string): Promise<string | undefined>;  setLabel(id, label): Promise<void>;
  getStats(): Promise<SessionStats>;
}
```

全部后端都遵守以下契约：

- 条目、记录、事实和 lane 移动共用一个单调递增的 `seq`。
- 写入 Promise 完成时即已持久化，之后才发事件。
- ID 在会话内唯一，追加时强制校验。
- 读取返回不可变数据。
- 每个会话只有一个写者，由服务层保证；SQLite 自身还会拒绝第二个写者。限制以会话为单位，不是以后端为单位：一个 SQLite 数据库可以承载多个会话，每个会话各有一个写者。
- 任意写入失败都会使 Harness 进入故障状态（第 4 节）。存储仍然是有效前缀。
- 全局事实和 lane 移动都保留完整历史，不覆写旧值；按 `seq` 取最新值。插入而非更新实现更便宜，而 lane 移动历史也可在未来作为 reflog 使用。

### 内存

使用普通数据结构：条目映射、记录列表、lane 映射、事实列表和一个序号计数器。追加时校验、克隆并提交；读取时克隆返回。它是参考实现，等价性测试会先对它运行。

### JSONL

每个会话一个文件：首行是头，随后按 `seq` 顺序每行一个 JSON 对象。每个逻辑变更恰好占一行；一行就是原子单位。

```text
{"kind":"header", "version":4, id, createdAt, cwd, parentSessionId?}
{"kind":"entry",  "lane":"main", id, parentId, type, timestamp, ...}
{"kind":"record", "lane":"main", id, runId?, type, timestamp, ...}
{"kind":"lane",   "lane":"slack:t1", "leafId":"e42"}        // create/move; "deleted":true deletes
{"kind":"fact",   "fact":"name",  "name":"Refactor auth"}
{"kind":"fact",   "fact":"label", "targetId":"e17", "label":"checkpoint"}
```

- 打开时把整个文件读入内存，全部查询都针对该状态执行。追加在实例内部串行化，每次写一行。`seq` 就是行位置。
- 条目行上的 `lane` 是信封元数据：重放时用它推导每个 lane 的叶节点（最后一条 lane 条目行，除非之后有 `lane` 行覆盖）。解码后该字段消失；条目只暴露 `seq`，不暴露 lane。
- **尾部撕裂：** 最后一行格式错误时，视为追加中途崩溃，打开时截断；该写入从未得到确认，因此没有数据丢失。其他位置的格式错误都属于数据损坏，打开时拒绝。
- 持久性承诺以进程崩溃为边界，即追加调用完成。不承诺 fsync；未来若需要断电安全，必须作为显式能力提供。
- **v3 文件：** 只有条目，没有 `kind` 标记。读取转换见第 12 节；全部条目的 lane 都是 `main`，叶节点是最后一个条目。第一次追加 v4 数据前，文件会用临时文件加 rename 方式重写一次 v4 头。只读打开绝不重写。

### SQLite

使用全新模式；现有开发中数据库直接丢弃。引擎设计沿用当前引擎，只是每个 lane 各有一个持久叶节点，而不是单个隐式活动叶节点。

```sql
entries        (session_id, seq, id, parent_id, type, timestamp, payload)
records        (session_id, seq, id, lane, run_id, type, op_kind, timestamp, payload)
lanes          (session_id, lane, leaf_id)          -- current pointer per lane
lane_moves     (session_id, seq, lane, leaf_id)     -- history; getLog parity
facts          (session_id, seq, kind, key, value)  -- name, labels; latest by seq
branch_entries (session_id, branch_id, entry_id, entry_seq, entry_type, custom_type)
branch_tips    (session_id, branch_id, tip_id)      -- PRIMARY KEY (session_id, tip_id)
leases         (session_id, owner, heartbeat)       -- writer claim

-- indexes
records:        (session_id, lane, type, seq), (session_id, lane, type, op_kind, seq)
branch_entries: (session_id, branch_id, entry_type, entry_seq)
                (session_id, entry_id)              -- reverse lookup: entry → branches
```

`branch_entries` 和 `branch_tips` 是私有读取缓存。没有任何接口暴露它们，其他后端也没有这些结构。若需从父指针重建，必须执行显式修复操作，运行期不会偷偷回退。

整个设计依赖两个不变量：

- **每个条目至少属于一个分支。** 每次追加都会把条目写入某个分支（扩展或复制，见下文）。分支保存从根开始的完整路径；若两个分支都包含某条目，则从根到该条目的路径必然相同，因为父链唯一。
- **分支末端唯一。** 分支只会结束于刚创建的条目——无论扩展还是复制，新条目都位于末端——因此两个分支不会共享末端。`branch_tips` 用一次点查询回答“是否有分支结束于 X”，结果是 0 或 1 行。

**读取计划**——`findEntriesOnBranch({ start })` 可以从任意条目开始，不论它是否为末端：

1. 通过反向索引查找包含 `start` 的任意分支。
2. 对该分支执行范围扫描：`entry_seq <= start.seq`。父节点总早于子节点，所以路径顺序就是 seq 顺序。连接条目后再应用过滤与停止条件。

**追加计划**——`appendEntry(entry, lane)` 在一个事务中完成：

1. 读取 `leaf = lanes[lane].leaf_id`，分配 `seq`，写入条目，`parent_id = leaf`。
2. 查询 `branch_tips`：是否有分支结束于 `leaf`？
   - 有 → 在该分支新增一条 `branch_entries`，并把末端更新为新条目。
   - 没有 → 新建分支：从包含 `leaf` 的任意分支复制 `entry_seq <= leaf.seq` 的行，再写入新条目行和末端。（空 lane 无需复制，只写新分支。）
3. 设置 `lanes[lane].leaf_id = entry.id`，更新事实/统计投影，提交事务，再发事件。

四种情况如下，`Bn: [...]` 表示某个分支按 seq 排列的行：

```text
Case 1 — plain append. The overwhelmingly common case: one lookup, one row.

  tree: a(1)─b(2)─c(3)      lanes: main→c       cache: B1:[a b c]
  main appends d(4):        a branch ends at c → extend
  tree: a─b─c─d             lanes: main→d       cache: B1:[a b c d]

Case 2 — two lanes, one leaf. First extends, second copies.

  lanes: main→c, t1→c                           cache: B1:[a b c]
  t1 appends u(4):          B1 ends at c → extend        B1:[a b c u]
    (B1 now runs past main's leaf — harmless: main's reads stop at seq ≤ 3)
  main appends d(5):        no branch ends at c → copy   B2:[a b c d]
  tree: a─b─c─u                                 lanes: main→d, t1→u
            └─d

Case 3 — lane parked mid-history. createLane("t2", at=b), then append.

  lanes: main→d, t2→b                           cache: B1:[a b c u], B2:[a b c d]
  t2 reads:                 b found in B1 (or B2), scan seq ≤ 2 — nothing built
  t2 appends x(6):          no branch ends at b → copy   B3:[a b x]

Case 4 — a branch still ends at an entry that has children.

  From case 2: B1:[a b c u], B2:[a b c d]; t1 navigates away, main navigates to c.
  main appends e(7):        c has children (u, d) — but the tip test asks the
                            right question: does a branch END at c? No → copy.
  If instead a branch DID end there (its continuation had gone to another
  branch's copy), the tip test extends it — one row instead of a path copy.
  The has-children test would copy needlessly; the tip test never does.
```

没有任何 lane 解析到的陈旧分支也会保留，与当前引擎一致。删除 lane 只移除指针，分支行仍保留。

每个恢复查询都是一次索引定位加有界扫描：按 `(lane, type, seq)` 查未结束操作；按 `(lane, type, op_kind, seq)` 查最近一次运行类型开始；同一索引取得操作之后的记录；再从该 lane 叶节点用上述读取计划获取自有条目。不会触碰其他 lane 的活动数据。

## 14. Agent 循环基础构件

`agent-loop.ts` 被拆分为多个基础构件。这些构件不持有持久状态，也不了解会话、记录或 lane。Harness 负责组合这些构件，并在各阶段之间插入持久化写入。现有 `agentLoop` / `runAgentLoop` API 仍保留在该文件中，并以相同构件的轻量组合实现；其当前签名和行为保持不变，现有调用方无需修改。

### 流式生成一条助手响应

```ts
export interface StreamAssistantConfig {
  model: Model;
  systemPrompt?: string;
  tools?: AgentTool[];
  /** AgentMessage[] → AgentMessage[]. Pruning, injection. */
  transformContext?: (messages: AgentMessage[], signal?: AbortSignal) => Promise<AgentMessage[]>;
  /** AgentMessage[] → provider messages. */
  toProviderMessages: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
  /** Dispatch. models.streamSimple resolves auth per request (credential
      store, expiring tokens, header merge, env, baseUrl) — no auth surface
      on this config. streamFn overrides dispatch for tests. */
  models: Models;
  streamFn?: StreamFn;
  /** SimpleStreamOptions carries apiKey/headers/env overrides, transport,
      timeouts, metadata, deferred — and onPayload/onResponse, the mounting
      points for the before_payload and after_response hooks. */
  streamOptions?: SimpleStreamOptions;
  signal?: AbortSignal;
}

/** One provider request. Emits message_start / message_update / message_end
    to the sink; returns the final assistant message. Provider errors are
    in-band: stopReason "error" | "aborted" | "deferred". Does not mutate
    its inputs — persistence is the caller's job. */
export function streamAssistant(
  messages: AgentMessage[],
  config: StreamAssistantConfig,
  emit: AgentEventSink,
): Promise<AssistantMessage>;
```

### 工具执行

每次工具调用分为三个阶段并分别暴露，因为 Harness 需要在阶段之间插入写入，而恢复流程需要跳过阶段 1，直接执行阶段 2 和阶段 3：

```ts
type PreparedToolCall  = { kind: "prepared"; toolCall: AgentToolCall; tool: AgentTool; args: unknown };
type ImmediateOutcome  = { kind: "immediate"; result: AgentToolResult; isError: true };
                         // unknown tool, invalid args, blocked, aborted
type FinalizedToolCall = { toolCall: AgentToolCall; result: AgentToolResult; isError: boolean };

/** Phase 1 — clearance. Tool lookup, prepareArguments, schema validation,
    beforeToolCall (may block), abort checks. No effect starts here. */
export function prepareToolCall(
  toolCall: AgentToolCall, tools: AgentTool[], callbacks: ToolCallbacks, signal?: AbortSignal,
): Promise<PreparedToolCall | ImmediateOutcome>;

/** Phase 2 — the effect. Streams tool_execution_update via the sink and
    drains pending update events before resolving. Never throws; failures
    become error results. */
export function executeToolCall(
  prepared: PreparedToolCall, emit: AgentEventSink, signal?: AbortSignal,
): Promise<{ result: AgentToolResult; isError: boolean }>;

/** Phase 3 — afterToolCall patch, field by field; a throwing callback
    becomes an error result. */
export function finalizeToolCall(
  prepared: PreparedToolCall, executed: { result; isError }, callbacks: ToolCallbacks, signal?: AbortSignal,
): Promise<FinalizedToolCall>;

/** content ?? [] normalization, addedToolNames passthrough, timestamp. */
export function createToolResultMessage(finalized: FinalizedToolCall): ToolResultMessage;
export function createErrorToolResult(text: string): AgentToolResult;

export interface ToolCallbacks {
  beforeToolCall?(call, args, signal): Promise<{ block?: { reason: string } } | undefined>;
  afterToolCall?(call, result, isError, signal): Promise<ToolResultPatch | undefined>;
  /** Between phases 1 and 2: the durability point. The harness writes its
      tool_started record here. Called in source order in both modes —
      preparation is always sequential. */
  onToolStart?(call: AgentToolCall, effectiveArgs: unknown): Promise<void>;
  /** After phase 3, before the result message is emitted; source order.
      The harness appends the result entry here. */
  onToolResult?(message: ToolResultMessage): Promise<void>;
}

/** The batch driver. Rules, preserved from the current loop:
    - stopReason "length" fails every call without executing: streamed
      arguments are salvage-parsed and can validate while silently
      truncated; none are safe.
    - Mode: sequential when options.toolExecution === "sequential" or when
      any called tool declares executionMode "sequential"; else parallel.
    - Parallel mode: phase 1 and onToolStart run sequentially in source
      order; phase 2 runs concurrently; phases 3, onToolResult, and message
      emission happen in source order after all executions settle.
    - Abort: no further calls are prepared; already-executing calls settle.
    - terminate: true when every finalized result sets terminate. */
export function executeToolBatch(
  assistant: AssistantMessage, tools: AgentTool[], callbacks: ToolCallbacks,
  options: { toolExecution?: "sequential" | "parallel" }, emit: AgentEventSink, signal?: AbortSignal,
): Promise<{ messages: ToolResultMessage[]; terminate: boolean }>;
```

### 兼容包装层

`agent-loop.ts` 现有公共接口不得发生破坏性变更。当前每项导出都必须保持其签名和行为，包括 `agentLoop`、`agentLoopContinue`、`runAgentLoop`、`runAgentLoopContinue`、`AgentEventSink`，以及它们使用的配置接口（包括 `getSteeringMessages`、`getFollowUpMessages`、`prepareNextTurn`、`shouldStopAfterTurn`、`beforeToolCall`、`afterToolCall` 和事件顺序）。这些接口会重新实现为 `streamAssistant` 与 `executeToolBatch` 的轻量组合，不引入持久化，也不引入新语义。验收标准是现有 `agent-loop` 和 `agent` 测试套件无需修改即可通过。

## 15. Harness 内部实现

下列代码基于第 14 节的基础构件，规定 Harness 的行为。实时调用与恢复调用执行同一套过程：`prompt()` 写入 `operation_started` 后调用 `runProcedure()`；`resume()` 在操作已经记录的前提下调用它。全部状态都按 lane 隔离，不同 lane 的过程可以并发，只有存储追加路径共享。

两个内部错误类用于控制流程。`RunFailed` 转换为结果为 `failed` 的 `operation_finished`；`AppendFailed` 转换为 Harness 故障。两者都不会逃逸到调用方。第三个信号 `Park` 不是错误：延迟句柄持久化后，它会展开调用栈并挂起运行。

```ts
/** In-memory state per lane. Always equal to the reduction of the lane's
    records (section 7): live appends update it; restore recomputes it. */
interface LaneState {
  leafId: string | null;
  operation: null | {
    id: string;
    kind: "run" | "compaction" | "navigation";
    intent: OperationStarted["intent"];
    aborting: boolean;
    attempts: number;                       // current task
    toolBatch: null | ToolBatchState;       // calls × { started?, resultExists }
    missingInitialMessages: ProvisionedEntry[];
    pendingSteer: ProvisionedEntry[];
    pendingFollowUp: ProvisionedEntry[];
    pendingWrites: ProvisionedEntry[];
    deferred: DeferredHandle | null;        // unredeemed handle
    targets: { result?: boolean; summary?: boolean };   // structural ops
  };
  pendingNextRun: ProvisionedEntry[];
}

/** Append a provisioned entry unless it already exists. Recovery-safe
    re-entry everywhere. Appends go through this lane's view. */
async function appendIfMissing(target: ProvisionedEntry): Promise<void> {
  if (!(await session.getEntry(target.id))) await view.append(target);
}

// ── dispatch ────────────────────────────────────────────────────────────

async function resume(): Promise<ResumeResult> {
  if (missing.tools.length || missing.models.length) return rejected("missing_identities");
  emit({ type: "run_resume", runId: op.id, recovery: true });
  switch (op.kind) {
    case "run":        return { kind: "run",        ...await runProcedure() };
    case "compaction": return { kind: "compaction", ...await compactionProcedure() };
    case "navigation": return { kind: "navigation", ...await navigationProcedure() };
  }
}

async function runProcedure(): Promise<RunResult> {
  try {
    for (const m of op.missingInitialMessages) await appendIfMissing(m);  // never dropped
    if (op.aborting) return await abortPath();
    if (op.deferred) await redeemDeferred();                              // may Park again
    if (op.toolBatch?.unresolved) await reconcileToolBatch(op.toolBatch);
    return await driverLoop();
  } catch (e) {
    return await handleRunError(e);   // RunFailed → finished failed; Park → suspended; else fault
  }
}

// ── the loop ────────────────────────────────────────────────────────────

async function driverLoop(): Promise<RunResult> {
  while (true) {
    // checkpoint
    for (const w of op.pendingWrites) await appendIfMissing(w);
    for (const m of takeSteering()) await appendIfMissing(m);
    if (await contextOverLimit()) await autoCompact();          // may throw RunFailed

    // step
    if (needsAssistant()) {                                     // newest own entry is user/tool result
      const assistant = await stepTask();                       // may throw RunFailed, Park
      if (hasToolCalls(assistant) && assistant.stopReason !== "aborted") {
        await runToolBatch(assistant);
      }
      continue;                                                 // fresh checkpoint
    }

    // follow-ups
    const followUps = takeFollowUps();
    if (followUps.length) { for (const m of followUps) await appendIfMissing(m); continue; }

    // finish boundary
    const r = await hooks.run("before_run_end", { runId: op.id, messages: runMessages() });
    if (r?.followUp) await lane.followUp(r.followUp);
    if (hasPendingWork()) continue;

    await appendRecord({ type: "operation_finished", outcome: "completed" });
    return finished("completed");
  }
}

// ── steps: streamAssistant with durability around it ────────────────────

async function stepTask(): Promise<AssistantMessage> {
  while (true) {
    const attempt = op.attempts + 1;
    if (attempt > retry.maxAttempts) {
      await view.append(errorAssistantEntry());                 // transcript records the give-up
      throw new RunFailed("retries_exhausted");
    }
    const options = await hooks.run("before_request", { model, task: "step", attempt, streamOptions });

    await appendRecord({ type: "task_attempt", task: "step", attempt });
    try {
      const final0 = await streamAssistant(await contextMessages(), {
        model,
        systemPrompt: op.intent.systemPromptOverride ?? await evalSystemPrompt(),
        tools: activeTools(),
        transformContext: (m, s) => hooks.run("transform_context", { messages: m }, s),
        toProviderMessages,
        models,
        streamOptions: {
          ...options.streamOptions,
          onPayload:  (p, m) => hooks.run("before_payload", { model: m, payload: p }),
          onResponse: (r, m) => captureForAfterResponse(r),     // status/headers for after_response
        },
        signal: abortSignal,
      }, emitLaneEvents);

      const final = (await hooks.run("after_response", final0))?.message ?? final0;
      await view.append(assistantEntry(final));
      if (final.stopReason === "deferred") {
        emit({ type: "run_suspend", runId: op.id, deferred: final.deferred });
        throw new Park(final.deferred);                         // unwind; lane suspends
      }
      if (final.stopReason === "error" && isRetryable(final)) {
        await backoff(attempt);                                 // retry events around this
        continue;
      }
      return final;                                             // incl. terminal error, aborted:
    } catch (e) {                                               // the loop closes the run normally
      if (e instanceof Park || e instanceof RunFailed) throw e;
      throw new AppendFailed(e);                                // only appends throw here
    }
  }
}

async function redeemDeferred(): Promise<void> {
  const stream = provider.fetchDeferred(model, op.deferred);    // effect-free; no records
  const final = await stream.result();
  if (final.stopReason === "deferred") throw new Park(op.deferred);   // still pending; re-suspend
  if (final.stopReason === "error") return;                     // attempt failed; loop retries
  await view.append(assistantEntry(final));                     // redeemed
}

// ── tools: executeToolBatch with durability callbacks ───────────────────

/** The live path. tool_started records and result entries are written by
    the callbacks, in source order in both execution modes. */
async function runToolBatch(assistant: AssistantMessage): Promise<void> {
  const resultIds = new Map<string, string>();                  // toolCallId → provisioned id

  const { messages } = await executeToolBatch(assistant, activeTools(), {
    beforeToolCall: async (call, args, signal) => {
      const r = await hooks.run("before_tool", { toolCallId: call.id, toolName: call.name, args });
      return r?.block ? { block: r.block } : undefined;         // hook may also patch args
    },
    onToolStart: async (call, effectiveArgs) => {
      const resultEntryId = createEntryId();
      resultIds.set(call.id, resultEntryId);
      await appendRecord({ type: "tool_started",
        assistantEntryId: op.newestAssistantId, toolIndex: indexOf(call),
        toolCallId: call.id, toolName: call.name,
        effectiveArgs, resultEntryId, replay: declaredReplay(call) });
    },
    afterToolCall: (call, result, isError, signal) =>
      hooks.run("after_tool", { toolCallId: call.id, toolName: call.name, ...result, isError }),
    onToolResult: async (message) => {
      // Blocked/invalid calls have no tool_started and no provisioned id;
      // their error result entry gets a fresh id (section 5).
      await appendIfMissing(resultEntry(resultIds.get(message.toolCallId) ?? createEntryId(), message));
    },
  }, { toolExecution: config.toolExecution }, emitLaneEvents, abortSignal);
  // messages are already persisted via onToolResult; terminate feeds hasPendingWork()
}

/** The recovery path: per call, at its crash site. Uses phases 2 and 3
    directly — phase 1 already happened; its outcome is the tool_started
    record or its absence. */
async function reconcileToolBatch(batch: ToolBatchState): Promise<void> {
  for (const call of batch.calls) {                             // source order
    if (call.resultExists) continue;
    if (call.started) {
      if (call.started.replay === "safe" && currentDeclaration(call) === "safe") {
        const prepared = { kind: "prepared", toolCall: call.toolCall,
                           tool: toolByName(call.started.toolName),
                           args: call.started.effectiveArgs };   // persisted, not re-derived
        const executed  = await executeToolCall(prepared, emitLaneEvents, abortSignal);
        const finalized = await finalizeToolCall(prepared, executed, { afterToolCall }, abortSignal);
        await appendIfMissing(resultEntry(call.started.resultEntryId, createToolResultMessage(finalized)));
      } else {
        await appendIfMissing(syntheticResult(call.started.resultEntryId, "interrupted"));
      }
    } else {
      await runToolBatchForSingleCall(call);   // full path: phase 1 → record → 2 → 3
    }
  }
}

// ── abort ───────────────────────────────────────────────────────────────

async function abortPath(): Promise<RunResult> {
  if (op.deferred) await provider.cancelDeferred?.(model, op.deferred);   // best effort
  for (const call of op.toolBatch?.calls ?? []) {
    if (call.resultExists) continue;
    await appendIfMissing(syntheticResult(idFor(call), call.started ? "interrupted" : "aborted"));
  }
  for (const w of op.pendingWrites) await appendIfMissing(w);   // facts survive abort
  if (!newestOwnAssistantIsAborted()) await view.append(abortClosureEntry());
  await appendRecord({ type: "operation_finished", outcome: "aborted" });
  return finished("aborted");
}

// ── structural operations ───────────────────────────────────────────────

async function compactionProcedure(): Promise<CompactionResult> {
  try {
    if (!op.persisted) await appendRecord(operationStarted());
    emit({ type: "compaction_start", runId: op.id, reason });    // re-emitted on resume
    if (!op.targets.result) {
      const hook = await hooks.run("before_compaction", { reason, preparation });
      if (hook?.decline) {
        await appendRecord({ type: "operation_finished", outcome: "declined" });
        return declined();
      }
      const result = hook?.compaction ?? await summaryTask("compaction");   // task_attempt records
      await appendIfMissing(compactionEntry(op.intent.resultEntryId, result));
    }
    await appendRecord({ type: "operation_finished", outcome: "completed" });
    return completed();
  } catch (e) { return await handleStructuralError(e); }
}

async function navigationProcedure(): Promise<NavigationResult> {
  try {
    if (!op.persisted) await appendRecord(operationStarted());
    emit({ type: "navigation_start", runId: op.id, targetId });
    let summary;
    if (op.intent.summarize && !op.targets.summary) {
      const hook = await hooks.run("before_navigation", { targetId, preparation });
      if (hook?.decline) {
        await appendRecord({ type: "operation_finished", outcome: "declined" });
        return declined();
      }
      summary = hook?.summary ?? await summaryTask("branch_summary");
      await appendIfMissing(summaryEntry(op.intent.summaryEntryId, summary));
    }
    if (op.intent.label !== undefined) await session.setLabel(targetId, op.intent.label);
    await appendRecord({ type: "operation_finished", outcome: "completed" },
                       { moveLane: { lane: lane.name, to: targetId } });   // atomic move
    return completed();
  } catch (e) { return await handleStructuralError(e); }
}
```

Harness 钩子与基础构件的接线关系如下：

| Harness 钩子 | 基础构件中的插入点 |
|---|---|
| `transform_context` | `StreamAssistantConfig.transformContext` |
| `before_request` | 调用 `streamAssistant` 前，用于调整流选项 |
| `before_payload` | 流函数内部的提供商层 |
| `after_response` | `streamAssistant` 返回后、追加条目前 |
| `before_tool` | `ToolCallbacks.beforeToolCall`（阶段 1） |
| `after_tool` | `ToolCallbacks.afterToolCall`（阶段 3） |
| —（记录写入） | `ToolCallbacks.onToolStart` / `onToolResult` |

说明：

- 运行中的自动压缩由 `summaryTask("compaction")` 加压缩条目构成，记录归属于当前运行，不会嵌套出新操作。
- 代码中不存在单独的“任务中途崩溃”状态：被中断的尝试就是一条没有结果条目的尝试记录，循环会根据上限决定重试还是抛出 `RunFailed`。
- 并行批次与崩溃位置可以组合处理：阶段 1 串行遍历期间，`tool_started` 记录按来源顺序写入，因此批次中途崩溃只会留下按来源顺序排列的记录前缀；其中部分调用可能已有结果，部分尚无结果，第 6 节表格分别适用于每个调用。
- `stopReason: "aborted"` 的助手消息不执行工具；合成工具结果由 `abortPath()` 负责。
- 每次真正抵达结束边界时都会触发 `before_run_end`，包括崩溃后再次抵达。因此它可能跨崩溃重复。不能重复执行的处理器需要自行持久记录标记。
- 一项实现策略仍未决定：当提供商尚未准备好时，`resume()` 是否在 `fetchDeferred` 内等待（`wait` 选项），还是立即重新挂起。

## 16. pi-ai：延迟请求

Harness 建立在以下提供商接口之上。全部选项都按请求传入；自定义提供商也可以用同一形状封装批处理 API。

```ts
// Request. Providers map this to their native mechanism, e.g.
// background: true on a Responses API, or a batch submission.
interface SimpleStreamOptions {
  deferred?: boolean | { window?: "15m" | "1h" | "24h" };
  // ... existing options
}

// Response. A deferred request resolves quickly with a handle instead of
// content. The message is persisted like any assistant message; the handle
// is the durable fact recovery needs.
type StopReason = "stop" | "length" | "toolUse" | "error" | "aborted" | "deferred";

interface DeferredHandle {
  provider: string;
  api: string;
  id: string;                    // provider token: response id, batch id + row
  expiresAt?: number;            // Unix ms
  pollAfterMs?: number;          // provider hint
}

interface AssistantMessage {
  // ... existing fields
  stopReason: StopReason;
  deferred?: DeferredHandle;     // present iff stopReason === "deferred"
}

// Redemption lives on the provider. The two methods are optional: their
// presence is the capability signal. A provider without them never returns
// stopReason "deferred" and ignores the deferred request option.
export interface ProviderStreams {
  stream(model: Model<Api>, context: Context, options?: StreamOptions): AssistantMessageEventStream;
  streamSimple(model: Model<Api>, context: Context, options?: SimpleStreamOptions): AssistantMessageEventStream;

  /** Redeem a handle. Same return type as streamSimple; downstream code is
      identical. Polls or re-attaches until terminal, then emits the normal
      events and final message. Resolution states, all in-band:
      - ready:          normal message (stop | toolUse | length)
      - still pending:  stopReason "deferred" with the same handle (after
                        `wait` expires; wait: 0 checks once)
      - terminal:       stopReason "error" (expired, unknown, consumed)     */
  fetchDeferred?(model: Model<Api>, handle: DeferredHandle,
                 options?: { wait?: number; signal?: AbortSignal }): AssistantMessageEventStream;

  /** Best effort; providers without cancellation omit it. */
  cancelDeferred?(model: Model<Api>, handle: DeferredHandle): Promise<void>;
}
```

延迟助手消息携带句柄而不是内容：投影到提供商上下文时不产生任何消息，默认 `toProviderMessages` 会将它们丢弃。

## 17. 分叉与子智能体

会话仓库只提供一种复制原语：

```ts
type ForkOptions =
  | { scope?: "branch"; entryId?: string; position?: "before" | "at" }  // one path, root to fork point
  | { scope: "tree" };                                                  // all entries, every branch

repo.fork(source, options & { id?, parentSessionId? }): Promise<Session>;
repo.create({ id?, parentSessionId? }): Promise<Session>;
```

- 只复制条目，不复制记录和队列。分叉后的会话从空闲状态开始，各 lane 都没有未结束操作。
- Lane：`scope: "branch"` 时，新会话只有 `main`，并位于分叉点；`scope: "tree"` 时仍待定，当前提议是原样复制全部 lane。
- 全局事实：`scope: "tree"` 复制全部；`scope: "branch"` 始终复制名称，只复制目标条目已被复制的标签。
- 分叉点可以是任意消息条目。即使复制末端处于工具批次中间，也仍可提示：pi-ai 的 `transformMessages` 会在构建请求时为孤立工具调用插入合成空结果。
- 源会话不受影响；运行中执行复制时，只读取已提交前缀。
- 关联关系使用 `parentSessionId`。`fork()` 自动设置，也可以在 `create()` 中显式设置；它是子智能体父子跟踪和导出包的基础。
- 子智能体工具可以根据调用确定性地推导子会话 ID（`f(parentSessionId, toolCallId)`）。安全重放会重新连接到同一子会话，而不会再创建一个副本；即使崩溃吞掉工具结果，子会话仍可从父会话发现。
- 策略重申：需要与频道共享历史的平台线程应使用同一会话的 lane；需要隔离时才使用分叉，例如子智能体、导出和克隆。若不需要隔离，子智能体也可以在父会话的某个 lane 上运行。

## 18. 遥测

这是独立于事件（公开观察）和钩子（控制）的进程内诊断通道。它与厂商无关：Pi 发出结构化 span 事件，订阅者把它们转换为 OTel、日志或指标。核心包不导入 OTel 或 Node 专用 API。机制和适配器见 `packages/agent/docs/observability.md`；其中的事件名称由本文词汇取代。

Span 树与执行模型一致。每个 span 携带 `lane`，并带上公开事件使用的 ID（`runId`、`stepId`、`toolCallId`），因此链路、事件和记录无需转换即可关联：

```text
pi.harness.run           runId, lane, recovery
├─ pi.harness.step        stepId
│  ├─ pi.harness.task      task, attempt
│  │  └─ pi.ai.request      physical provider request(s)
│  └─ pi.harness.tool      toolName, toolCallId, replay
├─ pi.harness.checkpoint
└─ pi.harness.hook         hook type

pi.harness.compaction    manual operation; auto nests under its run
pi.harness.navigation
pi.harness.resume
pi.session.append        entry/record type, seq
```

安全要求：默认载荷只包含标识符、计数、时长、停止原因和状态码，绝不包含提示词、补全、工具参数、工具输出或请求头。内容采集只能通过订阅者配置中的脱敏钩子显式启用。订阅者始终被动：自身错误会被吞掉；导出、采样和清洗由订阅者负责。

## 19. 开放问题

1. **按 lane 注册钩子和事件。** 目前注册行为是 Harness 全局的，每个载荷携带 `lane`，处理器自行过滤。是否还需要 `lane.hooks.on(...)` 形式的作用域交付，例如只针对某个 Slack 线程的 `before_tool` 策略？全局加 lane 更通用，但会让每个有作用域的消费者重复过滤。
2. **记录与复制。** Lane 操作日志是没有父链接的扁平序列，因为一个 lane 只有一个写者，顺序就等于因果关系。复制或合并已经分叉的会话副本需要显式因果关系——父链接或等价机制。该能力不在范围内（第 1 节），这里记录下来，明确扁平编码是一项有意识的取舍。
3. **分叉与 lane。** `scope: "tree"` 时如何处理 lane 仍待定（第 17 节）。

## 20. 测试策略

待全文端到端评审完成后补充。已确定的原则：内存后端是参考实现；等价性测试针对三个后端运行；崩溃位置测试遵循第 6 节轨迹。

## 21. 实现顺序

待全文端到端评审完成后补充。

## 22. 必读材料

全新的实现会话应按以下顺序阅读。本文档优先于任何旧设计；`harness.md` 是本设计的 v1 版本，与本文冲突时不得继续沿用。

1. `packages/agent/docs/harness-v2.md`——本文档。
2. `packages/agent/src/agent-loop.ts`——需要拆分成第 14 节所述基础构件的循环。
3. `packages/agent/src/agent.ts`——队列、续接、中止和结清语义，应在精神上保留。
4. `packages/agent/src/harness/agent-harness.ts`——将被替换的 Harness。
5. `packages/agent/src/harness/types.ts`——当前条目联合和存储契约。
6. `packages/agent/src/harness/session/session.ts`——上下文构建、投影器和条目创建。
7. `packages/agent/src/harness/session/jsonl-storage.ts`——v3 格式与重载。
8. `packages/agent/src/harness/session/memory-storage.ts`——内存等价实现。
9. `packages/agent/src/harness/messages.ts`——消息转换（`toProviderMessages` 默认实现）。
10. `packages/agent/src/harness/compaction/compaction.ts`——压缩准备与拆分轮次摘要。
11. `packages/ai/src/utils/transform-messages.ts`——孤立工具调用修复。
12. `packages/coding-agent/src/core/agent-session.ts`——应在精神上保留的旧行为。
13. `packages/coding-agent/src/core/extensions/runner.ts`——旧扩展的错误隔离语义。
14. `packages/storage/sqlite-node/src/sqlite/storage/index.ts`——当前引擎的事务、序号和分支物化。
15. `packages/storage/sqlite-node/src/sqlite/storage/branch-entries.ts`——需要泛化的分支缓存。
16. `packages/storage/sqlite-node/src/sqlite/repo.ts`——创建、打开和分叉。
17. `packages/coding-agent/docs/session-format.md`——v3 JSONL 兼容目标。
