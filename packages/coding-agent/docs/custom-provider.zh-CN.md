# 自定义提供商

扩展可以通过 `pi.registerProvider()` 注册自定义模型提供商，从而支持：

- **代理转发**：通过企业代理或 API 网关转发请求
- **自定义端点**：使用自托管或私有部署的模型
- **OAuth/SSO**：为企业提供商接入认证流程
- **自定义 API**：为非标准大语言模型 API 实现流式传输

## 扩展示例

以下是完整的自定义提供商示例：

- [`examples/extensions/custom-provider-anthropic/`](../examples/extensions/custom-provider-anthropic/)
- [`examples/extensions/custom-provider-gitlab-duo/`](../examples/extensions/custom-provider-gitlab-duo/)

## 目录

- [扩展示例](#扩展示例)
- [快速参考](#快速参考)
- [覆盖现有提供商](#覆盖现有提供商)
- [注册新提供商](#注册新提供商)
- [注销提供商](#注销提供商)
- [OAuth 支持](#oauth-支持)
- [自定义流式 API](#自定义流式-api)
- [上下文溢出错误](#上下文溢出错误)
- [测试实现](#测试实现)
- [配置参考](#配置参考)
- [模型定义参考](#模型定义参考)

## 快速参考

扩展既可以注册完整的 pi-ai `Provider`，也可以使用旧版提供商配置形式。需要自定义认证、筛选、刷新或流式处理行为时，建议注册完整提供商。Pi 会在已注册的原生提供商之上叠加 `models.json` 中的覆盖配置。

```typescript
import { createProvider, openAICompletionsApi } from "@earendil-works/pi-ai";
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerProvider(createProvider({
    id: "native-local",
    name: "Native Local",
    baseUrl: "http://localhost:8080/v1",
    auth: {
      apiKey: {
        name: "Local server API key",
        async login(interaction) {
          return {
            type: "api_key",
            key: await interaction.prompt({ type: "secret", message: "API key" })
          };
        },
        async resolve({ credential }) {
          return credential?.key
            ? { auth: { apiKey: credential.key }, source: "stored API key" }
            : undefined;
        }
      }
    },
    models: [],
    api: openAICompletionsApi()
  }));

  // Legacy provider-config form:
  // Override baseUrl for existing provider
  pi.registerProvider("anthropic", {
    baseUrl: "https://proxy.example.com"
  });

  // Register new provider with models
  pi.registerProvider("my-provider", {
    name: "My Provider",
    baseUrl: "https://api.example.com",
    apiKey: "$MY_API_KEY",
    api: "openai-completions",
    models: [
      {
        id: "my-model",
        name: "My Model",
        reasoning: false,
        input: ["text", "image"],
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
        contextWindow: 128000,
        maxTokens: 4096
      }
    ]
  });
}
```

扩展工厂也可以是 `async` 函数。需要动态发现模型时，应在工厂中获取并注册模型，不要等到 `session_start`。Pi 会等待工厂执行完毕再继续启动，因此交互式启动阶段和 `pi --list-models` 都能使用该提供商。

## 覆盖现有提供商

最简单的用法是通过代理重定向现有提供商。

```typescript
// All Anthropic requests now go through your proxy
pi.registerProvider("anthropic", {
  baseUrl: "https://proxy.example.com"
});

// Add custom headers to OpenAI requests
pi.registerProvider("openai", {
  headers: {
    "X-Custom-Header": "value"
  }
});

// Both baseUrl and headers
pi.registerProvider("google", {
  baseUrl: "https://ai-gateway.corp.com/google",
  headers: {
    "X-Corp-Auth": "$CORP_AUTH_TOKEN"  // env var or literal
  }
});
```

如果只提供 `baseUrl` 和/或 `headers`，而未提供 `models`，该提供商原有的全部模型都会保留，只替换请求端点。

## 注册新提供商

要添加全新的提供商，请在必需配置之外一并指定 `models`。

如果模型列表来自远程端点，请使用异步扩展工厂：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default async function (pi: ExtensionAPI) {
  const response = await fetch("http://localhost:1234/v1/models");
  const payload = (await response.json()) as {
    data: Array<{
      id: string;
      name?: string;
      context_window?: number;
      max_tokens?: number;
    }>;
  };

  pi.registerProvider("local-openai", {
    baseUrl: "http://localhost:1234/v1",
    apiKey: "$LOCAL_OPENAI_API_KEY",
    api: "openai-completions",
    models: payload.data.map((model) => ({
      id: model.id,
      name: model.name ?? model.id,
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: model.context_window ?? 128000,
      maxTokens: model.max_tokens ?? 4096,
    })),
  });
}
```

这样可以在启动完成前注册获取到的模型。

```typescript
pi.registerProvider("my-llm", {
  baseUrl: "https://api.my-llm.com/v1",
  apiKey: "$MY_LLM_API_KEY",  // env var reference
  api: "openai-completions",  // which streaming API to use
  models: [
    {
      id: "my-llm-large",
      name: "My LLM Large",
      reasoning: true,        // supports extended thinking
      input: ["text", "image"],
      cost: {
        input: 3.0,           // $/million tokens
        output: 15.0,
        cacheRead: 0.3,
        cacheWrite: 3.75
      },
      contextWindow: 200000,
      maxTokens: 16384
    }
  ]
});
```

提供 `models` 后，它会**替换**该提供商现有的全部模型。

`apiKey` 和自定义请求头的值采用与 `models.json` 相同的配置语法：以 `!command` 开头会执行命令并将其完整输出作为值；`$ENV_VAR` 和 `${ENV_VAR}` 用于插入环境变量；`$$` 表示字面量 `$`，`$!` 表示字面量 `!`。

## 注销提供商

使用 `pi.unregisterProvider(name)` 可以移除此前通过 `pi.registerProvider(name, ...)` 注册的提供商：

```typescript
// Register
pi.registerProvider("my-llm", {
  baseUrl: "https://api.my-llm.com/v1",
  apiKey: "$MY_LLM_API_KEY",
  api: "openai-completions",
  models: [
    {
      id: "my-llm-large",
      name: "My LLM Large",
      reasoning: true,
      input: ["text", "image"],
      cost: { input: 3.0, output: 15.0, cacheRead: 0.3, cacheWrite: 3.75 },
      contextWindow: 200000,
      maxTokens: 16384
    }
  ]
});

// Later, remove it
pi.unregisterProvider("my-llm");
```

注销操作会移除该提供商的动态模型、API 密钥回退配置、OAuth 提供商注册以及自定义流处理器；此前被覆盖的内置模型和提供商行为会随之恢复。

初始扩展加载阶段结束后发起的注册或注销调用会立即生效，无需执行 `/reload`。

### API 类型

`api` 字段决定使用哪一种流式实现：

| API | 适用场景 |
|-----|---------|
| `anthropic-messages` | Anthropic Claude API 及其兼容实现 |
| `openai-completions` | OpenAI Chat Completions API 及其兼容实现 |
| `openai-responses` | OpenAI Responses API |
| `azure-openai-responses` | Azure OpenAI Responses API |
| `openai-codex-responses` | OpenAI Codex Responses API |
| `mistral-conversations` | Mistral 原生 Chat Completions 流式接口 |
| `google-generative-ai` | Google Generative AI API |
| `google-vertex` | Google Vertex AI API |
| `bedrock-converse-stream` | Amazon Bedrock Converse API |

多数 OpenAI 兼容提供商都可以使用 `openai-completions`。模型特有的思考级别应通过模型级 `thinkingLevelMap` 配置，提供商兼容性差异则通过 `compat` 配置。`xhigh` 和 `max` 属于显式启用级别，映射值必须非空，并且可以与其他受支持级别之间隔着不支持的级别：

```typescript
models: [{
  id: "custom-model",
  // ...
  reasoning: true,
  thinkingLevelMap: {              // map pi levels to provider values; null hides unsupported levels
    minimal: null,
    low: null,
    medium: null,
    high: "default",
    xhigh: null,
    max: "max"
  },
  compat: {
    supportsDeveloperRole: false,   // use "system" instead of "developer"
    supportsReasoningEffort: true,
    maxTokensField: "max_tokens",   // instead of "max_completion_tokens"
    requiresToolResultName: true,   // tool results need name field
    thinkingFormat: "qwen",        // top-level enable_thinking: true
    cacheControlFormat: "anthropic" // Anthropic-style cache_control markers
  }
}]
```

OpenRouter 风格的 `reasoning: { effort }` 控制使用 `openrouter`；Together 风格的 `reasoning: { enabled }` 控制使用 `together`，启用 `supportsReasoningEffort` 后还会发送 `reasoning_effort`。本地 Qwen 兼容服务器如果读取 `chat_template_kwargs.enable_thinking` 并要求 `preserve_thinking`，应使用 `qwen-chat-template`。
如果 OpenAI 兼容提供商通过系统提示词、最后一个工具定义，以及最后一条用户、助手或工具结果文本内容上的 `cache_control` 暴露 Anthropic 风格的提示词缓存，请使用 `cacheControlFormat: "anthropic"`。

对于使用 `api: "anthropic-messages"` 的 Anthropic 兼容提供商，如果上游模型要求自适应思考（`thinking.type: "adaptive"` 与 `output_config.effort`），请在模型或提供商上设置 `compat.forceAdaptiveThinking: true`。内置的自适应 Claude 模型会自动设置。只有当提供商会返回空的思考签名，并且重放时要求 `signature: ""`，才应设置 `compat.allowEmptySignature: true`。

> 迁移说明：Mistral 已从 `openai-completions` 迁移到 `mistral-conversations`。
> 原生 Mistral 模型应使用 `mistral-conversations`。
> 如果有意通过 `openai-completions` 转发 Mistral 兼容或自定义端点，请根据实际需要明确设置 `compat` 标志。

### 认证请求头

如果提供商要求 `Authorization: Bearer <key>`，但使用的并非标准 API，请设置 `authHeader: true`：

```typescript
pi.registerProvider("custom-api", {
  baseUrl: "https://api.example.com",
  apiKey: "$MY_API_KEY",
  authHeader: true,  // adds Authorization: Bearer header
  api: "openai-completions",
  models: [...]
});
```

密钥会在每次请求时解析。请求中显式提供的 `Authorization` 请求头优先于自动生成的值。

## OAuth 支持

可以添加与 `/login` 集成的 OAuth/SSO 认证：

```typescript
import type { OAuthCredentials, OAuthLoginCallbacks } from "@earendil-works/pi-ai";

pi.registerProvider("corporate-ai", {
  baseUrl: "https://ai.corp.com/v1",
  api: "openai-responses",
  models: [...],
  oauth: {
    name: "Corporate AI (SSO)",

    async login(callbacks: OAuthLoginCallbacks): Promise<OAuthCredentials> {
      const method = await callbacks.onSelect({
        message: "Select login method:",
        options: [
          { id: "browser", label: "Browser OAuth" },
          { id: "device", label: "Device code" }
        ]
      });
      if (!method) throw new Error("Login cancelled");

      let code: string;
      if (method === "device") {
        callbacks.onDeviceCode({
          userCode: "ABCD-1234",
          verificationUri: "https://sso.corp.com/device",
          intervalSeconds: 5,
          expiresInSeconds: 900
        });
        code = await pollDeviceCodeUntilComplete();
      } else {
        callbacks.onAuth({ url: "https://sso.corp.com/authorize?..." });
        code = await callbacks.onPrompt({ message: "Enter SSO code:" });
      }

      // Exchange for tokens (your implementation)
      const tokens = await exchangeCodeForTokens(code);

      return {
        refresh: tokens.refreshToken,
        access: tokens.accessToken,
        expires: Date.now() + tokens.expiresIn * 1000
      };
    },

    async refreshToken(credentials: OAuthCredentials, signal: AbortSignal): Promise<OAuthCredentials> {
      const tokens = await refreshAccessToken(credentials.refresh, signal);
      return {
        refresh: tokens.refreshToken ?? credentials.refresh,
        access: tokens.accessToken,
        expires: Date.now() + tokens.expiresIn * 1000
      };
    },

    getApiKey(credentials: OAuthCredentials): string {
      return credentials.access;
    }
  }
});
```

注册完成后，用户可以通过 `/login corporate-ai` 进行认证。

### OAuthLoginCallbacks

`callbacks` 对象为提供商自行管理的认证流程提供与界面无关的交互能力：

```typescript
interface OAuthLoginCallbacks {
  // Open URL in browser (for OAuth redirects)
  onAuth(params: { url: string }): void;

  // Show device code (for device authorization flow)
  onDeviceCode(params: {
    userCode: string;
    verificationUri: string;
    intervalSeconds?: number;
    expiresInSeconds?: number;
  }): void;

  // Show transient progress
  onProgress?(message: string): void;

  // Prompt user for input (for manual token entry)
  onPrompt(params: { message: string }): Promise<string>;

  // Show an interactive selector, e.g. to choose browser OAuth vs device code
  onSelect(params: {
    message: string;
    options: { id: string; label: string }[];
  }): Promise<string | undefined>;
}
```

### OAuthCredentials

凭据保存在 `~/.pi/agent/auth.json` 中：

```typescript
interface OAuthCredentials {
  refresh: string;   // Refresh token (for refreshToken())
  access: string;    // Access token (returned by getApiKey())
  expires: number;   // Expiration timestamp in milliseconds
}
```

## 自定义流式 API

对于采用非标准 API 的提供商，需要实现 `streamSimple`。动手前请先研究现有 API 实现：

**参考实现：**
- [anthropic-messages.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/anthropic-messages.ts)：Anthropic Messages API
- [mistral-conversations.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/mistral-conversations.ts)：Mistral Conversations API
- [openai-completions.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/openai-completions.ts)：OpenAI Chat Completions
- [openai-responses.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/openai-responses.ts)：OpenAI Responses API
- [google-generative-ai.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/google-generative-ai.ts)：Google Generative AI
- [bedrock-converse-stream.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/api/bedrock-converse-stream.ts)：AWS Bedrock

### 流处理模式

所有提供商都遵循同一种模式：

```typescript
import {
  type AssistantMessage,
  type AssistantMessageEventStream,
  type Context,
  type Model,
  type SimpleStreamOptions,
  calculateCost,
  createAssistantMessageEventStream,
} from "@earendil-works/pi-ai";

function streamMyProvider(
  model: Model<any>,
  context: Context,
  options?: SimpleStreamOptions
): AssistantMessageEventStream {
  const stream = createAssistantMessageEventStream();

  (async () => {
    // Initialize output message
    const output: AssistantMessage = {
      role: "assistant",
      content: [],
      api: model.api,
      provider: model.provider,
      model: model.id,
      usage: {
        input: 0,
        output: 0,
        cacheRead: 0,
        cacheWrite: 0,
        totalTokens: 0,
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0 },
      },
      stopReason: "pending",
      timestamp: Date.now(),
    };

    try {
      // Push start event
      stream.push({ type: "start", partial: output });

      // Make API request and process response...
      // Push content events as they arrive and set stopReason from the terminal event.
      if (output.stopReason === "pending") {
        throw new Error("Provider stream ended without a stop reason");
      }
      if (output.stopReason === "error" || output.stopReason === "aborted") {
        throw new Error(output.errorMessage || "An unknown error occurred");
      }

      // Push done event
      stream.push({
        type: "done",
        reason: output.stopReason,
        message: output
      });
      stream.end();
    } catch (error) {
      output.stopReason = options?.signal?.aborted ? "aborted" : "error";
      output.errorMessage = error instanceof Error ? error.message : String(error);
      stream.push({ type: "error", reason: output.stopReason, error: output });
      stream.end();
    }
  })();

  return stream;
}
```

### 事件类型

应按以下顺序通过 `stream.push()` 推送事件：

1. `{ type: "start", partial: output }`：流已开始

2. 内容事件（可重复出现，每个内容块都要跟踪其 `contentIndex`）：
   - `{ type: "text_start", contentIndex, partial }`：文本块开始
   - `{ type: "text_delta", contentIndex, delta, partial }`：文本增量
   - `{ type: "text_end", contentIndex, content, partial }`：文本块结束
   - `{ type: "thinking_start", contentIndex, partial }`：思考内容开始
   - `{ type: "thinking_delta", contentIndex, delta, partial }`：思考内容增量
   - `{ type: "thinking_end", contentIndex, content, partial }`：思考内容结束
   - `{ type: "toolcall_start", contentIndex, partial }`：工具调用开始
   - `{ type: "toolcall_delta", contentIndex, delta, partial }`：工具调用 JSON 增量
   - `{ type: "toolcall_end", contentIndex, toolCall, partial }`：工具调用结束

3. `{ type: "done", reason, message }` 或 `{ type: "error", reason, error }`：流已结束

每个事件的 `partial` 字段都包含当前的 `AssistantMessage` 状态。收到数据时先更新 `output.content`，再把 `output` 作为 `partial` 传入事件。

### 内容块

内容块抵达时，将其加入 `output.content`：

```typescript
// Text block
output.content.push({ type: "text", text: "" });
stream.push({ type: "text_start", contentIndex: output.content.length - 1, partial: output });

// As text arrives
const block = output.content[contentIndex];
if (block.type === "text") {
  block.text += delta;
  stream.push({ type: "text_delta", contentIndex, delta, partial: output });
}

// When block completes
stream.push({ type: "text_end", contentIndex, content: block.text, partial: output });
```

### 工具调用

工具调用需要先累积 JSON，再进行解析：

```typescript
// Start tool call
output.content.push({
  type: "toolCall",
  id: toolCallId,
  name: toolName,
  arguments: {}
});
stream.push({ type: "toolcall_start", contentIndex: output.content.length - 1, partial: output });

// Accumulate JSON
let partialJson = "";
partialJson += jsonDelta;
try {
  block.arguments = JSON.parse(partialJson);
} catch {}
stream.push({ type: "toolcall_delta", contentIndex, delta: jsonDelta, partial: output });

// Complete
stream.push({
  type: "toolcall_end",
  contentIndex,
  toolCall: { type: "toolCall", id, name, arguments: block.arguments },
  partial: output
});
```

### 用量与费用

根据 API 响应更新用量并计算费用：

```typescript
output.usage.input = response.usage.input_tokens;
output.usage.output = response.usage.output_tokens;
output.usage.cacheRead = response.usage.cache_read_tokens ?? 0;
output.usage.cacheWrite = response.usage.cache_write_tokens ?? 0;
output.usage.totalTokens = output.usage.input + output.usage.output +
                           output.usage.cacheRead + output.usage.cacheWrite;
calculateCost(model, output.usage);
```

### 上下文溢出错误

请求超出模型的上下文窗口时，Pi 可以通过压缩会话并重试来自动恢复。只有 Pi 将该失败识别为上下文溢出时，这套恢复机制才会启动。

检测以最终生成的助手消息为准：

- `stopReason === "error"`
- `errorMessage` 匹配 Pi 已知的某一种溢出模式（参见 [`packages/ai/src/utils/overflow.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/utils/overflow.ts)）

如果提供商返回的溢出错误消息无法被 Pi 识别，请在注册该提供商的同一个扩展中将错误规范化。可以使用 `message_end` 处理器改写助手消息，使其 `errorMessage` 以 Pi 可识别的短语开头。最稳妥的通用回退值是 `context_length_exceeded`。

```typescript
const MY_PROVIDER_OVERFLOW_PATTERN = /your provider's overflow phrase/i;

export default function (pi: ExtensionAPI) {
  pi.registerProvider("my-provider", { /* ... */ });

  pi.on("message_end", (event, ctx) => {
    const message = event.message;
    if (message.role !== "assistant") return;
    if (message.stopReason !== "error") return;
    if (
      message.provider !== "my-provider" &&
      ctx.model?.provider !== "my-provider"
    )
      return;

    const errorMessage = message.errorMessage ?? "";
    if (errorMessage.includes("context_length_exceeded")) return;
    if (!MY_PROVIDER_OVERFLOW_PATTERN.test(errorMessage)) return;

    return {
      message: {
        ...message,
        errorMessage: `context_length_exceeded: ${errorMessage}`,
      },
    };
  });
}
```

`message_end` 会在 Pi 为自动压缩记录助手消息之前运行，因此 Pi 实际检查的是改写后的 `errorMessage`。完成上述配置后，Pi 将：

1. 根据 `errorMessage` 识别上下文溢出。
2. 从实时上下文中移除失败的助手消息。
3. 执行上下文压缩。
4. 重试一次请求。

改写时务必严格限定条件：

- 将范围限制在自己的提供商（`message.provider` 和 `ctx.model?.provider`），避免影响其他提供商的无关错误。
- 匹配提供商特有的错误模式，不要匹配 Pi 的通用溢出模式。将限流或节流错误（`rate limit`、`too many requests`）误写成溢出，会错误触发压缩，而不是采用 Pi 正常的指数退避重试路径。
- 如果 `errorMessage` 已包含 `context_length_exceeded`，应跳过处理，使该处理器具备幂等性。

### 注册

注册自定义流处理函数：

```typescript
pi.registerProvider("my-provider", {
  baseUrl: "https://api.example.com",
  apiKey: "$MY_API_KEY",
  api: "my-custom-api",
  models: [...],
  streamSimple: streamMyProvider
});
```

## 测试实现

请使用内置提供商采用的同一套测试来验证自定义提供商。可以复制并改造 [packages/ai/test/](https://github.com/earendil-works/pi-mono/tree/main/packages/ai/test) 中的以下测试文件：

| 测试 | 用途 |
|------|------|
| `stream.test.ts` | 基础流式传输与文本输出 |
| `tokens.test.ts` | Token 计数与用量 |
| `abort.test.ts` | `AbortSignal` 处理 |
| `empty.test.ts` | 空响应或最小响应 |
| `context-overflow.test.ts` | 上下文窗口限制 |
| `image-limits.test.ts` | 图像输入处理 |
| `unicode-surrogate.test.ts` | Unicode 边界情况 |
| `tool-call-without-result.test.ts` | 工具调用边界情况 |
| `image-tool-result.test.ts` | 工具结果中的图像 |
| `total-tokens.test.ts` | Token 总数计算 |
| `cross-provider-handoff.test.ts` | 提供商之间的上下文交接 |

请用自定义的提供商/模型组合运行这些测试，确认兼容性。

## 配置参考

```typescript
interface ProviderConfig {
  /** Display name for the provider in UI such as /login. */
  name?: string;

  /** API endpoint URL. Required when defining models. */
  baseUrl?: string;

  /** API key literal, env interpolation ($ENV_VAR or ${ENV_VAR}), or !command. Required when defining models (unless oauth). */
  apiKey?: string;

  /** API type for streaming. Required at provider or model level when defining models. */
  api?: Api;

  /** Custom streaming implementation for non-standard APIs. */
  streamSimple?: (
    model: Model<Api>,
    context: Context,
    options?: SimpleStreamOptions
  ) => AssistantMessageEventStream;

  /** Custom headers to include in requests. Values use the same resolution syntax as apiKey. */
  headers?: Record<string, string>;

  /** If true, adds Authorization: Bearer header with the resolved API key. */
  authHeader?: boolean;

  /** Models to register. If provided, replaces all existing models for this provider. */
  models?: ProviderModelConfig[];

  /** OAuth provider for /login support. */
  oauth?: {
    name: string;
    login(callbacks: OAuthLoginCallbacks): Promise<OAuthCredentials>;
    refreshToken(credentials: OAuthCredentials, signal: AbortSignal): Promise<OAuthCredentials>;
    getApiKey(credentials: OAuthCredentials): string;
  };
}
```

## 模型定义参考

```typescript
interface ProviderModelConfig {
  /** Model ID (e.g., "claude-sonnet-4-20250514"). */
  id: string;

  /** Display name (e.g., "Claude 4 Sonnet"). */
  name: string;

  /** API type override for this specific model. */
  api?: Api;

  /** API endpoint URL override for this specific model. */
  baseUrl?: string;

  /** Whether the model supports extended thinking. */
  reasoning: boolean;

  /** Maps pi thinking levels to provider/model-specific values; null marks a level unsupported. */
  thinkingLevelMap?: Partial<Record<"off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max", string | null>>;

  /** Supported input types. */
  input: ("text" | "image")[];

  /** Cost per million tokens (for usage tracking). */
  cost: {
    input: number;
    output: number;
    cacheRead: number;
    cacheWrite: number;
  };

  /** Maximum context window size in tokens. */
  contextWindow: number;

  /** Maximum output tokens. */
  maxTokens: number;

  /** Custom headers for this specific model. */
  headers?: Record<string, string>;

  /** Compatibility settings for the selected API. */
  compat?: {
    // openai-completions
    supportsStore?: boolean;
    supportsDeveloperRole?: boolean;
    supportsReasoningEffort?: boolean;
    supportsUsageInStreaming?: boolean;
    supportsFinishReason?: boolean;
    supportsStrictMode?: boolean;
    supportsOpenAIGrammarTools?: boolean; // openai-completions/openai-responses; false falls back to normal function tools
    maxTokensField?: "max_completion_tokens" | "max_tokens";
    requiresToolResultName?: boolean;
    requiresAssistantAfterToolResult?: boolean;
    requiresThinkingAsText?: boolean;
    requiresReasoningContentOnAssistantMessages?: boolean;
    thinkingFormat?: "openai" | "openrouter" | "deepseek" | "together" | "baseten" | "zai" | "qwen" | "chat-template" | "qwen-chat-template" | "string-thinking" | "ant-ling";
    chatTemplateKwargs?: Record<string, string | number | boolean | null | { "$var": "thinking.enabled" | "thinking.effort" | "thinking.budget"; omitWhenOff?: boolean }>;
    chatTemplateArgs?: Record<string, string | number | boolean | null | { "$var": "thinking.enabled" | "thinking.effort" | "thinking.budget"; omitWhenOff?: boolean }>;
    thinkingTokenBudgetField?: "thinking_token_budget" | "thinking_budget" | "thinking_budget_tokens";
    supportsThinkingTokenBudget?: boolean;
    cacheControlFormat?: "anthropic";
    sessionAffinityFormat?: "openai" | "openai-nosession" | "openrouter";
    sendSessionAffinityHeaders?: boolean;

    // anthropic-messages
    supportsEagerToolInputStreaming?: boolean;
    supportsLongCacheRetention?: boolean;
    sendSessionAffinityHeaders?: boolean;
    supportsCacheControlOnTools?: boolean;
    forceAdaptiveThinking?: boolean;
    allowEmptySignature?: boolean;
    supportsStrictTools?: boolean;
  };
}
```

`openrouter` 会发送 `reasoning: { effort }`。`deepseek` 会发送 `thinking: { type: "enabled" | "disabled" }`，启用思考时还会发送 `reasoning_effort`。`together` 会发送 `reasoning: { enabled }`，启用 `supportsReasoningEffort` 后还会发送 `reasoning_effort`。`qwen` 适用于 DashScope 风格的顶层 `enable_thinking`。本地 Qwen 兼容服务器如果读取 `chat_template_kwargs.enable_thinking` 并要求 `preserve_thinking`，应使用 `qwen-chat-template`。`chat-template` 用于配置 `chat_template_kwargs`，例如通过 vLLM 运行 DeepSeek V3.x 时，可配置 `chatTemplateKwargs: { "thinking": { "$var": "thinking.enabled" } }`。提供商要求把开关值放在 `chat_template_args` 下、并可选支持顶层 `reasoning_effort` 时，应使用 `thinkingFormat: "baseten"` 和 `chatTemplateArgs`。

`thinkingTokenBudgetField` 会把各级推理预算钳制后，作为顶层请求字段发送：vLLM 用 `thinking_token_budget`，Qwen/SGLang 用 `thinking_budget`，llama.cpp 用 `thinking_budget_tokens`。`supportsThinkingTokenBudget: true` 是 vLLM 字段名的别名。DashScope Qwen 模型上不要与 `reasoning_effort` 组合使用。
`cacheControlFormat: "anthropic"` 会在系统提示词、最后一个工具定义，以及最后一条用户、助手或工具结果文本内容上添加 Anthropic 风格的 `cache_control` 标记。
