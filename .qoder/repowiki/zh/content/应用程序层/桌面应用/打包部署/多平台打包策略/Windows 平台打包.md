# Windows 平台打包

<cite>
**本文引用的文件**
- [apps/desktop/windows-signing/README.md](file://apps/desktop/windows-signing/README.md)
- [apps/desktop/scripts/windows-sign.mjs](file://apps/desktop/scripts/windows-sign.mjs)
- [apps/desktop/scripts/windows-timestamp.mjs](file://apps/desktop/scripts/windows-timestamp.mjs)
- [apps/desktop/config/windows-packaging/production.env.example](file://apps/desktop/config/windows-packaging/production.env.example)
- [apps/desktop/config/windows-packaging/test.env.example](file://apps/desktop/config/windows-packaging/test.env.example)
- [apps/desktop/config/windows-packaging/windows-signing.env.example](file://apps/desktop/config/windows-packaging/windows-signing.env.example)
- [apps/desktop/installer/lifecycle.nsh](file://apps/desktop/installer/lifecycle.nsh)
- [apps/desktop/installer/uninstall.nsh](file://apps/desktop/installer/uninstall.nsh)
- [apps/desktop/scripts/test-windows-installer.mjs](file://apps/desktop/scripts/test-windows-installer.mjs)
- [apps/desktop/tests/windows-sign.spec.ts](file://apps/desktop/tests/windows-sign.spec.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与压缩优化](#性能与压缩优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：构建脚本示例与环境变量](#附录构建脚本示例与环境变量)

## 简介
本文件面向 Windows 平台的桌面应用打包，覆盖从安装包制作、数字签名、时间戳服务到更新机制的完整流程。重点说明 NSIS 安装程序配置、数字证书管理、签名缓存优化、主运行时签名、依赖库处理、卸载程序生成，以及 Windows 安全策略、UAC 提权和企业部署注意事项。同时给出并行签名处理、错误恢复机制、压缩优化和常见问题的解决方案。

## 项目结构
Windows 打包相关代码主要分布在以下位置：
- 打包配置与环境模板：`apps/desktop/config/windows-packaging/*`
- 签名与时间戳实现：`apps/desktop/scripts/windows-sign.mjs`、`apps/desktop/scripts/windows-timestamp.mjs`
- NSIS 安装器与卸载逻辑：`apps/desktop/installer/*.nsh`
- 安装器测试与引导签名注入：`apps/desktop/scripts/test-windows-installer.mjs`、`apps/desktop/tests/windows-sign.spec.ts`
- 签名与运行器操作规范：`apps/desktop/windows-signing/README.md`

```mermaid
graph TB
A["打包配置<br/>production.env / test.env"] --> B["NSIS 安装器<br/>lifecycle.nsh / uninstall.nsh"]
C["签名工具链<br/>windows-sign.mjs"] --> D["时间戳完成器<br/>windows-timestamp.mjs"]
E["安装器测试<br/>test-windows-installer.mjs"] --> F["引导签名注入<br/>installWindowsNsisBootstrapSigner"]
G["签名规范文档<br/>windows-signing/README.md"] --> C
G --> D
H["签名行为测试<br/>windows-sign.spec.ts"] --> F
```

**图示来源**
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/tests/windows-sign.spec.ts:328-370](file://apps/desktop/tests/windows-sign.spec.ts#L328-L370)
- [apps/desktop/windows-signing/README.md:1-147](file://apps/desktop/windows-signing/README.md#L1-L147)

**章节来源**
- [apps/desktop/windows-signing/README.md:1-147](file://apps/desktop/windows-signing/README.md#L1-L147)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/tests/windows-sign.spec.ts:328-370](file://apps/desktop/tests/windows-sign.spec.ts#L328-L370)

## 核心组件
- 签名与时间戳流水线：负责硬件令牌签名、规范化签名属性、RFC 3161 时间戳、原子替换与证据保留。
- NSIS 安装器生命周期：负责 UI 初始化、预检查、进度显示、失败处理和成功收尾。
- 卸载程序：负责清理用户数据、注册表项、协议关联、命令环境键，并支持升级替换时的选择性保留。
- 安装器测试与引导签名：在 Wine 环境下执行 NSIS 临时可执行文件前进行签名注入，确保企业代码完整性评估通过。
- 打包配置与环境模板：提供生产与测试环境的公共设置、签名缓存并发度、压缩级别等。

**章节来源**
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)

## 架构总览
Windows 打包的整体流程如下：
- 准备阶段：读取打包配置与环境模板，校验证书、SignTool、容器与 PIN。
- 编译与产物生成：Electron 产物与 NSIS 安装器资源准备。
- 安装器引导签名：在 Wine 环境中对 NSIS 临时可执行文件进行签名，避免企业策略拦截。
- 主运行时签名：使用硬件令牌进行 SHA-256 签名，随后进行规范化与时间戳。
- 时间戳完成：最多三次重试，验证签名状态、时间戳与证书指纹，原子替换目标文件。
- 签名缓存：按摘要、证书与工具链匹配，跨工作树共享已签名文件；恢复时进行信任、时间戳与证书校验。
- 安装与卸载：NSIS 安装器执行安装、注册与清理；卸载程序清理用户数据与注册表项。
- 更新机制：根据证书主题属性生成发布者信息，供 electron-updater 校验。

```mermaid
sequenceDiagram
participant Builder as "打包构建"
participant Signer as "签名器 windows-sign.mjs"
participant Timestamp as "时间戳 windows-timestamp.mjs"
participant Installer as "NSIS 安装器 lifecycle.nsh"
participant Uninstaller as "卸载程序 uninstall.nsh"
participant Cache as "签名缓存"
Builder->>Signer : 创建硬件签名钩子
Signer->>Timestamp : completeWindowsSignature(路径, 选项)
Timestamp->>Timestamp : 复制原始文件到暂存区
Timestamp->>Signer : sign(原始副本)
Signer-->>Timestamp : 返回签名结果
Timestamp->>Timestamp : normalize(移除未签名属性)
loop 最多3次时间戳
Timestamp->>Timestamp : timestamp(候选副本)
Timestamp->>Timestamp : inspect(验证状态/时间戳/指纹)
end
Timestamp->>Builder : 原子替换为已签名文件
Builder->>Installer : 生成 NSIS 安装器
Builder->>Signer : installWindowsNsisBootstrapSigner(注入引导签名)
Installer-->>Builder : 安装完成
Builder->>Uninstaller : 生成卸载程序
Uninstaller-->>Builder : 清理完成
Builder->>Cache : 写入签名缓存条目
```

**图示来源**
- [apps/desktop/scripts/windows-sign.mjs:168-245](file://apps/desktop/scripts/windows-sign.mjs#L168-L245)
- [apps/desktop/scripts/windows-timestamp.mjs:39-108](file://apps/desktop/scripts/windows-timestamp.mjs#L39-L108)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)

## 详细组件分析

### 签名与时间戳流水线
- 输入校验：证书必须为非 CA 的代码签名证书，包含有效的 EKU；SignTool 必须是可执行文件；容器名与 PIN 需满足 SafeNet 语法限制。
- 环境隔离：进入签名子进程前，清除敏感环境变量，仅传递受控字段；输出日志中的密钥被脱敏。
- 硬件签名：调用 CMD 执行最小化签名脚本，禁用延迟扩展，避免 PIN 特殊字符问题；不重试失败的签名请求。
- 规范化与时间戳：移除未签名属性后，最多三次尝试 RFC 3161 时间戳；每次从同一已签名副本开始，失败时记录证据。
- 原子替换：将最终候选复制到发布目录并重命名为目标路径，保证字节一致性。

```mermaid
flowchart TD
Start(["开始"]) --> Validate["校验证书/SignTool/容器/PIN"]
Validate --> ScrubEnv["清理敏感环境变量"]
ScrubEnv --> Stage["复制到暂存区并计算摘要"]
Stage --> Sign["硬件签名(一次)"]
Sign --> Normalize["移除未签名属性"]
Normalize --> TSAttempt{"时间戳尝试"}
TSAttempt --> |失败且允许重试| Delay["等待并继续下一次尝试"]
TSAttempt --> |成功| Verify["验证签名/时间戳/指纹"]
Verify --> Publish["原子替换目标文件"]
TSAttempt --> |达到上限或不可恢复| Evidence["保留证据并报错"]
Publish --> End(["结束"])
Evidence --> End
```

**图示来源**
- [apps/desktop/scripts/windows-sign.mjs:168-245](file://apps/desktop/scripts/windows-sign.mjs#L168-L245)
- [apps/desktop/scripts/windows-timestamp.mjs:39-108](file://apps/desktop/scripts/windows-timestamp.mjs#L39-L108)

**章节来源**
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

### NSIS 安装器生命周期
- UI 初始化：隐藏默认窗口、获取 DPI、居中并应用自定义框架；加载品牌图片并根据主题切换。
- 预检查：在安装前执行预检与应用运行检查；失败时提示并退出。
- 进度显示：在主线程上显示进度条与状态文本，记录“就绪”属性。
- 失败处理：统一错误消息与退出码；成功时提供启动选项。

```mermaid
flowchart TD
Init["UI 初始化"] --> Preflight["预检查"]
Preflight --> CheckApp{"应用是否运行?"}
CheckApp --> |是| Warn["提示并退出"]
CheckApp --> |否| ShowProgress["显示进度"]
ShowProgress --> Install["执行安装"]
Install --> Success{"安装成功?"}
Success --> |否| Fail["错误提示并退出"]
Success --> |是| Finish["完成并可选启动"]
```

**图示来源**
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)

**章节来源**
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)

### 卸载程序与注册清理
- 清理范围：用户数据（APPDATA）、本地更新缓存、注册表项（安装位置、命令环境键、所有者键、协议键）。
- 升级替换：当检测到升级替换时跳过部分清理；支持 `/KEEP_APP_DATA` 参数控制用户数据保留。
- 注册清理：调用 PowerShell 脚本清理命令链接、菜单项与协议；失败时记录报告并提示。

```mermaid
flowchart TD
Begin["开始卸载"] --> Prepare["准备会话与报告路径"]
Prepare --> CheckUpdate{"是否为升级替换?"}
CheckUpdate --> |是| SkipCleanup["跳过清理"]
CheckUpdate --> |否| CleanData["清理用户数据与缓存"]
CleanData --> CleanReg["清理注册表与协议"]
CleanReg --> Report["记录清理结果"]
Report --> End(["结束"])
```

**图示来源**
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)

**章节来源**
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)

### 安装器测试与引导签名注入
- 测试流程：在 Wine 环境中执行 NSIS 临时可执行文件前，注入引导签名；确保企业代码完整性评估通过。
- 环境清理：在执行前清理敏感环境变量，仅保留必要字段。
- 断言验证：验证签名事件顺序、哈希算法与执行环境。

```mermaid
sequenceDiagram
participant Test as "测试脚本"
participant Hook as "引导签名注入"
participant Wine as "Wine VM"
participant Signer as "签名器"
Test->>Hook : installWindowsNsisBootstrapSigner(options)
Test->>Wine : exec("setup.exe", env)
Hook->>Signer : sign({path, hash, isNest})
Signer-->>Hook : 完成签名
Hook->>Wine : exec("setup.exe", scrubbedEnv)
Test-->>Test : 断言事件顺序与环境
```

**图示来源**
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/tests/windows-sign.spec.ts:328-370](file://apps/desktop/tests/windows-sign.spec.ts#L328-L370)
- [apps/desktop/scripts/windows-sign.mjs:301-328](file://apps/desktop/scripts/windows-sign.mjs#L301-L328)

**章节来源**
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/tests/windows-sign.spec.ts:328-370](file://apps/desktop/tests/windows-sign.spec.ts#L328-L370)
- [apps/desktop/scripts/windows-sign.mjs:301-328](file://apps/desktop/scripts/windows-sign.mjs#L301-L328)

### 打包配置与环境模板
- 生产环境：应用 ID、自动更新环境、强制更新配置、签名缓存并发度、安装器压缩级别。
- 测试环境：测试更新源、强制更新允许的认证来源、下载测试源与发布 ID、签名缓存并发度、压缩级别。
- 签名配置：证书文件、SignTool 路径、密钥容器、PIN；PIN 的特殊字符限制与安全存储要求。

**章节来源**
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)

## 依赖关系分析
- 签名器依赖时间戳完成器进行规范化与时间戳处理。
- 安装器生命周期与卸载程序通过 NSIS 插件与自定义 DLL 交互。
- 测试脚本通过注入引导签名钩子，验证企业策略下的签名行为。
- 配置模板为打包流程提供公共设置，影响更新机制与签名缓存并发度。

```mermaid
graph LR
Config["打包配置"] --> Build["构建流程"]
Build --> Signer["签名器"]
Signer --> Timestamp["时间戳完成器"]
Build --> Installer["NSIS 安装器"]
Installer --> Uninstaller["卸载程序"]
Test["测试脚本"] --> Hook["引导签名注入"]
Hook --> Signer
```

**图示来源**
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)

**章节来源**
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/installer/lifecycle.nsh:1-104](file://apps/desktop/installer/lifecycle.nsh#L1-L104)
- [apps/desktop/installer/uninstall.nsh:1-199](file://apps/desktop/installer/uninstall.nsh#L1-L199)
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)

## 性能与压缩优化
- 并行签名处理：签名缓存恢复阶段支持并发工作线程，默认并发度为 4，可在配置中调整；恢复完成后批量验证目标文件的信任、时间戳与证书。
- 压缩优化：安装器压缩包压缩级别可在配置中设置为 0–9，默认值为 3；更高压缩级别可减少包体积但增加打包时间。
- 时间戳重试：时间戳失败时最多重试三次，间隔一秒与两秒，避免频繁网络请求。
- 原子替换：最终候选文件通过原子重命名替换目标，减少竞争条件与不一致状态。

**章节来源**
- [apps/desktop/windows-signing/README.md:114-131](file://apps/desktop/windows-signing/README.md#L114-L131)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/scripts/windows-timestamp.mjs:39-108](file://apps/desktop/scripts/windows-timestamp.mjs#L39-L108)

## 故障排查指南
- 无私钥错误：遇到“无可用私钥”视为签名失败，停止所有签名尝试，检查证书、容器、SafeNet 提供者与用户 PIN。
- 硬件互锁：硬件签名需要受监督的运行；失败时会保留证据并阻止后续硬件访问，需操作员显式授权恢复。
- 时间戳失败：时间戳失败会保留证据目录，检查网络与时间戳服务器可达性；若连续失败，检查 SignTool 版本与参数。
- 安装器失败：检查预检查结果与应用是否运行；查看错误消息与退出码；确认 UI 框架加载成功。
- 卸载失败：检查用户数据与注册表权限；查看清理报告路径；确认升级替换参数是否正确。

**章节来源**
- [apps/desktop/windows-signing/README.md:104-131](file://apps/desktop/windows-signing/README.md#L104-L131)
- [apps/desktop/scripts/windows-sign.mjs:121-141](file://apps/desktop/scripts/windows-sign.mjs#L121-L141)
- [apps/desktop/scripts/windows-timestamp.mjs:92-108](file://apps/desktop/scripts/windows-timestamp.mjs#L92-L108)
- [apps/desktop/installer/lifecycle.nsh:77-104](file://apps/desktop/installer/lifecycle.nsh#L77-L104)
- [apps/desktop/installer/uninstall.nsh:92-199](file://apps/desktop/installer/uninstall.nsh#L92-L199)

## 结论
Windows 平台打包涉及签名、时间戳、安装器与卸载程序的协同工作。通过严格的输入校验、环境隔离、原子替换与证据保留，确保签名的安全性与可追溯性。NSIS 安装器提供清晰的 UI 与错误处理，卸载程序支持升级替换与选择性清理。配置模板与签名缓存优化提升了打包效率与一致性。遵循本文档的流程与最佳实践，可有效降低企业部署风险并提升用户体验。

## 附录：构建脚本示例与环境变量
- 构建脚本示例：参考 `apps/desktop/scripts/test-windows-installer.mjs` 中的安装器测试流程，了解如何在 Wine 环境中执行 NSIS 安装器并进行引导签名注入。
- 环境变量示例：
  - 生产环境：`DSH_DESKTOP_APP_ID`、`DSH_DESKTOP_AUTO_UPDATE_ENV`、`DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_CONCURRENCY`、`DSH_DESKTOP_WINDOWS_COMPRESSION_LEVEL`。
  - 测试环境：`DSH_DESKTOP_MANDATORY_UPDATE_TEST_ORIGIN`、`DOWNLOAD_TEST_ORIGIN`、`DOWNLOAD_TEST_RELEASE_ID`。
  - 签名配置：`DSH_DESKTOP_WINDOWS_CER_FILE`、`DSH_DESKTOP_WINDOWS_SIGNTOOL`、`DSH_DESKTOP_WINDOWS_KEY_CONTAINER`、`DSH_DESKTOP_WINDOWS_TOKEN_PIN`。

**章节来源**
- [apps/desktop/scripts/test-windows-installer.mjs:72-101](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L101)
- [apps/desktop/config/windows-packaging/production.env.example:1-10](file://apps/desktop/config/windows-packaging/production.env.example#L1-L10)
- [apps/desktop/config/windows-packaging/test.env.example:1-16](file://apps/desktop/config/windows-packaging/test.env.example#L1-L16)
- [apps/desktop/config/windows-packaging/windows-signing.env.example:1-8](file://apps/desktop/config/windows-packaging/windows-signing.env.example#L1-L8)