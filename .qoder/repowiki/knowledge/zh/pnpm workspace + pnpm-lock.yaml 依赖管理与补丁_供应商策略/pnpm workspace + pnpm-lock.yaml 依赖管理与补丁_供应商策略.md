---
kind: dependency_management
name: pnpm workspace + pnpm-lock.yaml 依赖管理与补丁/供应商策略
category: dependency_management
scope:
    - '**'
source_files:
    - package.json
    - pnpm-workspace.yaml
    - pnpm-lock.yaml
    - .github/dependabot.yml
    - scripts/gen-dependency-catalog.ts
    - scripts/check-workspace-constraints.ts
    - scripts/package-dependency-policy.ts
    - docs/dependency-catalog.json
---

## 1. 使用的系统与工具

- **包管理器**: pnpm 11.28.5（通过 `package.json` 的 `packageManager` 字段与根 `devDependencies.pnpm` 双锁定），Node 版本要求 `^24.22.3 || >=26.13.1`。
- **工作区**: 根 `pnpm-workspace.yaml` 声明成员，根 `package.json` 的 `workspaces` 字段与之保持一致，同时作为顶层脚本入口。
- **锁文件**: 仓库根 `pnpm-lock.yaml` 是唯一的安装快照来源；CI 与发布均基于该锁文件。
- **Python 侧**: `python/sdk` 使用 uv（`.github/dependabot.yml` 中单独配置 `uv` ecosystem）。
- **自动化升级**: GitHub Dependabot 按 `Asia/Shanghai` 时区每日 04:00 扫描 npm、uv、GitHub Actions，对 `vendor/**` 排除，默认 30 天冷却期。

## 2. 关键文件

- `package.json` — 根 `@deepseek-ai/dsh-root`，声明 `packageManager`、`engines`、`workspaces`、大量 `scripts` 以及 `devDependencies`（含 `workspace:*` 引用）。
- `pnpm-workspace.yaml` — 工作区成员、`overrides`、`peerDependencyRules.allowedVersions`、`allowBuilds`、`minimumReleaseAgeExclude`、`patchedDependencies`。
- `pnpm-lock.yaml` — 完整依赖树锁定。
- `.github/dependabot.yml` — 多生态自动更新规则。
- `patches/` — 以 `@scope__pkg@version.patch` 命名的 pnpm patch 文件，由 `patchedDependencies` 映射到精确版本。
- `scripts/gen-dependency-catalog.ts` / `scripts/check-workspace-constraints.ts` / `scripts/package-dependency-policy.ts` — 依赖清单生成与工作区约束校验。
- `docs/dependency-catalog.json` — 由上述脚本生成的公开 npm 依赖目录。

## 3. 架构与约定

### 3.1 工作区结构
`pnpm-workspace.yaml.packages` 包含：
- `vendor/*`、`vendor/im/*`（vendored Cordis/Cosmokit 源码，不经过 registry 更新）
- `packages/*/*`（插件化能力包）
- `native/system` 及 `native/system/packages/*`（Landlock launcher 与 Node-API addon）
- `apps/*`（CLI、Desktop、Web 等产物）
- `benchmarks`、`website`、`python/sdk-runtime`

### 3.2 版本覆盖与 peer 约束
- `overrides` 中强制 `extract-zip>yauzl=3.4.0`，并按 major 分支锁定 `undici@^6|=6.29.1`、`@7|=7.30.2`、`@8|=8.12.4`，注释说明需匹配 Node 24/26 内置 undici。
- `@deepseek-ai/cosmokit` 与 `@deepseek-ai/schemastery` 被 `link:vendor/...` 覆盖，指向本地 vendored 源码。
- `peerDependencyRules.allowedVersions.typescript='>=5 <7'`，限制 TypeScript peer 范围。

### 3.3 构建脚本白名单（supply-chain 安全）
pnpm 10+ 默认拒绝任何带 install/build script 的包。`allowBuilds` 显式放行：`esbuild`、`lefthook`、`node-pty`、`koffi`、`@deepseek-ai/dsh-subprocess-local@file:...`；并显式拒绝 `@google/genai`、`protobufjs`、`node-addon-require-builtin`、`electron-winstaller`、`msgpackr-extract`、`@larksuite/cli@1.0.97`、`@tencentcloud/tmeet@1.0.18`，使这些包的脚本在仓库安装阶段被静默跳过。

### 3.4 发布年龄豁免
`minimumReleaseAgeExclude` 列出需要绕过 pnpm 供应链“最小发布年龄”检查的精确包名+版本，包括 `@anthropic-ai/claude-agent-sdk-*`、`@openai/codex*`、`@trycua/cua-driver*`、`electron@44.11.5`、`@browserbasehq/stagehand@4.4.0`、`pnpm@11.28.5` 等，每行附带原因注释。

### 3.5 Patch 机制
所有第三方源码修改通过 `patches/*.patch` + `patchedDependencies` 精确绑定到某个 `name@version`，例如 `node-pty@1.2.0-beta.15`、`lexical@0.49.0`、`exceljs@4.4.0`、`app-builder-lib@26.17.0` 等。新增 patch 必须同步更新 `patchedDependencies` 表。

### 3.6 依赖清单与约束校验
- `scripts/gen-dependency-catalog.ts` 从 npm lockfile v3 解析生产依赖树，**强制要求 `resolved` 来自 `https://registry.npmjs.org/`**，拒绝私有源或 link 条目，输出 `docs/dependency-catalog.json`。
- `scripts/check-workspace-constraints.ts` 遍历 `vendor`、`vendor/im`、`packages`、`native`、`apps` 下的 `package.json`，校验 `repository.url` 必须为 `git+https://github.com/deepseek-ai/deepseek-harness.git`，并对实验包命名、发布成员、`files` 字段、`dsh.bundle` 等施加不变量。
- `scripts/package-dependency-policy.ts` 集中维护 Client/Host 分类、`safeHostDependencyExports`、`peerRequiredHostExports`、`duplicateSafePackages` 等策略表，供验证与基准脚本消费。

### 3.7 内部包引用约定
根 `package.json` 的 `devDependencies` 大量使用 `workspace:*` 引用 `@deepseek-ai/dsh-*` 包，表明跨包依赖统一走 workspace 协议而非 npm registry。

## 4. 约定与约束

- **包管理器锁定**：`package.json` 的 `packageManager` 与 `devDependencies.pnpm` 必须一致（见根 `package.json` 两处均为 `pnpm@11.28.5`）。
- **工作区成员一致性**：`pnpm-workspace.yaml.packages` 与根 `package.json.workspaces` 必须保持相同集合（两者都列出了 `vendor/*`、`vendor/im/*`、`packages/*/*`、`native/system`、`native/system/packages/*`、`apps/*`、`benchmarks`、`website`、`python/sdk-runtime`）。
- **禁止未审查的 build/install 脚本**：pnpm `allowBuilds` 默认 deny-by-default，任何新增带 lifecycle script 的依赖都必须加入 `allowBuilds` 白名单，否则安装失败（见 `pnpm-workspace.yaml` 第 32–69 行注释与列表）。
- **vendored 包不走 registry 更新**：Dependabot 通过 `exclude-paths: ["vendor/**"]` 排除 vendor 目录，其版本由 `overrides.link:` 与 `patchedDependencies` 控制。
- **依赖来源必须为公共 npm registry**：`gen-dependency-catalog.ts` 校验 `resolved.origin === 'https://registry.npmjs.org/'`，否则抛出错误（第 74–77 行）。
- **TypeScript peer 版本上限**：`pnpm-workspace.yaml` 中 `peerDependencyRules.allowedVersions.typescript='>=5 <7'`。
- **exact 版本 + release-age 豁免**：需要立即安装的精确版本需在 `minimumReleaseAgeExclude` 中登记，否则会被 pnpm 供应链策略拦截（见第 97–125 行注释）。
- **Patch 必须精确绑定版本**：每个 `patches/*.patch` 必须在 `patchedDependencies` 中以 `name@version` 形式声明，否则 pnpm 无法应用。
- **Python 依赖由 uv 管理**：`python/sdk` 由 Dependabot 的 `uv` ecosystem 独立跟踪，与 npm 分离。
- **Node 引擎范围**：根 `package.json.engines.node = '^24.22.3 || >=26.13.1'`，与 `undici` override 注释中提到的 Node 24/26 内置版本对应。

## 5. 相关脚本命令

- `pnpm run gen-dependency-catalog` / `verify-dependency-catalog` — 生成/校验 `docs/dependency-catalog.json`。
- `pnpm run constraints` — 运行 `check-workspace-constraints.ts` 校验工作区不变量。
- `pnpm run rescope-vendor` / `rescope-vendor:check` — 处理 vendored 包作用域。
- `pnpm run check:all` / `check:ci` — 通过 `run-gates.ts` 聚合全部质量门禁（含依赖相关 gate）。
- `pnpm run benchmark:npm-resolution` / `benchmark:npm-resolution:next` — 测量 npm 解析性能。

## 6. 不适用项

- 未发现 Go (`go.mod`)、Rust (`Cargo.toml`)、Java (`pom.xml`/`gradle`) 等语言依赖管理文件。
- 未发现私有 npm registry 配置（无 `.npmrc` 或 `pnpmConfig.registry`），所有依赖均来自公共 npm registry 或通过 `link:`/`file:` 指向本地路径。
- 未发现 `yarn.lock`、`package-lock.json`（仅 pnpm 锁文件）。