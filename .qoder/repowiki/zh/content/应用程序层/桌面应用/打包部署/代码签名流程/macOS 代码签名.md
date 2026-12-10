# macOS 代码签名

<cite>
**本文引用的文件**   
- [macos-signing-keychain.mjs](file://apps/desktop/scripts/macos-signing-keychain.mjs)
- [verify-macos-signature.mjs](file://apps/desktop/scripts/verify-macos-signature.mjs)
- [notarize-macos.mjs](file://apps/desktop/scripts/notarize-macos.mjs)
- [logged-notarytool.mjs](file://apps/desktop/scripts/logged-notarytool.mjs)
- [macos-entitlements.plist](file://apps/desktop/scripts/macos-entitlements.plist)
- [jit-entitlements.plist](file://apps/desktop/scripts/jit-entitlements.plist)
- [node-x64-entitlements.plist](file://apps/desktop/scripts/node-x64-entitlements.plist)
- [macos-signature-cache.ts](file://apps/desktop/scripts/macos-signature-cache.ts)
- [macos-signature-cache-directory.mjs](file://apps/desktop/scripts/macos-signature-cache-directory.mjs)
- [package-macos.ts](file://apps/desktop/scripts/package-macos.ts)
- [notarize-macos-disk-images.mjs](file://apps/desktop/scripts/notarize-macos-disk-images.mjs)
- [desktop-release-environment.mjs](file://apps/desktop/scripts/desktop-release-environment.mjs)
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
本文件面向 macOS 桌面应用的开发者与发布工程师，系统化说明仓库中 macOS 代码签名、公证与缓存机制的实现方式与安全要点。内容涵盖：
- 安全机制与重要性：强制运行时签名、时间戳、 hardened runtime、团队身份校验、Gatekeeper 验证。
- 证书与环境：Developer ID 证书在构建期的导入、隔离与清理；签名身份与团队标识的解析与校验。
- 权限配置（entitlements）：JIT、内存执行、音频输入等常见权限及其适用场景。
- 时间戳服务器：通过 codesign 的 --timestamp 启用 Apple 时间戳服务，确保证书过期后仍可被信任。
- 公证流程：App Store Connect API 密钥或 App Specific Password 两种认证模式；提交、等待、票据装订与 Gatekeeper 验收。
- 签名缓存：基于内容哈希与策略键的原子化缓存，提升重复构建性能并保证一致性。
- CI/CD 自动化：环境变量驱动、步骤计时与事件记录、并发通道与失败聚合。
- 常见问题与最佳实践：错误诊断、证书轮换、最小权限原则与密钥管理。

## 项目结构
与 macOS 签名相关的脚本集中在 apps/desktop/scripts 下，按职责划分为：
- 签名环境准备：临时 keychain 创建、证书导入、搜索列表扩展、子进程隔离。
- 签名与验证：codesign 调用封装、运行时签名属性校验、应用与磁盘镜像验证。
- 公证适配：notarytool 包装、提交与等待分离、凭据脱敏、事件日志。
- 权限清单：entitlements plist 定义与应用范围。
- 签名缓存：内容寻址存储、策略键、原子替换与容量修剪。
- 打包编排：并行 ZIP/DMG 通道、公证与验证钩子、产物归档。

```mermaid
graph TB
A["打包入口<br/>package-macos.ts"] --> B["签名环境准备<br/>macos-signing-keychain.mjs"]
A --> C["签名与验证<br/>verify-macos-signature.mjs"]
A --> D["公证适配<br/>notarize-macos.mjs"]
D --> E["notarytool 包装器<br/>logged-notarytool.mjs"]
A --> F["签名缓存<br/>macos-signature-cache.ts"]
F --> G["缓存目录校验<br/>macos-signature-cache-directory.mjs"]
A --> H["环境解析<br/>desktop-release-environment.mjs"]
C --> I["权限清单<br/>macos-entitlements.plist / jit-entitlements.plist / node-x64-entitlements.plist"]
A --> J["DMG 公证钩子<br/>notarize-macos-disk-images.mjs"]
```

**图示来源** 
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)
- [macos-entitlements.plist:1-15](file://apps/desktop/scripts/macos-entitlements.plist#L1-L15)
- [jit-entitlements.plist:1-4](file://apps/desktop/scripts/jit-entitlements.plist#L1-L4)
- [node-x64-entitlements.plist:1-4](file://apps/desktop/scripts/node-x64-entitlements.plist#L1-L4)
- [notarize-macos-disk-images.mjs:1-31](file://apps/desktop/scripts/notarize-macos-disk-images.mjs#L1-L31)

**章节来源**
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)

## 核心组件
- 签名环境准备：为单次构建创建临时 keychain，导入 PKCS#12 证书，设置仅允许 codesign/productbuild 访问，将新 keychain 插入用户搜索列表首位，并在完成后恢复原列表并删除临时 keychain。
- 签名与验证：封装 codesign 调用，强制使用运行时选项与时间戳；校验签名权威、团队标识、时间戳与 hardened runtime 标志；提供应用、运行时二进制、磁盘镜像及已公证产物的验证函数。
- 公证适配：将 electron-notarize 的 submit/wait 拆分为独立阶段，记录上传与等待事件，保留凭据脱敏后的诊断输出，确保失败时仍返回不记入成功的 JSON 以便上层处理。
- 权限清单：为应用、Node 原生模块与 JIT 相关组件分别提供 entitlements，遵循最小权限原则按需开启。
- 签名缓存：以“输入内容 + 文件权限 + 签名策略”生成稳定键，命中则复用已签名副本，未命中则签名并原子写入缓存；支持按大小阈值修剪。
- 打包编排：复制应用至 ZIP 与 DMG 两条通道，并行公证与构建，最终合并产物并再次校验更新配置与签名。

**章节来源**
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-entitlements.plist:1-15](file://apps/desktop/scripts/macos-entitlements.plist#L1-L15)
- [jit-entitlements.plist:1-4](file://apps/desktop/scripts/jit-entitlements.plist#L1-L4)
- [node-x64-entitlements.plist:1-4](file://apps/desktop/scripts/node-x64-entitlements.plist#L1-L4)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)

## 架构总览
下图展示从打包入口到公证落盘的端到端流程，包括并行通道、凭据传递、事件记录与最终验证。

```mermaid
sequenceDiagram
participant Build as "打包编排<br/>package-macos.ts"
participant Keychain as "签名环境<br/>macos-signing-keychain.mjs"
participant Signer as "签名与验证<br/>verify-macos-signature.mjs"
participant Notarizer as "公证适配<br/>notarize-macos.mjs"
participant Notarytool as "notarytool 包装<br/>logged-notarytool.mjs"
participant Apple as "Apple 公证服务"
participant Cache as "签名缓存<br/>macos-signature-cache.ts"
Build->>Keychain : 创建临时 keychain 并导入证书
Keychain-->>Build : 暴露 CSC_KEYCHAIN 与受限子进程环境
Build->>Signer : 校验应用与二进制签名
Signer->>Cache : 尝试命中签名缓存
Cache-->>Signer : 命中/未命中
Signer->>Signer : 必要时调用 codesign含 --timestamp 与 runtime
Build->>Notarizer : 并行提交 ZIP/DMG 公证
Notarizer->>Notarytool : 拆分 submit 与 wait
Notarytool->>Apple : 上传工件并等待结果
Apple-->>Notarytool : 返回提交 ID 与状态
Notarytool-->>Notarizer : 记录事件并返回 JSON
Notarizer-->>Build : 完成公证与票据装订
Build->>Signer : 最终验证应用与磁盘镜像
```

**图示来源** 
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)

## 详细组件分析

### 签名环境与证书生命周期
- 临时 keychain：每次构建创建独立 keychain，随机密码保护，仅对 codesign/productbuild 授权，避免泄露到其他工具。
- 证书导入：从 CSC_LINK 指定的 PKCS#12 文件导入，使用 CSC_KEY_PASSWORD 解锁，并将 keychain 插入用户搜索列表首位，确保 codesign 可解析身份。
- 清理与恢复：无论成功或异常退出，均恢复原始 keychain 搜索列表并删除临时 keychain；临时目录在 finally 中递归清理。
- 子进程隔离：向子任务仅传递 CSC_KEYCHAIN，移除 CSC_LINK 与 CSC_KEY_PASSWORD，降低凭据泄漏面。

```mermaid
flowchart TD
Start(["开始"]) --> Create["创建临时 keychain 并设置密码"]
Create --> Unlock["解锁 keychain"]
Unlock --> Import["导入证书并授权 codesign/productbuild"]
Import --> SearchList["将 keychain 插入用户搜索列表首位"]
SearchList --> Probe["探针文件签名与严格验证"]
Probe --> RunAction["执行签名工作仅暴露 CSC_KEYCHAIN"]
RunAction --> Restore["恢复原始 keychain 搜索列表"]
Restore --> Delete["删除临时 keychain 与目录"]
Delete --> End(["结束"])
```

**图示来源** 
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)

**章节来源**
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)

### 签名与验证
- 运行时签名：对 Mach-O 二进制使用 --options runtime 与 --timestamp，确保启用 hardened runtime 并携带安全时间戳。
- 身份校验：断言 Authority 包含 Developer ID Application 前缀与预期签名身份，TeamIdentifier 匹配预期团队。
- 深度验证：对 .app 使用 --deep --strict，对磁盘镜像单独验证签名与 Gatekeeper 安装类型。
- 公证产物验证：stapler validate 与 spctl assess 双重确认票据与 Gatekeeper 接受状态。

```mermaid
flowchart TD
S(["输入路径"]) --> V1["codesign --verify --strict"]
V1 --> D1["codesign --display --verbose=4"]
D1 --> Check{"权威/团队/时间戳/runtime 标志齐全？"}
Check --> |否| Fail["抛出签名不匹配或缺失属性错误"]
Check --> |是| Pass["通过运行时签名校验"]
Pass --> App{"是否 .app 或 .dmg？"}
App --> |.app| Deep["--deep --strict 验证应用"]
App --> |.dmg| Img["验证磁盘镜像签名"]
Deep --> Staple["stapler validate 与 spctl assess"]
Img --> Staple
Staple --> Done(["完成"])
```

**图示来源** 
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)

**章节来源**
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)

### 公证流程与凭据管理
- 凭据模式：
  - App Store Connect API 密钥：APPLE_API_KEY、APPLE_API_KEY_ID、APPLE_API_ISSUER。
  - App Specific Password：APPLE_ID、APPLE_APP_SPECIFIC_PASSWORD、APPLE_TEAM_ID。
  - Keychain Profile：APPLE_KEYCHAIN_PROFILE（可选 APPLE_KEYCHAIN）。
- 提交流程：notarize-macos 调用 @electron/notarize，注入 logged-notarytool 作为 notarytoolPath。
- 阶段拆分：logged-notarytool 将 submit 与 wait 分离，记录上传与等待事件，失败时仍返回 JSON 供上层诊断。
- 凭据脱敏：AUTH_FLAGS 白名单过滤敏感参数，日志与事件记录中屏蔽凭据值。

```mermaid
sequenceDiagram
participant Pkg as "打包编排"
participant Notarize as "notarize-macos.mjs"
participant Wrapper as "logged-notarytool.mjs"
participant Xcrun as "xcrun notarytool"
participant Apple as "Apple 公证服务"
Pkg->>Notarize : notarize({ appPath, credentials })
Notarize->>Wrapper : runLoggedNotarytool(args)
Wrapper->>Xcrun : submit --no-wait
Xcrun->>Apple : 上传工件
Apple-->>Xcrun : 返回 submission id
Xcrun-->>Wrapper : JSON 提交结果
Wrapper->>Xcrun : wait --output-format json
Xcrun->>Apple : 查询状态
Apple-->>Xcrun : Accepted/Rejected
Xcrun-->>Wrapper : 结果 JSON
Wrapper-->>Notarize : 返回结果失败仍返回 JSON
Notarize-->>Pkg : 完成公证与票据装订
```

**图示来源** 
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)

**章节来源**
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)

### 权限配置（entitlements）
- 应用级权限：JIT、无符号可执行内存、禁用库验证、音频输入。
- Node 原生模块：JIT 与无符号可执行内存，满足动态加载与 JIT 编译需求。
- JIT 专用：仅开启 JIT，适用于仅需 JIT 的场景以减少权限面。

建议：
- 仅在确实需要时开启 disable-library-validation 与 allow-unsigned-executable-memory。
- 优先使用最小权限集合，避免过度授权导致运行时限制放宽。

**章节来源**
- [macos-entitlements.plist:1-15](file://apps/desktop/scripts/macos-entitlements.plist#L1-L15)
- [node-x64-entitlements.plist:1-4](file://apps/desktop/scripts/node-x64-entitlements.plist#L1-L4)
- [jit-entitlements.plist:1-4](file://apps/desktop/scripts/jit-entitlements.plist#L1-L4)

### 签名缓存机制
- 键生成：输入文件 SHA-256 + 文件权限位 + 签名策略字符串，生成稳定键。
- 命中逻辑：存在且 record.json 与 payload 校验通过则直接复用。
- 未命中逻辑：拷贝私有副本签名，验证通过后原子写入缓存（staging + rename），避免部分写入。
- 容量管理：按 mtime 排序，超过 1 GiB 预算后删除最旧条目。
- 目录校验：要求绝对路径、非符号链接、当前用户私有权限（0700）、可读可写可执行。

```mermaid
flowchart TD
In(["输入文件"]) --> Hash["计算输入哈希与权限位"]
Hash --> Key["生成稳定键schema+input+mode+policy"]
Key --> Exists{"缓存命中？"}
Exists --> |是| Read["读取 record.json 与 payload"]
Read --> Verify["校验 payload 哈希与签名"]
Verify --> Copy["复制候选副本"]
Exists --> |否| Copy["拷贝私有副本"]
Copy --> Sign["执行签名"]
Sign --> Verify
Verify --> Atomic["原子写入缓存staging + rename"]
Atomic --> Prune["按大小阈值修剪缓存"]
Prune --> Out(["输出已签名副本"])
```

**图示来源** 
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)

**章节来源**
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)

### 打包编排与并行通道
- 双通道：ZIP 与 DMG 并行公证与构建，任一失败即聚合错误。
- 预检：复制应用副本后校验自动更新配置与签名。
- 公证：ZIP 通道先公证再构建；DMG 通道先构建再公证。
- 收尾：合并产物、校验文件大小与存在性、重命名回目标目录并清理临时目录。

```mermaid
flowchart TD
Start(["开始"]) --> Prep["准备临时目录与副本"]
Prep --> PreCheck["校验更新配置与签名"]
PreCheck --> Parallel{"并行通道"}
Parallel --> |ZIP| ZipLane["公证 ZIP 应用 → 构建 ZIP"]
Parallel --> |DMG| DmgLane["构建 DMG → 公证 DMG"]
ZipLane --> Merge["合并产物与元数据"]
DmgLane --> Merge
Merge --> Final["最终签名与更新配置校验"]
Final --> End(["结束"])
```

**图示来源** 
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)

**章节来源**
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)

### 环境解析与变量契约
- 应用标识：DSH_DESKTOP_APP_ID，反向 DNS 格式校验。
- 签名身份：DSH_DESKTOP_MACOS_SIGNING_IDENTITY 与 DSH_DESKTOP_MACOS_TEAM_ID，团队 ID 必须为 10 位大写字母或数字。
- 公证凭据：三选一模式（API 密钥、App Specific Password、Keychain Profile），缺失任一必填项会抛出明确错误。
- NPM 源：DSH_DESKTOP_NPM_REGISTRY 仅允许 HTTPS origin，不含用户名、密码、路径、查询或片段。

**章节来源**
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)

## 依赖关系分析
- package-macos.ts 依赖 verify-macos-signature.mjs、notarize-macos.mjs、desktop-release-environment.mjs。
- notarize-macos.mjs 依赖 logged-notarytool.mjs 与 packaging-step.mjs。
- verify-macos-signature.mjs 依赖 desktop-release-environment.mjs 与 desktop-package-environment.mjs。
- macos-signature-cache.ts 与 macos-signature-cache-directory.mjs 共同约束缓存目录与策略键。

```mermaid
graph LR
P["package-macos.ts"] --> V["verify-macos-signature.mjs"]
P --> N["notarize-macos.mjs"]
P --> E["desktop-release-environment.mjs"]
N --> L["logged-notarytool.mjs"]
V --> E
C["macos-signature-cache.ts"] --> D["macos-signature-cache-directory.mjs"]
```

**图示来源** 
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)

**章节来源**
- [package-macos.ts:1-136](file://apps/desktop/scripts/package-macos.ts#L1-L136)
- [notarize-macos.mjs:1-16](file://apps/desktop/scripts/notarize-macos.mjs#L1-L16)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [desktop-release-environment.mjs:1-122](file://apps/desktop/scripts/desktop-release-environment.mjs#L1-L122)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)

## 性能考虑
- 签名缓存：命中后可跳过耗时签名与验证，显著缩短重复构建时间；原子写入避免并发竞争导致的损坏。
- 并行通道：ZIP 与 DMG 公证与构建并行执行，缩短整体流水线时长。
- 事件记录：packagingStep 与 recordPackagingEvent 提供阶段计时与审计，便于定位瓶颈。
- 缓存修剪：按大小阈值清理旧条目，防止磁盘膨胀影响后续构建。

[本节为通用指导，无需特定文件引用]

## 故障排查指南
- 签名不匹配或缺少运行时属性：
  - 检查 codesign 输出中的 Authority、TeamIdentifier、Timestamp 与 flags=runtime。
  - 确认使用了正确的 signingIdentity 与 teamId，并通过 assertMacOSSignatureDetails/assertMacOSRuntimeSignatureDetails 校验。
- 无法找到 keychain 或证书：
  - 确保通过 withMacOSSigningKeychain 初始化，CSC_KEYCHAIN 已设置，且 keychain 位于用户搜索列表首位。
- 公证失败或等待超时：
  - 查看 logged-notarytool 记录的 events.jsonl，确认提交 ID 有效且状态为 Accepted。
  - 检查凭据模式是否正确（API 密钥 vs App Specific Password vs Keychain Profile）。
- 缓存损坏或权限错误：
  - 校验缓存目录是否为绝对路径、非符号链接、当前用户私有权限（0700）。
  - 若 record.json 或 payload 哈希不一致，删除对应条目重试。
- 代理与网络问题：
  - 公证与下载依赖系统代理；确保 PAC、自动发现、SOCKS 与认证代理已正确配置或禁用。

**章节来源**
- [verify-macos-signature.mjs:1-215](file://apps/desktop/scripts/verify-macos-signature.mjs#L1-L215)
- [macos-signing-keychain.mjs:1-86](file://apps/desktop/scripts/macos-signing-keychain.mjs#L1-L86)
- [logged-notarytool.mjs:1-88](file://apps/desktop/scripts/logged-notarytool.mjs#L1-L88)
- [macos-signature-cache.ts:1-122](file://apps/desktop/scripts/macos-signature-cache.ts#L1-L122)
- [macos-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/macos-signature-cache-directory.mjs#L1-L39)

## 结论
该实现以严格的凭据隔离、显式的环境契约、细粒度的权限清单与内容寻址的签名缓存为核心，构建了高可靠、可审计、高性能的 macOS 签名与公证流水线。通过并行通道与事件记录，既提升了吞吐又保留了完整的诊断信息。遵循最小权限原则与证书轮换最佳实践，可进一步降低安全风险并提高发布稳定性。

[本节为总结，无需特定文件引用]

## 附录
- 常见环境变量
  - DSH_DESKTOP_APP_ID：应用标识。
  - DSH_DESKTOP_MACOS_SIGNING_IDENTITY：Developer ID 签名身份（不含前缀）。
  - DSH_DESKTOP_MACOS_TEAM_ID：Apple Team ID。
  - APPLE_API_KEY / APPLE_API_KEY_ID / APPLE_API_ISSUER：App Store Connect API 密钥。
  - APPLE_ID / APPLE_APP_SPECIFIC_PASSWORD / APPLE_TEAM_ID：App Specific Password。
  - APPLE_KEYCHAIN_PROFILE / APPLE_KEYCHAIN：Keychain Profile。
  - DSH_DESKTOP_MACOS_SIGNATURE_CACHE_DIR：签名缓存目录（可选）。
- 最佳实践
  - 使用 API 密钥而非长期密码，定期轮换。
  - 仅开启必要 entitlements，避免 disable-library-validation 滥用。
  - 在 CI 中固定签名身份与团队 ID，禁止动态变更。
  - 使用临时 keychain 与子进程隔离，避免凭据泄露。
  - 启用时间戳与 hardened runtime，确保未来兼容性。

[本节为补充说明，无需特定文件引用]