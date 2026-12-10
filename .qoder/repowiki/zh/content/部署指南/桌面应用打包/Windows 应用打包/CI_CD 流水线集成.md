# CI/CD 流水线集成

<cite>
**本文引用的文件**
- [package.json](file://package.json)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [.github/workflows/ci-windows.yml](file://.github/workflows/ci-windows.yml)
- [.github/workflows/windows-package.yml](file://.github/workflows/windows-package.yml)
- [.github/workflows/release.yml](file://.github/workflows/release.yml)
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

本文面向 DeepSeek Harness Windows 应用的持续集成与持续交付流水线，重点说明 GitHub Actions 工作流如何完成拉取请求检查、Windows 原生构建、覆盖率统计、桌面安装包打包、版本管理与制品上传。文档同时解释矩阵构建、并行执行优化、依赖安装、代码编译、测试执行、产物打包、发布流程、缓存策略以及监控、日志和故障恢复机制。

仓库根脚本通过 pnpm workspace 统一编排构建、类型检查、静态检查、测试、基准、打包和发布任务；GitHub Actions 工作流则把这些脚本映射到 Linux、macOS 和 Windows 运行器上，并通过环境变量、失败快速终止、分片、工件传递和缓存降低端到端耗时。

## 项目结构

CI/CD 相关的主要入口包括：

| 路径 | 作用 |
|---|---|
| `.github/workflows/ci.yml` | Linux/macOS 主 CI，包含静态检查、覆盖率、构建、消费者验证、快照与基准等作业 |
| `.github/workflows/ci-windows.yml` | Windows 专用 CI，包含发布者隔离校验、阻塞构建、覆盖率、原生测试与汇总检查 |
| `.github/workflows/windows-package.yml` | Windows x64 桌面安装包手动打包与制品归档 |
| `.github/workflows/release.yml` | dsh 包发布序列的预检、打包与 npm tarball 制品上传 |
| `package.json` | 定义 pnpm workspace、Node 引擎、构建、测试、打包和发布脚本 |

```mermaid
graph TB
Root["仓库根脚本<br/>package.json"] --> CILinux["Linux/macOS CI<br/>.github/workflows/ci.yml"]
Root --> CIWindows["Windows CI<br/>.github/workflows/ci-windows.yml"]
Root --> PackageWindows["Windows 桌面打包<br/>.github/workflows/windows-package.yml"]
Root --> Release["dsh 发布序列<br/>.github/workflows/release.yml"]
CILinux --> Static["静态检查"]
CILinux --> Coverage["覆盖率分片"]
CILinux --> Build["构建产物"]
CILinux --> Consumers["消费者与快照"]
CILinux --> Bench["基准报告"]
CIWindows --> Publisher["发布者隔离校验"]
CIWindows --> WinBuild["Windows 阻塞构建"]
CIWindows --> WinCoverage["Windows 覆盖率"]
CIWindows --> WinNative["Windows 原生测试"]
CIWindows --> WinChecks["Windows 检查汇总"]
PackageWindows --> Install["安装锁定依赖"]
PackageWindows --> Check["打包配置与工具链检查"]
PackageWindows --> BuildInstaller["构建安装器"]
PackageWindows --> Retain["保留构建产物"]
PackageWindows --> Upload["上传制品"]
Release --> Verify["依赖布局与版本校验"]
Release --> PackNpm["打包 npm tarball"]
Release --> VerifyInstall["打包后安装验证"]
Release --> UploadArtifacts["上传制品"]
```

**图表来源**
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/ci-windows.yml:1-323](file://.github/workflows/ci-windows.yml#L1-L323)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)
- [.github/workflows/release.yml:1-191](file://.github/workflows/release.yml#L1-L191)
- [package.json:1-349](file://package.json#L1-L349)

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/ci-windows.yml:1-323](file://.github/workflows/ci-windows.yml#L1-L323)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)
- [.github/workflows/release.yml:1-191](file://.github/workflows/release.yml#L1-L191)

## 核心组件

### 根脚本与工作区编排

根 `package.json` 使用 pnpm workspace，把 `packages/*/*`、`apps/*`、`native/system`、`website` 等纳入统一构建图。它提供以下关键能力：

- 构建入口：`build`、`build:lib`、`build:desktop`、`build:web`、`build:artifacts`、`build:official`。
- 检查入口：`typecheck`、`lint`、`check:ci`、`check:ci:static`、`check:ci:build`、`check:ci:coverage`、`check:ci:windows-blocking`、`check:ci:windows-complete`、`check:ci:windows-observational-ready`。
- 测试入口：`test`、`test:e2e`、`test:expected`、`test:snapshot`、`test:web`、`test:bench`。
- 打包入口：`package:desktop:win:x64`、`package:desktop:win:x64:unsigned`、`package:desktop:win:x64:dir`。
- 发布入口：`release:verify`、`release:pack`、`release:publish`。

这些脚本被各工作流直接调用，使 GitHub Actions 只负责环境准备、缓存、并发控制、矩阵、工件和上传，而业务逻辑集中在可重复执行的脚本中。

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)

### Linux/macOS 主 CI

`ci.yml` 是 Linux/macOS 主流水线，主要职责包括：

- 在拉取请求中取消旧运行，避免陈旧提交占用企业运行器。
- 按作业拆分静态检查、覆盖率、构建、消费者验证、快照、基准和报告。
- 使用 `DSH_GATE_CONCURRENCY`、`DSH_COVERAGE_MAX_WORKERS`、`DSH_COVERAGE_PARTITIONS`、`DSH_GATE_FAIL_FAST` 等环境变量控制并发和失败行为。
- 通过 `actions/cache` 恢复 pnpm store、bubblewrap 下载和覆盖率时长历史。
- 通过 `actions/upload-artifact` 和 `actions/download-artifact` 在作业间传递构建产物、覆盖率分片和基准结果。

**章节来源**
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

### Windows CI

`ci-windows.yml` 将 Windows 检查拆分为独立工作流，避免慢速 Windows 作业阻塞整个拉取请求生命周期。它包含：

- `windows-publisher`：仅安装桌面发布者生产依赖，并验证其可加载。
- `windows-build`：启用开发者模式、安装依赖、运行阻塞构建、解析 PowerShell 脚本、验证无头运行器、网络监督、包装优先级继承和观测性门控。
- `windows-coverage`：恢复覆盖率时长历史、运行覆盖率、保存测量数据。
- `windows-native-tests`：安装 .NET 工具链、构建并测试 Windows CUA helper，再串行运行 Windows 原生测试。
- `windows-checks-passed`：汇总阻塞作业结果，作为分支保护所需的 Windows 检查结果。

**章节来源**
- [.github/workflows/ci-windows.yml:1-323](file://.github/workflows/ci-windows.yml#L1-L323)

### Windows 桌面打包

`windows-package.yml` 是一个手动触发的工作流，用于生成 Windows x64 安装包并归档制品。它支持以下输入：

| 输入名 | 用途 |
|---|---|
| `source_ref` | 打包源码分支或标签 |
| `preset` | 选择 `test` 或 `production` 机器预设 |
| `update_channel` | 包内升级通道 |
| `version_mode` | `default`、`follow-dsh`、`build-number`、`manual` |
| `build_version` | 手动模式下的完整版本号 |
| `test_release_id` | 连续升级测试使用的非鉴权前缀 |
| `compression_level` | 安装器压缩等级 |
| `signing` | `signed` 或 `unsigned` |
| `cache_namespace` | 可选缓存命名空间 |

工作流会清理检出目录、校验源码引用、固定 pnpm 与 Node 版本、配置持久化 pnpm store、检查打包配置、构建安装器、保留构建产物，并在独立上传作业中归档 ZIP 制品。

**章节来源**
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)

### dsh 发布序列

`release.yml` 负责 dsh 包的依赖布局校验、官方构建、npm tarball 打包、vendored framework 打包、Landlock entry 打包、打包后安装验证和制品上传。它区分拉取请求与 master 推送，并在需要时获取完整 Git 历史以读取标签。

**章节来源**
- [.github/workflows/release.yml:1-191](file://.github/workflows/release.yml#L1-L191)

## 架构总览

下图展示拉取请求和 Windows 打包的关键执行路径。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant GH as "GitHub Actions"
participant Linux as "Linux/macOS CI"
participant Windows as "Windows CI"
participant Package as "Windows 打包"
participant Artifacts as "制品存储"
Dev->>GH : 创建或更新拉取请求
GH->>Linux : 触发静态检查、覆盖率、构建、消费者、基准
GH->>Windows : 触发发布者校验、构建、覆盖率、原生测试
Linux-->>GH : 上传构建产物、覆盖率分片、基准结果
Windows-->>GH : 输出 Windows 检查结果
GH->>Package : 手动触发 Windows 桌面打包
Package->>Package : 校验源码、安装依赖、检查工具链
Package->>Package : 构建安装器并保留产物
Package->>Artifacts : 上传 ZIP 制品
```

**图表来源**
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/ci-windows.yml:1-323](file://.github/workflows/ci-windows.yml#L1-L323)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)

## 详细组件分析

### Windows 构建与测试流程

Windows CI 的阻塞路径由 `windows-publisher`、`windows-build` 和 `windows-native-tests` 组成，最终由 `windows-checks-passed` 汇总。

```mermaid
flowchart TD
Start(["拉取请求"]) --> Publisher["发布者隔离校验"]
Publisher --> Build["启用开发者模式<br/>安装依赖<br/>运行阻塞构建"]
Build --> Observational["运行观测性检查"]
Observational --> Native["安装 .NET<br/>构建 CUA helper<br/>运行原生测试"]
Native --> Summary["汇总阻塞作业结果"]
Summary --> End(["分支保护检查"])
```

**图表来源**
- [.github/workflows/ci-windows.yml:26-323](file://.github/workflows/ci-windows.yml#L26-L323)

**章节来源**
- [.github/workflows/ci-windows.yml:26-323](file://.github/workflows/ci-windows.yml#L26-L323)

### Windows 桌面打包流程

Windows 打包流程先校验源码和适配器支持，再固定 pnpm 与 Node 版本，随后配置持久化 pnpm store、检查打包配置、构建安装器、保留构建产物，最后上传制品。

```mermaid
flowchart TD
Dispatch(["手动触发"]) --> Checkout["校验源码引用"]
Checkout --> Tools["固定 pnpm 与 Node 版本"]
Tools --> Store["配置持久化 pnpm store"]
Store --> Install["安装锁定依赖"]
Install --> Validate["校验预设与构建版本"]
Validate --> Check["检查打包配置与工具链"]
Check --> Build["构建安装器"]
Build --> Retain["保留构建产物"]
Retain --> Archive["归档 ZIP 制品"]
Archive --> Upload["上传制品"]
```

**图表来源**
- [.github/workflows/windows-package.yml:64-279](file://.github/workflows/windows-package.yml#L64-L279)

**章节来源**
- [.github/workflows/windows-package.yml:64-279](file://.github/workflows/windows-package.yml#L64-L279)

### 发布与制品上传流程

dsh 发布序列先校验依赖布局和版本，再构建官方产物，然后打包 npm tarball、vendored framework 和 Landlock entry，最后进行打包后安装验证并上传制品。

```mermaid
flowchart TD
Trigger(["PR 或 master 推送"]) --> Layout["校验依赖布局"]
Layout --> Official["构建官方产物"]
Official --> PackNpm["打包 npm tarball"]
PackNpm --> PackVendor["打包 vendored framework"]
PackVendor --> PackLandlock["打包 Landlock entry"]
PackLandlock --> VerifyInstall["打包后安装验证"]
VerifyInstall --> Upload["上传制品"]
```

**图表来源**
- [.github/workflows/release.yml:29-191](file://.github/workflows/release.yml#L29-L191)

**章节来源**
- [.github/workflows/release.yml:29-191](file://.github/workflows/release.yml#L29-L191)

## 依赖关系分析

各工作流之间的依赖关系如下：

| 上游 | 下游 | 依赖原因 |
|---|---|---|
| `windows-publisher` | `windows-build` | 构建前确保桌面发布者可加载 |
| `windows-build` | `windows-checks-passed` | 阻塞构建结果参与分支保护 |
| `windows-native-tests` | `windows-checks-passed` | 原生测试结果参与分支保护 |
| `node-24-build` | `node-24-consumers` | 消费者作业复用构建产物 |
| `node-24-coverage` | `node-24-coverage-report` | 合并覆盖率分片 |
| `node-24-bench` | `node-24-bench-report` | 渲染缩放后的基准报告 |
| `package` | `upload-artifact` | 上传已保留的安装包 |

```mermaid
graph LR
Publisher["windows-publisher"] --> Build["windows-build"]
Build --> Checks["windows-checks-passed"]
Native["windows-native-tests"] --> Checks
BuildLinux["node-24-build"] --> Consumers["node-24-consumers"]
Coverage["node-24-coverage"] --> Report["node-24-coverage-report"]
Bench["node-24-bench"] --> BenchReport["node-24-bench-report"]
Package["package"] --> Upload["upload-artifact"]
```

**图表来源**
- [.github/workflows/ci-windows.yml:26-323](file://.github/workflows/ci-windows.yml#L26-L323)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/windows-package.yml:64-279](file://.github/workflows/windows-package.yml#L64-L279)

**章节来源**
- [.github/workflows/ci-windows.yml:26-323](file://.github/workflows/ci-windows.yml#L26-L323)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/windows-package.yml:64-279](file://.github/workflows/windows-package.yml#L64-L279)

## 性能与缓存策略

### 矩阵构建与并行执行

- Linux/macOS 主 CI 使用作业级矩阵和分片变量，例如覆盖率分片、基准阶段和 shard 编号。
- Windows CI 不使用传统 matrix，而是用独立作业表达不同资源需求：构建和覆盖率使用更高 CPU 容量，原生测试使用较低 CPU 容量。
- 工作流通过 `concurrency.group` 和 `cancel-in-progress` 取消陈旧拉取请求运行，避免重复构建。
- 环境变量如 `DSH_GATE_CONCURRENCY`、`DSH_COVERAGE_MAX_WORKERS`、`DSH_COVERAGE_PARTITIONS`、`DSH_PUBLINT_CONCURRENCY`、`DSH_SNAPSHOT_MAX_CONCURRENCY` 控制脚本内部并发。
- 失败快速终止通过 `DSH_GATE_FAIL_FAST` 缩短红跑时间，避免继续消耗运行器。

**章节来源**
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/ci-windows.yml:1-323](file://.github/workflows/ci-windows.yml#L1-L323)

### npm 包缓存

- 工作流通过 `pnpm/action-setup` 固定 pnpm 版本，并通过 `actions/setup-node` 固定 Node 版本。
- pnpm store 路径通过 `PNPM_CONFIG_STORE_DIR` 设置，并使用 `actions/cache/restore` 和 `actions/cache/save` 恢复远程缓存。
- 缓存键包含操作系统、Node 版本、pnpm 和 `pnpm-lock.yaml` 哈希，保证锁文件变更时重建缓存。
- Windows 打包工作流额外支持 `PACKAGE_CACHE_NAMESPACE`，允许为冷缓存测试创建隔离命名空间。

**章节来源**
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [.github/workflows/windows-package.yml:141-170](file://.github/workflows/windows-package.yml#L141-L170)
- [.github/workflows/windows-package.yml:248-263](file://.github/workflows/windows-package.yml#L248-L263)

### 构建缓存

- Linux 主 CI 将构建产物打包为 zstd 压缩的 tar 文件，并通过 `actions/upload-artifact` 和 `actions/download-artifact` 在作业间传递。
- 消费者作业在下载构建产物后再运行测试，避免重复构建。
- 覆盖率时长历史 `.coverage-times.json` 被缓存，以便后续运行根据实测时长加权分区，而不是退化为按文件数量切分。
- bubblewrap 二进制通过 `~/.cache/dsh-ci/bubblewrap` 缓存，仅在未命中时重新下载和保存。

**章节来源**
- [.github/workflows/ci.yml:197-267](file://.github/workflows/ci.yml#L197-L267)
- [.github/workflows/ci.yml:664-701](file://.github/workflows/ci.yml#L664-L701)
- [.github/workflows/ci-windows.yml:193-240](file://.github/workflows/ci-windows.yml#L193-L240)

### 下载缓存

- 下载缓存主要用于 bubblewrap 等外部二进制，键包含操作系统、架构和准备脚本哈希。
- 保存步骤仅在缓存未命中时执行，避免覆盖已有条目。
- Windows 原生测试通过 `actions/setup-dotnet` 安装 .NET 工具链，并由 pnpm 安装 Node 依赖。

**章节来源**
- [.github/workflows/ci.yml:238-267](file://.github/workflows/ci.yml#L238-L267)
- [.github/workflows/ci-windows.yml:280-299](file://.github/workflows/ci-windows.yml#L280-L299)

## 故障排查指南

### 常见问题定位

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| Windows 构建超时 | 运行器启动慢、ReFS 文件系统、符号链接未启用 | 检查开发者模式注册表项、确认 ReFS 是否使用 `--package-import-method=clone`、查看作业日志 |
| 覆盖率分片不稳定 | 共享主机 CPU 分配波动、测试超时预算不足 | 调整 `DSH_COVERAGE_TEST_TIMEOUT_MS`、查看分片产物和合并报告 |
| 打包失败但安装器未生成 | 源码不包含 CI 适配脚本、版本模式不匹配 | 检查 `source_ref`、`version_mode`、`build_version` 和打包摘要 |
| 制品未上传 | 上游作业失败、保留目录为空、归档脚本报错 | 查看 `retained` 步骤和 `upload-artifact` 日志 |
| 缓存未命中 | 锁文件变化、Node 版本变化、缓存键变化 | 检查 `pnpm-lock.yaml`、Node 版本和缓存 key |

### 日志与工件

- Windows 打包工作流保留 `windows-package-logs-${{ github.run_id }}-${{ github.run_attempt }}`，默认保留 14 天。
- 成功构建的安装包通过 `DESKTOP_ARCHIVE_NAME` 命名并上传，保留 14 天。
- Linux 主 CI 上传构建产物、覆盖率分片、基准结果和缩放报告，保留期从 7 天到 30 天不等。
- 工作流中的 `continue-on-error` 用于观测性检查，避免非阻塞问题阻断合并。

**章节来源**
- [.github/workflows/windows-package.yml:212-221](file://.github/workflows/windows-package.yml#L212-L221)
- [.github/workflows/windows-package.yml:269-279](file://.github/workflows/windows-package.yml#L269-L279)
- [.github/workflows/ci.yml:272-281](file://.github/workflows/ci.yml#L272-L281)
- [.github/workflows/ci.yml:536-546](file://.github/workflows/ci.yml#L536-L546)
- [.github/workflows/ci-windows.yml:147-163](file://.github/workflows/ci-windows.yml#L147-L163)

### 失败恢复机制

- 新推送到同一 ref 的拉取请求会取消旧运行，减少排队和重复成本。
- 工作流级别 `concurrency.cancel-in-progress` 控制是否取消进行中运行。
- 发布类构建明确禁用自动取消，避免破坏发布事务。
- 失败后可单独重跑特定作业，例如覆盖率报告、基准报告或制品上传。
- Windows 检查工作流将覆盖率排除在必需检查之外，使非阻塞结果仍可观察。

**章节来源**
- [.github/workflows/ci.yml:14-23](file://.github/workflows/ci.yml#L14-L23)
- [.github/workflows/ci-windows.yml:20-24](file://.github/workflows/ci-windows.yml#L20-L24)
- [.github/workflows/windows-package.yml:60-63](file://.github/workflows/windows-package.yml#L60-L63)
- [.github/workflows/ci-windows.yml:300-323](file://.github/workflows/ci-windows.yml#L300-L323)

## 结论

DeepSeek Harness 的 Windows CI/CD 流水线通过分离 Linux/macOS 主 CI、Windows 专用 CI 和 Windows 桌面打包工作流，实现了清晰的职责划分。根脚本集中管理构建、测试、检查和发布逻辑，GitHub Actions 负责环境准备、并发控制、缓存、工件和上传。矩阵构建、分片、失败快速终止、构建产物传递和多层缓存共同降低了拉取请求和发布流水线的端到端耗时。对于 Windows 应用，开发者可以手动触发打包工作流，选择源码、预设、签名模式和版本模式，并在制品归档后获得可安装的 ZIP 产物。