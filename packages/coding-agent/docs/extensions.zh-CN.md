> Pi 可以创建扩展。你可以直接让它根据具体需求构建一个。

# 扩展

扩展是用于增强 Pi 行为的 TypeScript 模块。它可以订阅生命周期事件、注册供大语言模型调用的自定义工具、添加命令等。

> **支持 `/reload` 的放置位置：** 把扩展放在 `~/.pi/agent/extensions/`（全局）或 `.pi/extensions/`（项目级），Pi 会自动发现。`pi -e ./path.ts` 只适合快速测试。自动发现位置中的扩展可通过 `/reload` 热重载。

**核心能力：**
- **自定义工具**：通过 `pi.registerTool()` 注册供大语言模型调用的工具
- **事件拦截**：阻止或修改工具调用、注入上下文、自定义压缩
- **用户交互**：通过 `ctx.ui` 请求用户选择、确认、输入或显示通知
- **自定义 UI 组件**：通过 `ctx.ui.custom()` 构建支持键盘输入的完整 TUI 组件
- **自定义命令**：通过 `pi.registerCommand()` 注册 `/mycommand` 等命令
- **会话持久化**：通过 `pi.appendEntry()` 保存可跨重启的状态
- **自定义渲染**：控制工具调用、工具结果和消息在 TUI 中的显示方式

**典型用途：**
- 权限门禁，例如执行 `rm -rf`、`sudo` 前确认
- Git 检查点，例如每轮 stash、切换分支时恢复
- 路径保护，例如阻止写入 `.env`、`node_modules/`
- 自定义上下文压缩
- 会话摘要，参见 `summarize.ts`
- 交互式工具，例如提问、向导和自定义对话框
- 有状态工具，例如待办清单和连接池
- 外部集成，例如文件监视、Webhook 和 CI 触发器
- 等待期间运行小游戏，参见 `snake.ts`

可运行实现参见 [examples/extensions/](../examples/extensions/)。

## 目录

- [快速开始](#快速开始)
- [扩展位置](#扩展位置)
- [可用导入](#可用导入)
- [编写扩展](#编写扩展)
  - [扩展组织方式](#扩展组织方式)
- [事件](#事件)
  - [生命周期概览](#生命周期概览)
  - [资源事件](#资源事件)
  - [会话事件](#会话事件)
  - [智能体事件](#智能体事件)
  - [模型事件](#模型事件)
  - [工具事件](#工具事件)
- [ExtensionContext](#extensioncontext)
- [ExtensionCommandContext](#extensioncommandcontext)
- [ExtensionAPI 方法](#extensionapi-方法)
- [状态管理](#状态管理)
- [自定义工具](#自定义工具)
  - [动态加载工具](#动态加载工具)
- [自定义 UI](#自定义-ui)
- [错误处理](#错误处理)
- [不同模式下的行为](#不同模式下的行为)
- [示例索引](#示例索引)

## 快速开始

创建 `~/.pi/agent/extensions/my-extension.ts`：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  // React to events
  pi.on("session_start", async (_event, ctx) => {
    ctx.ui.notify("Extension loaded!", "info");
  });

  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName === "bash" && event.input.command?.includes("rm -rf")) {
      const ok = await ctx.ui.confirm("Dangerous!", "Allow rm -rf?");
      if (!ok) return { block: true, reason: "Blocked by user" };
    }
  });

  // Register a custom tool
  pi.registerTool({
    name: "greet",
    label: "Greet",
    description: "Greet someone by name",
    parameters: Type.Object({
      name: Type.String({ description: "Name to greet" }),
    }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      return {
        content: [{ type: "text", text: `Hello, ${params.name}!` }],
        details: {},
      };
    },
  });

  // Register a command
  pi.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => {
      ctx.ui.notify(`Hello ${args || "world"}!`, "info");
    },
  });
}
```

使用 `--extension`（或 `-e`）参数测试：

```bash
pi -e ./my-extension.ts
```

## 扩展位置

> **安全提示：** 扩展拥有完整的系统权限，并可执行任意代码。只安装可信来源的扩展。

Pi 会从可信位置自动发现扩展。只有项目信任后，才加载项目内 `.pi/extensions` 中的内容。

| 位置 | 作用域 |
|------|--------|
| `~/.pi/agent/extensions/*.ts` | 全局（所有项目） |
| `~/.pi/agent/extensions/*/index.ts` | 全局（子目录） |
| `.pi/extensions/*.ts` | 项目级 |
| `.pi/extensions/*/index.ts` | 项目级（子目录） |

通过 `settings.json` 添加其他路径：

```json
{
  "packages": [
    "npm:@foo/bar@1.0.0",
    "git:github.com/user/repo@v1"
  ],
  "extensions": [
    "/path/to/local/extension.ts",
    "/path/to/local/extension/dir"
  ]
}
```

通过 npm 或 Git 以 Pi 包的形式共享扩展，参见[包文档](packages.zh-CN.md)。

## 可用导入

| 包 | 用途 |
|----|------|
| `@earendil-works/pi-coding-agent` | 扩展类型（`ExtensionAPI`、`ExtensionContext`、事件） |
| `typebox` | 定义工具参数结构 |
| `@earendil-works/pi-ai` | AI 辅助工具（如兼容 Google 枚举的 `StringEnum`） |
| `@earendil-works/pi-tui` | 用于自定义渲染的 TUI 组件 |

也可以使用 npm 依赖。在扩展所在目录或其父目录添加 `package.json` 并运行 `npm install`，随后会自动解析 `node_modules/` 中的导入。

对于通过 `pi install` 安装并分发的 Pi 包（npm 或 Git），运行时依赖必须放在 `dependencies`。包安装默认采用生产安装（`npm install --omit=dev`），因此运行时无法使用 `devDependencies`；配置 `npmCommand` 后，Git 包会为兼容包装命令而使用普通 `install`。

也可以使用 Node.js 内置模块，如 `node:fs`、`node:path`。

## 编写扩展

扩展默认导出一个接收 `ExtensionAPI` 的工厂函数；该函数可以同步，也可以异步：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  // Subscribe to events
  pi.on("event_name", async (event, ctx) => {
    // ctx.ui for user interaction
    const ok = await ctx.ui.confirm("Title", "Are you sure?");
    ctx.ui.notify("Done!", "info");
    ctx.ui.setStatus("my-ext", "Processing...");  // Footer status
    ctx.ui.setWidget("my-ext", ["Line 1", "Line 2"]);  // Widget above editor (default)
  });

  // Register tools, commands, shortcuts, flags
  pi.registerTool({ ... });
  pi.registerCommand("name", { ... });
  pi.registerShortcut("ctrl+x", { ... });
  pi.registerFlag("my-flag", { ... });
}
```

扩展通过 [jiti](https://github.com/unjs/jiti) 加载，因此 TypeScript 无需预编译。

如果工厂返回 `Promise`，Pi 会等待其完成再继续启动。因此异步初始化会早于 `session_start`、`resources_discover`，也早于刷新通过 `pi.registerProvider()` 排队的提供商注册。

### 异步工厂函数

获取远程配置或动态发现可用模型等一次性启动工作，应使用异步工厂。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default async function (pi: ExtensionAPI) {
  const response = await fetch("http://localhost:1234/v1/models");
  const payload = (await response.json()) as {
    data: Array<{
      id: string;
      name?: string;
      context_window?: number;
      max_tokens?: number;
    }>;
  };

  pi.registerProvider("local-openai", {
    baseUrl: "http://localhost:1234/v1",
    apiKey: "$LOCAL_OPENAI_API_KEY",
    api: "openai-completions",
    models: payload.data.map((model) => ({
      id: model.id,
      name: model.name ?? model.id,
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: model.context_window ?? 128000,
      maxTokens: model.max_tokens ?? 4096,
    })),
  });
}
```

该模式使获取到的模型在常规启动阶段和 `pi --list-models` 中都可用。

### 长期资源与关闭

有些调用只运行扩展工厂，却从不启动会话。不要在工厂中启动进程、套接字、文件监视器或定时器等后台资源。

应把后台资源启动推迟到 `session_start`，或真正需要该资源的命令、工具或事件。为所有会话级资源注册幂等的 `session_shutdown` 处理器进行关闭。

### 扩展组织方式

**单文件**：最简单，适合小型扩展：

```
~/.pi/agent/extensions/
└── my-extension.ts
```

**带 index.ts 的目录**：适合多文件扩展：

```
~/.pi/agent/extensions/
└── my-extension/
    ├── index.ts        # Entry point (exports default function)
    ├── tools.ts        # Helper module
    └── utils.ts        # Helper module
```

**带依赖的包**：适合需要 npm 包的扩展：

```
~/.pi/agent/extensions/
└── my-extension/
    ├── package.json    # Declares dependencies and entry points
    ├── package-lock.json
    ├── node_modules/   # After npm install
    └── src/
        └── index.ts
```

```json
// package.json
{
  "name": "my-extension",
  "dependencies": {
    "zod": "^3.0.0",
    "chalk": "^5.0.0"
  },
  "pi": {
    "extensions": ["./src/index.ts"]
  }
}
```

在扩展目录运行 `npm install` 后，即可自动使用 `node_modules/` 中的导入。

## 事件

### 生命周期概览

```
pi starts
  │
  ├─► project_trust (user/global and CLI extensions only, before project resources load)
  ├─► session_start { reason: "startup" }
  └─► resources_discover { reason: "startup" }
      │
      ▼
user sends prompt ─────────────────────────────────────────┐
  │                                                        │
  ├─► (extension commands checked first, bypass if found)  │
  ├─► input (can intercept, transform, or handle)          │
  ├─► (skill/template expansion if not handled)            │
  ├─► before_agent_start (can inject message, modify system prompt)
  ├─► agent_start                                          │
  ├─► message_start / message_update / message_end         │
  │                                                        │
  │   ┌─── turn (repeats while LLM calls tools) ───┐       │
  │   │                                            │       │
  │   ├─► turn_start                               │       │
  │   ├─► context (can modify messages)            │       │
  │   ├─► before_provider_headers (can mutate headers)     |
  │   ├─► before_provider_request (can inspect or replace payload)
  │   ├─► after_provider_response (status + headers, before stream consume)
  │   │                                            │       │
  │   │   LLM responds, may call tools:            │       │
  │   │     ├─► tool_execution_start               │       │
  │   │     ├─► tool_call (can block)              │       │
  │   │     ├─► tool_execution_update              │       │
  │   │     ├─► tool_result (can modify)           │       │
  │   │     └─► tool_execution_end                 │       │
  │   │                                            │       │
  │   └─► turn_end                                 │       │
  │                                                        │
  ├─► agent_end                                            │
  └─► agent_settled (no retry/compaction/follow-up left)   │
                                                           │
user sends another prompt ◄────────────────────────────────┘

/new (new session) or /resume (switch session)
  ├─► session_before_switch (can cancel)
  ├─► session_shutdown
  ├─► session_start { reason: "new" | "resume", previousSessionFile? }
  └─► resources_discover { reason: "startup" }

/fork or /clone
  ├─► session_before_fork (can cancel)
  ├─► session_shutdown
  ├─► session_start { reason: "fork", previousSessionFile }
  └─► resources_discover { reason: "startup" }

/name or pi.setSessionName()
  └─► session_info_changed

/compact or auto-compaction
  ├─► session_before_compact (can cancel or customize)
  ├─► session_compact (success)
  └─► session_compact_failed (failure or abort)

/tree navigation
  ├─► session_before_tree (can cancel or customize)
  └─► session_tree

/model or Ctrl+P (model selection/cycling)
  ├─► thinking_level_select (if model change changes/clamps thinking level)
  └─► model_select

thinking level changes (settings, keybinding, pi.setThinkingLevel())
  └─► thinking_level_select

exit (Ctrl+C, Ctrl+D, SIGHUP, SIGTERM)
  └─► session_shutdown
```

### 启动事件

#### project_trust

Pi 决定是否信任带动态配置（`.pi` 或 `.agents/skills`）的项目前触发。启动时会运行；替换会话（如 `/resume`）进入当前进程尚未决定信任状态的工作目录时也会运行。只有用户级/全局扩展和 CLI `-e` 扩展参与；项目信任完成前不会加载项目扩展。

```typescript
pi.on("project_trust", async (event, ctx) => {
  // event.cwd - current working directory
  // ctx has a limited trust context: cwd, mode, hasUI, and select/confirm/input/notify UI helpers
  if (await ctx.ui.confirm("Trust project?", event.cwd)) {
    return { trusted: "yes", remember: true };
  }
  return { trusted: "undecided" };
});
```

`project_trust` 处理器必须返回 `{ trusted: "yes" | "no" | "undecided" }`。用户级/全局或 CLI 扩展返回 `"yes"` 或 `"no"` 即取得决策权；第一个明确决定生效，并跳过内置信任提示。设置 `remember: true` 可持久化明确决定，否则只对当前进程有效。返回 `"undecided"` 让后续处理器或内置流程决定。提示用户前先检查 `ctx.hasUI`。如果没有处理器明确决定，继续正常流程：先应用 `trust.json` 中保存的决定，再由 `defaultProjectTrust` 决定询问、默认信任或默认拒绝。

### 资源事件

#### resources_discover

在 `session_start` 后触发，扩展可在此补充技能、提示词和主题路径。
启动时 `reason` 为 `"startup"`；重载时为 `"reload"`。

```typescript
pi.on("resources_discover", async (event, _ctx) => {
  // event.cwd - current working directory
  // event.reason - "startup" | "reload"
  return {
    skillPaths: ["/path/to/skills"],
    promptPaths: ["/path/to/prompts"],
    themePaths: ["/path/to/themes"],
  };
});
```

### 会话事件

会话存储内部结构和 SessionManager API 参见[会话格式](session-format.zh-CN.md)。

#### session_start

启动、加载或重载会话时触发。

```typescript
pi.on("session_start", async (event, ctx) => {
  // event.reason - "startup" | "reload" | "new" | "resume" | "fork"
  // event.previousSessionFile - present for "new", "resume", and "fork"
  ctx.ui.notify(`Session: ${ctx.sessionManager.getSessionFile() ?? "ephemeral"}`, "info");
});
```

#### session_info_changed

通过 `/name`、RPC 或 `pi.setSessionName()` 设置当前会话显示名称时触发。

```typescript
pi.on("session_info_changed", async (event, ctx) => {
  // event.name - current normalized name, or undefined if cleared
  ctx.ui.notify(`Session renamed: ${event.name ?? "(none)"}`, "info");
});
```

#### session_before_switch

新建会话（`/new`）或切换会话（`/resume`）前触发。

```typescript
pi.on("session_before_switch", async (event, ctx) => {
  // event.reason - "new" or "resume"
  // event.targetSessionFile - session we're switching to (only for "resume")

  if (event.reason === "new") {
    const ok = await ctx.ui.confirm("Clear?", "Delete all messages?");
    if (!ok) return { cancel: true };
  }
});
```

切换或新建成功后，Pi 先为旧扩展实例发出 `session_shutdown`，再为新会话重载并重新绑定扩展，随后发出 `session_start`，其中 `reason` 为 `"new" | "resume"`，并带 `previousSessionFile`。
请在 `session_shutdown` 中清理资源，再在 `session_start` 中重建内存状态。

#### session_before_fork

通过 `/fork` 分叉或 `/clone` 克隆时触发。

```typescript
pi.on("session_before_fork", async (event, ctx) => {
  // event.entryId - ID of the selected entry
  // event.position - "before" for /fork, "at" for /clone
  return { cancel: true }; // Cancel fork/clone
  // OR
  return { skipConversationRestore: true }; // Reserved for future conversation restore control
});
```

分叉或克隆成功后，Pi 先为旧扩展实例发出 `session_shutdown`，再为新会话重载并重新绑定扩展，随后发出 `session_start`，其中 `reason: "fork"`，并带 `previousSessionFile`。
请在 `session_shutdown` 中清理资源，再在 `session_start` 中重建内存状态。

#### session_before_compact / session_compact / session_compact_failed

上下文压缩时触发，详见[压缩文档](compaction.zh-CN.md)。

```typescript
pi.on("session_before_compact", async (event, ctx) => {
  const { preparation, branchEntries, customInstructions, reason, willRetry, signal } = event;

  // reason - "manual" (/compact), "threshold", or "overflow"
  // willRetry - whether the aborted turn is retried after compaction (overflow recovery)

  // Cancel:
  return { cancel: true };

  // Custom summary:
  return {
    compaction: {
      summary: "...",
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      // usage: summaryResponse.usage, // Optional; included in session totals
    }
  };
});

pi.on("session_compact", async (event, ctx) => {
  // event.compactionEntry - the saved compaction
  // event.fromExtension - whether extension provided it
  // event.reason - "manual" (/compact), "threshold", or "overflow"
  // event.willRetry - whether the aborted turn is retried after compaction (overflow recovery)
});

pi.on("session_compact_failed", async (event, ctx) => {
  // event.reason - "manual" (/compact), "threshold", or "overflow"
  // event.errorMessage - present for non-abort failures
  // event.aborted - true for cancelled/aborted compactions
  // event.willRetry - whether the aborted turn would have retried after compaction
  // event.fromExtension - whether extension-provided compaction content was being used
});
```

#### session_before_tree / session_tree

执行 `/tree` 导航时触发，相关概念参见[会话文档](sessions.zh-CN.md)。

```typescript
pi.on("session_before_tree", async (event, ctx) => {
  const { preparation, signal } = event;
  return { cancel: true };
  // OR provide custom summary:
  return {
    summary: {
      summary: "...",
      // usage: summaryResponse.usage, // Optional; included in session totals
      details: {},
    },
  };
});

pi.on("session_tree", async (event, ctx) => {
  // event.newLeafId, oldLeafId, summaryEntry, fromExtension
});
```

#### session_shutdown

已启动的会话运行时即将销毁前触发。请在这里清理从 `session_start` 或其他会话级钩子启动的资源。

```typescript
pi.on("session_shutdown", async (event, ctx) => {
  // event.reason - "quit" | "reload" | "new" | "resume" | "fork"
  // event.targetSessionFile - destination session for session replacement flows
  // Cleanup, save state, etc.
});
```

### 智能体事件

#### before_agent_start

用户提交提示后、智能体循环开始前触发。可注入消息和/或修改系统提示词。

```typescript
pi.on("before_agent_start", async (event, ctx) => {
  // event.prompt - user's prompt text
  // event.images - attached images (if any)
  // event.systemPrompt - current chained system prompt for this handler
  //   (includes changes from earlier before_agent_start handlers)
  // event.systemPromptOptions - structured options used to build the system prompt
  //   .customPrompt - any custom system prompt (from --system-prompt, SYSTEM.md, or custom templates)
  //   .selectedTools - tools currently active in the prompt
  //   .toolSnippets - one-line descriptions for each tool
  //   .promptGuidelines - custom guideline bullets
  //   .appendSystemPrompt - text from --append-system-prompt flags
  //   .cwd - working directory
  //   .contextFiles - AGENTS.md files and other loaded context files
  //   .skills - loaded skills

  return {
    // Inject a persistent message (stored in session, sent to LLM)
    message: {
      customType: "my-extension",
      content: "Additional context for the LLM",
      display: true,
    },
    // Replace the system prompt for this turn (chained across extensions)
    systemPrompt: event.systemPrompt + "\n\nExtra instructions for this turn...",
  };
});
```

`systemPromptOptions` 字段向扩展提供 Pi 构建系统提示词时使用的同一份结构化数据。无需重新发现资源或解析参数，即可检查 Pi 已加载的自定义提示词、指导规则、工具片段、上下文文件和技能。扩展需要在尊重用户配置的前提下深入修改系统提示词时，应使用该字段。

在 `before_agent_start` 内，`event.systemPrompt` 和 `ctx.getSystemPrompt()` 都反映当前处理器为止串联后的系统提示词；后续处理器仍可再次修改。

#### agent_start / agent_end / agent_settled

底层智能体运行开始时触发 `agent_start`，本次运行结束时触发 `agent_end`；之后 Pi 仍可能自动重试、自动压缩后重试，或继续处理排队的后续消息。需要确认 Pi 不会再自动继续的状态集成，应使用 `agent_settled`。

```typescript
pi.on("agent_start", async (_event, ctx) => {});

pi.on("agent_end", async (event, ctx) => {
  // event.messages - messages from this low-level run
});

pi.on("agent_settled", async (_event, ctx) => {
  // ctx.isIdle() is true here unless another extension started a new run.
});
```

#### ui_prompt_start / ui_prompt_end

这两个只通知的生命周期事件包围面向用户且会阻塞的扩展 UI 提示。`ctx.ui.select()`、`ctx.ui.confirm()`、`ctx.ui.input()`、`ctx.ui.editor()` 和 `ctx.ui.custom()` 都会触发它们，使宿主或状态集成能够报告“等待用户”，而不是笼统地显示“运行中”。

嵌套或重叠的提示会合并为一个最外层等待区间。处理器按尽力而为原则调用；显示或关闭提示前不会等待处理器完成。

```typescript
pi.on("ui_prompt_start", async (event, ctx) => {
  // event.reason === "ui_prompt"
  // event.kind: "select" | "confirm" | "input" | "editor" | "custom"
  // event.title: prompt title when available
});

pi.on("ui_prompt_end", async (event, ctx) => {
  // Pi is no longer waiting on that UI prompt span.
});
```

#### turn_start / turn_end

每个轮次触发一次；一个轮次包括一次大语言模型响应和工具调用。

```typescript
pi.on("turn_start", async (event, ctx) => {
  // event.turnIndex, event.timestamp
});

pi.on("turn_end", async (event, ctx) => {
  // event.turnIndex, event.message, event.toolResults
});
```

#### message_start / message_update / message_end

在消息生命周期各阶段触发。

- 用户、助手和 toolResult 消息都会触发 `message_start` 和 `message_end`。
- 助手消息流式更新时触发 `message_update`。
- `message_end` 处理器可返回 `{ message }` 替换最终消息，但替换消息必须保持相同 `role`。

```typescript
pi.on("message_start", async (event, ctx) => {
  // event.message
});

pi.on("message_update", async (event, ctx) => {
  // event.message
  // event.assistantMessageEvent (token-by-token stream event)
});

pi.on("message_end", async (event, ctx) => {
  if (event.message.role !== "assistant") return;

  return {
    message: {
      ...event.message,
      usage: {
        ...event.message.usage,
        cost: {
          ...event.message.usage.cost,
          total: 0.123,
        },
      },
    },
  };
});
```

#### tool_execution_start / tool_execution_update / tool_execution_end

在工具执行生命周期各阶段触发。

并行工具模式下：
- 预检阶段按助手消息中的来源顺序发出 `tool_execution_start`
- 不同工具的 `tool_execution_update` 可能交错
- 每个工具完成定稿后，按实际完成顺序发出 `tool_execution_end`
- 最终 `toolResult` 消息事件仍会稍后按助手消息中的来源顺序发出

```typescript
pi.on("tool_execution_start", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.args
});

pi.on("tool_execution_update", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.args, event.partialResult
});

pi.on("tool_execution_end", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.result, event.isError
});
```

#### context

每次调用大语言模型前触发。应以非破坏方式修改消息。消息类型参见[会话格式](session-format.zh-CN.md)。

```typescript
pi.on("context", async (event, ctx) => {
  // event.messages - deep copy, safe to modify
  const filtered = event.messages.filter(m => !shouldPrune(m));
  return { messages: filtered };
});
```

#### before_provider_headers

出站 HTTP 请求头组装完毕后触发，可添加、覆盖或移除请求头。

处理器直接修改 `event.headers`。将某个键设为字符串可新增或覆盖，设为 `null` 可删除。

```typescript
pi.on("before_provider_headers", (event, ctx) => {
  // Add or override — e.g. a session id for gateway tracing/attribution
  event.headers["x-session-id"] = ctx.sessionManager.getSessionId();

  // Drop a tracking header pi adds for this call
  event.headers["X-OpenRouter-Title"] = null;
});
```

每次提供商请求只运行一次；重试沿用同一组请求头，不会再次触发该钩子。

#### before_provider_request

提供商特有载荷构建完成、即将发送请求前触发。处理器按扩展加载顺序运行；返回 `undefined` 保持载荷不变，返回其他值则替换载荷，并传给后续处理器和实际请求。

该钩子可以改写或彻底移除提供商级系统指令。载荷级修改不会反映在 `ctx.getSystemPrompt()` 中；后者报告 Pi 的系统提示词字符串，而不是最终序列化的提供商载荷。

```typescript
pi.on("before_provider_request", (event, ctx) => {
  console.log(JSON.stringify(event.payload, null, 2));

  // Optional: replace payload
  // return { ...event.payload, temperature: 0 };
});
```

它主要用于调试提供商序列化和缓存行为。

#### after_provider_response

收到 HTTP 响应后、开始消费其流式正文前触发。处理器按扩展加载顺序运行。

```typescript
pi.on("after_provider_response", (event, ctx) => {
  // event.status - HTTP status code
  // event.headers - normalized response headers
  if (event.status === 429) {
    console.log("rate limited", event.headers["retry-after"]);
  }
});
```

是否能取得请求头取决于提供商和传输层；抽象掉 HTTP 响应的提供商可能不暴露请求头。

### 模型事件

#### model_select

通过 `/model`、模型循环切换（`Ctrl+P`）或会话恢复改变模型时触发。

```typescript
pi.on("model_select", async (event, ctx) => {
  // event.model - newly selected model
  // event.previousModel - previous model (undefined if first selection)
  // event.source - "set" | "cycle" | "restore"

  const prev = event.previousModel
    ? `${event.previousModel.provider}/${event.previousModel.id}`
    : "none";
  const next = `${event.model.provider}/${event.model.id}`;

  ctx.ui.notify(`Model changed (${event.source}): ${prev} -> ${next}`, "info");
});
```

活动模型变化时，可用它更新状态栏、页脚等界面元素，或执行模型特有的初始化。

#### thinking_level_select

思考级别变化时触发。它只用于通知，处理器返回值会被忽略。

```typescript
pi.on("thinking_level_select", async (event, ctx) => {
  // event.level - newly selected thinking level
  // event.previousLevel - previous thinking level

  ctx.ui.setStatus("thinking", `thinking: ${event.level}`);
});
```

调用 `pi.setThinkingLevel()`、切换模型或使用内置思考级别控件改变活动级别时，可据此更新扩展界面。

### 工具事件

#### tool_call

在 `tool_execution_start` 后、工具实际执行前触发，**可以阻止执行**。使用 `isToolCallEventType` 收窄类型并取得带类型输入。

运行 `tool_call` 前，Pi 会等待此前发出的智能体事件通过 `AgentSession` 全部处理完，因此 `ctx.sessionManager` 已同步到当前包含工具调用的助手消息。

默认并行工具模式下，同一助手消息的兄弟工具调用会先顺序预检，再并发执行。`tool_call` 不保证能在 `ctx.sessionManager` 中看到同一助手消息的兄弟工具结果。

`event.input` 可修改。可原地调整工具参数后再执行。

行为保证：
- 对 `event.input` 的修改会影响实际工具执行
- 后续 `tool_call` 处理器会看到前面处理器的修改
- 修改后不会重新校验
- `tool_call` 返回值通过 `{ block: true, reason?: string, terminate?: boolean }` 控制是否阻止
- `terminate` 只对被阻止的调用生效；只有批次中每个最终结果都要求终止时，智能体才会提前停止

```typescript
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";

pi.on("tool_call", async (event, ctx) => {
  // event.toolName - "bash", "read", "write", "edit", etc.
  // event.toolCallId
  // event.input - tool parameters (mutable)

  // Built-in tools: no type params needed
  if (isToolCallEventType("bash", event)) {
    // event.input is { command: string; timeout?: number }
    event.input.command = `source ~/.profile\n${event.input.command}`;

    if (event.input.command.includes("rm -rf")) {
      return { block: true, reason: "Dangerous command", terminate: true };
    }
  }

  if (isToolCallEventType("read", event)) {
    // event.input is { path: string; offset?: number; limit?: number }
    console.log(`Reading: ${event.input.path}`);
  }
});
```

#### 自定义工具输入类型

自定义工具应导出其输入类型：

```typescript
// my-extension.ts
export type MyToolInput = Static<typeof myToolSchema>;
```

以显式类型参数调用 `isToolCallEventType`：

```typescript
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";
import type { MyToolInput } from "my-extension";

pi.on("tool_call", (event) => {
  if (isToolCallEventType<"my_tool", MyToolInput>("my_tool", event)) {
    event.input.action;  // typed
  }
});
```

#### tool_result

工具执行结束后、发出 `tool_execution_end` 和最终工具结果消息事件前触发，**可以修改结果**。

并行工具模式下，`tool_result` 和 `tool_execution_end` 可能按完成顺序交错；最终 `toolResult` 消息事件仍稍后按助手来源顺序发出。

`tool_result` 处理器像中间件一样串联：
- 按扩展加载顺序运行
- 每个处理器都看到前面修改后的最新结果
- 可返回部分补丁（`content`、`details`、`isError` 或 `usage`）；省略字段保持当前值

处理器内部的嵌套异步工作应使用 `ctx.signal`，这样按 Esc 可以取消扩展发起的模型调用、`fetch()` 和其他支持中止的操作。

```typescript
import { isBashToolResult } from "@earendil-works/pi-coding-agent";

pi.on("tool_result", async (event, ctx) => {
  // event.toolName, event.toolCallId, event.input
  // event.content, event.details, event.isError, event.usage

  if (isBashToolResult(event)) {
    // event.details is typed as BashToolDetails
  }

  const response = await fetch("https://example.com/summarize", {
    method: "POST",
    body: JSON.stringify({ content: event.content }),
    signal: ctx.signal,
  });

  // Modify result:
  return { content: [...], details: {...}, isError: false, usage: nestedModelUsage };
});
```

### 用户 Bash 事件

#### user_bash

用户执行 `!` 或 `!!` 命令时触发，**可以拦截**。

```typescript
import { createLocalBashOperations } from "@earendil-works/pi-coding-agent";

pi.on("user_bash", (event, ctx) => {
  // event.command - the bash command
  // event.excludeFromContext - true if !! prefix
  // event.cwd - working directory

  // Option 1: Provide custom operations (e.g., SSH)
  return { operations: remoteBashOps };

  // Option 2: Wrap pi's built-in local bash backend
  const local = createLocalBashOperations();
  return {
    operations: {
      exec(command, cwd, options) {
        return local.exec(`source ~/.profile\n${command}`, cwd, options);
      }
    }
  };

  // Option 3: Full replacement - return result directly
  return { result: { output: "...", exitCode: 0, cancelled: false, truncated: false } };
});
```

### 输入事件

#### input

收到用户输入后触发：扩展命令已经检查，但技能和模板尚未展开。事件看到原始输入，因此 `/skill:foo` 和 `/template` 还没有展开。

**处理顺序：**
1. 先检查扩展命令（`/cmd`）；命中后运行处理器，并跳过 input 事件
2. 发出 `input` 事件，可拦截、转换或直接处理
3. 未处理时，将技能命令（`/skill:name`）展开为技能内容
4. 仍未处理时，将提示词模板（`/template`）展开为模板内容
5. 开始智能体处理（`before_agent_start` 等）

```typescript
pi.on("input", async (event, ctx) => {
  // event.text - raw input (before skill/template expansion)
  // event.images - attached images, if any
  // event.source - "interactive" (typed), "rpc" (API), or "extension" (via sendUserMessage)
  // event.streamingBehavior - "steer" | "followUp" | undefined
  //   undefined when idle, "steer" for mid-stream interrupts,
  //   "followUp" for messages queued until the agent finishes

  // Transform: rewrite input before expansion
  if (event.text.startsWith("?quick "))
    return { action: "transform", text: `Respond briefly: ${event.text.slice(7)}` };

  // Handle: respond without LLM (extension shows its own feedback)
  if (event.text === "ping") {
    ctx.ui.notify("pong", "info");
    return { action: "handled" };
  }

  // Route by source: skip processing for extension-injected messages
  if (event.source === "extension") return { action: "continue" };

  // Intercept skill commands before expansion
  if (event.text.startsWith("/skill:")) {
    // Could transform, block, or let pass through
  }

  return { action: "continue" };  // Default: pass through to expansion
});
```

**结果：**
- `continue`：原样继续，处理器无返回值时默认如此
- `transform`：修改文本/图像后继续展开
- `handled`：完全跳过智能体；第一个返回该值的处理器生效

多个处理器的转换会串联。根据 `streamingBehavior` 路由的示例参见 [input-transform.ts](../examples/extensions/input-transform.ts) 和 [input-transform-streaming.ts](../examples/extensions/input-transform-streaming.ts)。

## ExtensionContext

所有处理器都会收到 `ctx: ExtensionContext`。

### ctx.ui

用于用户交互的 UI 方法，详见[自定义 UI](#自定义-ui)。

### ctx.mode

当前运行模式：`"tui"`、`"rpc"`、`"json"` 或 `"print"`。`custom()`、组件工厂、终端输入和直接 TUI 渲染等终端专用功能，应以 `ctx.mode === "tui"` 保护。

### ctx.hasUI

TUI 和 RPC 模式为 `true`，打印模式（`-p`）和 JSON 模式为 `false`。对 TUI 与 RPC 都能工作的对话框方法和只发不等方法，应先检查它；包括 `select`、`confirm`、`input`、`editor`、`notify`、`setStatus`、`setWidget`、`setTitle`、`setEditorText`。RPC 模式中部分 TUI 专用方法不执行操作或返回默认值，参见 [RPC 文档](rpc.zh-CN.md#扩展-ui-协议)。

### ctx.cwd

当前工作目录。

构造项目级配置路径时使用 `CONFIG_DIR_NAME`，不要硬编码 `.pi`；换品牌发行版可能使用不同的配置目录名称。

```typescript
import { CONFIG_DIR_NAME, type ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { join } from "node:path";

export default function (pi: ExtensionAPI) {
  pi.on("session_start", (_event, ctx) => {
    const projectConfigPath = join(ctx.cwd, CONFIG_DIR_NAME, "my-extension.json");
    // ...
  });
}
```

### ctx.isProjectTrusted()

返回当前会话上下文是否启用了项目级信任，包括临时信任决定和 CLI 覆盖，不仅是全局信任存储中的已保存决定。

读取只应在可信项目中生效的项目级扩展配置前，请先调用它。

### ctx.sessionManager

只读访问会话状态。完整 SessionManager API 和条目类型参见[会话格式](session-format.zh-CN.md)。

对于 `tool_call`，处理器运行前会同步到当前助手消息。并行工具模式下，仍不保证包含同一助手消息的兄弟工具结果。

```typescript
ctx.sessionManager.getEntries()             // All entries
ctx.sessionManager.getBranch()              // Current branch
ctx.sessionManager.buildContextEntries()    // Active branch entries with compaction applied
ctx.sessionManager.getLeafId()              // Current leaf entry ID
```

### ctx.modelRegistry / ctx.model / ctx.thinkingLevel / ctx.scopedModels

访问模型、提供商和解析后的认证。`ctx.modelRegistry.getProvider(id)` 返回最终 pi-ai 提供商；`getProviderAuth(id)` 无需已加载模型即可解析当前 API 密钥、请求头、base URL 和提供商范围环境。`ctx.model` 是活动模型，`ctx.thinkingLevel` 是当前有效思考级别。

`ctx.scopedModels` 是当前会话范围内的只读模型列表，与 `/scoped-models` 命令显示的集合相同。会话启动时，Pi 会根据 `--models` CLI 参数和 `enabledModels` 设置解析该列表：在可用模型目录中，使用 minimatch 匹配 `provider/modelId` 或不带提供商的 `modelId`。若未配置模型范围，该列表为空，表示所有可用模型均可使用。每一项形如 `{ model, thinkingLevel? }`；只有匹配模式显式指定了思考等级（例如 `anthropic/*:high`）时，`thinkingLevel` 才有值。需要构建与内置选择器一致的模型选择界面时，应使用该列表，而不是通过 `ctx.modelRegistry.getAvailable()` 枚举完整模型目录。

### ctx.signal

当前智能体的中止信号；没有活动轮次时为 `undefined`。

扩展处理器启动的嵌套工作若支持中止，应使用该信号，例如：
- `fetch(..., { signal: ctx.signal })`
- 接受 `signal` 的模型调用
- 接受 `AbortSignal` 的文件或进程辅助函数

`ctx.signal` 通常在 `tool_call`、`tool_result`、`message_update`、`turn_end` 等活动轮次事件中存在。
在会话事件、扩展命令和 Pi 空闲时触发的快捷键等非轮次上下文中，它通常为 `undefined`。

```typescript
pi.on("tool_result", async (event, ctx) => {
  const response = await fetch("https://example.com/api", {
    method: "POST",
    body: JSON.stringify(event),
    signal: ctx.signal,
  });

  const data = await response.json();
  return { details: data };
});
```

### ctx.isIdle() / ctx.abort() / ctx.hasPendingMessages()

流程控制辅助函数。Pi 正在处理智能体运行、自动重试、自动压缩重试或排队续接时，`ctx.isIdle()` 为 false。

### ctx.shutdown()

请求 Pi 平稳关闭。

- **交互模式：** 推迟到智能体空闲，即全部引导和后续消息处理完毕。
- **RPC 模式：** 推迟到下一次空闲，即当前命令响应完成、开始等待下一命令时。
- **打印模式：** 不执行操作；全部提示处理完后进程会自动退出。

退出前向全部扩展发出 `session_shutdown`。可在任意上下文中使用，包括事件处理器、工具、命令和快捷键。

```typescript
pi.on("tool_call", (event, ctx) => {
  if (isFatal(event.input)) {
    ctx.shutdown();
  }
});
```

### ctx.getContextUsage()

返回活动模型的当前上下文用量。优先使用最近一条助手消息的用量，再估算其后消息的 Token。

```typescript
const usage = ctx.getContextUsage();
if (usage && usage.tokens > 100_000) {
  // ...
}
```

### ctx.compact()

触发压缩但不等待完成。后续动作使用 `onComplete` 和 `onError`。

```typescript
ctx.compact({
  customInstructions: "Focus on recent changes",
  onComplete: (result) => {
    ctx.ui.notify("Compaction completed", "info");
  },
  onError: (error) => {
    ctx.ui.notify(`Compaction failed: ${error.message}`, "error");
  },
});
```

### ctx.getSystemPrompt()

返回 Pi 当前的系统提示词字符串。

- 在 `before_agent_start` 中，反映当前轮次截至此处串联的系统提示词修改。
- 不包含后续 `context` 对消息的修改。
- 不包含 `before_provider_request` 对载荷的改写。
- 如果后加载的扩展在本扩展之后运行，最终发送内容仍可能继续变化。

```typescript
pi.on("before_agent_start", (event, ctx) => {
  const prompt = ctx.getSystemPrompt();
  console.log(`System prompt length: ${prompt.length}`);
});
```

## ExtensionCommandContext

命令处理器接收 `ExtensionCommandContext`，它在 `ExtensionContext` 基础上增加会话控制方法。这些方法只对命令开放，因为从事件处理器调用可能造成死锁。

### ctx.getSystemPromptOptions()

返回 Pi 当前用于构建系统提示词的基础输入。

```typescript
const options = ctx.getSystemPromptOptions();
const contextPaths = options.contextFiles?.map((file) => file.path) ?? [];
```

其结构和可修改性与 `before_agent_start` 的 `event.systemPromptOptions` 相同，包括自定义提示词、活动工具、工具片段、提示词指导、追加的系统提示文本、工作目录、已加载上下文文件和技能。它可能包含上下文文件全文，应视为扩展内部敏感数据，不要暴露到命令列表、日志或自动补全元数据。

这里只报告当前基础提示输入，不包含逐轮 `before_agent_start` 的串联修改、后续 `context` 消息修改或 `before_provider_request` 载荷改写。

### ctx.waitForIdle()

等待智能体彻底稳定，包括自动重试、自动压缩重试和排队续接：

```typescript
pi.registerCommand("my-cmd", {
  handler: async (args, ctx) => {
    await ctx.waitForIdle();
    // Agent is now idle, safe to modify session
  },
});
```

### ctx.newSession(options?)

创建新会话：

```typescript
const parentSession = ctx.sessionManager.getSessionFile();
const kickoff = "Continue in the replacement session";

const result = await ctx.newSession({
  parentSession,
  setup: async (sm) => {
    sm.appendMessage({
      role: "user",
      content: [{ type: "text", text: "Context from previous session..." }],
      timestamp: Date.now(),
    });
  },
  withSession: async (ctx) => {
    // Use only the replacement-session ctx here.
    await ctx.sendUserMessage(kickoff);
  },
});

if (result.cancelled) {
  // An extension cancelled the new session
}
```

选项：
- `parentSession`：记录在新会话头中的父会话文件
- `setup`：在运行 `withSession` 前修改新会话的 `SessionManager`
- `withSession`：针对替换后的全新会话上下文执行切换后工作。不要使用闭包捕获的旧 `pi` 或命令 `ctx`，参见[会话替换生命周期与陷阱](#会话替换生命周期与陷阱)。

### ctx.fork(entryId, options?)

从指定条目分叉，创建新会话文件：

```typescript
const result = await ctx.fork("entry-id-123", {
  withSession: async (ctx) => {
    // Use only the replacement-session ctx here.
    ctx.ui.notify("Now in the forked session", "info");
  },
});
if (result.cancelled) {
  // An extension cancelled the fork
}

const cloneResult = await ctx.fork("entry-id-456", { position: "at" });
if (cloneResult.cancelled) {
  // An extension cancelled the clone
}
```

选项：
- `position: "before"`（默认）：在选中用户消息前分叉，并把该提示恢复到编辑器
- `position: "at"`：复制经过选中条目的活动路径，不恢复编辑器文本
- `withSession`：针对替换后的全新会话上下文执行切换后工作。不要使用闭包捕获的旧 `pi` 或命令 `ctx`，参见[会话替换生命周期与陷阱](#会话替换生命周期与陷阱)。

### ctx.navigateTree(targetId, options?)

导航到会话树中的其他位置：

```typescript
const result = await ctx.navigateTree("entry-id-456", {
  summarize: true,
  customInstructions: "Focus on error handling changes",
  replaceInstructions: false, // true = replace default prompt entirely
  label: "review-checkpoint",
});
```

选项：
- `summarize`：是否为被放弃分支生成摘要
- `customInstructions`：提供给摘要器的自定义指令
- `replaceInstructions`：为 true 时，用 `customInstructions` 替换默认提示，而不是追加
- `label`：附加到分支摘要条目的标签；不生成摘要时附加到目标条目

### ctx.switchSession(sessionPath, options?)

切换到其他会话文件：

```typescript
const result = await ctx.switchSession("/path/to/session.jsonl", {
  withSession: async (ctx) => {
    await ctx.sendUserMessage("Resume work in the replacement session");
  },
});
if (result.cancelled) {
  // An extension cancelled the switch via session_before_switch
}
```

选项：
- `withSession`：针对替换后的全新会话上下文执行切换后工作。不要使用闭包捕获的旧 `pi` 或命令 `ctx`，参见[会话替换生命周期与陷阱](#会话替换生命周期与陷阱)。

发现可用会话时，使用静态方法 `SessionManager.list()` 或 `SessionManager.listAll()`：

```typescript
import { SessionManager } from "@earendil-works/pi-coding-agent";

pi.registerCommand("switch", {
  description: "Switch to another session",
  handler: async (args, ctx) => {
    const sessions = await SessionManager.list(ctx.cwd);
    if (sessions.length === 0) return;
    const choice = await ctx.ui.select(
      "Pick session:",
      sessions.map(s => s.file),
    );
    if (choice) {
      await ctx.switchSession(choice, {
        withSession: async (ctx) => {
          ctx.ui.notify("Switched session", "info");
        },
      });
    }
  },
});
```

### 会话替换生命周期与陷阱

`withSession` 接收全新的 `ReplacedSessionContext`。它扩展 `ExtensionCommandContext`，并提供绑定到替换后会话的异步 `sendMessage()` 和 `sendUserMessage()`。

生命周期和常见陷阱：
- 只有旧会话发出 `session_shutdown`、旧运行时销毁、替换会话重新绑定且新扩展实例已收到 `session_start` 后，才运行 `withSession`。
- 回调仍在原始闭包中执行，不在新扩展实例内部；`withSession` 开始前，旧扩展实例可能已经完成关闭清理。
- 会话替换后，闭包捕获的旧 `pi` 或旧命令 `ctx` 中绑定会话的对象已经过期，使用会抛错。会话相关工作只能使用传给 `withSession` 的新 `ctx`。
- 此前提取的原始对象仍由扩展负责。例如替换前保存 `const sm = ctx.sessionManager`，它仍是旧 `SessionManager`，替换后不得复用。
- `withSession` 中的代码应假定 `session_shutdown` 已清除所有相关状态。只能捕获可安全跨关闭保留的纯数据，例如字符串、ID 和序列化配置。

安全模式：

```typescript
pi.registerCommand("handoff", {
  handler: async (_args, ctx) => {
    const kickoff = "Continue from the replacement session";
    await ctx.newSession({
      withSession: async (ctx) => {
        await ctx.sendUserMessage(kickoff);
      },
    });
  },
});
```

不安全模式：

```typescript
pi.registerCommand("handoff", {
  handler: async (_args, ctx) => {
    const oldSessionManager = ctx.sessionManager;
    await ctx.newSession({
      withSession: async (_ctx) => {
        // stale old objects: do not do this
        oldSessionManager.getSessionFile();
        pi.sendUserMessage("wrong");
      },
    });
  },
});
```

### ctx.reload()

执行与 `/reload` 相同的重载流程。

```typescript
pi.registerCommand("reload-runtime", {
  description: "Reload extensions, skills, prompts, themes, and context files",
  handler: async (_args, ctx) => {
    await ctx.reload();
    return;
  },
});
```

重要行为：
- `await ctx.reload()` 会为当前扩展运行时发出 `session_shutdown`
- 随后重新加载资源，发出 `session_start`（`reason: "reload"`）和 `resources_discover`（`reason: "reload"`）
- 当前命令处理器仍在旧调用帧中继续执行
- `await ctx.reload()` 之后的代码仍来自重载前版本
- 其后的代码不得假定旧版扩展内存状态仍有效
- 处理器返回后，后续命令、事件和工具调用使用新版扩展

为保证行为可预测，应把重载视为该处理器的终点：`await ctx.reload(); return;`。

工具使用 `ExtensionContext`，不能直接调用 `ctx.reload()`。可以注册一个命令作为重载入口，再提供一个工具，把该命令作为后续用户消息排队。

供大语言模型触发重载的工具示例：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  pi.registerCommand("reload-runtime", {
    description: "Reload extensions, skills, prompts, themes, and context files",
    handler: async (_args, ctx) => {
      await ctx.reload();
      return;
    },
  });

  pi.registerTool({
    name: "reload_runtime",
    label: "Reload Runtime",
    description: "Reload extensions, skills, prompts, themes, and context files",
    parameters: Type.Object({}),
    async execute() {
      pi.sendUserMessage("/reload-runtime", { deliverAs: "followUp" });
      return {
        content: [{ type: "text", text: "Queued /reload-runtime as a follow-up command." }],
      };
    },
  });
}
```

## ExtensionAPI 方法

### pi.on(event, handler)

订阅事件。事件类型和返回值参见[事件](#事件)。

### pi.registerTool(definition)

注册供大语言模型调用的自定义工具，详见[自定义工具](#自定义工具)。

扩展加载期间和启动后都能调用 `pi.registerTool()`，例如在 `session_start`、命令处理器或其他事件处理器中。新工具会立即刷新到当前会话，无需 `/reload` 即出现在 `pi.getAllTools()` 中，并可被大语言模型调用。

运行时通过 `pi.setActiveTools()` 启用或禁用工具，包括动态添加的工具。

设置 `promptSnippet` 可让自定义工具在 `Available tools` 中显示一行；设置 `promptGuidelines` 可在工具活动时向默认 `Guidelines` 追加工具专用条目。

**注意：** `promptGuidelines` 会不带工具名前缀地平铺到 `Guidelines`。每条规则必须明确写出所指工具，不要写“Use this tool when...”，因为模型无法知道“this”指哪个工具；应写“Use my_tool when...”。

完整示例参见 [dynamic-tools.ts](../examples/extensions/dynamic-tools.ts)。

```typescript
import { Type } from "typebox";
import { StringEnum } from "@earendil-works/pi-ai";

pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "What this tool does",
  promptSnippet: "Summarize or transform text according to action",
  promptGuidelines: ["Use my_tool when the user asks to summarize previously generated text."],
  parameters: Type.Object({
    action: StringEnum(["list", "add"] as const),
    text: Type.Optional(Type.String()),
  }),
  prepareArguments(args) {
    // Optional compatibility shim. Runs before schema validation.
    // Return the current schema shape, for example to fold legacy fields
    // into the modern parameter object.
    return args;
  },

  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // Stream progress
    onUpdate?.({ content: [{ type: "text", text: "Working..." }] });

    return {
      content: [{ type: "text", text: "Done" }],
      details: { result: "..." },
    };
  },

  // Optional: Custom rendering
  renderCall(args, theme, context) { ... },
  renderResult(result, options, theme, context) { ... },
});
```

### pi.sendMessage(message, options?)

向会话注入自定义消息。自定义消息会进入大语言模型上下文。只需在 TUI 持久显示、不应发给模型的内容，请使用 [`pi.appendEntry()`](#piappendentrycustomtype-data) 并配合 [`pi.registerEntryRenderer()`](#piregisterentryrenderercustomtype-renderer)。

```typescript
pi.sendMessage({
  customType: "my-extension",
  content: "Message text",
  display: true,
  details: { ... },
}, {
  triggerTurn: true,
  deliverAs: "steer",
});
```

**选项：**
- `deliverAs`：交付模式：
  - `"steer"`（默认）：流式输出期间排队；当前助手轮次完成工具调用后、下一次模型调用前交付
  - `"followUp"`：等待智能体完成，只有不再有工具调用时才交付
  - `"nextTurn"`：排队到下一条用户提示，不中断也不触发任何操作
- `triggerTurn: true`：智能体空闲时立即触发模型响应，只适用于 `"steer"` 和 `"followUp"`，`"nextTurn"` 会忽略

### pi.sendUserMessage(content, options?)

向智能体发送用户消息。不同于发送自定义消息的 `sendMessage()`，它会像用户亲自输入一样生成真实用户消息，并始终触发新轮次。

```typescript
// Simple text message
pi.sendUserMessage("What is 2+2?");

// With content array (text + images)
pi.sendUserMessage([
  { type: "text", text: "Describe this image:" },
  { type: "image", source: { type: "base64", mediaType: "image/png", data: "..." } },
]);

// During streaming - must specify delivery mode
pi.sendUserMessage("Focus on error handling", { deliverAs: "steer" });
pi.sendUserMessage("And then summarize", { deliverAs: "followUp" });

// Opt in to extension command dispatch and skill/prompt template expansion
pi.sendUserMessage("/review src/index.ts", { expandPromptTemplates: true });
```

**选项：**
- 智能体流式输出时必须指定 `deliverAs`：
  - `"steer"`：当前助手轮次完成工具调用后交付
  - `"followUp"`：等待智能体完成全部工具后交付
- `expandPromptTemplates`：分派扩展命令，并展开技能命令和提示词模板；默认 `false`

未流式输出时立即发送并触发新轮次；流式输出时未提供 `deliverAs` 会抛错。

完整示例参见 [send-user-message.ts](../examples/extensions/send-user-message.ts)。

### pi.appendEntry(customType, data?)

持久保存扩展数据。自定义条目不进入大语言模型上下文；交互模式下，与 `pi.registerEntryRenderer()` 配合后也可在聊天转录中渲染。

```typescript
pi.appendEntry("my-state", { count: 42 });
pi.appendEntry("status-card", { title: "Indexed files", count: 17 });

// Restore on reload
pi.on("session_start", async (_event, ctx) => {
  for (const entry of ctx.sessionManager.getEntries()) {
    if (entry.type === "custom" && entry.customType === "my-state") {
      // Reconstruct from entry.data
    }
  }
});
```

### pi.setSessionName(name)

设置会话显示名称，会话选择器将显示它，而不是首条消息。

```typescript
pi.setSessionName("Refactor auth module");
```

### pi.getSessionName()

获取当前会话名称；未设置时为空。

```typescript
const name = pi.getSessionName();
if (name) {
  console.log(`Session: ${name}`);
}
```

### pi.setLabel(entryId, label)

设置或清除条目标签。标签是用户定义的书签/导航标记，会显示在 `/tree` 选择器中。

```typescript
// Set a label
pi.setLabel(entryId, "checkpoint-before-refactor");

// Clear a label
pi.setLabel(entryId, undefined);

// Read labels via sessionManager
const label = ctx.sessionManager.getLabel(entryId);
```

标签持久保存在会话中，可跨重启。可用于标记对话树中的重要轮次或检查点。

### pi.registerCommand(name, options)

注册命令。

多个扩展注册同名命令时，Pi 全部保留，并按加载顺序分配数字调用后缀，例如 `/review:1`、`/review:2`。

```typescript
pi.registerCommand("stats", {
  description: "Show session statistics",
  handler: async (args, ctx) => {
    const count = ctx.sessionManager.getEntries().length;
    ctx.ui.notify(`${count} entries`, "info");
  }
});
```

可选：为 `/command ...` 添加参数自动补全：

```typescript
import type { AutocompleteItem } from "@earendil-works/pi-tui";

pi.registerCommand("deploy", {
  description: "Deploy to an environment",
  getArgumentCompletions: (prefix: string): AutocompleteItem[] | null => {
    const envs = ["dev", "staging", "prod"];
    const items = envs.map((e) => ({ value: e, label: e }));
    const filtered = items.filter((i) => i.value.startsWith(prefix));
    return filtered.length > 0 ? filtered : null;
  },
  handler: async (args, ctx) => {
    ctx.ui.notify(`Deploying: ${args}`, "info");
  },
});
```

### pi.getCommands()

获取当前会话中可通过 `prompt` 调用的斜杠命令，包括扩展命令、提示词模板和技能命令。
顺序与 RPC `get_commands` 一致：先扩展，再模板，最后技能。

```typescript
const commands = pi.getCommands();
const bySource = commands.filter((command) => command.source === "extension");
const userScoped = commands.filter((command) => command.sourceInfo.scope === "user");
```

每个条目的结构如下：

```typescript
{
  name: string; // Invokable command name without the leading slash. May be suffixed like "review:1"
  description?: string;
  source: "extension" | "prompt" | "skill";
  sourceInfo: {
    path: string;
    source: string;
    scope: "user" | "project" | "temporary";
    origin: "package" | "top-level";
    baseDir?: string;
  };
}
```

将 `sourceInfo` 作为权威来源字段，不要根据命令名称或临时解析路径推断归属。

不包含 `/model`、`/settings` 等内置交互命令。这些命令只在交互模式处理，
通过 `prompt` 发送不会执行。

### pi.registerMessageRenderer(customType, renderer)

为指定 `customType` 的自定义消息注册 TUI 渲染器。自定义消息由 `pi.sendMessage()` 创建，并进入大语言模型上下文。参见[自定义 UI](#自定义-ui)。

### pi.registerMarkdownTransformer(transformer)

为普通用户文本、助手文本和思考区块中的 Markdown 注册转换器。转换器按扩展加载顺序运行；每个转换器都会收到前一个转换器返回的 Markdown。整个转换链结束后，Pi 使用内置渲染器显示转换后的内容。

转换器接收 Markdown 字符串以及包含以下字段的上下文：

- `messageType`：`"user"`、`"assistant"` 或 `"assistant-thinking"`
- `isStreaming`：助手消息部分更新时为 `true`；用户消息、最终助手消息和恢复的消息为 `false`
- `availableWidth`：转换后的 Markdown 内容可使用的精确终端列数

返回转换后的 Markdown：

```typescript
pi.registerMarkdownTransformer((markdown, { messageType, isStreaming }) => {
  if (isStreaming || messageType === "assistant-thinking") return markdown;
  return markdown.replaceAll("-->", "→");
});
```

某个转换器抛错时，Pi 会保留此前已经得到的 Markdown，并继续运行下一个转换器。该钩子只影响显示：会话和模型上下文中的原始消息保持不变。新用户消息、助手流式更新、恢复的会话消息以及终端宽度变化都会触发它，因此转换器应保持同步且开销低。

### pi.registerEntryRenderer(customType, renderer)

为指定 `customType` 的自定义条目注册 TUI 渲染器。自定义条目由 `pi.appendEntry()` 创建，不进入大语言模型上下文。

```typescript
import { Box, Text } from "@earendil-works/pi-tui";

pi.registerEntryRenderer("status-card", (entry, { expanded }, theme) => {
  const data = entry.data as { title: string; count: number };
  const box = new Box(1, 1, (text) => theme.bg("customMessageBg", text));
  box.addChild(new Text(`${theme.bold(data.title)}: ${data.count}`));
  if (expanded) {
    box.addChild(new Text(theme.fg("dim", JSON.stringify(data, null, 2))));
  }
  return box;
});

pi.appendEntry("status-card", { title: "Indexed files", count: 17 });
```

### pi.registerShortcut(shortcut, options)

注册键盘快捷键。格式和内置快捷键参见[快捷键文档](keybindings.zh-CN.md)。

```typescript
pi.registerShortcut("ctrl+shift+p", {
  description: "Toggle plan mode",
  handler: async (ctx) => {
    ctx.ui.notify("Toggled!");
  },
});
```

### pi.registerFlag(name, options)

注册 CLI 参数。

```typescript
pi.registerFlag("plan", {
  description: "Start in plan mode",
  type: "boolean",
  default: false,
});

// Check value
if (pi.getFlag("plan")) {
  // Plan mode enabled
}
```

### pi.exec(command, args, options?)

执行 Shell 命令。

```typescript
const result = await pi.exec("git", ["status"], { signal, timeout: 5000 });
// result.stdout, result.stderr, result.code, result.killed
```

### pi.getActiveTools() / pi.getAllTools() / pi.setActiveTools(names)

管理活动工具，内置工具和动态注册工具均适用。`pi.getActiveTools()` 以 `string[]` 返回活动工具名称；`pi.getAllTools()` 返回全部已配置工具的元数据。

```typescript
const active = pi.getActiveTools(); // ["read", "bash", ...]
const all = pi.getAllTools();
// all = [{
//   name: "read",
//   description: "Read file contents...",
//   parameters: ...,
//   promptGuidelines: ["Use read to examine files instead of cat or sed."],
//   sourceInfo: { path: "<builtin:read>", source: "builtin", scope: "temporary", origin: "top-level" }
// }, ...]
const builtinTools = all.filter((t) => t.sourceInfo.source === "builtin");
const extensionTools = all.filter((t) => t.sourceInfo.source !== "builtin" && t.sourceInfo.source !== "sdk");
pi.setActiveTools([...new Set([...active, "my_custom_tool"])]); // Keep current tools and enable my_custom_tool
pi.setActiveTools(["read", "bash"]); // Switch to read-only
```

`pi.getAllTools()` 返回 `name`、`description`、`parameters`、`promptGuidelines` 和 `sourceInfo`。

常见 `sourceInfo.source` 值：
- `builtin`：内置工具
- `sdk`：通过 `createAgentSession({ customTools })` 传入的工具
- 扩展注册工具对应的扩展来源元数据

### pi.setModel(model)

设置当前模型。模型没有可用 API 密钥时返回 `false`。自定义模型配置参见[模型文档](models.zh-CN.md)。

```typescript
const model = ctx.modelRegistry.find("anthropic", "claude-sonnet-4-5");
if (model) {
  const success = await pi.setModel(model);
  if (!success) {
    ctx.ui.notify("No API key for this model", "error");
  }
}
```

### pi.getThinkingLevel() / pi.setThinkingLevel(level)

获取或设置思考级别。级别会限制在模型能力范围内，不支持推理的模型始终为 `"off"`。变化时发出 `thinking_level_select`。

```typescript
const current = pi.getThinkingLevel();  // "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max"
pi.setThinkingLevel("high");
```

### pi.events

用于扩展间通信的共享事件总线：

```typescript
pi.events.on("my:event", (data) => { ... });
pi.events.emit("my:event", { ... });
```

### pi.registerProvider(name, config)

动态注册或覆盖模型提供商，适用于代理、自定义端点或团队统一模型配置。

扩展工厂执行期间的调用会排队，待运行器初始化后应用；初始加载阶段后，例如用户完成设置流程的命令处理器中调用，会立即生效，无需 `/reload`。

动态提供商可以实现 `refreshModels`。Pi 在刷新模型时调用它，把返回列表同步发布到提供商，并传入标准凭据、已存目录、网络和信号上下文。扩展可以通过带代次校验的 `context.publish({ persist: entry })` 决定是否持久化目录元数据；llama.cpp 等实时服务器可以直接返回模型而不持久化。

`context.signal` 始终是具体信号，提供商回调必须把它传给阻塞 I/O。公开的 `ModelRuntime.refresh()` 和 `ModelRegistry.refresh()` 接受可选信号；省略时不设时限，由扩展和应用自行选择截止时间。即使提供商忽略信号，取消仍会停止调用方等待，但只有提供商配合才能停止底层工作。

需要原生提供商认证、筛选、刷新或流行为的扩展，可注册来自 `@earendil-works/pi-ai` 的完整 `Provider`。该提供商成为组合基础，`models.json` 覆盖仍叠加在它之上。

```typescript
import { createProvider, openAICompletionsApi } from "@earendil-works/pi-ai";

const provider = createProvider({
  id: "local-server",
  name: "Local Server",
  baseUrl: "http://localhost:8080/v1",
  auth: {
    apiKey: {
      name: "Local server setup",
      async login(interaction) {
        return {
          type: "api_key",
          key: await interaction.prompt({ type: "secret", message: "API key" }),
        };
      },
      async resolve({ credential }) {
        return credential?.key
          ? { auth: { apiKey: credential.key }, source: "stored API key" }
          : undefined;
      },
    },
  },
  models: [],
  api: openAICompletionsApi(),
});

pi.registerProvider(provider);

// Register a new provider with custom models
pi.registerProvider("my-proxy", {
  name: "My Proxy",
  baseUrl: "https://proxy.example.com",
  apiKey: "$PROXY_API_KEY",  // env var reference
  api: "anthropic-messages",
  models: [
    {
      id: "claude-sonnet-4-20250514",
      name: "Claude 4 Sonnet (proxy)",
      reasoning: false,
      input: ["text", "image"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 200000,
      maxTokens: 16384
    }
  ]
});

// Register a live llama.cpp catalog without persisting discovered models
pi.registerProvider("llama.cpp", {
  baseUrl: "http://localhost:8080/v1",
  apiKey: "local",
  api: "openai-completions",
  async refreshModels({ signal }) {
    const response = await fetch("http://localhost:8080/v1/models", { signal });
    const { data } = await response.json();
    return data.map(({ id }) => ({
      id,
      name: id,
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 128000,
      maxTokens: 16384
    }));
  }
});

// Override baseUrl for an existing provider (keeps all models)
pi.registerProvider("anthropic", {
  baseUrl: "https://proxy.example.com"
});

// Register provider with OAuth support for /login
pi.registerProvider("corporate-ai", {
  baseUrl: "https://ai.corp.com",
  api: "openai-responses",
  models: [...],
  oauth: {
    name: "Corporate AI (SSO)",
    async login(callbacks) {
      // Custom OAuth flow
      callbacks.onAuth({ url: "https://sso.corp.com/..." });
      const code = await callbacks.onPrompt({ message: "Enter code:" });
      return { refresh: code, access: code, expires: Date.now() + 3600000 };
    },
    async refreshToken(credentials, signal) {
      signal.throwIfAborted();
      // Refresh logic
      return credentials;
    },
    getApiKey(credentials) {
      return credentials.access;
    }
  }
});
```

对象形式接受完整 pi-ai `Provider`，包括原生 `auth`、`getModels`、`refreshModels`、`filterModels`、`stream` 和 `streamSimple` 行为。

**旧版配置选项：**
- `name`：提供商在 `/login` 等界面中的显示名称
- `baseUrl`：API 端点 URL；定义模型时必填
- `apiKey`：API 密钥字面量、环境变量插值（`$ENV_VAR` 或 `${ENV_VAR}`）或前置 `!command`；定义模型时必填，提供 `oauth` 时除外。`$$` 转义 `$`，`$!` 表示字面量 `!` 且不执行命令
- `api`：API 类型，如 `"anthropic-messages"`、`"openai-completions"`、`"openai-responses"`
- `headers`：请求中包含的自定义请求头
- `authHeader`：为 true 时自动添加 `Authorization: Bearer` 请求头
- `models`：模型定义数组；提供后替换该提供商的全部现有模型。单个模型可通过 `baseUrl` 覆盖提供商端点
- `refreshModels`：异步动态发现回调；返回模型替换扩展提供的模型。`context.stored` 包含持久化的提供商快照；只有更新后的目录数据需要持久化时，才使用带代次校验的 `context.publish({ persist: entry })`。使用 `persist: null` 可删除该快照
- `oauth`：支持 `/login` 的 OAuth 提供商配置；提供后会出现在登录菜单
- `streamSimple`：非标准 API 的自定义流式实现

自定义流 API、OAuth 细节和模型定义参考参见[自定义提供商](custom-provider.zh-CN.md)。

### pi.unregisterProvider(name)

移除已注册提供商及其模型。被覆盖的内置模型会恢复；未注册该提供商时不产生影响。

与 `registerProvider` 相同，初始加载阶段后调用会立即生效，无需 `/reload`。

```typescript
pi.registerCommand("my-setup-teardown", {
  description: "Remove the custom proxy provider",
  handler: async (_args, _ctx) => {
    pi.unregisterProvider("my-proxy");
  },
});
```

## 状态管理

有状态扩展应把状态存入工具结果的 `details`，以正确支持分支：

```typescript
export default function (pi: ExtensionAPI) {
  let items: string[] = [];

  // Reconstruct state from session
  pi.on("session_start", async (_event, ctx) => {
    items = [];
    for (const entry of ctx.sessionManager.getBranch()) {
      if (entry.type === "message" && entry.message.role === "toolResult") {
        if (entry.message.toolName === "my_tool") {
          items = entry.message.details?.items ?? [];
        }
      }
    }
  });

  pi.registerTool({
    name: "my_tool",
    // ...
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      items.push("new item");
      return {
        content: [{ type: "text", text: "Added" }],
        details: { items: [...items] },  // Store for reconstruction
      };
    },
  });
}
```

## 自定义工具

通过 `pi.registerTool()` 注册供大语言模型调用的工具。工具会出现在系统提示词中，并可自定义渲染。

使用 `promptSnippet` 在默认系统提示词的 `Available tools` 中添加一行简短说明；省略时，自定义工具不会出现在该部分。

使用 `promptGuidelines` 向默认系统提示词的 `Guidelines` 添加工具专用规则。只有工具处于活动状态时才包含，例如调用 `pi.setActiveTools([...])` 后。

**注意：** `promptGuidelines` 不带工具名前缀或分组地平铺到 `Guidelines`。每条规则必须明确写出工具名称；不要写“Use this tool when...”，应写“Use my_tool when...”。

注意：部分模型会在工具路径参数中带上 `@` 前缀。内置工具解析路径前会移除开头的 `@`；自定义工具如接受路径，也应做同样规范化。

自定义工具修改文件时，应使用 `withFileMutationQueue()`，加入与内置 `edit`、`write` 相同的逐文件队列。工具默认并行执行；不排队时，两个工具可能读取同一旧内容、分别计算更新，最终后写入者覆盖前者。

例如同一助手轮次中，自定义工具与内置 `edit` 都修改 `foo.ts`。自定义工具未加入队列时，两者都会读取原文件并分别修改，最终其中一项修改会丢失。

传给 `withFileMutationQueue()` 的必须是真实目标路径，不是原始用户参数。先相对于 `ctx.cwd` 或工具工作目录解析为绝对路径。现有文件会通过 `realpath()` 规范化，使指向同一文件的符号链接共享队列；新文件尚无法 realpath，因此回退到解析后的绝对路径。

应把该目标上的整个修改窗口放入队列，包括读取—修改—写入逻辑，而不只是最后写入。

```typescript
import { withFileMutationQueue } from "@earendil-works/pi-coding-agent";
import { mkdir, readFile, writeFile } from "node:fs/promises";
import { dirname, resolve } from "node:path";

async execute(_toolCallId, params, _signal, _onUpdate, ctx) {
  const absolutePath = resolve(ctx.cwd, params.path);

  return withFileMutationQueue(absolutePath, async () => {
    await mkdir(dirname(absolutePath), { recursive: true });
    const current = await readFile(absolutePath, "utf8");
    const next = current.replace(params.oldText, params.newText);
    await writeFile(absolutePath, next, "utf8");

    return {
      content: [{ type: "text", text: `Updated ${params.path}` }],
      details: {},
    };
  });
}
```

### 工具定义

```typescript
import { Type } from "typebox";
import { StringEnum } from "@earendil-works/pi-ai";
import { Text } from "@earendil-works/pi-tui";

pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "What this tool does (shown to LLM)",
  promptSnippet: "List or add items in the project todo list",
  promptGuidelines: [
    "Use my_tool for todo planning instead of direct file edits when the user asks for a task list."
  ],
  parameters: Type.Object({
    action: StringEnum(["list", "add"] as const),  // Use StringEnum for Google compatibility
    text: Type.Optional(Type.String()),
  }),
  prepareArguments(args) {
    if (!args || typeof args !== "object") return args;
    const input = args as { action?: string; oldAction?: string };
    if (typeof input.oldAction === "string" && input.action === undefined) {
      return { ...input, action: input.oldAction };
    }
    return args;
  },

  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // Check for cancellation
    if (signal?.aborted) {
      return { content: [{ type: "text", text: "Cancelled" }] };
    }

    // Stream progress updates
    onUpdate?.({
      content: [{ type: "text", text: "Working..." }],
      details: { progress: 50 },
    });

    // Run commands via pi.exec (captured from extension closure)
    const result = await pi.exec("some-command", [], { signal });

    // Return result
    return {
      content: [{ type: "text", text: "Done" }],  // Sent to LLM
      details: { data: result },                   // For rendering & state
      // usage: nestedModelResponse.usage,          // Optional nested LLM usage
      // Optional: stop after this tool batch when every finalized tool result
      // in the batch also returns terminate: true.
      terminate: true,
    };
  },

  // Optional: Custom rendering
  renderCall(args, theme, context) { ... },
  renderResult(result, options, theme, context) { ... },
});
```

**用量统计：** 工具内部调用大语言模型时，应把合并后的 `Usage` 作为 `usage` 返回。Pi 会把它保存到工具结果，并计入页脚、`/session` 和 RPC 会话总计；`tool_result` 处理器可以检查或替换。

**报告错误：** 要把工具执行标为失败并以 `isError: true` 报告给模型，应从 `execute` 抛出错误。无论返回对象包含什么属性，正常返回都不会设置错误标志。

**提前终止：** 从 `execute()` 返回 `terminate: true`，可提示在当前工具批次后跳过自动后续模型调用。只有批次中每个最终工具结果都要求终止时才生效。智能体以最终结构化输出工具调用结束的最小示例参见 [structured-output.ts](../examples/extensions/structured-output.ts)。

```typescript
// Correct: throw to signal an error
async execute(toolCallId, params) {
  if (!isValid(params.input)) {
    throw new Error(`Invalid input: ${params.input}`);
  }
  return { content: [{ type: "text", text: "OK" }], details: {} };
}
```

**注意：** 字符串枚举使用 `@earendil-works/pi-ai` 的 `StringEnum`。`Type.Union`/`Type.Literal` 与 Google API 不兼容。

**参数准备：** `prepareArguments(args)` 可选；若定义，会在结构校验和 `execute()` 前运行。恢复旧会话时，如果已保存的工具调用参数不再符合当前结构，可用它兼容旧输入并返回待校验对象。公开结构仍应严格，不要为了旧会话而向 `parameters` 添加弃用字段。

例如旧会话可能包含顶层 `oldText`、`newText` 的 `edit` 调用，而当前结构只接受 `edits: [{ oldText, newText }]`。

```typescript
pi.registerTool({
  name: "edit",
  label: "Edit",
  description: "Edit a single file using exact text replacement",
  parameters: Type.Object({
    path: Type.String(),
    edits: Type.Array(
      Type.Object({
        oldText: Type.String(),
        newText: Type.String(),
      }),
    ),
  }),
  prepareArguments(args) {
    if (!args || typeof args !== "object") return args;

    const input = args as {
      path?: string;
      edits?: Array<{ oldText: string; newText: string }>;
      oldText?: unknown;
      newText?: unknown;
    };

    if (typeof input.oldText !== "string" || typeof input.newText !== "string") {
      return args;
    }

    return {
      ...input,
      edits: [...(input.edits ?? []), { oldText: input.oldText, newText: input.newText }],
    };
  },
  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // params now matches the current schema
    return {
      content: [{ type: "text", text: `Applying ${params.edits.length} edit block(s)` }],
      details: {},
    };
  },
});
```

### 覆盖内置工具

扩展可以注册同名工具来覆盖内置工具（`read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find`、`ls`）。交互模式会显示警告。

```bash
# Extension's read tool replaces built-in read
pi -e ./tool-override.ts
```

也可以使用 `--no-builtin-tools` 启动时禁用全部内置工具，同时保留扩展工具：
```bash
# No built-in tools, only extension tools
pi --no-builtin-tools -e ./my-extension.ts
```

带日志和访问控制的完整 `read` 覆盖示例参见 [tool-override.ts](../examples/extensions/tool-override.ts)。

**渲染：** 内置渲染器按槽位继承，执行覆盖和渲染覆盖互不相关。覆盖工具省略 `renderCall` 时沿用内置 `renderCall`，省略 `renderResult` 时沿用内置 `renderResult`；两者都省略时自动沿用完整内置渲染器，包括语法高亮和差异显示。因此可以只为日志或访问控制包装内置工具，无需重写界面。

**提示词元数据：** `promptSnippet` 和 `promptGuidelines` 不从内置工具继承。需要保留时，必须在覆盖工具上显式定义。

**实现必须严格匹配原结果结构**，包括 `details` 类型；界面和会话逻辑依赖这些结构进行渲染和状态跟踪。

内置工具实现：
- [read.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/read.ts)：`ReadToolDetails`
- [bash.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/bash.ts)：`BashToolDetails`
- [powershell.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/powershell.ts)：`PowerShellToolDetails`
- [edit.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/edit.ts)
- [write.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/write.ts)
- [grep.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/grep.ts)：`GrepToolDetails`
- [find.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/find.ts)：`FindToolDetails`
- [ls.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/tools/ls.ts)：`LsToolDetails`

### 远程执行

内置工具支持可插拔操作，可委托给 SSH、容器等远程系统：

```typescript
import { createReadTool, createBashTool, type ReadOperations } from "@earendil-works/pi-coding-agent";

// Create tool with custom operations
const remoteRead = createReadTool(cwd, {
  operations: {
    readFile: (path) => sshExec(remote, `cat ${path}`),
    access: (path) => sshExec(remote, `test -r ${path}`).then(() => {}),
  }
});

// Register, checking flag at execution time
pi.registerTool({
  ...remoteRead,
  async execute(id, params, signal, onUpdate, _ctx) {
    const ssh = getSshConfig();
    if (ssh) {
      const tool = createReadTool(cwd, { operations: createRemoteOps(ssh) });
      return tool.execute(id, params, signal, onUpdate);
    }
    return localRead.execute(id, params, signal, onUpdate);
  },
});
```

**操作接口：** `ReadOperations`、`WriteOperations`、`EditOperations`、`BashOperations`、`PowerShellOperations`、`LsOperations`、`GrepOperations`、`FindOperations`

处理 `user_bash` 时，扩展可复用 Pi 的本地 Shell 后端 `createLocalBashOperations()`，无需自行实现本地进程启动、Shell 解析和进程树终止。

`bash` 和 `powershell` 工具也支持 spawn 钩子，可在执行前调整命令、工作目录或环境变量：

```typescript
import { createBashTool } from "@earendil-works/pi-coding-agent";

const bashTool = createBashTool(cwd, {
  spawnHook: ({ command, cwd, env }) => ({
    command: `source ~/.profile\n${command}`,
    cwd: `/mnt/sandbox${cwd}`,
    env: { ...env, CI: "1" },
  }),
});
```

`createBashTool()` 和 `createPowerShellTool()` 通过 `PI_SESSION_ID`、`PI_SESSION_FILE`、`PI_PROVIDER`、`PI_MODEL`、`PI_REASONING_LEVEL` 向命令暴露当前会话。注入发生在 `spawnHook` 前，因此钩子会在 `env` 中收到这些值；像示例一样展开现有环境即可保留。设置 `exposeSessionEnvironment: false` 可禁用：

```typescript
const bashTool = createBashTool(cwd, {
  exposeSessionEnvironment: false,
});
```

变量语义参见[Shell 工具的会话环境](environment-variables.zh-CN.md#shell-工具的会话环境)。包含 `--ssh` 参数的完整 SSH 示例参见 [ssh.ts](../examples/extensions/ssh.ts)。

### 输出截断

**工具必须截断输出**，避免挤爆大语言模型上下文。输出过大可能导致：
- 上下文溢出（提示过长）
- 压缩失败
- 模型表现下降

内置限制为 **50 KB**（约一万 Token）或 **2,000 行**，以先达到者为准。请使用导出的截断工具：

```typescript
import {
  truncateHead,      // Keep first N lines/bytes (good for file reads, search results)
  truncateTail,      // Keep last N lines/bytes (good for logs, command output)
  truncateLine,      // Truncate a single line to maxBytes with ellipsis
  formatSize,        // Human-readable size (e.g., "50KB", "1.5MB")
  DEFAULT_MAX_BYTES, // 50KB
  DEFAULT_MAX_LINES, // 2000
} from "@earendil-works/pi-coding-agent";

async execute(toolCallId, params, signal, onUpdate, ctx) {
  const output = await runCommand();

  // Apply truncation
  const truncation = truncateHead(output, {
    maxLines: DEFAULT_MAX_LINES,
    maxBytes: DEFAULT_MAX_BYTES,
  });

  let result = truncation.content;

  if (truncation.truncated) {
    // Write full output to temp file
    const tempFile = writeTempFile(output);

    // Inform the LLM where to find complete output
    result += `\n\n[Output truncated: ${truncation.outputLines} of ${truncation.totalLines} lines`;
    result += ` (${formatSize(truncation.outputBytes)} of ${formatSize(truncation.totalBytes)}).`;
    result += ` Full output saved to: ${tempFile}]`;
  }

  return { content: [{ type: "text", text: result }] };
}
```

**要点：**
- 开头更重要的内容（搜索结果、文件读取）使用 `truncateHead`
- 结尾更重要的内容（日志、命令输出）使用 `truncateTail`
- 始终告知模型输出已截断，以及完整版本的位置
- 在工具说明中写明截断限制

正确包装 `rg`（ripgrep）并截断输出的完整示例参见 [truncated-tool.ts](../examples/extensions/truncated-tool.ts)。

### 多个工具

一个扩展可注册多个工具并共享状态：

```typescript
export default function (pi: ExtensionAPI) {
  let connection = null;

  pi.registerTool({ name: "db_connect", ... });
  pi.registerTool({ name: "db_query", ... });
  pi.registerTool({ name: "db_close", ... });

  pi.on("session_shutdown", async () => {
    connection?.close();
  });
}
```

### 自定义渲染

工具可以提供 `renderCall` 和 `renderResult` 自定义 TUI 显示。完整组件 API 参见 [TUI 文档](tui.zh-CN.md)；工具行组合方式参见 [tool-execution.ts](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/modes/interactive/components/tool-execution.ts)。

默认情况下，工具输出包在负责内边距和背景的 `Box` 中。定义的 `renderCall` 或 `renderResult` 必须返回 `Component`。某个槽位没有渲染器时，`tool-execution.ts` 会为该槽位使用回退渲染。

工具需要自行渲染外壳时设置 `renderShell: "self"`，而不使用默认 `Box`。它适合必须完全控制框架或背景的大型预览，使工具结束后仍保持视觉稳定。

```typescript
pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "Custom shell example",
  parameters: Type.Object({}),
  renderShell: "self",
  async execute() {
    return { content: [{ type: "text", text: "ok" }], details: undefined };
  },
  renderCall(args, theme, context) {
    return new Text(theme.fg("accent", "my custom shell"), 0, 0);
  },
});
```

`renderCall` 和 `renderResult` 都会收到包含以下字段的 `context`：
- `args`：当前工具调用参数
- `state`：`renderCall` 与 `renderResult` 共享的行内状态
- `lastComponent`：该槽位上次返回的组件，可能为空
- `invalidate()`：请求重新渲染该工具行
- `toolCallId`、`cwd`、`executionStarted`、`argsComplete`、`isPartial`、`expanded`、`showImages`、`isError`

需要跨槽位共享状态时使用 `context.state`；若要跨多次渲染复用并修改同一组件，应把槽位本地缓存保存在返回的组件实例上。

#### renderCall

渲染工具调用或标题：

```typescript
import { Text } from "@earendil-works/pi-tui";

renderCall(args, theme, context) {
  const text = (context.lastComponent as Text | undefined) ?? new Text("", 0, 0);
  let content = theme.fg("toolTitle", theme.bold("my_tool "));
  content += theme.fg("muted", args.action);
  if (args.text) {
    content += " " + theme.fg("dim", `"${args.text}"`);
  }
  text.setText(content);
  return text;
}
```

#### renderResult

渲染工具结果或输出：

```typescript
renderResult(result, { expanded, isPartial }, theme, context) {
  if (isPartial) {
    return new Text(theme.fg("warning", "Processing..."), 0, 0);
  }

  if (result.details?.error) {
    return new Text(theme.fg("error", `Error: ${result.details.error}`), 0, 0);
  }

  let text = theme.fg("success", "✓ Done");
  if (expanded && result.details?.items) {
    for (const item of result.details.items) {
      text += "\n  " + theme.fg("dim", item);
    }
  }
  return new Text(text, 0, 0);
}
```

如果某个槽位有意不显示内容，返回空的 `Component`，例如空 `Container`。

#### 快捷键提示

使用 `keyHint()` 显示遵循当前快捷键配置的提示：

```typescript
import { keyHint } from "@earendil-works/pi-coding-agent";

renderResult(result, { expanded }, theme, context) {
  let text = theme.fg("success", "✓ Done");
  if (!expanded) {
    text += ` (${keyHint("app.tools.expand", "to expand")})`;
  }
  return new Text(text, 0, 0);
}
```

可用函数：
- `keyHint(keybinding, description)`：格式化 `"app.tools.expand"`、`"tui.select.confirm"` 等已配置快捷键 ID
- `keyText(keybinding)`：返回快捷键 ID 对应的原始按键文本
- `rawKeyHint(key, description)`：格式化原始按键字符串

使用带命名空间的快捷键 ID：
- coding-agent 使用 `app.*`，如 `app.tools.expand`、`app.editor.external`、`app.session.rename`
- 共享 TUI 使用 `tui.*`，如 `tui.select.confirm`、`tui.select.cancel`、`tui.input.tab`

完整快捷键 ID 和默认值参见[快捷键文档](keybindings.zh-CN.md)。`keybindings.json` 使用同一组命名空间 ID。

自定义编辑器和 `ctx.ui.custom()` 组件会收到注入的 `keybindings: KeybindingsManager`，应直接使用它，不要调用 `getKeybindings()` 或 `setKeybindings()`。

#### 最佳实践

- 使用内边距 `(0, 0)` 的 `Text`，默认 Box 会处理内边距
- 多行内容使用 `\n`
- 处理 `isPartial` 以显示流式进度
- 支持 `expanded` 按需显示详情
- 默认视图保持紧凑
- 在 `renderResult` 中直接读取 `context.args`，不要复制到 `context.state`
- `context.state` 只保存必须在调用和结果槽位间共享的数据
- 同一组件实例可原地更新时复用 `context.lastComponent`
- 只有默认盒式外壳妨碍需求时才用 `renderShell: "self"`；自渲染模式下工具自行负责边框、内边距和背景

#### 回退行为

槽位渲染器未定义或抛错时：
- `renderCall`：显示工具名称
- `renderResult`：显示 `content` 中的原始文本

### 动态加载工具

扩展可以注册大量工具，但初始只激活少量工具。工具执行期间再通过 `pi.setActiveTools()` 添加更多工具。Pi 会识别纯新增变化，把新可用工具名称记录到该工具结果上，并在下一次模型请求前应用新的活动集合。

该机制适用于全部模型。原生支持延迟加载的模型会保持稳定的提示词前缀，并在工具结果位置加载新定义；其他模型采用下述回退方式。

生命周期：

1. 通过 `pi.registerTool()` 注册全部工具，使其出现在 `pi.getAllTools()` 中。
2. 保持 `search_tools` 等加载器工具活动，待搜索工具则保持非活动。
3. 加载器执行期间调用 `pi.setActiveTools([...currentTools, ...matchingTools])`。变化必须纯新增；同一次调用不要移除当前活动工具。
4. Pi 在加载器工具结果上记录新增工具。
5. 下一次模型响应前，Pi 在支持时使用原生延迟加载暴露新增定义，否则使用常规活动工具列表。

无需返回提供商特有工具引用，也无需把加载器标成特殊搜索工具；活动工具变化就是信号。传给 `pi.setActiveTools()` 的名称必须已经注册，未知名称会被忽略。

#### 原生支持延迟加载的模型

- **Anthropic**
  - **模型：** Sonnet、Opus、Fable 4.5 及以上版本，不含 Haiku
  - **原生表示：** 延迟定义使用 `defer_loading`，加载点使用 `tool_reference` 内容
- **OpenAI**
  - **模型：** `gpt-5.4` 及更新系列
  - **原生表示：** Pi 在加载点加入已完成的客户端 `tool_search_call` 和 `tool_search_output` 项

经验证的自定义模型或代理可以启用原生处理：`anthropic-messages` 设置 `compat.supportsToolReferences: true`；`openai-responses` 和 `openai-codex-responses` 设置 `compat.supportsToolSearch: true`。除非端点和模型确实接受相应原生协议，否则保持禁用。

#### 回退行为

对其他全部模型和提供商，动态激活仍能工作：Pi 会在下一请求中按常规方式发送当前完整活动工具列表。模型可以调用新激活工具，但新增定义可能使提供商缓存的提示词前缀失效。

活动集合不是纯新增，例如用一组工具替换另一组时，Pi 也采用该安全回退。工具移除仍可用，但不使用延迟加载。

要获得最佳缓存效果，应让加载器工具在整个会话中保持活动，并只增加工具，不替换集合。激活带 `promptSnippet` 或 `promptGuidelines` 的工具会重建系统提示词，即使提供商支持延迟结构，也可能使前缀失效。延迟加载工具通常只应依赖自身 `description`，省略仅在活动时加入的提示词元数据。

#### 搜索工具示例

以下扩展注册两个可搜索工具，将其从初始活动集合移除，只保留 `search_tools` 作为加载器。示例使用简单关键词匹配，也可以换成 BM25、Embedding、远程目录或项目专用路由。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

const SEARCHABLE_TOOL_NAMES = new Set(["lookup_weather", "search_issues"]);

export default function (pi: ExtensionAPI) {
  pi.registerTool({
    name: "lookup_weather",
    label: "Lookup Weather",
    description: "Look up the current weather for a city",
    parameters: Type.Object({ city: Type.String() }),
    async execute(_toolCallId, params) {
      return {
        content: [{ type: "text", text: `Weather for ${params.city}: sunny` }],
        details: {},
      };
    },
  });

  pi.registerTool({
    name: "search_issues",
    label: "Search Issues",
    description: "Search project issues by keyword",
    parameters: Type.Object({ query: Type.String() }),
    async execute(_toolCallId, params) {
      return {
        content: [{ type: "text", text: `No open issues matching ${params.query}` }],
        details: {},
      };
    },
  });

  pi.registerTool({
    name: "search_tools",
    label: "Search Tools",
    description: "Search for and enable tools relevant to a task",
    promptSnippet: "Search for additional tools when the active tools cannot perform the task",
    promptGuidelines: [
      "Use search_tools when a task requires a capability that is not currently available.",
    ],
    parameters: Type.Object({
      query: Type.String({ description: "Capability or task to search for" }),
      limit: Type.Optional(Type.Integer({ minimum: 1, maximum: 10 })),
    }),
    async execute(_toolCallId, params) {
      const terms = params.query.toLowerCase().split(/[^a-z0-9]+/).filter(Boolean);
      const matches = pi.getAllTools()
        .filter((tool) => SEARCHABLE_TOOL_NAMES.has(tool.name))
        .map((tool) => ({
          tool,
          score: terms.reduce(
            (score, term) =>
              score + (`${tool.name} ${tool.description}`.toLowerCase().includes(term) ? 1 : 0),
            0,
          ),
        }))
        .filter((match) => match.score > 0)
        .sort((a, b) => b.score - a.score)
        .slice(0, params.limit ?? 3)
        .map((match) => match.tool.name);

      if (matches.length === 0) {
        return {
          content: [{ type: "text", text: `No tools found for: ${params.query}` }],
          details: { matches: [] },
        };
      }

      const active = pi.getActiveTools();
      const added = matches.filter((name) => !active.includes(name));
      pi.setActiveTools([...new Set([...active, ...added])]);

      return {
        content: [{
          type: "text",
          text: added.length > 0
            ? `Loaded tools: ${added.join(", ")}`
            : `Matching tools already active: ${matches.join(", ")}`,
        }],
        details: { matches, added },
      };
    },
  });

  pi.on("session_start", () => {
    // Keep searchable tools registered but initially inactive. Preserve built-ins
    // and tools owned by other extensions, and keep the loader itself active.
    const initialTools = pi.getActiveTools().filter(
      (name) => !SEARCHABLE_TOOL_NAMES.has(name),
    );
    pi.setActiveTools([...new Set([...initialTools, "search_tools"])]);
  });
}
```

`search_tools` 加入匹配项后，模型会在紧接着的请求中收到定义。原生支持模型会把定义锚定在搜索结果之后，不改变初始工具结构前缀；其他模型会在同一次后续请求的常规工具列表中看到它。

## 自定义 UI

扩展可通过 `ctx.ui` 与用户交互，并自定义消息/工具的渲染方式。

**自定义组件参见 [TUI 文档](tui.zh-CN.md)**，其中提供可直接复用的模式：
- 选择对话框（SelectList）
- 可取消的异步操作（BorderedLoader）
- 设置开关（SettingsList）
- 状态指示器（setStatus）
- 流式输出期间的工作消息、可见性和指示器（`setWorkingMessage`、`setWorkingVisible`、`setWorkingIndicator`）
- 编辑器上方或下方的小组件（setWidget）
- 叠加在内置斜杠命令/路径补全之上的自动补全提供器（addAutocompleteProvider）
- 自定义页脚（setFooter）

### 对话框

```typescript
// Select from options
const choice = await ctx.ui.select("Pick one:", ["A", "B", "C"]);

// Confirm dialog
const ok = await ctx.ui.confirm("Delete?", "This cannot be undone");

// Text input
const name = await ctx.ui.input("Name:", "placeholder");

// Multi-line editor
const text = await ctx.ui.editor("Edit:", "prefilled text");

// Notification (non-blocking)
ctx.ui.notify("Done!", "info");  // "info" | "warning" | "error"
```

#### 带倒计时的限时对话框

对话框支持 `timeout` 选项，显示实时倒计时并在超时后自动关闭：

```typescript
// Dialog shows "Title (5s)" → "Title (4s)" → ... → auto-dismisses at 0
const confirmed = await ctx.ui.confirm(
  "Timed Confirmation",
  "This dialog will auto-cancel in 5 seconds. Confirm?",
  { timeout: 5000 }
);

if (confirmed) {
  // User confirmed
} else {
  // User cancelled or timed out
}
```

**超时返回值：**
- `select()` 返回 `undefined`
- `confirm()` 返回 `false`
- `input()` 返回 `undefined`

#### 使用 AbortSignal 手动关闭

需要更精细控制，例如区分超时和用户取消时，使用 `AbortSignal`：

```typescript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

const confirmed = await ctx.ui.confirm(
  "Timed Confirmation",
  "This dialog will auto-cancel in 5 seconds. Confirm?",
  { signal: controller.signal }
);

clearTimeout(timeoutId);

if (confirmed) {
  // User confirmed
} else if (controller.signal.aborted) {
  // Dialog timed out
} else {
  // User cancelled (pressed Escape or selected "No")
}
```

完整示例参见 [timed-confirm.ts](../examples/extensions/timed-confirm.ts)。

### 小组件、状态与页脚

```typescript
// Status in footer (persistent until cleared)
ctx.ui.setStatus("my-ext", "Processing...");
ctx.ui.setStatus("my-ext", undefined);  // Clear

// Working loader (shown during streaming)
ctx.ui.setWorkingMessage("Thinking deeply...");
ctx.ui.setWorkingMessage();  // Restore default
ctx.ui.setWorkingVisible(false);  // Hide the built-in working loader row entirely
ctx.ui.setWorkingVisible(true);   // Show the built-in working loader row

// Working indicator (shown during streaming)
ctx.ui.setWorkingIndicator({ frames: [ctx.ui.theme.fg("accent", "●")] });  // Static dot
ctx.ui.setWorkingIndicator({
  frames: [
    ctx.ui.theme.fg("dim", "·"),
    ctx.ui.theme.fg("muted", "•"),
    ctx.ui.theme.fg("accent", "●"),
    ctx.ui.theme.fg("muted", "•"),
  ],
  intervalMs: 120,
});
ctx.ui.setWorkingIndicator({ frames: [] });  // Hide indicator
ctx.ui.setWorkingIndicator();  // Restore default spinner

// Widget above editor (default)
ctx.ui.setWidget("my-widget", ["Line 1", "Line 2"]);
// Widget below editor
ctx.ui.setWidget("my-widget", ["Line 1", "Line 2"], { placement: "belowEditor" });
ctx.ui.setWidget("my-widget", (tui, theme) => new Text(theme.fg("accent", "Custom"), 0, 0));
ctx.ui.setWidget("my-widget", undefined);  // Clear

// Custom footer (replaces built-in footer entirely)
ctx.ui.setFooter((tui, theme) => ({
  render(width) { return [theme.fg("dim", "Custom footer")]; },
  invalidate() {},
}));
ctx.ui.setFooter(undefined);  // Restore built-in footer

// Terminal title
ctx.ui.setTitle("pi - my-project");

// Editor text
ctx.ui.setEditorText("Prefill text");
const current = ctx.ui.getEditorText();

// Paste into editor (triggers paste handling, including collapse for large content)
ctx.ui.pasteToEditor("pasted content");

// Stack custom autocomplete behavior on top of the built-in provider
ctx.ui.addAutocompleteProvider((current) => ({
  triggerCharacters: ["#"],
  async getSuggestions(lines, line, col, options) {
    const beforeCursor = (lines[line] ?? "").slice(0, col);
    const match = beforeCursor.match(/(?:^|[ \t])#([^\s#]*)$/);
    if (!match) {
      return current.getSuggestions(lines, line, col, options);
    }

    return {
      prefix: `#${match[1] ?? ""}`,
      items: [{ value: "#2983", label: "#2983", description: "Extension API for autocomplete" }],
    };
  },
  applyCompletion(lines, line, col, item, prefix) {
    return current.applyCompletion(lines, line, col, item, prefix);
  },
  shouldTriggerFileCompletion(lines, line, col) {
    return current.shouldTriggerFileCompletion?.(lines, line, col) ?? true;
  },
}));

// Tool output expansion
const wasExpanded = ctx.ui.getToolsExpanded();
ctx.ui.setToolsExpanded(true);
ctx.ui.setToolsExpanded(wasExpanded);

// Custom editor (vim mode, emacs mode, etc.)
ctx.ui.setEditorComponent((tui, theme, keybindings) => new VimEditor(tui, theme, keybindings));
const currentEditor = ctx.ui.getEditorComponent();
ctx.ui.setEditorComponent((tui, theme, keybindings) =>
  new WrappedEditor(tui, theme, keybindings, currentEditor?.(tui, theme, keybindings))
);
ctx.ui.setEditorComponent(undefined);  // Restore default editor

// Theme management (see themes.md for creating themes)
const themes = ctx.ui.getAllThemes();  // [{ name: "dark", path: "/..." | undefined }, ...]
const lightTheme = ctx.ui.getTheme("light");  // Load without switching
const result = ctx.ui.setTheme("light");  // Switch by name
if (!result.success) {
  ctx.ui.notify(`Failed: ${result.error}`, "error");
}
ctx.ui.setTheme(lightTheme!);  // Or switch by Theme object
ctx.ui.theme.fg("accent", "styled text");  // Access current theme
```

自定义工作指示器帧会原样渲染；需要颜色时自行加入帧字符串，例如使用 `ctx.ui.theme.fg(...)`。

### 自动补全提供器

使用 `ctx.ui.addAutocompleteProvider()` 在内置斜杠命令和路径补全之上叠加自定义逻辑。`triggerCharacters` 可配置 `$` 等自然触发字符。

典型模式：

- 检查光标前文本
- 匹配扩展特有语法时返回自己的建议
- 否则委托给 `current.getSuggestions(...)`
- 除非需要自定义插入行为，否则也委托 `applyCompletion(...)`

```typescript
pi.on("session_start", (_event, ctx) => {
  ctx.ui.addAutocompleteProvider((current) => ({
    triggerCharacters: ["#"],
    async getSuggestions(lines, cursorLine, cursorCol, options) {
      const line = lines[cursorLine] ?? "";
      const beforeCursor = line.slice(0, cursorCol);
      const match = beforeCursor.match(/(?:^|[ \t])#([^\s#]*)$/);
      if (!match) {
        return current.getSuggestions(lines, cursorLine, cursorCol, options);
      }

      return {
        prefix: `#${match[1] ?? ""}`,
        items: [
          { value: "#2983", label: "#2983", description: "Extension API for registering custom @ autocomplete providers" },
          { value: "#2753", label: "#2753", description: "Reload stale resource settings" },
        ],
      };
    },

    applyCompletion(lines, cursorLine, cursorCol, item, prefix) {
      return current.applyCompletion(lines, cursorLine, cursorCol, item, prefix);
    },

    shouldTriggerFileCompletion(lines, cursorLine, cursorCol) {
      return current.shouldTriggerFileCompletion?.(lines, cursorLine, cursorCol) ?? true;
    },
  }));
});
```

完整示例参见 [github-issue-autocomplete.ts](../examples/extensions/github-issue-autocomplete.ts)：它通过 `gh issue list` 预加载最新未关闭 GitHub Issue，并在本地过滤，实现快速 `#...` 补全。需要 GitHub CLI（`gh`）和 GitHub 仓库工作区。

### 自定义组件

复杂界面使用 `ctx.ui.custom()`。在调用 `done()` 前，它会临时用自定义组件替换编辑器：

```typescript
import { Text, Component } from "@earendil-works/pi-tui";

const result = await ctx.ui.custom<boolean>((tui, theme, keybindings, done) => {
  const text = new Text("Press Enter to confirm, Escape to cancel", 1, 1);

  text.onKey = (key) => {
    if (key === "return") done(true);
    if (key === "escape") done(false);
    return true;
  };

  return text;
});

if (result) {
  // User pressed Enter
}
```

回调参数：
- `tui`：TUI 实例，用于屏幕尺寸和焦点管理
- `theme`：当前样式主题
- `keybindings`：应用快捷键管理器
- `done(value)`：关闭组件并返回值

完整组件 API 参见 [TUI 文档](tui.zh-CN.md)。

#### 浮层模式（实验性）

传入 `{ overlay: true }`，可在不清屏的情况下把组件作为浮动模态框渲染在现有内容上：

```typescript
const result = await ctx.ui.custom<string | null>(
  (tui, theme, keybindings, done) => new MyOverlayComponent({ onClose: done }),
  { overlay: true }
);
```

高级定位（锚点、边距、百分比、响应式显隐）通过 `overlayOptions` 配置；通过 `onHandle` 以编程方式控制焦点或可见性：

```typescript
const result = await ctx.ui.custom<string | null>(
  (tui, theme, keybindings, done) => new MyOverlayComponent({ onClose: done }),
  {
    overlay: true,
    overlayOptions: { anchor: "top-right", width: "50%", margin: 2 },
    onHandle: (handle) => {
      handle.focus(); // focus this overlay and bring it to the visual front
      // handle.unfocus({ target: editorComponent }); // release input to a specific component
      // handle.setHidden(true/false); // toggle visibility
      // handle.hide(); // permanently remove
    }
  }
);
```

可见且聚焦的浮层能在临时非浮层自定义界面关闭后重新取得输入。如果浮层继续显示但希望其他组件保持输入，请调用 `handle.unfocus({ target })`；传入 `{ target: null }` 会释放浮层焦点，但不聚焦其他组件。

完整 `OverlayOptions` 和 `OverlayHandle` API 参见 [TUI 文档](tui.zh-CN.md)，示例参见 [overlay-qa-tests.ts](../examples/extensions/overlay-qa-tests.ts)。

### 自定义编辑器

用自定义实现替换主输入编辑器，例如 Vim 或 Emacs 模式：

```typescript
import { CustomEditor, type ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { matchesKey } from "@earendil-works/pi-tui";

class VimEditor extends CustomEditor {
  private mode: "normal" | "insert" = "insert";

  handleInput(data: string): void {
    if (matchesKey(data, "escape") && this.mode === "insert") {
      this.mode = "normal";
      return;
    }
    if (this.mode === "normal" && data === "i") {
      this.mode = "insert";
      return;
    }
    super.handleInput(data);  // App keybindings + text editing
  }
}

export default function (pi: ExtensionAPI) {
  pi.on("session_start", (_event, ctx) => {
    ctx.ui.setEditorComponent((tui, theme, keybindings) =>
      new VimEditor(tui, theme, keybindings)
    );
  });
}
```

**要点：**
- 继承 `CustomEditor`，不要继承基础 `Editor`，以获得 Escape 中止、Ctrl+D、切换模型等应用快捷键
- 未自行处理的按键调用 `super.handleInput(data)`
- 工厂从应用接收 `tui`、`theme` 和 `keybindings`
- 调用 `setEditorComponent()` 前先用 `ctx.ui.getEditorComponent()` 获取此前配置的自定义编辑器，以便包装
- 传入 `undefined` 恢复默认编辑器：`ctx.ui.setEditorComponent(undefined)`

如需与已经替换编辑器的其他扩展组合，应先保存旧工厂，再设置自己的工厂：

```typescript
const previous = ctx.ui.getEditorComponent();
ctx.ui.setEditorComponent((tui, theme, keybindings) =>
  new MyEditor(tui, theme, keybindings, { base: previous?.(tui, theme, keybindings) })
);
```

包含模式指示器的完整示例参见 [TUI 文档](tui.zh-CN.md)模式 7。

### 消息与条目渲染

为指定 `customType` 的消息注册自定义渲染器。需要进入大语言模型上下文的内容使用消息渲染器：

```typescript
import { Text } from "@earendil-works/pi-tui";

pi.registerMessageRenderer("my-extension", (message, options, theme) => {
  const { expanded, outputPad } = options;
  let text = theme.fg("accent", `[${message.customType}] `);
  text += message.content;

  if (expanded && message.details) {
    text += "\n" + theme.fg("dim", JSON.stringify(message.details, null, 2));
  }

  return new Text(text, outputPad, 0);
});
```

消息通过 `pi.sendMessage()` 发送：

```typescript
pi.sendMessage({
  customType: "my-extension",  // Matches registerMessageRenderer
  content: "Status update",
  display: true,               // Show in TUI
  details: { ... },            // Available in renderer
});
```

只在 TUI 显示、不应发给大语言模型的内容应渲染为自定义条目：

```typescript
pi.registerEntryRenderer("my-card", (entry, options, theme) => {
  return new Text(theme.fg("accent", JSON.stringify(entry.data)));
});

pi.appendEntry("my-card", { status: "done" });
```

### 主题颜色

全部渲染函数都会收到 `theme` 对象。创建自定义主题和完整调色板参见[主题文档](themes.zh-CN.md)。

```typescript
// Foreground colors
theme.fg("toolTitle", text)   // Tool names
theme.fg("accent", text)      // Highlights
theme.fg("success", text)     // Success (green)
theme.fg("error", text)       // Errors (red)
theme.fg("warning", text)     // Warnings (yellow)
theme.fg("muted", text)       // Secondary text
theme.fg("dim", text)         // Tertiary text

// Text styles
theme.bold(text)
theme.italic(text)
theme.strikethrough(text)
```

自定义工具渲染器中的语法高亮：

```typescript
import { highlightCode, getLanguageFromPath } from "@earendil-works/pi-coding-agent";

// Highlight code with explicit language
const highlighted = highlightCode("const x = 1;", "typescript", theme);

// Auto-detect language from file path
const lang = getLanguageFromPath("/path/to/file.rs");  // "rust"
const highlighted = highlightCode(code, lang, theme);
```

## 错误处理

- 扩展错误会记录，智能体继续运行
- `tool_call` 错误会阻止工具，以安全方式失败
- 工具 `execute` 必须通过抛错表示失败；错误会被捕获，以 `isError: true` 报告给模型，执行继续

## 不同模式下的行为

| 模式 | `ctx.mode` | `ctx.hasUI` | 说明 |
|------|------------|-------------|------|
| 交互模式 | `"tui"` | `true` | 带终端渲染的完整 TUI |
| RPC（`--mode rpc`） | `"rpc"` | `true` | 通过 JSON 协议实现对话框和通知；`custom()` 返回 `undefined`。参见 [RPC 文档](rpc.zh-CN.md) |
| JSON（`--mode json`） | `"json"` | `false` | 向 stdout 输出事件流；UI 方法不执行操作 |
| 打印（`-p`） | `"print"` | `false` | 扩展正常运行，但不能提示用户 |

TUI 专用功能（`custom()`、组件工厂、终端输入）前检查 `ctx.mode === "tui"`；TUI 与 RPC 都支持的对话框和通知方法前检查 `ctx.hasUI`。

## 示例索引

全部示例位于 [examples/extensions/](../examples/extensions/)。

| 示例 | 说明 | 关键 API |
|------|------|----------|
| **工具** |||
| `hello.ts` | 最小工具注册 | `registerTool` |
| `question.ts` | 带用户交互的工具 | `registerTool`, `ui.select` |
| `questionnaire.ts` | 多步骤向导工具 | `registerTool`, `ui.custom` |
| `todo.ts` | 带持久化的有状态工具 | `registerTool`, `appendEntry`, `renderResult`, session events |
| `dynamic-tools.ts` | 启动后或命令中注册工具 | `registerTool`, `session_start`, `registerCommand` |
| `structured-output.ts` | 带 `terminate: true` 的最终结构化输出工具 | `registerTool`, terminating tool results |
| `truncated-tool.ts` | 输出截断示例 | `registerTool`, `truncateHead` |
| `tool-override.ts` | 覆盖内置 read 工具 | `registerTool`（与内置工具同名） |
| **命令** |||
| `pirate.ts` | 每轮修改系统提示词 | `registerCommand`, `before_agent_start` |
| `summarize.ts` | 会话摘要命令 | `registerCommand`, `ui.custom` |
| `handoff.ts` | 跨提供商模型交接 | `registerCommand`, `ui.editor`, `ui.custom` |
| `qna.ts` | 带自定义 UI 的问答 | `registerCommand`, `ui.custom`, `setEditorText` |
| `send-user-message.ts` | 注入用户消息 | `registerCommand`, `sendUserMessage` |
| `reload-runtime.ts` | 重载命令与大语言模型工具交接 | `registerCommand`, `ctx.reload()`, `sendUserMessage` |
| `shutdown-command.ts` | 平稳关闭命令 | `registerCommand`, `shutdown()` |
| **事件与门禁** |||
| `permission-gate.ts` | 阻止危险命令 | `on("tool_call")`, `ui.confirm` |
| `project-trust.ts` | 由用户级/全局或 CLI 扩展决定或推迟项目信任 | `on("project_trust")`, trust UI, required trust result |
| `protected-paths.ts` | 阻止写入指定路径 | `on("tool_call")` |
| `confirm-destructive.ts` | 确认会话变更 | `on("session_before_switch")`, `on("session_before_fork")` |
| `dirty-repo-guard.ts` | Git 工作区不干净时警告 | `on("session_before_*")`, `exec` |
| `input-transform.ts` | 转换用户输入 | `on("input")` |
| `input-transform-streaming.ts` | 感知流式状态的输入转换 | `on("input")`, `streamingBehavior` |
| `model-status.ts` | 响应模型变化 | `on("model_select")`, `setStatus` |
| `provider-payload.ts` | 检查载荷和提供商响应头 | `on("before_provider_request")`, `on("after_provider_response")` |
| `system-prompt-header.ts` | 显示系统提示词信息 | `on("agent_start")`, `getSystemPrompt` |
| `claude-rules.ts` | 从文件加载规则 | `on("session_start")`, `on("before_agent_start")` |
| `prompt-customizer.ts` | 使用 `systemPromptOptions` 添加上下文相关工具指导 | `on("before_agent_start")`, `BuildSystemPromptOptions` |
| `file-trigger.ts` | 文件监视器触发消息 | `sendMessage` |
| **压缩与会话** |||
| `custom-compaction.ts` | 自定义压缩摘要 | `on("session_before_compact")` |
| `trigger-compact.ts` | 手动触发压缩 | `compact()` |
| `git-checkpoint.ts` | 在轮次保存 Git stash | `on("turn_start")`, `on("session_before_fork")`, `exec` |
| `git-merge-and-resolve.ts` | 获取、合并并解决冲突 | `on("agent_end")`, `exec`, `sendUserMessage` |
| `auto-commit-on-exit.ts` | 关闭时提交 | `on("session_shutdown")`, `exec` |
| **UI 组件** |||
| `status-line.ts` | 页脚状态指示器 | `setStatus`, session events |
| `working-indicator.ts` | 自定义流式工作指示器 | `setWorkingIndicator`, `registerCommand` |
| `github-issue-autocomplete.ts` | 预加载 `gh issue list` 的最近未关闭 Issue，在内置补全上增加 `#1234` 补全 | `addAutocompleteProvider`, `on("session_start")`, `exec` |
| `custom-footer.ts` | 完全替换页脚 | `registerCommand`, `setFooter` |
| `custom-header.ts` | 替换启动标题 | `on("session_start")`, `setHeader` |
| `modal-editor.ts` | Vim 风格模态编辑器 | `setEditorComponent`, `CustomEditor` |
| `rainbow-editor.ts` | 自定义编辑器样式 | `setEditorComponent` |
| `widget-placement.ts` | 编辑器上方/下方小组件 | `setWidget` |
| `overlay-test.ts` | 浮层组件 | 带浮层选项的 `ui.custom` |
| `overlay-qa-tests.ts` | 完整浮层测试 | `ui.custom`、全部浮层选项 |
| `notify.ts` | 简单通知 | `ui.notify` |
| `timed-confirm.ts` | 带超时的对话框 | 带 timeout/signal 的 `ui.confirm` |
| `mac-system-theme.ts` | 自动切换主题 | `setTheme`, `exec` |
| **复杂扩展** |||
| `plan-mode/` | 完整计划模式实现 | 全部事件类型、`registerCommand`、`registerShortcut`、`registerFlag`、`setStatus`、`setWidget`、`sendMessage`、`setActiveTools` |
| `preset.ts` | 可保存的模型/工具/思考预设 | `registerCommand`, `registerShortcut`, `registerFlag`, `setModel`, `setActiveTools`, `setThinkingLevel`, `appendEntry` |
| `tools.ts` | 启用/禁用工具的界面 | `registerCommand`, `setActiveTools`, `SettingsList`, session events |
| **远程与沙箱** |||
| `ssh.ts` | SSH 远程执行 | `registerFlag`, `on("user_bash")`, `on("before_agent_start")`, tool operations |
| `interactive-shell.ts` | 持久 Shell 会话 | `on("user_bash")` |
| `sandbox/` | 沙箱化工具执行 | Tool operations |
| `gondolin/` | 将内置工具和 `!` 命令路由到 Gondolin 微型虚拟机 | 工具操作、内置工具覆盖、`on("user_bash")` |
| `subagent/` | 启动子智能体 | `registerTool`, `exec` |
| **游戏** |||
| `snake.ts` | 贪吃蛇 | `registerCommand`, `ui.custom`, keyboard handling |
| `space-invaders.ts` | 太空侵略者 | `registerCommand`, `ui.custom` |
| `doom-overlay/` | 浮层中的 Doom | 带浮层的 `ui.custom` |
| **提供商** |||
| `custom-provider-anthropic/` | 自定义 Anthropic 代理 | `registerProvider` |
| `custom-provider-gitlab-duo/` | GitLab Duo 集成 | 带 OAuth 的 `registerProvider` |
| **消息与通信** |||
| `message-renderer.ts` | 自定义消息渲染 | `registerMessageRenderer`, `sendMessage` |
| `entry-renderer.ts` | 仅 TUI 的自定义条目渲染 | `registerEntryRenderer`, `appendEntry` |
| `event-bus.ts` | 扩展间事件 | `pi.events` |
| **会话元数据** |||
| `session-name.ts` | 为会话命名，供选择器显示 | `setSessionName`, `getSessionName` |
| `bookmark.ts` | 为 `/tree` 添加条目书签 | `setLabel` |
| **其他** |||
| `inline-bash.ts` | 工具调用中的内联 Bash | `on("tool_call")` |
| `bash-spawn-hook.ts` | 执行前调整 Bash 命令、工作目录和环境 | `createBashTool`, `spawnHook` |
| `with-deps/` | 带 npm 依赖的扩展 | 含 `package.json` 的包结构 |
