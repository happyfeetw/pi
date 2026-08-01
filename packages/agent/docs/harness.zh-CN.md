# 持久化 AgentHarness 方案

## 1. 目标

- **运行可持久恢复。** 被接受的提示词是一项持久操作。进程崩溃后，新进程可以恢复会话，并从上一个安全边界继续运行。任何有效的会话前缀都必须可恢复。
- **正确的分支语义。** 运行和排队消息锚定在它们被接受时所在的分支。导航和压缩会写入多条记录；记录之间发生崩溃时，要么留下操作前的有效状态，要么留下可由恢复流程补完的状态，绝不能出现光标只移动一半或摘要落到错误分支。
- **Harness API。** 用被动事件观察执行，用会等待完成的钩子改变 Harness 行为，包括上下文、请求、工具和运行边界。扩展建立在这些能力之上。
- **可观测性。** 从整体运行到提供商请求/响应内部都能插桩，用于日志和链路追踪（如 OTel），且不经过钩子系统。
- **界面模型。** 原子快照加实时事件流。不重放事件；重新连接时获取新快照。
- **单写者，并行 ref。** 同一时刻严格只有一个 Harness 写入某个会话，由服务层保证；恢复时若发现交错写入导致的不可能状态，视为数据损坏。在这个单写者内部，一个会话可以拥有一个或多个 **ref**——即带名称、可移动的叶节点指针。每个 ref 同时最多运行一个操作，但可与同级 ref 并行运行，详见第 6 节。交互式使用始终只会看到默认 ref。
- **兼容旧会话。** 现有会话文件无需修改即可打开，并恢复为空闲状态。会话条目类型和树语义不变。

## 非目标

- **不保证钩子副作用只执行一次。** 钩子交给 Harness 的操作（排队消息、追加条目）在调用完成后即持久化，可跨崩溃保留；钩子自行执行的 HTTP 调用或文件写入对 Harness 不可见。崩溃后无法判断被中断的处理器执行到哪里，因此恢复时绝不重跑处理器。需要外部副作用具备崩溃安全性的钩子必须自行保证幂等，例如以操作 ID 为键。
- **不恢复提供商流。** 被中断的提供商请求只会重试或放弃，部分流式内容绝不持久化。

## 2. 术语

由外到内依次为：

- **Harness**：针对一个会话执行运行，驱动提供商请求和工具，管理队列、发出事件并应用钩子。同一时刻只有一个 Harness 写入会话。
- **Session（会话）**：持久状态，即按顺序只追加的条目日志。同一日志提供两种视图：会话条目构成的树（对话状态）和 Harness 条目构成的编排历史。
- **Session entry（会话条目）**：会话树中的条目（`message`、`compaction`、`leaf` 等）。通过 `parentId` 定义对话祖先关系，并出现在转录和模型上下文中。
- **Harness entry（Harness 条目）**：用于异常终止后恢复运行的私有编排事实，例如操作开始、工具开始等。它与会话条目写入同一日志，但从不进入树：无父节点、永不成为叶节点、永不进入模型上下文，也不对外发出。
- **Ref**：指向树中某个叶节点的具名可移动指针，以及在该指针上串行执行的工作：一个活动操作、各自的队列，以及由该叶节点之后路径推导出的持久配置。每个会话都有默认 ref `main`；嵌入方还可以创建更多 ref，详见第 6 节。

执行相关术语：

- **Operation（操作）**：在某个 ref 上执行的一次运行、手动压缩或树导航。每个 ref 同时最多有一个活动操作；恢复时若同一 ref 上存在两个未匹配的操作开始，视为损坏。
- **Run（运行）**：从接受提示词开始，经过全部自动续接（工具调用、引导、后续消息、自动压缩），直到 Harness 再次空闲的完整过程。运行可持久化，也可跨进程重启。
- **Step（步骤）**：一次生成（含重试）、由此得到的助手响应，以及响应请求的完整工具批次。一次运行由多个步骤组成。
- **Generation（生成）**：一次计费的结果生成周期，可以是助手响应、压缩或分支摘要，也可能包含多次物理提供商请求。一个步骤可因重试包含多次生成。
- **Checkpoint（检查点）**：步骤之间的安全点；在此消费排队消息、落地延迟写入并判断是否需要压缩。
- **Deferred write（延迟写入）**：某个 ref 的步骤执行期间请求的会话写入，例如钩子或应用追加自定义消息，或修改模型、思考级别和活动工具。立即写入会把内容插到在途请求的末尾之前，不仅可能拆开助手工具调用消息及其工具结果，还会违反用于保持提供商 KV 缓存有效的“上下文只在末尾追加”不变量，详见第 5 节。因此，请求被接受时先持久记录，再在该 ref 的下一检查点应用。该 ref 空闲时，同类写入立即应用。
- **Resume（恢复执行）**：在新进程中继续未完成的运行，可能从步骤中间开始。

API 相关术语：

- **Event（事件）**：被动的公开观察信号，不能改变执行，也不持久化或重放。
- **Hook（钩子）**：需要等待完成的公开拦截点，可以转换或阻止执行。
- **Snapshot（快照）**：当前 Harness 状态的原子捕获，并以无竞态方式衔接其后的每个事件，详见第 8 节。
- **Config（配置）**：模型、思考级别、系统提示词、活动工具和资源。getter 返回最近接受的值；步骤进行中的 setter 会形成延迟写入，不影响正在执行的请求和工具批次。

核心不变量：

> 会话条目定义“对话是什么”；Harness 条目定义“Harness 做了什么以及先后顺序”。日志顺序决定编排历史，`parentId` 和每个 ref 的叶节点指针决定分支；Harness 条目永不改变树拓扑。

## 3. 架构

```mermaid
flowchart TD
    App[Application / UI] -->|prompt, steer, abort, config| Harness
    Harness -->|snapshot + events| App
    Harness -->|hooks + events| Ext[Extensions]
    Harness --> Loop[Step primitives<br/>request / tools]
    Loop --> Provider[LLM provider]
    Loop --> Tools[Tools]
    Harness --> Session
    Session --> Storage[(JSONL / memory / SQLite)]
    Harness -.->|telemetry| Otel[Observability]
```

- **步骤原语**：从当前单体循环中拆出的底层构件，包括一次提供商请求、一个工具批次和一个步骤。它们不拥有持久状态；`runAgentLoop()` 继续作为其上的兼容包装器。
- **Harness**：驱动层，接受操作、串联步骤和检查点，并负责队列、重试、压缩、导航、取消和恢复。只有它能写 Harness 条目。
- **Session**：拥有日志和树视图，负责校验并追加条目，以及回答分支/上下文查询。
- **Storage**：为一个会话提供追加与读取，不了解编排语义。

公开接口包括 Harness 方法、事件、钩子、快照、配置、会话树查询/写入和遥测流。Harness 条目、其结构和恢复逻辑均为私有实现，Harness 与存储之外的代码不得读取或依赖。

## 4. 运行与步骤生命周期

### 运行状态

状态以 ref 为单位：每个 ref 都独立处于 Idle、Running、Cancelling 或 Suspended 状态。Faulted 是例外——只要有一次追加失败，整个 Harness 及其全部 ref 都会进入故障状态，因为此后谁都无法再记录自身行为。

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: prompt accepted
    Running --> Idle: finished
    Running --> Cancelling: abort
    Cancelling --> Idle: reconciled
    Running --> Faulted: append failure
    Suspended --> Running: resume
    Suspended --> Cancelling: abort
```

- **提示已接受**：操作开始已持久化；在此之前崩溃，等同于提示从未发生。
- **已结束**：结果为 `completed` 或 `failed`；结束记录持久化后，Harness 进入空闲状态。
- **中止**：持久记录取消，向活动副作用发出信号，随后 `abort()` 返回。对账工作（为未解决调用补工具结果、关闭已中止的助手消息）在后台完成。
- **Suspended（已挂起）**：恢复发现未完成的运行。在调用 `resume()` 前不执行任何工作；也可以不恢复执行而直接调用 `abort()` 取消。
- **Faulted（故障）**：会话追加失败，例如磁盘已满或 I/O 错误。Harness 停止全部副作用并拒绝所有请求，因为它已无法记录自身行为。日志没有损坏，只是一个有效前缀，与崩溃后相同。修复原因后重新打开并恢复，运行会显示为 Suspended。日志损坏是另一回事：恢复会拒绝，且没有自动继续路径。

### 步骤与检查点

运行中的操作在步骤与检查点之间交替：

```mermaid
flowchart TD
    CP[Checkpoint] --> DW[Flush deferred writes]
    DW --> Q[Consume queued messages]
    Q --> AC{Context too big?}
    AC -->|yes| C[Auto-compact] --> S
    AC -->|no| S[Step]
    S --> More{Tool calls or<br/>queued messages?}
    More -->|yes| CP
    More -->|no| End[before_run_end hook]
    End -->|returned follow-up| CP
    End -->|nothing| F[Finish run]
```

一个步骤：

```mermaid
flowchart LR
    R[Request] -->|retry| R
    R --> A[Assistant response persisted]
    A --> T[Tool batch] --> E[Step end]
```

- 只要步骤包含工具调用，就一定继续到下一个检查点和步骤，让模型看到对应工具结果。
- 运行期间可随时调用 `steer()` 和 `followUp()` 持久排队；接受时追加树中立的 Harness 条目，因此可在步骤中间执行。消息本身在被消费时才成为会话条目。引导消息在下一检查点、下一请求前注入；只有工具续接和引导消息全部耗尽、模型原本将停止时，才消费后续消息。
- 在应用排队消息和延迟写入后，根据下一次请求的预期上下文判断是否自动压缩。
- 没有工具续接或排队消息时运行 `before_run_end`。它可以返回或排入后续消息，且消息一经接受即持久化；之后仍无待处理内容时，运行才结束。

### 恢复执行

恢复执行继续现有运行，绝不创建新运行：

- 入口就是日志结束处，可能在步骤中间（重试请求或对未完成工具批次对账），也可能位于检查点。
- `before_run` 在提示被接受时已经执行，不会再次调用；改为调用 `before_resume`。
- 崩溃前已接受的排队消息和延迟写入仍处于待处理状态，并按正常规则应用。
- 恢复后真正执行的请求和工具工作仍会运行逐请求、逐工具钩子。

## 5. 会话与日志

### 一份日志，两种视图

会话是一份只追加日志。JSONL 直接以每行一个 JSON 对象实现；其他后端可以使用表和索引，只要顺序与语义一致。记录分为会话条目（树）和 Harness 条目（编排）。日志具有全序；树结构只由会话条目上的 `parentId` 决定。

Harness 条目用于异常终止后恢复运行。它们记录已接受操作、已发起提供商请求、已开始工具、排队消息和延迟写入，让新进程判断执行进度并避免重复副作用。正常运行期间不会读取这些条目。

```mermaid
flowchart TB
    subgraph LOG ["log (append order, top to bottom)"]
        direction TB
        h1(["op_started op-1"])
        u1["message user U1"]
        h2(["generation_started"])
        a1["message assistant A1"]
        h3(["tool_started call-1"])
        h4(["queue_enqueued steer S1"])
        t1["message toolResult T1"]
        s1["message user S1"]
        a2["message assistant A2"]
        h5(["op_finished op-1"])
        h1 ~~~ u1 ~~~ h2 ~~~ a1 ~~~ h3 ~~~ h4 ~~~ t1 ~~~ s1 ~~~ a2 ~~~ h5
    end
    u1 -->|parent| a1 -->|parent| t1 -->|parent| s1 -->|parent| a2
```

圆角记录是 Harness 条目：没有 `parentId`，不会成为叶节点，也不进入模型上下文或转录，`SessionTree` 对其不可见。由 `parent` 箭头连接的矩形记录是会话条目，其链条构成树。

由此可得：

- Harness 条目可以在步骤中间追加，例如接受引导或延迟写入，而不影响树顺序。
- 导航、压缩和分叉（第 13 节）只操作树；编排事实不会被压缩边界隐藏，也不会复制到分叉中。
- 旧文件不含 Harness 条目，因此恢复为空闲状态。

### 持久化规则

> 执行副作用前：追加一条意图记录，写明将发生什么以及将产生哪些 ID。副作用完成后：用这些 ID 把结果作为会话条目追加。

不要求多记录原子性。日志的任何前缀都是有效状态：只有意图、没有结果表示正在执行或曾被中断；恢复流程按意图类型决定如何补完，详见第 12 节。

### 上下文只在末尾追加

> 在同一分支的连续请求之间，提供商上下文只会从末尾增长。若把内容插入上一次请求末尾之前，提供商的 KV 缓存会从插入点起失效，从而在不易察觉的情况下成倍增加 token 成本。

这条不变量，而不只是工具调用的相邻性，解释了为何步骤中途的写入必须推迟到检查点：检查点应用写入并消费队列时，只在末尾追加，因此每次请求都能沿用已缓存的前缀。压缩是唯一有意为之的例外——它明确以一次完整缓存失效换取更小的上下文。

运行过程中有两种传递内容的机制，契约有意不同：

- **队列**承载对话意图：`steer` 和 `followUp` 在中止时失效，并把载荷返回给客户端以便重新排队；`nextRun` 会保留。会话条目在内容被消费的位置落盘，也就是模型第一次真正看到它的位置。
- **延迟写入**承载事实：它们在中止后仍然保留，即使处于取消对账期间也会应用。两者都在被接受时持久化。

自定义条目只有通过已注册的投影器才会进入提供商上下文（`entryProjectors`：在构建上下文时把自定义条目转换为上下文消息）；没有投影器时，它不会投影出任何内容，也无法影响缓存。由此还有两个要求：对已经进入上下文的条目，投影器输出必须在多次上下文构建之间保持稳定；若之后才注册投影器，既有条目会在其历史位置重新生效，从而造成一次缓存失效，应用需要自行承担这一影响。

### 预分配 ID

意图条目会携带尚不存在的会话条目 ID，例如 `tool_started.resultEntryId`、`queue_enqueued.target.id` 和操作开始中的初始消息 ID。后续会话条目必须使用完全相同的 ID。预分配 ID 对应条目存在即表示意图已完成；同一 ID 对应不同内容视为损坏。

```ts
/** A session entry payload with its id pre-allocated. parentId and timestamp
    are assigned when the entry is actually appended: it becomes a child of the
    then-current leaf, exactly like a normal append. */
type ProvisionedEntry<T extends SessionTreeEntry = SessionTreeEntry> = Omit<T, "parentId" | "timestamp">;
type ProvisionedMessage = ProvisionedEntry<MessageEntry>;
```

### Harness 条目结构

```ts
interface HarnessEntryBase {
  id: string;
  seq: number;            // position in the chronological log
  ref: string;            // the ref this record belongs to ("main" in a single-ref session)
  timestamp: string;
}
// Session entries carry no ref — the tree is shared between refs (common
// prefixes), so a ref field would fake ownership that does not exist. Which
// ref appended a session entry is derivable: a ref's operation appends a
// chain from its anchor, so membership is parentId linkage into that chain —
// one pass over the bounded tail, in seq order. Leaf records are the
// exception: they carry ref explicitly, they ARE the per-ref pointer.
// Old files: everything reads as "main".
// Entries that belong to an operation carry runId: the id of that operation's
// operation_started entry. Not on the base: queue_enqueued(nextRun) belongs to
// no operation — it targets the next run, and can be accepted while idle.

// The durable acceptance boundary for an operation. Everything decided
// before acceptance is persisted here: before_run output, queued next-run
// consumption, provisioned ids for structural results.
interface OperationStartedEntry extends HarnessEntryBase {
  type: "operation_started";
  sourceLeafId: string | null;      // the ref's leaf at acceptance
  intent:
    | {
        kind: "run";
        /** Prompt + before_run injections, full payloads with provisioned ids. */
        initialMessages: ProvisionedMessage[];
        /** Set iff before_run overrode the system prompt; fixed for the run.
            Absent: the systemPrompt config callback is evaluated per request
            (sees current active tools — mid-run tool changes rebuild the prompt). */
        systemPromptOverride?: string;
        resumeData?: Record<string, JsonValue>;   // per extension id
      }
    | {
        kind: "compaction";
        customInstructions?: string;
        resultEntryId: string;
      }
    | {
        kind: "navigation";
        targetId: string;
        destinationLeafId: string | null;
        summarize: boolean;
        customInstructions?: string;
        label?: string;
        summaryEntryId?: string;
        labelEntryId?: string;
        leafEntryId: string;
      };
}

// Cancellation is durable the moment abort() resolves. Clears this
// operation's steer/follow-up queue items; next-run items survive.
interface OperationCancelledEntry extends HarnessEntryBase {
  type: "operation_cancelled";
  runId: string;
  reason: "user" | "shutdown";
}

// Closes the operation. Cursor-neutral: cannot undo a navigation's leaf move.
// outcome "failed" is a durable, orderly failure: retry attempts exhausted,
// compaction/summary generation permanently failing, required model missing.
// outcome "cancelled" is a structural operation declined by its hook
// (before_compaction/before_navigation cancel). Either way the operation is
// closed; nothing resumes. Distinct from Faulted (section 4): a fault means
// appends fail, so no finish entry can be written and the operation restores
// as suspended instead.
interface OperationFinishedEntry extends HarnessEntryBase {
  type: "operation_finished";
  runId: string;
  outcome: "completed" | "aborted" | "failed" | "cancelled";
  error?: { code: string; message: string };   // safe fields only, no payloads
}

// Appended before each generation cycle the harness bills to a provider — an
// uncertainty marker ("a request may have gone out and been billed") and the
// durable crash-loop bound: attempt counts survive restarts. One entry per
// cycle, even when a cycle makes several physical requests (split-turn
// compaction runs two); recovery granularity is the result entry, so finer
// accounting buys nothing. Position and completion are positional: attempts
// after the newest session entry belong to the current request cycle, and a
// session entry committing closes the cycle. Validation: attempt numbers are
// consecutive within each gap between session entries (a gap is always
// single-purpose — compaction either commits its entry, closing the gap,
// or fails the run). All positional rules are per ref: "newest session
// entry" means the newest session entry chained by this ref's operation
// (parentId membership, see above) — the per-ref partition is what makes
// positional reduction safe under interleaved refs.
interface GenerationStartedEntry extends HarnessEntryBase {
  type: "generation_started";
  runId: string;
  purpose: "step" | "compaction" | "branch_summary";
  attempt: number;                  // 1-based within the current cycle
  model: { provider: string; modelId: string };
}

// Appended after before_tool and validation, before the effect starts.
// assistantEntryId + toolIndex is the durable invocation identity.
interface ToolStartedEntry extends HarnessEntryBase {
  type: "tool_started";
  runId: string;
  assistantEntryId: string;
  toolIndex: number;
  toolCallId: string;
  toolName: string;
  effectiveArgs: Record<string, unknown>;   // post-before_tool
  resultEntryId: string;                    // provisioned
  replay: "never" | "safe";
}

// steer()/followUp()/nextRun() acceptance. The message payload (any
// AgentMessage that converts to a user LLM message) travels here; the session
// entry appears at the consumption point. Steer/follow-up items resolve within
// their run. Next-run items are consumed by the next run-kind operation on the
// same ref, embedded in its operation_started initialMessages; compaction and
// navigation pass through without consuming. Pending items therefore always
// sit after the ref's last run-kind operation_started — recovery never scans
// further back.
interface QueueEnqueuedEntry extends HarnessEntryBase {
  type: "queue_enqueued";
  queue: "steer" | "followUp" | "nextRun";
  /** steer/followUp: their active run. Absent for nextRun — the item belongs
      to no operation until the next run consumes it. */
  runId?: string;
  target: ProvisionedMessage;
}

// SessionTree write or config setter accepted mid-step: message, custom entry,
// label, session name, or config change (model_change, ...). Applied in
// acceptance order at the next checkpoint — live or during recovery, each
// target is appended as a child of the then-current leaf; that is why
// ProvisionedEntry omits parentId.
interface WriteDeferredEntry extends HarnessEntryBase {
  type: "write_deferred";
  runId: string;
  target: ProvisionedEntry;   // full payload, provisioned id
}
```

被阻止、无效或输出截断失败的工具调用不会追加 `tool_started`，因为外部副作用尚未开始；它们会直接生成合成错误结果。

### 日志不变量

恢复时若发现以下任一情况，会把日志判定为损坏：

- 每个 ref 最多只能有一个未匹配的 `operation_started`
- 操作事件必须引用同一 ref 中的现有操作；结束/取消不能早于开始
- 同一 ref 的两个会话条目之间，尝试编号必须从 1 连续递增
- 工具调用标识必须唯一，且对应助手条目存在
- 预分配 ID 不得与不同内容冲突
- 一个 ref 的活动运行只能通过该运行自身的追加操作移动光标

### SessionTree

`SessionTree` 是新增的日志树视图契约。`Session` 同时实现它和下文的日志接口。每个 ref 都公开各自的 Harness 托管 `SessionTree` 视图（`ref.session`；`harness.session` 是 `main` 的视图）：分支范围读取默认从该 ref 的叶节点开始，追加内容串接到该叶节点，且该 ref 有步骤运行时写入会延迟。立即追加会把内容插到在途请求末尾之前，破坏工具调用相邻性和“上下文只在末尾追加”不变量。一个 ref 的视图不会仅因另一个 ref 正忙就延迟写入。独立 `Session` 的写入仍立即应用。

```ts
/** Filters and paging. Omit type to match every entry. */
interface EntryQuery {
  type?: SessionTreeEntry["type"];
  customType?: string;                     // for type: "custom"
  order?: "newestFirst" | "oldestFirst";   // default newestFirst
  limit?: number;
  cursor?: EntryCursor;                    // continue a previous page
}

/** Where a branch scan starts and stops. Defaults: the whole path, leaf to root. */
interface BranchBounds {
  /** Leaf end of the path. Default: the view's ref leaf. Needed to query another branch or an old compaction tail. */
  start?: string;
  /** Scan ends after the first matching entry, inclusive. */
  stopAtType?: SessionTreeEntry["type"];
  stopAtId?: string;
}

// Generic over metadata; finders return Extract<SessionTreeEntry, { type: T }>.
interface SessionTree<TMetadata extends SessionMetadata = SessionMetadata> {
  // Reads — always allowed
  getMetadata(): Promise<TMetadata>;
  getEntry(id: string): Promise<SessionTreeEntry | undefined>;
  getLeafId(): Promise<string | null>;
  getStats(): Promise<SessionStats>;

  // Global facts — latest-wins records outside the tree, not branch-scoped.
  // Setter naming is deliberate: "append" is reserved for tree writes.
  getName(): Promise<string | undefined>;
  setName(name: string): Promise<string>;
  getLabel(id: string): Promise<string | undefined>;
  setLabel(targetId: string, label: string | undefined): Promise<string>;

  /** Session-wide: all branches, log order. */
  findEntries(query?: EntryQuery): Promise<SessionTreeEntry[]>;

  /** Sugar: findEntries with limit 1. */
  findEntry(query?: Omit<EntryQuery, "limit" | "cursor">): Promise<SessionTreeEntry | undefined>;

  /** Branch-scoped: the path start (default leaf) → root. */
  findEntriesOnBranch(query?: EntryQuery & BranchBounds): Promise<SessionTreeEntry[]>;

  /** Sugar: findEntriesOnBranch with limit 1. */
  findEntryOnBranch(query?: Omit<EntryQuery, "limit" | "cursor"> & BranchBounds): Promise<SessionTreeEntry | undefined>;

  // Writes — immediate on standalone Session, deferred while a harness runs.
  // Resolve on durable acceptance; the returned string is the provisioned entry
  // id the session entry will carry when applied. Safe to call from hook and
  // event handlers at any point.
  appendMessage(message: AgentMessage): Promise<string>;   // includes custom app message types
  appendCustomEntry(customType: string, data?: unknown): Promise<string>;

  /** Writes accepted but not yet applied, in acceptance order. Empty on standalone Session. */
  getPendingWrites(): { id: string; entry: SessionTreeEntry }[];
}
```

查询语义：分支扫描从 `start`（默认活动叶节点）沿路径走到根节点，按 `order` 方向遍历，在匹配 `stopAt` 后停止（包含匹配项），再过滤并应用 `limit`/`cursor`：

- `newestFirst` 从叶到根；`stopAtType: "compaction"` 会在**最新**压缩处结束，也就是当前上下文窗口。
- `oldestFirst` 从根到叶；同一查询会在**最早**压缩处结束。边界按遍历方向查找。若要按时间顺序取得最新压缩后的片段，应先用 `newestFirst` 获取再反转；它只是一个上下文窗口，不是大列表。
- `type`/`customType` 过滤结果；`stopAt` 条目只有通过过滤时才返回。
- 这些方法取代 `getBranch()` 和 `getPathToRootOrCompaction()`：构建上下文使用 `findEntriesOnBranch({ stopAtType: "compaction" })`；旧式压缩尾部再调用一次 `start: compaction.parentId, stopAtId: firstKeptEntryId`。
- 扩展模式：有效状态用 `findEntryOnBranch({ type: "custom", customType })`；分支集合用 `findEntriesOnBranch({ type: "custom", customType })`；全局清单用 `findEntries({ type: "custom", customType })`。
- `SessionTree` 不提供光标修改；树导航使用 Harness 上的 `navigateTree()`。

> **读取一致性：** finder 和 `getEntry()` 只返回已提交条目。延迟写入在应用前不进入树；处理器追加后立即查询看不到自己的写入。待处理条目尚无 `parentId`，任何临时叠加位置都只是可能被后续条目推翻的猜测。待处理写入可通过 `getPendingWrites()` 和快照查看，并以预分配 ID 关联。

### Session API 变化

`Session` 实现 `SessionTree`，并增加只供 Harness 和恢复逻辑使用的日志接口：

```ts
class Session<TMetadata> implements SessionTree<TMetadata> {
  appendHarnessEntry(entry: HarnessEntryInput): Promise<HarnessEntry>;
  /** Full chronological log — session and harness entries interleaved. */
  getLog(options?: { afterSeq?: number; limit?: number }): Promise<LogRecord[]>;

  /** Typed harness-entry queries, same shape as the tree finders. SQLite
      serves them from an indexed harness-entry table. */
  findHarnessEntries(query?: { type?: HarnessEntry["type"]; ref?: string; runId?: string; afterSeq?: number; order?: "newestFirst" | "oldestFirst"; limit?: number }): Promise<HarnessEntry[]>;
  findHarnessEntry(query?): Promise<HarnessEntry | undefined>;   // limit 1
}
```

无论会话多长，每个 ref 的恢复读取都有界：通过索引查找该 ref 最新的 `operation_started`/`operation_finished` 定位活动操作；恢复所需的尝试次数、工具开始、待处理队列项和延迟写入都位于操作开始之后，并按 ref 过滤后用范围扫描取得。下一运行的待处理项不会早于该 ref 最近一次运行类型的 `operation_started`，因为接受运行时会消费它们。SQLite 把 ref 和操作类型存为列，因此定位只需索引查找。

对现有契约的修改：

- 删除 `getPathToRootOrCompaction()` 和 `getBranch()`，由 `findEntriesOnBranch` 取代，同时删除 JSONL 与 SQLite 后端重复的遍历逻辑。
- 基于 finder 重写 `buildContext()`：用一次带 `stopAtType: "compaction"` 的分支扫描；如果压缩条目早于嵌入尾部机制，再执行旧式尾部扫描。
- 配置推导移出 `buildContext()`：模型、思考级别和活动工具通过 `findEntryOnBranch` 点查询取得，跨压缩边界仍然正确；它也天然按 ref 生效，因为每个 ref 都从自己的叶节点发起查询。
- 标签和会话名称从树中移除：`LabelEntry` 和 `SessionInfoEntry` 记录不再有 `parentId`，而作为树外的全局“最新值生效”事实存在（单写者保证日志顺序可以作为有效的最终写入顺序）。它们不再出现在分支查询中；读取旧式树条目时会自动转换。分叉处理见第 13 节。
- 叶记录新增 `ref`；一个会话为每个 ref 保存一个叶节点指针。字段缺失时视为 `main`，旧文件即按此方式读取。
- `custom_message` 条目读取时转换为自定义智能体消息，并从写入路径淘汰该条目类型。
- 删除 `getStorage()`：外部无法取得原始存储，全部写入都经过 `Session`，从而维持日志格式假设的单写者。
- JSONL 升级为格式 v4：仍是同一文件、每行一个 JSON 对象，只是会交错写入 Harness 条目。v3 文件无需修改即可加载，Harness 条目为零并恢复为空闲。

存储后端只实现追加、读取和 finder 查询，不了解操作、队列或恢复语义，详见第 14 节。

## 6. Ref

**Ref** 是指向树中某个叶节点的具名可移动指针，以及在该指针上串行执行的工作。它可以理解为 Git 分支与其工作树的结合：名称附着在某个位置上，可随新工作向前推进，也可移到任意位置而不重写历史；同一 ref 同时最多运行一个操作，就像 Git 不允许在两个工作树中检出同一分支。Git 用户还需扩展一个直觉：导航可以把 ref 移到**任意**条目，类似 `git reset`，而不只是向前移动。

```text
tree (shared, append-only)              refs
a ── b ── c ── d                        main → d
      └── e ── f                        slack:1719432.0021 → f
```

- 每个会话都有默认 ref **`main`**。`AgentHarness` 直接实现 ref 接口（第 7 节），因此 `harness.prompt(...)` 就是 `main` 的 prompt。交互式 Pi 永远不会创建第二个 ref；单一活动分支、从上次位置恢复以及 `/tree` 等使用方式都不会改变。
- 嵌入方可以用外部标识创建 ref：例如 Slack 频道对应“会话 + `main`”，每个线程以被提及的条目为锚点建立一个 ref；每封邮件线程也可对应一个 ref。平台 UI 本身就是 ref 选择器，不需要客户端抽象浏览 ref，也无需向最终用户暴露这个术语。
- 每个 ref 独立拥有：叶节点、一个活动操作、`steer`/`followUp`/`nextRun` 队列、待处理延迟写入，以及自己的持久配置视图。模型、思考级别和活动工具都从该 ref 叶节点之后的路径点查询得到，因此两个 ref 可以互不知情地使用不同模型。Harness 级共享内容包括工具实现、资源、流选项和重试策略：注册表与运行时能力共享，激活状态则按 ref 持久并锚定在分支上。
- Ref 是指针，不是容器。删除 ref 只移除名称，不删除任何条目。两个 ref 指向同一条目时，会在下一次追加后分叉。`navigateTree` 只移动一个 ref。
- 多个 ref 可在同一个 Harness 中并行运行：共用一个写者和一份日志，记录交错写入并按 `ref` 分区。跨进程并发仍不在范围内；同一会话的全部流量都应路由到持有该 Harness 的进程。
- 崩溃后，每个存在未完成操作的 ref 都会独立恢复为挂起状态；`create()` 会返回全部此类 ref，详见第 7 节。

**为何 ref 本身不是树。** Harness 条目有意只携带 `ref`，不带父指针。同一 ref 内部的操作是串行的，且只有一个写者，因此按 ref 过滤后，日志顺序就是因果顺序。再增加父指针只会重复 `ref` 加追加顺序已经表达的信息，并额外引入“父节点存在、链条不分叉、链条属于该操作”等校验面，却没有消费者。只有当顺序不再可靠时，父子关系才有价值，例如允许多个写者并发写入同一 ref（本设计明确排除），或在没有全序的情况下复制数据，详见第 17 节。

## 7. 公开 API

```ts
const { harness, suspended } = await AgentHarness.create({ session, models, model, ... });

for (const s of suspended) {
  await harness.ref(s.ref)!.resume();   // or .abort(); interactive pi: 0 or 1, always "main"
}
await harness.prompt("...");
```

现有接口保留。新增内容包括：用 `create()` 替代构造函数；用 `resume()` 继续挂起操作；`watch()` 提供快照（第 8 节）；`hooks`/`events` 取代 `on()`/`subscribe()`（第 9、10 节）。操作接口被提取为 `AgentRef`，而 `AgentHarness` 为 `main` 实现这套接口。操作接口只有一份定义。

```ts
interface AgentHarnessOptions {
  session: Session;
  /** Provider collection for all requests: steps, compaction, branch summaries. */
  models: Models;
  /** model, thinkingLevel, activeToolNames: initial values only. If a ref's
      branch has persisted config entries, the session wins; these apply to fresh
      sessions and refs without config history. An unresolvable persisted model
      surfaces in suspended[].missing / falls back with a warning, mirroring the
      old coding agent. */
  model: Model<any>;
  thinkingLevel?: ThinkingLevel;
  tools?: TTool[];
  activeToolNames?: string[];
  toolContext?: TContext | (() => TContext | Promise<TContext>);
  systemPrompt?: AgentHarnessSystemPrompt;
  resources?: AgentHarnessResources;
  /** Curated provider request options (transport, headers, timeouts, provider-internal retries). Snapshotted at request start. */
  streamOptions?: AgentHarnessStreamOptions;
  /** Harness-level retry for failed requests (steps, compaction, branch summaries). Attempt counts are durable; a restart never resets them. */
  retry?: RetryPolicy;
  compaction?: CompactionSettings;   // enabled, reserveTokens, keepRecentTokens
  steeringMode?: QueueMode;
  followUpMode?: QueueMode;
  /** Converts AgentMessages (including app custom types via CustomAgentMessages)
      to provider messages before each request. Default: exported
      defaultConvertToLlm, handling bashExecution, custom, branchSummary,
      compactionSummary; standard messages pass through. Also used at
      prompt/queue acceptance to validate that a submitted AgentMessage
      converts to a user message. Reordering/pruning is not its job; that is
      transform_context. */
  convertToLlm?: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
}

/** The operation surface of one ref. AgentHarness implements it for main;
    harness.ref(name) returns the same surface for any other ref. */
interface AgentRef {
  readonly name: string;              // "main" on the harness itself
  getLeafId(): Promise<string | null>;

  // Operations. Never throw — they resolve with a result value in every case
  // (see "Results, not exceptions" below). Message forms mirror Agent: any
  // AgentMessage accepted here (and by the queues) must convert to a user LLM
  // message via convertToLlm; validated at acceptance. At most one operation
  // is active per ref; operations on different refs run concurrently.
  prompt(text: string, images?: ImageContent[]): Promise<RunResult>;
  prompt(message: AgentMessage | AgentMessage[]): Promise<RunResult>;   // e.g. sendMessage triggerTurn
  skill(name: string, additionalInstructions?: string): Promise<RunResult>;
  promptFromTemplate(name: string, args?: string[]): Promise<RunResult>;
  compact(options?: { customInstructions?: string; settings?: Partial<CompactionSettings> }): Promise<CompactionRunResult>;
  navigateTree(targetId: string, options?: NavigateTreeOptions): Promise<NavigationRunResult>;

  /** New. Continue this ref's suspended operation to its durable end. */
  resume(): Promise<ResumeResult>;

  /** Existing. Now durable: cancellation is recorded before effects are signalled; returns without waiting for reconciliation. No-op while this ref is idle. */
  abort(): Promise<AbortResult>;

  // Queues (existing) — now durable on resolve, and per ref (nextRun included:
  // consumed by this ref's next run). Payloads are AgentMessage: user messages
  // and custom extension messages (sendMessage deliverAs). As with prompt(),
  // every AgentMessage must convert to a user LLM message via convertToLlm;
  // validated at acceptance.
  steer(text: string, images?: ImageContent[]): Promise<QueueResult>;     // requires active run
  steer(message: AgentMessage): Promise<QueueResult>;
  followUp(text: string, images?: ImageContent[]): Promise<QueueResult>;  // requires active run
  followUp(message: AgentMessage): Promise<QueueResult>;
  nextRun(text: string, images?: ImageContent[]): Promise<QueueResult>;   // any time; was nextTurn()
  nextRun(message: AgentMessage): Promise<QueueResult>;

  // Idle coordination — this ref's idleness.
  waitForIdle(): Promise<void>;              // existing
  runWhenIdle(callback): Promise<void>;      // new; runtime-only, not durable

  // Persisted, branch-anchored config — per ref by construction: session
  // entries on the path behind this ref's leaf, restored by point queries.
  // Setters mid-step become deferred writes on this ref.
  getModel() / setModel(model)
  getThinkingLevel() / setThinkingLevel(level)
  getActiveTools() / setActiveTools(toolNames)    // unknown names reject

  /** This ref's SessionTree view (section 5): branch reads default to this
      ref's leaf, appends chain to it, writes defer while this ref runs.
      Replaces appendMessage(). */
  session: SessionTree;

  /** Scoped: this ref's transcript, run state, queues, and events (section 8). */
  watch(): Promise<{ snapshot: RefSnapshot, start, unsubscribe }>;
}

class AgentHarness implements AgentRef {
  /** Opens the session log, restores state, starts no effects. Replaces the
      constructor. One suspended entry per ref with an unfinished operation. */
  static create(options: AgentHarnessOptions): Promise<{
    harness: AgentHarness;
    suspended: SuspendedOperation[];
  }>;

  // Ref management. Names are app-chosen keys ("slack:1719432.0021").
  ref(name: string): AgentRef | undefined;             // lookup, never creates
  createRef(name: string, at: string | null): Promise<RefResult>;   // anchor at an entry or root
  deleteRef(name: string): Promise<RefResult>;         // pointer only; rejected while its
                                                       // operation is active or suspended;
                                                       // "main" cannot be deleted
  refs(): RefInfo[];

  // Harness-global config — registries and runtime capabilities, shared by
  // all refs. Tool implementations are code and cannot persist; the active
  // set (names) is what persists, per ref.
  getTools() / setTools(tools, activeToolNames?)  // registry; active set applies to main
  getResources() / setResources(resources)
  getStreamOptions() / setStreamOptions(streamOptions)
  getRetryPolicy() / setRetryPolicy(policy)            // new
  getCompactionSettings() / setCompactionSettings(s)   // new
  getSteeringMode() / setSteeringMode(mode)
  getFollowUpMode() / setFollowUpMode(mode)

  /** Session-wide observer: refs inventory snapshot plus the unfiltered event
      stream (section 9). No transcripts — compose with ref.watch() per ref. */
  watchSession(): Promise<{ snapshot: SessionSnapshot, start, unsubscribe }>;

  // Harness-global; every hook/event payload carries ref (sections 9, 10).
  hooks: ...;
  events: ...;

  /** New. Detach cleanly — see semantics below. Does not abort operations; they stay resumable. */
  close(): Promise<void>;
}

interface RefInfo {
  name: string;
  leafId: string | null;
  run: null | { id: string; kind: "run" | "compaction" | "navigation";
                status: "running" | "suspended" | "cancelling" };
}

type RefResult = { ok: true; ref: AgentRef } | { ok: false; outcome: "rejected"; error: ErrorInfo };

interface SuspendedOperation {
  ref: string;
  kind: "run" | "compaction" | "navigation";
  id: string;
  startedAt: string;
  /** For runs: original prompt content (text and images), for display. */
  prompt?: (TextContent | ImageContent)[];
  /** The operation was cancelled pre-crash; resume() completes the abort. Undelivered
      steer/follow-up payloads are returned here — the crash-path equivalent of
      AbortResult — so a client can offer to requeue them. */
  cancelled?: { clearedSteer: AgentMessage[]; clearedFollowUp: AgentMessage[] };
  /** Identities the log references that current config cannot resolve. Non-empty: resume() resolves rejected. */
  missing: { tools: string[]; models: string[] };
}
```

### 返回结果，不抛异常

操作和队列方法永不抛出异常，每次调用都以结果完成；Promise 拒绝表示程序缺陷，而不是业务结果。不变量是：**持久结果**严格对应日志中匹配的 `operation_started` 到 `operation_finished` 记录及事件；`rejected` 表示未写日志；`faulted` 表示日志已无法继续写入。

结果结构：`ok: true` 只携带成功数据；`ok: false` 是所有异常走向的判别联合。典型调用方只检查一次，需要细分时再按 `outcome` 分支处理。

```ts
interface ErrorInfo { code: string; message: string }

/** Failures shared by all methods. */
type Failure =
  | { ok: false; outcome: "rejected"; error: ErrorInfo }
    // the call never became an operation — no runId exists anywhere, the log is untouched
  | { ok: false; outcome: "faulted"; runId?: string; error: ErrorInfo };
    // appends stopped working. runId present: the operation started and restores as
    // suspended after reopening. absent: the fault hit the acceptance append itself.

// finalMessage is defined via the entry→message projection: the run's newest
// message entry that projects to an AssistantMessage. Custom entries project to
// nothing and custom messages project to user messages, so neither can be
// finalMessage by construction. Full transcript content is not duplicated in
// results — it is in the session (branch query scoped to the run) and was
// delivered via events.
type RunResult =
  | { ok: true; runId: string; finalMessage: AssistantMessage }
  | { ok: false; outcome: "aborted"; runId: string; finalMessage: AssistantMessage }  // the aborted closure
  | { ok: false; outcome: "failed";  runId: string; error: ErrorInfo; finalMessage?: AssistantMessage }
    // finalMessage absent when the run failed before any assistant response (e.g. auto-compaction)
  | Failure;

type CompactionRunResult =
  | { ok: true; runId: string; entry: CompactionEntry }
  | { ok: false; outcome: "cancelled" | "aborted"; runId: string }  // hook declined / user abort
  | { ok: false; outcome: "failed"; runId: string; error: ErrorInfo }
  | Failure;

type NavigationRunResult =
  | { ok: true; runId: string; newLeafId: string | null; summaryEntry?: BranchSummaryEntry }
  | { ok: false; outcome: "cancelled" | "aborted"; runId: string }
  | { ok: false; outcome: "failed"; runId: string; error: ErrorInfo }
  | Failure;

type QueueResult =
  | { ok: true }           // durably accepted in the log
  | Failure;

// Runs can never be "cancelled" (no hook vetoes an accepted run);
// kind discriminates which result shape applies.
type ResumeResult =
  | ({ kind: "run" } & RunResult)
  | ({ kind: "compaction" } & CompactionRunResult)
  | ({ kind: "navigation" } & NavigationRunResult);
```

```ts
const result = await harness.prompt("...");
if (!result.ok) {
  showError(result);          // switch on result.outcome for finer handling
  return;
}
render(result.finalMessage);
```

拒绝原因（`error.code`）：`busy`（当前 ref 正忙）、`suspended_pending`、`no_active_run`（该 ref 空闲时调用 steer/follow-up）、`nothing_to_resume`、`missing_identities`（存在 `missing` 时恢复）、`invalid_message`（无法转换为用户消息）、`unknown_skill`、`unknown_template`、`unknown_target`、`unknown_ref`、`ref_exists`、`invalid_ref`（`createRef` 使用了未知锚点或保留名称）、`nothing_to_compact`、`closed`、`faulted`（调用时 Harness 已故障）。

拒绝不等同于 `outcome: "failed"`：`failed` 是持久事实，运行已经发生、可能产生费用，并记录了结束；拒绝表示根本没有事实，没有任何位置出现 runId、没有事件，也没有可恢复内容。调用方处理方式也不同：被拒绝应修正调用或等待；失败表示运行已经结束，应显示错误。故障也不同：修复底层原因后操作可能仍可恢复，声称其已终止会歪曲日志事实。

签名中未直接体现的语义：

- `prompt()`/`skill()`/`promptFromTemplate()` 在运行达到持久结束时完成；有答案时由 `finalMessage` 携带。自动压缩失败或重试耗尽时以 `outcome: "failed"` 完成，不会伪造助手消息作为返回值；转录仍会在自然位置记录错误助手消息。当前 ref 存在活动或挂起操作时返回 `rejected`，挂起操作必须先显式恢复或中止。其他 ref 不受影响。
- `steer()`/`followUp()`/`nextRun()` 在消息被持久接受时完成，而不是消费时。消费规则见第 5 节 `QueueEnqueuedEntry`：steer/follow-up 在所属运行内消费；next-run 项由同一 ref 的下一运行消费，并放在初始消息前。运行开始记录一旦存在，其初始消息就保证最终追加，必要时由恢复流程完成，即使运行随后被取消，已接受内容也不会悄然丢失。希望自行保管内容的客户端可组合使用 `prompt(messages[])`。
- Bash 执行不属于队列项：`!cmd` 和 `!!cmd` 的结果通过 `session.appendMessage()` 追加到转录；空闲时立即写入，运行中成为延迟写入。两者都会持久化并显示；`!!` 设置 `excludeFromContext`，默认 `convertToLlm` 会把它排除在提供商上下文外。
- 持久配置通过分支点查询恢复，例如 `findEntryOnBranch("model_change")`。压缩只截断消息上下文，不截断配置历史；压缩边界之前的配置条目仍然有效。当前 `buildContext` 在重载时会丢失这些信息，旧 coding-agent 通过重放完整路径正确处理。
- 对挂起操作调用 `abort()` 会记录取消并完成对账，不再执行提供商或工具工作。
- 重试分两层：`streamOptions.maxRetries` 处理一次请求内部的提供商传输重试；`retry: RetryPolicy` 处理 Harness 跨失败请求的重试，并持久记录尝试次数。
- 通过 `harness.session` 接受的延迟写入按接受顺序在下一检查点应用。接受和应用均可观察，并通过预分配条目 ID 关联：接受时触发待写事件，配置 getter 也立即更新，快照显示待写项；应用时在检查点用同一 ID 发出正常条目事件，详见第 9 节。Harness 不暴露原始存储；有活动 Harness 时直接写存储违反契约。
- 已故障 Harness 的全部调用都返回 `{ ok: false, outcome: "rejected", error: { code: "faulted" } }`。这里是 rejected 而非 faulted，因为本次调用没有启动任何操作。
- `close()`：拒绝后续调用，向进行中的提供商/工具副作用发信号但不记录持久取消，等待当前追加结束，丢弃迟到的副作用结果并释放写者声明。活动运行会像崩溃后一样恢复为挂起状态，日志无需关闭记录。
- 每个会话只能有一个活动 `AgentHarness`；对已有活动 Harness 的会话调用 `create()` 属于服务层错误。SQLite 会拒绝，JSONL 无法检测。

## 8. 快照与订阅

界面需要当前状态以及此后的每一项变化，中间不能有空档，也包括传输空档：代理 Harness 的服务器必须先把快照交给客户端，再让任何事件上网。`watch()` 在消费者启用交付前会缓冲事件：

```ts
const { snapshot, start, unsubscribe } = await ref.watch();   // harness.watch() = main's

await send(client, { kind: "snapshot", snapshot });      // snapshot is on the wire
start((event) => send(client, event));                   // flush buffer in order, then go live
```

`watch()` 原子捕获快照并开始缓冲。`start(listener)` 按顺序刷新缓冲事件，然后切换到实时交付。每个事件严格按顺序交付一次，不需要序列号，也不存在注册竞态。`unsubscribe()` 无论在 `start()` 前后调用，都会取消订阅并丢弃缓冲。

`watch()` 的作用域是单个 **ref**：只包含该 ref 的转录、运行状态、队列、待处理写入和事件。Slack 线程的渲染器只会看到自己的线程，兄弟 ref 完全不可见，`RefSnapshot` 中也没有 ref 清单。会话级观察器是 `harness.watchSession()`：其快照只包含 ref 清单，即每个 ref 的 `RefInfo` 和挂起详情，不含转录；事件流则是不加过滤的完整流。仪表盘可以组合使用：`watchSession()` 提供总览，为每个打开的线程调用 `ref.watch()`。

```ts
interface RefSnapshot {
  ref: string;
  // Transcript: this ref's branch, oldest first (the context window plus
  // its compaction entry; UIs page further history via session queries)
  transcript: SessionTreeEntry[];
  leafId: string | null;

  run: null | {
    id: string;
    kind: "run" | "compaction" | "navigation";
    status: "running" | "suspended" | "cancelling";
    startedAt: string;
    /** status "suspended" only: what a client needs to offer resume/abort.
        Same data create() returned — duplicated here because a remote UI
        only ever sees the snapshot, not create()'s return value. */
    suspended?: {
      prompt?: (TextContent | ImageContent)[];
      missing: { tools: string[]; models: string[] };
      cancelled?: { clearedSteer: AgentMessage[]; clearedFollowUp: AgentMessage[] };
    };
    /** Live progress, when mid-step. */
    streamingMessage?: AssistantMessage;
    runningTools: {
      /** Unique within the current tool batch; correlates with the tool-call block in the newest assistant message. */
      toolCallId: string;
      toolName: string;
      args: unknown;
      /** Latest streamed partial result, when the tool reports updates. */
      partialResult?: AgentToolResult<unknown>;
    }[];
    retry?: { attempt: number; maxAttempts: number; nextAttemptAt: string };
  };

  queues: { steer: AgentMessage[]; followUp: AgentMessage[]; nextRun: AgentMessage[] };
  pendingWrites: { id: string; entry: SessionTreeEntry }[];

  faulted: boolean;   // harness-wide; mirrored into every ref snapshot
}

interface SessionSnapshot {
  refs: (RefInfo & {
    suspended?: SuspendedOperation;   // resume/abort offer data, per ref
  })[];
  faulted: boolean;
}
```

- 配置（模型、思考级别、活动工具、资源和流选项）不放入快照；getter 始终是最新值，第 9 节的配置事件会通知界面重新读取，保持单一事实来源。
- `streamingMessage` 和 `runningTools` 让步骤中途接入的界面立即渲染：前者是部分助手消息，后者是每个运行工具的最新部分结果，等同于从 `message_update`/`tool_update` 事件累积出的状态。
- 快照中存在 `suspended` 运行时，界面应提供恢复或中止选项。
- 重新连接就是再次调用 `watch()`。连接仍存活的 Harness 时，新快照包含实时进度；只有进程死亡才丢失这些内容。恢复后的 Harness 没有部分流或运行工具，快照改为显示挂起运行；持久转录仍然完整。传输断线后的存续由服务层处理。
- Ref watcher 接收第 9 节的完整事件词汇，但只保留所属 ref 的事件；`watchSession()` 和 `harness.events.on(type, ...)` 接收不加过滤的全部事件。`events.on` 只提供实时事件，不含快照和缓冲。
- 各 watcher 相互独立，都有自己的缓冲和 `start()` 门槛。
- 从不调用 `start()` 的 watcher 会无限缓冲；放弃时务必调用 `unsubscribe()`。

## 9. 事件

一条扁平事件流，由 `harness.events.on(type, listener)` 与 `watch()` 共享。

保证：

- 被动：事件不能改变执行。`watch()` 或 `events.on` 的监听器抛错会被捕获，并通过 `handler_error` 事件和遥测报告，与第 10 节的钩子处理器错误共用通道，绝不写 stdio。监听器处理 `handler_error` 时再次抛错，只报遥测，不重复发事件。
- 有序：流和推送监听器都按进程顺序交付，顺序完全一致。
- 不持久化、不重放；重新连接即创建新的 `watch()`。
- 报告持久事实的事件（`message_end`、`entry_added`、`run_end` 等）只在提交后触发，事件宣布的内容已经可以查询。
- 事件报告钩子转换后的最终有效值。
- 事件载荷可 JSON 序列化且不含秘密，服务器可原样代理给客户端。模型、工具、资源和流选项等活动对象只通过名称/ID 引用，不嵌入载荷。
- 每个事件都带 `ref: string`，无一例外；为简洁起见，后面的目录不会在每个结构中重复列出。每个操作事件还带 `runId`；步骤范围事件带 `stepId`；恢复工作带 `recovery: true`。

### 事件目录

目录由现有 `AgentEvent`、`AgentHarnessOwnEvent` 和 coding-agent `AgentSessionEvent` 词汇整理而来。改变行为的钩子（`before_agent_start`、`context`、`tool_call` 等）不再是事件，移到第 10 节。未特别说明的字段沿用现有含义。

```ts
// Run lifecycle -----------------------------------------------------------

interface RunStartEvent {
  type: "run_start";            // was: agent_start
  runId: string;
}

interface RunResumeEvent {
  type: "run_resume";           // new
  runId: string;
}

interface RunCancelEvent {
  type: "run_cancel";           // was: abort
  runId: string;
  clearedSteer: AgentMessage[];
  clearedFollowUp: AgentMessage[];
}

interface RunEndEvent {
  type: "run_end";              // was: agent_end + settled
  runId: string;
  outcome: "completed" | "aborted" | "failed";
  /** Same definition as RunResult.finalMessage. Transcript deltas were
      already delivered via message/entry events; agent_end.messages is gone. */
  finalMessage?: AssistantMessage;
  error?: ErrorInfo;
}

interface FaultEvent {
  type: "fault";                // new
  code: string;
  message: string;
}

// was: coding-agent ExtensionError via onError. One channel for all
// extension-code failures — hook handlers and event listeners (section 10).
type HandlerErrorEvent = {
  type: "handler_error";
  runId?: string;
  error: string;
  stack?: string;
} & (
  | { kind: "hook"; hook: string }        // hook type
  | { kind: "event"; event: string }      // event type being delivered
);

// Step and retry ----------------------------------------------------------

interface StepStartEvent {
  type: "step_start";           // was: turn_start
  runId: string;
  stepId: string;
}

interface StepEndEvent {
  type: "step_end";             // was: turn_end (also the save-point moment)
  runId: string;
  stepId: string;
  message: AssistantMessage;
  toolResults: ToolResultMessage[];
}

// Retry — unifies harness retry_scheduled/retry_attempt_start/retry_finished
// and coding-agent auto_retry_* / summarization_retry_*. Normal requests emit
// nothing: the UI's busy state spans run_start..run_end (or the
// compaction/navigation brackets). Retry events only surface the exception.

interface RetryScheduledEvent {
  type: "retry_scheduled";      // a request failed, next attempt is pending
  runId: string;
  purpose: "step" | "compaction" | "branch_summary";
  attempt: number;
  maxAttempts: number;
  delayMs: number;
  errorMessage: string;
}

interface RetryStartEvent {
  type: "retry_start";          // the scheduled attempt begins
  runId: string;
  purpose: "step" | "compaction" | "branch_summary";
  attempt: number;
}

interface RetryEndEvent {
  type: "retry_end";            // retrying resolved: success, or final failure
  runId: string;
  purpose: "step" | "compaction" | "branch_summary";
  attempt: number;
  success: boolean;
  finalError?: string;
}

// Messages and tools ------------------------------------------------------

interface MessageStartEvent {
  type: "message_start";
  runId?: string;               // absent for idle SessionTree writes
  message: AgentMessage;
}

interface MessageUpdateEvent {
  type: "message_update";       // only emitted for assistant messages during streaming, as today.
  runId: string;                // AssistantMessageEvent already carries the partial message and
  message: AgentMessage;        // per-block deltas; we add nothing on top.
  assistantMessageEvent: AssistantMessageEvent;
}

interface MessageEndEvent {
  type: "message_end";
  runId?: string;
  message: AgentMessage;
  entryId: string;              // new: the committed session entry
}

interface ToolStartEvent {
  type: "tool_start";           // was: tool_execution_start
  runId: string;
  stepId: string;
  toolCallId: string;
  toolName: string;
  args: unknown;                // effective args, after before_tool
}

interface ToolUpdateEvent {
  type: "tool_update";          // was: tool_execution_update
  runId: string;
  stepId: string;
  toolCallId: string;
  toolName: string;
  partialResult: AgentToolResult<unknown>;
}

interface ToolEndEvent {
  type: "tool_end";             // was: tool_execution_end
  runId: string;
  stepId: string;
  toolCallId: string;
  toolName: string;
  result: AgentToolResult<unknown>;
  isError: boolean;
}

// Session and config ------------------------------------------------------

interface EntryAddedEvent {
  type: "entry_added";          // generalizes coding-agent entry_appended
  entry: SessionTreeEntry;      // non-message entries: custom, label, name, config, compaction, summary
}

interface WritePendingEvent {
  type: "write_pending";        // new — deferred write durably accepted
  runId: string;
  entryId: string;              // provisioned id; entry_added/message_end follows with the same id
  entry: SessionTreeEntry;
}

interface QueueUpdateEvent {
  type: "queue_update";         // per ref — like every event it carries ref;
  steer: AgentMessage[];        // these are that ref's queues
  followUp: AgentMessage[];
  nextRun: AgentMessage[];
}

// Payloads identify the change compactly; clients needing full objects use the
// getters (locally or via their server). streamOptions carries no value: headers
// may hold secrets, transport may be a function.
type ConfigUpdateEvent = {
  type: "config_update";        // was: model_update, thinking_level_update, tools_update, resources_update
} & (
  | { property: "model"; value: { provider: string; modelId: string }; previous: { provider: string; modelId: string } | null }
  | { property: "thinkingLevel"; value: ThinkingLevel; previous: ThinkingLevel }
  | { property: "activeTools"; value: string[]; previous: string[] }
  | { property: "tools"; value: string[]; previous: string[] }          // names
  | { property: "resources"; value: { skills: string[]; promptTemplates: string[] } }  // names
  | { property: "streamOptions" }
  | { property: "retryPolicy"; value: RetryPolicy }
  | { property: "compactionSettings"; value: CompactionSettings }
  | { property: "steeringMode"; value: QueueMode }
  | { property: "followUpMode"; value: QueueMode }
);

// Compaction and navigation ----------------------------------------------

interface CompactionStartEvent {
  type: "compaction_start";     // from coding-agent compaction_start
  runId: string;                // the run for auto, the operation for manual
  reason: "manual" | "threshold" | "overflow";
}

// End events mirror operation_finished.outcome and the result types — one
// vocabulary across log, results, and events.
interface CompactionEndEvent {
  type: "compaction_end";       // was: session_compact + coding-agent compaction_end
  runId: string;
  reason: "manual" | "threshold" | "overflow";
  outcome: "completed" | "cancelled" | "aborted" | "failed";
  entry?: CompactionEntry;      // outcome "completed"
  fromHook: boolean;
  error?: ErrorInfo;            // outcome "failed"
}

interface NavigationStartEvent {
  type: "navigation_start";     // new — operation accepted, summary may generate
  runId: string;                // the navigation operation
  targetId: string;
}

interface NavigationEndEvent {
  type: "navigation_end";       // was: session_tree — the leaf moves atomically here;
  runId: string;                // navigateTree() is the only cursor mutation
  outcome: "completed" | "cancelled" | "aborted" | "failed";
  oldLeafId: string | null;
  newLeafId: string | null;
  summaryEntry?: BranchSummaryEntry;   // outcome "completed", when summarize
  error?: ErrorInfo;                   // outcome "failed"
}
```

### 嵌套关系

开始/结束事件包围对应操作，请求、消息和工具事件发生在两者之间。消费者看到的顺序如下：

```text
run_start
  step_start
    message_start
    message_update*
    message_end          assistant committed
    tool_start / tool_update* / tool_end     per tool call
    message_end          toolResult committed, source order
  step_end
  compaction_start       auto-compaction at a checkpoint, when needed
    entry_added          compaction entry committed
  compaction_end
  step_start ... step_end                    until no continuation
run_end
```

界面的忙碌指示器覆盖整个事件区间：运行是 `run_start` 到 `run_end`；独立操作是 `compaction_start` 到 `compaction_end`，或 `navigation_start` 到 `navigation_end`：

```text
compaction_start         reason: manual        navigation_start
  entry_added            compaction entry        entry_added        summary entry
compaction_end                                  navigation_end       leaf moves here
```

任意区间内的请求失败都会先发出 `retry_scheduled`，下一次尝试发出 `retry_start`，重试最终成功或失败时发出 `retry_end`。首次成功的请求完全不发请求级事件。

恢复工作发出的所有事件还会带 `recovery?: true`。

### 说明

- 不论来源是智能体循环、队列还是 `SessionTree` 写入，每条进入会话的消息都发出消息事件。`message_end` 表示已提交、内容最终确定且用量已知，界面应在此丢弃流式缓冲。工具结果消息在 `tool_end` 后按来源顺序发出 `message_start`/`message_end`。
- 消息发消息事件，其他每个条目发 `entry_added`；两者都只在持久提交后触发。每次条目提交严格触发其中一种。
- 消息/工具事件上的 `runId`/`stepId` 用于关联遥测 Span 和服务端日志。单 Harness 界面可以忽略，因为同时只有一个活动运行。
- 接受取消时发 `run_cancel`；对账完成后发 `run_end`（结果为 `aborted`）。两者之间快照状态为 `cancelling`。
- 提供商请求内部信息（状态、请求头、载荷、耗时）不属于事件，应进入可观测通道和 `after_response` 钩子。

### 新旧对照

| 旧名称（循环 / Harness / coding-agent） | 新名称 |
|---|---|
| `agent_start` | `run_start` |
| `agent_end` | `run_end`（包含 `outcome`、`error`、`finalMessage`；移除 `agent_end.messages`，增量通过消息/条目事件提供） |
| `settled` | `run_end`（结束过程包含稳定化） |
| `abort` | `run_cancel` |
| `turn_start` / `turn_end` | `step_start` / `step_end` |
| `save_point` | 删除，属于内部细节；延迟写入应用通过 `entry_added`/`message_end` 可见 |
| `message_start` / `message_update` / `message_end` | 名称和载荷不变；`message_end` 增加 `entryId` |
| `tool_execution_start` / `_update` / `_end` | `tool_start` / `tool_update` / `tool_end` |
| `after_provider_response` | 不再作为事件；改为 `after_response` 钩子（第 10 节）和可观测性 |
| `retry_scheduled`、`retry_attempt_start`、`retry_finished`（以及 coding-agent 的 `auto_retry_*`、`summarization_retry_*`） | 统一为 `retry_scheduled` / `retry_start` / `retry_end`，通过 `purpose` 区分 |
| `queue_update` | `queue_update`（字段 `nextTurn` 政名为 `nextRun`） |
| `model_update`、`thinking_level_update`、`tools_update`、`resources_update` | `config_update`（包含全部配置属性的判别联合） |
| coding-agent `entry_appended` | `entry_added` |
| — | `write_pending`（新增：延迟写入已接受） |
| `session_compact`（以及 coding-agent 的 `compaction_start`/`_end`） | `compaction_start` / `compaction_end` |
| `session_tree` | `navigation_start` / `navigation_end` |
| coding-agent `session_info_changed`、`thinking_level_changed` | `entry_added` / `config_update` |
| coding-agent 通过 `onError` 报告的 `ExtensionError` | `handler_error` |
| — | `run_resume`、`fault`（新增） |
| `before_agent_start`、`context`、`before_provider_request`、`before_provider_payload`、`tool_call`、`tool_result`、`session_before_compact`、`session_before_tree` | 不再是事件，改为钩子（第 10 节） |

## 10. 钩子

钩子是会等待完成的控制点，可以转换或阻止 Harness 接下来的行为。注册方式与事件一致：

```ts
const off = harness.hooks.on("before_tool", async (event) => {
  if (event.toolName === "bash") return { block: { reason: "not allowed" } };
});
```

所有钩子采用统一语义：

- 钩子在 Harness 级注册；每个钩子事件都带 `ref`，下文结构为简洁起见省略该字段，处理器可据此限定作用域。是否还需要提供 ref 级注册接口，留作第 17 节的开放问题。
- 处理器按注册顺序串行执行；每个转换处理器看到前一个处理器的输出，与当前 `emitHook` 流水线的归并规则一致。
- 钩子处理器抛错不会让运行失败。沿用旧 coding-agent 扩展运行器行为：逐处理器捕获并报告异常，将该处理器视为无返回值，然后继续执行后续处理器。例外是 `before_tool`，它会以关闭方式失败，见下文。已经提交的变更绝不回滚。
- 进入持久状态的钩子结果必须先持久化再继续执行：`before_run` 输出写入操作开始 Harness 条目；`before_tool` 的有效参数写入 `tool_started` Harness 条目。
- 事件只报告钩子处理后的有效值，观察者不会看到处理前状态。

### 钩子目录

```ts
// Run boundaries ----------------------------------------------------------

// was: before_agent_start. Once per run, before durable acceptance.
// Not re-run on retry or resume; its effective output is persisted.
//
// Durable run setup, unlike transform_context: returned messages become
// session entries after the prompt (skill preambles, injected context files);
// the effective system prompt is stored in the operation-start harness entry
// and used for the whole run, including resume. transform_context is
// per-request and ephemeral: it shapes what the provider sees, never what
// the session contains.
interface BeforeRunHook {
  event: {
    prompt: (TextContent | ImageContent)[];
    systemPrompt: string;
    resources: AgentHarnessResources;
  };
  result: {
    /** Persisted as session entries after the prompt. */
    messages?: AgentMessage[];
    /** Persisted as systemPromptOverride in the operation-start harness entry;
        fixed for the whole run. Without an override, the systemPrompt config
        callback is evaluated per request instead. */
    systemPrompt?: string;
    /** Opaque JSON, keyed by extension id, persisted in the operation-start
        harness entry, handed back to before_resume (possibly on another
        machine). For per-run state that would otherwise live in a closure:
        external job ids, idempotency keys, mode flags. Keep it small. */
    resumeData?: JsonValue;
  } | undefined;
}

// New. On resume(), before any effect. Rebuilds process-local extension
// state; must be idempotent (a crash can rerun it). Cannot rewrite the
// accepted prompt or system prompt.
interface BeforeResumeHook {
  event: {
    runId: string;
    kind: "run" | "compaction" | "navigation";
    /** Persisted effective before_run output. */
    prepared: { prompt: (TextContent | ImageContent)[]; systemPromptOverride?: string };
    resumeData?: JsonValue;
  };
  result: void;
}

// was: the actionable part of agent_end/settled. Runs when nothing is
// pending: no tool continuation, no queued messages. Work enqueued here
// (returned or via followUp()) continues the same run: no new
// run_start/run_end pair, same runId, more steps. run_end fires once,
// when this boundary passes with nothing pending.
interface BeforeRunEndHook {
  event: { runId: string; messages: AgentMessage[] };
  result: { followUp?: string } | undefined;   // or call steer()/followUp() directly
}

// Request pipeline ---------------------------------------------------------

// was: context. AgentMessage level, before convertToLlm.
// Pruning, injection, custom-message handling.
interface TransformContextHook {
  event: { messages: AgentMessage[] };
  result: { messages: AgentMessage[] } | undefined;
}

// was: before_provider_request. Provider-neutral request, after conversion.
interface BeforeRequestHook {
  event: {
    model: Model<any>;
    purpose: "step" | "compaction" | "branch_summary";
    attempt: number;
    streamOptions: AgentHarnessStreamOptions;
  };
  result: { streamOptions?: AgentHarnessStreamOptionsPatch } | undefined;
}

// was: before_provider_payload. Provider-specific wire payload. Last stop.
interface BeforePayloadHook {
  event: { model: Model<any>; payload: unknown };
  result: { payload: unknown } | undefined;
}

// was: after_provider_response (observation) + message_end replacement
// (mutation). Runs after the stream finishes, before the assistant message
// is committed. The committed message is what events and the session see.
interface AfterResponseHook {
  event: {
    status: number;
    headers: Record<string, string>;
    message: AssistantMessage;
  };
  result: { message?: AssistantMessage } | undefined;   // must keep role
}

// Tools --------------------------------------------------------------------

// was: tool_call + loop beforeToolCall. After validation, before execution.
// Effective args are persisted in the tool_started harness entry.
interface BeforeToolHook {
  event: {
    toolCallId: string;
    toolName: string;
    args: Record<string, unknown>;
  };
  result: {
    args?: Record<string, unknown>;
    block?: { reason: string };
  } | undefined;
}

// was: tool_result + loop afterToolCall. Patch semantics field-by-field,
// no deep merge, as today.
interface AfterToolHook {
  event: {
    toolCallId: string;
    toolName: string;
    args: Record<string, unknown>;
    content: (TextContent | ImageContent)[];
    details: unknown;
    isError: boolean;
    usage?: Usage;
  };
  result: {
    content?: (TextContent | ImageContent)[];
    details?: unknown;
    isError?: boolean;
    usage?: Usage;
    terminate?: boolean;
  } | undefined;
}

// Structural operations ----------------------------------------------------

// was: session_before_compact. Cancel, adjust, or supply the summary.
interface BeforeCompactionHook {
  event: {
    reason: "manual" | "threshold" | "overflow";
    preparation: CompactionPreparation;
    customInstructions?: string;
  };
  result: { cancel?: boolean; compaction?: CompactResult } | undefined;
}

// was: session_before_tree. Cancel, adjust, or supply the branch summary.
interface BeforeNavigationHook {
  event: { targetId: string; preparation: TreePreparation };
  result: {
    cancel?: boolean;
    summary?: { summary: string; details?: unknown; usage?: Usage };
    customInstructions?: string;
    replaceInstructions?: boolean;
    label?: string;
  } | undefined;
}
```

### 失败语义

旧 coding-agent 会捕获每个扩展处理器错误，包装为 `ExtensionError` 并发给 `onError` 监听器，跳过该处理器贡献后继续；扩展缺陷不会终止运行。只有旧 pi-agent Harness 的 `emitHook` 会把错误重新抛入运行，本设计取消该行为。

新 Harness 保留这一模式：

- 默认适用于全部钩子：跳过抛错处理器，发出 `handler_error`，随后用上一个有效值继续运行剩余处理器。
- `before_tool` 采用关闭式失败：处理器抛错会阻止工具，提交错误工具结果后继续运行。不能因策略处理器损坏而放行它本来可能阻止的工具。

报告方式：第 9 节的 `handler_error` 加遥测，钩子处理器和事件监听器共用一条通道。为防递归，监听器处理 `handler_error` 时再抛错只记遥测。

### 重试和恢复时的重放规则

| 钩子 | 新运行 | 请求重试 | 恢复 | 输出是否持久化 |
|---|---|---|---|---|
| `before_run` | 一次 | 否 | 否 | 是（操作开始） |
| `before_resume` | 否 | 否 | 是，必须幂等 | 否 |
| `transform_context` | 每次请求 | 是 | 是 | 否 |
| `before_request` | 每次请求 | 是 | 是 | 否 |
| `before_payload` | 每次请求 | 是 | 是 | 否 |
| `after_response` | 每次响应 | 每次响应 | 每次响应 | 通过已提交消息 |
| `before_tool` | 每次调用 | 不适用 | 对结果不确定的不安全工具不执行 | 是（工具开始） |
| `after_tool` | 每个实际执行结果 | 不适用 | 安全重放时执行 | 通过已提交结果 |
| `before_compaction` | 每次压缩 | 否 | 结果已提交时不执行 | 通过已提交条目 |
| `before_navigation` | 每次导航 | 否 | 结果已提交时不执行 | 通过已提交条目 |
| `before_run_end` | 每个结束边界 | 不适用 | 恢复抵达的结束边界，跨崩溃可能重复 | 通过持久后续消息 |

只有工作本身重做时才重跑钩子；已经持久化的有效输出绝不重新计算。

### 新旧对照

| 旧名称（Harness / 循环 / coding-agent） | 新名称 |
|---|---|
| `before_agent_start` | `before_run` |
| `context` / 循环 `transformContext` | `transform_context` |
| `before_provider_request` | `before_request` |
| `before_provider_payload` | `before_payload` |
| `after_provider_response` + coding-agent 的 `message_end` 替换 | `after_response` |
| `tool_call` / 循环 `beforeToolCall` | `before_tool` |
| `tool_result` / 循环 `afterToolCall` | `after_tool` |
| `session_before_compact` | `before_compaction` |
| `session_before_tree` | `before_navigation` |
| 会排队工作的 `agent_end` / `settled` 处理器 | `before_run_end` |
| — | `before_resume`（新增） |

## 11. 执行轨迹

以下展示钩子、事件和持久追加如何交错。图例：

```text
H   hook (awaited)
E   event (passive)
CS  durable append: session entry (tree)
CH  durable append: harness entry (orchestration, schemas: section 5)
X   process dies
```

除最后一项外，下面的轨迹都描述单 ref 会话；记录和事件中的 `ref: "main"` 均省略。

### 简单运行：一次工具调用

```text
   prompt("fix the bug")
H  before_run                              may inject messages, transform system prompt
CH operation_started → E run_start         op-1, prepared output persisted
CS message user → E message_start, message_end
E  step_start                              step-1
H  transform_context
H  before_request
H  before_payload
CH generation_started                before the billable request
E  message_start                           assistant streaming begins
E  message_update*
H  after_response                          may replace the assistant message
CS message assistant [tool call] → E message_end
H  before_tool                             may mutate args or block
CH tool_started                            effective args persisted
E  tool_start
E  tool_update*
H  after_tool                              may patch the result
E  tool_end
CS message toolResult → E message_start, message_end
E  step_end
   checkpoint: deferred writes, queues, compaction — nothing pending
E  step_start                              step-2
H  transform_context / before_request / before_payload
CH generation_started
E  message_start, message_update*
H  after_response
CS message assistant "done" → E message_end
E  step_end
H  before_run_end                          returns nothing
CH operation_finished → E run_end          outcome: completed
```

### 工具运行期间加入引导消息

```text
E  tool_start                              tool executing
   steer("focus on tests")                 caller resolves at CH
CH queue_enqueued → E queue_update         tree-neutral, mid-step is fine
E  tool_end
CS message toolResult → E message_start, message_end
E  step_end
   checkpoint consumes steering
CS message user "focus on tests" → E message_start, message_end, queue_update
E  step_start                              next request sees the steering message
```

在 `queue_enqueued` 前崩溃：引导消息尚未被接受，调用方 Promise 也未完成。在其后崩溃：恢复流程找到尚无目标消息的队列项并交付。

### before_run_end 产生后续消息

```text
E  step_end
H  before_run_end                          handler calls followUp("now write tests")
CH queue_enqueued → E queue_update         durable before the hook returns
   run continues — same runId, no new run_start
CS message user "now write tests" → E message_start, message_end
E  step_start ...
H  before_run_end                          runs again after those steps; returns nothing
CH operation_finished → E run_end          exactly one, outcome: completed
```

### 请求失败与重试

```text
CH generation_started                attempt 1
   provider fails (overloaded)
E  retry_scheduled                          attempt 1, delayMs
E  retry_start                              attempt 2
H  transform_context / before_request / before_payload    re-run per attempt
CH generation_started                attempt 2 — durable count survives restarts
E  message_start, message_update*
E  retry_end                                success: true
CS message assistant → E message_end
```

退避期间崩溃：恢复读取两条尝试记录，并从第 3 次继续；计数绝不重置。

### 工具运行期间中止

```text
E  tool_start                              tool executing
   abort()                                 caller resolves after CH + signal
CH operation_cancelled → E run_cancel      cleared steer/follow-up items returned
   tool signalled; reconciliation in background
CS message toolResult → E message_start, message_end     synthetic "interrupted", or real if it finished
CS message assistant → E message_start, message_end      stopReason: aborted — provider-valid closure
CH operation_finished → E run_end          outcome: aborted
```

### 步骤之间自动压缩

```text
E  step_end
   checkpoint: prospective context too big
E  compaction_start                        reason: threshold
H  before_compaction                       may cancel or supply the summary
CH generation_started                purpose compaction — skipped if hook supplied
CS compaction entry → E entry_added
E  compaction_end
E  step_start                              next request uses compacted context
```

### 工具执行中崩溃，在另一台机器恢复

```text
CS message assistant [tool call] → E message_end
CH tool_started                            replay: never
X  machine dies mid-execution

   — new machine —
   AgentHarness.create(...)                suspended: { kind: "run", ... }
H  before_resume                           receives persisted resumeData; idempotent
   resume()
E  run_resume
CS message toolResult → E message_start, message_end    synthetic "interrupted", not re-run; recovery: true
E  step_end                                recovery: true
E  step_start                              run continues normally from here
H  transform_context / before_request / before_payload
CH generation_started
...
```

不会重跑：`before_run`（已持久化），以及被中断调用的 `before_tool`（决策已持久化在 `tool_started`）。若工具声明 `replay: safe`，则使用持久化的有效参数重新执行，而不是生成合成结果。

### 请求中途崩溃

```text
CH generation_started                attempt 1
X  dies mid-stream — partial tokens lost, never persisted

   — restore + resume —
E  run_resume
H  transform_context / before_request / before_payload
CH generation_started                attempt 2: same step, durable attempt count
E  message_start ...
```

### 带摘要的导航与崩溃窗口

```text
   navigateTree(target, { summarize: true })
CH operation_started → E navigation_start  destination + provisioned summary/leaf ids
H  before_navigation                       may cancel (→ finished cancelled) or supply the summary
CH generation_started                purpose branch_summary — skipped if hook supplied
CS leaf entry → E entry_added              cursor moves — the atomic boundary
CS branch_summary entry → E entry_added
CH operation_finished → E navigation_end   old/new leaf, summary
```

在叶条目前崩溃：旧分支仍活动，恢复会完成导航。在叶条目后崩溃：目标已活动，恢复只追加缺失的摘要或结束记录。任何前缀都是有效树。

### 请求进行中延迟写入可投影内容（上下文只在末尾追加）

```text
CH generation_started                      request in flight; context tip is user U1
   handler calls session.appendMessage(M)  a custom message that projects into context
CH write_deferred → E write_pending        durable acceptance; M is not in the tree yet
CS message assistant A1 → E message_end    provider cached prefix [.., U1, A1]
E  step_end
   checkpoint applies deferred writes
CS message M → E message_start, message_end   tail append, after A1
E  step_start                              next context [.., U1, A1, M, ...] — prefix intact
```

如果立即追加 M，序列会变成 `[.., U1, M, A1]`：虽然提供商可以接受，但从 M 开始的 KV 缓存会在不易察觉的情况下失效，而且转录会错误地表现为 A1 已经看过 M。检查点同时避免了这两个问题，符合第 5 节“上下文只在末尾追加”的要求。没有投影器的自定义**条目**不受该问题影响，因为它不会投影出任何内容，也就无法改变提供商视图；但为保持规则统一，它仍然会延迟写入。

### 两个 ref 交错写入日志

```text
   main: prompt("fix the bug")     slack:t1: prompt("summarize this thread")
CH operation_started   ref=main
CH operation_started   ref=slack:t1
CH generation_started  ref=main       attempt 1 for main's cycle
CH generation_started  ref=slack:t1   attempt 1 for t1's cycle — no interference
CS message assistant                  chained on main's branch (no ref field —
CS message assistant                  chained on t1's branch    membership by parentId)
CH operation_finished  ref=slack:t1 → E run_end (ref slack:t1)
CH operation_finished  ref=main     → E run_end (ref main)
```

不同 ref 的记录可以在日志中自由交错。每次归并都先按 ref 过滤；在单个 ref 内，第 5 节的单写者位置规则仍保持不变。两个运行除了写者和各自锚点之前共享的树前缀外，不共享任何状态。

## 12. 恢复

### 还原

`AgentHarness.create()` 把日志归并为 Harness 状态，不执行任何提供商或工具副作用，也不追加内容。归并会为每个 ref 分别执行一次，各 ref 独立恢复；下面的流程以单个 ref 为单位，所有读取都按 ref 过滤：

```mermaid
flowchart TD
    O[open session, enumerate refs] --> A{ref has unmatched<br/>operation_started?}
    A -->|no| I[ref Idle]
    I --> NR[collect ref's pending next-run items]
    A -->|yes| T[read ref's tail: seq > opStart]
    T --> V{tail valid?}
    V -->|no| X[corruption error]
    V -->|yes| M[resolve model/tool identities]
    M --> S[ref Suspended]
```

恢复永远不读取完整日志。第 5 节不变量分两处保证：存储在追加时通过 ID 唯一、seq 单调等约束阻止非法记录进入；恢复时只校验实际读取的范围。JSONL 打开时本就读取并顺带校验完整文件；SQLite 无需这样做。

具体步骤：

1. **单操作检查。** 对每个 ref，`count(operation_started) − count(operation_finished) ≤ 1`，通过按 ref 分组的索引聚合完成。同一 ref 上未匹配操作超过一个即报损坏，不自动修复。
2. **定位活动操作。** 通过索引查找该 ref 最近一条未匹配 `operation_finished` 的 `operation_started`。
3. **空闲路径。** 没有活动操作则该 ref 为空闲。待处理 next-run 项，是该 ref 最近一次运行类型 `operation_started` 之后、目标 ID 尚无条目的 `queue_enqueued(nextRun)`，通过点查询确认。随后结束。
4. **挂起路径。** 读取该 ref 在操作开始后的尾部（`seq > opStart.seq`，按 ref 过滤的范围扫描）并归并：
   - 取消：是否存在 `operation_cancelled`
   - 尝试：该 ref 链中最新会话条目之后的尾部尝试次数（通过 `parentId` 判断归属），即当前请求周期
   - 工具：`tool_started` 条目，以及各自的 `resultEntryId` 是否存在
   - 队列：目标 ID 尚无条目的 `queue_enqueued`；取消后 steer/follow-up 失效
   - 延迟写入：按接受顺序收集目标 ID 尚无条目的 `write_deferred`
   - 初始消息：操作开始中预分配的哪些 ID 已存在

   在尾部范围内校验尝试编号连续、工具标识唯一、被引用助手条目存在、预分配目标一致；违反即报损坏。
5. **解析标识。** 用当前配置解析操作开始和尾部中持久化的模型引用与工具名称，结果写入对应挂起项的 `missing`。
6. 返回 `{ harness, suspended }`；每个存在挂起操作的 ref 对应一个 `SuspendedOperation`。此时尚未执行任何工作。

旧会话没有 Harness 条目，因此恢复为空闲，即使转录末尾看起来还能继续。

### Harness 状态

活动和恢复场景共用一份内存工作状态。不变量是：**`state` 始终等于日志归并结果。** 正常执行期间 Harness 不查询日志；每次被接受的追加都在执行追加的同一串行区段内更新 `state`。恢复只需从日志重新计算同一记录。

各类追加的更新规则会应用到执行追加的 ref（实时运行时直接知道；恢复时通过链条归属判断）：`generation_started` 增加 `requestAttempts`；任意会话条目把该 ref 的 `requestAttempts` 重置为 0；助手消息设置 `toolBatch`，没有调用时清除；工具结果标记对应调用已解决；`queue_enqueued` 推入相应待处理列表；队列目标或延迟写入目标落地后移除待处理项；`write_deferred` 推入 `pendingWrites`；`operation_cancelled` 设置 `cancelled`；`operation_started`/`operation_finished` 设置或清除该 ref 的 `operation`。

```ts
interface HarnessState {
  /** One slot per ref; the structure below is per ref. */
  refs: Map<string, RefState>;
}

interface RefState {
  leafId: string | null;

  operation: null | {
    id: string;
    kind: "run" | "compaction" | "navigation";
    sourceLeafId: string | null;
    intent: OperationStartedEntry["intent"];
    cancelled: boolean;                          // operation_cancelled present

    /** Provisioned initial messages whose ids have no entry, in order. Runs only. */
    missingInitialMessages: ProvisionedMessage[];

    /** Attempts already made for the current request cycle — there is never
        more than one live. Incremented on generation_started; reset to 0
        whenever a session entry commits (the transcript advanced, the next
        request asks a different question). Restore seeds it during the tail
        reduction: same two rules applied left to right. */
    requestAttempts: number;

    /** This run's newest assistant message with tool calls, if any, with per-call state. */
    toolBatch: null | {
      assistantEntryId: string;
      calls: {
        toolIndex: number;
        toolCallId: string;
        started: ToolStartedEntry | null;
        resultExists: boolean;
      }[];
    };

    /** Accepted, unconsumed, in acceptance order. Dead (returned via suspended.cancelled) if cancelled. */
    pendingSteer: ProvisionedMessage[];
    pendingFollowUp: ProvisionedMessage[];
    /** Accepted, unapplied, in acceptance order. Survive cancellation. */
    pendingWrites: ProvisionedEntry[];

    /** Structural targets: does an entry with the provisioned id exist? */
    targets: { result?: boolean; leaf?: boolean; summary?: boolean; label?: boolean };
  };

  /** This ref's queue_enqueued(nextRun) after its last run-kind operation start, targets absent. */
  pendingNextRun: ProvisionedMessage[];
}
```

### 恢复分派

下方代码即规范。它在单个 ref 的上下文中运行：`resume()` 是 `AgentRef` 方法，`state` 是该 ref 的 `RefState`，`op` 是其中的操作；不同 ref 的流程可以并行执行，只在日志追加路径上串行化。两个错误类用于控制流程：`RunFailed` 表示有序的持久失败，会转换为 `operation_finished(failed)`；`AppendFailed` 表示存储失效，会转入故障状态，无法写结束条目。两者都不会逃逸到 API 调用方。

```ts
async function resume(): Promise<ResumeResult> {   // per ref
  if (suspended.missing.tools.length || suspended.missing.models.length) {
    return { ok: false, outcome: "rejected", error: { code: "missing_identities", message: ... } };
  }
  events.emit({ type: "run_resume", runId: op.id, recovery: true });
  switch (op.kind) {
    case "run":        return { kind: "run",        ...await runProcedure() };
    case "compaction": return { kind: "compaction", ...await compactionProcedure() };
    case "navigation": return { kind: "navigation", ...await navigationProcedure() };
  }
}
```

实时路径和恢复路径运行**相同**过程：`prompt()` 追加 `operation_started` 后调用 `runProcedure()`；`resume()` 在日志已有操作记录时调用它。`abort()` 也一样：恢复中的操作就是运行中的操作，正常追加取消、向副作用发信号、由 `cancellationPath()` 对账，最后 `resume()` 以 `outcome: "aborted"` 完成。以下辅助函数保证所有位置都能安全重入：

```ts
/** Append a provisioned session entry unless an entry with its id already exists. */
async function appendIfMissing(target: ProvisionedEntry): Promise<void> {
  if (!(await session.getEntry(target.id))) {
    await appendSessionEntry(target);        // → message/entry events, recovery-flagged during resume
  }
}
```

恢复期间 watcher 先获得快照，再接收全部带 `recovery: true` 的事件：

| 情况 | 快照显示 | resume() 期间事件 |
|---|---|---|
| 运行，步骤中途 | `run.status: "suspended"` | `run_resume` → 对账追加的消息事件（初始消息、合成结果）→ 正常步骤/消息/工具事件 → `run_end(outcome)` |
| 运行，崩溃前已取消 | `"suspended"`；载荷位于 `suspended.cancelled` | `run_resume` → 合成结果与中止闭合的消息事件 → `run_end(aborted)`。不再发第二个 `run_cancel`，接受取消的事件在崩溃前已经发出 |
| 压缩 | `run.kind: "compaction"`、`"suspended"` | `run_resume` → 重新发 `compaction_start` 以平衡区间 → `entry_added` → `compaction_end` |
| 导航 | 同样模式 | `run_resume` → 重新发 `navigation_start` → 每个叶/摘要/标签对应 `entry_added` → `navigation_end` |

恢复后的结构操作会重新发开始事件并带 `recovery: true`，使中途接入的界面始终看到配对的开始/结束事件。

恢复产生的每次追加都是普通追加，并按第 9 节规则发出普通事件：消息发消息事件，其他条目发 `entry_added`，结束发 `run_end`/`compaction_end`/`navigation_end`；每个事件都带 `recovery: true`。

### 运行过程

```ts
async function runProcedure(): Promise<RunResult> {
  try {
    // Initial messages — unconditional, even when cancelled below:
    // accepted content is never dropped.
    for (const msg of op.intent.initialMessages) await appendIfMissing(msg);

    if (state.cancelled) return await cancellationPath();

    if (state.toolBatch?.calls.some((c) => !c.resultExists)) {
      await reconcileToolBatch(state.toolBatch);
    }

    return await driverLoop();
  } catch (err) {
    return await handleRunError(err);
  }
}

async function handleRunError(err: unknown): Promise<RunResult> {
  if (err instanceof RunFailed) {
    await appendHarnessEntry({ type: "operation_finished", outcome: "failed", error: err.info });
    // newestAssistantProjection() is run-scoped: newest message entry appended
    // after operation_started that projects to an AssistantMessage. May be undefined.
    const finalMessage = newestAssistantProjection();
    events.emit({ type: "run_end", runId: op.id, outcome: "failed", error: err.info, finalMessage });
    return { ok: false, outcome: "failed", runId: op.id, error: err.info, finalMessage };
  }
  enterFaultedState(err);   // AppendFailed, or a bug — either way we cannot safely continue
  events.emit({ type: "fault", code: ..., message: ... });
  return { ok: false, outcome: "faulted", runId: op.id, error: errorInfo(err) };
}
```

不存在单独的“生成中途崩溃”情况：生成被中断意味着结果条目不存在，`driverLoop()` 会开始下一次生成，并根据持久化尝试次数决定重试还是抛出 `RunFailed`。自动压缩中途崩溃也一样，循环会重新评估检查点。

### 驱动循环

新运行和恢复运行使用同一循环；各处都使用 `appendIfMissing`，因此循环中途崩溃后可安全重入：

```ts
async function driverLoop(): Promise<RunResult> {
  while (true) {
    // ── checkpoint ─────────────────────────────────────────────
    for (const write of state.pendingWrites) await appendIfMissing(write.target);
    for (const msg of takeQueued(state.pendingSteer, config.steeringMode)) {
      await appendIfMissing(msg);
    }
    if (await contextOverLimit()) await autoCompact();      // may throw RunFailed

    // ── step, while the model owes a response ─────────────────────────
    if (needsAssistantResponse()) {          // newest run message is user/steering/toolResult
      const assistant = await requestAssistant();           // may throw RunFailed
      if (hasToolCalls(assistant)) await executeToolBatch(assistant);
      continue;                              // every step ends in a fresh checkpoint
    }

    // ── follow-ups ──────────────────────────────────────────────
    const followUps = takeQueued(state.pendingFollowUp, config.followUpMode);
    if (followUps.length > 0) {
      for (const msg of followUps) await appendIfMissing(msg);
      continue;
    }

    // ── finish boundary ────────────────────────────────────────
    const result = await hooks.run("before_run_end", { runId: op.id, messages: runMessages() });  // this run's messages
    if (result?.followUp) await harness.followUp(result.followUp);
    if (hasPendingWork()) continue;          // hook enqueued something → keep going

    await appendHarnessEntry({ type: "operation_finished", outcome: "completed" });
    const finalMessage = newestAssistantProjection();
    events.emit({ type: "run_end", runId: op.id, outcome: "completed", finalMessage });
    return { ok: true, runId: op.id, finalMessage };
  }
}

async function requestAssistant(): Promise<AssistantMessage> {
  while (true) {
    // Retrying the same position grows the count; any committed session entry
    // resets it. Seeded from the log at restore, so the bound survives
    // restarts (see HarnessState.requestAttempts).
    const attempt = state.requestAttempts + 1;
    if (attempt > config.retry.maxAttempts) {
      await appendSessionEntry(errorAssistantMessage());    // transcript records the give-up
      throw new RunFailed({ code: "retries_exhausted", message: ... });
    }

    // Effective system prompt, per request: the persisted before_run override
    // if set, else the systemPrompt config callback evaluated fresh — it sees
    // current active tools, preserving the old mid-run rebuild behavior.
    const systemPrompt = op.intent.systemPromptOverride ?? await evalSystemPromptConfig();
    const context = await hooks.run("transform_context", { messages: await contextMessages() });
    const options = await hooks.run("before_request", { model, purpose: "step", attempt, streamOptions });
    // before_payload runs inside the provider call, on the wire payload

    await appendHarnessEntry({ type: "generation_started", purpose: "step", attempt, ... });
    try {
      const response = await streamRequest(context, options);        // → message_start/update events
      const final = (await hooks.run("after_response", response))?.message ?? response.message;
      await appendSessionEntry(assistantEntry(final));               // → message_end
      return final;
    } catch (err) {
      if (!isRetryable(err)) {
        await appendSessionEntry(errorAssistantMessage(err));
        throw new RunFailed(errorInfo(err));
      }
      events.emit({ type: "retry_scheduled", attempt, delayMs: backoff(attempt), ... });
      await sleep(backoff(attempt));
      events.emit({ type: "retry_start", attempt: attempt + 1, ... });
    }
  }
}

async function autoCompact(): Promise<void> {
  events.emit({ type: "compaction_start", runId: op.id, reason: "threshold" });
  const prep = prepareCompaction(await contextEntries());
  const hook = await hooks.run("before_compaction", { reason: "threshold", preparation: prep });
  if (hook?.cancel) {
    events.emit({ type: "compaction_end", runId: op.id, outcome: "cancelled", ... });
    return;                                  // run continues; overflow, if it comes, fails the step
  }
  const result = hook?.compaction ?? await generateBounded("compaction", prep);  // may throw RunFailed
  await appendSessionEntry(compactionEntry(result));       // → entry_added
  events.emit({ type: "compaction_end", runId: op.id, outcome: "completed", entry, fromHook: !!hook?.compaction, ... });
}
```

唯一无法判断、需由策略决定的场景：日志结束于“最终助手消息已提交且无待处理内容”。恢复进入 `driverLoop()` 并抵达结束边界，因此会运行 `before_run_end`，但无法知道崩溃前是否已经运行过。策略是：每次实际抵达结束边界都触发钩子，因此跨崩溃可能重复。不能重复执行的处理器需保存自己的持久标记（resumeData 或自定义条目）。这是重新评估边界，不是重放被中断处理器，不违反第 1 节非目标。

### 工具批次对账

```ts
async function reconcileToolBatch(batch: ToolBatch): Promise<void> {
  for (const call of batch.calls) {                        // assistant source order
    if (call.resultExists) continue;                       // committed, incl. hook-patched content

    if (call.started) {
      // tool_started exists ⇒ before_tool and validation already ran and
      // cleared this invocation; effective args and the not-blocked decision
      // are the durable outcome.
      if (call.started.replay === "safe") {
        const result = await executeTool(call.started.toolName, call.started.effectiveArgs);
        const patched = await hooks.run("after_tool", { ...call, ...result });
        await appendIfMissing(toolResultEntry(call.started.resultEntryId, patched ?? result));
      } else {
        // replay "never": the effect may or may not have happened; running it
        // again is worse than admitting that. No hooks run.
        await appendIfMissing(syntheticToolResult(call.started.resultEntryId, "interrupted"));
      }
    } else {
      // never began: full normal path
      await executeToolCallNormally(call);   // validate → before_tool → block? error result
                                             // : tool_started → execute → after_tool → result
    }
  }
  // The step then ends normally; the model sees every call answered.
}
```

合成的“已中止”结果只存在于 `cancellationPath()`；运行即将结束时不会执行待处理调用。

### 取消路径

实时调用 `abort()` 后进入；或者恢复时存在 `operation_cancelled`、但尚无 `operation_finished` 时进入，说明进程死在取消和对账结束之间：

```ts
async function cancellationPath(): Promise<RunResult> {
  // initial messages were already appended by runProcedure()

  for (const call of state.toolBatch?.calls ?? []) {       // source order
    if (call.resultExists) continue;
    await appendIfMissing(syntheticToolResult(
      call.started ? call.started.resultEntryId : provisionResultId(call),
      call.started ? "interrupted" : "aborted",            // post-crash there is nothing to salvage
    ));
  }

  for (const write of state.pendingWrites) await appendIfMissing(write.target);  // facts survive abort

  // The transcript always records how the run ended — including the
  // no-assistant-yet case (cancelled during the first request).
  if (!newestRunAssistantIsAborted()) {
    await appendSessionEntry(abortedClosureMessage());
  }

  await appendHarnessEntry({ type: "operation_finished", outcome: "aborted" });
  const finalMessage = newestAssistantProjection();        // the aborted closure
  events.emit({ type: "run_end", runId: op.id, outcome: "aborted", finalMessage });
  return { ok: false, outcome: "aborted", runId: op.id, finalMessage };
}
```

steer/follow-up 项未交付即失效，其载荷已通过实时 `AbortResult` 或恢复时的 `suspended.cancelled` 暴露，客户端可重新排队；next-run 项保留。

### 压缩过程

实时 `compact()` 与恢复共用同一过程：实时路径先追加 `operation_started`；恢复路径进入时记录已存在，并根据目标跳过已完成部分。`before_compaction` 始终在 `operation_started` 后运行，实时和恢复契约一致；任何持久操作最终都会有持久结果。

```ts
async function compactionProcedure(): Promise<CompactionRunResult> {
  try {
    // op.persisted is runtime-only (not in HarnessState): false when the live
    // call enters before its operation_started entry exists, true on resume.
    if (!op.persisted) await appendOperationStarted();               // live entry point
    events.emit({ type: "compaction_start", runId: op.id, reason }); // re-emitted on resume

    if (!state.targets.result) {
      const hook = await hooks.run("before_compaction", { reason, preparation, customInstructions });
      if (hook?.cancel) {
        await appendHarnessEntry({ type: "operation_finished", outcome: "cancelled" });
        events.emit({ type: "compaction_end", runId: op.id, outcome: "cancelled", ... });
        return { ok: false, outcome: "cancelled", runId: op.id };
      }
      const result = hook?.compaction
        ?? await generateBounded("compaction", preparation);         // may throw RunFailed
      await appendSessionEntry(compactionEntry(op.intent.resultEntryId, result));
    }

    await appendHarnessEntry({ type: "operation_finished", outcome: "completed" });
    events.emit({ type: "compaction_end", runId: op.id, outcome: "completed", entry, ... });
    return { ok: true, runId: op.id, entry };
  } catch (err) {
    return await handleStructuralError(err);
  }
}

// Structural twin of handleRunError. The failed path still emits the end
// event so the start/end bracket balances for every outcome.
async function handleStructuralError(err: unknown) {
  const endEvent = op.kind === "compaction" ? "compaction_end" : "navigation_end";
  if (err instanceof RunFailed) {
    await appendHarnessEntry({ type: "operation_finished", outcome: "failed", error: err.info });
    events.emit({ type: endEvent, runId: op.id, outcome: "failed", error: err.info, ... });
    return { ok: false, outcome: "failed", runId: op.id, error: err.info };
  }
  enterFaultedState(err);   // AppendFailed, or a bug
  events.emit({ type: "fault", code: ..., message: ... });
  return { ok: false, outcome: "faulted", runId: op.id, error: errorInfo(err) };
}
```

### 导航过程

结构相同，追加顺序为尝试 → 叶 → 摘要 → 标签 → 结束。`before_navigation` 始终在 `operation_started` 后运行：

```ts
async function navigationProcedure(): Promise<NavigationRunResult> {
  try {
    if (!op.persisted) await appendOperationStarted();
    events.emit({ type: "navigation_start", runId: op.id, targetId });  // re-emitted on resume
    const { intent } = op;
    let summary: SummaryContent | undefined;

    if (!state.targets.leaf) {
      // the navigation has not happened yet
      const hook = await hooks.run("before_navigation", { targetId: intent.targetId, preparation });
      if (hook?.cancel) {
        await appendHarnessEntry({ type: "operation_finished", outcome: "cancelled" });
        events.emit({ type: "navigation_end", runId: op.id, outcome: "cancelled", ... });
        return { ok: false, outcome: "cancelled", runId: op.id };
      }
      summary = hook?.summary
        ?? (intent.summarize ? await generateBounded("branch_summary", ...) : undefined);
      await appendSessionEntry(leafEntry(intent.leafEntryId, intent.destinationLeafId));
      // ↑ the cursor moves here, atomically
    }

    if (intent.summarize && !state.targets.summary) {
      // leaf moved pre-crash without a summary → regenerate (attempt-bounded)
      summary ??= await generateBounded("branch_summary", ...);
      await appendIfMissing(summaryEntry(intent.summaryEntryId, summary));
    }
    if (intent.label && !state.targets.label) {
      await appendIfMissing(labelEntry(intent.labelEntryId, intent.label));
    }

    await appendHarnessEntry({ type: "operation_finished", outcome: "completed" });
    events.emit({ type: "navigation_end", runId: op.id, outcome: "completed", oldLeafId, newLeafId, summaryEntry, ... });
    return { ok: true, runId: op.id, newLeafId, summaryEntry };
  } catch (err) {
    return await handleStructuralError(err);
  }
}
```

目标分支已活动但摘要尚未写入的瞬时状态（崩溃发生在叶和摘要之间）仍是有效树，恢复会补齐空档。

### 保证

- **幂等。** 恢复中崩溃会留下更长的有效前缀，下次继续即可。恢复追加的每个条目都是正常执行本来会写的条目，不存在恢复专用类型；目标已存在时跳过。
- **副作用安全。** 恢复绝不重复执行结果不确定的副作用：不安全工具获得合成结果；丢失的提供商响应按持久尝试次数发起新尝试，可能重复计费，但次数仍限制总开销。
- **忠实反映钩子。** 只有工作本身重做时才重跑钩子，详见第 10 节重放表。被中断处理器不重放；已经接受的持久输出已在日志中。
- **可观察。** 普通事件带 `recovery: true`；每次 `resume()` 发一次 `run_resume`；恢复后的第一份快照显示挂起操作。

## 13. 分叉

只提供一种复制原语，由范围选项决定复制多少内容：

```ts
interface SessionCreateOptions {
  id?: string;
  /** New. Link a fresh session to a parent, e.g. a subagent's session to the
      session whose tool call spawned it. Same linkage fork sets automatically. */
  parentSessionId?: string;
}

type SessionForkOptions =
  /** Existing behavior: the selected branch only — root to the fork point.
      Sibling branches are not copied. Default: the source main's branch. */
  | { scope?: "branch"; entryId?: string; position?: "before" | "at" }
  /** New: the entire tree — all session entries, every branch, leaf preserved. */
  | { scope: "tree" };

interface SessionRepository {
  ...
  create(options: TCreateOptions): Promise<Session>;
  fork(source, options: SessionForkOptions & TCreateOptions): Promise<Session>;
}
```

两种范围共同遵循：

- **只复制会话条目，不复制任何 Harness 条目。** 编排历史描述源会话的执行。分叉从空闲状态开始：无操作、无队列、无待写项，`suspended: []`。
- **Ref：** `scope: "branch"` 表示新会话只有 `main`，且指向分叉点；`scope: "tree"` 的行为仍为 **TBD（待定）**。当前提议是原样复制全部 ref，其他选项包括只复制 `main`，并把它放到源会话 `main` 的位置。标签和会话名称是第 5 节所述的全局记录：`scope: "tree"` 时一并复制；`scope: "branch"` 时，只有目标条目被复制的标签才复制，而名称始终复制。
- **源会话不受影响。** 源会话有活动运行时只读取已提交前缀；运行继续留在源会话，绝不继承。两种范围都可以安全分叉运行中会话：分叉点可以是**任意消息条目**，不再像旧校验那样只允许用户消息，因为平台线程可能以任意消息为根。复制末端即使位于工具批次中途，也仍可继续提示，因为 pi-ai 的 `transformMessages` 会在构建请求时为孤立工具调用插入空的合成结果，无需接受检查或改写历史。
- **通过元数据关联**：JSONL 使用 `parentSessionPath`，SQLite 使用等价字段；`fork()` 自动设置，`create({ parentSessionId })` 显式设置。这是导出包、子智能体父子跟踪等会话组操作的基础。子智能体工具以此创建子会话，并在工具结果中返回子会话 ID。持久化无需额外结构：工具可以根据调用信息确定性推导子 ID，例如 `f(parentSessionId, toolCallId)`；因此 `replay: "safe"` 重执行时会得到同一 ID 并重新关联，而不是创建双胞胎。子会话创建时记录 `parentSessionId`，即使崩溃吞掉工具结果，也仍能从父会话发现子会话。
- 持久配置通过常规分支点查询从复制树中推导；`main` 位于分叉点（`scope: "branch"`）或源会话的 `main` 叶节点（`scope: "tree"`）。
- **平台线程优先使用 ref。** 若平台线程要与频道共享同一事实来源，它应成为同一会话中的 ref（第 6 节），而不是分叉。只有确实需要**独立会话**时才分叉，例如子智能体、导出或克隆。线程究竟应成为 ref、分叉，还是以平台历史作为提示时上下文创建新会话，属于应用策略；三种方式都受支持。

## 14. 会话存储

`Session` 是唯一表示已打开会话的对象。`SessionRepository` 借用由调用方持有的 `SessionStore`，打开 reader（读取器）并构造 `Session` 对象。最简单的内置选项是内存存储：

```ts
await using store = createInMemorySessionStore();
const search = createScanningSessionSearch(store);
const repository = createSessionRepository({ store, search });
const session = await repository.create({});
```

文件系统持久化使用 `createJsonlSessionStore({ fs, sessionsRoot })`，并可组合使用同一个扫描搜索。省略 `search` 合法，但此时 `repository.search()` 不会返回结果。SQLite 支持由单独的 `createSqliteSessionStore()` 提供，并应针对同一规范数据库组合 `createSqliteSessionSearch(options)`。存储离开作用域前应先排空所有会话或 Harness 操作；repository 和 session 不负责释放存储。

自定义存储需要实现 `SessionStore`：

```ts
interface SessionReader<TMetadata extends SessionMetadata = SessionMetadata> {
  readonly metadata: TMetadata;
  readHead(): Promise<SessionHead>;
  readEntry(id: string): Promise<SessionTreeEntry | undefined>;
  readEntries(options?: SessionEntryCursorOptions): Promise<readonly SessionTreeEntry[]>;
  readPathToRootOrCompaction(
    leafId: string | null,
  ): Promise<readonly SessionTreeEntry[]>;
}

type SessionForkSelection =
  | { kind: "all" }
  | { kind: "before_user_message"; entryId: string }
  | { kind: "through_entry"; entryId: string };

interface SessionStore<
  TMetadata extends SessionMetadata = SessionMetadata,
  TCreateOptions extends SessionCreateOptions = SessionCreateOptions,
  TListOptions = void,
> extends AsyncDisposable {
  create(options: TCreateOptions): Promise<SessionReader<TMetadata>>;
  load(metadata: TMetadata): Promise<SessionReader<TMetadata>>;
  list(options?: TListOptions): Promise<TMetadata[]>;
  appendEntry(metadata: TMetadata, entry: SessionTreeEntry): Promise<void>;
  delete(metadata: TMetadata): Promise<void>;
  fork(
    source: TMetadata,
    options: TCreateOptions,
    selection: SessionForkSelection,
  ): Promise<SessionReader<TMetadata>>;
}
```

`create()` 和 `load()` 返回携带规范元数据的 `SessionReader`，提供 head、单条记录、范围和活动分支路径读取。reader 的生命周期归存储所有。`appendEntry()` 接收完整条目，并必须保证追加顺序和条目 ID 唯一。`SessionRepository` 把公开分叉选项转换成 `SessionForkSelection`；`fork()` 在所属存储内部校验并执行选择，让后端可以使用原生复制，而不必由 repository 先把整段历史加载到内存。

释放存储后，应拒绝新操作和 reader 调用，排空已经接受的写入，并释放自己拥有的资源。存储实现不了解 Harness 操作、队列或恢复。`Session.buildContext()` 只读取活动路径；完整历史则由 `getEntries()` 以及当前仍需完整加载的派生查询按需读取，例如会话统计、标签和名称。自定义实现应通过返回 `SessionStore` 的工厂导出，不要直接导出具体类。

所有存储遵循：

- 会话条目和 Harness 条目共享一个由 `seq` 表示的全序追加顺序。Harness 条目和叶记录携带 `ref`，会话条目不携带；会话条目的归属由父链推导。
- 追加 Promise 完成时即持久化，之后才发事件。
- 每个会话内的条目 ID 唯一，并在追加时强制校验。
- reader 方法返回不可变条目数组，调用方无法修改存储状态。
- 非空活动叶没有指向规范条目时，`readHead()` 以 `invalid_session` 拒绝。
- 每个**会话**只允许一个写者，由服务层保证；SQLite 自身还会拒绝并发写者。限制针对会话，不是整个存储：一个 SQLite 数据库可承载多个会话并发写入，每个会话各由唯一活动 Harness 写入；JSONL 文件目录同理。

### JSONL

一个文件：首行为元数据头，之后按追加顺序每行一个 JSON 对象。格式 v4 新增 Harness 条目，并严格按实际顺序交错写入。

- 打开时把完整文件读入内存，finder、链遍历、日志读取和恢复校验等查询都针对内存状态执行；追加在实例内串行化，每次写一行。v4 中 Harness 条目和叶记录带 `ref`；标签和名称记录是全局记录，没有 `parentId`；读取 v3 文件时，缺失字段一律视为 `main`。
- **尾部撕裂：** 如果只有最后一行格式错误，视为写入中途崩溃，打开时截断该行并继续。该追加从未得到确认，因此不算数据丢失；其他位置的格式错误都属于损坏，打开会拒绝。
- **确认状态不确定**（进程死在写入和确认之间）：死亡调用方未观察到完成。重新打开后，该行要么可解析并视为已提交，要么是撕裂尾部并视为未提交，不再保留歧义。
- **v3 文件**无需修改即可加载：Harness 条目为零并恢复为空闲；`custom_message` 读取时转换为自定义消息。版本位于头行，因此不能直接向 v3 文件追加 v4 条目。首次追加前，使用同一文件系统中的临时文件加 rename 原子重写一次 v4 头，其余条目字节不变；只读打开绝不重写。
- 持久性保证针对进程崩溃：`appendFile` 调用完成即算持久。不承诺 fsync 或断电安全；未来需要时应作为显式能力，而非隐含保证。

### 内存

按时间排列的记录列表加 ID 索引。追加先校验和克隆，再提交到状态；读取克隆后返回。它是契约的参考实现，等价性测试先在此运行。

### SQLite

会话条目继续放在 `session_entries`。Harness 条目使用独立表，因为它们不参与分支物化、统计或上下文；混入 `session_entries` 会迫使现有每条查询都排除它们：

```sql
CREATE TABLE harness_entries (
  session_id TEXT NOT NULL,
  seq        INTEGER NOT NULL,      -- shared sequence with session_entries
  id         TEXT NOT NULL,
  type       TEXT NOT NULL,         -- operation_started, generation_started, ...
  ref        TEXT NOT NULL,         -- partition key for per-ref reduction
  run_id     TEXT NOT NULL,
  op_kind    TEXT,                  -- operation_started only: run | compaction | navigation
  timestamp  TEXT NOT NULL,
  payload    TEXT NOT NULL,
  PRIMARY KEY (session_id, seq)
);
CREATE UNIQUE INDEX idx_harness_session_id ON harness_entries(session_id, id);
CREATE INDEX idx_harness_ref_type_seq ON harness_entries(session_id, ref, type, seq);
CREATE INDEX idx_harness_ref_kind_seq ON harness_entries(session_id, ref, type, op_kind, seq);
```

- `seq` 由现有每会话序列分配，跨两张表统一编号，因此 `getLog()` 是两次按 `seq` 范围扫描后的归并。`session_entries` 保持不变，不新增 ref 列；尾部归并在内存中通过链条判断会话条目归属。
- 恢复查询都是按 ref 执行的索引查找加有界扫描：通过 `idx_harness_ref_type_seq` 找该 ref 最新操作开始/结束，通过 `idx_harness_ref_kind_seq` 找该 ref 最近运行类型开始，再通过主键读取并按 ref 过滤尾部。
- **每个 ref 的叶状态：** 原先单一活动叶投影改为 refs 表 `(session_id, ref, leaf_id)`，由叶记录更新。旧数据库迁移为一条 `main` 记录。
- **`branch_entries`** 物化到根节点，不再在最新压缩处截断，并按 **ref** 建立键。每个 ref 的查询只遍历自身路径：该 ref 追加时增量扩展，只有该 ref 导航时才重建。同时增加反规范化的 `entry_type`/`custom_type` 列和 `(session_id, ref, entry_type, entry_seq)` 索引。每个分支 finder 都是索引查找加正向或反向范围扫描；压缩成为查询时 `stopAtType`，而非物化边界。共享前缀的 ref 会重复保存这些行，但这只是有界的缓存成本，不增加日志成本。较少发生的分支切换重建仍是昂贵路径，后续可通过与旧路径做差优化。
- **每次追加一个事务：** 分配 seq → 插入 → 更新投影（会话条目更新该 ref 的叶、`branch_entries`、物化统计/标签；Harness 条目不更新）→ 提交 → 发事件。内存缓存随事务一起回滚。
- 标签和会话名称继续保存在现有投影表中；它们的记录不再是树条目（第 5 节）。这不改变存储方式，只确保它们永远不会进入 `branch_entries`。
- **写者声明：** 每个会话一行租约（拥有者 ID + 心跳）。会话已有活动声明时 `create()` 失败；崩溃拥有者留下的过期声明可接管。这就是第 1 节所说的 SQLite 并发 Harness 拒绝机制。
- **分叉**只复制会话条目，按 `scope: "branch"` 复制选定分支或按 `scope: "tree"` 复制全部，绝不触碰 `harness_entries`。
- 持久读取路径中解码失败的行绝不能悄悄跳过，必须报损坏。当前 `findEntries` 会丢弃这类行，在本设计下属于缺陷。
- 持久策略继续使用 `PRAGMA journal_mode=WAL` 和 `synchronous=FULL`。

### 追加失败

任一存储追加失败都会使 Harness 进入故障状态：实例停止，进行中的调用以 `faulted` 完成，日志保留为有效前缀。SQLite 失败事务完整回滚；JSONL 的部分行成为下次打开时修复的撕裂尾部。

## 15. 遥测

这是事件（从外部观察）和钩子（控制）之外的第三条通道：用于日志和链路追踪的进程内诊断。它与厂商无关；Pi 发出稳定的结构化 Span 事件，外部订阅者转换为 OTel Span、Sentry Span、日志或指标。核心包不导入 OTel、Sentry 或仅限 Node 的 API。该部分源自 `packages/agent/docs/observability.md`，并用新词汇取代其中事件名称。

### 机制

一条 Trace 是一棵因果工作树，也就是一次运行；Span 是其中一项有耗时的操作，通过 ID 表示：

```ts
interface PiObservabilityEvent {
  type: "start" | "end" | "error" | "event";
  name: string;                          // e.g. "pi.harness.generation"
  traceId: string;
  spanId?: string;
  parentSpanId?: string;
  timestamp: number;
  durationMs?: number;
  context?: Record<string, unknown>;     // user context, see below
  payload?: Record<string, unknown>;     // safe attributes, see redaction
  error?: { name: string; message: string };
}

// Runtime-agnostic core; adapters supply context propagation.
interface PiObservability {
  getContext(): PiObservabilityContext | undefined;
  runWithContext<T>(context: PiObservabilityContext, fn: () => T): T;
  emit(event: PiObservabilityEvent): void;
  hasSubscribers(): boolean;             // skip payload assembly when nobody listens
}

function configurePiObservability(o: PiObservability): void;
function subscribePiObservability(listener: (e: PiObservabilityEvent) => void): () => void;
function runWithPiContext<T>(userContext: Record<string, unknown>, fn: () => T): T;
function traceOperation<T>(name: string, payload: Record<string, unknown>, fn: () => T): T;
```

`traceOperation()` 读取当前上下文，必要时生成 `traceId`，并生成新的 `spanId`，把当前 Span 设为父节点，发出 `start`，在子上下文中执行回调，最后发出 `end` 或 `error` 并重新抛错。它支持 Promise，只有 Promise 最终完成后才发 `end`。

上下文传播由运行时适配器完成，不是核心依赖：Node 使用 `AsyncLocalStorage`，并可选发布到 `diagnostics_channel`；浏览器/Worker 回退到本地订阅者集合和手动传播。因此并发运行保持独立上下文：

```ts
await Promise.all([
  runWithPiContext({ userId: "alice" }, () => harnessA.prompt("A")),
  runWithPiContext({ userId: "bob"   }, () => harnessB.prompt("B")),
]);
```

链内发出的每个 Span 都携带该链的 `context`；OTel 适配器映射为 Span 属性，日志适配器输出 JSON。

### Span 树

与执行模型对齐，每个 Span 都发出 `start` 加 `end`/`error`：

```text
pi.harness.run            runId, sessionId, recovery
├─ pi.harness.step         stepId
│  ├─ pi.harness.generation   purpose, attempt, provider, model
│  │  └─ pi.ai.provider.request  physical request — emitted by packages/ai
│  │                            (several per generation for split-turn compaction)
│  └─ pi.harness.tool         toolName, toolCallId, replay
├─ pi.harness.checkpoint    deferred writes / queue consumption / compaction decision
└─ pi.harness.hook          hook type — the awaited control points

pi.harness.compaction     manual operation (auto-compaction nests under its run)
pi.harness.navigation
pi.harness.resume         wraps recovery work; child spans as above
pi.session.append         entry type, seq — storage-level timing
```

插桩点包括操作方法（`prompt`/`skill`/`promptFromTemplate`/`compact`/`navigateTree`/`resume`）、驱动循环的步骤/生成/工具边界、钩子分派、`Session` 追加，以及 `packages/ai` 的 `streamSimple()`/`completeSimple()`。提供商请求的结束载荷包含安全元数据：停止原因、状态码、重试次数、Token 数、费用和中止/超时标志。

关联属性使用与公开事件相同的 ID（`ref`、`runId`、`stepId`、`toolCallId`），因此 Trace、事件流和日志无需转换即可对齐。并行 ref 会产生并行的 `pi.harness.run` Trace，并以 `ref` 区分。第 9、10 节定义的 `handler_error` 和 `fault` 也会镜像到这里。

### 安全与脱敏

默认载荷必须安全：

| 默认安全 | 不安全：默认绝不发出 |
|---|---|
| 提供商、模型、API ID | 提示词、补全文本 |
| 会话 ID、条目类型、工具名称 | 工具参数、工具结果 |
| 状态码、停止原因 | Shell 输出、文件内容 |
| Token 数、费用、耗时 | 提供商请求载荷、响应正文 |
| 重试次数、中止/超时标志 | API 密钥、请求头 |

内容采集，也就是第 1 节所说深入提供商内部，只能通过订阅者配置中的显式脱敏钩子选择启用，绝不能由环境隐式打开。

### 订阅者契约

- 始终被动：隔离并吞掉订阅者错误，绝不能影响执行；这与作为控制面的钩子不同。
- 导出、采样和清洗由订阅者负责。Pi 只发事实，不直接连接 APM 厂商。
- 包结构：最小且运行时无关的 `packages/observability` 提供上下文、traceOperation 和订阅；`packages/ai` 与 `packages/agent` 发出事件；可选适配器位于核心之外，例如使用 ALS/diagnostics_channel 的 `observability-node` 和 OTel 桥接器。

### 集成示例

Harness：Span 包裹第 12 节过程，ALS 上下文传播自动形成嵌套，无需手动传 ID：

```ts
// prompt() and resume() both land here
async function executeRun(op: RunOperation): Promise<RunResult> {
  return traceOperation("pi.harness.run",
    { runId: op.id, sessionId, recovery: op.persisted },
    () => runProcedure());
}

// driverLoop(): one span per step, per generation, per tool
await traceOperation("pi.harness.step", { runId: op.id, stepId }, async () => {
  const assistant = await traceOperation("pi.harness.generation",
    { purpose: "step", attempt, provider: model.provider, model: model.id },
    () => requestAssistant());              // pi.ai.provider.request nests underneath
  if (hasToolCalls(assistant)) await executeToolBatch(assistant);
});

// executeToolBatch(), per call
await traceOperation("pi.harness.tool",
  { runId: op.id, toolName: call.name, toolCallId: call.id, replay },
  () => executeTool(call));

// hook dispatch and Session appends: same one-line wrapping
```

pi-ai：`streamSimple()` 同步返回流，因此 Span 不能只包住返回动作，而应在流结束时结束。这是流式 API 正确的 Span 边界，不是权宜之计；调用方拿到的仍是完全相同、未改动的流：

```ts
// packages/ai/src/models.ts
streamSimple(model, context, options): AssistantMessageEventStream {
  const stream = this.doStreamSimple(model, context, options);   // existing body
  if (!hasSubscribers()) return stream;                          // zero cost when idle

  // stream.result() is the existing final-message promise; the span becomes
  // one more awaiter. Provider errors are in-band in pi-ai (stopReason
  // "error"/"aborted" messages, not rejections), so span status derives from
  // the final message; nothing propagates to the caller.
  void traceOperation("pi.ai.provider.request", {
    api: model.api, provider: model.provider, model: model.id,
    sessionId: options?.sessionId, reasoning: options?.reasoning,
  }, async () => {
    const message = await stream.result();
    if (message.stopReason === "error" || message.stopReason === "aborted") {
      throw new ProviderSpanError(message);   // → "error" span event
    }
    return { stopReason: message.stopReason, ...safeUsage(message.usage) };
  }).catch(() => {});                         // span error recorded; never rethrown

  return stream;
}
```

应用：逐请求上下文和订阅者：

```ts
// every span in this run carries the user context
await runWithPiContext({ userId, orgId, sessionId }, () => harness.prompt(text));

// console JSON sink
subscribePiObservability((e) => log.write(JSON.stringify(e)));

// OTel bridge, in its entirety
subscribePiObservability((e) => {
  if (e.type === "start") {
    spans.set(e.spanId!, tracer.startSpan(e.name, { attributes: flatten(e.payload) }));
  } else if (e.type === "end" || e.type === "error") {
    const span = spans.get(e.spanId!);
    if (!span) return;
    if (e.type === "error") span.setStatus({ code: SpanStatusCode.ERROR, message: e.error?.message });
    span.end();
    spans.delete(e.spanId!);
  }
});
```

## 16. API 示例

```ts
// Interactive pi: single ref, nothing changes. AgentHarness implements
// AgentRef for main; suspended has 0 or 1 entries, always "main".
const { harness, suspended } = await AgentHarness.create({ session, models, model });
for (const s of suspended) await harness.ref(s.ref)!.resume();   // or offer resume/abort in UI
await harness.prompt("fix the bug");
await harness.steer("focus on the tests");
harness.setModel(opus);                     // main's branch-anchored config

// Slack bot: channel = session + main, each thread = a ref keyed by thread_ts.
const key = `slack:${threadTs}`;
const t = harness.ref(key) ?? (await harness.createRef(key, pingedEntryId)).ref;
await t.prompt("summarize this thread");    // parallel with main and other threads
await t.steer("shorter");
t.setModel(haiku);                          // this thread only
await t.navigateTree(earlierId);            // moves this thread's leaf only
await t.session.appendMessage(msg);         // appends to this thread's branch
await t.nextRun("also check the links");    // consumed by this thread's next run

// Thread renderer: scoped snapshot + only this thread's events.
const { snapshot, start, unsubscribe } = await t.watch();
render(snapshot.transcript);
start((event) => update(event));

// Dashboard / server: inventory + firehose, no transcripts.
const sess = await harness.watchSession();
for (const r of sess.snapshot.refs) {
  if (r.run?.status === "suspended") await harness.ref(r.name)!.resume();
}
```

## 17. 开放问题

供 Armin 评审：

1. **钩子/事件的作用域。** 注册行为是 Harness 全局的，每个载荷都带 `ref`，因此处理器可以自行限定作用域。对于 API 用户而言是否已经足够，还是还要提供 ref 级注册（`ref.hooks.on(...)`、`ref.events.on(...)`）并按作用域投递？例如，只对某个 Slack 线程生效的 `before_tool` 策略。全局注册加 `ref` 的表达能力更强，但会迫使每个有作用域的消费者重复编写过滤代码。
2. **Ref 与复制。** Ref 以扁平的“每 ref 一条序列”保存，不设父子关系，因为单写者串行化保证同一 ref 内的日志顺序就是因果顺序，详见第 6 节。复制或脑裂对账若要合并同一 ref 的两个分歧副本，就需要父指针或等价机制来显式表达因果关系。这是否就是“把 Harness 条目设计成树”提案的实质？我们是否接受暂时不为它设计？该提案的其他目标，包括分区安全归并和单表存储，都已由 `ref` 字段覆盖。

## 18. 测试策略

待办：文档完成端到端评审后补充。

## 19. 实现顺序

待办：文档完成端到端评审后补充。

## 20. 必读材料

供全新实现会话使用。请按以下顺序完整阅读。本文档是权威设计，与旧文档冲突时以本文为准。

设计与契约：

1. `packages/agent/docs/harness.md`：本文档。
2. `packages/agent/docs/agent-harness.zh-CN.md`：当前 Harness 契约和实现状态。
3. `packages/agent/docs/hooks.zh-CN.md`：此前的钩子/事件归并设计。
4. `packages/agent/docs/observability.zh-CN.md`：被动追踪要求。

当前实现（即将替换或包装的内容）：

5. `packages/agent/src/agent-loop.ts`：需要拆为步骤原语的单体循环。
6. `packages/agent/src/agent.ts`：有状态包装器，负责队列、续接、中止和稳定化。
7. `packages/agent/src/harness/agent-harness.ts`：本设计将替代的 Harness。
8. `packages/agent/src/harness/types.ts`：条目联合、会话存储契约和事件/钩子类型。
9. `packages/agent/src/harness/session/session.ts`：Session、上下文构建和条目创建。
10. `packages/agent/src/harness/session/jsonl-store.ts`：JSONL 会话存储与 v3 文档编解码器。
11. `packages/agent/src/harness/session/memory-store.ts`：内存会话存储。
12. `packages/agent/src/harness/messages.ts`：defaultConvertToLlm 和消息辅助函数。
12a. `packages/ai/src/utils/transform-messages.ts`：孤立工具调用修复机制，也是第 5、13 节所述相邻性保障的最后一道防线。
13. `packages/agent/src/harness/compaction/compaction.ts`：准备、拆分轮次生成和重试。
14. `packages/coding-agent/src/core/agent-session.ts`：精神上需保留的旧行为，包括队列、Bash、扩展、重试和压缩流程。
15. `packages/coding-agent/src/core/extensions/runner.ts`：旧扩展语义，包括错误隔离和 before_agent_start 归并。

SQLite 后端：

16. `packages/storage/sqlite-node/src/sqlite/storage/index.ts`：事务、序列、叶状态和分支物化。
17. `packages/storage/sqlite-node/src/sqlite/storage/session-entries.ts`：编码与校验。
18. `packages/storage/sqlite-node/src/sqlite/storage/branch-entries.ts`：活动分支物化。
19. `packages/storage/sqlite-node/src/sqlite/storage/session-materialized.ts`：统计、标签和配置投影。
20. `packages/storage/sqlite-node/src/sqlite/migrations/001_initial.sql` 与 `migrations.ts`：结构和迁移机制。
21. `packages/storage/sqlite-node/src/sqlite/session-store.ts`：创建、打开和分叉。

行为测试（兼容要求）：

22. `packages/agent/test/agent-loop.test.ts`
23. `packages/agent/test/agent.test.ts`
24. `packages/agent/test/harness/agent-harness.test.ts`
25. `packages/agent/test/harness/session.test.ts`
26. `packages/agent/test/harness/session-stores.test.ts`
27. `packages/agent/test/harness/sqlite-migrations.test.ts`
