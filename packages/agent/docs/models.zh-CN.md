# 模型架构

本文描述下一轮 `pi-ai` 模型/提供商重构的目标设计。这里写的是期望结构，不代表当前实现；内容应足以让后续会话直接开始实现。

目标：

- `Models` 只是一个简单的提供商运行时集合。
- 具体提供商自行负责元数据、认证、模型列表和流式行为。
- API 实现放在 `src/api/` 下，可复用并支持延迟加载。
- 具体提供商工厂放在 `src/providers/` 下。
- 用户只需导入实际使用的提供商。
- 导入提供商时不得立即导入体积较大的 SDK。
- 动态模型列表是一等能力：读取同步返回最近一次已知列表，获取最新数据则通过显式异步 `refresh` 完成。
- `models.json` 和扩展通过包装提供商来叠加能力，不再临时修改提供商内部状态。
- 旧版全局 API 只在明确且临时的 `/compat` 入口中保留。

当前 `pi-ai` 阶段不做：

- 暂不迁移 coding-agent 的 `ModelRegistry`。
- 不把流/API 注册表放进 `Models`。
- 暂不实现 Web OAuth 流程。
- 图像生成沿用聊天侧设计（`images-models.ts` 中的 `ImagesModels`/`ImagesProvider`）；旧版全局图像 API（`images.ts`、`images-api-registry.ts`）留在兼容层。

## 包结构

目标源码结构：

```txt
packages/ai/src/
  index.ts                    # core exports only; no built-in provider imports
  models.ts                   # Models runtime, Provider
  images-models.ts            # ImagesModels runtime, ImagesProvider (mirrors models.ts)
  compat.ts                   # temporary old-API compatibility entrypoint
  auth/                       # auth method types, helpers, shared resolveProviderAuth(), login callbacks
  api/                        # API implementations and lazy wrappers
    openai-completions.ts     # real implementation, imports SDKs, exports stream/streamSimple
    openai-completions.lazy.ts
    openai-responses.ts
    openai-responses.lazy.ts
    openai-codex-responses.ts
    openai-codex-responses.lazy.ts
    azure-openai-responses.ts
    azure-openai-responses.lazy.ts
    anthropic-messages.ts
    anthropic-messages.lazy.ts
    google-generative-ai.ts
    google-generative-ai.lazy.ts
    google-vertex.ts
    google-vertex.lazy.ts
    mistral-conversations.ts
    mistral-conversations.lazy.ts
    bedrock-converse-stream.ts
    bedrock-converse-stream.lazy.ts
    openrouter-images.ts      # image-generation API implementation
    openrouter-images.lazy.ts
    lazy.ts                   # lazyStream()/lazyApi() helpers
    (shared helpers: openai-responses-shared, google-shared, transform-messages, ...)
  providers/                  # concrete provider factories and per-provider catalogs
    openai.ts
    openai.models.ts          # generated OpenAI catalog
    openai-codex.ts
    openai-codex.models.ts
    anthropic.ts
    anthropic.models.ts
    google.ts
    google.models.ts
    ...one pair per built-in provider...
    openrouter-images.ts      # image-generation provider factory
    faux.ts                   # test provider factory
    all.ts                    # explicit aggregate: builtinModels(), builtinImagesModels(), getBuiltin*()
  auth/oauth/                 # Canonical OAuth implementations (node), lazy-loaded
```

`src/index.ts` 必须只包含核心能力，不得导入：

- 生成的模型目录
- 内置提供商工厂
- 提供商 SDK 实现
- 仅限 Node 的 OAuth 模块
- `providers/all`
- `compat`

提供商、API 和兼容层分别通过明确的子路径导出。

## 公开用法

最小提供商用法：

```ts
import { createModels } from "@earendil-works/pi-ai";
import { openaiProvider } from "@earendil-works/pi-ai/providers/openai";

const models = createModels();
models.setProvider(openaiProvider());

const model = models.getModel("openai", "gpt-4o-mini");
if (!model) throw new Error("model not found");

const response = await models.complete(model, context);
```

使用多个提供商：

```ts
const models = createModels();
models.setProvider(openaiProvider());
models.setProvider(openrouterProvider());
```

显式使用包含全部内置项的重量级元数据入口：

```ts
import { builtinModels } from "@earendil-works/pi-ai/providers/all";

const models = builtinModels();
```

`providers/all` 可以导入全部提供商元数据和目录，但仍不得立即导入 SDK 实现；提供商流通过延迟包装器加载。

## 核心运行时：Models

`Models` 是提供商集合，并负责应用认证信息和提供流式调用便利方法。它不包含流注册表，也不包含认证解析策略对象。

```ts
export function createModels(options?: {
  /** App-owned credential storage. Default: in-memory store. */
  credentials?: CredentialStore;
  /** Environment access for auth resolution (env vars, file existence). Default: process.env/node:fs backed; injectable for tests and non-Node hosts. */
  authContext?: AuthContext;
}): MutableModels;

export interface Models {
  getProviders(): readonly Provider[];
  getProvider(id: string): Provider | undefined;

  /** Sync read of last-known models. Best-effort: a provider whose getModels() throws yields no models. */
  getModels(provider?: string): readonly Model<Api>[];
  /** Dynamic lists are honestly Model<Api>; narrow with the hasApi() guard. */
  getModel(provider: string, id: string): Model<Api> | undefined;

  /**
   * Ask dynamic providers to re-fetch their model lists. With a provider id,
   * rejects on that provider's failure; without, refreshes all concurrently
   * best-effort. Static providers are no-ops.
   */
  refresh(provider?: string): Promise<void>;

  /**
   * Resolve request auth for a model. Includes source label for status UI.
   * Resolves undefined when the provider is unknown or unconfigured. Rejects
   * with ModelsError ("oauth" on refresh failure, "auth" on api-key/store
   * failure); status/availability UIs catch rejections and render
   * "needs re-login" instead of treating them as unconfigured.
   */
  getAuth(model: Model<Api>): Promise<AuthResult | undefined>;

  stream<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: ApiStreamOptions<TApi>,
  ): AssistantMessageEventStream;

  complete<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: ApiStreamOptions<TApi>,
  ): Promise<AssistantMessage>;

  streamSimple(model: Model<Api>, context: Context, options?: SimpleStreamOptions): AssistantMessageEventStream;
  completeSimple(model: Model<Api>, context: Context, options?: SimpleStreamOptions): Promise<AssistantMessage>;
}

export interface MutableModels extends Models {
  /** Upsert/replace by provider.id. Provider ids are unique. */
  setProvider(provider: Provider): void;
  deleteProvider(id: string): void;
  clearProviders(): void;
}
```

移除的概念：

```txt
no Models.setStreamFunctions() / getStreamFunctions()
no api-registry as a real dispatch mechanism
no Models.provider(id) builder, no setModel/upsertModel/patchModel lifecycle
no ModelAuthResolver / setAuthResolver — resolution policy is fixed, store is injected
```

应用如需不同的认证策略，应包装提供商（例如包装认证方法或 `getModels`），或在流式选项中显式传入请求认证信息。

## Provider

提供商是具体的运行时单元，负责自身 ID、名称、基础元数据、认证方法、模型列表和流式行为。

`Provider` 以其模型使用的 API 为泛型参数。具体工厂声明输出类型，例如 `openaiProvider(): Provider<"openai-responses" | "openai-completions">`，让直接使用工厂的调用方获得带类型的模型列表。`Models` 集合则以 `Provider<Api>` 保存提供商。

```ts
export interface Provider<TApi extends Api = Api> {
  readonly id: string;
  readonly name: string;

  readonly baseUrl?: string;
  readonly headers?: Record<string, string>;

  /**
   * Required: at least one of apiKey/oauth. Even ambient-credential providers
   * (env vars, AWS profiles, ADC) and keyless local servers provide apiKey
   * auth whose resolve() reports whether the provider is configured.
   * getAuth() returning undefined = not configured.
   */
  readonly auth: ProviderAuth;

  /** Current known models, sync. Static providers: the catalog. Dynamic providers: as of the last refresh (empty before the first). */
  getModels(): readonly Model<TApi>[];

  /** Dynamic providers only: fetch and update the model list. Concurrent calls share one in-flight fetch. */
  refreshModels?(): Promise<void>;

  stream<T extends TApi>(model: Model<T>, context: Context, options?: ApiStreamOptions<T>): AssistantMessageEventStream;

  streamSimple(model: Model<TApi>, context: Context, options?: SimpleStreamOptions): AssistantMessageEventStream;
}
```

不存在 `Provider.api` 字段。API 标识由 `model.api` 携带，提供商内部负责分派，参见 `createProvider()`。

保留 `Model.api`：现有元数据和测试仍在使用，诊断时也有价值，提供商构造过程还需据此选择 API 实现。但 `Models` 永远不根据它分派，由提供商负责。

### 带类型的流式选项

完整流式选项因 API 而异。`Model<TApi>` 的价值在于可以从 API 推导选项类型：

```ts
// types.ts — type-only imports from API impl modules are erased, so this is tree-shake safe
export interface ApiOptionsMap {
  "anthropic-messages": AnthropicOptions;
  "openai-completions": OpenAICompletionsOptions;
  "openai-responses": OpenAIResponsesOptions;
  "openai-codex-responses": OpenAICodexResponsesOptions;
  "azure-openai-responses": AzureOpenAIResponsesOptions;
  "google-generative-ai": GoogleOptions;
  "google-vertex": GoogleVertexOptions;
  "mistral-conversations": MistralOptions;
  "bedrock-converse-stream": BedrockOptions;
}

export type ApiStreamOptions<TApi extends Api> = TApi extends keyof ApiOptionsMap
  ? ApiOptionsMap[TApi]
  : StreamOptions & Record<string, unknown>;
```

自定义 API 字符串回退到通用结构。

### 带类型的模型收窄

运行时模型列表是动态的，因此 `models.getModel()`/`getModels()` 如实返回 `Model<Api>`。以下三处提供更精确的类型：

1. **`hasApi()` 类型守卫**：对动态查找结果进行运行时校验和类型收窄，无需盲目断言：

   ```ts
   export function hasApi<TApi extends Api>(model: Model<Api>, api: TApi): model is Model<TApi>;

   const model = models.getModel("anthropic", "claude-opus-4-7");
   if (model && hasApi(model, "anthropic-messages")) {
     // model: Model<"anthropic-messages">, stream options fully typed
   }
   ```

2. **`getBuiltinModel()`**：同步查询生成的模型目录，并通过重载实现 `(provider, id) -> Model<精确 API 字面量>`。适合硬编码的已知模型。

3. **`Provider<TApi>` 工厂**：不使用 `Models` 集合、直接使用提供商时，也能获得带类型的模型列表。

有意不做：让 `models.getModel(provider, ...)` 关联到带类型的提供商/模型 ID，需要静态知道可变运行时集合中安装了哪些提供商。Harness 路径（`streamSimple` + `SimpleStreamOptions`）与具体 API 无关，不受影响。

作为对比，Vercel AI SDK 把实现附着到模型对象上，虽然消除了分派类型问题，却导致模型不能再作为纯数据序列化，无法直接用于会话、RPC 和目录；其 `providerOptions` 也只是 `Record<string, JSON>`，仅靠 `satisfies` 约定检查。保持模型为纯数据、由提供商持有行为，可以在真正重要的地方保留更强类型。

### 名称冲突

`types.ts` 当前导出的 `type Provider = KnownProvider | string` 表示提供商 ID。应将该别名改名为 `ProviderId` 并修正调用处，把 `Provider` 名称留给上述接口。

## 提供商模型列表

读取保持同步，获取最新数据则使用显式异步动词。`Provider.getModels()` 返回当前已知列表：静态提供商返回完整目录，动态提供商（如 llama.cpp、OpenRouter 实时列表）返回最近一次刷新结果；`refreshModels()` 负责实际获取动态数据。

之所以这样拆分，是因为同步或异步联合类型（`Promise<T> | T`）容易埋下同步假设，直到遇到第一个异步提供商才爆炸；而全部异步又会迫使界面列表、扩展 `find`/`getAll` 等消费者为几乎总是静态的数据处理 Promise。同步读取加显式刷新既暴露了数据可能过期的事实，又保持契约单一：`getModels()` 返回最近已知值，`refresh()` 负责更新。获取结果返回的一刻就可能过期，明确命名刷新点更诚实。

应用自行决定刷新生命周期，例如启动时、重新加载注册表时或打开模型选择器时。要求最新数据的查找分两步：`await models.refresh("llamacpp"); models.getModel("llamacpp", id)`。

动态刷新必须是无副作用的发现过程：

```txt
OK: fetch /v1/models, enumerate local catalog, refresh cached remote model list
Not OK: load model, download model, mutate server state, run request probe
```

提供商特有的模型加载/卸载生命周期应放在应用或提供商管理命令中，而不是 `refreshModels()`。

## 流式调用路径

`Models.stream()` 根据 `model.provider` 找到提供商，解析认证信息并合并到请求选项，然后委托执行：

```ts
function stream(model, context, options) {
  const provider = this.getProvider(model.provider);
  if (!provider) {
    // produce an error stream, not a throw — see Error behavior
  }

  // async setup happens inside the returned stream (lazyStream pattern)
  const resolution = await this.getAuth(model);
  const requestModel = resolution?.auth.baseUrl ? { ...model, baseUrl: resolution.auth.baseUrl } : model;
  const requestOptions = mergeAuth(options, resolution?.auth); // explicit options win per-field

  return provider.stream(requestModel, context, requestOptions);
}
```

`stream()` 同步返回 `AssistantMessageEventStream`；认证解析、延迟模块加载等异步初始化在返回的流内部完成。当前 `register-builtins.ts` 中的 `createLazyStream` 已采用该转发模式，应将其提取为 `src/api/lazy.ts` 中的 `lazyStream()`。

请求热路径不做模型规范化：`stream()` 原样使用传入的模型对象。应用如需最新模型元数据，应先刷新提供商并重新读取（`await models.refresh(p); models.getModel(p, id)`），再开始轮次。

## `src/api` 下的 API 实现

API 实现是可复用的流式行为，不是提供商。

统一导出契约：每个真实实现模块只导出：

```ts
// src/api/anthropic-messages.ts — imports SDKs
export function stream(model, context, options) { ... }
export function streamSimple(model, context, options) { ... }
```

这样模块本身即可满足 `ProviderStreams`，延迟包装器只需一个通用辅助函数，无需为每种 API 单独接线。`ProviderStreams` 是无类型分派结构（实现模块导出的是具体类型函数，无法赋给泛型方法）；每种 API 的选项类型由模块自身以及 `Provider.stream()` 上的 `ApiStreamOptions` 提供：

```ts
export interface ProviderStreams {
  stream(model: Model<Api>, context: Context, options?: StreamOptions): AssistantMessageEventStream;
  streamSimple(model: Model<Api>, context: Context, options?: SimpleStreamOptions): AssistantMessageEventStream;
}

// src/api/lazy.ts
export function lazyApi(load: () => Promise<ProviderStreams>): ProviderStreams;

// src/api/anthropic-messages.lazy.ts
export const anthropicMessagesApi = (): ProviderStreams => lazyApi(() => import("./anthropic-messages.ts"));
```

导入链：

```txt
provider module -> lazy API wrapper -> dynamic import(real API impl) -> SDK deps
```

说明：

- Bedrock 在延迟包装器内部保留仅限 Node 的动态导入技巧（`importNodeOnlyProvider` 和 `.ts`/`.js` 扩展名改写）。Bun 构建使用的 `setBedrockProviderModule()` 移入 Bedrock 延迟包装器模块。
- 共享辅助模块（`openai-responses-shared.ts`、`google-shared.ts`、`transform-messages.ts`、提示词缓存、Copilot 请求头）与实现一起移到 `src/api/`。

## 多个具体提供商共享 API 实现

许多具体提供商共用同一种 API 实现，例如 OpenRouter、Groq、Cerebras、xAI、ZAI 等都使用 OpenAI Completions。它们通过引用共享延迟 API 对象：

```ts
import { openAICompletionsApi } from "../api/openai-completions.lazy.ts";

export function openrouterProvider(): Provider {
  return createProvider({
    id: "openrouter",
    name: "OpenRouter",
    baseUrl: "https://openrouter.ai/api/v1",
    auth: { apiKey: envApiKeyAuth("OpenRouter API key", ["OPENROUTER_API_KEY"]) },
    models: OPENROUTER_MODELS,
    api: openAICompletionsApi(),
  });
}
```

这保留了 Vercel AI SDK 的一个优点：用户导入具体提供商，共享协议实现则属于内部细节。

## 认证

请求认证输出保持精简：

```ts
export interface ModelAuth {
  apiKey?: string;
  headers?: Record<string, string>;
  baseUrl?: string;
}
```

无法表示为 `apiKey`、`headers` 或 `baseUrl` 的值属于提供商配置，而不是认证信息，例如 Vertex 的 project/location、Bedrock 的 region/profile、Azure 的 apiVersion；它们应作为提供商工厂选项。

### 提供商认证

`Provider.auth` 恰好有两个槽位。真实提供商最多只有一条 API 密钥路径和一条 OAuth 路径；槽位名称直接表达界面中 OAuth 与 API 密钥的区分，无需再使用 `kind` 判别字段或方法 ID：

```ts
export interface ProviderAuth {
  apiKey?: ApiKeyAuth; // stored key/provider env + ambient env/files/ADC/IAM
  oauth?: OAuthAuth;   // login flow + refresh
}

export interface ApiKeyAuth {
  name: string; // "Anthropic API key"

  /** Interactive setup (prompt for key/provider env). Absent = ambient-only (env, ADC, IAM). */
  login?(interaction: AuthInteraction): Promise<ApiKeyCredential>;

  /**
   * Resolve auth from the stored credential and/or ambient sources, merging
   * per field (credential.key ?? env("..."), credential.env?.NAME ?? env("...")).
   * undefined = not configured.
   */
  resolve(input: {
    model: Model<Api>;
    ctx: AuthContext;
    credential?: ApiKeyCredential;
  }): Promise<AuthResult | undefined>;
}

export interface OAuthAuth {
  name: string; // "Anthropic (Claude Pro/Max)"

  login(interaction: AuthInteraction): Promise<OAuthCredential>;

  /** Exchange the refresh token. Network call; throws on failure (invalid_grant etc.). Runs under the store lock. */
  refresh(credential: OAuthCredential): Promise<OAuthCredential>;

  /** Side-effect-free derivation of request auth from a valid credential. Covers Copilot-style per-credential baseUrl. Async so lazy wrappers can load the implementation. */
  toAuth(credential: OAuthCredential): Promise<ModelAuth>;
}

export interface AuthResult {
  auth: ModelAuth;
  /** Human-readable label for status UI: "ANTHROPIC_API_KEY", "OAuth", "~/.aws/credentials". */
  source?: string;
}

export interface AuthContext {
  env(name: string): Promise<string | undefined>;
  fileExists(path: string): Promise<boolean>; // supports leading ~
}
```

`refresh` 与 `toAuth` 分离后，`Models` 无需复杂闭包就能负责加锁刷新：刷新产生凭据，`toAuth` 则根据最终存入的凭据推导请求认证信息。

OAuth 实现直接使用与提供商无关的 `AuthInteraction` 协议。回调服务器流程会让 `manual_code` 提示与服务器回调竞速；回调先完成时中止提示，因此界面无需知道提供商特有的回调，也无需静态的回调服务器标志。

### 凭据

每个提供商保存一份带类型标记的凭据，与当前 auth.json 的结构完全一致（每个提供商 ID 对应 `type: "api_key" | "oauth"`）：

```ts
export interface ApiKeyCredential {
  type: "api_key";
  key?: string;
  env?: ProviderEnv; // e.g. Cloudflare account/gateway ids, Azure/Vertex/Bedrock scoped config
}

export interface OAuthCredential extends OAuthCredentials {
  type: "oauth"; // access, refresh, expires from OAuthCredentials
}

export type Credential = ApiKeyCredential | OAuthCredential;
```

`ApiKeyCredential.env` 保存提供商范围的环境/配置值，可与密钥同时存在，也可单独存在。`ApiKeyAuth.resolve()` 按字段合并，例如 `credential.key ?? env("CLOUDFLARE_API_KEY")`、`credential.env?.CLOUDFLARE_ACCOUNT_ID ?? env("CLOUDFLARE_ACCOUNT_ID")`。凭据判别值有意沿用当前 `auth.json` 的 `api_key`，因此文件存储不必进行有损类型转换。

### 凭据存储

存储由应用注入，`pi-ai` 提供内存默认实现。以提供商 ID 为键，每个提供商一份凭据：

```ts
export interface CredentialStore {
  /** Read the stored credential, possibly expired. Display/status use; request auth comes from Models.getAuth(). */
  read(providerId: string): Promise<Credential | undefined>;

  /**
   * Serialized write — the only write path. fn sees the current credential
   * because correct writes (refresh, login-during-refresh) depend on it;
   * return the new credential, or undefined to leave the entry unchanged.
   * Mutual exclusion per provider id, cross-process too where the backing
   * store supports it (file lock). Resolves with the post-write credential.
   */
  modify(
    providerId: string,
    fn: (current: Credential | undefined) => Promise<Credential | undefined>,
  ): Promise<Credential | undefined>;

  /** Remove (logout). Serialized against modify. */
  delete(providerId: string): Promise<void>;
}
```

有意不提供 `set`：缺少序列化保护的写入路径容易造成“读取—修改—写入”竞争，例如登录时覆盖刚刷新的凭据，或重复刷新 Token。调用方式如下：

```ts
await store.modify(pid, async () => credential);      // login: store this
await store.read(pid);                                // status UI ("logged in via OAuth")
await store.delete(pid);                               // logout
// refresh RMW happens inside Models.getAuth
```

错误语义：条目不存在时 `read` 返回 `undefined`；只有存储失败时方法才拒绝，`Models` 会将拒绝包装为代码为 `"auth"` 的 `ModelsError`。也可以实现尽力而为的存储：对外提供内存视图，并在内部记录持久化错误，这与当前 AuthStorage 行为一致。

### 固定的解析策略

`Models.getAuth(model)` 是决策树，而不是循环。只要存在已保存凭据，它就独占该提供商；只有完全没有已保存凭据时才检查环境认证。这与 AuthStorage 一致：刷新失败或凭据类型不匹配时，不会悄悄回退到环境变量。

```ts
const stored = await store.read(provider.id);
if (stored) {
  if (stored.type === "oauth" && provider.auth.oauth) {
    const oauth = provider.auth.oauth;
    let credential = stored;
    if (Date.now() >= credential.expires) {                 // optimistic check, lock-free
      const post = await store.modify(provider.id, async (current) => {
        if (current?.type !== "oauth") return undefined;    // logged out meanwhile
        return Date.now() >= current.expires                // authoritative check, under lock
          ? oauth.refresh(current)                          // throws -> ModelsError("oauth")
          : undefined;                                      // another process/request refreshed
      });
      if (post?.type !== "oauth") return undefined;
      credential = post;
    }
    return { auth: await oauth.toAuth(credential), source: "OAuth" };
  }
  if (stored.type === "api_key" && provider.auth.apiKey) {
    return provider.auth.apiKey.resolve({ model, ctx, credential: stored });
  }
  return undefined; // stored credential without matching handler blocks ambient
}
return provider.auth.apiKey?.resolve({ model, ctx, credential: undefined }); // ambient
```

特性：

- 双重检查加锁，与当前 `refreshOAuthTokenWithLock` 相同：有效 Token 只需一次 `read`、无需加锁；过期 Token 先加锁，再在锁内复查，全局只刷新一次，并在释放锁前持久化。
- 显式请求认证信息（流式选项中的 `apiKey`/`headers`）会在 `stream()` 中按字段覆盖合并，优先级最高。
- 刷新失败时抛出 `ModelsError("oauth")`；已保存凭据保持不变，以便重试。请求路径会把它作为包含真实原因的流错误暴露（例如“请运行 /login”）；状态/可用性界面捕获该拒绝并显示“需要重新登录”，这是 `getAuth` 的文档化契约。

### 替代 AuthStorage

coding-agent 的最终状态是删除 AuthStorage，把其能力映射到 `CredentialStore` 实现和组合层。

当前 `getApiKey` 的优先级及其新归属：

| 当前 AuthStorage | 新设计 |
|---|---|
| 运行时覆盖（CLI `--api-key`） | `withRuntimeOverrides(store, overrides)` 装饰器：`read` 将覆盖值作为 `ApiKeyCredential` 返回，但绝不持久化 |
| 保存的 `api_key`（通过 `resolveConfigValue` 支持 `$ENV`/`!command`） | 保存的 `ApiKeyCredential`；配置值解析在 coding-agent 的适配器/装饰器读取时完成，命令执行仍属于应用策略 |
| 保存的 `oauth` + 加锁刷新，失败时返回 undefined | 使用上述 `getAuth` 决策树；失败时连同原因拒绝，不再悄悄变成“未配置” |
| 环境变量（仅无已保存凭据时） | `apiKey.resolve` 的环境认证分支 |
| `fallbackResolver`（models.json 自定义提供商） | 删除；自定义提供商自行携带 `auth.apiKey` |

```txt
FileCredentialStore        ports AuthStorage's lock backend: read = memory snapshot,
                           modify = withLockAsync(re-read, fn, merge-write), delete,
                           internal error recording (drainErrors equivalent)
└─ withConfigValues        $ENV / !command at read
   └─ withRuntimeOverrides --api-key
      └─ createModels({ credentials: store })

login/logout UI            provider.auth.{oauth,apiKey}.login(interaction) + store.modify/delete
status UI                  store.read(pid) + getAuth try/catch ("needs /login" on rejection)
getOAuthProviders          presence of provider.auth.oauth across registered providers
```

### 登录回调

API 密钥和 OAuth 登录共用一个接口：

```ts
export interface AuthInteraction {
  /** Aborts the whole login flow. Per-prompt cancellation uses AuthPrompt.signal. */
  signal?: AbortSignal;

  prompt(prompt: AuthPrompt): Promise<string>;
  notify(event: AuthEvent): void;
}

/** `signal` lets the flow cancel a pending prompt when an out-of-band event resolves the step. */
export type AuthPrompt = { signal?: AbortSignal } & (
  | { type: "text"; message: string; placeholder?: string }
  | { type: "secret"; message: string; placeholder?: string }
  | { type: "select"; message: string; options: readonly { id: string; label: string; description?: string }[] }
  | { type: "manual_code"; message: string; placeholder?: string }
);

export type AuthEvent =
  | { type: "auth_url"; url: string; instructions?: string }
  | { type: "device_code"; userCode: string; verificationUri: string; intervalSeconds?: number; expiresInSeconds?: number }
  | { type: "progress"; message: string };
```

`prompt()` 返回输入或选择的字符串（`select` 返回选项 ID）。流程通过设置 `AuthPrompt.signal`，让 `manual_code` 提示与回调服务器竞速；回调先完成时中止提示。

### OAuth 挂载

支持 OAuth 的提供商始终挂载 OAuth，不提供工厂开关。流程采用延迟加载，因此只声明 OAuth 不产生实际成本；只有调用 `login()`/`refresh()` 才加载实现，从不登录的宿主也不会加载。

```ts
export function anthropicProvider(): Provider {
  return createProvider({
    id: "anthropic",
    name: "Anthropic",
    baseUrl: "https://api.anthropic.com/v1",
    auth: {
      apiKey: envApiKeyAuth("Anthropic API key", ["ANTHROPIC_API_KEY"]),
      oauth: lazyOAuth({
        name: "Anthropic (Claude Pro/Max)",
        load: () => import("../auth/oauth/anthropic.ts").then((m) => m.anthropicOAuth),
      }),
    },
    models: ANTHROPIC_MODELS,
    api: anthropicMessagesApi(),
  });
}
```

`lazyOAuth()` 包装动态导入的 `OAuthAuth`，使提供商定义无需导入实现也能声明 OAuth（`toAuth` 之所以为异步，正是因为这一点）：

```ts
export function lazyOAuth(input: {
  name: string;
  load: () => Promise<OAuthAuth>;
}): OAuthAuth;
```

OAuth 不得把仅限 Node 的代码（`node:http`、`node:crypto`）带进浏览器包。`lazyOAuth()` 内的动态导入采用与 Bedrock 延迟包装器相同、对打包器不透明的变量说明符技巧。浏览器宿主不会触发加载，因为既没有保存的 Node OAuth 凭据，也不会启动登录流程。未来如果加入 Web OAuth（sitegeist 已验证其可行性，包括 Web Crypto PKCE、认证标签页、fetch 交换 Token 和设备码轮询），它只是另一种 `OAuthAuth` 实现，不需要预留选项值。

`src/auth/oauth/` 中的内置流程直接实现 `OAuthAuth` 和 `AuthInteraction`，同时保持仅面向 Node 并延迟加载。Copilot 通过 `toAuth().baseUrl` 推导凭据特有的请求端点。

## 提供商包装与 models.json

`models.json` 是提供商包装层，不会原地修改提供商：

```ts
function withProviderOverrides(base: Provider, overrides: ProviderOverrides): Provider {
  return {
    ...base,
    name: overrides.name ?? base.name,
    baseUrl: overrides.baseUrl ?? base.baseUrl,
    headers: mergeHeaders(base.headers, overrides.headers),

    getModels: () => applyModelOverrides(base.getModels(), overrides.models),
    refreshModels: base.refreshModels?.bind(base),

    stream: base.stream,
    streamSimple: base.streamSimple,
  };
}
```

该方式可以与动态提供商组合，因为 `getModels()` 委托给基础数据源，`refreshModels()` 则直接透传。

models.json 中的请求认证配置（`$ENV`、`!command`、内联密钥）仍是应用拥有的旁路状态，可以作为显式请求认证信息，也可以由应用设为包装后提供商 `auth.apiKey` 上的自定义 `ApiKeyAuth`。

## 自定义提供商：createProvider()

一个辅助函数从各部分组装提供商，同时支持单 API 和混合 API 提供商：

```ts
export function createProvider(input: {
  id: string;
  name?: string;                 // default: id
  baseUrl?: string;
  headers?: Record<string, string>;
  auth: ProviderAuth;            // required, at least one of apiKey/oauth (no "no-auth" providers)
  /** Initial model list (empty for purely dynamic providers). */
  models: readonly Model<Api>[];
  /** Dynamic providers: fetch the current list; createProvider stores it and dedupes in-flight calls. */
  refreshModels?: () => Promise<readonly Model<Api>[]>;
  /** Single implementation, or map keyed by model.api for mixed-API providers. */
  api: ProviderStreams | Record<string, ProviderStreams>;
}): Provider;
```

- 单个 `api`：全部模型都通过它进行流式调用。
- `api` 映射：`stream()`/`streamSimple()` 根据 `model.api` 分派；未知 API 会产生流错误。

必须支持混合 API 的自定义提供商，例如 opencode Go/Zen 风格提供商会在同一提供商 ID 下暴露由不同 API 支持的模型。

内置提供商工厂内部也使用 `createProvider()`。models.json 自定义提供商可直接映射到它：

```json
{
  "providers": {
    "my-openai-proxy": {
      "api": "openai-completions",
      "baseUrl": "https://proxy.example/v1",
      "models": [ ... ]
    }
  }
}
```

## 兼容入口

在 coding-agent 迁移并删除旧接口前，`@earendil-works/pi-ai/compat` 保留旧版全局 API。新代码绝不导入它。

需要保留的旧语义：全局 `stream()` 仍可按 `model.api` 通过旧版 API 注册表分派，以支持自定义提供商、被修改的模型，以及覆盖内置 API 实现的测试或扩展。

- `stream/complete/streamSimple/completeSimple(model, ctx, opts)`：真正匹配内置提供商/模型/API 时，通过单例 `builtinModels()` 集合路由，从而与新运行时共享提供商认证、环境变量和 baseUrl 行为。未知提供商、修改过的模型或被覆盖的 API 注册则回退到 API 注册表分派，并注入 `getEnvApiKey`。
- 内置 API 注册副作用从根入口移到兼容层。兼容层可能在测试或扩展已经注册覆盖实现后才加载，因此会跳过已有注册的 API ID。`registerApiProvider()`/`unregisterApiProviders()` 继续写入兼容层本地注册表；`resetApiProviders()` 清空后重新注册内置项。
- 同步 `getModel/getModels/getProviders` 成为 `providers/all` 中 `getBuiltinModel/getBuiltinModels/getBuiltinProviders` 的弃用别名。它们始终只是读取生成目录，已经确认没有代码修改旧 `modelRegistry`。
- 重新导出各 API 的延迟流包装器（包括 `setBedrockProviderModule`）、`env-api-keys.ts` 和图像生成注册表/目录；这些内容都不再从根入口导出。
- `export * from "./index.ts"`：兼容层严格包含核心入口的全部能力，因此消费者可直接整体替换某个文件的导入路径，无需逐个调整符号。

coding-agent 和过渡阶段的 agent 包把这些符号的导入路径从 `@earendil-works/pi-ai` 改为 `@earendil-works/pi-ai/compat`，除此之外在 ModelManager 迁移前保持不变。

扩展宽限期：coding-agent 扩展加载器通过 jiti 别名和 Bun `virtualModules`，把 `@earendil-works/pi-ai` 根说明符解析到兼容入口。现有用户扩展继续使用旧版全局 API（`complete`、`getModel`、`registerApiProvider` 等）时，无需修改即可运行；只有 ModelManager 迁移删除兼容层后才会失效，届时在变更日志中提供迁移指南。类型检查用于温和提示：编辑器会把根入口解析为精简核心类型，因此需要通过类型检查的扩展源码必须从 `/compat` 导入旧全局符号；仓库中的扩展示例也会这样演示。

## 内置静态辅助函数

只读取生成目录、带类型且同步的辅助函数与目录放在一起，并从 `providers/all` 导出：

```ts
getBuiltinModel(provider, id)   // sync, typed overloads from generated catalog
getBuiltinModels(provider)      // sync
getBuiltinProviders()           // sync
```

通过 `Models` 实例进行的运行时查找，会同步读取最近已知的提供商列表：`models.getModel(...)`。要求最新数据的调用方应先执行 `await models.refresh(provider)`。

通过更新 `packages/ai/scripts/generate-models.ts`，按提供商拆分生成目录（`providers/<id>.models.ts`）。如果生成器改动在本阶段过大，可以推迟拆分；`providers/all` 和提供商工厂暂时导入单一的 `models.generated.ts`，并依赖 `sideEffects: false` 进行裁剪。

## Tree-shaking 与延迟导入

规则：

1. `@earendil-works/pi-ai` 主入口只包含核心能力。
2. 提供商模块只导入自身目录、认证辅助函数和延迟 API 包装器。
3. 延迟 API 包装器动态导入真实 API 实现。
4. 真实 API 实现导入 SDK 依赖。
5. OAuth 实现始终通过 `lazyOAuth()` 挂载，并通过对打包器不透明的动态导入延迟加载；提供商元数据绝不立即导入仅限 Node 的 OAuth 代码。
6. `providers/all` 导入全部内置提供商工厂和目录，是明确的重量级入口。
7. 提供商模块无副作用，导入提供商不会在全局注册任何内容。
8. `package.json` 的 `sideEffects` 只列出具有副作用的兼容层/图像注册文件；根入口和提供商模块保持可 Tree-shaking。
9. 进行代码拆分时，提供商 SDK 留在延迟分块中；不拆分时，打包器会把静态可达的延迟 API 实现折叠进单个包，`providers/all` 因而会带入全部静态可见 SDK。Bedrock 是例外，其 AWS SDK 实现隐藏在对打包器不透明、仅限 Node 的导入后，独立单文件包需要调用 `setBedrockProviderModule()`。

导出映射草案：

```json
{
  "exports": {
    ".": "./dist/index.js",
    "./compat": "./dist/compat.js",
    "./providers/all": "./dist/providers/all.js",
    "./providers/openai": "./dist/providers/openai.js",
    "./providers/anthropic": "./dist/providers/anthropic.js",
    "./providers/*": "./dist/providers/*.js",
    "./api/*": "./dist/api/*.js"
  }
}
```

浏览器冒烟检查（`scripts/check-browser-smoke.mjs`）必须继续通过：打包核心入口或任意非 Node 提供商入口时，不得带入 `node:http`/`node:crypto`。

## AgentHarness 集成

`AgentHarness` 接收一个 `Models` 实例。

- `AgentHarnessOptions.models` 为必填项。
- Harness 不会把 `Models` 快照写入轮次状态。
- 请求路径调用 `this.models.streamSimple(model, context, options)`；上下文压缩和分支摘要路径也一样。
- 请求路径不会异步调用 `models.getModel()` 做规范化；如果模型元数据需要刷新，应用应在开始轮次前更新所选模型。
- Harness 测试创建 `createModels()`，并安装虚拟提供商（来自 `providers/faux` 的 `fauxProvider()` 工厂）。

## coding-agent 的下一阶段（本轮不做）

coding-agent 分层构建提供商，并按会话绑定：

```txt
built-in providers (builtinModels)
-> models.json provider wrappers / custom providers (createProvider)
-> extension provider wrappers/additions
```

```ts
sessionModels.clearProviders();
for (const provider of layeredProviders) sessionModels.setProvider(provider);
```

coding-agent 负责：`FileCredentialStore`，用于替换 AuthStorage 的装饰器（参见“替代 AuthStorage”）、models.json 认证旁路状态（`$ENV`、`!command`）、命令执行策略、提供商状态标签（来自 `AuthResult.source`）、登录/退出界面（通过 `prompt()`/`notify()` 驱动 `auth.{apiKey,oauth}.login()`）、扩展生命周期和提供商管理斜杠命令。

当前过渡状态：

- `AgentHarness` 已接受 `Models` 实例，并用于轮次流式调用、上下文压缩和分支摘要。
- coding-agent 尚未使用 `AgentHarness`；`AgentSession` 仍通过 `streamFn` 驱动底层 `Agent`。
- coding-agent 仍使用旧版 `AuthStorage` 和 `ModelRegistry`，并通过 `@earendil-works/pi-ai/compat` 导入 pi-ai 旧版全局 API。
- 扩展加载器仍把 pi-ai 根入口映射到 `/compat`，作为旧扩展的运行时宽限期。

## 实现待办

任务落地后请勾选，并保持列表更新；后续会话将以此作为工作状态。

### 阶段 1：核心类型与运行时

- [x] 将 `types.ts` 中的 `Provider` 别名改为 `ProviderId`，并修正调用处。
- [x] 在 `types.ts` 中加入 `ApiOptionsMap` 和 `ApiStreamOptions<TApi>`，只使用类型导入。
- [x] 新增 `models.ts`：`Provider<TApi>` 接口、`hasApi()` 守卫、`ModelsError` 及错误码。认证类型位于 `src/auth/types.ts`：`ProviderAuth` = `{ apiKey?, oauth? }`、凭据、`CredentialStore`（每个提供商一份凭据，提供 `read`/`modify`/`delete`）、`AuthResult`、`AuthContext`、`ModelAuth`、登录回调；内存存储位于 `src/auth/credential-store.ts`；默认上下文位于 `src/auth/context.ts`（使用浏览器安全的 node:fs 技巧）；`lazyStream()` 位于 `src/api/lazy.ts`。
- [x] 实现 `Models`/`MutableModels`/`createModels({ credentials?, authContext? })`：提供商映射、同步 `getModel(s)`（按提供商隔离失败）、显式异步 `refresh(provider?)`、`getAuth`（决策树和双重检查加锁刷新），以及按字段合并认证信息的 `stream/complete/streamSimple/completeSimple`。测试：`packages/ai/test/models-runtime.test.ts`。
- [x] 保留元数据辅助函数：`calculateCost`、`getSupportedThinkingLevels`、`clampThinkingLevel`、`modelsAreEqual`。

### 阶段 2：`src/api/`

- [x] 把流式实现从 `src/providers/` 移到 `src/api/`，并按 API ID 重命名，例如 `anthropic.ts` 改为 `api/anthropic-messages.ts`。
- [x] 统一实现模块，每个模块只导出 `stream` 和 `streamSimple`。
- [x] 把共享辅助模块（`openai-responses-shared`、`google-shared`、`transform-messages`、`openai-prompt-cache`、`github-copilot-headers`、`cloudflare`、`simple-options`）移到 `src/api/`。
- [x] 将 `lazyStream()`/`lazyApi()` 提取到 `src/api/lazy.ts`。
- [x] 为每种 API 添加 `*.lazy.ts` 包装器；Bedrock 保留仅限 Node 的导入技巧和 `setBedrockProviderModule()`。
- [x] 删除 `providers/register-builtins.ts`。在阶段 5 的兼容层完成前，内置 API 注册暂留在 `stream.ts`；延迟 API 包装器从根入口导出。

### 阶段 3：提供商工厂与目录

- [x] 在 `src/auth/helpers.ts` 中实现认证辅助函数：`envApiKeyAuth()`（包含密钥提示登录）和 `lazyOAuth()`。OAuth 流通过 `auth/oauth/load.ts` 进行对打包器不透明的动态加载；其引用的 `OAuthAuth` 导出在阶段 4 落地。
- [x] 在 `models.ts` 中实现 `createProvider()`，支持单 API 和混合 API 映射，按 `model.api` 分派，未知 API 转为流错误。
- [x] 在 `src/providers/` 下为全部内置目录提供商建立工厂；Anthropic、OpenAI Codex 和 GitHub Copilot 通过 `lazyOAuth()` 挂载 OAuth；Amazon Bedrock（AWS 环境/配置文件）和 Google Vertex（密钥或 ADC 加 project/location）使用环境 `ApiKeyAuth`。
- [x] `providers/all.ts`：导出 `builtinProviders()`、`builtinModels()` 以及 `getBuiltinModel/getBuiltinModels/getBuiltinProviders`。
- [x] 提供用于测试的虚拟提供商工厂（`providers/faux.ts` 中的 `fauxProvider()`）；兼容层删除前保留旧版 `registerFauxProvider()`。
- [x] 通过 `scripts/generate-models.ts` 按提供商拆分生成目录（`providers/<id>.models.ts`）；`models.generated.ts` 改为生成的聚合入口。

### 阶段 4：OAuth 适配

- [x] 内置实现位于 `auth/oauth/`，并直接通过 `AuthInteraction.prompt()`/`notify()` 实现 `OAuthAuth`。它们是由提供商工厂延迟加载的私有实现。
- [x] 回调服务器流程让 `manual_code` 提示参与竞速，流程结束后通过 `AuthPrompt.signal` 中止提示。公开 `oauth` 子路径只保留 coding-agent 扩展所需的兼容类型。

### 阶段 5：打包

- [x] `index.ts` 只包含核心能力且无副作用，不含目录、提供商工厂、API 注册表、环境 API 密钥、图像、OAuth 或兼容层。带类型的目录读取函数 `getBuiltin*` 在 `providers/all.ts` 中实现，`models.ts` 不再导入 `models.generated.ts`。
- [x] `compat.ts`：包含 index 全部能力的超集，以及旧版 API 分派全局函数、弃用的 `getModel/getModels/getProviders` 别名、延迟 API 包装器和 `setBedrockProviderModule`、`getEnvApiKey`、图像能力。注册副作用位于此处，并跳过已有注册项。
- [x] 配置子路径导出映射（`./compat`、`./providers/*`、`./api/*`）；`sideEffects` 使用列出有副作用模块（兼容层、图像注册）的数组，不再设为 `false`。
- [x] 浏览器冒烟测试和 shrinkwrap 检查通过。入口现从 `/compat` 导入旧全局符号；内部旧全局导入已改到 `/compat`，涉及 agent/coding-agent/examples 的 42 个文件。Vitest 配置把 `/compat` 映射到源码；启动 CLI 的测试解析工作区 dist，因此已重新构建 `packages/ai` 和 `packages/agent` 的 dist。

### 阶段 6：AgentHarness

- [x] `AgentHarnessOptions.models` 必填，Harness 上保存只读 `models`；流式路径使用 `models.streamSimple()`。`StreamFn` 改为结构类型，不再依赖兼容类型；`Models.streamSimple` 满足该结构。
- [x] 上下文压缩/分支摘要接收 Harness 的 `Models` 实例。彻底移除 `getApiKeyAndHeaders`，`Models` 成为唯一认证路径；逐请求密钥解析改为集合上的提供商认证。`compact()`/`generateSummary()`/`generateBranchSummary()` 不再接收显式 `apiKey`/`headers` 参数。
- [x] Harness 测试使用 `createModels()` 和 `fauxProvider()`，每个虚拟提供商具有唯一 ID；不再依赖全局 API 注册表状态，也无需注销清理。

### 阶段 7：coding-agent 最小桥接

- [x] 把旧全局导入切换到 `@earendil-works/pi-ai/compat`，已随阶段 5 落地；兼容层是超集，因此只需改路径。扩展加载器把 pi-ai 根入口解析到兼容层，作为运行时宽限期。
- [x] 原先规划的其余工作都以 coding-agent 实际通过 `Models` 实例进行流式调用为前提；目前 `AgentSession` 通过 `streamFn` 驱动底层 `Agent`，并未使用 Harness，因此这些工作移到阶段 9。

### 阶段 8：收尾

- [x] 更新或新增测试并运行相关测试套件；各阶段落地时均已加入测试，`./test.sh` 全程通过。
- [x] `packages/ai/CHANGELOG.md`：在 `### Breaking Changes` 中加入迁移指南（兼容入口、`Provider` 改为 `ProviderId`、API 模块迁移），并在 `### Added` 中记录新的 Models/提供商/认证 API。
- [x] `packages/coding-agent/CHANGELOG.md`：在 `### Changed` 中为扩展作者添加说明。运行时不受影响，因为加载器把 pi-ai 根入口解析到兼容层；类型检查会提示改用 `/compat` 或新 API。真正移除会在后续进行，并提供迁移指南。
- [x] `packages/agent/CHANGELOG.md`：在 `### Breaking Changes` 中记录必填的 `AgentHarnessOptions.models`、上下文压缩签名变化和结构化 `StreamFn`。
- [x] `npm run check` 无错误。

### 阶段 9：coding-agent 迁移到 Models + CredentialStore（本轮范围）

coding-agent 将 AuthStorage 和 ModelRegistry 的内部实现替换为 `FileCredentialStore` 加 `MutableModels` 集合。AgentSession 继续保留，因为采用 AgentHarness 属于 Pi 2.0；本阶段只替换模型/认证底层。分层必须严格单向：

```txt
FileCredentialStore (auth.json, locked, $ENV/!command resolution) + explicit --api-key overlay
        ↑
MutableModels: builtin factories (wrapped per models.json config) + custom providers (models.json ∪ extensions)
        ↑
ModelRegistry: compatibility facade — sync last-known reads delegate to the collection; registerProvider/login/logout/status for extensions + UI
        ↑
AgentSession / sdk / interactive-mode (stream via models; await only auth/refresh paths)
```

决策：

- 删除 `AuthStorage` 类型，否则它会依赖提供商认证，而提供商认证又依赖其存储，形成循环。其接口拆分为：`get`/`set`/`remove` 归入 `CredentialStore`；`getApiKey` 归入 `Models.getAuth`；`login`/`logout`/`getAuthStatus` 由 ModelRegistry 门面基于 `provider.auth.oauth` 和存储实现。
- `FileCredentialStore` 完全自包含，负责路径、加锁、解析/写入、chmod 和错误缓冲，并拥有 `auth.json` 语义，包括为保存的 API 密钥凭据解析 `$ENV`/`!command`。持久化值保持原样，认证时返回解析后的副本。
- 运行时 `--api-key` 覆盖通过显式存储叠加层实现：读取覆盖值时视为临时保存的 API 密钥凭据，并遮蔽已保存的 OAuth，这与当前优先级一致。coding-agent 注册的每个提供商都必须保留或补上 `apiKey` 认证槽位，使覆盖对仅支持 OAuth 的提供商也生效。
- `ModelRegistry.getAll`/`find`/`getAvailable` 保持同步，以兼容 SDK 和扩展；它们委托给集合最近已知的同步模型列表，并快速检查“看起来已配置”的状态。动态提供商通过显式异步 `refresh()` 更新，请求认证仍通过异步 `getApiKeyAndHeaders()`/`Models.getAuth()` 完成。扩展也可直接获得集合，作为后续 API。
- models.json 保持全部功能，采用提供商装饰实现：包装内置工厂，让 `getModels()` 每次读取都应用提供商 `baseUrl`/`compat` 覆盖、`modelOverrides` 和自定义模型合并，并保证异步安全；提供商 `apiKey`/`headers`/`authHeader` 配置变成该提供商的 `ApiKeyAuth`，配置优先，工厂认证作为回退；解析错误保留 `getError()` 语义。
- 扩展 `ProviderConfig` 保持兼容：按提供商配置 `streamSimple`，适配旧扩展 OAuth 回调到 `OAuthAuth`，并支持完全替换某提供商的模型。旧版 `registerApiProvider` 写入只为调用全局 `complete()` 的兼容层消费者保留，随兼容层一起删除。
- Copilot：把已保存凭据中的 baseUrl 应用到包装后的 `getModels()`，保证扩展可见模型仍正确；请求级则使用 `toAuth().baseUrl`。
- Cloudflare：采用提供商认证替换，把凭据 `env` 或环境 `AuthContext.env()` 中的密钥与 `CLOUDFLARE_ACCOUNT_ID`/`CLOUDFLARE_GATEWAY_ID` 解析成 `ModelAuth.baseUrl`。内置兼容调用通过 `Models` 路由，因此使用同一认证路径。

新会话的实施顺序：

1. [x] 先重构 pi-ai：`Provider.getModels()` 同步，提供可选的 `refreshModels()`；`Models.getModels`/`getModel` 同步，`Models.refresh(provider?)` 异步；`createProvider` 接收模型数组和可选 `refreshModels` 获取器，并去重并发刷新。该决策推翻阶段 1 的异步列表方案，理由见“提供商模型列表”：同步/异步联合类型会滋生潜在同步假设，全部异步又会破坏扩展 `find`/`getAll` 等同步消费界面。
2. [x] 在 pi-ai 工厂中实现 Cloudflare 提供商认证：Workers AI 和 AI Gateway 校验必需的账户/网关环境配置，并从提供商认证返回已解析的 `baseUrl`、提供商范围环境值和请求头抑制/覆盖元数据。
3. [ ] 在 coding-agent 中添加 `FileCredentialStore`。
   - 实现 pi-ai `CredentialStore` 接口，作为独立的 `auth.json` 存储；不依赖旧 `AuthStorageBackend` 抽象，但可移植其加锁/重试语义。
   - 保留现有文件格式。`ApiKeyCredential` 使用 `{ type: "api_key", key?, env? }`，与当前 `auth.json` 一致；不要把 `env` 转成元数据或改写判别字段。
   - 默认使用注入的执行/配置环境解析已保存 API 密钥凭据中的 `key` 和 `env` 值所含的 `$ENV`/`!command`。`$ENV` 从该环境读取，`!command` 通过共享 Shell 执行路径运行，不直接使用 `execSync`。
   - 持久化原始配置值；认证时返回的已解析凭据必须是副本，除非调用方明确保存新值，否则不得改写 `$ENV`/`!command` 字符串。
   - `read(provider)` 返回当前凭据快照，并记录解析/存储错误，以保持状态界面兼容。
   - `modify(provider, fn)` 必须加锁、重新读取、运行 `fn`、合并写入该提供商条目、设置权限 `0600`，并返回写入后的凭据。
   - `delete(provider)` 必须加锁，且只移除该提供商的条目。
   - 添加文件存储和内存测试，覆盖锁/读改写行为、包含配置值解析的 `api_key` 读取、OAuth 读取、提供商 `env` 保留、删除、解析错误以及刷新式并发修改。
4. [ ] 为 coding-agent 策略添加运行时覆盖层。
   - `withRuntimeOverrides(store, overrides)` 实现 CLI `--api-key`：每个被覆盖提供商的读取结果是临时 `{ type: "api_key", key }`，遮蔽已保存的 OAuth/API 凭据，但不持久化。
   - 运行时覆盖必须对支持 OAuth 的提供商同样生效；coding-agent 注册的每个提供商都必须保留或补上 `apiKey` 认证槽位。
   - 测试优先级：运行时覆盖 > 已保存凭据 > models.json 配置认证 > 提供商环境认证，并验证已保存凭据会阻止环境认证回退。
5. [ ] 构建 models.json 提供商装饰辅助函数。
   - 从内置提供商工厂开始，不直接使用生成的模型数组。
   - 包装提供商 `getModels()`，使每次同步读取都应用提供商级 `baseUrl`/`headers`/`compat`、逐模型 `modelOverrides` 和自定义模型合并。
   - 透传 `refreshModels()`，让动态提供商可与装饰器组合。
   - 将 models.json 中提供商 `apiKey`/`headers`/`authHeader` 配置转换为包装后的 `ApiKeyAuth`：先解析配置值，再回退到基础提供商认证。
   - 带 `models` 的自定义提供商通过 `createProvider()` 配合对应延迟 API 包装器或扩展提供的流实现构建。
   - 解析错误必须保留当前 `ModelRegistry.getError()` 行为：内置模型仍可用，同时错误保持可见。
6. [ ] 包装 Copilot 的 `getModels()` baseUrl。
   - GitHub Copilot OAuth 的 `toAuth()` 已返回凭据特有的流式请求 `baseUrl`。
   - 存在 OAuth 凭据时包装 Copilot 提供商的 `getModels()`，使扩展/界面可见的模型元数据也带上已认证账户的 base URL。
   - 保持 API 密钥/环境 Token 形式的 Copilot 行为不变。
   - 测试登录前、获得 OAuth 凭据后、刷新或 baseUrl 变化后，以及退出后的模型元数据。
7. [x] 扩展 OAuth 适配器。
   - 只保留 coding-agent `ProviderConfig.oauth` 所需的旧回调/凭据声明。
   - `login` 把旧回调/事件映射到 `AuthInteraction.prompt()`/`notify()`。
   - `refreshToken` 映射到 `refresh`，`getApiKey` 映射到 `toAuth`。
   - 保留只含类型的 pi-ai `oauth` 入口和扩展加载器别名。
8. [ ] 基于 `MutableModels` 重建 coding-agent `ModelRegistry`。
   - 它拥有一个 `MutableModels` 实例，由装饰后的内置提供商、models.json 自定义提供商和扩展提供商共同构建。
   - `getAll()`、`find()`、`getAvailable()` 保留为最近已知模型列表和快速认证状态上的同步兼容方法，不得破坏扩展可见的 `modelRegistry` 同步读取接口。
   - `refresh()` 是显式异步新鲜度边界：重建提供商层，并在需要时调用 `models.refresh()`；新路径不应重置全局 API 注册表，兼容层宽限行为除外。
   - `registerProvider()`/`unregisterProvider()` 修改提供商层并重建集合。
   - 门面认证操作（登录、退出、提供商状态和可用 OAuth 提供商）通过 `provider.auth.{apiKey,oauth}` 和 `CredentialStore` 实现，不再保留 `AuthStorage` 类型。
   - 旧版 `registerApiProvider` 写入只为 `/compat` 调用方保留，在阶段 10 删除。
9. [ ] 重新接线消费者。
   - `AgentSession` 流函数通过 `ModelRegistry`/`Models` 解析，不再使用 `getApiKeyAndHeaders()` 加兼容层全局函数。
   - SDK 选项用 `credentials?: CredentialStore` 或基于 agent-dir 的默认实现替代 `authStorage`，并更新 `sdk.md` 和示例。
   - `model-resolver`、`--list-models`、模型选择器、登录/退出/状态界面和提供商归因都使用同步的最近已知模型读取，只在显式刷新或认证操作时等待。
   - CLI `--api-key` 写入运行时覆盖装饰器，不再修改 `AuthStorage`。
   - 扩展加载器仍保留根入口到兼容层的别名直到阶段 10，但同时把新集合/门面作为后续 API 暴露。
10. [ ] 测试迁移与真实提供商验证。
    - 为 `FileCredentialStore`、运行时覆盖层、提供商装饰、扩展 OAuth 适配器、基于 Models 的 ModelRegistry 门面和消费者接线编写单元测试。
    - 添加回归测试，覆盖 Cloudflare 账户/网关环境值、Copilot OAuth baseUrl 包装、运行时 `--api-key` 优先级、`$ENV`/`!command` 解析，以及已保存凭据阻止环境回退。
    - 更新现有测试，覆盖同步读取最近已知值的 `ModelRegistry.getAll/find/getAvailable`，以及显式异步刷新行为。
    - 运行目标非端到端测试套件，并通过 tmux 对真实提供商的登录流程进行验证，包括 Anthropic OAuth/API 密钥、OpenAI Codex OAuth、GitHub Copilot OAuth、Cloudflare AI Gateway；有凭据时也验证 Bedrock。

### 阶段 10：删除兼容层（Pi 2.0 时期，单独进行）

- [ ] AgentSession 迁移到 AgentHarness；注册表门面退出，由 Harness 的 `Models` 取代。
- [ ] 把全部内部 `/compat` 导入迁移到新 API，包括所有包的源码、全部测试和扩展示例；届时仓库内部不得再导入 `/compat`。
- [ ] 删除 `/compat`、`env-api-keys.ts`、扩展加载器的根入口到兼容层别名，以及兼容层本地旧 API 注册表。旧 OAuth 注册表/提供商接口已删除；只含类型的 `oauth` 入口为扩展兼容继续保留。

### 暂缓事项与后续工作

- [ ] Web OAuth 实现（sitegeist 风格），作为另一种 `OAuthAuth`。
- [x] 图像 API 重构：`ImagesModels`/`ImagesProvider`/`createImagesProvider` 仿照聊天侧设计（同步读取、显式刷新、生成调用从不拒绝）；认证解析通过 `auth/resolve.ts` 中的独立 `resolveProviderAuth()` 与聊天侧共享。该文件也定义 `ModelsError`，两个集合均把存储和上下文作为参数传入，不再使用解析器对象。增加 `openrouterImagesProvider()` 工厂，以及 `providers/all` 中的 `builtinImagesProviders()`/`builtinImagesModels()`；实现移到 `api/openrouter-images.ts` 并配延迟包装器。旧版全局图像 API（注册表、`getImageModel*`、`generateImages`）留在兼容层；`types.ts` 中的 `ImagesProvider` ID 别名改名为 `ImagesProviderId`，与 `Provider` 到 `ProviderId` 的调整一致。

## 错误行为

`undefined` 表示未找到或未配置。真正的失败应拒绝，或转化为流错误。

```ts
export type ModelsErrorCode =
  | "model_source"      // provider model refresh failed
  | "model_validation"  // model object invalid
  | "provider"          // unknown provider, dispatch failure
  | "stream"            // stream setup failure
  | "auth"              // auth resolution failure
  | "oauth";            // oauth login/refresh failure
```

- 异步初始化失败时，`Models.stream()` 会产生流错误（错误事件加错误结果），返回流之后不会再抛出异常。
- `Models.getModels()` 是尽力而为的同步读取：某个提供商的 `getModels()` 抛错时，该提供商返回空列表。`Models.refresh(provider)` 在该提供商获取失败时拒绝；不指定提供商的 `Models.refresh()` 会并发刷新全部提供商，并尽力而为。需要明确感知某个列表失败的应用，应只刷新该提供商。
- 认证解析和凭据存储失败会明确拒绝（`ModelsError` 错误码为 `auth`/`oauth`）；失败后悄悄换用其他认证路径可能导致意外计费。只要有已保存凭据，就始终阻止环境认证回退，刷新失败后也一样。
- 状态/可用性界面应捕获 `getAuth` 拒绝并显示“需要重新登录”，不能把拒绝当成“未配置”。
