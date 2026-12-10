---
kind: error_handling
name: 错误处理体系：自定义 Error 子类、启动诊断与崩溃报告
category: error_handling
scope:
    - '**'
source_files:
    - packages/boot/app-boot/src/index.ts
    - apps/cli/src/bin.ts
    - apps/cli/src/startup-diagnostics.ts
    - apps/desktop/src/crash-report.ts
    - apps/desktop/src/main.ts
    - packages/experimental/environment/src/daemon.ts
    - apps/desktop-publisher/src/desktop-publish.ts
    - apps/desktop-publisher/src/desktop-publication-failure.ts
    - apps/desktop-publisher/src/desktop-purge-recovery.ts
    - apps/desktop/src/host-process.ts
    - apps/desktop/src/command-installation.ts
    - apps/desktop/src/settings-file.ts
    - apps/desktop/src/update-error.ts
    - packages/api/session-controller/src/client/sessions/service.ts
    - packages/api/workspace-controller/src/client/service.ts
    - packages/api/terminal-controller/src/agent.ts
    - packages/acp/acp/src/content.ts
    - packages/boot/app-boot/src/bundle-platform.ts
---

## 1. 使用的系统/方法

仓库没有引入第三方错误库，而是使用原生 JavaScript `Error` 及其子类来表达可区分错误。错误通过 `throw` / Promise rejection 向上冒泡，由顶层入口统一捕获并转为日志或退出码。关键机制包括：

- 自定义 `Error` 子类（如 `StartupError`、`DesktopPublishError`、`SessionCreateError` 等）用于语义化区分失败原因。
- 启动期聚合错误：`StartupError` 携带 `entries: StartupEntryDiagnostic[]`，内部用 `AggregateError` 作为 `cause` 收集所有插件激活失败。
- CLI 启动失败集中上报：`apps/cli/src/startup-diagnostics.ts` 的 `reportStartupFailure` 将完整诊断写入 `DSH_HOME/logs`，同时输出摘要到 stderr。
- Desktop 崩溃报告：`apps/desktop/src/crash-report.ts` 提供 `renderCrashReport` / `writeCrashReport` / `pruneCrashReports`，对错误对象做 `util.inspect` 并以 `ERROR_SECTION_MAX_CHARS = 256 KiB` 截断，保留最近 `CRASH_REPORTS_RETAINED = 10` 份报告。
- 进程级兜底：`packages/experimental/environment/src/daemon.ts` 在 worker 代码中注册 `process.on('uncaughtException')` 和 `process.on('unhandledRejection')`；测试中也有大量 `process.on('unhandledRejection', ...)` 用于断言未处理的拒绝。
- 跨进程错误序列化：`daemon.ts` 中的 `describeError` / `reviveError` 把 `name` / `message` / `code` 三个字段序列化为 `WorkerError`，再重建为普通 `Error`。

## 2. 关键文件与包

| 文件 | 作用 |
|---|---|
| `packages/boot/app-boot/src/index.ts` | 定义 `StartupError`，聚合插件激活失败并通过 `cause` 暴露原始错误 |
| `apps/cli/src/bin.ts` | CLI 入口，仅对 `StartupError` 走诊断路径，其他错误原样抛出 |
| `apps/cli/src/startup-diagnostics.ts` | `reportStartupFailure`：写私有日志 + stderr 摘要 |
| `apps/desktop/src/crash-report.ts` | 崩溃报告渲染、写入、裁剪 |
| `apps/desktop/src/main.ts` | `reportFatal(error, source)` 统一落盘崩溃报告 |
| `packages/experimental/environment/src/daemon.ts` | Worker 层 `uncaughtException` / `unhandledRejection` 处理器与错误序列化 |
| `apps/desktop-publisher/src/*.ts` | `DesktopPublishError`、`DesktopCosOperationError`、`DesktopPurgeExecutionError` 等发布域错误 |
| `apps/desktop/src/host-process.ts` | `DesktopHostUncleanExitError`、`DesktopHostFatalError` |
| `apps/desktop/src/command-installation.ts` | `CommandInstallationError` |
| `packages/api/session-controller/src/client/sessions/service.ts` | `SessionCreateError`、`SessionForkError` |
| `packages/api/workspace-controller/src/client/service.ts` | `WorkspaceCreateError`、`WorkspaceArchiveError` |
| `packages/api/terminal-controller/src/agent.ts` | `AgentTerminalError` |
| `packages/acp/acp/src/content.ts` | `AcpContentError` |
| `packages/boot/app-boot/src/bundle-platform.ts` | `UnsupportedBundlePlatformError` |

## 3. 架构与约定

### 3.1 错误类型分层

- **领域错误**：每个子包按职责定义自己的 `XxxError extends Error`，例如 `SessionCreateError`、`WorkspaceArchiveError`、`AcpMcpConfigError`、`AcpModelConfigError`、`RemoteStreamCarrierError`、`AgentTerminalError`、`UnsupportedBundlePlatformError`、`CommandInstallationError`、`CommandWorkerError`、`DesktopSettingsFileError`、`DesktopUpdatePreparationError`、`DesktopUploadUsageError`、`DesktopPurgeError`、`DesktopHostUncleanExitError`、`DesktopHostFatalError`、`DeploymentError`、`PlatformAuthError`、`AcpContentError`。
- **启动期聚合错误**：`StartupError` 是唯一的“启动失败”门面，构造时把 `entries` 中所有 `failed` outcome 的错误收集进 `AggregateError` 放入 `cause`，并把 `entries` / `startup` / `composition` 设为非枚举属性，避免污染 JSON 序列化。
- **无全局错误基类**：未发现统一的 `BaseError` 或错误码常量表；错误类型即分类手段。

### 3.2 传播与消费模式

- **CLI 顶层只识别 `StartupError`**：`apps/cli/src/bin.ts` 中 `catch (error) { if (!(error instanceof StartupError)) throw error; await reportStartupFailure(...); process.exit(1) }` —— 只有 `StartupError` 被特殊处理，其余错误直接重新抛出，让 Node 打印堆栈并退出。
- **Desktop 统一 `reportFatal`**：`apps/desktop/src/main.ts` 中 `reportFatal(error, source)` 负责写崩溃报告，并在多处调用（host 状态监听失败、web-boot 失败、renderer 加载失败、main 创建窗口失败、后端进入 error phase 等），形成单一出口。
- **fire-and-forget 清理**：大量 `void promise.catch((error) => console.error(...))` 出现在桌面端资源释放、策略检查、更新检查等处，表明“清理失败不应阻塞主流程”。
- **异步链式 catch**：`Promise.withResolvers` + `.then(value, error)` 形式广泛用于 RPC/worker 通信（如 `daemon.ts` 的 `answer`），保证 reject 也能回传。

### 3.3 诊断输出规范

- CLI 启动失败：`reportStartupFailure` 先写 `DSH_HOME/logs/startup-<ISO>-<uuid>.log`（权限 `0o600`），失败时降级到 stderr 输出完整诊断；stderr 摘要以 `WARNING:` 开头并提示可能含凭据。
- Desktop 崩溃报告：文件名格式 `crash-<ISO>-<source>.log`，源分为 `host | web-boot | renderer | main`，阶段分 `startup | running`；错误段最大 256 KiB，renderer 控制台最多保留 64 KiB，超过则截断并追加提示。
- 崩溃报告目录自动裁剪：`pruneCrashReports` 按文件名排序删除超出 `CRASH_REPORTS_RETAINED` 的最旧报告，`ENOENT` 视为成功。

### 3.4 进程级兜底

- `packages/experimental/environment/src/daemon.ts` 在 worker 代码字符串中注入 `process.on('uncaughtException', handlers.uncaughtException)` 与 `process.on('unhandledRejection', handlers.unhandledRejection)`，注释明确说明“未被捕获的异常会交给 `runWorker` 返回的处理器，而不是结束 worker”。
- 测试中普遍通过 `process.on('unhandledRejection', onUnhandled)` 记录未处理拒绝，用于断言行为。

## 4. 观察到的约定与约束

- **自定义错误优先于裸 `new Error`**：业务失败点大多抛出自定义 `XxxError extends Error`，仅在协议校验、边界检查等极短分支使用裸 `Error`（如 `daemon.ts` 中的 `Unknown execution environment method`、`not authenticated`、`already authenticated`）。
- **`cause` 链用于携带原始错误**：`StartupError` 显式设置 `cause: new AggregateError(failures, 'Plugin activation failures')`；`apps/cli/src/profile-boot.ts` 中并发 profile 创建失败也使用 `{ cause: error }` 包装。
- **错误信息前缀风格**：CLI 错误多以 `dsh:` 开头（如 `dsh: no invocation resolved`、`dsh: unhandled invocation mode ...`），便于终端过滤；Desktop 崩溃报告以 `dsh desktop:` 前缀打日志。
- **错误对象不可枚举元数据**：`StartupError` 通过 `Object.defineProperties` 把 `entries` / `startup` / `composition` 标记为非枚举，防止意外序列化进日志。
- **崩溃报告幂等且容错**：`writeCrashReport` 写失败返回 `undefined` 而非抛错，`pruneCrashReports` 列目录失败仅 `console.error`，保证恢复对话框总能继续。
- **错误大小有硬上限**：`ERROR_SECTION_MAX_CHARS = 256 * 1024`、`RENDERER_CONSOLE_MAX_BYTES = 64 * 1024`、`CRASH_REPORTS_RETAINED = 10` 均为常量，避免日志膨胀。
- **跨进程错误只传递 name/message/code**：`describeError` 只提取这三个字段，`reviveError` 重建普通 `Error`，不传递原型链或自定义属性。
- **未捕获异常统一收口**：daemon 层通过 `uncaughtException` / `unhandledRejection` 处理器接管，避免 worker 静默退出。

## 5. 缺失或不一致之处

- 未发现统一的错误码枚举或 `ErrorCode` 类型，错误分类依赖类名。
- 部分模块仍使用裸 `new Error`（如 `apps/cli/src/bin.ts` 的 `unhandled invocation mode`、`daemon.ts` 的协议错误），与领域错误风格不一致。
- 不存在 `try/catch` 包裹的通用中间件层来统一处理错误；错误处理分散在各入口和 handler 中。
- 未发现 `panic/recover` 语义（这是 Go 概念），对应的是 Node 的 `uncaughtException` / `unhandledRejection` 事件。
