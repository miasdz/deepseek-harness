# macOS 应用打包

<cite>
**本文引用的文件**   
- [apps/desktop/package.json](file://apps/desktop/package.json)
- [apps/desktop/electron-builder.config.mjs](file://apps/desktop/electron-builder.config.mjs)
- [apps/desktop/scripts/electron-builder-config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [apps/desktop/scripts/package-target.ts](file://apps/desktop/scripts/package-target.ts)
- [apps/desktop/scripts/notarize-macos.mjs](file://apps/desktop/scripts/notarize-macos.mjs)
- [apps/desktop/scripts/notarize-macos-disk-images.mjs](file://apps/desktop/scripts/notarize-macos-disk-images.mjs)
- [apps/desktop/scripts/macos-signing-keychain.mjs](file://apps/desktop/scripts/macos-signing-keychain.mjs)
- [apps/desktop/packaging/README.md](file://apps/desktop/packaging/README.md)
- [apps/desktop/config/macos-packaging/macos-signing.env.example](file://apps/desktop/config/macos-packaging/macos-signing.env.example)
- [apps/desktop/tests/macos-signature.spec.ts](file://apps/desktop/tests/macos-signature.spec.ts)
- [apps/desktop/tests/desktop-channel-version.spec.ts](file://apps/desktop/tests/desktop-channel-version.spec.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与体积优化](#性能与体积优化)
8. [CI/CD 流水线与自托管 Runner](#cicd-流水线与自托管-runner)
9. [本地开发环境配置](#本地开发环境配置)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 简介
本文面向 DeepSeek Harness macOS 桌面应用的打包与发布，覆盖 arm64 与 x64 双架构 Electron 构建、Xcode 工具链与 macOS SDK 要求、Rosetta 支持、Apple Developer 证书管理、Developer ID Application 签名流程、公证（Notarization）集成、DMG 定制与 LZMA 压缩、Universal Binary 策略、CI/CD 流水线与自托管 Runner、签名缓存、自动化发布以及常见问题排障。文档以仓库中的实际脚本和配置为依据，提供可操作的步骤与可视化流程图。

## 项目结构
macOS 打包相关代码集中在 apps/desktop 目录：
- package.json：定义 npm 脚本入口、依赖与 Electron/electron-builder 版本。
- electron-builder.config.mjs：对外暴露 createElectronBuilderConfig 工厂。
- scripts/electron-builder-config.mjs：根据环境变量生成完整 electron-builder 配置，含签名、公证、更新源、产物命名等。
- scripts/package-target.ts：统一编排目标平台、工具链检查、构建、打包、签名、公证、产物校验与发布记录。
- scripts/notarize-macos*.mjs：封装 @electron/notarize 调用、日志化 notarytool 适配、DMG 公证与 Gatekeeper 验证。
- scripts/macos-signing-keychain.mjs：临时 keychain 生命周期管理，隔离开发者证书与密码。
- packaging/README.md：macOS 公证代理、网络代理恢复与并发说明。
- config/macos-packaging/macos-signing.env.example：签名与公证所需的环境变量模板。
- tests/*：对 DMG 输出、签名行为、渠道元数据等进行断言。

```mermaid
graph TB
A["package.json<br/>npm 脚本"] --> B["scripts/package-target.ts<br/>目标编排"]
B --> C["scripts/electron-builder-config.mjs<br/>构建配置"]
C --> D["electron-builder<br/>打包/签名/公证钩子"]
D --> E["scripts/notarize-macos.mjs<br/>notarize 封装"]
D --> F["scripts/notarize-macos-disk-images.mjs<br/>DMG 公证"]
B --> G["scripts/macos-signing-keychain.mjs<br/>临时 keychain"]
B --> H["packaging/README.md<br/>公证代理与并发"]
B --> I["config/macos-packaging/macos-signing.env.example<br/>签名/公证环境变量"]
```

**图表来源** 
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/electron-builder-config.mjs:50-129](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L129)
- [apps/desktop/scripts/notarize-macos.mjs:11-15](file://apps/desktop/scripts/notarize-macos.mjs#L11-L15)
- [apps/desktop/scripts/notarize-macos-disk-images.mjs:17-30](file://apps/desktop/scripts/notarize-macos-disk-images.mjs#L17-L30)
- [apps/desktop/scripts/macos-signing-keychain.mjs:48-85](file://apps/desktop/scripts/macos-signing-keychain.mjs#L48-L85)
- [apps/desktop/packaging/README.md:208-209](file://apps/desktop/packaging/README.md#L208-L209)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-9](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L9)

**章节来源**
- [apps/desktop/package.json:1-109](file://apps/desktop/package.json#L1-L109)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/electron-builder-config.mjs:1-297](file://apps/desktop/scripts/electron-builder-config.mjs#L1-L297)
- [apps/desktop/scripts/package-target.ts:1-617](file://apps/desktop/scripts/package-target.ts#L1-L617)

## 核心组件
- 目标选择与约束
  - 固定目标：mac-arm64、mac-x64、win-x64、linux-x64；mac-x64 在 Apple Silicon 上需要 Rosetta。
  - 主机校验：darwin 必须为 macOS 主机；mac-arm64 必须为 Apple Silicon；mac-x64 可为 Intel 或带 Rosetta 的 Apple Silicon。
- 构建与打包
  - 通过 electron-builder 执行 --mac --arm64/--x64，禁用自动 publish，由上层脚本控制上传。
  - 非 unsigned 模式启用 hardenedRuntime、entitlements、签名与公证；unsigned 仅生成 DMG 且关闭签名与公证。
- 签名与公证
  - 使用临时 keychain 隔离 p12 证书与密码，codesign 验证后删除 keychain。
  - 通过 @electron/notarize + logged notarytool 适配器提交 App/DMG，并 stapling 票据。
- 产物与更新
  - artifactName 包含 version/os/arch/suffix/ext；unsigned 产物带 -unsigned 后缀。
  - extraMetadata 注入 dshDesktopAppId、dshDesktopUpdateChannel、可选 version/buildCommit/dirty。
  - publish 仅在 release 环境生效，指向 generic 更新源 URL 与 channel。

**章节来源**
- [apps/desktop/scripts/package-target.ts:56-94](file://apps/desktop/scripts/package-target.ts#L56-L94)
- [apps/desktop/scripts/package-target.ts:193-218](file://apps/desktop/scripts/package-target.ts#L193-L218)
- [apps/desktop/scripts/electron-builder-config.mjs:112-129](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L129)
- [apps/desktop/scripts/electron-builder-config.mjs:175-198](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L198)
- [apps/desktop/scripts/electron-builder-config.mjs:225-253](file://apps/desktop/scripts/electron-builder-config.mjs#L225-L253)
- [apps/desktop/scripts/electron-builder-config.mjs:294-295](file://apps/desktop/scripts/electron-builder-config.mjs#L294-L295)

## 架构总览
下图展示从 npm 脚本到 electron-builder、签名、公证与产物的端到端流程。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant NPM as "pnpm/npm 脚本"
participant Pkg as "package-target.ts"
participant EB as "electron-builder"
participant Key as "macos-signing-keychain.mjs"
participant Notar as "notarize-macos.mjs / notarize-macos-disk-images.mjs"
participant Apple as "Apple 签名/公证服务"
Dev->>NPM : 运行 package : mac : * 或 package : mac : * : unsigned
NPM->>Pkg : 解析参数与目标(mac-arm64/mac-x64)
Pkg->>Key : 创建临时 keychain 并导入证书(非 unsigned)
Pkg->>EB : 传入 --mac --arm64/--x64 与构建配置
EB-->>Pkg : afterSign/afterPack 钩子
Pkg->>Notar : 提交 App/DMG 进行公证(staple)
Notar->>Apple : 调用 notarytool 提交
Apple-->>Notar : 返回票据
Notar-->>Pkg : 完成公证与验证
Pkg-->>Dev : 输出 DMG/ZIP 与发布记录
```

**图表来源** 
- [apps/desktop/scripts/package-target.ts:414-441](file://apps/desktop/scripts/package-target.ts#L414-L441)
- [apps/desktop/scripts/package-target.ts:574-609](file://apps/desktop/scripts/package-target.ts#L574-L609)
- [apps/desktop/scripts/notarize-macos.mjs:11-15](file://apps/desktop/scripts/notarize-macos.mjs#L11-L15)
- [apps/desktop/scripts/notarize-macos-disk-images.mjs:17-30](file://apps/desktop/scripts/notarize-macos-disk-images.mjs#L17-L30)
- [apps/desktop/scripts/macos-signing-keychain.mjs:48-85](file://apps/desktop/scripts/macos-signing-keychain.mjs#L48-L85)

## 详细组件分析

### 构建目标与双架构支持
- 目标映射
  - mac-arm64：darwin/arm64，要求 Apple Silicon 主机。
  - mac-x64：darwin/x64，Intel 主机或 Apple Silicon + Rosetta。
- 构建参数
  - electron-builder 命令通过 desktopElectronBuilderArguments 组装，固定 --publish never，按需追加 --dir 或预打包应用路径。
- 产物命名
  - artifactName 使用 deepseek-harness-${version}-${os}-${arch}${suffix}.${ext}，unsigned 时 suffix 为 -unsigned。

```mermaid
flowchart TD
Start(["开始"]) --> Parse["解析目标与参数"]
Parse --> Validate{"主机与架构匹配?"}
Validate --> |否| Error["抛出错误并退出"]
Validate --> |是| BuildArgs["组装 electron-builder 参数"]
BuildArgs --> RunEB["执行 electron-builder"]
RunEB --> Output["输出 DMG/ZIP 或目录"]
Output --> End(["结束"])
```

**图表来源** 
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/package-target.ts:193-218](file://apps/desktop/scripts/package-target.ts#L193-L218)
- [apps/desktop/scripts/electron-builder-config.mjs:127-129](file://apps/desktop/scripts/electron-builder-config.mjs#L127-L129)

**章节来源**
- [apps/desktop/scripts/package-target.ts:56-94](file://apps/desktop/scripts/package-target.ts#L56-L94)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/electron-builder-config.mjs:127-129](file://apps/desktop/scripts/electron-builder.config.mjs#L127-L129)

### Xcode 工具链、macOS SDK 与 Rosetta
- 工具链前置检查
  - requireDesktopToolchain 在构建前校验平台工具链可用性。
- Rosetta 支持
  - mac-x64 在 Apple Silicon 上要求 Rosetta 可用，否则 resolveDesktopPackageTarget 会拒绝。
- SDK 与签名
  - 通过 codesign/productbuild 与 @electron/notarize 调用系统工具链；临时 keychain 确保签名安全。

**章节来源**
- [apps/desktop/scripts/package-target.ts:390-395](file://apps/desktop/scripts/package-target.ts#L390-L395)
- [apps/desktop/scripts/package-target.ts:208-213](file://apps/desktop/scripts/package-target.ts#L208-L213)
- [apps/desktop/scripts/macos-signing-keychain.mjs:48-85](file://apps/desktop/scripts/macos-signing-keychain.mjs#L48-L85)

### Apple Developer 证书管理与 Developer ID Application 签名
- 环境变量
  - DSH_DESKTOP_MACOS_SIGNING_IDENTITY、DSH_DESKTOP_MACOS_TEAM_ID、CSC_LINK、CSC_KEY_PASSWORD。
- 临时 keychain
  - withMacOSSigningKeychain 创建独立 keychain，导入 p12，设置 partition list，codesign 探针验证，完成后删除 keychain 并恢复用户 keychain 搜索列表。
- entitlements 与 hardenedRuntime
  - mac.entitlements 与 mac.entitlementsInherit 指向同一 plist，启用 hardenedRuntime。

```mermaid
flowchart TD
A["准备 CSC_LINK/CSC_KEY_PASSWORD"] --> B["创建临时 keychain 并解锁"]
B --> C["导入 p12 并授权 codesign/productbuild"]
C --> D["设置 key-partition-list 与搜索列表"]
D --> E["codesign 探针验证"]
E --> F["执行构建与签名"]
F --> G["删除 keychain 并恢复原搜索列表"]
```

**图表来源** 
- [apps/desktop/scripts/macos-signing-keychain.mjs:48-85](file://apps/desktop/scripts/macos-signing-keychain.mjs#L48-L85)
- [apps/desktop/scripts/electron-builder-config.mjs:183-192](file://apps/desktop/scripts/electron-builder-config.mjs#L183-L192)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-9](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L9)

**章节来源**
- [apps/desktop/scripts/macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [apps/desktop/scripts/electron-builder-config.mjs:183-192](file://apps/desktop/scripts/electron-builder-config.mjs#L183-L192)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-9](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L9)

### 公证（Notarization）与 Gatekeeper 验证
- 封装 @electron/notarize
  - notarizeMacOS 使用 logged-notarytool 适配器，记录打包阶段事件。
- DMG 公证
  - artifactBuildCompleted 钩子在 DMG 生成后触发 notarizeMacOSDiskImageArtifact，提交、staple 并验证 Gatekeeper。
- 跳过公证
  - DSH_DESKTOP_MACOS_SKIP_NOTARIZATION=1 可在已签名构建中跳过公证，但仍需 verifyMacOSDiskImageSignature。

```mermaid
sequenceDiagram
participant EB as "electron-builder"
participant Hook as "artifactBuildCompleted"
participant Notar as "notarize-macos-disk-images.mjs"
participant API as "@electron/notarize"
participant Verify as "verify-macos-signature.mjs"
EB->>Hook : 生成 .dmg 后回调
Hook->>Notar : notarizeMacOSDiskImageArtifact(artifact, env, expected)
Notar->>API : submit(appPath, credentials)
API-->>Notar : 票据返回
Notar->>Verify : verifyMacOSDiskImage(path, expected)
Verify-->>Notar : 通过
Notar-->>EB : 完成
```

**图表来源** 
- [apps/desktop/scripts/notarize-macos.mjs:11-15](file://apps/desktop/scripts/notarize-macos.mjs#L11-L15)
- [apps/desktop/scripts/notarize-macos-disk-images.mjs:17-30](file://apps/desktop/scripts/notarize-macos-disk-images.mjs#L17-L30)
- [apps/desktop/scripts/electron-builder-config.mjs:242-253](file://apps/desktop/scripts/electron-builder-config.mjs#L242-L253)

**章节来源**
- [apps/desktop/scripts/notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [apps/desktop/scripts/notarize-macos-disk-images.mjs:1-30](file://apps/desktop/scripts/notarize-macos-disk-images.mjs#L1-L30)
- [apps/desktop/scripts/electron-builder-config.mjs:242-253](file://apps/desktop/scripts/electron-builder-config.mjs#L242-L253)

### DMG 定制、LZMA 压缩与多架构产物
- DMG 格式与签名
  - dmg.format 为 ULMO；sign 在非 unsigned 模式下启用；writeUpdateInfo 关闭。
- 压缩级别
  - macOS ZIP 压缩级别可通过 mac.zipCompressionLevel 控制；Windows 通过 ELECTRON_BUILDER_COMPRESSION_LEVEL 控制。
- 多架构产物
  - 分别构建 mac-arm64 与 mac-x64，各自产出 DMG/ZIP；仓库未实现 Universal Binary 合并，采用按架构分发策略。

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:194-198](file://apps/desktop/scripts/electron-builder-config.mjs#L194-L198)
- [apps/desktop/scripts/package-target.ts:570-573](file://apps/desktop/scripts/package-target.ts#L570-L573)
- [apps/desktop/scripts/package-target.ts:484-486](file://apps/desktop/scripts/package-target.ts#L484-L486)

### CI/CD 流水线与自托管 Runner
- 工作流文件
  - .github/workflows/macos-package.yml、macos-intel-package.yml、cua-helper-package-macos.yml 用于 macOS 打包任务。
- Runner 与签名缓存
  - 自托管 Runner 需具备 Xcode 工具链、macOS SDK、Rosetta（mac-x64）、密钥串访问权限；签名缓存目录由 Windows 侧脚本体现思路，macOS 侧通过临时 keychain 隔离证书。
- 自动化发布
  - electron-builder.publish 仅在 release 环境生效，指向 generic 更新源；upload 由上层脚本负责，避免 builder 直接发布。

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:294-295](file://apps/desktop/scripts/electron-builder-config.mjs#L294-L295)
- [apps/desktop/scripts/package-target.ts:396-441](file://apps/desktop/scripts/package-target.ts#L396-L441)

### 本地开发环境配置
- 常用脚本
  - package:mac:arm64、package:mac:x64、package:mac:arm64:unsigned、package:mac:x64:unsigned、package:mac:*:dir。
- 环境变量
  - 参考 macos-signing.env.example；unsigned 模式无需证书即可生成 DMG。
- 工具链
  - 首次运行 check:package 会校验环境与工具链，不尝试签名与公证。

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-9](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L9)
- [apps/desktop/scripts/package-target.ts:390-395](file://apps/desktop/scripts/package-target.ts#L390-L395)

## 依赖关系分析
- 外部依赖
  - electron、electron-builder、@electron/notarize、app-builder-lib、cos-nodejs-sdk-v5、tencentcloud-sdk-nodejs-teo。
- 内部模块
  - desktop-publisher（更新源与通道）、desktop-build-*（路径与版本）、desktop-release-environment（签名与公证环境）。

```mermaid
graph LR
Pkg["package.json"] --> EB["electron-builder"]
Pkg --> EN["@electron/notarize"]
Pkg --> AB["app-builder-lib"]
Pkg --> COS["cos-nodejs-sdk-v5"]
Pkg --> TEO["tencentcloud-sdk-nodejs-teo"]
EB --> Pub["desktop-publisher"]
EB --> Env["desktop-release-environment"]
EB --> Paths["desktop-build-*"]
```

**图表来源** 
- [apps/desktop/package.json:54-107](file://apps/desktop/package.json#L54-L107)
- [apps/desktop/scripts/electron-builder-config.mjs:11-41](file://apps/desktop/scripts/electron-builder-config.mjs#L11-L41)

**章节来源**
- [apps/desktop/package.json:54-107](file://apps/desktop/package.json#L54-L107)
- [apps/desktop/scripts/electron-builder-config.mjs:11-41](file://apps/desktop/scripts/electron-builder-config.mjs#L11-L41)

## 性能与体积优化
- 并行打包
  - packConcurrency 控制打包并发；macOS 默认读取 mac.packConcurrency，Windows 默认 1。
- 压缩级别
  - macOS ZIP 压缩级别通过 mac.zipCompressionLevel 控制；Windows 通过 ELECTRON_BUILDER_COMPRESSION_LEVEL 控制。
- 资源裁剪
  - asarUnpack 精确列出必须解包的二进制与原生扩展，减少包体并提升启动性能。

**章节来源**
- [apps/desktop/scripts/package-target.ts:460-463](file://apps/desktop/scripts/package-target.ts#L460-L463)
- [apps/desktop/scripts/package-target.ts:570-573](file://apps/desktop/scripts/package-target.ts#L570-L573)
- [apps/desktop/scripts/electron-builder-config.mjs:147-167](file://apps/desktop/scripts/electron-builder-config.mjs#L147-L167)

## CI/CD 流水线与自托管 Runner
- 工作流
  - macos-package.yml 与 macos-intel-package.yml 分别驱动 Apple Silicon 与 Intel/Rosetta 构建。
- Runner 要求
  - 安装 Xcode 命令行工具与对应 macOS SDK；mac-x64 需在 Apple Silicon 上启用 Rosetta。
  - 将 macos-signing.env 置于 checkout 之外，chmod 0600，避免泄露。
- 签名与公证
  - 使用 withMacOSSigningKeychain 隔离证书；公证通过 logged notarytool 适配器记录阶段事件。
- 发布与上传
  - electron-builder.publish 指向 generic 更新源；上传由上层脚本负责，避免 builder 直接发布。

**章节来源**
- [apps/desktop/scripts/package-target.ts:396-441](file://apps/desktop/scripts/package-target.ts#L396-L441)
- [apps/desktop/scripts/macos-signing-keychain.mjs:48-85](file://apps/desktop/scripts/macos-signing-keychain.mjs#L48-L85)
- [apps/desktop/scripts/notarize-macos.mjs:11-15](file://apps/desktop/scripts/notarize-macos.mjs#L11-L15)
- [apps/desktop/scripts/electron-builder-config.mjs:294-295](file://apps/desktop/scripts/electron-builder-config.mjs#L294-L295)

## 本地开发环境配置
- 快速构建
  - pnpm run package:mac:arm64 或 package:mac:x64。
  - unsigned 模式：package:mac:arm64:unsigned 或 package:mac:x64:unsigned。
  - 目录模式：package:mac:*:dir 输出未归档的应用目录。
- 环境准备
  - 复制 macos-signing.env.example 为 macos-signing.env，填入签名与公证信息。
  - 首次运行 check:package 校验环境与工具链。

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/config/macos-packaging/macos-signing.env.example:1-9](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L9)
- [apps/desktop/scripts/package-target.ts:390-395](file://apps/desktop/scripts/package-target.ts#L390-L395)

## 故障排查指南
- DMG 未签名或公证失败
  - 确认 DSH_DESKTOP_UNSIGNED 与 DSH_DESKTOP_MACOS_SKIP_NOTARIZATION 设置正确；检查 CSC_LINK/CSC_KEY_PASSWORD 与 APPLE_* 凭证。
  - 查看打包记录 events.jsonl 与 notarytool 日志。
- Gatekeeper 拒绝
  - 使用 verifyMacOSDiskImageSignature 验证 DMG 签名与 Developer ID；必要时重新公证并 stapling。
- 渠道与更新源
  - 测试用例断言 extraMetadata 与 publish 配置；确保 DSH_DESKTOP_UPDATE_CHANNEL 与 DSH_DESKTOP_AUTO_UPDATE_ENV 正确。
- 网络代理与公证
  - 公证代理会修改系统代理；若异常中断，运行 restore:mac-proxy 恢复；详见 packaging/README.md。

**章节来源**
- [apps/desktop/tests/macos-signature.spec.ts:159-173](file://apps/desktop/tests/macos-signature.spec.ts#L159-L173)
- [apps/desktop/tests/desktop-channel-version.spec.ts:25-40](file://apps/desktop/tests/desktop-channel-version.spec.ts#L25-L40)
- [apps/desktop/packaging/README.md:208-209](file://apps/desktop/packaging/README.md#L208-L209)

## 结论
DeepSeek Harness macOS 桌面应用采用基于 electron-builder 的双架构构建管线，结合临时 keychain 与 @electron/notarize 实现安全的 Developer ID 签名与公证。通过环境变量与脚本编排，可在本地与 CI 环境中一致地产出 DMG/ZIP 产物，并按架构分发。当前仓库未实现 Universal Binary 合并，建议按 arm64/x64 分别发布。配合 packaging/README.md 的网络代理恢复机制与打包记录，可有效降低公证与发布过程中的风险。