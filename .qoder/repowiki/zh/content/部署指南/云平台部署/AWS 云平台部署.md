# AWS 云平台部署

<cite>
**本文引用的文件**   
- [README.md](file://README.md)
- [package.json](file://package.json)
- [Makefile](file://Makefile)
- [docs/config-catalog.zh.md](file://docs/config-catalog.zh.md)
- [docs/capability-seams.zh.md](file://docs/capability-seams.zh.md)
- [packages/session/session-persistence-sqlite/README.md](file://packages/session/session-persistence-sqlite/README.md)
- [.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md](file://.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md)
- [benchmarks/support/machine-profiles.ts](file://benchmarks/support/machine-profiles.ts)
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
本文件面向在 AWS 云平台上容器化部署 DeepSeek Harness（dsh）的工程与运维团队，目标是给出基于 ECS、EKS 或 Lambda 的完整部署方案，覆盖 VPC 网络、安全组、IAM、RDS、S3、CloudFront、Auto Scaling、负载均衡与健康检查、CloudWatch 监控告警与日志收集，以及成本优化与性能调优策略。文档同时结合仓库中的 Web 服务配置、会话持久化能力与构建脚本，确保部署方案与代码行为一致。

## 项目结构
DeepSeek Harness 是一个 Node.js 多包工作区工程，提供 CLI、Web 前端、桌面端等应用入口，并通过 Cordis 插件体系组合运行时能力。部署时主要关注：
- CLI 启动命令与 Web 服务端口
- Web 服务器的监听地址、TLS 与压缩配置
- 会话持久化后端（默认 JSONL，可选 SQLite）
- 构建与打包脚本

```mermaid
graph TB
A["根工作区<br/>package.json"] --> B["CLI 入口<br/>apps/cli"]
A --> C["Web 前端<br/>apps/web"]
A --> D["桌面端<br/>apps/desktop"]
A --> E["插件与子系统<br/>packages/*"]
F["构建与运行脚本<br/>scripts/*"] --> A
G["Makefile 快捷命令"] --> A
```

**图表来源** 
- [package.json:1-349](file://package.json#L1-L349)
- [Makefile:1-36](file://Makefile#L1-L36)

**章节来源**
- [README.md:1-78](file://README.md#L1-L78)
- [package.json:1-349](file://package.json#L1-L349)
- [Makefile:1-36](file://Makefile#L1-L36)

## 核心组件
- Web 服务器与监听配置：支持绑定具体 IPv4/IPv6 地址、端口、HTTPS TLS 证书链与私钥、HTTP 响应压缩与阈值。
- 会话持久化：默认使用 JSONL 作为权威 Session 存储；可选 SQLite provider 用于 SQL 查询与导入历史，但生产交付选择 JSONL。
- 构建与运行：通过 pnpm 脚本与 Makefile 提供 build、start:web、dev:web 等命令，便于容器镜像构建与容器内启动。

关键要点：
- 监听地址必须为具体接口地址，不接受“任意地址”以避免意外暴露所有网卡。
- TLS 证书与密钥在启动前读取并校验，失败则拒绝初始化。
- 会话持久化优先使用 JSONL；SQLite 仅作为可选扩展，需显式启用。

**章节来源**
- [docs/config-catalog.zh.md:2405-2448](file://docs/config-catalog.zh.md#L2405-L2448)
- [packages/session/session-persistence-sqlite/README.md:1-43](file://packages/session/session-persistence-sqlite/README.md#L1-L43)
- [.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md:1-36](file://.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md#L1-L36)

## 架构总览
下图展示在 AWS 上推荐的三层架构：外部流量经 CloudFront 加速静态资源与 API 网关，再进入 ALB/NLB，最终由 ECS/EKS 任务或 Lambda 函数承载 dsh Web 服务与插件运行时。数据库使用 RDS，对象存储使用 S3，监控与日志通过 CloudWatch 统一采集。

```mermaid
graph TB
subgraph "边缘与接入"
CF["CloudFront 分发"]
ALB["Application Load Balancer"]
end
subgraph "计算层"
ECS["ECS 任务集"]
EKS["EKS 集群"]
LAMBDA["Lambda 函数"]
end
subgraph "数据层"
RDS["RDS 数据库集群"]
S3["S3 对象存储"]
end
subgraph "可观测性"
CW["CloudWatch 指标与日志"]
end
CF --> ALB
ALB --> ECS
ALB --> EKS
ALB --> LAMBDA
ECS --> RDS
EKS --> RDS
LAMBDA --> RDS
ECS --> S3
EKS --> S3
LAMBDA --> S3
ECS --> CW
EKS --> CW
LAMBDA --> CW
```

[该图为概念架构图，不直接映射到具体源码文件]

## 详细组件分析

### Web 服务与 HTTPS/TLS 部署
- 监听地址与端口：将 host 设置为容器 Pod 地址或具体网卡地址，port 可由操作系统分配或通过环境变量注入。
- TLS 证书：将 PEM 格式的证书链与私钥挂载到容器卷，并在配置中指定路径；启动时校验失败即终止进程，避免降级到明文 HTTP。
- 压缩：对 socket-backed HTTP 请求启用 gzip 压缩，设置压缩级别与最小长度阈值，平衡带宽与 CPU 开销。

```mermaid
flowchart TD
Start(["容器启动"]) --> ReadConfig["读取 Web 服务器配置<br/>host/port/tls/compression"]
ReadConfig --> ValidateTLS{"TLS 证书与密钥有效?"}
ValidateTLS --> |否| FailInit["初始化失败并退出"]
ValidateTLS --> |是| BindPort["绑定监听端口"]
BindPort --> Serve["提供 HTTP/HTTPS 服务"]
Serve --> HealthCheck["健康检查端点"]
```

**图表来源** 
- [docs/config-catalog.zh.md:2405-2448](file://docs/config-catalog.zh.md#L2405-L2448)

**章节来源**
- [docs/config-catalog.zh.md:2405-2448](file://docs/config-catalog.zh.md#L2405-L2448)

### 会话持久化与数据库选型
- 默认持久化：JSONL 作为权威 Session 存储，具备简单可靠、易迁移的特性。
- 可选 SQLite：提供 SQL 查询能力与导入现有 JSONL 历史的能力；每个 Session 允许一个写入者，读者可与写入者共享数据库。
- 生产建议：若需要 SQL 查询与高性能检索，可在同一存储根下启用 SQLite provider；否则保持 JSONL 以获得更简化的维护面。

```mermaid
flowchart TD
Init(["应用初始化"]) --> ChooseStore{"选择持久化后端"}
ChooseStore --> |JSONL| UseJSONL["使用 JSONL 存储<br/>默认且推荐"]
ChooseStore --> |SQLite| UseSQLite["启用 SQLite provider<br/>需显式配置"]
UseJSONL --> Run["运行会话读写"]
UseSQLite --> Run
Run --> Monitor["监控存储占用与锁等待"]
```

**图表来源** 
- [packages/session/session-persistence-sqlite/README.md:1-43](file://packages/session/session-persistence-sqlite/README.md#L1-L43)
- [.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md:1-36](file://.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md#L1-L36)

**章节来源**
- [packages/session/session-persistence-sqlite/README.md:1-43](file://packages/session/session-persistence-sqlite/README.md#L1-L43)
- [.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md:1-36](file://.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.zh.md#L1-L36)

### 构建与容器镜像
- 构建流程：根脚本负责编译、类型检查、产物生成；Makefile 提供 web、desktop、dev-web 等快捷命令。
- 容器镜像：推荐使用 Node.js LTS 基础镜像，安装依赖后执行构建，再将构建产物与配置文件放入只读镜像层，启动时以非 root 用户运行。
- 环境变量：通过环境变量注入 host、port、TLS 路径、存储根等配置项，避免硬编码。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant CI as "CI/CD"
participant Registry as "镜像仓库"
participant Cluster as "ECS/EKS"
participant App as "dsh 容器"
Dev->>CI : 推送代码
CI->>CI : pnpm install && pnpm run build
CI->>Registry : 推送 Docker 镜像
Cluster->>Registry : 拉取镜像
Cluster->>App : 启动容器并注入配置
App-->>Cluster : 健康检查通过
```

**图表来源** 
- [package.json:1-349](file://package.json#L1-L349)
- [Makefile:1-36](file://Makefile#L1-L36)

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)
- [Makefile:1-36](file://Makefile#L1-L36)

### 插件与服务编排
DeepSeek Harness 采用“一切皆插件”的架构，Web 服务、认证、存储、工具、终端、MCP 等均通过插件注册与组合。部署时需确保：
- 插件清单与依赖在镜像中可用
- 运行时服务（如 webServer、connection、storage）按预期注入
- 插件间依赖关系满足，避免启动失败

```mermaid
graph LR
WS["webServer"] --> Conn["connection"]
Conn --> Auth["认证提供者"]
WS --> Storage["storage"]
Storage --> JSONL["JSONL 持久化"]
Storage --> SQLite["SQLite 持久化(可选)"]
WS --> Tools["工具注册表"]
WS --> Terminals["终端会话"]
```

**图表来源** 
- [docs/capability-seams.zh.md:8-740](file://docs/capability-seams.zh.md#L8-L740)

**章节来源**
- [docs/capability-seams.zh.md:8-740](file://docs/capability-seams.zh.md#L8-L740)

## 依赖关系分析
- 运行时依赖：Node.js 版本要求与 pnpm 工作区管理，确保容器环境一致。
- 插件依赖：Web 服务、连接、存储、工具、终端等插件在服务启动时按需加载。
- 外部依赖：RDS、S3、CloudFront、ALB 等 AWS 服务通过 IAM 权限与网络策略访问。

```mermaid
graph TB
Pkg["package.json 工作区"] --> Scripts["构建与运行脚本"]
Scripts --> Build["编译与打包"]
Build --> Image["容器镜像"]
Image --> Runtime["运行时插件与服务"]
Runtime --> AWS["AWS 服务<br/>RDS/S3/CloudFront/ALB"]
```

**图表来源** 
- [package.json:1-349](file://package.json#L1-L349)

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)

## 性能考虑
- 压缩与带宽：启用 gzip 压缩可降低带宽消耗，但需权衡 CPU 使用；根据响应大小调整压缩阈值与级别。
- 会话存储：JSONL 适合简单可靠场景；SQLite 提供 SQL 查询能力，但需注意并发写入限制与锁等待。
- 实例规格：参考基准测试中的 AWS 实例规格（如 t3、m6i、m7i、m7g），结合 CPU、内存与 I/O 延迟选择合适的实例族。
- 缓存与 CDN：静态资源通过 CloudFront 缓存，减少源站压力；API 响应可结合 ALB 缓存策略与后端缓存。

**章节来源**
- [docs/config-catalog.zh.md:2405-2448](file://docs/config-catalog.zh.md#L2405-L2448)
- [packages/session/session-persistence-sqlite/README.md:1-43](file://packages/session/session-persistence-sqlite/README.md#L1-L43)
- [benchmarks/support/machine-profiles.ts:38-48](file://benchmarks/support/machine-profiles.ts#L38-L48)

## 故障排查指南
- 启动失败：检查 TLS 证书与密钥是否可读、格式是否正确、是否匹配；确认监听地址不是“任意地址”。
- 会话锁冲突：SQLite 写入者独占，多个进程写同一数据库会触发锁等待；确保单写入者或使用 JSONL。
- 健康检查：ALB 健康检查应指向 Web 服务健康端点，返回 2xx/3xx 视为健康。
- 日志与指标：开启 CloudWatch 日志组，收集标准输出与错误输出；设置指标告警（CPU、内存、请求数、错误率）。

**章节来源**
- [docs/config-catalog.zh.md:2405-2448](file://docs/config-catalog.zh.md#L2405-L2448)
- [packages/session/session-persistence-sqlite/README.md:1-43](file://packages/session/session-persistence-sqlite/README.md#L1-L43)

## 结论
通过在 AWS 上使用 ECS/EKS/Lambda 承载 DeepSeek Harness 的容器化部署，结合 VPC、安全组、IAM、RDS、S3、CloudFront、ALB、Auto Scaling 与 CloudWatch，可实现高可用、可扩展、可观测的生产环境。遵循 Web 服务器监听与 TLS 配置、会话持久化选型与构建脚本规范，可确保部署稳定与性能达标。

## 附录

### AWS 部署清单与建议
- VPC 与安全组
  - 创建私有子网与公有子网，隔离数据库与计算节点。
  - 安全组仅开放必要端口（如 443、80），ALB 入站来自 CloudFront 或公网，出站至 RDS 与 S3。
- IAM 权限
  - 最小权限原则：为 ECS/EKS/Lambda 角色授予 S3 读写、RDS 连接、CloudWatch 日志写入等权限。
  - 使用 Secrets Manager 或 Parameter Store 管理证书与密钥路径。
- RDS 数据库集群
  - 选择多可用区部署，启用自动备份与快照。
  - 若使用 SQLite，注意单写入者约束；若使用 JSONL，无需 RDS。
- S3 对象存储
  - 用于会话归档、附件与静态资源；设置生命周期策略与加密。
- CloudFront CDN
  - 缓存静态资源与只读 API 响应；配置 Origin 为 ALB 或 S3。
- Auto Scaling 与负载均衡
  - ECS/EKS 使用目标跟踪扩缩容；ALB 健康检查指向 /health。
  - Lambda 使用异步调用与队列缓冲突发流量。
- CloudWatch 监控与告警
  - 指标：CPU、内存、请求数、错误率、延迟。
  - 日志：收集 stdout/stderr，设置保留策略与过滤规则。
- 成本优化
  - 使用 Spot 实例处理批处理与非关键负载。
  - 合理设置压缩阈值与缓存策略，降低带宽与计算开销。
- 性能调优
  - 根据基准测试选择合适实例族与规格。
  - 启用 WebSocket 压缩与 HTTP gzip，平衡延迟与带宽。

[本节为通用指导，不直接分析具体源码文件]