# 环境变量

Pi 通过以下三种方式使用环境变量：

- 使用 `PI_OFFLINE` 等变量配置 Pi 进程。
- Pi 设置进程标记，让子进程识别由哪个智能体启动了自己。
- 可由 LLM 调用的 Shell 工具在执行命令时，会收到一组描述当前会话的 `PI_*` 变量。

提供商 API 密钥相关的变量另见[提供商](providers.zh-CN.md#环境变量或认证文件)。

## 进程标记

CLI 和 RPC 入口会设置两个进程标记：

- `AI_AGENT=pi` 是通用标记，让工具识别启动当前进程的智能体是 Pi。
- `PI_CODING_AGENT=true` 是 Pi 专用标记，让子进程判断自己是否运行在 Pi 内部。

子进程会继承这两个标记。它们不区分具体会话；通过 SDK 嵌入 Pi 时，也不会自动设置。

## Shell 工具的会话环境

`bash` 和 `powershell` 工具执行的命令会收到 Pi 当前的会话状态：

| 变量 | 说明 |
|----------|-------------|
| `PI_SESSION_ID` | 当前会话 ID |
| `PI_SESSION_FILE` | 当前会话 JSONL 文件的绝对路径；临时会话中不设置 |
| `PI_PROVIDER` | 当前选中的模型提供商 |
| `PI_MODEL` | 当前选中的模型 ID |
| `PI_REASONING_LEVEL` | 当前实际使用的推理级别：`off`、`minimal`、`low`、`medium`、`high`、`xhigh` 或 `max` |

每条命令启动时，Pi 都会重新确定这些变量的值。因此，切换模型或调整推理级别后，无需重启 Pi，下一条 Shell 命令就会获得新值。`PI_PROVIDER` 和 `PI_MODEL` 标识的是 Pi 中选定的模型，而不是路由器在内部可能改选的另一个上游模型。

如果需要确认当前运行的是哪个模型或提供商，应检查这些变量，不要根据系统提示词推断：

```bash
printf '%s/%s\n' "$PI_PROVIDER" "$PI_MODEL"
printf 'reasoning=%s session=%s\n' "$PI_REASONING_LEVEL" "$PI_SESSION_ID"
```

持久化会话可以直接检查会话文件：

```bash
if [ -n "$PI_SESSION_FILE" ]; then
  tail -n 1 "$PI_SESSION_FILE"
fi
```

这些变量只会注入可由 LLM 调用的 `bash` 和 `powershell` 工具，不会注入用户直接输入的 `!` 或 `!!` 命令。

### 自定义 Shell 工具

使用 `createBashTool()` 或 `createPowerShellTool()` 创建的工具注册到 Pi 后，默认会公开会话环境。注入发生在 `spawnHook` 之前，因此钩子可以通过 `ctx.env` 获取这些变量：

```typescript
const powershellTool = createPowerShellTool(cwd, {
  spawnHook: (ctx) => ({
    ...ctx,
    env: { ...ctx.env, CI: "1" },
  }),
});
```

可以单独关闭会话元数据注入，不影响 spawn 钩子：

```typescript
const bashTool = createBashTool(cwd, {
  exposeSessionEnvironment: false,
  spawnHook: (ctx) => ctx,
});
```

关闭后，Pi 还会移除从父进程继承的这些变量，避免嵌套运行的 Pi 进程暴露已经过期的父会话元数据。

## Pi 进程配置

以下变量由 Pi 本身读取：

| 变量 | 说明 |
|----------|-------------|
| `PI_CODING_AGENT_DIR` | 覆盖配置目录；默认为 `~/.pi/agent` |
| `PI_CODING_AGENT_SESSION_DIR` | 覆盖会话存储目录；会被 `--session-dir` 覆盖 |
| `PI_PACKAGE_DIR` | 覆盖包目录，适用于 Nix/Guix 存储路径等场景 |
| `PI_OFFLINE` | 禁用启动时的网络操作，包括更新检查、包更新和安装/更新遥测 |
| `PI_SKIP_VERSION_CHECK` | 禁用向 `pi.dev` 请求最新版本 |
| `PI_TELEMETRY` | 覆盖安装/更新遥测和提供商归因请求头：`1`/`true`/`yes` 或 `0`/`false`/`no` |
| `PI_CACHE_RETENTION` | 设为 `long`，在提供商支持时延长提示词缓存保留时间 |
| `PI_SHARE_VIEWER_URL` | 覆盖 `/share` 使用的基础 URL |
| `PI_HARDWARE_CURSOR` | 设为 `1` 以显示硬件光标；参阅[终端配置](terminal-setup.zh-CN.md) |
| `PI_HYPERLINKS` | 用 `1`、`0` 或 `auto` 覆盖 OSC 8 超链接能力检测 |
| `PI_IMAGE_PROTOCOL` | 用 `kitty`、`iterm2`、`none` 或 `auto` 覆盖内联图片协议检测 |
| `PI_TRUE_COLOR` | 用 `1`、`0` 或 `auto` 覆盖真彩色能力检测 |
| `PI_TUI_ESC_TIMEOUT` | 单独收到 ESC 后等待多少毫秒再将其视为 Escape；SSH 下默认 `100`，其他情况默认 `10`。如果 Alt 组合键被误判为 Escape，可适当增大 |
| `VISUAL`、`EDITOR` | 未设置 `externalEditor` 时使用的外部编辑器后备选项 |
| `HTTP_PROXY`、`HTTPS_PROXY` | 代理出站 HTTP 请求 |

`ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 等提供商凭据以及云提供商配置，详见[提供商](providers.zh-CN.md#环境变量或认证文件)。
