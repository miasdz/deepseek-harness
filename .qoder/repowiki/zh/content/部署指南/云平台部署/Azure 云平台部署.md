# Azure 云平台部署

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [.github/workflows/pi-ai-provider-e2e.yml](file://.github/workflows/pi-ai-provider-e2e.yml)
- [apps/cli/tests/fixtures/memory-mcp-base.cordis.yml](file://apps/cli/tests/fixtures/memory-mcp-base.cordis.yml)
- [packages/api/remotes/src/client/index.ts](file://packages/api/remotes/src/client/index.ts)
- [docs/config-catalog.zh.md](file://docs/config-catalog.zh.md)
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
本文件面向在 Azure 云平台上部署 DeepSeek Harness（dsh）的工程团队，提供基于 Azure Container Instances、Azure Kubernetes Service（AKS）与 Azure Functions 的三种部署方案。文档覆盖虚拟网络与安全组、身份认证管理、Azure SQL Database 集群配置、Blob Storage 设置、Front Door CDN 加速、应用服务计划、负载均衡器与健康探针、Application Insights 监控与日志分析，以及资源优化与性能监控策略。DeepSeek Harness 采用“一切皆插件”的架构，通过 Cordis 编排运行时能力，便于在不同 Azure 托管环境中组合和扩展功能。

## 项目结构
仓库包含 Web、CLI、桌面端、插件包、脚本与文档等模块。Web 应用可通过 CLI 命令启动，默认监听本地端口并打开浏览器；从源码构建后，使用构建产物运行可避免重复编译。该结构为在容器化或无服务器环境中的打包与部署提供了清晰的边界：前端静态资源、后端宿主进程、插件与远程能力均可按需装配。

```mermaid
graph TB
A["仓库根"] --> B["apps/web<br/>Web 应用"]
A --> C["apps/cli<br/>CLI 入口"]
A --> D["packages/*<br/>插件与运行时能力"]
A --> E["scripts/*<br/>构建与工具"]
A --> F["docs/*<br/>文档与配置目录"]
C --> G["cordis.yml<br/>运行时装配"]
D --> H["远程能力挂载<br/>apply()"]
```

**图表来源**
- [README.md:17-41](file://README.md#L17-L41)
- [packages/api/remotes/src/client/index.ts:199-230](file://packages/api/remotes/src/client/index.ts#L199-L230)
- [apps/cli/tests/fixtures/memory-mcp-base.cordis.yml:1-14](file://apps/cli/tests/fixtures/memory-mcp-base.cordis.yml#L1-L14)

**章节来源**
- [README.md:1-78](file://README.md#L1-L78)

## 核心组件
- Web 应用与 CLI 入口：提供 Web UI 与命令行启动方式，支持从 npm 或源码运行。
- Cordis 运行时装配：通过 cordis.yml 与 apply() 挂载远程能力，形成可扩展的服务网格。
- 存储与查询：SQLite 存储与全文检索配置用于会话持久化与搜索，适合本地或容器内轻量场景。
- 遥测与调试：Inspector 选项控制 Host 侧抓取与 Worker 行为，便于诊断网络与调用链。

这些组件共同支撑在 Azure 上的容器化、Kubernetes 与函数式部署，并通过环境变量注入外部依赖（如 Azure OpenAI、Anthropic）以完成端到端测试与生产集成。

**章节来源**
- [README.md:17-41](file://README.md#L17-L41)
- [packages/api/remotes/src/client/index.ts:199-230](file://packages/api/remotes/src/client/index.ts#L199-L230)
- [docs/config-catalog.zh.md:4068-4079](file://docs/config-catalog.zh.md#L4068-L4079)
- [docs/config-catalog.zh.md:4570-4608](file://docs/config-catalog.zh.md#L4570-L4608)
- [docs/config-catalog.zh.md:1703-1761](file://docs/config-catalog.zh.md#L1703-L1761)

## 架构总览
下图展示在 Azure 上推荐的三层架构：前端由 Front Door + Blob Storage 提供静态资源与 CDN 加速；API 网关承载 Web 与插件能力；计算层可选择 ACI、AKS 或 Functions；数据层包括 Azure SQL Database、Blob Storage 与 Key Vault；安全与监控由 VNet、NSG、Managed Identity、Application Insights 与 Log Analytics 组成。

```mermaid
graph TB
subgraph "访问层"
FD["Front Door<br/>CDN 加速"]
LB["负载均衡器<br/>健康探针"]
end
subgraph "计算层"
ACI["Azure Container Instances"]
AKS["Azure Kubernetes Service"]
FUNC["Azure Functions"]
end
subgraph "数据层"
SQL["Azure SQL Database"]
BLOB["Blob Storage"]
KV["Key Vault"]
end
subgraph "安全与监控"
VNET["虚拟网络"]
NSG["网络安全组"]
MI["托管标识"]
AI["Application Insights"]
LA["Log Analytics"]
end
FD --> LB
LB --> ACI
LB --> AKS
LB --> FUNC
ACI --> SQL
ACI --> BLOB
ACI --> KV
AKS --> SQL
AKS --> BLOB
AKS --> KV
FUNC --> SQL
FUNC --> BLOB
FUNC --> KV
ACI -.-> VNET
AKS -.-> VNET
FUNC -.-> VNET
VNET --> NSG
MI --> KV
AI --> LA
```

[此图为概念性架构图，不直接映射到具体源文件，故不提供图表来源]

## 详细组件分析

### 部署方案一：Azure Container Instances（ACI）
- 适用场景：快速上线、单实例或低并发 API/Worker。
- 容器镜像：将 Web 与 CLI 构建产物打包为镜像，暴露 HTTP 端口（默认 3080）。
- 网络与安全：
  - 将 ACI 加入专用子网，启用私有 IP。
  - 通过 NSG 限制入站仅允许来自 Front Door 或内部网关的流量。
  - 出站访问 Azure SQL、Blob Storage 与 Key Vault 时，优先使用受控出口（例如 NAT Gateway 或代理），并在 NSG 中放行必要端口。
- 身份认证：
  - 使用系统或用户分配的托管标识访问 Key Vault 与 Blob Storage。
  - 通过 Key Vault 引用注入数据库连接字符串与 API 密钥。
- 健康探针：
  - 在 ACI 中实现 /healthz 或 /readyz 端点，返回 200 表示就绪。
  - 若使用 App Service 作为反向代理，需确保探针路径与超时匹配。
- 配置注入：
  - 通过环境变量注入 AZURE_OPENAI_API_KEY、DSH_PI_AI_OPENAI_BASE_URL 等键，参考端到端工作流的环境变量命名。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant FD as "Front Door"
participant LB as "负载均衡器"
participant ACI as "ACI 容器"
participant KV as "Key Vault"
participant SQL as "Azure SQL"
participant BLOB as "Blob Storage"
Client->>FD : HTTPS 请求
FD->>LB : 转发至后端
LB->>ACI : 健康检查通过后转发
ACI->>KV : 读取连接串与密钥
ACI->>SQL : 读写会话与元数据
ACI->>BLOB : 上传/下载附件
ACI-->>Client : 响应结果
```

[此序列图描述通用流程，不直接映射到具体源文件，故不提供图表来源]

**章节来源**
- [README.md:17-41](file://README.md#L17-L41)
- [.github/workflows/pi-ai-provider-e2e.yml:45-72](file://.github/workflows/pi-ai-provider-e2e.yml#L45-L72)

### 部署方案二：Azure Kubernetes Service（AKS）
- 适用场景：高可用、弹性伸缩、多副本与灰度发布。
- 命名空间与资源：
  - 按环境划分命名空间（dev/staging/prod），使用 ResourceQuota 与 LimitRange 控制资源。
  - 使用 HorizontalPodAutoscaler 根据 CPU/内存或自定义指标扩缩容。
- 网络与安全：
  - 将 Pod 调度到专用节点池，启用 Pod 安全策略/PSA。
  - 使用 NetworkPolicy 限制跨命名空间通信。
  - 通过 Ingress 控制器暴露 HTTP/HTTPS，结合 TLS 证书与 WAF。
- 身份认证：
  - 使用 Workload Identity 或 Managed Identity 访问 Key Vault、Blob Storage 与 Azure SQL。
  - 通过 Azure AD 集成进行 RBAC 与最小权限控制。
- 存储与缓存：
  - 使用 Azure Files/PersistentVolumeClaim 挂载共享目录。
  - 对 SQLite 等本地存储谨慎评估持久性与备份策略；生产建议迁移至 Azure SQL。
- 健康探针：
  - 配置 livenessProbe 与 readinessProbe，确保滚动更新与故障恢复。
- 配置注入：
  - 使用 ConfigMap 与 Secret（推荐 Key Vault CSI Driver）注入环境变量与配置文件。

```mermaid
flowchart TD
Start(["部署开始"]) --> Build["构建镜像与清单"]
Build --> Deploy["kubectl apply 或 Helm 安装"]
Deploy --> Probe{"健康探针通过？"}
Probe --> |否| Rollback["回滚并告警"]
Probe --> |是| Scale["根据负载自动扩缩容"]
Scale --> Monitor["采集指标与日志"]
Monitor --> End(["稳定运行"])
```

[此流程图描述通用流程，不直接映射到具体源文件，故不提供图表来源]

**章节来源**
- [packages/api/remotes/src/client/index.ts:199-230](file://packages/api/remotes/src/client/index.ts#L199-L230)

### 部署方案三：Azure Functions（无服务器）
- 适用场景：事件驱动任务、批处理、异步工作流与轻量 API。
- 触发器与绑定：
  - 使用 HTTP 触发器暴露 REST API。
  - 使用 Blob Trigger 处理上传对象，Queue Trigger 消费消息。
- 身份认证：
  - 使用 Function 的托管标识访问 Key Vault、Blob Storage 与 Azure SQL。
- 冷启动优化：
  - 使用 Premium Plan 或 Dedicated Plan 减少冷启动延迟。
  - 预加载常用依赖与模型权重，必要时使用预热请求。
- 配置注入：
  - 通过 Application Settings 注入环境变量，敏感值使用 Key Vault 引用。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant FD as "Front Door"
participant FN as "Azure Functions"
participant KV as "Key Vault"
participant BLOB as "Blob Storage"
Client->>FD : HTTPS 请求
FD->>FN : 路由到函数
FN->>KV : 读取配置与密钥
FN->>BLOB : 读取/写入对象
FN-->>Client : 返回结果
```

[此序列图描述通用流程，不直接映射到具体源文件，故不提供图表来源]

**章节来源**
- [.github/workflows/pi-ai-provider-e2e.yml:45-72](file://.github/workflows/pi-ai-provider-e2e.yml#L45-L72)

### 虚拟网络与安全组
- 虚拟网络：
  - 为 ACI/AKS/Functions 创建独立 VNet 与子网，隔离不同环境。
  - 使用 ExpressRoute 或 VPN 接入企业网络，限制公网暴露面。
- 网络安全组：
  - 入站规则仅允许来自 Front Door、负载均衡器或内部网关的端口。
  - 出站规则限制对 Azure SQL、Blob Storage、Key Vault 的必要访问。
- 网络策略（AKS）：
  - 使用 NetworkPolicy 限制 Pod 间通信，遵循最小权限原则。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### 身份认证管理
- 托管标识：
  - 为 ACI、AKS 节点池与 Functions 启用系统或用户分配标识。
  - 授予 Key Vault、Blob Storage、Azure SQL 的最小权限。
- Key Vault：
  - 集中管理连接串、API 密钥与证书。
  - 通过引用注入到环境变量或 Secret 卷。
- Azure AD：
  - 为 AKS 启用 RBAC，对接组织目录。
  - 为 API 网关配置 OAuth/JWT 验证。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### Azure SQL Database 集群配置
- 选择合适 SKU 与弹性池，根据吞吐与 IOPS 需求调整。
- 启用透明数据加密（TDE）、审计与威胁检测。
- 使用连接池与重试逻辑，避免瞬时故障。
- 备份与恢复策略：定期快照与异地复制。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### Blob Storage 设置
- 容器与访问级别：
  - 为静态资源与附件创建独立容器，设置合适的访问级别。
- 生命周期管理：
  - 配置过期策略与归档规则，降低成本。
- 安全：
  - 使用 SAS 令牌或托管标识访问，禁止匿名公开。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### Front Door CDN 加速
- 前端静态资源托管于 Blob Storage，通过 Front Door 提供全球加速与缓存。
- 配置自定义域名、TLS 证书与 WAF 规则。
- 健康探测与故障转移：
  - 配置后端池健康探测，失败自动切换。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### 应用服务计划与负载均衡器
- 应用服务计划：
  - 根据流量与成本选择 Standard/Premium/Elastic。
  - 启用自动缩放与预留实例。
- 负载均衡器：
  - 配置 TCP/HTTP 探针，确保只向健康实例分发流量。
  - 结合 Front Door 实现全局负载均衡与故障转移。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### 健康探针配置
- 实现 /healthz 与 /readyz 端点：
  - /healthz 检查进程存活。
  - /readyz 检查依赖（数据库、存储、Key Vault）可用性。
- 探针参数：
  - 合理设置初始延迟、间隔与超时，避免误判。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### Application Insights 监控与日志分析
- 启用 Application Insights，采集请求、依赖与异常。
- 配置自定义指标与事件，关联业务关键路径。
- 使用 Log Analytics 进行日志聚合与告警规则。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

### 资源优化与性能监控策略
- 容器与 Pod：
  - 设置 requests/limits，避免资源争用。
  - 使用水平/垂直自动缩放应对峰值。
- 数据库与存储：
  - 连接池与查询优化，减少慢查询。
  - 缓存热点数据，降低 IO 压力。
- 监控与告警：
  - 关注 CPU、内存、磁盘 IO、网络带宽与错误率。
  - 设置阈值告警与自动化修复。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

## 依赖关系分析
DeepSeek Harness 的远程能力通过 apply() 方法集中挂载，形成松耦合的服务网格。这种设计使得在 Azure 上可按需启用或禁用能力，便于在不同部署目标中裁剪与扩展。

```mermaid
classDiagram
class Context {
+remote
+slots
+plugin()
}
class RemoteMounter {
+apply(ctx) Promise~()~
+disposers
}
class Services {
+productAnalyticsRemote
+agentPresetsRemote
+commandsRemote
+agentTeamsRemote
+settingsControllerRemote
+accountRemote
+goalsRemote
+llmRemote
+dynamicRemote
+scheduleRemote
+pluginInventoryRemote
+pluginManagerRemote
+mcpManagerRemote
+pluginMarketRemote
+pluginRegistryProbeRemote
+connectorAccountsRemote
+toolResultsRemote
+messageFeedbackRemote
+sessionFeedbackRemote
+fileUploadsRemote
+sessionReferencesRemote
+permissionPresetsRemote
+subagentsRemote
+sessionRemote
+sessionStatusRemote
+jobRemote
+workspaceRemote
+workspaceFilesRemote
+terminalRemote
+officeKitRemote
+userQuestionsRemote
+webRemote
+actionCardsRemote
+pluginRecommendationsRemote
}
Context --> RemoteMounter : "传入上下文"
RemoteMounter --> Services : "挂载远程能力"
```

**图表来源**
- [packages/api/remotes/src/client/index.ts:199-230](file://packages/api/remotes/src/client/index.ts#L199-L230)

**章节来源**
- [packages/api/remotes/src/client/index.ts:199-230](file://packages/api/remotes/src/client/index.ts#L199-L230)

## 性能考虑
- 冷启动与预热：
  - 在 Functions 中使用 Premium/Dedicated 计划减少冷启动。
  - 在 ACI/AKS 中保持最小副本数，避免频繁启停。
- 连接复用：
  - 数据库与存储客户端启用连接池，减少握手开销。
- 缓存策略：
  - 对只读数据使用 Redis 或内存缓存，降低后端压力。
- 压缩与传输：
  - 启用 gzip/brotli，减少响应体积。
- 监控与调优：
  - 基于 Application Insights 的依赖追踪定位瓶颈。
  - 使用分布式追踪关联跨服务调用。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

## 故障排查指南
- 端到端测试失败：
  - 检查工作流是否配置了必要的凭据与环境变量。
  - 确认外部提供商（如 Azure OpenAI、Anthropic）的密钥与基础 URL 正确。
- 健康探针失败：
  - 检查 /healthz 与 /readyz 的实现与依赖状态。
  - 调整探针参数以避免误判。
- 配置注入问题：
  - 使用 Key Vault 引用验证连接串与密钥是否正确注入。
  - 检查环境变量命名与大小写。

**章节来源**
- [.github/workflows/pi-ai-provider-e2e.yml:45-72](file://.github/workflows/pi-ai-provider-e2e.yml#L45-L72)

## 结论
通过在 Azure 上选择合适的托管平台（ACI、AKS 或 Functions），并结合虚拟网络、网络安全组、托管标识与 Key Vault，可以构建安全、可靠且可扩展的 DeepSeek Harness 部署。配合 Front Door CDN、Azure SQL Database、Blob Storage 与 Application Insights，能够实现高性能、易观测与低成本运营。建议在开发阶段使用 SQLite 与内存模式快速迭代，在生产环境迁移至 Azure SQL 并完善监控与告警体系。

[本节为总结性内容，不直接分析具体源文件，故不提供章节来源]

## 附录
- 配置参考：
  - 会话持久化与恢复策略、SQLite 存储路径与日志模式。
  - Inspector 选项用于 Host 侧抓取与 Worker 行为控制。
- 示例装配：
  - 最小化的 cordis.yml 示例用于加载内置能力。

**章节来源**
- [docs/config-catalog.zh.md:4068-4079](file://docs/config-catalog.zh.md#L4068-L4079)
- [docs/config-catalog.zh.md:4570-4608](file://docs/config-catalog.zh.md#L4570-L4608)
- [docs/config-catalog.zh.md:1703-1761](file://docs/config-catalog.zh.md#L1703-L1761)
- [apps/cli/tests/fixtures/memory-mcp-base.cordis.yml:1-14](file://apps/cli/tests/fixtures/memory-mcp-base.cordis.yml#L1-L14)