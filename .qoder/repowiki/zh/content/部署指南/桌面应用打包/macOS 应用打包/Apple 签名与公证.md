# Apple 签名与公证

<cite>
**本文引用的文件**
- [electron-builder.config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [desktop-release-environment.d.mts](file://apps/desktop/scripts/desktop-release-environment.d.mts)
- [macos-signing-keychain.d.mts](file://apps/desktop/scripts/macos-signing-keychain.d.mts)
- [logged-notarytool.mjs](file://apps/desktop/scripts/logged-notarytool.mjs)
- [macos-signing.env.example](file://apps/desktop/config/macos-packaging/macos-signing.env.example)
- [打包说明（中文）](file://apps/desktop/packaging/README.zh.md)
- [macOS 签名钥匙串测试](file://apps/desktop/tests/macos-signing-keychain.spec.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 DeepSeek Harness macOS 桌面应用的 Apple 代码签名与公证流程，聚焦以下目标：
- Developer ID Application 证书配置与 Keychain 密钥链管理
- 代码签名流程、验证与缓存策略
- Apple Notarization 服务集成：凭据配置、提交与票据验证
- 签名验证工具使用与常见问题排查
- CI/CD 自动化签名配置与安全最佳实践

## 项目结构
与 macOS 签名和公证相关的关键位置如下：
- Electron Builder 配置与钩子：`apps/desktop/scripts/electron-builder-config.mjs`
- 环境解析与凭据类型定义：`apps/desktop/scripts/desktop-release-environment.d.mts`
- 临时 PKCS#12 身份与钥匙串生命周期：`apps/desktop/scripts/macos-signing-keychain.d.mts`
- notarytool 封装与日志记录：`apps/desktop/scripts/logged-notarytool.mjs`
- 签名环境变量模板：`apps/desktop/config/macos-packaging/macos-signing.env.example`
- 打包与签名公证说明（中文）：`apps/desktop/packaging/README.zh.md`
- 钥匙串行为测试用例：`apps/desktop/tests/macos-signing-keychain.spec.ts`

```mermaid
graph TB
EB["Electron Builder 配置<br/>electron-builder-config.mjs"] --> ENV["环境解析<br/>desktop-release-environment.d.mts"]
EB --> SIGN["钥匙串与签名生命周期<br/>macos-signing-keychain.d.mts"]
EB --> NOTARY["公证封装<br/>logged-notarytool.mjs"]
ENV --> CONF["签名环境变量模板<br/>macos-signing.env.example"]
EB --> DOC["打包与签名公证说明<br/>packaging/README.zh.md"]
SIGN --> TEST["钥匙串行为测试<br/>macos-signing-keychain.spec.ts"]
```

**图示来源**
- [electron-builder.config.mjs:50-75](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L75)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [打包说明（中文）:181-209](file://apps/desktop/packaging/README.zh.md#L181-L209)
- [macOS 签名钥匙串测试:11-32](file://apps/desktop/tests/macos-signing-keychain.spec.ts#L11-L32)

**章节来源**
- [electron-builder.config.mjs:50-75](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L75)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)
- [打包说明（中文）:181-209](file://apps/desktop/packaging/README.zh.md#L181-L209)
- [macOS 签名钥匙串测试:11-32](file://apps/desktop/tests/macos-signing-keychain.spec.ts#L11-L32)

## 核心组件
- 环境解析与凭据策略
  - 应用标识、Team ID、签名身份与公证凭据的解析与校验。
  - 支持三种公证凭据策略：Apple ID、App Store Connect API Key、Keychain Profile。
- 钥匙串与签名生命周期
  - 为单次打包创建私有临时钥匙串，导入 p12，授权 codesign，执行签名后清理。
  - 子进程仅接收钥匙串路径，不接收 p12 密码。
- Electron Builder 集成
  - 在 mac 目标启用 hardenedRuntime、entitlements、签名与公证开关。
  - afterSign 与 artifactBuildCompleted 钩子中完成签名验证、DMG 公证与票据处理。
- notarytool 封装
  - 将 electron-notarize 的 submit/wait 拆分为可计时的 upload 与 wait 阶段。
  - 记录 submission ID、状态与诊断，保留拒绝结果以便审计。

**章节来源**
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [electron-builder.config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)

## 架构总览
下图展示从构建到公证的端到端流程，以及关键组件之间的交互。

```mermaid
sequenceDiagram
participant Dev as "开发者/CI"
participant EB as "Electron Builder 配置"
participant ENV as "环境解析"
participant KC as "钥匙串与签名生命周期"
participant CT as "codesign"
participant NT as "notarytool 封装"
participant APPLE as "Apple 公证服务"
Dev->>EB : 触发打包命令
EB->>ENV : 解析应用ID/签名身份/公证凭据
ENV-->>EB : 返回有效凭据或报错
EB->>KC : 创建临时钥匙串并导入p12
KC->>CT : 对原生二进制与应用签名
CT-->>KC : 签名结果
EB->>NT : 提交 App 公证(含凭据)
NT->>APPLE : submit --no-wait
APPLE-->>NT : submission id
NT->>APPLE : wait (轮询)
APPLE-->>NT : Accepted/Rejected
NT-->>EB : 公证结果与诊断
EB->>EB : DMG 公证与票据(stapling)
EB-->>Dev : 产物与运行日志
```

**图示来源**
- [electron-builder.config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)

## 详细组件分析

### 环境解析与公证凭据
- 支持的公证凭据类型
  - Apple ID：appleId、appleIdPassword、teamId
  - App Store Connect API Key：appleApiKey、appleApiKeyId、appleApiIssuer
  - Keychain Profile：keychainProfile、可选 keychain
- 解析函数职责
  - resolveMacOSSigningEnvironment：校验签名身份与 Team ID
  - resolveMacOSNotarizationEnvironment：选择并校验一套完整公证凭据
  - resolveDesktopAppId：解析应用标识

```mermaid
flowchart TD
Start(["开始"]) --> ReadEnv["读取环境变量"]
ReadEnv --> ValidateAppId{"应用ID有效?"}
ValidateAppId --> |否| FailAppId["抛出错误"]
ValidateAppId --> |是| ResolveSigning["解析签名身份与Team ID"]
ResolveSigning --> SigningValid{"签名身份有效?"}
SigningValid --> |否| FailSigning["抛出错误"]
SigningValid --> ResolveNotary["解析公证凭据策略"]
ResolveNotary --> Strategy{"策略类型"}
Strategy --> |Apple ID| CheckA["校验 appleId/password/teamId"]
Strategy --> |API Key| CheckB["校验 api key/id/issuer"]
Strategy --> |Keychain Profile| CheckC["校验 keychain profile/keychain"]
CheckA --> Done(["返回有效凭据"])
CheckB --> Done
CheckC --> Done
```

**图示来源**
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)

**章节来源**
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)

### 钥匙串与签名生命周期
- 生命周期要点
  - 创建私有临时钥匙串，导入 p12，授权 codesign，设置搜索列表
  - 子进程仅接收钥匙串路径，不接收 p12 密码
  - 工作完成后删除钥匙串；异常终止时由 CI 负责清理
- 测试覆盖
  - 验证 create-keychain、set-key-partition-list、list-keychains、delete-keychain 调用
  - 验证 codesign 使用指定钥匙串，并在最后执行 --verify

```mermaid
flowchart TD
S(["进入 withMacOSSigningKeychain"]) --> Create["创建临时钥匙串"]
Create --> Import["导入 p12 并授权 codesign"]
Import --> SearchList["加入用户搜索列表"]
SearchList --> Action["执行签名任务"]
Action --> Cleanup["删除钥匙串并恢复搜索列表"]
Cleanup --> E(["结束"])
```

**图示来源**
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [macOS 签名钥匙串测试:11-32](file://apps/desktop/tests/macos-signing-keychain.spec.ts#L11-L32)

**章节来源**
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)
- [macOS 签名钥匙串测试:11-32](file://apps/desktop/tests/macos-signing-keychain.spec.ts#L11-L32)

### Electron Builder 集成与签名钩子
- 关键配置
  - mac.identity：release 使用 Developer ID Application 身份，本地未签名使用 ad-hoc
  - forceCodeSigning、hardenedRuntime、entitlements、signIgnore
  - dmg.format 使用 ULMO，dmg.sign 控制 DMG 签名
  - notarize 开关受 unsigned 与 skipNotarization 影响
- 钩子逻辑
  - afterSign：验证更新配置、应用签名、必要时跳过 Windows 分支
  - artifactBuildCompleted：对 DMG 执行公证或签名检查；skipNotarization 模式仅验证 DMG 签名

```mermaid
classDiagram
class ElectronBuilderConfig {
+appId
+mac.identity
+mac.hardenedRuntime
+mac.entitlements
+dmg.format
+dmg.sign
+notarize
+afterSign()
+artifactBuildCompleted()
}
class MacOSSigningEnv {
+signingIdentity
+teamId
}
class NotarizationEnv {
+appleId/appleApiKey/keychainProfile
+...
}
ElectronBuilderConfig --> MacOSSigningEnv : "读取"
ElectronBuilderConfig --> NotarizationEnv : "读取"
```

**图示来源**
- [electron-builder.config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)

**章节来源**
- [electron-builder.config.mjs:175-253](file://apps/desktop/scripts/electron-builder-config.mjs#L175-L253)

### notarytool 封装与公证流程
- 拆分 submit/wait
  - upload：submit --no-wait，包含认证、本地校验、传输与服务端受理
  - wait：轮询直至 Accepted 或 Rejected，记录 submission ID 与状态
- 日志与诊断
  - 记录 notarytool:upload:* 与 notarytool:wait:* 耗时
  - 保留 Apple 状态与诊断信息，包括拒绝结果
  - 凭据脱敏，失败输出包含退出码、信号与标准输出/错误

```mermaid
sequenceDiagram
participant EB as "Electron Builder"
participant NT as "notarytool 封装"
participant XCRUN as "xcrun notarytool"
participant APPLE as "Apple 公证服务"
EB->>NT : runLoggedNotarytool(args)
NT->>XCRUN : notarytool submit --no-wait ...
XCRUN->>APPLE : 上传工件
APPLE-->>XCRUN : submission id
XCRUN-->>NT : JSON(submission.id)
NT->>NT : 记录 notary-submission
NT->>XCRUN : notarytool wait <id> --output-format json
XCRUN->>APPLE : 查询状态
APPLE-->>XCRUN : status=Accepted/Rejected
XCRUN-->>NT : JSON(result)
NT->>NT : 记录 notary-result
NT-->>EB : 返回结果或抛出拒绝错误
```

**图示来源**
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)

**章节来源**
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)

### 环境变量与模板
- 必需字段
  - DSH_DESKTOP_MACOS_SIGNING_IDENTITY：Developer ID Application 签名身份
  - DSH_DESKTOP_MACOS_TEAM_ID：Apple Developer Team ID
  - CSC_LINK：本地 p12 文件路径（必须可读）
  - CSC_KEY_PASSWORD：p12 导出密码（可为空表示未加密）
- 公证凭据三选一
  - APPLE_API_KEY / APPLE_API_KEY_ID / APPLE_API_ISSUER
  - 或使用 Apple ID 或 Keychain Profile（由 electron-builder 支持）

**章节来源**
- [macos-signing.env.example:1-10](file://apps/desktop/config/macos-packaging/macos-signing.env.example#L1-L10)

## 依赖关系分析
- 模块耦合
  - electron-builder-config.mjs 依赖 desktop-release-environment.d.mts 进行环境解析
  - electron-builder-config.mjs 通过 notarytool 封装驱动公证
  - macos-signing-keychain.d.mts 提供钥匙串生命周期，供签名阶段使用
- 外部依赖
  - xcrun notarytool：Apple 公证命令行工具
  - codesign：Apple 代码签名工具
  - @electron/notarize：票据验证与 stapling 责任方

```mermaid
graph LR
EB["electron-builder-config.mjs"] --> ENV["desktop-release-environment.d.mts"]
EB --> NT["logged-notarytool.mjs"]
EB --> KC["macos-signing-keychain.d.mts"]
NT --> XCRUN["xcrun notarytool"]
KC --> CODESIGN["codesign"]
```

**图示来源**
- [electron-builder.config.mjs:50-75](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L75)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)

**章节来源**
- [electron-builder.config.mjs:50-75](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L75)
- [desktop-release-environment.d.mts:1-72](file://apps/desktop/scripts/desktop-release-environment.d.mts#L1-L72)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signing-keychain.d.mts:1-18](file://apps/desktop/scripts/macos-signing-keychain.d.mts#L1-L18)

## 性能考量
- 并行公证决策
  - App 与 DMG 两条产物流并行执行，分别等待公证与钉票完成
- 压缩与体积
  - ZIP 压缩等级可调（0–9），较低等级换取更短构建时间但增大下载体积
  - DMG 使用 ULMO 格式，App 公证归档与 DMG 压缩不受 ZIP 设置影响
- 签名缓存
  - 单架构 Mach-O 签名缓存于目标目录或外置存储，命中时严格校验字节、证书、标识、entitlements、安全时间戳与 hardened runtime
  - 通用二进制每次重新签名；缓存损坏或不安全链接导致构建失败

**章节来源**
- [打包说明（中文）:181-209](file://apps/desktop/packaging/README.zh.md#L181-L209)

## 故障排查指南
- 常见错误与定位
  - 公证拒绝：查看 notarytool wait 返回的 JSON 状态与诊断；确认 submission ID 一致
  - 凭据无效：检查 Apple ID/API Key/Keychain Profile 是否完整且可用
  - 钥匙串问题：确认临时钥匙串已创建、p12 已导入、codesign 已授权；异常终止需清理临时凭据
  - 代理配置：公证代理需禁用 PAC、自动发现、SOCKS 及需要认证的代理；恢复失败时先停止残留公证进程再执行恢复命令
- 验证步骤
  - 手动重复应用检查：提供两个 macOS 身份变量
  - 检查 DMG 签名与 Gatekeeper 评估结果
  - 查看打包运行日志中的事件与脱敏子进程输出

**章节来源**
- [打包说明（中文）:181-209](file://apps/desktop/packaging/README.zh.md#L181-L209)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)

## 结论
DeepSeek Harness macOS 桌面应用通过 Electron Builder 钩子、专用环境解析、临时钥匙串管理与 notarytool 封装，实现了端到端的 Developer ID 签名与 Apple 公证流水线。该方案强调凭据最小化暴露、严格的签名与公证校验、完整的日志与诊断记录，以及在 CI/CD 下的可重复性与安全性。遵循本文的配置与排错建议，可在本地与自托管 runner 上稳定产出可分发的签名与公证产物。

## 附录
- 快速清单
  - 准备 Developer ID Application 证书与私钥（p12）
  - 配置 Team ID 与签名身份
  - 选择一种公证凭据策略（Apple ID / API Key / Keychain Profile）
  - 在 CI 中注入环境变量与证书文件，限制访问权限
  - 构建后检查签名、公证状态与票据
  - 保留运行日志与诊断用于审计与排错

[本节为概念性总结，不直接分析具体源文件]