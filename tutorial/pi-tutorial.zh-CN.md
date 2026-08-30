# Pi 从入门到二次开发：基于当前源码的完整教程

<!-- tutorial-version: 2.1.0 -->

> 本教程面向希望使用、扩展或嵌入 Pi 的中文开发者。内容以当前仓库源码为准，配合仓库中的中英文文档进行解释，而不是只复述产品介绍。
>
> 教程版本：`v2.1.0`
>
> 源码审校基线：最新 `[Unreleased]`，上游提交 `853a80d26c90a14c1886f0ebb8ffaae133ca2185`，2026-08-30。

## 修订记录

| 版本 | 日期 | 源码基线 | 修订说明 | 对应课件 |
|---|---|---|---|---|
| `v2.1.0` | 2026-08-30 | `853a80d26c90` | 新增公开 Windows PowerShell 工具、模型与思考级别的会话态/启动默认值分离、终端能力覆盖与全屏选择复制开关、扩展 UI 等待事件、RPC 队列清理，以及工具结果后的同轮次自动压缩时机。 | [pi-course-v2.1.0.zh-CN.pptx](pi-course-v2.1.0.zh-CN.pptx) |
| `v2.0.0` | 2026-08-23 | `a1f955e9f47f` | 重大认知模型更新：Harness 已从两份候选设计收敛为可恢复实现规范，以不可变 entry、可变 register、用量账本、lane、总量 `op.state` 和 effect sandwich 为核心；补充独立会话搜索、类型化遥测、模型目录缓存/刷新、TUI 全文搜索与 Mermaid 渲染，并同步协议 v1 与传输层认证边界。 | [pi-course-v2.0.0.zh-CN.pptx](pi-course-v2.0.0.zh-CN.pptx) |
| `v1.4.0` | 2026-08-03 | `f0deb8dd8e96` | 更新 Harness 会话持久化公共 API：用具体 `InMemorySessionRepository`、`JsonlSessionRepository`、`SqliteSessionRepository` 取代调用方持有 `SessionStore` 的组合方式；说明 repository 生命周期、独立搜索投影，并区分 effects/generator 两份 Harness v2 候选设计。 | [pi-course-v1.4.0.zh-CN.pptx](pi-course-v1.4.0.zh-CN.pptx) |
| `v1.3.0` | 2026-08-02 | `aa0ec808b970` | 新增 Harness 会话的有界分支查询机制，说明查询边界、过滤、顺序与数量限制；补充 SQLite `branch_tips` 与可校验、可修复的派生分支缓存。 | [pi-course-v1.3.0.zh-CN.pptx](pi-course-v1.3.0.zh-CN.pptx) |
| `v1.2.0` | 2026-08-01 | `4488ad55c18f` | 新增全屏 TUI 固定停靠区、布局与滚动条语义；补充 `pi-client`、新 `PiServer`、coding-agent `RemoteSession` 的远程会话链路；把 Harness 持久化模型更新为调用方持有的 `SessionStore`、`SessionRepository` 与可组合搜索。 | [pi-course-v1.2.0.zh-CN.pptx](pi-course-v1.2.0.zh-CN.pptx) |
| `v1.1.0` | 2026-07-31 | `74caa2649f10` | 新增主屏幕/备用屏幕 TUI、Markdown 显示转换器、AgentHarness 关闭生命周期和实验性 `pi-protocol` 的架构边界；补充缺少 `finish_reason` 的提供商兼容语义，并继续明确 Harness v2 属于目标设计。 | [pi-course-v1.1.0.zh-CN.pptx](pi-course-v1.1.0.zh-CN.pptx) |
| `v1.0.1` | 2026-07-30 | `bb226f9c1f38` | 区分规范化与原始停止原因，补充资源来源契约、嵌套 worktree 上下文去重边界和 TypeBox 1.3 迁移提示，并明确 Harness v2 仍是待实现设计稿。 | [pi-course-v1.0.1.zh-CN.pptx](pi-course-v1.0.1.zh-CN.pptx) |
| `v1.0.0` | 2026-07-29 | `027a5847901b` | 首次发布。覆盖安装与认证、运行模式、启动流程、架构、请求时序、会话树与 ER 设计、扩展、SDK、RPC、请求级网络注入和安全边界。 | [pi-course-v1.0.0.zh-CN.pptx](pi-course-v1.0.0.zh-CN.pptx) |

版本号只在教程内容确实需要修订时递增：整体架构或核心认知模型变化使用主版本，新增重要机制或核心能力使用次版本，事实纠正和不改变课程结构的说明完善使用修订号。普通缺陷修复、内部重构和教程不讲授的实现细节不触发版本变更。后续修订始终维护本文件，并为新版本新增同版本号的 PPT；旧版 PPT 保留，不覆盖。

## 0. 先说明事实边界

Pi 仓库里同时存在两套相关但不完全相同的会话抽象：

- 当前 `pi` CLI 的默认路径使用 `packages/coding-agent/src/core/session-manager.ts`，把会话保存为追加式 JSONL 文件。
- `packages/agent/src/harness/` 提供更通用、可恢复的 Harness（智能体运行框架），其 `SessionRepo`/`Session`/`Storage` 模型由内存与 JSONL 后端实现；`packages/session-backends/sqlite-node/` 提供 Node SQLite 后端与独立 FTS（全文搜索）。
- SQLite 包已经有真实代码和表结构，但当前 `pi` CLI 并没有默认改用它。因此，本教程讲 CLI 会话时以 JSONL 为准；讲 ER（实体关系）设计时，再单独说明 Harness/SQLite 的关系模型。
- 原来的两份 Harness v2 候选稿已经删除，当前权威文档是 `packages/agent/docs/harness.md`。它采用 lane（执行通道）、不可变 entry、可变 register、追加式用量账本、总量 `op.state` 程序计数器和 effect sandwich（效果三明治）；`AgentHarness.close()` 会把未完成操作保留为可恢复状态，而不是伪造完成。
- `@earendil-works/pi-telemetry` 提供厂商中立的显式遥测上下文、类型化 schema、空操作与内存参考适配器；Harness 和 AI 请求的公开 span 词汇由 agent-core 持有。
- `@earendil-works/pi-protocol` 已由 `@earendil-works/pi-client` 和 `PiServer` 接入。协议当前为 v1，`hello` 只协商版本；认证必须由 transport（传输层）在交换协议字节之前完成。现行 `pi --mode rpc` JSONL 控制面仍是独立接口。

这一区分很重要。把 Harness 设计稿或 SQLite 表结构直接描述成当前 CLI 的默认持久化机制，会与实际代码不符。

## 1. 学完后能做什么

完成本教程后，你应该能够：

1. 安装 Pi，完成认证，并选择合适的模型。
2. 在交互、单次打印、JSON 事件流和 RPC（远程过程调用）模式之间做选择。
3. 理解一次提示词从终端进入模型、触发工具、回写会话的完整路径。
4. 看懂 Pi 单体仓库中的包边界和依赖关系。
5. 理解会话树、分支、上下文压缩和 JSONL 持久化。
6. 编写最小 TypeScript 扩展，注册命令、工具和安全门禁。
7. 使用 SDK 或 RPC 把 Pi 嵌入自己的应用。
8. 在主屏幕与备用屏幕 TUI 之间做选择，并编写只影响显示的 Markdown 转换器。
9. 区分现行 RPC 与 `pi-protocol`、`PiClient`、`PiServer` 远程会话链路的职责边界。
10. 理解 Harness 的三存储模型、lane、持久操作状态、恢复与 effect sandwich。
11. 理解独立搜索投影与显式类型化遥测的边界。
12. 正确认识项目信任与系统隔离的边界。

## 2. Pi 是什么

Pi 是一个在终端中运行的编码智能体框架。它不是单纯的聊天客户端，而是把以下能力组合成一个可扩展运行时：

- 统一的多模型调用层；
- 支持工具调用的 Agent（智能体）循环；
- 面向编码任务的内置文件与 Shell 工具；
- 交互式终端界面；
- 追加式、可分支的会话历史；
- TypeScript 扩展、技能、提示词模板、主题和 Pi 包；
- SDK、JSON 事件流和 RPC 集成接口。

Pi 有意保持核心较小。它没有把所有工作流都固化进主程序，例如内置的多智能体编排和固定计划模式并不是其默认产品形态。这类能力更适合通过扩展或上层应用实现。

### 2.1 Pi 不是什么

- **不是沙箱**：Pi 继承启动它的操作系统用户权限。
- **不是只读问答工具**：默认工具包含写文件、编辑文件和执行 Shell 命令。
- **不是单一模型客户端**：模型、认证和提供商由 `pi-ai` 与 `ModelRuntime` 统一管理。
- **不是只能在终端使用**：SDK 和 RPC 都可以把它嵌入其他应用。

## 3. 五分钟跑通

### 3.1 环境要求

当前 `packages/coding-agent/package.json` 要求：

```text
Node.js >= 22.19.0
```

先确认版本：

```bash
node --version
npm --version
```

### 3.2 安装

推荐通过 npm 安装，并禁用依赖包生命周期脚本：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Linux 或 macOS 也可以使用官方安装脚本：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

确认安装：

```bash
pi --version
pi --help
```

### 3.3 认证

Pi 支持订阅账号和 API 密钥两种常见方式。

方式一：进入交互模式后登录：

```text
/login
```

方式二：在启动前设置提供商所需的环境变量：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

不要把密钥写进 `AGENTS.md`、仓库设置或准备提交的脚本。需要持久化时，应使用 Pi 的认证存储或操作系统的密钥管理方案。

查看当前可用模型：

```bash
pi --list-models
```

`/model` 和 `/thinking` 改变的是当前会话状态，不会自动改写下次启动的默认值。在两个选择器中按 Ctrl+S，才会分别保存启动模型或启动思考级别；逐模型启动思考级别保存在 `modelThinkingLevels` 中。

### 3.4 第一次安全会话

进入目标项目：

```bash
cd /path/to/project
pi
```

第一次可以先做只读任务：

```text
阅读这个仓库的 README、package.json 和主要入口，说明它如何启动。先不要修改文件。
```

如果希望从命令行限制模型可调用的工具，可以只启用只读工具：

```bash
pi --tools read,grep,find,ls
```

这只缩小了模型能看到的工具集合，不是权限限制或沙箱。扩展代码仍可调用本地能力，RPC 宿主也仍可直接发送 `bash` 命令。

单次执行：

```bash
pi -p @README.md "用中文概括这个项目，并列出可验证的启动命令"
```

### 3.5 默认工具

`createAgentSession()` 当前默认启用四个工具：

| 工具 | 作用 |
|---|---|
| `read` | 读取文件 |
| `bash` | 执行 Shell 命令 |
| `edit` | 以补丁方式修改文件 |
| `write` | 创建或覆盖文件 |

另外还有 `grep`、`find`、`ls` 等内置只读工具，可通过 `--tools` 显式启用。Windows 还提供可选的 `powershell` 工具：它优先使用 `pwsh.exe`，找不到时使用 Windows PowerShell；可以用 `defaultTools` 或 SDK `tools` 让它替代 `bash`，也可以同时启用两者。编辑器中的 `!` 和 `!!` 命令仍走 Bash。

## 4. 选择正确的运行方式

| 方式 | 启动方法 | 适合场景 | 输出 |
|---|---|---|---|
| 交互模式 | `pi` | 人在回路中的开发任务 | TUI（终端用户界面） |
| 打印模式 | `pi -p "..."` | 一次性脚本、Shell 流水线 | 最终文本 |
| JSON 模式 | `pi --mode json "..."` | 需要完整事件流的脚本 | JSONL 事件 |
| RPC 模式 | `pi --mode rpc` | 独立进程集成、跨语言宿主 | stdin/stdout JSONL |
| SDK | Node.js 中调用 `createAgentSession()` | 同进程深度集成 | TypeScript 对象与事件 |

一个简单判断方法：

```mermaid
flowchart TD
    A[需要使用 Pi] --> B{是否由人直接操作终端}
    B -- 是 --> C[交互模式]
    B -- 否 --> D{宿主是否为 Node.js 且可同进程集成}
    D -- 是 --> E[SDK]
    D -- 否 --> F{是否需要持续双向控制}
    F -- 是 --> G[RPC 模式]
    F -- 否 --> H{是否需要完整事件流}
    H -- 是 --> I[JSON 模式]
    H -- 否 --> J[打印模式]
```

### 4.1 交互式 TUI 的普通与全屏模式

交互模式默认使用主屏幕渲染器：

```bash
pi
```

`TuiMainScreen` 在终端主缓冲区中做差量更新，并保留终端自身的 scrollback（回滚历史）。需要由 Pi 管理固定高度视口时，可以显式启用实验性的全屏模式：

```bash
pi --tui-mode fullscreen
```

也可以在 `/settings` 中把 `tuiMode` 设为 `fullscreen`，并立即切换；`fullscreenExitOutput` 决定退出时打印完整 transcript（对话记录），还是恢复原屏幕且只打印恢复提示。

`TuiAltScreen` 进入终端备用缓冲区，把 header、已加载资源和消息组成可滚动的对话记录；排队消息、工作状态、扩展挂件、编辑器和页脚组成固定在底部的 dock（停靠区）。它支持鼠标滚轮或触控板、可配置的翻页与消息标记跳转、OSC 8 链接点击、边缘自动滚动选择，以及拖动选择后通过 OSC 52 复制。`fullscreenCopyOnSelect=false` 会保留选择而不立即复制，此时 Ctrl+X 优先复制当前选择。流式输出到达底部时会自动跟随；用户向上滚动后，新增内容不会抢走当前视口。退出时 Pi 会恢复主缓冲区，并打印完整的最终文档。

全屏滚动条由 `fullscreenScrollbar` 控制：`auto` 在滚动时暂时显示，`always` 保留最右侧一列并持续显示，`hidden` 隐藏。`Ctrl+Shift+F` 可搜索已渲染 transcript；主题的 `searchMatchBg`、`searchMatchText` 和 `scrollbarThumb` 都有兼容回退值。

Pi 会自动检测 OSC 8 超链接、Kitty/iTerm2 图片协议和真彩色。终端代理或多路复用器让检测失真时，可以通过 `terminal.hyperlinks`、`terminal.images`、`terminal.trueColor`，或对应的 `PI_HYPERLINKS`、`PI_IMAGE_PROTOCOL`、`PI_TRUE_COLOR` 环境变量覆盖；设置优先于环境变量，`auto` 表示继续检测。强制开启终端链路不支持的能力可能破坏渲染。

Markdown 的 Mermaid 图可通过 `markdown.mermaid` 设为 `off`、`final` 或 `streaming`；`streaming` 会在内容生成期间持续更新图表，`final` 只在代码块完成后渲染。

两种模式有一个图片兼容边界：

- Kitty 和 Ghostty 等支持 Kitty 图形协议的终端可以在备用屏幕中显示并裁剪行内图片。
- iTerm2 的行内图片协议不能删除或裁剪既有放置，因此 `fullscreen` 下会退化为文本占位；默认普通模式仍可显示 iTerm2 行内图片。

如果直接使用 `@earendil-works/pi-tui`，`TUI` 现在是共享接口，不再是可直接构造的类。应用应创建具体渲染器：

```typescript
import {
  type TUI,
  TuiAltScreen,
  TuiMainScreen,
} from "@earendil-works/pi-tui";

const main: TUI = new TuiMainScreen(terminal);
const alt: TUI = new TuiAltScreen(terminal);
```

### 4.2 交互模式中的消息队列

智能体运行时仍可继续输入：

- `Enter`：加入 steering（引导）队列，在当前助手轮次及其工具调用结束后投递。
- `Alt+Enter`：加入 follow-up（后续）队列，在智能体本来要结束时再投递。
- `Escape`：中止当前任务，并把尚未投递的内容恢复到编辑器。
- `Alt+Up`：把排队消息取回编辑器。

底层 `Agent` 为两类队列分别维护 `all` 或 `one-at-a-time` 投递方式。

Windows 和 WSL 默认用 `Ctrl+Q` 加入 follow-up、`Alt+Q` 取回队列、`Alt+P` 切换到上一个模型；全屏搜索默认是 `Ctrl+F`。这些差异仍可通过普通快捷键配置覆盖。

## 5. 启动流程

从真实代码看，`pi` 并不是先创建模型再随意补配置，而是先确定会话和实际工作目录，再创建与该目录绑定的运行时服务。

```mermaid
flowchart TD
    A[packages/coding-agent/src/cli.ts] --> B[main: 解析参数]
    B --> C{一次性子命令?}
    C -- 包/配置/认证/导出 --> D[执行后退出]
    C -- 启动会话 --> E[运行迁移并读取启动设置]
    E --> F[创建或打开 SessionManager]
    F --> G[从会话确定最终 cwd]
    G --> H[创建 cwd 绑定的 SettingsManager / ModelRuntime / ResourceLoader]
    H --> I[先加载可参与信任判定的全局、用户与 CLI 指定扩展]
    I --> J[检查受保护的项目资源并完成项目信任判定]
    J --> K[加载最终扩展、技能、提示词、主题和上下文文件]
    K --> L[createAgentSessionFromServices]
    L --> M[AgentSessionRuntime]
    M --> N{运行模式}
    N -- interactive --> O[InteractiveMode]
    O --> O1{tuiMode=fullscreen?}
    O1 -- 否 --> O2[TuiMainScreen]
    O1 -- 是 --> O3[TuiAltScreen + constrained layout]
    N -- print/json --> P[runPrintMode]
    N -- rpc --> Q[runRpcMode]
```

这里有两个值得记住的设计点：

1. 恢复其他目录中的会话时，最终 `cwd` 以会话为准，因此项目设置、模型注册和资源加载也要重新按该目录创建。
2. 项目信任完成前，只允许用户级、全局和 CLI `-e` 指定的扩展参与；项目扩展不能先于信任判定运行。
3. `--tui-mode fullscreen` 只改变完整交互模式的 TUI 渲染器与组件布局；打印、JSON、RPC、配置选择器和启动前 UI 不会因此切换协议或状态模型。

## 6. 单体仓库架构

### 6.1 包职责

| 包 | 主要职责 |
|---|---|
| `@earendil-works/pi-coding-agent` | CLI、交互模式、AgentSession、会话、资源、扩展、SDK、RPC |
| `@earendil-works/pi-agent-core` | `Agent` 状态、消息队列、Agent 循环、工具调用协议 |
| `@earendil-works/pi-ai` | 模型定义、提供商适配、认证、流式请求与响应 |
| `@earendil-works/pi-tui` | 终端界面组件、共享 `TUI` 接口、主屏幕与备用屏幕渲染器 |
| `@earendil-works/pi-protocol` | 远程会话 schema、CBOR 编解码与长度分帧；由 client/server 使用，仍属实验性协议 |
| `@earendil-works/pi-client` | 与运行时和 transport（传输）无关的远程会话客户端、会话 lease（租约）和 Unix socket 传输 |
| `@earendil-works/pi-session-backend-sqlite-node` | 面向 agent-core Harness 的 Node `node:sqlite` 后端、迁移、物化视图与可选 FTS |
| `@earendil-works/pi-telemetry` | 厂商中立的显式遥测上下文、类型化 schema、空操作与内存参考适配器 |
| `@earendil-works/pi-server` | 实验性的可组合 `PiServer` 会话服务、Unix listener（监听器）、协议适配和旧 server 能力 |
| `@earendil-works/pi-evals` | 私有评测运行器，用指定提供商和模型运行评测 |

### 6.2 架构图

```mermaid
flowchart TB
    subgraph Entry["入口与宿主"]
        Terminal[终端用户]
        Host[Node.js / 其他语言宿主]
        Evals[私有评测运行器]
    end

    subgraph Coding["pi-coding-agent：产品与集成层"]
        CLI[CLI 参数与模式分发]
        TUI[InteractiveMode]
        RPC[Print / JSON / RPC]
        SDK[SDK]
        Session[AgentSession / Runtime]
        Resources[设置、认证、资源与扩展]
        ModelRuntime[ModelRuntime：提供商与认证编排]
        Jsonl[默认 JSONL SessionManager]
    end

    subgraph Core["pi-agent-core：执行内核"]
        Agent[Agent 状态与队列]
        Loop[Agent Loop]
        ToolProtocol[工具协议与事件]
        Harness[通用 Harness API]
    end

    subgraph AI["pi-ai：模型层"]
        Models[模型类型与通用 API]
        Providers[提供商适配与流式传输]
    end

    subgraph Remote["实验性远程会话链路"]
        Client[pi-client / SessionLease]
        RemoteSession[coding-agent RemoteSession]
        Protocol[pi-protocol：Schema / CBOR / 长度分帧]
        Server[PiServer / listener]
        Backend[PiSessionBackend]
    end

    subgraph IO["外部系统"]
        LLM[模型提供商]
        FS[文件系统 / Shell / 项目工具链]
        SQLite[(SQLite 可插拔存储)]
    end

    Terminal --> CLI
    CLI --> TUI
    CLI --> RPC
    Host --> SDK
    Host --> RPC
    Evals -. 开发期评测 .-> SDK
    TUI --> Session
    RPC --> Session
    SDK --> Session
    Resources --> Session
    Session --> Jsonl
    Session --> Agent
    Agent --> Loop
    Loop --> ToolProtocol
    ToolProtocol --> FS
    Loop -->|注入的 streamFn| ModelRuntime
    ModelRuntime --> Models
    ModelRuntime -->|每次请求可选注入 fetch| Providers
    Providers --> LLM
    Harness -. 可选存储接口 .-> SQLite
    Host --> RemoteSession
    RemoteSession --> Client
    Client --> Protocol
    Protocol --> Server
    Server --> Backend
    Backend -. 由宿主接入实际会话运行时 .-> Session
```

`pi-agent-core` 并不直接依赖 coding-agent 的 `ModelRuntime`。`createAgentSession()` 把 `modelRuntime.streamSimple()` 包装为 `streamFn` 注入 `Agent`，从而让通用循环保持在下层、认证和提供商编排留在产品层。

图中 `PiSessionBackend` 到 `AgentSession` 的虚线表示“宿主仍需提供实际后端适配”，不是当前 `pi` CLI 的默认调用链。协议编解码、客户端、服务端核心和 Unix socket 两端已经实现；旧 server CLI 与 coding-agent backend 的迁移仍未完成。

### 6.3 包依赖图

```mermaid
flowchart LR
    Coding["@earendil-works/pi-coding-agent"]
    Core["@earendil-works/pi-agent-core"]
    AI["@earendil-works/pi-ai"]
    TUI["@earendil-works/pi-tui"]
    Store["@earendil-works/pi-session-backend-sqlite-node"]
    Protocol["@earendil-works/pi-protocol<br/>实验性协议"]
    Client["@earendil-works/pi-client<br/>实验性客户端"]
    Server["@earendil-works/pi-server<br/>实验性"]
    Evals["@earendil-works/pi-evals<br/>私有评测"]

    Coding --> Core
    Coding --> AI
    Coding --> TUI
    Coding --> Client
    Core --> AI
    Store --> Core
    Store --> AI
    Client --> Protocol
    Server --> Protocol
    Server --> Coding
    Evals -. 开发期依赖 .-> Coding
    Evals -. 模型评测 .-> AI
```

`pi-client` 依赖 `pi-protocol`，新 `PiServer` 也依赖协议并负责与 `pi-ai` 领域对象之间的适配；coding-agent 的 `RemoteSession` 依赖 `pi-client`。这些依赖构成实验性的远程会话链路，但不属于当前 CLI 本地交互主调用链。

### 6.4 当前主调用链

一次普通 CLI 请求的核心调用链可以概括为：

```text
cli.ts
  → main.ts
  → createAgentSessionServices()
  → createAgentSessionFromServices()
  → AgentSession.prompt()
  → Agent.prompt()
  → runAgentLoop()
  → ModelRuntime.streamSimple()
  → provider
  → tool.execute()
  → SessionManager.appendMessage()
```

`AgentSession` 是产品层的关键适配器。它把低层 `Agent` 与扩展、系统提示词、工具、认证、自动重试、上下文压缩和会话持久化连接起来。

## 7. 一次请求的完整时序

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant UI as TUI / SDK / RPC
    participant S as AgentSession
    participant X as ExtensionRunner
    participant A as Agent
    participant L as agentLoop
    participant R as ModelRuntime
    participant P as 模型提供商
    participant T as 工具
    participant M as SessionManager

    U->>UI: 提交提示词
    UI->>S: prompt(text, options)
    S->>X: input / 模板与技能展开 / before_agent_start
    X-->>S: 可变换输入、注入消息或系统提示词
    S->>A: prompt(messages)
    A->>L: runAgentLoop(context)
    L-->>S: message_end(user)
    S->>M: appendMessage(user)

    loop 直到助手消息不再包含 toolCall
        L->>X: context / provider hooks
        X-->>L: 调整上下文或请求
        L->>R: streamSimple(model, context)
        R->>P: 发起流式模型请求
        P-->>R: 文本、思考或 toolCall 增量
        R-->>L: AssistantMessage
        L-->>S: message_end(assistant)
        S->>M: appendMessage(assistant)

        alt AssistantMessage 包含 toolCall
            L->>X: tool_call
            X-->>L: 允许、阻止或修改参数
            L->>T: execute(validatedArgs)
            T-->>L: AgentToolResult
            L->>X: tool_result
            L-->>S: message_end(toolResult)
            S->>M: appendMessage(toolResult)
        else 没有 toolCall
            L-->>A: 本轮模型—工具循环完成
        end
    end

    L-->>A: agent_end
    A-->>S: 运行结束
    S->>X: agent_end / agent_settled
    S-->>UI: 最终事件
    UI-->>U: 显示结果
```

### 7.1 为什么会有多轮模型调用

一轮 Agent 运行不等于一次模型请求。模型返回工具调用后，Pi 会：

1. 校验工具名和参数。
2. 经过扩展的 `tool_call` 钩子。
3. 执行工具。
4. 经过 `tool_result` 钩子。
5. 把工具结果加入上下文。
6. 再次请求模型。

正常情况下，循环会持续到没有工具调用、没有待投递的引导消息和后续消息。模型错误、用户中止、扩展要求 `shouldStopAfterTurn`，或工具结果要求 `terminate` 时，也会提前结束。

### 7.2 Agent 循环流程图

```mermaid
flowchart TD
    A[agent_start] --> B[turn_start]
    B --> C[初始 user message_start / message_end]
    C --> D[处理待投递 steering 消息]
    D --> E[构造模型上下文]
    E --> F[流式请求模型]
    F --> G{stopReason}
    G -- error / aborted --> Z[agent_end]
    G -- length 且含工具调用 --> H[拒绝执行可能被截断的工具参数]
    G -- 正常 --> I{是否有工具调用}
    H --> J[生成错误 toolResult]
    I -- 有 --> K{全局或任一工具要求串行?}
    K -- 是 --> L[顺序执行工具]
    K -- 否 --> M[并行执行工具]
    L --> J
    M --> J
    J --> N[turn_end]
    I -- 无 --> N
    N --> O[prepareNextTurn: 刷新模型、工具与系统提示词]
    O --> P{扩展要求停止?}
    P -- 是 --> Z
    P -- 否 --> Q{有 steering 消息或更多工具轮次?}
    Q -- 是 --> B
    Q -- 否 --> R{有 follow-up 消息?}
    R -- 是 --> B
    R -- 否 --> Z
```

代码还处理了一个容易忽略的安全细节：如果模型响应因为输出长度限制而截断，Pi 不会执行该响应中的工具调用，即使残缺参数碰巧仍能被解析，以免把不完整参数当成有效指令。

并行工具调用只保证最终加入上下文的 `ToolResultMessage` 按原始调用顺序排列；`tool_execution_end` 等运行期事件仍可能按实际完成顺序到达。

### 7.3 规范化停止原因与原始原因

`AssistantMessage` 同时区分两类停止信息：

- `stopReason` 是 Pi 归一化后的值，例如 `stop`、`length`、`toolUse`、`error` 和 `aborted`。Agent 循环应依据它决定是否继续、报错或中止。
- 可选的 `rawStopReason` 保存提供商返回的原始终止原因或响应状态，用于诊断 Google、Vertex、Anthropic、Bedrock、Mistral 和 OpenAI 等提供商的差异。

业务控制不要直接依赖 `rawStopReason`，因为它不是跨提供商稳定契约。Pi 遇到无法映射为成功状态的原始终止原因时会归一化为 `error`，而不是误判为正常 `stop`。CLI 会话保存完整消息对象，因此 `rawStopReason` 也会随消息写入 JSONL，便于恢复后排查提供商问题。

部分 OpenAI-compatible Chat Completions 服务会在流结束时省略 `finish_reason`。为这类服务注册自定义模型时，可以设置：

```json
{
  "compat": {
    "supportsFinishReason": false
  }
}
```

此时 Pi 会根据响应中是否存在工具调用，把结束原因推断为 `toolUse` 或 `stop`。该字段默认是 `true`；默认模式下缺少 `finish_reason` 仍被视为提供商错误，避免把异常截断误判为成功。这个兼容开关只处理“服务明确不发送结束原因”的情况，不能用来掩盖本应返回结束原因的服务故障。

## 8. 资源、上下文与项目信任

### 8.1 资源类型

Pi 的 `DefaultResourceLoader` 统一加载：

- TypeScript/JavaScript 扩展；
- Agent Skills（智能体技能）；
- Markdown 提示词模板；
- JSON 主题；
- `AGENTS.md` 或 `CLAUDE.md`；
- `SYSTEM.md` 与 `APPEND_SYSTEM.md`；
- Pi 包中声明的同类资源。

文件型 `SYSTEM.md` 和 `APPEND_SYSTEM.md` 的来源路径会显示在交互启动页的 `Context` 列表中。直接由宿主传入的字面量系统提示词没有文件来源，不会被伪装成路径。

### 8.2 上下文文件

Pi 会加载：

1. `~/.pi/agent/AGENTS.md` 中的全局说明；
2. 从文件系统上级目录到当前工作目录沿途的 `AGENTS.md` 或 `CLAUDE.md`；
3. 当前项目的说明。

同一目录中，候选文件按 `AGENTS.md`、`AGENTS.MD`、`CLAUDE.md`、`CLAUDE.MD` 的顺序选择第一个。

有一个精确的 worktree（工作树）去重例外：当 linked worktree 位于主仓库目录内部，并且 worktree 根已经有同名上下文文件时，Pi 会跳过主工作树根的重复副本。worktree 没有对应文件、文件名不同、主仓库以上的祖先目录，或相邻 worktree 等情况仍按原规则加载。

一个实用的项目文件：

```markdown
# Project Instructions

- 修改代码后运行 `npm run check`。
- 不要在本机执行生产迁移。
- 提交前先展示 `git diff`。
- 回答使用中文，命令和标识符保留原文。
```

修改上下文文件后，运行 `/reload` 或重启 Pi。

### 8.3 项目信任流程

```mermaid
flowchart TD
    A[进入项目目录] --> B{存在需信任的项目资源?}
    B -- 否 --> C[正常加载全局资源与上下文文件]
    B -- 是 --> D[先以未信任状态读取设置]
    D --> E[只加载全局/用户扩展和 CLI -e 扩展]
    E --> F{交互模式且可询问?}
    F -- 是 --> G[询问用户或由 project_trust 扩展决定]
    F -- 否 --> H[按 --approve / --no-approve / defaultProjectTrust]
    G --> I{是否信任}
    H --> I
    I -- 是 --> J[加载项目设置、扩展、技能、提示词、主题和包]
    I -- 否 --> K[跳过受保护的项目资源]
    J --> L[创建最终 AgentSession]
    K --> L
```

需要明确：

- 项目信任控制的是“是否加载受保护的项目级资源”，包括 settings、models、扩展、技能、提示词、主题、`SYSTEM.md`、`APPEND_SYSTEM.md` 和 Pi 包。
- 它不限制模型随后通过 `bash`、`write` 或 `edit` 能做什么。
- `AGENTS.md` 和 `CLAUDE.md` 默认不受项目信任阻止，因为它们被视为上下文文本，而不是可执行扩展。

## 9. 会话树与 JSONL 持久化

### 9.1 默认存储位置

当前 CLI 默认把会话保存到：

```text
~/.pi/agent/sessions/--编码后的工作目录--/<timestamp>_<session-id>.jsonl
```

每个文件第一行是会话头，后续每行是一个条目：

```json
{"type":"session","version":3,"id":"...","timestamp":"...","cwd":"/path/to/project"}
{"type":"model_change","id":"a1b2c3d4","parentId":null,"timestamp":"...","provider":"openai","modelId":"..."}
{"type":"thinking_level_change","id":"b2c3d4e5","parentId":"a1b2c3d4","timestamp":"...","thinkingLevel":"medium"}
{"type":"message","id":"c3d4e5f6","parentId":"b2c3d4e5","timestamp":"...","message":{"role":"user","content":[{"type":"text","text":"..." }]}}
```

新会话还有一个实现细节：只有用户消息时，文件可能尚未真正创建；第一条助手消息到达后，`SessionManager` 才一次性写入会话头和此前条目，之后再逐行追加。这个行为减少了只有空提示或未完成预检时留下的空会话文件。

### 9.2 为什么它是树而不是数组

每个条目都有：

- `id`：通常是碰撞检查后的 8 位短 ID；
- `parentId`：父条目 ID，根条目为 `null`；
- `timestamp`：ISO 时间；
- `type`：条目类型。

从较早条目继续时，Pi 只移动当前叶节点，然后让新条目指向所选父节点。旧条目不修改、不删除，因此同一 JSONL 文件可以形成多条分支。

`SessionManager.branch()` 本身只在内存中移动叶节点；下一次追加条目后，新分支才会写入文件。当前 JSONL 没有单独持久化活动叶，重新打开时默认把物理最后一条记录当作当前叶。

```mermaid
flowchart LR
    U1["user: 先实现方案 A"] --> A1["assistant: 分析 A"]
    A1 --> T1["toolResult: 检查代码"]
    T1 --> A2["assistant: A 完成"]
    A1 --> B1["branch_summary: 离开 A"]
    B1 --> U2["user: 改试方案 B"]
    U2 --> B2["assistant: B 完成"]
    A2 -. 原分支保留 .-> X[(同一 JSONL 文件)]
    B2 -. 当前活动分支 .-> X
```

### 9.3 主要条目类型

| `type` | 作用 | 是否进入模型上下文 |
|---|---|---|
| `message` | 用户、助手、工具结果和 Bash 执行消息 | 视消息角色而定 |
| `model_change` | 记录模型切换 | 不直接作为消息；用于恢复状态 |
| `thinking_level_change` | 记录推理级别 | 不直接作为消息；用于恢复状态 |
| `compaction` | 较早上下文的摘要和保留位置 | 是，转换为压缩摘要消息 |
| `branch_summary` | 离开分支的摘要 | 是 |
| `custom` | 扩展自己的持久化状态 | 否 |
| `custom_message` | 扩展注入的上下文消息 | 是 |
| `label` | 给目标条目添加或清除标签 | 否 |
| `session_info` | 会话显示名称等信息 | 否 |

### 9.4 上下文重建

`buildSessionContext()` 不会简单读取文件中所有行。它会：

1. 从当前叶节点沿 `parentId` 回溯到根节点。
2. 恢复活动路径上的模型和推理级别。
3. 如果存在压缩条目，只保留压缩摘要、指定的保留段和压缩后的消息。
4. 把 `custom_message`、`branch_summary`、`compaction` 转成可供模型使用的消息。
5. 忽略只用于显示或扩展状态的 `custom`、`label`、`session_info`。

自动压缩不只发生在新用户提示词之前或一次底层运行结束后。工具结果写入上下文后，如果同一次智能体运行还要发起下一次助手请求，Pi 会先检查阈值，必要时在同一次运行内压缩并继续。终止型工具已经结束运行，且没有排队消息要求续接时，不会多做这次轮次间压缩。

### 9.5 `/tree`、`/fork`、`/clone`

| 命令 | 是否新建文件 | 行为 |
|---|---|---|
| `/tree` | 否 | 在同一文件中移动叶节点并创建新分支 |
| `/fork` | 是 | 从较早用户消息复制一条路径到新会话 |
| `/clone` | 是 | 把当前活动分支复制为新会话 |

树导航还有一个重要的并发边界：`AgentSession.navigateTree()` 不允许在模型仍处于流式响应时直接移动叶节点；SDK 调用方此时会收到错误，原叶节点保持不变。交互模式中的 `/tree` 会在用户确认目标后，先把尚未投递的排队输入恢复到编辑器，再中止并结清当前响应，最后执行导航。这能避免工具结果、终止状态和会话叶节点互相错位。

## 10. 会话逻辑 ER 设计

JSONL 不是关系数据库，但可以用 ER 图表达其逻辑实体和引用关系。

```mermaid
erDiagram
    SESSION {
        string id PK
        int version
        string timestamp
        string cwd
        string parentSession
    }

    SESSION_ENTRY {
        string sessionId PK, FK
        string id PK
        string parentId FK
        string type
        string timestamp
    }

    MESSAGE_PAYLOAD {
        string sessionId PK, FK
        string entryId PK, FK
        string role
        json content
        string provider
        string model
        json usage
        string stopReason
        string rawStopReason
    }

    MODEL_CHANGE {
        string sessionId PK, FK
        string entryId PK, FK
        string provider
        string modelId
    }

    THINKING_CHANGE {
        string sessionId PK, FK
        string entryId PK, FK
        string thinkingLevel
    }

    COMPACTION {
        string sessionId PK, FK
        string entryId PK, FK
        string summary
        string firstKeptEntryId FK
        int tokensBefore
        json details
    }

    CUSTOM_STATE {
        string sessionId PK, FK
        string entryId PK, FK
        string customType
        json data
    }

    CUSTOM_MESSAGE {
        string sessionId PK, FK
        string entryId PK, FK
        string customType
        json content
        json details
        boolean display
    }

    BRANCH_SUMMARY {
        string sessionId PK, FK
        string entryId PK, FK
        string fromId FK
        string summary
    }

    SESSION_INFO {
        string sessionId PK, FK
        string entryId PK, FK
        string name
    }

    LABEL {
        string sessionId PK, FK
        string entryId PK, FK
        string targetId FK
        string label
    }

    TOOL_CALL {
        string id PK
        string assistantEntryId FK
        string name
        json arguments
    }

    TOOL_RESULT {
        string sessionId PK, FK
        string entryId PK, FK
        string toolCallId FK
        string toolName
        boolean isError
        json content
        json details
    }

    SESSION ||--o{ SESSION_ENTRY : contains
    SESSION_ENTRY o|--o{ SESSION_ENTRY : parent_of
    SESSION_ENTRY ||--o| MESSAGE_PAYLOAD : "type=message"
    SESSION_ENTRY ||--o| MODEL_CHANGE : "type=model_change"
    SESSION_ENTRY ||--o| THINKING_CHANGE : "type=thinking_level_change"
    SESSION_ENTRY ||--o| COMPACTION : "type=compaction"
    SESSION_ENTRY ||--o| CUSTOM_STATE : "type=custom"
    SESSION_ENTRY ||--o| CUSTOM_MESSAGE : "type=custom_message"
    SESSION_ENTRY ||--o| BRANCH_SUMMARY : "type=branch_summary"
    SESSION_ENTRY ||--o| SESSION_INFO : "type=session_info"
    SESSION_ENTRY ||--o| LABEL : "type=label"
    LABEL }o--|| SESSION_ENTRY : targets
    COMPACTION }o--|| SESSION_ENTRY : keeps_from
    BRANCH_SUMMARY }o--o| SESSION_ENTRY : starts_from
    MESSAGE_PAYLOAD ||--o{ TOOL_CALL : embeds
    MESSAGE_PAYLOAD ||--o| TOOL_RESULT : "role=toolResult"
    TOOL_CALL ||--o| TOOL_RESULT : matched_by
```

这里的“子类型表”只是为了讲清数据语义。当前 CLI 实际仍是一行一个 JSON 对象，并没有把这些类型拆成多张表。条目 `id` 只保证在单个会话中唯一，因此图中把 `(sessionId, id)` 作为逻辑复合键；各种软引用也都应在同一会话范围内解释。

工具调用本身内嵌在最终 `AssistantMessage` 中，工具结果则作为独立的 `ToolResultMessage` 条目保存，并用 `toolCallId` 逻辑关联。`tool_execution_start`、`tool_execution_update` 和 `tool_execution_end` 是运行期事件，不会分别成为 JSONL 实体。

## 11. Durable Harness 的三存储、lane 与恢复模型

当前 `packages/agent/docs/harness.md` 已不再是候选设计稿，而是现行实现规范。最重要的变化不是“把 JSONL 换成 SQLite”，而是把对话事实、当前状态和成本历史分开：

```text
entries        不可变的对话树，只写一次
registers      可覆盖或删除的当前状态
usage ledger   只追加的 token/费用行
```

`entries` 的每一行同时包含 `parentId` 和完整载荷；`registers` 保存 fact、lane 当前值，以及恢复所需的 `op.meta`、`op.state`、`pending.entry`；账本独立于当前分支，因此导航不会改写历史费用。分支索引、FTS 和统计都是可重建投影，不能反过来成为权威状态。

### 11.1 Lane 不是旧版 ref，也不是多写者

每个会话都有 `main`，也可以创建额外 lane 表示 Slack 线程、子智能体或其他并行工作。一个 lane 持有：

- `lane.leaf/{name}`：当前叶节点；
- `lane.config/{name}`：完整模型、思考级别和活动工具配置；
- `lane.state/{name}`：当前操作 ID 与空闲队列；
- `lane.lastResult/{name}`：最近一次已结束操作的结果。

每个 lane 同时最多一个操作，不同 lane 可以共享历史并并行运行；整个会话仍只有一个 fenced writer（带隔离令牌的写者）。Lane 解决的是单写者内部的并行对话，不是让多个进程同时写同一会话。

### 11.2 总量 `op.state` 与 effect sandwich

一次 run、manual compaction 或 navigation 都是持久 operation。`op.meta` 只写一次；每个状态转换都用下一份完整状态覆盖 `op.state/{operationId}`。恢复时无需重放编排日志，只需读取这一份“程序计数器”并按状态分派。

提供商请求和真实工具调用使用 effect sandwich：

```text
事务 1：提交“将要执行 X”，并预留响应、用量或工具结果 ID
外部效果：真正请求模型或执行工具
事务 2：提交完整输出、用量、叶节点和下一份 op.state
```

崩溃在两次事务之间属于明确的不确定窗口。Provider 请求可能重复计费；工具只有声明 `replay: "safe"` 才能重放，`replay: "never"` 会生成合成的 interrupted 结果。已经落定的效果绝不重做。

### 11.3 待处理内容与上下文尾部不变量

助手响应和工具结果只预留 ID，落定时直接成为 entry。`steer`、`followUp`、`nextRun` 与步骤中途的树写入则先把完整载荷放进 `pending.entry/{id}`，队列只引用 ID；放置事务同时插入 entry、删除 register、移动 leaf 并从队列移除 ID。

因此每个提交边界上，待处理内容要么还在 register 中，要么已经成为 entry，不会出现半放置状态。这也保证同一 lane 的连续 provider context 除 compaction 外只在尾部增长，避免在已缓存上下文中间插入内容。

### 11.4 SQLite 后端与独立搜索

Node SQLite 后端现在位于 `packages/session-backends/sqlite-node/`，使用 `node:sqlite`，提供迁移、权威 entries/registers/usage 表、分段分支缓存、物化视图和可选 FTS。SQLite 写者租约带 fence token；旧写者失去租约后不得继续提交。

搜索仍是独立服务。共享 `SessionSearch` 只保证 `(sessionId, entryId)` 命中身份，并以 `AsyncIterable` 支持提前渲染和 `AbortSignal` 取消。内存/JSONL 可以扫描只读 session；SQLite FTS 在首次非空搜索时按需创建并从权威 entries 重建，此后由 trigger 同步。

### 11.5 `close()`、`abort()` 与 fault

- `abort()` 是业务中止：先持久记录取消意图，再向在途 effect 发信号，并完成工具结果对账。
- `close()` 是受控崩溃：停止接受新工作，在安全边界释放资源，但不伪造完成，也不删除可恢复的 operation；新进程可取得写者租约后继续。
- 权威提交失败会让 Harness 进入 faulted，停止全部新副作用。修复存储后，应从有效日志前缀重新打开并恢复。

不要用 PID、HTTP 健康或“进程还在”推断 durable operation 已完成；权威事实是 lane/op register 和终止事务。

### 11.6 显式遥测不是业务状态

`@earendil-works/pi-telemetry` 不使用全局 current span，也不绑定 OpenTelemetry。调用方把 `TelemetryContext` 显式传入，`startSpan()` 用回调管理 span 生命周期；关闭遥测时使用共享 `NOOP_TELEMETRY_CONTEXT`。应用可以实现 OpenTelemetry、Sentry 或日志适配器，并用一致性套件验证同步准入、父子关系、状态、属性合并和后端失败抑制。

Harness 与 AI 请求使用封闭、类型化 schema，名称以 `pi.harness.*`、`pi.session.*`、`pi.ai.*` 开头。遥测只用于诊断，不能存进会话、消息、快照或 deferred handle；默认也不应记录提示词、完成内容、工具参数/输出、文件内容、请求头或凭据。

### 11.7 模型目录缓存、凭据同步与取消

`ModelRuntime.create()` 默认恢复内置目录和 `~/.pi/agent/models-store.json` 中的缓存目录，不会自动访问 `pi.dev`。需要启动时联网刷新时显式设置 `allowModelNetwork` 和超时；也可以调用 `refresh({ allowNetwork: true, force: true, signal })`。同一提供商的普通网络刷新有四小时节流，`PI_OFFLINE` 会禁用模型网络访问。

`login()`、`logout()`、`setRuntimeApiKey()` 和 `removeRuntimeApiKey()` 只有在本地目录组合与可用性快照一致后才结束，但不会等待远端目录最新。凭据已经提交而本地同步失败时会抛出 `CredentialSynchronizationError`；网络刷新失败也不会撤销成功的凭据变更。公开刷新接受 `AbortSignal`，由 SDK 宿主决定截止时间。

## 12. 编写第一个扩展

### 12.1 扩展能做什么

扩展可以：

- 监听会话、消息、模型和工具事件；
- 注册自定义工具；
- 注册斜杠命令、快捷键和 CLI 参数；
- 在模型请求前修改上下文；
- 在工具执行前阻止危险操作；
- 修改工具结果；
- 向会话写入扩展状态；
- 读取当前会话限定后的模型列表；
- 链式转换用户、助手和思考块的 Markdown 显示，而不改写会话或模型上下文；
- 在交互模式中提供自定义 UI。

扩展与 Pi 进程权限相同，因此只能加载可信代码。

所有事件处理器都可以通过只读的 `ctx.scopedModels` 获取当前会话限定后的模型。这个列表由 `--models` 和 `enabledModels` 解析而来，与 `/scoped-models` 命令显示的集合一致；每一项包含 `model` 和可选的 `thinkingLevel`。空数组表示当前没有设置范围限制、所有可用模型均可使用，而不是“没有模型可用”。TUI 快捷键等扩展上下文也提供同一字段。

```typescript
pi.on("session_start", (_event, ctx) => {
  if (ctx.scopedModels.length === 0) {
    ctx.ui.notify("当前会话未限制模型范围", "info");
    return;
  }

  const names = ctx.scopedModels
    .map(({ model, thinkingLevel }) =>
      `${model.provider}/${model.id}${thinkingLevel ? `:${thinkingLevel}` : ""}`,
    )
    .join("\n");
  ctx.ui.notify(`当前会话可用模型：\n${names}`, "info");
});
```

### 12.2 放置位置

| 位置 | 作用域 |
|---|---|
| `~/.pi/agent/extensions/*.{ts,js}` | 用户级，全局生效 |
| `~/.pi/agent/extensions/*/index.{ts,js}` | 用户级，多文件扩展 |
| `.pi/extensions/*.{ts,js}` | 项目级，需要项目信任 |
| `.pi/extensions/*/index.{ts,js}` | 项目级，多文件扩展 |

临时测试：

```bash
pi -e ./my-extension.ts
```

即使同时使用 `--no-extensions`，显式传入的 `-e` 扩展仍会加载；这个组合表示“关闭自动发现，只加载我明确指定的扩展”。

### 12.3 一个安全门禁扩展

创建 `my-guard.ts`：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

const riskyCommand = /(^|\s)(sudo|rm\s+-rf|git\s+push\s+--force)(\s|$)/;

export default function guardExtension(pi: ExtensionAPI) {
  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName !== "bash") return;

    const command = String(event.input.command ?? "");
    if (!riskyCommand.test(command)) return;

    const allowed = await ctx.ui.confirm(
      "高风险命令",
      `是否允许执行：\n${command}`,
    );

    if (!allowed) {
      return {
        block: true,
        reason: "用户拒绝执行高风险命令",
      };
    }
  });

  pi.registerCommand("guard-status", {
    description: "查看安全门禁是否已加载",
    handler: async (_args, ctx) => {
      ctx.ui.notify("安全门禁已启用", "info");
    },
  });
}
```

测试：

```bash
pi -e ./my-guard.ts
```

进入 Pi 后运行：

```text
/guard-status
```

这个正则只用于演示 `tool_call` 门禁机制，并不是完整安全策略；`rm -fr`、间接 Shell 调用、编码后的命令或其他工具都可能绕过它。真正的权限控制仍应放在操作系统、容器或宿主策略层。

### 12.4 注册一个模型可调用的工具

扩展也可以把新工具加入模型的工具列表：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function helloTool(pi: ExtensionAPI) {
  pi.registerTool({
    name: "hello",
    label: "问候",
    description: "按姓名生成一条中文问候语",
    parameters: Type.Object({
      name: Type.String({ description: "需要问候的人名" }),
    }),
    async execute(_toolCallId, { name }) {
      return {
        content: [{ type: "text", text: `你好，${name}！` }],
        details: {},
      };
    },
  });
}
```

参数会先按 TypeBox schema 校验，再进入 `tool_call` 扩展钩子。高级扩展如果在钩子中修改参数，需要自行保证修改后的数据仍然有效，因为当前实现不会在修改后再做一次 schema 校验。

Pi 0.83.0 将内置 TypeBox 升级到 1.3.7。上面的 `Type.Object`、`Type.String` 仍然有效，但 `Type.Base`、`Type.Awaited`、`Type.Promise`、`Type.AsyncIterator`、`Type.Iterator`、`Type.Options` 和 `Value.Mutate` 等已弃用 API 已移除；依赖这些 API 的扩展需要迁移到受支持的接口。

### 12.5 转换 Markdown 显示

扩展可以注册同步的 Markdown 转换器，改变交互式 TUI 中普通用户文本、助手文本和思考块的显示：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function displayExtension(pi: ExtensionAPI) {
  pi.registerMarkdownTransformer(
    (markdown, { messageType, isStreaming, availableWidth }) => {
      if (isStreaming || messageType === "assistant-thinking") {
        return markdown;
      }

      return availableWidth >= 40
        ? markdown.replaceAll("-->", "→")
        : markdown;
    },
  );
}
```

转换器按扩展加载顺序串联，后一个转换器接收前一个转换器的结果。上下文包含：

- `messageType`：`"user"`、`"assistant"` 或 `"assistant-thinking"`；
- `isStreaming`：当前是否为助手流式增量；
- `availableWidth`：转换后 Markdown 可使用的准确终端列数。

这个钩子只影响显示。原始消息、JSONL 会话、模型上下文、JSON 输出和 RPC 输出都不改变。恢复历史会话、终端宽度变化和流式更新都会再次触发转换，因此处理器应保持同步、廉价且无副作用。某个转换器抛错时，Pi 会保留此前已经完成的转换，并继续运行后续转换器。

### 12.6 扩展生命周期

下图适用于 CLI 主流程，或 SDK 宿主已经调用 `bindExtensions()` 并主动管理扩展生命周期的场景。裸 `createAgentSession()` 不会自动触发 `session_start` 和 `resources_discover`；仅调用 `session.dispose()` 也不会发送 `session_shutdown`。

```mermaid
sequenceDiagram
    participant P as Pi 启动
    participant R as ResourceLoader
    participant E as ExtensionRunner
    participant S as AgentSession
    participant L as Agent Loop
    participant T as Tool

    P->>R: 加载全局与 CLI 扩展
    R->>E: project_trust
    E-->>R: 信任决定或不处理
    R->>E: 加载最终扩展集合
    S->>E: session_start
    S->>E: resources_discover
    S->>E: input
    S->>E: before_agent_start
    L->>E: context / provider hooks
    L->>E: tool_call
    E-->>L: allow / block
    L->>T: execute
    T-->>L: result
    L->>E: tool_result
    L->>E: agent_end
    S->>E: agent_settled
    P->>E: session_shutdown
```

扩展命令会在普通提示词处理前检查；一旦命中，命令处理器可以直接完成操作，不必把命令文本发送给模型。

`ctx.ui.select()`、`confirm()`、`input()`、`editor()` 和 `custom()` 周围会发送 `ui_prompt_start` / `ui_prompt_end`。它们是尽力而为、不会阻塞 UI 的通知事件；嵌套提示合并成一个最外层等待区间，适合让宿主把状态从“运行中”准确切换为“等待用户”。

## 13. 用 SDK 嵌入 Pi

### 13.1 最小示例

安装：

```bash
npm install @earendil-works/pi-coding-agent
```

代码：

```typescript
import {
  createAgentSession,
  ModelRuntime,
  SessionManager,
} from "@earendil-works/pi-coding-agent";

const modelRuntime = await ModelRuntime.create();
const { session } = await createAgentSession({
  modelRuntime,
  sessionManager: SessionManager.inMemory(process.cwd()),
  tools: ["read", "grep", "find", "ls"],
});

const unsubscribe = session.subscribe((event) => {
  if (
    event.type === "message_update" &&
    event.assistantMessageEvent.type === "text_delta"
  ) {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

try {
  await session.prompt("概括当前目录的代码结构。");
} finally {
  unsubscribe();
  session.dispose();
}
```

这个例子仍需要 Pi 能从认证文件或环境变量中找到可用凭据和模型。

### 13.2 `AgentSession` 与 `AgentSessionRuntime`

- `AgentSession`：处理当前会话中的提示词、事件、模型、工具、压缩和树导航。
- `AgentSessionRuntime`：直接负责新建、切换、分叉或导入会话，并重新创建与目标 `cwd` 绑定的服务。上层 `/clone` 和 RPC `clone` 通过 `fork(entryId, { position: "at" })` 实现，不是 Runtime 的独立 `clone()` 方法。

当 `runtime.newSession()`、`runtime.switchSession()` 或 `runtime.fork()` 成功后，`runtime.session` 会变成一个新实例。旧订阅绑定的是旧会话，需要重新订阅。

Runtime 替换会话前会先调用旧会话的 `abort()` 并等待响应结清，然后才发送关闭事件并销毁旧实例。这个顺序保证被中止轮次中的工具结果和 `aborted` 状态先写入原会话，避免会话切换、分叉或导入时丢失最后一段持久化数据。

### 13.3 SDK 集成结构

```mermaid
flowchart LR
    App[你的 Node.js 应用] --> Runtime[AgentSessionRuntime 可选]
    App --> Session[AgentSession]
    Runtime --> Session
    Session --> Loader[ResourceLoader]
    Session --> Model[ModelRuntime]
    Session --> Agent[agent-core Agent]
    Session --> Store[SessionManager]
    Agent --> Events[message/tool/turn/agent events]
    Events --> App
```

如果应用只需要一个不切换工作目录的临时会话，直接使用 `createAgentSession()` 通常足够；需要恢复、切换或分叉会话时，再引入 Runtime 层。

### 13.4 请求级网络注入

`pi-ai` 的 `StreamOptions`、`SimpleStreamOptions` 和 `ImagesOptions` 支持可选的 `fetch` 字段。它允许 SDK 宿主针对单次 HTTP 请求注入代理、审计、测试或特殊网络实现，而不用替换全局 `fetch`：

```typescript
const customFetch: typeof globalThis.fetch = (input, init) => {
  const headers = new Headers(init?.headers);
  headers.set("x-trace-id", crypto.randomUUID());
  return globalThis.fetch(input, { ...init, headers });
};

const stream = modelRuntime.streamSimple(model, context, {
  fetch: customFetch,
});

for await (const event of stream) {
  // 处理流式事件
}
```

需要注意四个边界：

1. 正确入口是 `modelRuntime.streamSimple(model, context, { fetch })`，或直接调用 `pi-ai` 的 Provider API；`fetch` 不是 `createAgentSession({ ... })` 的顶层选项。
2. 注入只影响当前请求，不会修改 `globalThis.fetch`，也不影响 WebSocket 传输。
3. 支持自定义 HTTP 传输的文本提供商和 OpenRouter 图像请求会使用它；具体适配器仍可拒绝该能力。
4. 当前 Google Generative AI 和 Google Vertex 适配器会拒绝非全局的 `fetch`，不能假定所有提供商行为相同。

### 13.5 自定义 `ResourceLoader` 的来源契约

从 Pi 0.83.0 起，导出的 `ResourceLoader` 接口要求自定义实现同时提供：

```typescript
getSystemPromptSource(): { path: string } | undefined;
getAppendSystemPromptSources(): Array<{ path: string }>;
```

这两个方法报告文件型系统提示词的来源，供启动页展示和宿主追踪；它们不返回提示词内容。系统提示词直接来自字面量时，分别返回 `undefined` 和空数组。已有自定义 `ResourceLoader` 若缺少这两个方法，会在升级后出现 TypeScript 类型错误。

## 14. 用 RPC 跨进程集成

启动：

```bash
pi --mode rpc
```

RPC 使用 stdin/stdout 上的一行一个 JSON 对象。命令可携带 `id`，用于关联响应：

```json
{"id":"state-1","type":"get_state"}
{"id":"prompt-1","type":"prompt","message":"只读分析当前仓库的入口"}
```

这里的“RPC”是 Pi 自定义的 JSONL 命令、响应和事件协议，不是 JSON-RPC 2.0。

输出中会同时出现：

- `type: "response"` 的命令响应；
- `message_start`、`message_update`、`tool_execution_*` 等运行事件；
- `extension_ui_request` 等扩展 UI 请求。

### 14.1 RPC 提示词时序

```mermaid
sequenceDiagram
    participant H as 宿主进程
    participant R as pi --mode rpc
    participant S as AgentSession

    H->>R: {"id":"p1","type":"prompt",...}
    R->>S: prompt(..., preflightResult)
    S-->>R: 预检接受
    R-->>H: response success, id=p1
    S-->>R: message_update / tool events
    R-->>H: 持续输出 JSONL 事件
    S-->>R: agent_settled
    R-->>H: agent_settled
```

`prompt` 的成功响应只表示输入已通过预检并被接受，不表示整个智能体任务已经结束。宿主应以 `agent_settled` 作为“重试、压缩和后续消息也都处理完毕”的完成信号。

### 14.2 RPC 的实现注意点

1. stdout 是协议通道，宿主必须逐行解析。
2. 命令响应和事件会交错，不能把“下一行”默认当成当前命令的最终结果。
3. 使用 `id` 关联响应。
4. 做流量控制；Pi 会等待原始 stdout 的背压。
5. 扩展请求交互时，宿主要返回 `extension_ui_response`。
6. 切换会话后，RPC 运行时会重新绑定扩展和事件订阅。
7. 要模拟交互式 Escape，先发送 `clear_queue` 取回并清空 steering/follow-up 文本，再发送 `abort`，最后把文本恢复到客户端编辑器；只发 `abort` 时，剩余队列仍可能继续运行。
8. `--no-tools` 只移除模型可调用的工具，不能阻止宿主直接发送 RPC `bash` 命令；如果宿主不应拥有执行能力，必须在宿主协议层和操作系统权限层同时限制。

### 14.3 `pi-protocol`、Client/Server 与现行 RPC 的边界

`@earendil-works/pi-protocol` 定义的是实验性远程会话二进制协议 v1。每条消息在 wire（线上字节格式）中由两部分组成：

```text
[4 字节无符号大端 CBOR 长度][一个 definite-length CBOR 消息]
```

第一条客户端消息必须是只带 `PROTOCOL_VERSION` 的 `hello`。Transport 必须在交换协议字节之前完成认证和访问控制，例如 Unix socket 使用文件系统权限，网络传输在连接建立时认证。后续消息使用带 `id` 的请求/响应信封和服务端事件信封。公开命令包括列出、新建、附加、分离会话，以及 prompt、steer、abort、切换模型和思考等级。

状态消费必须遵守一个关键规则：

- server/session snapshot（快照）是权威状态，带有 revision、会话摘要、transcript 和排队 steering；
- progress 事件只是流式 UI 提示，不能单独归并成权威状态。

它与当前 RPC 及新远程会话实现的关系如下：

| 维度 | `pi --mode rpc` | `pi-protocol` + `pi-client` + `PiServer` |
|---|---|---|
| 当前状态 | 已接入 CLI，可直接运行 | 客户端、服务端核心和 Unix transport 已实现；backend 与旧 CLI 迁移未完成 |
| 编码与分帧 | stdin/stdout 上的 JSONL | 4 字节长度前缀 + CBOR |
| 提供内容 | 命令处理、AgentSession 接线、事件输出 | schema、请求关联、权威快照、会话租约、监听器和会话服务核心；认证属于 transport 建连阶段 |
| transport | 标准输入输出 | 根 client/server 与传输无关；另有 Node/Bun Unix socket 子路径 |
| 安全责任 | 宿主和操作系统负责权限边界 | transport 在协议前完成认证/访问控制；协议双方校验帧上限，宿主仍负责授权、backend 与系统隔离 |
| 兼容性 | 当前产品协议 | 实验性，无兼容性保证 |

`PiClient` 不会自动重连。一个连接可附加多个会话，`SessionLease` 以 shared（共享）或 exclusive（独占）模式协调本地所有权；最后一个 lease 释放后才向服务端 detach（分离）。服务端或成功响应携带的 snapshot 是权威状态，progress 事件只用于流式呈现。

`PiServer` 通过已经完成认证的 listener 接收有序字节连接，首条协议消息只完成版本握手，再把命令转给 `PiSessionBackend`。会话列表返回无需取得运行时即可读取的 `SessionMetadata`；phase、model、thinking level、attachment 和 locking 等运行时状态只出现在已取得会话的 `SessionSnapshot` 中。同一个持久会话在进程内只打开一个 `PiSessionRuntime`，多个连接可以附加并接收快照或进度事件；冲突操作应由 runtime 拒绝，而不是由服务端悄悄排队。

coding-agent 的 `RemoteSession` 在 `PiClient` 之上进一步协调 open/create/submit/abort/reconnect 生命周期，并把权威 transcript snapshot 与 progress 合并为 UI 可消费状态。它是可复用控制器，不表示当前 `pi` CLI 已改为远程模式。

## 15. SDK、RPC、CLI 和远程会话栈的取舍

| 维度 | CLI/JSON | RPC | SDK | 远程会话栈 |
|---|---|---|---|---|
| 进程边界 | 独立进程 | 独立进程 | 同一 Node.js 进程 | client 与 server 分离，由 transport 决定 |
| 语言限制 | 无 | 无 | TypeScript/JavaScript | wire 格式与运行时无关；当前 client/server 为 TypeScript |
| 集成难度 | 最低 | 中等 | 中等到高 | 高；需 backend、安全传输和部署生命周期 |
| API 控制粒度 | 参数与事件 | 命令、响应与事件 | 完整对象模型 | 远程会话命令、权威快照、进度、租约和连接生命周期 |
| 故障隔离 | 进程级较好；不提供权限或数据隔离 | 进程级较好；不提供权限或数据隔离 | 与宿主共享进程 | 连接和服务进程级；数据与权限隔离仍由宿主负责 |
| 自定义资源 | CLI 参数与设置 | 与 CLI 一致 | 可注入 ResourceLoader | 由 `PiSessionBackend` 的实际 runtime 决定 |
| 会话替换 | 命令行参数 | RPC 命令 | AgentSessionRuntime | create/attach/detach + shared/exclusive lease；RemoteSession 协调替换 |
| 典型用途 | 自动化脚本 | IDE、桌面端、跨语言宿主 | Node.js 产品与测试 | 多会话远程服务、桌面/守护进程架构 |

## 16. 安全边界

### 16.1 项目信任不是沙箱

```mermaid
flowchart LR
    Repo[仓库内容与 .pi 资源] --> Trust{项目信任}
    Trust -- 拒绝 --> Skip[跳过项目动态资源]
    Trust -- 允许 --> Load[加载项目设置、包与扩展]
    Load --> Process[Pi 进程]
    Skip --> Process
    Model[模型输出] --> Process
    Process --> Tools[bash / powershell / write / edit / read]
    Tools --> OS[操作系统用户权限范围]
    Sandbox[容器 / VM / 微型虚拟机] -. 真正的隔离边界 .-> OS
```

项目信任只能降低未经允许加载项目扩展和设置的风险，不能约束工具执行范围。Pi、扩展、包和 Shell 命令都运行在同一用户权限边界内。

### 16.2 实际建议

- 处理陌生仓库时，先使用 `--tools read,grep,find,ls`。
- 需要写入时，确保工作区有 Git 或其他可回退检查点。
- 无人值守任务放进容器、虚拟机或受策略控制的沙箱。
- 只挂载任务必需的目录，能只读就不要读写挂载。
- 只注入最低限度、尽量短期的凭据。
- 不需要联网时限制网络。
- 安装 Pi 包或扩展前审查源码；它们可执行任意代码。
- npm 或 Git 来源的 Pi 包安装过程可能执行依赖生命周期脚本，不能把安装主程序时使用的 `--ignore-scripts` 误认为对所有后续包安装都有效。
- 把模型输出、仓库文档和构建日志都视为可能包含提示词注入的非可信输入。
- 不要把 `--offline` 当成网络沙箱；它用于关闭部分启动期网络操作，并不会构成操作系统级网络隔离。
- 可信配置中的某些值支持以 `!` 开头执行 Shell 命令来动态解析，因此 `models.json` 和认证相关配置也应按可执行配置审查。

## 17. 一套可复用的实践流程

### 17.1 阶段一：只读建立事实

```bash
pi --tools read,grep,find,ls
```

提示词示例：

```text
先阅读入口、配置、测试脚本和项目说明。
只报告能够从代码验证的事实；不修改文件。
列出你仍无法确认的部分。
```

### 17.2 阶段二：限定修改范围

```text
只修改 src/auth 和对应测试。
不要修改依赖和锁文件。
完成后运行项目规定的检查，并展示变更摘要。
```

### 17.3 阶段三：检查结果

```text
检查 git diff，区分本次改动和工作区已有改动。
说明运行了哪些验证，哪些没有运行，以及原因。
```

### 17.4 阶段四：保存或分支

- 用 `/name` 给会话命名。
- 用 `/tree` 在同一会话中探索替代方案。
- 用 `/fork` 从早期需求创建独立会话。
- 用 `/clone` 保留当前活动分支后继续试验。
- 上下文接近上限时用 `/compact`。

## 18. 常见问题排查

### 18.1 没有可用模型

检查：

```bash
pi --list-models
```

然后确认：

- 已通过 `/login` 登录；
- 提供商环境变量存在；
- 模型与提供商名称匹配；
- 凭据没有过期；
- 网络和代理设置允许访问提供商。

### 18.2 项目扩展或设置没有加载

检查：

- 项目是否获得信任；
- 非交互模式是否需要 `--approve`；
- 是否使用了 `--no-extensions`、`--no-skills` 等参数；
- 资源是否位于 `.pi/` 的正确目录；
- `/reload` 后是否出现诊断信息。

扩展加载失败时可先隔离问题：

```bash
pi --no-extensions
```

### 18.3 恢复会话后目录不对

会话头保存了 `cwd`。恢复其他项目的会话时，Pi 会按该目录重建设置、资源和模型环境；如果目录已经不存在，交互模式会询问是否使用回退目录，非交互模式会报错。

### 18.4 RPC 客户端误判完成

不要把 `{"type":"response","command":"prompt","success":true}` 当成任务完成。它只是预检成功。等待 `agent_settled`。

### 18.5 会话太长

- 使用 `/compact`；
- 用 `/tree` 离开无关分支时生成分支摘要；
- 用 `/fork` 或 `/clone` 把目标路径拆成独立会话；
- 避免把不必要的大文件和命令输出放入上下文。

## 19. 课程练习

### 练习一：只读仓库审计

目标：

1. 使用只读工具启动 Pi。
2. 找出项目入口、检查命令和构建产物。
3. 要求 Pi 区分已确认事实和无法验证内容。

验收：

- 没有文件被修改；
- 每条关键结论都能回指到具体文件；
- 没有把 README 与实际脚本冲突之处忽略掉。

### 练习二：扩展安全门禁

目标：

1. 完成本教程的 `my-guard.ts`。
2. 用 `pi -e` 加载。
3. 验证高风险命令需要确认。
4. 验证普通只读命令不受影响。

验收：

- `/guard-status` 可用；
- 拒绝确认后工具返回明确的阻止原因；
- 扩展错误不会被静默吞掉。

### 练习三：SDK 或 RPC 宿主

任选一种：

- SDK：实时打印 `text_delta`，并在结束时释放会话。
- RPC：按 `id` 关联响应，持续接收事件，等待 `agent_settled`。

验收：

- 能区分提示词预检成功与智能体任务完成；
- 能处理中间工具事件；
- 进程退出时能完成清理。

## 20. 最小记忆清单

1. `coding-agent` 是产品和集成层，`agent-core` 是循环内核，`pi-ai` 是模型层。
2. 当前 CLI 默认使用追加式 JSONL 会话树。
3. 一次 Agent 运行可能包含多次模型请求和多次工具调用。
4. `AgentSession` 负责把 Agent、扩展、认证、资源和持久化接起来。
5. `/tree` 在同一文件分支，`/fork` 和 `/clone` 创建新文件。
6. `custom` 不进模型上下文，`custom_message` 会进入。
7. SDK 适合同进程 Node.js 集成，RPC 适合跨进程和跨语言集成。
8. `prompt` 的 RPC 成功响应不是任务完成信号，`agent_settled` 才是。
9. 默认交互模式使用 `TuiMainScreen`；`pi --tui-mode fullscreen` 启用带可滚动、可全文搜索对话记录和固定底部停靠区的 `TuiAltScreen`，并可关闭选择即复制。
10. `registerMarkdownTransformer()` 只改 TUI 显示，不改会话或模型上下文。
11. `pi-protocol` 已由实验性的 `PiClient` 和 `PiServer` 使用，但它们尚未替换现行 JSONL RPC 或旧 server CLI。
12. Durable Harness 的权威数据只有不可变 entries、可变 registers 和追加式 usage ledger；索引与搜索都是派生投影。
13. Lane 是单写者会话内部的并行操作域；`op.state` 是恢复所需的总量程序计数器。
14. Provider 和真实工具调用都采用“意图提交 → 外部效果 → 落定提交”；不确定工具只有 `replay: "safe"` 才可重放。
15. `AgentHarness.close()` 保留可恢复操作；业务取消应调用 `abort()`。
16. `/model`、`/thinking` 默认只改当前会话；Ctrl+S 才保存启动默认值。
17. RPC 客户端恢复 Escape 行为时，应先 `clear_queue` 再 `abort`。
18. 项目信任不是沙箱。
19. `stopReason` 用于跨提供商控制流，`rawStopReason` 用于提供商诊断。
20. 不可信任务必须依赖容器、虚拟机或其他操作系统级隔离。

## 21. 中英文文档与当前源码的已知漂移

仓库的中英文文档整体结构一致，但有些内容共同落后于当前实现。阅读时应以代码为最终依据：

| 主题 | 文档现状 | 当前源码 |
|---|---|---|
| Node.js 版本 | 快速入门没有醒目标明最低版本 | `packages/coding-agent/package.json` 要求 `>=22.19.0` |
| 会话压缩 | `session-format` 把 Harness 的 `retainedTail` 放进同一篇格式说明 | 当前 CLI 使用的 `SessionManager` 压缩条目没有该字段 |
| 压缩时间戳 | 部分压缩示例使用数字 | 当前 CLI 条目使用 ISO 字符串 |
| RPC 名称 | 个别 SDK 文档称其为 JSON-RPC | 实际是自定义 JSONL 协议，不是 JSON-RPC 2.0 |
| RPC 完成信号 | 个别示例在 `agent_end` 后结束 | 需要等待 `agent_settled` 才包含重试、压缩和后续消息 |
| 扩展发现 | 文档主要写 `.ts` 与 `index.ts` | 实现也支持 `.js` 与 `index.js` |
| Durable Harness | 旧中文资料仍可能引用已经删除的两份 v2 候选稿 | 当前权威规范为 `packages/agent/docs/harness.md`，并已实现 lane、register、持久 operation、恢复、abort/close 和 effects 边界 |
| 远程协议认证 | 旧说明把 bearer token 放在 `hello` 中 | 协议当前为 v1，`hello` 只含版本；transport 在协议字节交换前完成认证 |
| JSON/RPC 流式事件 | 旧客户端累积 `message_update.message` 与 `partial` | 当前事件只发 delta 与累计 usage；客户端按 `contentIndex` 组装，`message_end.message` 才是权威消息 |

这也是本教程分别引用源码和中英文文档、并明确“当前 CLI”与“通用 Harness”边界的原因。

## 22. 源码与文档索引

### 关键源码

- CLI 入口：`../packages/coding-agent/src/cli.ts`
- CLI 主流程：`../packages/coding-agent/src/main.ts`
- SDK：`../packages/coding-agent/src/core/sdk.ts`
- AgentSession：`../packages/coding-agent/src/core/agent-session.ts`
- AgentSessionRuntime：`../packages/coding-agent/src/core/agent-session-runtime.ts`
- 会话管理：`../packages/coding-agent/src/core/session-manager.ts`
- 资源加载：`../packages/coding-agent/src/core/resource-loader.ts`
- 扩展上下文类型：`../packages/coding-agent/src/core/extensions/types.ts`
- 扩展 Markdown 转换链：`../packages/coding-agent/src/core/extensions/runner.ts`、`../packages/coding-agent/src/modes/interactive/components/markdown-transform.ts`
- 交互式 TUI 选择：`../packages/coding-agent/src/modes/interactive/interactive-mode.ts`
- RPC 类型与实现：`../packages/coding-agent/src/modes/rpc/rpc-types.ts`、`../packages/coding-agent/src/modes/rpc/rpc-mode.ts`
- 模型请求选项：`../packages/ai/src/types.ts`
- OpenAI-compatible 结束原因兼容：`../packages/ai/src/api/openai-completions.ts`
- 简化请求选项映射：`../packages/ai/src/api/simple-options.ts`
- Agent 状态：`../packages/agent/src/agent.ts`
- Agent 循环：`../packages/agent/src/agent-loop.ts`
- Harness：`../packages/agent/src/harness/agent-harness.ts`
- Harness 类型与公开接口：`../packages/agent/src/harness/types.ts`、`../packages/agent/src/harness/agent-harness.ts`
- Harness 会话、存储与后端：`../packages/agent/src/harness/session/`
- Harness 遥测 schema：`../packages/agent/src/harness/telemetry.ts`
- 消息与停止原因类型：`../packages/ai/src/types.ts`
- TUI 共享接口与渲染器：`../packages/tui/src/tui.ts`、`../packages/tui/src/tui-main-screen.ts`、`../packages/tui/src/tui-alt-screen.ts`
- TUI 受约束布局：`../packages/tui/src/layout.ts`、`../packages/tui/src/components/v-stack.ts`、`../packages/tui/src/components/h-stack.ts`、`../packages/tui/src/components/scroll-view.ts`
- 二进制协议 schema、编解码与分帧：`../packages/protocol/src/schemas.ts`、`../packages/protocol/src/codec.ts`、`../packages/protocol/src/framing.ts`
- 远程会话客户端：`../packages/client/src/client.ts`、`../packages/client/src/session-handle.ts`、`../packages/client/src/connection.ts`
- 远程会话服务端：`../packages/server/src/server.ts`、`../packages/server/src/sessions.ts`、`../packages/server/src/transports/unix/listener.ts`
- coding-agent 远程协调器：`../packages/coding-agent/src/client/remote-session.ts`
- SQLite session backend：`../packages/session-backends/sqlite-node/src/`
- 厂商中立遥测：`../packages/telemetry/src/`

### 延伸阅读

- [快速入门](../packages/coding-agent/docs/quickstart.zh-CN.md)
- [使用 Pi](../packages/coding-agent/docs/usage.zh-CN.md)
- [提供商](../packages/coding-agent/docs/providers.zh-CN.md)
- [会话](../packages/coding-agent/docs/sessions.zh-CN.md)
- [会话格式](../packages/coding-agent/docs/session-format.zh-CN.md)
- [上下文压缩](../packages/coding-agent/docs/compaction.zh-CN.md)
- [扩展](../packages/coding-agent/docs/extensions.zh-CN.md)
- [快捷键](../packages/coding-agent/docs/keybindings.zh-CN.md)
- [技能](../packages/coding-agent/docs/skills.zh-CN.md)
- [Pi 包](../packages/coding-agent/docs/packages.zh-CN.md)
- [SDK](../packages/coding-agent/docs/sdk.zh-CN.md)
- [RPC 模式](../packages/coding-agent/docs/rpc.zh-CN.md)
- [安全](../packages/coding-agent/docs/security.zh-CN.md)
- [容器化](../packages/coding-agent/docs/containerization.zh-CN.md)
- [Durable Harness 实现规范](../packages/agent/docs/harness.zh-CN.md)
- [会话搜索](../packages/agent/docs/search.zh-CN.md)
- [Harness 遥测 Schema](../packages/agent/docs/telemetry-schema.zh-CN.md)
- [遥测包](../packages/telemetry/README.zh-CN.md)
- [实验性远程会话协议](../packages/protocol/README.zh-CN.md)
