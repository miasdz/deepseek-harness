# DMG 与 ZIP 包构建

<cite>
**本文引用的文件**
- [apps/desktop/package.json](file://apps/desktop/package.json)
- [apps/desktop/electron-builder.config.mjs](file://apps/desktop/electron-builder.config.mjs)
- [apps/desktop/electron-builder.config.d.mts](file://apps/desktop/electron-builder.config.d.mts)
- [apps/desktop/scripts/electron-builder-config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [apps/desktop/scripts/package-target.ts](file://apps/desktop/scripts/package-target.ts)
- [apps/desktop/scripts/package-macos.ts](file://apps/desktop/scripts/package-macos.ts)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)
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
本文件面向 DeepSeek Harness macOS 的 DMG 与 ZIP 安装包构建，聚焦以下目标：
- 说明 electron-builder 配置选项、LZMA 压缩设置与 Universal Binary 生成策略。
- 解释双架构（arm64/x64）并行构建流程与产物管理。
- 描述 DMG 界面定制、图标设置与安装引导相关配置。
- 给出 ZIP 包结构优化与更新元数据生成要点。
- 提供构建过程中的错误处理与日志调试方法。

## 项目结构
桌面端打包入口位于 apps/desktop 目录，通过脚本统一编排 Electron、dsh runtime、原生扩展与平台特定资源，最终调用 electron-builder 产出 DMG/ZIP 等制品。

```mermaid
graph TB
A["package.json<br/>脚本入口"] --> B["scripts/package-target.ts<br/>目标解析与环境准备"]
B --> C["electron-builder.config.mjs<br/>导出工厂函数"]
C --> D["scripts/electron-builder-config.mjs<br/>构建配置生成"]
D --> E["macOS 签名/公证/DMG/ZIP 产物"]
D --> F["Windows/Linux 产物"]
B --> G["scripts/package-macos.ts<br/>macOS 额外产物处理"]
B --> H["scripts/macos-package-settings.mjs<br/>压缩与并发设置"]
```

**图表来源**
- [apps/desktop/package.json:1-109](file://apps/desktop/package.json#L1-L109)
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/package-macos.ts](file://apps/desktop/scripts/package-macos.ts)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)

**章节来源**
- [apps/desktop/package.json:1-109](file://apps/desktop/package.json#L1-L109)

## 核心组件
- 打包目标调度器：负责解析目标、校验环境、组装 electron-builder 参数、协调签名与公证、生成发布记录。
- electron-builder 配置工厂：根据运行环境与目标平台生成完整配置，包括应用标识、协议、文件清单、asar 解包、extraResources、mac/win/linux 平台字段、NSIS 安装器、更新通道与发布源。
- macOS 产物后处理：对已签名应用进行 DMG/ZIP 构建、公证或跳过公证时的签名校验，并输出 DMG 路径。
- macOS 打包设置：控制打包并发与 ZIP 压缩级别，影响构建速度与产物体积。

关键职责映射：
- 目标选择与约束：仅支持 mac-arm64、mac-x64、win-x64、linux-x64；macOS 双架构需分别在对应主机上执行。
- 环境变量驱动：DSH_DESKTOP_TARGET_PLATFORM、DSH_DESKTOP_TARGET_ARCH、DSH_DESKTOP_UNSIGNED、DSH_DESKTOP_MACOS_SKIP_NOTARIZATION 等。
- 产物命名与输出：artifactName 包含版本、操作系统与架构；输出目录由 buildPaths 与 output 决定。
- 更新元数据：非 Linux 且非 unsigned 时写入更新通道与公共 URL；macOS 应用内写更新配置。

**章节来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

## 架构总览
下图展示从命令行到 electron-builder 再到 macOS 产物签核与公证的整体流程。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Pkg as "package-target.ts"
participant EB as "electron-builder.config.mjs"
participant CFG as "electron-builder-config.mjs"
participant MAC as "package-macos.ts"
participant OUT as "DMG/ZIP 产物"
Dev->>Pkg : 执行 pnpm package : mac : arm64 / package : mac : x64
Pkg->>Pkg : 解析目标/环境/签名模式
Pkg->>EB : 传入 DSH_DESKTOP_* 环境变量
EB->>CFG : 调用 createElectronBuilderConfig()
CFG-->>EB : 返回完整配置mac/dmg/nsis/publish 等
Pkg->>EB : 调用 electron-builder --config ...
EB-->>MAC : afterSign/artifactBuildCompleted 钩子
MAC-->>OUT : 生成 DMG/ZIP 并公证或校验签名
Pkg-->>Dev : 打印 DMG 路径与构建记录
```

**图表来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/package-macos.ts](file://apps/desktop/scripts/package-macos.ts)

## 详细组件分析

### electron-builder 配置与 DMG/ZIP 选项
- 应用标识与协议：appId、protocols 注册 dsh 协议。
- 产品名与版权：productName、copyright。
- 产物命名：artifactName 使用 ${version}、${os}、${arch} 与可选后缀区分 unsigned。
- 输出目录：directories.output 指向构建输出根。
- 资源与 ASAR：files 与 asarUnpack 控制打包内容；extraResources 注入运行时与图标。
- macOS 平台：
  - icon、category、extendInfo（本地化与权限描述）。
  - identity、forceCodeSigning、hardenedRuntime、entitlements、signIgnore。
  - notarize 受 DSH_DESKTOP_MACOS_SKIP_NOTARIZATION 与 unsigned 控制。
  - target 同时产出 dmg 与 zip（unsigned 时仅 dmg）。
- DMG 格式：format 为 ULMO；sign 受 unsigned 控制；writeUpdateInfo 关闭。
- NSIS 安装器：oneClick=false、installerLanguages 来自本地化、differentialPackage=true。
- 更新与发布：publish 在非 Linux 且非 unsigned 时启用 generic provider，channel/publicUrl 来自环境。

```mermaid
flowchart TD
Start(["开始"]) --> Env["读取 DSH_DESKTOP_* 环境变量"]
Env --> Mode{"是否 unsigned 或 Linux?"}
Mode --> |是| NoPub["禁用自动发布"]
Mode --> |否| Pub["启用 generic 发布源"]
NoPub --> MacCfg["生成 macOS 配置<br/>icon/extendInfo/entitlements/notarize/target"]
Pub --> MacCfg
MacCfg --> Dmg["DMG: format=ULMO, sign=(!unsigned), writeUpdateInfo=false"]
Dmg --> Zip["ZIP: 与 DMG 同批次产出"]
Zip --> End(["结束"])
```

**图表来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

### 双架构并行构建与产物管理
- 目标定义：mac-arm64 与 mac-x64 分别对应 darwin/arm64 与 darwin/x64，并通过 builderPlatform/builderArch 传递给 electron-builder。
- 并行度：macOS 的 packConcurrency 来自 macOS 打包设置；Windows 默认 1。
- 产物命名：deepseek-harness-${version}-${os}-${arch}${suffix}.${ext}，其中 suffix 用于 unsigned 区分。
- 输出路径：desktopArtifactOutput 与 desktopTargetBuildPaths 决定 artifacts 目录；macOS 在成功后打印 DMG 绝对路径。
- 签名与公证：
  - unsigned=false 时进入签名链，notarize 由配置与 skipNotarization 控制。
  - artifactBuildCompleted 中针对 DMG 触发公证或签名校验。
- 更新记录：非 Linux 且非 unsigned 时写入 release record，包含 target/version/channel/publicUrl 及 commit 信息。

```mermaid
flowchart TD
A["选择目标 mac-arm64 / mac-x64"] --> B["解析 host 平台与架构约束"]
B --> C["组装 electron-builder 参数<br/>--mac --arm64/--x64 --publish never"]
C --> D["执行构建与打包"]
D --> E{"是否 signed 且未跳过公证?"}
E --> |是| F["afterSign 验证签名<br/>artifactBuildCompleted 公证 DMG"]
E --> |否| G["跳过公证或仅校验签名"]
F --> H["输出 DMG/ZIP 并记录产物路径"]
G --> H
H --> I["写入 release record非 Linux 且非 unsigned"]
```

**图表来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)

**章节来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)

### LZMA 压缩与 ZIP 结构优化
- Windows 压缩包：ELECTRON_BUILDER_COMPRESSION_LEVEL 由 Windows 打包设置决定，默认快速压缩，可通过环境变量覆盖。
- macOS ZIP：zipCompressionLevel 来自 macOS 打包设置，并在构建 ZIP 时注入 ELECTRON_BUILDER_COMPRESSION_LEVEL。
- DMG 格式：ULMO 提供高压缩比；writeUpdateInfo 关闭以避免重复写入更新信息。
- ZIP 包结构优化：
  - files 与 asarUnpack 精确控制打包内容，避免不必要的 map/tsbuildinfo。
  - extraResources 将 runtime 与图标等资源放入 app.asar.unpacked/runtime。
  - Office 套件目录按需加入 asarUnpack 以保留可执行与动态库。

```mermaid
flowchart TD
S(["开始"]) --> W["Windows: 读取 compressionLevel<br/>设置 ELECTRON_BUILDER_COMPRESSION_LEVEL"]
S --> M["macOS: 读取 zipCompressionLevel<br/>构建 ZIP 时注入压缩级别"]
W --> U["DMG: format=ULMO"]
M --> U
U --> O["优化 files/asarUnpack/extraResources"]
O --> E(["结束"])
```

**图表来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)

**章节来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)

### Universal Binary 生成策略
- 当前实现按目标分别构建 arm64 与 x64，不直接生成单一 Universal Binary。
- 若需 Universal Binary，应在同一主机上分别构建两个架构，再使用 Apple 工具合并；本项目通过双架构并行流水线对外提供两份独立 DMG/ZIP。
- 相关约束：mac-arm64 要求 Apple Silicon 主机；mac-x64 可在 Intel Mac 或 Apple Silicon + Rosetta 上构建。

[本节为概念性说明，不直接分析具体源码文件]

### DMG 界面定制、图标与安装引导
- macOS 图标：mac.icon 指定应用图标；extendInfo 声明本地化与麦克风权限描述。
- DMG 界面：通过 electron-builder 的 dmg 字段控制格式与签名；如需自定义 DMG 窗口布局与背景，可在 DMG 构建阶段注入自定义模板（本项目未在此处硬编码）。
- 安装引导：Windows NSIS 安装器通过 include 引入自定义脚本，oneClick=false 提供向导式安装；macOS 无 NSIS，安装体验由系统 Finder 与 DMG 挂载行为决定。

```mermaid
classDiagram
class ElectronBuilderConfig {
+appId
+productName
+artifactName
+directories.output
+files
+asarUnpack
+extraResources
+mac
+dmg
+nsis
+publish
}
class MacOSSettings {
+packConcurrency
+zipCompressionLevel
}
ElectronBuilderConfig --> MacOSSettings : "读取压缩与并发"
```

**图表来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)

### 更新元数据生成
- 非 Linux 且非 unsigned 时，publish 启用 generic provider，channel 与 publicUrl 来自环境。
- macOS 应用内更新配置在 afterPack/afterSign 阶段写入，供 electron-updater 读取。
- release record 包含 target、version、environment、channel、publicUrl 以及 commit 信息，便于上传与回滚。

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)

## 依赖关系分析
- package.json 暴露 package:* 脚本，统一调用 scripts/package-target.ts。
- package-target.ts 依赖：
  - desktop-build-paths、desktop-release-environment、macos-package-settings、windows-package-settings。
  - windows-signing-stage、macos-signing-keychain、notarize-macos、macos-notarization-proxy。
  - packaging-run、packaging-step、packaging-error-details。
- electron-builder.config.mjs 导出工厂函数，实际配置由 scripts/electron-builder-config.mjs 生成。
- macOS 产物后处理由 scripts/package-macos.ts 完成，配合 notary 与签名校验。

```mermaid
graph LR
P["package.json"] --> T["scripts/package-target.ts"]
T --> EBC["electron-builder.config.mjs"]
EBC --> CFG["scripts/electron-builder-config.mjs"]
T --> MAC["scripts/package-macos.ts"]
T --> MPS["scripts/macos-package-settings.mjs"]
```

**图表来源**
- [apps/desktop/package.json:1-109](file://apps/desktop/package.json#L1-L109)
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/package-macos.ts](file://apps/desktop/scripts/package-macos.ts)
- [apps/desktop/scripts/macos-package-settings.mjs](file://apps/desktop/scripts/macos-package-settings.mjs)

**章节来源**
- [apps/desktop/package.json:1-109](file://apps/desktop/package.json#L1-L109)
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)

## 性能考虑
- 压缩级别：Windows 默认快速压缩，可通过 ELECTRON_BUILDER_COMPRESSION_LEVEL 调整；macOS ZIP 使用 zipCompressionLevel。
- 并发打包：macOS 的 packConcurrency 提升多包并行度；Windows 默认单任务。
- ASAR 与解包：合理设置 asarUnpack 减少无效打包项，缩短构建时间。
- 公证与签名：公证耗时较长，开发调试可使用 skipNotarization 或 unsigned 模式加速迭代。

[本节为通用指导，不直接分析具体源码文件]

## 故障排查指南
- 常见错误：
  - 目标不支持或主机不匹配：如 win-x64 需要 Windows x64 主机；mac-arm64 需要 Apple Silicon。
  - 环境变量非法：DSH_DESKTOP_UNSIGNED 与 DSH_DESKTOP_MACOS_SKIP_NOTARIZATION 必须为 0 或 1。
  - 签名与公证：unsigned=false 时需要有效签名身份；skipNotarization 仅适用于已签名 macOS 构建。
- 日志与调试：
  - 构建记录：每个构建会在 .desktop-build/packaging-runs 下生成事件日志 events.jsonl。
  - 失败详情：stderr 输出 packagingErrorDetails，并提示查看 events.jsonl。
  - 产物路径：macOS 成功构建后打印 DMG 绝对路径，便于定位问题。
- 建议步骤：
  - 先执行 check 模式验证环境与工具链。
  - 使用 unsigned 或 dir 模式快速验证产物结构。
  - 逐步开启签名与公证，观察 afterSign 与 artifactBuildCompleted 钩子日志。

**章节来源**
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)

## 结论
DeepSeek Harness 的 macOS DMG 与 ZIP 构建通过脚本统一编排，结合 electron-builder 的配置工厂与环境变量，实现了双架构并行构建、严格的签名与公证流程、可控的压缩与并发策略，以及完善的更新元数据与构建记录。遵循本文的配置与排错指引，可稳定产出高质量安装包并高效迭代。