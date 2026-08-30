# 使用 Pi

本页汇总快速入门没有展开的日常使用细节。

## 交互模式

<p align="center"><img src="images/interactive-mode.png" alt="交互模式" width="600"></p>

界面分为四个主要区域：

- **启动页头**——快捷键、已加载的上下文文件、提示词模板、技能和扩展
- **消息区**——用户消息、助手响应、工具调用、工具结果、通知、错误和扩展 UI
- **编辑器**——输入内容的区域；边框颜色表示当前推理级别
- **页脚**——工作目录、会话名称、token/缓存用量、费用、上下文用量和当前模型。合计数据包括助手响应、工具报告的用量和摘要生成用量。

`/settings` 等内置 UI 或自定义扩展 UI 可以暂时替换编辑器。

### 编辑器功能

| 功能 | 操作方式 |
|---------|-----|
| 引用文件 | 输入 `@` 模糊搜索项目文件 |
| 路径补全 | 按 Tab 补全路径 |
| 多行输入 | Shift+Enter；Windows Terminal 中也可使用 Ctrl+Enter |
| 复制响应 | Ctrl+X 在 `/tree` 中复制所选消息；其他情况下复制最后一条助手消息，或在关闭 `fullscreenCopyOnSelect` 时复制当前全屏文本选择 |
| 图片 | 使用 Ctrl+V（Windows 上为 Alt+V）粘贴，或拖入终端 |
| Shell 命令 | `!command` 执行命令，并把输出发送给模型 |
| 隐藏 Shell 命令 | `!!command` 执行命令，但不把输出发送给模型 |
| 外部编辑器 | Ctrl+G 依次尝试 `externalEditor`、`$VISUAL`、`$EDITOR`、Windows 上的 Notepad，或其他平台的 `nano` |

全部快捷键和自定义方式参阅[快捷键](keybindings.zh-CN.md)。

## 斜杠命令

在编辑器中输入 `/` 可打开命令补全。扩展可以注册自定义命令；技能通过 `/skill:name` 调用；提示词模板通过 `/templatename` 展开。

| 命令 | 说明 |
|---------|-------------|
| `/login`、`/logout` | 管理 OAuth 或 API 密钥凭据 |
| [`/llama`](llama-cpp.zh-CN.md) | 下载、加载和卸载 llama.cpp 路由器模型 |
| `/model` | 切换模型；在选择器中按 Ctrl+S 保存启动默认值 |
| `/thinking` | 切换思考级别；在选择器中按 Ctrl+S 保存启动默认值 |
| `/scoped-models` | 启用/禁用 Ctrl+P 轮换范围内的模型 |
| `/settings` | 设置主题、消息投递、传输方式和其他偏好 |
| `/resume` | 从以往会话中选择 |
| `/new` | 开始新会话 |
| `/name <name>` | 设置会话显示名称 |
| `/session` | 显示会话文件、ID、消息数、token 和费用 |
| `/tree` | 跳转到会话中的任意位置并从那里继续 |
| `/trust` | 保存项目信任决定，供后续会话使用 |
| `/fork` | 从较早的用户消息创建新会话 |
| `/clone` | 将当前活动分支复制为新会话 |
| `/compact [prompt]` | 手动压缩上下文，可附加自定义说明 |
| `/copy` | 将最后一条助手消息复制到剪贴板 |
| `/export [file]` | 将会话导出为 HTML 或 JSONL |
| `/import <file>` | 从 JSONL 文件导入并继续会话 |
| `/share` | 上传为私有 GitHub gist，并生成可分享的 HTML 链接 |
| `/reload` | 重新加载快捷键、扩展、技能、提示词、主题和上下文文件 |
| `/hotkeys` | 显示所有快捷键 |
| `/changelog` | 显示版本历史 |
| `/quit` | 退出 Pi |

## 消息队列

智能体仍在工作时，也可以继续提交消息：

- **Enter** 将消息加入引导队列；当前助手轮次执行完工具调用后投递。
- **Alt+Enter** 将消息加入后续队列；智能体完成全部工作后投递。
- **Escape** 中止当前工作，并把队列中的消息恢复到编辑器。
- **Alt+Up** 将队列中的消息取回编辑器。

Windows Terminal 默认将 Alt+Enter 用于全屏。如果希望 Pi 收到该快捷键，请按照[终端配置](terminal-setup.zh-CN.md)重新映射。

通过[设置](settings.zh-CN.md)中的 `steeringMode` 和 `followUpMode` 配置投递方式。

## 会话

会话自动保存到 `~/.pi/agent/sessions/`，并按工作目录组织。

```bash
pi -c                  # Continue most recent session
pi -r                  # Browse and select a session
pi --no-session        # Ephemeral mode; do not save
pi --name "my task"    # Set session display name at startup
pi --session <path|id> # Use a specific session file or session ID
pi --fork <path|id>    # Fork a session into a new session file
```

常用会话命令：

- `/session` 显示当前会话文件和 ID。
- `/tree` 在文件内的会话树中导航，并可为离开的分支生成摘要。
- `/fork` 从较早的用户消息创建新会话。
- `/clone` 将当前活动分支复制为新会话文件。
- `/compact` 对较早的消息生成摘要，释放上下文空间。

详情参阅[会话](sessions.zh-CN.md)和[上下文压缩](compaction.zh-CN.md)。

## 上下文文件

Pi 启动时从以下位置加载 `AGENTS.md` 或 `CLAUDE.md`：

- `~/.pi/agent/AGENTS.md` 中的全局说明
- 从当前工作目录逐级向上的上级目录
- 当前目录

如果某个目录包含 `AGENTS.override.md`，Pi 会加载它，而不是该目录中的 `AGENTS.md` 或 `CLAUDE.md`。其他目录的上下文文件仍会照常分层叠加。

上下文文件适合记录项目约定、命令、安全规则和偏好。使用 `--no-context-files` 或 `-nc` 可禁用加载。

### 系统提示词文件

使用以下文件替换默认系统提示词：

- 项目级 `.pi/SYSTEM.md`
- 全局 `~/.pi/agent/SYSTEM.md`

如果要在默认提示词后追加内容而不是替换，可在对应位置使用 `APPEND_SYSTEM.md`。

### 项目信任

交互模式启动时，如果项目目录包含项目级设置、资源或项目 `.agents/skills`，且 `~/.pi/agent/trust.json` 中没有针对当前目录或上级目录的已保存决定，Pi 会询问是否信任该项目。信任后，Pi 可以加载 `.pi/settings.json` 和 `.pi` 资源、安装缺失的项目包并执行项目扩展。

作出信任决定之前，Pi 只加载上下文文件、用户级/全局扩展和 CLI `-e` 扩展，以便它们处理 `project_trust` 事件。项目本地扩展、由项目包管理的扩展和项目设置，只会在项目获得信任后加载。切换到另一个 cwd 的会话，而该 cwd 在当前进程中尚未完成信任判定时，也遵循这套规则。

非交互模式（`-p`、`--mode json` 和 `--mode rpc`）不会显示信任提示。如果没有适用的已保存决定，则使用全局设置中的 `defaultProjectTrust`：`ask`（默认）和 `never` 都会忽略项目资源，`always` 则信任它们。使用 `--approve`/`-a` 或 `--no-approve`/`-na` 可覆盖单次运行的决定。

如果没有扩展或已保存决定可用，则由 `defaultProjectTrust` 决定后备行为。可以在 `~/.pi/agent/settings.json` 中将它设为 `"ask"`、`"always"` 或 `"never"`，也可以通过 `/settings` 修改。

`pi config` 和包命令使用同一套项目信任流程，但 `pi update` 从不显示提示。可用 `--approve` 在单次命令中信任项目级设置，或用 `--no-approve` 忽略。

交互模式中使用 `/trust`，可为后续会话保存当前项目或其直接上级目录的信任决定。该命令只写入 `~/.pi/agent/trust.json`，不会重新加载当前会话；需要重启 Pi 才能生效。

## 导出和分享会话

使用 `/export [file]` 将会话写入 HTML 文件。

使用 `/share` 将会话上传为私有 GitHub gist，并生成可分享的 HTML 链接。

如果使用 Pi 参与开源工作，并希望为模型、提示词、工具和评估研究公开会话，可参阅 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)。它会把会话发布到 Hugging Face 数据集。

## CLI 参考

```bash
pi [options] [--] [@files...] [messages...]
```

### 包命令

```bash
pi install <source> [-l]     # Install package, -l for project-local
pi remove <source> [-l]      # Remove package
pi uninstall <source> [-l]   # Alias for remove
pi update [source|self|pi]   # Update pi only, or one package source
pi update --all              # Update pi and packages; reconcile pinned git refs
pi update --extensions       # Update packages only; reconcile pinned git refs
pi update --models           # Refresh model catalogs only
pi update --self             # Update pi only
pi update --extension <src>  # Update one package
pi list                      # List installed packages
pi config                    # Enable/disable package resources
```

这些命令管理 Pi 包；`pi update` 还可以更新 Pi CLI。卸载 Pi 本体参阅[快速入门](quickstart.zh-CN.md#卸载)。`pi config` 和项目包命令支持 `--approve`/`--no-approve`，用于在单次命令中信任或忽略项目级设置。`pi update` 从不显示项目信任提示。

包来源和安全说明参阅 [Pi 包](packages.zh-CN.md)。

### 模式

| 参数 | 说明 |
|------|-------------|
| 默认 | 交互模式 |
| `-p`、`--print` | 打印响应后退出 |
| `--mode json` | 将所有事件输出为 JSON Lines；参阅 [JSON 模式](json.zh-CN.md) |
| `--mode rpc` | 通过 stdin/stdout 使用 RPC 模式；参阅 [RPC 模式](rpc.zh-CN.md) |
| `--export <in> [out]` | 将会话导出为 HTML |

打印模式还会读取管道传入的 stdin，并将其合并到初始提示词：

```bash
cat README.md | pi -p "Summarize this text"
```

### 模型选项

| 选项 | 说明 |
|--------|-------------|
| `--provider <name>` | 提供商，例如 `anthropic`、`openai` 或 `google` |
| `--model <pattern>` | 模型模式或 ID；支持 `provider/id` 和可选的 `:<thinking>` |
| `--api-key <key>` | API 密钥，覆盖环境变量 |
| `--thinking <level>` | `off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max` |
| `--models <patterns>` | 用于 Ctrl+P 轮换、以逗号分隔的模型模式 |
| `--list-models [search]` | 列出可用模型 |

### 会话选项

| 选项 | 说明 |
|--------|-------------|
| `-c`、`--continue` | 继续最近的会话 |
| `-r`、`--resume` | 浏览并选择会话 |
| `--session <path\|id>` | 使用指定会话文件或部分 UUID |
| `--fork <path\|id>` | 将指定会话文件或部分 UUID fork 为新会话 |
| `--session-dir <dir>` | 自定义会话存储目录 |
| `--no-session` | 临时模式，不保存 |
| `--name <name>`、`-n <name>` | 启动时设置会话显示名称 |

### 工具选项

| 选项 | 说明 |
|--------|-------------|
| `--tools <list>`、`-t <list>` | 只允许指定的内置、扩展和自定义工具 |
| `--exclude-tools <list>`、`-xt <list>` | 禁用指定的内置、扩展和自定义工具 |
| `--no-builtin-tools`、`-nbt` | 禁用内置工具，但保留扩展/自定义工具 |
| `--no-tools`、`-nt` | 禁用全部工具 |

内置工具：`read`、`bash`、`powershell`（Windows）、`edit`、`write`、`grep`、`find`、`ls`。

### 资源选项

| 选项 | 说明 |
|--------|-------------|
| `-e`、`--extension <source>` | 从路径、npm 或 Git 加载扩展；可重复指定 |
| `--no-extensions` | 禁用扩展发现 |
| `--skill <path>` | 加载技能；可重复指定 |
| `--no-skills` | 禁用技能发现 |
| `--prompt-template <path>` | 加载提示词模板；可重复指定 |
| `--no-prompt-templates` | 禁用提示词模板发现 |
| `--theme <path>` | 加载主题；可重复指定 |
| `--no-themes` | 禁用主题发现 |
| `--no-context-files`、`-nc` | 禁用 `AGENTS.md` 和 `CLAUDE.md` 发现 |

将 `--no-*` 与显式参数组合，可忽略设置，只加载确实需要的内容。例如：

```bash
pi --no-extensions -e ./my-extension.ts
```

### 其他选项

| 选项 | 说明 |
|--------|-------------|
| `--system-prompt <text>` | 替换默认提示词；上下文文件和技能仍会追加 |
| `--append-system-prompt <text>` | 追加到系统提示词 |
| `--tui-mode <mode>` | TUI 模式：`regular`（默认）或实验性的 `fullscreen` |
| `--use-theme <name[/name]>` | 设置本次运行的初始交互主题，不修改已保存设置 |
| `--verbose` | 强制显示详细启动信息 |
| `-a`、`--approve` | 本次运行信任项目本地文件 |
| `-na`、`--no-approve` | 本次运行忽略项目本地文件 |
| `--` | 停止解析选项；其余参数作为提示词或 `@file` 输入 |
| `-h`、`--help` | 显示帮助 |
| `-v`、`--version` | 显示版本 |

在 `fullscreen` 模式中，对话记录在终端视口内滚动，排队消息、工作状态、扩展挂件、编辑器和页脚固定在底部。鼠标或触控板会滚动指针下方的区域，键盘视口操作则始终可用。支持 Kitty 图形协议的终端（包括 Kitty 和 Ghostty）仍可显示内联图片。在 iTerm2 中，图片会显示为文本占位符，因为其内联图片协议无法在应用自行管理滚动时删除或裁剪已放置的图片。`regular` 模式使用主屏幕和终端自身的回滚历史，iTerm2 内联图片仍会正常显示。终端特定设置与规避方案参阅[终端配置](terminal-setup.zh-CN.md)。

在 `/settings` 中设置 **TUI mode**，可以立即在 `regular` 与 `fullscreen` 之间切换，并选择后续会话的默认值。**Fullscreen exit output** 决定退出全屏时打印最终对话记录，还是恢复此前屏幕且只打印会话恢复提示。

### 文件参数

在文件前添加 `@`，可将其包含在消息中：

```bash
pi @prompt.md "Answer this"
pi -p @screenshot.png "What's in this image?"
pi @code.ts @test.ts "Review these files"
```

### 示例

```bash
# Interactive with initial prompt
pi "List all .ts files in src/"

# Non-interactive
pi -p "Summarize this codebase"

# Prompt beginning with a dash
pi -p -- "- Summarize these points"

# Non-interactive with piped stdin
cat README.md | pi -p "Summarize this text"

# Named one-shot session
pi --name "release audit" -p "Audit this repository"

# Different model
pi --provider openai --model gpt-4o "Help me refactor"

# Model with provider prefix
pi --model openai/gpt-4o "Help me refactor"

# Model with thinking level shorthand
pi --model sonnet:high "Solve this complex problem"

# Limit model cycling
pi --models "claude-*,gpt-4o"

# Read-only mode
pi --tools read,grep,find,ls -p "Review the code"

# Disable one extension or built-in tool while keeping the rest available
pi --exclude-tools ask_question
```

## 设计原则

Pi 保持核心精简，把特定工作流所需的行为交给扩展、技能、提示词模板和包实现。

Pi 有意不内置 MCP（模型上下文协议）、子智能体、权限弹窗、计划模式、待办事项或后台 bash。你可以通过扩展或包自行构建、安装这些工作流，也可以使用容器和 tmux 等外部工具。

完整设计理由请阅读[博客文章](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)。
