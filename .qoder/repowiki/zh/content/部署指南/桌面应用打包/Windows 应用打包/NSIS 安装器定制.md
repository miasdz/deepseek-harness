# NSIS 安装器定制

<cite>
**本文引用的文件**   
- [lifecycle.nsh](file://apps/desktop/installer/lifecycle.nsh)
- [pages.nsh](file://apps/desktop/installer/pages.nsh)
- [path.nsh](file://apps/desktop/installer/path.nsh)
- [theme.nsh](file://apps/desktop/installer/theme.nsh)
- [drawing.nsh](file://apps/desktop/installer/drawing.nsh)
- [uninstall.nsh](file://apps/desktop/installer/uninstall.nsh)
- [window-frame.cpp](file://apps/desktop/installer/window-frame.cpp)
- [uninstall-registration.ps1](file://apps/desktop/scripts/uninstall-registration.ps1)
- [prepare-windows-installer.ps1](file://apps/desktop/scripts/prepare-windows-installer.ps1)
- [test-windows-installer.mjs](file://apps/desktop/scripts/test-windows-installer.mjs)
- [windows-directory-installer.mjs](file://apps/desktop/scripts/windows-directory-installer.mjs)
- [windows-uninstall-smoke.ps1](file://apps/desktop/tests/windows-uninstall-smoke.ps1)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与构建优化](#性能与构建优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

DeepSeek Harness 的 Windows 桌面应用使用 NSIS 作为安装包生成后端，并通过自定义页面、原生窗口框架和卸载辅助脚本实现品牌化界面、用户协议展示、安装选项配置、安装生命周期管理、注册表操作、服务与命令集成、残留清理、重启提示、错误处理和回滚支持。该文档面向希望理解或扩展安装器的开发者与维护者，从整体架构到具体脚本行为进行分层说明。

安装器遵循以下设计原则：

- 安装路径必须属于当前用户，且不允许写入系统目录、设备名、重解析点或驱动器根。
- 更新时仅替换已注册的同一安装目录；全新安装要求目标目录为空。
- 安装期间通过原生进度窗口显示提取、复制、注册和清理阶段。
- 卸载程序优先删除受保护范围之外的数据，并安全清理环境变量、协议、快捷方式和卸载项。
- 失败时生成可复制的诊断报告，并在静默模式下保留日志路径以便后续排查。

## 项目结构

安装器相关代码集中在 `apps/desktop/installer` 目录，并由 PowerShell 准备脚本编译原生窗口框架，由 Node.js 测试脚本驱动渲染、打包和冒烟测试。

```mermaid
graph TB
Installer["NSIS 安装器脚本"] --> Pages["品牌化欢迎页<br/>pages.nsh"]
Installer --> Lifecycle["安装生命周期<br/>lifecycle.nsh"]
Installer --> Theme["主题与布局常量<br/>theme.nsh"]
Installer --> Drawing["GDI+ 绘制宏<br/>drawing.nsh"]
Installer --> Path["路径校验与预检查<br/>path.nsh"]
Installer --> Uninstall["卸载流程<br/>uninstall.nsh"]
Installer --> Native["原生窗口框架<br/>window-frame.cpp"]
Uninstall --> PowerShell["卸载注册清理<br/>uninstall-registration.ps1"]
Build["构建与准备脚本"] --> Prepare["编译原生 DLL<br/>prepare-windows-installer.ps1"]
Test["安装器测试脚本"] --> Render["UI 渲染与主题校验<br/>test-windows-installer.mjs"]
Test --> Smoke["安装与卸载冒烟测试<br/>windows-uninstall-smoke.ps1"]
```

**图表来源**
- [pages.nsh:1-30](file://apps/desktop/installer/pages.nsh#L1-L30)
- [lifecycle.nsh:1-30](file://apps/desktop/installer/lifecycle.nsh#L1-L30)
- [theme.nsh:1-20](file://apps/desktop/installer/theme.nsh#L1-L20)
- [drawing.nsh:1-15](file://apps/desktop/installer/drawing.nsh#L1-L15)
- [path.nsh:1-20](file://apps/desktop/installer/path.nsh#L1-L20)
- [uninstall.nsh:1-20](file://apps/desktop/installer/uninstall.nsh#L1-L20)
- [window-frame.cpp:1-40](file://apps/desktop/installer/window-frame.cpp#L1-L40)
- [uninstall-registration.ps1:1-20](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L20)
- [prepare-windows-installer.ps1:1-16](file://apps/desktop/scripts/prepare-windows-installer.ps1#L1-L16)
- [test-windows-installer.mjs:72-157](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L157)

**章节来源**
- [pages.nsh:1-30](file://apps/desktop/installer/pages.nsh#L1-L30)
- [lifecycle.nsh:1-30](file://apps/desktop/installer/lifecycle.nsh#L1-L30)
- [theme.nsh:1-20](file://apps/desktop/installer/theme.nsh#L1-L20)
- [drawing.nsh:1-15](file://apps/desktop/installer/drawing.nsh#L1-L15)
- [path.nsh:1-20](file://apps/desktop/installer/path.nsh#L1-L20)
- [uninstall.nsh:1-20](file://apps/desktop/installer/uninstall.nsh#L1-L20)
- [window-frame.cpp:1-40](file://apps/desktop/installer/window-frame.cpp#L1-L40)
- [uninstall-registration.ps1:1-20](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L20)
- [prepare-windows-installer.ps1:1-16](file://apps/desktop/scripts/prepare-windows-installer.ps1#L1-L16)
- [test-windows-installer.mjs:72-157](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L157)

## 核心组件

### 品牌化安装界面

品牌化界面由 NSIS 原生对话框与 GDI+ 绘制组合而成。欢迎页提供可拖拽窗口、品牌图片、状态提示、路径选择按钮、编辑框、浏览按钮和安装按钮。主题根据系统设置自动切换浅色或深色配色，所有控件颜色在运行时由 NSIS 宏与 C++ 窗口过程共同决定。

关键职责包括：

- 创建固定尺寸窗口并按 DPI 缩放布局。
- 加载品牌位图并根据 DPI 选择普通或 2x 资源。
- 隐藏默认 NSIS 按钮，将下一步动作绑定到自定义安装按钮。
- 对编辑框移除边框样式，使其嵌入圆角背景帧中。
- 使用 `NM_CUSTOMDRAW` 保持原生按钮的焦点、键盘导航和可访问性文本。
- 完成页返回是否启动应用的选项，供安装生命周期处理。

```mermaid
flowchart TD
Start["打开安装器"] --> Create["创建 nsDialogs 窗口"]
Create --> LoadTheme["解析浅色或深色主题"]
LoadTheme --> PlaceControls["按 DPI 放置品牌图、状态、路径、按钮"]
PlaceControls --> ShowWelcome["显示欢迎页"]
ShowWelcome --> UserInput{"用户输入安装路径"}
UserInput --> Validate["执行路径合法性校验"]
Validate --> Valid{"路径有效？"}
Valid --> |否| ShowError["显示错误状态"]
ShowError --> UserInput
Valid --> |是| ClickInstall["点击安装或按下回车"]
ClickInstall --> Next["触发 NSIS 下一页"]
```

**图表来源**
- [pages.nsh:34-159](file://apps/desktop/installer/pages.nsh#L34-L159)
- [pages.nsh:176-217](file://apps/desktop/installer/pages.nsh#L176-L217)
- [pages.nsh:219-252](file://apps/desktop/installer/pages.nsh#L219-L252)
- [pages.nsh:260-343](file://apps/desktop/installer/pages.nsh#L260-L343)
- [theme.nsh:46-97](file://apps/desktop/installer/theme.nsh#L46-L97)

**章节来源**
- [pages.nsh:34-159](file://apps/desktop/installer/pages.nsh#L34-L159)
- [pages.nsh:176-217](file://apps/desktop/installer/pages.nsh#L176-L217)
- [pages.nsh:219-252](file://apps/desktop/installer/pages.nsh#L219-L252)
- [pages.nsh:260-343](file://apps/desktop/installer/pages.nsh#L260-L343)
- [theme.nsh:46-97](file://apps/desktop/installer/theme.nsh#L46-L97)

### 安装生命周期管理

安装生命周期分为欢迎、预检查、运行进程检测、进度覆盖、安装失败处理和完成页选择。预检查负责路径规范化、所有权验证、写权限探测和磁盘空间估算；运行进程检测通过原生函数比对完整进程映像，避免误判同名应用；进度覆盖隐藏标准安装页，改用原生进度窗口显示提取、复制、注册和清理阶段。

```mermaid
sequenceDiagram
participant User as "用户"
participant Welcome as "欢迎页<br/>pages.nsh"
participant Lifecycle as "生命周期<br/>lifecycle.nsh"
participant Native as "原生窗口<br/>window-frame.cpp"
participant System as "Windows 系统"
User->>Welcome : "输入安装路径并点击安装"
Welcome->>Lifecycle : "触发下一页"
Lifecycle->>Lifecycle : "执行预检查"
Lifecycle->>Native : "显示进度窗口"
Native->>System : "读取 DWM、DPI、品牌图和进度状态"
Lifecycle->>Lifecycle : "检测受影响的应用进程"
Lifecycle->>Lifecycle : "进入安装阶段"
Lifecycle-->>User : "显示完成页与启动选项"
```

**图表来源**
- [lifecycle.nsh:37-54](file://apps/desktop/installer/lifecycle.nsh#L37-L54)
- [lifecycle.nsh:56-75](file://apps/desktop/installer/lifecycle.nsh#L56-L75)
- [lifecycle.nsh:77-103](file://apps/desktop/installer/lifecycle.nsh#L77-L103)
- [window-frame.cpp:422-533](file://apps/desktop/installer/window-frame.cpp#L422-L533)

**章节来源**
- [lifecycle.nsh:37-54](file://apps/desktop/installer/lifecycle.nsh#L37-L54)
- [lifecycle.nsh:56-75](file://apps/desktop/installer/lifecycle.nsh#L56-L75)
- [lifecycle.nsh:77-103](file://apps/desktop/installer/lifecycle.nsh#L77-L103)
- [window-frame.cpp:422-533](file://apps/desktop/installer/window-frame.cpp#L422-L533)

### 路径校验与前置条件

路径校验拒绝非法长度、非本地磁盘、通配符、设备名、保留文件名、系统目录、用户主目录、`LOCALAPPDATA` 根以及重解析点。更新模式要求目标目录包含已注册的可执行文件；全新安装要求目标目录为空。随后通过临时文件探测写权限，并估算所需磁盘空间。

```mermaid
flowchart TD
Input["用户输入路径"] --> Length["检查长度与驱动器格式"]
Length --> Drive["检查驱动器类型"]
Drive --> Characters["过滤非法字符"]
Characters --> Components["逐段检查目录名和设备名"]
Components --> Protected["拒绝系统目录和用户根"]
Protected --> Normalize["规范化完整路径"]
Normalize --> Ownership{"更新还是全新安装？"}
Ownership --> |更新| CheckExecutable["检查已注册可执行文件"]
Ownership --> |全新| CheckEmpty["检查目录是否为空"]
CheckExecutable --> WriteTest["尝试创建临时文件"]
CheckEmpty --> WriteTest
WriteTest --> Space["检查可用磁盘空间"]
Space --> Result["输出错误或继续安装"]
```

**图表来源**
- [path.nsh:4-118](file://apps/desktop/installer/path.nsh#L4-L118)
- [path.nsh:120-170](file://apps/desktop/installer/path.nsh#L120-L170)

**章节来源**
- [path.nsh:4-118](file://apps/desktop/installer/path.nsh#L4-L118)
- [path.nsh:120-170](file://apps/desktop/installer/path.nsh#L120-L170)

### 卸载程序与残留清理

卸载程序首先释放原生会话，再根据是否升级决定是否跳过清理。它准备报告路径、调用原生清理入口、读取 `DSH_HOME`、比较注册的安装位置，并在目录不匹配时进入受限清理模式。数据清理只删除受保护根之外的普通空目录，不会递归进入重解析点。注册清理通过 PowerShell 脚本安全移除环境变量、命令所有者键、协议注册、卸载项和快捷方式，并将失败项写入诊断报告。

```mermaid
flowchart TD
Begin["开始卸载"] --> Session["初始化原生卸载会话"]
Session --> Prepare["准备清理目标"]
Prepare --> Mode{"是否升级？"}
Mode --> |是| Skip["跳过清理"]
Mode --> |否| Home["读取 DSH_HOME"]
Home --> Registered{"注册安装位置是否一致？"}
Registered --> |不一致| Owner["提示所有者并进入目录清理模式"]
Registered --> |一致| Payload["调用原生负载清理"]
Owner --> Payload
Payload --> Data["删除用户数据与更新缓存"]
Data --> Registration["清理环境变量、协议、卸载项和快捷方式"]
Registration --> Report["汇总失败项并持久化会话"]
Report --> End["结束卸载"]
```

**图表来源**
- [uninstall.nsh:17-90](file://apps/desktop/installer/uninstall.nsh#L17-L90)
- [uninstall.nsh:92-142](file://apps/desktop/installer/uninstall.nsh#L92-L142)
- [uninstall.nsh:144-199](file://apps/desktop/installer/uninstall.nsh#L144-L199)
- [uninstall-registration.ps1:1-88](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L88)

**章节来源**
- [uninstall.nsh:17-90](file://apps/desktop/installer/uninstall.nsh#L17-L90)
- [uninstall.nsh:92-142](file://apps/desktop/installer/uninstall.nsh#L92-L142)
- [uninstall.nsh:144-199](file://apps/desktop/installer/uninstall.nsh#L144-L199)
- [uninstall-registration.ps1:1-88](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L88)

### 原生窗口框架与 UI 交互

原生窗口框架负责 DWM 标题栏、阴影、圆角、自定义进度条、完成按钮、最小化和关闭按钮，以及与 NSIS 页面的消息协作。它维护一个缓冲位图，使用 GDI+ 绘制品牌图、进度轨道和文字，并通过定时器刷新动画。完成页的“完成”和“启动”按钮通过 `WM_NOTIFY_OUTER_NEXT` 通知外层 NSIS 对话框，从而把用户选择传回安装生命周期。

```mermaid
classDiagram
class ProgressPage {
+bool dark
+UINT dpi
+ULONG_PTR gdiplus
+HWND finish
+HWND launch
+HWND minimize
+HWND close
+int finishChoice
+Advance(stage, fraction, now)
+Complete(now)
+CaptionStage()
}
class WindowFrame {
+InstallerApplyFrame(window)
+InstallerShowProgress(parent, source, dark, dpi, colors, brand, captions)
+InstallerFinishProgress(window, finish, launch)
+InstallerTakeFinishChoice(window)
+InstallerPresentWelcome(window)
+InstallerFindProcess(executable)
+UninstallRemoveData(path, installation, protectedRoot)
+UninstallRemoveEmptyParents(path, stop)
}
ProgressPage --> WindowFrame : "由原生导出函数创建"
```

**图表来源**
- [window-frame.cpp:129-159](file://apps/desktop/installer/window-frame.cpp#L129-L159)
- [window-frame.cpp:422-533](file://apps/desktop/installer/window-frame.cpp#L422-L533)
- [window-frame.cpp:565-594](file://apps/desktop/installer/window-frame.cpp#L565-L594)

**章节来源**
- [window-frame.cpp:129-159](file://apps/desktop/installer/window-frame.cpp#L129-L159)
- [window-frame.cpp:422-533](file://apps/desktop/installer/window-frame.cpp#L422-L533)
- [window-frame.cpp:565-594](file://apps/desktop/installer/window-frame.cpp#L565-L594)

## 架构总览

安装器采用三层结构：

1. **NSIS 脚本层**：负责页面编排、用户输入、路径校验、主题选择和卸载流程控制。
2. **原生 C++ 层**：提供 DWM 窗口、GDI+ 绘制、进程枚举、数据删除和报告生成。
3. **PowerShell 辅助层**：负责卸载时的命令环境、协议、卸载项和快捷方式清理。

```mermaid
graph TB
subgraph "NSIS 脚本层"
P["pages.nsh"]
L["lifecycle.nsh"]
T["theme.nsh"]
D["drawing.nsh"]
H["path.nsh"]
U["uninstall.nsh"]
end
subgraph "原生 C++ 层"
W["window-frame.cpp"]
end
subgraph "PowerShell 辅助层"
R["uninstall-registration.ps1"]
end
P --> L
L --> W
U --> W
U --> R
T --> P
D --> P
H --> L
```

**图表来源**
- [pages.nsh:1-30](file://apps/desktop/installer/pages.nsh#L1-L30)
- [lifecycle.nsh:1-30](file://apps/desktop/installer/lifecycle.nsh#L1-L30)
- [uninstall.nsh:1-20](file://apps/desktop/installer/uninstall.nsh#L1-L20)
- [window-frame.cpp:1-40](file://apps/desktop/installer/window-frame.cpp#L1-L40)
- [uninstall-registration.ps1:1-20](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L20)

## 详细组件分析

### 品牌化界面与用户协议展示

品牌化界面通过 `pages.nsh` 创建 nsDialogs 窗口，并使用 `theme.nsh` 中的逻辑像素常量计算布局。字体、颜色、悬停和按下状态由 `drawing.nsh` 和 `theme.nsh` 共同定义。用户协议通常以欢迎页的状态区域或后续页面文本呈现，安装按钮被绑定为下一步动作。

重点实现要点：

- 窗口尺寸固定为 600×600 逻辑像素，并按 DPI 换算物理像素。
- 品牌图根据主题和 DPI 选择 `brand.bmp` 或 `brand-dark-2x.bmp`。
- 状态文本居中显示，用于提示路径错误或安装前信息。
- 安装按钮使用圆角路径和 GDI+ 填充，同时保留原生焦点矩形。
- 完成页默认选中启动复选框，退出码由生命周期处理。

**章节来源**
- [pages.nsh:34-159](file://apps/desktop/installer/pages.nsh#L34-L159)
- [pages.nsh:176-217](file://apps/desktop/installer/pages.nsh#L176-L217)
- [pages.nsh:260-343](file://apps/desktop/installer/pages.nsh#L260-L343)
- [theme.nsh:1-20](file://apps/desktop/installer/theme.nsh#L1-L20)
- [theme.nsh:46-97](file://apps/desktop/installer/theme.nsh#L46-L97)
- [drawing.nsh:5-23](file://apps/desktop/installer/drawing.nsh#L5-L23)

### 安装选项配置

安装选项主要体现为安装路径选择、更新模式识别和完成页启动开关。路径选择支持展开编辑框、浏览文件夹和实时校验。更新模式通过注册表中的安装位置和可执行文件是否存在判断。完成页的启动开关会向应用传入 `--updated` 参数，以便应用区分首次启动和更新后启动。

**章节来源**
- [pages.nsh:176-217](file://apps/desktop/installer/pages.nsh#L176-L217)
- [pages.nsh:219-252](file://apps/desktop/installer/pages.nsh#L219-L252)
- [path.nsh:120-170](file://apps/desktop/installer/path.nsh#L120-L170)

### 文件复制、注册表操作与服务安装

文件复制、注册表和服务安装由 NSIS 的标准安装段与原生辅助函数协同完成。原生函数负责进程查找、数据删除和空父目录清理；NSIS 脚本负责阶段提示、错误报告和会话持久化。安装过程中，原生进度窗口通过属性读取提取进度和阶段，从而更新百分比和文案。

**章节来源**
- [lifecycle.nsh:56-75](file://apps/desktop/installer/lifecycle.nsh#L56-L75)
- [window-frame.cpp:97-127](file://apps/desktop/installer/window-frame.cpp#L97-L127)
- [window-frame.cpp:422-533](file://apps/desktop/installer/window-frame.cpp#L422-L533)

### 重启提示、错误处理和回滚机制

安装失败时，生命周期显示错误消息并设置退出码。原生报告函数将提取失败或目录失败的详细信息写入 UTF-8 报告，并在非静默模式下弹出对话框，允许用户复制报告内容。卸载失败时，PowerShell 脚本将未验证的操作写入报告，NSIS 侧记录日志路径并提示可能残留的注册项。

回滚策略体现在：

- 路径校验阻止危险写入目标。
- 更新模式要求目标目录已注册，避免污染其他安装。
- 卸载时跳过升级场景，防止误删共享状态。
- 数据删除拒绝受保护根、安装目录和 `DSH_HOME`。
- 注册清理仅删除由当前用户安装器生成的条目。

**章节来源**
- [lifecycle.nsh:77-103](file://apps/desktop/installer/lifecycle.nsh#L77-L103)
- [window-frame.cpp:40-85](file://apps/desktop/installer/window-frame.cpp#L40-L85)
- [uninstall.nsh:30-90](file://apps/desktop/installer/uninstall.nsh#L30-L90)
- [uninstall.nsh:144-199](file://apps/desktop/installer/uninstall.nsh#L144-L199)
- [uninstall-registration.ps1:38-88](file://apps/desktop/scripts/uninstall-registration.ps1#L38-L88)

### 卸载程序的实现细节

卸载程序的核心是原生会话对象。它接收安装目录和 `DSH_HOME`，返回清理结果，并支持保存会话以便后续恢复。目录清理只删除严格位于停止目录之下的普通空目录，避免误删用户数据。注册清理通过 PowerShell 调用内部命令工具检查指纹，确保只删除受控条目。

**章节来源**
- [uninstall.nsh:17-90](file://apps/desktop/installer/uninstall.nsh#L17-L90)
- [uninstall.nsh:92-142](file://apps/desktop/installer/uninstall.nsh#L92-L142)
- [uninstall.nsh:144-199](file://apps/desktop/installer/uninstall.nsh#L144-L199)
- [uninstall-registration.ps1:1-88](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L88)

## 依赖关系分析

安装器依赖以下外部能力：

- Windows API：DWM、GDI+、进程快照、注册表、文件系统。
- NSIS 插件：`nsDialogs`、`System`、`FileFunc`、`nsExec`。
- Visual Studio C++ 工具链：编译 `window-frame.dll`。
- PowerShell：执行卸载注册清理。
- Electron Builder：生成 NSIS 包并嵌入资源。

```mermaid
graph LR
NSIS["NSIS 脚本"] --> WinAPI["Windows API"]
NSIS --> GDI["GDI+"]
NSIS --> Plugin["NSIS 插件"]
NSIS --> DLL["window-frame.dll"]
NSIS --> PS["PowerShell"]
Build["构建脚本"] --> VS["Visual Studio C++ 工具链"]
Build --> EB["Electron Builder"]
```

**图表来源**
- [window-frame.cpp:1-12](file://apps/desktop/installer/window-frame.cpp#L1-L12)
- [prepare-windows-installer.ps1:1-16](file://apps/desktop/scripts/prepare-windows-installer.ps1#L1-L16)
- [uninstall.nsh:1-15](file://apps/desktop/installer/uninstall.nsh#L1-L15)
- [uninstall-registration.ps1:1-20](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L20)

**章节来源**
- [window-frame.cpp:1-12](file://apps/desktop/installer/window-frame.cpp#L1-L12)
- [prepare-windows-installer.ps1:1-16](file://apps/desktop/scripts/prepare-windows-installer.ps1#L1-L16)
- [uninstall.nsh:1-15](file://apps/desktop/installer/uninstall.nsh#L1-L15)
- [uninstall-registration.ps1:1-20](file://apps/desktop/scripts/uninstall-registration.ps1#L1-L20)

## 性能与构建优化

### 构建准备

原生窗口框架需要 Visual Studio C++ 构建工具和 Windows SDK。准备脚本会定位 `vswhere.exe`，获取最新安装路径，并生成编译命令。若缺少工具链，脚本会立即抛出错误，避免生成不完整产物。

**章节来源**
- [prepare-windows-installer.ps1:1-16](file://apps/desktop/scripts/prepare-windows-installer.ps1#L1-L16)

### 渲染与主题测试

测试脚本读取主题定义，提取悬停和按下颜色，然后在不同 DPI 和主题下渲染 UI 截图，并输出渲染结果日志。这有助于发现颜色、字体或布局回归。

**章节来源**
- [test-windows-installer.mjs:72-95](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L95)

### 安装器打包与签名

测试脚本生成最小 NSIS 载荷，注入主题、语言和引导器，并调用 electron-builder 构建安装器。签名流程可通过环境变量控制，便于在无证书环境中进行功能测试。

**章节来源**
- [test-windows-installer.mjs:96-157](file://apps/desktop/scripts/test-windows-installer.mjs#L96-L157)

### 目录安装适配器

目录安装适配器通过补丁 `NsisTarget.computeFinalScript`，将内置安装段替换为目录安装段，并复制 7-Zip 工具及 NSIS 辅助脚本。该适配用于构建期安装，不替换 electron-builder 的签名引导路径。

**章节来源**
- [windows-directory-installer.mjs:66-88](file://apps/desktop/scripts/windows-directory-installer.mjs#L66-L88)

## 故障排查指南

### 常见问题与定位方法

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| 安装路径被拒绝 | 路径包含非法字符、设备名、系统目录或重解析点 | 检查 `path.nsh` 的路径校验逻辑，确认目标目录合法 |
| 更新安装失败 | 目标目录不包含已注册可执行文件或目录非空 | 查看注册表安装位置与目录内容 |
| 磁盘空间不足 | 可用空间小于预估大小 | 检查 `path.nsh` 的空间估算逻辑 |
| 应用仍在运行 | 同名进程但路径不匹配 | 原生进程查找会比对完整映像路径 |
| 卸载后仍残留 | 注册项不是当前安装器生成 | 检查 PowerShell 报告的未验证条目 |
| 安装器无法启动 | 原生窗口框架初始化失败 | 检查 `window-frame.cpp` 的 DWM 和 GDI+ 初始化 |

**章节来源**
- [path.nsh:4-118](file://apps/desktop/installer/path.nsh#L4-L118)
- [path.nsh:120-170](file://apps/desktop/installer/path.nsh#L120-L170)
- [window-frame.cpp:13-27](file://apps/desktop/installer/window-frame.cpp#L13-L27)
- [window-frame.cpp:97-127](file://apps/desktop/installer/window-frame.cpp#L97-L127)
- [uninstall-registration.ps1:38-88](file://apps/desktop/scripts/uninstall-registration.ps1#L38-L88)

### 冒烟测试与卸载验证

卸载冒烟测试会启动安装器、等待安装完成、检查卸载注册项的 `InstallLocation`，并创建超长路径文件以验证卸载能否处理 `MAX_PATH` 边界。测试还验证安装目录最终被删除。

**章节来源**
- [windows-uninstall-smoke.ps1:44-64](file://apps/desktop/tests/windows-uninstall-smoke.ps1#L44-L64)

### 调试技巧

- 在非静默模式下运行安装器，观察进度窗口和错误对话框。
- 查看临时目录中的卸载报告路径，NSIS 会在失败时打印日志位置。
- 使用 PowerShell 单独执行卸载注册清理脚本，检查返回值和报告文件。
- 在 CI 中启用渲染日志，对比不同 DPI 和主题的 UI 输出。

**章节来源**
- [lifecycle.nsh:77-103](file://apps/desktop/installer/lifecycle.nsh#L77-L103)
- [uninstall.nsh:92-109](file://apps/desktop/installer/uninstall.nsh#L92-L109)
- [uninstall-registration.ps1:84-88](file://apps/desktop/scripts/uninstall-registration.ps1#L84-L88)
- [test-windows-installer.mjs:72-95](file://apps/desktop/scripts/test-windows-installer.mjs#L72-L95)

## 结论

DeepSeek Harness 的 NSIS 安装器通过 NSIS 脚本、原生窗口框架和 PowerShell 辅助脚本形成清晰的分层架构。品牌化界面、路径校验、安装生命周期、卸载清理和错误报告共同保证了安装体验的一致性和安全性。对于扩展需求，建议在路径校验、注册清理和原生报告函数三个边界处新增逻辑，并保持现有回滚与安全策略不变。构建与测试脚本提供了完整的本地验证闭环，适合在持续集成中复用。