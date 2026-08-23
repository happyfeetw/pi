# 终端配置

Pi 使用 [Kitty 键盘协议](https://sw.kovidgoyal.net/kitty/keyboard-protocol/)可靠识别修饰键。多数现代终端都支持该协议，但有些终端需要额外配置。

## Kitty

无需配置即可使用。

## iTerm2

### 普通 TUI 模式

无需配置即可使用。

### 全屏 TUI 模式

Pi 会接管视口，因此 iTerm2 会发送鼠标滚轮事件，而不是滚动自身的回滚缓冲区。iTerm2 默认的触控板快速滚动行为可能丢失大部分加速滚动量，导致全屏模式比普通模式滚动慢得多。

如果快速滚动手势在全屏模式下一次只能移动约一行：

1. 打开 **iTerm2 → Settings → Advanced**。
2. 搜索 **Trackpad scrolls fast?**，并设为 **No**。

这是 iTerm2 全局生效的规避方案，也可能改变原生触控板滚动行为。底层问题记录在 [iTerm2 issue 9619](https://gitlab.com/gnachman/iterm2/-/work_items/9619)。

## Apple Terminal

条件允许时，Pi 会启用增强按键上报。如果 Terminal.app 仍将 `Shift+Enter` 作为普通 Return 发送，Pi 会利用 macOS 本地的修饰键后备机制，把这次 Return 识别为 `Shift+Enter`。

这一后备机制要求 Pi 与 Terminal.app 运行在同一台 Mac 上。通过远程 SSH 使用时，它无法检测本地键盘状态。

## Ghostty

在 Ghostty 配置中添加以下内容（macOS 路径为 `~/Library/Application Support/com.mitchellh.ghostty/config`，Linux 路径为 `~/.config/ghostty/config`）：

```
keybind = alt+backspace=text:\x1b\x7f
```

旧版 Claude Code 可能添加过以下 Ghostty 映射：

```
keybind = shift+enter=text:\n
```

该映射会发送原始换行字节。在 Pi 内部，它无法与 `Ctrl+J` 区分，因此 tmux 和 Pi 都不再能收到真正的 `shift+enter` 按键事件。

如果添加该映射只是为了使用 Claude Code 2.x 或更高版本，可以将其删除；但在 tmux 中使用 Claude Code 时仍需保留。

Pi 默认将 `Ctrl+J` 绑定为换行的别名，因此在 tmux 中，即使通过上述映射转发，`Shift+Enter` 仍能正常换行，无需额外配置 Pi。

### 全屏 TUI 模式

全屏模式下链接仍可点击，但 Pi 捕获鼠标输入时，Ghostty 不会显示悬停下划线或左下角 URL 预览。在 macOS 上按住 `Shift+Command`，或在 Linux 上按住 `Shift+Ctrl`，即可使用 Ghostty 的原生链接处理。

## WezTerm

WezTerm 通常可以通过 xterm modifyOtherKeys 直接支持 `Shift+Enter`。如果希望显式使用 Kitty 键盘协议，请创建 `~/.wezterm.lua`：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.enable_kitty_keyboard = true
return config
```

在 macOS 上，WezTerm 默认将 `Option+Enter` 绑定为全屏。若要用 `Option+Enter` 将消息加入 Pi 的后续队列，请添加以下按键覆盖：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.keys = {
  {
    key = 'Enter',
    mods = 'ALT',
    action = wezterm.action.SendString('\x1b[13;3u'),
  },
}
return config
```

如果已有 `config.keys` 表，只需将该条目加入其中。

在 WSL 中，WezTerm 可能需要显示硬件光标，才能正确定位输入法候选窗口。如果中日韩输入法的候选窗口不跟随文本光标，请在运行 Pi 前设置 `PI_HARDWARE_CURSOR=1`，或在设置中将 `showHardwareCursor` 设为 `true`。

## Alacritty

Alacritty 通常无需配置即可支持 `Shift+Enter`。在 macOS 上，`Option+Enter` 可能会被识别成普通 `Enter`。若要用 `Option+Enter` 将消息加入 Pi 的后续队列，请在 `~/.config/alacritty/alacritty.toml` 中添加：

```toml
[[keyboard.bindings]]
key = "Enter"
mods = "Alt"
chars = "\u001b[13;3u"
```

修改配置后请重启 Alacritty。

## VS Code（集成终端）

VS Code 1.109.5 及以上版本默认会在集成终端中启用 Kitty 键盘协议，因此 `Shift+Enter` 应当可以直接使用。

低于 1.109.5 的 VS Code 版本需要显式添加 `Shift+Enter` 终端快捷键。

`keybindings.json` 所在位置：

- macOS：`~/Library/Application Support/Code/User/keybindings.json`
- Linux：`~/.config/Code/User/keybindings.json`
- Windows：`%APPDATA%\\Code\\User\\keybindings.json`

在 `keybindings.json` 中添加：

```json
{
  "key": "shift+enter",
  "command": "workbench.action.terminal.sendSequence",
  "args": { "text": "\u001b[13;2u" },
  "when": "terminalFocus"
}
```

## Windows Terminal

在 `settings.json` 中添加以下内容，将 Pi 使用的带修饰键 Enter 转发给应用程序。可以按 Ctrl+Shift+,，或依次选择“设置 → 打开 JSON 文件”打开该文件：

```json
{
  "actions": [
    {
      "command": { "action": "sendInput", "input": "\u001b[13;2u" },
      "keys": "shift+enter"
    },
    {
      "command": { "action": "sendInput", "input": "\u001b[13;3u" },
      "keys": "alt+enter"
    }
  ]
}
```

- `Shift+Enter` 用于插入新行。
- Windows Terminal 默认将 `Alt+Enter` 绑定为全屏，因此 Pi 无法收到 `Alt+Enter`，也就不能用它把消息加入后续队列。
- 将 `Alt+Enter` 重新映射到 `sendInput` 后，Windows Terminal 会把真实的组合键转发给 Pi。

如果已有 `actions` 数组，只需将这些对象加入其中。如果原来的全屏行为仍然存在，请完全关闭并重新打开 Windows Terminal。

## xfce4-terminal、terminator

这些终端对转义序列的支持有限，无法区分 `Ctrl+Enter`、`Shift+Enter` 等带修饰键的 Enter 与普通 `Enter`，因此 `submit: ["ctrl+enter"]` 之类的自定义快捷键无法工作。

为了获得更好的使用体验，建议使用支持 Kitty 键盘协议的终端：

- [Kitty](https://sw.kovidgoyal.net/kitty/)
- [Ghostty](https://ghostty.org/)
- [WezTerm](https://wezfurlong.org/wezterm/)
- [iTerm2](https://iterm2.com/)
- [Alacritty](https://github.com/alacritty/alacritty)（编译时需要启用 Kitty 协议支持）

## IntelliJ IDEA（集成终端）

内置终端对转义序列的支持有限，无法区分 Shift+Enter 与 Enter。

如果需要显示硬件光标，请在运行 Pi 前设置 `PI_HARDWARE_CURSOR=1`（出于兼容性考虑，默认关闭）。

为了获得更好的体验，建议使用独立的终端模拟器。
