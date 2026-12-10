# 会话管理 API

<cite>
**本文档引用的文件**
- [packages/api/session-controller/src/index.ts](file://packages/api/session-controller/src/index.ts)
- [packages/api/session-controller/src/types.ts](file://packages/api/session-controller/src/types.ts)
- [packages/api/session-controller/src/history/controller.ts](file://packages/api/session-controller/src/history/controller.ts)
- [packages/api/session-controller/src/state/controller.ts](file://packages/api/session-controller/src/state/controller.ts)
- [packages/api/session-controller/src/web/controller.ts](file://packages/api/session-controller/src/web/controller.ts)
- [packages/api/session-controller/src/commands.ts](file://packages/api/session-controller/src/commands.ts)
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
本文件面向 DeepSeek Harness SDK 的会话管理 API，聚焦 SessionController 及其协作控制器，系统性说明以下能力：
- 消息发送：支持文本、图像、文件等多种媒体类型的内容块与上传回执。
- 历史查询：分页、时间范围过滤（序列号）、Turn 窗口控制与排序语义。
- 事件订阅：事件流、投影变更订阅、取消订阅与就绪帧语义。
- 状态同步：被动状态读取、完整状态订阅、等待收敛与增量输出窗口。
- TypeScript 类型定义与典型使用流程指引。

## 项目结构
会话控制器位于 packages/api/session-controller 包中，采用“单一远程服务 + 多职责控制器”的分层组织方式：
- SessionController：对外暴露 Remote 命名空间，统一路由到 HistoryController、StateController、WebController 以及命令控制器。
- HistoryController：负责历史快照、事件观察、投影快照与观察、助手输出窗口。
- StateController：负责被动状态读取、完整状态订阅、等待收敛与超时处理。
- WebController：组合打开快照与后续事件流，提供 follow 流式聚合。
- commands.ts：实现创建、重命名、分叉、提示词提交、队列更新、取消等显式激活命令。

```mermaid
graph TB
SC["SessionController<br/>远程服务入口"] --> HC["HistoryController<br/>历史与事件"]
SC --> STC["StateController<br/>状态与等待"]
SC --> WC["WebController<br/>follow 聚合"]
SC --> CMD["SessionCommandController<br/>业务命令"]
HC --> |使用| SQ["sessionQuery / sessionProjections"]
STC --> |读取| HC
WC --> |使用| HC
CMD --> |调用| AG["Agent 控制器"]
```

图表来源
- [packages/api/session-controller/src/index.ts:108-220](file://packages/api/session-controller/src/index.ts#L108-L220)
- [packages/api/session-controller/src/history/controller.ts:22-195](file://packages/api/session-controller/src/history/controller.ts#L22-L195)
- [packages/api/session-controller/src/state/controller.ts:21-172](file://packages/api/session-controller/src/state/controller.ts#L21-L172)
- [packages/api/session-controller/src/web/controller.ts:13-79](file://packages/api/session-controller/src/web/controller.ts#L13-L79)
- [packages/api/session-controller/src/commands.ts:88-112](file://packages/api/session-controller/src/commands.ts#L88-L112)

章节来源
- [packages/api/session-controller/src/index.ts:1-220](file://packages/api/session-controller/src/index.ts#L1-L220)

## 核心组件
- SessionController
  - 作为 TypertRemoteService 的宿主服务，维护 historyController、stateController、webController 实例，并注册资源解析器与 Host 集成。
  - 对外暴露 list/search/create/selectModel/modelCatalog/openWorkspacePath/workspacePathApplications/rename/fork/prompt/attachment/updateQueue/cancel/page/events/observeEvent/observeProjections/state/observeState/wait/follow/projections/control 等方法。
- HistoryController
  - events()：冷读一页历史，返回 records、hasMore、cursor；支持 throughSeq/beforeSeq/maxMessages/turnWindow。
  - observeEvent()：仅订阅事件，不读取快照；首帧为 ready。
  - projections()：精确投影基线或迁移缓存提示；不存在时返回 null。
  - observeProjections()：订阅投影变更，首帧 ready。
  - assistantOutput()：按 afterSeq..throughSeq 区间收集助手记录，最多 maxMessages。
- StateController
  - state()：读取当前被动状态（cursor、active、running、queue、pendingInput）。
  - observeState()：订阅完整状态替换流。
  - wait()：等待空闲、需要输入或超时；返回 reason、state、bounded output。
- WebController
  - follow()：先产出 opening snapshot（含 header、cursor、records、projections、可选 assistantStream），随后持续产出事件帧；支持 activate 后台激活。
- SessionCommandController
  - create/rename/fork/prompt/attachment/updateQueue/cancel 等业务命令，包含内容校验、模型选择、附件处理、工作区关联等。

章节来源
- [packages/api/session-controller/src/index.ts:108-619](file://packages/api/session-controller/src/index.ts#L108-L619)
- [packages/api/session-controller/src/history/controller.ts:22-257](file://packages/api/session-controller/src/history/controller.ts#L22-L257)
- [packages/api/session-controller/src/state/controller.ts:21-222](file://packages/api/session-controller/src/state/controller.ts#L21-L222)
- [packages/api/session-controller/src/web/controller.ts:13-79](file://packages/api/session-controller/src/web/controller.ts#L13-L79)
- [packages/api/session-controller/src/commands.ts:88-628](file://packages/api/session-controller/src/commands.ts#L88-L628)

## 架构总览
SessionController 将不同生命周期与关注点分离：
- 历史快照与观察独立于投影快照与观察。
- 被动状态读取与活跃 Agent 状态合并由 StateController 完成。
- Web 客户端通过 follow 获得“打开快照 + 无间隙事件流”，并可请求进程内助手流。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant SC as "SessionController"
participant HC as "HistoryController"
participant STC as "StateController"
participant WC as "WebController"
participant CMD as "SessionCommandController"
Client->>SC : prompt(request, signal)
SC->>CMD : prompt(request, source)
CMD-->>SC : { accepted }
Client->>SC : events(request, signal)
SC->>HC : events(request, signal)
HC-->>SC : { records, hasMore, cursor }
Client->>SC : observeEvent(request, signal)
SC->>HC : observeEvent(request, signal)
HC-->>Client : ready, event*
Client->>SC : state(request, signal)
SC->>STC : state(request, signal)
STC-->>SC : SessionState
Client->>SC : observeState(request, signal)
SC->>STC : observeState(request, signal)
STC-->>Client : state*
Client->>SC : wait(request, signal)
SC->>STC : wait(request, signal)
STC-->>SC : { reason, state, output }
Client->>SC : follow(request, signal)
SC->>WC : follow(request, signal)
WC-->>Client : snapshot, event*, assistant-stream?
```

图表来源
- [packages/api/session-controller/src/index.ts:437-582](file://packages/api/session-controller/src/index.ts#L437-L582)
- [packages/api/session-controller/src/history/controller.ts:38-115](file://packages/api/session-controller/src/history/controller.ts#L38-L115)
- [packages/api/session-controller/src/state/controller.ts:35-122](file://packages/api/session-controller/src/state/controller.ts#L35-L122)
- [packages/api/session-controller/src/web/controller.ts:32-79](file://packages/api/session-controller/src/web/controller.ts#L32-L79)
- [packages/api/session-controller/src/commands.ts:343-411](file://packages/api/session-controller/src/commands.ts#L343-L411)

## 详细组件分析

### 消息发送：prompt 与内容格式
- 内容块 PromptContentPart
  - text：纯文本，需至少包含非空白字符（除非是空继续场景）。
  - image：携带 mediaType 与 data（base64），可带 name。
  - file：携带 receiptId，需在会话上下文内已上传的文件回执。
- 参数与校验
  - requestId：客户端生成的唯一 ID，用于乐观与持久化消息对齐。
  - mode：queue 或 steer。
  - clientTimeZone：可选，必须为 UTC 或有效 IANA 时区名。
  - 内容校验：非空数组时必须包含非空白文本或附件；否则抛出 bad-request。
- 附件与图像
  - 若包含图像，会检查模型是否支持图像输入；不支持则抛 attachment-invalid。
  - 文件回执解析失败或不在会话上下文中，抛 attachment-invalid。
- 投递路径
  - queue：进入待处理队列。
  - steer：在当前运行 turn 中尝试转向。
- 幂等与去重
  - 同一 requestId 重复提交会被视为已接受。

```mermaid
flowchart TD
Start(["进入 prompt"]) --> Validate["校验 content 与时区"]
Validate --> HasImage{"是否包含图像?"}
HasImage --> |是| CheckModel["检查模型是否支持图像"]
CheckModel --> |不支持| ErrImg["抛出 attachment-invalid"]
CheckModel --> |支持| Admit["解析回执并 admitPromptContent"]
HasImage --> |否| Admit
Admit --> BuildMsg["构建 UserMessage"]
BuildMsg --> Mode{"mode 是 steer ?"}
Mode --> |是| Steer["agent.steer(message)"]
Mode --> |否| Followup["agent.followup(message)"]
Steer --> Done(["返回 { accepted }"])
Followup --> Done
ErrImg --> End(["结束"])
```

图表来源
- [packages/api/session-controller/src/index.ts:437-462](file://packages/api/session-controller/src/index.ts#L437-L462)
- [packages/api/session-controller/src/commands.ts:343-411](file://packages/api/session-controller/src/commands.ts#L343-L411)
- [packages/api/session-controller/src/types.ts:72-81](file://packages/api/session-controller/src/types.ts#L72-L81)

章节来源
- [packages/api/session-controller/src/index.ts:437-462](file://packages/api/session-controller/src/index.ts#L437-L462)
- [packages/api/session-controller/src/commands.ts:343-411](file://packages/api/session-controller/src/commands.ts#L343-L411)
- [packages/api/session-controller/src/types.ts:72-81](file://packages/api/session-controller/src/types.ts#L72-L81)

### 历史查询：events 与分页、时间范围、排序
- 请求参数
  - address：会话地址（普通会话或子代理子会话）。
  - throughSeq：包含性日志切点；省略表示观测到的日志末尾。
  - beforeSeq：可选，限制在更早位置之前。
  - maxMessages：最大消息数；省略时使用默认值。
  - turnWindow：最小消息数与最小 Turn 数的组合窗口。
- 返回值
  - records：按时间顺序的历史记录。
  - hasMore：是否还有更多。
  - cursor：inclusive 游标（with throughSeq 或实际读取时的日志末尾）。
- 行为
  - 冷读，不激活 Agent。
  - 当通过 seq 超出观测游标时抛出 bad-request。
  - 未找到会话时转换为 not-found。

```mermaid
flowchart TD
A["接收 SessionPageRequest"] --> B["resolveHistoryRequest 校验 with 默认 maxMessages"]
B --> C["usingObservation 获取 observation"]
C --> D{"throughSeq 是否超过 observation.cursor?"}
D --> |是| E["抛出 bad-request"]
D --> |否| F["paginate 计算 page"]
F --> G["pageRecords 转换记录"]
G --> H["返回 { records, hasMore, cursor }"]
```

图表来源
- [packages/api/session-controller/src/history/controller.ts:38-49](file://packages/api/session-controller/src/history/controller.ts#L38-L49)
- [packages/api/session-controller/src/history/controller.ts:213-227](file://packages/api/session-controller/src/history/controller.ts#L213-L227)
- [packages/api/session-controller/src/history/controller.ts:245-256](file://packages/api/session-controller/src/history/controller.ts#L245-L256)

章节来源
- [packages/api/session-controller/src/history/controller.ts:38-49](file://packages/api/session-controller/src/history/controller.ts#L38-L49)
- [packages/api/session-controller/src/history/controller.ts:213-227](file://packages/api/session-controller/src/history/controller.ts#L213-L227)
- [packages/api/session-controller/src/history/controller.ts:245-256](file://packages/api/session-controller/src/history/controller.ts#L245-L256)
- [packages/api/session-controller/src/types.ts:466-483](file://packages/api/session-controller/src/types.ts#L466-L483)

### 事件订阅：observeEvent 与 observeProjections
- observeEvent
  - 不读取快照，不激活会话。
  - 首帧为 ready，随后按提交顺序推送事件帧。
  - 取消订阅通过 AbortSignal 控制。
- observeProjections
  - 不读取基线，首帧 ready，之后每个导致可见投影变化的事件产生一个变更帧。
  - 变更帧列出所有被改变的键与新值。

```mermaid
sequenceDiagram
participant C as "客户端"
participant S as "SessionController"
participant H as "HistoryController"
C->>S : observeEvent(address)
S->>H : observeEvent(address)
H-->>C : { type : 'ready' }
H-->>C : event*
C->>S : observeProjections(sessionId)
S->>H : observeProjections(sessionId)
H-->>C : { type : 'ready' }
H-->>C : projection change*
```

图表来源
- [packages/api/session-controller/src/index.ts:523-537](file://packages/api/session-controller/src/index.ts#L523-L537)
- [packages/api/session-controller/src/history/controller.ts:57-115](file://packages/api/session-controller/src/history/controller.ts#L57-L115)

章节来源
- [packages/api/session-controller/src/index.ts:523-537](file://packages/api/session-controller/src/index.ts#L523-L537)
- [packages/api/session-controller/src/history/controller.ts:57-115](file://packages/api/session-controller/src/history/controller.ts#L57-L115)

### 状态同步：state、observeState、wait
- state
  - 读取当前被动状态：cursor、active、running、queue、pendingInput。
  - 若存在活跃 Agent，返回其队列与 pendingInput；否则从历史观察构造。
- observeState
  - 订阅完整状态替换流，首帧即为当前状态。
- wait
  - 等待条件：空闲、需要输入、超时。
  - 支持 afterSeq、maxMessages、timeoutMs；超时默认 30 秒。
  - 返回 reason、state、output（bounded assistant messages，newest first）。

```mermaid
flowchart TD
WStart["进入 wait"] --> Params["校验 afterSeq/maxMessages/timeoutMs"]
Params --> Listen["监听状态流(带 deadline)"]
Listen --> Loop{"收到状态?"}
Loop --> |否且未完成| Loop
Loop --> |是| Decide{"computeWaitAction"}
Decide --> |input-required| Return["返回 input-required"]
Decide --> |idle| ReturnIdle["返回 idle"]
Decide --> |continue| WaitAgent["等待 Agent 空闲或状态变化"]
WaitAgent --> Loop
Return --> Output["收集 bounded assistant output"]
ReturnIdle --> Output
Output --> ReturnEnd(["返回 { reason, state, output }"])
```

图表来源
- [packages/api/session-controller/src/state/controller.ts:56-122](file://packages/api/session-controller/src/state/controller.ts#L56-L122)
- [packages/api/session-controller/src/state/controller.ts:192-208](file://packages/api/session-controller/src/state/controller.ts#L192-L208)

章节来源
- [packages/api/session-controller/src/state/controller.ts:35-122](file://packages/api/session-controller/src/state/controller.ts#L35-L122)
- [packages/api/session-controller/src/state/controller.ts:192-208](file://packages/api/session-controller/src/state/controller.ts#L192-L208)

### 打开与会话跟随：follow
- 打开快照
  - 包含 header、cursor、records、hasMore、projections，可选 assistantStream baseline。
- 后续事件
  - 从 ListenerBuffer 队列消费，保证无间隙。
- 激活策略
  - 当 request.activate=true 且会话非 subagent 且源为 prepared 时，后台激活 Agent。
- 取消
  - 通过 AbortSignal 取消打开与流。

```mermaid
sequenceDiagram
participant C as "客户端"
participant S as "SessionController"
participant W as "WebController"
participant H as "HistoryController"
C->>S : follow(request, signal)
S->>W : follow(request, signal)
W->>H : usingObservation(projection=true)
H-->>W : observation
W->>W : 组装 opening snapshot
W-->>C : snapshot
W-->>C : event* (from queue)
Note over W : 若 activate=true 且满足条件，后台激活
```

图表来源
- [packages/api/session-controller/src/index.ts:579-582](file://packages/api/session-controller/src/index.ts#L579-L582)
- [packages/api/session-controller/src/web/controller.ts:32-79](file://packages/api/session-controller/src/web/controller.ts#L32-L79)

章节来源
- [packages/api/session-controller/src/index.ts:579-582](file://packages/api/session-controller/src/index.ts#L579-L582)
- [packages/api/session-controller/src/web/controller.ts:32-79](file://packages/api/session-controller/src/web/controller.ts#L32-L79)

### 类型定义与使用要点
- PromptContentPart
  - text/image/file 三种类型；image 携带 mediaType 与 data；file 携带 receiptId。
- SessionPageRequest
  - address、throughSeq、beforeSeq、maxMessages、turnWindow。
- SessionFollowRequest
  - address、maxMessages、turnWindow、activate、assistantStream。
- SessionStateRequest / SessionWaitRequest
  - sessionId、timeoutMs、afterSeq、maxMessages。
- SessionEventsPage
  - records、hasMore、cursor。

章节来源
- [packages/api/session-controller/src/types.ts:72-81](file://packages/api/session-controller/src/types.ts#L72-L81)
- [packages/api/session-controller/src/types.ts:466-492](file://packages/api/session-controller/src/types.ts#L466-L492)
- [packages/api/session-controller/src/types.ts:604-651](file://packages/api/session-controller/src/types.ts#L604-L651)

## 依赖关系分析
- SessionController 依赖：
  - HistoryController：历史快照、事件与投影观察、助手输出窗口。
  - StateController：被动状态读取、状态订阅、等待收敛。
  - WebController：follow 打开快照与事件流聚合。
  - SessionCommandController：创建、重命名、分叉、提示词、附件、队列、取消等命令。
- 外部服务：
  - sessionQuery、sessionProjections、sessionPersistence、workspaceRegistry、agents、attachments、fileUploads、llm、typertGateway 等。

```mermaid
classDiagram
class SessionController {
+list()
+search()
+create()
+selectModel()
+modelCatalog()
+openWorkspacePath()
+workspacePathApplications()
+rename()
+fork()
+prompt()
+attachment()
+updateQueue()
+cancel()
+page()
+events()
+observeEvent()
+observeProjections()
+state()
+observeState()
+wait()
+follow()
+projections()
+control()
}
class HistoryController {
+events()
+observeEvent()
+projections()
+observeProjections()
+assistantOutput()
}
class StateController {
+state()
+observeState()
+wait()
}
class WebController {
+follow()
}
class SessionCommandController {
+create()
+rename()
+fork()
+prompt()
+attachment()
+updateQueue()
+cancel()
}
SessionController --> HistoryController : "委托历史与事件"
SessionController --> StateController : "委托状态与等待"
SessionController --> WebController : "委托 follow"
SessionController --> SessionCommandController : "委托业务命令"
```

图表来源
- [packages/api/session-controller/src/index.ts:108-619](file://packages/api/session-controller/src/index.ts#L108-L619)
- [packages/api/session-controller/src/history/controller.ts:22-257](file://packages/api/session-controller/src/history/controller.ts#L22-L257)
- [packages/api/session-controller/src/state/controller.ts:21-222](file://packages/api/session-controller/src/state/controller.ts#L21-L222)
- [packages/api/session-controller/src/web/controller.ts:13-79](file://packages/api/session-controller/src/web/controller.ts#L13-L79)
- [packages/api/session-controller/src/commands.ts:88-628](file://packages/api/session-controller/src/commands.ts#L88-L628)

章节来源
- [packages/api/session-controller/src/index.ts:108-619](file://packages/api/session-controller/src/index.ts#L108-L619)

## 性能考虑
- 列表与搜索
  - listWorkSliceMs 控制每批工作量切片，避免阻塞主循环。
- 历史分页
  - 合理设置 maxMessages 与 turnWindow，减少不必要的数据传输。
- 事件与投影
  - observeEvent/observeProjections 首帧 ready，避免额外快照开销。
- 等待收敛
  - timeoutMs 建议根据 UI 交互设定；afterSeq 与 maxMessages 控制输出窗口大小。
- 附件与图像
  - 图像尺寸与数量受配置限制；大附件应优先使用文件上传回执。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误码
  - gateway/bad-request：参数非法（如 throughSeq、beforeSeq、afterSeq、maxMessages、timeoutMs 等）。
  - session/not-found：会话不存在。
  - session/agent-busy：会话忙或不可用（例如 continuation 不可用）。
  - session/attachment-invalid：附件无效（模型不支持图像、回执未上传等）。
  - session/provider-models-unavailable / session/model-unavailable：模型不可用。
  - session/migration-required：需要迁移。
  - session/title-invalid：标题无效。
  - session/fork-unavailable：无法分叉（无已完成 Turn 或边界事件不存在）。
  - session/workspace-attach-failed：工作区附加失败。
  - session/observation-ended / session/wait-timeout：观察提前结束或等待超时。
- 定位方法
  - 检查请求参数是否符合类型约束。
  - 确认会话是否存在且未被归档。
  - 检查模型是否支持图像输入。
  - 确认文件回执是否在会话上下文中已上传。
  - 对 follow/observe 流，确保正确取消订阅以避免泄漏。

章节来源
- [packages/api/session-controller/src/types.ts:173-212](file://packages/api/session-controller/src/types.ts#L173-L212)
- [packages/api/session-controller/src/history/controller.ts:45-49](file://packages/api/session-controller/src/history/controller.ts#L45-L49)
- [packages/api/session-controller/src/history/controller.ts:92-103](file://packages/api/session-controller/src/history/controller.ts#L92-L103)
- [packages/api/session-controller/src/state/controller.ts:56-122](file://packages/api/session-controller/src/state/controller.ts#L56-L122)
- [packages/api/session-controller/src/commands.ts:120-159](file://packages/api/session-controller/src/commands.ts#L120-L159)
- [packages/api/session-controller/src/commands.ts:231-334](file://packages/api/session-controller/src/commands.ts#L231-L334)
- [packages/api/session-controller/src/commands.ts:343-411](file://packages/api/session-controller/src/commands.ts#L343-L411)
- [packages/api/session-controller/src/commands.ts:451-464](file://packages/api/session-controller/src/commands.ts#L451-L464)
- [packages/api/session-controller/src/commands.ts:471-543](file://packages/api/session-controller/src/commands.ts#L471-L543)
- [packages/api/session-controller/src/commands.ts:550-564](file://packages/api/session-controller/src/commands.ts#L550-L564)

## 结论
SessionController 以清晰的职责划分与稳定的 Remote 契约，提供了完整的会话管理能力：
- 消息发送支持多种媒体类型，具备严格的校验与幂等保障。
- 历史查询提供灵活的分页与时间范围控制，适合高效渲染与回溯。
- 事件与投影订阅提供轻量、低延迟的增量更新机制。
- 状态同步兼顾冷读与热观察，wait 收敛策略便于上层编排。
- 类型定义完备，便于前端与后端协同开发。

[本节为总结，不直接分析具体文件]

## 附录
- 典型使用流程
  - 创建会话：调用 create，必要时指定 workspaceId 或 cwd。
  - 选择模型：selectModel，确保模型可用后再发消息。
  - 发送消息：prompt，content 包含 text/image/file；必要时传入 clientTimeZone。
  - 读取历史：events，按需设置 throughSeq/beforeSeq/maxMessages/turnWindow。
  - 订阅事件：observeEvent 或 observeProjections，首帧 ready 后消费后续帧。
  - 等待收敛：wait，设置 timeoutMs/afterSeq/maxMessages，处理 reason 与 output。
  - 打开会话：follow，可选择 activate 与 assistantStream。

[本节为概念性指导，不直接分析具体文件]