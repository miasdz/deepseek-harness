# Linux 平台打包

<cite>
**本文引用的文件**
- [apps/desktop/packaging/README.md](file://apps/desktop/packaging/README.md)
- [apps/desktop/scripts/electron-builder-config.mjs](file://apps/desktop/scripts/electron-builder-config.mjs)
- [apps/desktop/scripts/desktop-build-paths.mjs](file://apps/desktop/scripts/desktop-build-paths.mjs)
- [apps/desktop/package.json](file://apps/desktop/package.json)
- [apps/desktop/src/main.ts](file://apps/desktop/src/main.ts)
- [apps/desktop/src/welcome-window.ts](file://apps/desktop/src/welcome-window.ts)
- [apps/desktop/scripts/package-target.ts](file://apps/desktop/scripts/package-target.ts)
- [apps/desktop/scripts/desktop-package-environment.mjs](file://apps/desktop/scripts/desktop-package-environment.mjs)
- [apps/desktop/scripts/prepare-runtime.ts](file://apps/desktop/scripts/prepare-runtime.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与体积优化](#性能与体积优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：命令与适配清单](#附录命令与适配清单)

## 简介
本文件面向在 Linux 上构建和分发 DeepSeek Harness Desktop 的工程师，聚焦本地打包策略、Linux 发行版适配、软件包格式选择（AppImage、deb）、沙箱与服务集成、桌面环境适配、开发调试模式、跨发行版兼容性测试、依赖解析优化与包大小控制。需要特别指出：当前仓库将 Linux 视为“开发构建目标”，而非正式发布目标；发布流水线仅支持 macOS 与 Windows。因此，Linux 打包主要用于本地验证、容器化部署或内部分发，不写入发布通道。

## 项目结构
Desktop 打包由以下关键部分协同完成：
- 打包入口与脚本：通过 package.json 暴露 npm scripts，统一调用打包脚本。
- 目标路径与产物布局：按目标隔离输出、缓存、运行时准备与制品目录。
- electron-builder 配置：定义 AppImage、deb 等 Linux 目标，以及图标、分类、可执行名、元数据等。
- 文档说明：打包流程、版本策略、签名与校验、目录构建、运行时代码完整性检查等。

```mermaid
graph TB
A["package.json<br/>npm scripts"] --> B["scripts/package-target.ts<br/>打包入口"]
B --> C["scripts/electron-builder-config.mjs<br/>electron-builder 配置"]
C --> D["Electron Builder / FPM<br/>生成 AppImage / deb"]
C --> E["desktop-build-paths.mjs<br/>目标路径与缓存"]
E --> F[".desktop-build/targets/linux-x64/<br/>产物与缓存"]
C --> G["资源与元数据<br/>图标/分类/可执行名/extraMetadata"]
```

**图示来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/scripts/electron-builder-config.mjs:50-130](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L130)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/scripts/electron-builder-config.mjs:50-130](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L130)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)

## 核心组件
- 打包脚本与命令
  - package.json 提供 `package:linux:x64` 与 `package:linux:x64:dir` 等命令，用于生成 Linux x64 制品或仅准备应用目录。
  - 这些命令默认以无签名模式运行，适合本地验证与容器内安装。
- 目标路径与缓存
  - 所有目标产物位于 `.desktop-build/targets/linux-x64/`，包括 artifacts、unsigned-artifacts、runtime、dsh、electron 等子目录。
  - 共享下载与 pnpm 缓存可通过环境变量指定绝对路径，避免重复下载与安装。
- electron-builder 配置
  - Linux 目标启用 AppImage 与 deb，设置可执行名、维护者、分类、图标，并为 deb 固定合法的 packageName。
  - extraMetadata 中为 Linux 注入 homepage，以满足 fpm 对项目地址的要求。
  - 更新通道与强制更新策略在 Linux 下被忽略，因为 Linux 不是发布目标。

**章节来源**
- [apps/desktop/package.json:32-45](file://apps/desktop/package.json#L32-L45)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)
- [apps/desktop/scripts/electron-builder-config.mjs:112-130](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L130)
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)

## 架构总览
下图展示从 npm script 到最终 Linux 制品的关键调用链与职责边界。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant NPM as "npm scripts"
participant Pkg as "package-target.ts"
participant EB as "electron-builder-config.mjs"
participant Paths as "desktop-build-paths.mjs"
participant Builder as "Electron Builder/FPM"
participant Out as ".desktop-build/targets/linux-x64"
Dev->>NPM : 执行 package : linux : x64 或 : dir
NPM->>Pkg : 解析参数与环境
Pkg->>Paths : 解析目标路径与缓存
Pkg->>EB : 生成 electron-builder 配置
EB->>Builder : 传入 target=AppImage,deb 及元数据
Builder-->>Out : 产出 AppImage / deb 或目录
Pkg-->>Dev : 输出制品路径与诊断信息
```

**图示来源**
- [apps/desktop/package.json:32-45](file://apps/desktop/package.json#L32-L45)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)
- [apps/desktop/scripts/electron-builder-config.mjs:50-130](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L130)

## 详细组件分析

### Linux 打包配置与产物
- 目标与产物
  - Linux 目标名称为 linux-x64，平台映射为 linux/x64。
  - 产物目录包含 artifacts、unsigned-artifacts、unnotarized-artifacts（macOS 专用）等；Linux 使用 unsigned-artifacts 存放无签名制品。
- 包格式
  - 同时生成 AppImage 与 deb。AppImage 便于单文件分发；deb 便于系统包管理器安装与升级。
- 元数据与桌面集成
  - executableName 固定为 DeepSeek Harness，避免 scoped 包名导致的非法路径。
  - maintainer 与 category 满足 fpm/deb 要求；icon 指向资源中的 PNG，确保 .desktop 文件引用有效图标。
  - extraMetadata.homepage 仅在 Linux 注入，供 fpm 读取。
- 更新与策略
  - Linux 目标不嵌入自动更新与强制更新策略，因为该目标不参与发布通道。

```mermaid
flowchart TD
Start(["开始"]) --> Env["解析环境变量<br/>DSH_DESKTOP_TARGET_PLATFORM=linux<br/>DSH_DESKTOP_TARGET_ARCH=x64"]
Env --> Paths["解析目标路径<br/>.desktop-build/targets/linux-x64"]
Paths --> Config["生成 electron-builder 配置<br/>target=[AppImage, deb]"]
Config --> Meta["注入 extraMetadata<br/>homepage/maintainer/category/icon"]
Meta --> Build["调用 Electron Builder/FPM"]
Build --> Artifacts["输出 AppImage / deb"]
Artifacts --> End(["结束"])
```

**图示来源**
- [apps/desktop/scripts/desktop-build-paths.mjs:94-103](file://apps/desktop/scripts/desktop-build-paths.mjs#L94-L103)
- [apps/desktop/scripts/electron-builder-config.mjs:112-130](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L130)
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)

**章节来源**
- [apps/desktop/scripts/desktop-build-paths.mjs:94-103](file://apps/desktop/scripts/desktop-build-paths.mjs#L94-L103)
- [apps/desktop/scripts/electron-builder-config.mjs:112-130](file://apps/desktop/scripts/electron-builder-config.mjs#L112-L130)
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)

### 网络代理与 NODE_USE_ENV_PROXY 环境变量
- 代理需求背景
  - Linux 打包过程中，Electron 二进制及其子进程通过 Node.js 内置 fetch 机制下载 Electron 发行包、Node 运行时与相关依赖。当构建主机处于企业代理或受限网络环境中时，若未正确传递系统代理设置，会导致下载失败并中断构建。
- NODE_USE_ENV_PROXY 的作用
  - 设置 `NODE_USE_ENV_PROXY=1` 后，Node.js 会在进程启动时读取 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 等环境变量，并将其应用于内置的网络请求。这确保了 Electron 下载器、pnpm 安装过程以及后续的子进程都能遵循系统的代理配置。
- 在 Linux 打包流程中的应用
  - 在 Linux 目标下，打包脚本会继承父进程的代理环境变量。当检测到代理配置存在时，应显式设置 `NODE_USE_ENV_PROXY=1`，以确保整个构建链路（包括 Electron 下载、依赖安装、运行时准备）都能正确使用代理。
  - 对于企业环境中的开发者，建议在构建命令前导出该环境变量：`export NODE_USE_ENV_PROXY=1`，并确保 `HTTP_PROXY` 和 `HTTPS_PROXY` 已正确设置为公司的代理服务器地址。
- 故障排除
  - 如果构建过程中出现网络连接超时或无法访问外部资源的情况，首先检查是否设置了 `NODE_USE_ENV_PROXY=1`，然后验证代理 URL 格式是否正确（应为 `http://host:port` 或 `https://host:port`），最后确认代理服务器允许访问 GitHub Releases 和 npm 注册表。

**章节来源**
- [apps/desktop/scripts/package-target.ts:378-384](file://apps/desktop/scripts/package-target.ts#L378-L384)
- [apps/desktop/scripts/prepare-runtime.ts:23-36](file://apps/desktop/scripts/prepare-runtime.ts#L23-L36)
- [LEARNING-PATH.md:8](file://LEARNING-PATH.md#L8)

### 目录构建与运行时代码完整性
- 目录构建
  - 使用 `package:linux:x64:dir` 仅准备可运行的应用目录，不调用 electron-builder 打包器，便于快速迭代与容器内直接运行。
- 运行时代码完整性
  - 打包前后会校验 dsh 生产闭包、primary-runtime 与 ASAR 完整性，确保未编译 TypeScript、已生成的 Typert 元数据与原生模块可用。
  - Office 转换引擎与 Computer Use 辅助程序按需解包并参与完整性校验。

**章节来源**
- [apps/desktop/package.json:32-45](file://apps/desktop/package.json#L32-L45)
- [apps/desktop/packaging/README.md:212-228](file://apps/desktop/packaging/README.md#L212-L228)
- [apps/desktop/packaging/README.md:249-297](file://apps/desktop/packaging/README.md#L249-L297)

### 本地开发与 HMR、调试模式
- 开发启动
  - 使用 `dev` 或 `start` 脚本启动开发服务器，支持跳过构建直接进入调试。
- 调试端口
  - 主进程、渲染进程与 host 进程分别暴露调试端口，便于浏览器或 IDE 附加调试。
- HMR 支持
  - 客户端与插件体系支持组合式 HMR，可在开发时热重载 UI 与插件逻辑。

**章节来源**
- [apps/desktop/package.json:12-24](file://apps/desktop/package.json#L12-L24)
- [apps/desktop/scripts/dev.ts:32-97](file://apps/desktop/scripts/dev.ts#L32-L97)
- [apps/desktop/scripts/development-app.ts:58-73](file://apps/desktop/scripts/development-app.ts#L58-L73)

### 沙箱、系统服务与桌面环境适配
- 沙箱
  - 打包产物不包含系统级沙箱配置；如需沙箱，建议在容器或 systemd sandbox 中运行。
- 系统服务
  - macOS 提供用户服务脚本；Windows 提供安装器与目录替换逻辑；Linux 侧未提供内置服务脚本，建议结合 systemd 或容器编排。
- 桌面环境
  - deb 与 AppImage 均安装 hicolor 图标集，并通过 .desktop 文件注册菜单项；category 设置为 Development，便于桌面环境归类。
  - electron-builder 的 Linux 配置显式声明 icon 字段后，AppImage 与 deb 会生成基于 productName 的 hicolor 图标集，并在 .desktop 文件中写入 Icon 条目，使启动器显示正确图标。
  - 窗口图标在运行时也针对 Linux 补充：主窗口与欢迎窗口在 Linux 下根据是否打包决定从 process.resourcesPath 或应用根目录 resources 读取 icon.png，并将该图标传给 BrowserWindow，保证窗口标题栏与任务栏图标正常显示。Windows 与 macOS 仍沿用各自平台的嵌入式图标机制，不受此分支影响。

```mermaid
flowchart TD
A["electron-builder Linux 配置"] --> B["声明 icon 字段<br/>指向 resources/icon.png"]
B --> C["生成 hicolor 图标集"]
C --> D[".desktop 文件写入 Icon 条目"]
D --> E["桌面启动器显示应用图标"]
F["运行时创建窗口"] --> G{"是否 Linux"}
G --> |是| H["app.isPackaged ?<br/>process.resourcesPath/icon.png<br/>: app.getAppPath()/resources/icon.png"]
H --> I["BrowserWindow.icon = linuxIcon"]
G --> |否| J["不设置 icon，使用平台默认"]
```

**图示来源**
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)
- [apps/desktop/src/main.ts:268-280](file://apps/desktop/src/main.ts#L268-L280)
- [apps/desktop/src/welcome-window.ts:16-33](file://apps/desktop/src/welcome-window.ts#L16-33)

**章节来源**
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)
- [apps/desktop/packaging/README.md:142-150](file://apps/desktop/packaging/README.md#L142-L150)
- [apps/desktop/packaging/README.md:267-277](file://apps/desktop/packaging/README.md#L267-L277)
- [apps/desktop/src/main.ts:268-280](file://apps/desktop/src/main.ts#L268-L280)
- [apps/desktop/src/welcome-window.ts:16-33](file://apps/desktop/src/welcome-window.ts#L16-33)

### 跨发行版兼容性与依赖解析优化
- 兼容范围
  - Linux 目标为开发构建目标，不进行跨发行版发布；建议在常见发行版（Ubuntu、Debian、Fedora）中进行安装与运行验证。
- 依赖解析
  - 使用独立 pnpm store 与 downloads 缓存，减少重复解析与下载；通过 `DSH_DESKTOP_PACKAGE_CACHE_DIR` 指定绝对路径，提升多任务并发稳定性。
- 包大小控制
  - 通过 electron-builder 的文件过滤与 asarUnpack 策略，剔除源码映射、TypeScript 构建缓存、其他平台的预编译二进制等，保留运行时必需的原生模块与 WASM。

**章节来源**
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)
- [apps/desktop/packaging/README.md:249-259](file://apps/desktop/packaging/README.md#L249-L259)
- [apps/desktop/packaging/README.md:279-297](file://apps/desktop/packaging/README.md#L279-L297)

## 依赖关系分析
- 脚本依赖
  - package.json 的 scripts 依赖 tsx 与 Node 环境，调用 scripts/package-target.ts。
- 配置依赖
  - electron-builder-config.mjs 依赖 desktop-build-paths.mjs 解析目标路径，依赖 installer-locales、policy、update channel 等模块。
- 外部工具
  - Linux 目标依赖 Electron Builder 与 fpm（用于 deb），以及系统提供的 tar、gzip 等基础工具。

```mermaid
graph LR
PkgJSON["package.json<br/>scripts"] --> PkgTS["scripts/package-target.ts"]
PkgTS --> EBConf["scripts/electron-builder-config.mjs"]
EBConf --> Paths["scripts/desktop-build-paths.mjs"]
EBConf --> Tools["Electron Builder / FPM"]
Tools --> Artifacts["AppImage / deb"]
```

**图示来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/scripts/electron-builder-config.mjs:50-130](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L130)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)

**章节来源**
- [apps/desktop/package.json:12-52](file://apps/desktop/package.json#L12-L52)
- [apps/desktop/scripts/electron-builder-config.mjs:50-130](file://apps/desktop/scripts/electron-builder-config.mjs#L50-L130)
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)

## 性能与体积优化
- 并行与缓存
  - 通过独立的 downloads 与 pnpm-store 缓存目录，减少重复下载与解析时间；CI 场景建议复用缓存命名空间。
- 压缩级别
  - Linux 目标未暴露压缩级别开关；若需调整，可在 CI 层通过环境变量覆盖 builder 默认值，但需谨慎评估体积与构建时长权衡。
- 资源裁剪
  - 通过 asar 与 asarUnpack 精确控制打包内容，剔除不必要的 map、tsbuildinfo、第三方平台预编译产物，降低包体与解压开销。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 构建失败
  - 确认 DSH_DESKTOP_TARGET_PLATFORM=linux 与 DSH_DESKTOP_TARGET_ARCH=x64。
  - 检查 DSH_DESKTOP_PACKAGE_CACHE_DIR 是否为非空绝对路径且具备读写权限。
  - **新增** 在企业代理环境中，确保设置 `NODE_USE_ENV_PROXY=1` 并正确配置 `HTTP_PROXY` 和 `HTTPS_PROXY` 环境变量，以避免 Electron 下载失败。
- 安装失败
  - deb 安装前确保系统存在 libgtk-3、libnss3、libxss1 等基础库；AppImage 需保证运行环境具备 FUSE 或采用 --appimage-extract-and-run。
- 图标与菜单缺失
  - 确认 electron-builder 的 Linux 配置包含 icon 字段，并确保资源目录中存在 resources/icon.png。
  - 检查生成的 .desktop 文件是否包含 Categories 与 Icon 字段；如缺失，重新构建 AppImage 或 deb，使 hicolor 图标集与 Icon 条目随包一起安装。
  - 若窗口标题栏或任务栏图标不显示，确认 Linux 下 BrowserWindow 已传入 icon；开发环境应从应用根目录 resources 读取，打包环境应从 process.resourcesPath 读取。
- 更新与策略
  - Linux 目标不嵌入更新通道；如需更新，请通过系统包管理器或自托管镜像进行升级。

**章节来源**
- [apps/desktop/scripts/desktop-build-paths.mjs:62-86](file://apps/desktop/scripts/desktop-build-paths.mjs#L62-L86)
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)
- [apps/desktop/packaging/README.md:249-297](file://apps/desktop/packaging/README.md#L249-L297)
- [apps/desktop/src/main.ts:268-280](file://apps/desktop/src/main.ts#L268-L280)
- [apps/desktop/src/welcome-window.ts:16-33](file://apps/desktop/src/welcome-window.ts#L16-33)

## 结论
Linux 平台在当前仓库中作为开发构建目标，主要服务于本地验证、容器化部署与内部分发。打包流程通过 electron-builder 同时生成 AppImage 与 deb，并在元数据层面完成桌面环境适配。由于不涉及发布通道，Linux 目标不嵌入自动更新与强制更新策略。通过在 electron-builder 配置中声明 icon 字段，AppImage 与 deb 会生成 hicolor 图标集并在 .desktop 文件中写入 Icon 条目；同时在主窗口与欢迎窗口的 Linux 分支中，根据开发或打包环境正确解析 icon.png 并传入 BrowserWindow，从而保证桌面启动器与窗口图标一致显示。建议在常见发行版上进行安装与运行验证，并结合系统服务或容器编排实现沙箱化部署。对于企业代理环境，务必设置 `NODE_USE_ENV_PROXY=1` 以确保 Electron 下载和网络请求能够正确通过代理服务器。

[本节为总结性内容，不直接分析具体文件]

## 附录：命令与适配清单
- 常用命令
  - 生成 Linux x64 制品：`pnpm run package:linux:x64`
  - 仅准备应用目录：`pnpm run package:linux:x64:dir`
  - 检查环境与工具：`pnpm run check:package`
- 环境变量
  - `DSH_DESKTOP_TARGET_PLATFORM=linux`
  - `DSH_DESKTOP_TARGET_ARCH=x64`
  - `DSH_DESKTOP_PACKAGE_CACHE_DIR=/绝对路径/缓存目录`
  - **新增** `NODE_USE_ENV_PROXY=1`（企业代理环境必需）
  - **新增** `HTTP_PROXY=http://proxy-server:port`（企业代理环境必需）
  - **新增** `HTTPS_PROXY=https://proxy-server:port`（企业代理环境必需）
- 适配要点
  - AppImage：单文件分发，适合容器与无包管理器的环境。
  - deb：适合 Ubuntu/Debian 系，配合 apt/dpkg 安装与升级。
  - 桌面集成：确保 electron-builder 的 Linux 配置包含 icon 字段，使 hicolor 图标集与 .desktop 的 Icon 条目随包安装；同时确认 Linux 下 BrowserWindow 已传入图标路径。
  - 依赖库：安装必要的 GTK/NSS/XSS 等运行时库。
  - **新增** 代理配置：在企业环境中，确保设置 `NODE_USE_ENV_PROXY=1` 并正确配置代理环境变量，以避免构建过程中的网络下载失败。

**章节来源**
- [apps/desktop/package.json:32-45](file://apps/desktop/package.json#L32-L45)
- [apps/desktop/scripts/electron-builder-config.mjs:264-280](file://apps/desktop/scripts/electron-builder-config.mjs#L264-L280)
- [apps/desktop/packaging/README.md:212-228](file://apps/desktop/packaging/README.md#L212-L228)
- [apps/desktop/src/main.ts:268-280](file://apps/desktop/src/main.ts#L268-L280)
- [apps/desktop/src/welcome-window.ts:16-33](file://apps/desktop/src/welcome-window.ts#L16-33)
- [LEARNING-PATH.md:8](file://LEARNING-PATH.md#L8)