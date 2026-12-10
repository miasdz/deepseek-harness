# Google Cloud 平台部署

<cite>
**本文引用的文件**
- [README.md](file://README.md)
- [架构文档](file://docs/architecture.md)
- [配置目录（英文）](file://docs/config-catalog.md)
- [配置目录（中文）](file://docs/config-catalog.zh.md)
- [桌面发布说明（英文）](file://apps/desktop/publishing/ci/README.md)
- [桌面发布说明（中文）](file://apps/desktop/publishing/ci/README.zh.md)
- [上传目标脚本](file://apps/desktop/scripts/upload-target.ts)
- [桌面发布摘要脚本](file://apps/desktop/scripts/desktop-publication-summary.ts)
- [GitHub Actions 桌面发布工作流](file://.github/workflows/desktop-rollout.yml)
- [GitHub Actions 沙箱测试工作流](file://.github/workflows/sandbox.yml)
- [GitHub Actions Cloudflare 预览构建](file://.github/workflows/build-preview-cloudflare.yml)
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
本文件面向在 Google Cloud Platform 上部署 DeepSeek Harness 的工程团队，目标是给出基于 GKE、Cloud Run 或 Cloud Functions 的完整部署方案，覆盖 VPC 网络、防火墙规则、IAM 权限、Cloud SQL、Cloud Storage、Cloud CDN、实例组、负载均衡与健康检查、Cloud Monitoring 与 Cloud Logging 等。DeepSeek Harness 采用“一切皆插件”的 Cordis 架构，支持 web、headless、sdk、sdk-minimal、acp 等多种启动模式；Web 应用默认监听本地端口并通过 `publicUrl` 对外暴露，适合通过反向代理或网关接入 GCP 公网入口。

## 项目结构
仓库包含 Web、Desktop、SDK、Headless、ACP 等多套应用形态，以及大量插件化子系统。部署时通常以 `web` 或 `sdk` 作为生产入口：
- Web 应用：提供浏览器界面和会话管理，默认绑定本地地址，可通过 `publicUrl` 指定对外根 URL。
- Headless/SDK/ACP：无头运行、JSON-RPC SDK 服务或自动化 ACP 服务，适合后台任务与集成。
- Desktop：Electron 桌面应用，内部使用共享 CLI 与 Web 应用，非云原生部署重点。

```mermaid
graph TB
subgraph "GCP 入口"
LB["负载均衡器<br/>HTTPS 终结"]
CDN["Cloud CDN"]
end
subgraph "计算层"
GKE["GKE 集群"]
CR["Cloud Run 服务"]
CF["Cloud Functions"]
end
subgraph "数据与存储"
SQL["Cloud SQL (PostgreSQL/MySQL)"]
COS["Cloud Storage 桶"]
end
subgraph "可观测性"
MON["Cloud Monitoring"]
LOG["Cloud Logging"]
end
LB --> CDN
CDN --> GKE
CDN --> CR
CDN --> CF
GKE --> SQL
CR --> SQL
CF --> SQL
GKE --> COS
CR --> COS
CF --> COS
GKE --> MON
CR --> MON
CF --> MON
GKE --> LOG
CR --> LOG
CF --> LOG
```

[该图为概念架构图，不直接映射具体源码文件]

**章节来源**
- [README.md:1-78](file://README.md#L1-L78)
- [架构文档:1-178](file://docs/architecture.md#L1-L178)

## 核心组件
- 应用启动与配置
  - 支持的 Node 应用通过命名 profile 启动：web、headless、sdk、sdk-minimal、acp。
  - Web 应用可通过 `publicUrl` 设置对外 HTTPS 根路径，便于反向代理或网关统一出口。
- 持久化与搜索
  - SQLite 后端用于本地 KV 存储与会话查询索引，支持 WAL 与多种 journal 模式，适合单机或容器内临时状态。
  - 生产环境建议将结构化会话元数据迁移至 Cloud SQL，SQLite 仅用于缓存或离线场景。
- 遥测与日志
  - 会话遥测支持 OTLP 导出，可对接外部收集端点；记录粒度支持 per-event 与 per-batch。
  - 日志采集建议启用 Cloud Logging，结合 Monitoring 指标进行告警与可视化。

**章节来源**
- [架构文档:41-53](file://docs/architecture.md#L41-L53)
- [配置目录（英文）:4114-4150](file://docs/config-catalog.md#L4114-L4150)
- [配置目录（英文）:4568-4607](file://docs/config-catalog.md#L4568-L4607)
- [配置目录（英文）:4185-4236](file://docs/config-catalog.md#L4185-L4236)

## 架构总览
推荐两种主流部署形态：
- GKE + Ingress + Cloud SQL + Cloud Storage + Cloud CDN
  - 适用于需要复杂编排、灰度发布、多副本扩缩容的场景。
  - 通过 Ingress 暴露 HTTPS，CDN 加速静态资源与 API 响应。
- Cloud Run + Cloud SQL + Cloud Storage + Cloud CDN
  - 适用于无服务器、自动扩缩容、快速上线的场景。
  - 通过 Cloud Run 域名或自定义域名接入，CDN 前置提升性能。

```mermaid
graph TB
Client["客户端"]
CDN["Cloud CDN"]
GW["API 网关 / Ingress"]
Svc["服务实例<br/>GKE / Cloud Run"]
DB["Cloud SQL"]
Bucket["Cloud Storage"]
Mon["Cloud Monitoring"]
Log["Cloud Logging"]
Client --> CDN --> GW --> Svc
Svc --> DB
Svc --> Bucket
Svc --> Mon
Svc --> Log
```

[该图为概念架构图，不直接映射具体源码文件]

## 详细组件分析

### GKE 部署方案
- 集群与节点池
  - 创建专用 VPC 子网，隔离数据库与计算资源。
  - 为 GKE 节点池开启自动扩缩容，并设置最小/最大副本数。
- 服务与入口
  - 使用 Deployment + Service + Ingress 暴露 HTTPS。
  - Ingress 配置 TLS 证书与路由规则，必要时启用 Cloud Armor 防护。
- 健康检查与实例组
  - 定义 HTTP(S) 健康检查路径，如 `/healthz` 或应用就绪探针。
  - 将健康检查关联到 Ingress 后端服务，确保流量只转发到健康实例。
- 数据存储
  - Cloud SQL 实例与 GKE 同区域部署，降低延迟。
  - 使用私有 IP 访问，避免公网暴露。
- 对象存储
  - Cloud Storage 桶用于附件、快照与导出；通过 IAM 限定读写范围。
- 监控与日志
  - 启用 Stackdriver Logging 与 Monitoring，采集应用指标与系统指标。
  - 配置告警策略，针对错误率、延迟、CPU/内存阈值触发通知。

```mermaid
flowchart TD
Start(["部署开始"]) --> CreateVPC["创建 VPC 与子网"]
CreateVPC --> CreateSQL["创建 Cloud SQL 实例"]
CreateSQL --> CreateBucket["创建 Cloud Storage 桶"]
CreateBucket --> CreateGKE["创建 GKE 集群与节点池"]
CreateGKE --> DeployApp["部署应用与 Service"]
DeployApp --> ConfigureIngress["配置 Ingress 与 TLS"]
ConfigureIngress --> HealthCheck["配置健康检查"]
HealthCheck --> EnableMonLog["启用 Monitoring 与 Logging"]
EnableMonLog --> End(["部署完成"])
```

[该图为概念流程图，不直接映射具体源码文件]

### Cloud Run 部署方案
- 服务配置
  - 选择容器镜像，设置 CPU、内存、并发与超时。
  - 启用自动扩缩容，设置最小/最大实例数。
- 网络与安全
  - 使用 VPC 连接器访问 Cloud SQL 私有 IP。
  - 通过 IAM 限制对 Cloud Storage 的访问范围。
- 入口与加速
  - 使用 Cloud Run 自定义域名或托管域名，配合 Cloud CDN 加速。
- 监控与日志
  - 启用 Cloud Logging 与 Monitoring，采集请求指标与错误日志。

```mermaid
sequenceDiagram
participant U as "用户"
participant CDN as "Cloud CDN"
participant CR as "Cloud Run 服务"
participant SQL as "Cloud SQL"
participant COS as "Cloud Storage"
U->>CDN : "HTTPS 请求"
CDN->>CR : "转发请求"
CR->>SQL : "读取/写入会话元数据"
CR->>COS : "上传/下载附件"
CR-->>CDN : "返回响应"
CDN-->>U : "返回内容"
```

[该图为概念序列图，不直接映射具体源码文件]

### Cloud Functions 部署方案
- 适用场景
  - 轻量级事件驱动任务，如附件处理、日志转储、定时清理。
- 安全与权限
  - 使用最小权限原则配置 IAM，仅授予必要操作。
- 监控与日志
  - 启用 Cloud Logging，结合 Monitoring 查看执行耗时与错误率。

```mermaid
flowchart TD
Event["事件触发"] --> Func["Cloud Functions"]
Func --> SQL["Cloud SQL"]
Func --> COS["Cloud Storage"]
Func --> Log["Cloud Logging"]
Func --> Mon["Cloud Monitoring"]
```

[该图为概念流程图，不直接映射具体源码文件]

### VPC 网络与防火墙
- 网络规划
  - 划分专用子网，分别承载 GKE、Cloud SQL、Cloud Storage 访问通道。
  - 使用私有 IP 访问数据库，禁用公网暴露。
- 防火墙规则
  - 仅允许来自 Ingress 或 Cloud Run 的入站流量。
  - 限制出站访问至必要的云服务与更新源。

```mermaid
graph TB
SubnetA["子网 A<br/>GKE/Cloud Run"]
SubnetB["子网 B<br/>Cloud SQL"]
FW["防火墙规则"]
Internet["互联网"]
Internet --> FW --> SubnetA
SubnetA --> FW --> SubnetB
```

[该图为概念架构图，不直接映射具体源码文件]

### IAM 权限管理
- 最小权限原则
  - 为每个服务账号分配最小必要权限。
  - 使用角色组合而非宽泛权限。
- 密钥管理
  - 使用 Secret Manager 管理敏感信息，避免硬编码。
- 审计与合规
  - 启用 Cloud Audit Logs，定期审查权限变更。

[本节为通用指导，不直接引用具体源码文件]

### Cloud SQL 数据库集群
- 实例类型
  - 根据负载选择高可用或单实例。
- 连接方式
  - 使用私有 IP 与 VPC 连接器。
- 备份与恢复
  - 启用自动备份与保留策略。

[本节为通用指导，不直接引用具体源码文件]

### Cloud Storage 设置
- 桶策略
  - 设置生命周期策略，自动归档或删除过期对象。
- 访问控制
  - 使用 IAM 或预签名 URL 限制访问。
- 版本控制
  - 根据需求启用版本控制，防止误删。

[本节为通用指导，不直接引用具体源码文件]

### Cloud CDN 加速
- 缓存策略
  - 针对静态资源与只读 API 设置缓存 TTL。
- 边缘优化
  - 启用压缩与 HTTP/2。
- 监控
  - 使用 Monitoring 查看命中率与带宽。

[本节为通用指导，不直接引用具体源码文件]

### 实例组与负载均衡器
- 实例组
  - 使用 Managed Instance Group 管理 GKE 节点或 VM 实例。
- 负载均衡器
  - 配置 TCP/HTTP 负载均衡，健康检查指向应用探针。
- 扩缩容
  - 基于 CPU/内存或自定义指标自动扩缩容。

[本节为通用指导，不直接引用具体源码文件]

### 健康检查配置
- 探针路径
  - 定义 `/healthz` 或应用就绪接口。
- 失败处理
  - 设置重试与回退策略。

[本节为通用指导，不直接引用具体源码文件]

### Cloud Monitoring 监控
- 指标采集
  - 采集应用指标与系统指标。
- 告警策略
  - 设置错误率、延迟、资源使用阈值告警。
- 仪表盘
  - 创建关键业务仪表盘，便于实时监控。

[本节为通用指导，不直接引用具体源码文件]

### Cloud Logging 日志收集
- 日志格式
  - 输出结构化 JSON 日志，便于检索与分析。
- 日志级别
  - 区分 INFO、WARN、ERROR 级别。
- 日志保留
  - 设置保留策略，平衡成本与合规。

[本节为通用指导，不直接引用具体源码文件]

## 依赖关系分析
- 应用依赖
  - Web 应用依赖 Node.js 运行时与插件体系。
  - SDK/Headless/ACP 依赖相应 profile 配置。
- 外部依赖
  - Cloud SQL、Cloud Storage、Cloud Logging、Monitoring。
- 构建与发布
  - GitHub Actions 工作流负责构建、测试与发布流程。

```mermaid
graph TB
App["DeepSeek Harness 应用"]
Profile["Profile 配置"]
Plugins["插件体系"]
GCP["GCP 服务"]
App --> Profile
App --> Plugins
App --> GCP
```

[该图为概念架构图，不直接映射具体源码文件]

**章节来源**
- [GitHub Actions 桌面发布工作流:73-105](file://.github/workflows/desktop-rollout.yml#L73-L105)
- [GitHub Actions 沙箱测试工作流:100-122](file://.github/workflows/sandbox.yml#L100-L122)
- [GitHub Actions Cloudflare 预览构建:36-68](file://.github/workflows/build-preview-cloudflare.yml#L36-L68)

## 性能考虑
- 资源规划
  - 根据峰值 QPS 与延迟要求规划实例规格与副本数。
- 缓存策略
  - 使用 Cloud CDN 缓存静态资源与只读 API。
- 数据库优化
  - 合理设计索引与查询，避免全表扫描。
- 监控调优
  - 基于 Monitoring 指标持续优化资源配置。

[本节为通用指导，不直接引用具体源码文件]

## 故障排查指南
- 常见问题
  - 网络连接失败：检查 VPC 与防火墙规则。
  - 权限不足：核对 IAM 角色与 Secret Manager 配置。
  - 健康检查失败：确认应用探针路径与返回值。
- 日志分析
  - 使用 Cloud Logging 检索错误日志，定位问题根源。
- 监控告警
  - 根据告警策略及时响应异常。

[本节为通用指导，不直接引用具体源码文件]

## 结论
通过在 GCP 上部署 DeepSeek Harness，可以充分利用其弹性、安全与可观测性优势。选择合适的部署形态（GKE、Cloud Run 或 Cloud Functions），并结合 VPC、IAM、Cloud SQL、Cloud Storage、Cloud CDN、Monitoring 与 Logging，可实现高可用、高性能的生产环境。

[本节为总结，不直接引用具体源码文件]

## 附录
- 参考文档
  - [README.md](file://README.md)
  - [架构文档](file://docs/architecture.md)
  - [配置目录（英文）](file://docs/config-catalog.md)
  - [配置目录（中文）](file://docs/config-catalog.zh.md)
  - [桌面发布说明（英文）](file://apps/desktop/publishing/ci/README.md)
  - [桌面发布说明（中文）](file://apps/desktop/publishing/ci/README.zh.md)
  - [上传目标脚本](file://apps/desktop/scripts/upload-target.ts)
  - [桌面发布摘要脚本](file://apps/desktop/scripts/desktop-publication-summary.ts)
  - [GitHub Actions 桌面发布工作流](file://.github/workflows/desktop-rollout.yml)
  - [GitHub Actions 沙箱测试工作流](file://.github/workflows/sandbox.yml)
  - [GitHub Actions Cloudflare 预览构建](file://.github/workflows/build-preview-cloudflare.yml)