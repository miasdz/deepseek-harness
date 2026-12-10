# TypeScript SDK

<cite>
**本文引用的文件**   
- [packages/sdk/client/src/index.ts](file://packages/sdk/client/src/index.ts)
- [packages/sdk/client/src/api.ts](file://packages/sdk/client/src/api.ts)
- [packages/sdk/client/src/client.ts](file://packages/sdk/client/src/client.ts)
- [packages/sdk/client/src/types.ts](file://packages/sdk/client/src/types.ts)
- [packages/sdk/client/src/launch.ts](file://packages/sdk/client/src/launch.ts)
- [packages/sdk/protocol/src/index.ts](file://packages/sdk/protocol/src/index.ts)
- [packages/sdk/server/src/index.ts](file://packages/sdk/server/src/index.ts)
- [packages/sdk/client/package.json](file://packages/sdk/client/package.json)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时控制](#性能与超时控制)
8. [错误处理与调试](#错误处理与调试)
9. [与 Cordis 框架集成](#与-cordis-框架集成)
10. [最佳实践](#最佳实践)
11. [故障排查](#故障排查)
12. [结论](#结论)

## 简介

DeepSeek Harness TypeScript SDK 提供在 Node.js 环境中以子进程方式驱动 DeepSeek Harness 运行时、创建智能体会话、发送提示或命令、订阅会话事件，并收集最终响应和完整活动流的客户端能力。SDK 由三层组成：

- **协议层**：定义 JSON-RPC 传输、请求、结果和通知类型。
- **客户端层**：负责启动 `dsh` 子进程、建立 JSON-RPC 连接、管理会话树订阅、超时、关闭和资源清理。
- **高层 API 层**：封装会话生命周期、输入路由、工作目录、通知观察和运行结果聚合。

该 SDK 不向宿主 Cordis 上下文注册服务；它通过命名 profile、补丁文件和进程环境配置被调用的 `dsh --profile sdk` 运行时，并在标准输入输出上交换换行分隔的 JSON-RPC 帧。

## 项目结构

SDK 位于 `packages/sdk`，主要包含三个可复用模块：

| 路径 | 职责 |
|---|---|
| `packages/sdk/protocol` | 导出 JSON-RPC 传输、响应错误以及所有跨端共享的类型。 |
| `packages/sdk/client` | 导出 `DeepSeekHarness`、`HarnessSession`、`HarnessClient` 及运行时选项、通知和结果类型。 |
| `packages/sdk/server` | 作为 dsh profile 加载的 JSON-RPC 插件，将请求分发给运行时服务，并在 `shutdown` 后安全退出。 |

```mermaid
graph TB
Client["TypeScript 应用"] --> HighLevel["高层 API<br/>DeepSeekHarness / HarnessSession"]
HighLevel --> LowLevel["低层客户端<br/>HarnessClient"]
LowLevel --> Transport["JSON-RPC 行式传输"]
Transport --> Runtime["dsh --profile sdk 子进程"]
Runtime --> ServerPlugin["Cordis JSON-RPC 插件"]
ServerPlugin --> RuntimeServices["运行时会话、工具、持久化等服务"]
```

**图表来源**   
- [packages/sdk/client/src/index.ts:1-34](file://packages/sdk/client/src/index.ts#L1-L34)
- [packages/sdk/client/src/api.ts:1-388](file://packages/sdk/client/src/api.ts#L1-L388)
- [packages/sdk/client/src/client.ts:1-671](file://packages/sdk/client/src/client.ts#L1-L671)
- [packages/sdk/protocol/src/index.ts:1-44](file://packages/sdk/protocol/src/index.ts#L1-L44)
- [packages/sdk/server/src/index.ts:1-116](file://packages/sdk/server/src/index.ts#L1-L116)

**章节来源**   
- [packages/sdk/client/src/index.ts:1-34](file://packages/sdk/client/src/index.ts#L1-L34)
- [packages/sdk/client/package.json:1-48](file://packages/sdk/client/package.json#L1-L48)

## 核心组件

### 高层入口：`DeepSeekHarness`

`DeepSeekHarness` 是面向应用的最高层对象。它负责：

- 保存工作目录、模型提供者、模型名称、推理强度、最大输出 token 数和审批开关。
- 懒启动底层 `HarnessClient`。
- 执行一次 `initialize` 握手。
- 创建或恢复会话。
- 将文本或内容块路由到提示或原生命令。
- 支持 `async using` 语义，确保子进程被回收。

典型使用顺序为：构造实例、调用 `start()`、通过 `session()` 或 `run()` 执行任务、最后调用 `close()`。

**章节来源**   
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)

### 会话句柄：`HarnessSession`

`HarnessSession` 表示一个稳定的会话标识及其所属的高层运行上下文。它提供：

- 获取或设置有效工作目录。
- 通过 `run()` 发送提示或命令。
- 自动订阅根会话及其子代理会话树。
- 等待提示完成、命令完成或状态回到空闲。
- 返回包含最终响应、结束原因、事件和通知的运行结果。

**章节来源**   
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

### 低层客户端：`HarnessClient`

`HarnessClient` 直接管理子进程、标准输入输出流、JSON-RPC 传输、请求超时、通知订阅和用户问题回调。它暴露：

- `start()`：启动子进程并开始读取帧。
- `initialize()`：执行握手并校验服务端身份。
- `prompt()`：排队提示并返回消息标识。
- `resumeSession()`：恢复已持久化的会话。
- `getWorkingDirectory()` 和 `setWorkingDirectory()`：读写会话工作目录。
- `request()`：发送任意 JSON-RPC 请求。
- `subscribe()` 和 `subscribeSessionTree()`：订阅通知。
- `close()`：优雅关闭并回收子进程。

**章节来源**   
- [packages/sdk/client/src/client.ts:192-578](file://packages/sdk/client/src/client.ts#L192-L578)

### 协议类型与传输

协议包导出 JSON-RPC 行式传输、响应错误，以及初始化参数、会话查询、会话提示、会话恢复、工作目录、用户问题、子代理通知等类型。客户端和服务端都依赖这些类型，保证 wire 边界一致。

**章节来源**   
- [packages/sdk/protocol/src/index.ts:1-44](file://packages/sdk/protocol/src/index.ts#L1-L44)

### 服务器插件

`server` 模块作为 dsh profile 中的 Cordis 插件加载。它：

- 绑定标准输入输出到 JSON-RPC 传输。
- 在 `initialize` 前等待 Loader 就绪。
- 分发请求到运行时服务。
- 在 `shutdown` 后刷新传输、释放根 fiber 并以 0 退出。
- 暴露 `sdkSessionActivation` 标记，供上层判断 SDK 会话激活是否就绪。

**章节来源**   
- [packages/sdk/server/src/index.ts:1-116](file://packages/sdk/server/src/index.ts#L1-L116)

## 架构总览

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Harness as "DeepSeekHarness"
participant Session as "HarnessSession"
participant Client as "HarnessClient"
participant Transport as "JSON-RPC 传输"
participant Runtime as "dsh 子进程"
participant Plugin as "Cordis JSON-RPC 插件"
App->>Harness : "构造并传入 provider、model、cwd 等选项"
App->>Harness : "start()"
Harness->>Client : "start() + initialize()"
Client->>Transport : "启动子进程并建立 stdio 传输"
Transport->>Runtime : "发送 initialize 请求"
Runtime->>Plugin : "插件接收 initialize"
Plugin-->>Runtime : "等待 Loader 就绪"
Runtime-->>Transport : "返回 serverInfo"
Transport-->>Client : "握手成功"
App->>Harness : "session(id)"
App->>Session : "run(input, options)"
Session->>Client : "subscribeSessionTree(sessionId)"
Session->>Client : "queryInput(sessionId, input)"
Client->>Transport : "session/query"
Transport->>Runtime : "路由到提示或原生命令"
Runtime-->>Transport : "返回 prompt 或 command 结果"
Transport-->>Session : "推送 session.event 和 session.status"
Session-->>App : "返回 RunResult"
App->>Harness : "close()"
Harness->>Client : "close()"
Client->>Runtime : "shutdown + EOF + SIGTERM/SIGKILL"
```

**图表来源**   
- [packages/sdk/client/src/api.ts:71-150](file://packages/sdk/client/src/api.ts#L71-L150)
- [packages/sdk/client/src/api.ts:264-307](file://packages/sdk/client/src/api.ts#L264-L307)
- [packages/sdk/client/src/client.ts:221-348](file://packages/sdk/client/src/client.ts#L221-L348)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/server/src/index.ts:89-115](file://packages/sdk/server/src/index.ts#L89-L115)

## 详细组件分析

### 安装与配置

SDK 通过 npm 或 pnpm 安装 `@deepseek-ai/dsh-sdk-client`。默认情况下，客户端会解析同版本的 `@deepseek-ai/dsh` 包，并启动其 `dsh --profile sdk` 子进程。可通过以下选项调整行为：

| 选项 | 作用 |
|---|---|
| `dshBin` | 指定自定义 `dsh` 可执行文件或脚本路径。 |
| `profile` | 选择 dsh profile，默认为 `sdk`。 |
| `patches` | 按顺序注入 profile 补丁文件。 |
| `dshHome` | 显式指定 Harness home 目录。 |
| `processCwd` | 设置 dsh 进程的工作目录。 |
| `env` | 完全替换或合并子进程环境变量。 |
| `initializeTimeoutMs` | 初始握手超时时间。 |
| `requestTimeoutMs` | 单次请求超时时间。 |
| `shutdownTimeoutMs` | `close()` 中 protocol shutdown 超时。 |
| `disposeEofGraceMs` | stdin EOF 静默期。 |
| `disposeGraceMs` | SIGTERM/SIGKILL 后的终止确认窗口。 |

对于高层 API，还可额外指定：

| 选项 | 作用 |
|---|---|
| `cwd` | 新会话记录的工作目录。 |
| `provider` | 模型提供者路由。 |
| `model` | 模型名称。 |
| `reasoningEffort` | 推理强度。 |
| `maxTokens` | 每次对话模型请求的最大输出 token。 |
| `approvalRequests` | 启用服务端审批请求。 |

**章节来源**   
- [packages/sdk/client/src/types.ts:23-71](file://packages/sdk/client/src/types.ts#L23-L71)
- [packages/sdk/client/src/launch.ts:128-157](file://packages/sdk/client/src/launch.ts#L128-L157)

### 智能体创建与会话管理

SDK 不直接“创建智能体”，而是通过 `DeepSeekHarness` 启动运行时，并通过 `session()` 或 `run()` 创建或复用会话。会话可以：

- 使用自动生成的唯一 ID。
- 使用显式 ID 实现幂等复用。
- 通过 `resumeSession()` 从持久化历史恢复。
- 通过 `getWorkingDirectory()` 和 `setWorkingDirectory()` 管理工作目录。
- 通过 `run()` 发送文本或内容块。

```mermaid
flowchart TD
Start["开始"] --> Create["构造 DeepSeekHarness"]
Create --> StartRuntime["调用 start()"]
StartRuntime --> OpenSession["调用 session() 或 run()"]
OpenSession --> Route{"输入是提示还是命令"}
Route --> |提示| Prompt["session/prompt 或 session/query"]
Route --> |命令| Command["session/query 路由到原生命令"]
Prompt --> Events["订阅 session.event 和 session.status"]
Command --> CommandEvents["等待 session.query.completed 和命令生命周期"]
Events --> Result["聚合 RunResult"]
CommandEvents --> Result
Result --> Close["调用 close() 或 async using 释放资源"]
```

**图表来源**   
- [packages/sdk/client/src/api.ts:106-131](file://packages/sdk/client/src/api.ts#L106-L131)
- [packages/sdk/client/src/api.ts:264-307](file://packages/sdk/client/src/api.ts#L264-L307)

**章节来源**   
- [packages/sdk/client/src/api.ts:106-131](file://packages/sdk/client/src/api.ts#L106-L131)
- [packages/sdk/client/src/api.ts:240-253](file://packages/sdk/client/src/api.ts#L240-L253)
- [packages/sdk/client/src/api.ts:117-121](file://packages/sdk/client/src/api.ts#L117-L121)

### 工具调用与输入路由

`run()` 接受字符串或内容块数组。内部会通过 `queryInput()` 发送到 `session/query`，由运行时决定路由到提示还是原生命令。若返回命令执行，SDK 会持续订阅会话树通知，直到收到匹配的 `session.query.completed` 和命令生命周期事件。

```mermaid
flowchart TD
Input["run(input)"] --> Query["session/query"]
Query --> Kind{"返回 kind"}
Kind --> |prompt| Inbox["返回 messageId"]
Kind --> |command| Exec["返回 execution.commandId"]
Inbox --> WaitPrompt["等待 assistant/message 和 turn/end"]
Exec --> WaitCommand["等待 session.query.completed 和命令 done"]
WaitPrompt --> Collect["收集 events 和 notifications"]
WaitCommand --> Collect
Collect --> Output["返回 RunResult"]
```

**图表来源**   
- [packages/sdk/client/src/api.ts:264-307](file://packages/sdk/client/src/api.ts#L264-L307)
- [packages/sdk/client/src/client.ts:597-617](file://packages/sdk/client/src/client.ts#L597-L617)

**章节来源**   
- [packages/sdk/client/src/api.ts:264-307](file://packages/sdk/client/src/api.ts#L264-L307)
- [packages/sdk/client/src/client.ts:597-617](file://packages/sdk/client/src/client.ts#L597-L617)

### 事件订阅与会话树

`subscribeSessionTree(sessionId)` 会订阅根会话及其通过 `subagent.started` 发现的子会话。通知过滤逻辑会维护父子关系映射，避免误收其他会话的通知。

```mermaid
classDiagram
class HarnessClient {
+options
+start()
+initialize(params)
+prompt(sessionId, contentBlocks, options)
+resumeSession(sessionId, options)
+getWorkingDirectory(sessionId)
+setWorkingDirectory(sessionId, path)
+request(method, params, timeoutMs)
+subscribe(filter)
+subscribeSessionTree(sessionId)
+close()
}
class NotificationSubscription {
+next()
+tryNext()
+close()
}
class DeepSeekHarness {
+client
+start()
+session(sessionId)
+resumeSession(sessionId, options)
+run(input, options)
+close()
}
class HarnessSession {
+harness
+id
+getWorkingDirectory()
+setWorkingDirectory(path)
+run(input, options)
}
DeepSeekHarness --> HarnessClient : "拥有"
HarnessSession --> DeepSeekHarness : "引用"
HarnessClient --> NotificationSubscription : "创建"
```

**图表来源**   
- [packages/sdk/client/src/client.ts:192-578](file://packages/sdk/client/src/client.ts#L192-L578)
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

**章节来源**   
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)
- [packages/sdk/client/src/client.ts:518-545](file://packages/sdk/client/src/client.ts#L518-L545)

### 类型定义与接口设计

SDK 的类型分为三类：

1. **传输与协议类型**：来自 `@deepseek-ai/dsh-sdk-protocol`，包括请求、结果、通知、用户问题和内容块。
2. **客户端选项类型**：包括 `HarnessClientOptions`、`DeepSeekHarnessOptions`、`RunOptions`。
3. **结果类型**：包括 `RunResult`、`HarnessNotification`、`NotificationFilter`。

类型设计强调 wire 边界验证。例如，`validatedSessionEvent()` 会检查事件信封、助手消息内容和 `turn/end` 原因；`commandExecution()` 会校验命令结果结构；`queryInput()` 会校验路由结果。

**章节来源**   
- [packages/sdk/client/src/types.ts:1-92](file://packages/sdk/client/src/types.ts#L1-L92)
- [packages/sdk/client/src/api.ts:309-387](file://packages/sdk/client/src/api.ts#L309-L387)
- [packages/sdk/client/src/client.ts:637-656](file://packages/sdk/client/src/client.ts#L637-L656)

## 依赖关系分析

```mermaid
graph LR
Protocol["@deepseek-ai/dsh-sdk-protocol"] --> Client["@deepseek-ai/dsh-sdk-client"]
Brand["@deepseek-ai/dsh-brand"] --> Client
SessionTypes["@deepseek-ai/dsh-session/types"] --> Client
LLMTypes["@deepseek-ai/dsh-llm"] --> Types
Client --> Server["@deepseek-ai/dsh-sdk-jsonrpc-server"]
Server --> Cordis["@deepseek-ai/cordis"]
Server --> Protocol
```

**图表来源**   
- [packages/sdk/client/package.json:31-47](file://packages/sdk/client/package.json#L31-L47)
- [packages/sdk/protocol/src/index.ts:1-44](file://packages/sdk/protocol/src/index.ts#L1-L44)
- [packages/sdk/server/src/index.ts:12-18](file://packages/sdk/server/src/index.ts#L12-L18)

**章节来源**   
- [packages/sdk/client/package.json:1-48](file://packages/sdk/client/package.json#L1-L48)

## 性能与超时控制

SDK 的异步模型基于 Node.js 子进程、标准输入输出流和 JSON-RPC 传输。关键性能与超时点如下：

| 场景 | 机制 |
|---|---|
| 子进程启动 | `start()` 懒启动，重复调用不会重复 spawn。 |
| 握手超时 | `initializeTimeoutMs` 控制 `initialize` 等待。 |
| 请求超时 | `requestTimeoutMs` 控制每个 JSON-RPC 请求。 |
| 关闭流程 | `shutdownTimeoutMs`、`disposeEofGraceMs`、`disposeGraceMs` 共同决定优雅退出。 |
| 通知订阅 | 队列加等待者模式，避免阻塞读循环。 |
| 会话树过滤 | 维护父子关系映射，避免全量广播给无关订阅者。 |

建议：

- 对长轮询或长时间运行的模型任务设置合理的 `requestTimeoutMs`。
- 对批量调用使用独立 `DeepSeekHarness` 实例，避免共享未完成的握手或关闭状态。
- 使用 `subscribeSessionTree()` 而非全局 `subscribe()`，减少无关通知处理。
- 在 finally 块中关闭订阅，防止泄漏。

**章节来源**   
- [packages/sdk/client/src/client.ts:221-237](file://packages/sdk/client/src/client.ts#L221-L237)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)

## 错误处理与调试

SDK 定义了三种主要错误：

| 错误类型 | 触发条件 |
|---|---|
| `TransportClosedError` | 子进程退出、stdio 关闭、transport 关闭或客户端已关闭。 |
| `RequestTimeoutError` | 请求超过 `requestTimeoutMs`。 |
| `SdkProtocolError` | 服务端返回不符合协议的结果或缺少必需字段。 |

调试建议：

- 捕获 `TransportClosedError` 时检查 exit code 和 stderr tail。
- 捕获 `RequestTimeoutError` 时记录方法名、超时时间和运行时描述。
- 捕获 `SdkProtocolError` 时检查 `session/query`、`session/prompt`、`session/event`、`turn/end` 等 wire 数据。
- 使用 `onUserQuestion` 处理运行时主动询问，避免阻塞。
- 使用 `onNotification` 观察真实通知顺序，定位事件缺失或乱序。

**章节来源**   
- [packages/sdk/client/src/client.ts:46-73](file://packages/sdk/client/src/client.ts#L46-L73)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:571-577](file://packages/sdk/client/src/client.ts#L571-L577)
- [packages/sdk/client/src/api.ts:309-387](file://packages/sdk/client/src/api.ts#L309-L387)

## 与 Cordis 框架集成

SDK 客户端本身不注册 Cordis 服务。真正的集成发生在 dsh profile 加载的 `server` 插件中：

- 插件通过 `Context.root.fiber` 等待根生命周期。
- 插件在 `initialize` 前等待 Loader 就绪。
- 插件通过 `ctx.provide('sdkSessionActivation', { ready: true })` 暴露 SDK 激活标记。
- 插件通过 `ctx.effect()` 注册传输生命周期，确保 `shutdown` 后释放资源。
- 插件通过 `inject` 声明依赖 `agents` 和 `workingDirectory`。

因此，扩展 SDK 行为的方式是：

1. 通过 `patches` 注入自定义 Cordis 补丁。
2. 通过 `dshHome` 指向包含自定义插件的 Harness home。
3. 通过 `profile` 选择加载 SDK JSON-RPC 插件的 dsh profile。
4. 在服务端侧扩展 `apply(ctx, config)` 中的请求处理或副作用。

**章节来源**   
- [packages/sdk/server/src/index.ts:22-44](file://packages/sdk/server/src/index.ts#L22-L44)
- [packages/sdk/server/src/index.ts:52-115](file://packages/sdk/server/src/index.ts#L52-L115)

## 最佳实践

1. **始终关闭资源**  
   使用 `await harness.close()` 或 `await using harness`，避免子进程泄漏。

2. **区分提示与命令**  
   字符串输入会被包装为文本内容块；复杂输入应使用内容块数组。命令路由由运行时决定，不应假设一定是模型对话。

3. **订阅范围最小化**  
   优先使用 `subscribeSessionTree(sessionId)`，避免全局订阅带来的无关通知。

4. **合理设置超时**  
   对交互式任务允许较长超时；对健康检查或短请求设置严格超时。

5. **处理用户问题**  
   如果运行时可能发起 `user-question/ask`，必须提供 `onUserQuestion`，否则抛出协议错误。

6. **验证结果而非仅捕获异常**  
   `RunResult.finishReason`、`finalResponse`、`events` 和 `notifications` 都应参与业务判断。

7. **避免缓存失败握手后的 client**  
   `DeepSeekHarness.client` 在初始化失败后会替换为新实例，不应跨失败重试缓存旧引用。

8. **在 finally 中关闭订阅**  
   即使 `run()` 抛出，也要确保 `subscription.close()` 被调用。

**章节来源**   
- [packages/sdk/client/src/api.ts:71-98](file://packages/sdk/client/src/api.ts#L71-L98)
- [packages/sdk/client/src/api.ts:264-307](file://packages/sdk/client/src/api.ts#L264-L307)
- [packages/sdk/client/src/client.ts:221-237](file://packages/sdk/client/src/client.ts#L221-L237)
- [packages/sdk/client/src/client.ts:322-330](file://packages/sdk/client/src/client.ts#L322-L330)

## 故障排查

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| `TransportClosedError` | 子进程退出、spawn 失败、stdin/stdout 关闭 | 检查 exit code、spawn error、stderr tail。 |
| `RequestTimeoutError` | 请求长时间无响应 | 检查 `requestTimeoutMs`、服务端负载、网络或 I/O 阻塞。 |
| `SdkProtocolError` | 服务端返回非法结构 | 检查 `session/query`、`session/prompt`、`session.event`、`turn/end`。 |
| 通知丢失 | 订阅过早关闭或未使用 `subscribeSessionTree` | 确认订阅生命周期覆盖整个 `run()`。 |
| 用户问题卡住 | 未提供 `onUserQuestion` | 提供回调并监听 `signal`。 |
| 子进程残留 | 未调用 `close()` 或 `async using` | 确保 finally 或资源释放块执行。 |

**章节来源**   
- [packages/sdk/client/src/client.ts:46-73](file://packages/sdk/client/src/client.ts#L46-L73)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:571-577](file://packages/sdk/client/src/client.ts#L571-L577)

## 结论

DeepSeek Harness TypeScript SDK 以清晰的三层结构提供了稳定、可测试、可超时的子进程驱动能力。高层 API 适合快速构建智能体会话和输入路由；低层客户端适合需要精细控制传输、订阅和请求生命周期的场景；协议与服务端插件则保证了 wire 边界和 Cordis 集成的可扩展性。

在实际工程中，应重点关注：

- 明确的会话生命周期管理。
- 最小化且安全的订阅范围。
- 合理的超时与关闭策略。
- 对 wire 数据的类型校验和错误分类。
- 通过 Cordis 补丁和 profile 进行服务端扩展。