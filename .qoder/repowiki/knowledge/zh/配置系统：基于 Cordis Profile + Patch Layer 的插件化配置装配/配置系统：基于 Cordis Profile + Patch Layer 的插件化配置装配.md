---
kind: configuration_system
name: 配置系统：基于 Cordis Profile + Patch Layer 的插件化配置装配
category: configuration_system
scope:
    - '**'
source_files:
    - packages/boot/app-boot/src/profile.ts
    - packages/settings/settings/src/index.ts
    - packages/settings/settings/src/schema.ts
    - packages/settings/settings/src/redact.ts
    - docs/config-catalog.md
    - apps/cli/src/dump-config.ts
    - apps/cli/src/dump-config-schema.ts
    - apps/cli/src/profile-boot.ts
    - packages/boot/hmr/src/watch-config.ts
---

## 概览

DeepSeek Harness 的配置系统以 **Cordis**（`@deepseek-ai/cordis`）为核心运行时，围绕 `dsh --profile <name>` 启动器构建了一套「Profile → Bundle → Patch Layer → CLI Overlay」的分层装配模型。每个可加载 harness 包通过声明一个 `Config` 接口与 schemastery schema，在 `cordis.yml` / `cordis.patch.yml` 中以 YAML 形式声明其配置；运行时按固定顺序合并各层 patch，最终由 `resolveConfig` 解析为强类型对象注入到插件的 `apply` 函数或 Service 构造函数。

## 关键文件与包

- `packages/boot/app-boot/src/profile.ts` — Profile 发现、bundle 解析、patch layer 组合与运行时模块解析（`loadProfile`、`loadProfileDirectory`、`composeEntries`、`createRuntimeResolution`）
- `packages/settings/settings/src/index.ts` — `SettingsForms` Service，负责将 plugin Config schema 投影为表单、读写 profile patch、处理冲突与 secret redaction
- `packages/settings/settings/src/schema.ts` — `plainConfig`、`volatileForm`、`projectForm`、`isVolatilePath`：从 schemastery schema 推导可编辑字段
- `packages/settings/settings/src/redact.ts` — `redactSecrets`，对 `role('secret')` 字段做脱敏
- `docs/config-catalog.md` — 由 `scripts/gen-config-catalog.ts` 生成的全量插件配置目录（含 JSDoc），经 `verify-config-catalog` 校验
- `apps/cli/src/dump-config.ts`、`apps/cli/src/dump-config-schema.ts` — `--dump-config` / `--dump-config-schema` 入口，用于导出已组合的配置
- `apps/cli/src/profile-boot.ts` — CLI 侧 profile 准备与 boot 组装（`prepareProfile`、`readProfilePatches`、`homePatchPath`）
- `packages/boot/hmr/src/watch-config.ts` — HMR 下监听配置文件变更并触发 reload

## 架构与约定

### 1. Profile 目录结构

Profile 位于 `$DSH_HOME/profiles/<name>`，包含：
- `package.json` — 声明 `dsh.profile.bundles` 列表及本地依赖
- `dsh.profile` 模板中的 bundles 列表决定 bundle 装载顺序
- `cordis.patch.yml` — 用户自己的 patch layer，应用在所有 bundle layer 之后
- `pnpm-workspace.yaml` — 供 out-of-tree 插件使用 hoisted linker

`initProfile` 会按需创建这些文件，`normalizeShippedProfile` 会把安装自带的 bundle tuple 归一化为 shipped template，`dropRetiredBundles` 移除已废弃的 bundle。

### 2. Patch Layer 组合顺序

`composeEntries` 调用 `applyEntryPatches([], layers.flat())`，按以下顺序合并（见 `profile.ts` 注释与 `loadProfileDirectory`）：
1. 每个 bundle 的 `dsh.bundle.patch` 声明的文件（按数组顺序）
2. profile 自身的 `cordis.patch.yml`
3. CLI 传入的 `--patch` 覆盖层
4. launcher 派生的 patch

bundle 名称解析采用双锚点策略：先在 dsh 安装目录查找，再回退到 profile 目录，确保 `@deepseek-ai/dsh-base` 等内置 bundle 始终来自同一安装。

### 3. Plugin Config Schema 与 Volatile 字段

每个插件通过 `export const Config: Schema<...>` 声明配置 schema（如 `packages/core/agent-loop/src/index.ts`、`packages/shell/bash-local/src/index.ts`）。schema 支持 `meta.volatile` 标记可热更新字段、`meta.role === 'secret'` 标记敏感字段。

`volatileForm` 递归筛选出最近 volatile 祖先下的所有字段，生成仅含可编辑字段的 form schema；`isVolatilePath` 校验写入路径是否落在 volatile 节点之下——非 volatile 字段不允许通过 Settings API 修改。

### 4. Settings Forms 与持久化

`SettingsForms` 是一个 Cordis Service，暴露 `describe` / `update` / `replace` / `mutate` 方法：
- `describe` 遍历当前 loader entry，用 `resolveConfig` 解析 inherited 层，用 `interpolate` 计算 profile override，产出 `value` / `base` / `user` 三段视图
- `write` 内部先 `cloneJsonShaped` 校验输入仅为 JSON 兼容数据（拒绝 Date/Map/BigInt/循环引用），再用 `mergeLayers` 合并，最后通过 `configEditor.edit` 写回 profile patch
- 使用 `revision` 乐观锁：`expectedRevision` 不匹配时抛出 `SettingsConflictError`（code = `'SETTINGS_CONFLICT'`）
- 旧版 `settings.yaml` 会在 Loader 就绪后自动迁移到 profile 条目（`importLegacyDocument`），键映射见 `LEGACY_SECTION_ENTRIES`

### 5. Secret Redaction

`redactSecrets` 配合 `meta.role('secret')` 在 `describe` 输出中剥离敏感值，同时返回 `secrets` 元数据供 wire 层映射错误码。`projectForm` 会跳过 `!!js` 表达式节点（`__jsExpr` 标记）。

### 6. 文档与校验

`scripts/gen-config-catalog.ts` 扫描所有可加载包的 `Config` 声明，把 JSDoc 粘贴进 `docs/config-catalog.md`，并用 runtime schemastery schema 交叉校验每个被接受的 key 都能在声明类型上定位——这是 `verify-config-catalog` 的约束来源。`ts config-catalog` fence 使该代码块跳过 doc-typecheck。

## 约定与约束

- **配置声明位置**：插件的 `Config` 接口必须与 schemastery schema 同名且在同一文件中导出（`gen-config-catalog` 通过 `source` 链接定位，如 `packages/core/agent-loop/src/index.ts:251`）。
- **Volatile 字段才可热更新**：只有 `meta.volatile` 标记的字段才可通过 `SettingsForms.mutate` / `update` 修改；`isVolatilePath` 在非 volatile 路径上抛错（`packages/settings/settings/src/index.ts` 第 389 行）。
- **Secret 字段不可编辑**：`meta.role('secret')` 字段不参与 volatile form（`schema.ts` 第 23 行删除 default/required），且 `describe` 默认脱敏。
- **Profile 命名约束**：profile 名不能为空、不能含 `/`、`\`、`.`、`..` 或 `node_modules`（`resolveProfileDir` 第 195–199 行）。
- **Bundle patch 格式**：`dsh.bundle.patch` 必须是字符串或字符串数组，否则抛错（`bundlePatchFiles` 第 57–58 行）。
- **Bundle 平台约束**：bundle 的 `platforms` 必须匹配 `process.platform`，否则跳过并记录到 `skippedBundles`（`loadProfileDirectory` 第 799 行）。
- **Bundle 兼容性**：bundle 的 dsh 要求需满足或通过 `profile-version-exemptions` 豁免，否则抛错（第 801–802 行）。
- **JSON 形状校验**：写入前必须为 plain object/array/string/number/boolean/null，且数字必须有限（`cloneJsonShaped` 第 138–163 行）。
- **配置目录生成**：`docs/config-catalog.md` 由脚本生成并经 `verify-config-catalog` 校验，禁止手工编辑（文件头注释明确说明）。
- **Profile 补丁模板**：`PROFILE_PATCH_TEMPLATE` 提供初始 `[]` 数组骨架（`profile.ts` 第 203–207 行）。
- **Bundle 插件绑定**：若多个 bundle 插入同名插件但声明不同版本范围，会发出警告（`bundlePluginConflict` 第 500–514 行）。
- **Layer 合并语义**：`mergeLayers` 对 plain object 递归合并，其他值（含数组）整体替换下层（`index.ts` 第 175–185 行）。
- **稀疏 patch 语义**：`undefined` 对象成员会被跳过，与 `mergeLayers` 保持一致（`cloneJsonShaped` 第 157 行）。
- **Settings conflict**：并发写入时 revision 不匹配抛出 `SettingsConflictError`，code 为 `'SETTINGS_CONFLICT'`（`index.ts` 第 45–64 行）。
- **Home 路径**：`dshHome` 可由 `DSH_HOME` 环境变量或 `~/.dsh` 决定（`attachement-local` 的 `dshHome` 字段注释说明了这一优先级）。
- **CLI 覆盖层**：`--patch` 参数与 `--dump-config` 等命令通过 `readProfilePatches` 读取 home 层与 argv 层（`apps/cli/src/dump-config.ts` 第 45–47 行）。
- **HMR 重载**：`watch-config.ts` 监听配置文件变化并触发 `app-boot/config-reload` 事件，`SettingsForms` 订阅该事件失效缓存（`index.ts` 第 234 行）。
