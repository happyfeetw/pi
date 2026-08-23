# @earendil-works/pi-telemetry

为 Pi 各包提供厂商中立的遥测契约与类型化 schema 工具。

本包提供：

- 显式、基于回调的 `TelemetryContext` / `TelemetrySpan` 契约；
- 共享的 `NOOP_TELEMETRY_CONTEXT`；
- 参考实现 `InMemoryTelemetryContext`；
- 可序列化的 schema 定义与推导出的 TypeScript 类型；
- 不提供 exporter（导出器）、全局当前 span 状态，也不依赖任何遥测后端。

应用可以使用内存参考实现，也可以为 OpenTelemetry、Sentry、日志或其他后端提供适配器。Pi 各包显式传递遥测上下文，并分别定义自己的领域 schema。

## 目录

- [安装](#安装)
- [遥测概念](#遥测概念)
- [核心上下文 API](#核心上下文-api)
- [适配器契约](#适配器契约)
- [空操作上下文](#空操作上下文)
- [内存参考适配器](#内存参考适配器)
- [适配器一致性](#适配器一致性)
- [类型化 Schema](#类型化-schema)
  - [开始属性与完成属性](#开始属性与完成属性)
- [Schema 元数据](#schema-元数据)
- [Pi 包集成](#pi-包集成)
- [安全与可移植性](#安全与可移植性)
- [API 参考](#api-参考)
- [开发](#开发)
- [许可证](#许可证)

## 安装

```bash
npm install @earendil-works/pi-telemetry
```

## 遥测概念

遥测描述程序运行期间做了什么。本包用 span（跨度）、属性、事件、状态和显式上下文表示这些工作：

| 概念 | 直白含义 |
|---|---|
| **Span** | 一项操作的计时记录，例如加载账号或发起 AI 请求。工作开始前创建，工作结束时结束。 |
| **父子 span** | 一项操作可以包含更小的操作。请求 span 可包含缓存查询和数据库查询；它们共同形成一棵时间消耗树。 |
| **属性** | 附加到 span 的具名事实，例如 `provider: "openai"`、`cache.hit: true` 或 `item_count: 12`，用来描述操作及其结果。 |
| **事件** | span 期间某一时点发生的具名事项，例如 `retry.scheduled` 或 `cache.lookup`。事件没有持续时间，可以带自己的属性。 |
| **状态** | 操作结果：`ok` 或 `error`。错误状态可包含错误名称和消息。 |
| **上下文** | 标识新工作在 span 树中归属位置的句柄。从某个上下文启动 span，会让新 span 成为它的子节点。 |

例如，加载账号可以生成以下遥测：

```text
example.account.load                         span
├─ attributes: account.id=123, found=true   facts about the span
├─ event: example.cache.lookup              occurrence during the span
│  └─ attribute: cache.hit=false            fact about the event
└─ status: ok                               final outcome
```

Span 是诊断数据，不是业务状态。记录它不得改变账号加载是否执行、成功、失败或持久化。适配器负责把这些通用概念转换为 OpenTelemetry、Sentry、日志或其他后端中的对应概念。

## 核心上下文 API

`TelemetryContext` 围绕回调启动 span。回调接收一个 `TelemetrySpan`，它同时也是子 span 的显式父上下文。

```typescript
import {
  NOOP_TELEMETRY_CONTEXT,
  type TelemetryContext,
} from '@earendil-works/pi-telemetry';

async function loadAccount(
  accountId: string,
  telemetryContext: TelemetryContext = NOOP_TELEMETRY_CONTEXT,
) {
  return telemetryContext.startSpan(
    {
      name: 'example.account.load',
      attributes: { 'example.account.id': accountId },
    },
    async (span) => {
      const account = await readAccount(accountId);
      span.setAttributes({ 'example.account.found': account !== undefined });
      return account;
    },
  );
}
```

把回调 span 传给底层工作，即可显式建立嵌套：

```typescript
return telemetryContext.startSpan({ name: 'example.parent' }, async (parentSpan) => {
  return parentSpan.startSpan({ name: 'example.child' }, async (childSpan) => {
    childSpan.addEvent('example.cache.lookup', { 'example.cache.hit': true });
    return performWork();
  });
});
```

没有公开的 `end()` 方法。`startSpan()` 持有结束过程，在回调的值或 Promise 落定前保持 span 打开。预期失败如果通过普通返回值表示，应显式设置状态：

```typescript
return telemetryContext.startSpan({ name: 'example.save' }, async (span) => {
  const result = await save();
  if (!result.ok) {
    span.setStatus({
      status: 'error',
      error: { name: 'SaveError', message: result.reason },
    });
  }
  return result;
});
```

## 适配器契约

适配器实现 `TelemetryContext`，在通用 API 与后端之间搭桥。它必须：

- 创建子 span，并且同步、恰好一次调用回调；
- 保留回调返回值与拒绝值；同步抛出时，返回以同一个值拒绝的 Promise；
- 在返回的 Promise 落定前保持原生 span 打开；
- 除非显式设置状态，否则把正常完成视为 `ok`，把抛出或拒绝视为错误；
- 多次 `setStatus()` 采用最后一次写入；
- 合并 `setAttributes()` 调用，后出现的已定义值覆盖先前值，忽略 `undefined`；
- 让记录方法保持同步、被动且不抛异常；
- 忽略落定后的调用；
- 某次记录调用失败时，原子地忽略它并抑制后端失败，同时仍恰好执行一次业务回调。

适配器可以在内部激活后端原生环境上下文，以支持自动插桩；但 Pi 代码始终通过 `TelemetryContext` 参数传播父级。Exporter 缓冲、刷新、采样、后端 ID 和后端专用上下文对象都属于适配器。可用[适配器一致性套件](#适配器一致性)检查这些可观察语义。

## 空操作上下文

遥测可选时使用 `NOOP_TELEMETRY_CONTEXT`：

```typescript
import { NOOP_TELEMETRY_CONTEXT } from '@earendil-works/pi-telemetry';

const result = await NOOP_TELEMETRY_CONTEXT.startSpan(
  { name: 'example.operation' },
  () => runOperation(),
);
```

空操作上下文：

- 同步调用回调；
- 保留返回值与异步拒绝，并把同步抛出转换为以同一个值拒绝的 Promise；
- 包括嵌套 span 在内，都使用一个共享、冻结且惰性的 span；
- 不检查也不保留名称、属性、事件或状态。

## 内存参考适配器

`InMemoryTelemetryContext` 是后端中立的参考实现，适用于测试、本地诊断，以及有意只在进程内捕获且不使用 exporter 的应用：

```typescript
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();

await telemetry.startSpan(
  { name: 'example.operation', attributes: { input: 'demo' } },
  async (span) => {
    span.addEvent('example.started');
    span.setAttributes({ output_count: 3 });
  },
);

console.log(telemetry.getSpans());
```

`getSpans()` 按 span 开始顺序返回相互独立的快照。每个 `RecordedTelemetrySpan` 包含确定性的数字 ID、父 ID、合并后的属性、有序事件、最终状态、落定状态和确定性的结束序号；不记录时间戳。

该适配器可作为普通 `TelemetryContext` 安全使用，但存储无界且只存在于进程内。需要隔离测试或记录范围时，应创建新实例；除非调用方数据策略允许，否则不要捕获敏感属性。

## 适配器一致性

`@earendil-works/pi-telemetry/testing` 导出与测试运行器无关的分组一致性用例。Fixture 提供全新上下文，并把后端已完成的 span 转换为规范化 `RecordedTelemetrySpan` 快照：

```typescript
import {
  createTelemetryAdapterConformance,
  type TelemetryAdapterFixture,
} from '@earendil-works/pi-telemetry/testing';
import { describe, it } from 'vitest';

const conformance = createTelemetryAdapterConformance(async () => {
  const adapter = createMyTelemetryAdapter();
  return {
    context: adapter.context,
    getSpans: async () => adapter.normalizedSpans(),
    async [Symbol.asyncDispose]() {
      await adapter.close();
    },
  } satisfies TelemetryAdapterFixture;
});

for (const group of new Set(conformance.map((testCase) => testCase.group))) {
  describe(group, () => {
    for (const testCase of conformance.filter((candidate) => candidate.group === group)) {
      it(testCase.name, () => testCase.run());
    }
  });
}
```

套件检查同步单次准入、结果与拒绝标识、自动与显式状态、属性合并、事件顺序、落定后调用惰性、嵌套与并发父子关系，以及无法读取的遥测载荷失败是否被抑制。`getSpans()` 可以先刷新异步 exporter 再返回。测试子路径使用 Node 断言 API；遥测根包仍与运行时无关。

## 类型化 Schema

底层 span API 有意接受开放名称和属性包，让适配器保持通用。领域包可以定义封闭、可序列化的 schema，并从中推导精确 TypeScript 类型。

```typescript
import {
  createTypedSpanStarter,
  defineTelemetrySchema,
} from '@earendil-works/pi-telemetry';

export const EXAMPLE_TELEMETRY_SCHEMA = defineTelemetrySchema({
  version: 1,
  spans: {
    'example.read': {
      description: 'Read one resource',
      parents: { kind: 'any' },
      startAttributes: {
        'example.resource': {
          type: 'string',
          required: true,
          values: ['account', 'project'],
          description: 'Resource kind',
        },
      },
      endAttributes: {
        'example.item_count': {
          type: 'number',
          description: 'Number of returned items',
        },
      },
      events: {
        'example.cache': {
          description: 'Cache lookup result',
          attributes: {
            'example.cache.hit': {
              type: 'boolean',
              required: true,
              description: 'Whether the cache contained the resource',
            },
          },
        },
      },
      status: {
        default: 'ok',
        errorWhen: 'The read throws or returns an error result',
      },
    },
  },
} as const);

const startSpan = createTypedSpanStarter(
  telemetryContext,
  [EXAMPLE_TELEMETRY_SCHEMA],
);
```

Starter 为每个 span 暴露一个重载，并在编译时检查名称和属性。调用前必须缩窄联合类型名称，从而保留每个运行时名称与其属性 schema 的对应关系。回调会收到同一组 schema 上的子 starter，并已绑定到回调 span：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' },
  async (span, startChildSpan) => {
    span.addEvent('example.cache', { 'example.cache.hit': true });
    const accounts = await readAccounts();
    span.setAttributes({ 'example.item_count': accounts.length });

    await startChildSpan(
      'example.read',
      { 'example.resource': 'project' },
      async (childSpan) => {
        const projects = await readProjects();
        childSpan.setAttributes({ 'example.item_count': projects.length });
      },
    );

    return accounts;
  },
);
```

### 开始属性与完成属性

`startAttributes` 和 `endAttributes` 描述属性通常何时已知，并不是两套运行时存储：

| Schema 字段 | 记录方式 | 必填性 |
|---|---|---|
| `startAttributes` | 创建 span 时，通过类型化 starter 的 `attributes` 参数传入 | 每个定义显式设置 `required: true` 或 `false` |
| `endAttributes` | 稍后通过 schema 限定 span 的 `setAttributes()` 添加 | 始终可选 |

两组属性都会成为同一个后端 span 上的普通属性。不存在单独的结束属性载荷或结束回调。前例中，`example.resource` 在 `example.read` 开始时已知，而 `example.item_count` 要等 `readAccounts()` 返回后才知道：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' }, // required start attribute
  async (span) => {
    const accounts = await readAccounts();
    span.setAttributes({
      'example.item_count': accounts.length, // optional completion attribute
    });
    return accounts;
  },
); // resolving the callback settles the span
```

“结束”指完成信息补充：结束属性可以在回调活动期间的任意时点设置，无法取得时也可以省略。一次都不调用 `setAttributes()` 也合法。这对于早期失败、取消，以及并非每条路径都有的提供商专用数据很重要。

重复调用 `setAttributes()` 会合并到同一个属性包。同一键后出现的已定义值覆盖先前值，`undefined` 则被忽略。Schema 限定方法只接受当前 span 声明的结束属性。

属性不会结束 span。回调的返回、resolve、抛出或 reject 决定落定；实际结束操作由 `startSpan()` 执行。落定后的适配器调用不产生作用。

一个 starter 可以组合多份独立版本化的 schema：

```typescript
import { AGENT_TELEMETRY_SCHEMAS } from '@earendil-works/pi-agent-core';

const startAgentSpan = createTypedSpanStarter(
  telemetryContext,
  AGENT_TELEMETRY_SCHEMAS,
);
```

内联 schema 数组会自动保留 tuple 类型；单独声明的数组应使用 `as const`。数组内字面量重复的 span 名称会在编译时被拒绝；运行时不会合并、检查或保留 schema。

从 schema 推导的类型会拒绝缺少的必填属性、未知键、无效的封闭取值、未声明事件，以及空 schema 上的属性。结束属性始终是可选补充；类型系统不会强制调用 `setAttributes()`。

`defineTelemetrySchema()` 是类型化恒等函数。它返回普通、可 JSON 序列化的数据，不执行运行时校验或父级规则强制。

## Schema 元数据

支持的属性类型：

- `string`、`number` 和 `boolean`；
- `string[]`、`number[]` 和 `boolean[]`。

属性定义支持：

- `values`：标量值的封闭集合；
- `elementValues`：数组元素的封闭集合；
- `examples`：文档示例；
- `sensitive`：标记需要特殊处理的数据；
- `cardinality`：记录预期的 `low` 或 `high` 基数。

开始属性和事件属性声明 `required`，结束属性不声明；参阅[开始属性与完成属性](#开始属性与完成属性)。

父级元数据是描述性的 schema 数据：

- `{ kind: 'any' }`：根 span 或任意调用方 span；
- `{ kind: 'root_or_external' }`：根 span 或 schema 之外由调用方持有的 span；
- `{ kind: 'spans', spans: [...] }`：只允许列出的 schema span。

适配器无需理解 schema 对象。插桩辅助函数和测试使用它们，确保发出的名称与属性一致。

## Pi 包集成

包所有权有意拆分：

- `@earendil-works/pi-telemetry` 持有厂商中立契约、空操作与内存参考上下文、schema 工具和适配器一致性套件；
- `@earendil-works/pi-ai` 在提供商请求选项中接受并传播 `telemetryContext`，但不持有遥测 schema；
- `@earendil-works/pi-agent-core` 持有并导出 Pi AI 请求与 Harness schema、两者合并后的只读 schema tuple，以及类型化 span 辅助函数。

```typescript
import {
  AGENT_TELEMETRY_SCHEMAS,
  AI_TELEMETRY_SCHEMA,
  HARNESS_TELEMETRY_SCHEMA,
  startAiSpan,
  startHarnessSpan,
} from '@earendil-works/pi-agent-core';
```

Pi schema 使用自身持有的 `pi.ai.*`、`pi.harness.*` 和 `pi.session.*` 名称。适配器可以把它们转换为后端约定，但不得改变 Pi 发出的词汇表。

## 安全与可移植性

遥测是进程内诊断，不是持久应用状态。不要把 `TelemetryContext`、`TelemetrySpan` 或后端原生 trace 对象持久化到记录、消息、快照或延迟句柄中。

属性值有意只允许原始标量和数组。除非 schema 与数据策略明确允许，否则领域插桩应避开提示词、完成内容、工具参数或输出、文件内容、提供商载荷、请求头、凭据和自由格式错误详情。

本包不使用 `AsyncLocalStorage` 或其他运行时专用的环境上下文 API，适用于 Node.js、Bun、浏览器和 worker；后端适配器仍需自行负责运行时兼容性。

## API 参考

### 核心类型和值

| 导出项 | 用途 |
|---|---|
| `TelemetryContext` | 启动由回调管理的子 span |
| `TelemetrySpan` | 记录属性、事件与状态；同时作为子上下文 |
| `SpanOptions` | Span 名称与可选开始属性 |
| `SpanAttributes` / `AttributeValue` | 开放的适配器级属性包及支持的值 |
| `SpanStatus` | 显式 `ok` 或 `error` 状态 |
| `NOOP_TELEMETRY_CONTEXT` | 关闭遥测时使用的共享被动上下文 |
| `InMemoryTelemetryContext` | 进行确定性进程内记录的参考适配器 |
| `RecordedTelemetrySpan` | 规范化的已捕获 span 快照 |
| `RecordedTelemetryEvent` | 规范化的已捕获事件快照 |

### Schema 定义与推导

| 导出项 | 用途 |
|---|---|
| `defineTelemetrySchema()` | 可序列化 schema 数据的类型化恒等辅助函数 |
| `createTypedSpanStarter()` | 把父上下文绑定到一个或多个 schema 词汇表 |
| `TypedSpanStarter` | 带递归子绑定回调的精确 starter 类型 |
| `TelemetrySchemaDefinition` | 顶层 schema 形状 |
| `TelemetrySpanDefinition` | Span 元数据、父级、属性、事件与状态规则 |
| `TelemetryAttributeType` | 支持的标量与数组类型名 |
| `TelemetryAttributeMetadata` | 说明、敏感性与基数元数据 |
| `TelemetryAttributeDefinition` | 属性类型、允许值、示例和元数据 |
| `TelemetryStartAttributeDefinition` | 带必填性的开始属性定义 |
| `TelemetryEventAttributeDefinition` | 带必填性的事件属性定义 |
| `TelemetryEventDefinition` | 事件说明和属性定义 |
| `TelemetryParentDefinition` | 开放、外部根或有限 schema 父级规则 |
| `TelemetrySchemaSpanName` | 已声明 span 名称的联合类型 |
| `TelemetrySchemaSpanStartAttributes` | 一个 span 的精确推导开始属性 |
| `TelemetrySchemaSpanEndAttributes` | 一个 span 的可选推导结束属性 |
| `TelemetrySchemaSpanEventName` | 一个 span 声明的事件联合类型 |
| `TelemetrySchemaSpanEventAttributes` | 一个事件的精确推导属性 |
| `SchemaTelemetrySpan` | 限定到一个 schema span 的 span 视图 |
| `TelemetrySchemaSpanUnion` | Schema 中全部 span 的可辨识联合类型 |
| `InferStartAttributes` | 从开始定义推导必填与可选值 |
| `InferOptionalAttributes` | 从结束定义推导可选值 |
| `InferEventAttributes` | 从事件定义推导必填与可选值 |
| `InferRequiredAndOptionalAttributes` | 带必填性定义所用的共享推导工具 |
| `ExactTelemetryAttributes` | 拒绝预期属性集合之外的键 |

### 测试子路径

| 导出项 | 用途 |
|---|---|
| `createTelemetryAdapterConformance()` | 创建与运行器无关的适配器一致性用例 |
| `TelemetryAdapterFixture` | 每个用例使用的全新上下文与规范化快照读取器 |
| `TelemetryAdapterFixtureFactory` | 创建隔离 fixture |
| `TelemetryAdapterConformanceCase` | 由测试运行器执行的分组用例 |

## 开发

在本包目录运行：

```bash
npm test
npm run build
```

仓库级类型检查、格式化、lint 和冒烟检查运行：

```bash
npm run check
```

## 许可证

MIT
