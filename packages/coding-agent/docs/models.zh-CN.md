# 自定义模型

通过 `~/.pi/agent/models.json` 添加自定义提供商和模型，例如 Ollama、vLLM、LM Studio 和代理。

## 目录

- [最小示例](#最小示例)
- [完整示例](#完整示例)
- [支持的 API](#支持的-api)
- [提供商配置](#提供商配置)
- [模型配置](#模型配置)
- [覆盖内置提供商](#覆盖内置提供商)
- [按模型覆盖](#按模型覆盖)
- [Anthropic Messages 兼容性](#anthropic-messages-兼容性)
- [OpenAI 兼容性](#openai-兼容性)

## 最小示例

对本地模型（Ollama、LM Studio、vLLM），每个模型只需提供 `id`：

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        { "id": "llama3.1:8b" },
        { "id": "qwen2.5-coder:7b" }
      ]
    }
  }
}
```

Ollama 会忽略 `apiKey`，这里的值只是占位符。Pi 仍把模型视为需要认证，完成认证后才会显示在 `/model` 中。因此，无密钥本地服务器应保留一个虚拟值、通过 `/login` 为该提供商保存密钥，或在选择模型时传入 `--api-key`。

部分 OpenAI 兼容服务器不理解推理模型使用的 `developer` role。对这些提供商，将 `compat.supportsDeveloperRole` 设为 `false`，Pi 就会把系统提示词作为 `system` 消息发送。如果服务器也不支持 `reasoning_effort`，还应将 `compat.supportsReasoningEffort` 设为 `false`。

`compat` 可以设在提供商级，应用到全部模型；也可以设在模型级，只覆盖特定模型。Ollama、vLLM、SGLang 等 OpenAI 兼容服务器经常需要这些设置。

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false
      },
      "models": [
        {
          "id": "gpt-oss:20b",
          "reasoning": true
        }
      ]
    }
  }
}
```

## 完整示例

需要特定值时，可以覆盖默认设置：

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        {
          "id": "llama3.1:8b",
          "name": "Llama 3.1 8B (Local)",
          "reasoning": false,
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 32000,
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 }
        }
      ]
    }
  }
}
```

每次打开 `/model` 时都会重新加载该文件，因此会话期间编辑后无需重启。

## Google AI Studio 示例

使用带 `baseUrl` 的 `google-generative-ai`，可以添加 Google AI Studio 模型，包括自定义 Gemma 4 条目：

```json
{
  "providers": {
    "my-google": {
      "baseUrl": "https://generativelanguage.googleapis.com/v1beta",
      "api": "google-generative-ai",
      "apiKey": "$GEMINI_API_KEY",
      "models": [
        {
          "id": "gemma-4-31b-it",
          "name": "Gemma 4 31B",
          "input": ["text", "image"],
          "contextWindow": 262144,
          "reasoning": true
        }
      ]
    }
  }
}
```

向 `google-generative-ai` API 类型添加自定义模型时，必须提供 `baseUrl`。

## 支持的 API

| API | 说明 |
|-----|-------------|
| `openai-completions` | OpenAI Chat Completions，兼容性最好 |
| `openai-responses` | OpenAI Responses API |
| `anthropic-messages` | Anthropic Messages API |
| `google-generative-ai` | Google Generative AI |

可在提供商级设置 `api`，作为全部模型的默认值；也可在模型级覆盖。

## 提供商配置

| 字段 | 说明 |
|-------|-------------|
| `baseUrl` | API 端点 URL |
| `api` | API 类型，见上文 |
| `apiKey` | 可选的 API 密钥配置，解析规则见下文。认证由 `/login`/`auth.json` 或 CLI `--api-key` 提供时可省略。 |
| `oauth` | 动态 OAuth 提供商类型。目前支持 `"radius"`，并要求 gateway `baseUrl`。 |
| `headers` | 自定义请求头，解析规则见下文 |
| `authHeader` | 设为 `true`，自动添加 `Authorization: Bearer <apiKey>` |
| `models` | 模型配置数组 |
| `modelOverrides` | 对该提供商的内置模型或扩展注册模型进行逐模型覆盖 |

对包含 `models` 的非内置提供商，配置需要 `baseUrl`，并在提供商或模型级提供 `api`。加载文件并不要求 `apiKey`：通过 `/login`/`auth.json`、CLI `--api-key` 或提供商 `apiKey` 配置认证后，模型才可用。未配置认证时，模型仍会加载，但不会出现在 `/model` 和 `--list-models` 的可用列表中。

### 值解析

`apiKey` 和 `headers` 支持执行命令、环境变量插值和字面值：

- **Shell 命令：** 值以 `"!command"` 开头时，整体作为命令执行，并使用 stdout。
  ```json
  "apiKey": "!security find-generic-password -ws 'anthropic'"
  "apiKey": "!op read 'op://vault/item/credential'"
  ```
- **环境变量插值：** `"$ENV_VAR"` 或 `"${ENV_VAR}"` 使用对应变量值，也可嵌入更长的字面值。
  ```json
  "apiKey": "$MY_API_KEY"
  "apiKey": "${KEY_PREFIX}_${KEY_SUFFIX}"
  ```
  `$FOO_BAR` 表示变量 `FOO_BAR`；如果 `BAR` 是字面文本，应写 `${FOO}_BAR`。缺少环境变量时，该值无法解析。
- **转义：** `"$$"` 生成字面 `"$"`；`"$!"` 生成字面 `"!"`，且不会触发命令执行。
  ```json
  "apiKey": "$$literal-dollar-prefix"
  "apiKey": "$!literal-bang-prefix"
  ```
- **字面值：** 直接使用。`MY_API_KEY` 等纯大写字符串也是字面值；引用环境变量应写 `$MY_API_KEY`。
  ```json
  "apiKey": "sk-..."
  ```

对 `models.json` 而言，shell 命令会在发起请求时解析。Pi 有意不为任意命令提供内置 TTL、旧值复用或恢复逻辑，因为不同命令需要不同的缓存和失败策略，Pi 无法推断正确选择。

如果命令较慢、成本较高、受速率限制，或暂时性失败时需要继续使用旧值，请自行通过脚本或包装命令实现所需的缓存或 TTL。

`/model` 的可用性检查只判断是否存在认证配置，不执行 shell 命令。

### 自定义请求头

```json
{
  "providers": {
    "custom-proxy": {
      "baseUrl": "https://proxy.example.com/v1",
      "apiKey": "$MY_API_KEY",
      "api": "anthropic-messages",
      "headers": {
        "x-portkey-api-key": "$PORTKEY_API_KEY",
        "x-secret": "!op read 'op://vault/item/secret'"
      },
      "models": [...]
    }
  }
}
```

## 模型配置

| 字段 | 必填 | 默认值 | 说明 |
|-------|----------|---------|-------------|
| `id` | 是 | — | 模型标识，传给 API |
| `name` | 否 | `id` | 易读模型名称，用于匹配（`--model` 模式），并作为次要模型详情文字显示 |
| `api` | 否 | 提供商的 `api` | 为该模型覆盖提供商 API |
| `reasoning` | 否 | `false` | 是否支持扩展推理 |
| `thinkingLevelMap` | 否 | 省略 | 将 Pi 推理级别映射到提供商值，并标记不支持的级别 |
| `input` | 否 | `["text"]` | 输入类型：`["text"]` 或 `["text", "image"]` |
| `contextWindow` | 否 | `128000` | 上下文窗口 token 数 |
| `maxTokens` | 否 | `16384` | 最大输出 token 数 |
| `samplingParams` | 否 | 省略 | 原样合并到每次请求体中的采样参数（见下文） |
| `cost` | 否 | 全部为零 | 每百万 token 费率，以及可选的按整次请求输入量分级计价 |
| `compat` | 否 | 提供商 `compat` | 提供商兼容性覆盖；两级都设置时与提供商级 `compat` 合并 |

成本分级提供一套完整的替代费率。当输入总用量（`input + cacheRead + cacheWrite`）超过 `inputTokensAbove` 时，整次请求都使用该费率。多个分级同时匹配时，采用阈值最高的一档。

```json
{
  "cost": {
    "input": 5,
    "output": 30,
    "cacheRead": 0.5,
    "cacheWrite": 6.25,
    "tiers": [
      {
        "inputTokensAbove": 272000,
        "input": 10,
        "output": 45,
        "cacheRead": 1,
        "cacheWrite": 12.5
      }
    ]
  }
}
```

当前行为：

- `/model`、`--list-models` 和交互页脚按模型 `id` 显示条目。
- 配置的 `name` 用于模型匹配和次要详情文字，不会替代页脚/状态栏中的模型 ID。

### 采样参数

`samplingParams` 是一个自由格式对象。Pi 设置自身字段后，会把它原样合并到该模型的每个请求体中，因此其中的键优先。可用它发送 Pi 未建模的采样参数，包括 llama.cpp 的 `min_p` 或 vLLM 的 `top_k` 等服务器专用参数：

```json
{
  "id": "deepseek-v4-flash",
  "samplingParams": {
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 0,
    "min_p": 0.0
  }
}
```

只有 OpenAI 兼容 API（`openai-completions`、`openai-responses`、`azure-openai-responses`）会应用它，其他 API 会忽略。键会覆盖 Pi 的同名请求字段，例如这里的 `temperature` 优先于请求级 temperature；因此对某个模型，最好把它作为唯一的采样事实来源。在 `modelOverrides` 中，`samplingParams` 会按键与基础模型值合并。

也可以在这里设置固定的推理 token 上限，但它不会跟随 `thinkingBudgets`，也不会为答案预留空间。对此应优先使用 `compat.thinkingTokenBudgetField`（或别名 `supportsThinkingTokenBudget`）。

### 推理级别映射

通过模型的 `thinkingLevelMap` 描述模型专用推理控制。键为 Pi 推理级别：`off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`。映射允许跳级，例如可以支持 `high` 和 `max`，但不支持 `xhigh`。

值有三种状态：

| 值 | 含义 |
|-------|---------|
| 省略 | `high` 及以下的标准级别使用提供商默认映射；扩展级别 `xhigh` 和 `max` 不受支持 |
| string | 支持该级别，并将此值发送给提供商 |
| `null` | 不支持该级别，在 UI 中隐藏，并在轮换或限制时跳过 |

只支持关闭、高和最大推理的模型：

```json
{
  "id": "deepseek-v4-pro",
  "reasoning": true,
  "thinkingLevelMap": {
    "minimal": null,
    "low": null,
    "medium": null,
    "high": "high",
    "xhigh": null,
    "max": "max"
  }
}
```

无法关闭推理的模型：

```json
{
  "id": "always-thinking-model",
  "reasoning": true,
  "thinkingLevelMap": {
    "off": null
  }
}
```

迁移说明：旧配置中的 `compat.reasoningEffortMap` 应移到模型级 `thinkingLevelMap`。不应在 UI 出现的级别使用 `null`。

## 覆盖内置提供商

无需重新定义模型，即可让内置提供商通过代理：

```json
{
  "providers": {
    "anthropic": {
      "baseUrl": "https://my-proxy.example.com/v1"
    }
  }
}
```

所有内置 Anthropic 模型仍然可用，原有 OAuth 或 API 密钥认证也继续有效。

要把自定义模型合并到内置提供商，请加入 `models` 数组：

```json
{
  "providers": {
    "anthropic": {
      "baseUrl": "https://my-proxy.example.com/v1",
      "apiKey": "$ANTHROPIC_API_KEY",
      "api": "anthropic-messages",
      "models": [...]
    }
  }
}
```

合并语义：

- 保留内置模型。
- 自定义模型按提供商内的 `id` upsert（插入或更新）。
- 自定义模型 `id` 与内置模型相同时，替换该内置模型。
- `id` 为新值时，与内置模型并列添加。

## 按模型覆盖

使用 `modelOverrides` 可以自定义内置模型和匹配的扩展注册模型，而无需替换提供商的完整模型列表。

```json
{
  "providers": {
    "openrouter": {
      "modelOverrides": {
        "anthropic/claude-sonnet-4": {
          "name": "Claude Sonnet 4 (Bedrock Route)",
          "compat": {
            "openRouterRouting": {
              "only": ["amazon-bedrock"]
            }
          }
        }
      }
    }
  }
}
```

每个模型的 `modelOverrides` 支持：`name`、`reasoning`、`thinkingLevelMap`、`input`、`cost`（部分字段）、`contextWindow`、`maxTokens`、`samplingParams`（按键合并）、`headers`、`compat`。

直接使用 OpenAI 的 GPT-5.6 Sol、Terra 和 Luna 时，默认上下文窗口为 `272000`，确保请求处于 OpenAI 短上下文计价档。如果要启用 OpenAI 的 105 万上下文窗口，请对每个使用的模型单独提高：

```json
{
  "providers": {
    "openai": {
      "modelOverrides": {
        "gpt-5.6-sol": {
          "contextWindow": 1050000
        }
      }
    }
  }
}
```

覆盖会保留内置计价元数据。总输入超过 272K token 时，整次请求按 GPT-5.6 长上下文费率计价。需要时，对 `gpt-5.6-terra` 或 `gpt-5.6-luna` 采用同样配置。

行为说明：

- `modelOverrides` 应用于内置提供商模型和匹配的扩展注册提供商模型。
- 未知模型 ID 会被忽略。
- 提供商级 `baseUrl`/`headers` 可以与 `modelOverrides` 组合。
- 覆盖 `name` 只改变模型匹配和次要详情文字；页脚和主要模型列表仍显示模型 `id`。
- 同时定义 `models` 时，自定义模型在内置覆盖后合并。同 `id` 的自定义模型会替换已经覆盖的内置条目。

## Anthropic Messages 兼容性

对使用 `api: "anthropic-messages"` 的提供商或代理，使用 `compat` 控制 Anthropic 专用请求兼容性。

Pi 默认按工具发送 `eager_input_streaming: true`。如果代理或 Anthropic 兼容后端拒绝该字段，将 `supportsEagerToolInputStreaming` 设为 `false`。Pi 会省略 `tools[].eager_input_streaming`，并在带工具请求中改发旧版 `fine-grained-tool-streaming-2025-05-14` beta 请求头。

部分 Anthropic 模型要求自适应推理（`thinking.type: "adaptive"` 加 `output_config.effort`），而不是旧版按预算的推理 payload。内置模型会自动设置。自定义提供商或别名路由到这些模型时，将 `forceAdaptiveThinking` 设为 `true`。

部分 Anthropic 兼容提供商会发出签名为空的推理块，并要求重放。只有这类提供商应设置 `allowEmptySignature: true`；真实 Anthropic 会拒绝空推理签名。

内置 Anthropic 模型在元数据中启用了 `supportsStrictTools`。自定义 Anthropic 兼容模型的端点接受严格 JSON Schema 工具定义时，也必须设为 `true`。

```json
{
  "providers": {
    "anthropic-proxy": {
      "baseUrl": "https://proxy.example.com",
      "api": "anthropic-messages",
      "apiKey": "$ANTHROPIC_PROXY_KEY",
      "compat": {
        "supportsEagerToolInputStreaming": false,
        "supportsLongCacheRetention": true,
        "forceAdaptiveThinking": true,
        "allowEmptySignature": true
      },
      "models": [
        {
          "id": "claude-opus-4-7",
          "reasoning": true,
          "input": ["text", "image"]
        }
      ]
    }
  }
}
```

| 字段 | 说明 |
|-------|-------------|
| `supportsEagerToolInputStreaming` | 是否接受按工具的 `eager_input_streaming`。默认 `true`；设为 `false` 后省略该字段，并对带工具请求使用旧版精细工具流 beta 请求头。 |
| `supportsLongCacheRetention` | 缓存保留设为 `long` 时，是否接受 Anthropic 长缓存保留（`cache_control.ttl: "1h"`）。默认 `true`。 |
| `sendSessionAffinityHeaders` | 启用缓存时，是否根据会话 ID 发送 `x-session-affinity`。已知提供商会自动检测。 |
| `supportsCacheControlOnTools` | 是否接受工具定义上的 Anthropic 风格 `cache_control` 标记。默认 `true`。 |
| `forceAdaptiveThinking` | 是否为该模型发送自适应推理（`thinking.type: "adaptive"` 加 `output_config.effort`）。内置自适应模型自动设置。默认 `false`。 |
| `allowEmptySignature` | 是否按 `signature: ""` 重放空推理签名，而不是将推理转为文本。默认 `false`。 |
| `supportsStrictTools` | 是否接受严格 JSON Schema 工具定义。默认 `false`；内置 Anthropic 模型在生成的元数据中启用。 |

## OpenAI 兼容性

对只实现部分 OpenAI 兼容能力的提供商，使用 `compat`：

- 提供商级 `compat` 作为其全部模型的默认值。
- 模型级 `compat` 覆盖该模型的提供商级值。

```json
{
  "providers": {
    "local-llm": {
      "baseUrl": "http://localhost:8080/v1",
      "api": "openai-completions",
      "compat": {
        "supportsUsageInStreaming": false,
        "maxTokensField": "max_tokens"
      },
      "models": [...]
    }
  }
}
```

| 字段 | 说明 |
|-------|-------------|
| `supportsStore` | 是否支持 `store` 字段 |
| `supportsDeveloperRole` | 使用 `developer` 还是 `system` role |
| `supportsReasoningEffort` | 是否支持 `reasoning_effort` 参数 |
| `supportsUsageInStreaming` | 是否支持 `stream_options: { include_usage: true }`，默认 `true` |
| `supportsFinishReason` | 流式响应是否包含 `finish_reason`。设为 `false` 时，Pi 会在流结束时推断 `stop` 或 `toolUse`。默认 `true`。 |
| `maxTokensField` | 使用 `max_completion_tokens` 还是 `max_tokens` |
| `requiresToolResultName` | 工具结果消息是否需要包含 `name` |
| `requiresAssistantAfterToolResult` | 工具结果后接用户消息之前，是否需要插入助手消息 |
| `requiresThinkingAsText` | 是否将推理块转换为纯文本 |
| `requiresReasoningContentOnAssistantMessages` | 启用推理时，重放的所有助手消息是否包含空 `reasoning_content` |
| `thinkingFormat` | 使用 `reasoning_effort`、`openrouter`、`deepseek`、`together`、`baseten`、`zai`、`qwen`、`chat-template` 或 `qwen-chat-template` 推理参数 |
| `chatTemplateKwargs` | `thinkingFormat: "chat-template"` 使用的 `chat_template_kwargs`；用 `{ "$var": "thinking.enabled" }`、`{ "$var": "thinking.effort" }` 或 `{ "$var": "thinking.budget" }` 表示由 Pi 控制的推理值 |
| `chatTemplateArgs` | `thinkingFormat: "baseten"` 使用的 `chat_template_args`；用 `{ "$var": "thinking.enabled" }`、`{ "$var": "thinking.effort" }` 或 `{ "$var": "thinking.budget" }` 表示由 Pi 控制的推理值 |
| `thinkingTokenBudgetField` | 使用 `thinkingBudgets` 限制推理 token 的顶层请求字段，并会钳制预算，至少为答案保留 1024 token：vLLM 用 `"thinking_token_budget"`，Qwen/DashScope/SGLang 用 `"thinking_budget"`，llama.cpp 用 `"thinking_budget_tokens"`。默认关闭，生成目录不会设置。 |
| `supportsThinkingTokenBudget` | `thinkingTokenBudgetField: "thinking_token_budget"`（vLLM）的别名。优先使用 `thinkingTokenBudgetField`。默认 `false`。 |
| `cacheControlFormat` | 在系统提示词、最后一个工具定义，以及最后一段用户/助手/工具结果文本中使用 Anthropic 风格 `cache_control` 标记。目前只支持 `anthropic`。 |
| `sendSessionAffinityHeaders` | 对 `openai-completions`，启用缓存时是否按会话 ID 发送会话亲和请求头。默认 `false`。 |
| `sessionAffinityFormat` | `openai-completions` 和 `openai-responses` 的会话亲和请求头格式：`openai` 发送 `session_id`/`x-client-request-id`（completions 还发 `x-session-affinity`）；`openai-nosession` 省略含下划线的 `session_id`；`openrouter` 发送 `x-session-id`。不影响 `prompt_cache_key` 请求体参数。默认自动检测。 |
| `supportsStrictMode` | 是否接受严格 JSON Schema 函数工具定义。默认值取决于 API；内置 OpenAI 模型带显式能力元数据。 |
| `supportsOpenAIGrammarTools` | OpenAI 兼容 API 是否发送自定义 Lark/正则语法工具。为 `false` 时，受语法约束的工具回退为普通函数工具。默认 `false`；内置目录会为 OpenAI、OpenAI Codex、Azure OpenAI、GitHub Copilot、opencode 和 Cloudflare AI Gateway 上的 GPT-5+ 模型启用。 |
| `deferredToolsMode` | 使用提供商专用的延迟工具序列化。目前只支持 Kimi 的 OpenAI 兼容 Chat Completions 格式 `"kimi"`。 |
| `supportsLongCacheRetention` | 缓存保留为 `long` 时，是否接受长缓存：OpenAI 提示词缓存为 `prompt_cache_retention: "24h"`；`cacheControlFormat` 为 `anthropic` 时为 `cache_control.ttl: "1h"`。默认 `true`。 |
| `openRouterRouting` | OpenRouter 提供商路由偏好。对象原样发送到 [OpenRouter API 请求](https://openrouter.ai/docs/guides/routing/provider-selection)的 `provider` 字段。 |
| `vercelGatewayRouting` | 用于选择提供商的 Vercel AI Gateway 路由配置（`only`、`order`） |

`openrouter` 使用 `reasoning: { effort }`。`together` 使用 `reasoning: { enabled }`，并在启用 `supportsReasoningEffort` 时同时发送 `reasoning_effort`。`qwen` 使用顶层 `enable_thinking`。本地 Qwen 兼容服务器如果要求 `chat_template_kwargs.enable_thinking` 和 `preserve_thinking`，请使用 `qwen-chat-template`。vLLM/Hugging Face 对话模板需要可配置 `chat_template_kwargs` 时使用 `chat-template`，例如 DeepSeek V3.x 模板使用 `chatTemplateKwargs: { "thinking": { "$var": "thinking.enabled" } }`。提供商通过 `chat_template_args` 暴露开关值，并可选支持顶层 `reasoning_effort` 时，请使用 `thinkingFormat: "baseten"` 和 `chatTemplateArgs`。

`thinkingTokenBudgetField` 与 `thinkingFormat` 相互独立。不要在生成的 Qwen 目录中启用它：这些模型已经发送 `reasoning_effort`，而 DashScope 会拒绝同时出现 `thinking_budget` 和 `reasoning_effort`。

`cacheControlFormat: "anthropic"` 适用于通过文本内容和工具定义上的 `cache_control` 标记，提供 Anthropic 风格提示词缓存的 OpenAI 兼容提供商。

OpenRouter 示例：

```json
{
  "providers": {
    "openrouter": {
      "baseUrl": "https://openrouter.ai/api/v1",
      "apiKey": "$OPENROUTER_API_KEY",
      "api": "openai-completions",
      "models": [
        {
          "id": "openrouter/anthropic/claude-3.5-sonnet",
          "name": "OpenRouter Claude 3.5 Sonnet",
          "compat": {
            "openRouterRouting": {
              "allow_fallbacks": true,
              "require_parameters": false,
              "data_collection": "deny",
              "zdr": true,
              "enforce_distillable_text": false,
              "order": ["anthropic", "amazon-bedrock", "google-vertex"],
              "only": ["anthropic", "amazon-bedrock"],
              "ignore": ["gmicloud", "friendli"],
              "quantizations": ["fp16", "bf16"],
              "sort": {
                "by": "price",
                "partition": "model"
              },
              "max_price": {
                "prompt": 10,
                "completion": 20
              },
              "preferred_min_throughput": {
                "p50": 100,
                "p90": 50
              },
              "preferred_max_latency": {
                "p50": 1,
                "p90": 3,
                "p99": 5
              }
            }
          }
        }
      ]
    }
  }
}
```

Vercel AI Gateway 示例：

```json
{
  "providers": {
    "vercel-ai-gateway": {
      "baseUrl": "https://ai-gateway.vercel.sh/v1",
      "apiKey": "$AI_GATEWAY_API_KEY",
      "api": "openai-completions",
      "models": [
        {
          "id": "moonshotai/kimi-k2.5",
          "name": "Kimi K2.5 (Fireworks via Vercel)",
          "reasoning": true,
          "input": ["text", "image"],
          "cost": { "input": 0.6, "output": 3, "cacheRead": 0, "cacheWrite": 0 },
          "contextWindow": 262144,
          "maxTokens": 262144,
          "compat": {
            "vercelGatewayRouting": {
              "only": ["fireworks", "novita"],
              "order": ["fireworks", "novita"]
            }
          }
        }
      ]
    }
  }
}
```
