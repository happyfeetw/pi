# @earendil-works/pi-protocol

面向实验性 Pi 协议的运行时无关 schema（模式定义）、类型、CBOR 编码和字节流分帧库。

协议版本 `1` 使用二进制消息，其传输字节布局如下：

1. 四字节无符号大端序载荷长度。
2. 一个包含消息的定长 CBOR 数据项。

客户端发送的第一条消息始终是 `hello`，其中包含 `PROTOCOL_VERSION`。后续消息使用可按标识关联的请求/响应封装和服务端事件封装。会话快照和服务端快照是权威状态。进度事件只是临时的 UI 提示，不得将其归并为权威状态。传输层必须先完成认证，再交换协议字节。

会话列表包含 `SessionMetadata`，也就是无需获取会话运行时即可读取的规范化持久元数据。其中只有 `id` 和 `createdAt` 是必填项；后端存储支持时，还会包含 `updatedAt`、`parentSessionId`、`sessionName` 和 `cwd`。阶段、模型、思考级别、附加状态和锁定状态等运行时信息，只出现在已获取会话的 `SessionSnapshot` 中。

## 已验证的消息 API

`encodeClientMessage()` 和 `encodeServerMessage()` 会验证消息，并返回包含完整数据帧的 `Uint8Array`。增量解码器可以接受任意方式的分片或合并，因此适用于流、套接字和自定义字节传输。

```ts
import {
  PROTOCOL_VERSION,
  createServerMessageDecoder,
  encodeClientMessage,
  type ClientHello,
} from "@earendil-works/pi-protocol";

const hello: ClientHello = {
  type: "hello",
  version: PROTOCOL_VERSION,
};

transport.send(encodeClientMessage(hello));

const decoder = createServerMessageDecoder({ maxFrameLength: 1024 * 1024 });
for (const message of decoder.push(incomingChunk)) {
  handleServerMessage(message);
}
decoder.end(); // Call when the byte stream closes to detect truncation.
```

也可以直接使用 `ClientMessageDecoder` 和 `ServerMessageDecoder`。schema 校验失败、CBOR 格式错误和无效分帧都会抛出 `ProtocolValidationError`。验证错误不会保留被拒绝的载荷。

`parseClientMessage()` 和 `parseServerMessage()` 只验证已经解码的值，不解析 JSON 字符串。

## 传输支持

每种传输都承载相同的完整字节：`[uint32-be CBOR length][CBOR payload]`。传输层可以任意拆分或合并这些字节。

本包不捆绑任何传输实现。使用方需要提供一种字节流传输，保证字节顺序不变并报告流关闭。自定义传输必须处理任意方式的数据帧分片和合并。

所有传输通道都应视为不可信。请在传输两端配置一致的数据帧限制，并在把连接交给协议层之前，实施适合该传输方式的访问控制。Unix 套接字可以依赖文件系统权限；网络传输则可在建立连接时完成认证。

## 编码与分帧

`encodeCbor()` 和 `decodeCbor()` 实现了本协议采用的严格 RFC 8949 子集。`encodeFrame()` 和 `FrameDecoder` 独立于 schema 和 CBOR 处理分帧。

该 CBOR 子集支持：

- `null` 和布尔值
- 有限数值；整数限制在 JavaScript 的安全范围内，非整数编码为 float64
- UTF-8 字符串
- `Uint8Array` 字节串
- 定长数组
- 由具有唯一字符串键的对象表示的定长映射

对象中值为 undefined 的属性会被省略。值为 JSON 的协议字段不接受 CBOR 字节串和非普通对象。顶层 undefined、数组中的 undefined 元素、稀疏数组、非有限数值或不安全数值、标签、不定长数据项、格式错误的 UTF-8、尾随数据、过深嵌套和过大值都会被拒绝。

默认限制为每个 CBOR 载荷或数据帧 16 MiB、数组元素或映射条目 1,000,000 个，以及 64 层嵌套。可以通过选项配置这些限制。数据帧解码器会在缓冲载荷字节之前验证声明的长度。

所有 schema 都会拒绝未知的对象属性。本协议仍处于实验阶段，不提供兼容性保证。
