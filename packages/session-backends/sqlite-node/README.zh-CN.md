# @earendil-works/pi-session-backend-sqlite-node

用于 `@earendil-works/pi-agent-core` 会话的 Node SQLite 后端。提供 `node:sqlite` 适配器（`SqliteDatabase` 实现）、SQLite 会话 repository（仓储）、迁移、物化视图，以及可选的 FTS（全文搜索）。

```ts
await using repository = new SqliteSessionRepository(options);
const search = createSqliteSessionSearch(options);
const session = await repository.create({ cwd });
await session.appendMessage(message);

const hits = [];
for await (const hit of search.search("needle")) hits.push(hit);
```

Repository 会按需持有一个共享数据库连接。搜索是在同一个权威数据库上运行的独立服务，repository 不暴露 `search()`。第一次执行非空搜索时才会创建 FTS 表和触发器；首次创建 FTS 时，搜索服务会从权威条目执行一次性重建。此后，SQLite 触发器会在权威条目发生插入、删除和载荷更新时同步维护 FTS。
