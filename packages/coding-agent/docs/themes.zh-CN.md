> Pi 可以创建主题。你可以让它根据自己的终端环境构建一个。

# 主题

主题是为 TUI 定义颜色的 JSON 文件。

## 目录

- [存放位置](#存放位置)
- [选择主题](#选择主题)
- [创建自定义主题](#创建自定义主题)
- [主题格式](#主题格式)
- [颜色 token](#颜色-token)
- [颜色值](#颜色值)
- [使用建议](#使用建议)

## 存放位置

Pi 从以下位置加载主题：

- 内置：`dark`、`light`
- 全局：`~/.pi/agent/themes/*.json`
- 项目：`.pi/themes/*.json`（仅在项目获得信任后）
- 包：`themes/` 目录，或 `package.json` 中的 `pi.themes` 条目
- 设置：`themes` 数组中列出的文件或目录
- CLI：`--theme <path>`（可重复指定）

使用 `--no-themes` 可禁用自动发现。

## 选择主题

通过 `/settings` 或 `settings.json` 选择主题：

```json
{
  "theme": "my-theme"
}
```

首次运行时，Pi 会检测终端背景，并默认选择 `dark` 或 `light`。

### 初始主题

启动交互式运行时，可以指定主题而不修改已保存设置：

```bash
pi --use-theme light
```

若要跟随终端外观，可使用 `lightTheme/darkTheme` 语法：

```bash
pi --use-theme light/dark
```

CLI 参数只决定本次运行的初始主题。之后在 `/settings` 中选择其他主题时，仍会立即应用并照常保存。

## 创建自定义主题

1. 创建主题文件：

```bash
mkdir -p ~/.pi/agent/themes
vim ~/.pi/agent/themes/my-theme.json
```

2. 定义主题所需的全部颜色（参阅[颜色 token](#颜色-token)）：

```json
{
  "$schema": "https://raw.githubusercontent.com/earendil-works/pi/main/packages/coding-agent/src/modes/interactive/theme/theme-schema.json",
  "name": "my-theme",
  "vars": {
    "primary": "#00aaff",
    "secondary": 242
  },
  "colors": {
    "accent": "primary",
    "border": "primary",
    "borderAccent": "#00ffff",
    "borderMuted": "secondary",
    "success": "#00ff00",
    "error": "#ff0000",
    "warning": "#ffff00",
    "muted": "secondary",
    "dim": 240,
    "text": "",
    "thinkingText": "secondary",
    "selectedBg": "#2d2d30",
    "scrollbarThumb": "#555566",
    "searchMatchBg": "#2d2d30",
    "searchMatchText": "",
    "userMessageBg": "#2d2d30",
    "userMessageText": "",
    "customMessageBg": "#2d2d30",
    "customMessageText": "",
    "customMessageLabel": "primary",
    "toolPendingBg": "#1e1e2e",
    "toolSuccessBg": "#1e2e1e",
    "toolErrorBg": "#2e1e1e",
    "toolTitle": "primary",
    "toolOutput": "",
    "mdHeading": "#ffaa00",
    "mdLink": "primary",
    "mdLinkUrl": "secondary",
    "mdCode": "#00ffff",
    "mdCodeBlock": "",
    "mdCodeBlockBorder": "secondary",
    "mdQuote": "secondary",
    "mdQuoteBorder": "secondary",
    "mdHr": "secondary",
    "mdListBullet": "#00ffff",
    "toolDiffAdded": "#00ff00",
    "toolDiffRemoved": "#ff0000",
    "toolDiffContext": "secondary",
    "syntaxComment": "secondary",
    "syntaxKeyword": "primary",
    "syntaxFunction": "#00aaff",
    "syntaxVariable": "#ffaa00",
    "syntaxString": "#00ff00",
    "syntaxNumber": "#ff00ff",
    "syntaxType": "#00aaff",
    "syntaxOperator": "primary",
    "syntaxPunctuation": "secondary",
    "thinkingOff": "secondary",
    "thinkingMinimal": "primary",
    "thinkingLow": "#00aaff",
    "thinkingMedium": "#00ffff",
    "thinkingHigh": "#ff00ff",
    "thinkingXhigh": "#ff0000",
    "thinkingMax": "#ff0088",
    "bashMode": "#ffaa00"
  }
}
```

3. 通过 `/settings` 选择该主题。

**热重载：** 编辑当前启用的自定义主题文件时，Pi 会自动重新加载，便于立即查看效果。

## 主题格式

```json
{
  "$schema": "https://raw.githubusercontent.com/earendil-works/pi/main/packages/coding-agent/src/modes/interactive/theme/theme-schema.json",
  "name": "my-theme",
  "vars": {
    "blue": "#0066cc",
    "gray": 242
  },
  "colors": {
    "accent": "blue",
    "muted": "gray",
    "text": "",
    ...
  }
}
```

- `name` 必填，必须唯一，且不能包含 `/`。
- `vars` 可选。可以在这里定义可复用颜色，再从 `colors` 中引用。
- `colors` 必须定义全部 51 个必填 token。`thinkingMax`、`scrollbarThumb` 和两个搜索高亮 token 均可选，并采用下文列出的回退值。

`$schema` 字段用于启用编辑器自动补全和校验。

## 颜色 token

每个主题都必须定义全部 51 个必填颜色 token。为兼容已有主题，可选项采用以下回退规则：`thinkingMax` 回退到 `thinkingXhigh`，`scrollbarThumb` 和 `searchMatchBg` 回退到 `selectedBg`，`searchMatchText` 回退到 `text`。普通搜索匹配会用 `searchMatchText` 作为前景、`searchMatchBg` 作为背景并加下划线；当前匹配则交换这组前景与背景，并使用粗体。

### 核心 UI（11 种颜色）

| Token | 用途 |
|-------|---------|
| `accent` | 主强调色（标志、选中项、光标） |
| `border` | 普通边框 |
| `borderAccent` | 高亮边框 |
| `borderMuted` | 弱化边框（编辑器） |
| `success` | 成功状态 |
| `error` | 错误状态 |
| `warning` | 警告状态 |
| `muted` | 次要文字 |
| `dim` | 三级文字 |
| `text` | 默认文字（通常为 `""`） |
| `thinkingText` | 推理块文字 |

### 背景与内容（11 个必填、3 个可选）

| Token | 用途 |
|-------|---------|
| `selectedBg` | 选中行背景 |
| `scrollbarThumb` | 全屏滚动条滑块背景；可选，默认回退到 `selectedBg` |
| `searchMatchBg` | 对话记录搜索匹配背景及当前匹配文字；可选，回退到 `selectedBg` |
| `searchMatchText` | 对话记录搜索匹配文字及当前匹配背景；可选，回退到 `text` |
| `userMessageBg` | 用户消息背景 |
| `userMessageText` | 用户消息文字 |
| `customMessageBg` | 扩展消息背景 |
| `customMessageText` | 扩展消息文字 |
| `customMessageLabel` | 扩展消息标签 |
| `toolPendingBg` | 工具框背景（等待中） |
| `toolSuccessBg` | 工具框背景（成功） |
| `toolErrorBg` | 工具框背景（错误） |
| `toolTitle` | 工具标题 |
| `toolOutput` | 工具输出文字 |

### Markdown（10 种颜色）

| Token | 用途 |
|-------|---------|
| `mdHeading` | 标题 |
| `mdLink` | 链接文字 |
| `mdLinkUrl` | 链接 URL |
| `mdCode` | 行内代码 |
| `mdCodeBlock` | 代码块内容 |
| `mdCodeBlockBorder` | 代码块围栏 |
| `mdQuote` | 引用文字 |
| `mdQuoteBorder` | 引用边框 |
| `mdHr` | 水平分隔线 |
| `mdListBullet` | 列表项目符号 |

### 工具差异（3 种颜色）

| Token | 用途 |
|-------|---------|
| `toolDiffAdded` | 新增行 |
| `toolDiffRemoved` | 删除行 |
| `toolDiffContext` | 上下文行 |

### 语法高亮（9 种颜色）

| Token | 用途 |
|-------|---------|
| `syntaxComment` | 注释 |
| `syntaxKeyword` | 关键字 |
| `syntaxFunction` | 函数名 |
| `syntaxVariable` | 变量 |
| `syntaxString` | 字符串 |
| `syntaxNumber` | 数字 |
| `syntaxType` | 类型 |
| `syntaxOperator` | 运算符 |
| `syntaxPunctuation` | 标点符号 |

### 推理级别边框（6 个必填，1 个可选）

编辑器边框通过由弱到强的视觉层级表示推理级别：

| Token | 用途 |
|-------|---------|
| `thinkingOff` | 关闭推理 |
| `thinkingMinimal` | 最低推理 |
| `thinkingLow` | 低推理 |
| `thinkingMedium` | 中等推理 |
| `thinkingHigh` | 高推理 |
| `thinkingXhigh` | 超高推理 |
| `thinkingMax` | 最大推理；可选，回退到 `thinkingXhigh` |

### Bash 模式（1 种颜色）

| Token | 用途 |
|-------|---------|
| `bashMode` | bash 模式（`!` 前缀）下的编辑器边框 |

### HTML 导出（可选）

`export` 部分控制 `/export` 生成的 HTML 颜色。省略时，颜色会根据 `userMessageBg` 推导。

```json
{
  "export": {
    "pageBg": "#18181e",
    "cardBg": "#1e1e24",
    "infoBg": "#3c3728"
  }
}
```

## 颜色值

支持四种格式：

| 格式 | 示例 | 说明 |
|--------|---------|-------------|
| Hex | `"#ff0000"` | 6 位十六进制 RGB |
| 256 色 | `39` | xterm 256 色调色板索引（0-255） |
| 变量 | `"primary"` | 引用 `vars` 条目 |
| 默认 | `""` | 终端默认颜色 |

### 256 色调色板

- `0-15`：基础 ANSI 颜色（取决于终端）
- `16-231`：6×6×6 RGB 色立方（`16 + 36×R + 6×G + B`，其中 R、G、B 为 0-5）
- `232-255`：灰度阶

### 终端兼容性

Pi 使用 24 位 RGB 颜色。大多数现代终端都支持（iTerm2、Kitty、WezTerm、Windows Terminal、VS Code）。对于仅支持 256 色的旧终端，Pi 会回退到最接近的颜色。

检查真彩色支持：

```bash
echo $COLORTERM  # Should output "truecolor" or "24bit"
```

## 使用建议

**深色终端：** 使用更明亮、饱和度更高、对比度更强的颜色。

**浅色终端：** 使用更深、更柔和、对比度较低的颜色。

**颜色协调：** 从一套基础调色板（如 Nord、Gruvbox、Tokyo Night）开始，在 `vars` 中定义，然后统一引用。

**测试：** 使用不同的消息类型、工具状态、Markdown 内容和长行换行文本检查主题效果。

**VS Code：** 将 `terminal.integrated.minimumContrastRatio` 设为 `1`，以准确显示颜色。

## 示例

参阅内置主题：

- [dark.json](../src/modes/interactive/theme/dark.json)
- [light.json](../src/modes/interactive/theme/light.json)
