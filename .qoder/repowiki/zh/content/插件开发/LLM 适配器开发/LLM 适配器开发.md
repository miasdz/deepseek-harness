# LLM 适配器开发

<cite>
**本文引用的文件**
- [packages/llm/llm/src/types.ts](file://packages/llm/llm/src/types.ts)
- [packages/llm/llm/src/index.ts](file://packages/llm/llm/src/index.ts)
- [packages/llm/llm-deepseek/src/adapter.ts](file://packages/llm/llm-deepseek/src/adapter.ts)
- [packages/llm/llm-deepseek/src/index.ts](file://packages/llm/llm-deepseek/src/index.ts)
- [packages/llm/llm-pi-ai/src/index.ts](file://packages/llm/llm-pi-ai/src/index.ts)
- [packages/llm/llm-pi-ai/src/adapter.ts](file://packages/llm/llm-pi-ai/src/adapter.ts)
- [docs/cookbook/adding-an-llm-adapter.md](file://docs/cookbook/adding-an-llm-adapter.md)
- [docs/subsystems/llm-streaming.md](file://docs/subsystems/llm-streaming.md)
- [packages/llm/llm-retry/README.md](file://packages/llm/llm-retry/README.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与连接管理](#性能与连接管理)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：适配器实现清单](#附录：适配器实现清单)

## 简介

本文面向希望为智能体循环接入新模型提供商的开发者，说明 LLM 适配器的接口规范、流式协议契约、错误重试机制、连接管理、配置与认证方式，以及适配器如何与智能体循环集成。仓库中的两个参考实现分别展示了两种典型路径：

- `llm-deepseek`：直接 HTTP 调用 DeepSeek Messages API，使用 SSE 解析器处理流式响应。
- `llm-pi-ai`：封装第三方 SDK，统一注册多个 OpenAI、Anthropic 等提供商路由，并通过插件配置动态生效。

适配器并不直接暴露业务消息格式；它把提供商原始流转换为框架内部的 `StreamChunk` 词汇表，由上层组装、重试和持久化。

## 项目结构

LLM 相关代码集中在 `packages/llm` 下，核心抽象位于 `llm` 包，具体提供商适配位于独立子包：

```mermaid
graph TB
A["llm 包<br/>抽象适配器、运行时、类型"] --> B["llm-deepseek 包<br/>DeepSeek 直连适配器"]
A --> C["llm-pi-ai 包<br/>多提供商 SDK 封装适配器"]
D["智能体循环<br/>会话、工具、重试"] --> A
E["配置与认证服务"] --> C
F["附件与文件系统"] --> B
F --> C
```

**图表来源**
- [packages/llm/llm/src/index.ts:1-80](file://packages/llm/llm/src/index.ts#L1-L80)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)

### 关键目录职责

| 目录 | 职责 |
|---|---|
| `packages/llm/llm` | 定义 `LlmAdapter`、`GenerateOptions`、`StreamChunk`、`LlmError`、`LlmRuntime` 等核心类型与服务。 |
| `packages/llm/llm-deepseek` | 提供 DeepSeek 适配器、SSE 解析、文件上传、图片投影、请求序列化与模型能力查询。 |
| `packages/llm/llm-pi-ai` | 提供通用 pi-ai 适配器，支持 OpenAI、Anthropic 及自定义网关，集中处理配置、认证、模型目录和流转换。 |
| `packages/llm/llm-retry` | 在智能体循环层实现基于 `agent/request-error` 的可恢复重试策略。 |
| `docs/cookbook/adding-an-llm-adapter.md` | 官方适配器编写指南，明确协议义务、注册方式和验证要求。 |

**章节来源**
- [packages/llm/llm/src/index.ts:1-80](file://packages/llm/llm/src/index.ts#L1-L80)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [docs/cookbook/adding-an-llm-adapter.md:1-44](file://docs/cookbook/adding-an-llm-adapter.md#L1-L44)

## 核心组件

### 适配器抽象

`LlmAdapter` 是适配器必须实现的抽象基类。其核心职责包括：

- 描述提供商路由显示信息。
- 返回该路由的重试策略。
- 列出可 advertised 的模型。
- 解析精确模型的上下文、默认输出上限、推理努力级别、系统提示更新模式、工具更新模式。
- 准备一次生成调用，绑定模型元数据与流入口。
- 实现唯一的必填方法 `stream(options)`，按 `StreamChunk` 协议产出流。

所有 HTTP 请求必须包含 attribution 头，以便平台追踪归属。

**章节来源**
- [packages/llm/llm/src/index.ts:184-285](file://packages/llm/llm/src/index.ts#L184-L285)
- [docs/subsystems/llm-streaming.md:917-996](file://docs/subsystems/llm-streaming.md#L917-L996)

### 流式块协议

`StreamChunk` 是适配器与上层之间的唯一流契约。适配器负责：

- 按首次出现顺序分配 `block` 索引，并在同一块的增量中复用该索引。
- 文本、推理、工具调用增量以 delta 形式发出。
- 工具调用的 `arguments` 必须是完整 JSON 字符串；增量通过 `argumentsDelta` 传递。
- 在结束前发出 `usage`，结束后不得再发出任何块。
- 成功结束时携带可选的 `replayState`，用于历史重放。
- 失败时抛出 `LlmError`，或发出 `finish { kind: 'error' | 'aborted' }`。

```mermaid
flowchart TD
Start["开始流式生成"] --> BlockStart["发出 block-start"]
BlockStart --> Delta["发出 text-delta / reasoning-delta / tool-call-delta"]
Delta --> BlockEnd["发出 block-end"]
BlockEnd --> Usage["发出 usage"]
Usage --> Finish["发出 finish"]
Finish --> End["结束"]
Delta --> Error{"是否发生传输或协议错误？"}
Error --> |是| Throw["抛出 LlmError"]
Error --> |否| Delta
```

**图表来源**
- [packages/llm/llm/src/types.ts:488-508](file://packages/llm/llm/src/types.ts#L488-L508)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

### 请求选项与消息格式

`GenerateOptions` 是适配器收到的完整请求视图，包含：

- `provider`：注册的提供商路由键。
- `model`：提供商模型 id。
- `messages`：按提供商可见顺序排列的消息。
- `tools`：工具 schema。
- `temperature`、`maxTokens`、`stop`、`signal`、`sessionId`、`purpose` 等控制字段。

适配器不应自行决定业务消息结构；消息由智能体循环或调用方组装后传入。若适配器无法支持某个选项，应抛出 `UNSUPPORTED_OPTION`，而不是静默丢弃。

**章节来源**
- [packages/llm/llm/src/types.ts:560-606](file://packages/llm/llm/src/types.ts#L560-L606)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

### 错误与重试事实

`LlmFailure` 是跨提供商、可序列化的结构化失败事实，包含人类可读消息、稳定机器码、HTTP 状态、提供商建议延迟、请求 id 和图片 offload 计数。`LlmError` 将运行时错误包装为带 `failure` 字段的异常，供运行时和重试层消费。

**章节来源**
- [packages/llm/llm/src/types.ts:47-66](file://packages/llm/llm/src/types.ts#L47-L66)
- [packages/llm/llm/src/index.ts:83-148](file://packages/llm/llm/src/index.ts#L83-L148)

## 架构总览

```mermaid
sequenceDiagram
participant Loop as "智能体循环"
participant Runtime as "LlmRuntime"
participant Adapter as "LlmAdapter 实现"
participant Provider as "模型提供商"
participant Retry as "llm-retry 插件"
Loop->>Runtime : "stream(options)"
Runtime->>Runtime : "选择适配器并捕获重试策略"
Runtime->>Adapter : "stream(options)"
Adapter->>Provider : "发起 HTTP/SSE 请求"
Provider-->>Adapter : "block-start / delta / block-end"
Adapter-->>Runtime : "StreamChunk"
Runtime-->>Loop : "流式块"
Provider-->>Adapter : "usage + finish"
Adapter-->>Runtime : "usage + finish"
Runtime-->>Loop : "usage + finish"
Note over Adapter,Provider : "失败时抛出 LlmError 或发出 error/aborted finish"
Loop->>Retry : "agent/request-error"
Retry->>Runtime : "读取 LlmFailure 与重试策略"
Retry->>Runtime : "按需重新发起请求"
```

**图表来源**
- [packages/llm/llm/src/index.ts:336-458](file://packages/llm/llm/src/index.ts#L336-L458)
- [packages/llm/llm-deepseek/src/adapter.ts:70-190](file://packages/llm/llm-deepseek/src/adapter.ts#L70-L190)
- [packages/llm/llm-pi-ai/src/adapter.ts:404-512](file://packages/llm/llm-pi-ai/src/adapter.ts#L404-L512)
- [packages/llm/llm-retry/README.md:56-80](file://packages/llm/llm-retry/README.md#L56-L80)

## 详细组件分析

### DeepSeek 适配器

DeepSeek 适配器直接调用 Messages API，使用 `fetch` 发送 POST 请求，并通过 SSE 解析器消费流。其关键行为包括：

- 使用 `AbortSignal.any` 合并调用方取消信号与内部消费者信号。
- 使用空闲 watchdog 检测流空闲超时。
- 先尝试文件引用上传；失败时回退到内联图片。
- 构造请求扩展、beta 标记、用户 id、会话 id 和认证头。
- 非 OK 响应解析提供商错误，必要时触发文件重试。
- 成功响应通过 `translate(parseSse(...))` 转换为 `StreamChunk`。
- 最终清理迭代器，避免被放弃的请求永久挂起。

```mermaid
classDiagram
class DeepSeekAdapter {
+providerInfo(provider)
+providerRetryPolicy(provider)
+listModels(provider)
+resolveModel(provider, model, signal)
+imageRequestPricing(provider, model)
+imageRequestTarget(provider, model, image)
+prepareCall(provider, model, signal)
+stream(options)
-connection(signal)
-generate(options, connection)
-request(options, connection, signal, activity)
}
```

**图表来源**
- [packages/llm/llm-deepseek/src/adapter.ts:21-192](file://packages/llm/llm-deepseek/src/adapter.ts#L21-L192)

**章节来源**
- [packages/llm/llm-deepseek/src/adapter.ts:21-192](file://packages/llm/llm-deepseek/src/adapter.ts#L21-L192)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)

### Pi-AI 多提供商适配器

Pi-AI 适配器通过 SDK 统一管理多个提供商路由。其特点包括：

- 每个操作构建不可变快照，避免配置变更影响正在进行的请求。
- 从配置解析 API key，优先使用凭证服务，否则回退到环境变量。
- 校验不支持的选项，例如 `stop`。
- 检查图片输入能力，缺失附件服务时报错。
- 将上下文、工具、推理努力、温度、最大 token 数映射到 SDK 选项。
- 使用 idle watchdog 保护流空闲超时。
- 将 SDK 事件转换为 `StreamChunk`，并在消费者提前退出时主动中止底层流。

```mermaid
classDiagram
class PiAiAdapter {
+providerInfo(provider)
+providerRetryPolicy(provider)
+listModels(provider)
+resolveModel(provider, model, signal)
+prepareCall(provider, model, signal)
+stream(options)
-current()
-profileOf(snapshot, provider)
-modelOf(snapshot, provider, model)
-streamWithSnapshot(options, snapshot)
}
```

**图表来源**
- [packages/llm/llm-pi-ai/src/adapter.ts:283-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L283-L514)

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [packages/llm/llm-pi-ai/src/adapter.ts:283-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L283-L514)

### 适配器注册与插件挂载

适配器通过 Cordis 插件机制挂载。Cookbook 示例展示了一个最小适配器形状：

- 继承 `LlmAdapter`。
- 实现 `stream(options)`。
- 导出 `name`、`inject`、`Config`。
- 在 `apply(ctx, config)` 中调用 `ctx.llm.registerAdapter(['my-provider'], new MyAdapter(...))`。

注册是 effect-based 且 HMR 安全；每个提供商路由对应一个适配器实例；重复注册会抛错；多路由注册是全有或全无。

**章节来源**
- [docs/cookbook/adding-an-llm-adapter.md:1-44](file://docs/cookbook/adding-an-llm-adapter.md#L1-L44)
- [packages/llm/llm/src/index.ts:375-458](file://packages/llm/llm/src/index.ts#L375-L458)

### 重试机制与智能体循环集成

重试不在适配器内部硬编码，而是在智能体循环层的 `agent/request-error` 水线上处理：

- 失败发生在最终适配器选择之前时，没有提供商策略，保持原样向下传递。
- 正常模式下， ineligible 失败码或预算耗尽时委托下游。
- 总是模式下，超过上限的提供商延迟使用本地退避。
- 重试决策写入会话事件，崩溃或取消不会留下不可见待重试项。
- 适配器测试覆盖 400、401/403、429、5xx、连接、流截断、超时、取消、Retry-After、请求 id 等路径。

```mermaid
flowchart TD
Fail["适配器失败"] --> Classify["分类 LlmFailure"]
Classify --> Policy{"是否有提供商重试策略？"}
Policy --> |无| Terminal["终端失败"]
Policy --> |有| Mode{"重试模式"}
Mode --> |normal| Eligible{"失败码 eligible？"}
Eligible --> |否| Terminal
Eligible --> |是| Budget{"预算未耗尽？"}
Budget --> |否| Terminal
Budget --> |是| Delay["计算延迟"]
Mode --> |always| Delay
Delay --> Schedule["记录 llm/retry 事件"]
Schedule --> Wait["等待退避"]
Wait --> Retry["重新发起请求"]
```

**图表来源**
- [packages/llm/llm-retry/README.md:56-80](file://packages/llm/llm-retry/README.md#L56-L80)

**章节来源**
- [packages/llm/llm-retry/README.md:56-80](file://packages/llm/llm-retry/README.md#L56-L80)

## 依赖关系分析

```mermaid
graph LR
Types["llm/types.ts<br/>StreamChunk、GenerateOptions、FinishReason"] --> Runtime["llm/index.ts<br/>LlmRuntime、LlmAdapter"]
Runtime --> DeepSeek["llm-deepseek/adapter.ts"]
Runtime --> PiAi["llm-pi-ai/adapter.ts"]
PiAiIndex["llm-pi-ai/index.ts"] --> PiAi
DeepSeekIndex["llm-deepseek/index.ts"] --> DeepSeek
Retry["llm-retry/README.md"] --> Runtime
```

**图表来源**
- [packages/llm/llm/src/types.ts:1-609](file://packages/llm/llm/src/types.ts#L1-L609)
- [packages/llm/llm/src/index.ts:1-80](file://packages/llm/llm/src/index.ts#L1-L80)
- [packages/llm/llm-deepseek/src/index.ts:1-50](file://packages/llm/llm-deepseek/src/index.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)

### 耦合与内聚

- `types.ts` 定义跨包共享的流式与请求词汇，降低适配器与上层耦合。
- `LlmRuntime` 集中注册、目录、发现、重试策略查询和模型元数据归一化。
- DeepSeek 适配器内聚了文件、图片、SSE、序列化与传输错误映射。
- Pi-AI 适配器内聚了多提供商配置、认证、模型目录、上下文转换和流转换。
- 重试逻辑位于循环层，适配器只负责抛出或发出标准化失败。

**章节来源**
- [packages/llm/llm/src/index.ts:336-458](file://packages/llm/llm/src/index.ts#L336-L458)
- [packages/llm/llm-deepseek/src/adapter.ts:21-192](file://packages/llm/llm-deepseek/src/adapter.ts#L21-L192)
- [packages/llm/llm-pi-ai/src/adapter.ts:283-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L283-L514)

## 性能与连接管理

### 流式性能要点

- 适配器应在收到提供商结束标记后再缓冲 `usage` 和 `finish`，以兼容某些提供商在流末尾发送仅 usage 的块。
- 工具调用参数必须作为原始 JSON 字符串端到端传递，增量以 `argumentsDelta` 发出。
- 块索引应按首次出现顺序分配，并在同块增量中复用。
- 不要阻塞流；使用异步迭代器逐块产出。
- 对不支持的选项抛出 `UNSUPPORTED_OPTION`，避免静默降级导致计费或行为不一致。

### 连接与取消

- 始终尊重 `options.signal`，将其传给 fetch 或 SDK。
- DeepSeek 适配器使用 `AbortController` 与 `idleWatchdog` 组合信号，空闲超时转为 `TIMEOUT`。
- Pi-AI 适配器同样使用 idle watchdog，并在消费者提前退出时主动中止底层流。
- 适配器应在 `finally` 中清理迭代器，避免被放弃的请求永久挂起。

### 图片与文件预算

- DeepSeek 适配器支持文件上传与图片 offload，当请求超出预算时返回 `IMAGE_OFFLOAD_REQUIRED`。
- Pi-AI 适配器根据模型与配置计算图片预算，拒绝不支持的图片输入或缺少附件服务的情况。

**章节来源**
- [packages/llm/llm-deepseek/src/adapter.ts:70-190](file://packages/llm/llm-deepseek/src/adapter.ts#L70-L190)
- [packages/llm/llm-pi-ai/src/adapter.ts:404-512](file://packages/llm/llm-pi-ai/src/adapter.ts#L404-L512)
- [packages/llm/llm/src/types.ts:198-227](file://packages/llm/llm/src/types.ts#L198-L227)

## 故障排查指南

### 常见错误码与含义

| 错误场景 | 推荐处理方式 |
|---|---|
| 缺少凭证 | 抛出 `MISSING_CREDENTIAL`，提示用户设置凭证或环境变量。 |
| 不支持的选项 | 抛出 `UNSUPPORTED_OPTION`，不静默丢弃。 |
| 未知模型 | 抛出 `UNKNOWN_MODEL`，提示检查模型 id 与路由配置。 |
| 传输失败 | 抛出 `TRANSPORT` 或 `TIMEOUT`，保留 cause。 |
| 提供商错误 | 使用 `LlmError.fromFailure` 包装 `LlmFailure`。 |
| 流空闲超时 | 抛出 `TIMEOUT`，区分调用方取消与空闲超时。 |
| 调用方取消 | 抛出 `ABORTED`。 |

### 调试建议

- 确认适配器发出的 `usage` 在 `finish` 之前，且结束后不再发出任何块。
- 确认工具调用参数是原始 JSON 字符串，增量使用 `argumentsDelta`。
- 确认块索引在首次出现时分配，并在同块增量中复用。
- 确认 `options.signal` 已传递给底层网络或 SDK。
- 确认非 OK 响应被正确解析为 `LlmFailure`，并携带 status、message、code。
- 确认重试策略由 `LlmRuntime` 与 `llm-retry` 插件处理，适配器不应自行实现指数退避。

**章节来源**
- [packages/llm/llm/src/index.ts:83-148](file://packages/llm/llm/src/index.ts#L83-L148)
- [packages/llm/llm-deepseek/src/adapter.ts:164-190](file://packages/llm/llm-deepseek/src/adapter.ts#L164-L190)
- [packages/llm/llm-pi-ai/src/adapter.ts:404-512](file://packages/llm/llm-pi-ai/src/adapter.ts#L404-L512)
- [docs/cookbook/adding-an-llm-adapter.md:25-35](file://docs/cookbook/adding-an-llm-adapter.md#L25-L35)

## 结论

LLM 适配器开发的核心在于严格遵守 `StreamChunk` 协议、正确处理错误与取消、尊重 `options.signal`，并将重试、重试策略和会话持久化交给上层运行时与插件。DeepSeek 适配器适合需要精细控制 HTTP、SSE 和文件/图片投影的场景；Pi-AI 适配器适合快速接入多个 OpenAI、Anthropic 等提供商，并通过配置动态生效。无论选择哪种路径，都应遵循 Cookbook 中的协议义务、注册方式和验证要求。

## 附录：适配器实现清单

| 任务 | 参考位置 |
|---|---|
| 适配器抽象与运行时 | [packages/llm/llm/src/index.ts](file://packages/llm/llm/src/index.ts) |
| 流式块与请求类型 | [packages/llm/llm/src/types.ts](file://packages/llm/llm/src/types.ts) |
| DeepSeek 适配器实现 | [packages/llm/llm-deepseek/src/adapter.ts](file://packages/llm/llm-deepseek/src/adapter.ts) |
| DeepSeek 包导出 | [packages/llm/llm-deepseek/src/index.ts](file://packages/llm/llm-deepseek/src/index.ts) |
| Pi-AI 插件入口 | [packages/llm/llm-pi-ai/src/index.ts](file://packages/llm/llm-pi-ai/src/index.ts) |
| Pi-AI 适配器实现 | [packages/llm/llm-pi-ai/src/adapter.ts](file://packages/llm/llm-pi-ai/src/adapter.ts) |
| 适配器编写指南 | [docs/cookbook/adding-an-llm-adapter.md](file://docs/cookbook/adding-an-llm-adapter.md) |
| 适配器子系统文档 | [docs/subsystems/llm-streaming.md](file://docs/subsystems/llm-streaming.md) |
| 重试策略说明 | [packages/llm/llm-retry/README.md](file://packages/llm/llm-retry/README.md) |