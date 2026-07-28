# 会话

Pi 将对话保存为会话，便于继续工作、从较早的对话轮次创建分支，以及重新查看以前走过的路径。

## 会话存储

会话自动保存到 `~/.pi/agent/sessions/`，并按工作目录组织。每个会话都是具有树形结构的 JSONL 文件。

```bash
pi -c                  # Continue most recent session
pi -r                  # Browse and select from past sessions
pi --no-session        # Ephemeral mode; do not save
pi --name "my task"    # Set session display name at startup
pi --session <path|id> # Use a specific session file or partial session ID
pi --fork <path|id>    # Fork a session file or partial session ID into a new session
```

在交互模式中使用 `/session`，可查看当前会话文件、会话 ID、消息数、token 数和费用。

JSONL 文件格式和 SessionManager API 详见[会话格式](session-format.zh-CN.md)。

## 会话命令

| 命令 | 说明 |
|---------|-------------|
| `/resume` | 浏览并选择以往会话 |
| `/new` | 开始新会话 |
| `/name <name>` | 设置当前会话的显示名称 |
| `/session` | 显示会话信息 |
| `/tree` | 在当前会话树中导航 |
| `/fork` | 从较早的一条用户消息创建新会话 |
| `/clone` | 将当前活动分支复制为新会话 |
| `/compact [prompt]` | 对较早的上下文生成摘要；参阅[上下文压缩](compaction.zh-CN.md) |
| `/export [file]` | 将会话导出为 HTML |
| `/share` | 上传为私有 GitHub gist，并生成可分享的 HTML 链接 |

## 恢复和删除会话

`/resume` 会打开当前项目的交互式会话选择器。`pi -r` 会在启动时打开同一个选择器。

在选择器中可以：

- 直接输入文字搜索
- 用 Ctrl+P 切换是否显示路径
- 用 Ctrl+S 切换排序方式
- 用 Ctrl+N 只筛选已命名会话
- 用 Ctrl+R 重命名
- 用 Ctrl+D 删除，然后确认

如果系统中存在 `trash` CLI，Pi 会优先用它删除会话，避免永久移除文件。

## 命名会话

使用 `/name <name>` 设置易读的会话名称：

```text
/name Refactor auth module
```

启动时可通过 `--name` 或 `-n` 设置名称：

```bash
pi --name "Refactor auth module"
pi --name "CI audit" -p "Review this build failure"
```

已命名的会话更容易在 `/resume` 和 `pi -r` 中找到。

## 使用 `/tree` 创建分支

会话以树形结构存储。每个条目都有 `id` 和 `parentId`，当前所在位置就是活动叶节点。`/tree` 允许跳转到任意较早的节点并从那里继续，无需创建新文件。

<p align="center"><img src="images/tree-view.png" alt="会话树视图" width="600"></p>

示例结构：

```text
├─ user: "Hello, can you help..."
│  └─ assistant: "Of course! I can..."
│     ├─ user: "Let's try approach A..."
│     │  └─ assistant: "For approach A..."
│     │     └─ user: "That worked..."  ← active
│     └─ user: "Actually, approach B..."
│        └─ assistant: "For approach B..."
```

### 会话树操作

| 按键 | 操作 |
|-----|--------|
| ↑/↓ | 在可见条目间移动 |
| ←/→ | 向上/向下翻页 |
| Ctrl+←/Ctrl+→ 或 Alt+←/Alt+→ | 折叠/展开，或在分支片段之间跳转 |
| Shift+L | 为所选条目设置或清除标签 |
| Shift+T | 切换是否显示标签时间戳 |
| Enter | 选择条目 |
| Escape/Ctrl+C | 取消 |
| Ctrl+O | 轮换筛选模式 |

筛选模式包括：默认、不显示工具、仅用户消息、仅带标签条目，以及全部。可通过[设置](settings.zh-CN.md)中的 `treeFilterMode` 配置默认模式。

### 选择后的行为

选择用户消息或自定义消息时：

1. 将叶节点移动到所选消息的父节点。
2. 把所选消息文本放入编辑器。
3. 允许编辑并重新提交，从而创建新分支。

选择助手消息、工具、上下文压缩或其他非用户条目时：

1. 将叶节点移动到该条目。
2. 保持编辑器为空。
3. 允许从该位置继续。

选择根用户消息时，会将叶节点重置为空对话，并把原始提示词放入编辑器。

## `/tree`、`/fork` 与 `/clone`

| 功能 | `/tree` | `/fork` | `/clone` |
|---------|---------|---------|----------|
| 输出 | 同一个会话文件 | 新会话文件 | 新会话文件 |
| 视图 | 完整会话树 | 用户消息选择器 | 当前活动分支 |
| 常见用途 | 在原会话中探索不同方案 | 从较早的提示词开始新会话 | 继续之前复制当前工作 |
| 摘要 | 可选的分支摘要 | 无 | 无 |

希望将多个方案保留在一起时使用 `/tree`；希望生成独立会话文件时使用 `/fork` 或 `/clone`。

## 分支摘要

通过 `/tree` 从一个分支切换到另一个分支时，Pi 可以对离开的分支生成摘要，并将摘要附加到新位置。这样既能保留原路径的重要上下文，也不必重放整条分支。

出现提示时，可选择：

1. 不生成摘要
2. 使用默认提示词生成摘要
3. 使用自定义关注点生成摘要

分支摘要的内部机制和扩展钩子详见[上下文压缩](compaction.zh-CN.md)。

## 会话格式

会话文件采用 JSONL 格式，包含消息条目、模型变更、推理级别变更、标签、上下文压缩、分支摘要和扩展条目。

解析器、扩展、SDK 用法和完整 SessionManager API 请参阅[会话格式](session-format.zh-CN.md)。
