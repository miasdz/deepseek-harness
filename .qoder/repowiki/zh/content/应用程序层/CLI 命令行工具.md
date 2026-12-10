# CLI 命令行工具

<cite>
**本文引用的文件**
- [apps/cli/README.md](file://apps/cli/README.md)
- [apps/cli/src/args.ts](file://apps/cli/src/args.ts)
- [apps/cli/src/bin.ts](file://apps/cli/src/bin.ts)
- [apps/cli/src/profile-boot.ts](file://apps/cli/src/profile-boot.ts)
- [apps/cli/src/plugin.ts](file://apps/cli/src/plugin.ts)
- [apps/cli/src/dump-config.ts](file://apps/cli/src/dump-config.ts)
- [apps/cli/src/dump-config-schema.ts](file://apps/cli/src/dump-config-schema.ts)
- [apps/cli/src/startup-diagnostics.ts](file://apps/cli/src/startup-diagnostics.ts)
- [apps/cli/src/process-shutdown.ts](file://apps/cli/src/process-shutdown.ts)
- [apps/cli/reference/README.md](file://apps/cli/reference/README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可观测性](#性能与可观测性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：常用命令与自动化示例](#附录常用命令与自动化示例)

## 简介
本文件面向 DeepSeek Harness 的 `dsh` 命令行工具，系统性说明命令语法、参数解析、Profile 配置体系、插件管理、会话控制入口、调试与诊断输出，以及脚本集成和自动化工作流建议。文档以源码为依据，提供流程图、时序图和类图帮助理解启动链路、配置组合顺序、错误处理与进程退出策略。

## 项目结构
CLI 位于 `apps/cli`，核心由以下模块组成：
- 参数解析：`src/args.ts`
- 主入口与分发：`src/bin.ts`
- Profile 生命周期与配置组合：`src/profile-boot.ts`
- 插件管理转发：`src/plugin.ts`
- 配置导出与 Schema 导出：`src/dump-config.ts`、`src/dump-config-schema.ts`
- 启动诊断与日志落盘：`src/startup-diagnostics.ts`
- 优雅关闭与超时强制退出：`src/process-shutdown.ts`
- 行为参考与优先级规则：`reference/README.md`

```mermaid
graph TB
A["用户终端"] --> B["bin.ts<br/>runCli()"]
B --> C["args.ts<br/>parseDshArgs()"]
C --> D{"模式分支"}
D --> |profile| E["profile-boot.ts<br/>runProfile()"]
D --> |plugin| F["plugin.ts<br/>runPlugin()"]
D --> |dump-config| G["dump-config.ts<br/>runDumpConfig()"]
D --> |dump-config-schema| H["dump-config-schema.ts<br/>runDumpConfigSchema()"]
E --> I["process-shutdown.ts<br/>createProcessShutdown()"]
E --> J["@deepseek-ai/dsh-app-boot<br/>boot()/compose profile"]
G --> K["collectConfigDumpLayers()"]
H --> L["generateConfigSchema()"]
```

**图表来源**
- [apps/cli/src/bin.ts:26-77](file://apps/cli/src/bin.ts#L26-L77)
- [apps/cli/src/args.ts:156-231](file://apps/cli/src/args.ts#L156-L231)
- [apps/cli/src/profile-boot.ts:281-365](file://apps/cli/src/profile-boot.ts#L281-L365)
- [apps/cli/src/plugin.ts:71-108](file://apps/cli/src/plugin.ts#L71-L108)
- [apps/cli/src/dump-config.ts:32-76](file://apps/cli/src/dump-config.ts#L32-L76)
- [apps/cli/src/dump-config-schema.ts:25-48](file://apps/cli/src/dump-config-schema.ts#L25-L48)

**章节来源**
- [apps/cli/README.md:1-71](file://apps/cli/README.md#L1-L71)
- [apps/cli/reference/README.md:1-13](file://apps/cli/reference/README.md#L1-L13)

## 核心组件
- 参数解析器：负责识别 `--profile`、`--from-default-profile`、`--patch`、`--dump-config*` 等 launcher 选项，并将剩余参数原样传递给被引导的应用插件。
- 启动分发器：根据解析结果动态导入对应执行器（profile、plugin、dump-config、dump-config-schema），并统一处理启动失败诊断。
- Profile 引导器：加载 profile、组合补丁层、安装代理、注入命令行快照、注册信号处理器、创建优雅关闭控制器。
- 插件管理器：将 pnpm 命令转发到 profile 目录，支持版本兼容性豁免查询与设置。
- 配置导出器：在不引导应用的前提下渲染配置层或 JSON Schema。
- 诊断与关闭：捕获启动异常、写入私有日志；对 SIGINT/SIGTERM 进行有界优雅关闭。

**章节来源**
- [apps/cli/src/args.ts:1-232](file://apps/cli/src/args.ts#L1-L232)
- [apps/cli/src/bin.ts:1-82](file://apps/cli/src/bin.ts#L1-L82)
- [apps/cli/src/profile-boot.ts:1-366](file://apps/cli/src/profile-boot.ts#L1-L366)
- [apps/cli/src/plugin.ts:1-109](file://apps/cli/src/plugin.ts#L1-L109)
- [apps/cli/src/dump-config.ts:1-77](file://apps/cli/src/dump-config.ts#L1-L77)
- [apps/cli/src/dump-config-schema.ts:1-49](file://apps/cli/src/dump-config-schema.ts#L1-L49)
- [apps/cli/src/startup-diagnostics.ts:1-69](file://apps/cli/src/startup-diagnostics.ts#L1-L69)
- [apps/cli/src/process-shutdown.ts:1-78](file://apps/cli/src/process-shutdown.ts#L1-L78)

## 架构总览
下图展示从命令行到 Profile 引导、配置组合、插件管理与诊断输出的整体流程。

```mermaid
sequenceDiagram
participant U as "用户"
participant BIN as "bin.ts"
participant ARGS as "args.ts"
participant BOOT as "profile-boot.ts"
participant PLUG as "plugin.ts"
participant DUMP as "dump-config*.ts"
participant DIAG as "startup-diagnostics.ts"
participant SHUT as "process-shutdown.ts"
U->>BIN : dsh <args...>
BIN->>ARGS : parseDshArgs(argv, version, manageDesktopProfile?)
ARGS-->>BIN : {mode, profile, patches, args}
alt mode=profile
BIN->>BOOT : runProfile({environment, profile, fromDefaultProfile, patchFiles, args})
BOOT->>BOOT : composeProfile() + boot()
BOOT->>SHUT : createProcessShutdown(dispose)
BOOT-->>BIN : ctx, shutdown
BIN-->>U : 应用运行
else mode=plugin
BIN->>PLUG : runPlugin(profile, args, packageManager)
PLUG-->>BIN : exitCode
BIN-->>U : 返回退出码
else mode=dump-config
BIN->>DUMP : runDumpConfig(...)
DUMP-->>BIN : 打印配置树
else mode=dump-config-schema
BIN->>DUMP : runDumpConfigSchema(...)
DUMP-->>BIN : 打印 JSON Schema
end
Note over BIN,DIAG : 启动失败时报告诊断并退出非零
```

**图表来源**
- [apps/cli/src/bin.ts:26-77](file://apps/cli/src/bin.ts#L26-L77)
- [apps/cli/src/args.ts:156-231](file://apps/cli/src/args.ts#L156-L231)
- [apps/cli/src/profile-boot.ts:281-365](file://apps/cli/src/profile-boot.ts#L281-L365)
- [apps/cli/src/plugin.ts:71-108](file://apps/cli/src/plugin.ts#L71-L108)
- [apps/cli/src/dump-config.ts:32-76](file://apps/cli/src/dump-config.ts#L32-L76)
- [apps/cli/src/dump-config-schema.ts:25-48](file://apps/cli/src/dump-config-schema.ts#L25-L48)
- [apps/cli/src/startup-diagnostics.ts:34-68](file://apps/cli/src/startup-diagnostics.ts#L34-L68)

## 详细组件分析

### 参数解析与命令语法
- 支持的 launcher 选项：
  - `--profile <name>`：指定要引导的 Profile。
  - `--from-default-profile <name>`：用已 shipped 模板替换自定义 Profile 后引导。
  - `--patch <path>`：追加补丁覆盖层，可重复，按 argv 顺序生效。
  - `--dump-config`：仅打印组合后的 Profile 配置树，不引导应用。
  - `--dump-default-config`：仅打印 bundle 层，跳过用户层与 `--patch`。
  - `--dump-config-schema`：打印配置条目与补丁的 JSON Schema，不挂载应用。
  - `-V/--version`：输出版本号。
- 位置参数与透传：
  - 第一个不被识别的 token 开始作为“应用参数”透传给被引导的应用插件。
  - `dsh <name>` 等价于 `dsh --profile <name>`。
  - `dsh plugin --profile <name> <pnpm-args...>` 将剩余参数原样转发给 pnpm。
- 冲突与校验：
  - `--dump-config*` 三者互斥。
  - dump 模式不接受应用参数。
  - `--dump-default-config` 不接受 `--patch`。
  - `--profile` 只能出现一次，且不能为空。
  - 保留名称 `desktop` 禁止通过 CLI 直接引导或通过普通安装器管理其插件。

```mermaid
flowchart TD
Start(["进入 parseDshArgs"]) --> Parse["解析 launcher 选项"]
Parse --> CheckMode{"是否 dump 模式?"}
CheckMode --> |是| ValidateDump["校验互斥/无应用参数/--default 与 --patch 冲突"]
CheckMode --> |否| ValidateProfile["校验 --profile 唯一/非空/非 desktop"]
ValidateDump --> Resolve["生成 DumpInvocation"]
ValidateProfile --> ResolveBoot["生成 ProfileInvocation"]
Resolve --> End(["返回 DshInvocation"])
ResolveBoot --> End
```

**图表来源**
- [apps/cli/src/args.ts:121-146](file://apps/cli/src/args.ts#L121-L146)
- [apps/cli/src/args.ts:156-231](file://apps/cli/src/args.ts#L156-L231)

**章节来源**
- [apps/cli/src/args.ts:1-232](file://apps/cli/src/args.ts#L1-L232)
- [apps/cli/README.md:22-32](file://apps/cli/README.md#L22-L32)

### Profile 系统与配置组合
- Profile 目录包含：
  - `package.json`：声明 out-of-tree 插件依赖与 profile manifest `dsh.profile`，其中 `bundles` 决定补丁层顺序。
  - `cordis.patch.yml`：用户级补丁层。
- 组合顺序（自低到高）：
  1. 每个 bundle 在 `dsh.profile.bundles` 中的补丁。
  2. Profile 自身的 `cordis.patch.yml`。
  3. 用户家目录 `$DSH_HOME/cordis.patch.yml`（机器级偏好，优先级高于 per-profile）。
  4. 命令行 `--patch <path>` 覆盖层（argv 顺序）。
  5. 遥测开关等运行时标志。
- 初始化与替换：
  - `--from-default-profile <template>` 会先复制 shipped 模板到新目录，再原子替换旧目录；并发替换会检测竞争并报错。
- 根配置：
  - 每次准备 Profile 都会重写空的 `cordis.yml` 根文件，避免 Loader 写回导致重复插入。
- 环境变量与代理：
  - 启动前从冻结的环境快照安装代理，确保 Node fetch 使用正确代理。
  - 注入 `DSH_LAUNCH_ENVIRONMENT_KEY` 供插件读取不可变启动快照。
- 就绪信号：
  - 仅在 boot 成功且主机设置完成后提交 `AppReady`，避免外部过早消费服务。

```mermaid
flowchart TD
A["prepareProfile(name, userLayer?, fromDefaultProfile?)"] --> B{"需要替换模板?"}
B --> |是| C["initializeProfileFromDefault()"]
B --> |否| D["loadProfile()"]
C --> D
D --> E["write empty cordis.yml root"]
E --> F["createRuntimeResolution()"]
F --> G["composeProfile() -> overlayPaths[]"]
G --> H["boot(NAME, rootConfig, patches, hostSetup)"]
H --> I["provide(DSH_LAUNCH_ENVIRONMENT_KEY)"]
I --> J["provideCmdline(args, exit, ready)"]
```

**图表来源**
- [apps/cli/src/profile-boot.ts:107-199](file://apps/cli/src/profile-boot.ts#L107-L199)
- [apps/cli/src/profile-boot.ts:223-235](file://apps/cli/src/profile-boot.ts#L223-L235)
- [apps/cli/src/profile-boot.ts:281-365](file://apps/cli/src/profile-boot.ts#L281-L365)

**章节来源**
- [apps/cli/README.md:34-50](file://apps/cli/README.md#L34-L50)
- [apps/cli/src/profile-boot.ts:1-366](file://apps/cli/src/profile-boot.ts#L1-L366)
- [apps/cli/reference/README.md:9-13](file://apps/cli/reference/README.md#L9-L13)

### 插件管理机制
- 命令转发：
  - `dsh plugin --profile <name> <pnpm-args...>` 将 `<pnpm-args...>` 原样转发到 profile 目录下的 pnpm。
- 版本兼容性豁免：
  - `allow-version`、`revoke-version`、`version-exemptions` 三个子命令用于精确版本的兼容性审批与查询。
  - `allow-version` 需显式传入 `--accept-risk` 才允许风险操作。
  - 所有豁免操作均对 profile 的 `package.json` 加锁执行，避免并发损坏。
- Desktop 专用检查：
  - 对 `desktop` profile 要求已由桌面应用初始化，否则拒绝。
- 失败提示：
  - pnpm 未找到时给出 PATH 提示。
  - 检测到 git-hosted 插件构建失败时，提示在 workspace 中开启 `allowBuilds`。

```mermaid
classDiagram
class PluginRunner {
+runPlugin(profile, args, packageManager) number
-versionCommand(profile, args) Promise<number|undefined>
}
class ProfileOps {
+resolveProfileDir(profile) string
+initProfile(dir, bundles) void
+readProfileCompatibility(dir) object
}
class PackageManager {
+runProfilePnpm(context, args, options) Result
+runPluginCommand(context, args, options) Result
}
PluginRunner --> ProfileOps : "使用"
PluginRunner --> PackageManager : "调用"
```

**图表来源**
- [apps/cli/src/plugin.ts:17-63](file://apps/cli/src/plugin.ts#L17-L63)
- [apps/cli/src/plugin.ts:71-108](file://apps/cli/src/plugin.ts#L71-L108)

**章节来源**
- [apps/cli/src/plugin.ts:1-109](file://apps/cli/src/plugin.ts#L1-L109)
- [apps/cli/README.md:18-20](file://apps/cli/README.md#L18-L20)

### 配置导出与 Schema 导出
- `--dump-config`：
  - 不引导应用，仅渲染配置层，每层标注来源文件。
  - `--dump-default-config` 跳过用户层与 `--patch`，适合恢复诊断。
- `--dump-config-schema`：
  - 收集各层补丁的 schema，输出 JSON Schema 文档。
  - 生成过程中 stdout 重定向到 stderr，保证 JSON 文档纯净。
  - 若不完整则设置非零退出码。

```mermaid
flowchart TD
S["runDumpConfig / runDumpConfigSchema"] --> P["prepareProfile()"]
P --> L["collectConfigDumpLayers()"]
L --> R{"dump-config ?"}
R --> |是| Y["renderConfigDump() -> stdout"]
R --> |否| X["generateConfigSchema() -> JSON"]
X --> O["stdout.write(JSON)"]
O --> D["stderr 输出诊断"]
```

**图表来源**
- [apps/cli/src/dump-config.ts:32-76](file://apps/cli/src/dump-config.ts#L32-L76)
- [apps/cli/src/dump-config-schema.ts:25-48](file://apps/cli/src/dump-config-schema.ts#L25-L48)

**章节来源**
- [apps/cli/src/dump-config.ts:1-77](file://apps/cli/src/dump-config.ts#L1-L77)
- [apps/cli/src/dump-config-schema.ts:1-49](file://apps/cli/src/dump-config-schema.ts#L1-L49)

### 会话控制与调试模式
- 会话控制：
  - `headless` profile 用于单次持久化会话任务，结束后打印答案并退出。
  - `sdk`、`sdk-minimal`、`acp` profile 通过 stdio 暴露 SDK/ACP 接口，供自动化客户端连接。
- 调试模式：
  - 启动失败时，`reportStartupFailure` 将完整诊断写入 `$DSH_HOME/logs` 下唯一命名的日志文件，并在终端输出摘要与路径。
  - 可通过 `--dump-config` 与 `--dump-config-schema` 在不引导应用的情况下检查配置与 schema。

**章节来源**
- [apps/cli/README.md:11-18](file://apps/cli/README.md#L11-L18)
- [apps/cli/src/startup-diagnostics.ts:34-68](file://apps/cli/src/startup-diagnostics.ts#L34-L68)

### 进程信号与优雅关闭
- 信号处理：
  - `SIGTERM`：正常停止请求，退出码 0。
  - `SIGINT`：用户中断，退出码 130。
- 优雅关闭：
  - `createProcessShutdown` 封装应用 dispose 逻辑，默认 5 秒宽限期，超时后强制退出。
  - 多次中断会升级为立即强制退出。
- 资源清理：
  - 启动失败时也会尝试释放已分配资源，聚合清理失败为 `AggregateError`。

```mermaid
stateDiagram-v2
[*] --> 空闲
空闲 --> 启动中 : "boot()"
启动中 --> 活跃 : "FiberState.ACTIVE"
活跃 --> 关闭中 : "shutdown(code)"
活跃 --> 关闭中 : "interrupt(code)"
关闭中 --> 已完成 : "dispose() 完成"
关闭中 --> 强制退出 : "超时或再次 interrupt"
已完成 --> [*]
强制退出 --> [*]
```

**图表来源**
- [apps/cli/src/profile-boot.ts:310-323](file://apps/cli/src/profile-boot.ts#L310-L323)
- [apps/cli/src/process-shutdown.ts:22-77](file://apps/cli/src/process-shutdown.ts#L22-L77)

**章节来源**
- [apps/cli/src/process-shutdown.ts:1-78](file://apps/cli/src/process-shutdown.ts#L1-L78)
- [apps/cli/src/profile-boot.ts:281-365](file://apps/cli/src/profile-boot.ts#L281-L365)

## 依赖关系分析
- 入口与分发：
  - `bin.ts` 依赖 `args.ts` 解析参数，并根据模式动态导入 `profile-boot.ts`、`plugin.ts`、`dump-config.ts`、`dump-config-schema.ts`。
- Profile 引导：
  - `profile-boot.ts` 依赖 `@deepseek-ai/dsh-app-boot` 提供的 boot、profile 加载、补丁组合、运行时解析等能力。
  - 通过 `installProxyFromEnvironment` 安装代理，通过 `provideCmdline` 注入命令行快照。
- 插件管理：
  - `plugin.ts` 依赖 `@deepseek-ai/dsh-plugin-manager/operations` 执行 pnpm 命令与版本豁免。
- 诊断与关闭：
  - `startup-diagnostics.ts` 负责写入 `$DSH_HOME/logs` 的诊断文件。
  - `process-shutdown.ts` 提供有界优雅关闭控制器。

```mermaid
graph LR
BIN["bin.ts"] --> ARGS["args.ts"]
BIN --> BOOT["profile-boot.ts"]
BIN --> PLUG["plugin.ts"]
BIN --> DC["dump-config.ts"]
BIN --> DCS["dump-config-schema.ts"]
BOOT --> APPBOOT["@deepseek-ai/dsh-app-boot"]
BOOT --> PROXY["@deepseek-ai/dsh-http-proxy"]
BOOT --> CMDLINE["@deepseek-ai/dsh-cmdline"]
PLUG --> PM["@deepseek-ai/dsh-plugin-manager/operations"]
DC --> APPBOOT
DCS --> APPBOOT
BIN --> DIAG["startup-diagnostics.ts"]
BOOT --> SHUT["process-shutdown.ts"]
```

**图表来源**
- [apps/cli/src/bin.ts:9-13](file://apps/cli/src/bin.ts#L9-L13)
- [apps/cli/src/profile-boot.ts:17-38](file://apps/cli/src/profile-boot.ts#L17-L38)
- [apps/cli/src/plugin.ts:2-6](file://apps/cli/src/plugin.ts#L2-L6)
- [apps/cli/src/dump-config.ts:11-18](file://apps/cli/src/dump-config.ts#L11-L18)
- [apps/cli/src/dump-config-schema.ts:9-11](file://apps/cli/src/dump-config-schema.ts#L9-L11)

**章节来源**
- [apps/cli/src/bin.ts:1-82](file://apps/cli/src/bin.ts#L1-L82)
- [apps/cli/src/profile-boot.ts:1-366](file://apps/cli/src/profile-boot.ts#L1-L366)
- [apps/cli/src/plugin.ts:1-109](file://apps/cli/src/plugin.ts#L1-L109)

## 性能与可观测性
- 启动性能：
  - 参数解析与分发保持轻量，按需动态导入执行器，减少冷启动开销。
  - 配置导出与 Schema 导出避免实际引导应用，降低 IO 与解析成本。
- 可观测性：
  - 启动失败时输出摘要并保存完整诊断到 `$DSH_HOME/logs`。
  - 插件命令失败时输出日志路径与风险提示。
  - 代理安装失败或警告通过标准错误输出。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误与定位：
  - 缺少 `--profile`：参数解析阶段即报错。
  - `--dump-config*` 互斥或混用应用参数：解析阶段报错。
  - `--dump-default-config` 与 `--patch` 同时使用：解析阶段报错。
  - 使用保留名称 `desktop`：CLI 拒绝引导或插件管理。
  - 插件版本不兼容：插件命令输出提示，需显式 `allow-version --accept-risk`。
  - git-hosted 插件构建失败：提示在 workspace 中开启 `allowBuilds`。
- 诊断信息获取：
  - 启动失败：查看 `$DSH_HOME/logs` 下最新 `startup-*.log`。
  - 配置问题：使用 `--dump-config` 或 `--dump-default-config` 对比层顺序与内容。
  - Schema 问题：使用 `--dump-config-schema` 检查条目与补丁 schema。
- 退出码与信号：
  - `SIGTERM` 正常退出码 0；`SIGINT` 退出码 130。
  - 优雅关闭默认 5 秒超时，超时后强制退出。

**章节来源**
- [apps/cli/src/args.ts:121-146](file://apps/cli/src/args.ts#L121-L146)
- [apps/cli/src/args.ts:156-231](file://apps/cli/src/args.ts#L156-L231)
- [apps/cli/src/plugin.ts:99-107](file://apps/cli/src/plugin.ts#L99-L107)
- [apps/cli/src/startup-diagnostics.ts:34-68](file://apps/cli/src/startup-diagnostics.ts#L34-L68)
- [apps/cli/src/process-shutdown.ts:22-77](file://apps/cli/src/process-shutdown.ts#L22-L77)

## 结论
`dsh` CLI 以清晰的参数边界、严格的 Profile 组合顺序、健壮的插件管理与完善的诊断机制，为自动化与开发者提供了稳定可靠的入口。通过 `--dump-config`、`--dump-config-schema` 与 `$DSH_HOME/logs` 诊断文件，可以快速定位配置与启动问题；结合 `headless`、`sdk`、`acp` 等 profile，可实现端到端的自动化工作流。

[本节为总结，不直接分析具体文件]

## 附录：常用命令与自动化示例
- 基础引导
  - `dsh web`
  - `dsh --profile tui --resume <session>`
  - `dsh headless "run the tests"`
- 模板替换与恢复
  - `dsh rescue --from-default-profile web`
- 额外补丁层
  - `dsh tui --patch ./extra.yml`
- 插件管理
  - `dsh plugin --profile tui add <package>`
  - `dsh plugin --profile tui allow-version <pkg>@<ver> --dsh-version <exact> --accept-risk`
  - `dsh plugin --profile tui revoke-version <pkg>@<ver> --dsh-version <exact>`
  - `dsh plugin --profile tui version-exemptions`
- 配置与 Schema 诊断
  - `dsh --profile tui --dump-config`
  - `dsh --profile tui --dump-default-config`
  - `dsh --profile tui --dump-config-schema`

**章节来源**
- [apps/cli/README.md:22-50](file://apps/cli/README.md#L22-L50)
- [apps/cli/src/args.ts:100-110](file://apps/cli/src/args.ts#L100-L110)
- [apps/cli/src/plugin.ts:17-63](file://apps/cli/src/plugin.ts#L17-L63)