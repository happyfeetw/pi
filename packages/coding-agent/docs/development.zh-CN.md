# 开发

其他开发规范请参阅 [AGENTS.md](https://github.com/earendil-works/pi-mono/blob/main/AGENTS.md)。

## 环境配置

```bash
git clone https://github.com/earendil-works/pi-mono
cd pi-mono
npm install
npm run build
```

从源码运行：

```bash
/path/to/pi-mono/pi-test.sh
```

该脚本可以从任意目录运行；Pi 会保留调用者的当前工作目录。

## Fork 与品牌定制

通过 `package.json` 配置：

```json
{
  "piConfig": {
    "name": "pi",
    "configDir": ".pi"
  }
}
```

为你的 fork 修改 `name`、`configDir` 和 `bin` 字段。这些设置会影响 CLI 横幅、配置路径和环境变量名称。

## 路径解析

Pi 有三种运行方式：通过 npm 安装、使用独立二进制文件，以及从源码通过 tsx 运行。

访问包内资源时，**始终使用 `src/config.ts`**：

```typescript
import { getPackageDir, getThemeDir } from "./config.js";
```

访问包内资源时不要直接使用 `__dirname`。

## 调试命令

隐藏命令 `/debug` 会将以下内容写入 `~/.pi/agent/pi-debug.log`：

- 包含 ANSI 代码的 TUI 渲染行
- 最近发送给 LLM 的消息

## 测试

```bash
./test.sh                         # Run non-LLM tests (no API keys needed)
npm test                          # Run all tests
npm test -- test/specific.test.ts # Run specific test
```

## 项目结构

```
packages/
  ai/           # LLM provider abstraction
  agent/        # Agent loop and message types
  tui/          # Terminal UI components
  coding-agent/ # CLI and interactive mode
```
