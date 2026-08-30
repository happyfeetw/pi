# 上下文压缩与分支摘要

LLM 的上下文窗口有限。对话过长时，Pi 会对较早的内容生成摘要，同时保留近期工作。本文介绍自动上下文压缩和分支摘要。

**源文件**（[pi-mono](https://github.com/earendil-works/pi-mono)）：

- [`packages/coding-agent/src/core/compaction/compaction.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)——自动压缩逻辑
- [`packages/coding-agent/src/core/compaction/branch-summarization.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)——分支摘要
- [`packages/coding-agent/src/core/compaction/utils.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/utils.ts)——共享工具（文件跟踪、序列化）
- [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/session-manager.ts)——条目类型（`CompactionEntry`、`BranchSummaryEntry`）
- [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/extensions/types.ts)——扩展事件类型

项目中的 TypeScript 定义可在 `node_modules/@earendil-works/pi-coding-agent/dist/` 中查看。

## 概览

Pi 有两种摘要机制：

| 机制 | 触发条件 | 目的 |
|-----------|---------|---------|
| 上下文压缩 | 上下文超过阈值，或执行 `/compact` | 摘要较早的消息，释放上下文空间 |
| 分支摘要 | 通过 `/tree` 导航 | 切换分支时保留原分支上下文 |

两者使用同一种结构化摘要格式，并以累积方式跟踪文件操作。上下文压缩和分支摘要请求会使用新的路由会话 ID；提供商支持时，还会禁用提示词缓存写入，因为这类一次性提示词通常不会复用。

## 上下文压缩

### 触发条件

满足以下条件时自动压缩：

```
contextTokens > contextWindow - reserveTokens
```

`reserveTokens` 默认为 16384，可在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置，用于为 LLM 响应预留空间。

在一次包含多个轮次的智能体运行中，工具执行完毕且结果已经追加后，Pi 会在开始下一次助手响应前检查该阈值。如果超过阈值，Pi 会在同一次智能体运行内完成压缩，再用摘要和保留消息继续执行。如果刚完成的工具批次会终止运行，且没有排队消息要求继续响应，则跳过这次轮次间检查。Pi 还会在处理新的用户提示词之前，以及底层智能体运行结束后检查阈值。

也可以使用 `/compact [instructions]` 手动触发；可选说明用于指定摘要重点。

### 工作原理

1. **寻找切分点**：从最新消息向前遍历并累加 token 估算值，直到达到 `keepRecentTokens`（默认 20k，可在全局或项目 `settings.json` 中配置）
2. **提取消息**：收集从上一个保留边界（或会话开始）到切分点之间的消息
3. **生成摘要**：调用 LLM 按结构化格式生成摘要；存在上一次摘要时，将其作为迭代上下文
4. **追加条目**：保存包含摘要和 `firstKeptEntryId` 的 `CompactionEntry`
5. **重建上下文**：为下一次请求重建会话上下文，使用摘要加上从 `firstKeptEntryId` 开始的消息

```
Before compaction:

  entry:  0     1     2     3      4     5     6      7      8     9
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┘
                └────────┬───────┘ └──────────────┬──────────────┘
               messagesToSummarize            kept messages
                                   ↑
                          firstKeptEntryId (entry 4)

After compaction (new entry appended):

  entry:  0     1     2     3      4     5     6      7      8     9     10
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│ cmp │
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┴─────┘
               └──────────┬──────┘ └──────────────────────┬───────────────────┘
                 not sent to LLM                    sent to LLM
                                                         ↑
                                              starts from firstKeptEntryId

What the LLM sees:

  ┌────────┬─────────┬─────┬─────┬──────┬──────┬─────┬──────┐
  │ system │ summary │ usr │ ass │ tool │ tool │ ass │ tool │
  └────────┴─────────┴─────┴─────┴──────┴──────┴─────┴──────┘
       ↑         ↑      └─────────────────┬────────────────┘
    prompt   from cmp          messages from firstKeptEntryId
```

多次压缩时，摘要范围从上一次压缩的保留边界（`firstKeptEntryId`）开始，而不是从压缩条目本身开始。如果路径中找不到该保留条目，则回退到上一次压缩条目之后的条目。这样，前一次压缩保留下来的消息也会进入下一次摘要，从而避免丢失。写入新的 `CompactionEntry` 前，Pi 还会根据重建后的会话上下文重新计算 `tokensBefore`，使 token 数准确反映被替换的压缩前上下文。

### 拆分轮次

一个“轮次”从用户消息开始，包含下一条用户消息之前的全部助手响应和工具调用。通常，压缩只在轮次边界切分。

如果单个轮次超过 `keepRecentTokens`，切分点会落在轮次中间的一条助手消息上，这称为“拆分轮次”：

```
Split turn (one huge turn exceeds budget):

  entry:  0     1     2      3     4      5      6     7      8
        ┌─────┬─────┬─────┬──────┬─────┬──────┬──────┬─────┬──────┐
        │ hdr │ usr │ ass │ tool │ ass │ tool │ tool │ ass │ tool │
        └─────┴─────┴─────┴──────┴─────┴──────┴──────┴─────┴──────┘
                ↑                                     ↑
         turnStartIndex = 1                  firstKeptEntryId = 7
                │                                     │
                └──── turnPrefixMessages (1-6) ───────┘
                                                      └── kept (7-8)

  isSplitTurn = true
  messagesToSummarize = []  (no complete turns before)
  turnPrefixMessages = [usr, ass, tool, ass, tool, tool]
```

对于拆分轮次，Pi 会生成两份摘要并合并：

1. **历史摘要**：以前的上下文（如果存在）
2. **轮次前缀摘要**：被拆分轮次的前半部分

### 切分点规则

有效的切分点包括：

- 用户消息
- 助手消息
- BashExecution 消息
- 自定义消息（custom_message、branch_summary）

绝不能在工具结果处切分，因为它必须与对应工具调用保留在一起。

### CompactionEntry 结构

定义在 [`session-manager.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface CompactionEntry<T = unknown> {
  type: "compaction";
  id: string;
  parentId: string;
  timestamp: number;
  summary: string;
  firstKeptEntryId: string;
  tokensBefore: number;
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default compaction uses this for details (from compaction.ts):
interface CompactionDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

扩展可以在 `details` 中保存任意可 JSON 序列化的数据。默认压缩会跟踪文件操作，自定义扩展实现也可以使用自己的结构。生成的摘要和扩展提供的摘要会在信息可用时保存 LLM `usage`，确保会话合计包括摘要生成用量。

实现参阅 [`prepareCompaction()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/compaction.ts) 和 [`compact()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)。直接通过程序生成摘要时，`generateSummary()` 返回摘要文本，`generateSummaryWithUsage()` 返回 `{ text, usage }`。

## 分支摘要

### 触发条件

使用 `/tree` 导航到另一个分支时，Pi 会询问是否为即将离开的工作生成摘要，将原分支上下文注入新分支。

### 工作原理

1. **寻找共同祖先**：旧位置与新位置共享的最深节点
2. **收集条目**：从旧叶节点向共同祖先回溯
3. **按预算准备**：在 token 预算内纳入消息，优先保留最新消息
4. **生成摘要**：调用 LLM 按结构化格式生成摘要
5. **追加条目**：在导航点保存 `BranchSummaryEntry`

```
Tree before navigation:

         ┌─ B ─ C ─ D (old leaf, being abandoned)
    A ───┤
         └─ E ─ F (target)

Common ancestor: A
Entries to summarize: B, C, D

After navigation with summary:

         ┌─ B ─ C ─ D
    A ───┤
         └─ E ─ F ─ [summary of B,C,D] (new leaf)
```

### 累积文件跟踪

上下文压缩和分支摘要都会累积跟踪文件。生成摘要时，Pi 从以下来源提取文件操作：

- 被摘要消息中的工具调用
- 以前的上下文压缩或分支摘要 `details`（如果存在）

因此，经过多次压缩或嵌套分支摘要后，文件跟踪仍会保留全部已读取和已修改文件历史。

### BranchSummaryEntry 结构

定义在 [`session-manager.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface BranchSummaryEntry<T = unknown> {
  type: "branch_summary";
  id: string;
  parentId: string;
  timestamp: number;
  summary: string;
  fromId: string;      // Entry we navigated from
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default branch summarization uses this for details (from branch-summarization.ts):
interface BranchSummaryDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

与上下文压缩一样，扩展可以在 `details` 中保存自定义数据。

实现参阅 [`collectEntriesForBranchSummary()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)、[`prepareBranchEntries()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) 和 [`generateBranchSummary()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)。

## 摘要格式

上下文压缩和分支摘要使用相同的结构化格式：

```markdown
## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
- [Requirements mentioned by user]

## Progress
### Done
- [x] [Completed tasks]

### In Progress
- [ ] [Current work]

### Blocked
- [Issues, if any]

## Key Decisions
- **[Decision]**: [Rationale]

## Next Steps
1. [What should happen next]

## Critical Context
- [Data needed to continue]

<read-files>
path/to/file1.ts
path/to/file2.ts
</read-files>

<modified-files>
path/to/changed.ts
</modified-files>
```

### 消息序列化

生成摘要前，消息通过 [`serializeConversation()`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/compaction/utils.ts) 序列化为文本：

```
[User]: What they said
[Assistant thinking]: Internal reasoning
[Assistant]: Response text
[Assistant tool calls]: read(path="foo.ts"); edit(path="bar.ts", ...)
[Tool result]: Output from tool
```

这样可以防止模型把内容误认为应该继续的对话。

序列化时，工具结果会截断到 2000 个字符，超出部分替换为标记，并注明截断字符数。工具结果（尤其来自 `read` 和 `bash` 的结果）通常是上下文的最大来源，这能把摘要请求控制在合理的 token 预算内。

## 通过扩展自定义摘要

扩展可以拦截和自定义上下文压缩及分支摘要。事件类型定义见 [`extensions/types.ts`](https://github.com/earendil-works/pi-mono/blob/main/packages/coding-agent/src/core/extensions/types.ts)。

### session_before_compact

在自动压缩或 `/compact` 前触发。可以取消，也可以提供自定义摘要。相关类型为 `SessionBeforeCompactEvent` 和 `CompactionPreparation`。

```typescript
pi.on("session_before_compact", async (event, ctx) => {
  const { preparation, branchEntries, customInstructions, reason, willRetry, signal } = event;

  // preparation.messagesToSummarize - messages to summarize
  // preparation.turnPrefixMessages - split turn prefix (if isSplitTurn)
  // preparation.previousSummary - previous compaction summary
  // preparation.fileOps - extracted file operations
  // preparation.tokensBefore - context tokens before compaction
  // preparation.firstKeptEntryId - where kept messages start
  // preparation.settings - compaction settings

  // branchEntries - all entries on current branch (for custom state)
  // reason - "manual" (/compact), "threshold", or "overflow"
  // willRetry - whether the aborted turn is retried after compaction (overflow recovery)
  // signal - AbortSignal (pass to LLM calls)

  // Cancel:
  return { cancel: true };

  // Custom summary:
  return {
    compaction: {
      summary: "Your summary...",
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      // usage: summaryResponse.usage, // Optional; included in session totals
      details: { /* custom data */ },
    }
  };
});
```

#### 将消息转换为文本

如需使用自己的模型生成摘要，请通过 `serializeConversation` 将消息转换为文本：

```typescript
import { convertToLlm, serializeConversation } from "@earendil-works/pi-coding-agent";

pi.on("session_before_compact", async (event, ctx) => {
  const { preparation } = event;

  // Convert AgentMessage[] to Message[], then serialize to text
  const conversationText = serializeConversation(
    convertToLlm(preparation.messagesToSummarize)
  );
  // Returns:
  // [User]: message text
  // [Assistant thinking]: thinking content
  // [Assistant]: response text
  // [Assistant tool calls]: read(path="..."); bash(command="...")
  // [Tool result]: output text

  // Now send to your model for summarization
  const { summary, usage } = await myModel.summarize(conversationText);

  return {
    compaction: {
      summary,
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      usage,
    }
  };
});
```

使用其他模型的完整示例见 [custom-compaction.ts](../examples/extensions/custom-compaction.ts)。

### session_compact_failed

手动或自动压缩失败或中止时触发。需要把 `session_before_compact` 尝试与最终结果配对的遥测扩展可以使用此事件。

```typescript
pi.on("session_compact_failed", async (event, ctx) => {
  const { reason, errorMessage, aborted, willRetry, fromExtension } = event;
  // reason - "manual"（/compact）、"threshold" 或 "overflow"
  // errorMessage - 非中止失败时存在
  // aborted - 压缩被取消或中止时为 true
  // willRetry - 压缩后是否会重试被中止的轮次
  // fromExtension - 是否正在使用扩展提供的压缩内容
});
```

### session_before_tree

在 `/tree` 导航前触发，无论用户是否选择生成摘要都会触发。可以取消导航，也可以提供自定义摘要。

```typescript
pi.on("session_before_tree", async (event, ctx) => {
  const { preparation, signal } = event;

  // preparation.targetId - where we're navigating to
  // preparation.oldLeafId - current position (being abandoned)
  // preparation.commonAncestorId - shared ancestor
  // preparation.entriesToSummarize - entries that would be summarized
  // preparation.userWantsSummary - whether user chose to summarize

  // Cancel navigation entirely:
  return { cancel: true };

  // Provide custom summary (only used if userWantsSummary is true):
  if (preparation.userWantsSummary) {
    return {
      summary: {
        summary: "Your summary...",
        // usage: summaryResponse.usage, // Optional; included in session totals
        details: { /* custom data */ },
      }
    };
  }
});
```

相关类型为 `SessionBeforeTreeEvent` 和 `TreePreparation`。

## 设置

在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置：

```json
{
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  }
}
```

| 设置 | 默认值 | 说明 |
|---------|---------|-------------|
| `enabled` | `true` | 启用自动上下文压缩 |
| `reserveTokens` | `16384` | 为 LLM 响应预留的 token 数 |
| `keepRecentTokens` | `20000` | 保留、不纳入摘要的近期 token 数 |

设置 `"enabled": false` 可禁用自动压缩；仍可通过 `/compact` 手动压缩。
