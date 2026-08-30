# 快捷键

所有快捷键都可以通过 `~/.pi/agent/keybindings.json` 自定义。每个操作可以绑定一个或多个按键。

配置文件使用带命名空间的快捷键 ID，与 Pi 内部，以及扩展作者在 `keyHint()` 和注入的 `keybindings` 管理器中使用的 ID 相同。

启动时，Pi 会自动将 `cursorUp`、`expandTools` 等旧版无命名空间 ID 迁移为新版 ID。

编辑 `keybindings.json` 后，在 Pi 中运行 `/reload` 即可应用更改，无需重启会话。

## 按键格式

格式为 `modifier+key`。修饰键包括 `ctrl`、`shift`、`alt`、`super`，可以组合使用；按键包括：

- **字母：** `a-z`
- **数字：** `0-9`
- **特殊键：** `escape`、`esc`、`enter`、`return`、`tab`、`space`、`backspace`、`delete`、`insert`、`clear`、`home`、`end`、`pageUp`、`pageDown`、`up`、`down`、`left`、`right`
- **功能键：** `f1`-`f12`
- **符号：** `` ` ``、`-`、`=`、`[`、`]`、`\`、`;`、`'`、`,`、`.`、`/`、`!`、`@`、`#`、`$`、`%`、`^`、`&`、`*`、`(`、`)`、`_`、`+`、`|`、`~`、`{`、`}`、`:`、`<`、`>`、`?`

修饰键组合示例：`ctrl+shift+x`、`alt+ctrl+x`、`ctrl+shift+alt+x`、`super+k`、`ctrl+super+k`、`ctrl+1`。

`super` 绑定要求终端能单独上报该修饰键，通常需要 Kitty 键盘协议。不支持该能力的终端中，这类绑定可能无效。

## 所有操作

### TUI 编辑器光标移动

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.editor.cursorUp` | `up` | 光标上移；位于顶部时浏览更早的历史记录 |
| `tui.editor.cursorDown` | `down` | 光标下移；位于底部时浏览更新的历史记录 |
| `tui.editor.historyPrevious` | *无* | 选择上一条提示词历史记录 |
| `tui.editor.historyNext` | *无* | 选择下一条提示词历史记录 |
| `tui.editor.cursorLeft` | `left`、`ctrl+b` | 光标左移 |
| `tui.editor.cursorRight` | `right`、`ctrl+f` | 光标右移 |
| `tui.editor.cursorWordLeft` | `alt+left`、`ctrl+left`、`alt+b` | 向左移动一个单词 |
| `tui.editor.cursorWordRight` | `alt+right`、`ctrl+right`、`alt+f` | 向右移动一个单词 |
| `tui.editor.cursorLineStart` | `home`、`ctrl+home`、`ctrl+a` | 移到行首 |
| `tui.editor.cursorLineEnd` | `end`、`ctrl+end`、`ctrl+e` | 移到行尾 |
| `tui.editor.jumpForward` | `ctrl+]` | 向前跳转到指定字符 |
| `tui.editor.jumpBackward` | `ctrl+alt+]` | 向后跳转到指定字符 |
| `tui.editor.pageUp` | `pageUp`、`ctrl+pageUp` | 向上翻页 |
| `tui.editor.pageDown` | `pageDown`、`ctrl+pageDown` | 向下翻页 |

专用历史记录操作无论光标位于多行提示词的何处，都会切换历史条目。主编辑器获得焦点时，显式历史绑定优先于应用操作；因此把 `tui.editor.historyPrevious` 绑定到 `ctrl+p` 会在该上下文覆盖模型轮换，但不会改变选择器中的 `Ctrl+P`。

### TUI 编辑器删除

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.editor.deleteCharBackward` | `backspace` | 向后删除字符 |
| `tui.editor.deleteCharForward` | `delete`、`ctrl+d` | 向前删除字符 |
| `tui.editor.deleteWordBackward` | `ctrl+w`、`alt+backspace` | 向后删除单词 |
| `tui.editor.deleteWordForward` | `alt+d`、`alt+delete` | 向前删除单词 |
| `tui.editor.deleteToLineStart` | `ctrl+u` | 删除到行首 |
| `tui.editor.deleteToLineEnd` | `ctrl+k` | 删除到行尾 |

### TUI 输入

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.input.newLine` | `shift+enter`、`ctrl+j` | 插入新行 |
| `tui.input.submit` | `enter` | 提交输入 |
| `tui.input.tab` | `tab` | Tab / 自动补全 |

### TUI Kill Ring（删除环）

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.editor.yank` | `ctrl+y` | 粘贴最近删除的文本 |
| `tui.editor.yankPop` | `alt+y` | 粘贴后在已删除文本之间轮换 |
| `tui.editor.undo` | `ctrl+-`（Windows 上为 `ctrl+z`；WSL 上为 `alt+z`） | 撤销上一次编辑 |

### TUI 剪贴板和选择

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.input.copy` | `ctrl+c` | 复制所选内容 |
| `tui.select.up` | `up` | 选择项上移 |
| `tui.select.down` | `down` | 选择项下移 |
| `tui.select.pageUp` | `pageUp` | 列表向上翻页 |
| `tui.select.pageDown` | `pageDown` | 列表向下翻页 |
| `tui.select.confirm` | `enter` | 确认选择 |
| `tui.select.cancel` | `escape`、`ctrl+c` | 取消选择 |

### TUI 全屏视口

这些操作在交互模式使用 `--tui-mode fullscreen` 时生效，并作用于主要的对话记录滚动区域。触控板双指滚动和鼠标滚轮会滚动指针下方的区域；指针位于固定的编辑器、状态栏或页脚停靠区时，则回退为滚动对话记录。单击 OSC 8 超链接会通过默认处理程序打开链接；按住鼠标主键拖动可选择文本并复制到剪贴板，在对话记录顶部或底部边缘按住时还会自动滚动到屏幕外内容。终端特定的鼠标和触控板行为参阅[终端配置](terminal-setup.zh-CN.md)。

全屏对话记录绑定优先于编辑器绑定。因此，全屏模式中默认的无修饰导航键控制对话记录，其 `ctrl` 变体仍控制编辑器；全屏模式之外，两种变体都控制编辑器。

| 按键 | 普通模式 | 全屏模式 |
|-----|--------------|-----------------|
| `home`、`end` | 编辑器 | 对话记录 |
| `ctrl+home`、`ctrl+end` | 编辑器 | 编辑器 |
| `pageUp`、`pageDown` | 编辑器 | 对话记录 |
| `ctrl+pageUp`、`ctrl+pageDown` | 编辑器 | 编辑器 |

仍可通过普通操作绑定配置这套路由。例如，`"tui.altScreen.pageUp": "ctrl+pageUp"` 会让全屏模式中的 `pageUp` 控制编辑器、`ctrl+pageUp` 控制对话记录。绑定 `tui.altScreen.halfPageUp` 和 `tui.altScreen.halfPageDown` 可按半页移动；绑定 `tui.altScreen.lineUp` 和 `tui.altScreen.lineDown` 可逐行移动。把 `"tui.altScreen.pageUp"` 设为 `[]` 会完全禁用该对话记录快捷键。用户绑定会替换对应操作的默认值。

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `tui.altScreen.pageUp` | `pageUp` | 对话记录向上滚动一页 |
| `tui.altScreen.pageDown` | `pageDown` | 对话记录向下滚动一页 |
| `tui.altScreen.halfPageUp` | *无* | 对话记录向上滚动半页 |
| `tui.altScreen.halfPageDown` | *无* | 对话记录向下滚动半页 |
| `tui.altScreen.lineUp` | *无* | 对话记录向上滚动一行 |
| `tui.altScreen.lineDown` | *无* | 对话记录向下滚动一行 |
| `tui.altScreen.previousPrompt` | `ctrl+shift+up`；Windows 和 WSL 另有 `ctrl+up` | 跳到上一条带标记的消息 |
| `tui.altScreen.nextPrompt` | `ctrl+shift+down`；Windows 和 WSL 另有 `ctrl+down` | 跳到下一条带标记的消息 |
| `tui.altScreen.search` | `ctrl+shift+f`（Windows 和 WSL 上为 `ctrl+f`） | 搜索已渲染的对话记录 |
| `tui.altScreen.searchNext` | `enter`、`ctrl+g` | 搜索时选择下一个匹配项 |
| `tui.altScreen.searchPrevious` | `shift+enter`、`ctrl+shift+g` | 搜索时选择上一个匹配项 |
| `tui.altScreen.searchClose` | `escape` | 关闭对话记录搜索 |
| `tui.altScreen.top` | `home` | 滚动到对话记录开头 |
| `tui.altScreen.bottom` | `end` | 滚动到对话记录末尾并跟随新输出 |

### 应用

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.interrupt` | `escape` | 取消/中止 |
| `app.clear` | `ctrl+c` | 第一次清空编辑器，第二次退出 |
| `app.exit` | `ctrl+d` | 编辑器为空时退出 |
| `app.suspend` | `ctrl+z`（Windows 上无默认值） | 挂起到后台 |
| `app.editor.external` | `ctrl+g` | 在外部编辑器中打开（依次使用 `externalEditor`、`$VISUAL`、`$EDITOR`、Windows 上的 Notepad，或其他平台的 `nano`） |
| `app.clipboard.pasteImage` | `ctrl+v`（Windows 和 WSL 上为 `alt+v`） | 从剪贴板粘贴图片或文本 |

### 会话

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.session.new` | *无* | 开始新会话（`/new`） |
| `app.session.tree` | *无* | 打开会话树导航器（`/tree`） |
| `app.session.fork` | *无* | fork 当前会话（`/fork`） |
| `app.session.resume` | *无* | 打开会话恢复选择器（`/resume`） |
| `app.session.togglePath` | `ctrl+p` | 切换是否显示路径 |
| `app.session.toggleSort` | `ctrl+s` | 切换排序方式 |
| `app.session.toggleNamedFilter` | `ctrl+n` | 切换仅显示已命名会话 |
| `app.session.rename` | `ctrl+r` | 重命名会话 |
| `app.session.delete` | `ctrl+d` | 删除会话 |
| `app.session.deleteNoninvasive` | `ctrl+backspace` | 查询为空时删除会话 |

### 模型与推理

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.model.select` | `ctrl+l` | 打开模型选择器 |
| `app.model.cycleForward` | `ctrl+p` | 切换到下一个模型 |
| `app.model.cycleBackward` | `shift+ctrl+p`（Windows 和 WSL 上为 `alt+p`） | 切换到上一个模型 |
| `app.thinking.cycle` | `shift+tab` | 轮换推理级别 |
| `app.thinking.toggle` | `ctrl+t` | 折叠或展开推理块 |

### 显示与消息队列

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.tools.expand` | `ctrl+o` | 折叠或展开工具输出 |
| `app.message.copy` | `ctrl+x` | 在 `/tree` 中复制所选消息；其他情况下复制最后一条助手消息，或在关闭 `fullscreenCopyOnSelect` 时复制当前全屏文本选择 |
| `app.message.followUp` | `alt+enter`（Windows 和 WSL 上为 `ctrl+q`） | 将后续消息加入队列 |
| `app.message.dequeue` | `alt+up`（Windows 和 WSL 上为 `alt+q`） | 将队列中的消息恢复到编辑器 |

### 会话树导航

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.tree.foldOrUp` | `ctrl+left`、`alt+left` | 折叠当前分支片段，或跳转到上一个片段起点 |
| `app.tree.unfoldOrDown` | `ctrl+right`、`alt+right` | 展开当前分支片段，或跳转到下一个片段起点或分支末尾 |
| `app.tree.editLabel` | `shift+l` | 编辑所选会话树节点的标签 |
| `app.tree.toggleLabelTimestamp` | `shift+t` | 切换是否显示会话树标签时间戳 |
| `app.tree.filter.default` | `ctrl+d` | 将会话树筛选设为默认视图 |
| `app.tree.filter.noTools` | `ctrl+t` | 切换隐藏工具结果的筛选模式 |
| `app.tree.filter.userOnly` | `ctrl+u` | 切换仅显示用户消息的筛选模式 |
| `app.tree.filter.labeledOnly` | `ctrl+l` | 切换仅显示带标签条目的筛选模式 |
| `app.tree.filter.all` | `ctrl+a` | 切换显示全部条目的筛选模式 |
| `app.tree.filter.cycleForward` | `ctrl+o` | 向前轮换会话树筛选模式 |
| `app.tree.filter.cycleBackward` | `shift+ctrl+o` | 向后轮换会话树筛选模式 |

### 限定模型选择器

用于通过 `/scoped-models` 打开的限定模型选择器。

| 快捷键 ID | 默认按键 | 说明 |
|--------|---------|-------------|
| `app.models.save` | `ctrl+s` | 将当前模型选择保存到设置 |
| `app.models.enableAll` | `ctrl+a` | 启用所有模型（或当前搜索匹配的所有模型） |
| `app.models.clearAll` | `ctrl+x` | 清除所有模型（或当前搜索匹配的所有模型） |
| `app.models.toggleProvider` | `ctrl+p` | 切换当前提供商下的所有模型 |
| `app.models.reorderUp` | `alt+up` | 将所选模型在轮换顺序中上移 |
| `app.models.reorderDown` | `alt+down` | 将所选模型在轮换顺序中下移 |

## 自定义配置

创建 `~/.pi/agent/keybindings.json`：

```json
{
  "tui.editor.historyPrevious": "ctrl+p",
  "tui.editor.historyNext": "ctrl+n",
  "tui.editor.deleteWordBackward": ["ctrl+w", "alt+backspace"]
}
```

每个操作可以使用单个按键，也可以使用按键数组。用户配置会覆盖默认值。

原生 Windows 不支持 Unix 作业控制，因此 `app.suspend` 没有默认绑定。即使手动绑定，Pi 也只会显示状态消息，而不会挂起进程。在 WSL 中，普通 Linux 的 `ctrl+z`/`fg` 行为仍然有效。

### Emacs 示例

```json
{
  "tui.editor.historyPrevious": "ctrl+p",
  "tui.editor.historyNext": "ctrl+n",
  "tui.editor.cursorLeft": ["left", "ctrl+b"],
  "tui.editor.cursorRight": ["right", "ctrl+f"],
  "tui.editor.cursorWordLeft": ["alt+left", "alt+b"],
  "tui.editor.cursorWordRight": ["alt+right", "alt+f"],
  "tui.editor.deleteCharForward": ["delete", "ctrl+d"],
  "tui.editor.deleteCharBackward": ["backspace", "ctrl+h"],
  "tui.input.newLine": ["shift+enter", "ctrl+j"]
}
```

### Vim 示例

```json
{
  "tui.editor.cursorUp": ["up", "alt+k"],
  "tui.editor.cursorDown": ["down", "alt+j"],
  "tui.editor.cursorLeft": ["left", "alt+h"],
  "tui.editor.cursorRight": ["right", "alt+l"],
  "tui.editor.cursorWordLeft": ["alt+left", "alt+b"],
  "tui.editor.cursorWordRight": ["alt+right", "alt+w"]
}
```
