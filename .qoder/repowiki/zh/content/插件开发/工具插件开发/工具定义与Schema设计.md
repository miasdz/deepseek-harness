# 工具定义与Schema设计

<cite>
**本文引用的文件**   
- [contracts.ts](file://packages/core/tools/src/contracts.ts)
- [schema.ts](file://packages/core/tools/src/schema.ts)
- [json-schema.ts](file://packages/core/tools/src/json-schema.ts)
- [pipeline.ts](file://packages/core/tools/src/pipeline.ts)
- [tools.md](file://docs/subsystems/tools.md)
- [tools.zh.md](file://docs/subsystems/tools.zh.md)
- [adding-a-tool.md](file://docs/cookbook/adding-a-tool.md)
- [2026-06-11-runtime-arg-validation.md](file://.agents/notes/archived/architecture/2026-06-11-runtime-arg-validation.md)
- [2026-07-20-unified-json-value-schema-dsl.md](file://.agents/notes/archived/architecture/2026-07-20-unified-json-value-schema-dsl.md)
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
10. [附录：完整示例路径与最佳实践](#附录完整示例路径与最佳实践)

## 简介

本文面向工具作者和系统集成者，说明 DeepSeek Harness 中“工具定义”与“JSON Schema DSL”的设计、编译、校验与错误处理。重点包括：

- `ToolDefinition` 接口的语义，尤其是 `name`、`description`、`parameters`、`output`、`execute`、`timeoutMs`、`isConcurrencySafe`、`presentCall`、`presentResult` 等字段。
- 统一 JSON 值 Schema DSL 的声明方式，包括字符串、数字、整数、布尔、空值、数组、对象、任意 JSON 以及 `oneOf`。
- 参数必填、默认值、枚举、常量、嵌套对象开放性和数组项约束。
- 从作者侧 schema 到原始 JSON Schema 的编译过程。
- 运行时参数校验、输出值校验、错误分类与模型可修正的错误结果。
- 向后兼容、描述编写、参数分组和并发安全等最佳实践。

该文档不直接粘贴实现代码；需要查看具体实现时，请通过“章节来源”中的文件路径定位源码。

## 项目结构

工具定义与 Schema 的核心位于 `packages/core/tools` 包中，由三个相互协作的文件构成：

| 文件 | 职责 |
|---|---|
| [contracts.ts](file://packages/core/tools/src/contracts.ts) | 定义 `ToolDefinition`、`ToolSchema`、`ToolOutputDefinition`、执行输入、执行结果、错误类型和注册表相关契约。 |
| [schema.ts](file://packages/core/tools/src/schema.ts) | 提供作者侧 JSON 值 Schema DSL、参数推导、参数 schema 编译、`defineTool`、参数校验和面向模型的 schema 投影。 |
| [json-schema.ts](file://packages/core/tools/src/json-schema.ts) | 定义受支持的原始 JSON Schema 子集、schema 断言、值校验器和结构化错误。 |
| [pipeline.ts](file://packages/core/tools/src/pipeline.ts) | 在工具执行管线中对成功返回值应用 `output.schema` 校验。 |

```mermaid
graph TB
A["工具作者<br/>定义 ToolDefinition"] --> B["schema.ts<br/>defineTool 与参数编译"]
B --> C["json-schema.ts<br/>原始 JSON Schema 子集与校验器"]
B --> D["contracts.ts<br/>ToolDefinition 契约"]
E["工具注册表与管线<br/>pipeline.ts"] --> F["输出值校验<br/>output.schema"]
F --> G["渲染器与展示元数据"]
D --> E
C --> E
```

**图表来源** 
- [schema.ts:439-649](file://packages/core/tools/src/schema.ts#L439-L649)
- [json-schema.ts:31-74](file://packages/core/tools/src/json-schema.ts#L31-L74)
- [contracts.ts:17-139](file://packages/core/tools/src/contracts.ts#L17-L139)
- [pipeline.ts:620-635](file://packages/core/tools/src/pipeline.ts#L620-L635)

**章节来源**
- [schema.ts:1-12](file://packages/core/tools/src/schema.ts#L1-L12)
- [json-schema.ts:1-12](file://packages/core/tools/src/json-schema.ts#L1-L12)
- [contracts.ts:1-12](file://packages/core/tools/src/contracts.ts#L1-L12)

## 核心组件

### ToolDefinition 接口

`ToolDefinition` 表示一个已注册的工具。它继承 `ToolSchema`，并补充执行、输出、超时、并发、呈现和最终化回调。

| 字段或方法 | 类型或语义 | 说明 |
|---|---|---|
| `name` | 字符串 | 工具名称，必须唯一。 |
| `description` | 字符串 | 发送给模型的描述，用于帮助模型选择工具和填写参数。 |
| `parameters` | 记录类型 | 由 DSL 编译后的隐式开放对象根参数 schema。 |
| `output` | `ToolOutputDefinition` | 必需。声明规范输出 schema 以及渲染和可选展示元数据投影。 |
| `execute` | 函数 | 接收已验证的参数和执行上下文，返回规范 JSON 值。 |
| `projectContent` | 可选函数 | 在结果策略前安装执行准备内容。 |
| `finalizeContent` | 可选函数 | 在最终材料化前同步转换模型可见内容。 |
| `timeoutMs` | 可选数字 | 毫秒级协作超时预算，不得发送到模型。 |
| `guidance` | 可选对象 | 历史系统提示引导，新工具应优先使用 `description` 和参数描述。 |
| `isConcurrencySafe` | 可选函数 | 纯分类器，仅返回精确 `true` 时允许与兄弟调用并行。 |
| `presentCall` | 可选函数 | 根据已解析参数生成待处理状态视图。 |
| `presentResult` | 可选函数 | 根据参数和完成结果生成完成状态视图。 |

`ToolSchema` 是面向模型的投影基础，包含 `name`、`description`、`parameters`，并可携带 `deferLoading`。注册表和管线只暴露这些字段，不会把执行或展示回调泄漏到协议上。

**章节来源**
- [contracts.ts:17-25](file://packages/core/tools/src/contracts.ts#L17-L25)
- [contracts.ts:55-139](file://packages/core/tools/src/contracts.ts#L55-L139)
- [schema.ts:644-649](file://packages/core/tools/src/schema.ts#L644-L649)

### 统一 JSON 值 Schema DSL

DSL 同时服务于工具参数和工具输出。作者侧类型包括：

| 作者侧节点 | 用途 |
|---|---|
| `string` | 字符串，支持 `enum` 和 `const`。 |
| `number` | 有限 JSON 数字，支持 `enum` 和 `const`。 |
| `integer` | 整数，支持 `enum` 和 `const`。 |
| `boolean` | 布尔，支持 `enum` 和 `const`。 |
| `null` | 空值，支持 `enum` 和 `const`。 |
| `array` | 数组，`items` 省略时表示任意无损 JSON 元素。 |
| `object` | 显式对象，必须声明 `additionalProperties: true | false`。 |
| `json` | 作者侧糖语法，表示注解型无约束原始 schema。 |
| `oneOf` | 恰好匹配一个分支的联合，至少两个分支。 |

通用注解包括 `description`、`title`、`default` 和 `examples`。其中 `default` 和 `examples` 是非校验注解，必须是无损 JSON 数据。

参数 schema 是一个隐式开放对象属性映射；每个属性的必填性由自身 `required: true` 决定。

**章节来源**
- [schema.ts:12-107](file://packages/core/tools/src/schema.ts#L12-L107)
- [tools.zh.md:145-149](file://docs/subsystems/tools.zh.md#L145-L149)

### 原始 JSON Schema 子集

原始 schema 是协议和校验使用的形式。受支持的关键字包括：

| 关键字 | 作用 |
|---|---|
| `type` | 单一类型：`object`、`array`、`string`、`number`、`integer`、`boolean`、`null`。 |
| `oneOf` | 至少两个分支，值必须恰好匹配其中一个。 |
| `properties` | 对象属性 schema。 |
| `required` | 必填属性名列表。 |
| `additionalProperties` | 是否允许未声明属性。 |
| `items` | 数组项 schema。 |
| `enum` | 标量允许值集合。 |
| `const` | 标量唯一允许值。 |
| `description`、`title`、`default`、`examples` | 注解，不参与校验。 |

不受支持或位置错误的关键字会被拒绝，而不是静默忽略。

**章节来源**
- [json-schema.ts:1-12](file://packages/core/tools/src/json-schema.ts#L1-L12)
- [json-schema.ts:31-56](file://packages/core/tools/src/json-schema.ts#L31-L56)
- [json-schema.ts:76-88](file://packages/core/tools/src/json-schema.ts#L76-L88)

## 架构总览

工具定义的生命周期分为四个阶段：

1. **作者声明**：使用 `ValueSchemaSpec` 和 `ParameterSchemaSpec` 声明参数与输出。
2. **编译期**：`parameterSchemaSpecToJsonSchema()` 和 `valueSchemaSpecToJsonSchema()` 将作者 schema 编译为受支持的原始 JSON Schema。
3. **定义期**：`defineTool()` 快照参数 schema、输出 schema，并包装 `execute`、`presentCall`、`presentResult` 和 `isConcurrencySafe`。
4. **运行期**：调用前校验参数；成功后校验输出；渲染器生成模型内容；可选展示元数据供界面回放。

```mermaid
flowchart TD
A["作者声明<br/>parameters 与 output.schema"] --> B["编译参数 schema"]
A --> C["编译输出 schema"]
B --> D["defineTool 包装 execute"]
C --> D
D --> E["调用前 validateArgs"]
E --> F{"参数有效？"}
F --> |否| G["抛出 ToolArgsError"]
F --> |是| H["执行用户 execute"]
H --> I["管线校验 output.schema"]
I --> J{"输出有效？"}
J --> |否| K["抛出 ToolOutputError"]
J --> |是| L["渲染 content 与 presentationMeta"]
```

**图表来源** 
- [schema.ts:439-459](file://packages/core/tools/src/schema.ts#L439-L459)
- [schema.ts:557-636](file://packages/core/tools/src/schema.ts#L557-L636)
- [pipeline.ts:620-635](file://packages/core/tools/src/pipeline.ts#L620-L635)

## 详细组件分析

### 参数编译流程

参数编译采用显式任务栈，避免深层递归导致 JavaScript 调用栈溢出。编译器会：

- 检查属性是否为合法 schema 记录。
- 收集 `required: true` 的属性键。
- 检测循环引用。
- 将注解复制到原始 schema。
- 将 `oneOf`、`object`、`array`、标量和 `json` 转换为受支持的原始节点。
- 对 `object` 强制要求显式 `additionalProperties`。
- 对 `oneOf` 要求至少两个分支且不允许与 `type` 同时声明。
- 对 `enum` 和 `const` 做类型正确性检查。

```mermaid
flowchart TD
Start["开始编译参数"] --> CheckRecord["检查属性是否为 schema 记录"]
CheckRecord --> Required["收集 required:true 的键"]
Required --> Cycle["检测循环引用"]
Cycle --> Type{"节点类型"}
Type --> |oneOf| OneOf["校验 oneOf 分支数量与 sibling 关键字"]
Type --> |object| ObjectNode["校验 additionalProperties 与 properties"]
Type --> |array| ArrayNode["校验 items"]
Type --> |scalar| ScalarNode["校验 enum 与 const"]
Type --> |json| JsonNode["复制注解"]
OneOf --> Assign["写入 compiled node"]
ObjectNode --> Assign
ArrayNode --> Assign
ScalarNode --> Assign
JsonNode --> Assign
Assign --> End["完成编译"]
```

**图表来源** 
- [schema.ts:275-431](file://packages/core/tools/src/schema.ts#L275-L431)

**章节来源**
- [schema.ts:200-242](file://packages/core/tools/src/schema.ts#L200-L242)
- [schema.ts:275-431](file://packages/core/tools/src/schema.ts#L275-L431)

### 运行时参数校验

`validateArgs(spec, args)` 先编译参数 schema，再委托共享的 `validateJsonSchemaValue()` 遍历器。校验器以显式帧栈工作，返回按访问顺序排列的路径化违规消息。

校验规则包括：

- 顶层必须是对象。
- `required` 中的键必须存在且不为 `undefined`。
- `additionalProperties: false` 时禁止未声明属性。
- 数组必须为稠密数组，并按 `items` 逐项校验。
- 标量必须满足类型、`enum` 和 `const`。
- `oneOf` 必须恰好匹配一个分支。
- 所有值必须属于无损 JSON 边界。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Schema as "schema.ts"
participant Validator as "json-schema.ts"
participant Tool as "用户 execute"
Caller->>Schema : defineTool(options)
Schema->>Schema : parameterSchemaSpecToJsonSchema()
Schema->>Schema : valueSchemaSpecToJsonSchema()
Caller->>Schema : 调用 tool.execute(args)
Schema->>Validator : validateJsonSchemaValue(parameters, args)
Validator-->>Schema : 违规列表
alt 参数无效
Schema-->>Caller : 抛出 ToolArgsError
else 参数有效
Schema->>Tool : 执行用户逻辑
Tool-->>Schema : 返回规范值
end
```

**图表来源** 
- [schema.ts:479-481](file://packages/core/tools/src/schema.ts#L479-L481)
- [schema.ts:580-605](file://packages/core/tools/src/schema.ts#L580-L605)
- [json-schema.ts:654-656](file://packages/core/tools/src/json-schema.ts#L654-L656)

**章节来源**
- [2026-06-11-runtime-arg-validation.md:8-16](file://.agents/notes/archived/architecture/2026-06-11-runtime-arg-validation.md#L8-L16)
- [schema.ts:461-481](file://packages/core/tools/src/schema.ts#L461-L481)
- [json-schema.ts:486-656](file://packages/core/tools/src/json-schema.ts#L486-L656)

### 输出值校验与错误处理

工具体返回的是规范 JSON 值，不是模型内容。管线会在成功路径上使用 `output.schema` 再次校验返回值，然后冻结值并调用 `render` 和可选的 `presentationMeta`。

| 错误类型 | 触发条件 | 错误码 |
|---|---|---|
| `ToolArgsError` | 模型传入参数不符合 `parameters`。 | `INVALID_ARGS` |
| `ToolOutputError` | 工具体或后置策略返回的值不符合 `output.schema`。 | `INVALID_TOOL_OUTPUT` |
| `JsonSchemaError` | 原始 schema 不在受支持子集中。 | `UNSUPPORTED_SCHEMA` |

`ToolArgsError` 在 `execute` 之前抛出，模型可以据此修正参数。`ToolOutputError` 在成功执行后抛出，表示工具内部或策略产生的值不符合输出契约。

**章节来源**
- [schema.ts:461-471](file://packages/core/tools/src/schema.ts#L461-L471)
- [schema.ts:580-605](file://packages/core/tools/src/schema.ts#L580-L605)
- [json-schema.ts:61-74](file://packages/core/tools/src/json-schema.ts#L61-L74)
- [pipeline.ts:620-635](file://packages/core/tools/src/pipeline.ts#L620-L635)

### defineTool 的行为

`defineTool` 负责：

1. 校验 `timeoutMs` 为正有限数。
2. 编译参数 schema 和输出 schema。
3. 保存参数校验闭包。
4. 构造 `ToolDefinition`，包含 `name`、`description`、`parameters` 和 `output`。
5. 包装 `execute`，在调用用户逻辑前执行参数校验。
6. 可选包装 `projectContent`、`finalizeContent`。
7. 以软校验包装 `presentCall`、`presentResult` 和 `isConcurrencySafe`，回放旧日志时失败则回退到通用展示。

```mermaid
classDiagram
class ToolDefinition {
+string name
+string description
+Record parameters
+ToolOutputDefinition output
+execute(args, exec) Promise
+projectContent(exec, result) ContentBlock[]
+finalizeContent(exec, result) ContentBlock[]
+number timeoutMs
+ToolGuidance guidance
+isConcurrencySafe(args) boolean
+presentCall(args) ToolCallView
+presentResult(args, result) ToolResultView
}
class DefineToolOptions {
+string name
+string description
+ParameterSchemaSpec parameters
+ValueSchemaSpec output.schema
+render(args, value) ContentBlock[]
+presentationMeta(args, value) JsonValue
+execute(args, exec) Promise
+timeoutMs number
+isConcurrencySafe(args) boolean
+presentCall(args) ToolCallView
+presentResult(args, result) ToolResultView
}
ToolDefinition <.. DefineToolOptions : "defineTool 构造"
```

**图表来源** 
- [schema.ts:483-548](file://packages/core/tools/src/schema.ts#L483-L548)
- [schema.ts:557-636](file://packages/core/tools/src/schema.ts#L557-L636)
- [contracts.ts:55-139](file://packages/core/tools/src/contracts.ts#L55-L139)

**章节来源**
- [schema.ts:557-636](file://packages/core/tools/src/schema.ts#L557-L636)

### 面向模型的 schema 投影

`projectToolSchema(definition, detachParameters)` 只保留 `name`、`description`、`parameters` 和可选的 `deferLoading`。如果请求 detached 参数，它会创建无损 JSON 快照；否则直接使用已编译 schema。执行和展示回调不会被序列化到模型请求中。

**章节来源**
- [schema.ts:638-649](file://packages/core/tools/src/schema.ts#L638-L649)
- [tools.md:196-198](file://docs/subsystems/tools.md#L196-L198)

## 依赖关系分析

```mermaid
graph LR
Contracts["contracts.ts<br/>ToolDefinition 契约"] --> Schema["schema.ts<br/>defineTool 与 DSL"]
Schema --> JsonSchema["json-schema.ts<br/>原始 schema 与校验器"]
Pipeline["pipeline.ts<br/>执行管线"] --> JsonSchema
Pipeline --> Contracts
Docs["docs/subsystems/tools.md"] --> Schema
Docs --> Contracts
```

**图表来源** 
- [contracts.ts:1-12](file://packages/core/tools/src/contracts.ts#L1-L12)
- [schema.ts:1-11](file://packages/core/tools/src/schema.ts#L1-L11)
- [json-schema.ts:1-12](file://packages/core/tools/src/json-schema.ts#L1-L12)
- [pipeline.ts:1-15](file://packages/core/tools/src/pipeline.ts#L1-L15)

耦合特点：

- `schema.ts` 依赖 `json-schema.ts` 的原始 schema 断言与校验器。
- `schema.ts` 导出 `ToolDefinition` 所需的契约类型。
- `pipeline.ts` 依赖 `json-schema.ts` 对输出值进行最终校验。
- 文档层引用源码模块，作为行为契约的补充说明。

**章节来源**
- [schema.ts:1-11](file://packages/core/tools/src/schema.ts#L1-L11)
- [json-schema.ts:1-12](file://packages/core/tools/src/json-schema.ts#L1-L12)
- [pipeline.ts:1-15](file://packages/core/tools/src/pipeline.ts#L1-L15)

## 性能考虑

- 作者 schema 编译使用显式任务栈，避免深层嵌套导致的调用栈溢出。
- 值校验使用显式帧栈，同样避免递归深度限制。
- TypeScript 类型推断对容器层级有 16 层上限，之后放宽为 `JsonValue`；运行时校验仍会遍历完整 schema。
- `defineTool` 在定义期编译 schema，并在执行期复用校验闭包，减少重复编译成本。
- `presentCall`、`presentResult` 和 `isConcurrencySafe` 使用软校验，回放旧日志时不应抛错。
- 输出值校验发生在成功执行之后，因此无效输出不会阻止正常结果的材料化，而是被收敛为 `ToolOutputError`。

[本节为通用性能指导，不直接分析具体文件]

## 故障排查指南

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 模型调用工具时报 `invalid arguments` | 缺少必填参数、类型错误、`enum` 或 `const` 不匹配、`oneOf` 多分支或零分支匹配。 | 检查 `parameters` 中对应属性的 `required`、`type`、`enum`、`const` 和 `oneOf`。 |
| 工具成功执行但结果报错 | 返回值不符合 `output.schema`。 | 检查 `output.schema` 的根类型、对象开放性、数组项和标量约束。 |
| 注册工具时报 unsupported schema | `output.schema` 使用了不受支持的 keyword。 | 只使用受支持子集，必要时改用 `oneOf` 或更严格的 `type`。 |
| 回放旧日志时自定义卡片不显示 | 旧参数不再匹配当前 schema。 | 让 `presentCall` 和 `presentResult` 在参数校验失败时返回 `undefined`。 |
| 并发调用未按预期并行 | `isConcurrencySafe` 未返回精确 `true`，或参数校验失败。 | 确保分类器纯函数且不抛错，只在真正安全时返回 `true`。 |
| 超时未生效 | 未设置 `timeoutMs`，或工具体未观察 `exec.signal`。 | 设置正有限 `timeoutMs`，并在异步工作中转发取消信号。 |

**章节来源**
- [schema.ts:461-471](file://packages/core/tools/src/schema.ts#L461-L471)
- [schema.ts:577-605](file://packages/core/tools/src/schema.ts#L577-L605)
- [json-schema.ts:61-74](file://packages/core/tools/src/json-schema.ts#L61-L74)
- [pipeline.ts:620-635](file://packages/core/tools/src/pipeline.ts#L620-L635)

## 结论

DeepSeek Harness 的工具定义体系通过三层机制保证类型、协议和运行时的安全：

1. **作者侧 DSL** 提供可读、可推导、可编译的参数与输出声明。
2. **原始 JSON Schema 子集** 提供严格、可审计、可校验的协议表示。
3. **运行时校验与结构化错误** 让模型可修正参数，让管线可捕获输出错误。

对于工具作者，最重要的约定是：用 `parameters` 表达模型输入，用 `output.schema` 表达规范输出，用 `description` 和参数描述帮助模型理解意图，用 `ToolArgsError` 表达 DSL 无法表达的额外约束，并用 `exec.signal` 尊重取消。

[本节为总结，不直接分析具体文件]

## 附录：完整示例路径与最佳实践

### 如何声明不同类型的参数

| 需求 | 推荐 DSL 位置 |
|---|---|
| 必填字符串 | `parameters` 中属性设为 `type: 'string'` 并添加 `required: true`。 |
| 可选字符串 | `parameters` 中属性设为 `type: 'string'`，不写 `required`。 |
| 枚举字符串 | 使用 `type: 'string'` 与 `enum`。 |
| 固定字符串 | 使用 `type: 'string'` 与 `const`。 |
| 数字范围 | 使用 `type: 'number'` 或 `type: 'integer'`，并在 `execute` 中检查范围。 |
| 布尔开关 | 使用 `type: 'boolean'`。 |
| 空值 | 使用 `type: 'null'`。 |
| 数组 | 使用 `type: 'array'`，并通过 `items` 约束元素。 |
| 嵌套对象 | 使用 `type: 'object'`，显式声明 `additionalProperties`，并在 `properties` 中声明字段。 |
| 任意 JSON | 在输出中使用 `{ type: 'json' }`，或在参数中谨慎使用。 |
| 多选一 | 使用 `oneOf`，至少两个分支，且不能与 `type` 同时声明。 |

**章节来源**
- [schema.ts:24-95](file://packages/core/tools/src/schema.ts#L24-L95)
- [schema.ts:341-413](file://packages/core/tools/src/schema.ts#L341-L413)
- [tools.zh.md:145-149](file://docs/subsystems/tools.zh.md#L145-L149)

### Schema 编译与运行时校验要点

- 作者 schema 编译与运行时校验共享同一份声明语义。
- 隐式参数根保持开放；显式对象必须声明 `additionalProperties`。
- `required` 只能来自属性自身的 `required: true`。
- `default` 和 `examples` 是注解，不参与校验。
- `oneOf` 必须恰好匹配一个分支。
- 不支持的关键字会抛出 `JsonSchemaError`。
- 参数校验失败抛出 `ToolArgsError`。
- 输出值校验失败抛出 `ToolOutputError`。

**章节来源**
- [schema.ts:433-459](file://packages/core/tools/src/schema.ts#L433-L459)
- [schema.ts:479-481](file://packages/core/tools/src/schema.ts#L479-L481)
- [json-schema.ts:378-405](file://packages/core/tools/src/json-schema.ts#L378-L405)
- [json-schema.ts:646-656](file://packages/core/tools/src/json-schema.ts#L646-L656)

### 最佳实践

| 主题 | 建议 |
|---|---|
| 清晰的描述 | 在 `description` 和参数 `description` 中说明用途、取值含义和常见错误。 |
| 合理的参数分组 | 使用嵌套 `object` 组织复杂参数，并为每个字段提供描述。 |
| 必填字段验证 | 使用 `required: true` 表达强约束；DSL 无法表达的约束在 `execute` 中手动检查并抛出 `ToolArgsError`。 |
| 默认值设置 | 使用 `default` 作为非校验注解；不要把它当作运行时填充。 |
| 向后兼容 | 新增可选参数而非删除必填参数；避免破坏已有 `oneOf` 分支；保持 `output.schema` 稳定。 |
| 输出契约 | 始终返回符合 `output.schema` 的规范值，不要返回内容块。 |
| 错误处理 | 使用结构化错误类与稳定错误码；取消时使用 `exec.signal`。 |
| 并发安全 | 仅在无共享可变状态或可并发状态下返回 `true`。 |
| 展示回放 | `presentCall` 和 `presentResult` 应容忍旧参数，失败时返回 `undefined`。 |
| 超时 | 设置 `timeoutMs` 并确保工具体可响应取消。 |

**章节来源**
- [adding-a-tool.md:41-50](file://docs/cookbook/adding-a-tool.md#L41-L50)
- [tools.md:196-198](file://docs/subsystems/tools.md#L196-L198)
- [2026-07-20-unified-json-value-schema-dsl.md:8-16](file://.agents/notes/archived/architecture/2026-07-20-unified-json-value-schema-dsl.md#L8-L16)