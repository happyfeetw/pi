# 持久化 AgentHarness 设计（generator 方案）

> **方案说明。** 本文与 `harness-v2-effects.zh-CN.md` 是针对同一目标的两份候选设计。二者的第一、二部分逐字相同，区别只在第三部分：本文把控制流反转为同步 generator（生成器）状态机；effects 方案保留直线式 async 过程，并通过受门控的 effect（副作用）边界获得确定性单步执行能力。请把两者放在一起评估；最终只会实现其中一个。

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
- **确定性单步执行。** 每个 effect——持久写入、提供商请求、工具执行、钩子和计时器——都经过一个注入的边界。在 `drive: "manual"` 模式下，Harness 会停在每个 effect 之前，由测试逐次驱动：可以停在任意边界、注入输入，或关闭后重新打开来模拟崩溃。生产与测试运行的是同一套过程；drive 模式只控制边界（第 15 节）。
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

每个会话都有 `main` lane。应用可以用名称和锚点条目创建其他 lane。Lane 名称是永久的应用键，例如 Slack 线程 ID 或邮件线程 ID。UI 不需要抽象地列出 lane；平台自身的线程列表已经承担了这个角色。

Lane 拥有：

- **叶节点。** 新条目串接到这里，并推动它向前；导航会让它跳到其他位置。
- **操作日志。** 同时最多一个未结束操作。忙碌 lane 收到第二个操作时会拒绝；其他 lane 不受影响。
- **队列。** 引导消息、后续消息和下一次运行消息都以某个 lane 为目标。
- **配置视图。** 模型、思考级别和活动工具都由该 lane 叶节点之前路径中的条目决定。两个 lane 可以使用不同模型，互不知情。工具实现、资源和流选项是 Harness 全局的；只有工具启用状态按 lane 保存。

规则：

- 多个 lane 并行运行操作。Harness 仍然是单写者；不同 lane 的记录和条目会在共享序号中交错。
- 创建 lane 不复制任何内容。Lane 不能删除或重命名。
- 同一 lane 上依赖状态的变更通过该 lane 的 mutation line（变更串行线）线性化：校验、至多一次持久写入和内存更新必须在下一次变更开始前完成（第 15 节）。提供商、工具、钩子和重试工作绝不占用 mutation line。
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

包含工具调用的步骤会强制进入下一步骤，让模型看到工具结果；但有一个例外：如果一个批次的每个最终工具结果都持久化了 `terminate: true`，就会抑制自动工具续接，不过 steer 或 follow-up 输入仍可启动下一步骤。只有工具续接和引导消息都处理完之后，才会消费后续消息。检查点发现没有任何待处理内容时，运行结束。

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
- **Abort（中止）**会持久记录取消，向运行中的副作用发信号，然后返回。随后执行对账：未解决的工具调用获得合成结果，转录获得一条结束助手消息。自动 drive 在后台运行对账；手动 drive 则让它停在下一个 action（动作）之前。

### 恢复执行

恢复执行会继续已有的未结束操作，绝不创建新操作。入口取决于日志停在哪里：重试未结束任务、兑换延迟句柄、对未完成工具批次进行对账，或从下一检查点继续。崩溃前已接受的排队消息和延迟写入仍处于待处理状态，并按正常规则应用。

# 第二部分——执行如何记录

第二部分与具体后端无关，定义 lane 要写哪些记录、何时写入，以及恢复流程如何读回。第三部分再把这些概念映射到 API 和存储。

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
        /** Normalized caller input after skill/template expansion, before
            before_run. Kept for SuspendedOperation and before_resume. */
        originalPrompt: AgentMessage[];
        /** Captured nextRun items, then the prompt, then before_run
            injections. Full payloads, provisioned ids. Capture happens in
            the acceptance mutation (section 15): items present when it runs
            belong to this run; later items belong to the next. */
        initialMessages: ProvisionedEntry[];
        /** Present only when a hook overrode the system prompt; fixed for the
            whole run. Absent: the systemPrompt callback runs per request. */
        systemPromptOverride?: string;
        /** Opaque state keyed by stable hook registration id. Each
            before_resume handler receives only the value under its id. */
        resumeData?: Record<string, JsonValue>;
      }
    | {
        kind: "compaction";
        customInstructions?: string;
        resultEntryId: string;          // provisioned compaction entry
      }
    | {
        kind: "navigation";
        targetId: string | null;        // destination entry; null = root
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
  /** Required exactly for compaction tasks. Persists why the summary is
      being generated so resume re-enters the same structural work without
      re-deriving context pressure. */
  compactionReason?: "manual" | "threshold" | "overflow";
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

// Durable retraction of a pending queue item, before consumption. Without
// this record a crash would resurrect the item: recovery treats a
// queue_enqueued without its entry as pending.
interface QueueCancelled extends RecordBase {
  type: "queue_cancelled";
  runId?: string;                      // matches the queue_enqueued it kills
  entryId: string;                     // the enqueued target's provisioned id
}

// Deferred-write acceptance: an entry or configuration change requested
// while a step was in flight. Applied at the next checkpoint.
interface WriteDeferred extends RecordBase {
  type: "write_deferred";
  runId: string;
  target: ProvisionedEntry;
}

type LaneRecord = OperationStarted | AbortRequested | OperationFinished
  | TaskAttempt | ToolStarted | QueueEnqueued | QueueCancelled | WriteDeferred;

type NewRecord<T extends LaneRecord = LaneRecord> =
  T extends LaneRecord ? Omit<T, "seq" | "timestamp"> : never;
```

被阻止或无效的工具调用不会写入 `tool_started`。外部副作用尚未开始，因此无需意图记录：阻止决定会以 `isError: true` 的工具结果条目持久化，内容中包含阻止原因。若在该条目写入前崩溃，丢失的只是这次判断；恢复时，由于既没有 `tool_started` 也没有结果，会再次运行 `before_tool` 并重新判断。

工具步骤无需单独的结果记录。工具结果条目就是完整的持久结果，其中也包含批次控制决定：工具结果条目会持久化 `terminate`（第 12 节）。如果工具执行后、结果条目写入前崩溃，则遵循第 6 节的重放策略；重新完成结果时会再次运行 `after_tool`，这正是第 1 节非目标明确允许的行为。

### 有效性

出现以下任一情况时，恢复流程会把 lane 的日志判定为损坏：

- 同时存在多个未结束操作；
- 记录引用不存在的操作，或出现在该操作结束之后；
- 同一任务内的尝试编号不连续；
- 压缩任务尝试缺少 `compactionReason`，或者其他任务类型却带有该字段；
- 某次运行已经写入 `abort_requested` 后，又出现该运行的 steer 或 follow-up `queue_enqueued`；
- `queue_cancelled` 指向没有对应 `queue_enqueued` 的 ID，或目标条目已经存在；
- 两条 `tool_started` 记录使用相同的调用标识；
- 已存在的预分配 ID 对应不同内容。

## 6. 各类动作写入什么

下面以存储层轨迹展示。所有轨迹只包含一个 lane。图例：

```text
E   entry appended to the tree (chained to the lane's leaf)
R   record appended to the lane's operation log
L   lane pointer move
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

若在退避期间崩溃，恢复时会看到已使用两次尝试，`resume()` 从第 3 次开始。计数永远不会清零。低于上限的可重试错误不会追加为条目。尝试耗尽或遇到不可重试的终态错误时，先追加包含错误的助手消息，再写入结果为 `failed` 的 `operation_finished`：

```text
E   assistant message                 stop reason error; the failure is durable
X   crash                             operation still open
R   operation_finished                recovery writes failed — never completed
```

错误条目是终态失败标记。恢复流程发现它后，会排空已接受的写入和排队输入；除非消费 steer 或 follow-up 输入后启动了新工作，否则会以 failed 关闭运行（第 7 节）。如果某次运行最新的自有消息是任务生成的错误，恢复流程绝不能把该运行判为 completed。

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

排队项在被消费前可以持久撤回：

```text
R   queue_enqueued                    steer, full payload, provisioned id
    cancelQueued(entryId)             caller resolves here
R   queue_cancelled                   the entry will never be appended
```

若崩溃发生在两条记录之间，该项仍待处理，取消 Promise 也尚未完成。取消与消费都是 lane mutation line 上的作业，因此只可能出现 `[cancel, consume]` 与 `[consume, cancel]` 两种历史（第 15 节）。

### 结束边界上的输入

同一 lane 的决定只有一个顺序：lane mutation line（第 15 节）。最终待处理工作检查与终态追加属于同一个 `tryFinishRun` 变更，因此并发 steer 只有两种历史：

```text
steer first                         finish first
R   queue_enqueued                  R   operation_finished
    tryFinishRun → continue             steer() → no_active_run
E   user message
... run continues
R   operation_finished
```

延迟写入与 abort 也采用相同排序。finish 前接受的延迟写入必须先应用，运行才能关闭；finish 后接受的写入会看到空闲 lane，并直接追加。finish 前的 `abort_requested` 选择中止对账；finish 后调用 abort 返回 `no_active_operation`。不存在第三种历史，这就是完整机制。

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
R   operation_started                 kind navigation; target, provisioned summary id, label
H   before_navigation                 may decline or supply the summary
R   task_attempt                      task branch_summary — skipped if hook supplied
    summary text generated            in memory only
L   lane move → target                one storage write; the commit point
E   branch summary entry              appends chain to the lane's leaf — now the target,
                                      so the summary lands on the target branch
G   label                             from the intent; latest-wins, idempotent
R   operation_finished                completed
```

先提交移动，后续每次写入都从持久状态继续串接。整个设计不存在多对象原子写入。接受阶段会拒绝 `target === sourceLeafId`，因此“移动是否已经发生”始终可以判断：当且仅当 lane 的叶节点等于 `intent.targetId` 时，移动已经提交。各崩溃位置如下：

| 崩溃发生在 | 恢复时看到 | 处理动作 |
|---|---|---|
| `operation_started` 之后 | 叶节点仍在 `sourceLeafId` | 重跑钩子或摘要任务，然后移动 |
| 摘要生成之后 | 摘要文本没有任何持久痕迹 | 在同一尝试上限内重新生成 |
| lane 移动之后 | 叶节点位于 `intent.targetId` | 若 `summaryEntryId` 尚不存在，则追加摘要 |
| 摘要条目之后 | 条目已存在 | 设置标签并结束 |
| 标签之后 | 事实已设置（幂等） | 结束 |

从移动到 `operation_finished` 之间，读取方会看到 lane 已位于目标位置，但导航操作仍未结束；这是可恢复状态，不是无效状态。由于每个 lane 本来就只允许一个操作，此时该 lane 不会运行其他工作。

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

在存储中，挂起 lane 与崩溃 lane 无法区分：都有一个未结束操作，最新条目都是尚无后继的延迟助手消息。恢复时会把它列为挂起；`resume()` 检查句柄。兑换不写意图记录：它没有启动新的模型工作，而已经提交的后继条目会阻止再次取回。

每次 `resume()` 只执行一次 fetch。结果有三类：

- **pending**——提供商再次返回停止原因 `deferred`。不写入任何内容，lane 再次挂起；轮询频率由应用决定。
- **ready**——返回普通助手消息。追加为后继后，运行正常继续。
- **terminal**——提供商返回停止原因 `error`（过期、未知或已消费），或者 fetch 自身 reject；Harness 会把 reject 转成同样的错误消息形式。消息持久化后，运行以 failed 结束。兑换失败绝不会自动发起替代请求；已经为本次运行接受的 steer 或 follow-up 输入仍可启动后续步骤。

对挂起 lane 调用 `abort()` 时，会写 `abort_requested`，尽力取消提供商句柄，然后完成正常对账，并写入结果为 `aborted` 的 `operation_finished`。延迟消息仍保留在转录中。

延迟助手消息只携带句柄，不携带内容；投影到提供商上下文时不产生任何内容。

## 7. 恢复

### 还原

打开一个会话时，会分别还原每个 lane。还原只读取数据，绝不追加内容或启动副作用。

每个 lane 只回答一个问题：操作日志中是否存在没有匹配 `operation_finished` 的 `operation_started`？若没有，lane 为空闲，只剩待处理的 next-run 队列项。Next-run 消息可以随时入队，但只有运行类型的操作被接受时才会消费；压缩和导航不会消费它们。因此，待处理项就是该 lane 最近一次运行类型 `operation_started` 之后、预分配条目尚不存在且没有被 `queue_cancelled` 撤回的 `queue_enqueued`；更早的记录不可能仍然待处理。运行已经捕获的项会列在其意图的 `initialMessages` 中，因此“已捕获但尚未追加”的项由该运行的恢复流程补完，绝不会再提供给下一次运行。若存在未结束操作，lane 会恢复为挂起，其状态只需两次有界读取即可归并：

1. **该 lane 自 `operation_started` 以来的记录。** 上一个操作结束之前的历史完全无关。
2. **该 lane 自己的条目。** 从叶节点沿父链回溯到操作锚点 `sourceLeafId`；这些正是该操作追加的条目。

两次读取都只受当前未结束操作大小限制，与会话总长度及其他 lane 的活动量无关。

### 归并结果

根据这两组读取，可以得到 lane 状态：

- **正在中止**——存在 `abort_requested`；
- **已使用尝试次数**——位于该 lane 最新自有条目之后的 `task_attempt` 记录；一个条目落盘就结束当前任务，之前的尝试都属于已完成工作；
- **工具批次**——最新一条带工具调用的助手条目，并逐项匹配 `tool_started` 记录和结果条目（第 6 节崩溃位置表）。助手停止原因会保留：`length` 表示批次被截断，恢复时绝不执行。结果条目持久化的 `terminate` 值决定已完成批次是否强制进入下一步骤；
- **延迟句柄**——最新自有条目是没有后继的延迟助手消息；
- **待处理队列项**——预分配条目尚不存在的 `queue_enqueued`，但排除被 `queue_cancelled` 撤回的项，以及被本次运行 `abort_requested` 杀死的 steer/follow-up 项；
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
- 终态失败——最新自有消息是任务生成的助手错误（放弃条目、不可重试的请求错误或失败的兑换，而不是任意延迟写入消息）→ 应用已接受写入并消费排队的对话输入；如果没有消费输入启动新工作，则追加结果为 failed 的 `operation_finished`。恢复绝不会把这种运行判为 completed；
- 未完成任务 → 在消费新的检查点输入前恢复同一任务；若尚未达到上限则开始下一次尝试，否则令操作失败。压缩任务使用记录中的 `compactionReason` 恢复；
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
  navigateTree(targetId: string | null, options?: NavigateOptions): Promise<NavigationResult>;
  resume(): Promise<ResumeResult>;       // continue this lane's open operation
  abort(): Promise<AbortResult>;         // durable on resolve; reconciliation runs in background

  // Queues. Durable on resolve (queue_enqueued record); the returned
  // entryId identifies the item until consumption. steer/followUp require
  // an active run; nextRun and cancelQueued work anytime.
  steer(text: string, images?: ImageContent[]): Promise<QueueResult>;
  steer(message: AgentMessage): Promise<QueueResult>;
  followUp(text: string, images?: ImageContent[]): Promise<QueueResult>;
  followUp(message: AgentMessage): Promise<QueueResult>;
  nextRun(text: string, images?: ImageContent[]): Promise<QueueResult>;
  nextRun(message: AgentMessage): Promise<QueueResult>;
  /** Durably retract a pending queue item (queue_cancelled record). */
  cancelQueued(entryId: string): Promise<CancelQueuedResult>;

  waitForIdle(): Promise<void>;
  runWhenIdle(callback: () => void | Promise<void>): Promise<void>;   // runtime-only

  // Manual drive controls. Section 15 defines their exact behavior; they
  // are usable only with AgentHarnessOptions.drive === "manual".
  peekAction(): Promise<ActionInfo | undefined>;
  executeAction(): Promise<ActionInfo | undefined>;
  runToCompletion(): Promise<void>;

  // Persisted configuration — entries on the path behind this lane's leaf,
  // resolved by point queries. Setters resolve on durable acceptance;
  // mid-step they become deferred writes on this lane.
  getModel(): Promise<Model>;                 setModel(model: Model): Promise<void>;
  getThinkingLevel(): Promise<ThinkingLevel>; setThinkingLevel(level: ThinkingLevel): Promise<void>;
  getActiveTools(): Promise<string[]>;        setActiveTools(names: string[]): Promise<void>;

  /** This lane's view of the tree: reads default to this lane's leaf;
      appends defer while a run is open and otherwise chain to the leaf
      (section 12). */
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

  // Lane management. Names are permanent application keys
  // ("slack:1719432.0021"). Handles are stateless facades bound to the
  // name: any number may exist, all equivalent; identity is the name,
  // never the object. Lanes are not deleted or renamed.
  lane(name: string): Promise<AgentLane | undefined>;    // lookup, never creates
  createLane(name: string, at: string | null): Promise<LaneResult>;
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
  /** automatic: operation methods drive their procedures to completion.
      manual: the operation's effects park at the gate; peekAction() /
      executeAction() / runToCompletion() drive them. Deterministic tests
      and debuggers. Section 15. */
  drive?: "automatic" | "manual";       // default automatic

  // Projection
  /** AgentMessage → provider messages, before each request. Default handles
      bash executions, custom messages, summaries; validates at acceptance
      that queued/prompted messages convert to user messages. */
  toProviderMessages?: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
  /** Custom entry → context messages, at context build. Entries without a
      projector never enter provider context. */
  entryProjectors?: Record<string, EntryProjector>;

  // Telemetry. The default context is a no-op. Section 18.
  context?: ExecutionContext;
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

type QueueResult = { ok: true; entryId: string } | Failure;

type CancelQueuedResult =
  | { ok: true }                                            // entry will never be appended
  | { ok: false; outcome: "already_consumed" | "already_cleared" }
  | Failure;                                                // unknown id: rejected

type ResumeResult =
  | ({ kind: "run" } & RunResult)
  | ({ kind: "compaction" } & CompactionResult)
  | ({ kind: "navigation" } & NavigationResult);
```

拒绝代码包括：`busy`（当前 lane 正忙）、`no_active_run`、`no_active_operation`、`nothing_to_resume`、`missing_identities`、`invalid_message`、`unknown_skill`、`unknown_template`、`unknown_target`、`unknown_queue_item`、`unknown_lane`、`lane_exists`、`invalid_lane`、`nothing_to_compact`、`closed` 和 `faulted`。

`cancelQueued` 的结果对应 mutation line 上可能出现的历史：`already_consumed` 表示条目已经存在，模型已经看到或将会看到它；`already_cleared` 表示 abort 已排空该项，或更早的 cancel 已经获胜。

`finalMessage` 是本次运行中最新一条可投影为助手消息的条目，`finalEntryId` 是该条目的 ID。`leafId` 是操作结束时 lane 的叶节点，它为分支查询提供无竞态锚点（`findEntriesOnBranch({ start: leafId })`）。如果最终助手消息之后还应用了延迟写入，两者会不同。结果中不重复完整转录；转录保存在会话里，并已通过事件交付。

### 挂起操作

```ts
interface SuspendedOperation {
  lane: string;
  kind: "run" | "compaction" | "navigation";
  id: string;
  startedAt: number;                             // Unix ms, from the operation_started record
  reason: "crash" | "deferred";
  prompt?: AgentMessage[];                       // runs: normalized original prompt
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
interface QueuedItem {
  entryId: string;                     // correlates with QueueResult and cancelQueued
  message: AgentMessage;
}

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

  queues: { steer: QueuedItem[]; followUp: QueuedItem[]; nextRun: QueuedItem[] };
  pendingWrites: { id: string; entry: ProvisionedEntry }[];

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
- Lane watcher 接收第 10 节属于本 lane 的事件，以及 `fault` 等 Harness 全局事件。`watchSession()` 和 `events.on(type, listener)` 接收全部事件；`events.on` 只提供实时事件，没有快照和缓冲。
- 各 watcher 相互独立，各自拥有缓冲区和 `start()` 门槛。

## 10. 事件

事件是一条扁平流。`events.on(type, listener)` 接收全部事件；lane watcher 只接收本 lane 的事件（第 9 节）。

保证：

- 被动。监听器抛出的错误会被捕获，并通过 `handler_error` 事件和遥测报告，绝不影响执行。处理 `handler_error` 的监听器再次抛错时，只进入遥测，不再发事件。
- 有序。Watcher 和 `events.on` 的交付顺序都与进程顺序一致。并发 lane 的被动事件不保证按 `seq` 交付；需要持久顺序的消费者应使用 `getLog()`。
- 不持久化、不重放。重新连接时重新调用 `watch()`。
- 报告持久事实的事件只会在该事实提交后发出；事件宣布的内容已经可以查询。
- 事件报告钩子转换后的最终值。
- 载荷可 JSON 序列化且不含秘密，服务器可以原样代理。模型、工具等活动对象只按名称引用，不嵌入载荷。
- Lane 范围事件携带 `lane: string`（下文省略）；`fault` 等 Harness 全局事件不携带。操作范围事件带 `runId`，步骤范围事件带 `stepId`；恢复产生的工作还带 `recovery: true`。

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
{ type: "tool_end";    runId; stepId; toolCallId; toolName; result; isError; terminate }

// Tree, queues, facts
{ type: "entry_added";   entry: Entry }              // non-message entries
{ type: "write_pending"; runId; entryId; entry }     // deferred write accepted; entry_added
                                                     // or message_end follows with the same id
{ type: "queue_update";  steer: QueuedItem[]; followUp: QueuedItem[]; nextRun: QueuedItem[] }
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

钩子是需要等待完成的拦截点。注册方式与事件一致，并可提供稳定的注册 ID：

```ts
const off = harness.hooks.on("before_tool", async (event) => {
  if (event.toolName === "bash") return { block: { reason: "not allowed" } };
});

harness.hooks.on("before_run", async () => ({
  resumeData: { version: 1 },
}), { id: "extension.example" });
```

全部钩子采用统一语义：

- 钩子在 Harness 级注册，每个钩子事件都携带 `lane`（下文省略）。处理器可据此限定作用域。是否需要按 lane 注册，留作第 19 节的开放问题。
- `before_run` 与 `before_resume` 的注册必须有稳定 `id`。同一钩子名称内 ID 唯一，重复注册会同步拒绝。扩展在重启前后为两个钩子使用相同 ID；runner 把每个 `before_run` 处理器的 `resumeData` 存在其 ID 下，并只把同一 ID 对应的值交给 `before_resume`。
- `before_run` 在 caller prompt（调用方提示词）经过规范化之后、lane mutation line 之外、接受之前运行。它看不到已经捕获的 nextRun 项；接受变更会在之后捕获这些项（第 15 节）。如果接受被拒绝，例如 lane 正忙，则丢弃钩子输出。
- 处理器按注册顺序串行运行。每个转换处理器都看到前一个处理器的输出；返回的 `messages` 依次追加，返回的 `systemPrompt` 替换当前值。
- 处理器抛错不会使运行失败：该处理器被跳过，通过 `handler_error` 报告，然后继续执行剩余处理器。唯一例外是 `before_tool`，它会以关闭方式失败——处理器抛错会阻止工具。不能因为策略处理器损坏，就放行它本来可能阻止的工具。
- 进入持久状态的钩子结果必须先持久化再继续执行：`before_run` 的输出写入 `operation_started` 记录，`before_tool` 的有效参数写入 `tool_started` 记录。
- 事件只报告钩子转换后的最终值，观察者不会看到转换前状态。

### 目录

```ts
// Run boundaries ------------------------------------------------------

// Once per run, before acceptance. Not re-run on retry or resume; its
// output is persisted in the operation_started record.
before_run: {
  event:  { prompt: AgentMessage[]; systemPrompt: string; resources };
  result: {
    messages?: AgentMessage[];       // persisted as entries after the prompt
    systemPrompt?: string;           // persisted override, fixed for the run
    resumeData?: JsonValue;          // stored under this handler's registration id
  } | undefined;
}

// On resume(), before any effect. Rebuilds process-local extension state.
// Must be idempotent: a crash can rerun it. Cannot rewrite the prompt.
before_resume: {
  event:
    | { runId; kind: "run"; prepared: { prompt: AgentMessage[]; systemPromptOverride? };
        resumeData?: JsonValue }
    | { runId; kind: "compaction" | "navigation"; resumeData?: JsonValue };
  result: void;
}

// At a normal finish boundary: no tool continuation, no queued messages.
// Returned follow-ups continue the same run; the runner commits them
// conditionally — an abort that wins while the hook runs drops the
// follow-up (section 15). Does not run for abort, terminal failure, or
// exhausted auto-compaction. May fire again after a crash at the same
// boundary; handlers that must not double-fire keep their own durable
// marker.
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
// live and on resume alike. Not re-run when the result entry exists or a
// task_attempt already durably selected generated-summary work.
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
| `before_compaction`、`before_navigation` | 每个操作 | 否 | 结果条目或生成摘要的 `task_attempt` 已存在时不执行 |
| `before_run_end` | 每个正常结束边界 | — | 恢复再次到达该边界时执行，可能重复；abort、终态失败或自动压缩耗尽时绝不执行 |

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
interface CompactionEntry        extends EntryBase { type: "compaction"; summary: string;
                                                     retainedTail: AgentMessage[];
                                                     tokensBefore: number; details?; usage? }
interface BranchSummaryEntry     extends EntryBase { type: "branch_summary"; fromId: string; summary: string;
                                                     details?; usage? }
interface CustomEntry            extends EntryBase { type: "custom"; customType: string; data? }

type Entry = MessageEntry | ModelChangeEntry | ThinkingLevelEntry | ActiveToolsEntry
           | CompactionEntry | BranchSummaryEntry | CustomEntry;
```

v4 工具结果 `MessageEntry` 还会在 `message` 旁持久化最终批次控制决定 `terminate?: true`。它是第 7 节归并流程使用的编排状态，绝不进入模型上下文；投影为提供商消息时忽略它。工具 API 层的 `AgentToolResult.terminate` 已存在，但 `ToolResultMessage` 不携带该字段，因此 entry 字段就是持久形式。

每个 v4 压缩条目——无论由模型生成还是钩子提供——都保存完整 `retainedTail`；空尾部写作 `[]`，不能省略。压缩条目是自包含检查点，构建上下文时绝不再向它之前读取。

v3 文件还包含 `custom_message`、`label`、`session_info` 和 `leaf` 条目，以及使用 `firstKeptEntryId` 的旧压缩条目。加载时先规范化，再暴露 v4 树：

- `custom_message` 变成自定义智能体消息。
- `label` 和 `session_info` 变成全局事实（按文件位置取最新值）并从逻辑树消失；标签指向最近一个保留的父条目。
- `leaf` 条目消失；`main` 的叶节点先通过最后一个 `leaf` 条目解析，如果目标被丢弃，再落到最近保留的祖先。
- 被丢弃条目的每个保留子条目都重新挂到该条目最近的保留祖先。
- 旧压缩条目在自身分支上解析 `firstKeptEntryId`，并把该范围物化为 `retainedTail`。v4 既不暴露也不持久化 `firstKeptEntryId`。
- v3 条目使用 ISO 字符串时间戳，加载时转成 Unix 毫秒。

只读打开不会修改物理 v3 文件；第一次 v4 写入时才持久化规范化形式（第 13 节）。

### SessionTree

`SessionTree` 是面向树的契约。每个 lane 暴露一个视图（`lane.session`）；`Session` 本身则为 `main` 实现这套接口。读取始终直接通过。Lane 视图上的写入进入该 lane 的 mutation line：运行处于打开状态（包括挂起和取消）时变成持久延迟写入；压缩或导航期间等待操作结束；lane 空闲时直接追加。没有附着 Harness 的独立 `Session` 上，写入立即应用。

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
- 构建上下文时，会从分支扫描到最新压缩，再经过 `entryProjectors` 和 `toProviderMessages` 投影。投影顺序是压缩摘要、物化的 `retainedTail`、压缩之后的条目；绝不读取压缩之前的内容。
- `SessionTree` 没有导航方法；移动 lane 应调用 lane 上的 `navigateTree()`。

读取一致性：finder 和 `getEntry` 只返回已提交条目。延迟写入在应用之前不在树中，因此处理器追加后立即查询，看不到自己的写入。快照会显示待处理写入，并可通过预分配 ID 关联。

### Session

`Session` 增加 lane 接口和记录日志。它可以不依赖 Harness 独立使用。生产环境由 Harness 写记录；恢复 fixture（夹具）和 Tier A 测试也通过同一 API 预填记录。Lane、条目和事实都属于 Session 层。

```ts
class Session implements SessionTree {          // bound to "main"
  constructor(storage: SessionStorage, options?: { idGenerator?: IdGenerator });
  /** Process-local id provisioning used by Session and harness. Default
      UUIDv7; tests inject a deterministic generator. Sync by design. */
  readonly idGenerator: IdGenerator;

  /** SessionTree bound to a lane: reads default to its leaf, appends chain
      to it and advance it. The only write-binding mechanism; no SessionTree
      method takes a lane parameter. view("main") behaves like the Session. */
  view(lane: string): SessionTree;

  // Lanes — permanent named pointers. Durable via storage (section 13).
  getLanes(): Promise<{ lane: string; leafId: string | null }[]>;
  createLane(lane: string, at: string | null): Promise<void>;   // rejects existing names
  moveLane(lane: string, to: string | null): Promise<void>;

  /** Low-level provisioned append for the harness, recovery, and test
      fixtures. Bypasses the SessionTree deferral policy; a harness caller
      already holds the lane mutation line. */
  appendEntry<T extends Entry>(entry: ProvisionedEntry<T>, lane: string): Promise<T>;

  // Records — harness and recovery only.
  appendRecord(record: NewRecord): Promise<LaneRecord>;
  findRecords(query?: { lane?: string; type?: LaneRecord["type"]; runId?: string;
                        afterSeq?: number; order?; limit? }): Promise<Record[]>;
  /** Full chronological view: entries, records, facts, lane moves,
      merged by seq. Debugging and tests. */
  getLog(options?: { afterSeq?: number; limit?: number }): Promise<LogItem[]>;
}

interface IdGenerator { next(): string; }
```

旧 `getStorage()` 逃生舱被删除。全部写入都经过 `Session`，从而维持存储契约所依赖的单写者假设。

**所有权规则：** 应用把 `Session` 交给 `AgentHarness.create()` 后，在 `close()` 完成之前，只能通过 Harness 及其 lane 视图修改该会话。继续通过原独立引用并发写入属于调用方不受支持的误用；Harness 不为此增加任何协调机制。

## 13. 存储

### 契约

每个存储实例对应一个会话。Storage 负责持久化和查询；`Session` 负责校验与视图绑定。除了作为索引的列以外，Storage 不理解操作、队列和恢复，也不解释记录载荷。

```ts
interface SessionStorage {
  getMetadata(): Promise<SessionMetadata>;

  // Lanes
  getLanes(): Promise<{ lane: string; leafId: string | null }[]>;
  createLane(lane: string, at: string | null): Promise<void>;
  moveLane(lane: string, to: string | null): Promise<void>;

  /** Durable on resolve. Input carries no parentId, seq, or timestamp;
      storage assigns all three. parentId is the lane's current leaf; the
      entry becomes the lane's new leaf, in the same transaction. Callers
      cannot pass a stale parent because they never pass one. */
  appendEntry<T extends Entry>(entry: ProvisionedEntry<T>, lane: string): Promise<T>;
  appendRecord(record: NewRecord): Promise<LaneRecord>;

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
- Storage 会把会话全部 lane 的并发写入线性化，并在每次写入的原子提交内分配 `seq`；调用方从不读取、预留或递增序号。写入 Promise 按提交顺序完成。Lane mutation line（第 15 节）串行化决定，本条规则串行化其下方的写入；二者都不可缺少，也不能相互替代。
- 写入 Promise 完成时即已持久化，之后才发事件。
- `Session` 与 Harness 使用 `session.idGenerator` 预分配 ID；Storage 在追加时强制保证会话内唯一。
- 每个持久载荷都必须可 JSON 序列化。`Session` 在分发前校验，确保 Memory、JSONL 和 SQLite 接受相同的值；Memory 不能保留 JSONL 会拒绝的值。
- 读取返回不可变数据。
- 不提供条件写入。单写者加 lane mutation line 已让 compare-and-set（比较并交换）没有必要；Storage 只需普通追加和指针/事实更新。
- 每个会话只有一个写者，由服务层保证；SQLite 自身还会拒绝第二个写者。限制以会话为单位，不是以后端为单位：一个 SQLite 数据库可以承载多个会话，每个会话各有一个写者。
- 任意写入失败都会使 Harness 进入故障状态（第 4 节）。存储仍然是有效前缀。
- 全局事实和 lane 移动都保留完整历史，不覆写旧值；按 `seq` 取最新值。插入而非更新实现更便宜，而 lane 移动历史也可在未来作为 reflog 使用。

### 内存

使用普通数据结构：条目映射、记录列表、lane 映射、事实列表、一个序号计数器和一条会话级写入队列。追加先校验、克隆，在队列头部分配 `seq` 后提交；读取时克隆返回。它是参考实现，等价性测试会先对它运行。

### JSONL

每个会话一个文件：首行是头，随后按 `seq` 顺序每行一个 JSON 对象。每个逻辑变更恰好占一行；一行就是原子单位。

```text
{"kind":"header", "version":4, id, createdAt, cwd, parentSessionId?}
{"kind":"entry",  "lane":"main", id, parentId, type, timestamp, ...}
{"kind":"record", "lane":"main", id, runId?, type, timestamp, ...}
{"kind":"lane",   "lane":"slack:t1", "leafId":"e42"}        // create or move
{"kind":"fact",   "fact":"name",  "name":"Refactor auth"}
{"kind":"fact",   "fact":"label", "targetId":"e17", "label":"checkpoint"}
```

- 打开时把整个文件读入内存，全部查询都针对该状态执行。一条会话级追加队列串行化所有 lane 的写入，每次一行；队列分配 `seq`，队列顺序就是行顺序。本节每种存储变更都恰好是一行，整个设计不需要多行原子写入。
- 条目行上的 `lane` 是信封元数据：重放时用它推导每个 lane 的叶节点（最后一条 lane 条目行，除非之后有 `lane` 行覆盖）。解码后该字段消失；条目只暴露 `seq`，不暴露 lane。
- **尾部撕裂：** 最后一行格式错误时，视为追加中途崩溃，打开时截断；该写入从未得到确认，因此没有数据丢失。其他位置的格式错误都属于数据损坏，打开时拒绝。
- 持久性承诺以进程崩溃为边界，即追加调用完成。不承诺 fsync；未来若需要断电安全，必须作为显式能力提供。
- **v3 文件：** 只有条目，没有 `kind` 标记。读取转换见第 12 节；全部条目的 lane 都是 `main`，`main` 叶节点会通过最后一个 `leaf` 条目解析到最近保留祖先。第一次追加 v4 数据前，文件会用临时文件加 rename 方式重写一次 v4 头。这是兼容策略允许的唯一转换；只读打开绝不重写。

### SQLite

使用全新模式；现有开发中数据库直接丢弃。引擎设计沿用当前引擎，只是每个 lane 各有一个持久叶节点，而不是单个隐式活动叶节点。

```sql
session_sequences (session_id, next_seq)                    -- atomic seq allocator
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

**追加计划**——`appendEntry(entry, lane)` 在一个事务中完成。Storage 实例会先把写入排队，再打开事务；事务递增会话的序号行并使用返回值，因此并发 lane 调用不可能得到相同 `seq`，其 Promise 也按该顺序完成：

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

没有任何 lane 解析到的陈旧分支也会保留，与当前引擎一致。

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

工具声明恢复安全性；省略时等价于 `"never"`：

```ts
interface AgentTool {
  replay?: "never" | "safe";
  // existing fields
}
```

每次工具调用分为三个阶段并分别暴露，因为 Harness 需要在阶段之间插入写入，而恢复流程需要跳过阶段 1，直接执行阶段 2 和阶段 3：

```ts
type PreparedToolCall  = { kind: "prepared"; toolCall: AgentToolCall; tool: AgentTool; args: unknown };
type ImmediateOutcome  = { kind: "immediate"; result: AgentToolResult; isError: true };
                         // unknown tool, invalid args, blocked, aborted
type FinalizedToolCall = { toolCall: AgentToolCall; result: AgentToolResult; isError: boolean };

/** Phase 1 — clearance. Tool lookup, prepareArguments, schema validation,
    beforeToolCall (may replace args or block), validation of replacement
    args, abort checks. No effect starts here. */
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
  beforeToolCall?(call, args, signal): Promise<{
    args?: Record<string, unknown>;
    block?: { reason: string };
  } | undefined>;
  afterToolCall?(call, result, isError, signal): Promise<ToolResultPatch | undefined>;
  /** Between phases 1 and 2: the durability point. The harness writes its
      tool_started record here. Called in source order in both modes —
      preparation is always sequential. */
  onToolStart?(call: AgentToolCall, effectiveArgs: Record<string, unknown>): Promise<void>;
  /** After phase 3, before the result message is emitted; source order.
      The harness appends the result entry here, persisting the finalized
      terminate decision on it (section 12). */
  onToolResult?(message: ToolResultMessage, terminate: boolean): Promise<void>;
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

下列代码基于第 14 节的基础构件，规定 Harness 的行为。实时调用与恢复调用运行同一台 machine（状态机）：`prompt()` 在接受后启动 `operationMachine()`；`resume()` 在操作已经记录的前提下启动它。全部状态都按 lane 隔离，不同 lane 的 machine 可以并发，只有存储追加路径共享。

第三部分没有在第二部分之上增加新的持久语义，只增加两套机制：**状态机**通过 yield 的 action 让每个崩溃位置都可以单步执行；**lane mutation line** 则消除运行中 machine 与公开 lane 接口之间“先检查、后行动”的竞态。

### 设计

每个被接受的操作都会创建一次 machine 执行。Machine 是同步 generator（生成器），拥有控制流，并在每个 effect 边界 yield 一个 `MachineAction`。

1. 过程仍可从上到下阅读；每个边界就是发生位置上的一条 `yield` 表达式。
2. `peekAction()` 在执行前指出下一边界；`executeAction()` 只跨过该边界，再通过纯代码推进到下一边界或终态结果。
3. Generator 不执行 I/O；executor（执行器）实现 yield 的 action。生产与测试使用同一 machine 和同一 executor。
4. 预期控制流使用 yield 的结果和返回值；异常表示故障或不变量缺陷。
5. 恢复关键状态绝不能只存在于 generator 局部变量。恢复仅从记录和条目推导下一 action（第 7 节）。
6. Action 针对当前 `LaneState` 执行。外部输入赢得下述排序时，条件 action 可以不提交任何内容；machine 在下一次转换读取更新后的状态。

### Action

`MachineAction` 是判别联合，每个 effect 边界对应一个变体。该清单就是完整的崩溃位置目录：停在某个 action 前后，恰好对应第 6 节的一种 X 状态。读取、校验和 ID 分配都是纯 machine 计算，唯一例外是 `check_context`，因为 machine 不能读取存储来估算上下文大小。

```ts
type MachineAction =
  // Durable writes
  | { kind: "append_entry"; entry: ProvisionedEntry; ifExists?: "verify" }
  | { kind: "append_record"; record: NewRecord }
  | { kind: "move_lane"; to: string | null }
  | { kind: "set_fact"; fact: FactWrite }

  // Conditional commits — the mutation-line jobs (below)
  | { kind: "try_finish_run"; runId: string; outcome: "completed" | "failed"; error?: ErrorInfo }
  | { kind: "finish_operation"; runId: string;
      outcome: "completed" | "declined" | "failed" | "aborted"; error?: ErrorInfo }
  | { kind: "commit_follow_up"; runId: string; item: ProvisionedEntry }
  | { kind: "consume_queue_item"; runId: string; queue: "steer" | "followUp"; entryId: string }
  | { kind: "apply_pending_write"; runId: string; entryId: string }

  // Reads the machine cannot perform
  | { kind: "check_context" }                       // → { reason: "threshold" | "overflow" } | undefined

  // External effects
  | { kind: "stream_assistant"; task: "step" | "compaction" | "branch_summary";
      attempt: number; streamOptions?: StreamOptionsPatch }
  | { kind: "execute_tools"; calls: PreparedToolCall[]; mode: "sequential" | "parallel" }
  | { kind: "fetch_deferred"; handle: DeferredHandle }
  | { kind: "cancel_deferred"; handle: DeferredHandle }

  // Interception and time
  | { kind: "run_hook"; name: HookName; event: HookEvent }
  | { kind: "sleep"; delayMs: number };             // → "elapsed" | "aborted"
```

每种 action 都有唯一结果类型，controller（控制器）把结果送回 generator。结果类型不匹配属于 executor 缺陷，会使 Harness 故障。

`peekAction()` 与 `executeAction()` 返回可安全 JSON 序列化的 `ActionInfo` 投影。它与 effects 方案暴露的形状相同，只有两点差异：`execute_tools` 取代逐调用 `execute_tool`，因为第二阶段在一个 action 内并发运行，所以一个批次 action 携带 `toolCallIds`；此外还有 `check_context`。

Executor 语义：

- 带 `ifExists: "verify"` 的 `append_entry` 会跳过内容相同的既有条目；内容不同时故障，从而保证恢复重入安全。
- 条件提交执行下文定义的同一批 mutation-line 作业，结果报告哪种历史获胜。
- `before_run_end` 的 `run_hook` 本身也是条件 action：运行正在中止时跳过处理器并返回空；其他 hook action 无条件执行。
- `stream_assistant` 从 lane 路径构建上下文，应用前一个 `before_request` hook action 给出的 `streamOptions` 补丁，并通过第 14 节 `streamAssistant` 发起一次提供商请求；`transform_context`、`before_payload` 和 `after_response` 在其内部运行。摘要任务强制 `deferred: false`，结构操作得到延迟结果属于缺陷。它转发 `message_start`/`message_update`，并等 machine 提交条目后才发 `message_end`。
- `execute_tools` 针对每个已准备调用运行第 14 节第二阶段（`executeToolCall`），按模式并发或串行执行，并为每个调用按来源顺序返回 `{ kind: "settled"; result; isError } | { kind: "interrupted" }`；它绝不追加内容。
- Executor 把 reject 的 `fetch_deferred` 转成 `stopReason: "error"` 的助手消息；返回 pending 消息时，校验句柄与持久句柄一致（第 16 节）。`cancel_deferred` 只尽力执行，reject 进入遥测，action 仍正常返回。
- 持久写入的意外 reject 会使 Harness 故障（第 4 节）。

### 执行控制器

`OperationExecution` 持有 generator、当前尚未执行的 action 和 executor。它是唯一的 drive 抽象；automatic 与 manual 模式的差别只是谁调用它。

```ts
type Machine<R> = Generator<MachineAction, R, MachineActionResult>;

class OperationExecution<R> {
  readonly result: Promise<R>;
  private current: IteratorResult<MachineAction, R>;
  private driving = false;
  private stopped?: Error;

  constructor(
    private readonly machine: Machine<R>,
    private readonly execute: (action: MachineAction) => Promise<MachineActionResult>,
  ) {
    this.result = new Promise<R>((resolve, reject) => {
      this.resolve = resolve; this.reject = reject;
    });
    this.current = machine.next();
    if (this.current.done) this.resolve(this.current.value);
  }

  peek(): MachineAction | undefined {
    return this.current.done ? undefined : this.current.value;
  }

  /** Executes exactly the peeked action, never a later one. */
  async executeOne(): Promise<MachineAction | undefined> {
    if (this.current.done || this.stopped) return undefined;
    if (this.driving) throw new Error("Operation execution is already being driven");
    this.driving = true;
    try {
      const value = await this.execute(this.current.value);
      if (this.stopped) return undefined;            // close() landed during the action
      this.current = this.machine.next(value);
      if (this.current.done) this.resolve(this.current.value);
      return this.peek();
    } catch (error) {
      this.reject(error);
      throw error;
    } finally {
      this.driving = false;
    }
  }

  async runToCompletion(): Promise<void> {
    while (!this.current.done && !this.stopped) await this.executeOne();
  }

  /** close(): called after the in-flight action returns. The stop latch
      guarantees no further action starts — without it, an automatic driver
      could begin the next action between the check and the abandonment. */
  stop(error: Error): void {
    if (this.current.done || this.stopped) return;
    this.stopped = error;
    this.reject(error);
    // Never machine.return(): process loss runs no generator cleanup either.
  }
}
```

两种 drive 模式的操作方法完全相同，只有 driver 不同：

```ts
async function prompt(message: AgentMessage): Promise<RunResult> {
  const accepted = await acceptRun(message);         // the acceptance job, below
  if (!accepted.ok) return accepted;

  const execution = new OperationExecution(operationMachine(laneState), executeMachineAction);
  activeExecution = execution;
  try {
    if (options.drive !== "manual") await execution.runToCompletion();
    return { ok: true, runId: accepted.runId, ...(await execution.result) };
  } finally {
    if (activeExecution === execution) activeExecution = undefined;
  }
}
```

`close()` 向运行中 action 的 `AbortController` 发信号，等待进行中的 `executeOne()`，然后调用 `stop(new HarnessClosed())`。停驻操作会 reject 本地 Promise，不再提交其他内容。持久状态恰好是已执行 action 的前缀，也就是崩溃位置的定义；重新打开后端后，`resume()` 运行普通的第 7 节恢复。

### Lane 变更线

本设计中的每个竞态都具有同一形状：先根据 lane 状态作决定，经过一次 `await`，再持久化已经过期的决定。解决方案是结构性的：每个 lane 都有一条进程内 FIFO Promise 链；每个依赖状态的决定，都在这条链上的同一作业中提交：

```ts
let tail: Promise<unknown> = Promise.resolve();

function mutateLane<T>(job: () => Promise<T>): Promise<T> {
  const result = tail.then(job);
  tail = result.then(() => undefined, () => undefined);
  return result;
}
```

一个作业只做三件事：根据实时 `LaneState` 校验 → 至多一次持久写入 → 更新 `LaneState`。提供商请求、工具执行、钩子和退避绝不在作业内运行，而发生在作业之间，所以每次提交都在自己的作业内重新校验。由于作业一次只运行一个，同一 lane 上两个并发操作只可能有 `[A, B]` 或 `[B, A]` 两种历史，而且两者都有明确结果；不存在第三种交错历史。

按调用方划分的作业如下：

- **Lane 接口**（直接入队，绝不经过 machine）：
  - *操作接受*——校验空闲，把待处理 `nextRun` 项捕获进 `initialMessages`，写 `operation_started`，设置 `state.operation`。两个并发接受中的后一个以 `busy` 拒绝且不写入。`before_run` 在作业之前、line 之外运行，只接收 prompt。
  - *队列接受*（`steer`、`followUp`）——校验存在活动且未中止的运行，写 `queue_enqueued`。`nextRun` 不校验，始终接受。
  - *队列取消*（`cancelQueued`）——目标条目存在时返回 `already_consumed`；不再待处理时返回 `already_cleared`；否则写 `queue_cancelled` 并移除。
  - *延迟写入接受*——运行打开时写 `write_deferred`；结构操作打开时等待结束后重新进入；空闲时直接追加。
  - *Abort*——写 `abort_requested`、设置 `aborting`、排空 steer/follow-up 队列，并通知活动 effect 的 `AbortController`。
  - *Resume 准入*——占用 lane 唯一执行槽，不写入。
- **Machine 的条件提交 action**（由 executor 运行这些作业）：
  - `try_finish_run`——正在中止或仍有待处理内容时不写入并返回 `"continue"`；否则写 `operation_finished`，让 lane 空闲。
  - `consume_queue_item`——该项仍待处理且运行未中止时追加并移除，否则返回 `"skipped"`。
  - `apply_pending_write`——延迟写入采用同样流程，即使正在中止也会应用。
  - `commit_follow_up`——仅当运行仍活动且未中止时写 `queue_enqueued`，否则返回 `"dropped"`。
  - `finish_operation`——写终态记录，除非被抢占；已有 abort 标记时非 abort 结果返回 `"continue"`，仍有延迟写入时 `"aborted"` 结果也返回 `"continue"`。
  - 普通 `append_entry`/`append_record`/`move_lane`/`set_fact`——无条件单次写入，但仍由 line 串行化。

两个例子中，两种顺序都合法，除此之外没有其他可能：

```text
steer vs finish                          abort vs before_run_end follow-up
[steer, finish]:                         [abort, commit]:
  queue_enqueued; pendingSteer=[x]         abort_requested; queues drained
  try_finish_run → "continue"              commit_follow_up → "dropped"
  run consumes the steer                   reconciliation; no record after abort
[finish, steer]:                         [commit, abort]:
  operation_finished; lane idle            queue_enqueued committed
  steer → no_active_run, no write          abort drains it; payload returned
```

停驻期间的外部输入：manual 模式下 lane 接口仍可使用。`steer()`、`abort()` 和 view 写入会立即运行作业；当前未执行 action 不会在调用方背后变化。条件 action 执行时重新校验，所以过期决定不会提交任何内容。

### 竞态目录

下表是完整清单。每行给出两种合法历史及保证该顺序的作业。Tier C（第 20 节）会测试每一行的两种顺序。

| # | 竞态 | 两种历史 | 机制 |
|---|---|---|---|
| 1 | `prompt()` 与 `prompt()` 竞争 | 一个被接受；另一个返回 `busy`，不写入 | 接受任务 |
| 2 | `steer`/`followUp` 与运行结束竞争 | 在检查点消费 · `no_active_run` | 队列接受 + `try_finish_run` |
| 3 | 延迟写入与运行结束竞争 | 关闭前应用 · 空闲时直接追加 | 写入接受 + `try_finish_run` |
| 4 | 中止与运行结束竞争 | 执行协调，结果为 `aborted` · `no_active_operation` | 中止任务 + `try_finish_run` |
| 5 | 中止与队列消费竞争 | 条目已追加但不进入中止载荷 · 由中止返回并跳过 | `consume_queue_item` + 中止清空 |
| 6 | 中止与 `before_run_end` follow-up 竞争 | 已提交，随后由中止清空 · 被丢弃，标记之后没有内容 | `commit_follow_up` |
| 7 | `nextRun` 与接受竞争 | 被本次运行捕获 · 属于下一次运行 | 在接受流程内捕获 |
| 8 | 延迟写入与中止关闭竞争 | 在协调期间应用 · 在中止前应用 | `finish_operation("aborted")` 循环 |
| 9 | 配置/树写入与接受快照竞争 | 在运行首次请求前提交 · 延迟写入 | 二者都是变更线任务；接受后读取快照 |
| 10 | 中止与进行中的 provider/tool effect 竞争 | effect 完成 · effect 被打断 | 无法进一步规约：通过信号取消；仅状态机提交结果（中止状态机拥有合成条目） |
| 11 | 跨 Lane 写入 | 任意交错 | 由存储 `seq` 线性化（第 13 节）；Lane 之间不共享状态 |
| 12 | `cancelQueued` 与消费竞争 | 先消费：`already_consumed` · 先取消：消费跳过，模型永远看不到它 | 取消任务 + `consume_queue_item` |

第 10 行是唯一无法通过排序消除的竞态：外部 effect 可能已经发生，但结果尚未返回。本设计使用第 5 节的意图记录与重放策略处理它，这和处理崩溃时完全相同。

### Drive 模式

`drive: "automatic"`：操作方法调用 `runToCompletion()`。`drive: "manual"`：方法让执行停在第一个 action 并等待 `execution.result`；lane 的 `peekAction()`、`executeAction()` 和 `runToCompletion()` 委托给 execution，并通过 `ActionInfo` 投影 action。

- `peekAction()` 无副作用，直到 `executeAction()` 前保持稳定；没有操作或操作已结束时返回 `undefined`。
- `executeAction()` 恰好执行所见 action，等待其 effect，再返回下一 action 或 `undefined`。
- 两个并发 driver 属于程序缺陷，在 automatic 模式调用这些控制方法同样如此。
- 粒度：一个并行批次是一个 `execute_tools` action，测试只能停在批次前后，不能停在两个并发执行之间。串行模式（`toolExecution: "sequential"` 或任一被调用工具如此声明）则逐调用单步。这是与 effects 方案唯一的单步粒度差异。
- 对同一脚本提供商，automatic 与 manual 模式产生相同持久日志和结果。

### 实时 lane 状态

```ts
/** In-memory state per lane. Always equal to the reduction of the lane's
    records and own entries (section 7): live commits update it; restore
    recomputes it. */
interface LaneState {
  leafId: string | null;
  operation: null | {
    id: string;
    kind: "run" | "compaction" | "navigation";
    intent: OperationStarted["intent"];
    aborting: boolean;
    task: null | {                          // unfinished task: attempts newer than newest own entry
      kind: "step" | "compaction" | "branch_summary";
      attempts: number;
      compactionReason?: "manual" | "threshold" | "overflow";
    };
    toolBatch: null | ToolBatchState;
    missingInitialMessages: ProvisionedEntry[];
    pendingSteer: ProvisionedEntry[];
    pendingFollowUp: ProvisionedEntry[];
    pendingWrites: ProvisionedEntry[];
    deferred: DeferredHandle | null;        // unredeemed handle
    /** Newest entry this operation appended; pure predicates read it. */
    newestOwn: null | { entryId: string; type: Entry["type"];
                        role?: AgentMessage["role"]; stopReason?: StopReason };
    targets: { result?: boolean; summary?: boolean };   // structural ops
  };
  pendingNextRun: ProvisionedEntry[];
}

interface ToolBatchState {
  assistantEntryId: string;
  calls: {                                  // original source order and ordinals
    toolIndex: number;
    toolCall: AgentToolCall;
    started?: ToolStarted;
    resultExists: boolean;
    terminate?: boolean;                    // persisted on the result entry
  }[];
  truncated: boolean;                       // assistant stopReason was "length"
  unresolved: boolean;
}
```

Machine 通过返回的结果值通信，不用异常传递控制流；抛错表示缺陷，会使 Harness 故障。以下两个 helper（辅助函数）会反复使用：

```ts
const newId = (): string => session.idGenerator.next();   // sync machine computation

/** Recovery-safe re-entry everywhere: skip a provisioned id that already
    exists (verify equal content; different content is corruption). */
function* appendIfMissing(target: ProvisionedEntry): Machine<void> {
  yield { kind: "append_entry", entry: target, ifExists: "verify" };
}
```

### Machine

操作意图选择一台 machine；实时执行与恢复使用同一台。

```ts
function* operationMachine(state: LaneState): Machine<OperationOutcome> {
  switch (state.operation!.intent.kind) {
    case "run":        return yield* runMachine(state);
    case "compaction": return yield* compactionMachine(state);
    case "navigation": return yield* navigationMachine(state);
  }
}

function* runMachine(state: LaneState): Machine<RunOutcome> {
  const op = state.operation!;

  for (const m of [...op.missingInitialMessages]) yield* appendIfMissing(m);  // never dropped
  if (op.aborting) return yield* abortRunMachine(state);

  if (op.deferred) {
    const redeemed = yield* redeemDeferredMachine(state);
    if (redeemed.outcome) return redeemed.outcome;
    if (hasToolCalls(redeemed.message!)) yield* toolBatchMachine(state, redeemed.message!);
  }
  if (op.toolBatch?.unresolved) yield* reconcileToolBatchMachine(state, op.toolBatch);

  // A crash mid-task resumes that exact task before new checkpoint input
  // is consumed (section 7). Live retry and recovery consume identically.
  if (op.task?.kind === "step") {
    const outcome = yield* stepAndToolsMachine(state);
    if (outcome) return outcome;
  } else if (op.task?.kind === "compaction") {
    const failed = yield* autoCompactionMachine(state, requireAutoReason(op.task));
    if (failed) return failed;
  } else if (op.task) {
    throw new Error("Run has a branch-summary task");        // corruption
  }

  if (newestOwnMessageIsTaskError(state)) {                  // terminal-failure marker (section 7)
    return yield* drainAndFailMachine(state, existingFailure(state));
  }
  return yield* driverLoopMachine(state);
}
```

主循环：

```ts
function* driverLoopMachine(state: LaneState): Machine<RunOutcome> {
  const op = state.operation!;
  while (true) {
    // checkpoint — each consumption is a conditional mutation-line job
    for (const w of [...op.pendingWrites])           yield { kind: "apply_pending_write", runId: op.id, entryId: w.id };
    for (const m of steeringForThisCheckpoint(op))   yield { kind: "consume_queue_item", runId: op.id, queue: "steer", entryId: m.id };
    if (op.aborting) return yield* abortRunMachine(state);

    const pressure = yield { kind: "check_context" };
    if (pressure) {
      const failed = yield* autoCompactionMachine(state, pressure.reason);
      if (failed) return failed;
    }

    if (needsAssistant(state)) {
      const outcome = yield* stepAndToolsMachine(state);
      if (outcome) return outcome;
      continue;                                              // fresh checkpoint
    }

    for (const m of followUpsForThisCheckpoint(op))  yield { kind: "consume_queue_item", runId: op.id, queue: "followUp", entryId: m.id };
    if (needsAssistant(state) || hasPendingWork(op)) continue;

    // finish boundary
    const r = yield { kind: "run_hook", name: "before_run_end",
                      event: { runId: op.id, messages: runMessages(state) } };   // skipped while aborting
    if (r?.followUp) {
      yield { kind: "commit_follow_up", runId: op.id, item: provisionUserMessage(newId(), r.followUp) };
    }
    if (hasPendingWork(op)) continue;

    const done = yield { kind: "try_finish_run", runId: op.id, outcome: "completed" };
    if (done === "finished") return finished(state, "completed");
    // "continue": accepted input or abort won the ordering — loop
  }
}

function* stepAndToolsMachine(state: LaneState): Machine<RunOutcome | undefined> {
  const r = yield* stepTaskMachine(state);
  if (r.kind === "deferred") return suspendedOutcome(state, r.handle);
  if (r.kind === "aborted")  return yield* abortRunMachine(state);
  if (r.kind === "failed")   return yield* drainAndFailMachine(state, r.error);
  if (r.message.stopReason === "aborted" || state.operation!.aborting) {
    return yield* abortRunMachine(state);
  }
  if (hasToolCalls(r.message)) yield* toolBatchMachine(state, r.message);
  return undefined;
}

function* drainAndFailMachine(state: LaneState, error: ErrorInfo): Machine<RunOutcome> {
  const op = state.operation!;
  // Drain accepted input. No before_run_end, no further model work unless
  // consumed conversational input restarts the loop.
  while (true) {
    for (const w of [...op.pendingWrites]) yield { kind: "apply_pending_write", runId: op.id, entryId: w.id };
    let consumed = 0;
    for (const m of steeringForThisCheckpoint(op)) {
      if ((yield { kind: "consume_queue_item", runId: op.id, queue: "steer", entryId: m.id }) === "consumed") consumed++;
    }
    if (consumed === 0) {
      for (const m of followUpsForThisCheckpoint(op)) {
        if ((yield { kind: "consume_queue_item", runId: op.id, queue: "followUp", entryId: m.id }) === "consumed") consumed++;
      }
    }
    if (op.aborting) return yield* abortRunMachine(state);
    if (consumed > 0) return yield* driverLoopMachine(state); // input clears the failure
    const done = yield { kind: "try_finish_run", runId: op.id, outcome: "failed", error };
    if (done === "finished") return finished(state, "failed", error);
  }
}
```

`needsAssistant()` 与 `hasPendingWork()` 都是只读取 `LaneState` 的纯函数，与 effects 方案完全相同。

任务——失败尝试不追加任何内容；只有延迟句柄、终态消息或最终放弃错误会进入树（第 6 节重试轨迹）：

```ts
type TaskResult =
  | { kind: "message"; message: AssistantMessage }
  | { kind: "deferred"; handle: DeferredHandle }
  | { kind: "failed"; error: ErrorInfo }              // terminal entry already appended
  | { kind: "aborted" };

function* stepTaskMachine(state: LaneState): Machine<TaskResult> {
  const op = state.operation!;
  while (true) {
    if (op.aborting) return { kind: "aborted" };
    const attempt = (op.task?.kind === "step" ? op.task.attempts : 0) + 1;
    if (attempt > retry.maxAttempts) {
      yield { kind: "append_entry", entry: giveUpAssistantEntry(newId(), state) };
      return { kind: "failed", error: retriesExhausted() };
    }

    const options = yield { kind: "run_hook", name: "before_request",
      event: { model: laneModel(state), task: "step", attempt, streamOptions } };
    yield { kind: "append_record", record: taskAttempt(op.id, "step", attempt) };

    const final = yield { kind: "stream_assistant", task: "step", attempt,
                          streamOptions: options?.streamOptions };

    if (final.stopReason === "deferred") {
      yield { kind: "append_entry", entry: assistantEntry(newId(), final) };
      return { kind: "deferred", handle: final.deferred };
    }
    if (final.stopReason === "error" && isRetryable(final)) {
      if ((yield { kind: "sleep", delayMs: retryDelay(attempt) }) === "aborted") {
        return { kind: "aborted" };
      }
      continue;                                              // durable count already advanced
    }

    yield { kind: "append_entry", entry: assistantEntry(newId(), final) };
    if (final.stopReason === "error") return { kind: "failed", error: messageError(final) };
    return { kind: "message", message: final };              // stop, toolUse, length, aborted
  }
}
```

`summaryTaskMachine(state, task, reason?)` 具有相同形状：每次尝试前写 `task_attempt`（压缩任务带 `compactionReason`），执行 `before_request` 和一次非延迟请求，并受持久上限约束。它返回 `{ kind: "value" | "failed" | "aborted" }`，由调用方追加结果条目。钩子提供摘要时不产生尝试。

延迟兑换——每次 `resume()` 只 fetch 一次；pending 不写入并再次停驻；终态答案作为错误条目落盘，再通过排空路径令运行失败：

```ts
function* redeemDeferredMachine(state: LaneState):
    Machine<{ message?: AssistantMessage; outcome?: RunOutcome }> {
  const op = state.operation!;
  const final = yield { kind: "fetch_deferred", handle: op.deferred! };
  if (op.aborting) return { outcome: yield* abortRunMachine(state) };
  if (final.stopReason === "deferred") return { outcome: suspendedOutcome(state, op.deferred!) };
  if (final.stopReason === "aborted")  return { outcome: yield* abortRunMachine(state) };

  yield { kind: "append_entry", entry: assistantEntry(newId(), final) };
  if (final.stopReason === "error") {
    return { outcome: yield* drainAndFailMachine(state, messageError(final)) };
  }
  return { message: final };
}
```

工具——第一阶段拆成纯 machine 计算（查找、`prepareArguments`、schema 校验、替换参数的重新校验）和 `before_tool` hook action。第二阶段是一个 `execute_tools` action。第三阶段以纯计算应用 `after_tool` 补丁，并把结果条目连同 `terminate` 决定一起追加。本方案中，第 14 节 `executeToolBatch` 本身只供兼容包装层使用。

```ts
function* toolBatchMachine(state: LaneState, assistant: AssistantMessage): Machine<void> {
  const op = state.operation!;

  if (assistant.stopReason === "length") {                   // truncated: never execute
    for (const toolCall of toolCalls(assistant)) {
      yield { kind: "append_entry", entry: truncatedToolResult(newId(), toolCall) };
    }
    return;
  }

  const open: { prepared: PreparedToolCall; started: ToolStarted }[] = [];
  for (const [toolIndex, toolCall] of toolCalls(assistant).entries()) {
    const prepared = prepareToolCallPure(toolCall, activeTools(state));   // pure phase 1
    if (prepared.kind === "immediate") {                     // unknown tool, invalid args
      yield { kind: "append_entry",
              entry: resultEntry(newId(), createToolResultMessage(prepared), false) };
      continue;
    }

    const decision = yield { kind: "run_hook", name: "before_tool",
      event: { toolCallId: toolCall.id, toolName: toolCall.name, args: prepared.args } };
    if (decision?.block) {
      yield { kind: "append_entry",
              entry: resultEntry(newId(), blockedToolResult(toolCall, decision.block.reason), false) };
      continue;
    }
    const args = decision?.args ? revalidateArgs(prepared, decision.args) : prepared.args;

    const started = yield { kind: "append_record", record: toolStarted(op.id, {
      assistantEntryId: newestAssistantEntryId(state),
      toolIndex, toolCallId: toolCall.id, toolName: toolCall.name,
      effectiveArgs: args, resultEntryId: newId(),
      replay: prepared.tool.replay ?? "never",
    }) };
    open.push({ prepared: withArgs(prepared, args), started });
  }
  if (open.length === 0) return;

  const outcomes = yield { kind: "execute_tools",
    calls: open.map((c) => c.prepared), mode: toolExecutionMode(open.map((c) => c.prepared)) };

  for (let index = 0; index < open.length; index++) {
    const { prepared, started } = open[index]!;
    const executed = outcomes[index]!;
    if (executed.kind === "interrupted") {
      yield* appendIfMissing(syntheticResult(started.resultEntryId, "interrupted"));
      continue;
    }
    const patch = yield { kind: "run_hook", name: "after_tool",
      event: { toolCallId: prepared.toolCall.id, toolName: prepared.toolCall.name,
               args: prepared.args, ...executed.result, isError: executed.isError } };
    const finalized = applyAfterToolPatch(executed, patch);  // pure; section 14 semantics
    yield* appendIfMissing(resultEntry(started.resultEntryId,
      createToolResultMessage({ toolCall: prepared.toolCall, ...finalized }),
      finalized.terminate === true));
  }
}
```

恢复流程按来源顺序处理每个调用的崩溃位置，并保留原序号：

```ts
function* reconcileToolBatchMachine(state: LaneState, batch: ToolBatchState): Machine<void> {
  if (batch.truncated) {                                     // stopReason "length": never execute
    for (const call of batch.calls) {
      if (!call.resultExists) yield* appendIfMissing(truncatedToolResult(newId(), call.toolCall));
    }
    return;
  }

  for (const call of batch.calls) {
    if (call.resultExists) continue;

    if (call.started) {                                      // X3: effect outcome unknown
      const tool = toolByName(call.started.toolName);
      if (call.started.replay === "safe" && tool?.replay === "safe") {
        const prepared = { kind: "prepared", toolCall: call.toolCall, tool,
                           args: call.started.effectiveArgs };   // persisted, not re-derived
        const outcomes = yield { kind: "execute_tools", calls: [prepared], mode: "sequential" };
        const executed = outcomes[0]!;
        if (executed.kind === "interrupted") {
          yield* appendIfMissing(syntheticResult(call.started.resultEntryId, "interrupted"));
          continue;
        }
        const patch = yield { kind: "run_hook", name: "after_tool",
          event: { toolCallId: call.toolCall.id, toolName: call.toolCall.name,
                   args: prepared.args, ...executed.result, isError: executed.isError } };
        const finalized = applyAfterToolPatch(executed, patch);
        yield* appendIfMissing(resultEntry(call.started.resultEntryId,
          createToolResultMessage({ toolCall: call.toolCall, ...finalized }),
          finalized.terminate === true));
      } else {
        yield* appendIfMissing(syntheticResult(call.started.resultEntryId, "interrupted"));
      }
    } else {                                                 // X1/X2: full path, original ordinal
      yield* toolBatchMachineForSingleCall(state, batch, call);
    }
  }
}
```

Abort——`abort()` 本身是 lane 接口上的 mutation-line 作业：写标记、排空队列、发信号、完成调用。对账属于 machine 工作。如果操作已挂起且没有 execution，`abort()` 会从 abort machine 启动一次执行；manual 模式让它停在第一个 action。

```ts
function* abortRunMachine(state: LaneState): Machine<RunOutcome> {
  const op = state.operation!;
  if (op.deferred) yield { kind: "cancel_deferred", handle: op.deferred };   // best effort

  while (true) {
    for (const call of op.toolBatch?.calls ?? []) {
      if (call.resultExists) continue;
      yield* appendIfMissing(syntheticResult(idFor(call), call.started ? "interrupted" : "aborted"));
    }
    for (const w of [...op.pendingWrites]) yield { kind: "apply_pending_write", runId: op.id, entryId: w.id };
    if (!newestOwnMessageIsAborted(state)) yield* appendIfMissing(abortClosureEntry(newId(), state));

    const done = yield { kind: "finish_operation", runId: op.id, outcome: "aborted" };
    if (done === "finished") return finished(state, "aborted");
    // "continue": a deferred write landed meanwhile — apply it before closing
  }
}
```

结构操作：

```ts
function* compactionMachine(state: LaneState): Machine<CompactionOutcome> {
  const op = state.operation!;
  if (op.aborting) return yield* abortStructuralMachine(state);

  if (!op.targets.result) {
    let result: CompactResult | undefined;
    if (!op.task) {          // no attempt yet: the decision hook may still run
      const hook = yield { kind: "run_hook", name: "before_compaction",
        event: { reason: "manual", preparation: preparation(state),
                 customInstructions: op.intent.customInstructions } };
      if (hook?.decline) return yield* finishStructuralMachine(state, "declined");
      result = hook?.compaction;
    }
    if (!result) {
      const generated = yield* summaryTaskMachine(state, "compaction", "manual");
      if (generated.kind === "aborted") return yield* abortStructuralMachine(state);
      if (generated.kind === "failed")  return yield* failStructuralMachine(state, generated.error);
      result = generated.value;
    }
    yield* appendIfMissing(compactionEntry(op.intent.resultEntryId, result));
  }
  return yield* finishStructuralMachine(state, "completed");
}

/** Inside a run, at a checkpoint. Same hook, same durable attempts and cap
    as manual compaction; no nested operation records. Exhausted retries
    route into drainAndFailMachine — the run finishes failed, without
    before_run_end (section 11). Returns undefined on success or decline. */
function* autoCompactionMachine(state: LaneState,
    reason: "threshold" | "overflow"): Machine<RunOutcome | undefined> {
  const op = state.operation!;
  if (!op.task) {
    const hook = yield { kind: "run_hook", name: "before_compaction",
      event: { reason, preparation: preparation(state) } };
    if (hook?.decline) return undefined;
    if (hook?.compaction) {
      yield* appendIfMissing(compactionEntry(newId(), hook.compaction));
      return undefined;
    }
  }
  const generated = yield* summaryTaskMachine(state, "compaction", reason);
  if (generated.kind === "aborted") return yield* abortRunMachine(state);
  if (generated.kind === "failed")  return yield* drainAndFailMachine(state, generated.error);
  yield* appendIfMissing(compactionEntry(newId(), generated.value));
  return undefined;
}

function* navigationMachine(state: LaneState): Machine<NavigationOutcome> {
  const op = state.operation!;
  if (op.aborting) return yield* abortStructuralMachine(state);

  const intent = op.intent;                                  // kind navigation
  const moved = state.leafId === intent.targetId;            // acceptance rejected target == source
  let summary: SummaryValue | undefined;

  if (intent.summarize && !op.targets.summary) {
    if (!moved && !op.task) {                                // decision hook: once, pre-move
      const hook = yield { kind: "run_hook", name: "before_navigation",
        event: { targetId: intent.targetId, preparation: preparation(state) } };
        // preparation derives from intent.sourceLeafId — valid pre- and post-move
      if (hook?.decline) return yield* finishStructuralMachine(state, "declined");
      summary = hook?.summary;
    }
    if (!summary) {
      const generated = yield* summaryTaskMachine(state, "branch_summary");
      if (generated.kind === "aborted") return yield* abortStructuralMachine(state);
      if (generated.kind === "failed")  return yield* failStructuralMachine(state, generated.error);
      summary = generated.value;                             // regenerated after a post-move crash
    }
  }

  if (!moved) yield { kind: "move_lane", to: intent.targetId };   // the commit point (section 6)
  if (intent.summarize && !op.targets.summary) {
    yield* appendIfMissing(summaryEntry(intent.summaryEntryId!, summary!));  // chains to the target
  }
  if (intent.label !== undefined) {
    yield { kind: "set_fact", fact: labelFact(intent.targetId, intent.label) };   // idempotent
  }
  return yield* finishStructuralMachine(state, "completed");
}

function* finishStructuralMachine(state: LaneState, outcome: "completed" | "declined") {
  const done = yield { kind: "finish_operation", runId: state.operation!.id, outcome };
  if (done === "continue") return yield* abortStructuralMachine(state);   // abort won
  return structuralOutcome(state, outcome);
}

function* failStructuralMachine(state: LaneState, error: ErrorInfo) {
  const done = yield { kind: "finish_operation", runId: state.operation!.id,
                       outcome: "failed", error };
  if (done === "continue") return yield* abortStructuralMachine(state);
  return structuralOutcome(state, "failed", error);
}

function* abortStructuralMachine(state: LaneState) {
  // Nothing to reconcile: structural operations own no tool batch, and
  // lane-view writes wait for them (section 12).
  yield { kind: "finish_operation", runId: state.operation!.id, outcome: "aborted" };
  return structuralOutcome(state, "aborted");
}
```

### 事件、流与 generator 生命周期

- Executor 转发运行中 action 内产生的进度：`stream_assistant` 期间的 `message_update`、`execute_tools` 期间的 `tool_update`。按照第 10 节要求，machine 提交条目后才发 `message_end`。兼容包装层保持现有 `agent-loop.ts` 事件顺序。
- 事件交付是被动的，绝不会改变 action 结果或下一次转换。
- Generator 是进程内、可丢弃对象。延迟挂起返回结果并丢弃 generator；进程内 `resume()`——或没有 execution 时的 `abort()`——根据 lane 当前内存归并状态创建一个新的。进程重启时从第 7 节读取结果归并后做同样处理。Restore 本身只读取，不启动 machine。
- Generator 局部变量只能在下一持久 action 之前短暂持有已完成的提供商或工具结果。若进程先死亡，瞬时结果丢失，由第 7 节选择重试、重放或合成。

Harness 钩子与 action 的接线关系如下：

| Harness 钩子 | 插入点 |
|---|---|
| `transform_context` | 在 `stream_assistant` action 内（`StreamAssistantConfig.transformContext`） |
| `before_request` | 在 `stream_assistant` 前执行 `run_hook` action，用于修补流选项 |
| `before_payload` | 在流函数内部执行，属于 provider 层 |
| `after_response` | 在流结果返回后、追加条目前执行 |
| `before_tool` | 在阶段 1 执行 `run_hook` action |
| `after_tool` | 在阶段 3 执行 `run_hook` action |
| `before_run_end` | 在结束边界有条件执行 `run_hook` action；结果通过 `commit_follow_up` 提交 |
| —（记录/条目写入） | 状态机 action |

说明：

- 运行中的自动压缩使用该运行自己的记录，不嵌套操作。
- 代码中没有单独的“任务中途崩溃”状态：被中断的尝试就是没有结果条目的尝试，由上限检查决定重试还是失败。
- 并行批次与崩溃位置可以组合：第一阶段串行遍历期间，`tool_started` 按来源顺序写入，因此批次中途崩溃只留下来源有序的记录前缀，其中部分有结果、部分没有；第 6 节表格逐调用适用。
- `stopReason: "aborted"` 的助手消息跳过工具执行；合成结果由 `abortRunMachine()` 负责。
- 在导航移动和摘要条目之间崩溃会丢失内存摘要；恢复流程在同一尝试上限内重新生成。此窗口内丢失的钩子摘要会重新生成，而不是再询问钩子，因为钩子的否决权在移动时已经结束。
- 一项实现策略仍待定：提供商尚未准备好时，`resume()` 是在 `fetch_deferred` 内等待（`wait` 选项），还是立即重新停驻。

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

`Models.fetchDeferred(model, handle, options?)` 和 `Models.cancelDeferred(model, handle, options?)` 会使用正常的模型解析与认证流程（凭据存储、即将过期的 token、请求头合并）委托给这些提供商方法；Harness 绝不直接访问提供商对象。返回 `stopReason: "deferred"` 的提供商必须实现 fetch；取消只尽力而为。

Fetch 的终态答案就是本次运行的最终结果：Harness 追加错误消息并令操作失败（第 6 节），绝不会自动启动替代请求。Executor 会把 reject 的 fetch Promise 转成同样的 `stopReason: "error"` 消息，使预期的提供商和认证失败留在结果通道中。提供商返回 pending 消息时，Harness 要求完整句柄与持久句柄相同；提供商不能在没有写入的情况下替换持久句柄数据，否则属于缺陷。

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
- Lane：`scope: "branch"` 时，新会话只有 `main`，并位于分叉点；`scope: "tree"` 时复制每个 lane 的名称与叶指针。两种范围都不复制操作日志或队列，所以分叉后的每个 lane 都为空闲。
- 全局事实：`scope: "tree"` 复制全部；`scope: "branch"` 始终复制名称，只复制目标条目已被复制的标签。
- 分叉点可以是任意消息条目。即使复制末端处于工具批次中间，也仍可提示：pi-ai 的 `transformMessages` 会在构建请求时为孤立工具调用插入合成空结果。
- 源会话不受影响；运行中执行复制时，只读取已提交前缀。
- 关联关系使用 `parentSessionId`。`fork()` 自动设置，也可以在 `create()` 中显式设置；它是子智能体父子跟踪和导出包的基础。
- 子智能体工具可以根据调用确定性地推导子会话 ID（`f(parentSessionId, toolCallId)`）。安全重放会重新连接到同一子会话，而不会再创建一个副本；即使崩溃吞掉工具结果，子会话仍可从父会话发现。
- 策略重申：需要与频道共享历史的平台线程应使用同一会话的 lane；需要隔离时才使用分叉，例如子智能体、导出和克隆。若不需要隔离，子智能体也可以在父会话的某个 lane 上运行。

## 18. 遥测

这是独立于事件（公开观察）和钩子（控制）的进程内诊断通道。它与厂商无关：Pi 发出结构化 span 事件，订阅者把它们转换为 OTel、日志或指标。核心包不导入 OTel 或 Node 专用 API。机制和适配器见 `packages/agent/docs/observability.md`；其中的事件名称由本文词汇取代。

上下文传播采用显式参数：遥测上下文作为普通参数从 Harness 传给过程、从过程传给 `Effects` 实现，再由 effect 传给具体工作。不使用 `AsyncLocalStorage`，也不使用全局 current-span 状态。上下文对象是进程内 capability（能力）数据，绝不持久化到记录、条目、快照、事件或延迟句柄。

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
## 20. 测试策略

测试分三层，每层验证不同主张，不能相互替代。

### Tier A——归并与恢复

通过公开 `Session` API（`appendRecord`、低层 `appendEntry`）预填第 6 节某个崩溃状态的记录和条目，打开 Harness，调用 `resume()`，断言持久结果。

```ts
await session.appendRecord(opStarted("run", { originalPrompt, initialMessages: [userEntry] }));
await session.appendEntry(userEntry, "main");
await session.appendRecord(taskAttempt("step", 1));
await session.appendEntry(assistantWithToolCall, "main");
await session.appendRecord(toolStarted({ replay: "safe", resultEntryId: "result-1" }));
// 此时持久前缀是 X3。

const { harness, suspended } = await AgentHarness.create(options);
expect(suspended).toHaveLength(1);
expect((await harness.resume()).ok).toBe(true);
```

覆盖每个 X1–X5 工具状态、安全/禁止/声明变化的重放、批次各来源顺序位置、证明不执行的 `length` 截断批次、每个持久点前后的 abort、带或不带后续输入的终态失败标记、缺失初始消息、待处理/已取消/被 abort 杀死的队列项、延迟写入、延迟句柄的全部结果、未结束任务与跨重启尝试上限、移动后的导航状态、有效性拒绝，以及恢复中途再次崩溃。

内存后端是参考实现。同一套设置还对 Memory、JSONL 和 SQLite 执行等价性测试；另有用例验证跨 lane 并发写入得到唯一递增 `seq` 和相同 `getLog()` 顺序，以及三个后端拒绝相同的非 JSON 载荷。

### Tier B——写入方一致性

Tier A 假设实时执行写出了正确前缀；Tier B 验证这一点。让公开 Harness 使用记录每次 entry（E）、record（R）、fact（G）和 hook（H）的插桩 `Session`，并与第 6 节轨迹逐项比较：单工具运行、重试、终态失败、工具期间 steer、结束边界顺序、步骤中延迟写入、工具期间 abort、自动/手动压缩、先移动后提交的导航，以及延迟挂起和所有 fetch 结果。它专门捕获“effect 在意图记录之前启动”这类关键回归。

### Tier C——确定性交错

使用真实 `AgentHarness`、faux provider（仿提供商）和真实后端运行 `drive: "manual"`。Action controller 是唯一测试钩子；被测状态机就是生产状态机。

```ts
const { harness } = await AgentHarness.create({ session, models, model, tools: [calc], drive: "manual" });
const promptResult = harness.prompt("calculate");

while ((await harness.peekAction())?.kind !== "execute_tools") await harness.executeAction();

// X3：意图已持久化，effect 尚未启动
const started = await session.findRecords({ lane: "main", type: "tool_started" });
expect(await session.getEntry(started[0]!.resultEntryId)).toBeUndefined();

expect((await harness.steer("focus on tests")).ok).toBe(true); // 对外表面保持可用
await harness.runToCompletion();
expect((await promptResult).ok).toBe(true);
```

崩溃模拟方式是在选定边界调用 `close()`，再打开同一后端并恢复。

覆盖第 15 节竞态目录每一行的两种顺序、任意 action 之间注入输入、可取消 effect 停驻或运行时 abort、第 6 节每个 action 上的进程丢失，以及 automatic/manual drive 对同一脚本提供商产生相同持久日志和结果。

Tier C 断言以下状态机不变量：

- `peekAction()` 无副作用，直到 `executeAction()` 前保持稳定。
- `executeAction()` 恰好释放所见 action，不会释放后继 action。
- 停在某 action 前会留下恰好到前一 action 为止的持久前缀。
- 停驻期间没有存储写入，也没有提供商或工具调用（generator 不执行 I/O；见第 15 节）。
- 失去顺序优势的条件 action 不提交任何内容。
- 每个已接受操作恰好得到一个 `operation_finished`，除非进入挂起。
- 追加失败只留下有效前缀，并使整个 Harness 故障。

### 其他套件

- 现有 `agent-loop` 与 `agent` 套件不改即可通过，这是第 14 节兼容标准。
- 验证第 10 节事件顺序，包括提交后的 `message_end`。
- 验证钩子注册 ID 的 `resumeData` 往返、重复 ID 拒绝、聚合顺序和 `before_tool` 关闭式失败。
- v3 fixture 覆盖标签、会话信息、链中与文件末尾的 `leaf` 条目、旧 `firstKeptEntryId` 压缩；全部打开为规范化、空闲的 `main` lane。

## 21. 实现顺序

每个阶段保持测试通过后再进入下一阶段：

1. v4 `Session` 与内存存储：条目、记录、lane、事实和共享 `seq`；建立后端无关等价性套件。
2. JSONL v4（含 v3 读取路径）与全新 SQLite（含分支缓存）；三后端等价性通过。
3. 第 7 节归并与有效性校验；在任何实时过程存在前先完成 Tier A。
4. 把 `agent-loop.ts` 拆成第 14 节基础构件，现有 `agent-loop`/`agent` 测试不改通过。
5. 实现 `Effects`、lane mutation line、条件提交和 gate；无工具运行的 automatic/manual 等价。
6. 实现运行过程：接受捕获、检查点、任务与重试、队列、延迟写入、终态失败、条件结束和 abort；逐步加入 Tier B 轨迹。
7. 通过第 14 节回调实现工具批次、`terminate` 持久化、重放与对账；完成 Tier A/C 工具崩溃矩阵。
8. 通过 `Models` 实现延迟提供商请求，并为 faux provider 增加 pending、ready、terminal 与 cancel 结果。
9. 实现手动/自动压缩和先移动后提交的导航。
10. 实现事件、钩子、快照与遥测上下文，完成 Tier C 竞态目录。
11. 让 coding-agent 适配新的结果与会话 API，并用 faux provider 运行非 e2e 套件。
12. 保证 `npm run check` 干净通过。

## 22. 必读材料

全新的实现会话应按以下顺序阅读。本文档优先于任何旧设计；`harness.md` 是本设计的 v1 版本，与本文冲突时不得继续沿用。`harness-v2-effects.md` 是第三部分的竞争方案，只用于比较，绝不能混合两者实现。

1. `packages/agent/docs/harness-v2-generator.md`——本文档。
2. `packages/agent/src/agent-loop.ts`——需要拆分成第 14 节所述基础构件的循环。
3. `packages/agent/src/agent.ts`——队列、续接、中止和结清语义，应在精神上保留。
4. `packages/agent/src/harness/agent-harness.ts`——将被替换的 Harness。
5. `packages/agent/src/harness/types.ts`——当前条目联合和存储契约。
6. `packages/agent/src/harness/session/session.ts`——上下文构建、投影器和条目创建。
7. `packages/agent/src/harness/session/jsonl-repo.ts`——v3 格式与重载。
8. `packages/agent/src/harness/session/memory-repo.ts`——内存等价实现。
9. `packages/agent/src/harness/messages.ts`——消息转换（`toProviderMessages` 默认实现）。
10. `packages/agent/src/harness/compaction/compaction.ts`——压缩准备与拆分轮次摘要。
11. `packages/ai/src/utils/transform-messages.ts`——孤立工具调用修复。
12. `packages/coding-agent/src/core/agent-session.ts`——应在精神上保留的旧行为。
13. `packages/coding-agent/src/core/extensions/runner.ts`——旧扩展的错误隔离语义。
14. `packages/storage/sqlite-node/src/sqlite/storage/index.ts`——当前引擎的事务、序号和分支物化。
15. `packages/storage/sqlite-node/src/sqlite/storage/branch-entries.ts`——需要泛化的分支缓存。
16. `packages/storage/sqlite-node/src/sqlite/repo.ts`——创建、打开和分叉。
17. `packages/coding-agent/docs/session-format.md`——v3 JSONL 兼容目标。
18. `packages/agent/docs/observability.md`——遥测背景；上下文传播以第 18 节为准。
