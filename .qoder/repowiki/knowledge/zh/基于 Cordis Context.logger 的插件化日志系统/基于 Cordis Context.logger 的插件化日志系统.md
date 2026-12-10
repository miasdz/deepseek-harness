---
kind: logging_system
name: 基于 Cordis Context.logger 的插件化日志系统
category: logging_system
scope:
    - '**'
source_files:
    - packages/boot/app-boot/src/index.ts
    - scripts/rescope-vendor.ts
    - packages/session/session-telemetry-otel/package.json
    - packages/experimental/webworker-runtime/src/worker-host.ts
    - apps/cli/tests/profiles/web/tests/web-failure-matrix.expected.e2e.ts
    - apps/desktop-host/src/platform-session.ts
    - packages/acp/acp/src/index.ts
    - packages/acp/acp/src/session.ts
    - packages/api/remote-access/src/index.ts
    - packages/api/gateway/tests/operator-connect.host.spec.ts
    - packages/api/session-controller/src/commands.ts
    - packages/llm/llm-deepseek-account/src/index.ts
    - packages/llm/llm-deepseek-api-key/src/index.ts
    - apps/desktop-host/src/fatal-diagnostic.ts
---

## 1. 使用的系统与框架

DeepSeek Harness 没有自建日志库，而是通过 **Cordis** 运行时提供的 `Context.logger` 能力输出结构化日志。日志实现由 vendored 的 `@cordisjs/plugin-logger-console`（在仓库中重命名为 `@deepseek-ai/cordis-plugin-logger-console`）提供，该包被 `scripts/rescope-vendor.ts` 从 `vendor/logger-console` 目录注入到工作区依赖中。

日志门面是 `ctx.logger`，它暴露以下成员（从消费侧代码与注释推断）：
- `ctx.logger(tag)` — 返回带命名空间的 logger 实例；
- `ctx.logger.warn(message)` / `.error(...)` / `.info(...)` / `.debug(...)` — 直接调用对应级别；
- `ctx.logger.exporter({ levels, export })` — 注册一个导出器，按级别过滤后回调；
- `ctx.logger.buffer` — 测试/诊断场景下用于收集缓冲日志的数组；
- `ctx.logger.levels` / `exporter.levels ?? logger.level ?? INFO` — 默认级别为 `INFO`（见 `packages/experimental/webworker-runtime/src/worker-host.ts` 中的注释）。

## 2. 关键文件与位置

- `packages/boot/app-boot/src/index.ts` — 应用启动入口，挂载 Cordis Loader、Include、Group 等内置项，并在 `recomposeProfile` 失败路径中使用 `ctx.logger.warn` 报告未激活条目；同时通过 `installFailLoud` 将 `unhandledRejection` / `uncaughtException` 写入 stderr 并 `exit(1)`，这是进程级“致命日志”的统一出口。
- `scripts/rescope-vendor.ts` — 维护 vendor 包的 re-scope 映射表，其中第 66 行声明 `{ directory: 'logger-console', upstream: '@cordisjs/plugin-logger-console', scoped: '@deepseek-ai/cordis-plugin-logger-console' }`，是 logger 实现的唯一来源。
- `packages/session/session-telemetry-otel/package.json` — 显式依赖 `"@deepseek-ai/cordis-plugin-logger-console": "workspace:~"`，说明该 plugin 以 workspace 形式参与构建。
- `packages/experimental/webworker-runtime/src/worker-host.ts` — 注释描述了 exporter 契约：`exporter.levels ?? logger.level ?? INFO`，确认默认级别为 `INFO`。
- `apps/cli/tests/profiles/web/tests/web-failure-matrix.expected.e2e.ts` — 测试断言 HMR 报告通过 Cordis logger exporter 输出，且 WARN 高于默认 INFO 阈值，因此不会出现在默认输出中。
- `apps/desktop-host/src/platform-session.ts` — 使用 `accountCtx.logger('desktop-platform').warn(...)` 示例，展示 tag 化 logger 用法。
- `packages/acp/acp/src/index.ts`、`packages/acp/acp/src/session.ts` — 大量使用 `this.ctx.logger.warn(...)` 输出 ACP 相关警告。
- `packages/api/remote-access/src/index.ts`、`packages/api/gateway/tests/operator-connect.host.spec.ts`、`packages/api/session-controller/src/commands.ts` — 使用 `ctx.logger.warn` / `.error` 以及 `host.ctx.logger.exporter({ export: report })` 注册导出器。
- `packages/llm/llm-deepseek-account/src/index.ts`、`packages/llm/llm-deepseek-api-key/src/index.ts` — 注释说明产品 profile 不挂载 console exporter，因此这些模块的 diagnostic 不会落到控制台。

## 3. 架构与约定

- **门面统一**：所有业务代码通过 `ctx.logger` 访问日志，不直接调用 `console.log`（除构建脚本、CLI 辅助工具等开发期代码外）。生产代码中 `console.log` 仅出现在 `apps/*/scripts/*`、`benchmarks/*`、`scripts/*` 等非运行时代码中。
- **tag 化命名空间**：logger 通过 `ctx.logger('tag')` 或链式 `logger.warn(...)` 输出，消息前缀通常包含模块名（如 `acp:`、`session-controller:`），便于按 tag 过滤。
- **级别策略**：默认级别为 `INFO`；WARN 及以上可见，INFO/DEBUG 需显式提升级别。测试中通过 `ctx.intercept('logger', { level: WARN_LEVEL }).logger` 覆盖级别（见 `packages/connector/dingtalk/tests/release.spec.ts`）。
- **导出器模式**：通过 `ctx.logger.exporter({ levels: { default: N }, export: fn })` 注册自定义 sink，支持按级别过滤（`default` 键表示全局默认级别）。
- **可插拔实现**：logger 的具体实现由 Cordis 插件机制加载，产品 profile 可选择是否挂载 console exporter（`packages/llm/*` 的注释明确说明产品 profile 不挂载）。
- **启动期安全日志**：`installFailLoud` 将未处理拒绝/异常转为 stderr 诊断并退出，stdout 保持干净（ACP 协议要求），这是进程级错误日志的唯一通道。

## 4. 约定与约束

- **生产代码禁止裸 `console.log`**：业务逻辑应使用 `ctx.logger`；裸 `console.log` 仅存在于构建脚本、benchmark、dev 工具等非运行时代码。
- **日志不包含敏感数据**：`apps/desktop-host/src/fatal-diagnostic.ts` 注释指出“Selected metadata excludes configuration values and arbitrary startup logger arguments”，startup 诊断会过滤配置值与任意启动 logger 参数。
- **ACP 协议通道不得泄漏日志**：`apps/cli/tests/profiles/acp/tests/acp.e2e.ts` 注释说明“a logger/print leaked onto the protocol channel”会导致测试失败，因此 ACP 相关代码必须使用 ctx.logger 而非 stdout。
- **默认级别为 INFO**：`packages/experimental/webworker-runtime/src/worker-host.ts` 注释明确 `exporter.levels ?? logger.level ?? INFO`，WARN 及以上才输出。
- **product profile 不挂载 console exporter**：`packages/llm/llm-deepseek-account/src/index.ts` 与 `packages/llm/llm-deepseek-api-key/src/index.ts` 的注释说明产品 profile 不挂载 console exporter，因此这些模块的诊断不会落到控制台。
- **logger 实现通过 vendor re-scope 管理**：`scripts/rescope-vendor.ts` 是唯一维护 `@cordisjs/plugin-logger-console` → `@deepseek-ai/cordis-plugin-logger-console` 映射的地方，新增 logger 相关 vendor 包需在此登记。
- **测试中可通过 `ctx.intercept('logger', ...)` 替换 logger**：多个 spec 使用此方式注入 mock logger 以断言日志行为。