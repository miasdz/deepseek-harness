# 工具输出与UI展示

<cite>
**本文引用的文件**   
- [packages/core/tools/src/presentation.ts](file://packages/core/tools/src/presentation.ts)
- [docs/subsystems/tools.md](file://docs/subsystems/tools.md)
- [packages/llm/llm/src/types.ts](file://packages/llm/llm/src/types.ts)
- [scripts/gen-doc-graphs.ts](file://scripts/gen-doc-graphs.ts)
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

## 简介
本指南面向“工具输出与UI展示”的开发工作，聚焦以下目标：
- 解释 `ToolOutputDefinition` 接口设计，包括 schema 规范、`render` 函数与 `presentationMeta` 投影机制。
- 说明 `presentCall` 与 `presentResult` 的调用时机与返回值约定，覆盖待处理状态与完成状态的自定义展示。
- 提供多种 UI 视图示例（卡片、表格、图表等）的实现思路与落地方式。
- 说明内容块 `ContentBlock` 的结构与渲染规则。
- 给出响应式设计与性能优化建议。

## 项目结构
围绕工具输出与展示的代码主要位于 core tools 包与 LLM 类型定义中：
- 工具输出契约与呈现词汇表：`packages/core/tools/src/presentation.ts`
- 工具子系统文档与执行管线说明：`docs/subsystems/tools.md`
- 内容块类型定义：`packages/llm/llm/src/types.ts`
- 工具执行流程图生成脚本（用于可视化调用链）：`scripts/gen-doc-graphs.ts`

```mermaid
graph TB
A["工具定义<br/>ToolDefinition"] --> B["输出契约<br/>ToolOutputDefinition"]
B --> C["schema: JsonSchemaNode"]
B --> D["render(args, value): ContentBlock[]"]
B --> E["presentationMeta?(args, value): JsonValue"]
A --> F["presentCall(args): ToolCallView"]
A --> G["presentResult(args, result): ToolResultView"]
H["内容块<br/>ContentBlock"] --> I["文本/推理/图片/文件/工具调用等"]
J["执行管线<br/>ctx.tools.execute()"] --> K["pre-execute → guards → execute → post-execute → finalize"]
K --> L["presentResult"]
```

**图示来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)
- [packages/core/tools/src/presentation.ts:1-390](file://packages/core/tools/src/presentation.ts#L1-L390)
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

**章节来源**
- [docs/subsystems/tools.md:1-110](file://docs/subsystems/tools.md#L1-L110)
- [packages/core/tools/src/presentation.ts:1-390](file://packages/core/tools/src/presentation.ts#L1-L390)
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

## 核心组件
- `ToolOutputDefinition`：声明工具的“规范化输出契约”，包含 JSON Schema 校验、纯投影渲染以及可选的可重放展示元数据投影。
- `ToolDefinition`：注册工具的核心类型，包含参数 schema、执行函数、内容投影/最终化回调、超时、并发安全、以及 `presentCall` / `presentResult` 两个 UI 呈现钩子。
- `ToolCallView` / `ToolResultView`：提供者无关的“渲染意图”词汇表，分别描述待处理与已完成状态的 UI 呈现。
- `ContentBlock`：LLM 层的内容块联合类型，作为 `render` 与 `presentResult` 的通用内容载体。

关键要点：
- `output.schema` 是运行时强制校验的原始 JSON Schema 子集；`output.render` 必须返回稳定的 `ContentBlock[]`。
- `output.presentationMeta` 是纯函数，用于原生与嵌套调用的可重放展示；它不进入模型请求，仅随结果持久化并在 UI 侧消费。
- `presentCall` 与 `presentResult` 必须是纯函数且无副作用，因为 UI 可能在实时流和会话回放中调用它们。

**章节来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)
- [packages/core/tools/src/presentation.ts:1-390](file://packages/core/tools/src/presentation.ts#L1-L390)
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

## 架构总览
下图展示了从模型发起工具调用到 UI 呈现的关键路径，包括 `presentCall` 与 `presentResult` 的接入点。

```mermaid
sequenceDiagram
participant Model as "模型"
participant Executor as "执行管线<br/>ctx.tools.execute()"
participant Tool as "工具实现"
participant Renderer as "渲染器<br/>output.render"
participant Meta as "投影器<br/>output.presentationMeta"
participant UI as "UI 桥接"
Model->>Executor : "批量工具调用"
Executor->>Tool : "execute(args, exec)"
Tool-->>Executor : "规范化值"
Executor->>Renderer : "render(args, value)"
Renderer-->>Executor : "ContentBlock[]"
Executor->>Meta : "presentationMeta(args, value)"
Meta-->>Executor : "JsonValue"
Executor->>UI : "presentCall(args)"
UI-->>Model : "待处理卡片"
Executor->>UI : "presentResult(args, result)"
UI-->>Model : "完成卡片"
```

**图示来源**
- [scripts/gen-doc-graphs.ts:1882-1917](file://scripts/gen-doc-graphs.ts#L1882-L1917)
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)

## 详细组件分析

### ToolOutputDefinition：schema 与 render
- `schema`：原始 JSON Schema 子集，用于对成功返回值进行严格校验。空注解节点表示无约束的无损 JSON。
- `render`：纯函数，将已验证的参数与规范化值投影为 `ContentBlock[]`。该数组将被 UI 直接消费，并可在后续策略或最终化阶段被替换。
- `presentationMeta`：可选的纯投影函数，返回可序列化的 `JsonValue`，用于在原生与嵌套调用中提供可重放的展示元数据。

```mermaid
flowchart TD
Start(["开始"]) --> Validate["校验 output.schema"]
Validate --> Valid{"校验通过?"}
Valid --> |否| Fail["抛出无效输出错误"]
Valid --> |是| Render["render(args, value) -> ContentBlock[]"]
Render --> Meta["presentationMeta?(args, value) -> JsonValue"]
Meta --> Done(["完成"])
Fail --> Done
```

**图示来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)

**章节来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)

### presentationMeta：投影机制与可重放展示
- 作用：把结构化但无法无损放入模型可见文本的数据（如搜索来源、读取窗口信息、Web 检索摘要）投影到 `meta` 字段，供 UI 在回放与实时路径下消费。
- 特点：纯函数、无副作用、可序列化；不参与模型请求，仅随结果持久化。
- 典型用法：
  - Web 检索：投影 `sources`、`answer`、`truncated` 等结构化字段。
  - 文件读取：投影 `path`、`offset`、`lines`、`totalLines`、`lang` 等字段，使 UI 能渲染带行号的代码视图。
  - 搜索：投影 `shape`、`files`/`paths`、`truncated`、`total` 等字段，区分匹配分组与路径列表。

```mermaid
classDiagram
class ToolOutputDefinition {
+schema : JsonSchemaNode
+render(args, value) : ContentBlock[]
+presentationMeta?(args, value) : JsonValue
}
class PresentationMetaUsage {
+webSearch : sources, answer, truncated
+readFile : path, offset, lines, totalLines, lang
+search : shape, files/paths, truncated, total
}
ToolOutputDefinition --> PresentationMetaUsage : "投影到 meta"
```

**图示来源**
- [packages/core/tools/src/presentation.ts:208-389](file://packages/core/tools/src/presentation.ts#L208-L389)

**章节来源**
- [packages/core/tools/src/presentation.ts:208-389](file://packages/core/tools/src/presentation.ts#L208-L389)

### presentCall 与 presentResult：待处理与完成状态
- `presentCall(args)`：返回 `ToolCallView`，描述待处理状态的卡片（通用、终端、差异）。若未实现，回退为默认卡片（标题=工具名，输入=原始参数）。
- `presentResult(args, result)`：返回 `ToolResultView`，描述完成状态的卡片（通用、终端、差异、搜索、读取、Web）。若未实现，保留待处理标题并渲染原始结果内容。
- 两者都必须是纯函数，因为 UI 会在实时流与回放中调用。

```mermaid
flowchart TD
CallStart["工具调用开始"] --> PresentCall["presentCall(args)"]
PresentCall --> PendingCard["待处理卡片"]
Execute["execute(args, exec)"] --> Result["规范化结果"]
Result --> PresentResult["presentResult(args, result)"]
PresentResult --> CompletedCard["完成卡片"]
```

**图示来源**
- [docs/subsystems/tools.md:92-110](file://docs/subsystems/tools.md#L92-L110)

**章节来源**
- [docs/subsystems/tools.md:92-110](file://docs/subsystems/tools.md#L92-L110)

### 内容块 ContentBlock：结构与渲染规则
- `ContentBlock` 是合并可扩展的内容块联合类型，键为 `type`，支持文本、推理、图片、文件、工具调用等。
- 渲染规则：
  - UI 应基于 `type` 分派渲染，未知类型应降级处理。
  - 工具 `render` 返回的 `ContentBlock[]` 可直接进入 UI 渲染管线。
  - 在 `post-execute` 与 `finalizeContent` 阶段，内容可被策略或工具最终化回调替换。

```mermaid
classDiagram
class ContentBlockMap {
+"text" : TextBlock
+"reasoning" : ReasoningBlock
+"image" : ImageBlock
+"file" : FileBlock
+"tool-call" : ToolCallBlock
+"tool-addition" : ToolAdditionBlock
+"tool-removal" : ToolRemovalBlock
}
class ContentBlock {
+type : keyof ContentBlockMap
}
ContentBlockMap --> ContentBlock : "联合类型"
```

**图示来源**
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

**章节来源**
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

### UI 视图示例：卡片、表格、图表
- 卡片视图：
  - 通用卡片：`GenericCallView` / `GenericResultView`，适合大多数工具。
  - 终端卡片：`TerminalCallView` / `TerminalResultView`，适合命令执行。
  - 差异卡片：`DiffCallView` / `DiffResultView`，适合文件创建/修改。
- 表格视图：
  - 使用 `GenericResultView.content` 中的文本/文件块，结合 UI 组件将结构化数据（如搜索结果）渲染为表格。
- 图表视图：
  - 使用 `GenericResultView.content` 中的文本块承载 JSON 或 Markdown，由前端图表库解析渲染。
- 搜索与 Web：
  - `SearchResultView` 与 `WebResultView` 提供结构化字段，UI 可据此渲染分组匹配、路径列表或引用卡片。

```mermaid
classDiagram
class GenericCallView {
+card : 'generic'
+title : string
+kind? : ToolCallKind
+rawInput? : unknown
+content? : ContentBlock[]
+locations? : FileLocation[]
}
class TerminalCallView {
+card : 'terminal'
+title : string
+description? : string
+cwd? : string
}
class DiffCallView {
+card : 'diff'
+title : string
+diffs : FileDiff[]
+locations? : FileLocation[]
}
class SearchResultView {
+card : 'search'
+shape : 'matches'|'paths'
+title? : string
+files? : SearchFileMatches[]
+paths? : string[]
+truncated : boolean
+total : number
}
class ReadResultView {
+card : 'read'
+title? : string
+path : string
+offset : number
+lines : ReadFileLine[]
+totalLines : number
+lang? : string
+content? : ContentBlock[]
}
class WebResultView {
+card : 'web'
+kind : 'search'|'fetch'
+title? : string
+sources? : WebSource[]
+answer? : string
+url? : string
+statusCode? : number
+truncated : boolean
}
```

**图示来源**
- [packages/core/tools/src/presentation.ts:46-389](file://packages/core/tools/src/presentation.ts#L46-L389)

**章节来源**
- [packages/core/tools/src/presentation.ts:46-389](file://packages/core/tools/src/presentation.ts#L46-L389)

## 依赖关系分析
- `ToolOutputDefinition` 依赖 JSON Schema 子集进行校验，并通过 `render` 产出 `ContentBlock[]`。
- `presentCall` / `presentResult` 依赖 `ToolCallView` / `ToolResultView` 词汇表，UI 桥接根据 `card` 字段分派渲染。
- `ContentBlock` 来自 LLM 层，作为跨模块的内容载体。
- 执行管线在 `presentCall` 与 `presentResult` 之间协调，确保待处理与完成状态的一致性。

```mermaid
graph LR
Schema["JSON Schema 子集"] --> Output["ToolOutputDefinition"]
Output --> Render["render -> ContentBlock[]"]
Output --> Meta["presentationMeta -> JsonValue"]
Call["presentCall"] --> ViewCall["ToolCallView"]
Result["presentResult"] --> ViewResult["ToolResultView"]
ViewCall --> UI["UI 桥接"]
ViewResult --> UI
Render --> UI
```

**图示来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)
- [packages/core/tools/src/presentation.ts:1-390](file://packages/core/tools/src/presentation.ts#L1-L390)
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

**章节来源**
- [docs/subsystems/tools.md:13-110](file://docs/subsystems/tools.md#L13-L110)
- [packages/core/tools/src/presentation.ts:1-390](file://packages/core/tools/src/presentation.ts#L1-L390)
- [packages/llm/llm/src/types.ts:140-157](file://packages/llm/llm/src/types.ts#L140-L157)

## 性能考虑
- 保持 `render` 与 `presentationMeta` 为纯函数，避免 I/O 与副作用，便于缓存与回放。
- 控制 `ContentBlock[]` 的大小，避免一次性渲染超大内容；必要时分页或使用懒加载。
- 对 `presentationMeta` 返回的 `JsonValue` 做最小化序列化，减少持久化体积。
- 在 UI 层对大列表（如搜索结果）采用虚拟滚动与增量渲染。
- 利用 `truncated`/`total` 字段提示截断，避免 UI 误认为结果完整。

[本节为通用指导，无需具体文件分析]

## 故障排查指南
- 校验失败：当 `output.schema` 校验失败时，会走工具错误路径，检查返回值是否符合 schema。
- 渲染失败：`render` 抛错会导致 JSON-safe 的 `isError` 结果，检查 `ContentBlock[]` 的构造逻辑。
- 投影失败：`presentationMeta` 抛错同样会被捕获为 `isError`，确保其返回可序列化 JSON。
- 呈现钩子：`presentCall` / `presentResult` 抛错会影响 UI 展示，确保其为纯函数且不依赖外部状态。

**章节来源**
- [docs/subsystems/tools.md:560-600](file://docs/subsystems/tools.md#L560-L600)

## 结论
通过 `ToolOutputDefinition` 的 schema 校验、`render` 投影与 `presentationMeta` 可重放元数据，配合 `presentCall` / `presentResult` 的纯函数呈现钩子，系统实现了工具输出的标准化与 UI 的灵活定制。遵循本文的设计与优化建议，可以在不同平台与设备上提供一致、高性能的工具调用体验。

[本节为总结性内容，无需具体文件分析]