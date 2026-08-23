# 提供商

Pi 支持通过 OAuth 使用订阅制提供商，也支持通过环境变量或认证文件使用 API 密钥提供商。内置目录随 Pi 发布；已配置的提供商可以刷新较新的目录，并将其缓存到 `~/.pi/agent/models-store.json`，供离线使用。

## 目录

- [订阅](#订阅)
- [API 密钥](#api-密钥)
- [认证文件](#认证文件)
- [云提供商](#云提供商)
- [llama.cpp](#llamacpp)
- [自定义提供商](#自定义提供商)
- [解析顺序](#解析顺序)

## 订阅

在交互模式中运行 `/login`，然后选择提供商：

- ChatGPT Plus/Pro（Codex）
- Claude Pro/Max
- GitHub Copilot
- xAI（Grok/X 订阅）
- OpenRouter（通过 OAuth 生成 API 密钥，费用从 OpenRouter 余额扣除）
- Radius

使用 `/logout` 清除凭据。Token 保存在 `~/.pi/agent/auth.json` 中，过期后会自动刷新。OpenRouter 的机制不同：它生成由用户控制、不会自动过期的 API 密钥。

### OpenAI Codex

- 需要 ChatGPT Plus 或 Pro 订阅
- 获得 OpenAI 官方认可：[Codex for OSS](https://developers.openai.com/community/codex-for-oss)

### Claude Pro/Max

Claude Pro/Max 账号可以使用 Anthropic 订阅认证。第三方 Harness 的使用量会计入[额外用量](https://claude.ai/settings/usage)，按 token 计费，不占用 Claude 套餐额度。

### GitHub Copilot

- 使用 github.com 时直接按 Enter；使用 GitHub Enterprise Server 时输入对应域名
- 如果提示“model not supported”，请在 VS Code 中启用模型：Copilot Chat → 模型选择器 → 选择模型 → “Enable”

### xAI（Grok/X 订阅）

- 运行 `/login xai`，然后选择 **Use a subscription**
- 仍可通过 **Use an API key** 使用 `XAI_API_KEY`

### OpenRouter

- 运行 `/login openrouter`，然后选择 **Sign in with OpenRouter**，打开 OpenRouter PKCE 授权流程
- 授权会创建由用户控制的 OpenRouter API 密钥，费用从 OpenRouter 余额扣除
- 在远程/无界面机器上（例如通过 SSH），浏览器无法访问回环回调；请将最终重定向 URL（或授权码）粘贴到登录提示中
- 仍可通过 **Use an API key** 使用 `OPENROUTER_API_KEY`

### Radius

Radius 是动态 `pi-messages` gateway。`/login radius` 将 OAuth token 保存到 `auth.json`；gateway 目录会独立刷新并缓存到 `models-store.json`。可以在 `models.json` 中通过 `"oauth": "radius"` 和 gateway `baseUrl` 声明自定义 Radius gateway。

## API 密钥

### 环境变量或认证文件

在交互模式中运行 `/login` 并选择提供商，可以将 API 密钥保存到 `auth.json`；也可以通过环境变量设置凭据：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

| 提供商 | 环境变量 | `auth.json` 键 |
|----------|----------------------|------------------|
| Anthropic | `ANTHROPIC_API_KEY` | `anthropic` |
| Ant Ling | `ANT_LING_API_KEY` | `ant-ling` |
| Azure OpenAI Responses | `AZURE_OPENAI_API_KEY` | `azure-openai-responses` |
| OpenAI | `OPENAI_API_KEY` | `openai` |
| DeepSeek | `DEEPSEEK_API_KEY` | `deepseek` |
| NVIDIA NIM | `NVIDIA_API_KEY` | `nvidia` |
| Google Gemini | `GEMINI_API_KEY` | `google` |
| Amazon Bedrock | `AWS_BEARER_TOKEN_BEDROCK` | `amazon-bedrock` |
| Mistral | `MISTRAL_API_KEY` | `mistral` |
| Groq | `GROQ_API_KEY` | `groq` |
| Cerebras | `CEREBRAS_API_KEY` | `cerebras` |
| Cloudflare AI Gateway | `CLOUDFLARE_API_KEY`（另需 `CLOUDFLARE_ACCOUNT_ID`、`CLOUDFLARE_GATEWAY_ID`） | `cloudflare-ai-gateway` |
| Cloudflare Workers AI | `CLOUDFLARE_API_KEY`（另需 `CLOUDFLARE_ACCOUNT_ID`） | `cloudflare-workers-ai` |
| xAI | `XAI_API_KEY` | `xai` |
| OpenRouter | `OPENROUTER_API_KEY` | `openrouter` |
| Vercel AI Gateway | `AI_GATEWAY_API_KEY` | `vercel-ai-gateway` |
| ZAI Coding Plan（全球） | `ZAI_API_KEY` | `zai` |
| ZAI Coding Plan（中国） | `ZAI_CODING_CN_API_KEY` | `zai-coding-cn` |
| OpenCode Zen | `OPENCODE_API_KEY` | `opencode` |
| OpenCode Go | `OPENCODE_API_KEY` | `opencode-go` |
| Radius | `RADIUS_API_KEY` | `radius` |
| Hugging Face | `HF_TOKEN` | `huggingface` |
| Fireworks | `FIREWORKS_API_KEY` | `fireworks` |
| Together AI | `TOGETHER_API_KEY` | `together` |
| Baseten | `BASETEN_API_KEY` | `baseten` |
| Kimi For Coding | `KIMI_API_KEY` | `kimi-coding` |
| MiniMax | `MINIMAX_API_KEY` | `minimax` |
| MiniMax（中国） | `MINIMAX_CN_API_KEY` | `minimax-cn` |
| Qwen Token Plan（现有目录） | `QWEN_TOKEN_PLAN_API_KEY` | `qwen-token-plan` |
| Qwen Token Plan（个人订阅） | `QWEN_TOKEN_PLAN_API_KEY` | `qwen-token-plan-individual` |
| Qwen Token Plan（中国） | `QWEN_TOKEN_PLAN_CN_API_KEY` | `qwen-token-plan-cn` |
| Xiaomi MiMo | `XIAOMI_API_KEY` | `xiaomi` |
| Xiaomi MiMo Token Plan（中国） | `XIAOMI_TOKEN_PLAN_CN_API_KEY` | `xiaomi-token-plan-cn` |
| Xiaomi MiMo Token Plan（阿姆斯特丹） | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` | `xiaomi-token-plan-ams` |
| Xiaomi MiMo Token Plan（新加坡） | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` | `xiaomi-token-plan-sgp` |

环境变量和 `auth.json` 键的权威定义，是 [`packages/ai/src/env-api-keys.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/env-api-keys.ts) 中的 [`const envMap`](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/env-api-keys.ts)。

#### 认证文件

将凭据保存到 `~/.pi/agent/auth.json`：

```json
{
  "anthropic": { "type": "api_key", "key": "sk-ant-..." },
  "ant-ling": { "type": "api_key", "key": "..." },
  "openai": { "type": "api_key", "key": "sk-..." },
  "deepseek": { "type": "api_key", "key": "sk-..." },
  "nvidia": { "type": "api_key", "key": "nvapi-..." },
  "google": { "type": "api_key", "key": "..." },
  "opencode": { "type": "api_key", "key": "..." },
  "opencode-go": { "type": "api_key", "key": "..." },
  "together": { "type": "api_key", "key": "..." },
  "qwen-token-plan":  { "type": "api_key", "key": "sk-sp-..." },
  "qwen-token-plan-individual": { "type": "api_key", "key": "sk-sp-..." },
  "qwen-token-plan-cn": { "type": "api_key", "key": "sk-sp-..." },
  "xiaomi": { "type": "api_key", "key": "..." },
  "xiaomi-token-plan-cn":  { "type": "api_key", "key": "..." },
  "xiaomi-token-plan-ams": { "type": "api_key", "key": "..." },
  "xiaomi-token-plan-sgp": { "type": "api_key", "key": "..." }
}
```

`qwen-token-plan-individual` 与 `qwen-token-plan` 使用相同的国际端点和 `QWEN_TOKEN_PLAN_API_KEY`，但模型选择器只列出个人订阅文档中说明的模型。为保持向后兼容，现有提供商仍保留范围更广的目录。使用 `auth.json` 时，请把凭据保存到实际选择的提供商名下；两个国际提供商共用同一个环境变量。

文件会以 `0600` 权限创建（仅当前用户可读写）。认证文件中的凭据优先于环境变量。

API 密钥凭据还可以包含限定在提供商内的环境值。在解析凭据密钥、提供商/模型请求头，以及 Cloudflare 账号 ID、Azure OpenAI 设置、Vertex 项目/位置、Bedrock 设置、`PI_CACHE_RETENTION`、`HTTP_PROXY`/`HTTPS_PROXY` 等提供商配置时，这些值优先于进程环境变量。

```json
{
  "cloudflare-ai-gateway": {
    "type": "api_key",
    "key": "$CLOUDFLARE_API_KEY",
    "env": {
      "CLOUDFLARE_API_KEY": "...",
      "CLOUDFLARE_ACCOUNT_ID": "account-id",
      "CLOUDFLARE_GATEWAY_ID": "gateway-id"
    }
  }
}
```

当 Pi 需要使用与项目 shell 环境不同的提供商设置时，可以采用这种方式。

### 密钥解析

`key` 字段支持执行命令、插值环境变量和直接字面值：

- **Shell 命令：** 值以 `"!command"` 开头时，整体作为命令执行，并使用 stdout（结果在进程生命周期内缓存）。
  ```json
  { "type": "api_key", "key": "!security find-generic-password -ws 'anthropic'" }
  { "type": "api_key", "key": "!op read 'op://vault/item/credential'" }
  ```
- **环境变量插值：** `"$ENV_VAR"` 或 `"${ENV_VAR}"` 使用对应变量值，也可嵌入更长的字面值中。
  ```json
  { "type": "api_key", "key": "$MY_ANTHROPIC_KEY" }
  { "type": "api_key", "key": "${KEY_PREFIX}_${KEY_SUFFIX}" }
  ```
  `$FOO_BAR` 表示变量 `FOO_BAR`；如果 `BAR` 是字面文本，应写 `${FOO}_BAR`。缺少环境变量时，该值无法解析。
- **转义：** `"$$"` 生成字面 `"$"`；`"$!"` 生成字面 `"!"`，且不会触发命令执行。
  ```json
  { "type": "api_key", "key": "$$literal-dollar-prefix" }
  { "type": "api_key", "key": "$!literal-bang-prefix" }
  ```
- **字面值：** 直接使用。`MY_API_KEY` 等纯大写字符串也是字面值；引用环境变量必须写 `$MY_API_KEY`。
  ```json
  { "type": "api_key", "key": "sk-ant-..." }
  { "type": "api_key", "key": "public" }
  ```

通过 `/login` 获得的 OAuth 凭据也保存在这里，并由 Pi 自动管理。

## 云提供商

### Azure OpenAI

```bash
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_BASE_URL=https://your-resource.ai.azure.com
# also supported: https://your-resource.cognitiveservices.azure.com
# also supported: https://your-resource.openai.azure.com
# root endpoints are auto-normalized to /openai/v1
# or use resource name instead of base URL
export AZURE_OPENAI_RESOURCE_NAME=your-resource

# Optional
export AZURE_OPENAI_API_VERSION=2024-02-01
export AZURE_OPENAI_DEPLOYMENT_NAME_MAP=gpt-4=my-gpt4,gpt-4o=my-gpt4o
```

### Amazon Bedrock

使用 `/login amazon-bedrock` 保存 Bedrock API 密钥，或配置以下任一 AWS 环境凭据来源：

```bash
# Option 1: AWS Profile
export AWS_PROFILE=your-profile

# Option 2: IAM Keys
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...

# Option 3: Bearer Token
export AWS_BEARER_TOKEN_BEDROCK=...

# Optional region (defaults to us-east-1)
export AWS_REGION=us-west-2
```

同时支持 ECS task role（`AWS_CONTAINER_CREDENTIALS_*`）和 IRSA（`AWS_WEB_IDENTITY_TOKEN_FILE`）。

```bash
pi --provider amazon-bedrock --model us.anthropic.claude-sonnet-4-20250514-v1:0
```

对于 ID 中包含可识别模型名称的 Claude 模型（基础模型和系统定义的推理 profile），Pi 会自动启用提示词缓存。如果应用推理 profile 的 ARN 不含模型名称，请设置 `AWS_BEDROCK_FORCE_CACHE=1` 启用缓存点：

```bash
export AWS_BEDROCK_FORCE_CACHE=1
pi --provider amazon-bedrock --model arn:aws:bedrock:us-east-1:123456789012:application-inference-profile/abc123
```

连接 Bedrock API 代理时，可以使用以下环境变量：

```bash
# Set the URL for the Bedrock proxy (standard AWS SDK env var)
export AWS_ENDPOINT_URL_BEDROCK_RUNTIME=https://my.corp.proxy/bedrock

# Set if your proxy does not require authentication
export AWS_BEDROCK_SKIP_AUTH=1

# Set if your proxy only supports HTTP/1.1
export AWS_BEDROCK_FORCE_HTTP1=1
```

### Cloudflare AI Gateway

可以通过 `/login` 设置 `CLOUDFLARE_API_KEY`。账号 ID 和 gateway slug 可以放在环境变量中，也可以放在 `auth.json` 中该 API 密钥凭据的 `env` 对象内。

```bash
export CLOUDFLARE_API_KEY=...           # or use /login
export CLOUDFLARE_ACCOUNT_ID=...
export CLOUDFLARE_GATEWAY_ID=...        # create at dash.cloudflare.com → AI → AI Gateway
pi --provider cloudflare-ai-gateway --model "claude-sonnet-4-5"
```

Cloudflare AI Gateway 可以把请求路由到 OpenAI、Anthropic 和 Workers AI。Workers AI 使用 Unified API（`/compat`）和带前缀的模型 ID（`workers-ai/@cf/...`）；OpenAI 使用 OpenAI 直通路由（`/openai`）和 `gpt-5.1` 等原生模型 ID；Anthropic 使用 Anthropic 直通路由（`/anthropic`）和 `claude-sonnet-4-5` 等原生模型 ID。

AI Gateway 使用 `CLOUDFLARE_API_KEY` 作为 `cf-aig-authorization` 认证。上游认证可以采用以下方式：

| 模式 | 请求认证 | 上游认证 |
|------|--------------|---------------|
| Workers AI | 仅 Cloudflare token | Cloudflare 原生 |
| 统一计费 | 仅 Cloudflare token | Cloudflare 处理上游认证并扣除余额 |
| 已保存 BYOK | 仅 Cloudflare token | Cloudflare 注入 AI Gateway 控制台中保存的提供商密钥 |
| 内联 BYOK | Cloudflare token 加上游 `Authorization` 请求头 | 请求自行提供上游提供商密钥 |

Pi 的常规用法优先选择统一计费或已保存 BYOK。内联 BYOK 还需要为 Cloudflare AI Gateway 提供商配置额外的上游 `Authorization` 请求头，例如通过 `models.json` 的提供商/模型覆盖完成。

### Cloudflare Workers AI

可以通过 `/login` 设置 `CLOUDFLARE_API_KEY`。`CLOUDFLARE_ACCOUNT_ID` 可以放在环境变量中，也可以放在 `auth.json` 中 API 密钥凭据的 `env` 对象内。

```bash
export CLOUDFLARE_API_KEY=...           # or use /login
export CLOUDFLARE_ACCOUNT_ID=...
pi --provider cloudflare-workers-ai --model "@cf/moonshotai/kimi-k2.6"
```

Pi 会自动设置 `x-session-affinity`，以享受[前缀缓存](https://developers.cloudflare.com/workers-ai/features/prompt-caching/)优惠。

### Google Vertex AI

使用 Application Default Credentials：

```bash
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=your-project
export GOOGLE_CLOUD_LOCATION=us-central1
```

也可以将 `GOOGLE_APPLICATION_CREDENTIALS` 设为服务账号密钥文件。

## llama.cpp

Pi 支持 llama.cpp 路由服务器。使用 `/login llama.cpp` 配置，通过 `/llama` 管理已加载模型，再通过 `/model` 选择模型。

服务器配置、模型目录结构、环境变量和命令用法详见 [llama.cpp](llama-cpp.zh-CN.md)。

## 自定义提供商

**通过 models.json：** 可以添加 Ollama、LM Studio、vLLM，或任何使用受支持 API（OpenAI Completions、OpenAI Responses、Anthropic Messages、Google Generative AI）的提供商。参阅[自定义模型](models.zh-CN.md)。

**通过扩展：** 如果提供商需要自定义 API 实现或 OAuth 流程，请创建扩展。参阅[自定义提供商](custom-provider.zh-CN.md)和[示例扩展 custom-provider-gitlab-duo](../examples/extensions/custom-provider-gitlab-duo/)。

## 解析顺序

Pi 按以下顺序解析提供商凭据：

1. CLI `--api-key` 参数
2. `auth.json` 条目（API 密钥或 OAuth token）
3. 环境变量
4. `models.json` 中自定义提供商的密钥
