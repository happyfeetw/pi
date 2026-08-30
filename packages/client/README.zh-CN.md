# @earendil-works/pi-client

面向远程 Pi 会话、与传输方式无关的客户端。`PiClient` 通过精简的 `ByteTransport` 接口交换带长度前缀的 CBOR 消息。该包不导入任何 Node 专用模块。

```ts
import { PiClient, type ByteTransportFactory } from "@earendil-works/pi-client";

const transportFactory: ByteTransportFactory = async (handlers) => {
  // 使用 WebSocket、Unix socket 或其他有序字节传输建立连接。
  return {
    async send(chunk) {
      // 按调用顺序发送数据块，并遵守背压。
    },
    close() {},
  };
};

const client = new PiClient({ transportFactory });
await client.connect();
const session = await client.createSession({ cwd: "/workspace" });
const unsubscribe = session.subscribe((snapshot) => render(snapshot));
await session.prompt("Inspect this project");
unsubscribe();
```

收到字节时调用 `handlers.onData(chunk)`；传输正常关闭时调用 `handlers.onClose()`；传输失败时调用 `handlers.onError(error)`。每次连接尝试都必须由工厂创建新的传输实例，并在完成任何传输层认证后才返回。例如，WebSocket 工厂可以在升级请求中提供凭据。

`PiClient` 不会自动重连。断开后请调用 `reconnect()`。一个连接可以附加多个会话。请求通过 ID 关联。服务端快照以及成功响应中携带的快照是权威状态；progress 事件不会以乐观方式修改快照状态。可通过 `client.snapshot?.sessions` 读取缓存的会话元数据；调用 `listSessions()` 可向服务端请求刷新的持久元数据。获取会话后才能访问运行时状态。

`acquireSession()` 返回独立的 `SessionLease`，不能直接构造 lease。生命周期或变更协调器应使用 `{ mode: "exclusive" }`；多个底层消费者确实需要共享会话时使用 `{ mode: "shared" }`。已有任何 lease 时，独占获取会以 `PiSessionOwnershipError` 失败；已有独占 lease 时，共享获取也会失败。`attachSession()` 是共享获取的便捷方法。`createSession()` 则为新会话返回独占 lease。

调用 `dispose()` 或 `detach()` 只释放当前 lease。释放一开始，该 lease 就会拒绝命令。最后一个 lease 释放后，客户端才发送协议层 detach 请求。如果显式 `detach()` 失败，lease 会恢复为活动状态，便于重试。如果用于清理的 `dispose()` 失败，它会报告协议错误，但仍放弃本地所有权；下次获取会话前，`PiClient` 会先协调这次失败的协议清理。已释放的 lease 不再可用，但不会影响其他共享 lease。服务端移除会话或连接断开时，相关附加关系的所有 lease 都会失效；释放失效的 lease 不会产生操作。客户端断开时，命令以 `PiDisconnectedError` 失败；客户端仍连接，但 lease 正在释放、已释放或已失效时，则以 `PiSessionDetachedError` 失败。lease 实现了 `AsyncDisposable`。

`subscribe()` 观察权威快照，`onEvent()` 观察协议事件，两者都返回取消订阅函数。服务端返回的结构化错误以 `PiServerError` 暴露。

## 限制与安全

`PiClientOptions.maxFrameLength` 同时限制入站和出站 CBOR 载荷。客户端与服务端应配置相同的限制。传输实现还应单独限制排队中的出站字节数，并保证发送顺序。

应把对端视为不可信。请使用具备适当访问控制的安全传输，并在建立传输时完成认证。

订阅回调抛出的异常不会影响协议状态。可通过 `PiClientOptions.onListenerError` 把这些异常报告到应用日志或诊断系统。

## Unix 域套接字

Node.js 和 Bun 使用者可以通过单独导出的 Unix 域套接字传输连接：

```ts
import { PiClient } from "@earendil-works/pi-client";
import { createUnixTransportFactory } from "@earendil-works/pi-client/unix";

const client = new PiClient({
  transportFactory: createUnixTransportFactory({
    path: "/tmp/pi.sock",
  }),
});

await client.connect();
```

`maxPendingBytes` 用于限制排队中的出站数据，默认值为协议帧上限的四倍。传输会保持发送顺序，并在 socket 背压解除后才完成每次发送。

`@earendil-works/pi-client` 根入口仍与具体传输和运行时无关。若要使用兼容 Node 的传输，必须显式导入 `@earendil-works/pi-client/unix` 子路径。
