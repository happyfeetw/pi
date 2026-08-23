# AgentHarness——实现规范

- [第 0 部分——导读](#第-0-部分导读)
- [第 1 部分——存储](#第-1-部分存储)
- [第 2 部分——对话树](#第-2-部分对话树)
- [第 3 部分——操作状态机](#第-3-部分操作状态机)
- [第 4 部分——执行、恢复、中止与关闭](#第-4-部分执行恢复中止与关闭)
- [第 5 部分——公开接口](#第-5-部分公开接口)
- [第 6 部分——未来：Postgres 分区保留](#第-6-部分未来postgres-分区保留)
- [第 7 部分——Schema 演进](#第-7-部分schema-演进)
- [第 8 部分——实现顺序](#第-8-部分实现顺序)
- [第 9 部分——不变量与测试](#第-9-部分不变量与测试)
- [附录 A——术语表](#附录-a术语表)
- [附录 B——coding-agent v3 格式兼容](#附录-bcoding-agent-v3-格式兼容)
- [附录 C——开放问题](#附录-c开放问题)

# 第 0 部分——导读

## 0.1 这是什么

这是面向智能体对话的持久运行时。它把对话状态和操作状态都持久化，使中断后的工作可以继续，而不必重复已经落定的外部效果。

## 0.2 系统模型

### 会话

一个会话把相关工作组织在一起，包含四部分：

- **条目树。** 条目可以是消息、上下文压缩、分支摘要或应用自定义条目。条目不可变。每条分支是一条对话线程；共享树在保留历史的同时支持分支、压缩、fork 和并行工作。

  ```text
  a ── b ── c ── d
        └── e ── f
  ```

- **Facts（事实）。** 带命名空间、可变的键值状态。内置事实包括会话名和条目标签；应用也可以存储自定义事实。
- **Lanes（执行通道）。** 指向树中位置的具名游标。每个会话都有 `main`。Lane 持有自己的叶节点、模型配置、队列，以及最多一个操作。额外 lane 可表示 Slack 线程、子智能体，以及共享历史上的其他并行工作。
- **用量账本。** 会话级追加式 token 与费用事件。

### Harness 与操作

会话层管理持久数据并提供类型化树视图。Harness 驱动各 lane：接受提示词，运行模型与工具步骤，管理队列，对树进行压缩或导航，并恢复中断的工作。它还持有 Harness 级的工具与提示词资源注册表、拦截并转换执行的钩子、报告活动与持久变更的被动事件，以及运行时配置。

一个 **operation（操作）** 是 lane 上一个已经接受的工作单元：运行、上下文压缩或导航。不可变元数据记录身份、意图与起点；总量式当前状态记录阶段、控制信息、队列和恢复数据。每次持久转换都会完整替换当前状态。完成时删除操作状态，并记录 lane 的结果。

### 存储

在会话与 Harness 下方，`Storage` 对三种持久形态提供原子事务和查询：不可变条目、可变 register（寄存器）和追加式用量行。Register 是带命名空间的可变键值存储。Fact 存在其中；内部 Harness 命名空间则持久保存崩溃恢复所需的待处理内容、lane 状态与操作状态。

`op.meta` 只写一次，保存操作元数据；每次转换后，`op.state` 都替换为完整当前状态。终止事务删除两者，并写入 `lane.lastResult`。事务的任何部分状态都不可见。

## 0.3 三种存储

第 1–5 部分都建立在以下规则上。

**一、三种存储，一个不变量。** 所有持久内容必属于以下一种：

```text
entries        对话树——只写一次、只追加
registers      当前可变状态——带命名空间的类型化单元，可覆盖或删除
usage ledger   成本历史——只追加的行
```

每个载荷都位于条目、register 或账本中，不存在第四处。条目在一行中同时保存放置关系和完整载荷。Register 直接保存当前类型化值；覆盖会丢弃旧值，删除会移除键。排队输入、延迟写入等在进入树前已经持久存在的内容，先放在 `pending.entry` register 中，在放置事务中转为条目。分支索引、全文搜索与统计等后端投影都能从这三种存储重建，不具权威性。

**二、原子事务。** 一个事务由条目插入、用量插入和 register 写入（设置或删除）组成，全部成功或全部失败，并分配严格递增的序号。事务内部没有可观察的崩溃状态。这是唯一写入原语。

**三、持久程序计数器。** 每个步骤后，Harness 用操作的完整当前状态覆盖 `op.state/{operationId}`。恢复不重放日志，也不靠“缺少了什么”推断位置；只读取该 register 并按状态分派。状态必须是总量式的，不依赖前一状态。小型捕获值内联，大型稳定载荷放在相邻 `op.*` register 中或通过 ID 引用。操作结束后，终止事务删除这些 register；已完成会话只留下对话、账本，以及少量 lane/fact register。

**四、效果三明治。** 提供商请求和真实工具调用由两次提交夹住：

```text
提交：“将要执行 X；输出将使用 ID R 与 U”       ← 意图
      执行 X                                    ← 不确定窗口
提交：输出 + 用量 + 下一状态                    ← 落定
```

钩子遵守自己的重放契约：钩子结果在消费它的事务中才持久化；该事务前崩溃可能重新运行钩子。因此外部效果都可能已经发生却没有持久落定。提供商与工具意图显式表示这种不确定性；要求幂等的钩子则把它视为非目标。

## 0.4 示例——Slack 线程

频道已有 400 条历史。应用在当前叶节点上创建线程 lane：

```ts
harness.createLane("slack:1719432.0021", { at: "0195c8d1-4a2e-7b31-…" });
lane.prompt("what changed in auth last week?");
```

顺序如下：

1. 校验并执行 `before_run`，一次事务提交用户消息、`op.meta`、第一份 `op.state`、新叶节点和活动操作 ID。
2. 内部就绪状态提交后，再提交请求意图，同时预分配响应条目 ID 与用量行 ID；此时尚未发送网络请求。
3. 提供商开始流式返回；只有这部分不持久。
4. 一次事务提交完整响应、用量与下一状态；如果包含工具调用，状态中已经预分配结果 ID。
5. 每个工具调用重复“意图 → 效果 → 落定”。
6. 模型无工具调用而停止时，终止事务删除操作 register，把结果写入 `lane.lastResult`，并把 lane 设为空闲。

```text
TX[ insert user entry, op.meta, op.state=checkpoint, lane.leaf, lane.state ]
TX[ op.state=assistant ready ]
TX[ op.state=effect_pending(responseId, usageId) ]
… provider streams …
TX[ insert response, insert usage, lane.leaf=response, op.state=tools ]
TX[ op.tool_args, op.state=tool effect_pending ]
… tool runs …
TX[ insert tool result, lane.leaf=result, op.state=checkpoint ]
… next turn …
TX[ delete op.*, lane.lastResult=completed, lane.state=idle ]
```

进程在任意两个事务之间终止后，恢复只需读取 lane register，便能知道最后持久化到了哪一步。若死在流式请求中，系统知道请求可能已计费、也可能已产生输出；这是唯一真正不确定的窗口，并有明确恢复策略。其他 lane 可以在同一棵 400 条历史的树上同时运行，无需相互协调。

## 0.5 示例——工具执行中崩溃

模型返回两个工具调用。Harness 提交批次计划，再提交“调用 0 即将用精确参数执行，且声明不可安全重放”。工具开始删除文件后进程终止。

恢复读取到 `calls[0].status = "effect_pending"` 且 `replay = "never"`，不会再次执行删除，而是使用预留 ID 追加一条合成的 `interrupted` 错误结果，再继续调用 1。这样每个工具调用仍有对应结果，也不会重复副作用。若工具声明 `replay: "safe"`（例如读取或查询），则可以用持久参数重新执行。

## 0.6 非目标

- **外部效果严格执行一次。** 钩子的外部副作用必须按操作 ID 自行保证幂等。
- **恢复提供商流。** 部分流只存在于进程内；只有完整落定的响应才持久化。
- **多写者。** 每个会话只允许一个进程写入；服务层负责路由，SQLite 通过带 fence 的租约强制。需要并行的工作用 lane 表示。
- **复制。** 一个会话只存在于一个位置。
- **持久写入历史。** Register 只保存当前值；生产审计属于遥测层。
- **把删除作为运行时能力。** 条目和用量行永不删除。上下文压缩不是擦除；合规删除只能使用管理层的精确重写。

## 0.7 记号与源类型

- `TX[a, b]` 表示一个包含这些写入的原子事务。
- ID 都是 UUIDv7；示例中的 `e_*`、`u_*`、`op_*` 是缩写。
- `S(next)` 表示用下一份总量操作状态覆盖 `op.state`；`L(next)` 同理表示 `lane.state`。
- “必须/不得”为规范性要求，其余为解释。

核心源类型来自 `packages/agent/src/types.ts`、`packages/agent/src/agent-loop.ts`、`packages/agent/src/harness/types.ts`、`packages/ai`、`packages/agent/src/harness/compaction/`、`packages/telemetry` 和 `typebox`。公开 `QueueMode` 仍为 `"all" | "one-at-a-time"`；`RetryPolicy` 仍为 `{ enabled, maxRetries, baseDelayMs }`。操作状态使用规范化的 `{ maxAttempts, baseDelayMs }`。计数、延迟和 token 设置必须是有限的非负安全整数，指数延迟与 `notBefore` 在 `Number.MAX_SAFE_INTEGER` 饱和。结构性请求一律关闭 deferred。

```ts
type SettledAssistantMessage = AssistantMessage & {
  stopReason: Exclude<StopReason, "pending">;
};
```

# 第 1 部分——存储

存储不了解智能体、lane 或对话。它只保存条目和用量行、更新 register，并回答固定查询。

## 1.1 模型

```ts
type JsonValue = null | boolean | number | string | JsonValue[] | { [k: string]: JsonValue };

interface EntryBase {
  id: string;
  parentId: string | null;
  seq: number;
  timestamp: number;
  type: "message" | "compaction" | "branch_summary" | "custom";
  customType?: string;
}

interface Register<N extends RegisterNamespace = RegisterNamespace> {
  namespace: N;
  key: string;
  value: RegisterValues[N];
  seq: number;
}

interface UsageRow {
  id: string;
  seq: number;
  usage: Usage;
  entryId?: string;
  adjustment: boolean;
  details?: JsonValue;
}
```

条目只写一次且永不修改或删除；register 是唯一可变存储；用量行只追加。

## 1.2 身份

所有条目、用量和预留 ID 都由会话 ID 生成器生成 UUIDv7；旧格式导入时重新分配。48 位时间前缀提供大致时间顺序，但业务排序必须使用存储分配的 `seq`。同一毫秒内 ID 必须单调；传入历史时间生成 follower ID 时，仍要保持全局单调。ID 生成器属于会话，所有并发 lane 共用。

## 1.3 Register 命名空间

内置命名空间分三层：

- 用户/应用事实：`fact.name`、`fact.label`、`fact.custom`；
- lane：`lane.leaf`、`lane.config`、`lane.state`、`lane.lastResult`；
- Harness 私有操作：`op.meta`、`op.state`、`op.tool_args`、`op.payload`、`pending.entry` 等。

每个命名空间都映射到唯一的运行时 schema 与 TypeScript 值类型。未知命名空间、无效键或无法解码的值属于损坏。命名空间加键共同确定 register 身份。

## 1.4 事务

```ts
type TransactionWrite =
  | { type: "insertEntry"; entry: Entry }
  | { type: "insertUsage"; row: UsageRow }
  | { type: "setRegister"; namespace: RegisterNamespace; key: string; value: unknown }
  | { type: "deleteRegister"; namespace: RegisterNamespace; key: string };
```

事务按给定顺序获得连续 `seq` 并全部提交或全部回滚。设置相同 register 两次时，后者获胜；删除不存在的 register 是无操作。重复条目/用量 ID、无效父节点、schema 错误或后端失败会拒绝整个事务。校验必须在产生外部效果之前完成。

## 1.5 查询

存储提供：按 ID 取条目、从序号扫描全部条目、沿父指针扫描分支、读取/列出 register、扫描用量账本。查询返回已提交快照，不得暴露部分事务。游标以 `seq` 为边界，并保持独占语义。

## 1.6 用量账本

提供商每次落定响应时都追加一条用量行；若响应条目存在则通过 `entryId` 关联。手动校准用 `adjustment: true`。会话总量是账本求和，不从对话树反推，因此 fork 后目的会话从零开始，分支切换也不会改变历史成本。

## 1.7 后端

### 内存

单进程队列串行提交。快照使用不可变复制，便于测试和嵌入。关闭后拒绝新操作。

### JSONL

每个会话一个文件。事务编码为一条完整记录，追加并 `fsync` 后才算提交；读取时只接受最后一个完整事务，截断尾部视为崩溃残留。周期性快照压缩可以删除被覆盖的 register 历史字节，但不能改变逻辑内容。文件锁/服务层保证单写者；只读加载不得取得写者租约。

### SQLite

每个会话一个数据库文件。使用 WAL、外键和立即事务。`entries`、`registers`、`usage` 为权威表；分支缓存、FTS 和统计是派生投影。写者使用带 fence token 的租约；续租失败或 fence 改变后，旧写者的提交必须被拒绝。读者可并发使用快照。必须验证查询计划，运行时分支读取不得退化为全表扫描或父指针遍历。

## 1.8 为什么采用只写一次条目与 register

不可变条目让对话树、fork、分支查询和审计简单可靠；register 让“当前程序计数器”无需积累日志事件即可原子替换。只有排队/延迟内容在放置前同时拥有 `pending.entry` 载荷和队列中的 ID 引用，这是有意的最小冗余；放置事务会同时插入条目并删除 register。

# 第 2 部分——对话树

## 2.1 条目

四种具体条目都扩展 `EntryBase`：

- `message` 保存完整 `AgentMessage`；
- `compaction` 保存摘要、完整 `retainedTail`、token 信息、来源和可选用量展示信息；
- `branch_summary` 保存导航离开分支的摘要与来源范围；
- `custom` 保存注册类型的可选 JSON 数据。

每条消息必须通过运行时 schema。上下文压缩必须始终保存完整 `retainedTail`，空时为 `[]`；构造上下文遇到压缩条目后不得继续向前读取。载荷内联，不存在跨条目去重。

## 2.2 放置

核心规则：条目在放置时一次性完整创建。放置前已经持久存在的内容属于当前可变状态，等待在 `pending.entry` register 中；放置事务写入条目并删除该 register。条目之后永不修改。

- **出生即放置：** 助手响应、工具结果、空闲 lane 的直接追加；一个事务同时插入条目并移动叶节点。
- **先有内容、后放置：** `steer`、`followUp`、`nextRun` 与延迟树写入。入队时分配条目 ID 并作为 register 键；放置事务读取载荷、插入条目、删除 register、移动叶节点、从队列移除 ID。
- **先预留 ID、后产生内容：** 助手响应与工具结果。预留 ID 只是操作状态中的字符串，直到落定才创建完整条目。

提交边界上，待处理项要么仍在 register 中并位于队列，要么已经成为条目且 register 不存在；取消则删除 register。不存在第三种状态。

## 2.3 Lanes

```text
lane.leaf/{name}    = entry id | null
lane.config/{name}  = LaneConfiguration
lane.state/{name}   = LaneState
```

```ts
interface LaneConfiguration {
  model: { provider: string; modelId: string };
  thinkingLevel: ThinkingLevel;
  activeToolNames: string[];
}
```

叶节点只因追加条目或导航而移动。配置是总量值，setter 覆盖整个 register，不是 patch，也不进入树。创建 lane 只写种子配置、锚点叶节点与空闲状态，不复制树内容。Lane 不删除、不改名；名称是永久应用键。每个会话都有 `main`。

## 2.4 Facts

```text
fact.name/""          = string
fact.label/{entryId}  = string
fact.custom/{key}     = JsonValue
```

Fact 是会话级最新值，不属于树。把值设为 `undefined` 会删除 register，而不是写墓碑。`null` 是合法自定义值。Fact 写入立即提交且不移动叶节点。

## 2.5 分支查询与上下文

从 `start` 沿父节点走向根，按指定方向排序，在首个 `stopAt` 匹配处包含式停止，再按类型过滤、应用排他游标与 `limit`。

提供商上下文构造步骤：

1. 从叶节点向前扫描，在最近的 `compaction` 处停止。
2. 反转为最旧优先；若有压缩条目，上下文由其摘要、`retainedTail` 与之后条目组成，不读取更早内容。
3. 丢弃停止原因为 `error`、`aborted` 或 `deferred` 的助手响应，保留真实输出上限 `length`。
4. 自定义条目经 `entryProjectors` 投影；没有 projector 的条目不进入上下文。
5. 依次执行 `transform_context` 与 `toProviderMessages`。

同一 lane 的连续请求中，上下文只能在尾部增长。步骤进行中写入要延迟到检查点，以免破坏提供商 KV 缓存。上下文压缩是有意的缓存失效。

## 2.6 分支索引

内存和 JSONL 在内存中沿父指针遍历。SQLite 使用私有的分段分支缓存，避免每次分叉复制无限根前缀。`branch_entries` 保存分段物理行；`branch_meta` 保存 tip 和可选 `{ baseBranchId, baseSeq }`。逻辑分支由本段高于边界的行加基础分支前缀组成。

必须保证：基础分支在逻辑范围内真正覆盖叶节点；最近压缩搜索遍历完整基础链；链得到的根路径无缺口、无重复；不同链在共享条目以下一致；运行时不回退表扫描；旧分支仍是合法缓存历史；只有显式修复才重建。

## 2.7 Fork

Fork 在一致源快照上复制所选条目、最新 fact、lane 叶节点和完整配置；不复制 `op.*`、`pending.entry`、`lane.lastResult` 或账本行，目的 lane 使用全新空状态。分支范围只复制一条路径并创建目的 `main`；树范围复制整个树及全部 lane。目的会话空闲且用量从零开始。复制条目保留 ID，目的元数据记录 `parentSessionId`。

## 2.8 Session 与 repository 边界

`Storage` 只负责一个会话。`Session` 提供类型化校验、lane 绑定树视图，以及条目/register 解码。`SessionRepo` 持有发现与存储实例生命周期。自定义 `AgentMessage` 必须有字符串 `role` 和已注册运行时 schema。新会话创建叶节点为空、状态空闲但尚未配置的 `main`；首次 Harness 附加时写入种子配置。

打开时比较 `storageVersion`：相同则继续，较旧版本在写者租约下链式迁移，较新版本拒绝。Repository 负责把 fork 解析到一致快照边界。

### 搜索

搜索是 repository 之上的独立服务，有自己的派生存储。依赖方向只能是搜索消费 `repo.list()` 与只读会话；repository 不暴露搜索方法。索引采用拉取同步：每个会话保存最高已索引 `seq`，`sync()` 枚举并读取新条目；事件只是提示。索引失败不得影响 Harness 或权威提交。精确重写会提高 store generation，使旧游标触发全量重建。具体契约参阅 [search.zh-CN.md](search.zh-CN.md)。

## 2.9 精确重写

条目与用量行永不删除的唯一例外是管理级 **precise rewrite（精确重写）**：在一致快照上，把保留的条目、用量、fact 和 lane register 复制到新会话存储，再原子替换旧存储。它可执行合规擦除、清理废弃分支、重新分配旧格式 ID，并必须同时处理 `retainedTail` 与摘要中复制的旧内容。Harness 不暴露此能力。

# 第 3 部分——操作状态机

## 3.1 操作

操作分为 `run`、`compaction` 与 `navigation`。`op.meta` 保存只写一次的身份、lane、类型、起始叶节点和接受参数；`op.state` 保存完整当前程序计数器。一个 lane 同时最多有一个操作；不同 lane 可以并行。

## 3.2 操作状态——程序计数器

状态是可辨识联合类型，每个成员都包含恢复该阶段所需的全部信息。

### 生成

助手生成和结构性摘要都经历：准备 → `ready`（已捕获模型、工具、上下文、流选项与重试策略）→ `effect_pending`（已预留响应/用量 ID）→ 已落定分类。`effect_pending` 明确表示请求可能已发出但输出尚未提交。

### 工具批次

批次状态内联每个调用的名称、预留结果 ID、重放策略与状态；大型参数单独存于 `op.tool_args`。每个调用依次经历 pending、`effect_pending`、completed。兄弟工具可以并行执行，但公开结果顺序必须保持助手消息中的调用顺序。

### 延迟执行

提供商返回 deferred handle 时，状态保存可序列化句柄、轮询/取消控制与截止策略。获取与取消也走效果三明治。结构性摘要不得 deferred。

### 结构性工作

上下文压缩和导航摘要捕获准备结果、目标与重试状态。终止事务必须把新结构条目、叶节点变化、操作清理和结果写入放在同一个事务。

## 3.3 Lane 状态与当前状态有效性

`LaneState` 至少包含 `currentOperationId` 和空闲时等待下一次运行的 `pendingNextRun`。活动 ID 必须同时拥有匹配的 `op.meta` 与 `op.state`；空闲 lane 不得遗留活动操作 register。状态引用必须满足阶段不变量，否则恢复应报告损坏，而不是猜测。

## 3.4 原子转换规则

每次转换必须在一个事务中完成：写入该步骤产生的所有条目/用量/register，删除被消费的待处理状态，移动叶节点，并最后用总量下一状态覆盖 `op.state`。观察者只能看到转换前或转换后。

## 3.5 状态图

```text
accept → checkpoint → assistant.ready → assistant.effect_pending
       → settle/classify
         ├─ tools → checkpoint → assistant…
         ├─ deferred → fetch/cancel → classify
         ├─ overflow → compaction → checkpoint
         ├─ retry_wait → assistant.ready
         └─ run_end hooks → terminal

manual compaction: accept → prepare → summary generation → terminal
navigation:        accept → prepare → optional summary → terminal
```

## 3.6 接受

接受前完成纯校验和准入钩子。接受事务必须同时写入用户消息或结构性意图、`op.meta`、初始 `op.state`、`lane.state.currentOperationId`，并按需移动叶节点。事务提交前操作不存在，提交后一定可恢复。`before_run` 在接受前运行；崩溃后不重跑，恢复改用 `before_resume`。

## 3.7 助手生成

就绪转换先构造上下文、运行转换/请求钩子并捕获配置。意图转换预留响应和用量 ID。网络流只发送进程内 `message_update`；必须得到已落定、停止原因不为 `pending` 的完整消息，才能一次事务提交响应与用量。

### 分类顺序

落定后按确定顺序分类：传输/提供商错误与中止；deferred；上下文溢出；可重试错误；工具调用；普通停止。错误响应可作为条目提交以供展示，但上下文投影会丢弃 `error`、`aborted`、`deferred`。分类不得依赖重启前的内存对象。

## 3.8 工具

未知工具以普通错误结果在带内落定。`before_tool` 可阻止或转换；原始工具执行前必须提交精确参数、结果 ID 和 replay 策略。崩溃在 `effect_pending`：`safe` 重新执行，`never` 生成合成中断结果。`after_tool` 结果在消费事务中落定；带外副作用须幂等。

并行批次可以并发执行第二阶段，但每个调用拥有独立意图/落定边界。所有最终结果要求 `terminate` 时，运行才提前终止。

## 3.9 摘要生成——上下文压缩与导航摘要

摘要使用与助手生成相同的重试、意图、请求、用量和恢复框架，但强制关闭工具与 deferred。压缩结果必须携带完整 `retainedTail`；导航摘要必须锚定离开的分支和目标。结构性钩子可拒绝或提供自定义内容。

### 示例——上下文溢出

助手请求落定为 overflow 错误条目后，状态进入压缩准备；压缩响应和用量落定后，检查点从压缩条目继续，再次构造较小上下文。恢复不会重新分类旧流，也不会把 overflow 错误加入提供商上下文。

## 3.10 导航

导航先验证目标属于会话树并准备离开分支；可选生成分支摘要。终止事务一次性插入摘要、把 lane 叶节点移动到目标、删除操作 register、记录结果并置为空闲。中途崩溃时旧叶节点保持权威。

## 3.11 Inbox、队列与延迟写入

`steer` 在下一检查点、下一请求前注入；`followUp` 在工具续接耗尽且模型将停止时注入；`nextRun` 在当前操作结束后作为下一次运行输入。队列模式 `all` 一次消费全部，`one-at-a-time` 每次消费一项。

步骤进行中要求写入树的应用操作必须保存为 `pending.entry` 并进入 deferred 队列，不能直接插到在途请求尾部之前。取消队列项会原子删除队列引用与 register；已经放置的条目不能取消。

## 3.12 检查点流程

1. 刷新延迟配置与树写入；
2. 消费 steer；
3. 根据下一请求的预计上下文判断自动压缩；
4. 如果还有工具续接或输入，准备下一助手生成；
5. 否则运行 `before_run_end`；
6. 消费 follow-up 或钩子生成的后续内容；
7. 都为空时完成运行。

## 3.13 终止事务

终止事务必须同时：写入最终结构/叶节点，删除全部操作专用 register，更新 `lane.lastResult`，把 `lane.state.currentOperationId` 清空，并处理 `pendingNextRun`。事务后不得残留死操作状态。

# 第 4 部分——执行、恢复、中止与关闭

## 4.1 解释器

解释器是对 `op.state` 的循环 `switch`。每个分支只读取总量状态，通过效果边界执行至多一个不确定外部动作，再提交下一份总量状态。分支不得依赖此前在内存中运行过什么。

## 4.2 Effects 边界

Effects 接口封装提供商请求、deferred 获取/取消、原始工具调用、延迟和 ID/时钟等非纯工作。解释器必须先提交意图，再调用 effect，最后提交结果。效果实现接收中止信号；测试实现可以在每个边界暂停、失败或模拟崩溃。

## 4.3 Lane 变更线

每个 lane 的全部写操作进入同一串行队列。配置 getter 返回最近已接受值；步骤进行中 setter 形成延迟写入，不影响当前已捕获请求或工具批次。不同 lane 可以并行。

## 4.4 还原

打开会话后：校验并解码 metadata、条目与 register；建立 lane 列表；对每个活动 lane 读取 `op.meta` 与总量 `op.state`；校验阶段引用；把未完成操作暴露为 suspended，不自动产生外部效果；调用 `resume()` 后运行 `before_resume`，再从解释器状态继续。

### 示例——不确定窗口中崩溃

如果状态是提供商 `effect_pending`，恢复策略可以按配置重试请求或以稳定错误结束；可能重复计费是明确风险。如果工具为 `safe` 则重放，为 `never` 则合成中断结果。预留 ID 保证结果落在同一逻辑位置。

### 各后端

内存后端不跨进程恢复。JSONL 忽略不完整尾部事务。SQLite 在取得新 fence 写者租约后恢复。所有后端必须得到相同逻辑状态。

### 缺失身份

数据损坏与运行时资源缺失必须区分。数据损坏拒绝恢复；缺失模型/工具以带内失败落定，不能替换成别的模型或工具。

## 4.5 崩溃位置与恢复策略

- 意图提交前：效果未获准，可安全重做纯准备。
- 意图提交后、落定前：不确定窗口，按 replay 策略处理。
- 落定事务后：结果权威，绝不重复 effect。
- 终止事务前：操作仍活动。
- 终止事务后：只读 `lane.lastResult`，不得重建操作。

## 4.6 中止

`abort()` 在 lane 变更线上持久记录取消意图，再触发进程内信号，并等待状态进入可观察结果。已开始 effect 只能尽力中止。工具批次必须为每个调用生成最终结果，以保持对话结构。恢复看到取消状态时继续对账。

## 4.7 Close——受控崩溃

`close()` 停止接受新工作，取消/等待进程内 effects 到安全边界，停止事件与遥测资源，并关闭会话。它不伪造完成结果，也不删除可恢复操作；未完成状态保持 suspended。若要业务中止，应先显式 `abort()`。

## 4.8 故障

权威提交失败后 Harness 进入 faulted，停止全部新副作用并拒绝变更。日志仍是有效前缀。修复存储后重新打开并恢复。数据损坏与暂时写入失败必须分别报告。

## 4.9 外部最终化

服务层可以依据租约/fence 接管死亡进程留下的会话，并调用恢复、继续或中止。只有当前 fenced 写者能提交最终状态。不能通过 PID 或网络状态猜测操作已完成。

# 第 5 部分——公开接口

## 5.1 Lane 接口

Lane 暴露提示、恢复、中止、手动压缩、导航、排队、取消队列、读取快照、订阅，以及模型/思考级别/活动工具配置。方法返回结构化结果，不以普通业务失败抛异常。

### 结果与错误

结果包含稳定 outcome（如 `completed`、`aborted`、`failed`、`declined`、`suspended`）、操作 ID、最终叶节点和结构化错误。调用方应按 outcome/code 分支，不解析消息。

## 5.2 Harness

Harness 暴露 `session`、`lane(name)`、`createLane()`、`listLanes()`、快照、订阅与 `close()`。构造选项包含会话、模型 registry、工具、资源、初始 `main` 配置、重试与压缩设置、队列模式、钩子、事件 sink、effects、时钟/ID、遥测上下文和自定义 entry projector。公开配置在发布前完成校验。

## 5.3 SessionTree

`SessionTree` 是 lane 绑定的只读/受控写入视图：读取 leaf、按 ID 取条目、扫描分支/条目、读取 fact，并在允许时追加消息/自定义条目或设置 fact。它不暴露 Harness 私有 register，也不能直接写 `op.*` 或移动其他 lane。

## 5.4 快照与订阅

快照是原子、可序列化的当前视图，包含各 lane 的 leaf、配置、阶段、操作摘要、队列、用量与最后结果。订阅必须无竞态衔接：取得快照后，能收到该快照提交序号之后的每个事件。事件不持久、不重放；重新连接时先取新快照。

## 5.5 事件

事件是被动通知，不能改变执行。主要包括运行、轮次/重试、消息流、工具、持久变更、结构操作与处理器故障。持久变更事件必须在事务提交后发出并携带提交序号。流式事件只表示进程内进度，不能归并为权威状态。监听器失败不得影响运行。

## 5.6 钩子

钩子包括 `before_run`、`before_resume`、`before_run_end`、`transform_context`、`before_request`、`before_payload`、`after_response`、`before_tool`、`after_tool`、`before_compaction`、`before_navigation`。同名钩子按注册顺序执行，后一个看到前一个的变更。崩溃前已执行但尚未随消费事务落定的钩子可能重跑，因此外部副作用必须幂等。

## 5.7 Agent loop 构件

底层公开一次提供商请求、一个工具批次和一个完整步骤的可组合原语。它们不持有持久状态；持久程序计数器、恢复与事务属于 Harness。兼容 `runAgentLoop()` 继续作为上层包装器。

## 5.8 遥测

Harness 显式接收 `TelemetryContext`，默认使用空操作实现。Span 覆盖 run、compaction、navigation、checkpoint、turn、step、tool、hook、sleep、event handler 与 session write；AI 请求 span 由共享 schema 描述。遥测失败不得影响业务。禁止默认记录提示词、完成内容、工具参数/输出、文件、请求头或凭据。完整字段见 [telemetry-schema.zh-CN.md](telemetry-schema.zh-CN.md)。

# 第 6 部分——未来：Postgres 分区保留

未来 Postgres 后端可按会话与时间/序号分区权威表，以支持大规模保留与归档，但必须保留相同的三存储模型、事务顺序、fenced 单写者和查询语义。分区裁剪不能变成运行时删除接口；合规擦除仍只能通过精确重写。

# 第 7 部分——Schema 演进

## 7.1 问题

条目不可变、register 保存当前状态、操作可能跨版本中断，因此新二进制必须能判断旧存储能否安全解释，不能靠宽松解码悄悄改变语义。

## 7.2 为什么该设计缩小了问题

只有三层数据需要演进：长期对话条目；长期 fact/lane 配置；短期 Harness 操作状态。终止操作会删除短期状态，因此绝大多数空闲会话无需迁移历史状态机事件。派生索引可重建。

## 7.3 机制：storage version 与打开时迁移

Metadata 保存 `storageVersion`。旧版本在当前 fenced 写者租约下按版本逐级迁移，每一步都是原子事务或原子存储替换；新于二进制的版本拒绝打开。迁移完成前不得执行外部效果。

## 7.4 迁移必须是全函数

每个迁移必须对来源版本所有合法状态有定义，包括活动操作的每个阶段。无法无损转换时，应把操作变成稳定失败/挂起结果，或拒绝并要求旧二进制完成，不能猜测。

## 7.5 三层策略重述

- 条目与账本尽量保持旧载荷，必要时通过精确重写迁移。
- Fact/lane register 在打开事务中转换为新总量形状。
- 操作 register 精确迁移每个状态；不支持的状态安全挂起或拒绝。
- 派生投影提高 generation 并重建，不迁移为权威事实。

# 第 8 部分——实现顺序

1. 固化条目/register/用量 schema、UUIDv7 与事务一致性测试。
2. 实现内存 Storage 与 Session/SessionRepo 边界。
3. 实现对话树、lane、fact、上下文投影和 fork。
4. 定义总量操作状态、纯转换与 effect 接口。
5. 实现 run 的接受、助手请求、工具、检查点和终止事务。
6. 加入恢复、中止、close、fault 与崩溃点测试。
7. 实现压缩、导航、队列和延迟写入。
8. 完成快照、事件、钩子、遥测与 agent-loop 构件。
9. 实现 JSONL，再实现带 fence 租约和分支缓存的 SQLite。
10. 加入 schema 迁移、v3 兼容、精确重写与独立搜索。

# 第 9 部分——不变量与测试

## 9.1 不变量

- 每个持久载荷只属于 entry、register 或 usage ledger。
- 事务外不可观察部分写入；`seq` 严格递增。
- Entry 与 usage 只写一次；运行时不删除。
- 每个活动 lane 恰有一个匹配 `op.meta`/`op.state`；空闲 lane 没有活动操作状态。
- `op.state` 是完整程序计数器，恢复不依赖历史 register 值。
- 外部 provider/tool effect 前已经提交意图，落定后不会重复。
- `replay: never` 的不确定工具不重跑，`safe` 才可重放。
- 每个工具调用最终都有一个结果，且顺序与助手调用一致。
- 待处理内容在提交边界上恰好位于 register 或 entry 之一。
- Lane 上下文除压缩外只在尾部增长。
- Compaction 的 `retainedTail` 完整，构造上下文不越过它。
- Fork 不复制活动操作、pending register、lastResult 或账本。
- 事件和遥测不参与正确性。
- 只有当前 fenced 写者能提交。
- 派生分支索引和搜索可以从权威三存储重建。

## 9.2 竞态目录

必须测试提示接受与中止、流式请求与 abort/close、工具并行落定、队列加入与检查点消费、配置 setter 与请求捕获、导航与同 lane 追加、租约续期与旧写者提交、fork 与源提交、订阅快照与下一事件、搜索同步与精确重写 generation、迁移与并发打开。测试应暂停在明确事务/effect 边界，不能依赖 sleep。

## 9.3 测试层级

1. 纯状态转换测试。
2. Storage conformance：事务、序号、查询、register、崩溃尾部、租约。
3. Session/tree conformance：分支、上下文、lane、fact、fork、投影。
4. Harness 场景测试：假 provider、假工具、可控 effects 和内存存储。
5. 崩溃矩阵：每次提交前后与 effect 内部终止，再重开恢复。
6. 后端集成：JSONL 截断、SQLite WAL/fence/查询计划与迁移。
7. 属性测试：随机 lane、分支、队列、重试与崩溃序列。

# 附录 A——术语表

- **Entry：** 对话树中不可变、带父节点的完整记录。
- **Register：** 带命名空间的当前可变值。
- **Usage row：** 追加式成本记录。
- **Lane：** 共享树上的具名叶节点、配置、队列与串行操作域。
- **Operation：** 一次已接受的 run、compaction 或 navigation。
- **Program counter：** `op.state` 中可直接恢复的总量当前状态。
- **Checkpoint：** 步骤之间刷新延迟写入、队列、压缩判断与终止钩子的安全边界。
- **Effect sandwich：** 意图提交、外部效果、落定提交。
- **Pending entry：** 已持久但尚未进入树的条目载荷。
- **Fact：** 不属于树的会话级最新值。
- **Projection：** 可从权威数据重建、没有权威性的索引或统计。
- **Fence：** 防止旧写者在租约失效后继续提交的单调令牌。
- **Precise rewrite：** 管理级一致快照复制与原子替换，是运行时不可变规则的唯一删除例外。

# 附录 B——coding-agent v3 格式兼容

这里的 v3 指旧 coding-agent JSONL 会话格式，不是本文版本。Repository 在打开时把旧 header、树条目、会话名、标签、模型/思考配置和 parent path 规范化为新 Session 视图；旧 ID 不符合 UUIDv7 时，导入/精确重写会重新分配，并重写父引用。无法解析为可用 header ID 的父路径保存在 `legacyParentSessionPath`。

旧会话没有持久 lane/操作状态，打开后视为一个空闲 `main`。首次 Harness 附加时写入总量配置。旧压缩条目必须转换为带完整 `retainedTail` 的自包含检查点；无法证明完整时不得越过它构造上下文。兼容层不得伪造活动操作、用量账本或已执行效果。

# 附录 C——开放问题

- 搜索服务如何以类型安全方式接收 repository 专用元数据过滤（例如 `cwd`）。
- Postgres 分区、归档和精确重写如何协调 generation 与读者快照。
- 应用自定义 entry schema 的长期版本化与跨二进制迁移策略。
- Provider 不确定窗口是否需要可选的外部幂等键或账单对账接口。
- 大型 `pending.entry` 在 JSONL 快照压缩前的空间治理策略。
