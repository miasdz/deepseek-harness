# 核心 API 参考

<cite>
**本文引用的文件**
- [packages/sdk/README.md](file://packages/sdk/README.md)
- [packages/sdk/client/src/index.ts](file://packages/sdk/client/src/index.ts)
- [packages/sdk/client/src/api.ts](file://packages/sdk/client/src/api.ts)
- [packages/sdk/client/src/types.ts](file://packages/sdk/client/src/types.ts)
- [packages/sdk/protocol/src/types.ts](file://packages/sdk/protocol/src/types.ts)
- [packages/sdk/server/src/index.ts](file://packages/sdk/server/src/index.ts)
- [docs/agent-lifecycle.zh.md](file://docs/agent-lifecycle.zh.md)
- [docs/event-producer-consumer.md](file://docs/event-producer-consumer.md)
- [docs/persistence-changes/2026-09-16-session-format-v4.zh.md](file://docs/persistence-changes/2026-09-16-session-format-v4.zh.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考虑](#性能与可靠性考虑)
8. [故障排查指南](#故障排查指南)
9. [版本兼容性与迁移指南](#版本兼容性与迁移指南)
10. [结论](#结论)

## 简介

DeepSeek Harness SDK 提供跨进程驱动运行时会话、智能体轮次和工具执行的高层与协议级接口。它由三类包组成：

- **协议包**：定义 JSON-RPC 请求、结果和通知类型，以及传输契约。
- **TypeScript 客户端**：启动 `dsh --profile sdk` 子进程，封装会话创建、提示输入、工作目录、事件订阅和关闭流程。
- **JSON-RPC 服务端插件**：在选定的 dsh profile 中暴露 `initialize`、`session/query`、`session/resume`、`session/wait`、工作目录操作和 `shutdown` 等 RPC 方法，并通过标准 I/O 返回结果和通知。

SDK 不创建开发者项目，也不注册 Cordis 应用上下文；它通过命名 profile 和补丁文件定制被启动的运行时进程。

**本节来源**
- [packages/sdk/README.md:1-50](file://packages/sdk/README.md#L1-L50)

## 项目结构

SDK 相关代码集中在 `packages/sdk` 下，按职责拆分为客户端、协议和服务端三个包。

```mermaid
graph TB
Client["TypeScript 客户端<br/>DeepSeekHarness 与 HarnessSession"]
Protocol["协议类型<br/>请求、结果与通知"]
Server["JSON-RPC 服务端插件<br/>stdio 传输与生命周期"]
Runtime["DeepSeek Harness 运行时"]
Session["会话与智能体循环"]
Tools["工具执行管线"]
Client --> Protocol
Client --> Server
Server --> Protocol
Server --> Runtime
Runtime --> Session
Runtime --> Tools
```

**图表来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/protocol/src/types.ts:1-20](file://packages/sdk/protocol/src/types.ts#L1-L20)
- [packages/sdk/server/src/index.ts:1-20](file://packages/sdk/server/src/index.ts#L1-L20)

**本节来源**
- [packages/sdk/README.md:22-32](file://packages/sdk/README.md#L22-L32)
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/protocol/src/types.ts:1-20](file://packages/sdk/protocol/src/types.ts#L1-L20)
- [packages/sdk/server/src/index.ts:1-20](file://packages/sdk/server/src/index.ts#L1-L20)

## 核心组件

### 高层运行入口：`DeepSeekHarness`

`DeepSeekHarness` 是面向调用方的主对象，负责：

- 懒启动运行时子进程。
- 完成一次 `initialize` 握手。
- 创建或恢复会话。
- 将文本或内容块路由到原生命令或提示输入。
- 收集一次输入的完整活动结果。
- 支持 `AsyncDisposable` 语义，确保子进程被回收。

关键行为包括：

| 成员 | 用途 | 返回值 | 重要说明 |
|---|---|---|---|
| `start()` | 启动子进程并完成初始化握手 | `Promise<void>` | 失败时会清理已启动资源并替换客户端实例；重复调用会复用已缓存的初始化 Promise。 |
| `session(sessionId?)` | 创建会话句柄 | `HarnessSession` | 不会立即产生网络流量；首次提示或工作目录操作才真正创建会话。 |
| `resumeSession(sessionId, options)` | 恢复持久化会话 | `Promise<HarnessSession>` | 要求运行时 home 中存在历史；缺失或被占用时拒绝。 |
| `run(input, options)` | 对指定或新建会话执行一次输入 | `Promise<RunResult>` | 内部委托给 `HarnessSession.run`。 |
| `close()` | 关闭运行时并回收子进程 | `Promise<void>` | 幂等且终态；关闭后不再重试失败的握手。 |

**本节来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)

### 会话句柄：`HarnessSession`

`HarnessSession` 绑定一个稳定的会话 id 和所属 harness，并提供：

| 方法 | 参数 | 返回值 | 行为 |
|---|---|---|---|
| `getWorkingDirectory()` | 无 | `Promise<string>` | 读取有效工作目录，并在缺失时恢复到会话原点。 |
| `setWorkingDirectory(path)` | 相对或绝对路径 | `Promise<string>` | 改变有效目录，不移动已有进程；工作区写入边界跟随新目录。 |
| `run(input, options)` | 文本、内容块或选项 | `Promise<RunResult>` | 路由到原生命令或提示输入，等待根会话状态回到 `idle` 或命令查询完成。 |

`run` 的结果包含：

- `sessionId`：本次活动运行的会话。
- `finalResponse`：最终助手文本、原生状态结果或失败诊断。
- `finishReason`：模型轮次结束原因或原生操作结果；没有记录时为 `null`。
- `events`：根会话的 `session.event` 载荷，按线序排列。
- `notifications`：根会话及发现的后代通知，按线序排列。

**本节来源**
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)
- [packages/sdk/client/src/types.ts:73-85](file://packages/sdk/client/src/types.ts#L73-L85)

### 协议层类型

协议包定义了跨进程通信的稳定形状，包括：

- `InitializeParams`：工作目录、provider、model、推理强度、最大输出 token、用户问题能力等。
- `InitializeResult`：返回稳定的服务器名称 `deepseek-harness-sdk-runtime` 和版本。
- `SessionQueryParams`：普通提示或原生命令输入。
- `SessionPromptParams`：低层提示输入。
- `SessionResumeParams`：恢复持久化会话。
- `SessionWaitParams`：等待现有会话及其受管后代结束。
- `SessionWorkingDirectoryParams` / `SessionWorkingDirectorySetParams`：读取或设置工作目录。
- `HarnessSdkNotificationMap`：`session.event`、`session.status`、`session.query.completed`、`subagent.started`、`subagent.finished` 等通知。
- `HarnessSdkRequestMap`：`initialize`、`session/query`、`session/prompt`、`session/resume`、`session/wait`、工作目录读写和 `shutdown`。

**本节来源**
- [packages/sdk/protocol/src/types.ts:17-33](file://packages/sdk/protocol/src/types.ts#L17-L33)
- [packages/sdk/protocol/src/types.ts:64-68](file://packages/sdk/protocol/src/types.ts#L64-L68)
- [packages/sdk/protocol/src/types.ts:70-128](file://packages/sdk/protocol/src/types.ts#L70-L128)
- [packages/sdk/protocol/src/types.ts:136-152](file://packages/sdk/protocol/src/types.ts#L136-L152)
- [packages/sdk/protocol/src/types.ts:157-213](file://packages/sdk/protocol/src/types.ts#L157-L213)
- [packages/sdk/protocol/src/types.ts:215-225](file://packages/sdk/protocol/src/types.ts#L215-L225)

### 服务端插件

服务端插件以 named export 形式暴露 `name`、`inject`、`Config` 和 `apply`，并通过 `JsonRpcLineTransport` 在标准 I/O 上服务 SDK 请求。

重点行为：

- `initialize` 是 SDK 就绪边界；插件等待 Loader 当前树结算后再处理请求。
- `shutdown` 响应先刷新，再释放根 fiber 并以退出码 `0` 退出。
- 多个并发 `shutdown` 共享同一个退出任务，避免重复释放根上下文。
- 插件导出 `JsonRpcConfig`，包括 `maxTokensAsSuccess`、`startupWaitMs`、输入输出流和进程退出钩子。

**本节来源**
- [packages/sdk/server/src/index.ts:1-116](file://packages/sdk/server/src/index.ts#L1-L116)

## 架构总览

下图展示 TypeScript 客户端、协议、JSON-RPC 服务端插件与运行时之间的交互。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Harness as "DeepSeekHarness"
participant Client as "HarnessClient"
participant Transport as "JSON-RPC 传输"
participant Server as "SDK JSON-RPC 服务端"
participant Runtime as "DeepSeek Harness 运行时"
Caller->>Harness : "构造并传入 provider、model 等选项"
Caller->>Harness : "start()"
Harness->>Client : "start() 并 initialize()"
Client->>Transport : "发送 initialize 请求"
Transport->>Server : "传递 InitializeParams"
Server->>Runtime : "准备运行时环境"
Server-->>Client : "返回 serverInfo.name 与 version"
Client-->>Harness : "握手完成"
Caller->>Harness : "session(id)"
Harness-->>Caller : "返回 HarnessSession"
Caller->>Harness : "run(input, options)"
Harness->>Client : "queryInput 或 session/query"
Client->>Transport : "发送会话输入"
Transport->>Server : "转发请求"
Server->>Runtime : "入队提示或执行原生命令"
Runtime-->>Server : "返回入队回执或命令执行信息"
Server-->>Client : "返回请求结果"
Runtime-->>Server : "推送 session.event、session.status 等通知"
Server-->>Client : "转发通知"
Client-->>Harness : "聚合 RunResult"
Harness-->>Caller : "返回 finalResponse、finishReason、events、notifications"
```

**图表来源**
- [packages/sdk/client/src/api.ts:71-98](file://packages/sdk/client/src/api.ts#L71-L98)
- [packages/sdk/client/src/api.ts:264-305](file://packages/sdk/client/src/api.ts#L264-L305)
- [packages/sdk/protocol/src/types.ts:215-225](file://packages/sdk/protocol/src/types.ts#L215-L225)
- [packages/sdk/server/src/index.ts:89-115](file://packages/sdk/server/src/index.ts#L89-L115)

## 详细组件分析

### 智能体生命周期管理 API

SDK 不直接暴露细粒度的“创建、启动、暂停、恢复、销毁”方法；它通过会话和运行时控制抽象出更贴近使用场景的生命周期：

| 生命周期阶段 | SDK 对应能力 | 说明 |
|---|---|---|
| 创建 | `DeepSeekHarness.session(sessionId?)` | 返回句柄；真实 Agent 和 Session 通常在首次提示或工作目录操作时创建。 |
| 启动 | `DeepSeekHarness.start()` | 启动子进程并完成 `initialize` 握手。 |
| 继续 | `DeepSeekHarness.resumeSession(sessionId, options)` | 从持久化历史重建会话，不主动提交输入。 |
| 驱动 | `HarnessSession.run(input, options)` | 提交提示或原生命令，等待根会话回到空闲或命令查询完成。 |
| 等待结束 | `session.wait` 协议方法 | 等待现有 SDK 会话及其受管后代结束，不创建新会话。 |
| 销毁 | `DeepSeekHarness.close()` | 关闭传输、释放运行时并回收子进程。 |

底层智能体循环的创建、发布、停止和销毁由运行时负责。`ctx.agents.create()` 和 `resume()` 构建未发布的会话、作用域、Agent 和驱动，随后提交会话条目、发布身份、启动循环，最后返回句柄。`AgentHandle.dispose()` 停用创建或驱动，停止并排空驱动和最终会话刷新，分离 Agent 与会话，最后释放作用域。

```mermaid
flowchart TD
Start(["调用方进入"]) --> Create["创建或恢复会话句柄"]
Create --> Prompt["提交提示或原生命令"]
Prompt --> Route{"是否为原生命令"}
Route --> |"是"| Command["执行原生命令并收集生命周期事件"]
Route --> |"否"| Turn["进入模型轮次"]
Turn --> Tool{"是否需要工具调用"}
Tool --> |"是"| Execute["执行工具并记录 tool/call 与 tool/result"]
Tool --> |"否"| Reply["生成助手消息"]
Execute --> Reply
Reply --> Idle["会话回到 idle"]
Command --> Idle
Idle --> End(["返回 RunResult"])
```

**图表来源**
- [packages/sdk/client/src/api.ts:106-121](file://packages/sdk/client/src/api.ts#L106-L121)
- [packages/sdk/client/src/api.ts:264-305](file://packages/sdk/client/src/api.ts#L264-L305)
- [docs/agent-lifecycle.zh.md:8-84](file://docs/agent-lifecycle.zh.md#L8-L84)

**本节来源**
- [packages/sdk/client/src/api.ts:106-121](file://packages/sdk/client/src/api.ts#L106-L121)
- [packages/sdk/client/src/api.ts:264-305](file://packages/sdk/client/src/api.ts#L264-L305)
- [packages/sdk/protocol/src/types.ts:122-134](file://packages/sdk/protocol/src/types.ts#L122-L134)
- [docs/agent-lifecycle.zh.md:8-84](file://docs/agent-lifecycle.zh.md#L8-L84)

### 会话操作 API

#### 消息发送

SDK 的消息发送通过 `session/query` 或低层 `session/prompt` 完成：

- `session/query` 同时支持普通提示和原生命令。
- 提示输入返回 `messageId`。
- 原生命令返回 `execution`，其中包含命令生命周期标识。
- 命令完成后，服务端推送 `session.query.completed`，携带 `commandId`、`finalResponse` 和 `finishReason`。

`HarnessSession.run` 根据返回结果区分提示和命令：

- 提示模式：订阅会话树通知，直到收到 `session.status` 且状态为 `idle`。
- 命令模式：持续消费通知，直到收到匹配的 `session.query.completed`，并校验命令标识和完成字段。

#### 历史查询

SDK 不直接暴露独立的历史查询 API；它通过以下方式间接访问历史：

- `resumeSession` 从持久化历史恢复会话。
- `RunResult.events` 包含本次输入期间收到的 `session.event` 载荷。
- `validatedSessionEvent` 校验被 SDK 消费的会话事件信封、助手消息内容和 `turn/end` 原因。

#### 状态同步

会话状态通过以下通知同步：

| 通知 | 含义 |
|---|---|
| `session.event` | 会话日志事件，例如用户消息、助手消息、工具调用、轮次开始和结束。 |
| `session.status` | 整个 Agent 的生命周期状态，取值为 `idle` 或 `running`。 |
| `session.query.completed` | 原生命令查询完成，包含最终响应和结束原因。 |
| `subagent.started` | 运行时内子会话已创建。 |
| `subagent.finished` | 进程内子代理运行结束，包含 provider、agentId、parentSessionId、childSessionId、status 和 stopReason。 |

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Session as "HarnessSession"
participant Client as "HarnessClient"
participant Server as "SDK JSON-RPC 服务端"
participant Runtime as "运行时"
Caller->>Session : "run(input)"
Session->>Client : "subscribeSessionTree(sessionId)"
Session->>Client : "queryInput(sessionId, input)"
Client->>Server : "session/query"
Server->>Runtime : "入队提示或执行命令"
Runtime-->>Server : "返回 messageId 或 execution"
Server-->>Client : "返回请求结果"
Runtime-->>Server : "推送 session.event"
Server-->>Client : "转发 session.event"
Runtime-->>Server : "推送 session.status = running"
Server-->>Client : "转发 session.status"
Runtime-->>Server : "推送 session.status = idle"
Server-->>Client : "转发 session.status"
Client-->>Session : "聚合 events 与 notifications"
Session-->>Caller : "返回 RunResult"
```

**图表来源**
- [packages/sdk/client/src/api.ts:264-305](file://packages/sdk/client/src/api.ts#L264-L305)
- [packages/sdk/protocol/src/types.ts:157-213](file://packages/sdk/protocol/src/types.ts#L157-L213)

**本节来源**
- [packages/sdk/client/src/api.ts:117-131](file://packages/sdk/client/src/api.ts#L117-L131)
- [packages/sdk/client/src/api.ts:240-305](file://packages/sdk/client/src/api.ts#L240-L305)
- [packages/sdk/client/src/api.ts:341-363](file://packages/sdk/client/src/api.ts#L341-L363)
- [packages/sdk/protocol/src/types.ts:94-128](file://packages/sdk/protocol/src/types.ts#L94-L128)
- [packages/sdk/protocol/src/types.ts:157-213](file://packages/sdk/protocol/src/types.ts#L157-L213)

### 工具调用接口设计

SDK 本身不直接实现工具执行；工具调用发生在运行时内部。SDK 通过会话事件观察工具调用的生命周期：

- 工具调用前，运行时可能发出 `tool/call` 事件。
- 工具执行完成后，运行时发出 `tool/result`。
- 结构化错误会被传播到 `tool/result` 中的错误信息。

协议层还定义了 PTC 模式的工具调用异常约定：

- 工具绑定失败时，worker 抛出 `ToolCallError`。
- 该错误包含标准 `Error` 消息和确切的 `toolName`。
- 它有意省略 `ToolFailure.info`、错误代码和 Native 内容。
- 这是用于控制流的异常约定，不是供程序分类的失败联合。

参数验证和返回值处理遵循以下原则：

- 绑定参数在分发前快照为无损 JSON。
- 分离后的值再次快照，供独立的持久摘要事件使用。
- `undefined`、非有限数、`-0`、稀疏数组、循环引用、函数和非普通对象会在工具运行前被拒绝。
- 成功调用返回 `ToolExecutionResult.value`。
- Post-execute 阻止和结果投影仍具有最终决定权。
- 普通绑定值不包含 Native 内容信封、元数据和内部错误信息。

```mermaid
flowchart TD
Call["模型提出工具调用"] --> Bind["绑定参数并快照"]
Bind --> Validate{"参数是否合法"}
Validate --> |"否"| Reject["抛出 ToolCallError"]
Validate --> |"是"| Execute["执行工具"]
Execute --> Success{"是否成功"}
Success --> |"是"| Result["返回 value"]
Success --> |"否"| Propagate["记录 tool/result 错误"]
Result --> Observe["SDK 通过 session.event 观察"]
Propagate --> Observe
Reject --> Observe
```

**图表来源**
- [.agents/notes/implemented/feature/2026-07-20-ptc-typed-tool-returns.zh.md:50-54](file://.agents/notes/implemented/feature/2026-07-20-ptc-typed-tool-returns.zh.md#L50-L54)
- [packages/core/agent-loop/tests/coverage-edges.spec.ts:227-255](file://packages/core/agent-loop/tests/coverage-edges.spec.ts#L227-L255)

**本节来源**
- [.agents/notes/implemented/feature/2026-07-20-ptc-typed-tool-returns.zh.md:50-54](file://.agents/notes/implemented/feature/2026-07-20-ptc-typed-tool-returns.zh.md#L50-L54)
- [packages/core/agent-loop/tests/coverage-edges.spec.ts:227-255](file://packages/core/agent-loop/tests/coverage-edges.spec.ts#L227-L255)

### 事件系统 API

SDK 的事件系统基于 JSON-RPC 通知和会话事件：

- 客户端通过 `HarnessClient.subscribeSessionTree(sessionId)` 订阅会话树通知。
- 通知类型由 `HarnessSdkNotificationMap` 定义。
- `RunOptions.onNotification` 允许调用方观察一次输入期间的全部通知。
- `RunActivity.record` 过滤预回执流量，校验根事件后再调用观察者。
- `validatedSessionEvent` 校验被 SDK 消费的会话事件。

事件订阅、发布和过滤机制如下：

| 机制 | 位置 | 说明 |
|---|---|---|
| 订阅 | `HarnessClient.subscribeSessionTree` | 按会话 id 订阅根会话及后代通知。 |
| 发布 | `HarnessSdkNotificationMap` | 服务端推送 `session.event`、`session.status`、`session.query.completed`、`subagent.*` 等通知。 |
| 过滤 | `RunActivity.record` | 忽略 `session.query.completed` 之外的非匹配通知，直到收到与回执匹配的事件。 |
| 校验 | `validatedSessionEvent` | 校验事件信封、助手消息内容和 `turn/end` 原因。 |

```mermaid
flowchart TD
Subscribe["订阅会话树"] --> Receive["接收通知"]
Receive --> Match{"是否属于目标会话"}
Match --> |"否"| Ignore["忽略"]
Match --> |"是"| Validate["校验事件"]
Validate --> Record["记录事件和通知"]
Record --> Observer["调用 onNotification"]
Record --> Terminal{"是否到达终端状态"}
Terminal --> |"否"| Receive
Terminal --> |"是"| Return["返回 RunResult"]
```

**图表来源**
- [packages/sdk/client/src/api.ts:180-224](file://packages/sdk/client/src/api.ts#L180-L224)
- [packages/sdk/client/src/api.ts:341-363](file://packages/sdk/client/src/api.ts#L341-L363)
- [packages/sdk/protocol/src/types.ts:199-213](file://packages/sdk/protocol/src/types.ts#L199-L213)

**本节来源**
- [packages/sdk/client/src/api.ts:180-224](file://packages/sdk/client/src/api.ts#L180-L224)
- [packages/sdk/client/src/api.ts:341-363](file://packages/sdk/client/src/api.ts#L341-L363)
- [packages/sdk/protocol/src/types.ts:199-213](file://packages/sdk/protocol/src/types.ts#L199-L213)
- [docs/event-producer-consumer.md:28-77](file://docs/event-producer-consumer.md#L28-L77)

## 依赖关系分析

SDK 各包的依赖方向清晰：客户端依赖协议类型和服务端插件；服务端插件依赖协议传输和运行时上下文；协议包只声明跨进程契约。

```mermaid
graph LR
Types["协议类型<br/>@deepseek-ai/dsh-sdk-protocol"]
Client["客户端<br/>@deepseek-ai/dsh-sdk-client"]
Server["服务端插件<br/>@deepseek-ai/dsh-sdk-jsonrpc-server"]
LLM["LLM 类型"]
Session["会话类型"]
Commands["命令执行类型"]
Subagent["子代理类型"]
UserQuestions["用户问题类型"]
Client --> Types
Server --> Types
Types --> LLM
Types --> Session
Types --> Commands
Types --> Subagent
Types --> UserQuestions
```

**图表来源**
- [packages/sdk/protocol/src/types.ts:11-15](file://packages/sdk/protocol/src/types.ts#L11-L15)
- [packages/sdk/client/src/index.ts:12-34](file://packages/sdk/client/src/index.ts#L12-L34)
- [packages/sdk/server/src/index.ts:12-18](file://packages/sdk/server/src/index.ts#L12-L18)

**本节来源**
- [packages/sdk/protocol/src/types.ts:11-15](file://packages/sdk/protocol/src/types.ts#L11-L15)
- [packages/sdk/client/src/index.ts:12-34](file://packages/sdk/client/src/index.ts#L12-L34)
- [packages/sdk/server/src/index.ts:12-18](file://packages/sdk/server/src/index.ts#L12-L18)

## 性能与可靠性考虑

- `DeepSeekHarness.start()` 缓存初始化 Promise，避免重复握手。
- `DeepSeekHarness.close()` 是幂等终态，关闭后不再重试失败的握手。
- `RunActivity` 在收到回执之前忽略无关通知，减少无效回调。
- 命令模式会等待 `session.query.completed`，确保原生命令生命周期与最终响应一致。
- 服务端 `shutdown` 使用共享退出任务，防止并发关闭导致重复释放根上下文。
- 协议层对 `turn/end` 原因进行严格校验，避免下游消费畸形数据。

**本节来源**
- [packages/sdk/client/src/api.ts:71-98](file://packages/sdk/client/src/api.ts#L71-L98)
- [packages/sdk/client/src/api.ts:138-149](file://packages/sdk/client/src/api.ts#L138-L149)
- [packages/sdk/client/src/api.ts:180-224](file://packages/sdk/client/src/api.ts#L180-L224)
- [packages/sdk/server/src/index.ts:77-87](file://packages/sdk/server/src/index.ts#L77-L87)
- [packages/sdk/client/src/api.ts:309-334](file://packages/sdk/client/src/api.ts#L309-L334)

## 故障排查指南

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| `initialize` 超时 | 子进程未启动、profile 加载失败或握手超时 | 检查 `initializeTimeoutMs`、`dshBin`、`profile` 和 `dshHome`。 |
| 请求超时 | 单次请求耗时超过 `requestTimeoutMs` | 长轮次不应设置过短超时；必要时改为 `undefined` 无限等待。 |
| 关闭卡住 | 传输 flush、root fiber 释放或 EOF 静默期过长 | 调整 `shutdownTimeoutMs`、`disposeEofGraceMs` 和 `disposeGraceMs`。 |
| 事件顺序异常 | 通知来自其他会话或未被回执匹配 | 确认 `onNotification` 仅处理目标 `sessionId`，并检查 `RunActivity.record` 的匹配逻辑。 |
| `turn/end` 原因非法 | 服务端返回的 `reason` 不符合 SDK 消费字段 | 检查 `validatedTurnEndReason` 和 `validatedSessionEvent` 抛出的协议错误。 |
| 工具调用失败 | 参数绑定失败或工具抛出结构化错误 | 检查 `ToolCallError`、`tool/result` 中的 `isError` 和错误信息。 |

**本节来源**
- [packages/sdk/client/src/types.ts:23-55](file://packages/sdk/client/src/types.ts#L23-L55)
- [packages/sdk/client/src/api.ts:309-334](file://packages/sdk/client/src/api.ts#L309-L334)
- [packages/sdk/client/src/api.ts:341-363](file://packages/sdk/client/src/api.ts#L341-L363)
- [packages/sdk/server/src/index.ts:77-87](file://packages/sdk/server/src/index.ts#L77-L87)

## 版本兼容性与迁移指南

### 协议与服务端版本

`InitializeResult.serverInfo` 返回稳定的服务器名称 `deepseek-harness-sdk-runtime` 和版本。调用方应在握手后检查版本，并根据需要选择兼容策略。

### 会话格式迁移

会话持久化格式采用相邻版本迁移机制。V3 到 V4 的主要变更包括：

- 已发布的 user 角色工具结果被提升为 tool 角色消息，包含必需的 `toolCallId` 和可选的 `isError`。
- 工具结果包装不再属于内容块联合。
- 迁移保留每个已接纳源事件和继承切分点。
- 根据同一持久化根目录中保留的直属子 Session 日志追加缺失的父级 subagent/catalog 记录。
- 历史正文恢复要求显式提供子日志证据集合；没有可供补全的子日志时也须传入空集合。
- 子日志 descriptor 缺失、多条或版本未知时，跳过该子项的补全。
- 身份、时间戳或模式冲突会拒绝迁移且不发布后继。
- 已发布的 V0–V3 校验器和已记录的前驱代际保持不变。
- V4 接纳经过校验、使用确定性分支 ID 和文案的未启动 fork 结果。
- `request/header` schema 将退役的 `system` 键记录为禁止字段。

```mermaid
flowchart TD
Read["读取旧格式会话"] --> Detect{"是否为目标版本"}
Detect --> |"已是目标版本"| Keep["保持原样"]
Detect --> |"需要迁移"| Migrate["执行相邻版本迁移"]
Migrate --> Validate{"子日志和身份是否合法"}
Validate --> |"是"| Publish["发布后继文件"]
Validate --> |"否"| Refuse["拒绝迁移"]
Keep --> Done(["完成"])
Publish --> Done
Refuse --> Done
```

**图表来源**
- [docs/persistence-changes/2026-09-16-session-format-v4.zh.md:94-96](file://docs/persistence-changes/2026-09-16-session-format-v4.zh.md#L94-L96)

### 迁移实践建议

- 升级前保留完整的持久化 schema。
- 为每个整数版本添加独立文档。
- 不要在同版本中添加相邻迁移；中间集成格式应使用可丢弃、相互隔离的 Harness home。
- 历史输入重新运行不得改写已提交代际或使用真实用户 home。
- 破坏性变更必须提升到下一个相邻边缘，而不是作为普通可选字段添加。

**本节来源**
- [packages/sdk/protocol/src/types.ts:64-68](file://packages/sdk/protocol/src/types.ts#L64-L68)
- [docs/persistence-changes/2026-09-16-session-format-v4.zh.md:94-96](file://docs/persistence-changes/2026-09-16-session-format-v4.zh.md#L94-L96)

## 结论

DeepSeek Harness SDK 的核心 API 围绕三个层次组织：

- **高层 API**：`DeepSeekHarness` 和 `HarnessSession` 提供会话创建、提示输入、工作目录、事件收集和进程关闭能力。
- **协议 API**：`HarnessSdkRequestMap`、`HarnessSdkNotificationMap` 和各类参数、结果类型定义了跨进程通信契约。
- **服务端插件**：`initialize`、`session/query`、`session/resume`、`session/wait`、工作目录操作和 `shutdown` 由 JSON-RPC 服务端插件暴露。

智能体生命周期、会话操作、工具调用和事件系统都通过这一契约连接。调用方应优先使用 `DeepSeekHarness` 和 `HarnessSession`，仅在需要低层控制时使用协议类型。对于历史会话，应关注会话格式版本和相邻迁移规则；对于工具调用，应通过 `session.event` 和 `tool/result` 观察执行结果，并正确处理 `ToolCallError` 和结构化错误。