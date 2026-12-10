# macOS 平台打包

<cite>
**本文引用的文件**
- [apps/desktop/electron-builder.config.mjs](file://apps/desktop/electron-builder.config.mjs)
- [apps/desktop/electron-builder.config.d.mts](file://apps/desktop/electron-builder.config.d.mts)
- [apps/desktop/scripts/electron-builder-config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [apps/desktop/config/macos-packaging/test.env.example](file://apps/desktop/config/macos-packaging/test.env.example)
- [apps/desktop/config/macos-packaging/macos-signing.env.example](file://apps/desktop/config/macos-packaging/macos-signing.env.example)
- [.github/workflows/macos-package.yml](file://.github/workflows/macos-package.yml)
- [.github/workflows/macos-intel-package.yml](file://.github/workflows/macos-intel-package.yml)
- [scripts/macos-package-workflow.spec.ts](file://scripts/macos-package-workflow.spec.ts)
- [scripts/cua-macos-signing.spec.ts](file://scripts/cua-macos-signing.spec.ts)
- [apps/desktop/packaging/README.md](file://apps/desktop/packaging/README.md)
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
10. [附录](#附录)

## 简介
本文件面向 macOS 平台的桌面应用打包，覆盖从代码签名、证书与钥匙串管理、公证流程，到 DMG 制作、App Store 提交准备、版本管理策略的完整链路。同时说明 Apple Silicon 与 Intel 双架构支持、Rosetta 兼容性处理、签名密钥链自动化、公证代理配置与离线公证处理，并提供构建优化技巧、常见问题排查和性能调优方法。文档中的命令与流程均基于仓库内现有脚本、工作流与配置文件，避免臆造外部实现。

## 项目结构
macOS 打包相关的关键位置如下：
- Electron Builder 配置入口与类型声明位于 apps/desktop 下，实际构建逻辑集中在 scripts/electron-builder-config.mjs。
- macOS 打包工作流位于 .github/workflows，分别提供 Apple Silicon 与 Intel 流水线。
- 本地打包说明、签名与公证细节、压缩与缓存策略在 apps/desktop/packaging/README.md。
- 环境模板与签名模板位于 apps/desktop/config/macos-packaging。

```mermaid
graph TB
subgraph "Electron 构建配置"
A["electron-builder.config.mjs"]
B["electron-builder.config.d.mts"]
C["scripts/electron-builder-config.mjs"]
end
subgraph "CI 工作流"
D[".github/workflows/macos-package.yml"]
E[".github/workflows/macos-intel-package.yml"]
end
subgraph "环境与模板"
F["config/macos-packaging/test.env.example"]
G["config/macos-packaging/macos-signing.env.example"]
end
subgraph "文档与验证"
H["apps/desktop/packaging/README.md"]
I["scripts/macos-package-workflow.spec.ts"]
J["scripts/cua-macos-signing.spec.ts"]
end
A --> C
B --> C
D --> C
E --> C
F --> C
G --> C
H --> C
I --> D
I --> E
J --> C
```

**图示来源**
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [.github/workflows/macos-package.yml:1-245](file://.github/workflows/macos-package.yml#L1-L245)
- [.github/workflows/macos-intel-package.yml:1-248](file://.github/workflows/macos-intel-package.yml#L1-L248)
- [apps/desktop/config/macos-packaging/test.env.example:1-16](file://apps/desktop/config/macos-packaging/test.env.example#L1-L16)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [apps/desktop/packaging/README.md:1-310](file://apps/desktop/packaging/README.md#L1-L310)
- [scripts/macos-package-workflow.spec.ts:1-127](file://scripts/macos-package-workflow.spec.ts#L1-L127)
- [scripts/cua-macos-signing.spec.ts:1-12](file://scripts/cua-macos-signing.spec.ts#L1-L12)

**章节来源**
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [.github/workflows/macos-package.yml:1-245](file://.github/workflows/macos-package.yml#L1-L245)
- [.github/workflows/macos-intel-package.yml:1-248](file://.github/workflows/macos-intel-package.yml#L1-L248)
- [apps/desktop/packaging/README.md:1-310](file://apps/desktop/packaging/README.md#L1-L310)

## 核心组件
- Electron Builder 配置工厂：统一生成跨平台构建参数，并在 macOS 上启用硬运行时、开发者 ID 签名、DMG 签名与可选公证。
- CI 流水线：Apple Silicon 与 Intel 双工作流，分别运行于自托管 runner，包含 Rosetta 检查、预签名 Computer Use helper 编排、并行归档与产物上传。
- 环境与签名模板：test 与 signing 模板分离，强制权限与路径解析规则，确保本地与 CI 一致性。
- 打包文档与校验：README 明确签名、公证、公证代理、缓存、压缩等级、版本策略与诊断记录；spec 校验工作流输入、并发、产物命名与步骤顺序。

关键职责映射：
- 签名与公证：由 electron-builder 配置与 afterSign/artifactBuildCompleted 钩子驱动，结合钥匙串临时化与 notarytool 流程。
- 双架构：arm64 与 x64 通过不同 workflow 与环境变量控制，Intel 流水线在依赖安装前执行 Rosetta 探测。
- 公证代理：通过系统代理切换与恢复，配合 per-user 锁保护，避免并发冲突。
- 版本与渠道：extraMetadata 注入 dshDesktopUpdateChannel 与 buildVersion，update feed 与 DMG 元数据保持一致。

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:50-297](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L297)
- [.github/workflows/macos-package.yml:58-245](file://.github/workflows/macos-package.yml#L58-L245)
- [.github/workflows/macos-intel-package.yml:58-248](file://.github/workflows/macos-intel-package.yml#L58-L248)
- [apps/desktop/config/macos-packaging/test.env.example:1-16](file://apps/desktop/config/macos-packaging/test.env.example#L1-L16)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [apps/desktop/packaging/README.md:181-209](file://apps/desktop/packaging/README.md#L181-L209)
- [scripts/macos-package-workflow.spec.ts:34-127](file://scripts/macos-package-workflow.spec.ts#L34-L127)

## 架构总览
下图展示 macOS 打包从源码检出、环境校验、依赖安装、Computer Use helper 预签名与编排、签名与公证、归档与上传的端到端流程。

```mermaid
sequenceDiagram
participant Dev as "开发者或调度器"
participant CI as "GitHub Actions 工作流"
participant Runner as "自托管 macOS Runner"
participant Builder as "Electron Builder 配置"
participant Signer as "钥匙串/签名工具"
participant Notary as "Apple 公证服务"
participant Artifacts as "制品归档与上传"
Dev->>CI : 触发工作流Apple Silicon / Intel
CI->>Runner : 拉取源码并设置环境变量
Runner->>Builder : 解析目标平台与架构
Builder->>Signer : 创建并解锁临时钥匙串，导入 p12
Builder->>Builder : 组装 App、写入更新配置、生成 DMG/ZIP
Builder->>Notary : 提交公证可选跳过
Notary-->>Builder : 返回公证结果与票据
Builder->>Artifacts : 输出 DMG/ZIP/元数据
Artifacts-->>Dev : 下载产物与日志
```

**图示来源**
- [.github/workflows/macos-package.yml:116-170](file://.github/workflows/macos-package.yml#L116-L170)
- [.github/workflows/macos-intel-package.yml:117-173](file://.github/workflows/macos-intel-package.yml#L117-L173)
- [apps/desktop/scripts/electron-builder-config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)
- [apps/desktop/packaging/README.md:181-209](file://apps/desktop/packaging/README.md#L181-L209)

## 详细组件分析

### Electron Builder 配置与签名公证
- 配置工厂根据目标平台与是否 unsigned/skip-notarization 决定 identity、hardenedRuntime、entitlements、signIgnore、notarize 与 target。
- macOS 非 unsigned 时启用 hardenedRuntime 与开发者 ID 签名；DMG 使用 ULMO 格式并签名；zip 用于自动更新。
- afterSign 钩子验证更新配置与签名；artifactBuildCompleted 对 DMG 执行签名校验或公证流程。
- asarUnpack 保留原生模块、LibreOffice Kit、Computer Use helper 等需要磁盘落地的资源。

```mermaid
flowchart TD
Start(["进入 createElectronBuilderConfig"]) --> CheckEnv["校验 unsigned / skip-notarization 与环境变量"]
CheckEnv --> ResolveTarget["解析目标平台与架构"]
ResolveTarget --> DecideMac{"是否为 macOS 且非 unsigned?"}
DecideMac --> |是| EnableSigning["启用 identity/hardenedRuntime/entitlements/signIgnore/notarize"]
DecideMac --> |否| SkipMac["跳过 macOS 特殊配置"]
EnableSigning --> BuildTargets["生成 dmg/zip 目标"]
SkipMac --> BuildTargets
BuildTargets --> AfterPack["afterPack 写入更新配置并校验运行时"]
AfterPack --> AfterSign["afterSign 校验更新配置与签名"]
AfterSign --> ArtifactHook["artifactBuildCompleted 校验签名或发起公证"]
ArtifactHook --> End(["完成"])
```

**图示来源**
- [apps/desktop/scripts/electron-builder-config.mjs:50-297](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L297)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)
- [apps/desktop/electron-builder.config.d.mts:24-74](file://apps/desktop/electron-builder.config.d.mts#L24-L74)

### CI 流水线与双架构支持
- Apple Silicon 流水线：runs-on 指定 ARM64 自托管 runner，设置 DSH_DESKTOP_TARGET_ARCH=arm64，构建 arm64 包。
- Intel 流水线：runs-on 同样为 ARM64 runner，但在依赖安装前执行 arch -x86_64 /usr/bin/true 以确认 Rosetta 可用，设置 DSH_DESKTOP_TARGET_ARCH=x64。
- 两个工作流共享 concurrency group，禁用 cancel-in-progress，保证一次仅一个活跃构建。
- 产物归档独立 job，按 DMG、update ZIP、metadata ZIP 分别上传，保留 14 天。

```mermaid
flowchart LR
A["Apple Silicon 工作流"] --> B["DSH_DESKTOP_TARGET_ARCH=arm64"]
C["Intel 工作流"] --> D["arch -x86_64 /usr/bin/true"]
D --> E["DSH_DESKTOP_TARGET_ARCH=x64"]
B --> F["构建 arm64 DMG/ZIP"]
E --> G["构建 x64 DMG/ZIP"]
F --> H["归档与上传"]
G --> H
```

**图示来源**
- [.github/workflows/macos-package.yml:58-170](file://.github/workflows/macos-package.yml#L58-L170)
- [.github/workflows/macos-intel-package.yml:58-173](file://.github/workflows/macos-intel-package.yml#L58-L173)

**章节来源**
- [.github/workflows/macos-package.yml:58-245](file://.github/workflows/macos-package.yml#L58-L245)
- [.github/workflows/macos-intel-package.yml:58-248](file://.github/workflows/macos-intel-package.yml#L58-L248)
- [scripts/macos-package-workflow.spec.ts:34-127](file://scripts/macos-package-workflow.spec.ts#L34-L127)

### 代码签名、证书与钥匙串管理
- 签名身份与团队 ID 来自 macos-signing.env.example；CSC_LINK 指向本地 p12，CSC_KEY_PASSWORD 为导出密码。
- 打包流程创建并解锁私有临时钥匙串，显式用于运行时与 App 签名；不依赖登录钥匙串。
- 签名探针在构建前执行，失败即中止；成功则清理临时钥匙串。
- 测试用例在不读取真实钥匙串的前提下验证开发者身份工具的创建、复用与移除。

```mermaid
flowchart TD
S0["开始"] --> S1["读取 macos-signing.env 与 test.env"]
S1 --> S2["校验 Team ID / 身份 / CSC_LINK / API Key"]
S2 --> S3["创建并解锁临时钥匙串"]
S3 --> S4["导入 p12 并授权签名"]
S4 --> S5["执行签名探针"]
S5 --> S6{"探针成功?"}
S6 --> |是| S7["继续构建与签名"]
S6 --> |否| S8["终止并报告错误"]
S7 --> S9["成功后删除临时钥匙串"]
S8 --> End(["结束"])
S9 --> End
```

**图示来源**
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [apps/desktop/config/macos-packaging/test.env.example:1-16](file://apps/desktop/config/macos-packaging/test.env.example#L1-L16)
- [scripts/cua-macos-signing.spec.ts:1-12](file://scripts/cua-macos-signing.spec.ts#L1-L12)
- [apps/desktop/packaging/README.md:181-195](file://apps/desktop/packaging/README.md#L181-L195)

**章节来源**
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [apps/desktop/config/macos-packaging/test.env.example:1-16](file://apps/desktop/config/macos-packaging/test.env.example#L1-L16)
- [scripts/cua-macos-signing.spec.ts:1-12](file://scripts/cua-macos-signing.spec.ts#L1-L12)
- [apps/desktop/packaging/README.md:181-195](file://apps/desktop/packaging/README.md#L181-L195)

### 公证流程与代理配置
- 默认开启公证；可通过 skip_notarization 跳过公证与 stapling，但保留签名与 DMG 校验。
- 公证使用 notarytool，upload 采用 submit --no-wait，等待阶段包含轮询与 Apple 处理时间。
- 公证代理通过临时修改系统 HTTP/HTTPS 代理，完成后恢复原设置；per-user POSIX 锁防止并发冲突。
- 若代理恢复失败，需停止残留进程并执行恢复命令。

```mermaid
sequenceDiagram
participant Pack as "打包流程"
participant Proxy as "系统代理"
participant Notary as "Apple 公证服务"
Pack->>Proxy : 保存当前代理设置
Pack->>Proxy : 启用临时代理
Pack->>Notary : 提交公证submit --no-wait
Notary-->>Pack : 返回提交结果
Pack->>Notary : 等待公证完成轮询
Notary-->>Pack : 返回状态与票据
Pack->>Proxy : 恢复原始代理设置
Note over Pack,Proxy : 失败时执行恢复命令并清理残留进程
```

**图示来源**
- [apps/desktop/packaging/README.md:195-209](file://apps/desktop/packaging/README.md#L195-L209)
- [.github/workflows/macos-package.yml:45-49](file://.github/workflows/macos-package.yml#L45-L49)
- [.github/workflows/macos-intel-package.yml:45-49](file://.github/workflows/macos-intel-package.yml#L45-L49)

**章节来源**
- [apps/desktop/packaging/README.md:195-209](file://apps/desktop/packaging/README.md#L195-L209)
- [.github/workflows/macos-package.yml:45-49](file://.github/workflows/macos-package.yml#L45-L49)
- [.github/workflows/macos-intel-package.yml:45-49](file://.github/workflows/macos-intel-package.yml#L45-L49)

### DMG 制作与产物命名
- DMG 使用 ULMO 压缩格式，签名与非签名模式分别输出到对应 artifacts 目录。
- 产物命名包含版本、模式、run_id 与 attempt，便于追溯；DMG、update ZIP、metadata ZIP 分别上传。
- 跳过公证的产物带有 unnotarized 标记，仅供内部调试，不得发布或用于自动更新。

```mermaid
flowchart TD
P0["构建完成"] --> P1{"是否跳过公证?"}
P1 --> |是| P2["输出 unnotarized 产物"]
P1 --> |否| P3["公证后输出正常产物"]
P2 --> P4["归档 DMG/update ZIP/metadata ZIP"]
P3 --> P4
P4 --> P5["上传至制品库14 天保留"]
```

**图示来源**
- [apps/desktop/scripts/electron-builder-config.mjs:194-198](file://apps/desktop/scripts/electron-builder-config.mjs#L194-L198)
- [.github/workflows/macos-package.yml:215-245](file://.github/workflows/macos-package.yml#L215-L245)
- [.github/workflows/macos-intel-package.yml:218-248](file://.github/workflows/macos-intel-package.yml#L218-L248)
- [apps/desktop/packaging/README.md:130-141](file://apps/desktop/packaging/README.md#L130-L141)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:194-198](file://apps/desktop/scripts/electron-builder-config.mjs#L194-L198)
- [.github/workflows/macos-package.yml:215-245](file://.github/workflows/macos-package.yml#L215-L245)
- [.github/workflows/macos-intel-package.yml:218-248](file://.github/workflows/macos-intel-package.yml#L218-L248)
- [apps/desktop/packaging/README.md:130-141](file://apps/desktop/packaging/README.md#L130-L141)

### App Store 提交准备与版本管理
- 版本策略：生产使用产品版本，测试追加日期与序号；build-number 模式附加 UTC 日期、run 号与 attempt。
- extraMetadata 注入 dshDesktopUpdateChannel、dshBuildCommit/dshBuildDirty 与可选 version，确保更新通道与可追溯性。
- 更新通道与下载源通过 update feed 与 publish 配置注入，DMG 与 ZIP 元数据保持一致。
- App Store 提交不在本仓库直接实现；如需上架，应遵循 Apple 开发者规范，将已签名的 App 与必要元数据提交至 App Store Connect。

```mermaid
flowchart TD
V0["选择版本模式"] --> V1{"production / test / build-number / manual"}
V1 --> |production| V2["使用产品版本"]
V1 --> |test| V3["追加日期与序号"]
V1 --> |build-number| V4["追加日期.run.attempt"]
V1 --> |manual| V5["手填完整版本"]
V2 --> V6["写入 extraMetadata 与更新通道"]
V3 --> V6
V4 --> V6
V5 --> V6
V6 --> V7["生成 DMG/ZIP 与元数据"]
```

**图示来源**
- [apps/desktop/scripts/electron-builder-config.mjs:107-123](file://apps/desktop/scripts/electron-builder-config.mjs#L107-L123)
- [apps/desktop/packaging/README.md:39-67](file://apps/desktop/packaging/README.md#L39-L67)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:107-123](file://apps/desktop/scripts/electron-builder-config.mjs#L107-L123)
- [apps/desktop/packaging/README.md:39-67](file://apps/desktop/packaging/README.md#L39-L67)

### Apple Silicon 与 Intel 双架构及 Rosetta 兼容
- Apple Silicon：DSH_DESKTOP_TARGET_ARCH=arm64，无需 Rosetta。
- Intel：DSH_DESKTOP_TARGET_ARCH=x64，流水线在执行依赖安装前调用 arch -x86_64 /usr/bin/true 检测 Rosetta。
- 双架构产物分别归档与上传，命名中包含 arch 字段，便于区分。

```mermaid
flowchart LR
R0["选择架构"] --> R1{"arm64 / x64"}
R1 --> |arm64| R2["设置 DSH_DESKTOP_TARGET_ARCH=arm64"]
R1 --> |x64| R3["执行 arch -x86_64 /usr/bin/true"]
R3 --> R4["设置 DSH_DESKTOP_TARGET_ARCH=x64"]
R2 --> R5["构建并归档产物"]
R4 --> R5
```

**图示来源**
- [.github/workflows/macos-package.yml:72-76](file://.github/workflows/macos-package.yml#L72-L76)
- [.github/workflows/macos-intel-package.yml:72-76](file://.github/workflows/macos-intel-package.yml#L72-L76)
- [.github/workflows/macos-intel-package.yml:123-125](file://.github/workflows/macos-intel-package.yml#L123-L125)

**章节来源**
- [.github/workflows/macos-package.yml:72-76](file://.github/workflows/macos-package.yml#L72-L76)
- [.github/workflows/macos-intel-package.yml:72-76](file://.github/workflows/macos-intel-package.yml#L72-L76)
- [.github/workflows/macos-intel-package.yml:123-125](file://.github/workflows/macos-intel-package.yml#L123-L125)

### 签名密钥链自动化与公证代理
- 密钥链自动化：构建前创建并解锁私有临时钥匙串，导入 p12，授权签名，探针成功后删除；CI 中证书与 .env.macos 由秘密存储写入并限制访问。
- 公证代理：打包期间临时启用系统代理，完成后恢复；per-user 锁防止并发冲突；失败时执行恢复命令并清理残留进程。

```mermaid
flowchart TD
K0["开始"] --> K1["创建临时钥匙串"]
K1 --> K2["导入 p12 并授权"]
K2 --> K3["执行签名探针"]
K3 --> K4{"探针成功?"}
K4 --> |是| K5["继续构建"]
K4 --> |否| K6["终止并清理"]
K5 --> K7["成功后删除钥匙串"]
K6 --> End(["结束"])
K7 --> End
```

**图示来源**
- [apps/desktop/packaging/README.md:181-195](file://apps/desktop/packaging/README.md#L181-L195)
- [apps/desktop/packaging/README.md:195-209](file://apps/desktop/packaging/README.md#L195-L209)

**章节来源**
- [apps/desktop/packaging/README.md:181-209](file://apps/desktop/packaging/README.md#L181-L209)

### 离线公证处理
- 跳过公证选项 skip_notarization 允许仅签名与 DMG 校验，适用于内部调试；产物带 unnotarized 标记，禁止发布或用于自动更新。
- 公证代理配置为空时，沿用继承的网络设置；显式代理会替换子进程代理变量并绕过本地主机。

```mermaid
flowchart TD
O0["是否跳过公证?"] --> |是| O1["仅签名与 DMG 校验"]
O0 --> |否| O2["执行公证与 stapling"]
O1 --> O3["输出 unnotarized 产物"]
O2 --> O4["输出正常产物"]
```

**图示来源**
- [apps/desktop/packaging/README.md:138-141](file://apps/desktop/packaging/README.md#L138-L141)
- [apps/desktop/packaging/README.md:197-209](file://apps/desktop/packaging/README.md#L197-L209)

**章节来源**
- [apps/desktop/packaging/README.md:138-141](file://apps/desktop/packaging/README.md#L138-L141)
- [apps/desktop/packaging/README.md:197-209](file://apps/desktop/packaging/README.md#L197-L209)

### 构建优化技巧
- 压缩等级：PACKAGE_MACOS_ZIP_COMPRESSION_LEVEL 影响最终更新 ZIP 与自动更新下载，不影响 DMG；默认 3 更快，7 更强。
- 并发：DSH_DESKTOP_MACOS_PACK_CONCURRENCY 控制第一方与 vendor 工作区 tarball 的 worker 数。
- 缓存：DSH_DESKTOP_PACKAGE_CACHE_DIR 共享 downloads 与 pnpm-store；签名缓存 DSH_DESKTOP_MACOS_SIGNATURE_CACHE_DIR 可外置，受 1GiB 预算与严格校验约束。
- 网络：DSH_DESKTOP_MACOS_DOWNLOAD_PROXY 与 DSH_DESKTOP_MACOS_NOTARIZATION_PROXY 独立配置，前者替换子进程代理，后者临时修改系统代理。

**章节来源**
- [apps/desktop/packaging/README.md:197-209](file://apps/desktop/packaging/README.md#L197-L209)
- [apps/desktop/packaging/README.md:281-297](file://apps/desktop/packaging/README.md#L281-L297)

### 常见问题排查
- 签名失败：检查 Team ID、身份、CSC_LINK 与 CSC_KEY_PASSWORD；确认临时钥匙串已解锁且探针成功。
- 公证失败：查看 notarytool 提交与等待阶段的日志；确认代理恢复成功；必要时执行恢复命令并清理残留进程。
- Rosetta 不可用：Intel 流水线在依赖安装前执行 arch -x86_64 /usr/bin/true，失败需修复 Rosetta 或更换 runner。
- 产物缺失：确认归档 job 成功；DMG/update ZIP/metadata ZIP 分别上传，失败不会跳过其他上传。
- 版本不一致：核对 extraMetadata 中的 dshDesktopUpdateChannel 与 buildVersion；确保 update feed 与 DMG 元数据一致。

**章节来源**
- [apps/desktop/packaging/README.md:181-209](file://apps/desktop/packaging/README.md#L181-L209)
- [.github/workflows/macos-package.yml:171-181](file://.github/workflows/macos-package.yml#L171-L181)
- [.github/workflows/macos-intel-package.yml:174-183](file://.github/workflows/macos-intel-package.yml#L174-L183)

## 依赖关系分析
- Electron Builder 配置工厂依赖桌面发布环境、签名环境、公证环境、更新通道与构建路径解析。
- CI 工作流依赖 Node 24、pnpm、Git、Xcode 与 macOS SDK；Intel 流水线额外依赖 Rosetta。
- 环境与模板分离：test.env 与 macos-signing.env 分别承载构建与签名配置，路径相对解析与权限要求严格。

```mermaid
graph TB
CFG["electron-builder-config.mjs"] --> ENV["desktop-release-environment.mjs"]
CFG --> SIGN["macos-signing.env.example"]
CFG --> TEST["test.env.example"]
CFG --> UPDATE["macos-app-update-config.mjs"]
CFG --> PATHS["desktop-build-paths.mjs"]
CI[".github/workflows/*.yml"] --> RUNNER["自托管 macOS Runner"]
CI --> NODE["Node 24 / pnpm / Git"]
CI --> XCODE["Xcode / macOS SDK"]
CI --> ROSSETA["Rosetta (Intel)"]
```

**图示来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-41](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L41)
- [.github/workflows/macos-package.yml:110-127](file://.github/workflows/macos-package.yml#L110-L127)
- [.github/workflows/macos-intel-package.yml:111-130](file://.github/workflows/macos-intel-package.yml#L111-L130)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-41](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L41)
- [.github/workflows/macos-package.yml:110-127](file://.github/workflows/macos-package.yml#L110-L127)
- [.github/workflows/macos-intel-package.yml:111-130](file://.github/workflows/macos-intel-package.yml#L111-L130)

## 性能考虑
- 压缩等级：ZIP 压缩等级 3 优先，降低构建时间；仅在需要更小的下载体积时切换到 7。
- 并发：合理设置 DSH_DESKTOP_MACOS_PACK_CONCURRENCY，避免过高导致 I/O 瓶颈。
- 缓存：充分利用 DSH_DESKTOP_PACKAGE_CACHE_DIR 与签名缓存，减少重复下载与签名耗时；注意缓存目录权限与链接校验。
- 网络：使用下载代理提升依赖与资产下载速度；公证代理仅在公证阶段生效，避免影响其他工具。

[本节为通用指导，不直接分析具体文件]

## 故障排除指南
- 签名问题：确认 Developer ID Application 身份与私钥匹配；CSC_LINK 为本地 p12；CSC_KEY_PASSWORD 正确；临时钥匙串已解锁。
- 公证问题：检查 notarytool 提交与等待日志；确认代理恢复；必要时执行恢复命令并清理残留进程。
- Rosetta 问题：Intel 流水线在依赖安装前执行 arch -x86_64 /usr/bin/true；失败需修复 Rosetta 或更换 runner。
- 产物问题：确认归档 job 成功；DMG/update ZIP/metadata ZIP 分别上传；失败不会跳过其他上传。
- 版本与通道：核对 extraMetadata 中的 dshDesktopUpdateChannel 与 buildVersion；确保 update feed 与 DMG 元数据一致。

**章节来源**
- [apps/desktop/packaging/README.md:181-209](file://apps/desktop/packaging/README.md#L181-L209)
- [.github/workflows/macos-package.yml:171-181](file://.github/workflows/macos-package.yml#L171-L181)
- [.github/workflows/macos-intel-package.yml:174-183](file://.github/workflows/macos-intel-package.yml#L174-L183)

## 结论
本仓库的 macOS 打包体系以 Electron Builder 配置为核心，结合 CI 流水线与环境模板，实现了稳定的签名、公证、双架构支持与产物归档。通过严格的钥匙串自动化、公证代理管理与缓存策略，既保证了安全性，也兼顾了构建效率。版本与更新通道通过 extraMetadata 与 update feed 保持一致，便于追踪与回滚。对于 App Store 提交，建议遵循 Apple 开发者规范，将已签名的应用与必要元数据提交至 App Store Connect。

[本节为总结，不直接分析具体文件]

## 附录
- 本地无签名 DMG：使用 unsigned 命令快速产出 DMG，适合本地测试。
- 目录构建：使用 :dir 命令生成可运行应用目录，便于调试与 smoke 检查。
- 官方包本地注册表：启动 loopback registry 以便本地测试 Official 插件与依赖。

**章节来源**
- [apps/desktop/packaging/README.md:168-180](file://apps/desktop/packaging/README.md#L168-L180)
- [apps/desktop/packaging/README.md:212-246](file://apps/desktop/packaging/README.md#L212-L246)