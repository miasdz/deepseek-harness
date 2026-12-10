# WebSocket 协议规范

<cite>
**本文引用的文件**   
- [stream-protocol.ts](file://packages/api/gateway/src/stream-protocol.ts)
- [stream-server.ts](file://packages/api/gateway/src/stream-server.ts)
- [remote-stream.ts](file://packages/api/gateway/src/client/remote-stream.ts)
- [stream-client.ts](file://packages/api/gateway/src/client/stream-client.ts)
- [types.ts](file://packages/api/gateway/src/types.ts)
- [gateway-stream.host.spec.ts](file://packages/api/gateway/tests/gateway-stream.host.spec.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本规范定义 DeepSeek Harness 中基于 WebSocket 的远程流式传输协议。该协议在单一物理连接上复用多个逻辑流，承载模型增量、会话事件、工具输出、终端输出以及内部事件广播等实时数据。文档覆盖连接建立、消息格式、事件类型、多路复用、错误处理、心跳与超时、客户端与服务端实现要点、连接池与资源清理、安全与访问控制、调试监控及性能优化建议。

## 项目结构
WebSocket 相关能力集中在 API Gateway 包内：
- 协议帧与校验：stream-protocol.ts
- 服务端多路复用与心跳：stream-server.ts
- 客户端连接与重连：stream-client.ts
- 领域流生命周期与重试：remote-stream.ts
- 网关类型与契约：types.ts
- 测试用例（含帧级行为）：gateway-stream.host.spec.ts

```mermaid
graph TB
subgraph "客户端"
C_RemoteStream["RemoteStream<br/>逻辑流与重试"]
C_MuxClient["RemoteStreamMuxClient<br/>物理连接与多路复用"]
end
subgraph "服务端"
S_MuxServer["RemoteStreamMuxServer<br/>升级与心跳"]
S_Connection["RemoteStreamMuxConnection<br/>逻辑流与背压"]
S_Protocol["stream-protocol<br/>帧解析与校验"]
end
C_RemoteStream --> C_MuxClient
C_MuxClient --> |"ws /api/remote.mux"| S_MuxServer
S_MuxServer --> S_Connection
S_Connection --> S_Protocol
C_MuxClient --> S_Protocol
```

**图示来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)

**章节来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)
- [types.ts:1-200](file://packages/api/gateway/src/types.ts#L1-L200)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)

## 核心组件
- 协议层（stream-protocol.ts）
  - 定义 WebSocket 路径、内部事件端点、打开/就绪帧、事件下发帧、取消帧、结果帧、流式 open/item/end/cancel/error 帧，并提供严格的 JSON 校验与投影函数。
- 服务端（stream-server.ts）
  - 负责 HTTP 升级、心跳 Ping/Pong、连接级写队列与压缩开关、每逻辑流的入站上限与出站积压控制、失败映射到稳定 wire 错误。
- 客户端（stream-client.ts）
  - 维护单条物理 WebSocket，按 streamId 分发 downlink，发送 uplink item/end/cancel，处理连接丢失并支持被动等待或立即失败策略。
- 领域流（remote-stream.ts）
  - 封装逻辑流的生命周期、物理代际编号、首次打开项确认、可重试载体丢失、终止错误标记与迭代器关闭。
- 类型与契约（types.ts）
  - 定义远端调用请求、事件源、事件上下文、事件派发、网关错误码、流式 open 契约等。

**章节来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)
- [types.ts:1-200](file://packages/api/gateway/src/types.ts#L1-L200)

## 架构总览
WebSocket 多路复用通过一条物理连接承载多个逻辑流。客户端发起 open 帧指定 endpoint 和 payload；服务端根据 endpoint 分派业务逻辑，返回 item 序列并以 end 或 error 终结。uplink 方向由客户端以 item 帧推送，end 表示半关闭，cancel 用于取消。

```mermaid
sequenceDiagram
participant Client as "客户端 RemoteStreamMuxClient"
participant Server as "服务端 RemoteStreamMuxServer"
participant Conn as "RemoteStreamMuxConnection"
participant Protocol as "stream-protocol"
Client->>Server : "HTTP Upgrade -> ws /api/remote.mux"
Server->>Conn : "绑定 Peer 并创建连接"
Client->>Protocol : "JSON 编码 open(streamId, endpoint, payload)"
Protocol-->>Conn : "解析并校验 open"
Conn->>Server : "open(endpoint, payload, uplink, peer, control, window)"
Server-->>Client : "item* (下行数据)"
Client->>Protocol : "JSON 编码 item/end/cancel"
Protocol-->>Conn : "解析并校验"
Conn-->>Client : "error 或 end"
```

**图示来源**
- [stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)
- [stream-server.ts:98-118](file://packages/api/gateway/src/stream-server.ts#L98-L118)
- [stream-client.ts:139-185](file://packages/api/gateway/src/client/stream-client.ts#L139-L185)

## 详细组件分析

### 协议帧与消息格式
- 逻辑流客户端消息
  - open：包含 streamId、endpoint、payload
  - item：可选 value
  - end：结束 uplink
  - cancel：取消逻辑流
- 服务端响应帧
  - item：value
  - error：code、message、details
  - end：正常结束
- 内部事件流（$events）
  - ready：携带 clientId 与 host 信息
  - emit：普通通知
  - waterfall：带 eventId、agentId、request 的异步瀑布
  - cancel：取消 pending waterfall
  - result：next/result/rejected 三种结果

```mermaid
flowchart TD
A["收到文本帧"] --> B{"是否 JSON?"}
B -- 否 --> E["抛出协议错误"]
B -- 是 --> C{"type 字段"}
C --> |open| D["校验 streamId/endpoint/payload"]
C --> |item| F["校验 streamId/value 可选且为无损 JSON"]
C --> |end| G["校验 streamId"]
C --> |cancel| H["校验 streamId"]
C --> |其他| E
D --> I["进入 open 分支"]
F --> J["入队 uplink"]
G --> K["结束 uplink"]
H --> L["触发取消"]
```

**图示来源**
- [stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)

**章节来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)

### 连接建立与握手
- 客户端通过浏览器 WebSocket 或注入的连接工厂连接到 /api/remote.mux。
- 服务端使用 noServer 模式，由上层完成认证后调用 handleUpgrade 将 socket 交给 WebSocketServer。
- 升级成功后绑定 PeerScope，启动心跳，并创建连接实例。

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant MuxClient as "RemoteStreamMuxClient"
participant WS as "WebSocket"
participant Server as "RemoteStreamMuxServer"
participant Conn as "RemoteStreamMuxConnection"
Browser->>MuxClient : "start()"
MuxClient->>WS : "new WebSocket('/api/remote.mux')"
WS-->>MuxClient : "open"
MuxClient->>WS : "send(open frame)"
WS->>Server : "HTTP Upgrade + 认证 Cookie"
Server->>Conn : "handleUpgrade(req, socket, head, peer)"
Conn-->>MuxClient : "open 成功，开始收发帧"
```

**图示来源**
- [stream-client.ts:267-322](file://packages/api/gateway/src/client/stream-client.ts#L267-L322)
- [stream-server.ts:98-118](file://packages/api/gateway/src/stream-server.ts#L98-L118)

**章节来源**
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 多路复用机制
- 每个逻辑流分配唯一 streamId。
- 客户端发送 open 后，服务端在服务端侧维护 ActiveStream 表，uplink 通过 UplinkInbox 有界队列缓冲。
- 下行帧按连接级写队列顺序发出，保证跨流顺序性；连接级积压超过阈值时暂停上游读取。

```mermaid
classDiagram
class RemoteStreamMuxConnection {
-streams : Map<string, ActiveStream>
-writes : Promise<void>
-queuedBytes : number
-drained : PromiseWithResolvers<void>|undefined
+run()
-receive(text)
-openStream(message)
-pump(streamId, endpoint, payload, active)
-sendFailure(streamId, error)
-backlogDrained(signal)
-send(message)
}
class UplinkInbox {
-queue : Deque<UplinkEntry>
-bytes : number
-ended : boolean
-closed : boolean
-taken : boolean
-failure : Error|undefined
-wake : (() => void)|undefined
+push(value, frameBytes)
+end()
+fail(error)
+next()
+return()
}
RemoteStreamMuxConnection --> UplinkInbox : "每个逻辑流一个"
```

**图示来源**
- [stream-server.ts:170-400](file://packages/api/gateway/src/stream-server.ts#L170-L400)
- [stream-server.ts:415-509](file://packages/api/gateway/src/stream-server.ts#L415-L509)

**章节来源**
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 心跳、保活与超时
- 服务端周期性 ping，记录未回 Pong 次数；连续错过阈值则 terminate。
- 客户端收到任何消息、Pong 或一次成功的非即时写入均视为活跃。
- 心跳间隔、错过阈值、连接关闭流程均在服务端集中管理。

```mermaid
flowchart TD
T["定时器触发"] --> P["遍历所有 OPEN 连接"]
P --> M{"错过心跳数 >= 阈值?"}
M -- 是 --> X["延迟检查后 terminate"]
M -- 否 --> N["missedHeartbeats++"]
N --> Q["socket.ping()"]
Q --> R["等待 Pong 或消息"]
R --> S{"收到 Pong/消息?"}
S -- 是 --> Z["重置 missedHeartbeats=0"]
S -- 否 --> T
```

**图示来源**
- [stream-server.ts:134-155](file://packages/api/gateway/src/stream-server.ts#L134-L155)
- [stream-server.ts:187-220](file://packages/api/gateway/src/stream-server.ts#L187-L220)

**章节来源**
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 错误处理与状态管理
- 客户端侧
  - 载体丢失（本地产生、非 RemoteError）被视为可重试；否则作为终止错误。
  - 逻辑流代际编号与 accept 语义确保打开基线被消费后才允许重试。
- 服务端侧
  - 非法帧、重复 streamId、uplink 溢出、end 之后仍有 item 等均触发错误或关闭连接。
  - 失败统一映射为 code/message/details 的稳定 wire 错误。

```mermaid
stateDiagram-v2
[*] --> 空闲
空闲 --> 已连接 : "WebSocket open"
已连接 --> 流开启 : "open 帧"
流开启 --> 流运行 : "item*"
流运行 --> 流结束 : "end 帧"
流运行 --> 流错误 : "error 帧"
流错误 --> 已连接 : "连接存活"
流结束 --> 已连接 : "连接存活"
已连接 --> 空闲 : "close/terminate"
```

**图示来源**
- [remote-stream.ts:98-160](file://packages/api/gateway/src/client/remote-stream.ts#L98-L160)
- [stream-server.ts:228-337](file://packages/api/gateway/src/stream-server.ts#L228-L337)

**章节来源**
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 事件类型与内部广播
- $events 端点在既有 WebSocket 上以逻辑流形式提供，无需新增物理连接。
- 打开帧后首个 ready 帧携带 clientId 与 host 事实。
- 后续 emit/waterfall/cancel 帧驱动 Host 侧监听与客户端结果回传。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Gateway as "Gateway 事件源"
participant Host as "Host 事件源"
Client->>Gateway : "open('$events', {})"
Gateway-->>Client : "ready(clientId, host)"
Host-->>Gateway : "emit(event, args)"
Gateway-->>Client : "emit(event, args)"
Host-->>Gateway : "waterfall(event, request)"
Gateway-->>Client : "waterfall(event, eventId, agentId, request)"
Client-->>Gateway : "$events/result(next|result|rejected)"
Gateway-->>Host : "resolve(next|result|rejected)"
```

**图示来源**
- [stream-protocol.ts:1-97](file://packages/api/gateway/src/stream-protocol.ts#L1-L97)
- [types.ts:31-89](file://packages/api/gateway/src/types.ts#L31-L89)

**章节来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)
- [types.ts:1-200](file://packages/api/gateway/src/types.ts#L1-L200)

### 流式数据传输与背压
- uplink 方向：客户端以 item 帧推送，服务端以 UplinkInbox 限制字节数；超限或 end 后继续推送会触发协议错误。
- downlink 方向：服务端连接级写队列累积字节数；超过阈值时暂停上游读取，直到积压回落。
- 压缩：对大于阈值的文本帧启用 permessage-deflate，降低带宽占用。

```mermaid
flowchart TD
U["客户端 uplink.next()"] --> S["发送 item 帧"]
S --> W["服务端 UplinkInbox.push(bytes)"]
W --> O{"超出 uplink 上限?"}
O -- 是 --> E["触发协议错误并中止流"]
O -- 否 --> R["Host 方法消费 uplink"]
R --> D["服务端 send(item*)"]
D --> B{"连接积压 > outbox 上限?"}
B -- 是 --> P["暂停上游读取"]
B -- 否 --> C["继续发送"]
```

**图示来源**
- [stream-server.ts:279-399](file://packages/api/gateway/src/stream-server.ts#L279-L399)
- [stream-server.ts:415-509](file://packages/api/gateway/src/stream-server.ts#L415-L509)

**章节来源**
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 客户端与服务端实现指南
- 客户端
  - 使用 RemoteStreamMuxClient 保持常驻连接；按需 start/reconnect/close。
  - 通过 open(endpoint, payload, signal, uplink) 获取 AsyncGenerator 消费下行。
  - 使用 RemoteStream 包装领域逻辑，处理代际、accept 与重试。
- 服务端
  - 使用 RemoteStreamMuxServer.handleUpgrade 接入认证后的连接。
  - 配置 heartbeatIntervalMs、streamInboxBytes、streamOutboxBytes、compression。
  - 实现 open 回调，返回 AsyncIterable 作为下行源；实现 failure 映射。

**章节来源**
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)

### 连接池管理与资源清理
- 客户端
  - 单例连接，避免频繁重建；dispose 时关闭连接并等待所有逻辑流退出。
  - reconnect 主动中断当前尝试并立即发起新连接。
- 服务端
  - close 终止所有 socket，等待所有逻辑流 done 后再释放。
  - PeerScope 解绑时自动关闭对应 socket。

**章节来源**
- [stream-client.ts:247-265](file://packages/api/gateway/src/client/stream-client.ts#L247-L265)
- [stream-server.ts:120-132](file://packages/api/gateway/src/stream-server.ts#L120-L132)
- [stream-server.ts:516-526](file://packages/api/gateway/src/stream-server.ts#L516-L526)

### 安全考虑、认证授权与访问控制
- 认证
  - 服务端不直接接受裸 WebSocket，需先通过 HTTP 认证（如 Cookie），再调用 handleUpgrade。
- 授权
  - PeerScope 绑定至连接，Peer 失效即关闭连接。
  - 事件订阅与转发受 allowlist 与资源读取器约束，仅暴露白名单事件。
- 输入校验
  - 所有帧严格 JSON 校验与键集校验，拒绝未知字段与非无损 JSON。
  - uplink 值必须为无损 JSON，防止对象/原型污染。

**章节来源**
- [stream-server.ts:98-118](file://packages/api/gateway/src/stream-server.ts#L98-L118)
- [stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)
- [types.ts:31-89](file://packages/api/gateway/src/types.ts#L31-L89)

### 调试工具与监控方法
- 日志
  - 服务端连接失败与清理失败打印诊断日志。
- 测试
  - 通过真实 WebSocket 连接 /api/remote.mux，发送 open 与 item 帧，断言帧到达与顺序。
- 指标
  - 关注连接积压、uplink 溢出、心跳错过率、压缩命中率等。

**章节来源**
- [stream-server.ts:110-117](file://packages/api/gateway/src/stream-server.ts#L110-L117)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)

### 性能优化建议
- 启用 permessage-deflate，对大帧进行压缩以降低带宽。
- 合理设置 uplink 上限与 outbox 上限，避免内存膨胀。
- 复用物理连接，减少握手与鉴权开销。
- 对高频小帧与低频大帧分别评估压缩阈值与批量策略。

**章节来源**
- [stream-server.ts:81-86](file://packages/api/gateway/src/stream-server.ts#L81-L86)
- [stream-server.ts:358-399](file://packages/api/gateway/src/stream-server.ts#L358-L399)

## 依赖关系分析
- 协议层依赖 Typert 协议的无损 JSON 校验与品牌 ID。
- 服务端依赖 ws 库、Deque 队列、Typert 错误与窗口类型。
- 客户端依赖 ConnectionWebSocket 抽象、随机 UUID 生成与 Deque。
- 领域流依赖 Typert 错误与 ConnectionHandle 的 generation 观察。

```mermaid
graph LR
Protocol["stream-protocol"] --> Typert["@deepseek-ai/dsh-typert-protocol"]
Server["stream-server"] --> Protocol
Server --> Ws["ws"]
Server --> Deque["@deepseek-ai/dsh-deque"]
Client["stream-client"] --> Protocol
Client --> Deque
Client --> Crypto["@deepseek-ai/dsh-util-crypto"]
Domain["remote-stream"] --> Typert
Domain --> Conn["@deepseek-ai/dsh-client-connection/client"]
```

**图示来源**
- [stream-protocol.ts:1-10](file://packages/api/gateway/src/stream-protocol.ts#L1-L10)
- [stream-server.ts:1-13](file://packages/api/gateway/src/stream-server.ts#L1-L13)
- [stream-client.ts:1-13](file://packages/api/gateway/src/client/stream-client.ts#L1-L13)
- [remote-stream.ts:1-6](file://packages/api/gateway/src/client/remote-stream.ts#L1-L6)

**章节来源**
- [stream-protocol.ts:1-381](file://packages/api/gateway/src/stream-protocol.ts#L1-L381)
- [stream-server.ts:1-533](file://packages/api/gateway/src/stream-server.ts#L1-L533)
- [stream-client.ts:1-537](file://packages/api/gateway/src/client/stream-client.ts#L1-L537)
- [remote-stream.ts:1-231](file://packages/api/gateway/src/client/remote-stream.ts#L1-L231)

## 性能考虑
- 压缩
  - 服务端对长度达到阈值的文本帧启用 permessage-deflate，显著降低大帧带宽。
- 背压
  - uplink 字节上限保护 Host 内存；outbox 积压保护网络拥塞。
- 心跳
  - 定时 Ping 检测死连接，避免僵尸连接占用资源。
- 复用
  - 单连接多流减少握手与鉴权成本，提升吞吐。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误
  - 无效帧：检查 JSON 结构与键集，确保 streamId 非空。
  - uplink 溢出：调大 streamInboxBytes 或减少单次 item 大小。
  - 连接断开：检查心跳错过计数与网络质量。
  - 重复 streamId：确保客户端每次 open 使用唯一 id。
- 定位方法
  - 服务端日志查看连接失败与清理异常。
  - 测试用例复现帧级行为，断言帧到达与顺序。
  - 客户端 carrierFailed 回调收集载体丢失原因。

**章节来源**
- [stream-server.ts:110-117](file://packages/api/gateway/src/stream-server.ts#L110-L117)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)
- [remote-stream.ts:29-32](file://packages/api/gateway/src/client/remote-stream.ts#L29-L32)

## 结论
本规范定义了 DeepSeek Harness 的 WebSocket 多路复用协议，涵盖连接建立、帧格式、事件类型、心跳与超时、错误处理、背压与压缩、客户端与服务端实现要点、连接池与资源清理、安全与访问控制、调试监控与性能优化。遵循本规范可实现高吞吐、低延迟、强一致的实时交互体验。

## 附录

### 帧格式定义（摘要）
- 客户端消息
  - open：{ type: 'open', streamId, endpoint, payload }
  - item：{ type: 'item', streamId, value? }
  - end：{ type: 'end', streamId }
  - cancel：{ type: 'cancel', streamId }
- 服务端消息
  - item：{ type: 'item', streamId, value? }
  - error：{ type: 'error', streamId, error: { code, message, details } }
  - end：{ type: 'end', streamId }
- 内部事件流
  - ready：{ type: 'ready', clientId, host }
  - emit：{ type: 'emit', event, args }
  - waterfall：{ type: 'waterfall', event, eventId, agentId, request }
  - cancel：{ type: 'cancel', eventId }
  - result：{ clientId, eventId, outcome: next|result|rejected }

**章节来源**
- [stream-protocol.ts:1-97](file://packages/api/gateway/src/stream-protocol.ts#L1-L97)
- [stream-protocol.ts:235-316](file://packages/api/gateway/src/stream-protocol.ts#L235-L316)