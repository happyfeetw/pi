# Termux（Android）配置

Pi 可以通过 [Termux](https://termux.dev/) 在 Android 上运行。Termux 是 Android 平台的终端模拟器和 Linux 环境。

## 前置条件

1. 从 GitHub 或 F-Droid 安装 [Termux](https://github.com/termux/termux-app#installation)（不要使用 Google Play 版本，该版本已经停止维护）
2. 从 GitHub 或 F-Droid 安装 [Termux:API](https://github.com/termux/termux-api#installation)，以便使用剪贴板和其他设备集成功能

## 安装

```bash
# Update packages
pkg update && pkg upgrade

# Install dependencies
pkg install nodejs termux-api git

# Install pi
npm install -g --ignore-scripts @earendil-works/pi-coding-agent

# Create config directory
mkdir -p ~/.pi/agent

# Run pi
pi
```

## 剪贴板支持

在 Termux 中运行时，剪贴板操作使用 `termux-clipboard-set` 和 `termux-clipboard-get`。必须安装 Termux:API 应用，这两个命令才能工作。

Termux 不支持图片剪贴板，因此通过 `ctrl+v` 粘贴图片的功能无法使用。

## 适用于 Termux 的 AGENTS.md 示例

创建 `~/.pi/agent/AGENTS.md`，帮助智能体了解 Termux 环境：

````markdown
# Agent Environment: Termux on Android

## Location
- **OS**: Android (Termux terminal emulator)
- **Home**: `/data/data/com.termux/files/home`
- **Prefix**: `/data/data/com.termux/files/usr`
- **Shared storage**: `/storage/emulated/0` (Downloads, Documents, etc.)

## Opening URLs
```bash
termux-open-url "https://example.com"
```

## Opening Files
```bash
termux-open file.pdf          # Opens with default app
termux-open --chooser image.jpg      # Choose app
```

## Clipboard
```bash
termux-clipboard-set "text"   # Copy
termux-clipboard-get          # Paste
```

## Notifications
```bash
termux-notification -t "Title" -c "Content"
```

## Device Info
```bash
termux-battery-status         # Battery info
termux-wifi-connectioninfo    # WiFi info
termux-telephony-deviceinfo   # Device info
```

## Sharing
```bash
termux-share -a send file.txt # Share file
```

## Other Useful Commands
```bash
termux-toast "message"        # Quick toast popup
termux-vibrate                # Vibrate device
termux-tts-speak "hello"      # Text to speech
termux-camera-photo out.jpg   # Take photo
```

## Notes
- Termux:API app must be installed for `termux-*` commands
- Use `pkg install termux-api` for the command-line tools
- Storage permission needed for `/storage/emulated/0` access
````

## 限制

- **不支持图片剪贴板**：Termux 剪贴板 API 仅支持文本
- **部分原生二进制依赖不可用**：某些可选的原生依赖（例如剪贴板模块）不支持 Android ARM64，安装时会被跳过
- **共享存储访问**：如需访问 `/storage/emulated/0` 中的文件（如 Downloads），需要运行一次 `termux-setup-storage` 授予权限

## 故障排查

### 剪贴板无法工作

请确认以下两个应用都已安装：

1. Termux（从 GitHub 或 F-Droid 安装）
2. Termux:API（从 GitHub 或 F-Droid 安装）

然后安装 CLI 工具：

```bash
pkg install termux-api
```

### 访问共享存储时提示权限不足

运行一次以下命令以授予存储权限：

```bash
termux-setup-storage
```

### Node.js 安装问题

如果 npm 执行失败，可以尝试清理缓存：

```bash
npm cache clean --force
```
