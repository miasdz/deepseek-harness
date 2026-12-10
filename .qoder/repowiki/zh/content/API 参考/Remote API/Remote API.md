# 远程 API

<cite>
**本文引用的文件**
- [rpc.ts](file://packages/client/connection/src/rpc.ts)
- [rpc-host.ts](file://packages/client/connection/src/rpc-host.ts)
- [rpc-schema.ts](file://packages/client/connection/src/rpc-schema.ts)
- [authentication.ts](file://packages/client/connection/src/authentication.ts)
- [api-request-trust.ts](file://packages/client/connection/src/api-request-trust.ts)
- [connect-protocol.ts](file://packages/client/connection/src/connect-protocol.ts)
- [socket.ts](file://packages/client/connection/src/client/socket.ts)
- [stream-client.ts](file://packages/api/gateway/src/client/stream-client.ts)
- [gateway-stream.host.spec.ts](file://packages/api/gateway/tests/gateway-stream.host.spec.ts)
- [index.ts](file://packages/client/remote-connection/src/index.ts)
- [adding-a-remote-api.md](file://docs/cookbook/adding-a-remote-api.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与限流](#性能与限流)
8. [故障排查](#故障排查)
9. [结论](#结论)
10. [附录：协议与示例](#附录协议与示例)

## 简介
本文件为 DeepSeek Harness Remote API 的接口文档，聚焦 Client 与 Host 之间的 RPC 通信协议、消息格式、数据传输规范、类型化方法调用、流式数据传输与事件转发机制。内容涵盖连接建立、认证授权、错误处理、重连策略、WebSocket 连接示例、消息序列化与反序列化、API 版本兼容性、限流策略与安全考虑。

## 项目结构
Remote API 的核心位于客户端连接包与网关流式客户端之间：
- 客户端连接层负责通用 RPC 信封、认证提供者注册、HTTP 共享通道与精确路由、以及 WebSocket 打开逻辑。
- Host 侧服务负责将 RPC 通道挂载到 WebServer、校验请求来源与鉴权、解析信封并分发到业务处理器。
- 网关流式客户端提供基于 WebSocket 的多路复用与流式数据收发能力。

```mermaid
graph TB
subgraph "客户端"
C_RPC["RPC 信封与类型<br/>ClientRequest / ServerResponse"]
C_WS["WebSocket 工厂<br/>openConnectionWebSocket"]
end
subgraph "Host 服务"
H_SVC["HostConnectionService<br/>注册 RPC 通道与拦截器"]
H_AUTH["ConnectionAuthentication<br/>凭证验证"]
H_TRUST["isTrustedApiRequest<br/>来源可信检查"]
end
subgraph "网关"
G_MUX["远程流多路复用<br/>/api/remote.mux"]
end
C_RPC --> H_SVC
C_WS --> G_MUX
H_SVC --> H_AUTH
H_SVC --> H_TRUST
G_MUX --> H_SVC
```

**图表来源**
- [rpc.ts:79-95](file://packages/client/connection/src/rpc.ts#L79-L95)
- [rpc-host.ts:58-114](file://packages/client/connection/src/rpc-host.ts#L58-L114)
- [api-request-trust.ts:121-151](file://packages/client/connection/src/api-request-trust.ts#L121-L151)
- [socket.ts:56-66](file://packages/client/connection/src/client/socket.ts#L56-L66)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

**章节来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [socket.ts:42-66](file://packages/client/connection/src/client/socket.ts#L42-L66)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

## 核心组件
- RPC 信封与结果模型：统一的成功/失败封装、二进制附件分离、关联 ID、传输无关的错误对象。
- Host 注册与分发：按绝对逻辑通道注册 RPC 处理器、在共享 `/api` 通道上拦截端点、精确 Fetch 路由。
- 认证与来源信任：可插拔的凭证提供者链、浏览器与本地回环的安全栅栏、拒绝码语义。
- 流式与事件：通过网关远程流多路复用通道进行双向流式数据与事件转发。

**章节来源**
- [rpc.ts:18-95](file://packages/client/connection/src/rpc.ts#L18-L95)
- [rpc-host.ts:58-235](file://packages/client/connection/src/rpc-host.ts#L58-L235)
- [authentication.ts:1-74](file://packages/client/connection/src/authentication.ts#L1-L74)
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

## 架构总览
Remote API 采用“HTTP JSON-RPC + WebSocket 流”的组合：
- HTTP 通道用于类型化的单向 RPC 调用，使用 application/json 信封，支持二进制附件以 FormData 形式携带。
- WebSocket 通道用于流式数据与事件转发，通过网关的远程流多路复用路径承载。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant WS as "WebSocket 客户端"
participant Gateway as "网关远程流多路复用"
participant Host as "HostConnectionService"
participant Auth as "ConnectionAuthentication"
participant Handler as "业务 RPC 处理器"
Client->>WS : 打开 /api/remote.mux
WS-->>Gateway : 握手成功
Client->>Gateway : 发送 open(item, streamId)
Gateway->>Host : 转发流帧
Host->>Auth : 校验来源与凭证
Auth-->>Host : 返回 Peer 或拒绝码
Host->>Handler : 调用端点处理器
Handler-->>Host : 返回结果或流项
Host-->>Gateway : 响应/流项
Gateway-->>Client : 解码后的值或结束帧
```

**图表来源**
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)
- [rpc-host.ts:196-235](file://packages/client/connection/src/rpc-host.ts#L196-L235)
- [authentication.ts:41-56](file://packages/client/connection/src/authentication.ts#L41-L56)

## 详细组件分析

### RPC 信封与消息格式
- 客户端请求信封包含类型标识、关联 ID、方法与负载；服务端响应信封包含类型标识、关联 ID 与结果。
- 结果统一为成功或失败封装，失败包含代码、消息与详情；成功可附带二进制附件，附件以独立字段携带并在服务端以 FormData 分片传输。
- 请求体必须为 application/json；非 JSON 或信封校验失败时返回明确的错误响应。

```mermaid
classDiagram
class ClientRequest {
+string type
+RpcId rpcId
+string method
+unknown payload
}
class ServerResponse {
+string type
+RpcId rpcId
+ConnectionRpcResult~unknown~ result
}
class ConnectionRpcFailure {
+string code
+string message
+object details
}
class ConnectionRpcAttachment {
+(string|number)[] path
+Uint8Array bytes
}
ClientRequest --> RpcId : "使用"
ServerResponse --> ConnectionRpcResult : "包含"
ConnectionRpcResult --> ConnectionRpcFailure : "失败分支"
ConnectionRpcResult --> unknown : "成功 value"
ConnectionRpcResult --> ConnectionRpcAttachment : "可选附件"
```

**图表来源**
- [rpc.ts:68-95](file://packages/client/connection/src/rpc.ts#L68-L95)
- [rpc.ts:18-46](file://packages/client/connection/src/rpc.ts#L18-L46)

**章节来源**
- [rpc.ts:68-95](file://packages/client/connection/src/rpc.ts#L68-L95)
- [rpc-schema.ts:34-54](file://packages/client/connection/src/rpc-schema.ts#L34-L54)

### Host 注册与分发
- Host 通过 `ctx.connection.rpc.handle(channel, handler)` 注册绝对逻辑通道，内部将其映射为 WebServer 前缀路由，并要求认证。
- 共享 `/api` 通道可通过 `intercept('/api', matches, handler)` 拦截特定端点，未匹配则返回 404。
- 精确 Fetch 路由允许非 JSON 或需要浏览器原生响应的场景，由 Host 直接返回 Response。

```mermaid
flowchart TD
Start(["收到请求"]) --> CheckRoute{"是否精确 Fetch 路由?"}
CheckRoute --> |是| OwnerCheck{"Peer 是否为 owner?"}
OwnerCheck --> |否| Return403["返回 403"]
OwnerCheck --> |是| CallFetch["调用 route.fetch(request)"]
CheckRoute --> |否| ParseEndpoint["从路径解析端点"]
ParseEndpoint --> HasInterceptor{"存在拦截器且匹配?"}
HasInterceptor --> |否| Return404["返回 404"]
HasInterceptor --> |是| CallHandler["调用 interceptor.fetchHandler.fetch(request, peer)"]
CallHandler --> End(["完成"])
CallFetch --> End
Return403 --> End
Return404 --> End
```

**图表来源**
- [rpc-host.ts:143-168](file://packages/client/connection/src/rpc-host.ts#L143-L168)
- [rpc-host.ts:189-235](file://packages/client/connection/src/rpc-host.ts#L189-L235)

**章节来源**
- [rpc-host.ts:58-235](file://packages/client/connection/src/rpc-host.ts#L58-L235)

### 认证与来源信任
- 来源信任检查（Host 栅栏）防止 DNS 重绑定与跨站请求，要求 Host 头合法、必要时 Origin 同源、禁止 cross-site 标记。
- 认证提供者链按注册顺序尝试，首个返回有效 Peer 即放行；无提供者接受返回 401，提供者异常返回 503。
- 创建进程内 Peer 用于受信任的本地调用，不经过网络认证。

```mermaid
sequenceDiagram
participant Req as "请求"
participant Trust as "isTrustedApiRequest"
participant Auth as "ConnectionAuthentication"
participant Provider as "AuthenticationProvider"
participant Peer as "PeerScope"
Req->>Trust : 校验 Host/Origin/sec-fetch-site
Trust-->>Req : true/false
alt 信任通过
Req->>Auth : authenticate(request)
Auth->>Provider : provider.authenticate(request)
Provider-->>Auth : Peer 或 undefined
Auth-->>Req : Peer 或拒绝码(401/503)
else 信任失败
Req-->>Req : 返回 403
end
```

**图表来源**
- [api-request-trust.ts:121-151](file://packages/client/connection/src/api-request-trust.ts#L121-L151)
- [authentication.ts:41-56](file://packages/client/connection/src/authentication.ts#L41-L56)

**章节来源**
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [authentication.ts:1-74](file://packages/client/connection/src/authentication.ts#L1-L74)

### 流式数据传输与事件转发
- 客户端通过 WebSocket 连接到网关的远程流多路复用路径，随后发送 open 帧指定流名与目标端点。
- 网关将流帧转发至 Host，Host 在已认证的 Peer 上下文中调用对应端点，端点可读取 uplink 并产出流项。
- 测试用例展示了在同一 socket 上先打开一个流，再打开另一个流，确保先前的流项被正确处理且不干扰后续流。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant WS as "WebSocket"
participant Mux as "远程流多路复用"
participant Host as "HostConnectionService"
participant Endpoint as "端点处理器"
Client->>WS : 打开 /api/remote.mux
WS-->>Mux : 握手
Client->>Mux : sendOpen('events','$events',{})
Mux->>Host : 转发流帧
Host->>Endpoint : 调用端点并读取 uplink
Endpoint-->>Host : 流项
Host-->>Mux : 流项
Mux-->>Client : item(streamId='events')
Client->>Mux : sendOpen('after','feed/sync',{label : 'after'})
Mux-->>Client : end(streamId='after')
```

**图表来源**
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)

**章节来源**
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)

### 连接建立与重连策略
- WebSocket 工厂根据 base URL 生成 wss/ws 地址，消费者拥有帧格式与关闭职责。
- 网关流客户端在连接失败时维护等待者队列，并在 close/open 事件中清理状态；测试覆盖连接失败与重复打开的场景。
- 建议实现指数退避与最大重试次数，避免风暴；对每个逻辑流单独设置 AbortSignal 以便取消。

**章节来源**
- [socket.ts:42-66](file://packages/client/connection/src/client/socket.ts#L42-L66)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

### 错误处理与返回值
- 传输错误统一包装为 `gateway/internal` 失败；请求体非 JSON 或信封校验失败返回 `gateway/bad-request`。
- 方法不匹配端点返回 `gateway/bad-request`；未找到端点返回 404；非 owner 访问精确路由返回 403。
- 认证失败返回 401；提供者异常返回 503。

**章节来源**
- [rpc.ts:56-65](file://packages/client/connection/src/rpc.ts#L56-L65)
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)
- [authentication.ts:41-56](file://packages/client/connection/src/authentication.ts#L41-L56)

## 依赖关系分析
- HostConnectionService 依赖 WebServer、ConnectionAuthentication 与来源信任模块。
- RPC 信封与 Schema 解耦于载体，便于在不同传输（HTTP、WebSocket）间复用。
- 网关流客户端依赖 WebSocket 与远端多路复用路径，Host 侧通过认证后接入业务端点。

```mermaid
graph LR
RPC["rpc.ts"] --> SCHEMA["rpc-schema.ts"]
HOST["rpc-host.ts"] --> AUTH["authentication.ts"]
HOST --> TRUST["api-request-trust.ts"]
CLIENT_WS["client/socket.ts"] --> GATEWAY["gateway stream-client.ts"]
```

**图表来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [authentication.ts:1-74](file://packages/client/connection/src/authentication.ts#L1-L74)
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [socket.ts:42-66](file://packages/client/connection/src/client/socket.ts#L42-L66)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

**章节来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [authentication.ts:1-74](file://packages/client/connection/src/authentication.ts#L1-L74)
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [socket.ts:42-66](file://packages/client/connection/src/client/socket.ts#L42-L66)
- [stream-client.ts:267-297](file://packages/api/gateway/src/client/stream-client.ts#L267-L297)

## 性能与限流
- HTTP RPC 默认缓冲请求体，JSON 大小受配置限制；精确 Fetch 路由可选择 streaming 模式以启用背压与无聚合上限。
- 流式传输通过 WebSocket 多路复用，建议在客户端对每个逻辑流设置 AbortSignal，避免资源泄漏。
- 限流策略应在网关层或上游代理中实施，Host 侧关注认证与分发开销；二进制附件以 FormData 分片传输，注意内存占用。

[本节为通用指导，无需具体文件引用]

## 故障排查
- 401：无有效凭证或认证提供者未接受；检查凭证注册与信号/套接字销毁状态。
- 403：来源信任失败或非 owner 访问精确路由；检查 Host/Origin/sec-fetch-site 与 trustedHosts 配置。
- 404：端点未注册或路径不匹配；确认 channel 与 endpoint 命名规则及拦截器匹配。
- 415：Content-Type 非 application/json；确保请求头正确。
- 500：处理器抛出异常；捕获并分类为领域错误，避免将未知异常暴露为内部错误。
- 503：认证提供者异常；记录日志并降级。

**章节来源**
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)
- [authentication.ts:41-56](file://packages/client/connection/src/authentication.ts#L41-L56)
- [adding-a-remote-api.md:51-190](file://docs/cookbook/adding-a-remote-api.md#L51-L190)

## 结论
DeepSeek Harness Remote API 通过统一的 RPC 信封、严格的来源信任与可插拔认证、以及 WebSocket 流式多路复用，提供了安全、可扩展的 Client-Host 通信能力。开发者应遵循类型化方法调用、错误分类与附件传输规范，结合网关层的限流与监控，构建稳定可靠的远程 API。

[本节为总结，无需具体文件引用]

## 附录：协议与示例

### WebSocket 连接示例
- 客户端使用 `openConnectionWebSocket(path, factory?, baseUrl?)` 打开 WebSocket，自动将 http(s) 转换为 ws(wss)。
- 连接成功后，向 `/api/remote.mux` 发送 open 帧以开启逻辑流，随后发送 item 帧推送数据，结束时发送 end 帧。

**章节来源**
- [socket.ts:56-66](file://packages/client/connection/src/client/socket.ts#L56-L66)
- [gateway-stream.host.spec.ts:1092-1109](file://packages/api/gateway/tests/gateway-stream.host.spec.ts#L1092-L1109)

### 消息序列化与反序列化
- 客户端请求与服务端响应均使用 Zod Schema 校验；`clientRequestSchema` 与 `serverResponseSchema` 分别定义信封结构。
- 二进制附件在成功结果中以 `attachments` 元数据描述，实际字节以 `bytes-N` 分片携带。

**章节来源**
- [rpc-schema.ts:34-54](file://packages/client/connection/src/rpc-schema.ts#L34-L54)
- [rpc-host.ts:309-326](file://packages/client/connection/src/rpc-host.ts#L309-L326)

### API 版本兼容性
- 信封结构与错误码保持稳定；新增字段需向后兼容，旧客户端忽略未知字段。
- 领域错误码通过声明合并扩展，避免破坏既有契约；网关基础设施错误码在协议层集中管理。

**章节来源**
- [adding-a-remote-api.md:51-190](file://docs/cookbook/adding-a-remote-api.md#L51-L190)

### 安全考虑
- 严格 Host/Origin/sec-fetch-site 检查，防御 DNS 重绑定与跨站请求。
- 认证提供者链隔离身份与来源信任，失败时返回明确拒绝码。
- 精确 Fetch 路由仅 owner 可达，其他 Principal 返回 403。

**章节来源**
- [api-request-trust.ts:1-177](file://packages/client/connection/src/api-request-trust.ts#L1-L177)
- [authentication.ts:1-74](file://packages/client/connection/src/authentication.ts#L1-L74)
- [rpc-host.ts:143-168](file://packages/client/connection/src/rpc-host.ts#L143-L168)