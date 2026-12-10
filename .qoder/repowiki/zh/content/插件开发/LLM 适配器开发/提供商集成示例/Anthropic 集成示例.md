# Anthropic 集成示例

<cite>
**本文引用的文件**
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts)
- [packages/llm/llm-pi-ai/src/config.ts](file://packages/llm/llm-pi-ai/src/config.ts)
- [packages/llm/llm-pi-ai/src/provider.ts](file://packages/llm/llm-pi-ai/src/provider.ts)
- [packages/llm/llm-pi-ai/src/catalog.ts](file://packages/llm/llm-pi-ai/src/catalog.ts)
- [packages/llm/llm-pi-ai/src/models.ts](file://packages/llm/llm-pi-ai/src/models.ts)
- [packages/llm/llm-pi-ai/src/stream.ts](file://packages/llm/llm-pi-ai/src/stream.ts)
- [packages/llm/llm-pi-ai/README.md](file://packages/llm/llm-pi-ai/README.md)
- [apps/cli/tests/profiles/headless/tests/credentials.e2e.ts](file://apps/cli/tests/profiles/headless/tests/credentials.e2e.ts)
- [docs/subsystems/llm-streaming.zh.md](file://docs/subsystems/llm-streaming.zh.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文件面向需要在 DeepSeek Harness 中集成 Anthropic Claude 模型的工程团队，提供从配置、连接、流式响应到重试与容量控制的完整实践说明。重点覆盖：
- 环境变量与密钥管理（ANTHROPIC_API_KEY）
- 上下文窗口与模型特定参数
- 模型过滤、容量修正与重试策略
- 流式响应处理、系统提示词支持与消息格式转换
- 性能优化建议与常见问题排查

## 项目结构
Anthropic 集成位于 llm-pi-ai 适配器包内，围绕“提供商路由 + 模型目录 + 协议适配 + 流式翻译”组织代码：
- provider-data.generated.ts：声明各提供商的环境变量与默认端点
- config.ts：配置校验、默认值解析、重试策略与图片预算等
- provider.ts：构建 pi-ai Provider，复用或创建协议实现
- catalog.ts：模型目录解析、兼容开关、推理能力映射
- models.ts：模型集合与推理级别、对话更新模式
- stream.ts：pi-ai 事件到 Harness 流式协议的翻译与错误分类

```mermaid
graph TB
A["配置层<br/>config.ts"] --> B["目录解析<br/>catalog.ts"]
B --> C["Provider 构建<br/>provider.ts"]
C --> D["模型集合<br/>models.ts"]
D --> E["流式翻译<br/>stream.ts"]
A --> F["环境/端点数据<br/>provider-data.generated.ts"]
E --> G["外部服务<br/>Anthropic API"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:105-214](file://packages/llm/llm-pi-ai/src/config.ts#L105-L214)
- [packages/llm/llm-pi-ai/src/catalog.ts:651-671](file://packages/llm/llm-pi-ai/src/catalog.ts#L651-L671)
- [packages/llm/llm-pi-ai/src/provider.ts:168-193](file://packages/llm/llm-pi-ai/src/provider.ts#L168-L193)
- [packages/llm/llm-pi-ai/src/models.ts:43-53](file://packages/llm/llm-pi-ai/src/models.ts#L43-L53)
- [packages/llm/llm-pi-ai/src/stream.ts:153-254](file://packages/llm/llm-pi-ai/src/stream.ts#L153-L254)
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts:12-12](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L12-L12)

**章节来源**
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts:1-53](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L1-L53)
- [packages/llm/llm-pi-ai/src/config.ts:1-614](file://packages/llm/llm-pi-ai/src/config.ts#L1-L614)
- [packages/llm/llm-pi-ai/src/provider.ts:1-194](file://packages/llm/llm-pi-ai/src/provider.ts#L1-L194)
- [packages/llm/llm-pi-ai/src/catalog.ts:1-800](file://packages/llm/llm-pi-ai/src/catalog.ts#L1-L800)
- [packages/llm/llm-pi-ai/src/models.ts:1-93](file://packages/llm/llm-pi-ai/src/models.ts#L1-L93)
- [packages/llm/llm-pi-ai/src/stream.ts:1-255](file://packages/llm/llm-pi-ai/src/stream.ts#L1-L255)

## 核心组件
- 提供商数据与环境变量
  - anthropic 的默认端点与认证环境变量由生成数据声明，包含 ANTHROPIC_AUTH_TOKEN、ANTHROPIC_OAUTH_TOKEN、ANTHROPIC_API_KEY 等。
- 配置与校验
  - providers 字典按路由键组织；apiKeyEnv 引用凭证名，不直接携带密钥；支持 baseURL、models、modelOverrides、compat、defaultContextWindow、defaultMaxTokens、headers、reasoning、thinkingBudgets、cacheRetention、transport、timeoutMs、websocketConnectTimeoutMs、streamIdleTimeoutMs、图片预算与重试策略等。
- Provider 构建
  - 若路由匹配已安装目录且未覆写协议，则复用目录 Provider；否则通过协议表创建静态 Provider。
- 模型目录与兼容性
  - 合并已安装目录与用户配置，解析 modalities、reasoningEfforts、thinkingLevelMap、compat 开关等。
- 流式响应
  - 将 pi-ai 事件转换为 Harness StreamChunk，处理文本、思考块、工具调用、用量与终止原因，并分类错误。

**章节来源**
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts:12-12](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L12-L12)
- [packages/llm/llm-pi-ai/src/config.ts:105-214](file://packages/llm/llm-pi-ai/src/config.ts#L105-L214)
- [packages/llm/llm-pi-ai/src/provider.ts:168-193](file://packages/llm/llm-pi-ai/src/provider.ts#L168-L193)
- [packages/llm/llm-pi-ai/src/catalog.ts:603-671](file://packages/llm/llm-pi-ai/src/catalog.ts#L603-L671)
- [packages/llm/llm-pi-ai/src/stream.ts:153-254](file://packages/llm/llm-pi-ai/src/stream.ts#L153-L254)

## 架构总览
下图展示从配置到流式响应的端到端流程，以及 Anthropic 相关的关键节点。

```mermaid
sequenceDiagram
participant U as "调用方"
participant C as "配置与目录<br/>config.ts / catalog.ts"
participant P as "Provider 构建<br/>provider.ts"
participant M as "模型集合<br/>models.ts"
participant S as "流式翻译<br/>stream.ts"
participant A as "Anthropic API"
U->>C : 读取 providers 配置
C->>C : 校验字段/默认值/重试策略
C->>P : 构建 Provider复用或创建
P->>M : 注册模型与协议
U->>S : 发起流式请求
S->>A : 发送带 apiKey 的请求
A-->>S : 返回事件流
S-->>U : 输出 StreamChunk文本/思考/工具/用量/完成
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)
- [packages/llm/llm-pi-ai/src/provider.ts:168-193](file://packages/llm/llm-pi-ai/src/provider.ts#L168-L193)
- [packages/llm/llm-pi-ai/src/models.ts:43-53](file://packages/llm/llm-pi-ai/src/models.ts#L43-L53)
- [packages/llm/llm-pi-ai/src/stream.ts:153-254](file://packages/llm/llm-pi-ai/src/stream.ts#L153-L254)

## 详细组件分析

### 环境变量与连接配置（ANTHROPIC_API_KEY）
- 环境变量
  - anthropic 的 env 列表包含 ANTHROPIC_AUTH_TOKEN、ANTHROPIC_OAUTH_TOKEN、ANTHROPIC_API_KEY 等；默认端点为 https://api.anthropic.com。
- 凭证引用
  - 配置中的 apiKeyEnv 仅保存环境变量名，实际密钥在每次请求时通过凭证 seam 解析，避免密钥进入配置文件。
- 自定义端点
  - 可通过 baseURL 指向代理或私有网关；同时可设置 headers 注入额外请求头。

```mermaid
flowchart TD
Start(["开始"]) --> Env["读取环境变量<br/>ANTHROPIC_API_KEY 等"]
Env --> Ref["配置 apiKeyEnv 引用"]
Ref --> BaseURL{"是否指定 baseURL?"}
BaseURL --> |是| Override["使用自定义端点"]
BaseURL --> |否| Default["使用默认端点"]
Override --> Headers["可选注入 headers"]
Default --> Headers
Headers --> Ready(["准备就绪"])
```

**图表来源**
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts:12-12](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L12-L12)
- [packages/llm/llm-pi-ai/src/config.ts:105-118](file://packages/llm/llm-pi-ai/src/config.ts#L105-L118)

**章节来源**
- [packages/llm/llm-pi-ai/src/provider-data.generated.ts:12-12](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L12-L12)
- [packages/llm/llm-pi-ai/src/config.ts:105-118](file://packages/llm/llm-pi-ai/src/config.ts#L105-L118)

### 上下文窗口与模型特定参数
- 上下文窗口
  - defaultContextWindow 为未显式声明模型的默认容量；可在 models 条目中为具体模型覆盖 contextWindow。
- 最大输出
  - defaultMaxTokens 为未显式声明模型的默认输出能力；models.maxTokens 可为具体模型设置每请求默认值。
- 输入模态
  - defaultInput 为未声明模型的默认输入模态（如 text/image），用于手声明的视觉模型启用图像。
- 推理能力
  - reasoningEfforts 控制可用推理级别及其线网拼写；xhigh/max 需显式映射。
- 兼容开关
  - compat 提供 per-route/per-model 的 wire 兼容项，例如 supportsTemperature、supportsCacheControlOnTools、forceAdaptiveThinking 等。

```mermaid
classDiagram
class PiAiModelProfile {
+string id
+number contextWindow
+number maxTokens
+PiAiModality[] input
+false|PiAiReasoningEfforts reasoningEfforts
+PiAiCompatProfile compat
}
class PiAiProviderProfile {
+string apiKeyEnv
+string baseURL
+PiAiModelProfile[] models
+Record~string, PiAiModelOverride~ modelOverrides
+PiAiCompatProfile compat
+number defaultContextWindow
+number defaultMaxTokens
+PiAiModality[] defaultInput
+ModelThinkingLevel reasoning
+ThinkingBudgets thinkingBudgets
+CacheRetention cacheRetention
+Transport transport
+number timeoutMs
+number websocketConnectTimeoutMs
+number streamIdleTimeoutMs
+RetryPolicyConfig retryPolicy
}
PiAiProviderProfile "1" --> "0..*" PiAiModelProfile : "models"
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:105-214](file://packages/llm/llm-pi-ai/src/config.ts#L105-L214)
- [packages/llm/llm-pi-ai/src/catalog.ts:603-671](file://packages/llm/llm-pi-ai/src/catalog.ts#L603-L671)

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:143-214](file://packages/llm/llm-pi-ai/src/config.ts#L143-L214)
- [packages/llm/llm-pi-ai/src/catalog.ts:603-671](file://packages/llm/llm-pi-ai/src/catalog.ts#L603-L671)

### 模型过滤、容量修正与重试策略
- 模型过滤
  - 通过 providers.models 列出可用模型；modelOverrides 可按 id 微调单个模型的能力与兼容项。
- 容量修正
  - defaultContextWindow/defaultMaxTokens/defaultInput 作为兜底；models 条目优先；目录合并后形成最终能力。
- 重试策略
  - retryPolicy 为每路由捕获的策略；缺失时使用正常模式与五次重试；可与 dsh-llm-retry 组合增强恢复。

```mermaid
flowchart TD
A["providers.models"] --> B["合并目录模型"]
B --> C["应用 modelOverrides"]
C --> D["计算 defaultContextWindow/MaxTokens/Input"]
D --> E["生成 ResolvedProfiles"]
E --> F["retryPolicy 解析与固化"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)
- [packages/llm/llm-pi-ai/src/catalog.ts:651-671](file://packages/llm/llm-pi-ai/src/catalog.ts#L651-L671)

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)
- [packages/llm/llm-pi-ai/README.md:36-77](file://packages/llm/llm-pi-ai/README.md#L36-L77)

### 流式响应处理、系统提示词支持与消息格式转换
- 流式事件翻译
  - toStreamChunks 将 pi-ai 的 AssistantMessageEvent 转为 StreamChunk，包括文本、思考块、工具调用、用量与完成事件。
- 终止原因映射
  - mapStopReason 将 stopReason 映射为 Harness 的 FinishReason，识别空响应、上下文溢出、配额超限、传输中断等。
- 错误分类
  - classifyPiAiError 根据状态码与消息文本分类为 AUTH、RATE_LIMIT、INVALID_REQUEST、SERVER、TIMEOUT、TRANSPORT 等。
- 系统提示词与工具更新
  - conversationUpdates 基于模型协议能力决定 systemPromptUpdate 与 toolUpdate 的模式（in-history/addition-only）。

```mermaid
sequenceDiagram
participant S as "stream.ts"
participant P as "pi-ai 事件"
participant H as "Harness 流"
P-->>S : start/text_start/thinking_start/toolcall_start
S-->>H : block-start
P-->>S : text_delta/thinking_delta/toolcall_delta
S-->>H : text-delta/reasoning-delta/tool-call-delta
P-->>S : done/error
S-->>H : usage + finish(reason)
```

**图表来源**
- [packages/llm/llm-pi-ai/src/stream.ts:153-254](file://packages/llm/llm-pi-ai/src/stream.ts#L153-L254)
- [packages/llm/llm-pi-ai/src/models.ts:75-92](file://packages/llm/llm-pi-ai/src/models.ts#L75-L92)

**章节来源**
- [packages/llm/llm-pi-ai/src/stream.ts:1-255](file://packages/llm/llm-pi-ai/src/stream.ts#L1-L255)
- [packages/llm/llm-pi-ai/src/models.ts:75-92](file://packages/llm/llm-pi-ai/src/models.ts#L75-L92)

### 完整配置示例要点
- 基础连接
  - 设置 apiKeyEnv 为 ANTHROPIC_API_KEY；如需代理，设置 baseURL。
- 模型清单
  - 在 models 中列出 claude-sonnet-4-5 等模型，并设置 contextWindow。
- 图片预算
  - 配置 maxRequestImageBytes、maxRequestImages、requestImagePixelBudget、requestImageMaxDimension、requestImageMaxBytes 等。
- 重试策略
  - 为 anthropic 路由设置 retryPolicy（mode、maxRetries 等）。
- 兼容与推理
  - 通过 compat 设置 supportsTemperature、supportsCacheControlOnTools、forceAdaptiveThinking 等；reasoning 与 thinkingBudgets 控制推理行为。

参考路径：
- [packages/llm/llm-pi-ai/README.md:36-77](file://packages/llm/llm-pi-ai/README.md#L36-L77)

**章节来源**
- [packages/llm/llm-pi-ai/README.md:36-77](file://packages/llm/llm-pi-ai/README.md#L36-L77)

## 依赖关系分析
- 内部依赖
  - config.ts 依赖 catalog.ts 进行模型目录解析与兼容项校验；provider.ts 依赖 catalog.ts 与 models.ts 构建 Provider；stream.ts 依赖 dsh-llm 的错误类型与 pi-ai 的事件类型。
- 外部依赖
  - pi-ai 提供的 builtinProviders/builtinModels、anthropic-messages.lazy 等协议实现；dsh-llm 的 LlmError、重试策略与流式协议。

```mermaid
graph LR
CFG["config.ts"] --> CAT["catalog.ts"]
CFG --> PROV["provider.ts"]
PROV --> MOD["models.ts"]
STR["stream.ts"] --> LLM["@deepseek-ai/dsh-llm"]
STR --> PI["@earendil-works/pi-ai"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:1-614](file://packages/llm/llm-pi-ai/src/config.ts#L1-L614)
- [packages/llm/llm-pi-ai/src/provider.ts:1-194](file://packages/llm/llm-pi-ai/src/provider.ts#L1-L194)
- [packages/llm/llm-pi-ai/src/stream.ts:1-255](file://packages/llm/llm-pi-ai/src/stream.ts#L1-L255)

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:1-614](file://packages/llm/llm-pi-ai/src/config.ts#L1-L614)
- [packages/llm/llm-pi-ai/src/provider.ts:1-194](file://packages/llm/llm-pi-ai/src/provider.ts#L1-L194)
- [packages/llm/llm-pi-ai/src/stream.ts:1-255](file://packages/llm/llm-pi-ai/src/stream.ts#L1-L255)

## 性能考虑
- 流式空闲超时
  - streamIdleTimeoutMs 控制流读取期间的空闲间隔，默认 300 秒，需为正数且不大于 MAX_TIMER_DELAY_MS。
- 图片预算与离载
  - maxRequestImageBytes 限制 base64 总负载；imageOffloadCountQuantum 控制最旧图片离载步长；requestImagePixelBudget 控制像素预算；requestImageMaxDimension/MaxBytes 限制单图尺寸与字节。
- 传输与超时
  - timeoutMs 与 websocketConnectTimeoutMs 分别控制 HTTP/WS 连接超时；transport 可选择 sse/websocket/websocket-cached/auto。
- 重试策略
  - retryPolicy 为每路由捕获的策略；缺失时使用正常模式与五次重试；可与 dsh-llm-retry 组合增强恢复。

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:48-83](file://packages/llm/llm-pi-ai/src/config.ts#L48-L83)
- [packages/llm/llm-pi-ai/src/config.ts:171-214](file://packages/llm/llm-pi-ai/src/config.ts#L171-L214)
- [packages/llm/llm-pi-ai/src/config.ts:512-548](file://packages/llm/llm-pi-ai/src/config.ts#L512-L548)

## 故障排除指南
- 认证失败
  - 检查 ANTHROPIC_API_KEY 是否正确设置；确认 apiKeyEnv 引用正确；必要时通过 baseURL 指向代理。
- 速率限制与配额
  - 错误分类会识别 RATE_LIMIT 与 QUOTA_EXCEEDED；调整重试策略与退避时间。
- 请求体过大
  - 413 或 payload too large 会被归类为 INVALID_REQUEST；降低图片预算或启用图片离载。
- 上下文溢出
  - CONTEXT_WINDOW_EXCEEDED_CODE 会在 stopReason 或 pi-ai 溢出检测时触发；增大 contextWindow 或缩短历史。
- 流中断
  - TRANSPORT 错误可能来自网络/Socket 关闭；检查 websocketConnectTimeoutMs 与 transport 选择。

**章节来源**
- [packages/llm/llm-pi-ai/src/stream.ts:49-76](file://packages/llm/llm-pi-ai/src/stream.ts#L49-L76)
- [packages/llm/llm-pi-ai/src/stream.ts:88-136](file://packages/llm/llm-pi-ai/src/stream.ts#L88-L136)
- [apps/cli/tests/profiles/headless/tests/credentials.e2e.ts:22-52](file://apps/cli/tests/profiles/headless/tests/credentials.e2e.ts#L22-L52)

## 结论
通过 llm-pi-ai 适配器，Anthropic Claude 模型可在 DeepSeek Harness 中以安全、可配置、高性能的方式接入。重点在于：
- 使用 apiKeyEnv 引用环境变量，避免密钥泄露
- 合理设置上下文窗口、图片预算与重试策略
- 利用兼容开关与推理能力映射适配不同网关
- 借助流式翻译与错误分类提升可观测性与稳定性