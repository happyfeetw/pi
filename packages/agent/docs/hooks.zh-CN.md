# AgentHarness 钩子设计

<!-- Synced from jot 3utlzkxy. Edit this file in-repo going forward. -->

最终设计。

## 核心模型

事件通过仅存在于类型层面的 phantom（幻影类型）携带结果类型：

```ts
declare const HookResult: unique symbol;

interface HookEvent<TType extends string, TResult = void> {
	type: TType;
	readonly [HookResult]?: TResult;
}

type ResultOf<E> = E extends { readonly [HookResult]?: infer R } ? R : void;

type HookHandler<E, Ctx> = (
	event: E,
	ctx: Ctx,
	signal?: AbortSignal,
) => ResultOf<E> | void | Promise<ResultOf<E> | void>;

type HookObserver<E, Ctx> = (
	event: E,
	ctx: Ctx,
	signal?: AbortSignal,
) => void | Promise<void>;
```

示例：

```ts
interface ContextEvent extends HookEvent<"context", { messages?: AgentMessage[] }> {
	type: "context";
	messages: AgentMessage[];
}

interface ToolCallEvent extends HookEvent<"tool_call", { block?: boolean; reason?: string }> {
	type: "tool_call";
	toolName: string;
	input: Record<string, unknown>;
}

interface MessageEndEvent extends HookEvent<"message_end"> {
	type: "message_end";
	message: AgentMessage;
}
```

不需要结果映射，也不需要规格表；每种事件类型自行定义结果。

## Hooks 接口

```ts
interface AgentHarnessHooks<E extends HookEvent<string, unknown>, Ctx> {
	context: Ctx;

	setContext(ctx: Ctx): void;

	observe(handler: HookObserver<E, Ctx>): () => void;

	on<TType extends E["type"]>(
		type: TType,
		handler: HookHandler<Extract<E, { type: TType }>, Ctx>,
	): () => void;

	emit<TEvent extends E>(
		event: TEvent,
		signal?: AbortSignal,
	): Promise<ResultOf<TEvent> | undefined>;

	addCleanup(cleanup: () => void | Promise<void>): () => void;

	clear(): Promise<void>;
	dispose(): Promise<void>;
}
```

关键职责划分：

- `observe()` 以只读方式接收所有事件，返回值被忽略。
- `on(type, handler)` 参与对应事件的语义处理。
- `emit(event)` 是 `AgentHarness` 唯一调用的方法。
- `clear()` 移除观察器和处理器，并执行清理函数。

## 默认实现内部结构

```ts
class DefaultAgentHarnessHooks<E extends HookEvent<string, unknown>, Ctx>
	implements AgentHarnessHooks<E, Ctx> {
	context: Ctx;

	private observers = new Set<HookObserver<E, Ctx>>();
	private handlers = new Map<string, Set<HookHandler<any, Ctx>>>();
	private cleanups = new Set<() => void | Promise<void>>();

	constructor(ctx: Ctx) {
		this.context = ctx;
	}

	setContext(ctx: Ctx): void {
		this.context = ctx;
	}

	observe(handler: HookObserver<E, Ctx>): () => void {
		this.observers.add(handler);
		return () => this.observers.delete(handler);
	}

	on(type, handler): () => void {
		let handlers = this.handlers.get(type);
		if (!handlers) {
			handlers = new Set();
			this.handlers.set(type, handlers);
		}
		handlers.add(handler);
		return () => handlers.delete(handler);
	}

	async emit(event, signal?) {
		for (const observer of this.observers) {
			await observer(event, this.context, signal);
		}

		switch (event.type) {
			case "context":
				return this.emitContext(event, signal);
			case "before_provider_request":
				return this.emitBeforeProviderRequest(event, signal);
			case "before_provider_payload":
				return this.emitBeforeProviderPayload(event, signal);
			case "before_agent_start":
				return this.emitBeforeAgentStart(event, signal);
			case "tool_call":
				return this.emitToolCall(event, signal);
			case "tool_result":
				return this.emitToolResult(event, signal);
			case "session_before_compact":
			case "session_before_tree":
				return this.emitFirstCancelOrLast(event, signal);
			default:
				await this.emitObservationHandlers(event, signal);
				return undefined;
		}
	}
}
```

`Map<string, ...>` 会丢失具体类型信息，因此实现内部允许使用类型断言；公开 API 仍保持完整类型约束。

## 变更语义

### 观察事件

```ts
await hooks.emit({ type: "message_end", message }, signal);
```

观察器先运行，然后运行 `message_end` 处理器。除非以后为该事件增加结果类型，否则返回值会被忽略。

### 上下文转换

处理器按顺序运行，每个处理器都看到当前版本的消息。

```ts
let current = event;

for (const handler of handlers("context")) {
	const result = await handler(current, ctx, signal);
	if (result?.messages) {
		current = { ...current, messages: result.messages };
	}
}

return current.messages === event.messages ? undefined : { messages: current.messages };
```

### 提供商请求/payload

按顺序转换，每个处理器都看到上一个处理器的输出。

```ts
let current = event;

for (const handler of handlers("before_provider_payload")) {
	const result = await handler(current, ctx, signal);
	if (result !== undefined) {
		current = { ...current, payload: result.payload };
	}
}

return changed ? { payload: current.payload } : undefined;
```

### 智能体启动前

收集注入的消息，并串联系统提示词。

```ts
let systemPrompt = event.systemPrompt;
const messages = [];

for (const handler of handlers("before_agent_start")) {
	const result = await handler({ ...event, systemPrompt }, ctx, signal);
	if (result?.messages) messages.push(...result.messages);
	if (result?.systemPrompt !== undefined) systemPrompt = result.systemPrompt;
}

return messages.length || systemPrompt !== event.systemPrompt
	? { messages, systemPrompt }
	: undefined;
```

### 工具调用

按顺序处理，遇到阻止结果后立即退出。

```ts
for (const handler of handlers("tool_call")) {
	const result = await handler(event, ctx, signal);
	if (result?.block) return result;
}
```

### 工具结果

按顺序累积补丁，每个处理器都看到已经应用前序补丁的结果。

```ts
let current = event;
let modified = false;

for (const handler of handlers("tool_result")) {
	const result = await handler(current, ctx, signal);
	if (!result) continue;

	current = {
		...current,
		content: result.content ?? current.content,
		details: result.details ?? current.details,
		isError: result.isError ?? current.isError,
	};

	modified = true;
}

return modified
	? { content: current.content, details: current.details, isError: current.isError }
	: undefined;
```

### Session-before 事件

按顺序处理，遇到取消结果后立即退出。

```ts
let last;

for (const handler of handlers(event.type)) {
	const result = await handler(event, ctx, signal);
	if (!result) continue;
	last = result;
	if (result.cancel) return result;
}

return last;
```

## Harness 用法

Harness 只执行：

```ts
await this.hooks.emit(event, signal);
```

或：

```ts
const result = await this.hooks.emit({ type: "context", messages }, signal);
return result?.messages ?? messages;
```

Harness 不存储处理器，不串联监听器，也不了解扩展策略。

## 上下文

上下文是普通对象，不会在每次发送事件时重新构造。

```ts
const hooks = new CodingAgentHooks({
	harness: harnessFacade,
	session: sessionFacade,
	ui: noUiFacade,
});
```

之后可以更新：

```ts
hooks.setContext({
	...hooks.context,
	ui: tuiFacade,
});
```

对于动态状态，应优先使用稳定的门面/方法，不要构造复杂的 getter：

```ts
interface CodingAgentHookContext {
	harness: HarnessFacade;
	session: SessionFacade;
	ui: UiFacade;
	models: ModelFacade;
}
```

每次运行的 `signal` 作为处理器第三个参数传入。

## 后续扩展加载

扩展加载逻辑可以放在 Harness 旁边，并负责构造 hooks：

```ts
const hooks = await loadExtensions({
	paths,
	context,
	hooks: new CodingAgentHooks(context),
});
const harness = new AgentHarness({ ..., hooks });
```

加载器向 hooks 注册：

```ts
hooks.on("context", handler);
hooks.on("tool_call", handler);
hooks.addCleanup(cleanup);
```

重新加载：

```ts
await hooks.clear();
const nextHooks = await loadExtensions(...);
harness.setHooks(nextHooks); // idle-only if supported
```

## 查缺补漏

### 1. 必须明确错误策略

现有 coding-agent 会捕获扩展错误、报告错误后继续。新 hooks 需要相同策略，可能是：

```ts
errorMode: "continue" | "throw"
onError(error)
```

对 coding-agent 而言，默认应为 `"continue"`。

### 2. 来源元数据很重要

现有 runner 知道错误、资源或工具来自哪个扩展。仅使用 `on()` 会丢失这些信息，除非增加注册元数据或 scope。

可能需要：

```ts
const scope = hooks.createScope({ sourceInfo });
scope.on("context", handler);
scope.addCleanup(...);
```

或 `on(type, handler, { sourceInfo })`。

### 3. 部分扩展能力是注册表，不是钩子

以下能力不通过 `emit()` 覆盖，应继续作为 `CodingAgentHooks` 或扩展宿主中的注册表：

- 工具
- 命令
- 快捷键
- 参数
- 消息渲染器
- 提供商注册
- OAuth 提供商
- 自定义模型提供商

这没有问题；它们不属于 `AgentHarness`。

### 4. 可以表达现有 coding-agent 事件

以下事件不存在设计障碍：

- `context`
- `before_provider_request`
- `after_provider_response`
- `before_agent_start`
- `message_end`
- `tool_call`
- `tool_result`
- `input`
- `user_bash`
- `resources_discover`
- `session_before_*`
- `session_*`
- 模型/推理选择事件
- 智能体/轮次/消息/工具生命周期事件

它们会成为由 `CodingAgentHooks` 处理的其他事件类型。

### 5. 必须精确保留旧语义

迁移 coding-agent 时，必须复制以下特殊行为：

- `input`：转换链，`handled` 触发短路。
- `user_bash`：采用第一个有意义的结果。
- `message_end`：替换后必须保持同一 role。
- `before_agent_start`：`ctx.getSystemPrompt()` 必须反映当前串联后的提示词。
- `resources_discover`：聚合路径并保留扩展来源。
- `tool_call`：参数变更必须对后续处理器可见。
- `tool_result`：后续处理器看到前序补丁。

该设计能够实现这些语义，但必须在默认/coding hooks 实现中明确编码。

### 6. `emit()` switch 可能漏掉自定义变更事件

如果子类增加了会产生结果的事件，却忘记覆盖 `emit()`，该事件会按纯观察事件处理。测试应捕获这种错误。如果以后容易出错，可以增加受保护的策略注册表，但初版不需要。

### 7. 观察器语义有意受限

观察器只接收一次最初发送的事件，不会看到每个中间变更状态。如果需要最终转换状态，应发送独立的最终事件，或使用该事件专用的处理器。

## 结论

该设计足以实现新的 coding-agent。它比当前 runner 更简单，能保持 Harness 清晰；只要 `CodingAgentHooks` 增加来源感知 scope、注册表、清理机制，并精确保留旧事件语义，就能继续支持重要的扩展能力。

--- Comments ---

Thread hn2xk0tzhj on "addCleanup(cleanup"
  [tmluyaub9v] Owner (2026-05-14T12:55:45.500Z): cleanup should be passed along optionally to on/observe
