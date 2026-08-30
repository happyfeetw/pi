# Windows 配置

Pi 在 Windows 上默认使用 Git Bash。Pi 会按以下顺序查找：

1. `~/.pi/agent/settings.json` 中配置的自定义路径
2. Git Bash（`C:\Program Files\Git\bin\bash.exe`）
3. PATH 中的 `bash.exe`（Cygwin、MSYS2、WSL）

对大多数用户来说，安装 [Git for Windows](https://git-scm.com/download/win) 即可满足要求。

## PowerShell 工具

可选的 `powershell` 工具会优先使用 `pwsh.exe`，找不到时再使用 Windows PowerShell。启动参数为 `-NoProfile -NonInteractive -ExecutionPolicy Bypass`；管理员强制配置的执行策略仍可能具有更高优先级。

可以通过 `defaultTools` 替换面向模型的 `bash` 工具：

```json
{
  "defaultTools": ["read", "powershell", "edit", "write"]
}
```

也可以同时启用两者，便于比较行为：

```json
{
  "defaultTools": ["read", "bash", "powershell", "edit", "write"]
}
```

编辑器中的 `!` 和 `!!` 命令仍使用 Bash。

## 自定义 Bash 路径

```json
{
  "shellPath": "C:\\cygwin64\\bin\\bash.exe"
}
```
