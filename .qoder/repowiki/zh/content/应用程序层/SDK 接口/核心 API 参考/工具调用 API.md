# 工具调用 API

<cite>
**本文引用的文件**   
- [packages/core/tools/src/schema.ts](file://packages/core/tools/src/schema.ts)
- [packages/core/tools/src/json-schema.ts](file://packages/core/tools/src/json-schema.ts)
- [packages/core/tools/src/contracts.ts](file://packages/core/tools/src/contracts.ts)
- [packages/core/tools/src/pipeline.ts](file://packages/core/tools/src/pipeline.ts)
- [packages/core/tools/src/registry.ts](file://packages/core/tools/src/registry.ts)
- [docs/tool-execution-pipeline.md](file://docs/tool-execution-pipeline.md)
- [docs/tool-catalog.md](file://docs/tool-catalog.md)
- [docs/subsystems/tools.zh.md](file://docs/subsystems/tools.zh.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [错误处理策略](#错误处理策略)
9. [调试与排错指南](#调试与排错指南)
10. [结论](#结论)

## 简介
本文件面向 DeepSeek Harness SDK 的工具调用能力，围绕以下目标展开：
- 接口设计：说明工具注册、执行与查询的核心方法，包括 `registerTool()`（通过注册表）、`executeTool()`（通过执行管线）以及 `getToolInfo()`（通过注册表查询）。
- 参数验证机制：统一 JSON Schema DSL、类型推导、运行时校验与默认值注解。
- 返回值处理：成功结果、失败传播、投影渲染、最终内容固定化与流式上下文追加。
- 权限控制：访问权限检查、作用域限制、审批与单调守卫。
- 异步模式：Promise、取消信号、批处理调度与事件驱动观察。
- 错误处理：网络异常、权限拒绝、执行超时、输出不合法等。
- 示例与调试：结合生成型工具目录与执行管线文档，提供可操作的实践建议。

## 项目结构
工具子系统位于 `packages/core/tools`，对外暴露统一的定义、Schema、注册表与执行管线；文档侧由 `docs/tool-catalog.md` 与 `docs/tool-execution-pipeline.md` 描述模型可见工具清单与执行流程。

```mermaid
graph TB
subgraph "SDK 核心"
A["schema.ts<br/>定义 DSL、defineTool、参数/输出 Schema"]
B["json-schema.ts<br/>受控 JSON Schema 子集与校验"]
C["contracts.ts<br/>ToolDefinition、ToolExecutionResult 等契约"]
D["pipeline.ts<br/>ToolExecutionPipeline 执行管线"]
E["registry.ts<br/>ToolRegistry 接口与批次输入/输出"]
end
subgraph "文档"
F["tool-catalog.md<br/>模型可见工具清单"]
G["tool-execution-pipeline.md<br/>执行管线流程图"]
end
A --> B
A --> C
B --> C
C --> D
E --> D
D --> F
D --> G
```

**图示来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)
- [docs/tool-catalog.md:1-800](file://docs/tool-catalog.md#L1-L800)
- [docs/tool-execution-pipeline.md:1-67](file://docs/tool-execution-pipeline.md#L1-L67)

**章节来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)
- [docs/tool-catalog.md:1-800](file://docs/tool-catalog.md#L1-L800)
- [docs/tool-execution-pipeline.md:1-67](file://docs/tool-execution-pipeline.md#L1-L67)

## 核心组件
- 工具定义与 Schema DSL
  - `ValueSchemaSpec`、`ParameterSchemaSpec`、`InferArgs<S>`、`InferValue<S>` 提供作者友好的类型化声明与 TypeScript 类型推导。
  - `defineTool()` 将参数 Schema 编译为原始 JSON Schema，并在执行前进行运行时校验；同时绑定输出 Schema、渲染器与可选展示元数据。
- 受控 JSON Schema 子集
  - 仅允许 `type`、`oneOf`、`properties`、`required`、`additionalProperties`、`items`、`enum`、`const` 及注解字段；不支持的关键词直接拒绝。
  - `validateJsonSchemaValue()` 返回路径化的违规列表，便于上层转换为结构化错误。
- 契约与执行上下文
  - `ToolDefinition`、`ToolExecutionInput`、`ToolRunContext`、`ToolExecutionResult` 等契约定义了工具生命周期、上下文与结果形态。
  - 支持 `projectContent`、`finalizeContent`、`timeoutMs`、`isConcurrencySafe`、`presentCall`、`presentResult` 等扩展点。
- 执行管线
  - `ToolExecutionPipeline` 负责准备、许可、守卫、执行、后置策略、最终内容固定化与结果通知。
  - 支持批处理、取消融合、额外上下文追加、轮次结束标记等。
- 注册表与批次
  - `ToolRegistry` 提供 `register()`、`include()`、`get()`、`getAll()`；批次输入/输出在 `registry.ts` 中定义。

**章节来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

## 架构总览
工具调用的端到端流程如下：
- 模型消息包含工具调用块时，进入 `ctx.tools.execute()` 或 PTC 调度器。
- 管线先运行 `tools/pre-execute` 水线（钩子、权限、沙箱），随后是单调守卫与一次性审批。
- 进入 `tools/execute` 水线（超时、重试、指标等 around-dispatch 包装），再调用注册的 `execute()` 主体。
- 工具体产出后，执行管线对输出进行快照、Schema 校验、渲染与投影；随后运行 `tools/post-execute` 水线（接受、替换、阻断、附加上下文）。
- 最后应用 `finalizeContent`，并通过 `tools/result` 同步通知不可变结果。

```mermaid
flowchart TD
M["助手消息含工具调用块"] --> X["Session 事件 tool/call<br/>执行前记录"]
X --> P1["UI 待处理卡片 presentCall(args)"]
X --> W1["tools/pre-execute 水线<br/>钩子、权限、沙箱"]
W1 --> G["已注册单调守卫<br/>拒绝或弃权；身份受保护"]
G --> |允许| W2["tools/execute 水线<br/>超时、重试、指标"]
G --> |拒绝| R["拒绝或审批未通过<br/>跳过工具体"]
W2 --> T["已注册工具 execute() 主体"]
T --> FS["fs/write-intent 或 fs/edit-intent<br/>仅限 tool-fs 变更"]
T --> EV["工具自有会话事件<br/>todo/write、fs/observed、hook/invoked、hook/result、tool/ptc-dispatch"]
T --> PC["ToolDefinition.projectContent<br/>执行准备的文本与图片"]
PC --> W3["tools/post-execute 水线<br/>接受、阻断、替换、附加上下文"]
W3 --> N["调用管线规范化<br/>pipeline/result 快照抛错变为 isError"]
N --> FC["ToolDefinition.finalizeContent<br/>最后的内容不变量"]
FC --> NR["tools/result 同步通知<br/>冻结权威结果"]
NR --> R2["Session 事件 tool/result<br/>单一模型可见结果"]
R2 --> PR["UI 完成卡片 presentResult(args, result)"]
R2 --> B["工具批次结算<br/>记录的 tool/result 事件完成"]
B --> AC["活跃批次 additionalContexts FIFO<br/>记录工具结果后注入 user/message"]
```

**图示来源**
- [docs/tool-execution-pipeline.md:1-67](file://docs/tool-execution-pipeline.md#L1-L67)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)

## 详细组件分析

### 工具定义与 Schema DSL
- 作者使用 `ValueSchemaSpec` 声明任意 JSON 根节点的类型；对象必须显式声明 `additionalProperties`。
- 参数 Schema 是隐式开放对象根，必填性通过属性上的 `required: true` 标注。
- `defineTool()` 在定义期编译参数与输出 Schema，并绑定 `execute`、`render`、`presentationMeta`、`presentCall`、`presentResult`、`isConcurrencySafe` 等回调。
- 类型推导：`InferArgs<S>` 依据每属性的必填标记生成必填和可选键；`InferValue<S>` 保留字面量约束与对象开放性，最多 16 层容器深度，之后回退为 `JsonValue`。
- 默认值与示例：`default`、`examples` 作为注解存在，不参与运行时校验；`default` 必须为无损 JSON。

```mermaid
classDiagram
class ValueSchemaSpec {
+string|number|integer|boolean|null|array|object|json|oneOf
+description?
+title?
+default?
+examples?
}
class ParameterSchemaSpec {
+[key : string] : ParameterPropertySpec
}
class DefineToolOptions {
+name
+description
+parameters
+output.schema
+output.render()
+output.presentationMeta()?
+deferLoading?
+timeoutMs?
+guidance?
+isConcurrencySafe()?
+execute()
+projectContent()?
+finalizeContent()?
+presentCall()?
+presentResult()?
}
ValueSchemaSpec <|-- ParameterPropertySpec
DefineToolOptions --> ParameterSchemaSpec : "parameters"
DefineToolOptions --> ValueSchemaSpec : "output.schema"
```

**图示来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)

**章节来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [docs/subsystems/tools.zh.md:143-198](file://docs/subsystems/tools.zh.md#L143-L198)

### 受控 JSON Schema 子集与校验
- 支持的关键词：`type`、`oneOf`、`properties`、`required`、`additionalProperties`、`items`、`enum`、`const` 及注解。
- 不支持的关键词会抛出 `JsonSchemaError`；`assertSupportedJsonSchema()` 用于断言。
- 值校验：`validateJsonSchemaValue()` 以栈安全方式遍历 schema/value，返回路径化违规数组。
- 对象根约束：`assertObjectJsonSchema()` 要求 `type: 'object'`。

```mermaid
flowchart TD
S["传入原始 JSON Schema"] --> V["断言受控子集<br/>assertSupportedJsonSchema()"]
V --> |通过| C["编译/校验参数或输出 Schema"]
V --> |失败| E["抛出 JsonSchemaError"]
C --> A["validateJsonSchemaValue(schema, value, path)"]
A --> R{"违规列表为空?"}
R --> |是| OK["通过"]
R --> |否| ERR["返回违规路径列表"]
```

**图示来源**
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)

**章节来源**
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)

### 工具注册表与查询
- `ToolRegistry` 提供：
  - `register(tool)`：添加一个工具，返回精确的释放函数。
  - `include(registry)`：引入另一个注册表的条目，每次查询读取其最新状态。
  - `get(name, scope?)`：按作用域解析单个条目。
  - `getAll(scope?)`：列出当前作用域可见的所有条目。
- 注册表不负责批次执行；所有批次由 `ctx.tools.execute()` 运行。
- 模型可见工具清单由 `docs/tool-catalog.md` 生成与维护。

```mermaid
classDiagram
class ToolRegistry {
+register(tool) () => void
+include(registry) () => void
+get(name, scope?) ToolDefinition | undefined
+getAll(scope?) readonly ToolDefinition[]
}
class ToolDefinition {
+name
+description
+parameters
+output
+execute()
+projectContent()?
+finalizeContent()?
+timeoutMs?
+guidance?
+isConcurrencySafe()?
+presentCall()?
+presentResult()?
}
ToolRegistry --> ToolDefinition : "管理"
```

**图示来源**
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)

**章节来源**
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)
- [docs/tool-catalog.md:1-800](file://docs/tool-catalog.md#L1-L800)

### 执行管线与批处理
- `ToolExecutionPipeline` 提供：
  - `prepare(input)`：准备执行，运行 `tools/pre-execute` 水线与审批、守卫。
  - `dispatch(exec)`：运行 `tools/execute` 水线并调用工具体，规范化结果。
  - `complete(exec, outcome)`：运行 `tools/post-execute`、应用 `finalizeContent`、通知 `tools/result`。
  - `executionMode(exec)`：根据 `isConcurrencySafe` 决定独占或并行。
- 批处理输入/输出在 `registry.ts` 中定义，支持 `maxParallelToolCalls`、`agent`、`toolStep`、`log` 等。
- 取消融合：调用方 `AbortSignal` 与管线内部信号融合，确保未启动即中止、已启动则排空至静默后再报告中止。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Pipeline as "ToolExecutionPipeline"
participant Registry as "ToolRegistry"
participant Tool as "ToolDefinition.execute()"
participant Policy as "pre/post 水线"
Caller->>Pipeline : prepare(ToolExecutionInput)
Pipeline->>Policy : tools/pre-execute
Policy-->>Pipeline : allow/deny/ask/cancel
alt ask
Pipeline->>Caller : 审批请求
Caller-->>Pipeline : allowed-once / rejected / cancelled / unavailable
end
Pipeline->>Registry : get(name, agent, toolStep)
Registry-->>Pipeline : ToolDefinition
Pipeline->>Pipeline : 单调守卫 checkGuards()
Pipeline->>Pipeline : dispatch()
Pipeline->>Policy : tools/execute
Policy->>Tool : execute(arguments, exec)
Tool-->>Policy : 返回值
Policy-->>Pipeline : 规范化结果
Pipeline->>Pipeline : complete()
Pipeline->>Policy : tools/post-execute
Policy-->>Pipeline : accept/block/replace
Pipeline->>Pipeline : finalizeContent()
Pipeline-->>Caller : 冻结结果 + tools/result 通知
```

**图示来源**
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

**章节来源**
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

### 返回值处理与流式上下文
- 成功结果：
  - 对返回值进行无损快照与 Schema 校验，失败抛出 `ToolOutputError`。
  - 调用 `output.render()` 生成模型可见内容，`output.presentationMeta()` 生成展示元数据。
  - 结果被冻结，并通过 `tools/result` 同步通知。
- 失败结果：
  - 工具体或策略抛出的错误会被规范化为 `isError` 结果，携带 `error.message` 与可选 `info`。
  - 审批拒绝、守卫拒绝、未知工具等都会产生可路由的错误身份。
- 流式上下文：
  - 工具体可通过 `exec.deferContext()` 追加后续用户消息，在 `tool/result` 后由循环追加到活跃批次 FIFO。
  - 后置策略也可附加 `additionalContexts`，阻塞决策时可显式携带上下文。

**章节来源**
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)

### 权限控制与作用域限制
- 访问权限检查：
  - `tools/pre-execute` 水线承载钩子、权限与沙箱策略。
  - 审批服务（`ctx.approval`）在需要时发起一次性审批；无审批通道或无 Agent 时降级为拒绝。
- 作用域限制：
  - 注册表按作用域解析条目；`include()` 动态引入其他注册表，源保持所有权。
  - 单调守卫（`checkGuards`）在 `tools/pre-execute` 之后、工具体之前评估，返回拒绝理由或结构化错误身份。
- 安全策略：
  - 拒绝类决策携带 `reason` 与可选 `info`，模型可见内容为错误文本，结构化信息用于审计与诊断。

**章节来源**
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)

### 异步处理模式
- Promise：
  - `execute()` 返回 Promise；管线保证不会放弃已启动的 Promise，但无法硬杀同进程代码。
- 取消信号：
  - 调用方 `AbortSignal` 与管线内部信号融合；未启动即中止，已启动则排空至静默。
  - 非分类取消（如 `AbortError`）会被映射为 `ABORTED` 或 `ABORTED_BEFORE_DISPATCH`。
- 事件驱动：
  - `tools/result` 同步通知冻结结果；监听器抛错会被捕获并记录警告。
  - 工具体可通过 `deferContext()` 追加上下文，最终由循环追加到批次。

**章节来源**
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)

## 依赖关系分析
- `schema.ts` 依赖 `json-schema.ts` 进行 Schema 编译与校验，并导出 `defineTool()`、`validateArgs()`、`parameterSchemaSpecToJsonSchema()`、`valueSchemaSpecToJsonSchema()`。
- `contracts.ts` 定义工具契约与错误类型，供 `pipeline.ts` 与 `registry.ts` 使用。
- `pipeline.ts` 依赖 `contracts.ts`、`json-schema.ts` 与外部水线/审批服务，实现完整的执行流程。
- `registry.ts` 定义注册表接口与批次输入/输出，供上层编排。

```mermaid
graph LR
Schema["schema.ts"] --> JSON["json-schema.ts"]
Schema --> Contracts["contracts.ts"]
JSON --> Contracts
Contracts --> Pipeline["pipeline.ts"]
Registry["registry.ts"] --> Pipeline
Pipeline --> Contracts
```

**图示来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

**章节来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/json-schema.ts:1-657](file://packages/core/tools/src/json-schema.ts#L1-L657)
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

## 性能与并发特性
- 并发模式：
  - `isConcurrencySafe(args)` 返回 `true` 时，调用可加入并行组；否则独占执行。
  - 批处理支持 `maxParallelToolCalls` 限制并发度；程序调用限制独立。
- 取消与排空：
  - 取消不会放弃已启动的 Promise；已启动体需排空至静默后再报告中止。
- 快照与冻结：
  - 参数与返回值均进行无损快照与冻结，避免副作用与意外修改。
- 投影与渲染：
  - `render()` 与 `presentationMeta()` 的结果被快照并冻结；投影失败会转化为输出错误。

**章节来源**
- [packages/core/tools/src/schema.ts:1-650](file://packages/core/tools/src/schema.ts#L1-L650)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [packages/core/tools/src/registry.ts:1-112](file://packages/core/tools/src/registry.ts#L1-L112)

## 错误处理策略
- 参数错误：
  - `ToolArgsError`（`INVALID_ARGS`）：参数不符合 Schema，抛出并返回错误结果，模型可据此修正。
- 输出错误：
  - `ToolOutputError`（`INVALID_TOOL_OUTPUT`）：返回值或投影不符合输出 Schema，抛出并转为错误结果。
- 未知工具：
  - `ToolNotFoundError`（`UNKNOWN_TOOL`）：名称无法解析为可用定义，抛出并路由为错误。
- 上下文缺失：
  - `ToolContextUnavailableError`（`TOOL_CONTEXT_UNAVAILABLE`）：缺少必要上下文（如 Agent、服务、回合）。
- 审批与守卫：
  - 审批拒绝/取消/不可用映射为 `APPROVAL_REJECTED`、`APPROVAL_CANCELLED`、`APPROVAL_UNAVAILABLE`。
  - 守卫拒绝携带 `reason` 与可选 `info`，模型可见内容为错误文本。
- 取消与超时：
  - 未启动即中止：`ABORTED_BEFORE_DISPATCH`。
  - 已启动后中止：`ABORTED`。
  - 超时由 `@deepseek-ai/dsh-tool-call-timeout-policy`（`tools/execute` 包装）执行，工具需协作响应 `exec.signal`。

**章节来源**
- [packages/core/tools/src/contracts.ts:1-435](file://packages/core/tools/src/contracts.ts#L1-L435)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)
- [docs/tool-execution-pipeline.md:1-67](file://docs/tool-execution-pipeline.md#L1-L67)

## 调试与排错指南
- 查看模型可见工具清单：
  - 使用 `docs/tool-catalog.md` 了解每个工具的参数 Schema、依赖与写入影响。
- 定位执行问题：
  - 关注 `tools/pre-execute`、`tools/execute`、`tools/post-execute` 三个水线的决策与抛错。
  - 检查 `tools/result` 观察者是否抛错；管线会记录警告但不中断主流程。
- 参数与输出校验：
  - 若出现 `INVALID_ARGS`，检查 `parameters` 中的必填项、枚举、常量与类型。
  - 若出现 `INVALID_TOOL_OUTPUT`，检查 `output.schema` 与 `render()`/`presentationMeta()` 的返回值。
- 权限与审批：
  - 若出现 `APPROVAL_*` 错误，确认审批服务是否挂载、Agent 是否存在、渠道是否可用。
- 取消与超时：
  - 若出现 `ABORTED*`，检查调用方 `AbortSignal` 与工具体是否协作响应 `exec.signal`。
  - 若声明了 `timeoutMs`，确保工具体在信号中止后能到达静默。

**章节来源**
- [docs/tool-catalog.md:1-800](file://docs/tool-catalog.md#L1-L800)
- [docs/tool-execution-pipeline.md:1-67](file://docs/tool-execution-pipeline.md#L1-L67)
- [packages/core/tools/src/pipeline.ts:1-877](file://packages/core/tools/src/pipeline.ts#L1-L877)

## 结论
DeepSeek Harness SDK 的工具调用 API 通过统一的 Schema DSL、严格的受控 JSON Schema 子集、完善的执行管线与注册表抽象，提供了从参数校验、权限控制、异步处理到错误传播的完整能力。开发者应：
- 使用 `defineTool()` 声明类型化参数与输出，并确保 `render()` 与 `presentationMeta()` 返回无损 JSON。
- 在工具体中协作响应 `exec.signal`，配合 `timeoutMs` 实现可停歇的超时。
- 利用 `isConcurrencySafe()` 谨慎启用并行，避免共享可变状态。
- 借助 `tools/pre-execute`、`tools/post-execute` 与单调守卫实现权限与策略。
- 通过 `deferContext()` 与 `additionalContexts` 管理流式上下文，确保最终结果冻结且可审计。