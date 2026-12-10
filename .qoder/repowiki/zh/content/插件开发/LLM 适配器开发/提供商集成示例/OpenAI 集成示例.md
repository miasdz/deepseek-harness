# OpenAI 集成示例

<cite>
**本文引用的文件**
- [index.ts](file://packages/llm/llm-pi-ai/src/index.ts)
- [adapter.ts](file://packages/llm/llm-pi-ai/src/adapter.ts)
- [config.ts](file://packages/llm/llm-pi-ai/src/config.ts)
- [provider-data.generated.ts](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts)
- [discovery.ts](file://packages/llm/llm-pi-ai/src/discovery.ts)
- [types.ts](file://packages/llm/llm/src/types.ts)
- [sdk-options.spec.ts](file://packages/llm/llm-pi-ai/tests/sdk-options.spec.ts)
- [adapter.spec.ts](file://packages/llm/llm-pi-ai/tests/adapter.spec.ts)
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
本文件面向通过 pi-ai 适配器接入 OpenAI 提供商的开发者，提供端到端的配置与实现说明。内容涵盖：
- 环境变量与 API Key 设置
- 重试策略配置
- 模型目录管理与自定义基础 URL
- 完整的 YAML 配置示例（含认证、错误处理）
- 流式响应、工具调用与多模态能力的使用要点
- 调试技巧与常见问题定位

## 项目结构
OpenAI 集成由 llm-pi-ai 插件驱动，围绕“路由（route）—配置文件（profile）—适配器（adapter）—pi-ai SDK”的分层组织。关键文件职责如下：
- index.ts：插件入口，注册可配置提供者目录、模型发现、适配器注册与事件钩子
- adapter.ts：实现 LLM 适配接口，负责快照化配置、流式调用、请求头准备、图片预算与超时控制
- config.ts：配置模式与校验，解析 profile 默认值、重试策略、图像参数等
- provider-data.generated.ts：内置提供商元数据（默认 base URL、环境变量名）
- discovery.ts：模型发现流程，按 baseURL 与协议列出可用模型
- types.ts：LLM 消息类型（包含 tool-call 等块）
- tests/sdk-options.spec.ts、tests/adapter.spec.ts：SDK 选项与适配器行为验证

```mermaid
graph TB
subgraph "插件层"
A["index.ts<br/>插件入口"]
B["config.ts<br/>配置与校验"]
C["provider-data.generated.ts<br/>提供商元数据"]
end
subgraph "适配层"
D["adapter.ts<br/>LLM 适配实现"]
E["discovery.ts<br/>模型发现"]
end
subgraph "外部依赖"
F["pi-ai SDK"]
G["凭证服务/环境变量"]
end
A --> B
A --> C
A --> D
D --> F
A --> E
D --> G
```

**图表来源**
- [index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [config.ts:1-120](file://packages/llm/llm-pi-ai/src/config.ts#L1-L120)
- [provider-data.generated.ts:1-53](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L1-L53)
- [adapter.ts:1-120](file://packages/llm/llm-pi-ai/src/adapter.ts#L1-L120)
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)

**章节来源**
- [index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [config.ts:1-120](file://packages/llm/llm-pi-ai/src/config.ts#L1-L120)
- [provider-data.generated.ts:1-53](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L1-L53)
- [adapter.ts:1-120](file://packages/llm/llm-pi-ai/src/adapter.ts#L1-L120)
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)

## 核心组件
- 插件入口（index.ts）
  - 注册可配置提供者目录、模型发现、适配器注册
  - 暴露请求头预处理事件，供贡献者注入追踪或租户信息
  - 将凭证解析、附件解析、思考块处理等钩子注入适配器
- 适配器（adapter.ts）
  - 以“快照”方式持有当前配置与模型集合，保证一次流式调用期间配置不变
  - 统一处理流式输出、空闲超时、中止信号、请求头合并与归属标记
  - 对图片输入进行预算控制与离载策略，避免请求超限
- 配置（config.ts）
  - 定义 PiAiProviderProfile、PiAiModelProfile、PiAiCompatProfile 等结构
  - 校验并解析默认值（上下文窗口、最大 token、输入模态、图像预算等）
  - 解析重试策略（RetryPolicyConfig），并在注册时捕获
- 提供商元数据（provider-data.generated.ts）
  - 内置 openai 的默认 base URL 与环境变量名（OPENAI_API_KEY）
- 模型发现（discovery.ts）
  - 根据 baseURL 与协议（如 openai-completions）查询模型列表
  - 未声明 baseURL 且无内置目录时抛出明确错误

**章节来源**
- [index.ts:120-423](file://packages/llm/llm-pi-ai/src/index.ts#L120-L423)
- [adapter.ts:140-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L140-L514)
- [config.ts:105-614](file://packages/llm/llm-pi-ai/src/config.ts#L105-L614)
- [provider-data.generated.ts:1-53](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L1-L53)
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)

## 架构总览
下图展示从应用侧发起生成请求到 pi-ai SDK 的完整链路，包括认证、请求头、流式传输与错误处理。

```mermaid
sequenceDiagram
participant App as "应用/Agent"
participant Adapter as "PiAiAdapter(adapter.ts)"
participant Plugin as "插件(index.ts)"
participant Config as "配置(config.ts)"
participant Discovery as "模型发现(discovery.ts)"
participant Provider as "OpenAI 网关"
participant SDK as "pi-ai SDK"
App->>Plugin : 注册适配器/目录/模型发现
Plugin->>Config : 解析 profiles / retryPolicy
Plugin->>Discovery : 按 baseURL + api 列举模型
App->>Adapter : stream({ provider, model, messages, tools })
Adapter->>Adapter : 快照化配置/模型/凭证
Adapter->>Plugin : 请求头预处理事件
Plugin-->>Adapter : 返回最终 headers
Adapter->>SDK : models.streamSimple(model, context, options)
SDK->>Provider : HTTP/SSE/WebSocket 请求
Provider-->>SDK : 流式分片
SDK-->>Adapter : 事件流
Adapter-->>App : StreamChunk 增量输出
Note over Adapter,Provider : 空闲超时/中止/重试边界由适配器与 SDK 共同保障
```

**图表来源**
- [index.ts:206-423](file://packages/llm/llm-pi-ai/src/index.ts#L206-L423)
- [adapter.ts:396-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L396-L514)
- [config.ts:487-614](file://packages/llm/llm-pi-ai/src/config.ts#L487-L614)
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)

## 详细组件分析

### 插件入口（index.ts）
- 作用
  - 注册可配置提供者目录，使 UI 能显示/编辑每个 route 的配置
  - 注册模型发现，支持在保存前探测端点能力
  - 注册适配器，并将 profiles、resolveApiKey、auth、prepareHeaders、附件解析等注入
- 关键点
  - 使用 Volatile 配置，变更时原子替换注册与目录，不中断正在进行的请求
  - 暴露 'llm-pi-ai/request-headers' 事件，允许贡献者注入请求头（需保留归属字段）
  - 凭证解析失败时抛出明确错误码（如 MISSING_CREDENTIAL），避免静默回退

```mermaid
flowchart TD
Start(["插件启动"]) --> Resolve["解析 profiles"]
Resolve --> Dir["注册可配置提供者目录"]
Resolve --> Disc["注册模型发现"]
Resolve --> Reg["注册适配器"]
Reg --> Events["监听 loader/volatile-update"]
Events --> ReReg{"配置变化?"}
ReReg --> |是| Replace["原子替换注册/目录"]
ReReg --> |否| End(["保持运行"])
```

**图表来源**
- [index.ts:206-423](file://packages/llm/llm-pi-ai/src/index.ts#L206-L423)

**章节来源**
- [index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [index.ts:206-423](file://packages/llm/llm-pi-ai/src/index.ts#L206-L423)

### 适配器（adapter.ts）
- 作用
  - 实现 LLM 适配接口：listModels、resolveModel、prepareCall、stream
  - 管理“快照”：每次操作读取当前 profiles，构建不可变 Models 集合
  - 处理流式：空闲超时、中止信号、请求头合并、图片预算、思考块绑定
- 关键点
  - 强制 maxRetries=0，由上层 agent 恢复层负责可见重试；适配器只负责一次 SDK 尝试
  - 请求头预处理后追加归属头，禁止覆盖
  - 图片输入若模型不支持则提前拒绝；需要持久附件服务

```mermaid
classDiagram
class PiAiAdapter {
+providerInfo(provider)
+providerRetryPolicy(provider)
+listModels(provider)
+resolveModel(provider, model)
+prepareCall(provider, model)
+stream(options)
-current()
-modelOf(snapshot, provider, model)
-profileOf(snapshot, provider)
}
class Snapshot {
+profiles
+models
}
PiAiAdapter --> Snapshot : "持有"
```

**图表来源**
- [adapter.ts:80-140](file://packages/llm/llm-pi-ai/src/adapter.ts#L80-L140)
- [adapter.ts:283-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L283-L514)

**章节来源**
- [adapter.ts:140-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L140-L514)

### 配置与校验（config.ts）
- 作用
  - 定义 PiAiProviderProfile、PiAiModelProfile、PiAiCompatProfile 等
  - 校验必填项、范围、互斥关系，解析默认值（如 defaultContextWindow、defaultMaxTokens、defaultInput）
  - 解析重试策略（RetryPolicyConfig），并在注册时捕获为不可变对象
- 关键点
  - 对 headers 做 Fetch 合法性校验
  - 对图像相关参数做严格约束（总量、数量、量子步长、像素预算、单图上限）
  - 对 reasoningEfforts 与 thinkingFormat 等 wire 兼容开关进行白名单校验

```mermaid
flowchart TD
In["输入 providers 字典"] --> Validate["字段校验/默认值填充"]
Validate --> Catalog["解析模型目录/兼容性开关"]
Catalog --> Retry["解析重试策略"]
Retry --> Out["输出 ResolvedPiAiProviderProfile"]
```

**图表来源**
- [config.ts:373-405](file://packages/llm/llm-pi-ai/src/config.ts#L373-L405)
- [config.ts:487-614](file://packages/llm/llm-pi-ai/src/config.ts#L487-L614)

**章节来源**
- [config.ts:105-614](file://packages/llm/llm-pi-ai/src/config.ts#L105-L614)

### 提供商元数据（provider-data.generated.ts）
- 作用
  - 提供内置提供商的默认 base URL 与环境变量名
- OpenAI 相关
  - openai：env 包含 OPENAI_API_KEY，defaultBaseURL 指向官方 v1 端点

**章节来源**
- [provider-data.generated.ts:1-53](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L1-L53)

### 模型发现（discovery.ts）
- 作用
  - 根据 baseURL 与协议（如 openai-completions）查询模型列表
  - 未声明 baseURL 且无内置目录时抛出明确错误，提示用户手动声明模型
- 关键点
  - 未识别协议会报错，要求手工声明模型
  - 鉴权失败时给出清晰指引（存储凭证或导出环境变量）

**章节来源**
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)

### 工具调用与消息类型（types.ts）
- 作用
  - 定义 tool-call、tool-addition、tool-removal 等消息块
- 适配器侧
  - 对 Anthropic 的特殊占位工具逻辑，确保历史中的工具更新不被折叠
  - 将工具调用结果映射为会话事件，供上层编排

**章节来源**
- [types.ts:111-152](file://packages/llm/llm/src/types.ts#L111-L152)
- [adapter.ts:420-432](file://packages/llm/llm-pi-ai/src/adapter.ts#L420-L432)

## 依赖关系分析
- 插件依赖
  - 配置模块（config.ts）：解析与校验
  - 提供商元数据（provider-data.generated.ts）：默认 base URL 与 env
  - 适配器（adapter.ts）：运行时调用
  - 模型发现（discovery.ts）：枚举模型
- 适配器依赖
  - pi-ai SDK：流式调用、模型集合、认证上下文
  - 凭证服务/环境变量：解析 apiKeyEnv
  - 附件服务：图片输入与预算控制
- 测试依赖
  - sdk-options.spec.ts：验证 SDK 重试边界与选项
  - adapter.spec.ts：验证路由、模型解析、错误码

```mermaid
graph LR
Index["index.ts"] --> Config["config.ts"]
Index --> ProviderData["provider-data.generated.ts"]
Index --> Adapter["adapter.ts"]
Index --> Discovery["discovery.ts"]
Adapter --> SDK["pi-ai SDK"]
Adapter --> Credentials["凭证/环境变量"]
Adapter --> Attachments["附件服务"]
```

**图表来源**
- [index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [adapter.ts:1-120](file://packages/llm/llm-pi-ai/src/adapter.ts#L1-L120)

**章节来源**
- [sdk-options.spec.ts:35-75](file://packages/llm/llm-pi-ai/tests/sdk-options.spec.ts#L35-L75)
- [adapter.spec.ts:116-1111](file://packages/llm/llm-pi-ai/tests/adapter.spec.ts#L116-L1111)

## 性能考虑
- 流式空闲超时：通过 streamIdleTimeoutMs 控制长时间无数据的连接保活，避免资源泄漏
- 图片预算：maxRequestImageBytes、maxRequestImages、imageOffloadCountQuantum、requestImagePixelBudget 等组合控制请求大小与离载策略
- 重试边界：适配器强制 maxRetries=0，由上层 agent 恢复层负责可见重试，避免重复计费与状态不一致
- 头部合并：请求头预处理后追加归属头，避免覆盖，减少额外网络开销

[本节为通用指导，无需代码引用]

## 故障排查指南
- 缺少凭证
  - 现象：listModels 返回空或抛出 MISSING_CREDENTIAL
  - 排查：确认 apiKeyEnv 指向的环境变量已设置或通过凭证服务写入
  - 参考：凭证解析与错误抛出路径
- 未声明 baseURL 且无内置目录
  - 现象：DISCOVERY_FAILED 或 DISCOVERY_UNSUPPORTED
  - 排查：为自定义网关设置 baseURL，或在 models 中手工声明模型
- 请求头非法
  - 现象：REQUEST_HEADERS
  - 排查：检查 headers 键值是否合法，避免换行与敏感信息
- 图片输入被拒绝
  - 现象：UNSUPPORTED_CONTENT
  - 排查：确认模型 input 包含 image，并确保附件服务可用
- 重试行为异常
  - 现象：多次重试或无重试
  - 排查：适配器层固定 maxRetries=0，重试由上层恢复层控制；检查上层重试策略配置

**章节来源**
- [index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)
- [discovery.ts:338-365](file://packages/llm/llm-pi-ai/src/discovery.ts#L338-L365)
- [adapter.ts:446-514](file://packages/llm/llm-pi-ai/src/adapter.ts#L446-L514)
- [sdk-options.spec.ts:35-75](file://packages/llm/llm-pi-ai/tests/sdk-options.spec.ts#L35-L75)

## 结论
通过 pi-ai 适配器接入 OpenAI 的关键在于：
- 正确设置环境变量与 apiKeyEnv
- 按需自定义 baseURL 与模型目录
- 合理配置重试策略与图像预算
- 利用流式接口与工具调用能力，结合适配器的事件钩子完成扩展

以上实践可在不重启进程的情况下动态生效，并通过明确的错误码与日志快速定位问题。

[本节为总结，无需代码引用]

## 附录

### YAML 配置示例（OpenAI）
以下为最小可用的 OpenAI 路由配置示例，包含基础 URL 自定义、认证配置与重试策略。可根据部署情况调整。

```yaml
- id: llm
  name: '@deepseek-ai/dsh-llm-pi-ai'
  config:
    providers:
      openai:
        apiKeyEnv: OPENAI_API_KEY
        baseURL: https://api.openai.com/v1
        retryPolicy:
          mode: normal
          maxRetries: 2
        # 可选：显式声明模型与能力
        # models:
        #   - id: gpt-4o
        #     name: GPT-4o
        #     contextWindow: 128000
        #     maxTokens: 4096
        #     input: [text, image]
```

- 字段说明
  - apiKeyEnv：凭证环境变量名（如 OPENAI_API_KEY）
  - baseURL：OpenAI 兼容网关地址
  - retryPolicy：重试策略（mode、maxRetries）
  - models：可选，用于覆盖或补充内置目录中的模型能力

**章节来源**
- [index.ts:12-53](file://packages/llm/llm-pi-ai/src/index.ts#L12-L53)
- [provider-data.generated.ts:33-34](file://packages/llm/llm-pi-ai/src/provider-data.generated.ts#L33-L34)
- [config.ts:105-214](file://packages/llm/llm-pi-ai/src/config.ts#L105-L214)

### 流式响应与工具调用要点
- 流式响应
  - 适配器层统一处理空闲超时与中止信号，确保资源释放
  - 通过 toStreamChunks 将 pi-ai 事件转换为 StreamChunk
- 工具调用
  - 消息类型包含 tool-call/tool-addition/tool-removal
  - 对 Anthropic 的特殊占位工具逻辑，确保历史中的工具更新不被折叠

**章节来源**
- [adapter.ts:420-432](file://packages/llm/llm-pi-ai/src/adapter.ts#L420-L432)
- [types.ts:111-152](file://packages/llm/llm/src/types.ts#L111-L152)

### 多模态（图片）输入要点
- 前置校验：若模型 input 不包含 image，直接拒绝
- 预算控制：maxRequestImageBytes、maxRequestImages、imageOffloadCountQuantum、requestImagePixelBudget 等
- 附件服务：需要持久附件服务以解析图片引用

**章节来源**
- [adapter.ts:446-467](file://packages/llm/llm-pi-ai/src/adapter.ts#L446-L467)
- [config.ts:181-214](file://packages/llm/llm-pi-ai/src/config.ts#L181-L214)