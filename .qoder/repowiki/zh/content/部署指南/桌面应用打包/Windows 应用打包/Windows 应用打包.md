# Windows 应用打包

<cite>
**本文引用的文件**   
- [apps/desktop/package.json](file://apps/desktop/package.json)
- [apps/desktop/electron-builder.config.mjs](file://apps/desktop/electron-builder.config.mjs)
- [apps/desktop/scripts/package-target.ts](file://apps/desktop/scripts/package-target.ts)
- [apps/desktop/scripts/windows-package-settings.mjs](file://apps/desktop/scripts/windows-package-settings.mjs)
- [.github/workflows/windows-package.yml](file://.github/workflows/windows-package.yml)
- [apps/desktop/config/windows-packaging/test.env.example](file://apps/desktop/config/windows-packaging/test.env.example)
- [apps/desktop/config/windows-packaging/production.env.example](file://apps/desktop/config/windows-packaging/production.env.example)
- [apps/desktop/config/windows-packaging/windows-signing.env.example](file://apps/desktop/config/windows-packaging/windows-signing.env.example)
- [apps/desktop/windows-signing/README.md](file://apps/desktop/windows-signing/README.md)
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

## 简介
本文面向 DeepSeek Harness Windows 桌面应用的 x64 平台打包，聚焦 Electron 构建配置、NSIS 安装器定制、Visual C++ Build Tools 与 Windows SDK 环境要求、数字签名流程（EV 证书、SignTool 工具链与企业证书部署）、安装包资源管理、多语言支持、版本控制策略，以及 GitHub Actions CI/CD 流水线集成、缓存管理与自动化发布脚本。同时提供本地开发环境搭建与常见问题的排查方法。

## 项目结构
Windows 打包相关的关键位置如下：
- 应用包元数据与脚本入口位于 apps/desktop/package.json，包含 Windows x64 打包命令与依赖。
- Electron Builder 配置入口为 apps/desktop/electron-builder.config.mjs，实际工厂函数由 scripts 目录导出。
- 目标打包编排脚本为 apps/desktop/scripts/package-target.ts，负责解析参数、选择目标、调用 electron-builder、处理签名与产物记录。
- Windows 打包设置解析在 apps/desktop/scripts/windows-package-settings.mjs，用于并发与压缩等级校验。
- CI 工作流定义于 .github/workflows/windows-package.yml，驱动 Windows x64 打包、签名、归档与上传。
- 机器级配置模板位于 apps/desktop/config/windows-packaging/*.env.example，包括测试、生产与签名配置。
- Windows 签名与运行器操作说明见 apps/desktop/windows-signing/README.md。

```mermaid
graph TB
A["package.json<br/>脚本入口"] --> B["electron-builder.config.mjs<br/>配置入口"]
B --> C["scripts/package-target.ts<br/>打包编排"]
C --> D["scripts/windows-package-settings.mjs<br/>Windows 设置解析"]
C --> E[".github/workflows/windows-package.yml<br/>CI 工作流"]
C --> F["config/windows-packaging/*.env.example<br/>机器配置模板"]
C --> G["windows-signing/README.md<br/>签名与运行器说明"]
```

**图示来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)
- [apps/desktop/windows-signing/README.md:76-102](file://apps/desktop/windows-signing/README.md#L76-L102)

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)
- [apps/desktop/windows-signing/README.md:76-102](file://apps/desktop/windows-signing/README.md#L76-L102)

## 核心组件
- Electron 构建配置入口：通过 electron-builder.config.mjs 暴露 createElectronBuilderConfig 工厂，统一生成平台无关的配置对象。
- 打包编排脚本：package-target.ts 负责解析命令行参数、选择 win-x64 目标、准备环境变量、调用 electron-builder、执行签名与产物记录。
- Windows 打包设置：windows-package-settings.mjs 解析并发数与压缩等级，并做输入校验。
- CI 工作流：windows-package.yml 定义 workflow_dispatch 触发、参数校验、pnpm 安装、构建检查、安装器构建、产物归档与上传。
- 机器配置模板：test.env.example、production.env.example、windows-signing.env.example 提供公共设置与签名凭据占位。
- 签名与运行器文档：windows-signing/README.md 描述 EV 证书、SignTool、时间戳、失败恢复与签名缓存等流程。

**章节来源**
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/package-target.ts:244-318](file://apps/desktop/scripts/package-target.ts#L244-L318)
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)
- [apps/desktop/windows-signing/README.md:76-102](file://apps/desktop/windows-signing/README.md#L76-L102)

## 架构总览
下图展示 Windows x64 打包从 CI 触发到产物归档的端到端流程，包括环境准备、构建检查、安装器构建、签名、产物记录与归档。

```mermaid
sequenceDiagram
participant User as "用户"
participant GH as "GitHub Actions"
participant Runner as "Windows 打包运行器"
participant Pkg as "package-target.ts"
participant EB as "electron-builder"
participant Sign as "SignTool/EV 令牌"
participant Archive as "归档与上传"
User->>GH : 触发 workflow_dispatch
GH->>Runner : 拉取源码与辅助脚本
Runner->>Pkg : 解析参数并验证环境
Pkg->>EB : 调用 electron-builder (win-x64)
EB-->>Pkg : 输出安装器与 unpacked 应用
Pkg->>Sign : 调用 SignTool 进行签名与时间戳
Sign-->>Pkg : 返回签名结果
Pkg->>Pkg : 写入发布记录与日志
Pkg-->>Archive : 产出可归档的安装器
Archive-->>User : 提供下载链接或制品
```

**图示来源**
- [.github/workflows/windows-package.yml:64-221](file://.github/workflows/windows-package.yml#L64-L221)
- [apps/desktop/scripts/package-target.ts:451-614](file://apps/desktop/scripts/package-target.ts#L451-L614)
- [apps/desktop/windows-signing/README.md:90-102](file://apps/desktop/windows-signing/README.md#L90-L102)

## 详细组件分析

### Windows x64 的 Electron 构建配置
- 配置入口：electron-builder.config.mjs 导出 createElectronBuilderConfig，供 package-target.ts 以 --config 方式传入。
- 目标选择：package-target.ts 将 win-x64 映射为 electron-builder 的 --win --x64 参数，并通过 desktopElectronBuilderArguments 组装完整命令。
- 压缩与并发：Windows 场景下，ELECTRON_BUILDER_COMPRESSION_LEVEL 由 windows-package-settings.mjs 解析并注入；packConcurrency 影响并行打包阶段。
- 输出目录：--dir 模式输出未打包的应用目录，便于调试；正式构建输出 NSIS 安装器与 zip/dmg 等格式。

```mermaid
flowchart TD
Start(["开始"]) --> ParseArgs["解析命令行参数<br/>target=win-x64, unsigned?, dir?"]
ParseArgs --> ResolveTarget["解析目标 win-x64"]
ResolveTarget --> BuildArgs["组装 electron-builder 参数<br/>--win --x64 --publish never"]
BuildArgs --> Compression["读取压缩等级<br/>DSH_DESKTOP_WINDOWS_COMPRESSION_LEVEL"]
Compression --> Concurrency["读取并发限制<br/>DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY"]
Concurrency --> RunEB["执行 electron-builder"]
RunEB --> Output{"是否 --dir?"}
Output --> |是| DirOut["输出 unpacked 应用目录"]
Output --> |否| Installer["输出 NSIS 安装器"]
DirOut --> End(["结束"])
Installer --> End
```

**图示来源**
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)

**章节来源**
- [apps/desktop/electron-builder.config.mjs:1-6](file://apps/desktop/electron-builder.config.mjs#L1-L6)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)

### NSIS 安装器定制与多语言支持
- NSIS 脚本与主题：installer 目录包含 lifecycle.nsh、pages.nsh、theme.nsh、uninstall.nsh 等，用于安装流程、页面与卸载逻辑定制。
- 多语言资源：installer/locales 提供 en_US、zh_CN、ja_JP、fr_FR、de_DE、es_ES、pt_BR、ru_RU 等多语言 JSON 资源，配合 NSIS 实现界面本地化。
- 安装器路径与进度：path.nsh、progress.h、extract-progress.h 等头文件与脚本共同完成路径选择、进度显示与解压报告。

```mermaid
graph LR
A["lifecycle.nsh"] --> B["pages.nsh"]
B --> C["theme.nsh"]
C --> D["uninstall.nsh"]
E["path.nsh"] --> B
F["progress.h"] --> B
G["extract.h"] --> B
H["locales/*.json"] --> B
```

**图示来源**
- [apps/desktop/installer/lifecycle.nsh](file://apps/desktop/installer/lifecycle.nsh)
- [apps/desktop/installer/pages.nsh](file://apps/desktop/installer/pages.nsh)
- [apps/desktop/installer/theme.nsh](file://apps/desktop/installer/theme.nsh)
- [apps/desktop/installer/uninstall.nsh](file://apps/desktop/installer/uninstall.nsh)
- [apps/desktop/installer/path.nsh](file://apps/desktop/installer/path.nsh)
- [apps/desktop/installer/progress.h](file://apps/desktop/installer/progress.h)
- [apps/desktop/installer/extract.h](file://apps/desktop/installer/extract.h)
- [apps/desktop/installer/locales/en_US.json](file://apps/desktop/installer/locales/en_US.json)
- [apps/desktop/installer/locales/zh_CN.json](file://apps/desktop/installer/locales/zh_CN.json)

**章节来源**
- [apps/desktop/installer/lifecycle.nsh](file://apps/desktop/installer/lifecycle.nsh)
- [apps/desktop/installer/pages.nsh](file://apps/desktop/installer/pages.nsh)
- [apps/desktop/installer/theme.nsh](file://apps/desktop/installer/theme.nsh)
- [apps/desktop/installer/uninstall.nsh](file://apps/desktop/installer/uninstall.nsh)
- [apps/desktop/installer/path.nsh](file://apps/desktop/installer/path.nsh)
- [apps/desktop/installer/progress.h](file://apps/desktop/installer/progress.h)
- [apps/desktop/installer/extract.h](file://apps/desktop/installer/extract.h)
- [apps/desktop/installer/locales/en_US.json](file://apps/desktop/installer/locales/en_US.json)
- [apps/desktop/installer/locales/zh_CN.json](file://apps/desktop/installer/locales/zh_CN.json)

### Visual C++ Build Tools 与 Windows SDK 配置
- 工具链前置检查：package-target.ts 在打包前调用 requireDesktopToolchain，确保 Windows 构建主机具备必要的编译工具链。
- 运行器启动检查：windows-signing/README.md 指出 runner 启动脚本会检查 PowerShell、Node、Python、Git、tar 与 Visual C++ 工具；CI 的 --check 步骤进一步验证工具链可用性。
- 建议环境：确保 PATH 中包含 Visual C++ Build Tools 与 Windows SDK 的编译器与链接器，避免原生模块与 Electron 预编译二进制不匹配。

**章节来源**
- [apps/desktop/scripts/package-target.ts:390-395](file://apps/desktop/scripts/package-target.ts#L390-L395)
- [apps/desktop/windows-signing/README.md:31-47](file://apps/desktop/windows-signing/README.md#L31-L47)

### 数字签名流程（EV 证书、SignTool 与企业证书部署）
- 证书与工具配置：windows-signing.env.example 提供 DSH_DESKTOP_WINDOWS_CER_FILE、DSH_DESKTOP_WINDOWS_SIGNTOOL、DSH_DESKTOP_WINDOWS_KEY_CONTAINER、DSH_DESKTOP_WINDOWS_TOKEN_PIN 占位。
- 签名钩子与时戳：README.md 说明 electron-builder 钩子调用 CRLF 的 scripts/windows-sign.cmd，使用 SignTool 进行 SHA-256 签名，随后完成 RFC 3161 时间戳。
- 安全隔离：包装脚本对 DSH_DESKTOP_WINDOWS_* 字段进行隔离传递，仅向签名阶段注入必要字段，并在 SignTool 启动前清理敏感环境变量。
- 失败恢复与互斥：硬件签名失败时停止批次，保留审计记录；尝试互斥文件防止重复硬件访问；签名缓存用于加速运行时签名。

```mermaid
sequenceDiagram
participant Pkg as "package-target.ts"
participant Hook as "electron-builder 钩子"
participant ST as "SignTool"
participant TS as "时间戳服务"
participant Cache as "签名缓存"
Pkg->>Hook : 传递 artifact 与签名参数
Hook->>ST : 执行 /f + /kc "[PIN]=container" + SHA-256
ST-->>Hook : 返回签名结果
Hook->>TS : 提交 RFC 3161 时间戳请求
TS-->>Hook : 返回时间戳
Hook->>Cache : 更新签名缓存条目
Hook-->>Pkg : 返回已签名产物
```

**图示来源**
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)
- [apps/desktop/windows-signing/README.md:90-102](file://apps/desktop/windows-signing/README.md#L90-L102)
- [apps/desktop/scripts/package-target.ts:484-518](file://apps/desktop/scripts/package-target.ts#L484-L518)

**章节来源**
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)
- [apps/desktop/windows-signing/README.md:90-102](file://apps/desktop/windows-signing/README.md#L90-L102)
- [apps/desktop/scripts/package-target.ts:484-518](file://apps/desktop/scripts/package-target.ts#L484-L518)

### 安装包资源管理与版本控制策略
- 版本来源：package.json 中的 version 作为产品版本；CI 支持 follow-dsh、build-number、manual 等版本模式，最终写入发布记录。
- 发布记录：package-target.ts 在成功构建后写入 desktopBuildRecordFilename 对应的 JSON，包含 target、version、channel、publicUrl 与 commit 信息。
- 通道与升级：test.env.example 与 production.env.example 分别配置 DSH_DESKTOP_AUTO_UPDATE_ENV 与强制更新配置，决定客户端升级通道与来源。

```mermaid
flowchart TD
V["package.json.version"] --> M["CI 版本模式解析"]
M --> R["resolveRequestedBuildVersion"]
R --> W["写入发布记录<br/>schemaVersion/target/version/channel/publicUrl/commit"]
W --> U["自动更新配置<br/>DSH_DESKTOP_AUTO_UPDATE_ENV"]
```

**图示来源**
- [apps/desktop/package.json:1-10](file://apps/desktop/package.json#L1-L10)
- [apps/desktop/scripts/package-target.ts:158-184](file://apps/desktop/scripts/package-target.ts#L158-L184)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)

**章节来源**
- [apps/desktop/package.json:1-10](file://apps/desktop/package.json#L1-L10)
- [apps/desktop/scripts/package-target.ts:158-184](file://apps/desktop/scripts/package-target.ts#L158-L184)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)

### CI/CD 流水线集成（GitHub Actions）
- 触发与参数：workflow_dispatch 支持 source_ref、preset、update_channel、version_mode、signing、cache_namespace 等参数。
- 环境准备：checkout 工作区、安装 pnpm 与 Node、配置持久化 pnpm store、冻结依赖安装。
- 构建检查与构建：先执行 --check 验证环境与工具链，再执行实际构建；根据 signing 决定是否跳过签名。
- 归档与上传：成功后将完整包移出工作区并归档，命名包含签名模式、版本号与 run id。

```mermaid
flowchart TD
Trigger["workflow_dispatch"] --> Checkout["检出源码与辅助脚本"]
Checkout --> Setup["安装 pnpm/Node 并配置缓存"]
Setup --> Check["执行 --check 验证环境与工具链"]
Check --> Build["执行安装器构建"]
Build --> Retain["保留完整包并归档"]
Retain --> Upload["上传制品"]
```

**图示来源**
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)

**章节来源**
- [.github/workflows/windows-package.yml:1-279](file://.github/workflows/windows-package.yml#L1-L279)

### 本地开发环境搭建指南
- 安装依赖：在项目根目录执行 pnpm install --frozen-lockfile。
- 构建与打包：
  - 构建官方产物：pnpm --dir apps/desktop run build:official
  - 打包 Windows x64：pnpm --dir apps/desktop run package:win:x64
  - 仅检查环境与工具链：pnpm --dir apps/desktop run check:package:win:x64
  - 输出未打包目录：pnpm --dir apps/desktop run package:win:x64:dir
- 本机签名：如需本地签名，复制 windows-signing.env.example 并填写证书与 SignTool 路径，然后执行带签名的打包命令。

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)

## 依赖关系分析
- package.json 声明了 electron-builder、app-builder-lib、electron 等关键依赖，并提供 Windows x64 打包脚本。
- package-target.ts 依赖 electron-builder 命令行接口与 scripts 下的多个辅助模块（如 windows-package-settings.mjs）。
- CI 工作流依赖 pnpm/action-setup、actions/setup-node 与 actions/checkout，确保 Node 与 pnpm 可用。

```mermaid
graph TB
P["package.json"] --> EB["electron-builder"]
P --> AB["app-builder-lib"]
P --> EL["electron"]
T["package-target.ts"] --> EB
T --> WS["windows-package-settings.mjs"]
W["windows-package.yml"] --> PNPM["pnpm/action-setup"]
W --> NODE["actions/setup-node"]
W --> CO["actions/checkout"]
```

**图示来源**
- [apps/desktop/package.json:54-107](file://apps/desktop/package.json#L54-L107)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [.github/workflows/windows-package.yml:141-170](file://.github/workflows/windows-package.yml#L141-L170)

**章节来源**
- [apps/desktop/package.json:54-107](file://apps/desktop/package.json#L54-L107)
- [apps/desktop/scripts/package-target.ts:296-318](file://apps/desktop/scripts/package-target.ts#L296-L318)
- [.github/workflows/windows-package.yml:141-170](file://.github/workflows/windows-package.yml#L141-L170)

## 性能考虑
- 压缩等级：DSH_DESKTOP_WINDOWS_COMPRESSION_LEVEL 取值 0–9，默认 3；更高值提升压缩比但增加打包时间。
- 并发限制：DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY 控制 tarball 打包并发；DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_CONCURRENCY 控制签名缓存恢复并发（1–8）。
- 缓存策略：签名缓存按摘要与证书指纹匹配，命中则跳过硬件签名；迁移与维护需在同一账户下进行。

**章节来源**
- [apps/desktop/scripts/windows-package-settings.mjs:1-24](file://apps/desktop/scripts/windows-package-settings.mjs#L1-L24)
- [apps/desktop/windows-signing/README.md:114-130](file://apps/desktop/windows-signing/README.md#L114-L130)

## 故障排除指南
- 工具链缺失：若 --check 失败，检查 Visual C++ Build Tools 与 Windows SDK 是否在 PATH；确认 PowerShell 7、Node、Python、Git、tar 可用。
- 签名失败：出现“无可用私钥”等错误时，立即停止所有签名尝试，检查证书、容器、PIN 与令牌状态；不要重复尝试以免耗尽 PIN 重试次数。
- 互斥与审计：硬件签名失败会保留 attempt.json 与审计记录；管理员需显式授权恢复，登录令牌或更换 PIN 不会自动清除互斥。
- 缓存问题：签名缓存条目无效时会阻止硬件签名；使用维护命令检查结构完整性与计数，必要时迁移或清理。

**章节来源**
- [apps/desktop/windows-signing/README.md:104-130](file://apps/desktop/windows-signing/README.md#L104-L130)

## 结论
Windows x64 平台的 Electron 应用打包通过 electron-builder 与自定义脚本协同完成，结合 NSIS 安装器定制、多语言资源与严格的签名流程，确保产物可信与可追溯。CI 流水线提供参数化构建、缓存优化与制品归档，企业级 EV 证书与 SignTool 工具链保障发布质量。遵循本文的环境准备、配置与排障建议，可在本地与 CI 中稳定构建与发布 DeepSeek Harness Windows 桌面应用。