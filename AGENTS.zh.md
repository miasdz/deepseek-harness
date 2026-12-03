# AGENTS.md

DeepSeek Harness 是一个全插件的 Cordis agent harness（智能体框架）。改动 `packages/` 之前先读 [docs/architecture.md](docs/architecture.md)；文档写作遵循 [docs/AGENTS.md](docs/AGENTS.md)。

## 未稳定的公共 API 与已发布的会话数据

公共 API 尚未稳定，改动时要更新所有消费方。遵循[版本与状态](docs/session-format-status.md)和[类型变更确认流程](docs/cookbook/reviewing-persistence-type-changes.md)。[相邻迁移](.agents/notes/implemented/architecture/2026-08-31-released-session-format-migrations.md)只允许新增一个以版本号命名的后继世代，绝不移动、覆盖或删除已提交的世代；存在前代既不构成回退路径，也不意味着支持降级。SQLite 使用单调递增的 `SCHEMA_VERSION`。

必须确认[已声明的持久化类型变更](docs/cookbook/reviewing-persistence-type-changes.md)。

每一项外部可感知的破坏性变更都要立即写入[升级指南](.agents/skills/dsh-create-upgrade-guide/SKILL.md)。

**应用启动。** 只有 `dsh` profile 可以启动受支持的 Node 应用；包自带 bin、demo 以及公共 SDK 的 argv 逃逸通道一律禁止（[规则](docs/architecture.md#application-launch)）。

## 仓库结构

```
vendor/      内置的 Cordis（vendor/README.md）
packages/    @deepseek-ai/dsh-<pkg> workspace，位于 packages/<group>/<pkg>/
  core/                 agent／会话 API
  api/                  远程 BFF
  typert/               类型图
  llm/                  模型提供商
  shell/                命令执行
  subprocess/           子进程管理
  ssh/                  SSH 执行提供方
  terminal/             持久终端
  ptc-runtime/          PTC 执行
  sandbox/              进程约束
  deliverables/         轮次交付物
  fs/                   文件系统访问
  lsp/                  语言服务器
  skill/                skill 加载
  web/                  搜索／抓取工具
  computer-use/         计算机交互
  browser-use/          浏览器交互
  compaction/           上下文压缩
  context/              请求上下文
  subagent/             委派 agent
  team/                 共享任务协调
  jobs/                 后台任务
  bundle/               profile 组合包
  workflow/             工作流执行
  todo/                 todo_write 工具
  plan/                 有日志的规划
  goal/                 会话目标
  schedule/             定时跟进
  preset/               agent 组合
  guard/                loop／工具守卫
  extensions/           运行时自我修改
  session/              持久会话
  session-query/        浏览／搜索／导出
  attachment/           二进制附件
  spill/                输出落盘
  storage/              非会话存储
  workspace/            工作区实体
  feedback/             人工反馈
  identity/             匿名身份
  settings/             用户设置
  credentials/          凭据／授权
  account/              DeepSeek 账号
  acp/                  仅用于自动化的 ACP
  interaction/          人机交互
  boot/                 应用启动
  sdk/                  JSON-RPC SDK
  host/                 GUI 宿主
  client/               GUI 客户端
  mcp/                  外部工具
  experimental/         处于评估期、不承诺产品支持的能力
  test-support/         测试基础设施
  util/                 零依赖工具库
python/      Python SDK／运行时（python/README.md）
native/      @deepseek-ai/node-addon-system 源码（native/README.md）
benchmarks/  性能门禁
.agents/     Agent 工作流／notes
docs/        文档（docs/AGENTS.md）
scripts/     门禁与生成器
website/     VitePress 文档投影
```

包分组见 [packages/README.md](packages/README.md)。[experimental 状态](packages/experimental/README.md#status)与「是否可选交付」互不相关；非 experimental 的包要么确有产品用途，要么有一条显式的[归类记录](scripts/product-package-policy.ts)。

## 命令

```sh
pnpm install            # node ^24.22.3 || >=26.13.1
pnpm run clean           # 删除构建产物，以及已删包遗留的安全残留
pnpm run test           # 单元测试
pnpm run test:coverage  # CI 覆盖率门：对 packages/*/*/src 逐文件要求 100%
pnpm run test:e2e       # 真实 API 测试；无 DEEPSEEK_API_KEY 时自行跳过
pnpm run test:expected  # owner 本地的进程预期输出
pnpm run test:snapshot  # 无 key 的录制会话回放，走随产品发布的 profile；过滤：-t <name>
pnpm run test:snapshot:record  # 重新录制预期输出（需要 key）
pnpm run typecheck
pnpm run lint
pnpm run duplication    # 跨文件 TypeScript 克隆检测
pnpm run build          # build:artifacts + build:check，并发执行
pnpm run build:artifacts # 产物：tsc 输出 lib/types，tsdown 打包运行时与 Web
pnpm run build:check    # 针对当前 build:artifacts 产物做 tests/scripts 的聚合类型检查
pnpm run hygiene        # publint + workspace／包／依赖检查 + NodeNext 消费方检查
pnpm run check:windows-wine  # 仅在诊断已知的 Windows 失败时使用（需要 wine）；该信号由 CI 负责
pnpm run doc-sync       # 文档门禁（scripts/run-gates.ts）
pnpm run test:docs      # 快速文档检查（无需构建；doc-quick 聚合）
pnpm run website:build  # VitePress 构建（同时充当死链检查）
pnpm dsh --profile headless "task"  # 从源码跑一个任务（需要 DEEPSEEK_API_KEY）
pnpm run demo:ptc -- "task"  # 无头 PTC 模式运行（需要 key）
pnpm run dev:web | dev:desktop  # 先 build:artifacts 再启动；Web 还会在文件改动时重建客户端 bundle。start:web | start:desktop 跳过构建
make web|dev-web|desktop|dev-desktop|build  # 同样的命令；ARGS='--no-open' 用于传递选项
```

### 宿主沙箱导致的失败

如果必需的 `gh`、`pnpm`、构建、测试或生成器命令，因为沙箱拦截了凭据、网络、IPC、文件监听或嵌套 `sandbox-exec` 而失败，就原样重试，并申请范围最窄的宿主提权。必须有沙箱拦截的证据；绝不通过绕过测试失败或绕过产品沙箱来「解决」问题。

### 本地跑对得上的检查

推送前遵循 [dsh-pre-push-checks](.agents/skills/dsh-pre-push-checks/SKILL.md)，只汇报实际跑过的命令。`gh stack sync` 之后立刻验证；检查未通过不得合并。

- 证据要与被改动的面匹配：针对性行为测试、面向模型／用户输出的快照、文档改动跑 `doc-sync`（文档同步门禁）、发布路径跑构建后的冒烟测试、模型提供商改动跑真实 API e2e。
- 绝不因为要提交或推送就默认跑全套，或重跑已经通过的检查。穷尽覆盖与平台矩阵由 CI 负责；只有在用户明确要求、诊断 CI、或改动确实无法避免地涉及全仓库时，才在本地完整预演。
- CI 的覆盖率门是 `test:coverage`，不是 `test`（[原因](docs/testing.md)）。
- 开发时用 `build:artifacts`；在声称完成之前，在最近一次 `build:artifacts` 之后跑 `build:check`，或直接跑 `build`（[布局](docs/development.md#typescript-project-layout)）。
- **Web 浏览器自动化与 GIF 录制：** 用 `pnpm dsh web --patch apps/web/tests/pin-browse-picker.overlay.yml` 启动，以启用[页内目录选择器](apps/web/tests/pin-browse-picker.overlay.yml)；只有在明确要测原生选择器行为时才省略这个 overlay。

## 密钥 / .env

Windows 打包与签名：[必读](apps/desktop/windows-signing/README.md)。

真实 API 测试与 demo 读取 `DEEPSEEK_API_KEY`、可选的 `DEEPSEEK_BASE_URL`，以及仓库根的 `.env`。`cordis.yml` 只在插件的 `config` 和配置项的 `disabled` 两处允许 `!!js`（绝不用 `!js`），其余元数据一律按字面量解析，所以按需组合同样要用 overlay 实现（[loader 配置](docs/cordis-primer.md#loader-configuration)）。绝不提交凭据。没有 key 时 CI 的 e2e 会自行跳过；key 策略归 [testing.md](docs/testing.md)。

## 约定

- 包名统一为 `@deepseek-ai/dsh-<name>`；vendor 经过[重设作用域](docs/rescope.md)处理并对外发布。Harness 包把 `@deepseek-ai/cordis` 声明在 `peerDependencies`／`devDependencies`。workspace 依赖声明段里，DSH 自身的包用 `workspace:*`，vendor／native 用 `workspace:~`（[规则](.agents/notes/implemented/process/2026-08-10-npm-release-sequences.md)）。
- 全仓库使用 ESM（`"type": "module"`）。跨包 import 用包名，本地相对 import 带 `.ts` 后缀。配置类子进程在纯净 Node 下运行构建后的 `lib/`；针对源码的回归测试使用各自声明的启动方式（[测试策略](docs/testing.md#test-subprocess-launch-modes)）。`dsh` CLI 的源码启动（CLI，命令行界面）经 tsx 的 ESM-only hook 运行（`node --import tsx/esm`），它能到达的模块必须保持纯 ESM，不得有 CJS-only 导出（[源码启动约定](.agents/notes/implemented/architecture/2026-07-29-dsh-source-launch-tsx-esm.md)）。原始／Web 的 `cordis.yml` 中的裸插件必须出现在其 resolver manifest（元数据清单）的 `dependencies` 里；由 `verify-cordis-config` 强制。
- **注册都是 effect**：每一项贡献都走 `ctx.effect()`／`ctx.on()`；注册表的 `register()` 返回 disposer（资源释放函数），无论是直接返回还是通过其文档化的注册句柄返回。
- **类型化事件使用声明合并**，事件映射表本身可合并扩展。事件 JSDoc 需要 `@mode` 和负载的 `@param`。公共服务方法要写明形参和非 void 返回值。除非事件信封带 `ignorable: true`，`SessionEventMap` 的成员在读取时都是必需项。只有当既有判别字段无法阻止误解读时才递增 `SESSION_FORMAT_VERSION`；同一版本号内的改动要求读取端行为安全（[评审](.agents/notes/implemented/process/2026-10-08-session-reader-compatibility-review.md)）。
- **按判别标记 switch。** 闭合 union 以 `assertNever` 收尾；可扩展合并的 union 走一个有文档说明的默认分支。
- **waterfall（瀑布式事件）监听器必须调用 `next()`** 完成委派；不调用就 return 会短路整条链（[语义](docs/cordis-primer.md#cordis-waterfall-semantics)）。
- **模型可见 ⟺ 已记录**：凡是进入模型请求的内容都必须能从会话日志重建；新的模型可见输入需要一个会话事件。
- **会话投影：** 新建、扩展或评审一个投影，或把一个折叠辅助函数迁移成投影时，遵循 [dsh-session-projection](.agents/skills/dsh-session-projection/SKILL.md)。
- **加插件，不改循环**：新行为挂在文档化的扩展点上；改动 agent loop（智能体循环）必须同步更新 docs/architecture.md。
- **一个能力 seam 由 Service Definition／Service Provider／Consumer 三种角色构成。** 它是完整的，绝不等于其中某一个角色；只有当各角色需要独立演化时才拆包（[术语](docs/glossary.md#capability-seam)）。
- 当一个受维护的依赖确实能删掉我们自己拥有的代码和测试时，优先用它，而不是自己造（[策略](.agents/notes/implemented/process/2026-07-26-dependencies-over-hand-rolling.md)）。
- **包边界上显式优于隐式**：给默认值是实现里一个显式的 `resolve(request): Spec` 步骤，绝不是在 `run()` 里藏一个 `?? default`（`dsh-shell` 的 request／spec 拆分就是范本）。
- **插件里不写硬编码可调项**：随部署变化的选择要成为可从 cordis.yml 修改、且经过校验的 `Config` 字段；一个 `DEFAULT_*` 常量或测试钩子不算可配置。协议常量、外部规范和安全不变量保持固定。
- **配置错误要响亮失败**：错误自包含时在加载时报，否则在最早可解析的时刻报；绝不静默跳过缺失的引用对象。
- **跨边界的不透明 id 带品牌类型**（`dsh-brand` 的 `Branded<B>`），绝不用裸 `string`。
- **在类型化的同进程边界上信任 TypeScript。** 不要仅因为静态接口已要求某个值，就添加运行时校验、回退行为或针对恶意输入的测试；需要校验的位置是 parser／config、入队处、模型与工具的 JSON、持久化与文件、worker、进程、协议。
- **不得新增到 `unknown` 的断言**（`as unknown` 或 `<unknown>`）。保持或缩减现有的历史基线；替换时使用带类型的值或真正的校验（[规则](.agents/notes/implemented/process/2026-09-19-no-unknown-casts.md)）。
- **源码平面与产物平面绝不混用。** 静态门禁和测试通过 tsconfig 的 `paths` 把 workspace import 解析到 `src`，并且在干净工作树上通过；消费构建后 `lib/` 的门禁要声明该依赖（[布局](docs/development.md#typescript-project-layout)）。
- **保持编译 face 显式。** 同时拥有 Host 与 Client 两套程序的包，要暴露按 face 区分的叶子配置和一个只作 solution 的根配置；仓库级程序以一个 face 配置为种子，绝不用根 solution（[布局](docs/development.md#typescript-project-layout)）。
- **错误处理：** 使用带类型的结构化失败，以及本地化、可操作的报告。带编码的错误与预期内的工具失败使用 `HarnessError`。写清楚处理归属、隔离范围和失败保证；状态不可信或结果未知时，停止依赖它的工作并显式上报。遵循 [dsh-error-handling](.agents/skills/dsh-error-handling/SKILL.md)。
- **空的 `catch` 要写明错误是什么以及为什么**可以忽略；其 `try` 只包一条语句（[检查器](scripts/verify-empty-catch.ts)）。
- **注释保持局部。** 不复述代码、不扩写无关的注释、不在没有局部需要时解释远处的行为（[理由](.agents/skills/dsh-prose-standard/SKILL.md)）。
- **禁止拼出 `prove` + `nance`**（**注**：即禁用 `provenance` 一词）（[规则](.agents/notes/implemented/process/2026-08-26-ban-ambiguous-origin-label.md)）。
- **并列取值优先保持对称**；无法解释的不对称通常意味着漏掉了一次抽取。
- **测试描述行为，不描述正确性。** 行为过时就连同它的测试一起改；在 PR（Pull Request）里说明原因。
- 只有需要长期保留的决策理由才写 Agent Note；机械性／局部改动豁免，局部 UI 改动也算（[范围](.agents/notes/README.md#when-to-write-one)）。archived 下的 note 已冻结：绝不编辑，也不要当作现行权威（[归档策略](.agents/notes/README.md#archiving-and-deletion)）。
- **官方插件美术：** 官方及官方 experimental 插件图标使用 [dsh-official-plugin-artwork](.agents/skills/dsh-official-plugin-artwork/SKILL.md)；新字符落地前需取得设计师批准。
- **客户端 UI 文案归语言包所有。** 产品文案一律经类型化字典和 `t`，或使用已本地化的基础组件属性；`verify-client-ui-i18n` 会拒绝硬编码文案（[决策](.agents/notes/implemented/architecture/2026-08-23-locale-owned-client-ui-copy.md)）。英文文案（含插件标题）使用句首大写（[规则](.agents/skills/dsh-prose-standard/SKILL.md#required-coverage-by-prose-location)）。
- **UI 改动：** 以 [dsh-client-ui-ux](.agents/skills/dsh-client-ui-ux/SKILL.md) 作为设计与评审入口；其引用文件按需加载。
- **PR 预览要展示改动：** 当一个 PR 改了会话内容的渲染方式（例如新的消息种类，或一张很长的表）而预览样例中缺少该内容时，把它加入[预览生成器](packages/experimental/webworker-runtime/tests/vfs-example-fixture.ts)和当前的 fixture（测试前置数据）文件。
- **测试策略**见 [docs/testing.md](docs/testing.md)。每个非平凡的、模型侧或产品用户可感知的改动都要更新一个无 key 的录制会话快照；[快照归属](snapshots/AGENTS.md)规定顶层树只放会话驱动的用例，其余预期输出放在各自的 owner 目录。fixture 要能在 macOS／Linux 回放；改 fixture，不要改归一化逻辑。
- **从一开始就设计好每个工具的 UI 呈现。** Host 侧的展示转换器保持纯函数；Web 卡片从原始事件和持久化的结果元数据推导（[实操手册](docs/cookbook/adding-a-tool.md)）。
- **为能力 seam、生命周期路径和 transcript（文本记录）输出规划单元、e2e 与快照覆盖**；快照框架缺失的支持能力在同一个改动里补齐。
- **两个 SDK 都要同步映射 loop 的变化。** 改动 agent loop、会话生命周期或 `SessionEventMap` 时，在同一个 PR 里更新 TypeScript 与 Python SDK 的预期输出；`pnpm run test` 两者都不覆盖（[覆盖面](docs/testing.md#when-a-snapshot-test-is-required)）。
- **有意地选择 PR 历史形态。** 独立改动要拆开；先修引入问题的那个 PR，再谈向下游传播。用 `rerere.enabled` 对分支做 rebase；只有在 PR 作者明确要求时才 forward-merge，并保留进行中的检查点。改写历史使用 `--force-with-lease`，远端有移动就中止，绝不用裸 `--force`（[理由](.agents/notes/implemented/process/2026-11-19-prefer-rebase-with-rerere.md)）。
- **标签：** 每个 PR 一个 `kind/*`，所有实质相关的 `area/*` 都要打上，并使用原生 Issue Type（[分类体系](.agents/notes/implemented/process/2026-08-08-unified-github-label-taxonomy.md)）。
- **PR 描述：** 每个 PR 的描述都用 [dsh-pr-description](.agents/skills/dsh-pr-description/SKILL.md) 撰写和更新。
- TODO 标记：`FIXME`／`TODO`／`XXX` 按紧急程度选用（[语义](docs/development.md)）。
- 每个文件结尾恰好一个换行；pre-commit 与 CI 用 `git diff --check` 把关。

## 评审规则

收工前，对照 [DSH 核心准则](docs/core-guidelines/README.md)自查。

改动以下任何一项之前，先读 [docs/defensive-patterns/README.md](docs/defensive-patterns/README.md)：包的对外接口、远程服务、客户端组件或状态、对话与会话行为，以及生命周期、并发、子进程、拆除代码。

## 类型安全与文档

所有代码都在 `strict: true` 和 `noImplicitAny` 下编译；每一个残留的 `any` 都要说明为什么无法收窄。每个模块和每个导出都要为其不显然的约定提供简明的 JSDoc；函数型导出要写 `@param`／`@returns`，由 `verify-export-jsdoc` 强制。声明在继承关系中的成员、插件协议的 slot、以及构造函数，其文档保留在声明它们的 Service Definition、协议或类上。

注释和文档陈述完整的约定与上下文，而不是推理过程。使用直接、具体的词。不要用隐喻。写下 `contract`、`boundary`、`shape` 之前，先问有没有更精确的名词能指称该对象：写「响应字段」「JSON 校验」「ESM 导出」，而不是 `response shape`、`validation boundary`、`module shape`。`contract` 只留给前置条件、后置条件、不变量、兼容性承诺，以及调用方、被调方、实现方、提供方、生产者、消费方所依赖的其他义务。字面上的进程、协议、安全、事务或生命周期边界保留原义。不要叙述控制流或测试、不要保留评审历史、不要复述代码。保留行为、失败、时机、归属和安全使用事实，并链接其理由。涉及决策时使用 [dsh-prose-standard](.agents/skills/dsh-prose-standard/SKILL.md)。能用机器检查的不变量要接进一个实际执行的顶层门禁，并证明每条改动过的验收路径都会拒绝非法用例。使用范围狭窄、有理由的例外，而不是全局关闭一条规则。

文档随每次代码改动一起更新：受影响的 README 与 JSDoc 约定同时改。常规双语工作遵循 [docs/AGENTS.md](docs/AGENTS.md)；只有用户显式调用才可运行 `dsh-translate-docs`。描述当前状态的行文、一段占一个物理行、一个事实只有一个归属、以及字数预算，都定义在那里。

## 编辑本文件

根目录和 `packages/` 下的 `CLAUDE.md` 是指向 `AGENTS.md` 的符号链接；编辑真实文件。每条规则保持自包含，同时链接到上层文档。在不损失清晰度的前提下压缩篇幅；当必需内容确实需要更多空间时，上调 `verify-doc-budgets` 的上限。

## Vendoring 策略

`vendor/` 下的包是固定版本的源码副本（带上游 SHA 的清单见 [vendor/README.md](vendor/README.md)）。按该处的同步流程更新，重新应用或撤销已登记的本地改动，然后重跑 `pnpm run test && pnpm run build`。
