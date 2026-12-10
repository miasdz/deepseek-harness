# Python SDK API

<cite>
**本文引用的文件**   
- [python/sdk/src/deepseek_harness/__init__.py](file://python/sdk/src/deepseek_harness/__init__.py)
- [python/sdk/src/deepseek_harness/api.py](file://python/sdk/src/deepseek_harness/api.py)
- [python/sdk/src/deepseek_harness/client.py](file://python/sdk/src/deepseek_harness/client.py)
- [python/sdk/src/deepseek_harness/models.py](file://python/sdk/src/deepseek_harness/models.py)
- [python/sdk/src/deepseek_harness/errors.py](file://python/sdk/src/deepseek_harness/errors.py)
- [python/sdk/src/deepseek_harness/office.py](file://python/sdk/src/deepseek_harness/office.py)
- [python/sdk/examples/minimal.py](file://python/sdk/examples/minimal.py)
- [python/sdk/examples/goal.py](file://python/sdk/examples/goal.py)
- [python/sdk/examples/plan.py](file://python/sdk/examples/plan.py)
- [python/sdk/examples/manage_plugins.py](file://python/sdk/examples/manage_plugins.py)
- [python/README.md](file://python/README.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源管理](#性能与资源管理)
8. [异常处理与故障排查](#异常处理与故障排查)
9. [最佳实践](#最佳实践)
10. [结论](#结论)

## 简介

DeepSeek Harness Python SDK 提供以同步方式驱动 DeepSeek Harness 子进程的接口。SDK 通过标准输入输出上的 JSON-RPC 行协议与打包的 `dsh` 运行时通信，负责启动进程、初始化会话、提交提示或命令、订阅通知、恢复历史以及执行本地 Office 转换。

高层入口是 `deepseek_harness` 包；它同时暴露：

- 面向用户的 `DeepSeekHarness` 和 `Session`。
- 低层 `HarnessClient`、`HarnessConfig` 和通知订阅。
- 模型类型、通知、用户问题请求、审批请求等数据结构。
- 传输关闭、协议错误和 JSON-RPC 错误的异常体系。
- 不创建智能体会话的本地 Office 转换工具。

SDK 不会隐式读取宿主用户的默认配置目录；每次运行都需要显式指定 `dsh_home`、工作目录、模型和可选的运行时二进制路径。

**章节来源**
- [python/README.md:1-21](file://python/README.md#L1-L21)

## 项目结构

Python SDK 位于仓库的 `python/sdk` 目录中，主要包含以下部分：

| 路径 | 作用 |
|---|---|
| `src/deepseek_harness/__init__.py` | 导出公共 API、模型和异常 |
| `src/deepseek_harness/api.py` | 高级同步 API、会话生命周期和结果收集 |
| `src/deepseek_harness/client.py` | JSON-RPC 客户端、子进程管理、通知分发和用户问题回调 |
| `src/deepseek_harness/models.py` | JSON 值、通知、命令执行、用户问题和审批请求的数据模型 |
| `src/deepseek_harness/errors.py` | SDK 和运行时相关异常 |
| `src/deepseek_harness/office.py` | 调用运行时提供的 Office CLI 进行转换和渲染 |
| `examples/*.py` | 最小运行、目标任务、计划审批和插件审批示例 |
| `tests/*` | 安装、运行时、Office、权限和会话行为测试 |

```mermaid
graph TB
A["应用代码"] --> B["deepseek_harness.__init__"]
B --> C["api.DeepSeekHarness"]
B --> D["api.Session"]
B --> E["client.HarnessClient"]
B --> F["models.*"]
B --> G["errors.*"]
B --> H["office.*"]
C --> E
D --> C
E --> F
E --> G
H --> G
```

**图表来源**
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [python/sdk/src/deepseek_harness/client.py:1-758](file://python/sdk/src/deepseek_harness/client.py#L1-L758)
- [python/sdk/src/deepseek_harness/models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)
- [python/sdk/src/deepseek_harness/errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)
- [python/sdk/src/deepseek_harness/office.py:1-220](file://python/sdk/src/deepseek_harness/office.py#L1-L220)

**章节来源**
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)

## 核心组件

### 公共导出

`deepseek_harness` 包将以下内容作为稳定入口：

| 名称 | 模块 | 用途 |
|---|---|---|
| `DeepSeekHarness` | `api` | 启动并复用运行时，创建或恢复会话，执行输入 |
| `DeepSeekHarnessConfig` | `api` | 高级运行时配置 |
| `Session` | `api` | 会话级工作目录和输入执行 |
| `RunResult` | `api` | 一次运行的最终响应、完成原因、事件和通知 |
| `ResumeSessionOptions` | `models` | 恢复会话时的可选权限模式 |
| `HarnessClient` | `client` | 低层 JSON-RPC 客户端 |
| `HarnessConfig` | `client` | 运行时启动、超时、环境和工作目录配置 |
| `UserQuestionHandler` | `client` | 用户问题回调签名 |
| `Notification` | `models` | 服务端推送的通知 |
| `IncomingRequest` | `models` | 服务端发起的客户端请求 |
| `InitializeResponse` | `models` | 初始化响应 |
| `ServerInfo` | `models` | 服务端名称和版本信息 |
| `CommandExecution` | `models` | 已结算的命令执行结果 |
| `ApprovalRequestParams` / `ApprovalRequestResult` | `models` | 审批请求和单次决策 |
| `UserQuestionRequest` / `UserQuestionAnswer` / `UserQuestionAnswerItem` | `models` | 用户问题批次及回答 |
| `SdkProtocolError` | `errors` | 协议数据不符合预期时抛出 |
| `JsonRpcError` | `errors` | JSON-RPC 错误码、消息和数据 |
| `TransportClosedError` | `errors` | 子进程退出或管道关闭 |
| `HarnessError` | `errors` | SDK 异常基类 |

**章节来源**
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)

### 高级配置对象

`DeepSeekHarnessConfig` 用于描述一次 SDK 实例的启动参数。它不是会话状态的镜像，也不会被后续会话命令修改。

| 字段 | 类型 | 说明 |
|---|---|---|
| `provider` | `str` | 默认值为 `deepseek-official` |
| `model` | `str` | 默认值为 `deepseek-v4-flash` |
| `reasoning_effort` | `str \| None` | 推理强度，可选 |
| `max_tokens` | `int \| None` | 最大令牌数，可选 |
| `cwd` | `str \| None` | 调用方当前工作目录 |
| `runtime_cwd` | `str \| None` | 运行时工作目录；未设置时回退到 `cwd` |
| `dsh_bin` | `str \| None` | 自定义 `dsh` 可执行文件 |
| `profile` | `str` | 默认使用 `sdk` 配置文件 |
| `patches` | `tuple[str, ...]` | 传递给运行时的补丁路径 |
| `dsh_home` | `str \| None` | 必须显式指定的 Harness 根目录 |
| `env` | `dict[str, str]` | 注入或覆盖子进程环境变量 |
| `initialize_timeout_seconds` | `float` | 初始化超时，默认 30 秒 |
| `request_timeout_seconds` | `float \| None` | 请求级超时 |
| `shutdown_timeout_seconds` | `float` | 关闭超时，默认 1 秒 |
| `base_url` | `str \| None` | 写入 `DEEPSEEK_BASE_URL` |
| `api_key` | `str \| None` | 写入 `DEEPSEEK_API_KEY` |
| `on_user_question` | `UserQuestionHandler \| None` | 用户问题回调 |
| `approval_requests` | `bool` | 是否启用审批请求接收 |

构造时不能同时传入 `config` 对象和关键字参数；否则抛出 `TypeError`。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:13-42](file://python/sdk/src/deepseek_harness/api.py#L13-L42)

### 运行结果

`RunResult` 表示一次输入完成的聚合结果：

| 字段 | 类型 | 含义 |
|---|---|---|
| `session_id` | `str` | 所属会话 ID |
| `final_response` | `str` | 最终助手文本、原生状态结果或失败诊断 |
| `finish_reason` | `str \| None` | 完成原因，例如 `completed` 或 `error` |
| `events` | `list[JsonObject]` | 根会话事件 |
| `notifications` | `list[Notification]` | 会话树通知 |

如果命令返回了完成载荷但缺少对应的 `command/done` 生命周期事件，会抛出 `SdkProtocolError`。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:44-54](file://python/sdk/src/deepseek_harness/api.py#L44-L54)
- [python/sdk/src/deepseek_harness/api.py:91-99](file://python/sdk/src/deepseek_harness/api.py#L91-L99)

## 架构总览

SDK 采用“高层会话 + 低层 JSON-RPC 客户端”的分层设计。

```mermaid
graph TB
subgraph "应用"
App["应用代码"]
end
subgraph "Python SDK"
High["DeepSeekHarness<br/>Session"]
Low["HarnessClient"]
Models["模型与通知"]
Errors["异常体系"]
Office["Office 工具"]
end
subgraph "操作系统"
Proc["dsh 子进程"]
end
App --> High
High --> Low
Low --> Models
Low --> Errors
High --> Models
Office --> Errors
Low --> Proc
Proc --> Low
```

**图表来源**
- [python/sdk/src/deepseek_harness/api.py:102-200](file://python/sdk/src/deepseek_harness/api.py#L102-L200)
- [python/sdk/src/deepseek_harness/client.py:45-169](file://python/sdk/src/deepseek_harness/client.py#L45-L169)
- [python/sdk/src/deepseek_harness/models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)
- [python/sdk/src/deepseek_harness/errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)
- [python/sdk/src/deepseek_harness/office.py:26-33](file://python/sdk/src/deepseek_harness/office.py#L26-L33)

## 详细组件分析

### DeepSeekHarness

`DeepSeekHarness` 是可复用的同步入口。它负责：

1. 解析工作目录和环境变量。
2. 在首次使用时启动 `dsh` 子进程。
3. 发送 `initialize` 请求。
4. 创建 `Session`。
5. 通过上下文管理器或 `close()` 保证子进程被回收。

#### 关键方法

| 方法 | 行为 |
|---|---|
| `__init__(config=None, **kwargs)` | 接受配置对象或关键字参数，二者不可混用 |
| `start()` | 懒启动运行时并发送初始化请求 |
| `close()` | 关闭客户端、重置初始化状态 |
| `start_session(session_id=None)` | 启动后创建新会话 |
| `resume_session(session_id, options=None)` | 恢复持久化历史，不立即发送输入 |
| `run(input, session_id=None, on_notification=None, time_zone=None)` | 委托给新会话执行 |

#### 上下文管理

推荐用法是使用 `with DeepSeekHarness(...) as harness:`。进入上下文时自动启动，退出时自动关闭。若提前退出，仍应确保 `close()` 被调用。

#### 会话创建与恢复

- `start_session` 会在需要时先启动运行时，然后生成或使用传入的会话 ID。
- `resume_session` 会校验选项键名，只允许 `permission_mode`。无效键、不可读或不兼容的会话会直接抛出异常，而不是静默创建新会话。

```mermaid
flowchart TD
Start["调用 start_session 或 resume_session"] --> EnsureStart["确保运行时已启动"]
EnsureStart --> CreateOrResume{"是否恢复会话"}
CreateOrResume --> |否| NewSession["创建新 Session"]
CreateOrResume --> |是| ValidateOptions["校验 ResumeSessionOptions"]
ValidateOptions --> ResumeRequest["发送 session/resume"]
ResumeRequest --> ExistingSession["复用已有 Session"]
NewSession --> ReturnSession["返回 Session"]
ExistingSession --> ReturnSession
```

**图表来源**
- [python/sdk/src/deepseek_harness/api.py:157-188](file://python/sdk/src/deepseek_harness/api.py#L157-L188)
- [python/sdk/src/deepseek_harness/client.py:230-245](file://python/sdk/src/deepseek_harness/client.py#L230-L245)

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:102-200](file://python/sdk/src/deepseek_harness/api.py#L102-L200)

### Session

`Session` 封装单个智能体会话的工作目录和输入执行。

#### 工作目录

| 方法 | 说明 |
|---|---|
| `get_working_directory()` | 读取有效目录，缺失时回退到会话原点 |
| `set_working_directory(path)` | 设置绝对或相对目录；已有进程保留各自目录 |

#### 执行输入

`Session.run` 支持字符串提示或内容块列表。其处理逻辑如下：

1. 确保运行时已启动。
2. 订阅会话及其子会话的通知。
3. 调用底层 `session/query`。
4. 若返回命令执行，则等待 `session.query.completed` 和 `command/done`。
5. 若返回普通提示，则等待会话回到 `idle`。
6. 返回 `RunResult`。

```mermaid
sequenceDiagram
participant App as "应用"
participant S as "Session"
participant C as "HarnessClient"
participant R as "dsh 运行时"
App->>S : run(input, on_notification, time_zone)
S->>C : subscribe_session_notifications(session_id)
C-->>S : NotificationSubscription
S->>C : _query(session_id, input, time_zone)
C->>R : session/query
R-->>C : messageId 或 command execution
C-->>S : 回执
loop 等待通知
S->>C : subscription.next()
C-->>S : notification
S->>S : 记录事件和通知
end
S-->>App : RunResult
```

**图表来源**
- [python/sdk/src/deepseek_harness/api.py:217-279](file://python/sdk/src/deepseek_harness/api.py#L217-L279)
- [python/sdk/src/deepseek_harness/client.py:247-261](file://python/sdk/src/deepseek_harness/client.py#L247-L261)

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:202-279](file://python/sdk/src/deepseek_harness/api.py#L202-L279)

### HarnessClient

`HarnessClient` 是同步 JSON-RPC 客户端，负责：

- 启动 `dsh` 子进程。
- 维护请求等待队列。
- 启动读取线程和 stderr 线程。
- 分发通知、用户问题和审批请求。
- 管理通知订阅的生命周期。
- 安全关闭子进程并清理资源。

#### 启动与关闭

- `start()` 仅在进程不存在时启动。
- `close()` 先尝试发送 `shutdown`，再关闭 stdin、等待退出、终止或强制杀死进程。
- 关闭时会向所有等待者投递运行时关闭异常。

#### 初始化

`initialize` 会发送 `cwd`、`provider`、`model`，并在启用审批或用户问题时附加能力标志。初始化超时后会关闭客户端并抛出带运行时诊断信息的异常。

#### 请求与通知

| 方法 | 职责 |
|---|---|
| `request(method, params, response_model, timeout_seconds, ...)` | 发送请求并验证响应模型 |
| `_request_raw(...)` | 底层请求循环，支持超时、通知排空和临时订阅 |
| `notify(method, params)` | 单向通知 |
| `next_notification()` | 阻塞获取下一个全局通知 |
| `subscribe_notifications(filter)` | 创建通用通知订阅 |
| `subscribe_session_notifications(session_id)` | 订阅会话及其子会话通知 |
| `next_request()` | 阻塞获取服务端请求 |
| `respond(id, result)` | 回复成功结果 |
| `respond_error(id, code, message, data)` | 回复错误 |

#### 用户问题处理

当服务端发送 `user-question/ask` 且配置了 `on_user_question` 时，客户端会在新线程中调用用户回调。回调可以返回 `UserQuestionAnswer` 或原始字典。取消信号通过 `threading.Event` 传递，避免阻塞读取线程。

#### 会话树过滤

`subscribe_session_notifications` 会记录 `subagent.started` 中的父子关系，并通过 `_notification_belongs_to_session_tree` 判断通知是否属于某个会话或其后代。

```mermaid
classDiagram
class HarnessClient {
+start()
+close()
+initialize(cwd, provider, model, ...)
+session_prompt(session_id, content_blocks, ...)
+resume_session(session_id, options)
+get_working_directory(session_id)
+set_working_directory(session_id, path)
+request(method, params, response_model, ...)
+notify(method, params)
+next_notification()
+subscribe_notifications(filter)
+subscribe_session_notifications(session_id)
+next_request()
+respond(id, result)
+respond_error(id, code, message, data)
}
class NotificationSubscription {
+close()
+next(timeout_seconds)
+drain(on_notification)
}
class HarnessConfig {
+dsh_bin
+profile
+patches
+dsh_home
+cwd
+env
+initialize_timeout_seconds
+request_timeout_seconds
+shutdown_timeout_seconds
+on_user_question
}
HarnessClient --> NotificationSubscription : "创建"
HarnessClient --> HarnessConfig : "使用"
```

**图表来源**
- [python/sdk/src/deepseek_harness/client.py:28-43](file://python/sdk/src/deepseek_harness/client.py#L28-L43)
- [python/sdk/src/deepseek_harness/client.py:45-169](file://python/sdk/src/deepseek_harness/client.py#L45-L169)
- [python/sdk/src/deepseek_harness/client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

**章节来源**
- [python/sdk/src/deepseek_harness/client.py:45-169](file://python/sdk/src/deepseek_harness/client.py#L45-L169)
- [python/sdk/src/deepseek_harness/client.py:230-279](file://python/sdk/src/deepseek_harness/client.py#L230-L279)
- [python/sdk/src/deepseek_harness/client.py:281-420](file://python/sdk/src/deepseek_harness/client.py#L281-L420)
- [python/sdk/src/deepseek_harness/client.py:535-584](file://python/sdk/src/deepseek_harness/client.py#L535-L584)
- [python/sdk/src/deepseek_harness/client.py:644-688](file://python/sdk/src/deepseek_harness/client.py#L644-L688)
- [python/sdk/src/deepseek_harness/client.py:691-734](file://python/sdk/src/deepseek_harness/client.py#L691-L734)

### 数据模型

`models.py` 定义了 SDK 与运行时之间交换的核心类型。

| 类型 | 说明 |
|---|---|
| `JsonValue` / `JsonObject` | 通用 JSON 值与对象别名 |
| `Notification` | 通知方法和负载 |
| `IncomingRequest` | 服务端请求的 ID、方法和负载 |
| `ServerInfo` | 服务端名称和版本 |
| `InitializeResponse` | 初始化响应 |
| `CommandSuccessResult` | 成功命令结果，可选关联事件序列号 |
| `CommandErrorResult` | 失败命令结果，文本不能为空 |
| `CommandExecution` | 命令 ID 和已结算结果 |
| `ApprovalRequestParams` | 审批请求参数 |
| `ApprovalRequestResult` | 单次审批决策 |
| `UserQuestionRequest` | 用户问题批次 |
| `UserQuestionAnswerItem` | 单个问题的选择或自定义文本 |
| `UserQuestionAnswer` | 完整用户问题回答 |

`CommandSuccessResult` 和 `CommandErrorResult` 使用判别字段 `kind`。`CommandExecution.command_id` 要求非空字符串。

**章节来源**
- [python/sdk/src/deepseek_harness/models.py:1-114](file://python/sdk/src/deepseek_harness/models.py#L1-L114)

### Office 工具

`office.py` 不创建智能体、会话或模型请求，而是直接调用运行时提供的 Office CLI。

| 函数 | 功能 |
|---|---|
| `render_images(input_path, output_dir, ...)` | 将 Office 或 PDF 渲染为 PNG 清单 |
| `convert(input_path, output_path, sheet=None, options=None)` | 按输出扩展名导出格式 |
| `recalculate(input_path, output_path, options=None)` | 刷新公式缓存 |

`OfficeOptions` 控制超时、输入输出大小、图像分辨率、字体目录和字体回退。失败时抛出 `OfficeError`；JSON 解析失败时抛出 `SdkProtocolError`。

```mermaid
flowchart TD
Call["调用 render_images / convert / recalculate"] --> BuildArgs["构建 CLI 参数"]
BuildArgs --> RunProcess["启动 dsoffice 子进程"]
RunProcess --> ExitCode{"返回码是否为 0"}
ExitCode --> |否| ParseStderr["解析 stderr"]
ParseStderr --> RaiseOffice["抛出 OfficeError"]
ExitCode --> |是| ParseStdout["解析 stdout"]
ParseStdout --> ValidateModel["Pydantic 校验结果"]
ValidateModel --> Success["返回结果模型"]
ValidateModel --> Invalid["抛出 SdkProtocolError"]
```

**图表来源**
- [python/sdk/src/deepseek_harness/office.py:135-153](file://python/sdk/src/deepseek_harness/office.py#L135-L153)
- [python/sdk/src/deepseek_harness/office.py:155-220](file://python/sdk/src/deepseek_harness/office.py#L155-L220)

**章节来源**
- [python/sdk/src/deepseek_harness/office.py:1-220](file://python/sdk/src/deepseek_harness/office.py#L1-L220)

### 示例程序

| 示例 | 展示重点 |
|---|---|
| `minimal.py` | 使用 `DeepSeekHarness` 上下文管理器执行单条提示 |
| `goal.py` | 提交 `/goal` 命令，观察自动轮次和最终回复 |
| `plan.py` | 提交 `/plan` 命令，通过 `on_user_question` 人工审批计划 |
| `manage_plugins.py` | 下载主运行时、启用 `approval_requests`，并发处理审批请求 |

这些示例展示了：

- 显式 `dsh_home` 与工作目录。
- 上下文管理器自动释放子进程。
- 通知回调打印助手消息和目标变化。
- 用户问题回调返回批准、继续规划或取消。
- 审批请求的 `allowed-once`、`rejected` 和 `cancelled` 语义。

**章节来源**
- [python/sdk/examples/minimal.py:1-51](file://python/sdk/examples/minimal.py#L1-L51)
- [python/sdk/examples/goal.py:1-66](file://python/sdk/examples/goal.py#L1-L66)
- [python/sdk/examples/plan.py:1-174](file://python/sdk/examples/plan.py#L1-L174)
- [python/sdk/examples/manage_plugins.py:1-56](file://python/sdk/examples/manage_plugins.py#L1-L56)

## 依赖关系分析

```mermaid
graph LR
Init["__init__.py"] --> Api["api.py"]
Init --> Client["client.py"]
Init --> Models["models.py"]
Init --> Errors["errors.py"]
Init --> Office["office.py"]
Api --> Client
Api --> Models
Api --> Errors
Client --> Models
Client --> Errors
Office --> Errors
```

**图表来源**
- [python/sdk/src/deepseek_harness/__init__.py:1-30](file://python/sdk/src/deepseek_harness/__init__.py#L1-L30)
- [python/sdk/src/deepseek_harness/api.py:1-11](file://python/sdk/src/deepseek_harness/api.py#L1-L11)
- [python/sdk/src/deepseek_harness/client.py:1-20](file://python/sdk/src/deepseek_harness/client.py#L1-L20)
- [python/sdk/src/deepseek_harness/office.py:1-24](file://python/sdk/src/deepseek_harness/office.py#L1-L24)

### 耦合关系

- `api.py` 依赖 `client.py`、`models.py` 和 `errors.py`。
- `client.py` 依赖 `models.py` 和 `errors.py`。
- `office.py` 依赖运行时资源函数和 `errors.py`。
- `__init__.py` 仅做统一导出，不引入额外业务耦合。

### 外部依赖

- `subprocess`：启动和管理 `dsh` 子进程。
- `queue`：请求响应、通知和用户问题队列。
- `threading`：读取线程、stderr 线程和用户问题回调线程。
- `pydantic`：请求、响应和结果模型校验。
- `deepseek_harness_runtime`：解析打包运行时和 Office 启动参数。

**章节来源**
- [python/sdk/src/deepseek_harness/client.py:1-20](file://python/sdk/src/deepseek_harness/client.py#L1-L20)
- [python/sdk/src/deepseek_harness/client.py:610-638](file://python/sdk/src/deepseek_harness/client.py#L610-L638)
- [python/sdk/src/deepseek_harness/office.py:19-21](file://python/sdk/src/deepseek_harness/office.py#L19-L21)

## 性能与资源管理

### 子进程生命周期

SDK 使用惰性启动策略：只有在首次调用 `start()`、`start_session()`、`resume_session()` 或 `run()` 时才启动 `dsh` 子进程。同一 `DeepSeekHarness` 实例可在多次调用间复用。

关闭流程遵循以下顺序：

1. 标记关闭状态。
2. 取消待处理的 `user-question` 任务。
3. 发送 `shutdown` 请求。
4. 关闭 stdin。
5. 等待退出。
6. 必要时 `terminate` 或 `kill`。
7. 清理读者线程、stderr 线程和用户问题回调线程。

### 超时控制

| 场景 | 超时来源 |
|---|---|
| 初始化 | `initialize_timeout_seconds` |
| 请求 | `request_timeout_seconds` 或方法级 `timeout_seconds` |
| 关闭 | `shutdown_timeout_seconds` |
| 通知等待 | `NotificationSubscription.next(timeout_seconds)` |

请求循环会定期排空通知队列，避免长时间阻塞导致通知延迟。

### 内存与队列

- 每个请求对应一个容量为 1 的等待队列。
- 通知通过全局队列和订阅队列分发。
- stderr 最多保留最近 400 行，便于诊断但不无限增长。
- 会话父关系使用字典存储，避免重复计算。

### 并发建议

- 不要在同一个 `HarnessClient` 上跨线程无保护地共享阻塞调用。
- 使用 `NotificationSubscription` 的上下文管理器确保订阅被关闭。
- 用户问题回调应检查取消事件，避免在关闭期间继续写入已关闭的传输。
- 长耗时任务建议使用线程池或进程池，但不要阻塞读取线程。

**章节来源**
- [python/sdk/src/deepseek_harness/client.py:80-153](file://python/sdk/src/deepseek_harness/client.py#L80-L153)
- [python/sdk/src/deepseek_harness/client.py:352-420](file://python/sdk/src/deepseek_harness/client.py#L352-L420)
- [python/sdk/src/deepseek_harness/client.py:520-533](file://python/sdk/src/deepseek_harness/client.py#L520-L533)
- [python/sdk/src/deepseek_harness/client.py:589-608](file://python/sdk/src/deepseek_harness/client.py#L589-L608)

## 异常处理与故障排查

### 异常层次

```mermaid
classDiagram
class HarnessError {
+message
}
class TransportClosedError {
+message
}
class SdkProtocolError {
+message
}
class JsonRpcError {
+code
+message
+data
}
class OfficeError {
+code
+message
+exit_code
}
HarnessError <|-- TransportClosedError
HarnessError <|-- SdkProtocolError
HarnessError <|-- JsonRpcError
HarnessError <|-- OfficeError
```

**图表来源**
- [python/sdk/src/deepseek_harness/errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)
- [python/sdk/src/deepseek_harness/office.py:26-33](file://python/sdk/src/deepseek_harness/office.py#L26-L33)

### 常见异常

| 异常 | 触发条件 | 排查建议 |
|---|---|---|
| `TransportClosedError` | 子进程退出、stdout 关闭或写入失败 | 检查 `dsh_home`、`dsh_bin`、运行时日志和退出码 |
| `SdkProtocolError` | 收到不符合协议的事件、命令完成缺失、Office JSON 无效 | 检查事件顺序、命令 ID 和运行时输出 |
| `JsonRpcError` | 运行时返回 JSON-RPC 错误 | 查看 `code`、`message` 和 `data` |
| `TimeoutError` | 初始化、请求或通知等待超时 | 增加超时时间，检查网络、模型服务和运行时负载 |
| `ValueError` | `dsh_home` 为空、`resume_session` 选项非法 | 显式传入有效目录和受支持的选项 |
| `FileNotFoundError` | 找不到打包运行时 | 安装 `deepseek-harness-runtime-bin` 或提供 `dsh_bin` |

### 诊断信息

`_runtime_diagnostics` 会收集：

- 子进程退出码。
- 最近 stderr 输出。
- 运行时关闭原因。

这些诊断会被附加到传输关闭、初始化和请求超时时抛出的异常中。

### 调试步骤

1. 确认 `DSH_HOME` 指向可读写的 Harness 根目录。
2. 确认 `dsh_bin` 或打包运行时可用。
3. 检查 `initialize_timeout_seconds` 是否足够。
4. 捕获 `JsonRpcError` 并打印 `code`、`message`、`data`。
5. 捕获 `TransportClosedError` 并查看 stderr 尾部。
6. 对长任务设置 `request_timeout_seconds`。
7. 使用 `on_notification` 打印 `session.event`、`session.status` 和 `turn/end`。
8. 对 Office 操作捕获 `OfficeError` 和 `SdkProtocolError`。

**章节来源**
- [python/sdk/src/deepseek_harness/errors.py:1-24](file://python/sdk/src/deepseek_harness/errors.py#L1-L24)
- [python/sdk/src/deepseek_harness/client.py:154-202](file://python/sdk/src/deepseek_harness/client.py#L154-L202)
- [python/sdk/src/deepseek_harness/client.py:396-400](file://python/sdk/src/deepseek_harness/client.py#L396-L400)
- [python/sdk/src/deepseek_harness/client.py:585-608](file://python/sdk/src/deepseek_harness/client.py#L585-L608)
- [python/sdk/src/deepseek_harness/office.py:141-153](file://python/sdk/src/deepseek_harness/office.py#L141-L153)

## 最佳实践

### 资源管理

- 始终使用 `with DeepSeekHarness(...)` 或显式调用 `close()`。
- 使用 `with harness.client.subscribe_session_notifications(session_id)` 管理订阅。
- 不要长期持有未使用的 `NotificationSubscription`。
- 在 `finally` 中关闭 `DeepSeekHarness`，即使任务被取消。

### 会话管理

- 短任务使用 `harness.run()`。
- 需要多轮交互时使用 `harness.start_session()`。
- 需要恢复历史时使用 `harness.resume_session()`。
- 恢复前明确 `permission_mode`，避免继承不安全权限。

### 通知与用户交互

- 使用 `on_notification` 流式打印助手消息。
- 使用 `final_response(events)` 从事件中提取最终文本。
- 用户问题回调应检查 `cancelled` 事件。
- 审批请求只授权一次，不应缓存 `allowed-once`。

### 类型提示

- 使用 `JsonObject` 表示任意 JSON 对象。
- 使用 `UserQuestionRequest`、`UserQuestionAnswer` 等 Pydantic 模型进行结构化处理。
- 对命令结果使用 `CommandExecution.result.kind` 区分成功和失败。
- 对 Office 结果使用 `ConversionResult`、`RenderImagesResult` 等强类型模型。

### 异步编程模式

当前 SDK 是同步设计，没有提供 `async def` 接口。若需要并发：

- 使用 `concurrent.futures.ThreadPoolExecutor` 并行执行多个 `session.run`。
- 使用独立线程处理 `next_request` 和 `next_notification`。
- 使用 `threading.Event` 实现取消。
- 不要在用户问题回调中执行阻塞 IO 以外的长时间任务。
- 注意 `HarnessClient` 内部读写锁，避免跨线程共享未保护的阻塞调用。

### 配置建议

- 始终显式设置 `dsh_home`。
- 根据任务设置 `cwd` 和 `runtime_cwd`。
- 通过 `env` 注入 `DEEPSEEK_BASE_URL`、`DEEPSEEK_API_KEY` 或权限模式。
- 对网络敏感任务设置 `request_timeout_seconds`。
- 对交互式任务启用 `on_user_question` 或 `approval_requests`。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:102-200](file://python/sdk/src/deepseek_harness/api.py#L102-L200)
- [python/sdk/src/deepseek_harness/api.py:217-279](file://python/sdk/src/deepseek_harness/api.py#L217-L279)
- [python/sdk/src/deepseek_harness/client.py:80-153](file://python/sdk/src/deepseek_harness/client.py#L80-L153)
- [python/sdk/src/deepseek_harness/client.py:535-584](file://python/sdk/src/deepseek_harness/client.py#L535-L584)
- [python/sdk/examples/manage_plugins.py:14-56](file://python/sdk/examples/manage_plugins.py#L14-L56)

## 结论

DeepSeek Harness Python SDK 提供了清晰的同步 API，将子进程管理、JSON-RPC 通信、通知分发、会话生命周期和 Office 工具整合在一起。开发者可以通过 `DeepSeekHarness` 和 `Session` 快速创建智能体任务，也可以通过 `HarnessClient` 获得更底层的控制能力。

推荐的使用方式是：

1. 显式配置 `dsh_home`、工作目录和模型。
2. 使用上下文管理器管理运行时生命周期。
3. 使用 `Session.run` 执行提示或命令。
4. 通过 `on_notification` 观察事件。
5. 对用户问题和审批请求提供安全的回调。
6. 捕获 `HarnessError` 子类并进行诊断。
7. 对长任务设置合理超时。
8. 在需要并发时使用线程池，而不是直接共享阻塞客户端。

该 SDK 的设计强调确定性、可诊断性和资源安全，适合在脚本、批处理和交互式工具中使用。