# CI/CD 流水线集成

<cite>
**本文引用的文件**   
- [GitHub Actions 代理说明](file://.github/AGENTS.md)
- [Linux 拉取请求持续集成](file://.github/workflows/ci.yml)
- [Windows 拉取请求持续集成](file://.github/workflows/ci-windows.yml)
- [Python 拉取请求持续集成](file://.github/workflows/ci-python.yml)
- [主分支持续集成与自托管演练](file://.github/workflows/ci-master.yml)
- [桌面发布工作流](file://.github/workflows/desktop-publish.yml)
- [Windows 桌面打包工作流](file://.github/workflows/windows-package.yml)
- [macOS Apple Silicon 桌面打包工作流](file://.github/workflows/macos-package.yml)
- [Dsh 包发布构建](file://.github/workflows/release.yml)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与缓存策略](#性能与缓存策略)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

DeepSeek Harness 的持续集成和持续交付体系围绕三个目标组织：

- 在 Linux、Windows 和 macOS 上并行验证代码质量、构建产物、覆盖率、基准测试和原生扩展。
- 通过仓库变量把 GitHub 托管 Runner、Blacksmith 托管 Runner 和自托管 Runner 统一为可切换的执行池，使失败转移不需要修改工作流定义。
- 将桌面安装包、npm 包、网站安装程序和更新通道分离为独立的手动或受保护流程，避免自动触发误发生产资源。

本仓库使用多个 GitHub Actions 工作流分别承担拉取请求检查、主分支演练、平台打包和发布归档。每个工作流都声明了明确的触发条件、并发组、Runner 选择表达式、缓存键和工件保留策略，从而让并行构建、失败重试、版本标记和发布审计具备可预测性。

## 项目结构

GitHub Actions 配置集中在 `.github/workflows` 目录中。按职责可分为四类：

| 类别 | 主要工作流 | 职责 |
|---|---|---|
| 拉取请求检查 | `ci.yml`、`ci-windows.yml`、`ci-python.yml` | 对每次拉取请求执行静态检查、构建、覆盖率、基准测试、原生测试和 Python SDK 矩阵。 |
| 主分支演练 | `ci-master.yml` | 在主分支推送和手动调度时运行 Wine 兼容层、自托管池热备、多核基准和完整串行演练。 |
| 桌面打包 | `windows-package.yml`、`macos-package.yml` | 在专用自托管标签上完成签名、公证、安装器生成和原始机器归档。 |
| 发布与归档 | `desktop-publish.yml`、`release.yml` | 从成功打包运行中选择工件、审批、上传更新源、刷新网站并记录发布审计。 |

```mermaid
graph TB
PR["拉取请求"] --> CI_Linux["Linux 持续集成"]
PR --> CI_Windows["Windows 持续集成"]
PR --> CI_Python["Python 持续集成"]
Push["主分支推送"] --> Master["主分支持续集成"]
Manual["手动调度"] --> Package_Windows["Windows 桌面打包"]
Manual --> Package_Mac["macOS 桌面打包"]
Package_Windows --> Publish["桌面发布"]
Package_Mac --> Publish
Release["Dsh 包发布"] --> Artifacts["npm 包工件"]
CI_Linux --> Artifacts
CI_Windows --> Artifacts
CI_Python --> Artifacts
```

**图表来源**  
- [Linux 拉取请求持续集成:1-20](file://.github/workflows/ci.yml#L1-L20)  
- [Windows 拉取请求持续集成:1-25](file://.github/workflows/ci-windows.yml#L1-L25)  
- [Python 拉取请求持续集成:1-25](file://.github/workflows/ci-python.yml#L1-L25)  
- [主分支持续集成与自托管演练:1-34](file://.github/workflows/ci-master.yml#L1-L34)  
- [Windows 桌面打包工作流:1-63](file://.github/workflows/windows-package.yml#L1-L63)  
- [macOS Apple Silicon 桌面打包工作流:1-57](file://.github/workflows/macos-package.yml#L1-L57)  
- [桌面发布工作流:1-42](file://.github/workflows/desktop-publish.yml#L1-L42)  
- [Dsh 包发布构建:1-27](file://.github/workflows/release.yml#L1-L27)

**章节来源**  
- [GitHub Actions 代理说明:1-12](file://.github/AGENTS.md#L1-L12)

## 核心组件

### 拉取请求检查矩阵

Linux 拉取请求工作流包含以下关键作业：

| 作业 | 平台 | 主要职责 |
|---|---|---|
| `publisher-isolated` | Linux、macOS | 仅安装桌面发布器的生产依赖，验证其可在不加载 Desktop 或根开发依赖的情况下加载。 |
| `node-24` | Linux | 拉取完整历史、空白字符检查、pnpm 缓存恢复、依赖安装和静态门禁。 |
| `node-24-coverage` | Linux | 双分片覆盖率收集，保存覆盖率时长历史并上传分片工件。 |
| `node-24-coverage-report` | Linux | 合并分片、设置 Node 堆大小、检查覆盖率阈值。 |
| `node-24-lint` | Linux | 编译包声明后运行类型感知规则、重复检查和契约校验。 |
| `node-24-bench` | Linux | 下载构建工件、重建原生插件、安装浏览器并运行性能基准。 |
| `node-24-build` | Linux | 构建 CLI、Web 前端和客户端环境，压缩并上传构建工件。 |
| `node-24-consumers` | Linux | 基于构建工件运行快照和下游消费者任务。 |

Windows 拉取请求工作流将原生构建、覆盖率和原生测试拆分为独立工作流，避免 Windows 慢作业阻塞其他平台的重新执行。它包含：

| 作业 | 平台 | 主要职责 |
|---|---|---|
| `windows-publisher` | Windows | 隔离验证桌面发布器生产依赖。 |
| `windows-build` | Windows | 启用开发者模式、安装依赖、运行阻塞构建、解析 PowerShell 脚本、验证无头 Runner 和网络监督。 |
| `windows-coverage` | Windows | 恢复覆盖率时长历史、运行覆盖率并保存新历史。 |
| `windows-native-tests` | Windows | 构建 CUA 辅助程序并运行 Windows 专属原生测试。 |
| `windows-checks-passed` | Linux | 汇总 Windows 工作流中的阻塞作业结果。 |

Python 拉取请求工作流包含 Python SDK 测试和可复用构建矩阵调用，最终由 `python-checks-passed` 汇总阻塞结果。

**章节来源**  
- [Linux 拉取请求持续集成:21-800](file://.github/workflows/ci.yml#L21-L800)  
- [Windows 拉取请求持续集成:25-323](file://.github/workflows/ci-windows.yml#L25-L323)  
- [Python 拉取请求持续集成:25-88](file://.github/workflows/ci-python.yml#L25-L88)

### 主分支演练与自托管热备

主分支工作流监听主分支推送和手动调度输入，提供以下能力：

- `ssh-helper`：构建 SSH 辅助程序的跨平台原生工件。
- `python-runtime`：在主分支推送时构建 Linux ARM64 和 macOS 双架构运行时。
- `windows`：在 Linux 托管 Runner 上使用 Wine 运行 Windows 门禁。
- `serial-linux-selfhosted`：在持久化 64 核自托管 VM 上串行执行完整 Linux 门禁，证明自托管池可接管必需车道。
- `serial-windows`：在持久化 Windows 自托管 VM 上串行执行完整 Windows 门禁。
- `larger-runner-benchmark`：对比不同 CPU 规模的类型检查和生产站点构建。
- `consolidated-runner-benchmark`：以不同 Worker 数量测量缓存机制和并发拓扑。

自托管热备的关键设计是：主分支推送会重新执行基础分支上的工作流定义，因此演练始终反映当前代码库的真实行为；同时，自托管池不使用远程缓存保存步骤，避免把持久化路径污染到托管缓存命名空间。

**章节来源**  
- [主分支持续集成与自托管演练:1-536](file://.github/workflows/ci-master.yml#L1-L536)

### 桌面打包与发布

桌面打包工作流使用专用自托管标签：

- Windows 使用 `dsh-win-package-trial`。
- macOS 使用 `[self-hosted, macOS, ARM64, dsh-mac-package-trial]`。

两个工作流都接受源码引用、打包预设、升级通道、版本模式和压缩等级等输入。它们先校验源码是否包含独立的归档适配脚本，再解析构建版本、检查工具链、生成安装器，最后把完整包保存到检出目录之外，并通过 `DESKTOP_PUBLISH_RUNNERS` 变量路由回原始 Runner 标签进行归档。

桌面发布工作流接收打包运行 ID 和尝试次数，先在 master 分支上拒绝调试包，再根据原始 Runner 标签准备本地发布配置，进入 `desktop-test` 或 `desktop-production` 审批环境，最后上传更新源、可选地上传网站安装程序并归档审计记录。

```mermaid
sequenceDiagram
participant Operator as "操作者"
participant Dispatch as "桌面发布调度"
participant Route as "路由作业"
participant Prepare as "准备作业"
participant Approve as "审批作业"
participant Publish as "发布作业"
participant Website as "网站上传"
Operator->>Dispatch : "提交打包运行 ID 和渠道"
Dispatch->>Route : "验证 master 分支并解析原始 Runner"
Route-->>Dispatch : "返回 Runner 标签和选择信息"
Dispatch->>Prepare : "在原始 Runner 上准备发布配置"
Prepare-->>Approve : "输出预设、渠道和审批标签"
Approve->>Publish : "进入测试或生产环境"
Publish-->>Website : "上传更新源并记录发布标签"
Website-->>Operator : "归档网站上传诊断"
```

**图表来源**  
- [桌面发布工作流:42-282](file://.github/workflows/desktop-publish.yml#L42-L282)  
- [Windows 桌面打包工作流:64-279](file://.github/workflows/windows-package.yml#L64-L279)  
- [macOS Apple Silicon 桌面打包工作流:58-245](file://.github/workflows/macos-package.yml#L58-L245)

**章节来源**  
- [Windows 桌面打包工作流:1-279](file://.github/workflows/windows-package.yml#L1-L279)  
- [macOS Apple Silicon 桌面打包工作流:1-245](file://.github/workflows/macos-package.yml#L1-L245)  
- [桌面发布工作流:1-282](file://.github/workflows/desktop-publish.yml#L1-L282)

### Dsh 包发布构建

`release.yml` 负责打包 `packages/` 和 `apps/` 下的所有包，并在同一版本号下验证依赖布局、构建产物和已打包安装的可用性。它区分拉取请求、主分支推送和手动调度：

- 拉取请求和主分支推送执行凭证无关的重演。
- 打包阶段只产出 npm tarball。
- 发布阶段由 `release-publish.yml` 从 `dsh-v*` 标签手动触发。

该工作流还单独打包 vendored framework 和 Landlock entry，确保发布产物之间的 peer 依赖和运行时依赖不会依赖远端注册表中的中间状态。

**章节来源**  
- [Dsh 包发布构建:1-191](file://.github/workflows/release.yml#L1-L191)

## 架构总览

下图展示拉取请求、主分支演练、桌面打包和发布之间的关系。

```mermaid
graph TB
subgraph "拉取请求"
A["Linux 持续集成"]
B["Windows 持续集成"]
C["Python 持续集成"]
end
subgraph "主分支"
D["Wine 兼容层"]
E["自托管 Linux 热备"]
F["自托管 Windows 热备"]
G["多核基准"]
end
subgraph "桌面打包"
H["Windows 打包"]
I["macOS 打包"]
end
subgraph "发布"
J["桌面发布"]
K["npm 包发布"]
end
A --> K
B --> K
C --> K
D --> E
D --> F
E --> G
H --> J
I --> J
K --> J
```

**图表来源**  
- [Linux 拉取请求持续集成:1-20](file://.github/workflows/ci.yml#L1-L20)  
- [Windows 拉取请求持续集成:1-25](file://.github/workflows/ci-windows.yml#L1-L25)  
- [Python 拉取请求持续集成:1-25](file://.github/workflows/ci-python.yml#L1-L25)  
- [主分支持续集成与自托管演练:1-536](file://.github/workflows/ci-master.yml#L1-L536)  
- [Windows 桌面打包工作流:1-279](file://.github/workflows/windows-package.yml#L1-L279)  
- [macOS Apple Silicon 桌面打包工作流:1-245](file://.github/workflows/macos-package.yml#L1-L245)  
- [桌面发布工作流:1-282](file://.github/workflows/desktop-publish.yml#L1-L282)  
- [Dsh 包发布构建:1-191](file://.github/workflows/release.yml#L1-L191)

## 详细组件分析

### 构建矩阵与并行控制

Linux 覆盖率作业使用 `shard: [1, 2]` 矩阵，两个分片在独立 Runner 上并行执行，随后由 `node-24-coverage-report` 合并。基准测试使用 `phase: first` 和 `phase: last` 矩阵，前者处理容忍兄弟进程的语料用例，后者处理需要空闲 Runner 的浏览器和动画帧用例。

Windows 覆盖率、原生测试和构建各自拥有独立 Runner 标签，避免共享资源竞争。主分支基准矩阵则枚举 Linux 和 Windows 的多核 Runner，并支持 Blacksmith 托管 Runner 映射。

```mermaid
flowchart TD
Start["开始"] --> Matrix["解析构建矩阵"]
Matrix --> Shard{"是否为覆盖率分片"}
Shard --> |是| Parallel["并行执行分片"]
Shard --> |否| Phase{"是否基准阶段"}
Phase --> |是| Serial["按阶段串行分配空闲 Runner"]
Phase --> |否| Build["执行构建"]
Parallel --> Merge["合并覆盖率分片"]
Serial --> Report["渲染基准报告"]
Build --> Artifact["压缩并上传构建工件"]
Merge --> Threshold["检查覆盖率阈值"]
Report --> Upload["上传缩放报告"]
Artifact --> Consumer["下游消费者恢复工件"]
```

**图表来源**  
- [Linux 拉取请求持续集成:154-362](file://.github/workflows/ci.yml#L154-L362)  
- [Linux 拉取请求持续集成:432-593](file://.github/workflows/ci.yml#L432-L593)  
- [Linux 拉取请求持续集成:597-702](file://.github/workflows/ci.yml#L597-L702)  
- [Windows 拉取请求持续集成:164-241](file://.github/workflows/ci-windows.yml#L164-L241)  
- [主分支持续集成与自托管演练:288-536](file://.github/workflows/ci-master.yml#L288-L536)

**章节来源**  
- [Linux 拉取请求持续集成:154-702](file://.github/workflows/ci.yml#L154-L702)  
- [Windows 拉取请求持续集成:164-299](file://.github/workflows/ci-windows.yml#L164-L299)  
- [主分支持续集成与自托管演练:288-536](file://.github/workflows/ci-master.yml#L288-L536)

### 失败转移与自托管 Runner 选择

Linux 企业作业通过 `DSH_CI_FAILOVER_LINUX` 仓库变量选择执行池：

| 变量值 | 行为 |
|---|---|
| 未设置 | 使用托管企业池，例如 `dsh-ubuntu-24-04-16core`。 |
| `blacksmith` | 路由到 Blacksmith 托管 Runner，按负载选择 vCPU 规格。 |
| `selfhosted` | 路由到内部 `vm-backup` 自托管池，但排除 Dependabot 拉取请求。 |

Windows 使用 `DSH_CI_FAILOVER_WINDOWS` 实现相同语义。主分支的 `serial-linux-selfhosted` 和 `serial-windows` 在每个主分支推送时重新验证自托管池可用性，无需合并即可切换。

```mermaid
flowchart TD
Trigger["工作流触发"] --> Variable{"读取失败转移变量"}
Variable --> |未设置| Hosted["托管 Runner"]
Variable --> |blacksmith| Blacksmith["Blacksmith 托管 Runner"]
Variable --> |selfhosted| SelfHosted["自托管 Runner"]
SelfHosted --> Bot{"是否 Dependabot 拉取请求"}
Bot --> |是| HostedFallback["回退到托管 Runner"]
Bot --> |否| Pool["内部自托管池"]
```

**图表来源**  
- [Linux 拉取请求持续集成:65-86](file://.github/workflows/ci.yml#L65-L86)  
- [Windows 拉取请求持续集成:27-73](file://.github/workflows/ci-windows.yml#L27-L73)  
- [主分支持续集成与自托管演练:132-193](file://.github/workflows/ci-master.yml#L132-L193)

**章节来源**  
- [Linux 拉取请求持续集成:65-86](file://.github/workflows/ci.yml#L65-L86)  
- [Windows 拉取请求持续集成:27-73](file://.github/workflows/ci-windows.yml#L27-L73)  
- [主分支持续集成与自托管演练:132-287](file://.github/workflows/ci-master.yml#L132-L287)

### 缓存策略

仓库使用多层缓存：

| 缓存项 | 键组成 | 用途 |
|---|---|---|
| pnpm store | 操作系统、Node 版本、pnpm、`pnpm-lock.yaml` 哈希 | 加速依赖安装。 |
| bubblewrap 归档 | 操作系统、架构、`scripts/prepare-ci-bubblewrap.sh` 哈希 | 避免重复下载沙箱二进制。 |
| 覆盖率时长历史 | 操作系统、Runner 环境、失败转移变量、运行 ID、尝试次数 | 按历史耗时加权分区。 |
| Wine apt 缓存 | Runner 镜像 OS 和版本 | 加速 Wine 依赖安装。 |
| 桌面包缓存 | 自定义命名空间和 `runner.tool_cache` | 隔离不同打包测量的冷缓存。 |

Pull Request 路径通常只恢复 pnpm store，不支付压缩和上传成本；只有非 selfhosted 或 Dependabot 场景才恢复远程缓存。自托管 Runner 直接复用持久化 store，避免把持久化路径写入托管缓存命名空间。

**章节来源**  
- [Linux 拉取请求持续集成:127-145](file://.github/workflows/ci.yml#L127-L145)  
- [Linux 拉取请求持续集成:197-267](file://.github/workflows/ci.yml#L197-L267)  
- [Linux 拉取请求持续集成:321-361](file://.github/workflows/ci.yml#L321-L361)  
- [Linux 拉取请求持续集成:409-481](file://.github/workflows/ci.yml#L409-L481)  
- [Linux 拉取请求持续集成:635-652](file://.github/workflows/ci.yml#L635-L652)  
- [Windows 拉取请求持续集成:193-240](file://.github/workflows/ci-windows.yml#L193-L240)  
- [主分支持续集成与自托管演练:80-127](file://.github/workflows/ci-master.yml#L80-L127)  
- [Windows 桌面打包工作流:147-161](file://.github/workflows/windows-package.yml#L147-L161)  
- [macOS Apple Silicon 桌面打包工作流:116-123](file://.github/workflows/macos-package.yml#L116-L123)

### 工件管理与版本标记

构建工件分为三类：

| 工件 | 生产者 | 消费者 | 保留期 |
|---|---|---|---|
| `build-output` | `node-24-build` | 基准测试、快照消费者 | 30 天 |
| `coverage-blobs-*` | 覆盖率分片 | 覆盖率报告合并 | 30 天 |
| `benchmark-results-*` | 基准阶段 | 基准报告渲染 | 7 天 |
| `windows-package-logs-*` | Windows 打包 | 日志分析 | 14 天 |
| `macos-package-logs-*` | macOS 打包 | 日志分析 | 14 天 |
| `desktop-publication-*` | 桌面发布 | 审计回溯 | 30 天 |
| `website-upload-*` / `website-purge-*` | 网站上传与清理 | 发布诊断 | 30 天 |
| `dsh-npm-tarballs` | Dsh 包发布 | 后续发布流程 | 7 天 |

桌面打包工件不直接上传到 GitHub Actions 工件存储，而是先由 `retain-desktop-ci.ts` 保存到原始 Runner 的保留目录，再由 `upload-artifact` 作业按 `DESKTOP_ARCHIVE_NAME` 命名规则归档。桌面发布工作流通过 `package_run_id` 和 `package_run_attempt` 精确选择成功构建，而不是依赖最新工件。

版本标记方面，桌面发布在发布成功后记录 release tag；Dsh 包发布要求 `dsh-v*` 标签，并在拉取请求和主分支重演中验证版本一致性。

**章节来源**  
- [Linux 拉取请求持续集成:272-282](file://.github/workflows/ci.yml#L272-L282)  
- [Linux 拉取请求持续集成:536-593](file://.github/workflows/ci.yml#L536-L593)  
- [Linux 拉取请求持续集成:688-702](file://.github/workflows/ci.yml#L688-L702)  
- [Windows 桌面打包工作流:205-279](file://.github/workflows/windows-package.yml#L205-L279)  
- [macOS Apple Silicon 桌面打包工作流:164-245](file://.github/workflows/macos-package.yml#L164-L245)  
- [桌面发布工作流:179-282](file://.github/workflows/desktop-publish.yml#L179-L282)  
- [Dsh 包发布构建:155-191](file://.github/workflows/release.yml#L155-L191)

### 条件触发与重试机制

所有拉取请求工作流都使用 `concurrency.group` 取消被新推送取代的旧运行，避免付费 Runner 堆积。Windows 和 Python 工作流被拆分为独立工作流，使 GitHub 可以单独重新执行失败的作业，而不必等待整个运行结束。

失败重试策略包括：

- 覆盖率分片使用 `overwrite: true`，重新执行时分片工件会被替换。
- 构建工件使用 `overwrite: true`，下游消费者可在 30 天窗口内重新运行而不再重建。
- 覆盖率时长历史使用每运行唯一键，保证缓存条目不可变。
- 观测性 Windows 检查使用 `continue-on-error`，失败时写入警告和步骤摘要，但不阻断构建。
- 主分支自托管演练不缓存，因为持久化 Runner 本身已具备工具缓存，且保存会污染托管缓存命名空间。

**章节来源**  
- [Linux 拉取请求持续集成:14-20](file://.github/workflows/ci.yml#L14-L20)  
- [Windows 拉取请求持续集成:20-24](file://.github/workflows/ci-windows.yml#L20-L24)  
- [Python 拉取请求持续集成:20-24](file://.github/workflows/ci-python.yml#L20-L24)  
- [Windows 拉取请求持续集成:146-163](file://.github/workflows/ci-windows.yml#L146-L163)  
- [主分支持续集成与自托管演练:132-142](file://.github/workflows/ci-master.yml#L132-L142)

## 依赖关系分析

```mermaid
graph LR
CI["Linux 持续集成"] --> Build["构建工件"]
CI --> Coverage["覆盖率分片"]
CI --> Bench["基准结果"]
WinCI["Windows 持续集成"] --> WinBuild["Windows 构建"]
PyCI["Python 持续集成"] --> PyMatrix["Python 运行时矩阵"]
Master["主分支持续集成"] --> SelfHosted["自托管热备"]
SelfHosted --> Benchmarks["多核基准"]
WinPackage["Windows 桌面打包"] --> Retain["原始机器归档"]
MacPackage["macOS 桌面打包"] --> Retain
Retain --> Publish["桌面发布"]
Release["Dsh 包发布"] --> Npm["npm 工件"]
```

**图表来源**  
- [Linux 拉取请求持续集成:597-702](file://.github/workflows/ci.yml#L597-L702)  
- [Windows 拉取请求持续集成:65-163](file://.github/workflows/ci-windows.yml#L65-L163)  
- [Python 拉取请求持续集成:55-65](file://.github/workflows/ci-python.yml#L55-L65)  
- [主分支持续集成与自托管演练:132-536](file://.github/workflows/ci-master.yml#L132-L536)  
- [Windows 桌面打包工作流:205-279](file://.github/workflows/windows-package.yml#L205-L279)  
- [macOS Apple Silicon 桌面打包工作流:164-245](file://.github/workflows/macos-package.yml#L164-L245)  
- [桌面发布工作流:42-282](file://.github/workflows/desktop-publish.yml#L42-L282)  
- [Dsh 包发布构建:99-191](file://.github/workflows/release.yml#L99-L191)

**章节来源**  
- [Linux 拉取请求持续集成:597-702](file://.github/workflows/ci.yml#L597-L702)  
- [Windows 拉取请求持续集成:65-163](file://.github/workflows/ci-windows.yml#L65-L163)  
- [Python 拉取请求持续集成:55-65](file://.github/workflows/ci-python.yml#L55-L65)  
- [主分支持续集成与自托管演练:132-536](file://.github/workflows/ci-master.yml#L132-L536)  
- [Windows 桌面打包工作流:205-279](file://.github/workflows/windows-package.yml#L205-L279)  
- [macOS Apple Silicon 桌面打包工作流:164-245](file://.github/workflows/macos-package.yml#L164-L245)  
- [桌面发布工作流:42-282](file://.github/workflows/desktop-publish.yml#L42-L282)  
- [Dsh 包发布构建:99-191](file://.github/workflows/release.yml#L99-L191)

## 性能与缓存策略

性能优化主要体现在以下几个方面：

1. **临时目录迁移**：多数作业显式设置 `TMPDIR` 和 `NODE_COMPILE_CACHE`，避免占用根分区 `/tmp`。
2. **pnpm store 路径计算**：通过 `pnpm store path --silent` 获取实际路径，再恢复远程缓存。
3. **并行安装与准备**：覆盖率作业并行执行 `pnpm install` 和 `scripts/prepare-ci-bubblewrap.sh`，缩短冷启动时间。
4. **覆盖率分片**：将重型套件拆分到两个 Runner，并由 8 vCPU Runner 合并报告。
5. **构建工件压缩**：使用 zstd 高压缩级别减少上传和下载体积。
6. **Node 堆大小**：覆盖率合并作业显式设置 `--max-old-space-size=4096`，避免默认堆不足。
7. **Windows ReFS 检测**：在 ReFS 文件系统上启用 `--package-import-method=clone`，避免块克隆导致的安装阻塞。
8. **Wine 依赖缓存**：主分支 Wine 作业缓存完整 apt 闭包，避免网络镜像降级导致超时。
9. **自托管持久缓存**：主分支自托管演练跳过远程缓存保存，直接使用 VM 上的持久化工具缓存。

**章节来源**  
- [Linux 拉取请求持续集成:94-118](file://.github/workflows/ci.yml#L94-L118)  
- [Linux 拉取请求持续集成:246-258](file://.github/workflows/ci.yml#L246-L258)  
- [Linux 拉取请求持续集成:348-354](file://.github/workflows/ci.yml#L348-L354)  
- [Linux 拉取请求持续集成:664-685](file://.github/workflows/ci.yml#L664-L685)  
- [Windows 拉取请求持续集成:96-106](file://.github/workflows/ci-windows.yml#L96-L106)  
- [Windows 拉取请求持续集成:213-223](file://.github/workflows/ci-windows.yml#L213-L223)  
- [主分支持续集成与自托管演练:87-127](file://.github/workflows/ci-master.yml#L87-L127)  
- [主分支持续集成与自托管演练:132-142](file://.github/workflows/ci-master.yml#L132-L142)

## 故障排查指南

### 常见失败原因

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| 覆盖率分片缺失 | 分片作业被取消或未上传 | 检查 `coverage-blobs-*` 工件和分片作业日志。 |
| 覆盖率合并失败 | Node 堆不足或分片为空 | 查看 `node-24-coverage-report` 的 `NODE_OPTIONS` 和下载工件列表。 |
| 基准测试缺少结果 | 阶段在记录前失败 | 检查 `benchmark-results-*` 工件和 `if-no-files-found: warn` 警告。 |
| Windows 安装缓慢 | ReFS 未使用 clone 导入方法 | 确认驱动文件系统并检查 `--package-import-method=clone`。 |
| Wine 安装超时 | apt 镜像降级 | 查看 `~/wine-debs` 缓存和 dpkg 回退逻辑。 |
| 桌面发布找不到原始 Runner | `DESKTOP_PUBLISH_RUNNERS` 未配置 | 检查路由作业的 `resolve-desktop-publish-ci.ts` 输出。 |
| 自托管热备失败 | 持久化 Runner 不可用 | 查看 `serial-linux-selfhosted` 或 `serial-windows` 的完整串行日志。 |

### 日志定位建议

1. 优先查看对应工作流的“全部检查”或“windows checks passed”“python checks passed”汇总作业。
2. 若覆盖率失败，先确认分片作业是否成功，再查看合并作业的堆大小和下载工件。
3. 若基准失败，先确认 `build-output` 工件是否存在，再检查原生插件重建步骤。
4. 若桌面发布失败，先确认 `route` 和 `prepare` 的输出，再查看 `publish` 环境的审批标签。
5. 若自托管热备失败，直接查看主分支 `ci-master.yml` 的对应串行作业，因为它不依赖远程缓存。

**章节来源**  
- [Linux 拉取请求持续集成:272-362](file://.github/workflows/ci.yml#L272-L362)  
- [Linux 拉取请求持续集成:536-593](file://.github/workflows/ci.yml#L536-L593)  
- [Windows 拉取请求持续集成:146-163](file://.github/workflows/ci-windows.yml#L146-L163)  
- [主分支持续集成与自托管演练:87-131](file://.github/workflows/ci-master.yml#L87-L131)  
- [桌面发布工作流:42-121](file://.github/workflows/desktop-publish.yml#L42-L121)

## 结论

DeepSeek Harness 的 CI/CD 流水线通过明确的工作流边界、仓库变量驱动的失败转移、分层缓存和细粒度工件管理，实现了跨平台并行构建、可靠重试和可控发布。拉取请求检查、主分支演练、桌面打包和发布流程相互解耦，既保证日常开发反馈速度，又保留生产发布的审计能力和回滚证据。

维护时应注意：

- 不要混用拉取请求、主分支和手动调度的触发条件。
- 修改失败转移逻辑时同步更新自托管热备演练。
- 新增缓存项时必须考虑托管 Runner 与自托管 Runner 的路径差异。
- 新增工件时必须指定保留期和覆盖策略，避免长期占用存储。
- 桌面发布必须保留原始 Runner 路由和审批环境，不得绕过预检步骤。