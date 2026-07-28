# 会话文件格式

会话以 JSONL（JSON Lines）文件存储，每一行都是带 `type` 字段的 JSON 对象。会话条目通过 `id`/`parentId` 组成树形结构，因此可以在同一文件中创建分支。

## 文件位置

```
~/.pi/agent/sessions/--<path>--/<timestamp>_<uuid>.jsonl
```

其中 `<path>` 是将工作目录中的 `/` 替换为 `-` 后得到的路径。

## 删除会话

可以直接删除 `~/.pi/agent/sessions/` 下相应的 `.jsonl` 文件。

也可以通过 `/resume` 交互删除：选中会话，按 `Ctrl+D`，然后确认。如果系统中存在 `trash` CLI，Pi 会使用它，避免永久删除。

## 会话版本

会话头包含版本字段：

- **版本 1**：线性条目序列（旧版，加载时自动迁移）
- **版本 2**：通过 `id`/`parentId` 连接的树形结构
- **版本 3**：将 `hookMessage` role 重命名为 `custom`（统一扩展）

加载现有会话时，会自动迁移到当前版本（v3）。

## 源文件

GitHub 源码（[pi-mono](https://github.com/earendil-works/pi-mono)）：

- [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/session-manager.ts)——会话条目类型和 SessionManager
- [`packages/coding-agent/src/core/messages.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/messages.ts)——扩展消息类型（BashExecutionMessage、CustomMessage 等）
- [`packages/ai/src/types.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/ai/src/types.ts)——基础消息类型（UserMessage、AssistantMessage、ToolResultMessage）
- [`packages/agent/src/types.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/agent/src/types.ts)——AgentMessage 联合类型

项目中的 TypeScript 定义可在 `node_modules/@earendil-works/pi-coding-agent/dist/` 和 `node_modules/@earendil-works/pi-ai/dist/` 中查看。

## 消息类型

会话条目包含 `AgentMessage` 对象。解析会话和编写扩展时，必须理解这些类型。

### 内容块

消息包含带类型的内容块数组：

```typescript
interface TextContent {
  type: "text";
  text: string;
}

interface ImageContent {
  type: "image";
  data: string;      // base64 encoded
  mimeType: string;  // e.g., "image/jpeg", "image/png"
}

interface ThinkingContent {
  type: "thinking";
  thinking: string;
}

interface ToolCall {
  type: "toolCall";
  id: string;
  name: string;
  arguments: Record<string, any>;
}
```

### 基础消息类型（来自 pi-ai）

```typescript
interface UserMessage {
  role: "user";
  content: string | (TextContent | ImageContent)[];
  timestamp: number;  // Unix ms
}

interface AssistantMessage {
  role: "assistant";
  content: (TextContent | ThinkingContent | ToolCall)[];
  api: string;
  provider: string;
  model: string;
  usage: Usage;
  stopReason: "stop" | "length" | "toolUse" | "error" | "aborted";
  errorMessage?: string;
  timestamp: number;
}

interface ToolResultMessage {
  role: "toolResult";
  toolCallId: string;
  toolName: string;
  content: (TextContent | ImageContent)[];
  details?: any;      // Tool-specific metadata
  usage?: Usage;      // Nested LLM work performed by the tool
  isError: boolean;
  timestamp: number;
}

interface Usage {
  input: number;
  output: number;
  cacheRead: number;
  cacheWrite: number;
  totalTokens: number;
  cost: {
    input: number;
    output: number;
    cacheRead: number;
    cacheWrite: number;
    total: number;
  };
}
```

pi-ai 导出的 `StopReason` 类型还包含 `"pending"`，但它只用于流事件中的部分消息。Pi 持久化助手消息前，终态 `done`/`error` 消息会把它替换为完成原因，因此会话 JSONL 中不应出现 `"pending"`。

### 扩展消息类型（来自 pi-coding-agent）

```typescript
interface BashExecutionMessage {
  role: "bashExecution";
  command: string;
  output: string;
  exitCode: number | undefined;
  cancelled: boolean;
  truncated: boolean;
  fullOutputPath?: string;
  excludeFromContext?: boolean;  // true for !! prefix commands
  timestamp: number;
}

interface CustomMessage {
  role: "custom";
  customType: string;            // Extension identifier
  content: string | (TextContent | ImageContent)[];
  display: boolean;              // Show in TUI
  details?: any;                 // Extension-specific metadata
  timestamp: number;
}

interface BranchSummaryMessage {
  role: "branchSummary";
  summary: string;
  fromId: string;                // Entry we branched from
  timestamp: number;
}

interface CompactionSummaryMessage {
  role: "compactionSummary";
  summary: string;
  tokensBefore: number;
  timestamp: number;
}
```

### AgentMessage 联合类型

```typescript
type AgentMessage =
  | UserMessage
  | AssistantMessage
  | ToolResultMessage
  | BashExecutionMessage
  | CustomMessage
  | BranchSummaryMessage
  | CompactionSummaryMessage;
```

## 条目基类

除 `SessionHeader` 外，所有条目都扩展 `SessionEntryBase`：

```typescript
interface SessionEntryBase {
  type: string;
  id: string;           // 8-char hex ID
  parentId: string | null;  // Parent entry ID (null for first entry)
  timestamp: string;    // ISO timestamp
}
```

## 条目类型

### SessionHeader

文件第一行，只包含元数据，不属于会话树，因此没有 `id`/`parentId`。

```json
{"type":"session","version":3,"id":"uuid","timestamp":"2024-12-03T14:00:00.000Z","cwd":"/path/to/project"}
```

通过 `/fork`、`/clone` 或 `newSession({ parentSession })` 从其他会话创建时：

```json
{"type":"session","version":3,"id":"uuid","timestamp":"2024-12-03T14:00:00.000Z","cwd":"/path/to/project","parentSession":"/path/to/original/session.jsonl"}
```

### SessionMessageEntry

对话消息，`message` 字段包含 `AgentMessage`。

```json
{"type":"message","id":"a1b2c3d4","parentId":"prev1234","timestamp":"2024-12-03T14:00:01.000Z","message":{"role":"user","content":"Hello"}}
{"type":"message","id":"b2c3d4e5","parentId":"a1b2c3d4","timestamp":"2024-12-03T14:00:02.000Z","message":{"role":"assistant","content":[{"type":"text","text":"Hi!"}],"provider":"anthropic","model":"claude-sonnet-4-5","usage":{...},"stopReason":"stop"}}
{"type":"message","id":"c3d4e5f6","parentId":"b2c3d4e5","timestamp":"2024-12-03T14:00:03.000Z","message":{"role":"toolResult","toolCallId":"call_123","toolName":"bash","content":[{"type":"text","text":"output"}],"isError":false}}
```

### ModelChangeEntry

用户在会话中切换模型时产生：

```json
{"type":"model_change","id":"d4e5f6g7","parentId":"c3d4e5f6","timestamp":"2024-12-03T14:05:00.000Z","provider":"openai","modelId":"gpt-4o"}
```

### ThinkingLevelChangeEntry

用户改变推理级别时产生：

```json
{"type":"thinking_level_change","id":"e5f6g7h8","parentId":"d4e5f6g7","timestamp":"2024-12-03T14:06:00.000Z","thinkingLevel":"high"}
```

### CompactionEntry

上下文压缩时创建，保存较早消息的摘要。

```json
{"type":"compaction","id":"f6g7h8i9","parentId":"e5f6g7h8","timestamp":"2024-12-03T14:10:00.000Z","summary":"User discussed X, Y, Z...","firstKeptEntryId":"c3d4e5f6","tokensBefore":50000}
```

新版 Harness 生成的压缩条目会直接包含压缩后保留的上下文，不再使用 `firstKeptEntryId`：

```json
{"type":"compaction","id":"f6g7h8i9","parentId":"e5f6g7h8","timestamp":"2024-12-03T14:10:00.000Z","summary":"User discussed X, Y, Z...","tokensBefore":50000,"retainedTail":[{"role":"user","content":"latest request"},{"role":"assistant","content":[{"type":"text","text":"latest reply"}],"provider":"anthropic","model":"claude-sonnet-4-5","usage":{...},"stopReason":"stop"}]}
```

可选字段：

- `usage`：生成摘要的 LLM 用量，计入会话 token 和费用合计
- `retainedTail`：压缩后保留的实体化 `AgentMessage[]`。仅为兼容旧会话而可选；新版 Harness 压缩包含该字段，因此无需遍历压缩条目之前的旧条目，就能从检查点重建上下文。
- `details`：实现专用数据（默认实现如 `{ readFiles: string[], modifiedFiles: string[] }`，扩展也可使用自定义数据）
- `fromHook`：由扩展生成时为 `true`，Pi 生成时为 `false`/`undefined`（旧字段名）
- `firstKeptEntryId`：兼容旧条目格式

### BranchSummaryEntry

通过 `/tree` 切换分支，并由 LLM 对离开分支到共同祖先的内容生成摘要时创建，用于保留被放弃路径的上下文。

```json
{"type":"branch_summary","id":"g7h8i9j0","parentId":"a1b2c3d4","timestamp":"2024-12-03T14:15:00.000Z","fromId":"f6g7h8i9","summary":"Branch explored approach A..."}
```

可选字段：

- `usage`：生成摘要的 LLM 用量，计入会话 token 和费用合计
- `details`：默认实现中的文件跟踪数据（`{ readFiles: string[], modifiedFiles: string[] }`），或扩展自定义数据
- `fromHook`：由扩展生成时为 `true`，Pi 生成时为 `false`/`undefined`（旧字段名）

### CustomEntry

用于持久化扩展状态，**不进入** LLM 上下文。

```json
{"type":"custom","id":"h8i9j0k1","parentId":"g7h8i9j0","timestamp":"2024-12-03T14:20:00.000Z","customType":"my-extension","data":{"count":42}}
```

扩展重新加载时，通过 `customType` 识别自己的条目。交互模式可以用 `pi.registerEntryRenderer(customType, renderer)` 渲染自定义条目，但它们仍不会进入 LLM 上下文。

### CustomMessageEntry

扩展注入且**会进入** LLM 上下文的消息。

```json
{"type":"custom_message","id":"i9j0k1l2","parentId":"h8i9j0k1","timestamp":"2024-12-03T14:25:00.000Z","customType":"my-extension","content":"Injected context...","display":true}
```

字段：

- `content`：字符串或 `(TextContent | ImageContent)[]`，与 UserMessage 相同
- `display`：`true` 表示以独立样式显示在 TUI 中，`false` 表示隐藏
- `details`：可选的扩展专用元数据，不发送给 LLM

### LabelEntry

用户为某条目设置的书签/标记。

```json
{"type":"label","id":"j0k1l2m3","parentId":"i9j0k1l2","timestamp":"2024-12-03T14:30:00.000Z","targetId":"a1b2c3d4","label":"checkpoint-1"}
```

将 `label` 设为 `undefined` 可清除标签。

### SessionInfoEntry

会话元数据，例如用户定义的显示名称。通过 `/name`、`--name`/`-n`，或扩展中的 `pi.setSessionName()` 设置。

```json
{"type":"session_info","id":"k1l2m3n4","parentId":"j0k1l2m3","timestamp":"2024-12-03T14:35:00.000Z","name":"Refactor auth module"}
```

设置后，会话选择器（`/resume`）会显示会话名称，而不是第一条消息。

## 树形结构

条目组成一棵树：

- 第一个条目的 `parentId` 为 `null`
- 后续条目通过 `parentId` 指向父条目
- 创建分支时，从较早条目生成新的子条目
- “叶节点”是会话树中的当前位置

```
[user msg] ─── [assistant] ─── [user msg] ─── [assistant] ─┬─ [user msg] ← current leaf
                                                            │
                                                            └─ [branch_summary] ─── [user msg] ← alternate branch
```

## 构建上下文

`buildContextEntries()` 从当前叶节点遍历到根节点，生成活动条目列表，并正确处理上下文压缩：

1. 收集路径上的全部条目
2. 如果路径上存在 `CompactionEntry`：
   - 先包含压缩条目
   - 存在 `retainedTail` 时，将其作为完整检查点，并包含压缩后的条目
   - 否则包含从 `firstKeptEntryId` 到压缩条目的条目
   - 然后包含压缩后的条目
3. 保留所选范围内的非消息条目，供交互模式渲染

`buildSessionContext()` 以该条目列表为基础，生成供 LLM 使用的消息列表：

1. 从完整路径提取当前模型和推理级别设置
2. 将所选条目转换为消息：
   - `message` → 已保存的 `AgentMessage`
   - `compaction` → `compactionSummary`，存在时加上 `retainedTail`
   - `branch_summary` → `branchSummary`
   - `custom_message` → `CustomMessage`
   - `custom` → 不生成上下文消息

因此，新版压缩条目相当于完整检查点。`retainedTail` 只为保证仅存储 `firstKeptEntryId` 的旧会话仍可加载而保持可选。

## 解析示例

```typescript
import { readFileSync } from "fs";

const lines = readFileSync("session.jsonl", "utf8").trim().split("\n");

for (const line of lines) {
  const entry = JSON.parse(line);

  switch (entry.type) {
    case "session":
      console.log(`Session v${entry.version ?? 1}: ${entry.id}`);
      break;
    case "message":
      console.log(`[${entry.id}] ${entry.message.role}: ${JSON.stringify(entry.message.content)}`);
      break;
    case "compaction":
      console.log(`[${entry.id}] Compaction: ${entry.tokensBefore} tokens summarized`);
      break;
    case "branch_summary":
      console.log(`[${entry.id}] Branch from ${entry.fromId}`);
      break;
    case "custom":
      console.log(`[${entry.id}] Custom (${entry.customType}): ${JSON.stringify(entry.data)}`);
      break;
    case "custom_message":
      console.log(`[${entry.id}] Extension message (${entry.customType}): ${entry.content}`);
      break;
    case "label":
      console.log(`[${entry.id}] Label "${entry.label}" on ${entry.targetId}`);
      break;
    case "model_change":
      console.log(`[${entry.id}] Model: ${entry.provider}/${entry.modelId}`);
      break;
    case "thinking_level_change":
      console.log(`[${entry.id}] Thinking: ${entry.thinkingLevel}`);
      break;
  }
}
```

## SessionManager API

以编程方式处理会话时使用的主要方法。

### 静态创建方法

- `SessionManager.create(cwd, sessionDir?)`——新建会话
- `SessionManager.open(path, sessionDir?)`——打开现有会话文件
- `SessionManager.continueRecent(cwd, sessionDir?)`——继续最近的会话，没有则新建
- `SessionManager.inMemory(cwd?)`——只在内存中运行，不持久化
- `SessionManager.forkFrom(sourcePath, targetCwd, sessionDir?)`——从另一个项目的会话 fork

### 静态列表方法

- `SessionManager.list(cwd, sessionDir?, onProgress?)`——列出某个目录的会话
- `SessionManager.listAll(onProgress?)`——列出所有项目的全部会话

### 实例方法——会话管理

- `newSession(options?)`——开始新会话（选项：`{ parentSession?: string }`）
- `setSessionFile(path)`——切换到另一个会话文件
- `createBranchedSession(leafId)`——将分支提取到新会话文件

### 实例方法——追加（均返回条目 ID）

- `appendMessage(message)`——添加消息
- `appendThinkingLevelChange(level)`——记录推理级别变更
- `appendModelChange(provider, modelId)`——记录模型变更
- `appendCompaction(summary, firstKeptEntryId, tokensBefore, details?, fromHook?)`——添加上下文压缩
- `appendCustomEntry(customType, data?)`——扩展状态，不进入上下文
- `appendSessionInfo(name)`——设置会话显示名称
- `appendCustomMessageEntry(customType, content, display, details?)`——扩展消息，进入上下文
- `appendLabelChange(targetId, label)`——设置/清除标签

### 实例方法——会话树导航

- `getLeafId()`——当前位置
- `getLeafEntry()`——获取当前叶节点条目
- `getEntry(id)`——按 ID 获取条目
- `getBranch(fromId?)`——从条目遍历到根节点
- `getTree()`——获取完整树形结构
- `getChildren(parentId)`——获取直接子条目
- `getLabel(id)`——获取条目标签
- `branch(entryId)`——将叶节点移到较早条目
- `resetLeaf()`——将叶节点重置为 `null`（所有条目之前）
- `branchWithSummary(entryId, summary, details?, fromHook?)`——带上下文摘要创建分支

### 实例方法——上下文与信息

- `buildContextEntries()`——获取已应用上下文压缩的活动分支条目
- `buildSessionContext()`——获取供 LLM 使用的消息、thinkingLevel 和 model
- `getEntries()`——全部条目（不含头部）
- `getHeader()`——会话头元数据
- `getSessionName()`——从最新 `session_info` 条目获取显示名称
- `getCwd()`——工作目录
- `getSessionDir()`——会话存储目录
- `getSessionId()`——会话 UUID
- `getSessionFile()`——会话文件路径（内存会话为 undefined）
- `isPersisted()`——会话是否已保存到磁盘
