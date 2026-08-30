# 设置

Pi 使用 JSON 设置文件；项目设置会覆盖全局设置。

| 位置 | 作用域 |
|----------|-------|
| `~/.pi/agent/settings.json` | 全局（所有项目） |
| `.pi/settings.json` | 项目（当前目录） |

可以直接编辑文件，也可以通过 `/settings` 修改常用选项。要在交互界面保存启动时使用的模型默认值，请打开 `/model`，在目标模型上按 Ctrl+S；要保存启动时的思考级别，请打开 `/thinking`，再按 Ctrl+S。

## 项目信任

交互模式启动时，如果项目目录中包含项目级设置、资源或项目 `.agents/skills`，且当前目录及其上级目录在 `~/.pi/agent/trust.json` 中都没有已保存的决定，Pi 会先询问是否信任该项目。信任项目后，Pi 可以加载 `.pi/settings.json` 和 `.pi` 资源、安装缺失的项目包，并执行项目扩展。

非交互模式（`-p`、`--mode json` 和 `--mode rpc`）不会显示信任提示。如果没有适用的已保存决定，则使用全局设置中的 `defaultProjectTrust`：`ask`（默认）和 `never` 都会忽略这些项目资源，`always` 则会信任它们。可用 `--approve`/`-a` 或 `--no-approve`/`-na` 覆盖单次运行的项目信任设置。

如果没有扩展提供决定，也没有已保存的决定，`defaultProjectTrust` 将决定后备行为。可以在 `~/.pi/agent/settings.json` 中将其设为 `"ask"`、`"always"` 或 `"never"`，也可以通过 `/settings` 修改。

`pi config` 和包管理命令使用同一套项目信任流程，但 `pi update` 从不显示提示。可用 `--approve` 在单次命令中信任项目级设置，或用 `--no-approve` 忽略它们。

在交互模式中使用 `/trust`，可以保存当前项目或其直接上级目录的信任决定，供后续会话使用。该命令只写入 `~/.pi/agent/trust.json`，不会重新加载当前会话；需要重启 Pi 才能生效。

## 所有设置

### 模型与推理

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `defaultProvider` | string | - | 启动时使用的提供商（如 `"anthropic"`、`"openai"`；可在 `/model` 中按 Ctrl+S 保存，或手动编辑） |
| `defaultModel` | string | - | 启动时使用的模型 ID（可在 `/model` 中按 Ctrl+S 保存，或手动编辑） |
| `defaultThinkingLevel` | string | - | 启动时使用的思考级别（可在 `/thinking` 中按 Ctrl+S 保存，或手动编辑）：`"off"`、`"minimal"`、`"low"`、`"medium"`、`"high"`、`"xhigh"`、`"max"` |
| `modelThinkingLevels` | object | - | 按 `"provider/modelId"` 键保存的逐模型启动思考级别；可在 `/settings` → Default thinking level per model 中配置，或手动编辑 |
| `hideThinkingBlock` | boolean | `false` | 隐藏输出中的推理块 |
| `showCacheMissNotices` | boolean | `false` | 提示词缓存出现显著未命中，以及使用上下文压缩或分支摘要时，在会话记录中显示通知 |
| `thinkingBudgets` | object | - | 各推理级别的自定义 token 预算。Anthropic、Google 和 Bedrock 会原生使用；OpenAI 兼容模型需配置 `compat.thinkingTokenBudgetField`（或 `supportsThinkingTokenBudget`）才会使用。 |

#### thinkingBudgets

```json
{
  "thinkingBudgets": {
    "minimal": 1024,
    "low": 4096,
    "medium": 10240,
    "high": 32768
  }
}
```

### 界面与显示

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `theme` | string | `"dark"` | 主题名称（`"dark"`、`"light"` 或自定义名称） |
| `externalEditor` | string | 依次尝试 `$VISUAL`、`$EDITOR`，然后在 Windows 上使用 Notepad，其他平台使用 `nano` | Ctrl+G 调用的外部编辑器命令；优先级高于环境变量 |
| `quietStartup` | boolean | `false` | 隐藏启动页头 |
| `defaultProjectTrust` | string | `"ask"` | 项目信任的后备行为：`"ask"`、`"always"` 或 `"never"`；仅限全局设置 |
| `collapseChangelog` | boolean | `false` | 更新后显示精简版变更日志 |
| `enableInstallTelemetry` | boolean | `true` | 首次安装或变更日志检测到更新后，发送匿名的安装/更新版本信息；不控制更新检查 |
| `enableAnalytics` | boolean | `false` | 自愿共享分析数据。目前只会在实验性首次设置流程（`PI_EXPERIMENTAL=1`）中询问 |
| `trackingId` | string | - | 启用 `enableAnalytics` 时生成的分析追踪标识 |
| `doubleEscapeAction` | string | `"tree"` | 连按两次 Escape 的动作：`"tree"`、`"fork"` 或 `"none"` |
| `treeFilterMode` | string | `"default"` | `/tree` 的默认筛选模式：`"default"`、`"no-tools"`、`"user-only"`、`"labeled-only"`、`"all"` |
| `editorPaddingX` | number | `0` | 输入编辑器的水平内边距（0-3） |
| `outputPad` | number | `1` | 用户消息、助手消息和推理内容的水平内边距（0 或 1） |
| `autocompleteMaxVisible` | number | `5` | 自动补全下拉列表最多显示的条目数（3-20） |
| `showHardwareCursor` | boolean | `false` | TUI 为输入法定位光标时，显示终端硬件光标 |
| `tuiMode` | string | `"regular"` | 交互式 TUI 模式：`"regular"` 或实验性的 `"fullscreen"`。在 `/settings` 中修改会立即生效；`--tui-mode` 可覆盖启动时的设置 |
| `fullscreenExitOutput` | string | `"transcript"` | 全屏退出输出：`"transcript"` 打印最终对话记录和恢复提示，`"resume-hint"` 恢复原屏幕且只打印恢复提示；普通 TUI 模式下无效 |
| `fullscreenScrollbar` | string | `"auto"` | 全屏对话记录滚动条：`"auto"` 在滚动时暂时显示，`"always"` 保留最右侧一列并持续显示，`"hidden"` 则隐藏；普通 TUI 模式下无效 |
| `fullscreenCopyOnSelect` | boolean | `true` | 全屏模式下选择文本时自动复制。关闭后，所选文本保持高亮，按 Ctrl+X 才复制当前选择 |

在 VS Code 中，应加入 `--wait`，让 Pi 等待编辑器退出后再继续：

```json
{
  "externalEditor": "code --wait"
}
```

### 遥测与更新检查

`enableInstallTelemetry` 只控制向 `https://pi.dev/api/report-install` 发送的匿名安装/更新信息。关闭遥测不会禁用更新检查；Pi 仍可能访问 `https://pi.dev/api/latest-version` 获取最新版本。

设置 `PI_SKIP_VERSION_CHECK=1` 可禁用 Pi 版本检查。使用 `--offline` 或 `PI_OFFLINE=1` 可禁用本文所述的全部启动网络操作，包括更新检查、包更新检查和安装/更新遥测。

### 网络

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `httpProxy` | string | - | 同时应用为 `HTTP_PROXY` 和 `HTTPS_PROXY` 的 HTTP 代理 URL；仅限全局设置 |

```json
{
  "httpProxy": "http://127.0.0.1:7890"
}
```

### 警告

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `warnings.anthropicExtraUsage` | boolean | `true` | Anthropic 订阅认证可能产生按量付费的额外用量时显示警告 |

```json
{
  "warnings": {
    "anthropicExtraUsage": false
  }
}
```

### 上下文压缩

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `compaction.enabled` | boolean | `true` | 启用自动上下文压缩 |
| `compaction.reserveTokens` | number | `16384` | 为 LLM 响应预留的 token 数 |
| `compaction.keepRecentTokens` | number | `20000` | 保留、不纳入摘要的近期 token 数 |

```json
{
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  }
}
```

### 分支摘要

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `branchSummary.reserveTokens` | number | `16384` | 为分支摘要预留的 token 数 |
| `branchSummary.skipPrompt` | boolean | `false` | 在 `/tree` 导航时跳过“Summarize branch?”提示（默认不生成摘要） |

### 重试

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `retry.enabled` | boolean | `true` | 遇到暂时性错误时启用智能体级自动重试 |
| `retry.maxRetries` | number | `3` | 智能体级重试次数上限 |
| `retry.baseDelayMs` | number | `2000` | 智能体级指数退避的基础延迟（2 秒、4 秒、8 秒） |
| `retry.provider.timeoutMs` | number | SDK 默认值 | 提供商/SDK 请求超时，单位为毫秒 |
| `retry.provider.maxRetries` | number | `0` | 提供商/SDK 重试次数 |
| `retry.provider.maxRetryDelayMs` | number | `60000` | 失败前允许服务器要求的最长等待时间（60 秒） |

如果提供商要求的重试延迟超过 `retry.provider.maxRetryDelayMs`，请求会立即失败并给出明确错误，而不是静默等待。设为 `0` 可取消这一限制。

除非明确需要提供商级重试，否则请将 `retry.provider.maxRetries` 保持为 `0`。设为大于 `0` 后，SDK 或提供商可能会在 Pi 得知错误前，自行处理用量额度耗尽等问题；某些情况下，这会导致智能体一直阻塞到额度恢复。

```json
{
  "retry": {
    "enabled": true,
    "maxRetries": 3,
    "baseDelayMs": 2000,
    "provider": {
      "timeoutMs": 3600000,
      "maxRetries": 0,
      "maxRetryDelayMs": 60000
    }
  }
}
```

### 消息投递

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `steeringMode` | string | `"one-at-a-time"` | 引导消息的发送方式：`"all"` 或 `"one-at-a-time"` |
| `followUpMode` | string | `"one-at-a-time"` | 后续消息的发送方式：`"all"` 或 `"one-at-a-time"` |
| `transport` | string | `"auto"` | 对支持多种传输方式的提供商，优先使用：`"sse"`、`"websocket"`、`"websocket-cached"` 或 `"auto"` |
| `httpIdleTimeoutMs` | number | `300000` | HTTP 请求头/响应体空闲超时，单位为毫秒；也用于显式设置流空闲超时的提供商。设为 `0` 可禁用。 |
| `websocketConnectTimeoutMs` | number | `15000` | WebSocket 连接/打开握手超时，单位为毫秒。设为 `0` 可禁用。 |

### 终端与图片

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `terminal.showImages` | boolean | `true` | 在终端支持时显示图片 |
| `terminal.imageWidthCells` | number | `60` | 内联图片的首选终端单元格宽度 |
| `terminal.clearOnShrink` | boolean | `false` | 内容缩短时清除空行（可能引起闪烁） |
| `terminal.hyperlinks` | boolean 或 `"auto"` | `"auto"` | 覆盖 OSC 8 超链接支持情况（高级选项，仅能编辑 JSON） |
| `terminal.images` | string 或 boolean | `"auto"` | 用 `"kitty"`、`"iterm2"`、`false` 或 `"auto"` 覆盖图片协议支持情况（高级选项，仅能编辑 JSON） |
| `terminal.trueColor` | boolean 或 `"auto"` | `"auto"` | 覆盖真彩色支持情况（高级选项，仅能编辑 JSON） |
| `images.autoResize` | boolean | `true` | 将图片尺寸缩小到最多 2000×2000；适用于 `@file` 附件、`read`，以及工具返回的图片 |
| `images.blockImages` | boolean | `false` | 阻止向 LLM 发送任何图片 |

### Shell

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `shellPath` | string | - | 自定义 shell 路径（例如 Windows 上的 Cygwin）；开头支持用 `~` 表示主目录 |
| `shellCommandPrefix` | string | - | 每条 bash 命令的前缀（例如 `"shopt -s expand_aliases"`） |
| `npmCommand` | string[] | - | npm 包查找和安装操作使用的命令 argv（例如 `["mise", "exec", "node@20", "--", "npm"]`） |

JSON 中的 Windows 路径必须使用正斜杠或转义后的反斜杠：

```json
{
  "shellPath": "C:/Program Files/Git/bin/bash.exe"
}
```

```json
{
  "shellPath": "C:\\Program Files\\Git\\bin\\bash.exe"
}
```

```json
{
  "npmCommand": ["mise", "exec", "node@20", "--", "npm"]
}
```

所有 npm 包管理操作都会使用 `npmCommand`，包括安装、卸载，以及 Git 包内的依赖安装。用户级 npm 包安装到 `~/.pi/agent/npm/`；项目级 npm 包安装到 `.pi/npm/`。数组内容应与进程实际启动时的 argv 完全一致。配置 `npmCommand` 后，Git 包的依赖安装会使用普通的 `install`，避免向包装命令或其他包管理器传入 npm 专用参数。

### 工具

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `defaultTools` | string[] | - | 初始启用的内置工具；省略时使用 Pi 的标准默认值 |

`defaultTools` 选择启动时启用的内置工具。扩展和 SDK 的自定义工具仍保持启用。可选内置工具包括 `read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find` 和 `ls`：

```json
{
  "defaultTools": ["bash", "edit", "write"]
}
```

Windows 上可以用 `powershell` 替代 `bash`，也可以同时启用两者：

```json
{
  "defaultTools": ["read", "powershell", "edit", "write"]
}
```

空数组表示不启用任何内置工具，但仍保留扩展和 SDK 自定义工具。`--tools` 会改用全部工具的严格允许列表，`--no-tools` 禁用全部工具，`--no-builtin-tools` 禁用内置默认工具，`--exclude-tools` 则过滤最终列表。项目级 `defaultTools` 数组会替换全局数组。

### 会话

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `sessionDir` | string | - | 会话文件的存储目录。支持绝对路径、相对路径和 `~`。 |

```json
{ "sessionDir": ".pi/sessions" }
```

多个来源同时指定会话目录时，优先级依次为 `--session-dir`、`PI_CODING_AGENT_SESSION_DIR`、settings.json 中的 `sessionDir`。

### 模型轮换

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `enabledModels` | string[] | - | Ctrl+P 轮换使用的模型模式（格式与 CLI 的 `--models` 参数相同） |

```json
{
  "enabledModels": ["claude-*", "gpt-4o", "gemini-2*"]
}
```

### Markdown

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `markdown.codeBlockIndent` | string | `"  "` | 代码块缩进 |
| `markdown.mermaid` | string | `"streaming"` | Mermaid 渲染模式：`"off"`、`"final"` 或 `"streaming"` |

### 资源

以下设置用于指定扩展、技能、提示词和主题的加载位置。

`~/.pi/agent/settings.json` 中的相对路径以 `~/.pi/agent` 为基准；`.pi/settings.json` 中的相对路径以 `.pi` 为基准。两者都支持绝对路径和 `~`。

| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `packages` | array | `[]` | 要加载资源的 npm/Git 包 |
| `extensions` | string[] | `[]` | 本地扩展文件或目录路径 |
| `skills` | string[] | `[]` | 本地技能文件或目录路径 |
| `prompts` | string[] | `[]` | 本地提示词模板文件或目录路径 |
| `themes` | string[] | `[]` | 本地主题文件或目录路径 |
| `enableSkillCommands` | boolean | `true` | 将技能注册为 `/skill:name` 命令 |

数组支持 glob 模式和排除项。使用 `!pattern` 排除匹配项；使用 `+path` 强制包含精确路径；使用 `-path` 强制排除精确路径。

#### packages

字符串形式会加载包内的全部资源：

```json
{
  "packages": ["pi-skills", "@org/my-extension"]
}
```

对象形式可以筛选要加载的资源：

```json
{
  "packages": [
    {
      "source": "pi-skills",
      "skills": ["brave-search", "transcribe"],
      "extensions": []
    }
  ]
}
```

包管理细节参阅 [Pi 包](packages.zh-CN.md)。

## 示例

```json
{
  "defaultProvider": "anthropic",
  "defaultModel": "claude-sonnet-4-20250514",
  "defaultThinkingLevel": "medium",
  "modelThinkingLevels": {
    "anthropic/claude-sonnet-4-20250514": "high"
  },
  "theme": "dark",
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  },
  "retry": {
    "enabled": true,
    "maxRetries": 3
  },
  "enabledModels": ["claude-*", "gpt-4o"],
  "warnings": {
    "anthropicExtraUsage": true
  },
  "packages": ["pi-skills"]
}
```

## 项目覆盖

项目设置（`.pi/settings.json`）会覆盖全局设置。嵌套对象采用合并方式：

```json
// ~/.pi/agent/settings.json (global)
{
  "theme": "dark",
  "compaction": { "enabled": true, "reserveTokens": 16384 }
}

// .pi/settings.json (project)
{
  "compaction": { "reserveTokens": 8192 }
}

// Result
{
  "theme": "dark",
  "compaction": { "enabled": true, "reserveTokens": 8192 }
}
```
