# TypeScript SDK API

<cite>
**本文档引用的文件**
- [packages/sdk/client/src/index.ts](file://packages/sdk/client/src/index.ts)
- [packages/sdk/client/src/api.ts](file://packages/sdk/client/src/api.ts)
- [packages/sdk/client/src/client.ts](file://packages/sdk/client/src/client.ts)
- [packages/sdk/client/src/types.ts](file://packages/sdk/client/src/types.ts)
- [packages/sdk/protocol/src/index.ts](file://packages/sdk/protocol/src/index.ts)
- [packages/sdk/protocol/src/types.ts](file://packages/sdk/protocol/src/types.ts)
- [packages/sdk/protocol/src/transport.ts](file://packages/sdk/protocol/src/transport.ts)
- [packages/sdk/server/src/index.ts](file://packages/sdk/server/src/index.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时特性](#性能与超时特性)
8. [事件监听机制](#事件监听机制)
9. [错误处理模式](#错误处理模式)
10. [类型定义参考](#类型定义参考)
11. [使用示例与最佳实践](#使用示例与最佳实践)
12. [故障排查指南](#故障排查指南)
13. [结论](#结论)

## 简介

DeepSeek Harness TypeScript SDK 提供在宿主进程中启动并驱动 DeepSeek Harness 运行时子进程的客户端能力。SDK 通过标准输入输出上的换行分隔 JSON-RPC 协议与运行时通信，暴露高层会话 API、低层请求/通知通道以及完整的类型契约。

本仓库中的 SDK 由三个协作模块组成：

- `@deepseek-ai/dsh-sdk-client`：面向应用的高层 API 和进程管理客户端。
- `@deepseek-ai/dsh-sdk-protocol`：客户端与服务端共享的协议类型、传输抽象和错误类型。
- `@deepseek-ai/dsh-sdk-jsonrpc-server`：运行在 dsh 子进程内的 JSON-RPC 插件，负责服务 SDK 请求、生命周期和退出流程。

文档重点覆盖以下公共能力：

- 初始化 SDK 并启动运行时子进程。
- 创建智能体会话。
- 发送文本或内容块输入。
- 恢复已持久化的会话。
- 订阅会话事件和状态通知。
- 处理用户提问、审批请求等运行时到宿主的双向交互。
- 理解异步操作、超时、关闭和资源释放语义。

需要说明的是，当前 TypeScript SDK 的公开入口以 `DeepSeekHarness`、`HarnessSession`、`HarnessClient` 和协议类型为主；`createAgent`、`ToolRegistry` 等名称在当前导出的 TypeScript SDK 接口中并未直接出现。若这些概念属于上层编排层或 Python SDK 约定，TypeScript 侧通常通过会话、提示输入、工作目录和工具执行事件间接参与。

## 项目结构

SDK 相关代码位于 `packages/sdk` 下，按职责拆分为客户端、协议和服务端插件：

```mermaid
graph TB
ClientIndex["客户端导出入口<br/>packages/sdk/client/src/index.ts"]
ApiLayer["高层运行 API<br/>packages/sdk/client/src/api.ts"]
ClientLayer["JSON-RPC 客户端<br/>packages/sdk/client/src/client.ts"]
TypesLayer["客户端类型<br/>packages/sdk/client/src/types.ts"]
ProtocolIndex["协议导出入口<br/>packages/sdk/protocol/src/index.ts"]
ProtocolTypes["协议类型<br/>packages/sdk/protocol/src/types.ts"]
Transport["JSON-RPC 行式传输<br/>packages/sdk/protocol/src/transport.ts"]
ServerPlugin["服务端插件入口<br/>packages/sdk/server/src/index.ts"]
ClientIndex --> ApiLayer
ClientIndex --> ClientLayer
ClientIndex --> TypesLayer
ApiLayer --> ClientLayer
ClientLayer --> Transport
ClientLayer --> ProtocolTypes
ProtocolIndex --> ProtocolTypes
ProtocolIndex --> Transport
ServerPlugin --> Transport
ServerPlugin --> ProtocolTypes
```

**图表来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/client/src/api.ts:1-388](file://packages/sdk/client/src/api.ts#L1-L388)
- [packages/sdk/client/src/client.ts:1-671](file://packages/sdk/client/src/client.ts#L1-L671)
- [packages/sdk/client/src/types.ts:1-92](file://packages/sdk/client/src/types.ts#L1-L92)
- [packages/sdk/protocol/src/index.ts:1-44](file://packages/sdk/protocol/src/index.ts#L1-L44)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [packages/sdk/protocol/src/transport.ts:1-287](file://packages/sdk/protocol/src/transport.ts#L1-L287)
- [packages/sdk/server/src/index.ts:1-116](file://packages/sdk/server/src/index.ts#L1-L116)

### 模块职责

| 模块 | 主要职责 | 关键导出 |
|---|---|---|
| 客户端入口 | 聚合高层 API、低层客户端和类型 | `DeepSeekHarness`、`HarnessSession`、`HarnessClient`、`RunOptions`、各类错误和类型 |
| 高层 API | 启动子进程、握手、创建会话、运行输入、恢复会话 | `DeepSeekHarness`、`HarnessSession`、`RunOptions`、`RunResult` |
| 低层客户端 | 管理子进程、JSON-RPC 请求、通知订阅、超时、关闭 | `HarnessClient`、`NotificationSubscription`、`RequestTimeoutError`、`TransportClosedError`、`SdkProtocolError` |
| 客户端类型 | 启动选项、通知形状、结果形状 | `HarnessClientOptions`、`DeepSeekHarnessOptions`、`RunResult`、`HarnessNotification` |
| 协议入口 | 暴露传输、错误和全部协议类型 | `JsonRpcLineTransport`、`JsonRpcResponseError`、请求/通知/参数类型 |
| 协议类型 | 定义 wire 稳定请求、结果、通知和参数 | `InitializeParams`、`SessionQueryParams`、`HarnessSdkNotificationMap` 等 |
| 传输实现 | 基于换行分隔 JSON-RPC 2.0 的请求、响应、通知 | `JsonRpcLineTransport`、`JsonRpcResponseError` |
| 服务端插件 | 在 dsh 子进程中服务 SDK 请求、处理 shutdown 和进程退出 | `apply`、`JsonRpcConfig`、`name`、`inject`、`Config` |

**章节来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/protocol/src/index.ts:1-44](file://packages/sdk/protocol/src/index.ts#L1-L44)
- [packages/sdk/server/src/index.ts:1-116](file://packages/sdk/server/src/index.ts#L1-L116)

## 核心组件

### 高层运行 API：`DeepSeekHarness`

`DeepSeekHarness` 是应用最常用的入口。它封装了子进程生命周期、JSON-RPC 握手、会话创建和输入路由。

| 成员 | 说明 |
|---|---|
| 构造函数 | 接收 `DeepSeekHarnessOptions`，可选传入自定义客户端工厂用于测试。 |
| `client` | 暴露底层 `HarnessClient`，适合需要低层访问的场景。 |
| `start()` | 启动子进程并完成 `initialize` 握手；失败时会清理并替换新客户端。 |
| `session(sessionId?)` | 创建 `HarnessSession`；未提供时生成新会话标识。 |
| `resumeSession(sessionId, options)` | 恢复已持久化会话，不发送输入。 |
| `run(input, options)` | 对新建或指定会话执行文本或内容块输入。 |
| `close()` | 关闭并回收子进程；幂等且终止。 |
| `[Symbol.asyncDispose]()` | 支持 `await using` 语法。 |

`DeepSeekHarness` 的构造参数来自 `DeepSeekHarnessOptions`，包括工作目录、Provider、模型、推理强度、最大输出 token、是否启用审批请求，以及继承自 `HarnessClientOptions` 的进程和环境配置。

**章节来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/types.ts:57-71](file://packages/sdk/client/src/types.ts#L57-L71)

### 会话对象：`HarnessSession`

`HarnessSession` 表示一个稳定的会话句柄，持有所属 `DeepSeekHarness` 和会话 id。它不直接持有网络状态，而是委托给 `DeepSeekHarness.client` 完成实际请求。

| 成员 | 说明 |
|---|---|
| `harness` | 所属的 `DeepSeekHarness`。 |
| `id` | 会话标识。 |
| `getWorkingDirectory()` | 读取有效工作目录。 |
| `setWorkingDirectory(path)` | 设置有效工作目录。 |
| `run(input, options)` | 执行提示或命令输入，返回 `RunResult`。 |

`run` 会先建立会话树通知订阅，再调用 `queryInput`，然后根据返回结果区分普通提示和原生命令路径。命令路径会等待 `session.query.completed` 通知，并收集活动事件；普通提示路径会等待会话回到空闲状态。

**章节来源**
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

### 低层客户端：`HarnessClient`

`HarnessClient` 负责：

- 启动 dsh 子进程。
- 建立 JSON-RPC 传输。
- 发送请求并等待响应。
- 分发服务器通知。
- 管理通知订阅。
- 处理用户提问请求。
- 管理超时和关闭流程。

| 成员 | 说明 |
|---|---|
| `options` | 原始启动和超时选项。 |
| `start()` | 启动子进程并开始读取帧。 |
| `onRequest(handler)` | 安装额外请求处理器。 |
| `initialize(params)` | 启动并执行握手。 |
| `prompt(sessionId, contentBlocks, options)` | 排队提示并返回消息 id。 |
| `resumeSession(sessionId, options)` | 恢复持久化会话。 |
| `getWorkingDirectory(sessionId)` | 读取工作目录。 |
| `setWorkingDirectory(sessionId, path)` | 设置工作目录。 |
| `request(method, params, timeoutMs)` | 发送 JSON-RPC 请求。 |
| `subscribe(filter)` | 订阅所有通知。 |
| `subscribeSessionTree(sessionId)` | 订阅指定会话及其子代理会话。 |
| `close()` | 发起协议关闭并回收子进程。 |

**章节来源**
- [packages/sdk/client/src/client.ts:192-578](file://packages/sdk/client/src/client.ts#L192-L578)

### 协议传输：`JsonRpcLineTransport`

`JsonRpcLineTransport` 实现换行分隔的 JSON-RPC 2.0 传输：

- 解析请求、响应和通知。
- 维护待处理请求映射。
- 支持取消信号。
- 将方法未找到和处理器异常转换为错误帧。
- 提供 `flush` 保证写入落盘。

**章节来源**
- [packages/sdk/protocol/src/transport.ts:17-287](file://packages/sdk/protocol/src/transport.ts#L17-L287)

### 服务端插件：`apply`

服务端插件在 dsh 子进程中注册 JSON-RPC 服务：

- 使用 `JsonRpcLineTransport` 绑定 stdin/stdout。
- 在 `initialize` 后等待 Loader 就绪。
- 处理 `shutdown` 请求并安全退出。
- 提供 `sdkSessionActivation` 标记。
- 在 effect 中启动传输并在销毁时关闭。

**章节来源**
- [packages/sdk/server/src/index.ts:22-116](file://packages/sdk/server/src/index.ts#L22-L116)

## 架构总览

下图展示 TypeScript SDK 与运行时子进程之间的端到端交互。

```mermaid
sequenceDiagram
participant App as "应用"
participant Harness as "DeepSeekHarness"
participant Client as "HarnessClient"
participant Transport as "JsonRpcLineTransport"
participant Runtime as "dsh 子进程"
participant Plugin as "SDK JSON-RPC 插件"
App->>Harness : 构造并传入选项
App->>Harness : start()
Harness->>Client : start()
Client->>Runtime : spawn dsh --profile sdk
Client->>Transport : 绑定 stdout/stdin
Harness->>Client : initialize(params)
Client->>Transport : request("initialize")
Transport-->>Plugin : 解析请求
Plugin-->>Transport : 返回 serverInfo
Transport-->>Client : 响应
Client-->>Harness : InitializeResult
Harness-->>App : 握手完成
App->>Harness : session(id)
Harness-->>App : HarnessSession
App->>Harness : run(input, options)
Harness->>Client : queryInput(sessionId, input)
Client->>Transport : request("session/query")
Transport-->>Plugin : 路由为提示或命令
Plugin-->>Transport : 返回 prompt 或 command
Transport-->>Client : 响应
Client-->>Harness : SessionQueryResult
Harness->>Client : subscribeSessionTree(sessionId)
loop 直到完成
Transport-->>Client : 通知 session.event / session.status / session.query.completed
Client-->>Harness : 分发通知
end
Harness-->>App : RunResult
```

**图表来源**
- [packages/sdk/client/src/api.ts:71-131](file://packages/sdk/client/src/api.ts#L71-L131)
- [packages/sdk/client/src/client.ts:221-348](file://packages/sdk/client/src/client.ts#L221-L348)
- [packages/sdk/protocol/src/transport.ts:126-179](file://packages/sdk/protocol/src/transport.ts#L126-L179)
- [packages/sdk/server/src/index.ts:89-115](file://packages/sdk/server/src/index.ts#L89-L115)

## 详细组件分析

### `DeepSeekHarness` 类

`DeepSeekHarness` 是高层 API 的核心。它把进程启动、握手、会话创建和输入执行统一成简单接口。

#### 构造函数

构造函数接受 `DeepSeekHarnessOptions`，并可注入自定义客户端工厂。默认情况下，它会创建新的 `HarnessClient`。

| 参数 | 类型 | 说明 |
|---|---|---|
| `cwd` | `string` | 记录在每个 SDK 会话头中的工作目录。 |
| `processCwd` | `string` | dsh 进程的工作目录。 |
| `provider` | `string` | Provider 路由，默认为 `deepseek-official`。 |
| `model` | `string` | 模型名称，默认为 `deepseek-v4-flash`。 |
| `reasoningEffort` | `ReasoningEffortId \| undefined` | 推理强度。 |
| `maxTokens` | `number \| undefined` | 最大输出 token。 |
| `approvalRequests` | `boolean \| undefined` | 是否启用审批请求。 |
| `onUserQuestion` | `(request, context) => Promise<SdkUserQuestionResult>` | 运行时用户提问回调。 |
| `dshBin` | `string` | dsh CLI 模块路径。 |
| `profile` | `string` | 命名 profile，默认为 `sdk`。 |
| `patches` | `string[]` | 有序 patch 文件。 |
| `dshHome` | `string` | Harness home 目录。 |
| `env` | `NodeJS.ProcessEnv` | 子进程环境。 |
| `initializeTimeoutMs` | `number` | 初始握手超时。 |
| `requestTimeoutMs` | `number` | 每请求超时。 |
| `shutdownTimeoutMs` | `number` | 关闭超时。 |
| `disposeEofGraceMs` | `number` | EOF 静默窗口。 |
| `disposeGraceMs` | `number` | 终止确认窗口。 |

#### `start()`

`start()` 是幂等的握手方法。首次调用会启动子进程并发送 `initialize`。如果握手失败，会尝试关闭旧客户端，然后抛出 `AggregateError`；若未显式关闭，则替换为新客户端以便重试。

#### `session(sessionId?)`

`session` 不会立即产生网络流量。真正的会话创建发生在第一次提示或工作目录操作时。

#### `resumeSession(sessionId, options)`

`resumeSession` 先确保运行时已启动，再调用 `client.resumeSession`，最后返回对应会话句柄。

#### `run(input, options)`

`run` 委托给 `this.session(options?.sessionId).run(input, options)`。

#### `close()`

`close()` 标记实例已关闭并委托给底层客户端。它是幂等且终止的。

```mermaid
classDiagram
class DeepSeekHarness {
+client : HarnessClient
+start() Promise~void~
+session(sessionId) HarnessSession
+resumeSession(sessionId, options) Promise~HarnessSession~
+run(input, options) Promise~RunResult~
+close() Promise~void~
+[Symbol.asyncDispose]() Promise~void~
}
class HarnessSession {
+harness : DeepSeekHarness
+id : string
+getWorkingDirectory() Promise~string~
+setWorkingDirectory(path) Promise~string~
+run(input, options) Promise~RunResult~
}
class RunOptions {
+sessionId? : string
+timeZone? : string
+onNotification? : (notification) => void
}
class RunResult {
+sessionId : string
+finalResponse : string
+finishReason : string | null
+events : SessionEvent[]
+notifications : HarnessNotification[]
}
DeepSeekHarness --> HarnessSession : "创建"
HarnessSession --> DeepSeekHarness : "持有"
DeepSeekHarness --> RunOptions : "使用"
DeepSeekHarness --> RunResult : "返回"
```

**图表来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/api.ts:167-178](file://packages/sdk/client/src/api.ts#L167-L178)
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)
- [packages/sdk/client/src/types.ts:73-85](file://packages/sdk/client/src/types.ts#L73-L85)

**章节来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/api.ts:167-178](file://packages/sdk/client/src/api.ts#L167-L178)
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

### `HarnessClient` 类

`HarnessClient` 是 SDK 与运行时之间的低层桥梁。

#### 生命周期

| 阶段 | 行为 |
|---|---|
| 构造 | 保存选项并解析 dsh 启动信息。 |
| `start()` | 创建子进程、绑定 stdio、安装请求和通知处理器、启动传输。 |
| `initialize(params)` | 启动子进程并发送握手请求。 |
| `request(method, params, timeoutMs)` | 发送 JSON-RPC 请求，支持超时和取消。 |
| `subscribe(filter)` | 创建通知订阅。 |
| `subscribeSessionTree(sessionId)` | 过滤指定会话及其子代理会话的通知。 |
| `close()` | 发起协议关闭、回收子进程、关闭传输、失败订阅。 |

#### 错误分类

| 错误类型 | 触发场景 |
|---|---|
| `TransportClosedError` | 子进程退出、stdio 关闭、无法启动或已关闭。 |
| `RequestTimeoutError` | 请求超过 `requestTimeoutMs`。 |
| `SdkProtocolError` | 运行时返回不符合协议的结果或缺少必要字段。 |
| `JsonRpcResponseError` | 远端返回 JSON-RPC error frame。 |

```mermaid
flowchart TD
Start(["请求进入"]) --> CheckProcess{"子进程存活?"}
CheckProcess --> |否| SettleStreams["等待流结束"]
SettleStreams --> ThrowClosed["抛出 TransportClosedError"]
CheckProcess --> |是| SendRequest["发送 JSON-RPC 请求"]
SendRequest --> HasTimeout{"是否设置超时?"}
HasTimeout --> |是| WaitWithAbort["带 AbortSignal 等待"]
HasTimeout --> |否| AwaitResponse["直接等待响应"]
WaitWithAbort --> TimeoutCheck{"是否超时?"}
TimeoutCheck --> |是| ThrowTimeout["抛出 RequestTimeoutError"]
TimeoutCheck --> |否| AwaitResponse
AwaitResponse --> ResponseOk{"是否为错误帧?"}
ResponseOk --> |是| ThrowProtocol["抛出 JsonRpcResponseError"]
ResponseOk --> |否| ReturnResult["返回结果"]
```

**图表来源**
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/protocol/src/transport.ts:126-179](file://packages/sdk/protocol/src/transport.ts#L126-L179)

**章节来源**
- [packages/sdk/client/src/client.ts:192-578](file://packages/sdk/client/src/client.ts#L192-L578)

### 通知订阅：`NotificationSubscription`

`NotificationSubscription` 是客户端侧的通知流。它支持：

- `next()`：等待下一个匹配通知。
- `tryNext()`：非阻塞取出已入队通知。
- `close()`：断开订阅，丢弃队列并拒绝等待者。
- 异步迭代器：可直接 `for await`。

当运行时死亡或客户端关闭时，订阅会进入失败状态；但已投递的通知仍可被 `tryNext` 消费。

**章节来源**
- [packages/sdk/client/src/client.ts:75-181](file://packages/sdk/client/src/client.ts#L75-L181)

### 协议类型与传输

协议层定义了 wire 稳定的请求、结果和通知。客户端和服务端都依赖这些类型，避免手写字符串方法名。

| 类别 | 示例 |
|---|---|
| 握手 | `InitializeParams`、`InitializeResult` |
| 会话 | `SessionPromptParams`、`SessionPromptResult`、`SessionQueryParams`、`SessionQueryResult` |
| 恢复与等待 | `SessionResumeParams`、`SessionWaitParams` |
| 工作目录 | `SessionWorkingDirectoryParams`、`SessionWorkingDirectorySetParams`、`SessionWorkingDirectoryResult` |
| 通知 | `HarnessSdkNotificationMap` |
| 主机请求 | `HarnessSdkHostRequestMap`、`HarnessSdkClientRequestMap` |
| 传输 | `JsonRpcLineTransport`、`JsonRpcTransportPeer`、`JsonRpcResponseError` |

**章节来源**
- [packages/sdk/protocol/src/types.ts:17-249](file://packages/sdk/protocol/src/types.ts#L17-L249)
- [packages/sdk/protocol/src/transport.ts:17-287](file://packages/sdk/protocol/src/transport.ts#L17-L287)

## 依赖关系分析

```mermaid
graph LR
ClientIndex["client/index.ts"] --> Api["client/api.ts"]
ClientIndex --> Client["client/client.ts"]
ClientIndex --> Types["client/types.ts"]
Api --> Client
Api --> ProtocolTypes["protocol/types.ts"]
Client --> ProtocolTypes
Client --> Transport["protocol/transport.ts"]
ProtocolIndex["protocol/index.ts"] --> ProtocolTypes
ProtocolIndex --> Transport
ServerIndex["server/index.ts"] --> Transport
ServerIndex --> ProtocolTypes
```

**图表来源**
- [packages/sdk/client/src/index.ts:12-34](file://packages/sdk/client/src/index.ts#L12-L34)
- [packages/sdk/protocol/src/index.ts:11-43](file://packages/sdk/protocol/src/index.ts#L11-L43)
- [packages/sdk/server/src/index.ts:12-20](file://packages/sdk/server/src/index.ts#L12-L20)

### 耦合与内聚

- 客户端高内聚：`DeepSeekHarness` 专注高层流程，`HarnessClient` 专注进程和协议。
- 协议层解耦：`protocol` 不依赖具体进程实现，只定义传输接口和类型。
- 服务端插件依赖协议类型和传输，但不反向依赖客户端。
- 错误类型集中在传输和客户端，便于上层统一捕获。

### 外部依赖

| 依赖 | 用途 |
|---|---|
| `node:child_process` | 启动 dsh 子进程。 |
| `node:crypto` | 生成请求 id 和会话 id。 |
| `node:path` | 解析工作目录。 |
| `node:string_decoder` | 解码 UTF-8 字节流。 |
| `@deepseek-ai/dsh-session` | 会话事件、会话 id 和轮次结束原因。 |
| `@deepseek-ai/dsh-llm` | 内容块、推理强度。 |
| `@deepseek-ai/cordis` | 服务端插件上下文。 |
| `@deepseek-ai/schemastery` | 插件配置校验。 |
| `@deepseek-ai/dsh-timeout` | 定时器上限常量。 |

**章节来源**
- [packages/sdk/client/src/client.ts:15-33](file://packages/sdk/client/src/client.ts#L15-L33)
- [packages/sdk/server/src/index.ts:12-18](file://packages/sdk/server/src/index.ts#L12-L18)

## 性能与超时特性

SDK 在多个层级提供超时控制：

| 位置 | 配置项 | 默认值 | 作用 |
|---|---|---|---|
| `HarnessClientOptions.initializeTimeoutMs` | 初始化握手超时 | 由运行时决定 | 限制 `initialize` 等待时间。 |
| `HarnessClientOptions.requestTimeoutMs` | 每请求超时 | 可省略，表示无限等待 | 限制单个 JSON-RPC 请求。 |
| `HarnessClientOptions.shutdownTimeoutMs` | 关闭超时 | 约 1000 毫秒 | 限制协议 `shutdown` 交换。 |
| `disposeEofGraceMs` | EOF 静默窗口 | 约 6000 毫秒 | 允许子进程在 stdin EOF 后安静退出。 |
| `disposeGraceMs` | 终止确认窗口 | 约 3000 毫秒 | SIGTERM/SIGKILL 后的确认窗口。 |

需要注意：

- 请求超时是客户端放弃等待，并不一定取消服务器端正在运行的任务。
- 长时间运行的对话轮次可能合法超出默认请求超时，应适当调大 `requestTimeoutMs`。
- `close()` 会先尝试协议关闭，再执行 EOF、SIGTERM、SIGKILL 的降级阶梯。
- 子进程 stderr 最多保留固定行数，用于诊断意外退出。

**章节来源**
- [packages/sdk/client/src/types.ts:23-55](file://packages/sdk/client/src/types.ts#L23-L55)
- [packages/sdk/client/src/client.ts:35-40](file://packages/sdk/client/src/client.ts#L35-L40)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)

## 事件监听机制

SDK 的事件体系围绕 JSON-RPC 通知展开。应用可以通过两种方式观察活动：

1. 全局订阅：`client.subscribe(filter)`。
2. 会话树订阅：`client.subscribeSessionTree(sessionId)`。

`subscribeSessionTree` 会自动跟踪 `subagent.started` 和 `subagent.finished`，维护父子会话关系，并只返回目标会话及其后代的通知。

### 通知类型

| 通知方法 | 含义 |
|---|---|
| `session.event` | 会话日志事件，例如助手消息、轮次结束。 |
| `session.status` | 会话整体状态变化，例如 `idle`、`running`。 |
| `session.query.completed` | 原生命令查询完成，包含最终响应和结束原因。 |
| `subagent.started` | 子代理会话创建。 |
| `subagent.finished` | 子代理运行结束。 |
| `user-question.cancelled` | 运行时取消待处理的宿主用户提问。 |

### 会话运行事件流

```mermaid
sequenceDiagram
participant Session as "HarnessSession"
participant Client as "HarnessClient"
participant Transport as "JsonRpcLineTransport"
participant Runtime as "运行时"
Session->>Client : subscribeSessionTree(sessionId)
Client->>Transport : 注册通知分发
Session->>Client : queryInput(sessionId, input)
Transport-->>Runtime : session/query
Runtime-->>Transport : prompt 或 command
Transport-->>Client : 路由结果
loop 活动期
Runtime-->>Transport : session.event
Transport-->>Client : 分发通知
Client-->>Session : 通知
Runtime-->>Transport : session.status
Transport-->>Client : 分发通知
Client-->>Session : 通知
Runtime-->>Transport : session.query.completed
Transport-->>Client : 分发通知
Client-->>Session : 通知
end
Session-->>Session : 组装 RunResult
```

**图表来源**
- [packages/sdk/client/src/api.ts:264-305](file://packages/sdk/client/src/api.ts#L264-L305)
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)
- [packages/sdk/protocol/src/types.ts:199-213](file://packages/sdk/protocol/src/types.ts#L199-L213)

**章节来源**
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)
- [packages/sdk/protocol/src/types.ts:157-213](file://packages/sdk/protocol/src/types.ts#L157-L213)

## 错误处理模式

SDK 的错误分为三类：

| 错误 | 来源 | 建议处理方式 |
|---|---|---|
| `TransportClosedError` | 子进程退出、stdio 关闭、已关闭客户端 | 检查 `exitCode`、spawn 错误和 stderr tail；必要时重建客户端。 |
| `RequestTimeoutError` | 请求超过 `requestTimeoutMs` | 检查 `method`、`runtime.description` 和 stderr tail；调整超时或排查挂起请求。 |
| `SdkProtocolError` | 运行时返回非法结果或缺少字段 | 检查协议版本、会话状态和输入形状。 |
| `JsonRpcResponseError` | 远端返回 error frame | 检查 `code`、`message` 和 `data`。 |

### 初始化失败策略

`DeepSeekHarness.start()` 在握手失败时会：

1. 清空 `initialized` 缓存。
2. 尝试关闭旧客户端。
3. 如果清理也失败，抛出 `AggregateError`。
4. 如果实例未关闭，替换新客户端。
5. 重新抛出原始错误。

### 用户提问与取消

`HarnessClient` 支持 `onUserQuestion`。当运行时发送 `user-question/ask` 时，客户端会：

1. 校验请求形状。
2. 记录 `AbortController`。
3. 调用宿主提供的处理器。
4. 支持运行时取消。
5. 完成后清理控制器。

**章节来源**
- [packages/sdk/client/src/api.ts:71-98](file://packages/sdk/client/src/api.ts#L71-L98)
- [packages/sdk/client/src/client.ts:46-73](file://packages/sdk/client/src/client.ts#L46-L73)
- [packages/sdk/client/src/client.ts:277-315](file://packages/sdk/client/src/client.ts#L277-L315)
- [packages/sdk/protocol/src/transport.ts:17-28](file://packages/sdk/protocol/src/transport.ts#L17-L28)

## 类型定义参考

### 客户端选项

| 类型 | 关键字段 | 说明 |
|---|---|---|
| `HarnessClientOptions` | `onUserQuestion` | 运行时用户提问回调。 |
| `HarnessClientOptions` | `dshBin` | dsh 二进制或模块路径。 |
| `HarnessClientOptions` | `profile` | 命名 profile。 |
| `HarnessClientOptions` | `patches` | 有序 patch。 |
| `HarnessClientOptions` | `dshHome` | Harness home。 |
| `HarnessClientOptions` | `processCwd` | 子进程工作目录。 |
| `HarnessClientOptions` | `env` | 子进程环境。 |
| `HarnessClientOptions` | `initializeTimeoutMs` | 初始化超时。 |
| `HarnessClientOptions` | `requestTimeoutMs` | 请求超时。 |
| `HarnessClientOptions` | `shutdownTimeoutMs` | 关闭超时。 |
| `HarnessClientOptions` | `disposeEofGraceMs` | EOF 静默窗口。 |
| `HarnessClientOptions` | `disposeGraceMs` | 终止确认窗口。 |
| `DeepSeekHarnessOptions` | `cwd` | 会话工作目录。 |
| `DeepSeekHarnessOptions` | `provider` | Provider 路由。 |
| `DeepSeekHarnessOptions` | `model` | 模型名称。 |
| `DeepSeekHarnessOptions` | `reasoningEffort` | 推理强度。 |
| `DeepSeekHarnessOptions` | `maxTokens` | 最大输出 token。 |
| `DeepSeekHarnessOptions` | `approvalRequests` | 启用审批请求。 |

### 通知与结果

| 类型 | 关键字段 | 说明 |
|---|---|---|
| `HarnessNotification` | `method` | 通知方法名。 |
| `HarnessNotification` | `params` | 原始参数。 |
| `RunResult` | `sessionId` | 会话 id。 |
| `RunResult` | `finalResponse` | 最终响应文本。 |
| `RunResult` | `finishReason` | 结束原因。 |
| `RunResult` | `events` | 会话事件数组。 |
| `RunResult` | `notifications` | 通知数组。 |
| `SessionQueryResult` | `kind` | `prompt` 或 `command`。 |
| `SessionQueryResult` | `messageId` | 提示消息 id。 |
| `SessionQueryResult` | `execution` | 原生命令执行信息。 |

**章节来源**
- [packages/sdk/client/src/types.ts:12-92](file://packages/sdk/client/src/types.ts#L12-L92)
- [packages/sdk/protocol/src/types.ts:17-249](file://packages/sdk/protocol/src/types.ts#L17-L249)

## 使用示例与最佳实践

### 初始化 SDK

推荐流程：

1. 创建 `DeepSeekHarness`。
2. 调用 `start()` 完成握手。
3. 使用 `session()` 获取会话句柄。
4. 使用 `run()` 执行输入。
5. 使用 `close()` 或 `await using` 释放资源。

如果需要在握手前安装额外请求处理器，应先调用 `client.start()`，再调用 `harness.start()`。

### 创建智能体与会话

TypeScript SDK 没有名为 `createAgent` 的公开方法。智能体和会话由运行时根据会话 id 和首次操作懒创建。应用只需：

- 使用 `harness.session()` 获取会话。
- 使用 `harness.run()` 或 `session.run()` 提交输入。
- 使用 `harness.resumeSession()` 恢复已有会话。

### 管理会话与工作目录

| 操作 | 方法 |
|---|---|
| 读取工作目录 | `session.getWorkingDirectory()` |
| 设置工作目录 | `session.setWorkingDirectory(path)` |
| 创建会话 | `harness.session()` |
| 恢复会话 | `harness.resumeSession(sessionId)` |

### 执行工具调用

TypeScript SDK 不直接暴露 `ToolRegistry`。工具调用由运行时根据输入路由到原生命令或工具链。应用可通过以下方式参与：

- 使用 `session.run()` 提交文本或内容块。
- 订阅 `session.event` 观察工具执行事件。
- 订阅 `session.query.completed` 等待原生命令完成。
- 使用 `RunResult.notifications` 收集完整通知序列。

### 异步操作最佳实践

| 场景 | 建议 |
|---|---|
| 长轮对话 | 增大 `requestTimeoutMs`，避免误判超时。 |
| 多会话并行 | 每个会话复用同一 `DeepSeekHarness`，减少重复握手。 |
| 事件消费 | 使用 `subscribeSessionTree` 限定范围，避免全量广播。 |
| 资源释放 | 使用 `close()` 或 `await using`，确保子进程被回收。 |
| 用户提问 | 始终处理 `signal`，避免宿主侧任务泄漏。 |
| 错误恢复 | 捕获 `TransportClosedError` 和 `RequestTimeoutError`，区分进程问题与请求问题。 |

### 泛型使用指南

TypeScript SDK 的类型设计偏向结构化契约而非复杂泛型。典型用法包括：

- 使用 `SessionQueryResult` 联合类型区分提示和命令。
- 使用 `HarnessSdkNotificationMap` 约束通知方法名。
- 使用 `SdkPromptContentBlock` 统一文本、图片和其他内容块。
- 使用 `RunResult` 作为 `run()` 的统一返回值。

**章节来源**
- [packages/sdk/client/src/api.ts:106-131](file://packages/sdk/client/src/api.ts#L106-L131)
- [packages/sdk/client/src/api.ts:239-253](file://packages/sdk/client/src/api.ts#L239-L253)
- [packages/sdk/client/src/client.ts:317-395](file://packages/sdk/client/src/client.ts#L317-L395)
- [packages/sdk/protocol/src/types.ts:70-128](file://packages/sdk/protocol/src/types.ts#L70-L128)

## 故障排查指南

### 子进程无法启动

常见原因：

- dsh 二进制不可用。
- `dshBin` 或 `profile` 配置错误。
- `dshHome` 不存在。
- 工作目录权限不足。

排查步骤：

1. 检查 `HarnessClientOptions.dshBin` 和 `profile`。
2. 检查 `dshHome` 是否存在。
3. 查看 `TransportClosedError` 中的 spawn 错误。
4. 查看 stderr tail。

### 请求超时

常见原因：

- 模型推理耗时较长。
- 原生命令未返回。
- 子进程挂起。
- 超时配置过小。

排查步骤：

1. 检查 `RequestTimeoutError.method`。
2. 检查 `runtime.description`。
3. 查看 stderr tail。
4. 增大 `requestTimeoutMs`。
5. 使用 `subscribeSessionTree` 观察是否有未完成的活动。

### 握手失败

常见原因：

- 子进程启动成功但未响应 `initialize`。
- 运行时版本不兼容。
- Provider 或模型路由不可用。

排查步骤：

1. 检查 `DeepSeekHarness.start()` 抛出的 `AggregateError`。
2. 检查 `initializeTimeoutMs`。
3. 检查 `provider` 和 `model`。
4. 查看服务端插件是否正确加载。

### 通知丢失或顺序异常

常见原因：

- 使用了全局订阅而非会话树订阅。
- 订阅过早关闭。
- 未等待 `session.query.completed`。
- 手动过滤逻辑不正确。

排查步骤：

1. 优先使用 `subscribeSessionTree(sessionId)`。
2. 确保订阅在 `run()` 之前创建。
3. 不要提前 `close()` 订阅。
4. 使用 `RunResult.notifications` 核对完整序列。

**章节来源**
- [packages/sdk/client/src/client.ts:221-276](file://packages/sdk/client/src/client.ts#L221-L276)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)
- [packages/sdk/client/src/api.ts:71-98](file://packages/sdk/client/src/api.ts#L71-L98)

## 结论

DeepSeek Harness TypeScript SDK 提供了从高层会话 API 到低层 JSON-RPC 传输的完整能力。它适合需要精确控制子进程、会话、事件和超时的 Node.js 应用。

关键要点如下：

- 使用 `DeepSeekHarness` 管理子进程和会话。
- 使用 `HarnessSession` 执行提示、命令和工作目录操作。
- 使用 `HarnessClient` 进行低层请求、通知和用户提问处理。
- 使用 `subscribeSessionTree` 限定会话范围。
- 使用 `RunResult` 收集事件和通知。
- 合理配置超时、关闭和错误处理。
- 注意 TypeScript SDK 未直接导出 `createAgent` 或 `ToolRegistry`；相关能力通过会话、输入和事件间接实现。

对于希望进一步扩展的行为，可以：

- 安装 `client.onRequest` 处理运行时到宿主的请求。
- 实现 `onUserQuestion` 处理结构化用户输入。
- 使用 `DeepSeekHarnessOptions` 调整 Provider、模型、推理强度和输出上限。
- 使用 `JsonRpcLineTransport` 的传输语义理解取消、错误帧和 flush 行为。