# Electron Builder 配置

<cite>
**本文引用的文件**
- [apps/desktop/electron-builder.config.mjs](file://apps/desktop/electron-builder.config.mjs)
- [apps/desktop/scripts/electron-builder-config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [apps/desktop/electron-builder.config.d.mts](file://apps/desktop/electron-builder.config.d.mts)
- [apps/desktop/config/macos-packaging/production.env.example](file://apps/desktop/config/macos-packaging/production.env.example)
- [apps/desktop/config/macos-packaging/test.env.example](file://apps/desktop/config/macos-packaging/test.env.example)
- [apps/desktop/config/windows-packaging/production.env.example](file://apps/desktop/config/windows-packaging/production.env.example)
- [apps/desktop/config/windows-packaging/test.env.example](file://apps/desktop/config/windows-packaging/test.env.example)
- [apps/desktop/config/publishing/macos/production.json.example](file://apps/desktop/config/publishing/macos/production.json.example)
- [apps/desktop/config/publishing/macos/test.json.example](file://apps/desktop/config/publishing/macos/test.json.example)
- [apps/desktop/config/publishing/windows/production.json.example](file://apps/desktop/config/publishing/windows/production.json.example)
- [apps/desktop/config/publishing/windows/test.json.example](file://apps/desktop/config/publishing/windows/test.json.example)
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
本文件为 DeepSeek Harness 桌面端 Electron Builder 配置的权威说明，聚焦以下目标：
- 解释配置文件结构与关键选项（应用元数据、打包目标、签名与公证、发布与更新）。
- 深入解析 createElectronBuilderConfig 函数的参数、返回值与生命周期钩子。
- 区分开发、测试与生产环境的差异。
- 说明平台特定配置（macOS 的 entitlements、Windows 安装器与代码签名、Linux 包格式与图标配置）。
- 提供配置校验与错误处理机制说明，以及常见问题解决方案与最佳实践。

## 项目结构
桌面端打包入口位于 apps/desktop 下，采用"薄入口 + 工厂函数"的组织方式：
- electron-builder.config.mjs 作为默认导出入口，直接导出 createElectronBuilderConfig 工厂并生成默认配置。
- scripts/electron-builder-config.mjs 实现 createElectronBuilderConfig 工厂，集中处理环境变量解析、平台分支、签名/公证、更新通道、产物命名与输出路径等逻辑。
- electron-builder.config.d.mts 提供 TypeScript 类型声明，约束 DesktopElectronBuilderConfig 的结构，便于静态检查与 IDE 提示。
- config/* 下的 *.env.example 与 publishing/*.json.example 提供不同环境与平台的示例配置。

```mermaid
graph TB
A["apps/desktop/electron-builder.config.mjs"] --> B["apps/desktop/scripts/electron-builder-config.mjs"]
C["apps/desktop/electron-builder.config.d.mts"] -.-> B
D["config/macos-packaging/*.env.example"] -.-> B
E["config/windows-packaging/*.env.example"] -.-> B
F["config/publishing/macos/*.json.example"] -.-> B
G["config/publishing/windows/*.json.example"] -.-> B
```

图表来源
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:42-67](file://apps/desktop/scripts/electron-builder-config.mjs#L42-L67)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

章节来源
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:42-67](file://apps/desktop/scripts/electron-builder-config.mjs#L42-L67)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

## 核心组件
- 工厂函数 createElectronBuilderConfig(env, hostPlatform, hostArch, preparedRuntime)
  - env：打包环境对象，读取所有 DSH_DESKTOP_* 相关变量。
  - hostPlatform/hostArch：构建主机平台与架构，当未显式指定目标时使用。
  - preparedRuntime：可选的已准备运行时目录；省略则使用目标树资源。
  - 返回：DesktopElectronBuilderConfig，包含 appId、extraMetadata、directories、files、asarUnpack、extraResources、mac/win/linux、nsis、deb、beforeBuild/beforePack/afterPack/afterSign/artifactBuildCompleted、publish 等字段。

- 关键职责
  - 解析应用标识、目标平台/架构、是否跳过签名与公证。
  - 计算产物名称与输出目录。
  - 组装 extraMetadata（含 dshDesktopAppId、dshDesktopUpdateChannel、dshMandatoryUpdatePolicy、版本与提交信息、Linux homepage）。
  - 设置 asar、electronDist、electronFuses、beforeBuild/beforePack/afterPack/afterSign/artifactBuildCompleted 钩子。
  - 平台特定配置：macOS 的 identity/entitlements/hardenedRuntime/notarize/target/dmg；Windows 的 signtoolOptions/nsis；Linux 的 executableName/maintainer/category/icon/target/deb.packageName。
  - 发布与自动更新：根据 unsigned 与平台决定 publish 与 update channel。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:42-67](file://apps/desktop/scripts/electron-builder-config.mjs#L42-L67)
- [apps/desktop/scripts/electron-builder-config.mjs:112-296](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L296)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

## 架构总览
下图展示 createElectronBuilderConfig 在打包流程中的调用链与生命周期钩子交互。

```mermaid
sequenceDiagram
participant EB as "Electron Builder"
participant CFG as "createElectronBuilderConfig"
participant ENV as "环境解析<br/>resolve*Environment"
participant WIN as "Windows 签名/安装器"
participant MAC as "macOS 签名/公证"
participant PUB as "发布与更新"
EB->>CFG : 读取配置(默认导出或工厂)
CFG->>ENV : 解析 appId/平台/架构/unsigned/skipNotarization
CFG->>WIN : 若 Windows 且签名则创建签名器/安装引导
CFG->>MAC : 若 macOS 且签名则解析签名/公证环境
CFG->>PUB : 解析自动更新通道与发布地址
EB->>CFG : beforeBuild()
EB->>CFG : beforePack(context)
EB->>CFG : afterPack(context)
EB->>CFG : afterSign(context)
EB->>CFG : artifactBuildCompleted(artifact)
CFG-->>EB : 返回最终配置
```

图表来源
- [apps/desktop/scripts/electron-builder-config.mjs:112-296](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L296)

## 详细组件分析

### 工厂函数 createElectronBuilderConfig 详解
- 参数
  - env：NodeJS.ProcessEnv，读取 DSH_DESKTOP_* 系列环境变量。
  - hostPlatform：NodeJS.Platform，构建主机平台。
  - hostArch：string，构建主机架构。
  - preparedRuntime：string|undefined，可选的已准备运行时目录。
- 返回值
  - DesktopElectronBuilderConfig，完整描述打包行为、产物命名、平台选项、生命周期钩子与发布策略。

- 主要逻辑要点
  - 应用标识与协议：appId、protocols（dsh 协议）。
  - extraMetadata：注入 dshDesktopAppId、dshDesktopUpdateChannel、dshMandatoryUpdatePolicy、version/build commit、Linux homepage。
  - 产物与目录：artifactName、directories.output、asar、electronDist、electronFuses。
  - beforeBuild：Windows 预先生成安装器 UI 字符串与签名 window-frame.dll。
  - files/extraResources/asarUnpack：控制打包内容与需要解包的 native 资源。
  - mac/win/linux/nsis/deb：平台特定配置。
  - beforePack/afterPack/afterSign/artifactBuildCompleted：验证共享纹理、Office 包、Windows ASAR unpack、macOS 更新配置写入与签名验证、磁盘映像公证或签名校验。
  - publish：非 unsigned 且非 Linux 时启用 generic 发布与更新通道。

```mermaid
flowchart TD
Start(["进入 createElectronBuilderConfig"]) --> ParseEnv["解析环境变量<br/>DSH_DESKTOP_*"]
ParseEnv --> Validate["校验 unsigned / skipNotarization"]
Validate --> Branch{"平台分支"}
Branch --> |Windows| WinSetup["安装 NSIS 引导/创建签名器"]
Branch --> |macOS| MacSetup["解析签名/公证环境"]
Branch --> |Linux| LinuxSetup["仅基础配置"]
WinSetup --> BuildPaths["计算构建路径/产物命名"]
MacSetup --> BuildPaths
LinuxSetup --> BuildPaths
BuildPaths --> Hooks["组装生命周期钩子<br/>beforeBuild/beforePack/afterPack/afterSign/artifactBuildCompleted"]
Hooks --> PlatformOpts["平台选项(mac/win/linux/nsis/deb)"]
PlatformOpts --> Publish["发布与更新通道"]
Publish --> Return(["返回 DesktopElectronBuilderConfig"])
```

图表来源
- [apps/desktop/scripts/electron-builder-config.mjs:42-67](file://apps/desktop/scripts/electron-builder-config.mjs#L42-L67)
- [apps/desktop/scripts/electron-builder-config.mjs:112-296](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L296)

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:42-67](file://apps/desktop/scripts/electron-builder-config.mjs#L42-L67)
- [apps/desktop/scripts/electron-builder-config.mjs:112-296](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L296)
- [apps/desktop/electron-builder.config.d.mts:1-94](file://apps/desktop/electron-builder.config.d.mts#L1-L94)

### 应用元数据与版本
- appId：由 resolveDesktopAppId 从 env 解析。
- protocols：注册 dsh 协议。
- extraMetadata：
  - dshDesktopAppId：应用标识。
  - dshDesktopUpdateChannel：自动更新通道（来自 update.channel 或 resolveDesktopUpdateChannel）。
  - dshMandatoryUpdatePolicy：仅在 policy 存在时注入。
  - version：当 buildVersion 与 package.json 版本不一致时注入。
  - dshBuildCommit/dshBuildDirty：来自 resolveDesktopBuildCommit。
  - homepage：Linux 专属，供 fpm 使用。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:112-129](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L129)

### 打包目标与产物命名
- artifactName：deepseek-harness-${version}-${os}-${arch}${suffix}.${ext}，unsigned 构建带后缀以区分。
- directories.output：desktopArtifactOutput(buildPaths, { unsigned, skipNotarization })。
- asar：true。
- electronDist：buildPaths.electron。
- electronFuses：runAsNode=true。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:127-132](file://apps/desktop/scripts/electron-builder-config.mjs#L127-L132)

### 生命周期钩子与验证
- beforeBuild：Windows 预先生成 installer-ui 字符串与签名 window-frame.dll。
- beforePack：
  - verifySharedTextureAddons。
  - officePackageDirectories 动态追加 asarUnpack。
  - prepareWindowsAsarUnpack。
  - 记录 primary-runtime 与 dsh 的签名保存目标。
  - 加载强制更新策略配置。
- afterPack：
  - writeMacOSAppUpdateConfig（macOS 且 update 存在）。
  - verifyDesktopRuntime。
  - verifyWindowsAsarUnpack（unsigned Windows）。
- afterSign：
  - Windows：signWindowsCode、verifyWindowsAsarUnpack。
  - macOS：verifyMacOSAppUpdateConfig、verifyMacOSSignatureAfterSign。
- artifactBuildCompleted：
  - macOS dmg：skipNotarization 时执行签名校验，否则 notarize。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:133-146](file://apps/desktop/scripts/electron-builder-config.mjs#L133-L146)
- [apps/desktop/scripts/electron-builder-config.mjs:199-213](file://apps/desktop/scripts/electron-builder-config.mjs#L199-L213)
- [apps/desktop/scripts/electron-builder-config.mjs:214-241](file://apps/desktop/scripts/electron-builder-config.mjs#L214-L241)
- [apps/desktop/scripts/electron-builder-config.mjs:242-253](file://apps/desktop/scripts/electron-builder-config.mjs#L242-L253)

### 平台特定配置

#### macOS
- icon/category/extendInfo：本地化与麦克风权限描述。
- identity/forceCodeSigning/hardenedRuntime：签名与加固。
- entitlements/entitlementsInherit：指向 macos-entitlements.plist。
- signIgnore：忽略已签名 runtime 与 PAK。
- notarize：非 unsigned 且未跳过公证时启用。
- target：unsigned 仅 dmg，否则 dmg+zip。
- dmg.format=ULMO、sign、writeUpdateInfo=false。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:175-198](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L198)

#### Windows
- icon/forceCodeSigning。
- signtoolOptions.sign：自定义签名器；publisherName 由证书指纹推导。
- target=['nsis']。
- nsis：卸载显示名、侧边图、include、oneClick/perMachine/allowElevation/allowToChangeInstallationDirectory=false、installerLanguages、differentialPackage=true。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:254-263](file://apps/desktop/scripts/electron-builder-config.mjs#L254-L263)
- [apps/desktop/scripts/electron-builder-config.mjs:281-292](file://apps/desktop/scripts/electron-builder-config.mjs#L281-L292)

#### Linux
- executableName：固定为 'DeepSeek Harness'。
- maintainer/category/icon：用于 AppImage/deb 图标与分类。
- **新增** icon 字段：指向 resources/icon.png，确保 hicolor 图标集生成和 .desktop 文件的 Icon 条目正确配置。
- target=['AppImage','deb']。
- deb.packageName：小写无空格分隔符。

**更新** Linux 平台现在支持完整的图标配置，通过 icon 字段指定应用程序图标路径，确保生成的 AppImage 和 deb 包包含正确的 hicolor 图标集和 .desktop 文件 Icon 条目。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)

### 发布与自动更新
- update：unsigned 或 Linux 时为 undefined（不启用更新）。
- publish：当 update 存在时，provider='generic'，url=update.publicUrl，channel=update.channel。
- detectUpdateChannel=false。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:105-106](file://apps/desktop/scripts/electron-builder-config.mjs#L105-L106)
- [apps/desktop/scripts/electron-builder-config.mjs:293-295](file://apps/desktop/scripts/electron-builder-config.mjs#L293-L295)

### 环境变量与示例配置

#### macOS 打包环境变量
- production.env.example：APP_ID、AUTO_UPDATE_ENV、MANDATORY_UPDATE_PROD_ORIGIN、并发与压缩、代理、签名缓存目录。
- test.env.example：同上，但 AUTO_UPDATE_ENV=test，包含 MANDATORY_UPDATE_TEST_ORIGIN、DOWNLOAD_TEST_ORIGIN/RELEASE_ID、NOTARIZATION_PROXY 等。

章节来源
- [apps/desktop/config/macos-packaging/production.env.example:1-11](file://apps/desktop/config/macos-packaging/production.env.example#L1-L11)
- [apps/desktop/config/macos-packaging/test.env.example:1-16](file://apps/desktop/config/macos-packaging/test.env.example#L1-L16)

#### Windows 打包环境变量
- production.env.example：APP_ID、AUTO_UPDATE_ENV、MANDATORY_UPDATE_PROD_ORIGIN、签名缓存目录与并发、压缩级别。
- test.env.example：同上，但 AUTO_UPDATE_ENV=test，包含 MANDATORY_UPDATE_TEST_ORIGIN、DOWNLOAD_TEST_ORIGIN/RELEASE_ID、签名缓存并发与压缩级别。

章节来源
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)

#### 发布配置示例
- macOS：bucket、edgeOneZoneId、origin、credentialsFile、macOS.signingIdentity/teamId、githubApp。
- Windows：bucket、edgeOneZoneId、origin、credentialsFile、windows.certificateThumbprint、githubApp。

章节来源
- [apps/desktop/config/publishing/macos/production.json.example:1-15](file://apps/desktop/config/publishing/macos/production.json.example#L1-L15)
- [apps/desktop/config/publishing/macos/test.json.example:1-10](file://apps/desktop/config/publishing/macos/test.json.example#L1-L10)
- [apps/desktop/config/publishing/windows/production.json.example:1-14](file://apps/desktop/config/publishing/windows/production.json.example#L1-L14)
- [apps/desktop/config/publishing/windows/test.json.example:1-9](file://apps/desktop/config/publishing/windows/test.json.example#L1-L9)

## 依赖关系分析
- 模块内聚性
  - scripts/electron-builder-config.mjs 聚合了环境解析、平台分支、签名/公证、更新通道、产物命名与生命周期钩子，内聚度高。
- 外部依赖
  - 通过 resolve*Environment 系列函数解析签名、公证、更新通道与策略。
  - 通过 desktop-build-paths 计算构建路径与产物输出。
  - 通过 windows-sign.mjs、notarize-macos-disk-images.mjs、verify-macos-signature.mjs 等平台工具完成签名与公证。
- 耦合点
  - beforePack/afterPack/afterSign 钩子中动态导入类型与验证模块，降低启动开销。
  - Windows 安装器 UI 与字符串渲染在 beforeBuild 阶段生成。

```mermaid
graph LR
CFG["scripts/electron-builder-config.mjs"] --> ENV["desktop-release-environment.mjs"]
CFG --> PATHS["desktop-build-paths.mjs"]
CFG --> WIN["windows-sign.mjs"]
CFG --> MAC["notarize-macos-disk-images.mjs"]
CFG --> VERIFY["verify-macos-signature.mjs"]
CFG --> UPDATE["desktop-auto-update-environment.mjs"]
```

图表来源
- [apps/desktop/scripts/electron-builder-config.mjs:1-41](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L41)

## 性能考虑
- asar 开启以减少 I/O 与提升加载速度。
- electronFuses.runAsNode=true 允许 Node API，按需使用。
- beforePack 动态追加 asarUnpack 模式，避免不必要的打包体积。
- Windows 安装器 differentialPackage=true 支持增量包，减少下载体积。
- macOS zip 压缩级别与并发可通过环境变量调整。

[本节为通用指导，无需引用具体文件]

## 故障排查指南
- DSH_DESKTOP_UNSIGNED 必须为 '0' 或 '1'，否则抛出错误。
- DSH_DESKTOP_MACOS_SKIP_NOTARIZATION 必须为 '0' 或 '1'，否则抛出错误。
- 跳过公证需满足：signed macOS 构建（即 unsigned=false 且 resolvedPlatform=darwin），否则抛出错误。
- macOS 公证失败：检查 NOTARIZATION_PROXY 与签名身份/团队 ID 是否正确。
- Windows 签名失败：确认证书指纹、PIN、KeyContainer 与签名器可用。
- Linux 包名无效：确保 packageName 不含空格或 '@'，当前已固定为 deepseek-harness。
- Linux 图标缺失：确保 resources/icon.png 文件存在，icon 字段路径正确。
- 更新通道异常：确认 update.channel 与 publish.url 一致，且非 unsigned/Linux。

章节来源
- [apps/desktop/scripts/electron-builder-config.mjs:60-68](file://apps/desktop/scripts/electron-builder-config.mjs#L60-L68)
- [apps/desktop/scripts/electron-builder-config.mjs:254-295](file://apps/desktop/scripts/electron-builder-config.mjs#L254-L295)

## 结论
createElectronBuilderConfig 将环境变量、平台特性与发布策略统一收敛到一份强类型的 DesktopElectronBuilderConfig 中，通过生命周期钩子在打包前后进行严格验证与签名/公证处理。通过示例配置与环境变量，可在开发、测试与生产环境中快速切换，同时保证产物安全与可追溯性。最新的 Linux 图标配置支持确保了 AppImage 和 deb 包的正确图标显示。

[本节为总结，无需引用具体文件]

## 附录

### 常见配置问题与最佳实践
- 环境变量管理
  - 将敏感信息（证书、PIN、密钥）放入私有目录，并通过示例模板复制后填写。
  - 使用 DSH_DESKTOP_MACOS_SIGNATURE_CACHE_DIR 与 DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_DIR 缓存签名结果，加速重复构建。
- 平台差异
  - macOS：务必配置 entitlements 与 hardenedRuntime；必要时关闭公证以加快迭代。
  - Windows：确保 signtoolOptions 与 NSIS include 正确；使用 differentialPackage 减小增量包。
  - Linux：固定 executableName 与 packageName，确保 resources/icon.png 存在以支持 hicolor 图标集生成。
- 更新与发布
  - 非 unsigned 且非 Linux 才启用自动更新；确保 publish.url 与 update.channel 匹配。
  - macOS 更新配置在 afterPack/afterSign 阶段写入与校验，确保 feed 地址正确。

[本节为通用指导，无需引用具体文件]