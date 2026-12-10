# API 参考

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [package.json](file://package.json)
- [packages/sdk/client/package.json](file://packages/sdk/client/package.json)
- [python/sdk/pyproject.toml](file://python/sdk/pyproject.toml)
- [packages/sdk/protocol/src/types.ts](file://packages/sdk/protocol/src/types.ts)
- [python/sdk/src/deepseek_harness/api.py](file://python/sdk/src/deepseek_harness/api.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 DeepSeek Harness 的 API 参考，覆盖 TypeScript SDK、Python SDK 与运行时 JSON-RPC 协议的核心接口、事件、配置选项与类型定义。文档同时说明版本兼容性现状、迁移要点、错误码与异常处理策略，并提供代码级引用路径以便快速定位实现。

DeepSeek Harness 处于开发者预览阶段，API 可能包含破坏性变更；请结合仓库根 README 的版本与运行说明进行升级评估。

**章节来源**
- [README.md:1-78](file://README.md#L1-L78)

## 项目结构
DeepSeek Harness 采用“一切皆插件”的架构，SDK 通过子进程启动运行时，并以标准输入输出的 JSON-RPC 协议通信。TypeScript SDK 提供高层会话与低层客户端封装；Python SDK 以同步 API 暴露 run、会话恢复与工作目录等能力；运行时协议由共享类型统一约束。

```mermaid
graph TB
subgraph "调用方"
TS["TypeScript SDK<br/>@deepseek-ai/dsh-sdk-client"]
PY["Python SDK<br/>deepseek-harness-sdk"]
end
subgraph "运行时"
RPC["JSON-RPC 协议<br/>@deepseek-ai/dsh-sdk-protocol"]
SRV["运行时服务<br/>dsh-sdk-jsonrpc-server"]
end
subgraph "宿主环境"
ENV["环境变量<br/>DEEPSEEK_BASE_URL / DEEPSEEK_API_KEY"]
CFG["配置对象<br/>InitializeParams / DeepSeekHarnessConfig"]
end
TS --> RPC
PY --> RPC
RPC --> SRV
SRV --> ENV
SRV --> CFG
```

**图表来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [packages/sdk/client/package.json:1-49](file://packages/sdk/client/package.json#L1-L49)
- [python/sdk/pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)

**章节来源**
- [packages/sdk/client/package.json:1-49](file://packages/sdk/client/package.json#L1-L49)
- [python/sdk/pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)

## 核心组件
本节聚焦三类对外能力：
- TypeScript SDK：会话级高层 API 与底层 JSON-RPC 客户端。
- Python SDK：同步 API（run、会话恢复、工作目录）与通知收集。
- 运行时协议：initialize、session/prompt、session/query、session/resume、session/wait、session/working-directory/*、shutdown 及一系列服务器到客户端的通知。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)

## 架构总览
下图展示从调用方到运行时的端到端交互，包括初始化、提示提交、查询执行、通知流与关闭流程。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Client as "SDK 客户端"
participant Runtime as "运行时服务"
participant Session as "会话子系统"
Caller->>Client : "initialize(工作目录/模型/能力)"
Client->>Runtime : "initialize(params)"
Runtime-->>Client : "serverInfo(name, version)"
Caller->>Client : "session/prompt 或 session/query"
Client->>Runtime : "请求参数(sessionId, contentBlocks, timeZone)"
Runtime->>Session : "入队/路由/执行"
Session-->>Runtime : "事件/状态/命令生命周期"
Runtime-->>Client : "session.event / session.status / session.query.completed"
Client-->>Caller : "RunResult / CommandExecution / 通知回调"
Caller->>Client : "session/wait"
Client->>Runtime : "等待会话完成"
Runtime-->>Client : "完成确认"
Caller->>Client : "shutdown"
Client->>Runtime : "关闭运行时"
```

**图表来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

## 详细组件分析

### TypeScript SDK 接口说明
- 包入口与导出
  - 包名：@deepseek-ai/dsh-sdk-client
  - 主入口：lib/index.js
  - 类型声明：lib/types/index.d.ts
  - 导出约定：默认导出与 package.json 元数据
- 依赖与对等依赖
  - 依赖：@deepseek-ai/dsh-brand、@deepseek-ai/dsh
  - 对等依赖：@deepseek-ai/dsh-llm、@deepseek-ai/dsh-sdk-protocol、@deepseek-ai/dsh-session、@deepseek-ai/cordis

建议通过包的 type 与 exports 字段导入，避免直接访问内部路径。

**章节来源**
- [packages/sdk/client/package.json:1-49](file://packages/sdk/client/package.json#L1-L49)

### Python SDK 函数与类参考
- DeepSeekHarnessConfig
  - 作用：控制运行时启动与初始化参数，如 provider、model、reasoning_effort、max_tokens、cwd、runtime_cwd、dsh_bin、profile、patches、dsh_home、env、超时、base_url、api_key、on_user_question、approval_requests。
  - 行为：构造时合并环境变量；若同时传入 config 与 kwargs 将抛出 TypeError。
- DeepSeekHarness
  - start/close：惰性启动并维护子进程生命周期；支持上下文管理器语义。
  - start_session：创建新会话；resume_session：按 sessionId 恢复持久化会话并可设置 permission_mode。
  - run：在指定或新建会话上运行文本或内容块，返回 RunResult。
- Session
  - get_working_directory/set_working_directory：读取或设置有效工作目录。
  - run：阻塞直到会话空闲或命令完成；收集 root events 与通知；根据 receipt 类型区分 prompt 与 command 完成条件。
- RunResult
  - 字段：session_id、final_response、finish_reason、events、notifications。
- 辅助逻辑
  - _RunActivity：聚合一次运行的事件与通知，校验命令完成序列。
  - final_response/finish_reason：从事件流中推导最终响应与结束原因。

注意：
- 普通提示在收件箱回执后视为入队成功；命令需匹配其生命周期事件与 session.query.completed。
- 无效的命令完成或缺少必要字段会抛出 SdkProtocolError。
- time_zone 仅对普通提示生效，非法值会在路由前抛出。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)

### 运行时 JSON-RPC 协议规范
- 方法集合
  - initialize：进程级握手，返回 serverInfo.name 与 version。
  - session/prompt：提交用户消息，返回 messageId。
  - session/query：提交原生命令或普通输入，返回 prompt 回执或 command 执行体。
  - session/resume：恢复持久化会话，不提交输入。
  - session/wait：等待指定会话及其受管后代完成。
  - session/working-directory/get、set：读写会话有效工作目录。
  - shutdown：关闭运行时。
- 通知集合
  - user-question.cancelled：取消待处理的 host 提问。
  - session.event：会话日志事件流。
  - session.status：会话整体状态 idle/running。
  - session.query.completed：命令查询完成，含 finalResponse 与 finishReason。
  - subagent.started、subagent.finished：子代理生命周期与结果。
- 关键类型
  - InitializeParams：provider、model、reasoningEffort、maxTokens、capabilities、cwd、approvalRequests。
  - SdkPromptContentBlock：通用内容块 + 内联图片块（image/png/jpeg/webp/gif）。
  - ApprovalRequestParams/Result：审批请求与一次性决策 allowed-once/rejected/cancelled。
  - HarnessSdkHostRequestMap/HarnessSdkClientRequestMap：host↔client 双向请求映射。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

### 事件参考
- session.event
  - 携带完整 SessionEvent 信封，用于追踪工具调用、消息、命令生命周期等。
- session.status
  - 会话整体状态在 idle 与 running 之间切换。
- session.query.completed
  - 命令查询的最终完成信号，包含 sessionId、commandId、finalResponse、finishReason。
- subagent.started / subagent.finished
  - 子代理创建与结束，附带 provider、agentId、parentSessionId、childSessionId、status、stopReason、lastAssistantMessage。
- user-question.cancelled
  - 取消待处理的 host 提问，保持 requestId 与 sessionId 一致性。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

### 配置选项
- TypeScript 侧
  - 通过 InitializeParams 传递 provider、model、reasoningEffort、maxTokens、capabilities、cwd、approvalRequests。
- Python 侧
  - DeepSeekHarnessConfig 提供 env、base_url、api_key、profile、patches、dsh_home、超时等启动期配置。
  - base_url 与 api_key 会被注入为 DEEPSEEK_BASE_URL 与 DEEPSEEK_API_KEY 环境变量。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)

### 类型定义
- 内容块
  - 通用 ContentBlock 与内联图片块 SdkEncodedImageBlock（type=image，data 为 base64，mimeType 限定 png/jpeg/webp/gif，name 仅为显示名）。
- 结果与状态
  - SessionPromptResult、SessionQueryResult、SessionWorkingDirectoryResult、SdkRunStatus。
- 审批
  - ApprovalRequestParams、ApprovalRequestResult（allowed-once、rejected、cancelled）。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

### 错误码与异常处理
- Python SDK
  - SdkProtocolError：当命令完成缺少匹配生命周期事件、session.query.completed 身份或结果字段无效、turn/end 缺少 reason.kind 等情况抛出。
- 运行时协议
  - 未知 sessionId、非法 timeZone、未启用 approvalRequests 却收到审批请求等场景应被服务端拒绝或忽略。
- 建议
  - 始终订阅 session.status 与 session.query.completed，确保幂等处理与超时重试。
  - 对 approval/request 与 user-question 使用 requestId 关联取消与答案。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

### 版本兼容性与迁移指南
- 当前状态
  - 项目处于开发者预览，存在破坏性变更风险。
- 迁移要点
  - 关注 InitializeParams 与 HarnessSdkNotificationMap 的方法名与字段稳定性。
  - 升级时优先对齐 serverInfo.version，并对 session.query.completed 的 finalResponse/finishReason 做防御性解析。
  - 对 approval/request 与 user-question 的取消语义保持一致。

**章节来源**
- [README.md:1-78](file://README.md#L1-L78)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

## 依赖关系分析
- TypeScript SDK
  - 依赖 @deepseek-ai/dsh-brand 与 @deepseek-ai/dsh。
  - 对等依赖 @deepseek-ai/dsh-llm、@deepseek-ai/dsh-sdk-protocol、@deepseek-ai/dsh-session、@deepseek-ai/cordis。
- Python SDK
  - 依赖 pydantic 与 deepseek-harness-runtime-bin。
  - 测试依赖 pytest 与 Pillow。

```mermaid
graph LR
TS["@deepseek-ai/dsh-sdk-client"] --> LLM["@deepseek-ai/dsh-llm"]
TS --> PROTO["@deepseek-ai/dsh-sdk-protocol"]
TS --> SESSION["@deepseek-ai/dsh-session"]
TS --> CORDIS["@deepseek-ai/cordis"]
PY["deepseek-harness-sdk"] --> RUNTIME["deepseek-harness-runtime-bin"]
PY --> PYD["pydantic"]
```

**图表来源**
- [packages/sdk/client/package.json:1-49](file://packages/sdk/client/package.json#L1-L49)
- [python/sdk/pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)

**章节来源**
- [packages/sdk/client/package.json:1-49](file://packages/sdk/client/package.json#L1-L49)
- [python/sdk/pyproject.toml:1-40](file://python/sdk/pyproject.toml#L1-L40)

## 性能注意事项
- 合理设置 maxTokens 与 reasoningEffort，避免过长输出与过度推理导致延迟。
- 使用 session.wait 等待长任务完成，减少轮询开销。
- 批量处理通知时，优先基于 sessionId 过滤，降低无关事件的处理成本。
- 内联图片尽量使用压缩后的 PNG/JPEG/WebP/GIF，减小传输体积。

[本节为通用指导，无需源码引用]

## 故障排查指南
- 常见问题
  - 会话未创建：session/prompt 或 session/query 的 sessionId 不存在时会惰性创建；若期望严格校验，请在调用前显式 resume 或检查返回值。
  - 命令未完成：确保订阅 session.query.completed 并与 receipt.commandId 匹配。
  - 审批失败：确认已启用 approvalRequests，并在收到 approval/request 后及时返回 allowed-once 或 rejected。
  - 工作目录异常：get/set 返回绝对路径；相对路径相对于会话当前目录解析。
- 诊断步骤
  - 打印 session.event 中的 agent/inbox/spliced 与 command/done 事件，确认入队与生命周期。
  - 检查 turn/end 事件的 data.reason.kind 是否存在。
  - 核对 InitializeParams 的 provider/model 是否可用，必要时设置 fallback adapter。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

## 结论
DeepSeek Harness 的 SDK 与运行时协议提供了稳定的会话驱动能力与细粒度的事件流。TypeScript 与 Python SDK 分别面向不同生态，但共享同一协议契约。建议在开发预览阶段重点关注 InitializeParams、通知方法与错误语义的演进，并通过 session.status 与 session.query.completed 构建健壮的编排逻辑。

[本节为总结，无需源码引用]

## 附录

### TypeScript SDK 使用要点
- 通过包默认导出获取客户端实例，并使用 InitializeParams 完成握手。
- 使用 session/prompt 提交纯文本或内容块；使用 session/query 提交原生命令或混合输入。
- 订阅 session.event、session.status、session.query.completed 以完成异步编排。

**章节来源**
- [packages/sdk/protocol/src/types.ts:1-249](file://packages/sdk/protocol/src/types.ts#L1-L249)

### Python SDK 使用要点
- 使用 DeepSeekHarnessConfig 配置 provider、model、env、超时等。
- 使用 DeepSeekHarness.run 或 Session.run 阻塞等待完成，并从 RunResult 提取 final_response 与 finish_reason。
- 通过 on_notification 回调实时处理通知，或使用 subscribe 机制收集事件。

**章节来源**
- [python/sdk/src/deepseek_harness/api.py:1-343](file://python/sdk/src/deepseek_harness/api.py#L1-L343)

### REST API 端点规范
- 本项目未在当前上下文中暴露独立 REST API 端点；外部集成主要通过 JSON-RPC 协议与 SDK 完成。如需 HTTP 网关，请参考仓库内的 API Gateway 文档与相关子系统。

[本节为概念性说明，无需源码引用]