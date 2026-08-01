# AgentHarness 生命周期

`AgentHarness` 是位于底层智能体循环之上的编排层，负责会话持久化、运行时配置、资源解析、操作锁定，以及面向扩展的变更语义。

本文描述当前方向和已经实现的行为。部分扩展/会话门面仍处于规划阶段，文中会明确标出。

## 最终生命周期目标

Harness 监听器和钩子应当能够闭包引用 `AgentHarness` 实例，并在文档允许的事件中调用公开 Harness API。这些调用不能破坏进行中的轮次快照、打乱持久化会话条目顺序、丢失待写入内容、造成结算死锁，或使 Harness 停留在错误阶段。

预期规则：

- 忙碌期间仍拒绝结构性操作
- 在文档约定的轮次安全点接受队列操作
- 运行时配置 setter 更新未来快照，不修改当前提供商请求
- 忙碌期间发起的会话写入持久排队，并按确定性顺序刷新
- getter 返回最新 Harness 配置，而不是进行中的快照
- 监听器/钩子目前不接收门面；如果它们闭包引用原始 Harness，并在活动运行中调用 `waitForIdle()` 等结算 API，可能造成死锁。未来门面应改为提供 `runWhenIdle()`。

`AssistantMessageStream` 已经将 SSE 或 WebSocket 读取等提供商传输流，与下游事件消费解耦。因此 Harness 可以等待监听器、扩展钩子、持久化和保存点工作，而不会阻塞提供商传输读取器，也无需重新引入临时事件队列。生命周期代码应优先在 Harness 边界显式等待并按顺序执行，不应让钩子/事件结算处于无人等待状态。

最终的生命周期加固应通过覆盖广泛的监听器/钩子可重入测试，证明这些保证成立。

## 错误处理

当前职责划分：

- 对于应当被控制、不得抛出的预期失败，底层能力和辅助函数使用 `Result<TValue, TError>`，例如 `ExecutionEnv`、文件系统/shell 操作、shell 输出捕获、资源加载和上下文压缩辅助函数
- `Session` 和 `AgentHarness` 等高层变更/编排 API 使用 reject/throw，避免返回容易被忽略的裸结果
- 在可行的情况下，公开 `AgentHarness` 失败统一为 `AgentHarnessError`；子系统错误保留为 `cause`

Harness 事件观察已经提交的状态。公开 mutator 会尽可能在提交前校验必要输入并完成持久化，然后等待通知。如果钩子或订阅者在提交后失败，状态变更不会回滚，公开方法会以代码为 `"hook"` 的 `AgentHarnessError` 拒绝。

## 状态模型

Harness 将状态分为四类。

### Harness 配置

Harness 配置是应用或扩展设置的最新运行时配置：

- 模型
- 推理级别
- 工具
- 启用工具名称
- 工具上下文来源
- 资源
- 流选项
- 系统提示词或系统提示词提供器

Getter 返回 Harness 配置，而不是进行中的提供商请求使用的快照。

Setter 会立即更新 Harness 配置，包括轮次正在执行时。变更影响下一次轮次快照，不影响当前提供商请求。

`setResources()` 接受具体资源，每次调用都会发送 `resources_update`，其中包含当前和先前资源的浅拷贝。应用负责从磁盘或其他来源加载/重新加载资源，并以新值调用 `setResources()`。

`getResources()` 返回当前资源的浅拷贝。它读取实时配置，而不是上一个轮次快照。

### 轮次快照

轮次快照是一次 LLM 轮次使用的具体状态，由 `createTurnState()` 创建，包含：

- 已持久化的会话消息
- 解析后的资源
- 解析后的系统提示词
- 模型
- 推理级别
- 全部工具
- 启用工具
- 解析后的工具上下文
- 流选项
- 派生的会话 ID

静态选项值直接使用。每次调用 `createTurnState()` 时，系统提示词提供器回调只执行一次。该轮次的所有逻辑使用同一快照。

创建快照时会浅拷贝资源数组，但不会深拷贝单个技能和提示词模板对象。

当已配置工具要求上下文不是 `undefined` 时，应用必须提供 `toolContext`。静态值会复用；零参数的同步或异步提供器则在每个轮次快照中解析一次。Harness 工具执行时会收到解析后的值。每个工具可以只在结构上要求自己需要的上下文字段。

创建快照时会浅拷贝流选项，也会浅拷贝 `headers` 和 `metadata` 映射，但不会深拷贝其中的值。每次提供商请求都会通过 `getApiKeyAndHeaders()` 重新解析凭据，以便刷新即将过期的 token；已配置的流选项和派生会话 ID 则来自当前轮次快照。

### 内置工具

包导出 `createReadTool()`、`createWriteTool()`、`createEditTool()` 和 `createBashTool()`。这些工具只通过工具上下文提供的 `ExecutionEnv` 执行文件系统和 shell 操作。每个工具在结构上要求共享的 `ExecutionToolContext`，其中包含 `env: ExecutionEnv`；应用可以提供更多字段。`createReadTool()` 接受可选图片处理器，由宿主完成转换和缩放，而无需让 agent 包依赖图片处理库。`createBashTool()` 接受异步 `prepare` 钩子，可结合当前工具上下文修改命令、工作目录、环境变量和环境继承策略。

### 会话

会话只包含已持久化条目。读取会话返回持久状态，不包括排队中的写入。

`Session.buildContextEntries()` 返回用于构造模型上下文、且感知上下文压缩的条目序列。`Session.buildContext()` 先从完整活动分支派生运行时状态，再将这些上下文条目投影为 `AgentMessage[]`。自定义条目默认不进入模型上下文；应用可以通过 `createSessionRepository({ store, contextBuildOptions })` 或 `buildContext()` 传入 `entryProjectors`，将指定自定义条目投影为消息。应用还可以传入可堆叠的 `entryTransforms`；它们在默认压缩转换后运行，用于在投影前筛选条目或调整顺序。

会话存储实现必须把叶节点变更持久化为 `leaf` 条目。`setLeafId()` 不能只是更新内存游标；它要追加持久条目，`targetId` 指向活动树叶节点，根节点则为 `null`。重新打开存储时，必须根据最新的叶节点相关持久条目重建当前叶节点。

### 待处理会话写入

操作活动期间请求的会话写入，会进入待处理会话写入队列。待处理写入以不含生成字段（`id`、`parentId`、`timestamp`）的会话条目形状表示。

待处理会话写入一定会持久化，并在保存点、操作结算和失败清理时刷新。

公开的待写入/会话门面 API 尚在规划，尚未实现。

## 操作阶段

Harness 有显式阶段：

```ts
type AgentHarnessPhase = "idle" | "turn" | "compaction" | "branch_summary" | "retry";
```

以下结构性操作要求 `phase === "idle"`，并在第一个 `await` 之前同步设置阶段：

- `prompt`
- `skill`
- `promptFromTemplate`
- `compact`
- `navigateTree`

Harness 不空闲时启动另一个结构性操作，会以代码为 `"busy"` 的 `AgentHarnessError` 拒绝。

以下操作可在适当的轮次执行期间使用：

- `steer`
- `followUp`
- `nextTurn`
- `abort`
- 运行时配置 setter

阶段/结算语义仍是暂定方案，需要完整的生命周期审查。

## 轮次执行

`prompt`、`skill` 和 `promptFromTemplate` 使用相同流程：

1. 断言处于空闲状态，并将阶段设为 `"turn"`。
2. 通过 `createTurnState()` 创建轮次快照。
3. 从该快照派生调用文本。
4. 通过 `executeTurn()` 执行轮次。

`skill` 和 `promptFromTemplate` 都从传入轮次的同一份快照解析资源，不会另行解析。

`steer`、`followUp` 和 `nextTurn` 接受文本及可选图片，并在内部创建用户消息。下一次由用户发起轮次时，`nextTurn` 消息会插入新用户消息之前。

队列模式是实时值，不纳入轮次快照：

- `getSteeringMode()` / `setSteeringMode()`
- `getFollowUpMode()` / `setFollowUpMode()`

运行期间改变队列模式，会影响下一次队列取出。取出只发生在安全点。

## 保存点

一个助手轮次及其工具结果消息全部完成后，会进入保存点。

在保存点，Harness：

1. 在该轮次由智能体产生的消息之后刷新待处理会话写入
2. 如果底层循环还可能继续，则创建新的轮次快照
3. 在下一次提供商请求前应用新的上下文、模型、推理级别、流选项和会话 ID 状态

这样，轮次期间对模型、推理级别、工具、资源、流选项和系统提示词的变更，可以影响同一次运行中的下一轮，但绝不会改变进行中的提供商请求。提供商传输读取已经由 `AssistantMessageStream` 解耦，因此可以直接等待保存点工作和钩子结算，以保持会话记录顺序确定；循环回调不会在保存点重新创建。

底层循环在提供商边界将 Harness `ThinkingLevel` 转换为提供商 `reasoning`：

- `"off"` → `undefined`
- 其他推理级别原样传递

`agent_end` 不需要刷新状态，只需刷新剩余待处理会话写入并清除操作阶段。`settled` 事件的精确时机仍在评审。

如果系统提示词回调在 `prompt`、`skill` 或 `promptFromTemplate` 启动时抛错，操作以 `AgentHarnessError` 拒绝，Harness 回到空闲状态。如果在 `prepareNextTurn` 创建保存点快照时抛错，底层智能体运行会记录一条助手错误消息。

## 钩子与事件

目标钩子系统见 [hooks.md](./hooks.zh-CN.md)。

摘要：

- `AgentHarness` 发送带类型的钩子事件，并消费带类型的结果。
- 单一 hooks 实现负责注册、清理、来源信息和结果 reducer。
- 观察钩子和变更钩子共用事件专用的 `on()` API；事件结果类型决定处理器是否可以返回结果。
- 产生结果的事件由带类型 reducer 表归并；应用专用 hooks 只为应用专用的结果事件增加 reducer。
- 钩子注册来源是注册记录的 sidecar 元数据。资源和工具来源属于应用专用具体值类型。
- 钩子上下文应是包含门面的普通对象，而不是原始内部对象或后期绑定的 getter 迷宫。

事件 payload 描述正在发生什么；Harness getter 描述未来快照使用的最新配置。钩子和监听器应尽可能按生命周期顺序等待结算。传输背压由 Harness 下层的 `AssistantMessageStream` 处理，因此 Harness 不需要为了保持 SSE 或 WebSocket 读取而另建异步事件队列。

### 摘要重试事件

Harness 配置了重试策略时，因提供商暂时性错误而重试的上下文压缩和分支摘要请求会发送以下生命周期事件：

- `retry_scheduled`：已安排重试。包含 `operation: "compaction" | "branch_summary"`、`attempt`、`maxAttempts`、`delayMs` 和 `errorMessage`。
- `retry_attempt_start`：退避延迟结束，重试的摘要请求开始。包含 `operation`。
- `retry_finished`：重试循环因成功、次数耗尽或中止而结束。包含 `operation`。

这些都是观察事件，不接受钩子结果。

## 规划中的会话门面

未来扩展应通过限定在 Harness 中的 `HarnessSession` 门面与会话交互，而不是直接操作原始会话。门面包装内部会话，并强制遵循 Harness 的待处理写入顺序语义。门面完成后，钩子和事件监听器的上下文可以暴露完整 `AgentHarness` 与会话门面，而无需开放会打乱顺序的原始会话写入。

规划中的读取语义：

- 读取委托给持久会话状态
- 读取不包括排队的待处理写入

规划中的写入语义：

- 空闲：立即持久化
- 忙碌：作为待处理会话写入入队

规划中的诊断 API 可以显式暴露待处理写入：

```ts
getPendingWrites(): readonly PendingSessionWrite[]
```

智能体产生的消息在 `message_end` 时持久化，以保持记录顺序。扩展/会话的待处理写入在保存点中排在这些消息之后刷新。

## 中止

轮次期间可以中止。中止会终止底层运行，并清空引导/后续队列。

中止不会清除 `nextTurn` 消息。通过 `nextTurn()` 排队的消息在中止后仍然保留，并在下一次用户发起轮次时插入用户消息之前。

中止不会丢弃待处理会话写入。如果抵达下一个保存点、发生 `agent_end`，或进入操作失败清理，都会刷新待处理写入。

中止屏障语义仍需审计。

## 上下文压缩和会话树导航

上下文压缩和会话树导航属于结构性会话变更。

它们只能在空闲时执行，不进入队列，并基于持久会话状态操作。下一次提示词会创建新轮次快照。

分支摘要生成是会话树导航操作的一部分。

`AgentHarness` 尚未实现自动压缩和重试决策点。

## 测试组织

Harness 测试应按领域拆分，避免集中到一个庞大的综合文件中。

当前结构：

- `packages/agent/test/harness/agent-harness.test.ts`：核心生命周期和公开 API 行为。
- `packages/agent/test/harness/agent-harness-stream.test.ts`：流选项和提供商钩子语义。

建议的未来结构：

- `agent-harness-resources.test.ts`：资源快照/加载语义。
- `agent-harness-tools.test.ts`：工具注册表 getter、启用工具语义和更新事件。
- `agent-harness-lifecycle.test.ts`：阶段/保存点/settled/可重入行为。

确定性的 Harness/提供商测试应使用 `pi-ai` faux provider（模拟提供商）：`registerFauxProvider`、`fauxAssistantMessage`。模拟响应工厂可以检查 `StreamOptions`、调用 `options.onPayload`，并在不使用真实提供商 API 或网络的情况下返回预设助手消息。

Harness 覆盖率与默认包测试分开配置：

```bash
npm run test:harness
npm run coverage:harness
```

`coverage:harness` 运行 `test/harness/**/*.test.ts`，报告 `src/harness/**/*.ts` 及其直接执行的非 Harness 运行时文件（`src/agent.ts`、`src/agent-loop.ts`）覆盖率，并写入 `coverage/harness`。`src/types.ts` 等纯类型依赖没有有意义的运行时覆盖率，因此不计入。

## 实现待办

以下清单跟踪将 `AgentHarness` 视为可迁移之前的剩余工作。进行中/规划项按难度从低到高排列，已完成项归档在末尾。

### 1. 增加明确的工具注册表读取/更新语义

状态：进行中

已完成：

- 增加 `setTools(tools, activeToolNames?)`。
- 增加 `setActiveTools(toolNames)`。
- 无效启用工具名称以 `AgentHarnessError` 拒绝。
- 通过 `AgentHarness<TContext, TSkill, TPromptTemplate, TTool>` 增加泛型应用工具和上下文形状。
- 从核心类型导出 `QueueMode`。
- 增加 `AgentHarnessOptions.steeringMode` 和 `followUpMode`。
- 增加实时 `getSteeringMode()` / `setSteeringMode()` 和 `getFollowUpMode()` / `setFollowUpMode()`。
- 增加 `getTools()` 和 `getActiveTools()`。
- 增加 `tools_update` 可观测性事件，包括仅启用工具发生变更的更新。
- 启用工具变更持久化为限定在分支内的 `active_tools_change` 条目。
- 重复工具名称和重复启用工具名称会被拒绝。

剩余：

- 无。

说明：

- 可观测性设计：[observability.md](./observability.zh-CN.md)

### 2. 设计每个 `AgentHarness` 的模型注册表

状态：规划中

已完成：

- 保留当前 `setModel()` 行为。

剩余：

- 决定应用如何提供模型注册表。
- 决定 Harness 存储具体 `Model` 对象、模型引用，还是两者。
- 对照注册表校验模型选择。
- 定义活动轮次和保存点期间的模型变更语义。

### 3. 完整的 `AgentHarness` 生命周期/状态审查

状态：进行中

已完成：

- 删除构造函数中的 `void syncFromTree()`、`syncFromTree()`、`liveOperationId` 和 `shell()`。
- 增加 `createTurnState()`、`applyTurnState()` 和 `executeTurn()`。
- 使用显式 `phase` 代替布尔空闲状态。
- 保存点刷新上下文、模型、推理级别、流选项和会话快照状态。
- 待处理会话写入使用不含生成字段的会话条目形状。
- 待处理会话写入在保存点、结算和失败清理时刷新。
- `steer`、`followUp` 和 `nextTurn` 根据文本和可选图片创建用户消息。
- `nextTurn` 消息插入新用户提示词之前。
- 结构性压缩/会话树操作通过 `finally` 恢复阶段。
- 公开 Harness 失败将子系统 cause 统一包装为 `AgentHarnessError`。
- 待处理会话写入逐项刷新，失败时不会丢弃。
- 如果队列更新通知失败，队列取出会回滚。
- `message_end` 先持久化，再通知订阅者。
- `abort()` 先发出取消信号，再发送通知；即使通知失败，仍等待回到空闲状态。
- 空闲时的模型/推理/工具更新先校验并持久化，再提交内存状态。
- `setLeafId()` 持久化 `leaf` 条目，确保存储重开后仍保留会话树导航结果。

剩余：

- 最终确定阶段/空闲语义。
- 审计 `settled` 是否可能过早发送。
- 让 `settled` 回调中的会话写入具有确定性。
- 审计 `agent_end` 前后的 follow-up 行为。
- 实现自动压缩决策点。
- 实现重试处理。
- 对照 coding-agent 校验 `before_agent_start` 钩子语义。
- 决定 `before_agent_start` 是否需要工具/工具片段等更多轮次信息。
- 记录或改变忙碌期间运行时配置事件的时间语义。
- 审计 `abort()` 屏障语义。

### 4. 实现通用钩子/事件扩展机制

状态：已在 [hooks.md](./hooks.zh-CN.md) 中完成设计，尚未实现

已完成：

- 删除 `AgentHarnessContext`。
- 钩子只接收事件 payload。
- `emitHook(event)` 从 `event.type` 派生钩子类型。
- 提供商请求/payload 钩子具有有序转换语义。

剩余：

- 增加 `HookEvent`、`ResultOf`、带泛型来源元数据的注册选项，以及单一 `AgentHarnessHooks` 实现。
- 将结果串联从 `AgentHarness` 移入 reducer 函数。
- 对基础 Harness reducer 进行类型检查，确保每个会产生结果的 `AgentHarnessEvent` 都定义 reducer 语义。
- 让 `AgentHarness` 接受并暴露具体 hooks 实例，并由构造函数推断应用专用 hooks。
- 定义通过钩子上下文暴露的首批 Harness/上下文门面。
- 保留现有提供商钩子行为，包括流选项补丁的删除语义。
- 增加 reducer 语义一致性测试：转换串联、补丁串联、提前 block/cancel、清理、来源元数据，以及应用专用 reducer 类型覆盖。

说明：

- 钩子设计：[hooks.md](./hooks.zh-CN.md)

### 5. 验证半持久化 Harness/会话恢复

状态：规划中

已完成：

- 编写持久化设计：[durable-harness.md](./durable-harness.zh-CN.md)

剩余：

- 决定会话是否拥有全部持久 Harness 状态，或大型内容是否需要 sidecar。
- 为队列、待处理写入、操作、轮次、提供商请求和工具调用定义持久条目。
- 定义恢复时对应用提供的工具、模型、扩展、资源、钩子和认证提供商的要求。
- 为未完成的智能体轮次、提供商请求、工具调用、上下文压缩和会话树导航定义保守恢复策略。
- 验证通过 reducer 从会话条目恢复。
- 决定中断操作是追加用户可见消息，还是只写内部操作条目。

说明：

- 提供商流不可恢复；应从持久边界重新开始，或将操作标记为已中断。
- 除非工具声明幂等/可安全重试，否则重试未完成的工具调用并不安全。

### 6. 最终生命周期加固测试

状态：规划中

已完成：

- 无。

剩余：

- 为相关事件增加广泛的监听器/钩子可重入测试。
- 测试从底层生命周期事件和 Harness 事件调用运行时配置 setter。
- 测试模型、推理、资源、工具、启用工具和流选项的运行时配置可观测性。
- 测试活动轮次和保存点中的资源/工具/模型/推理/流选项更新。
- 测试监听器和钩子中的会话写入，包括 `settled` 写入。
- 测试轮次事件、工具事件和提供商钩子中的队列操作。
- 测试忙碌期间拒绝结构性操作。
- 测试从监听器/钩子中中止。
- 测试活动操作期间的 getter 行为。
- 测试智能体消息与监听器待处理写入的确定性顺序。
- 测试异步监听器调用并等待 Harness API 时不产生死锁。
- 测试成功、提供商错误、钩子错误、中止、压缩和会话树导航后的阶段清理。

### 7. 后续 coding-agent 迁移计划

状态：规划中

已完成：

- 无。

剩余：

- 将 coding-agent 资源映射为带来源的加载器。
- 将应用级资源去重/来源管理保留在 Harness 外。
- 让扩展加载适配未来的钩子/会话门面。
- 将 UI/会话行为保留在核心之外。
- 将 coding-agent 的流/认证/重试/请求头行为迁移到 Harness 流配置和提供商钩子。

---

## 已完成的实现待办

### 8. 移除 `AgentHarness` 对 `Agent` 的依赖

状态：已完成

已完成：

- `AgentHarness` 直接调用 `runAgentLoop()`。
- Harness 自己负责运行生命周期、中止控制器、队列取出、提供商流配置、事件归并、会话持久化、待处理写入刷新和保存点快照。
- Harness 测试覆盖提示词构造、队列取出、中止行为、保存点刷新、待处理写入顺序、等待监听器结算、工具钩子和提供商流包装。

剩余：

- 无。

说明：

- 更广泛的监听器/钩子可重入覆盖由第 6 项跟踪。

### 9. 完成精选提供商/流配置

状态：已完成

已完成：

- 增加精选的 `AgentHarnessOptions.streamOptions`、`getStreamOptions()` 和 `setStreamOptions()`。
- 流选项、请求头、元数据和派生会话 ID 按轮次生成快照。
- Harness 自有流包装器调用 `streamSimple()`，并保留底层循环拥有的生命周期 `signal` 和 `reasoning`。
- `getApiKeyAndHeaders()` 在每次提供商请求时解析凭据。
- 实现 `before_provider_request`、`before_provider_payload` 和 `after_provider_response` 钩子。
- 流选项补丁支持显式删除字段和有序钩子串联。
- `agent-harness-stream.test.ts` 覆盖转发、认证合并、钩子补丁/删除/串联、payload 钩子，以及忙碌/保存点快照行为。

剩余：

- 无。

### 10. 完成底层 `Result` 清理

状态：已完成

已完成：

- 增加通用 `Result<TValue, TError>` 及辅助函数。
- 更新 `ExecutionEnv` 和 `NodeExecutionEnv`，使文件系统/进程操作返回带类型结果。
- 拆分文件系统和 shell 能力。
- 将 JSONL 会话存储/仓库迁移到文件系统 picks，不再直接导入 Node。
- 为流式追加场景增加 `ExecutionEnv.appendFile()`。
- 更新技能和提示词模板加载器，消费 `ExecutionEnv` 结果。
- 更新 shell 输出捕获，使其返回结果并使用 `ExecutionEnv`；完整输出溢出时通过 `appendFile()` 写入。
- 从浏览器安全的根导出中移除 `NodeExecutionEnv`。
- 用与运行时无关的 UTF-8 处理替代通用截断工具中的 `Buffer`。
- 将上下文压缩和分支摘要辅助函数改为返回带类型结果。
- 增加 `readTextLines()`，让 JSONL 元数据加载只读取头部一行。
- 从取消无意义的 Node 文件系统方法中移除无操作中止处理。
- 将跨越会话边界的文件系统错误映射为带类型 `SessionError`。
- 增加带类型分支摘要错误，以及保留 cause 的公开 Harness 错误归一化。
- 对非 `not_found` 文件系统失败，资源加载器报告结构化诊断。
- 扩充 `NodeExecutionEnv` 测试，覆盖文件操作、exec 错误、中止、回调、超时和 shell 输出溢出。

剩余：

- 无。

说明：

- 返回 `Result` 的底层能力/辅助 API 应继续保持不抛错。
- 会话存储/仓库/会话 API 应继续抛出带类型 `SessionError`。
- 公开结构性 Harness 失败应继续统一为 `AgentHarnessError`。
- Node 专用 API 应隔离在 `src/harness/env/nodejs.ts`、Node 后端存储/会话实现，或显式的 Node 专用入口。
- 增加 API 时继续审计通用 Harness 工具中的 Node 全局对象。
- 审计包导出，避免浏览器/通用导入引入 Node 专用模块。
- 随 API 扩展继续补充 `ExecutionEnv` 和 shell 输出契约测试。
