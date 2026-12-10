# WebSocket 通信

<cite>
**本文引用的文件**
- [packages/api/gateway/src/index.ts](file://packages/api/gateway/src/index.ts)
- [packages/api/gateway/src/stream-server.ts](file://packages/api/gateway/src/stream-server.ts)
- [packages/api/gateway/src/stream-protocol.ts](file://packages/api/gateway/src/stream-protocol.ts)
- [packages/api/gateway/README.md](file://packages/api/gateway/README.md)
- [.agents/notes/implemented/architecture/2026-10-18-websocket-permessage-deflate.md](file://.agents/notes/implemented/architecture/2026-10-18-websocket-permessage-deflate.md)
- [apps/cli/tests/github-webhook-real.e2e.ts](file://apps/cli/tests/github-webhook-real.e2e.ts)
- [apps/desktop-host/tests/authentication.spec.ts](file://apps/desktop-host/tests/authentication.spec.ts)
- [packages/api/gateway/tests/gateway-stream.host.spec.ts](file://packages/api/gateway/tests/gateway-stream.host.spec.ts)
- [packages/api/gateway/tests/stream-server.host.spec.ts](file://packages/api/gateway/tests/stream-server.host.spec.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

DeepSeek Harness 的实时远程调用与事件广播通过一条共享的 WebSocket 多路复用连接完成。该连接位于 API Gateway 中，路径为 `/api/remote.mux`，承载所有流式 Remote 方法、上行数据以及内部转发事件。认证由上层 HTTP 连接管理模块负责；WebSocket 升级请求进入后，Gateway 使用已认证的 Peer 建立物理连接，并在其上按逻辑流分发业务请求。

本文重点说明：

- WebSocket 连接的建立过程与认证边界。
- Ping/Pong 心跳检测与断线判定。
- 上行流与下行流的缓冲区、背压和流量控制。
- 消息压缩配置、阈值判断和写活语义。
- 连接状态管理、错误恢复和重连策略。
- 连接配置参数及其对性能和稳定性的影响。
- 与 HTTP API 的协作模式及负载均衡注意事项。

## 项目结构

WebSocket 相关实现集中在 `packages/api/gateway` 包中，分为三层：

| 层次 | 文件 | 职责 |
|---|---|---|
| 服务注册与配置 | [packages/api/gateway/src/index.ts](file://packages/api/gateway/src/index.ts) | 解析 Gateway 配置、注册 `/api/remote.mux` 升级路由、创建多路复用服务器、将逻辑流分派给业务方法。 |
| 传输与连接管理 | [packages/api/gateway/src/stream-server.ts](file://packages/api/gateway/src/stream-server.ts) | 管理 WebSocket 生命周期、心跳、上行入队、下行队列、压缩发送、连接级背压和流结束。 |
| 协议定义 | [packages/api/gateway/src/stream-protocol.ts](file://packages/api/gateway/src/stream-protocol.ts) | 定义 JSON 帧类型、校验规则、错误载荷、事件结果和 ID 约束。 |

```mermaid
graph TB
Client["浏览器或客户端"]
WebServer["Web 服务器<br/>HTTP 升级入口"]
Gateway["TypertGatewayService<br/>服务注册与路由"]
Mux["RemoteStreamMuxServer<br/>WebSocket 多路复用"]
Connection["RemoteStreamMuxConnection<br/>单连接状态机"]
UplinkInbox["UplinkInbox<br/>单流上行缓冲"]
Business["业务 Remote 方法"]
Protocol["stream-protocol<br/>JSON 帧与校验"]
Client --> WebServer
WebServer --> Gateway
Gateway --> Mux
Mux --> Connection
Connection --> Protocol
Connection --> UplinkInbox
Connection --> Business
```

**图表来源**
- [packages/api/gateway/src/index.ts:255-301](file://packages/api/gateway/src/index.ts#L255-L301)
- [packages/api/gateway/src/stream-server.ts:56-155](file://packages/api/gateway/src/stream-server.ts#L56-L155)
- [packages/api/gateway/src/stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)

**章节来源**
- [packages/api/gateway/src/index.ts:157-177](file://packages/api/gateway/src/index.ts#L157-L177)
- [packages/api/gateway/src/stream-server.ts:44-87](file://packages/api/gateway/src/stream-server.ts#L44-L87)
- [packages/api/gateway/src/stream-protocol.ts:7-17](file://packages/api/gateway/src/stream-protocol.ts#L7-L17)

## 核心组件

### TypertGatewayService

`TypertGatewayService` 是 Host 侧的 Typert Gateway 服务。它负责：

- 声明并校验 WebSocket 心跳间隔、上行缓冲上限、下行缓冲上限和压缩模式。
- 拦截 `/api` RPC，区分普通远程调用与 `$events/result` 事件结果。
- 在应用就绪时注册 `/api/remote.mux` 的 WebSocket 升级路由。
- 把每个被接受的连接交给 `RemoteStreamMuxServer`。
- 把逻辑流请求转换为 `openWireStream`，再进入 `openStream` 或内部事件流。

配置项包括：

| 配置字段 | 默认值 | 含义 |
|---|---:|---|
| `websocketHeartbeatIntervalMs` | 2000 | WebSocket Ping 间隔，也是无活动超时判定的基础单位。 |
| `streamInboxBytes` | 262144 | 单个逻辑流可缓冲的上行帧字节数，超出后该流失败。 |
| `streamOutboxBytes` | 1048576 | 单条 WebSocket 连接可排队且未写入的下行编码字节数。 |
| `websocketCompression` | `'deflate'` | 是否协商 `permessage-deflate`；`'none'` 关闭扩展。 |

**章节来源**
- [packages/api/gateway/src/index.ts:157-177](file://packages/api/gateway/src/index.ts#L157-L177)
- [packages/api/gateway/src/index.ts:220-228](file://packages/api/gateway/src/index.ts#L220-L228)
- [packages/api/gateway/src/index.ts:262-301](file://packages/api/gateway/src/index.ts#L262-L301)

### RemoteStreamMuxServer

`RemoteStreamMuxServer` 持有底层 `WebSocketServer`，负责：

- 接收来自 Web 服务器的 HTTP 升级请求。
- 绑定 Peer 生命周期：Peer 离开时关闭对应 Socket。
- 启动全局心跳定时器。
- 为每个连接创建 `RemoteStreamMuxConnection`。
- 统计连接完成 Promise，便于优雅关闭。

心跳策略：

- 首次升级后启动一个 `unref()` 定时器。
- 每隔 `heartbeatIntervalMs` 向所有处于 `OPEN` 状态的 Socket 发送 Ping。
- 连续错过两次心跳后延迟检查，仍不活跃则终止连接。
- 收到 Pong、任意消息或成功写入带缓冲的数据会重置错过计数。

**章节来源**
- [packages/api/gateway/src/stream-server.ts:42-87](file://packages/api/gateway/src/stream-server.ts#L42-L87)
- [packages/api/gateway/src/stream-server.ts:89-155](file://packages/api/gateway/src/stream-server.ts#L89-L155)

### RemoteStreamMuxConnection

`RemoteStreamMuxConnection` 代表一条 WebSocket 上的全部逻辑流。它维护：

- 每个逻辑流的 `AbortController`、上行入队和结束 Promise。
- 连接级写队列 `writes`。
- 连接级已排队但未写入的 UTF-8 字节数 `queuedBytes`。
- 背压唤醒 Promise `drained`。

关键行为：

- 只接受文本消息；二进制消息以 `1003` 关闭。
- 解析失败的请求以 `1008` 关闭。
- 重复 streamId 的 `open` 被视为协议违规。
- 下行帧按生产顺序进入连接级队列。
- 每个逻辑流独立等待自己的 `backlogDrained`，但连接级积压会暂停所有源。
- 连接关闭时取消所有活跃流，并等待它们结束。

**章节来源**
- [packages/api/gateway/src/stream-server.ts:157-220](file://packages/api/gateway/src/stream-server.ts#L157-L220)
- [packages/api/gateway/src/stream-server.ts:222-337](file://packages/api/gateway/src/stream-server.ts#L222-L337)
- [packages/api/gateway/src/stream-server.ts:339-399](file://packages/api/gateway/src/stream-server.ts#L339-L399)

### UplinkInbox

`UplinkInbox` 是单个逻辑流的上行有界队列，作为业务方法读取 `invocation.uplink()` 的来源：

- 按 UTF-8 字节计算每条 JSON 帧的大小。
- 超过 `maxBytes` 时触发 `gateway/uplink-overflow`。
- 客户端 `end` 之后继续推送 `item` 触发 `gateway/protocol`。
- 消费端只能有一个迭代器。
- 返回、失败或结束后清理队列并唤醒等待者。

**章节来源**
- [packages/api/gateway/src/stream-server.ts:402-509](file://packages/api/gateway/src/stream-server.ts#L402-L509)

### 协议层

协议层定义客户端到服务端和服务端到客户端的消息格式：

| 方向 | 帧类型 | 用途 |
|---|---|---|
| 客户端 → 服务端 | `open` | 打开逻辑流，携带 streamId、endpoint 和 payload。 |
| 客户端 → 服务端 | `item` | 发送上行数据。 |
| 客户端 → 服务端 | `end` | 半关闭上行。 |
| 客户端 → 服务端 | `cancel` | 取消逻辑流。 |
| 服务端 → 客户端 | `item` | 下发下行数据。 |
| 服务端 → 客户端 | `error` | 下发流错误或载体错误。 |
| 服务端 → 客户端 | `end` | 正常结束下行。 |

所有消息都经过严格 JSON 解析和字段校验，非法消息直接关闭连接或拒绝处理。

**章节来源**
- [packages/api/gateway/src/stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)

## 架构总览

```mermaid
sequenceDiagram
participant Browser as "浏览器客户端"
participant WebServer as "Web 服务器"
participant Gateway as "TypertGatewayService"
participant Mux as "RemoteStreamMuxServer"
participant Conn as "RemoteStreamMuxConnection"
participant Stream as "业务 Remote 流"
Browser->>WebServer : "HTTP 升级 /api/remote.mux"
WebServer->>Gateway : "注册升级路由"
Gateway->>Mux : "handleUpgrade(req, socket, head, peer)"
Mux->>Conn : "创建连接并绑定 Peer"
Mux->>Mux : "启动心跳定时器"
Browser->>Conn : "发送 open 帧"
Conn->>Stream : "open(endpoint, payload, uplink, control, window)"
Stream-->>Conn : "异步结果迭代"
Conn->>Browser : "item / end / error"
Browser->>Conn : "item / end / cancel"
Note over Mux,Browser : "Ping/Pong 维持连接活性"
```

**图表来源**
- [packages/api/gateway/src/index.ts:279-287](file://packages/api/gateway/src/index.ts#L279-L287)
- [packages/api/gateway/src/stream-server.ts:98-118](file://packages/api/gateway/src/stream-server.ts#L98-L118)
- [packages/api/gateway/src/stream-server.ts:255-326](file://packages/api/gateway/src/stream-server.ts#L255-L326)

## 详细组件分析

### WebSocket 连接建立与认证流程

认证不在 `stream-server.ts` 中完成。HTTP 升级请求在进入 Gateway 前已由连接管理层验证 Cookie、Peer 和访问策略。`TypertGatewayService` 注册的路由要求 `auth: 'required'`，并将已认证的 `peer` 传给 `mux.handleUpgrade`。

连接建立的关键步骤如下：

1. 客户端发起 `/api/remote.mux` 的 WebSocket 升级请求。
2. Web 服务器将请求交给已注册的升级处理器。
3. Gateway 使用已认证的 Peer 创建 `RemoteStreamMuxConnection`。
4. 连接绑定 Peer 生命周期：Peer 销毁时 Socket 以 `1001` 关闭。
5. 首次升级后启动心跳定时器。
6. 客户端发送 `open` 帧后，服务端创建逻辑流并调用业务方法。

```mermaid
flowchart TD
Start["客户端发起 /api/remote.mux 升级"] --> Auth["HTTP 层认证 Cookie 与 Peer"]
Auth --> Route["注册并匹配升级路由"]
Route --> Upgrade["handleUpgrade 传入已认证 Peer"]
Upgrade --> Bind["绑定 Peer 生命周期"]
Bind --> Heartbeat["启动心跳定时器"]
Heartbeat --> OpenFrame["客户端发送 open 帧"]
OpenFrame --> Dispatch["创建 UplinkInbox 并调用业务流"]
Dispatch --> Active["逻辑流进入 item/end/error 循环"]
```

**图表来源**
- [packages/api/gateway/src/index.ts:279-287](file://packages/api/gateway/src/index.ts#L279-L287)
- [packages/api/gateway/src/stream-server.ts:98-118](file://packages/api/gateway/src/stream-server.ts#L98-L118)
- [packages/api/gateway/src/stream-server.ts:255-277](file://packages/api/gateway/src/stream-server.ts#L255-L277)

**章节来源**
- [packages/api/gateway/src/index.ts:279-287](file://packages/api/gateway/src/index.ts#L279-L287)
- [packages/api/gateway/src/stream-server.ts:516-526](file://packages/api/gateway/src/stream-server.ts#L516-L526)

### 心跳检测机制

心跳由 `RemoteStreamMuxServer` 统一驱动：

- 定时器周期为 `heartbeatIntervalMs`。
- 每次遍历所有 `OPEN` 状态的 Socket。
- 若错过心跳次数达到 `MAX_MISSED_HEARTBEATS`，延迟再次检查后终止连接。
- 收到 Pong、任意消息或连接级写回退激活时会重置计数器。

需要注意：

- 心跳既是 Ping 节奏，也是活动截止时间。
- 部署环境的事件循环或网络可能比心跳间隔更长，此时应调大 `websocketHeartbeatIntervalMs`。
- 压缩写入完成后只证明本地管线已排空，不一定表示对端已确认 TCP 数据。

```mermaid
stateDiagram-v2
[*] --> 空闲
空闲 --> 发送Ping : "心跳定时器触发"
发送Ping --> 等待Pong : "Socket 处于 OPEN"
等待Pong --> 重置计数 : "收到 Pong 或消息"
等待Pong --> 累计错过 : "未收到 Pong"
累计错过 --> 延迟检查 : "错过次数达到阈值"
延迟检查 --> 终止连接 : "仍未收到活动"
延迟检查 --> 重置计数 : "恢复活动"
终止连接 --> [*]
```

**图表来源**
- [packages/api/gateway/src/stream-server.ts:134-155](file://packages/api/gateway/src/stream-server.ts#L134-L155)
- [packages/api/gateway/src/stream-server.ts:187-220](file://packages/api/gateway/src/stream-server.ts#L187-L220)

**章节来源**
- [packages/api/gateway/src/stream-server.ts:42-54](file://packages/api/gateway/src/stream-server.ts#L42-L54)
- [packages/api/gateway/src/stream-server.ts:134-155](file://packages/api/gateway/src/stream-server.ts#L134-L155)
- [packages/api/gateway/README.md:95-98](file://packages/api/gateway/README.md#L95-L98)

### 上行流与下行流缓冲区管理

#### 上行流

上行流由 `UplinkInbox` 管理：

- 每条逻辑流拥有独立的入队。
- 字节大小按 UTF-8 编码后的 JSON 帧计算。
- 超过 `streamInboxBytes` 时整个逻辑流失败。
- 失败后下游收到 `gateway/uplink-overflow`，上游也收到对应的流结束。
- 客户端 `end` 后再发 `item` 触发 `gateway/protocol`。
- 消费端只能有一个迭代器，避免并发读取。

#### 下行流

下行流由 `RemoteStreamMuxConnection` 管理：

- 每个逻辑流产生的帧立即进入连接级写队列。
- `queuedBytes` 记录已排队但未写入的 UTF-8 字节数。
- 当 `queuedBytes` 超过 `streamOutboxBytes` 时，当前逻辑流暂停读取其源。
- 写回调完成后减少 `queuedBytes`，并在低于阈值时唤醒等待者。
- 连接关闭时解除所有等待者。

```mermaid
flowchart TD
Source["业务结果源"] --> Enqueue["加入连接写队列"]
Enqueue --> Bytes["累加 queuedBytes"]
Bytes --> Check{"queuedBytes 超过 streamOutboxBytes?"}
Check --> |否| Send["调用 socket.send"]
Check --> |是| Pause["暂停当前流读取源"]
Pause --> Wait["等待 drained Promise"]
Wait --> Send
Send --> Callback["写回调执行"]
Callback --> Reduce["减少 queuedBytes"]
Reduce --> Resume{"低于阈值?"}
Resume --> |是| Wake["唤醒 drained"]
Resume --> |否| Wait
Wake --> Continue["继续读取源"]
```

**图表来源**
- [packages/api/gateway/src/stream-server.ts:279-326](file://packages/api/gateway/src/stream-server.ts#L279-L326)
- [packages/api/gateway/src/stream-server.ts:339-399](file://packages/api/gateway/src/stream-server.ts#L339-L399)
- [packages/api/gateway/src/stream-server.ts:415-509](file://packages/api/gateway/src/stream-server.ts#L415-L509)

**章节来源**
- [packages/api/gateway/src/stream-server.ts:279-326](file://packages/api/gateway/src/stream-server.ts#L279-L326)
- [packages/api/gateway/src/stream-server.ts:339-399](file://packages/api/gateway/src/stream-server.ts#L339-L399)
- [packages/api/gateway/src/stream-server.ts:415-509](file://packages/api/gateway/src/stream-server.ts#L415-L509)

### 消息压缩配置与写活语义

压缩由 Gateway 配置决定：

- `websocketCompression` 为 `'deflate'` 时，连接协商 `permessage-deflate`。
- 默认压缩级别为 1，优先降低 CPU 开销。
- 单帧长度小于 1024 个字符时不压缩。
- 单帧长度大于等于 1024 个字符时设置 `compress: true`。
- 由于 `ws` 在上下文接管模式下忽略自身的 `threshold`，压缩决策放在每帧 `send()` 中。

写活语义：

- 如果 `socket.bufferedAmount > 0`，写回调完成后视为对端活动。
- 压缩帧的 `bufferedAmount` 包含 `ws` 的 deflate 队列，不只是 TCP 发送缓冲。
- 因此持续压缩下行流量会被视为缓冲活动，可能延迟因心跳缺失而终止的连接。
- 回环部署没有带宽收益时可设置为 `'none'`。

**章节来源**
- [packages/api/gateway/src/index.ts:167-177](file://packages/api/gateway/src/index.ts#L167-L177)
- [packages/api/gateway/src/stream-server.ts:81-86](file://packages/api/gateway/src/stream-server.ts#L81-L86)
- [packages/api/gateway/src/stream-server.ts:373-399](file://packages/api/gateway/src/stream-server.ts#L373-L399)
- [packages/api/gateway/tests/stream-server.host.spec.ts:599-623](file://packages/api/gateway/tests/stream-server.host.spec.ts#L599-L623)
- [.agents/notes/implemented/architecture/2026-10-18-websocket-permessage-deflate.md:64-70](file://.agents/notes/implemented/architecture/2026-10-18-websocket-permessage-deflate.md#L64-L70)
- [packages/api/gateway/README.md:96-98](file://packages/api/gateway/README.md#L96-L98)

### 背压处理和流量控制策略

系统有两层背压：

| 层级 | 控制点 | 效果 |
|---|---|---|
| 单流上行 | `UplinkInbox.maxBytes` | 超过 `streamInboxBytes` 后该逻辑流失败，并返回 `gateway/uplink-overflow`。 |
| 连接下行 | `RemoteStreamMuxConnection.queuedBytes` | 超过 `streamOutboxBytes` 后暂停所有逻辑流读取其源。 |

流量控制特点：

- 上行采用“整流失败”策略，而不是丢弃数据或逐条拒绝。
- 下行采用“连接级队列 + 源暂停”策略，保持跨流输出顺序。
- 取消的流不会阻塞其他流的背压恢复。
- 连接关闭会解除所有背压等待。
- 网关本身不发放信用帧；领域协议可以暴露 `uplinkWindow` 并使用确认机制进一步限制飞行字节。

**章节来源**
- [packages/api/gateway/src/stream-server.ts:339-399](file://packages/api/gateway/src/stream-server.ts#L339-L399)
- [packages/api/gateway/src/stream-server.ts:415-509](file://packages/api/gateway/src/stream-server.ts#L415-L509)
- [packages/api/gateway/README.md:98](file://packages/api/gateway/README.md#L98)

### 连接状态管理、断线重连与错误恢复

连接状态由以下部分共同维护：

- `RemoteStreamMuxServer` 管理心跳、连接集合和关闭流程。
- `RemoteStreamMuxConnection` 管理逻辑流表、写队列和背压。
- `UplinkInbox` 管理单流上行状态。
- Peer 生命周期绑定保证 Peer 离开时关闭 Socket。

错误恢复策略：

- 协议解析失败以 `1008` 关闭。
- 二进制消息以 `1003` 关闭。
- 重复 streamId 抛出异常，连接不再继续处理。
- 流结束时先发送 `end`，失败时发送 `error`。
- 无法投递终端错误时以 `1011` 关闭物理连接。
- 连接关闭后取消所有活跃流并等待结束。
- 心跳连续错过后终止连接。
- 客户端重连由更上层的连接管理器负责；Gateway 自身不调度独立重试。

```mermaid
flowchart TD
Frame["收到消息"] --> Parse["解析 JSON 帧"]
Parse --> Valid{"字段合法?"}
Valid --> |否| Close1008["以 1008 关闭"]
Valid --> |是| Type{"消息类型"}
Type --> |open| Open["创建逻辑流"]
Type --> |item| Push["推入 UplinkInbox"]
Type --> |end| End["结束上行"]
Type --> |cancel| Cancel["取消逻辑流"]
Open --> Run["运行 pump 循环"]
Push --> Read["业务方法读取 uplink"]
Run --> Downlink["生成下行帧"]
Downlink --> Backpressure{"超过出站缓冲?"}
Backpressure --> |是| Pause["暂停源读取"]
Backpressure --> |否| Write["写入 Socket"]
Write --> Heartbeat["更新活动计数"]
Heartbeat --> Done{"连接关闭?"}
Done --> |是| Cleanup["取消所有流并等待结束"]
Done --> |否| Run
```

**图表来源**
- [packages/api/gateway/src/stream-server.ts:187-220](file://packages/api/gateway/src/stream-server.ts#L187-L220)
- [packages/api/gateway/src/stream-server.ts:222-337](file://packages/api/gateway/src/stream-server.ts#L222-L337)
- [packages/api/gateway/src/stream-server.ts:339-399](file://packages/api/gateway/src/stream-server.ts#L339-L399)

**章节来源**
- [packages/api/gateway/src/stream-server.ts:120-155](file://packages/api/gateway/src/stream-server.ts#L120-L155)
- [packages/api/gateway/src/stream-server.ts:187-220](file://packages/api/gateway/src/stream-server.ts#L187-L220)
- [packages/api/gateway/src/stream-server.ts:328-337](file://packages/api/gateway/src/stream-server.ts#L328-L337)
- [packages/api/gateway/README.md:95-98](file://packages/api/gateway/README.md#L95-L98)

### 与 HTTP API 的协作模式和负载均衡考虑

API Gateway 同时支持两类通道：

- HTTP RPC：用于一元调用和 `$events/result` 等结果上报。
- WebSocket：用于流式 Remote 方法和 `$events` 广播。

协作方式：

- 普通 Remote 调用走 `/api` RPC 通道。
- 流式 Remote 方法通过 `/api/remote.mux` 建立长连接。
- 内部转发事件通过同一 WebSocket 的逻辑 endpoint `$events` 广播。
- 客户端对水落事件的响应通过 `$events/result` HTTP 一元接口返回。

负载均衡考虑：

- 多个浏览器标签页共享同一个 Host 进程中的 WebSocket 多路复用连接。
- 反向代理可能缓冲 WebSocket 数据，使对端检测延迟。
- 压缩写入完成不代表对端已确认数据，长时间压缩下行可能掩盖对端消失。
- 心跳间隔必须大于事件循环和网络抖动，否则可能误判断线。
- 部署规模扩大时应监控 `streamInboxBytes`、`streamOutboxBytes`、心跳间隔和连接数。

**章节来源**
- [packages/api/gateway/src/index.ts:255-301](file://packages/api/gateway/src/index.ts#L255-L301)
- [packages/api/gateway/src/stream-protocol.ts:7-17](file://packages/api/gateway/src/stream-protocol.ts#L7-L17)
- [packages/api/gateway/README.md:95-98](file://packages/api/gateway/README.md#L95-L98)

## 依赖关系分析

```mermaid
classDiagram
class TypertGatewayService {
+Config
+wireStream
+invoke(request)
+stream(request)
+registerRemoteEvents(source, host)
}
class RemoteStreamMuxServer {
+handleUpgrade(req, socket, head, peer)
+close()
-startHeartbeat()
}
class RemoteStreamMuxConnection {
-streams
-writes
-queuedBytes
-run()
-receive(text)
-pump(streamId, endpoint, payload, active)
-send(message)
-backlogDrained(signal)
}
class UplinkInbox {
-queue
-bytes
-ended
-closed
-push(value, frameBytes)
-next()
-end()
-fail(error)
}
class StreamProtocol {
+parseRemoteStreamClientMessage(text)
+parseRemoteStreamServerMessage(text)
}
TypertGatewayService --> RemoteStreamMuxServer : "创建并注册升级路由"
RemoteStreamMuxServer --> RemoteStreamMuxConnection : "为每个连接创建"
RemoteStreamMuxConnection --> UplinkInbox : "为每个逻辑流创建"
RemoteStreamMuxConnection --> StreamProtocol : "解析和校验帧"
```

**图表来源**
- [packages/api/gateway/src/index.ts:220-301](file://packages/api/gateway/src/index.ts#L220-L301)
- [packages/api/gateway/src/stream-server.ts:56-155](file://packages/api/gateway/src/stream-server.ts#L56-L155)
- [packages/api/gateway/src/stream-server.ts:170-399](file://packages/api/gateway/src/stream-server.ts#L170-L399)
- [packages/api/gateway/src/stream-protocol.ts:265-316](file://packages/api/gateway/src/stream-protocol.ts#L265-L316)

**章节来源**
- [packages/api/gateway/src/index.ts:220-301](file://packages/api/gateway/src/index.ts#L220-L301)
- [packages/api/gateway/src/stream-server.ts:56-155](file://packages/api/gateway/src/stream-server.ts#L56-L155)
- [packages/api/gateway/src/stream-protocol.ts:265-316](file://packages/api/gateway/src/stream-protocol.ts#L265-L316)

## 性能考量

### 压缩与 CPU 权衡

- 默认启用 `permessage-deflate`，压缩级别为 1。
- 短于 1024 字符的帧不压缩，避免小消息的额外开销。
- 远程部署通常受益于压缩；回环部署可能只有 CPU 成本。
- 压缩写入完成后只证明本地管线已排空，不能替代对端确认。

### 缓冲与内存占用

- `streamInboxBytes` 限制单流上行缓冲，防止生产者远快于消费者。
- `streamOutboxBytes` 限制连接级下行排队，防止慢消费者拖垮连接。
- 每个协商连接持有 deflate 和 inflate 上下文。
- 大量空闲标签页会增加连接级上下文数量。

### 心跳与超时

- 心跳间隔同时决定 Ping 频率和断线判定。
- 高延迟或事件循环卡顿的部署应增大 `websocketHeartbeatIntervalMs`。
- 压缩下行流量可能延长心跳失效检测时间。

### 优化建议

| 场景 | 建议 |
|---|---|
| 回环本地开发 | 将 `websocketCompression` 设为 `'none'`，避免无收益的压缩开销。 |
| 高吞吐下行 | 适当增大 `streamOutboxBytes`，但需评估连接内存。 |
| 高吞吐上行 | 确保业务方法及时消费 `uplink()`，避免触发 `gateway/uplink-overflow`。 |
| 不稳定网络 | 增大 `websocketHeartbeatIntervalMs`，并配合客户端指数退避重连。 |
| 反向代理部署 | 注意代理缓冲会改变对端可见性，不要仅依赖压缩写回调判断存活。 |

[本节为通用性能指导，不直接分析具体代码文件]

## 故障排查指南

### 常见问题与定位方式

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| 连接频繁断开 | 心跳间隔小于事件循环或网络抖动 | 检查 `websocketHeartbeatIntervalMs` 和后端负载。 |
| 上行报错 `gateway/uplink-overflow` | 业务方法读取过慢或未读取 | 检查 `uplink()` 消费速度。 |
| 下行卡顿 | 出站缓冲超过 `streamOutboxBytes` | 检查客户端读取速度和代理缓冲。 |
| 压缩无效 | 帧短于 1024 字符 | 检查实际帧长度和压缩阈值。 |
| 协议错误 | 客户端发送非 JSON 或非法字段 | 检查 `parseRemoteStreamClientMessage` 校验。 |
| 二进制消息被关闭 | 协议只允许文本 | 检查客户端是否发送二进制帧。 |
| 重复 streamId | 客户端重复打开同一 streamId | 检查客户端流标识生成逻辑。 |

### 测试覆盖要点

- 压缩模式可通过配置切换，测试验证扩展协商和帧压缩选择。
- 心跳间隔、上行缓冲、下行缓冲和压缩行为均有宿主测试覆盖。
- 客户端连接示例可在 CLI 和桌面端测试中看到 `/api/remote.mux` 的实际用法。

**章节来源**
- [packages/api/gateway/tests/gateway-stream.host.spec.ts:451-469](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L451-L469)
- [packages/api/gateway/tests/stream-server.host.spec.ts:599-623](file://packages/api/gateway/tests/stream-server.host.spec.ts#L599-L623)
- [apps/cli/tests/github-webhook-real.e2e.ts:165-206](file://apps/cli/tests/github-webhook-real.e2e.ts#L165-L206)
- [apps/desktop-host/tests/authentication.spec.ts:157-162](file://apps/desktop-host/tests/authentication.spec.ts#L157-L162)

## 结论

DeepSeek Harness 的 WebSocket 通信以 `/api/remote.mux` 为单一物理通道，通过 JSON 帧在一条连接上复用多个逻辑流。认证由上层 HTTP 连接管理承担，Gateway 负责协议升级、心跳、缓冲、压缩、背压和错误传播。上行流使用单流有界入队，下行流使用连接级写队列和源暂停策略。心跳间隔同时决定 Ping 节奏和断线判定；压缩默认开启，但短帧不压缩，且写回调完成不等于对端确认。

部署时应根据网络质量、代理行为和负载特征调整心跳间隔、上行和下行缓冲以及压缩策略。对于需要高可靠性的领域协议，应在业务层维护游标、确认和重放基线，因为普通事件在重连后不会自动回放。

[本节为总结性内容，不直接分析具体代码文件]