# Python SDK

<cite>
**本文引用的文件**   
- [README.md](file://python/README.md)
- [sdk/README.md](file://python/sdk/README.md)
- [pyproject.toml](file://python/sdk/pyproject.toml)
- [__init__.py](file://python/sdk/src/deepseek_harness/__init__.py)
- [api.py](file://python/sdk/src/deepseek_harness/api.py)
- [client.py](file://python/sdk/src/deepseek_harness/client.py)
- [models.py](file://python/sdk/src/deepseek_harness/models.py)
- [errors.py](file://python/sdk/src/deepseek_harness/errors.py)
- [minimal.py](file://python/sdk/examples/minimal.py)
- [manage_plugins.py](file://python/sdk/examples/manage_plugins.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时](#性能与超时)
8. [故障排查](#故障排查)
9. [结论](#结论)
10. [附录：示例与最佳实践](#附录示例与最佳实践)

## 简介
DeepSeek Harness Python SDK 通过子进程启动绑定的 `dsh` CLI，使用标准输入输出的行式 JSON-RPC 与运行时通信。SDK 提供高层会话 API（`DeepSeekHarness`、`Session`）和底层客户端（`HarnessClient`），支持文本与内容块输入、命令路由、会话恢复、通知订阅、用户问题回调、审批请求处理、工作目录管理，以及 Office 离线转换等可选能力。安装 `deepseek-harness-sdk` 时会自动安装同版本运行时二进制包，无需宿主系统 Node.js；如需 Office 功能，需显式下载对应资源。

**章节来源**
- [README.md:1-21](file://python/README.md#L1-L21)
- [sdk/README.md:1-159](file://python/sdk/README.md#L1-L159)

## 项目结构
Python SDK 位于 `python/sdk`，模块以 `deepseek_harness` 暴露公共 API，并通过 `pyproject.toml` 声明构建与依赖。运行时由 `deepseek-harness-runtime-bin` 提供，SDK 在启动时解析并调用该可执行文件。

```mermaid
graph TB
A["应用代码"] --> B["deepseek_harness<br/>高层 API"]
B --> C["HarnessClient<br/>JSON-RPC 客户端"]
C --> D["dsh --profile sdk<br/>子进程运行时"]
B --> E["models.py<br/>数据模型"]
B --> F["errors.py<br/>异常类型"]
G["pyproject.toml<br/>构建与依赖"] --> B
H["examples/*<br/>示例脚本"] --> B
```

**图表来源**
- [__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)
- [api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)
- [models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)
- [errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)
- [pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)

**章节来源**
- [pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)
- [__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)

## 核心组件
- `DeepSeekHarness`：高层入口，负责懒启动运行时、初始化配置、创建或恢复会话，并提供 `run()` 完成一次输入到空闲的完整流程。
- `Session`：会话对象，封装 `run()`、工作目录查询与设置、以及与根会话的通知收集。
- `RunResult`：单次运行的结果，包含会话 ID、最终响应文本、结束原因、根事件与 Session 树通知。
- `HarnessClient`：同步 JSON-RPC 客户端，负责子进程生命周期、消息读写、通知订阅、用户问题回调、审批请求队列与超时控制。
- `NotificationSubscription`：通知订阅句柄，支持带超时的 `next()` 与批量 `drain()`。
- 数据模型：`InitializeResponse`、`CommandExecution`、`ApprovalRequestParams`、`UserQuestionRequest/Answer` 等。
- 异常体系：`TransportClosedError`、`SdkProtocolError`、`JsonRpcError`。

**章节来源**
- [api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)
- [models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)
- [errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)

## 架构总览
SDK 采用“进程外运行时 + 同步 JSON-RPC”的架构。应用通过 `DeepSeekHarness` 启动 `dsh --profile sdk`，随后所有会话与工具调用均通过标准输入输出上的 JSON-RPC 进行。通知流用于回传事件、状态变更与子代理生命周期；用户问题与审批请求通过独立回调或请求队列处理。

```mermaid
sequenceDiagram
participant App as "应用"
participant Harness as "DeepSeekHarness"
participant Client as "HarnessClient"
participant Runtime as "dsh --profile sdk"
App->>Harness : 构造并进入上下文
Harness->>Client : start()
Client->>Runtime : 启动子进程
Harness->>Client : initialize(cwd, provider, model, ...)
Client->>Runtime : JSON-RPC initialize
Runtime-->>Client : InitializeResponse
App->>Harness : run(input, session_id)
Harness->>Client : _query(session_id, input)
Client->>Runtime : session/query 或 session/prompt
Runtime-->>Client : messageId 或 CommandExecution
Client-->>Harness : 回执
loop 等待完成
Client->>Client : 订阅通知并 drain()
Runtime-->>Client : session.event / session.status
Client-->>Harness : 通知与事件
end
Harness-->>App : RunResult
```

**图表来源**
- [api.py:190-279](file://python/sdk/src/deepseek_harness/api.py#L190-L279)
- [client.py:154-228](file://python/sdk/src/deepseek_harness/client.py#L154-L228)
- [client.py:352-420](file://python/sdk/src/deepseek_harness/client.py#L352-L420)

## 详细组件分析

### DeepSeekHarness 与 Session
- 懒启动：首次调用 `start()` 才拉起运行时并完成 `initialize`。
- 会话管理：`start_session()` 创建新会话；`resume_session()` 恢复持久化历史并可覆盖权限预设。
- 运行输入：`run()` 委托给 `Session.run()`，内部自动订阅 Session 树通知，直到收到空闲状态或命令完成。
- 工作目录：`Session.get_working_directory()` 与 `set_working_directory(path)` 返回绝对路径，相对路径基于当前会话目录解析。

```mermaid
classDiagram
class DeepSeekHarness {
+start()
+close()
+start_session(id)
+resume_session(id, options)
+run(input, session_id, on_notification, time_zone)
-_client
-_initialized
}
class Session {
+id
+get_working_directory()
+set_working_directory(path)
+run(input, on_notification, time_zone)
-harness
}
class RunResult {
+session_id
+final_response
+finish_reason
+events
+notifications
}
DeepSeekHarness --> Session : "创建/恢复"
Session --> RunResult : "返回"
```

**图表来源**
- [api.py:102-279](file://python/sdk/src/deepseek_harness/api.py#L102-L279)

**章节来源**
- [api.py:102-279](file://python/sdk/src/deepseek_harness/api.py#L102-L279)

### HarnessClient：JSON-RPC 客户端
- 子进程管理：`start()` 启动 `dsh`，`close()` 发送 `shutdown` 并按策略终止。
- 初始化：`initialize()` 携带 cwd、provider、model、reasoning_effort、max_tokens、approval_requests 与 userQuestions 能力。
- 会话提示：`session_prompt()` 直接入队消息并返回 messageId；`resume_session()` 恢复历史并可替换权限预设。
- 请求循环：`request()`/`_request_raw()` 维护响应等待队列、通知订阅与超时；失败时附带运行时诊断信息。
- 通知订阅：`subscribe_notifications()` 与 `subscribe_session_notifications()` 支持过滤与超时读取。
- 用户问题：`on_user_question` 回调在独立线程中处理，支持取消事件。
- 审批请求：`next_request()` 阻塞获取请求，`respond()`/`respond_error()` 返回决策。

```mermaid
flowchart TD
Start(["开始"]) --> Init["initialize()"]
Init --> Prompt["session_prompt()/session/query"]
Prompt --> Wait{"等待响应或通知"}
Wait --> |通知| Drain["drain(on_notification)"]
Wait --> |响应| Validate["校验并返回"]
Drain --> Wait
Validate --> End(["结束"])
```

**图表来源**
- [client.py:154-228](file://python/sdk/src/deepseek_harness/client.py#L154-L228)
- [client.py:352-420](file://python/sdk/src/deepseek_harness/client.py#L352-L420)
- [client.py:434-518](file://python/sdk/src/deepseek_harness/client.py#L434-L518)

**章节来源**
- [client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)

### 数据模型与错误
- 模型：`InitializeResponse`、`CommandExecution`、`ApprovalRequestParams`、`UserQuestionRequest/Answer`、`Notification`、`IncomingRequest` 等。
- 错误：`TransportClosedError`（传输关闭）、`SdkProtocolError`（协议不匹配）、`JsonRpcError`（JSON-RPC 错误码）。

```mermaid
classDiagram
class InitializeResponse {
+serverInfo
}
class CommandExecution {
+commandId
+result
}
class ApprovalRequestParams {
+sessionId
+toolName
+callId
+reason
}
class UserQuestionRequest {
+requestId
+sessionId
+questions
}
class Notification {
+method
+payload
}
class IncomingRequest {
+id
+method
+payload
}
```

**图表来源**
- [models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)

**章节来源**
- [models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)
- [errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)

### 事件处理与通知
- 通知订阅：`subscribe_session_notifications(session_id)` 自动过滤根会话及其已知子代理。
- 通知读取：`NotificationSubscription.next(timeout_seconds=...)` 支持本地超时；`drain()` 批量消费。
- 事件边界：`Session.run()` 从收件箱回执到下一次空闲，收集根事件与 Session 树通知；命令模式等待 `command/run` 与 `command/done` 配对。

```mermaid
sequenceDiagram
participant S as "Session"
participant C as "HarnessClient"
participant R as "Runtime"
S->>C : subscribe_session_notifications(id)
C->>R : 订阅通知
loop 活动周期
R-->>C : session.event / subagent.started
C-->>S : 通知
S->>S : 记录事件与通知
end
R-->>C : session.status=idle
C-->>S : 停止等待
S-->>S : 组装 RunResult
```

**图表来源**
- [api.py:217-279](file://python/sdk/src/deepseek_harness/api.py#L217-L279)
- [client.py:316-329](file://python/sdk/src/deepseek_harness/client.py#L316-L329)
- [client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

**章节来源**
- [api.py:217-279](file://python/sdk/src/deepseek_harness/api.py#L217-L279)
- [client.py:316-329](file://python/sdk/src/deepseek_harness/client.py#L316-L329)
- [client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

### 会话管理与恢复
- 新建会话：`start_session()` 仅打开惰性句柄，不触发恢复。
- 恢复会话：`resume_session()` 恢复持久化历史，可选择覆盖权限预设；缺失、不可读、不兼容或被占用会抛出异常。
- 工作目录：`get_working_directory()` 与 `set_working_directory(path)` 返回绝对路径，相对路径基于会话当前目录解析。

**章节来源**
- [api.py:175-188](file://python/sdk/src/deepseek_harness/api.py#L175-L188)
- [api.py:207-216](file://python/sdk/src/deepseek_harness/api.py#L207-L216)
- [client.py:230-245](file://python/sdk/src/deepseek_harness/client.py#L230-L245)
- [client.py:263-279](file://python/sdk/src/deepseek_harness/client.py#L263-L279)

### 工具注册与命令路由
- 命令路由：字符串输入的首个文本块会被原生命令识别；内容块数组同样走命令路由。
- 命令结果：`session/query` 返回 `CommandExecution`，包含 `commandId` 与成功/失败结果；`Session.run()` 等待匹配的 `command/run` 与 `command/done`。
- 插件与补丁：可通过 `dsh plugin` 安装外部插件，或通过 `patches` 传入 patch 文件覆盖 profile 层。

**章节来源**
- [sdk/README.md:65-87](file://python/sdk/README.md#L65-L87)
- [sdk/README.md:111-138](file://python/sdk/README.md#L111-L138)
- [client.py:247-261](file://python/sdk/src/deepseek_harness/client.py#L247-L261)
- [api.py:217-279](file://python/sdk/src/deepseek_harness/api.py#L217-L279)

### 异步编程模式
- 同步优先：SDK 默认提供同步 API；通知与用户问题回调在独立线程中处理。
- 并发处理审批：示例使用线程池同时运行 `harness.run()` 与 `harness.client.next_request()`，并在完成后关闭 harness。
- 超时与取消：`NotificationSubscription.next()` 支持本地超时；用户问题回调接收取消事件，关闭客户端时会向待处理回调发出信号。

**章节来源**
- [manage_plugins.py:1-56](file://python/sdk/examples/manage_plugins.py#L1-L56)
- [client.py:535-584](file://python/sdk/src/deepseek_harness/client.py#L535-L584)
- [client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

### 错误处理与调试
- 日志：运行时 stderr 逐行写入 Python 日志器 `deepseek_harness.runtime`，便于定位崩溃堆栈。
- 诊断：传输关闭与超时会在异常中附加退出码与 stderr 尾部。
- 常见错误：`SdkProtocolError`（协议不匹配）、`JsonRpcError`（JSON-RPC 错误码）、`TransportClosedError`（子进程退出）。

**章节来源**
- [sdk/README.md:51-54](file://python/sdk/README.md#L51-L54)
- [client.py:585-608](file://python/sdk/src/deepseek_harness/client.py#L585-L608)
- [errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)

## 依赖关系分析
- 构建与发布：`pyproject.toml` 使用 hatchling，要求 Python >= 3.10，依赖 `pydantic` 与运行时二进制包。
- 运行时绑定：SDK 通过 `deepseek_harness_runtime.resolve_bundled_launch_args()` 解析可执行文件；若未安装则抛出 `FileNotFoundError`。
- 测试依赖：pytest 与 Pillow 作为测试组依赖。

```mermaid
graph LR
P["pyproject.toml"] --> D["deepseek-harness-runtime-bin"]
P --> Py["pydantic"]
P --> Test["pytest / Pillow"]
SDK["deepseek_harness"] --> Client["HarnessClient"]
Client --> D
```

**图表来源**
- [pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)
- [client.py:610-638](file://python/sdk/src/deepseek_harness/client.py#L610-L638)

**章节来源**
- [pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)
- [client.py:610-638](file://python/sdk/src/deepseek_harness/client.py#L610-L638)

## 性能与超时
- 初始化超时：`initialize_timeout_seconds` 默认 30 秒，超时将关闭运行时并抛出带诊断的超时异常。
- 请求超时：`request_timeout_seconds` 限制协议响应等待，不影响后续输入活动。
- 关闭超时：`shutdown_timeout_seconds` 控制优雅关闭与强制终止的窗口。
- 通知等待：`NotificationSubscription.next()` 支持本地超时，不会取消运行时工作。

**章节来源**
- [sdk/README.md:51-54](file://python/sdk/README.md#L51-L54)
- [sdk/README.md:146-151](file://python/sdk/README.md#L146-L151)
- [client.py:154-203](file://python/sdk/src/deepseek_harness/client.py#L154-L203)
- [client.py:352-420](file://python/sdk/src/deepseek_harness/client.py#L352-L420)
- [client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

## 故障排查
- 无法找到运行时：确保已安装 `deepseek-harness-runtime-bin`；否则抛出 `FileNotFoundError`。
- 缺少 DSH_HOME：必须显式提供 `dsh_home` 或非空 `DSH_HOME`，SDK 不会隐式读取 `~/.dsh`。
- 初始化超时：检查所选 profile 是否可用、网络与凭据；异常中包含 stderr 尾部与退出码。
- 协议错误：命令结果或事件字段不符合预期时抛出 `SdkProtocolError`；检查 native command 返回值与事件结构。
- 用户问题回调：确保回调线程安全，及时释放取消事件；关闭客户端后仍有 0.5 秒 join 窗口。

**章节来源**
- [client.py:610-638](file://python/sdk/src/deepseek_harness/client.py#L610-L638)
- [client.py:154-203](file://python/sdk/src/deepseek_harness/client.py#L154-L203)
- [client.py:535-584](file://python/sdk/src/deepseek_harness/client.py#L535-L584)
- [errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)

## 结论
DeepSeek Harness Python SDK 以同步 API 为主，通过子进程与 JSON-RPC 实现稳定可靠的智能体交互。它提供完整的会话生命周期、通知订阅、用户问题与审批处理、工作目录管理，以及可选的 Office 操作。合理配置超时、日志与权限预设，可在生产环境中获得可观测、可恢复且安全的智能体执行体验。

## 附录：示例与最佳实践
- 最小示例：`examples/minimal.py` 演示如何解析参数、准备 dsh_home 与工作区、启动 harness 并打印最终响应。
- 审批示例：`examples/manage_plugins.py` 展示线程池并发运行任务与审批请求，并在 finally 中关闭 harness。
- 最佳实践
  - 始终显式设置 `dsh_home` 与工作区，避免隐式配置。
  - 为长轮次设置合理的 `request_timeout_seconds`，并为初始化设置 `initialize_timeout_seconds`。
  - 使用 `resume_session()` 恢复历史，必要时覆盖权限预设。
  - 对通知订阅使用 `with` 上下文管理器，确保资源释放。
  - 对用户问题回调实现取消逻辑，避免阻塞关闭流程。

**章节来源**
- [minimal.py:1-51](file://python/sdk/examples/minimal.py#L1-L51)
- [manage_plugins.py:1-56](file://python/sdk/examples/manage_plugins.py#L1-L56)
- [sdk/README.md:29-58](file://python/sdk/README.md#L29-L58)
- [sdk/README.md:88-145](file://python/sdk/README.md#L88-L145)