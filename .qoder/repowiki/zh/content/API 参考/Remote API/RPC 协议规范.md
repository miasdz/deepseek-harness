# RPC 协议规范

<cite>
**本文引用的文件**
- [rpc.ts](file://packages/client/connection/src/rpc.ts)
- [rpc-schema.ts](file://packages/client/connection/src/rpc-schema.ts)
- [rpc-host.ts](file://packages/client/connection/src/rpc-host.ts)
- [rpc.ts（客户端）](file://packages/client/connection/src/client/rpc.ts)
- [rpc-schema.host.spec.ts](file://packages/client/connection/tests/rpc-schema.host.spec.ts)
- [index.ts（网关）](file://packages/api/gateway/src/index.ts)
- [架构笔记（四象限消息模型）.md](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.md)
- [架构笔记（四象限消息模型）.zh.md](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md)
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
本规范描述 DeepSeek Harness 的 Connection RPC 协议。协议采用“四象限消息模型”，将请求与响应按发起方向划分为四类消息：客户端发起的请求、服务端返回的响应、服务端发起的请求、客户端对服务端请求的响应。当前代码库实现了其中两个象限（ClientRequest 与 ServerResponse），并通过 HTTP POST 承载；同时通过文档与测试明确了完整的四象限语义，包括 WebSocket 承载与服务端发起的异步通知模式。

协议的关键设计点包括：
- 使用判别标签 `type` 区分消息方向。
- 使用带品牌类型的字符串 `RpcId` 作为关联标识，遵循“谁发起谁生成、应答一律回填”的原则。
- 结果统一为 `ConnectionRpcResult<T>`，方法不抛出业务错误。
- 序列化基于 JSON，并在存在二进制附件时通过 FormData + metadata 扩展。
- 提供 Zod schema 进行运行时校验，确保 wire 格式稳定。

## 项目结构
RPC 协议相关实现集中在客户端连接包中，包含类型定义、schema 校验、主机侧注册与适配、以及浏览器端调用器。

```mermaid
graph TB
A["rpc.ts<br/>类型与契约"] --> B["rpc-schema.ts<br/>Zod 校验"]
A --> C["rpc-host.ts<br/>主机注册与 HTTP 适配"]
A --> D["client/rpc.ts<br/>浏览器端调用器"]
B --> C
B --> D
E["rpc-schema.host.spec.ts<br/>Schema 测试"] --> B
F["index.ts网关<br/>WebSocket 心跳与流配置"] -.-> C
```

**图表来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [rpc-schema.host.spec.ts:1-59](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L1-L59)
- [index.ts（网关）:145-170](file://packages/api/gateway/src/index.ts#L145-L170)

**章节来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [rpc-schema.host.spec.ts:1-59](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L1-L59)
- [index.ts（网关）:145-170](file://packages/api/gateway/src/index.ts#L145-L170)

## 核心组件
- 消息类型与判别标签
  - ClientRequest：判别标签 `'client-request'`，字段 `rpcId`、`method`、`payload`。
  - ServerResponse：判别标签 `'server-response'`，字段 `rpcId`、`result`。
  - 完整 RpcMessage 在文档中定义为四象限联合，当前实现暴露 ClientRequest 与 ServerResponse。
- 关联标识 rpcId
  - 类型为带品牌的字符串 `RpcId`，由调用方生成，应答必须回填对应请求的 rpcId。
- 结果封装
  - ConnectionRpcResult<T> 为 `{ ok: true; value: T } | { ok: false; error: ConnectionRpcFailure }`。
  - 失败对象包含 `code`、`message`、`details`。
- 二进制附件
  - ConnectionRpcAttachment 用于在成功结果中分离二进制数据，传输层以 FormData 承载，metadata 中包含 path 与 codec。
- 校验与错误
  - 使用 Zod schema 校验 envelope，非法报文返回 `gateway/bad-request`。
  - 传输异常统一转换为 `gateway/internal` 失败。

**章节来源**
- [rpc.ts:6-95](file://packages/client/connection/src/rpc.ts#L6-L95)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)

## 架构总览
协议在载体无关层定义了四象限消息模型，HTTP POST 承载客户端到服务端的请求与服务端到客户端的响应；WebSocket 承载服务端发起的异步通知及客户端对服务端请求的响应。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant HTTP as "HTTP 通道"
participant Host as "主机 RPC 处理器"
participant Schema as "Zod Schema 校验"
Client->>HTTP : POST /api/<endpoint><br/>{"type" : "client-request","rpcId" : "...","method" : "...","payload" : {}}
HTTP->>Host : 转发已认证请求
Host->>Schema : safeParse(clientRequestSchema)
alt 校验失败
Schema-->>Host : issues
Host-->>Client : {"type" : "server-response","rpcId" : "...","result" : {"ok" : false,"error" : {"code" : "gateway/bad-request",...}}}
else 校验成功
Host->>Host : 调用 endpoint handler
Host-->>Client : {"type" : "server-response","rpcId" : "...","result" : {"ok" : true,"value" : ...}}
end
```

**图表来源**
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)
- [rpc-schema.ts:34-54](file://packages/client/connection/src/rpc-schema.ts#L34-L54)

## 详细组件分析

### 四象限消息模型
- 客户端发起请求：ClientRequest
  - 判别标签：`'client-request'`
  - 字段：`rpcId`、`method`、`payload`
  - 归属：客户端生成 rpcId
  - 载体示例：HTTP POST 请求体
- 服务端返回响应：ServerResponse
  - 判别标签：`'server-response'`
  - 字段：`rpcId`、`result`
  - 归属：回显请求的 rpcId
  - 载体示例：HTTP POST 响应体（恒为 200）
- 服务端发起请求：ServerRequest
  - 判别标签：`'server-request'`
  - 字段：`rpcId`、`method`、`payload`
  - 归属：服务端生成 rpcId
  - 载体示例：WebSocket 文本消息
- 客户端响应服务端请求：ClientResponse
  - 判别标签：`'client-response'`
  - 字段：`rpcId`、`result`
  - 归属：回显服务端请求的 rpcId
  - 载体示例：HTTP POST `/api/respond` 请求体

```mermaid
flowchart TD
Start(["协议入口"]) --> Q1["① ClientRequest<br/>判别标签 'client-request'"]
Q1 --> Q2["② ServerResponse<br/>判别标签 'server-response'"]
Start --> Q3["③ ServerRequest<br/>判别标签 'server-request'"]
Q3 --> Q4["④ ClientResponse<br/>判别标签 'client-response'"]
Q2 --> End(["完成一次同步调用"])
Q4 --> End
```

**图表来源**
- [rpc.ts:80-95](file://packages/client/connection/src/rpc.ts#L80-L95)
- [架构笔记（四象限消息模型）.md:85-106](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.md#L85-L106)
- [架构笔记（四象限消息模型）.zh.md:83-118](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L83-L118)

**章节来源**
- [rpc.ts:80-95](file://packages/client/connection/src/rpc.ts#L80-L95)
- [架构笔记（四象限消息模型）.md:85-106](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.md#L85-L106)
- [架构笔记（四象限消息模型）.zh.md:83-118](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L83-L118)

### rpcId 管理机制
- 生成规则：谁发起谁 mint，使用 `RpcId()` 构造带品牌类型的字符串。
- 回显规则：应答一律回填对应请求的 rpcId，绝不生成新 id。
- 服务器请求分类：可应答帧（如审批、问答）携带稳定的逻辑请求 id；纯推送帧每次新 mint。
- 业务代码不直接 mint：unary 调用收口在客户端基类，帧的 mint 收口在主机侧。

```mermaid
flowchart TD
Mint["客户端或主机生成 RpcId"] --> Use["请求携带 rpcId"]
Use --> Echo["应答回填相同 rpcId"]
Echo --> Match["客户端校验 rpcId 是否匹配"]
Match --> |匹配| Success["继续处理结果"]
Match --> |不匹配| Error["抛出错误"]
```

**图表来源**
- [rpc.ts:6-16](file://packages/client/connection/src/rpc.ts#L6-L16)
- [架构笔记（四象限消息模型）.zh.md:106-114](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L106-L114)

**章节来源**
- [rpc.ts:6-16](file://packages/client/connection/src/rpc.ts#L6-L16)
- [架构笔记（四象限消息模型）.zh.md:106-114](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L106-L114)

### 请求-响应模式的同步调用
- 客户端调用流程
  - 生成 rpcId，构造 ClientRequest。
  - 通过 HTTP POST 发送请求体。
  - 解析 ServerResponse，校验 rpcId 与 result。
- 主机侧处理流程
  - 校验 content-type 与 JSON body。
  - 使用 Zod schema 校验 envelope。
  - 调用 endpoint handler，包装为 ServerResponse。
  - 若存在二进制附件，使用 FormData + metadata 返回。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Client as "客户端调用器"
participant HTTP as "HTTP 通道"
participant Host as "主机处理器"
participant Handler as "Endpoint 处理器"
Caller->>Client : call(channel, endpoint, payload)
Client->>Client : 生成 rpcId
Client->>HTTP : POST /api/<endpoint>
HTTP->>Host : 转发请求
Host->>Host : 校验 schema
Host->>Handler : 调用 handler(endpoint, payload, signal, peer)
Handler-->>Host : ConnectionRpcHandlerResult
Host-->>Client : ServerResponse
Client-->>Caller : ConnectionRpcResult
```

**图表来源**
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)

**章节来源**
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)

### 服务器发起的异步通知模式
- 服务端通过 WebSocket 发送 ServerRequest（判别标签 `'server-request'`）。
- 客户端收到后，通过 HTTP POST `/api/respond` 发送 ClientResponse（判别标签 `'client-response'`），回填服务端请求的 rpcId。
- 该模式适用于会话事件、审批/问答请求等场景。

```mermaid
sequenceDiagram
participant Server as "服务端"
participant WS as "WebSocket 通道"
participant Client as "客户端"
participant HTTP as "HTTP 通道"
Server->>WS : 发送 ServerRequest含 rpcId、method、payload
WS-->>Client : 投递消息
Client->>HTTP : POST /api/respond<br/>{"type" : "client-response","rpcId" : "...","result" : {...}}
HTTP-->>Server : 回执
```

**图表来源**
- [架构笔记（四象限消息模型）.md:85-106](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.md#L85-L106)
- [架构笔记（四象限消息模型）.zh.md:83-118](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L83-L118)

**章节来源**
- [架构笔记（四象限消息模型）.md:85-106](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.md#L85-L106)
- [架构笔记（四象限消息模型）.zh.md:83-118](file://.agents/notes/archived/architecture/2026-07-19-gui-layering-and-rpc-protocol.zh.md#L83-L118)

### 消息序列化格式与二进制附件
- 序列化格式：JSON。
- 成功结果：`{ ok: true, value: ... }`。
- 失败结果：`{ ok: false, error: { code, message, details } }`。
- 二进制附件：当 handler 返回 attachments 时，响应体为 FormData，包含多个 `bytes-N` 部分与一个 `metadata` 部分，metadata 中包含原始 response 与附件元数据（path、codec、part）。

```mermaid
flowchart TD
Start(["Handler 返回结果"]) --> HasAttachments{"是否存在附件？"}
HasAttachments --> |否| JsonOnly["返回 JSON 响应"]
HasAttachments --> |是| BuildForm["构建 FormData<br/>bytes-N + metadata"]
BuildForm --> ReturnForm["返回 FormData 响应"]
JsonOnly --> End(["结束"])
ReturnForm --> End
```

**图表来源**
- [rpc-host.ts:309-326](file://packages/client/connection/src/rpc-host.ts#L309-L326)

**章节来源**
- [rpc-host.ts:309-326](file://packages/client/connection/src/rpc-host.ts#L309-L326)

### 错误处理策略
- 传输异常：统一转换为 `gateway/internal` 失败。
- 报文校验失败：返回 `gateway/bad-request`，并附带 issues。
- 方法不匹配：返回 `gateway/bad-request`，提示 method 与 endpoint 不一致。
- 内容类型错误：非 application/json 返回 415。
- 未找到路由：返回 404。
- 处理器异常：返回 500。

```mermaid
flowchart TD
Start(["接收请求"]) --> CheckCT{"content-type 是否为 application/json？"}
CheckCT --> |否| Err415["返回 415"]
CheckCT --> |是| Parse["解析 JSON 并校验 schema"]
Parse --> Valid{"校验通过？"}
Valid --> |否| Err400["返回 gateway/bad-request"]
Valid --> |是| MatchMethod{"method 与 endpoint 一致？"}
MatchMethod --> |否| Err400b["返回 gateway/bad-request"]
MatchMethod --> |是| CallHandler["调用 endpoint handler"]
CallHandler --> Ok{"handler 成功？"}
Ok --> |否| Err500["返回 500"]
Ok --> |是| ReturnResp["返回 server-response"]
```

**图表来源**
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)

**章节来源**
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)

### 版本兼容性考虑
- 判别标签与字段名保持稳定，新增字段应向后兼容。
- 未知信封字段在 schema 校验中被丢弃，避免破坏旧客户端。
- 二进制附件通过 metadata 扩展，保持主响应结构不变。
- 网关 WebSocket 心跳与流缓冲参数可配置，便于不同部署环境调优。

**章节来源**
- [rpc-schema.ts:34-54](file://packages/client/connection/src/rpc-schema.ts#L34-L54)
- [rpc-host.ts:309-326](file://packages/client/connection/src/rpc-host.ts#L309-L326)
- [index.ts（网关）:145-170](file://packages/api/gateway/src/index.ts#L145-L170)

## 依赖关系分析
- 类型与契约（rpc.ts）被 schema、主机适配、客户端调用器共同依赖。
- Schema（rpc-schema.ts）提供运行时校验，被主机适配与客户端调用器使用。
- 主机适配（rpc-host.ts）负责注册 RPC 通道、校验报文、调用处理器并包装响应。
- 客户端调用器（client/rpc.ts）负责生成 rpcId、构造请求、解析响应。
- 网关（index.ts）提供 WebSocket 心跳与流缓冲配置，影响异步通知与流式传输。

```mermaid
graph LR
Types["rpc.ts"] --> Schema["rpc-schema.ts"]
Types --> Host["rpc-host.ts"]
Types --> Client["client/rpc.ts"]
Schema --> Host
Schema --> Client
Gateway["index.ts网关"] -.-> Host
```

**图表来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [index.ts（网关）:145-170](file://packages/api/gateway/src/index.ts#L145-L170)

**章节来源**
- [rpc.ts:1-290](file://packages/client/connection/src/rpc.ts#L1-L290)
- [rpc-schema.ts:1-54](file://packages/client/connection/src/rpc-schema.ts#L1-L54)
- [rpc-host.ts:1-346](file://packages/client/connection/src/rpc-host.ts#L1-L346)
- [rpc.ts（客户端）:25-57](file://packages/client/connection/src/client/rpc.ts#L25-L57)
- [index.ts（网关）:145-170](file://packages/api/gateway/src/index.ts#L145-L170)

## 性能考虑
- 二进制附件通过 FormData 传输，避免大对象序列化开销。
- 网关支持 WebSocket 压缩与心跳间隔配置，提升长连接稳定性。
- 流式 uplink/downlink 缓冲大小可配置，防止内存溢出。
- 校验在入口处尽早失败，减少无效处理路径。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 检查 content-type 是否为 application/json。
- 确认请求体符合 clientRequestSchema。
- 核对 method 与 URL endpoint 是否一致。
- 查看返回的 error.code 与 error.message，定位问题阶段。
- 对于二进制附件，检查 metadata 中的 path 与 part 名称。

**章节来源**
- [rpc-host.ts:237-326](file://packages/client/connection/src/rpc-host.ts#L237-L326)
- [rpc-schema.host.spec.ts:1-59](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L1-L59)

## 结论
DeepSeek Harness 的 RPC 协议以四象限消息模型为核心，通过判别标签与 rpcId 管理实现清晰的请求-响应与异步通知模式。当前实现聚焦于 HTTP POST 的 ClientRequest 与 ServerResponse，并通过 schema 校验与错误封装保障健壮性。WebSocket 承载的服务端发起模式在文档中明确，便于后续扩展。二进制附件与网关配置为高性能与可扩展性提供了支撑。

[本节为总结，不直接分析具体文件]

## 附录

### JSON 示例
- 客户端请求（ClientRequest）
  - 字段：`type`、`rpcId`、`method`、`payload`
  - 示例路径：[rpc-schema.host.spec.ts:45-49](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L45-L49)
- 服务端响应（ServerResponse）
  - 字段：`type`、`rpcId`、`result`
  - 示例路径：[rpc-schema.host.spec.ts:46-49](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L46-L49)

### TypeScript 类型定义
- RpcId：带品牌的字符串类型，构造函数 `RpcId()`。
- ConnectionRpcResult<T>：成功或失败的统一结果。
- ConnectionRpcFailure：失败详情。
- ClientRequest：客户端请求信封。
- ServerResponse：服务端响应信封。
- 示例路径：[rpc.ts:6-95](file://packages/client/connection/src/rpc.ts#L6-L95)

**章节来源**
- [rpc.ts:6-95](file://packages/client/connection/src/rpc.ts#L6-L95)
- [rpc-schema.host.spec.ts:1-59](file://packages/client/connection/tests/rpc-schema.host.spec.ts#L1-L59)