# CI Runner 环境配置

<cite>
**本文引用的文件**   
- [ci.yml](file://.github/workflows/ci.yml)
- [macos-package.yml](file://.github/workflows/macos-package.yml)
- [macos-intel-package.yml](file://.github/workflows/macos-intel-package.yml)
- [prepare-macos-ci.mjs](file://apps/desktop/scripts/prepare-macos-ci.mjs)
- [macos-signature-cache.ts](file://apps/desktop/scripts/macos-signature-cache.ts)
- [macos-signing-keychain.mjs](file://apps/desktop/scripts/macos-signing-keychain.mjs)
- [check-macos-deployment-target.py](file://scripts/check-macos-deployment-target.py)
- [macos-runner-service.sh](file://apps/desktop/scripts/macos-runner-service.sh)
- [ci-workflow.spec.ts](file://scripts/ci-workflow.spec.ts)
- [ci-compatible-selfhosted.spec.ts](file://scripts/ci-compatible-selfhosted.spec.ts)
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

## 简介
本文件面向 DeepSeek Harness macOS 自托管 Runner 的环境配置与运维，覆盖硬件要求、Xcode 与 macOS SDK 兼容性、签名缓存策略、证书轮换机制、密钥安全管理、Runner 启动脚本、资源监控与故障恢复、性能优化建议，以及与 GitHub Actions 的集成方式。文档基于仓库中的工作流、打包脚本、签名与安全工具以及兼容性测试规范整理而成，确保读者能够按步骤完成 macOS 自托管 Runner 的部署、运行与维护。

## 项目结构
macOS 打包与 Runner 相关的关键路径如下：
- 工作流定义：
  - .github/workflows/macos-package.yml：Apple Silicon 桌面包构建与归档
  - .github/workflows/macos-intel-package.yml：Intel macOS 桌面包构建与归档
  - .github/workflows/ci.yml：通用 CI 流水线（含 Linux/macOS 失败回退与并发控制）
- 打包与环境校验：
  - apps/desktop/scripts/prepare-macos-ci.mjs：验证 macOS 打包预设、版本模式与敏感信息掩码
  - scripts/check-macos-deployment-target.py：校验可执行文件的最低 macOS 版本与 wheel 标签一致性
- 签名与安全：
  - apps/desktop/scripts/macos-signature-cache.ts：内容寻址的签名缓存与裁剪
  - apps/desktop/scripts/macos-signing-keychain.mjs：临时 keychain 生命周期管理
- Runner 服务：
  - apps/desktop/scripts/macos-runner-service.sh：LaunchAgent 安装、启停与状态查询
- 工作流契约与约束：
  - scripts/ci-workflow.spec.ts：CI 工作流结构与约束断言
  - scripts/ci-compatible-selfhosted.spec.ts：自托管路由与隔离策略断言

```mermaid
graph TB
A["GitHub Actions<br/>工作流触发"] --> B["macos-package.yml<br/>Apple Silicon 打包"]
A --> C["macos-intel-package.yml<br/>Intel 打包"]
B --> D["prepare-macos-ci.mjs<br/>环境校验与版本解析"]
C --> D
D --> E["macos-signing-keychain.mjs<br/>临时 Keychain 管理"]
E --> F["codesign / productbuild"]
F --> G["macos-signature-cache.ts<br/>签名缓存与裁剪"]
D --> H["check-macos-deployment-target.py<br/>部署目标校验"]
I["macos-runner-service.sh<br/>Runner 服务管理"] --> J["LaunchAgent<br/>交互式会话"]
```

**图表来源**
- [macos-package.yml:58-180](file://.github/workflows/macos-package.yml#L58-L180)
- [macos-intel-package.yml:58-183](file://.github/workflows/macos-intel-package.yml#L58-L183)
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)

**章节来源**
- [macos-package.yml:1-245](file://.github/workflows/macos-package.yml#L1-L245)
- [macos-intel-package.yml:1-248](file://.github/workflows/macos-intel-package.yml#L1-L248)
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)

## 核心组件
- macOS 打包工作流
  - Apple Silicon 与 Intel 两条独立流水线，均使用 self-hosted macOS Runner，并支持跳过公证用于内部调试。
  - 通过环境变量控制目标平台、架构、更新通道、压缩等级与公证开关。
- 环境校验与版本解析
  - prepare-macos-ci.mjs 负责校验预设、解析版本号、掩码敏感变量，并向 GitHub 输出产物元数据。
- 签名与公证
  - macos-signing-keychain.mjs 创建临时 keychain、导入证书、设置搜索列表并在完成后清理。
  - macos-signature-cache.ts 提供内容寻址的签名缓存，避免重复签名并限制缓存体积。
- 部署目标校验
  - check-macos-deployment-target.py 读取 Mach-O 二进制的最小 macOS 版本并与 wheel 平台标签对比，防止不兼容发布。
- Runner 服务管理
  - macos-runner-service.sh 以非 root 用户安装 LaunchAgent，生成 plist 模板并通过 svc.sh 注册服务。

**章节来源**
- [macos-package.yml:58-180](file://.github/workflows/macos-package.yml#L58-L180)
- [macos-intel-package.yml:58-183](file://.github/workflows/macos-intel-package.yml#L58-L183)
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)

## 架构总览
下图展示从工作流触发到产物归档的端到端流程，包括环境校验、签名缓存、公证开关与产物保留。

```mermaid
sequenceDiagram
participant GH as "GitHub Actions"
participant WF as "macos-package.yml"
participant PRE as "prepare-macos-ci.mjs"
participant KC as "macos-signing-keychain.mjs"
participant SC as "macos-signature-cache.ts"
participant DEP as "check-macos-deployment-target.py"
participant ART as "归档与上传"
GH->>WF : 触发工作流source_ref/preset/update_channel/version_mode
WF->>PRE : 校验预设与解析版本
PRE-->>WF : 输出 version/artifacts/mode
WF->>KC : 创建临时 keychain 并导入证书
KC-->>WF : 暴露 DSH_DESKTOP_MACOS_SIGNING_PROBE
WF->>SC : 对可执行文件进行签名或复用缓存
SC-->>WF : 返回是否命中缓存
WF->>DEP : 校验最小 macOS 版本与 wheel 标签
DEP-->>WF : 通过或拒绝
WF->>ART : 归档 DMG/ZIP/元数据并上传
```

**图表来源**
- [macos-package.yml:58-180](file://.github/workflows/macos-package.yml#L58-L180)
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)

## 详细组件分析

### macOS 打包工作流（Apple Silicon 与 Intel）
- 输入参数
  - source_ref：源码分支或 tag；production 仅接受 master 或 dsh-v* tag。
  - preset：test 或 production，决定后续发布环境与渠道。
  - update_channel：stable 或 nightly。
  - version_mode：default/follow-dsh/build-number/manual。
  - compression_level：ZIP 压缩等级（3 或 7）。
  - skip_notarization：跳过公证与 stapling（仅限内部调试）。
- 关键步骤
  - 校验源码与适配器支持、Node 与 pnpm 安装、预检打包配置与工具链。
  - 构建并暂存已公证的 Computer Use helper（如适用）。
  - 构建签名安装包，并将完整包保留在 checkout 之外。
  - 归档 DMG、更新 ZIP 与元数据为工件。

```mermaid
flowchart TD
Start(["开始"]) --> Validate["校验源码与适配器支持"]
Validate --> Install["安装 Node 与 pnpm"]
Install --> CheckToolchain["检查打包配置与工具链"]
CheckToolchain --> BuildHelpers{"是否包含 Computer Use？"}
BuildHelpers --> |是| StageHelper["构建并暂存已公证 Helper"]
BuildHelpers --> |否| SkipHelper["跳过"]
StageHelper --> Sign["构建签名安装包"]
SkipHelper --> Sign
Sign --> Retain["保留完整包checkout 外"]
Retain --> Archive["归档 DMG/ZIP/元数据"]
Archive --> End(["结束"])
```

**图表来源**
- [macos-package.yml:58-180](file://.github/workflows/macos-package.yml#L58-L180)
- [macos-intel-package.yml:58-183](file://.github/workflows/macos-intel-package.yml#L58-L183)

**章节来源**
- [macos-package.yml:1-245](file://.github/workflows/macos-package.yml#L1-L245)
- [macos-intel-package.yml:1-248](file://.github/workflows/macos-intel-package.yml#L1-L248)

### 环境校验与版本解析（prepare-macos-ci.mjs）
- 职责
  - 校验 macOS 目标平台、预设、公证开关与版本模式。
  - 加载并验证桌面打包环境变量，掩码敏感字段。
  - 向 GitHub 输出 version/artifacts/mode，并写入步骤摘要。
- 安全要点
  - 对包含 KEY/TOKEN/PASSWORD/SECRET/APPLE_ID 的变量自动掩码。
  - 若跳过公证，会在步骤摘要中明确警告 Gatekeeper 可能阻止下载。

**章节来源**
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)

### 签名缓存策略（macos-signature-cache.ts）
- 设计要点
  - 基于输入文件内容与完整签名策略生成稳定键，实现内容寻址缓存。
  - 原子替换未变更输入，保证并发安全。
  - 维护最近的新条目，超过 1 GiB 预算时裁剪旧条目。
- 复杂度与性能
  - 哈希计算 O(n)（n 为文件大小），目录遍历 O(m)（m 为缓存项数）。
  - 减少重复签名开销，提升打包吞吐。

```mermaid
classDiagram
class MacOSCachedSigner {
+string policy
+sign(path) Promise~void~
+verify(path) void
}
class SignatureCache {
+cachedMacOSSignature(path, cacheRoot, signer) Promise~boolean~
+pruneMacOSSignatureCache(root) void
}
MacOSCachedSigner <.. SignatureCache : "策略与操作"
```

**图表来源**
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)

**章节来源**
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)

### 证书轮换与密钥安全管理（macos-signing-keychain.mjs）
- 生命周期
  - 创建临时 keychain，解锁并导入 p12，设置 codesign/productbuild 授权。
  - 将临时 keychain 插入用户搜索列表首位，执行签名后恢复原列表并删除 keychain。
- 安全要点
  - 不在日志中泄露命令参数与私钥密码。
  - 异常路径下仍保证 keychain 与临时目录清理。
- 轮换建议
  - 定期更换 CSC_LINK 与 CSC_KEY_PASSWORD。
  - 在 CI 变量中单独管理，避免跨仓库共享。

**章节来源**
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)

### 部署目标与 SDK 兼容性（check-macos-deployment-target.py）
- 功能
  - 解析 wheel 平台标签中的最低 macOS 版本。
  - 使用 otool 读取 Mach-O 的二进制最小版本，比较两者一致性。
- 用途
  - 防止构建产物要求高于 wheel 声明的版本，避免分发失败。

**章节来源**
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)

### Runner 启动脚本与服务管理（macos-runner-service.sh）
- 安装流程
  - 以当前登录用户运行，禁止 sudo。
  - 生成 service.plist.template，注入 PATH 与 ACTIONS_RUNNER_SVC 环境变量。
  - 通过 svc.sh 安装 LaunchAgent，要求重启后保持桌面登录。
- 启停与状态
  - start/stop/status/uninstall 统一由 svc.sh 处理。
- 监控建议
  - 查看 stdout.log/stderr.log 获取运行日志。
  - 使用 launchctl print gui/<uid> 检查服务状态。

**章节来源**
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)

### 与 GitHub Actions 的集成与失败回退
- 失败回退
  - ci.yml 通过 DSH_CI_FAILOVER_LINUX 与 DSH_CI_FAILOVER_WINDOWS 切换至 Blacksmith 或自托管池。
  - 自托管池仅对仓库内 PR 启用，dependabot 等外部来源走托管 runner。
- 并发与超时
  - concurrency 组按 workflow+ref 取消过时运行。
  - 各 job 设置 timeout-minutes 与 fail-fast 聚合门控。
- 工作流契约
  - ci-workflow.spec.ts 断言作业数量、依赖关系、覆盖率与基准报告合并逻辑。
  - ci-compatible-selfhosted.spec.ts 断言自托管路由、隔离与缓存策略。

**章节来源**
- [ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [ci-workflow.spec.ts:1-800](file://scripts/ci-workflow.spec.ts#L1-L800)
- [ci-compatible-selfhosted.spec.ts:1-200](file://scripts/ci-compatible-selfhosted.spec.ts#L1-L200)

## 依赖关系分析
- 工作流与脚本
  - macos-package.yml 与 macos-intel-package.yml 依赖 prepare-macos-ci.mjs 进行环境校验。
  - 签名流程依赖 macos-signing-keychain.mjs 与 macos-signature-cache.ts。
  - 产物质量依赖 check-macos-deployment-target.py。
- Runner 服务
  - macos-runner-service.sh 依赖 LaunchAgent 与 svc.sh，需桌面登录会话。

```mermaid
graph LR
WF["工作流"] --> PRE["prepare-macos-ci.mjs"]
PRE --> KC["macos-signing-keychain.mjs"]
KC --> SC["macos-signature-cache.ts"]
PRE --> DEP["check-macos-deployment-target.py"]
SVC["macos-runner-service.sh"] --> LA["LaunchAgent"]
```

**图表来源**
- [macos-package.yml:58-180](file://.github/workflows/macos-package.yml#L58-L180)
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)

## 性能考虑
- 并行与缓存
  - 使用 actions/cache 恢复 pnpm store 与 bubblewrap 归档，减少安装时间。
  - 签名缓存避免重复签名，显著缩短打包耗时。
- 内存与堆大小
  - 覆盖率合并任务显式设置 NODE_OPTIONS 最大堆空间，避免 OOM。
- 浏览器与快照
  - 通过 HTTPS 安装 Playwright 浏览器，避免网络不稳定导致的重试开销。
- 压缩与传输
  - 使用 zstd 高压缩级别减小工件体积，降低上传与下载延迟。

[本节为通用指导，无需列出具体文件来源]

## 故障排查指南
- 公证被跳过
  - 若 PACKAGE_SKIP_NOTARIZATION=true，步骤摘要会提示 Gatekeeper 可能阻止下载；生产发布请勿勾选。
- 证书或 keychain 问题
  - 检查 CSC_LINK 与 CSC_KEY_PASSWORD 是否正确；确认 codesign 与 productbuild 授权。
  - 若进程异常终止，清理临时目录以避免残留 keychain。
- 部署目标不兼容
  - 使用 check-macos-deployment-target.py 检查二进制最小版本与 wheel 标签是否一致。
- Runner 服务无法启动
  - 确保以非 root 用户运行且已桌面登录；检查 stdout.log/stderr.log 与 launchctl 状态。
- 工作流失败回退
  - 检查 DSH_CI_FAILOVER_LINUX/DSH_CI_FAILOVER_WINDOWS 变量；确认自托管池就绪。

**章节来源**
- [prepare-macos-ci.mjs:1-29](file://apps/desktop/scripts/prepare-macos-ci.mjs#L1-L29)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [check-macos-deployment-target.py:1-112](file://scripts/check-macos-deployment-target.py#L1-L112)
- [macos-runner-service.sh:1-62](file://apps/desktop/scripts/macos-runner-service.sh#L1-L62)
- [ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

## 结论
通过上述工作流、脚本与策略，DeepSeek Harness 的 macOS 自托管 Runner 能够在安全、稳定与高性能的前提下完成桌面包的构建、签名、公证与归档。建议在生产环境中严格管理证书与密钥，启用签名缓存与部署目标校验，并结合失败回退与并发控制保障 CI 的可靠性与可扩展性。