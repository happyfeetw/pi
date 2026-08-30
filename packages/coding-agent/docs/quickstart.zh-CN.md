# 快速入门

本页将带你完成安装，并开始第一次真正有用的 Pi 会话。

## 安装

Pi 以 npm 包的形式发布：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

`--ignore-scripts` 会在安装期间禁用依赖包的生命周期脚本。Pi 通过 npm 正常安装时不需要执行安装脚本。

### 卸载

请使用安装 Pi 时所用的包管理器卸载。curl 安装脚本会在全局通过 npm 安装，因此通过 curl 或 npm 安装的版本都使用 npm 卸载：

```bash
# curl installer or npm install -g
npm uninstall -g @earendil-works/pi-coding-agent

# pnpm
pnpm remove -g @earendil-works/pi-coding-agent

# Yarn
yarn global remove @earendil-works/pi-coding-agent

# Bun
bun uninstall -g @earendil-works/pi-coding-agent
```

卸载 Pi 不会删除 `~/.pi/agent/` 中的设置、凭据、会话和已安装的 Pi 包。

然后进入希望 Pi 处理的项目目录并启动：

```bash
cd /path/to/project
pi
```

## 认证

Pi 可以通过 `/login` 使用订阅制提供商，也可以通过环境变量或认证文件使用 API 密钥提供商。

### 方式一：登录订阅账号

启动 Pi 后运行：

```text
/login
```

然后选择提供商。内置订阅登录支持 Claude Pro/Max、ChatGPT Plus/Pro（Codex）和 GitHub Copilot。

### 方式二：使用 API 密钥

启动 Pi 前设置 API 密钥：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

也可以运行 `/login`，选择 API 密钥提供商，将密钥保存到 `~/.pi/agent/auth.json`。

所有支持的提供商、环境变量和云提供商配置请参阅[提供商](providers.zh-CN.md)。

## 第一次会话

Pi 启动后，输入请求并按 Enter：

```text
Summarize this repository and tell me how to run its checks.
```

Pi 默认向模型提供四个工具：

- `read`——读取文件
- `write`——创建或覆盖文件
- `edit`——以补丁方式修改文件
- `bash`——运行 shell 命令

工具选项中还提供了其他内置只读工具（`grep`、`find`、`ls`）。Pi 在当前工作目录中运行，并且可以修改其中的文件。如果希望方便地回退，请使用 Git 或其他检查点机制。

## 为 Pi 提供项目说明

Pi 启动时会加载上下文文件。可以在项目中添加 `AGENTS.md`，告诉它应该如何工作：

```markdown
# Project Instructions

- Run `npm run check` after code changes.
- Do not run production migrations locally.
- Keep responses concise.
```

Pi 会加载：

- `~/.pi/agent/AGENTS.md` 中的全局说明
- 上级目录和当前目录中的 `AGENTS.md` 或 `CLAUDE.md`

如果某个目录包含 `AGENTS.override.md`，Pi 会加载它，而不是同目录下的 `AGENTS.md` 或 `CLAUDE.md`。

修改上下文文件后，请重启 Pi 或运行 `/reload`。

## 常用操作

### 引用文件

在编辑器中输入 `@` 可模糊搜索文件，也可以通过命令行传入文件：

```bash
pi @README.md "Summarize this"
pi @src/app.ts @src/app.test.ts "Review these together"
```

可以用 Ctrl+V（Windows 上为 Alt+V）粘贴图片或文本；在支持的终端中，也可以直接拖入图片。

### 运行 Shell 命令

在交互模式中输入：

```text
!npm run lint
```

命令输出会发送给模型。使用 `!!command` 可以执行命令，但不把输出加入模型上下文。

### 切换模型

使用 `/model` 或 Ctrl+L 为当前会话选择模型；在模型选择器中按 Ctrl+S，可把高亮模型保存为启动默认值。使用 `/thinking` 为当前会话选择思考级别；在该选择器中按 Ctrl+S，可保存启动时的默认思考级别。使用 Shift+Tab 轮换思考级别，使用 Ctrl+P / Shift+Ctrl+P 在限定范围内的模型之间切换。

### 稍后继续

会话会自动保存：

```bash
pi -c                  # Continue most recent session
pi -r                  # Browse previous sessions
pi --name "my task"    # Set session display name at startup
pi --session <path|id> # Open a specific session
```

在 Pi 内部，可以使用 `/resume`、`/new`、`/tree`、`/fork` 和 `/clone` 管理会话。

### 非交互模式

执行一次性提示词：

```bash
pi -p "Summarize this codebase"
cat README.md | pi -p "Summarize this text"
pi -p @screenshot.png "What's in this image?"
```

使用 `--mode json` 输出 JSON 事件，使用 `--mode rpc` 进行进程集成。

## 后续阅读

- [使用 Pi](usage.zh-CN.md)——交互模式、斜杠命令、会话、上下文文件和 CLI 参考。
- [提供商](providers.zh-CN.md)——认证与模型配置。
- [设置](settings.zh-CN.md)——全局配置和项目配置。
- [快捷键](keybindings.zh-CN.md)——快捷操作和自定义设置。
- [Pi 包](packages.zh-CN.md)——安装共享的扩展、技能、提示词和主题。

平台相关说明：[Windows](windows.zh-CN.md)、[Termux](termux.zh-CN.md)、[tmux](tmux.zh-CN.md)、[终端配置](terminal-setup.zh-CN.md)、[Shell 别名](shell-aliases.zh-CN.md)。
