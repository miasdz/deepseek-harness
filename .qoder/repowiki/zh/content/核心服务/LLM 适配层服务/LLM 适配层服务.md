# LLM 适配层服务

<cite>
**本文引用的文件**
- [packages/llm/llm/src/index.ts](file://packages/llm/llm/src/index.ts)
- [packages/llm/llm/src/types.ts](file://packages/llm/llm/src/types.ts)
- [packages/llm/llm/src/assembler.ts](file://packages/llm/llm/src/assembler.ts)
- [packages/llm/llm/src/retry-policy.ts](file://packages/llm/llm/src/retry-policy.ts)
- [packages/llm/llm-deepseek/src/index.ts](file://packages/llm/llm-deepseek/src/index.ts)
- [packages/llm/llm-pi-ai/src/index.ts](file://packages/llm/llm-pi-ai/src/index.ts)
- [docs/cookbook/adding-an-llm-adapter.md](file://docs/cookbook/adding-an-llm-adapter.md)
- [docs/subsystems/llm-streaming.md](file://docs/subsystems/llm-streaming.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与重试特性](#性能与重试特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置、参数与返回值速查](#附录配置参数与返回值速查)

## 简介

DeepSeek Harness 的 LLM 适配层服务位于 `@deepseek-ai/dsh-llm` 包中，负责把不同模型提供商的请求和流式响应统一为框架内部的消息、工具调用、用量统计和回放状态。它对外暴露三个关键能力：

- **适配器接口**：通过 `LlmAdapter` 抽象类定义提供商协议边界，要求实现 `stream()`，并可选提供模型目录、重试策略、图像预算、推理努力等元数据。
- **运行时注册与路由**：`LlmRuntime` 维护 provider 到适配器的映射，支持原子替换、可配置提供商目录、模型发现以及 `llm/stream` 瀑布拦截。
- **流式组装与错误归一化**：`BlockAssembler` 将 `StreamChunk` 增量组装为助手消息；运行时将适配器抛出的异常或流内错误统一转换为终端 `finish` 块，使上层会话循环只处理稳定的完成语义。

该设计让智能体循环、会话管理和凭据系统无需关心具体 HTTP 协议，只需消费统一的 `GenerateOptions`、`StreamChunk`、`TokenUsage`、`FinishReason` 和 `ReplayEnvelope`。

## 项目结构

LLM 适配层的核心代码集中在 `packages/llm/llm`，两个参考适配器分别位于 `packages/llm/llm-deepseek` 和 `packages/llm/llm-pi-ai`。文档侧则包含适配器接入指南和子系统说明。

```mermaid
graph TB
A["应用层<br/>智能体循环 / 会话"] --> B["LlmRuntime<br/>适配器注册与流入口"]
B --> C["LlmAdapter<br/>抽象适配器"]
C --> D["DeepSeek 适配器<br/>llm-deepseek"]
C --> E["PiAI 适配器<br/>llm-pi-ai"]
B --> F["BlockAssembler<br/>流式块组装"]
B --> G["RetryPolicy<br/>重试策略解析"]
B --> H["类型与事件<br/>types.ts"]
I["插件 apply()<br/>注册适配器"] --> B
J["配置与凭据<br/>settings / credentials"] --> I
```

**图表来源**
- [packages/llm/llm/src/index.ts:184-285](file://packages/llm/llm/src/index.ts#L184-L285)
- [packages/llm/llm/src/index.ts:336-412](file://packages/llm/llm/src/index.ts#L336-L412)
- [packages/llm/llm/src/assembler.ts:38-96](file://packages/llm/llm/src/assembler.ts#L38-L96)
- [packages/llm/llm/src/retry-policy.ts:156-202](file://packages/llm/llm/src/retry-policy.ts#L156-L202)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:207-422](file://packages/llm/llm-pi-ai/src/index.ts#L207-L422)

**章节来源**
- [packages/llm/llm/src/index.ts:1-59](file://packages/llm/llm/src/index.ts#L1-L59)
- [packages/llm/llm/src/types.ts:1-32](file://packages/llm/llm/src/types.ts#L1-L32)
- [docs/cookbook/adding-an-llm-adapter.md:1-44](file://docs/cookbook/adding-an-llm-adapter.md#L1-L44)

## 核心组件

### 适配器抽象类 `LlmAdapter`

`LlmAdapter` 是提供商协议的契约。实现方必须提供 `stream(options)`，返回 `AsyncIterable<StreamChunk>`；其余方法提供可选能力：

| 方法 | 职责 | 默认行为 |
|---|---|---|
| `providerInfo(provider)` | 描述一个已注册 provider 路由的显示信息 | 返回 id 等于 provider、name 等于 provider 的元数据 |
| `providerRetryPolicy(provider)` | 返回该路由捕获的重试策略 | 返回 `undefined`，由运行时使用默认策略 |
| `imageRequestPricing(provider, model)` | 同步返回请求图像定价 | 返回 `undefined` |
| `imageRequestTarget(provider, model, image)` | 返回请求序列化使用的图像目标尺寸和字节预算 | 保留原始宽高和字节 |
| `listModels(provider)` | 列出当前可 advertised 的模型 | 返回空数组 |
| `resolveModel(provider, model, signal?)` | 解析精确模型的上下文、最大输出 token 和推理努力 | 返回基础模型身份 |
| `prepareCall(provider, model, signal?)` | 绑定一次适配器生成，避免动态设置与分发阶段错配 | 调用 `resolveModel()` 并包装 `stream()` |
| `stream(options)` | 唯一必需方法，按 `StreamChunk` 协议输出 | 无 |

适配器必须遵守以下协议约定：

- 在 `finish` 之前输出 `usage`，`finish` 之后不得再输出任何块。
- 工具调用的 `arguments` 始终是原始 JSON 字符串；增量以 `argumentsDelta` 形式发送。
- 块的 `index` 按首次出现顺序分配，同一块的所有 delta 复用相同 index。
- 错误有两种合法路径：从 `stream()` 抛出传输或协议错误，或在流末尾输出 `finish {kind: 'error' | 'aborted'}`。
- 必须尊重 `options.signal`。
- 对不支持的选项应抛出带稳定 code 的 `LlmError`，而不是静默丢弃。
- 需要 replay 的适配器应在 `finish.replayState` 中输出最小无损 JSON 投影。

**章节来源**
- [packages/llm/llm/src/index.ts:184-285](file://packages/llm/llm/src/index.ts#L184-L285)
- [packages/llm/llm/src/types.ts:488-508](file://packages/llm/llm/src/types.ts#L488-L508)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

### 运行时 `LlmRuntime`

`LlmRuntime` 是 `ctx.llm` 服务，承担适配器注册、可配置提供商目录、模型发现、模型目录查询、重试策略查询、图像预算查询、准备调用和流式分发。

关键行为包括：

- `registerAdapter(providers, adapter)` 支持多 provider 全有或全无注册；重复 provider 抛出 `DUPLICATE_ADAPTER`。
- 返回的句柄支持 `replace()`，在完整校验候选集后原子替换路由，不会留下空窗口。
- `registerConfigurableProviders(entries)` 声明可通过配置激活的 provider 目录，同样支持原子替换。
- `registerModelDiscovery(settingsNs, discover)` 允许插件代表其 settings 命名空间探测端点模型。
- `prepareCall(config, signal?, configure?)` 返回 `PreparedLlmCall`，保证日志、重试策略、上下文元数据和最终分发都绑定同一次适配器注册。
- `stream(options)` 会把适配器选择、分发和迭代失败归一化为终端 `error` 或 `aborted` finish 块；中间件、嵌套调用、清理和消费者失败仍作为异常抛出。

**章节来源**
- [packages/llm/llm/src/index.ts:287-330](file://packages/llm/llm/src/index.ts#L287-L330)
- [packages/llm/llm/src/index.ts:336-412](file://packages/llm/llm/src/index.ts#L336-L412)
- [packages/llm/llm/src/index.ts:477-530](file://packages/llm/llm/src/index.ts#L477-L530)
- [packages/llm/llm/src/index.ts:551-643](file://packages/llm/llm/src/index.ts#L551-L643)
- [packages/llm/llm/src/index.ts:700-744](file://packages/llm/llm/src/index.ts#L700-L744)
- [packages/llm/llm/src/index.ts:755-800](file://packages/llm/llm/src/index.ts#L755-L800)

### 流式块组装器 `BlockAssembler`

`BlockAssembler` 是智能体循环构建助手消息的唯一装配算法。它接收 `StreamChunk`，维护每个 `index` 的部分块，并在 `block-end` 时冻结最终块。

主要职责：

- 累积 `text-delta`、`reasoning-delta` 和 `tool-call-delta`。
- 忽略已经关闭的 delta，防止畸形流增长内存或破坏已完成块。
- 在 `max-tokens` 结束时丢弃无法安全执行的工具调用。
- 提供 `blocks()`、`interruptedBlocks()`、`usage`、`finish`、`replayState` 和 `message()`。

**章节来源**
- [packages/llm/llm/src/assembler.ts:16-37](file://packages/llm/llm/src/assembler.ts#L16-L37)
- [packages/llm/llm/src/assembler.ts:49-96](file://packages/llm/llm/src/assembler.ts#L49-L96)
- [packages/llm/llm/src/assembler.ts:130-208](file://packages/llm/llm/src/assembler.ts#L130-L208)

### 重试策略 `RetryPolicy`

重试策略在适配器注册时被解析并固化，避免后续请求读取动态配置导致策略漂移。

支持的两种模式：

- `normal`：仅重试配置的瞬态失败码，默认最多 5 次，默认支持 `EMPTY_RESPONSE`、`INVALID_TOOL_ARGUMENTS`、`RATE_LIMIT`、`SERVER`、`TIMEOUT`、`TRANSPORT`。
- `always`：对所有模型请求失败重试，直到成功、取消或资源释放。

两者都支持指数退避、最大延迟和对称抖动。

**章节来源**
- [packages/llm/llm/src/retry-policy.ts:15-26](file://packages/llm/llm/src/retry-policy.ts#L15-L26)
- [packages/llm/llm/src/retry-policy.ts:28-81](file://packages/llm/llm/src/retry-policy.ts#L28-L81)
- [packages/llm/llm/src/retry-policy.ts:156-202](file://packages/llm/llm/src/retry-policy.ts#L156-L202)

## 架构总览

下图展示一次典型模型调用的端到端流程：智能体循环构造 `GenerateOptions`，进入 `LlmRuntime.stream()`，经过 `llm/stream` 瀑布，解析适配器，执行 `prepareCall()`，调用适配器 `stream()`，再由 `BlockAssembler` 组装成助手消息。

```mermaid
sequenceDiagram
participant Agent as "智能体循环"
participant Runtime as "LlmRuntime"
participant Waterfall as "llm/stream 瀑布"
participant Adapter as "LlmAdapter"
participant Assembler as "BlockAssembler"
Agent->>Runtime : "prepareCall(config)"
Runtime-->>Agent : "PreparedLlmCall"
Agent->>Runtime : "stream(GenerateOptions)"
Runtime->>Waterfall : "进入 llm/stream"
Waterfall->>Runtime : "next()"
Runtime->>Adapter : "stream(options)"
Adapter-->>Runtime : "StreamChunk 流"
Runtime->>Assembler : "push(chunk)"
Assembler-->>Runtime : "usage / finish"
Runtime-->>Agent : "稳定 finish 或 error"
```

**图表来源**
- [packages/llm/llm/src/index.ts:60-81](file://packages/llm/llm/src/index.ts#L60-L81)
- [packages/llm/llm/src/index.ts:150-182](file://packages/llm/llm/src/index.ts#L150-L182)
- [packages/llm/llm/src/index.ts:1219-1231](file://packages/llm/llm/src/index.ts#L1219-L1231)
- [packages/llm/llm/src/assembler.ts:49-96](file://packages/llm/llm/src/assembler.ts#L49-L96)

## 详细组件分析

### 适配器接口设计与多提供商支持

适配器接口采用“最少必需 + 可选扩展”的设计。所有提供商共享 `GenerateOptions` 和 `StreamChunk`，但各自实现 HTTP、SSE、SDK 封装、认证头、模型目录和重试策略。

`llm-deepseek` 直接对接 DeepSeek Messages API，并通过 `host.ts` 中的 `registerDeepSeekProvider` 与模型目录、默认值、文件存储和图像预算集成。`llm-pi-ai` 则封装 pi-ai SDK，支持从内置目录继承 endpoint、协议和模型列表，也支持手工声明自定义网关。

```mermaid
classDiagram
class LlmAdapter {
+providerInfo(provider)
+providerRetryPolicy(provider)
+imageRequestPricing(provider, model)
+imageRequestTarget(provider, model, image)
+listModels(provider)
+resolveModel(provider, model, signal)
+prepareCall(provider, model, signal)
+stream(options)
}
class DeepSeekAdapter {
+stream(options)
+resolveModel(...)
+listModels(...)
}
class PiAiAdapter {
+stream(options)
+resolveModel(...)
+listModels(...)
}
class LlmRuntime {
+registerAdapter(providers, adapter)
+prepareCall(config, signal, configure)
+stream(options)
+listModels(provider)
+resolveModelInfo(provider, model, signal)
}
LlmRuntime --> LlmAdapter : "路由到适配器"
LlmAdapter <|-- DeepSeekAdapter
LlmAdapter <|-- PiAiAdapter
```

**图表来源**
- [packages/llm/llm/src/index.ts:184-285](file://packages/llm/llm/src/index.ts#L184-L285)
- [packages/llm/llm/src/index.ts:336-412](file://packages/llm/llm/src/index.ts#L336-L412)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:1-77](file://packages/llm/llm-pi-ai/src/index.ts#L1-L77)

**章节来源**
- [packages/llm/llm/src/index.ts:184-285](file://packages/llm/llm/src/index.ts#L184-L285)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:1-77](file://packages/llm/llm-pi-ai/src/index.ts#L1-L77)

### 流式响应处理

流式响应的核心是 `StreamChunk`。适配器必须按协议输出 `block-start`、`text-delta`、`reasoning-delta`、`tool-call-delta`、`block-end`、`usage` 和 `finish`。`BlockAssembler` 负责把这些碎片合并为完整的 `ContentBlock`，并在流结束时产出助手消息。

```mermaid
flowchart TD
Start["适配器开始 stream()"] --> BlockStart["输出 block-start"]
BlockStart --> Delta["输出 text-delta / reasoning-delta / tool-call-delta"]
Delta --> BlockEnd["输出 block-end"]
BlockEnd --> Usage["输出 usage"]
Usage --> Finish["输出 finish"]
Finish --> End["流结束"]
Delta --> Error{"是否发生传输或协议错误?"}
Error --> |是| Throw["从 stream() 抛出 LlmError"]
Error --> |否| Delta
Throw --> Normalize["运行时归一化为 error 或 aborted finish"]
Normalize --> End
```

**图表来源**
- [packages/llm/llm/src/types.ts:488-508](file://packages/llm/llm/src/types.ts#L488-L508)
- [packages/llm/llm/src/assembler.ts:49-96](file://packages/llm/llm/src/assembler.ts#L49-L96)
- [packages/llm/llm/src/index.ts:1219-1231](file://packages/llm/llm/src/index.ts#L1219-L1231)

**章节来源**
- [packages/llm/llm/src/types.ts:488-508](file://packages/llm/llm/src/types.ts#L488-L508)
- [packages/llm/llm/src/assembler.ts:49-96](file://packages/llm/llm/src/assembler.ts#L49-L96)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

### 错误重试机制

错误分为两类：

1. **适配器抛出异常**：通常表示传输或协议失败。`LlmRuntime.stream()` 会将其归一化为终端 `error` 或 `aborted` finish 块。
2. **流内失败**：适配器在 `finish` 中携带 `{kind: 'error' | 'aborted', failure}`。

重试策略由适配器在注册时提供，或由运行时使用默认策略。`normal` 模式只重试指定失败码，`always` 模式持续重试直到成功或取消。

```mermaid
flowchart TD
Call["发起模型调用"] --> Strategy{"重试策略"}
Strategy --> |normal| CheckCode{"失败码是否在 retryableCodes?"}
Strategy --> |always| Retry["继续重试"]
CheckCode --> |是| Backoff["指数退避 + 抖动"]
CheckCode --> |否| Fail["终止并上报错误"]
Backoff --> Retry
Retry --> Success["成功"]
Success --> Done["完成"]
Fail --> Done
```

**图表来源**
- [packages/llm/llm/src/retry-policy.ts:15-26](file://packages/llm/llm/src/retry-policy.ts#L15-L26)
- [packages/llm/llm/src/retry-policy.ts:156-202](file://packages/llm/llm/src/retry-policy.ts#L156-L202)
- [packages/llm/llm/src/index.ts:1219-1231](file://packages/llm/llm/src/index.ts#L1219-L1231)

**章节来源**
- [packages/llm/llm/src/retry-policy.ts:15-26](file://packages/llm/llm/src/retry-policy.ts#L15-L26)
- [packages/llm/llm/src/retry-policy.ts:156-202](file://packages/llm/llm/src/retry-policy.ts#L156-L202)
- [packages/llm/llm/src/index.ts:1219-1231](file://packages/llm/llm/src/index.ts#L1219-L1231)

### 模型目录管理

模型目录分为两层：

- **适配器目录**：`listModels()` 返回适配器当前可 advertised 的模型。GUI 等目录驱动入口可以限制用户只能选择已列出的模型，但核心路由仍接受未列出模型。
- **可配置提供商目录**：`registerConfigurableProviders()` 声明插件可通过配置激活的 provider。`llm-pi-ai` 使用该目录合并内置目录、用户配置和 provider row。

此外，`registerModelDiscovery()` 允许插件代表其 settings 命名空间探测端点模型，`discoverModels()` 返回去重后的候选模型，供配置界面采纳。

**章节来源**
- [packages/llm/llm/src/index.ts:477-530](file://packages/llm/llm/src/index.ts#L477-L530)
- [packages/llm/llm/src/index.ts:551-643](file://packages/llm/llm/src/index.ts#L551-L643)
- [packages/llm/llm/src/index.ts:700-744](file://packages/llm/llm/src/index.ts#L700-L744)
- [packages/llm/llm-pi-ai/src/index.ts:164-204](file://packages/llm/llm-pi-ai/src/index.ts#L164-L204)
- [packages/llm/llm-pi-ai/src/index.ts:327-397](file://packages/llm/llm-pi-ai/src/index.ts#L327-L397)

### 与智能体循环、会话管理和凭据系统的关系

- **智能体循环**：循环构造 `GenerateOptions`，调用 `prepareCall()` 获取绑定同一次适配器注册的 `PreparedLlmCall`，再通过 `stream()` 消费 `StreamChunk`。`llm/stream` 瀑布允许监听器短路调用、记录请求头或路由一次性请求。
- **会话管理**：`GenerateOptions.sessionId` 用于会话路由和游标区分；`ReplayEnvelope` 保存适配器私有 replay 状态，`BlockAssembler` 在 `max-tokens` 截断时同步裁剪内容块和 replay 块。
- **凭据系统**：`llm-pi-ai` 通过 `credentials.resolve(ref)` 或环境变量解析 API key，失败时抛出 `MISSING_CREDENTIAL` 或 `INVALID_CREDENTIAL_CODE`。适配器不应自行读取密钥文件，而应使用 Cordis 原生配置和凭据服务。

**章节来源**
- [packages/llm/llm/src/types.ts:560-606](file://packages/llm/llm/src/types.ts#L560-L606)
- [packages/llm/llm/src/types.ts:467-486](file://packages/llm/llm/src/types.ts#L467-L486)
- [packages/llm/llm/src/index.ts:60-81](file://packages/llm/llm/src/index.ts#L60-L81)
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)
- [docs/cookbook/adding-an-llm-adapter.md:23-24](file://docs/cookbook/adding-an-llm-adapter.md#L23-L24)

### 如何实现自定义适配器

参考 cookbook 中的适配器形状：

1. 继承 `LlmAdapter`，实现 `stream(options)`。
2. 导出插件名称、注入项和配置 schema。
3. 在 `apply(ctx, config)` 中调用 `ctx.llm.registerAdapter(['my-provider'], new MyAdapter(...))`。
4. 遵循 `StreamChunk` 协议，正确处理 `usage`、`finish`、工具调用参数和 `signal`。
5. 如需模型目录，实现 `listModels()` 和 `resolveModel()`。
6. 如需重试策略，实现 `providerRetryPolicy()`。
7. 如需 replay，输出 `finish.replayState`。

**章节来源**
- [docs/cookbook/adding-an-llm-adapter.md:7-24](file://docs/cookbook/adding-an-llm-adapter.md#L7-L24)
- [docs/cookbook/adding-an-llm-adapter.md:25-39](file://docs/cookbook/adding-an-llm-adapter.md#L25-L39)

### 如何注册提供商

`llm-pi-ai` 展示了典型的注册方式：

- 通过 `Config.providers` 声明多个 provider profile。
- 使用 `registerConfigurableProviders()` 声明可配置目录。
- 使用 `registerModelDiscovery()` 注册端点模型探测。
- 使用 `registerAdapter(routes, adapter)` 注册实际路由，并在配置变化时使用 `replace()` 原子更新。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:207-422](file://packages/llm/llm-pi-ai/src/index.ts#L207-L422)

### 如何处理流式响应

适配器应：

- 先输出 `block-start`，再输出对应类型的 delta。
- 在 `block-end` 中输出完整块。
- 在 `finish` 前输出 `usage`。
- 在 `finish` 后不再输出任何块。
- 遇到传输或协议错误时抛出 `LlmError`。
- 遇到提供商内联失败时输出 `finish {kind: 'error' | 'aborted'}`。

**章节来源**
- [packages/llm/llm/src/types.ts:488-508](file://packages/llm/llm/src/types.ts#L488-L508)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

### 如何处理错误

- 适配器抛出异常时，`LlmRuntime.stream()` 会将其归一化为终端 `error` 或 `aborted` finish。
- 重试策略决定哪些失败可重试。
- 凭据缺失时抛出 `MISSING_CREDENTIAL`。
- 无效适配器、重复注册、无效目录、无效模型信息等都有明确错误码。

**章节来源**
- [packages/llm/llm/src/index.ts:102-148](file://packages/llm/llm/src/index.ts#L102-L148)
- [packages/llm/llm/src/index.ts:383-412](file://packages/llm/llm/src/index.ts#L383-L412)
- [packages/llm/llm/src/index.ts:477-530](file://packages/llm/llm/src/index.ts#L477-L530)
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)

## 依赖关系分析

```mermaid
graph LR
Types["types.ts<br/>StreamChunk / GenerateOptions / FinishReason"] --> Index["index.ts<br/>LlmRuntime / LlmAdapter"]
Index --> Assembler["assembler.ts<br/>BlockAssembler"]
Index --> Retry["retry-policy.ts<br/>ResolvedRetryPolicy"]
Index --> DeepSeek["llm-deepseek<br/>DeepSeekAdapter"]
Index --> PiAi["llm-pi-ai<br/>PiAiAdapter"]
PiAi --> Credentials["凭据服务"]
PiAi --> Settings["配置服务"]
DeepSeek --> Catalog["模型目录"]
```

**图表来源**
- [packages/llm/llm/src/types.ts:1-32](file://packages/llm/llm/src/types.ts#L1-L32)
- [packages/llm/llm/src/index.ts:1-59](file://packages/llm/llm/src/index.ts#L1-L59)
- [packages/llm/llm/src/assembler.ts:1-15](file://packages/llm/llm/src/assembler.ts#L1-L15)
- [packages/llm/llm/src/retry-policy.ts:1-14](file://packages/llm/llm/src/retry-policy.ts#L1-L14)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:78-101](file://packages/llm/llm-pi-ai/src/index.ts#L78-L101)

**章节来源**
- [packages/llm/llm/src/index.ts:1-59](file://packages/llm/llm/src/index.ts#L1-L59)
- [packages/llm/llm/src/types.ts:1-32](file://packages/llm/llm/src/types.ts#L1-L32)
- [packages/llm/llm-pi-ai/src/index.ts:78-101](file://packages/llm/llm-pi-ai/src/index.ts#L78-L101)

## 性能与重试特性

- **流式组装复杂度**：`BlockAssembler` 使用 `Map<number, PartialBlock>` 和 `order` 数组，按 index 增量追加文本或工具调用参数，时间复杂度近似 O(n)，空间复杂度与并发块数量成正比。
- **重试退避**：默认初始延迟 500ms，最大延迟 10000ms，抖动比 0.1，最大重试次数 5。
- **图像预算**：适配器可同步返回图像定价和目标尺寸，避免在请求序列化阶段才失败。
- **原子替换**：`registerAdapter().replace()` 和 `registerConfigurableProviders().replace()` 先校验全部候选，再同步替换，避免观察者看到中间状态。

**章节来源**
- [packages/llm/llm/src/assembler.ts:38-96](file://packages/llm/llm/src/assembler.ts#L38-L96)
- [packages/llm/llm/src/retry-policy.ts:15-26](file://packages/llm/llm/src/retry-policy.ts#L15-L26)
- [packages/llm/llm/src/retry-policy.ts:128-148](file://packages/llm/llm/src/retry-policy.ts#L128-L148)
- [packages/llm/llm/src/index.ts:287-330](file://packages/llm/llm/src/index.ts#L287-L330)

## 故障排查指南

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 注册适配器时报 `DUPLICATE_ADAPTER` | 同一个 provider 已被其他适配器注册 | 检查 provider 名称冲突，或使用 `replace()` 原子更新 |
| 流结束后没有 `usage` | 适配器在 `finish` 后才输出 `usage` | 调整适配器，确保 `usage` 在 `finish` 之前 |
| 工具调用参数为空或损坏 | 适配器未保持原始 JSON 字符串或未复用 index | 按 `argumentsDelta` 拼接，并在 `block-end` 中输出完整块 |
| 重试不生效 | 失败码不在 `retryableCodes` 或策略为 `normal` | 检查 `providerRetryPolicy()` 和重试策略配置 |
| 凭据缺失 | 未配置 `apiKeyEnv` 或凭存储服务未解析 | 查看 `MISSING_CREDENTIAL` 提示，设置凭据或服务端环境变量 |
| 模型目录为空 | 适配器未实现 `listModels()` | 实现 `listModels()`，或确认 GUI 是否要求目录成员 |
| 流被中断后消息不完整 | 使用了 `interruptedBlocks()` 而非 `blocks()` | 根据取消场景选择合适的方法 |

**章节来源**
- [packages/llm/llm/src/index.ts:383-412](file://packages/llm/llm/src/index.ts#L383-L412)
- [packages/llm/llm/src/index.ts:477-530](file://packages/llm/llm/src/index.ts#L477-L530)
- [packages/llm/llm/src/assembler.ts:152-179](file://packages/llm/llm/src/assembler.ts#L152-L179)
- [packages/llm/llm/src/retry-policy.ts:156-202](file://packages/llm/llm/src/retry-policy.ts#L156-L202)
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)

## 结论

DeepSeek Harness 的 LLM 适配层通过 `LlmAdapter`、`LlmRuntime` 和 `BlockAssembler` 构建了清晰的提供商隔离、统一流式协议和健壮的错误归一化机制。适配器只需关注自身协议细节，即可接入智能体循环、会话回放、模型目录、重试策略和凭据系统。对于初学者，建议先从 `StreamChunk` 协议和 `BlockAssembler` 的使用入手；对于有经验的开发者，应重点关注 `prepareCall()` 的注册绑定、`replace()` 的原子替换、`providerRetryPolicy()` 的策略固化和 `replayState` 的无损投影。

## 附录：配置、参数与返回值速查

### 关键输入参数

| 名称 | 类型 | 说明 |
|---|---|---|
| `GenerateOptions.provider` | `string` | 选择已注册的适配器路由 |
| `GenerateOptions.model` | `string` | 提供商模型 id |
| `GenerateOptions.messages` | `RequestMessage[]` | 对话消息 |
| `GenerateOptions.tools` | `ToolSchema[]` | 工具定义 |
| `GenerateOptions.maxTokens` | `number?` | 最大输出 token |
| `GenerateOptions.reasoningEffort` | `ReasoningEffortId?` | 推理努力 |
| `GenerateOptions.signal` | `AbortSignal?` | 取消信号 |
| `GenerateOptions.sessionId` | `Branded<'SessionId'>?` | 会话标识 |

### 关键输出

| 名称 | 类型 | 说明 |
|---|---|---|
| `StreamChunk` | union | `block-start`、`text-delta`、`reasoning-delta`、`tool-call-delta`、`block-end`、`usage`、`finish` |
| `TokenUsage` | object | `inputTokens`、`outputTokens`、`totalTokens?`、`cacheReadTokens?`、`cacheWriteTokens?`、`reasoningTokens?` |
| `FinishReason` | union | `stop`、`tool-calls`、`max-tokens`、`aborted`、`error` |
| `ReplayEnvelope` | object | `response` 和可选 `blocks` |
| `PreparedLlmCall` | object | 冻结配置、重试策略、上下文元数据和一次分发入口 |
| `ResolvedRetryPolicy` | union | `normal` 或 `always` |

**章节来源**
- [packages/llm/llm/src/types.ts:174-227](file://packages/llm/llm/src/types.ts#L174-L227)
- [packages/llm/llm/src/types.ts:467-508](file://packages/llm/llm/src/types.ts#L467-L508)
- [packages/llm/llm/src/types.ts:560-606](file://packages/llm/llm/src/types.ts#L560-L606)
- [packages/llm/llm/src/index.ts:150-182](file://packages/llm/llm/src/index.ts#L150-L182)
- [packages/llm/llm/src/retry-policy.ts:61-81](file://packages/llm/llm/src/retry-policy.ts#L61-L81)