---
kind: build_system
name: pnpm workspace + tsx 构建编排与 CI 流水线
category: build_system
scope:
    - '**'
source_files:
    - Makefile
    - package.json
    - pnpm-workspace.yaml
    - scripts/build.ts
    - scripts/compile-referenced-projects.ts
    - scripts/run-gates.ts
    - tsconfig.base.json
    - tsconfig.host.json
    - tsconfig.client.json
    - .github/workflows/ci.yml
    - .github/workflows/ci-master.yml
    - .github/workflows/ci-windows.yml
    - .github/workflows/release.yml
    - .github/workflows/release-publish.yml
    - .github/workflows/desktop-publish.yml
    - .github/workflows/python-release.yml
    - .github/workflows/node-addon-system.yml
    - apps/desktop/package.json
    - apps/desktop/electron-builder.config.mjs
    - apps/cli/package.json
    - apps/cli/tsdown.config.ts
    - apps/web/vite.config.ts
    - native/system/scripts/build.ts
    - website/build.ts
---

## 1. 使用的系统/工具

- **包管理**: pnpm 11 (通过 `packageManager` 字段锁定 `pnpm@11.28.5`)，配合 `pnpm-workspace.yaml` 声明工作区。
- **编译**: TypeScript (`typescript ^6.0.3`)，使用 Project References (`composite`, `incremental`)；宿主端由 `tsconfig.host.json` 编译，客户端由 `tsconfig.client.json` 编译，两者都继承根 `tsconfig.base.json`。
- **打包**: `tsdown`（`--config-loader native`）用于把 TS 源码直接作为 tsdown 配置加载；Web 前端由 `apps/web/vite.config.ts` 驱动 Vite 构建。
- **桌面端**: Electron 44 + electron-builder（`apps/desktop/electron-builder.config.mjs`），支持 macOS arm64/x64、Windows x64、Linux x64 多平台打包。
- **原生扩展**: `native/system` 下的 Landlock 启动器与 flock Node-API 绑定，通过 `tsx native/system/scripts/build.ts --host-addon-only` 构建。
- **校验/测试**: Vitest（`vitest.config.ts` 及多个变体：`.e2e`、`.expected`、`.snapshot`、`.web`、`.web.perf`、`.web-stress`）、oxlint（`.oxlintrc.json`）、jscpd。
- **CI**: GitHub Actions（`.github/workflows/*.yml`），主入口 `.gitlab-ci.yml` 也存在于仓库中。
- **脚本语言**: 大量构建/校验脚本为 TypeScript，通过 `tsx` 直接执行（如 `scripts/build.ts`、`scripts/run-gates.ts`）。

## 2. 关键文件

- `Makefile` — 顶层 Make 别名，全部转发到 `pnpm run ...`（`build` / `clean` / `web` / `desktop` / `dev-web` / `dev-desktop`）。
- `package.json` — 根脚本总入口，定义 `build`、`build:lib:host|client`、`build:web`、`build:desktop`、`check:ci:*`、`release:*` 等。
- `pnpm-workspace.yaml` — 工作区成员、`overrides`、`allowBuilds`、`minimumReleaseAgeExclude`、`patchedDependencies`。
- `scripts/build.ts` — 构建编排核心，解析 `--scope artifacts|check|typecheck`，生成 Gate 依赖图并调用 `run-gates.ts` 并行执行。
- `scripts/compile-referenced-projects.ts` — 产出 `libraryBuildSteps` / `contractSteps` / `aggregateBuildArgs` / `aggregateCheckArgs`。
- `tsconfig.base.json` — 全局 TS 选项 + 手工 + 生成的 `paths` 映射（`@deepseek-ai/dsh-*` → `packages/*/*/src`）。
- `tsconfig.host.json` / `tsconfig.client.json` — 宿主/客户端两个聚合项目引用。
- `.github/workflows/ci.yml` — PR 主 CI：static / coverage(2 shards) / lint / bench(2 phases) / build / consumers / web-snapshot(2 shards) 等 job。
- `apps/desktop/package.json` + `apps/desktop/electron-builder.config.mjs` — 桌面端打包命令与产物配置。
- `apps/cli/package.json` + `apps/cli/tsdown.config.ts` — CLI 单二进制打包。
- `apps/web/vite.config.ts` — Web 前端构建。
- `native/system/scripts/build.ts` — 原生 addon 构建。
- `website/build.ts` — 文档站点构建。

## 3. 架构与约定

### 3.1 构建入口分层

1. `make <target>` → `pnpm run <script>`（`Makefile` 仅做别名转发，注释明确说明 package.json scripts 是 truth source）。
2. `pnpm run build` → `tsx scripts/build.ts`，默认 scope=`complete`，依次执行 native addon → libraryBuildSteps(host-src 依赖 native) → client-bundle → web。
3. `scripts/build.ts` 通过 `buildGates()` 构造 Gate 数组，交给 `run-gates.ts` 的 `runAggregate()` 以 `defaultParallelism()` 并发调度；`--serial` 时强制串行。
4. `--scope check` / `--scope typecheck` 只跑 Host/Client aggregate 类型检查，不产出 bundle；`typecheck` 会先生成 Typert 声明再编译。

### 3.2 产物与 Profile

- 构建记录写入 `.dsh-build/client-build-environment.json`（`CLIENT_BUILD_RECORD_PATH`），由 `client-build-environment.ts` 维护公共值。
- `--profile <name>` 选择客户端构建 profile（`CLIENT_BUILD_PROFILE_SELECTOR`），仅对 `artifacts`/`complete` 有效。
- `build:official` 走 `--profile official`。

### 3.3 双端编译边界

- 宿主端：`build:lib:host` → `compile-referenced-projects host-libraries` → `tsc -p tsconfig.host.json` → `pnpm --filter @deepseek-ai/dsh-desktop run bundle`。
- 客户端：`build:lib:client` → `tsc -b tsconfig.client.json` → `tsdown --config-loader native --env.DSH_BUILD_FACE client`。
- Web 前端独立：`build:web` → `pnpm --filter @deepseek-ai/dsh-web-frontend run build`。

### 3.4 依赖与补丁策略

- `pnpm-workspace.yaml` 的 `allowBuilds` 白名单机制：pnpm 10+ 默认拒绝带 install/build script 的包，必须显式列入（esbuild、lefthook、node-pty、koffi 等）。
- `minimumReleaseAgeExclude` 精确列出绕过发布年龄窗口的包（含各平台 `*-darwin-arm64` 等变体）。
- `patchedDependencies` 指向 `patches/` 下的 diff（如 `@botiverse/oar`、`@electron/osx-sign`、`app-builder-lib`、`node-pty` 等）。
- `peerDependencyRules.allowedVersions.typescript` 限制为 `>=5 <7`。

### 3.5 CI 流水线结构

- `ci.yml` 是 PR 主流程，job 间通过 `needs` 串联：`node-24-static` → `node-24-lint` → `node-24-build` → `node-24-consumers` / `node-24-web-snapshot` / `node-24-bench`。
- 覆盖率和快照分片：coverage 拆 `shard: [1,2]`，web-snapshot 同样 `shard: [1,2]`，bench 拆 `phase: first|last`。
- 构建产物通过 `actions/upload-artifact` 上传 `build-output/build-output.tar.zst`，下游 job 用 `actions/download-artifact` 恢复，避免重复构建。
- 失败快速路径：`DSH_GATE_FAIL_FAST=1` 在多数 lane 设置，首个 gate 失败即中止兄弟 gate。
- 回退池：`vars.DSH_CI_FAILOVER_LINUX` 可设为 `blacksmith` 或 `selfhosted`，所有 Linux enterprise job 据此切换 runner pool。
- 缓存：pnpm store 按 `${runner.os}-node-${PRIMARY_NODE_VERSION}-pnpm-${hashFiles('pnpm-lock.yaml')}` 缓存；bubblewrap 归档单独缓存；Playwright browsers 单独缓存。
- 其他 workflow：`ci-master.yml`、`ci-windows.yml`、`ci-python.yml`、`e2e.yml`、`release.yml`、`release-publish.yml`、`desktop-publish.yml`、`desktop-rollout.yml`、`python-release.yml`、`macos-package.yml`、`windows-package.yml`、`node-addon-system.yml` 等。

### 3.6 版本与发布

- 根 `package.json.version` 为 `0.2.3-alpha.3`，`engines.node` 要求 `^24.22.3 || >=26.13.1`。
- 发布脚本：`release:dsh`、`release:vendor`、`release:verify`、`release:pack`、`release:verify-packed-install`、`release:publish`，均位于 `scripts/release/`。
- `pnpm run check:all` 汇总所有 gate（`run-gates.ts check-all`）。

## 4. 约定与约束

- **构建入口唯一性**：`Makefile` 的注释声明 “The package.json scripts they call stay the source of truth”，所有 make target 只是转发到 `pnpm run`。
- **TypeScript 严格模式**：`tsconfig.base.json` 开启 `strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`、`noImplicitOverride`、`noFallthroughCasesInSwitch`、`noUnusedLocals`、`noUnusedParameters`。
- **Project References 而非 path alias 作为编译边界**：`tsconfig.base.json` 注释指出 “Project references, not declaration path aliases, keep each package/vendor source compiled under its own tsconfig boundary”。
- **Workspace 路径映射**：`tsconfig.base.json` 中的 `paths` 同时包含手工条目和 `// BEGIN generated package aliases` 到 `// END generated package aliases` 之间的自动生成条目，新增包需通过 `gen-tsconfig-paths` 更新。
- **pnpm 安装脚本白名单**：`pnpm-workspace.yaml` 的 `allowBuilds` 采用 deny-by-default 策略，任何新增带 install/build script 的依赖都必须在此登记。
- **发布年龄窗口**：`minimumReleaseAgeExclude` 要求每个被豁免的包必须精确列出，包括各平台变体（如 `@anthropic-ai/claude-agent-sdk-darwin-arm64@0.3.263` 等）。
- **Node 版本锁定**：`package.json.engines` 与 CI 中 `PRIMARY_NODE_VERSION: '^24.22.3'` 保持一致。
- **CI 产物契约**：`node-24-build` 解压后断言存在 `apps/cli/lib/bin.js`、`apps/web/dist/index.html`、`.dsh-build/client-build-environment.json` 三个文件，缺失即失败。
- **Gate 并发控制**：通过环境变量 `DSH_GATE_CONCURRENCY`、`DSH_COVERAGE_MAX_WORKERS`、`DSH_WEB_SNAPSHOT_WORKERS`、`DSH_OXLINT_THREADS` 等调节不同 lane 的并发度。
- **覆盖率分片**：`DSH_COVERAGE_SHARD` 与 `DSH_COVERAGE_PARTITIONS` 环境变量控制 shard/partition 划分，由 `scripts/run-coverage-partitions.ts` 消费。
- **快照刷新开关**：`DSH_SNAPSHOT=refresh` 或 `DSH_SNAPSHOT=record` 控制 snapshot 行为（见 `test:snapshot:refresh`、`test:web:refresh` 等脚本）。
- **Office 运行时后台构建**：CI 中 `prepare:primary-runtime --target linux-x64` 以后台进程方式运行，并通过 pid/status 文件收集结果。
- **Bubblewrap 归档缓存**：`scripts/prepare-ci-bubblewrap.sh` 的输出按 `bubblewrap-${runner.os}-${runner.arch}-${hashFiles(...)}` 缓存，且保存步骤带有 digest 校验逻辑（见 cache save 前的条件）。