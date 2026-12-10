# SDK 接口

<cite>
**本文档引用的文件**   
- [packages/sdk/client/src/index.ts](file://packages/sdk/client/src/index.ts)
- [packages/sdk/client/src/types.ts](file://packages/sdk/client/src/types.ts)
- [packages/sdk/client/src/api.ts](file://packages/sdk/client/src/api.ts)
- [packages/sdk/client/src/client.ts](file://packages/sdk/client/src/client.ts)
- [packages/sdk/protocol/src/types.ts](file://packages/sdk/protocol/src/types.ts)
- [python/sdk/src/deepseek_harness/__init__.py](file://python/sdk/src/deepseek_harness/__init__.py)
- [python/sdk/src/deepseek_harness/api.py](file://python/sdk/src/deepseek_harness/api.py)
- [python/sdk/src/deepseek_harness/client.py](file://python/sdk/src/deepseek_harness/client.py)
- [python/sdk/examples/minimal.py](file://python/sdk/examples/minimal.py)
- [packages/sdk/client/README.md](file://packages/sdk/client/README.md)
- [python/sdk/README.md](file://python/sdk/README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时](#性能与超时)
8. [错误处理与调试](#错误处理与调试)
9. [最佳实践与常见问题](#最佳实践与常见问题)
10. [结论](#结论)

## 简介
本文件为 DeepSeek Harness 的 SDK 接口文档，覆盖 TypeScript SDK 与 Python SDK 的 API 设计、类型定义、使用方式与集成指南。重点说明智能体创建、会话管理、工具调用（原生命令）的核心接口，解释事件订阅、错误处理和异步操作的最佳实践，并提供调试技巧、性能优化建议与常见问题解决方案。

SDK 通过子进程启动 dsh 运行时，基于标准输入输出的 JSON-RPC 协议驱动智能体轮次。TypeScript SDK 提供高层运行 API 与低层协议客户端；Python SDK 提供对等的同步 API，二者共享同一运行时协议。

## 项目结构
- packages/sdk：包含 TypeScript SDK 的三个包
  - client：面向调用者的高层 API 与底层 JSON-RPC 客户端
  - protocol：JSON-RPC 方法、参数与通知的类型契约
  - server：运行时侧服务插件（供参考）
- python/sdk：Python SDK 源码、示例与测试
  - src/deepseek_harness：Python 侧 API、客户端与模型定义
  - examples：最小可用示例与进阶用法

```mermaid
graph TB
subgraph "TypeScript SDK"
TIndex["client/src/index.ts"]
TApi["client/src/api.ts"]
TClient["client/src/client.ts"]
TTypes["client/src/types.ts"]
TProto["protocol/src/types.ts"]
end
subgraph "Python SDK"
PInit["deepseek_harness/__init__.py"]
PApi["deepseek_harness/api.py"]
PClient["deepseek_harness/client.py"]
end
subgraph "运行时"
DSH["dsh --profile sdk"]
end
TIndex --> TApi
TIndex --> TClient
TApi --> TClient
TClient --> TProto
PInit --> PApi
PApi --> PClient
TClient ---|JSON-RPC| DSH
PClient ---|JSON-RPC| DSH
```

**图表来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/client/src/api.ts:1-388](file://packages/sdk/client/src/api.ts#L1-L388)
- [packages/sdk/client/src/client.ts:1-671](file://packages/sdk/client/src/client.ts#L1-L671)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [python/sdk/src/deepseek_harness/client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)

**章节来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)

## 核心组件
- TypeScript
  - DeepSeekHarness：高层运行入口，负责启动运行时、初始化握手、会话管理与 run() 编排
  - HarnessSession：会话句柄，封装工作目录与 run() 编排
  - HarnessClient：底层 JSON-RPC 客户端，负责子进程生命周期、请求/通知、超时与错误
  - 类型：DeepSeekHarnessOptions、RunResult、Notification 等
- Python
  - DeepSeekHarness / Session：与 TS 对应的高层 API
  - HarnessClient / HarnessConfig：底层 JSON-RPC 客户端与配置
  - 模型：InitializeResponse、Notification、CommandExecution 等

关键能力
- 智能体创建：通过 provider/model 在 initialize 时确定路由
- 会话管理：session()/start_session()、resumeSession()、工作目录读写
- 工具调用：run() 支持文本与内容块，自动路由到原生命令或普通提示
- 事件订阅：subscribe()/subscribeSessionTree() 与 on_notification
- 用户问题：onUserQuestion/on_user_question 回调
- 审批请求：approvalRequests + onRequest/next_request/respond

**章节来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/types.ts:23-92](file://packages/sdk/client/src/types.ts#L23-L92)
- [packages/sdk/client/src/client.ts:192-348](file://packages/sdk/client/src/client.ts#L192-L348)
- [python/sdk/src/deepseek_harness/api.py:13-200](file://python/sdk/src/deepseek_harness/api.py#L13-L200)
- [python/sdk/src/deepseek_harness/client.py:28-203](file://python/sdk/src/deepseek_harness/client.py#L28-L203)

## 架构总览
TS 与 Python SDK 均通过子进程启动 dsh 运行时，采用 JSON-RPC over stdio 通信。TS 侧提供两层抽象：高层 DeepSeekHarness/HarnessSession 与底层 HarnessClient；Python 侧提供对等的同步 API。

```mermaid
sequenceDiagram
participant App as "应用"
participant TS as "DeepSeekHarness(HS)"
participant HC as "HarnessClient(TS)"
participant Proto as "协议类型"
participant RT as "dsh --profile sdk"
App->>TS : new DeepSeekHarness(options)
App->>TS : start()
TS->>HC : start()
TS->>HC : initialize({cwd, provider, model, ...})
HC->>RT : JSON-RPC initialize
RT-->>HC : InitializeResult
HC-->>TS : InitializeResult
App->>TS : run(input, options?)
TS->>HC : queryInput(sessionId, blocks, timeZone?)
HC->>RT : session/query
RT-->>HC : prompt receipt or command execution
HC-->>TS : SessionQueryResult
loop 订阅会话树通知
RT-->>HC : session.event / session.status / ...
HC-->>TS : Notification
TS-->>App : onNotification(notification)
end
TS-->>App : RunResult
```

**图表来源**
- [packages/sdk/client/src/api.ts:129-131](file://packages/sdk/client/src/api.ts#L129-L131)
- [packages/sdk/client/src/client.ts:337-348](file://packages/sdk/client/src/client.ts#L337-L348)
- [packages/sdk/client/src/client.ts:597-617](file://packages/sdk/client/src/client.ts#L597-L617)
- [packages/sdk/protocol/src/types.ts:18-33](file://packages/sdk/protocol/src/types.ts#L18-L33)
- [packages/sdk/protocol/src/types.ts:215-225](file://packages/sdk/protocol/src/types.ts#L215-L225)

## 详细组件分析

### TypeScript SDK：DeepSeekHarness 与 HarnessSession
- DeepSeekHarness
  - 构造：接受 DeepSeekHarnessOptions（provider/model/reasoningEffort/maxTokens/approvalRequests 等）
  - start()：惰性启动子进程并执行 initialize 握手；失败时清理并重试新实例
  - session(id?)：返回 HarnessSession 句柄
  - resumeSession(id, options)：恢复持久化会话
  - run(input, options)：委托给 session().run()
  - close()/asyncDispose：幂等关闭，回收子进程
- HarnessSession
  - getWorkingDirectory()/setWorkingDirectory(path)：读取/设置有效工作目录
  - run(input, options)：统一路由普通提示与原生命令，收集事件与通知，返回 RunResult

```mermaid
classDiagram
class DeepSeekHarness {
+constructor(options)
+start() Promise~void~
+session(id?) HarnessSession
+resumeSession(id, options) Promise~HarnessSession~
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
DeepSeekHarness --> HarnessSession : "创建/持有"
```

**图表来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

**章节来源**
- [packages/sdk/client/src/api.ts:22-150](file://packages/sdk/client/src/api.ts#L22-L150)
- [packages/sdk/client/src/api.ts:229-307](file://packages/sdk/client/src/api.ts#L229-L307)

### TypeScript SDK：HarnessClient 与协议
- 子进程管理：spawn、stdio 管道、stderr 尾行保留、退出码记录
- 请求/响应：request(method, params?, timeoutMs?)，带超时与异常分类
- 通知订阅：subscribe(filter)/subscribeSessionTree(sessionId)，支持 next()/tryNext()/close()
- 用户问题：onUserQuestion 回调，支持取消信号
- 审批请求：onRequest(handler) 接收 approval/request
- 错误类型：TransportClosedError、RequestTimeoutError、SdkProtocolError

```mermaid
flowchart TD
Start(["开始"]) --> Spawn["启动子进程<br/>绑定 stdout/stdin/stderr"]
Spawn --> Transport["建立 JSON-RPC 传输"]
Transport --> Init["initialize 握手"]
Init --> Ready{"就绪?"}
Ready --> |否| Fail["抛出 SdkProtocolError/TransportClosedError"]
Ready --> |是| Loop["循环处理请求/通知"]
Loop --> Req["request(method,params,timeout)"]
Loop --> Sub["subscribe/subscribeSessionTree"]
Loop --> UQ["user-question/ask 回调"]
Req --> Resp["返回结果或超时/协议错误"]
Sub --> Notif["推送通知到订阅者"]
UQ --> Answer["返回答案或取消"]
Loop --> Close["close(): shutdown + EOF/SIGTERM/SIGKILL"]
Close --> End(["结束"])
```

**图表来源**
- [packages/sdk/client/src/client.ts:192-348](file://packages/sdk/client/src/client.ts#L192-L348)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)

**章节来源**
- [packages/sdk/client/src/client.ts:192-348](file://packages/sdk/client/src/client.ts#L192-L348)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:456-486](file://packages/sdk/client/src/client.ts#L456-L486)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)

### Python SDK：DeepSeekHarness 与 Session
- DeepSeekHarness
  - 构造：DeepSeekHarnessConfig（provider/model/reasoning_effort/max_tokens/cwd/runtime_cwd/dsh_home/env/...）
  - start()/close()：惰性启动与幂等关闭
  - start_session()/resume_session()：会话句柄与恢复
  - run(input, session_id, on_notification, time_zone)：委托给 Session.run()
- Session
  - get_working_directory()/set_working_directory(path)
  - run(input, on_notification, time_zone)：统一路由与活动区间收集

```mermaid
classDiagram
class DeepSeekHarness {
+__init__(config=None, **kwargs)
+start() None
+close() None
+start_session(session_id=None) Session
+resume_session(session_id, options=None) Session
+run(input, session_id=None, on_notification=None, time_zone=None) RunResult
}
class Session {
+harness : DeepSeekHarness
+id : string
+get_working_directory() string
+set_working_directory(path) string
+run(input, on_notification=None, time_zone=None) RunResult
}
DeepSeekHarness --> Session : "创建/持有"
```

**图表来源**
- [python/sdk/src/deepseek_harness/api.py:13-200](file://python/sdk/src/deepseek_harness/api.py#L13-L200)
- [python/sdk/src/deepseek_harness/api.py:202-280](file://python/sdk/src/deepseek_harness/api.py#L202-L280)

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:13-200](file://python/sdk/src/deepseek_harness/api.py#L13-L200)
- [python/sdk/src/deepseek_harness/api.py:202-280](file://python/sdk/src/deepseek_harness/api.py#L202-L280)

### Python SDK：HarnessClient 与通知/请求
- HarnessConfig：dsh_bin/profile/patches/dsh_home/cwd/env/超时/on_user_question
- HarnessClient
  - start()/close()：子进程生命周期与优雅关闭
  - initialize(...): 握手，支持 approval_requests 与 userQuestions 能力
  - session_prompt()/resume_session()/get/set working directory
  - request()/notify()/next_notification()/subscribe_notifications()/subscribe_session_notifications()
  - next_request()/respond()/respond_error()：审批/额外请求处理
  - 用户问题：on_user_question 回调，线程安全，支持取消 Event
- 通知订阅：NotificationSubscription.next(timeout_seconds=...)

```mermaid
sequenceDiagram
participant Py as "Python 应用"
participant HC as "HarnessClient(Python)"
participant RT as "dsh --profile sdk"
Py->>HC : start()
Py->>HC : initialize(cwd, provider, model, ...)
HC->>RT : JSON-RPC initialize
RT-->>HC : InitializeResponse
Py->>HC : subscribe_session_notifications(session_id)
Py->>HC : _query(session_id, input, time_zone?)
HC->>RT : session/query
RT-->>HC : prompt receipt or command execution
loop 通知流
RT-->>HC : session.event / session.status / ...
HC-->>Py : on_notification(notification)
end
HC-->>Py : RunResult
```

**图表来源**
- [python/sdk/src/deepseek_harness/client.py:154-203](file://python/sdk/src/deepseek_harness/client.py#L154-L203)
- [python/sdk/src/deepseek_harness/client.py:247-279](file://python/sdk/src/deepseek_harness/client.py#L247-L279)
- [python/sdk/src/deepseek_harness/client.py:316-329](file://python/sdk/src/deepseek_harness/client.py#L316-L329)
- [python/sdk/src/deepseek_harness/client.py:535-583](file://python/sdk/src/deepseek_harness/client.py#L535-L583)

**章节来源**
- [python/sdk/src/deepseek_harness/client.py:28-203](file://python/sdk/src/deepseek_harness/client.py#L28-L203)
- [python/sdk/src/deepseek_harness/client.py:247-279](file://python/sdk/src/deepseek_harness/client.py#L247-L279)
- [python/sdk/src/deepseek_harness/client.py:316-329](file://python/sdk/src/deepseek_harness/client.py#L316-L329)
- [python/sdk/src/deepseek_harness/client.py:535-583](file://python/sdk/src/deepseek_harness/client.py#L535-L583)

### 协议类型与消息
- 握手：InitializeParams/InitializeResult
- 会话：session/prompt、session/query、session/resume、session/wait
- 工作目录：session/working-directory/get/set
- 通知：session.event、session.status、session.query.completed、subagent.started/finished、user-question.cancelled
- 客户端请求：approval/request（需显式启用）

```mermaid
erDiagram
INITIALIZE_PARAMS {
string cwd
boolean approvalRequests
string provider
string model
string reasoningEffort
number maxTokens
object capabilities
}
SESSION_PROMPT_PARAMS {
string sessionId
array contentBlocks
string timeZone
}
SESSION_QUERY_PARAMS {
string sessionId
array contentBlocks
string timeZone
}
SESSION_RESUME_PARAMS {
string sessionId
string permissionMode
}
SESSION_WORKING_DIRECTORY_PARAMS {
string sessionId
}
SESSION_WORKING_DIRECTORY_SET_PARAMS {
string sessionId
string path
}
NOTIFICATION_MAP {
string method
object params
}
CLIENT_REQUEST_MAP {
string method
object params
}
```

**图表来源**
- [packages/sdk/protocol/src/types.ts:18-33](file://packages/sdk/protocol/src/types.ts#L18-L33)
- [packages/sdk/protocol/src/types.ts:70-128](file://packages/sdk/protocol/src/types.ts#L70-L128)
- [packages/sdk/protocol/src/types.ts:136-152](file://packages/sdk/protocol/src/types.ts#L136-L152)
- [packages/sdk/protocol/src/types.ts:199-225](file://packages/sdk/protocol/src/types.ts#L199-L225)
- [packages/sdk/protocol/src/types.ts:227-249](file://packages/sdk/protocol/src/types.ts#L227-L249)

**章节来源**
- [packages/sdk/protocol/src/types.ts:18-33](file://packages/sdk/protocol/src/types.ts#L18-L33)
- [packages/sdk/protocol/src/types.ts:70-128](file://packages/sdk/protocol/src/types.ts#L70-L128)
- [packages/sdk/protocol/src/types.ts:136-152](file://packages/sdk/protocol/src/types.ts#L136-L152)
- [packages/sdk/protocol/src/types.ts:199-225](file://packages/sdk/protocol/src/types.ts#L199-L225)
- [packages/sdk/protocol/src/types.ts:227-249](file://packages/sdk/protocol/src/types.ts#L227-L249)

## 依赖关系分析
- TypeScript SDK
  - index.ts 暴露高层 API 与类型
  - api.ts 实现 DeepSeekHarness/HarnessSession 与 run 编排
  - client.ts 实现 HarnessClient 与 JSON-RPC 传输、订阅、错误
  - types.ts 定义选项、通知与结果类型
  - protocol/types.ts 定义跨语言协议契约
- Python SDK
  - __init__.py 聚合导出
  - api.py 实现 DeepSeekHarness/Session 与 run 编排
  - client.py 实现 HarnessClient/HarnessConfig 与通知/请求/用户问题
  - models.py 定义数据模型（如 CommandExecution、Notification 等）

```mermaid
graph LR
TIdx["TS index.ts"] --> TApi["TS api.ts"]
TIdx --> TClient["TS client.ts"]
TApi --> TClient
TClient --> TProto["protocol/types.ts"]
PInit["Python __init__.py"] --> PApi["Python api.py"]
PApi --> PClient["Python client.py"]
```

**图表来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [packages/sdk/client/src/api.ts:1-388](file://packages/sdk/client/src/api.ts#L1-L388)
- [packages/sdk/client/src/client.ts:1-671](file://packages/sdk/client/src/client.ts#L1-L671)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [python/sdk/src/deepseek_harness/client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)

**章节来源**
- [packages/sdk/client/src/index.ts:1-35](file://packages/sdk/client/src/index.ts#L1-L35)
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)

## 性能与超时
- 子进程启动与握手
  - TS：initializeTimeoutMs 默认 10s；Python：initialize_timeout_seconds 默认 30s
  - 握手失败会清理并可能重试新实例（TS），或抛出诊断信息（Python）
- 请求超时
  - TS：requestTimeoutMs 可设为 undefined 表示无限等待；超时抛出 RequestTimeoutError
  - Python：request_timeout_seconds 控制协议响应等待；超时抛出 TimeoutError 并附带诊断
- 关闭与回收
  - TS：shutdownTimeoutMs 默认 1000ms；disposeEofGraceMs/disposeGraceMs 控制 EOF→SIGTERM→SIGKILL 阶梯
  - Python：shutdown_timeout_seconds 控制 shutdown 与 terminate/kill 窗口
- 事件订阅
  - TS：subscribeSessionTree 按会话树过滤；next()/tryNext() 非阻塞/阻塞混合
  - Python：NotificationSubscription.next(timeout_seconds=...) 仅限制本地等待

优化建议
- 合理设置 requestTimeoutMs/request_timeout_seconds，避免长时间挂起
- 复用 DeepSeekHarness/DeepSeekHarness 实例以减少子进程开销
- 使用 onNotification/on_notification 增量消费事件，避免阻塞主流程
- 图片输入尽量使用 base64 编码块，减少附件上传复杂度

**章节来源**
- [packages/sdk/client/src/types.ts:23-55](file://packages/sdk/client/src/types.ts#L23-L55)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [packages/sdk/client/src/client.ts:494-516](file://packages/sdk/client/src/client.ts#L494-L516)
- [python/sdk/src/deepseek_harness/client.py:154-203](file://python/sdk/src/deepseek_harness/client.py#L154-L203)
- [python/sdk/src/deepseek_harness/client.py:352-420](file://python/sdk/src/deepseek_harness/client.py#L352-L420)

## 错误处理与调试
- 错误分类
  - TS：JsonRpcResponseError（协议错误）、RequestTimeoutError（超时）、SdkProtocolError（协议违规）、TransportClosedError（运行时已退出）
  - Python：JsonRpcError、SdkProtocolError、TransportClosedError
- 诊断信息
  - TS：TransportClosedError 携带退出码与 stderr 尾行
  - Python：日志 deepseek_harness.runtime 输出每行 stderr，便于定位
- 调试技巧
  - 启用 approvalRequests 并在 TS 中安装 onRequest，或在 Python 中使用 next_request/respond 观察审批流
  - 使用 onNotification/on_notification 打印事件顺序，确认 idle 终止条件
  - 检查 initialize 返回值中的 serverInfo.name/version，确保协议一致

**章节来源**
- [packages/sdk/client/src/client.ts:46-73](file://packages/sdk/client/src/client.ts#L46-L73)
- [packages/sdk/client/src/client.ts:414-447](file://packages/sdk/client/src/client.ts#L414-L447)
- [python/sdk/src/deepseek_harness/client.py:585-608](file://python/sdk/src/deepseek_harness/client.py#L585-L608)
- [python/sdk/README.md:51-54](file://python/sdk/README.md#L51-L54)

## 最佳实践与常见问题
- 智能体创建
  - 在 initialize 中指定 provider/model，必要时传入 reasoningEffort 与 maxTokens
  - TS：brandString<ReasoningEffortId>('max') 用于类型安全
- 会话管理
  - 使用 session()/start_session() 获取句柄；需要持久化时使用 resumeSession()/resume_session()
  - 工作目录：优先使用 get/setWorkingDirectory，相对路径基于会话当前目录
- 工具调用
  - run() 自动路由原生命令与普通提示；图片以内容块形式提交
  - 状态-only 命令返回 native result text；模型任务等待其完成
- 事件订阅
  - TS：subscribeSessionTree(sessionId) 过滤会话树；Python：subscribe_session_notifications(session_id)
  - onNotification/on_notification 在 wire 顺序下观察重叠工作
- 用户问题与审批
  - TS：onUserQuestion 回调，支持 AbortSignal；Python：on_user_question 回调，支持 threading.Event
  - TS：approvalRequests + onRequest；Python：approval_requests=True + next_request/respond
- 常见问题
  - 无运行时取消：超时不会停止服务端工作，需关闭 harness 才能终止
  - 并发调用：concurrent runs 观察真实事件流，不独占模型响应
  - 回调资源：务必释放回调持有的外部资源，遵循取消信号

**章节来源**
- [packages/sdk/client/README.md:30-125](file://packages/sdk/client/README.md#L30-L125)
- [python/sdk/README.md:51-159](file://python/sdk/README.md#L51-L159)
- [python/sdk/examples/minimal.py:13-51](file://python/sdk/examples/minimal.py#L13-L51)

## 结论
DeepSeek Harness 的 TypeScript 与 Python SDK 通过统一的 JSON-RPC 协议驱动 dsh 运行时，提供一致的会话管理、事件订阅与工具调用体验。建议在应用中复用 SDK 实例、合理设置超时、使用事件订阅进行增量处理，并通过用户问题与审批机制增强交互性。遇到异常时，结合错误类型与诊断信息快速定位问题。