# 会话搜索

Pi 搜索是在已提交会话条目之上的小型查询接口。共享契约只返回稳定的命中标识；实现可以用后端专用的显示数据扩展命中结果。

## 核心 API

```ts
export interface SessionSearchHit {
  /** Logical identifier of the session that owns the entry. */
  readonly sessionId: string;

  /** Logical identifier of the entry within that session. */
  readonly entryId: string;
}

export interface SessionSearchOptions {
  /** Restrict results to specific canonical entry types. */
  readonly entryTypes?: readonly Entry["type"][];

  /** Maximum number of hits to return. Backends may return fewer, not more. */
  readonly limit?: number;

  /** Abort signal for cancellation, e.g. search-as-you-type. */
  readonly signal?: AbortSignal;
}

export interface SessionSearch<T extends SessionSearchHit = SessionSearchHit> {
  search(text: string, options?: SessionSearchOptions): AsyncIterable<T>;
}
```

基础命中有意保持最小：`(sessionId, entryId)` 是 JSONL、内存、SQLite FTS（全文搜索）和远端索引之间可移植的标识。摘要片段、时间戳、分数、元数据、偏移和排序语义都属于具体实现。

## 为什么使用异步迭代器

`AsyncIterable` 允许使用方尽早渲染结果、得到足够结果后停止迭代，并用 `AbortSignal` 取消在途工作。防抖仍由 UI 或调用方负责；API 只提供取消原语。

```ts
let currentAbortController: AbortController | undefined;

async function updateResults(query: string) {
  currentAbortController?.abort();
  const controller = new AbortController();
  currentAbortController = controller;

  try {
    for await (const hit of search.search(query, { limit: 10, signal: controller.signal })) {
      render(hit);
    }
  } catch (error) {
    if (!(error instanceof Error) || error.name !== "AbortError") throw error;
  }
}
```

## 默认实现

### 扫描搜索

可复用扫描器把类似会话的可读对象（提供 `getMetadata`、`findEntries` 和 `getLabel`）转换为投影条目：

```ts
export interface SessionSearchCandidate {
  readonly entryId: string;
  readonly seq: number;
  readonly type: Entry["type"];
  readonly timestamp: number;
  readonly text: string;
  readonly fields?: Record<string, unknown>;
}

export interface ScanningSessionSearchHit extends SessionSearchHit {
  readonly timestamp: number;
  readonly snippet: string;
}
```

`SessionSearchCandidate` 是匹配前的扫描输入：包含可搜索文字、类型、序号和可选的投影字段。扫描器把匹配的候选项转换为公开命中。

已经打开的会话或存储可以直接扫描：

```ts
const search = createScanningSessionSearch(sessions);

for await (const hit of search.search("authentication", { limit: 10 })) {
  const session = sessionsById.get(hit.sessionId)!;
  const entry = await session.getEntry(hit.entryId);
  console.log(entry);
}
```

JSONL 不需要单独的公开搜索适配器。基于 JSONL 的代码可以在本地完成发现与加载，再把加载后的存储交给同一个扫描器：

```ts
async function* jsonlReadables(jsonl: JsonlSessionRepoOptions, query: JsonlSessionListOptions = {}) {
  for (const metadata of await listJsonlSessionMetadata(jsonl, query)) {
    yield loadJsonlSessionStorage(jsonl, metadata);
  }
}

const search = createScanningSessionSearch((query) => jsonlReadables(jsonl, query));
```

如果 `SessionRepo.open()` 可能取得写者租约，扫描来源就不得对 Harness 持有的会话调用它。JSONL 应使用只读加载辅助函数；已经打开的会话或存储可以直接扫描。

### SQLite FTS

SQLite 搜索暴露扩展后的命中：

```ts
export interface SqliteSessionSearchHit extends SessionSearchHit {
  readonly metadata: SqliteSessionMetadata;
  readonly timestamp: number;
  readonly score: number;
}
```

```ts
const search = createSqliteSessionSearch({ env, sqlite, databasePath });

for await (const hit of search.search("auth", {
  entryTypes: ["message", "compaction"],
  limit: 20,
})) {
  console.log(hit.sessionId, hit.entryId, hit.score);
}
```

第一次执行非空搜索时才会创建 FTS 表和触发器。首次创建 FTS 时，SQLite 会从权威 `entries` 执行一次性重建；此后由 SQLite 触发器在权威条目插入、删除或载荷更新时同步维护 FTS。因此 SQLite 搜索会在提交后保持最新，但也意味着数据库已经启用搜索时，FTS 触发器失败可能回滚权威 SQLite 写入。

## 索引后端

搜索索引是后端持有的派生状态。共享包只导出查询 API；应用或后端包在需要显式维护索引时，可以定义自己的写入器或 feed 契约。

### 使用 Elasticsearch 的 JSONL 会话

这是应用自行持有的胶水代码。核心层提供查询契约和 JSONL 会话发现；Elastic 写入器契约只属于这个适配器。

```ts
import { Client } from "@elastic/elasticsearch";
import {
  scanningEntries,
  type JsonlSessionMetadata,
  type JsonlSessionRepoOptions,
  type SessionSearch,
  type SessionSearchHit,
  type SessionSearchOptions,
} from "@earendil-works/pi-agent-core";

// JSONL-backed code can provide this locally from existing JSONL list/load helpers.
async function* jsonlReadables(jsonl: JsonlSessionRepoOptions, options: { cwd?: string } = {}) {
  for (const metadata of await listJsonlSessionMetadata(jsonl, options)) {
    yield loadJsonlSessionStorage(jsonl, metadata);
  }
}

interface SearchIndexWriter<TItem> {
  apply(items: TItem[]): Promise<void>;
  flush?(): Promise<void>;
}

interface IndexedSessionSearch<T extends SessionSearchHit, TItem>
  extends SessionSearch<T>, SearchIndexWriter<TItem> {}

type ElasticSessionFeedItem =
  | { type: "upsert"; id: string; body: ElasticSessionDoc }
  | { type: "delete"; id: string };

interface ElasticSessionDoc {
  sessionId: string;
  entryId: string;
  seq: number;
  timestamp: number;
  cwd: string;
  text: string;
  metadata: JsonlSessionMetadata;
  fields?: Record<string, unknown>;
}

interface ElasticSessionSearchHit extends SessionSearchHit {
  readonly timestamp: number;
  readonly snippet: string;
  readonly score?: number;
}

class ElasticSessionSearch
  implements IndexedSessionSearch<ElasticSessionSearchHit, ElasticSessionFeedItem>
{
  constructor(
    private readonly client: Client,
    private readonly index: string,
  ) {}

  async apply(items: ElasticSessionFeedItem[]): Promise<void> {
    const operations = items.flatMap((item) => {
      if (item.type === "delete") {
        return [{ delete: { _index: this.index, _id: item.id } }];
      }
      return [{ index: { _index: this.index, _id: item.id } }, item.body];
    });

    if (operations.length > 0) await this.client.bulk({ operations });
  }

  async flush(): Promise<void> {
    await this.client.indices.refresh({ index: this.index });
  }

  async *search(
    text: string,
    options: SessionSearchOptions = {},
  ): AsyncIterable<ElasticSessionSearchHit> {
    const result = await this.client.search<ElasticSessionDoc>({
      index: this.index,
      size: options.limit ?? 20,
      query: {
        bool: {
          must: [{ match: { text } }],
        },
      },
    });

    for (const hit of result.hits.hits) {
      if (!hit._source) continue;
      if (options.signal?.aborted) throw options.signal.reason;
      yield {
        sessionId: hit._source.sessionId,
        entryId: hit._source.entryId,
        timestamp: hit._source.timestamp,
        snippet: hit._source.text,
        score: hit._score ?? undefined,
      };
    }
  }
}
```

追平或重建任务可以把 JSONL 投影送入 Elasticsearch，而不取得写者租约：

```ts
async function indexJsonlSessionsIntoElastic(
  jsonl: JsonlSessionRepoOptions,
  elastic: ElasticSessionSearch,
  options: { cwd?: string } = {},
): Promise<void> {
  for await (const session of jsonlReadables(jsonl, { cwd: options.cwd })) {
    const metadata = await session.getMetadata();
    for await (const candidate of scanningEntries(session)) {
      await elastic.apply([{
        type: "upsert",
        id: `${metadata.id}:${candidate.entryId}`,
        body: {
          sessionId: metadata.id,
          entryId: candidate.entryId,
          seq: candidate.seq,
          timestamp: candidate.timestamp,
          cwd: metadata.cwd,
          text: candidate.text,
          metadata,
          fields: candidate.fields,
        },
      }]);
    }
  }

  await elastic.flush();
}
```

## 正确性与失败边界

对于共享 API，搜索索引属于派生状态：应用可以重试、重建或把搜索标记为过期。后端可以选择不同权衡；SQLite FTS 使用同库触发器，因此搜索初始化触发器后，FTS 失败可能回滚权威 SQLite 写入。

如果扫描来源产生重复的 `sessionId`，应立即失败，因为基础命中标识是 `(sessionId, entryId)`。索引后端通常在自己的存储或索引层保证唯一性。

选择启用搜索仍需要同步/索引层。后续应新增默认不执行任何操作的搜索索引 sink（例如 `NOOP_SEARCH_INDEX_SINK`），让权威写入点总能无条件发出索引事件，类似关闭遥测时使用空操作实现。
