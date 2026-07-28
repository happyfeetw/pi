<!-- Synced from jot qe0ikdqs. Edit this file in-repo going forward. -->

# Pi 可观测性设计说明

## 目标

让 `packages/ai` 和 `packages/agent`/Harness 具备可观测性，同时不依赖 OpenTelemetry、Sentry 或任何 APM（应用性能监控）厂商。

Pi 应发送稳定、结构化的生命周期事件。外部监听器可以将这些事件转换成 OTel span（跨度）、Sentry span、日志、指标或自定义遥测。

## 心智模型

Trace（追踪）是一棵具有因果关系的工作树，例如一个用户轮次。

Span 是这棵树中一项有时间范围的操作。通常通过 ID 表示，而不是对象指针：

```ts
interface SpanRecord {
  traceId: string;
  spanId: string;
  parentSpanId?: string;
  name: string;
  startTime: number;
  endTime?: number;
  attributes: Record<string, unknown>;
  status: "ok" | "error";
}
```

示例：

```text
traceId=t1 spanId=s1 parent=-  name=pi.agent.prompt
traceId=t1 spanId=s2 parent=s1 name=pi.agent.turn
traceId=t1 spanId=s3 parent=s2 name=pi.ai.provider.request
traceId=t1 spanId=s4 parent=s2 name=pi.agent.tool_call
traceId=t1 spanId=s5 parent=s4 name=pi.session.append_entry
```

## 异步上下文

JavaScript 只有一个事件循环，但多条异步调用链可能交错执行。并发时，单个全局 `currentContext` 会产生错误。

`AsyncLocalStorage` 相当于 Node 中面向异步续体的 `ThreadLocal`。它让并发操作各自保留独立的当前上下文：

```ts
await Promise.all([
  runWithPiContext({ userId: "alice" }, () => harness.prompt("A")),
  runWithPiContext({ userId: "bob" }, () => harness.prompt("B")),
]);
```

深层代码可以据此读取当前异步调用链对应的正确上下文。

Pi 必须能运行在 Node、Bun、浏览器、worker 和其他 JavaScript 运行时中，因此 ALS 不能作为核心抽象，只应作为某种运行时适配器。

## 核心设计

Pi 自己提供一套小型、与运行时无关的可观测性抽象：

```ts
export interface PiObservabilityContext {
  traceId?: string;
  currentSpanId?: string;
  userContext?: Record<string, unknown>;
}

export interface PiObservabilityEvent {
  type: "start" | "end" | "error" | "event";
  name: string;
  traceId: string;
  spanId?: string;
  parentSpanId?: string;
  timestamp: number;
  durationMs?: number;
  context?: Record<string, unknown>;
  payload?: Record<string, unknown>;
  error?: { name: string; message: string };
}

export interface PiObservability {
  getContext(): PiObservabilityContext | undefined;
  runWithContext<T>(context: PiObservabilityContext, fn: () => T): T;
  emit(event: PiObservabilityEvent): void;
  hasSubscribers(): boolean;
}
```

公开 API：

```ts
export function configurePiObservability(observability: PiObservability): void;
export function subscribePiObservability(listener: (event: PiObservabilityEvent) => void): () => void;
export function runWithPiContext<T>(userContext: Record<string, unknown>, fn: () => T): T;
export function traceOperation<T>(name: string, payload: Record<string, unknown>, fn: () => T): T;
```

`traceOperation()`：

1. 读取当前上下文
2. 缺少 `traceId` 时创建一个
3. 创建新的 `spanId`
4. 将当前 span 作为 `parentSpanId`
5. 发送 `start`
6. 在子上下文中运行回调
7. 发送 `end` 或 `error`
8. 出错时重新抛出

伪代码：

```ts
function traceOperation<T>(name: string, payload: Record<string, unknown>, fn: () => T): T {
  const parent = getContext();
  const traceId = parent?.traceId ?? createId();
  const spanId = createId();
  const parentSpanId = parent?.currentSpanId;

  const child = { ...parent, traceId, currentSpanId: spanId };

  emit({ type: "start", name, traceId, spanId, parentSpanId, timestamp: Date.now(), context: parent?.userContext, payload });

  return runWithContext(child, () => {
    try {
      const result = fn();
      // Promise-aware implementation emits end/error after settlement.
      emit({ type: "end", name, traceId, spanId, parentSpanId, timestamp: Date.now(), context: child.userContext, payload });
      return result;
    } catch (error) {
      emit({ type: "error", name, traceId, spanId, parentSpanId, timestamp: Date.now(), context: child.userContext, payload, error: serializeError(error) });
      throw error;
    }
  });
}
```

## 运行时适配器

核心包不应导入仅限 Node 的 API。

可选实现：

- Node 适配器：使用 `AsyncLocalStorage` 保存上下文，并可选地通过 `diagnostics_channel` 发布。
- 浏览器/worker 后备实现：使用本地订阅者集合，以及受限或手动的上下文传播。
- Bun/Deno 适配器：使用相应运行时提供的异步上下文能力。

在 Node 中，可以把 diagnostics channel 作为被动事件总线：

```ts
import { channel } from "diagnostics_channel";
channel("pi.observability").publish(event);
```

订阅者无需 monkey-patch（运行时改写）Pi，即可创建 OTel/Sentry span。

## Pi 发送什么

Pi 只负责报告发生了什么，不直接创建 OTel/Sentry span。

首批最小事件名称：

```text
pi.agent.prompt
pi.agent.skill
pi.agent.prompt_template
pi.agent.compaction
pi.agent.branch_navigation
pi.agent.session.append_entry
pi.ai.provider.request
```

每项操作发送：

```text
start
end
error
```

后续可增加：

```text
pi.agent.turn
pi.agent.tool_call
pi.agent.queue_update
pi.ai.provider.retry
pi.ai.provider.first_token
pi.ai.provider.usage
pi.session.read
pi.session.write
```

## 最小埋点

### packages/agent

包装：

- `AgentHarness.prompt()`
- `AgentHarness.skill()`
- `AgentHarness.promptFromTemplate()`
- `AgentHarness.compact()`
- `AgentHarness.navigateTree()`
- `Session.appendTypedEntry()` 或存储追加门面

示例：

```ts
return traceOperation(
  "pi.agent.prompt",
  {
    sessionId: turnState.sessionId,
    provider: turnState.model.provider,
    model: turnState.model.id,
    promptLength: text.length,
    imageCount: options?.images?.length ?? 0,
  },
  () => this.executeTurn(turnState, text, options),
);
```

会话写入：

```ts
return traceOperation(
  "pi.agent.session.append_entry",
  { entryType: entry.type },
  async () => {
    await this.unwrap(this.storage.appendEntry(entry));
    return entry.id;
  },
);
```

### packages/ai

包装通用提供商边界：

- `streamSimple()`
- `completeSimple()`

示例：

```ts
return traceOperation(
  "pi.ai.provider.request",
  {
    api: model.api,
    provider: model.provider,
    model: model.id,
    sessionId: options.sessionId,
    reasoning: options.reasoning,
  },
  () => actualStreamSimple(model, context, options),
);
```

结束/错误 payload 可以包含安全的元数据：

- 停止原因
- 状态码
- 重试次数
- 输入/输出/token 总数
- 总费用
- 中止/超时标记

## 安全与脱敏

默认 payload 必须安全。

默认安全：

- 提供商
- 模型
- API 标识
- 会话 ID
- 条目类型
- 工具名称
- 状态码
- 停止原因
- token 数
- 费用
- 持续时间

默认不安全：

- 提示词
- 补全内容
- 工具参数
- 工具结果
- shell 输出
- 文件内容
- 提供商请求 payload
- 提供商响应体
- API 密钥
- 请求头

以后可以在显式选择加入并提供脱敏钩子的前提下，支持采集内容。

## 监听器行为

可观测性绝不能影响 Pi 的执行。

订阅者错误应被吞掉或隔离。Harness 钩子属于控制面，可以影响执行；可观测性订阅者是被动的，不能影响执行。

## 用户上下文

用户可以为某个轮次关联任意上下文：

```ts
await runWithPiContext(
  {
    userId: "u123",
    orgId: "acme",
    region: "eu",
  },
  () => harness.prompt("fix this"),
);
```

该异步调用链中发送的每个事件都会包含上下文：

```ts
{
  type: "start",
  name: "pi.ai.provider.request",
  traceId: "t1",
  spanId: "s3",
  parentSpanId: "s1",
  context: {
    userId: "u123",
    orgId: "acme",
    region: "eu",
  },
  payload: {
    provider: "anthropic",
    model: "claude-sonnet-4",
  },
}
```

OTel 适配器可以将其映射为 span 属性，Sentry 适配器可以映射为 Sentry 上下文/span，自定义用户也可以直接记录 JSON。

## 包结构

最小的首版包：

```text
packages/observability
  runtime-agnostic context + traceOperation + subscribe
```

然后：

```text
packages/ai
  emits pi.ai.* events

packages/agent
  emits pi.agent.* / pi.session.* events
```

以后可选增加：

```text
packages/observability-node
  AsyncLocalStorage + diagnostics_channel bridge

packages/otel
  subscribes to pi events and creates OpenTelemetry spans
```

## 核心主张

Pi 定义稳定、安全的事件契约；适配器决定事件流向何处。

这样，AI/Harness 就能具备可观测性，同时避免核心包绑定 OTel、Sentry、仅限 Node 的 API 或 monkey-patching。
