# pi-ai 通用适配器使用

<cite>
**本文引用的文件**   
- [packages/llm/llm-pi-ai/src/index.ts](file://packages/llm/llm-pi-ai/src/index.ts)
- [packages/llm/llm-pi-ai/src/config.ts](file://packages/llm/llm-pi-ai/src/config.ts)
- [packages/llm/llm-pi-ai/src/auth.ts](file://packages/llm/llm-pi-ai/src/auth.ts)
- [packages/llm/llm-pi-ai/src/login.ts](file://packages/llm/llm-pi-ai/src/login.ts)
- [packages/llm/llm-pi-ai/src/provider-row.ts](file://packages/llm/llm-pi-ai/src/provider-row.ts)
- [packages/llm/llm-pi-ai/src/registry.ts](file://packages/llm/llm-pi-ai/src/registry.ts)
- [docs/capability-seams.md](file://docs/capability-seams.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与调试建议](#性能与调试建议)
8. [故障排查](#故障排查)
9. [结论](#结论)

## 简介

`pi-ai` 通用适配器通过一个插件实例管理多个提供商路由。每个路由由 `providers` 配置中的键决定；若该键对应已安装的 `pi-ai` 提供商，则继承其端点、协议和模型目录作为默认值，用户配置逐字段覆盖。若该键不匹配任何内置提供商，则整个声明由用户显式提供。

凭据接缝允许在运行时动态更新密钥、端点和模型选择，而无需重启应用。路由集合或注册时捕获的重试策略发生变化时，适配器会原地重新注册同一实例，保证请求路径稳定。

## 项目结构

`llm-pi-ai` 包围绕“配置解析、提供商目录、凭据桥接、登录流程、路由注册”五个职责组织：

```mermaid
graph TB
A["插件入口<br/>index.ts"] --> B["配置与校验<br/>config.ts"]
A --> C["提供商目录<br/>catalog.ts"]
A --> D["凭据桥接<br/>auth.ts"]
A --> E["登录流程<br/>login.ts"]
A --> F["路由注册服务<br/>registry.ts"]
A --> G["单行提供商插件<br/>provider-row.ts"]
A --> H["适配器实现<br/>adapter.ts"]
A --> I["流式传输<br/>stream.ts"]
A --> J["模型发现<br/>discovery.ts"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [packages/llm/llm-pi-ai/src/config.ts:1-60](file://packages/llm/llm-pi-ai/src/config.ts#L1-L60)
- [packages/llm/llm-pi-ai/src/auth.ts:1-40](file://packages/llm/llm-pi-ai/src/auth.ts#L1-L40)
- [packages/llm/llm-pi-ai/src/login.ts:1-30](file://packages/llm/llm-pi-ai/src/login.ts#L1-L30)
- [packages/llm/llm-pi-ai/src/registry.ts:1-50](file://packages/llm/llm-pi-ai/src/registry.ts#L1-L50)
- [packages/llm/llm-pi-ai/src/provider-row.ts:1-30](file://packages/llm/llm-pi-ai/src/provider-row.ts#L1-L30)

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:1-120](file://packages/llm/llm-pi-ai/src/index.ts#L1-L120)
- [packages/llm/llm-pi-ai/src/config.ts:1-60](file://packages/llm/llm-pi-ai/src/config.ts#L1-L60)

## 核心组件

### 插件入口与生命周期

插件入口负责：

- 解析并缓存当前行的 `providers` 字典。
- 合并来自其他插件行的提供商路由。
- 构建可配置的提供商目录。
- 注册适配器、模型发现和请求头事件。
- 处理凭据、附件、重试、思考输出等运行时钩子。

```mermaid
flowchart TD
Start["插件 apply(ctx, config)"] --> Resolve["解析 providers 字典"]
Resolve --> Merge["合并 provider 行路由"]
Merge --> Directory["生成可配置提供商目录"]
Directory --> Register["注册适配器与模型发现"]
Register --> Auth["注入凭据与授权流程"]
Auth --> Ready["适配器就绪"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/index.ts:206-423](file://packages/llm/llm-pi-ai/src/index.ts#L206-L423)

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:206-423](file://packages/llm/llm-pi-ai/src/index.ts#L206-L423)

### 配置模型

`providers` 是一个以路由名为键的字典。每条路由支持以下主要字段：

| 配置项 | 作用 | 是否必填 | 说明 |
|---|---|---:|---|
| `apiKeyEnv` | 凭据引用 | 否 | 环境变量名或凭据引用；未设置时交由 `pi-ai` 原生环境发现 |
| `displayName` | 显示名称 | 否 | 未设置时使用路由名 |
| `api` | 协议 | 条件必填 | 已安装目录路由可不填；未安装时必须指定 |
| `baseURL` | 端点 | 否 | 未设置时使用已安装目录的端点 |
| `models` | 模型列表 | 否 | 替换目录模型；未设置时保留目录 |
| `modelOverrides` | 按模型 id 覆盖 | 否 | 仅对目录路由有效 |
| `compat` | 兼容开关 | 否 | 控制推理格式、模板参数、能力标志等 |
| `defaultContextWindow` | 默认上下文窗口 | 否 | 未声明时的容量假设 |
| `defaultMaxTokens` | 默认最大输出 | 否 | 未声明时的输出能力假设 |
| `defaultInput` | 默认输入模态 | 否 | 至少包含一种模态 |
| `headers` | 请求头 | 否 | 必须可通过 Fetch 写入 HTTP 头 |
| `reasoning` | 推理级别 | 否 | 提供商中立的推理水平 |
| `thinkingBudgets` | 推理预算 | 否 | 支持推理预算的提供商使用 |
| `cacheRetention` | 缓存保留 | 否 | `none`、`short`、`long` |
| `transport` | 流式传输 | 否 | `sse`、`websocket`、`websocket-cached`、`auto` |
| `timeoutMs` | HTTP 超时 | 否 | 毫秒 |
| `websocketConnectTimeoutMs` | WebSocket 连接超时 | 否 | 毫秒 |
| `streamIdleTimeoutMs` | 流空闲超时 | 否 | 正数且不超过系统定时器上限 |
| `maxRequestImageBytes` | 每请求图片字节上限 | 否 | 超过时会用文本占位符替换最旧图片 |
| `maxRequestImages` | 每请求保留图片数量上限 | 否 | 超过时报错并提示需要卸载的图片数量 |
| `imageOffloadCountQuantum` | 溢出卸载步长 | 否 | 不超过 `maxRequestImages` |
| `requestImageBudgetCount` | 图片预算除数 | 否 | 正整数 |
| `requestImagePixelBudget` | 每请求像素预算 | 否 | 正整数 |
| `requestImageMaxDimension` | 图片最大宽高 | 否 | 正整数 |
| `requestImageMaxBytes` | 单张图片硬上限 | 否 | 正整数 |
| `retryPolicy` | 重试策略 | 否 | 提供商级重试策略 |

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:105-266](file://packages/llm/llm-pi-ai/src/config.ts#L105-L266)
- [packages/llm/llm-pi-ai/src/config.ts:373-405](file://packages/llm/llm-pi-ai/src/config.ts#L373-L405)

### 路由命名与默认继承

- 路由名即 `providers` 字典的键。
- 若路由名匹配已安装 `pi-ai` 提供商，则继承其端点、协议、显示名称和模型目录。
- 若路由名不匹配任何内置提供商，则必须显式声明协议、端点和模型。
- 已安装目录的诊断信息会随可服务模型一起保留，因此存储的配置在目录升级后仍可见。
- 新增或变更的配置会在持久化前校验；移除的路由不需要目录校验。

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:1-16](file://packages/llm/llm-pi-ai/src/config.ts#L1-L16)
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)

### 多提供商路由管理

插件同时服务两类路由：

1. 插件行自身的 `providers` 字典。
2. 其他插件行通过 `@deepseek-ai/dsh-llm-pi-ai/provider` 注册的单行路由。

当多个声明指向同一路由时，组成列表中最后出现的声明生效。插件自身字典的位置与其所在插件行一致，因此家庭补丁或组合层可以替换同一路由。

```mermaid
sequenceDiagram
participant Loader as "加载器"
participant RowA as "提供商行 A"
participant Adapter as "适配器行"
participant RowB as "提供商行 B"
participant Registry as "路由注册表"
participant Llm as "LLM 适配服务"
Loader->>RowA : 注册 provider 行
RowA->>Registry : register(provider, profile)
Loader->>Adapter : 初始化 providers 字典
Adapter->>Registry : 计算 before / after 路由
Loader->>RowB : 注册 provider 行
RowB->>Registry : register(provider, profile)
Registry-->>Adapter : routesInEffect()
Adapter->>Llm : replace(routes)
```

**图表来源**
- [packages/llm/llm-pi-ai/src/registry.ts:100-122](file://packages/llm/llm-pi-ai/src/registry.ts#L100-L122)
- [packages/llm/llm-pi-ai/src/registry.ts:153-189](file://packages/llm/llm-pi-ai/src/registry.ts#L153-L189)
- [packages/llm/llm-pi-ai/src/index.ts:237-241](file://packages/llm/llm-pi-ai/src/index.ts#L237-L241)

**章节来源**
- [packages/llm/llm-pi-ai/src/registry.ts:1-122](file://packages/llm/llm-pi-ai/src/registry.ts#L1-L122)
- [packages/llm/llm-pi-ai/src/provider-row.ts:1-54](file://packages/llm/llm-pi-ai/src/provider-row.ts#L1-L54)

### 凭据接缝与环境变量

凭据解析遵循以下优先级：

1. 若配置设置了 `apiKeyEnv`，则优先从凭据接缝读取。
2. 若凭据接缝不可用，则回退到进程环境变量。
3. 若未设置 `apiKeyEnv`，则交给 `pi-ai` 的原生环境发现。

```mermaid
flowchart TD
Request["发起请求"] --> CheckRef{"是否配置 apiKeyEnv"}
CheckRef --> |是| Credentials["读取凭据接缝"]
CheckRef --> |否| PiAiNative["交给 pi-ai 原生环境发现"]
Credentials --> Normalize["规范化 API Key"]
Normalize --> Valid{"是否合法"}
Valid --> |是| Use["用于请求"]
Valid --> |否| Error["抛出凭据错误"]
PiAiNative --> Use
```

**图表来源**
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)
- [packages/llm/llm-pi-ai/src/auth.ts:203-231](file://packages/llm/llm-pi-ai/src/auth.ts#L203-L231)

凭据接缝还承担 OAuth 登录、刷新和记录读写。适配器将 `api-key` 和 `grant` 两种凭证映射为统一的凭据记录格式，并通过 `ctx.authorization` 暴露登录流程。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:254-295](file://packages/llm/llm-pi-ai/src/index.ts#L254-L295)
- [packages/llm/llm-pi-ai/src/auth.ts:102-186](file://packages/llm/llm-pi-ai/src/auth.ts#L102-L186)
- [packages/llm/llm-pi-ai/src/login.ts:122-173](file://packages/llm/llm-pi-ai/src/login.ts#L122-L173)

### 动态配置更新

配置变化不会重启适配器实例，而是原地替换：

- 单个字段变化会被下一次请求感知。
- 路由集合变化会触发适配器重新注册。
- 提供商行注册、变更、移动或移除会整体替换路由映射。
- 配置冲突时，适配器保留上一组可用路由，避免整个模型页面失效。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:220-241](file://packages/llm/llm-pi-ai/src/index.ts#L220-L241)
- [packages/llm/llm-pi-ai/src/index.ts:372-405](file://packages/llm/llm-pi-ai/src/index.ts#L372-L405)
- [packages/llm/llm-pi-ai/src/registry.ts:191-218](file://packages/llm/llm-pi-ai/src/registry.ts#L191-L218)

## 架构总览

```mermaid
graph TB
subgraph "插件层"
Entry["插件入口 index.ts"]
Config["配置 config.ts"]
ProviderRow["单行提供商 provider-row.ts"]
Registry["路由注册 registry.ts"]
end
subgraph "凭据与认证"
Auth["凭据桥接 auth.ts"]
Login["登录流程 login.ts"]
end
subgraph "LLM 适配层"
Adapter["适配器 adapter.ts"]
Stream["流 stream.ts"]
Discovery["模型发现 discovery.ts"]
end
subgraph "外部接缝"
Settings["用户设置"]
Credentials["凭据接缝"]
Authorization["授权接缝"]
Attachments["附件接缝"]
Fs["文件系统接缝"]
end
Entry --> Config
Entry --> Registry
Entry --> ProviderRow
Entry --> Auth
Entry --> Login
Entry --> Adapter
Entry --> Discovery
Registry --> Adapter
Auth --> Credentials
Login --> Authorization
Adapter --> Stream
Adapter --> Attachments
Adapter --> Fs
```

**图表来源**
- [packages/llm/llm-pi-ai/src/index.ts:78-120](file://packages/llm/llm-pi-ai/src/index.ts#L78-L120)
- [packages/llm/llm-pi-ai/src/auth.ts:1-40](file://packages/llm/llm-pi-ai/src/auth.ts#L1-L40)
- [packages/llm/llm-pi-ai/src/login.ts:1-30](file://packages/llm/llm-pi-ai/src/login.ts#L1-L30)
- [packages/llm/llm-pi-ai/src/registry.ts:1-50](file://packages/llm/llm-pi-ai/src/registry.ts#L1-L50)

## 详细组件分析

### 配置解析与校验

配置解析完成以下工作：

- 拒绝已移除字段。
- 校验字符串、数字、数组和枚举。
- 校验请求头是否可被 Fetch 写入。
- 校验图片相关预算之间的关系。
- 合并已安装目录模型和用户覆盖。
- 构建提供商对象。
- 保留目录诊断，使存储配置仍可编辑。

```mermaid
flowchart TD
Input["原始 providers 字典"] --> Validate["字段校验"]
Validate --> Headers["请求头校验"]
Headers --> Image["图片预算校验"]
Image --> Catalog["合并目录模型"]
Catalog --> Provider["构建提供商"]
Provider --> Output["解析后的 ResolvedPiAiProviderProfile"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:441-477](file://packages/llm/llm-pi-ai/src/config.ts#L441-L477)
- [packages/llm/llm-pi-ai/src/config.ts:487-613](file://packages/llm/llm-pi-ai/src/config.ts#L487-L613)

### 提供商行插件

`provider` 插件行允许在不重写 `providers` 字典的情况下添加路由。它把 `provider` 字段作为路由键，其余字段作为配置文件段。

```mermaid
classDiagram
class ProviderRow {
+string provider
+Volatile~string~ displayName
+Volatile~string~ apiKeyEnv
+Volatile~string~ api
+Volatile~string~ baseURL
+Volatile~array~ models
+apply(ctx, config)
}
class Registry {
+register(provider, profile)
+replace(profile)
}
ProviderRow --> Registry : "注册路由"
```

**图表来源**
- [packages/llm/llm-pi-ai/src/provider-row.ts:1-54](file://packages/llm/llm-pi-ai/src/provider-row.ts#L1-L54)
- [packages/llm/llm-pi-ai/src/registry.ts:27-48](file://packages/llm/llm-pi-ai/src/registry.ts#L27-L48)

**章节来源**
- [packages/llm/llm-pi-ai/src/provider-row.ts:1-54](file://packages/llm/llm-pi-ai/src/provider-row.ts#L1-L54)

### 路由注册与覆盖顺序

路由注册表维护 `before` 和 `after` 两个映射，并在插件自身字典两侧插入。最终生效路由按以下顺序确定：

1. 插件行之前的所有注册。
2. 插件自身 `providers` 字典。
3. 插件行之后的所有注册。

同一路由的多次声明中，后者覆盖前者。

**章节来源**
- [packages/llm/llm-pi-ai/src/registry.ts:100-122](file://packages/llm/llm-pi-ai/src/registry.ts#L100-L122)
- [packages/llm/llm-pi-ai/src/registry.ts:195-218](file://packages/llm/llm-pi-ai/src/registry.ts#L195-L218)

### 凭据桥接

凭据桥接负责：

- 将 `api-key` 和 `grant` 凭证转换为统一记录。
- 将记录还原为 `pi-ai` 期望的凭证。
- 列出本插件拥有的凭据记录。
- 在缺少凭据服务时抛出明确错误。
- 让 `pi-ai` 的环境发现也能读到凭据接缝中的值。

**章节来源**
- [packages/llm/llm-pi-ai/src/auth.ts:23-100](file://packages/llm/llm-pi-ai/src/auth.ts#L23-L100)
- [packages/llm/llm-pi-ai/src/auth.ts:102-186](file://packages/llm/llm-pi-ai/src/auth.ts#L102-L186)
- [packages/llm/llm-pi-ai/src/auth.ts:188-231](file://packages/llm/llm-pi-ai/src/auth.ts#L188-L231)

### 登录流程

登录流程将 `pi-ai` 的认证事件翻译为平台中性通知和提示。支持的登录方法包括：

- OAuth
- API Key

其中 `openai` 的 OAuth 登录由应用设备标识驱动，适配器不提供该方式，只使用 API Key。

**章节来源**
- [packages/llm/llm-pi-ai/src/login.ts:19-47](file://packages/llm/llm-pi-ai/src/login.ts#L19-L47)
- [packages/llm/llm-pi-ai/src/login.ts:49-120](file://packages/llm/llm-pi-ai/src/login.ts#L49-L120)
- [packages/llm/llm-pi-ai/src/login.ts:122-173](file://packages/llm/llm-pi-ai/src/login.ts#L122-L173)

### 请求头扩展点

插件暴露 `llm-pi-ai/request-headers` 事件，允许调用方同步修改请求头。异常会被安全处理，非 `TypeError` 的消息对用户可见，但不得包含密钥。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:125-142](file://packages/llm/llm-pi-ai/src/index.ts#L125-L142)
- [packages/llm/llm-pi-ai/src/index.ts:296-316](file://packages/llm/llm-pi-ai/src/index.ts#L296-L316)

## 依赖关系分析

`pi-ai` 通用适配器依赖以下关键能力：

| 依赖 | 用途 |
|---|---|
| `@earendil-works/pi-ai` | 提供商创建、模型目录、流式传输、认证模型 |
| `@deepseek-ai/dsh-credentials` | 凭据引用、规范化、记录范围 |
| `@deepseek-ai/dsh-authorization` | 中性授权会话、提示和通知 |
| `@deepseek-ai/dsh-settings` | 用户设置命名空间 |
| `@deepseek-ai/dsh-llm` | 适配器失败、重试策略、图像访问 |
| `@deepseek-ai/dsh-launch-environment` | 进程环境变量 |
| `@deepseek-ai/schemastery` | 配置模式校验 |

```mermaid
graph LR
PiAi["@earendil-works/pi-ai"] --> Adapter["适配器"]
Credentials["凭缝"] --> Adapter
Authorization["授权缝"] --> Login["登录流程"]
Settings["用户设置"] --> Config["配置"]
Schemastery["模式校验"] --> Config
LaunchEnv["环境变量"] --> Auth["凭据桥接"]
```

**图表来源**
- [packages/llm/llm-pi-ai/src/index.ts:78-101](file://packages/llm/llm-pi-ai/src/index.ts#L78-L101)
- [packages/llm/llm-pi-ai/src/config.ts:17-46](file://packages/llm/llm-pi-ai/src/config.ts#L17-L46)
- [packages/llm/llm-pi-ai/src/auth.ts:11-21](file://packages/llm/llm-pi-ai/src/auth.ts#L11-L21)

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:78-101](file://packages/llm/llm-pi-ai/src/index.ts#L78-L101)
- [packages/llm/llm-pi-ai/src/config.ts:17-46](file://packages/llm/llm-pi-ai/src/config.ts#L17-L46)

## 性能与调试建议

### 日志输出

适配器使用 `ctx.logger` 输出以下信息：

- 回放降级警告。
- 思考内容省略调试信息。
- 配置冲突错误。
- 提供商行重载失败错误。

建议在调试时开启 `debug` 级别，观察 `llm-pi-ai` 前缀日志。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:307-315](file://packages/llm/llm-pi-ai/src/index.ts#L307-L315)
- [packages/llm/llm-pi-ai/src/index.ts:399-405](file://packages/llm/llm-pi-ai/src/index.ts#L399-L405)

### 错误诊断

常见错误来源包括：

- 缺失凭据。
- API Key 为空或包含非法字符。
- 请求头无法通过 Fetch 写入。
- 图片预算配置不一致。
- 路由与其他适配器冲突。
- 缺少凭据存储服务。

诊断时应先确认：

1. 路由名是否正确。
2. `apiKeyEnv` 是否指向正确的凭据或环境变量。
3. 协议和端点是否匹配网关。
4. 模型列表是否与网关实际能力一致。
5. 图片预算是否满足业务需求。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)
- [packages/llm/llm-pi-ai/src/config.ts:447-548](file://packages/llm/llm-pi-ai/src/config.ts#L447-L548)
- [packages/llm/llm-pi-ai/src/auth.ts:112-122](file://packages/llm/llm-pi-ai/src/auth.ts#L112-L122)

### 性能监控

建议关注以下指标：

- 流空闲超时是否过长导致资源占用。
- 每请求图片字节上限是否接近网关限制。
- 图片卸载步长是否合理。
- 重试策略是否过激。
- 流式传输类型是否符合网络环境。
- 推理预算是否超出提供商配额。

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:48-76](file://packages/llm/llm-pi-ai/src/config.ts#L48-L76)
- [packages/llm/llm-pi-ai/src/config.ts:181-213](file://packages/llm/llm-pi-ai/src/config.ts#L181-L213)

## 故障排查

### 凭据问题

如果报错提示缺少凭据，请按以下步骤检查：

1. 确认 `apiKeyEnv` 指向的凭据引用存在。
2. 确认凭缝已挂载。
3. 确认环境变量已导出。
4. 确认 API Key 不含换行或多余空格。
5. 若希望使用 `pi-ai` 原生环境发现，应移除 `apiKeyEnv`。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:254-290](file://packages/llm/llm-pi-ai/src/index.ts#L254-L290)
- [packages/llm/llm-pi-ai/src/auth.ts:112-122](file://packages/llm/llm-pi-ai/src/auth.ts#L112-L122)

### 路由冲突

如果配置变更后模型页面为空，通常是因为新路由与已有适配器冲突。适配器会保留上一组可用路由，并记录错误日志。请检查：

- 路由名是否重复。
- 是否覆盖了其他插件已声明的路由。
- 配置是否能在持久化前通过校验。

**章节来源**
- [packages/llm/llm-pi-ai/src/index.ts:327-343](file://packages/llm/llm-pi-ai/src/index.ts#L327-L343)
- [packages/llm/llm-pi-ai/src/index.ts:399-405](file://packages/llm/llm-pi-ai/src/index.ts#L399-L405)

### 目录诊断

当内置目录升级后，已存储的路由可能携带诊断信息。适配器不会删除这些路由，而是保留可编辑状态。若模型不可用，应查看路由上的目录错误或模型错误。

**章节来源**
- [packages/llm/llm-pi-ai/src/config.ts:8-13](file://packages/llm/llm-pi-ai/src/config.ts#L8-L13)
- [packages/llm/llm-pi-ai/src/config.ts:565-589](file://packages/llm/llm-pi-ai/src/config.ts#L565-L589)

## 结论

`pi-ai` 通用适配器通过单一插件实例管理多个提供商路由，既支持继承内置提供商的默认能力，也支持完全自定义网关。凭据接缝和环境变量共同构成灵活的认证平面，配置变化可在不重启的情况下生效。

推荐实践包括：

- 使用路由名作为稳定的配置键。
- 对内置提供商使用最小覆盖。
- 对自定义网关完整声明协议、端点和模型。
- 通过凭据接缝管理密钥，避免硬编码。
- 使用 `request-headers` 事件注入部署级头部。
- 通过日志、错误码和目录诊断定位问题。
- 根据网关限制调整图片预算和重试策略。