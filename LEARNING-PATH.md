# DeepSeek Harness 学习路线（个人推进用）

> 这是一份个人学习追踪文档，**不属于** 仓库维护的 `docs/` 语料。
> 放在仓库根目录的原因：`docs/**` 下每篇文档都受双语配对门禁（`.md` / `.zh.md` / `.i18n.yaml`）与
> `verify-doc-budgets` 字数预算管控，个人笔记放进去会让 CI 变红；本文件不在任何门禁的扫描模式内，
> 也不要随功能 PR 一起提交。

打包：NODE_USE_ENV_PROXY=1

文档内链接一律指向中文版（`.zh.md`）。5 个例外保持英文，因为它们依仓库规则只维护英文，本就没有中文对侧文件：[docs/AGENTS.md](docs/AGENTS.md)、[packages/client/AGENTS.md](packages/client/AGENTS.md)、[docs/i18n/terminology.md](docs/i18n/terminology.md)（该表本身中英并列）、以及两个 skill 定义 [dsh-pre-push-checks](.agents/skills/dsh-pre-push-checks/SKILL.md)、[dsh-pr-description](.agents/skills/dsh-pr-description/SKILL.md)。注意根 [AGENTS.zh.md](AGENTS.zh.md) 是个人自存译文，不在语料门禁范围内。

目标：从「完全不了解本项目」推进到「能按仓库标准独立开发并交付一个插件特性」。
预估总时长：约 2–3 周（阶段 6 与阶段 5 并行养成）。

## 0. 先校准：这个项目是什么

deepseek-harness（`dsh`）是一个**全插件**的 agent 运行时。底座是名为 **Cordis** 的插件框架，产品的每一部分——模型适配器、工具注册表、Session 日志、甚至 agent 循环本身——都是挂进同一个 `ctx` 的插件，因此都能从配置文件替换。没有需要打补丁的「核心」。

推论：学这个仓库 ≠ 学一个 agent 业务代码库，而是学 **Cordis 插件模型 + 一组挂载点**。想改行为，永远是「在旁边挂一个插件」，而不是「改循环」。权威清单见 [docs/architecture.zh.md](docs/architecture.zh.md) 的「新行为的归属位置」一节。

---

## 阶段 1｜环境准备（0.5 天）

前置：Node `^24.22.3 || >=26.13.1`、Corepack 管理的 pnpm（仓库锁 `11.28.5`）、Git 2.26+。

- [ ] `pnpm install`
- [ ] `pnpm run build`（产出 `lib/` 产物；后续 `pnpm dsh` 直接用产物运行）
- [ ] 读 [docs/development.zh.md](docs/development.zh.md) 的「搭建教程」一节

依据：development.md 的前置清单。阶段 3、4 的实操都依赖这一步装好的产物。

## 阶段 2｜先当用户，跑通一次真实任务（0.5 天）

不读代码，先用起来一次，让后面的抽象有落点。

- [ ] `pnpm dsh web` → 打开 `http://127.0.0.1:3080`
- [ ] **Settings → Models** 填入 DeepSeek API key（保存即生效，无需重启）
- [ ] **Choose workspace** 选一个目录，发起会话，发送：「总结这个仓库并指出其主要包」
- [ ] 观察它读文件、跑命令、请求审批
- [ ] 读 [README.zh.md](README.zh.md) 的「运行」一节 + [docs/user/guide/index.zh.md](docs/user/guide/index.zh.md)

**验收**：能说清「一个 workspace + 一个 session + 一次审批」分别发生在哪里。

## 阶段 3｜学 Cordis（2–3 天，唯一必须按顺序通读的部分）

不需要 API key。先花 20 分钟读概念速览 [docs/cordis-primer.zh.md](docs/cordis-primer.zh.md)，它的「五个核心概念」就是全部骨架：

| 概念 | 一句话 |
|---|---|
| 插件（Plugin） | 实现 `Service` 的对象或函数，在 `apply(ctx)` 里注册能力 |
| 上下文（Context） | 服务仓库；别人靠 `ctx.<key>` 找能力，而不是 import 具体实现 |
| 依赖注入（`inject`） | 声明依赖，加载顺序由服务需求决定 |
| 类型化事件（Typed events） | `emit` / `waterfall` / `parallel` / `serial` / `bail` 五种分发模式 |
| 可逆注册（Reversible effects） | 一切注册走 `ctx.effect()` / `ctx.on()`，插件卸载自动撤销 |

然后**动手**过 [Cordis 教程](docs/cordis-tutorial/index.zh.md) 七章，在 `tmp/cordis-tutorial/` 里每章都跑 `node --import tsx ../../vendor/cordis/bin.js`：

- [ ] 01 [1. 编写第一个插件](docs/cordis-tutorial/01-first-plugin.zh.md)
- [ ] 02 [2. 生命周期与 effect](docs/cordis-tutorial/02-lifecycle-and-effects.zh.md)
- [ ] 03 [3. 服务](docs/cordis-tutorial/03-services.zh.md)
- [ ] 04 [4. 事件](docs/cordis-tutorial/04-events.zh.md)
- [ ] 05 [5. 配置](docs/cordis-tutorial/05-config.zh.md)
- [ ] 06 [6. 组合与 HMR](docs/cordis-tutorial/06-composition-and-hmr.zh.md)
- [ ] 07 [7. 进入 harness](docs/cordis-tutorial/07-into-the-harness.zh.md)（注册一个真正可被模型调用的工具）

两个必须在此阶段形成的习惯：

1. **`waterfall` 监听器一定要调 `next()`**——直接 return 会把整条链短路。这是新人最常踩的坑，语义见 [docs/cordis-primer.zh.md](docs/cordis-primer.zh.md) 的「Cordis Waterfall 语义」。
2. **TypeScript 声明合并**（`declare module '@deepseek-ai/cordis'`）只给类型地图加条目，运行时的服务或事件必须另外提供。教程第 3 章有完整例子。

**验收**：第 7 章跑通，并能解释「插件卸载时我的注册去了哪里」。

## 阶段 4｜写第一个 Harness 插件（1–2 天）

从这里开始，代码跑在真实 harness 服务旁边，而不是 scratch 目录。按 [docs/user/develop/](docs/user/develop/basic/index.zh.md) 三级递进：

**basic/**
- [ ] [第一个插件](docs/user/develop/basic/index.zh.md)（用 `--patch` 把本地插件插进 web profile）
- [ ] [开发一个工具](docs/user/develop/basic/tool.zh.md)（工具定义 DSL）
- [ ] [插件配置](docs/user/develop/basic/config.zh.md)（接受用户配置）
- [ ] [打包与安装插件](docs/user/develop/basic/publish.zh.md)

**framework/**
- [ ] [插件与生命周期](docs/user/develop/framework/index.zh.md)（Fiber 状态机 `PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED`、依赖驱动加载、dispose 语义、HMR）
- [ ] [服务与依赖](docs/user/develop/framework/service.zh.md)
- [ ] [事件系统](docs/user/develop/framework/events.zh.md)

**practice/**
- [ ] [能力的三种角色设计](docs/user/develop/practice/index.zh.md)
- [ ] [LLM 适配器](docs/user/develop/practice/llm-adapter.zh.md)
- [ ] [动态组合插件树](docs/user/develop/practice/dynamic-cordis.zh.md)

第一个练习就用文档给的 patch 姿势，这是理解本项目的钥匙——**你不改代码，你插一行配置**：

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

参考真实 compose 样本：[apps/cli/config/examples/](apps/cli/config/examples)（`ptc.yml`、`team-mode.yml`、`session-control.overlay.yml`、`mcp-memory`）。

**验收**：跑 `dsh --profile web --dump-config`，能认出其中哪几行是自己插进去的，并说清 profile / bundle / patch 层的优先级关系。

## 阶段 5｜读架构，装进行为地图（3–5 天，之后当查阅手册）

现在才正读 [docs/architecture.zh.md](docs/architecture.zh.md)（它第 5 行假定读者已懂 Cordis，所以排在阶段 3、4 之后）。

- [ ] 「Cordis」与「Profile 与组合包」→ 分层组合与 patch 优先级。配套：[packages/boot/app-boot/README.zh.md](packages/boot/app-boot/README.zh.md)、[docs/config-catalog.zh.md](docs/config-catalog.zh.md)
- [ ] 「核心包」表 → 6 个 `ctx` key 各拥有什么。配套：[docs/subsystems/session.zh.md](docs/subsystems/session.zh.md)、[docs/subsystems/core.zh.md](docs/subsystems/core.zh.md)、[docs/subsystems/tools.zh.md](docs/subsystems/tools.zh.md)、[docs/subsystems/llm-streaming.zh.md](docs/subsystems/llm-streaming.zh.md)
- [ ] 「事件」的三域 → Session 事件（持久）／Agent 事件（在飞）／Capability 事件（策略）。配套：[docs/event-producer-consumer.zh.md](docs/event-producer-consumer.zh.md)
- [ ] **「轮次流程」** → step 与 turn 的区别；`agent/pre-step` → `step/start` → `agent/request` → `llm/stream` → `tool/call` → `tools/pre-execute/execute/post-execute` → `step/end` 这条链；哪 4 个事件是 waterfall。配套：[docs/agent-lifecycle.zh.md](docs/agent-lifecycle.zh.md)、[docs/tool-execution-pipeline.zh.md](docs/tool-execution-pipeline.zh.md)、[packages/core/agent-loop/README.zh.md](packages/core/agent-loop/README.zh.md)
- [ ] 「会话日志」→ 日志是模型上下文的唯一事实源，`deriveMessages()` 从日志投影历史。配套：[docs/subsystems/persistence.zh.md](docs/subsystems/persistence.zh.md)
- [ ] 「能力 seam」→ 一个可换能力 = Service Definition + Service Provider + Consumer，**三角色齐全才叫 seam**。配套：[docs/capability-seams.zh.md](docs/capability-seams.zh.md)

**两条铁律（违反会被 review 直接打回）**：

1. **Model-visible ⟺ logged**：任何进入模型请求的内容都必须能从 Session 日志重建；新的模型可见输入要配一个 session event。
2. **Registration 是 effect**：所有贡献走 `ctx.effect()` / `ctx.on()`，`register()` 必须返回 disposer。

**验收**：给任意一个产品功能（如「上下文压缩」「子 agent 委托」「权限审批」），能在 [extension-cookbook 的「功能→机制映射」表](docs/cookbook/extension-cookbook.zh.md) 中指出它挂在哪个事件或服务上。这张表就是「全插件」主张的可验证证据。

## 阶段 6｜独立开发第一个真实特性（1–2 周）

以 cookbook 为主干，**查表式阅读，不要通读**。

- [ ] [docs/cookbook/adding-a-tool.zh.md](docs/cookbook/adding-a-tool.zh.md) — 工具定义，以及执行策略的选型规则：`tools/pre-execute` 管许可、`ctx.tools.guard()` 管单调终局拒绝、`tools/execute` 管超时重试指标、`tools/post-execute` 改结果、`tools/result` 观测
- [ ] [docs/cookbook/adding-a-package.zh.md](docs/cookbook/adding-a-package.zh.md) — 新包逐文件清单、`package.json` 硬性不变量（`private: true`、`type: module`、`@deepseek-ai/cordis` 同时进 peer 与 dev）、角色命名表（Registry / Runtime / Resolver / Provider / Backend 等不许乱起名）
- [ ] 需要换模型供应商 → [docs/cookbook/adding-an-llm-adapter.zh.md](docs/cookbook/adding-an-llm-adapter.zh.md)
- [ ] 需要动持久化 → [docs/cookbook/adding-a-session-format-version.zh.md](docs/cookbook/adding-a-session-format-version.zh.md)、[docs/cookbook/reviewing-persistence-type-changes.zh.md](docs/cookbook/reviewing-persistence-type-changes.zh.md)

**练手项目（难度递增，全程不碰 agent loop）**：

- [ ] **L1** 一个只读工具：把已有统计信息暴露给模型，并设计它的 UI 呈现
- [ ] **L2** 一个 hook 插件：照 [extension-cookbook 的「钩子插件（以权限门禁为例）」](docs/cookbook/extension-cookbook.zh.md)，在 `tools/pre-execute` 上按规则返回 `deny`
- [ ] **L3** 一个完整 seam：自己定义 Service + 一个 local provider + 一个消费它的 tool，拆成三个包（模板：`dsh-shell` / `dsh-bash-local` / `dsh-tool-bash`）

## 阶段 7｜按仓库标准交付（与阶段 6 并行养成）

本仓库最「重」的地方是门禁，不是代码量。

- [ ] 规范：根 [AGENTS.zh.md](AGENTS.zh.md) 的「约定」一节 — branded id 不用裸 `string`、闭合 union 以 `assertNever` 收尾、类型化失败用 `HarnessError`、禁止新增 `as unknown`、注释不复述代码、空 `catch` 必须命名错误
- [ ] 测试：[docs/testing.zh.md](docs/testing.zh.md)。CI 的覆盖率门是 `pnpm run test:coverage`（**不是** `test`）；重要变更需更新无 key 录制回放的 snapshot
- [ ] 文档同步：改类型 → 同一 PR 更新 owning subsystems 页；中英成对文件一起改并用 `pnpm run verify-translation-pairing --write <pair>` 重录；跑 `pnpm run doc-sync`
- [ ] 推送前：[dsh-pre-push-checks](.agents/skills/dsh-pre-push-checks/SKILL.md) 选最小充分命令集，不要反射式跑全家桶
- [ ] 交付前自检：[docs/core-guidelines/README.zh.md](docs/core-guidelines/README.zh.md) + [docs/defensive-patterns/README.zh.md](docs/defensive-patterns/README.zh.md)（改 client 状态、远程服务、生命周期／并发／子进程代码前必读对应那页）
- [ ] PR 描述：[dsh-pr-description](.agents/skills/dsh-pr-description/SKILL.md)

## 阶段 8｜选一个方向深入

- [ ] 前端 / Web Client → [docs/subsystems/conversation.zh.md](docs/subsystems/conversation.zh.md)、[packages/client/AGENTS.md](packages/client/AGENTS.md)、[docs/web-styling.zh.md](docs/web-styling.zh.md)、[docs/ui-radius.zh.md](docs/ui-radius.zh.md)
- [ ] Shell / 沙箱 / 终端 → [docs/capability-seams.zh.md](docs/capability-seams.zh.md) 与 `packages/shell`、`sandbox`、`terminal` 的 README
- [ ] 子 agent / 工作流 / Team → [docs/subsystems/subagent.zh.md](docs/subsystems/subagent.zh.md)、[docs/subsystems/agent-team.zh.md](docs/subsystems/agent-team.zh.md)
- [ ] SDK / 协议桥 → `packages/sdk`、[packages/acp/acp/README.zh.md](packages/acp/acp/README.zh.md)、[python/README.zh.md](python/README.zh.md)
- [ ] 持久化 / Session 格式 → [docs/session-format-status.zh.md](docs/session-format-status.zh.md)、[docs/persistence-catalog.zh.md](docs/persistence-catalog.zh.md)、[docs/persistence-changes/README.zh.md](docs/persistence-changes/README.zh.md)

---

## 三条读书方法，能省掉一半困惑

1. **本文件的链接已指向中文版**；手动浏览其他路径时，把 `.md` 换成 `.zh.md` 即可。每篇文档 H1 下方第二行就是语言切换行。中英同等权威，不是机翻附录；术语表在 [docs/i18n/terminology.md](docs/i18n/terminology.md)，配对契约在 [docs/i18n/README.zh.md](docs/i18n/README.zh.md)。
2. **文档只描述自己的主题，细节一律往下层链接**。所以「这篇没讲清楚」通常意味着该点拥有它的下层文档或包 README，该跳过去而不是原地追问。别指望读一篇就懂。分层路由表在 [docs/AGENTS.md](docs/AGENTS.md) 第 19–34 行：architecture 只讲行为，subsystems 只讲类型定义，Agent Notes 只讲理由，cookbook 只讲步骤，postmortem 只讲事故。
3. **有些关键信息故意不在 `docs/` 里**：决策理由在 [.agents/notes/](.agents/notes/README.zh.md)（`implemented/` 用现在时描述已发布现实；`archived/` 是冻结历史，**不可当现行权威**）；每个包的对外契约在包自己的 README；给 agent 的可复用流程在 `.agents/skills/`。

## 里程碑对照表

| 阶段 | 时长 | 完成标志 |
|---|---|---|
| 1–2 环境与运行 | 1 天 | 跑通一次真实任务 |
| 3 Cordis 教程 | 2–3 天 | 七章全跑通，懂 waterfall 的 `next()` |
| 4 第一个插件 | 1–2 天 | 在 `--dump-config` 里认出自己的行 |
| 5 架构 | 3–5 天 | 能把任意功能映射到扩展点 |
| 6 独立开发 | 1–2 周 | L2 hook 插件 + L3 三角色 seam |
| 7 交付标准 | 并行 | `test:coverage` / `doc-sync` / `typecheck` 全绿 |

地基是**阶段 3（Cordis）**和**阶段 5 的「轮次流程」**，其余都可以现查。不要试图先通读 [docs/subsystems/README.zh.md](docs/subsystems/README.zh.md) 那两百多个文件——那是参考层，是查的，不是读的。

## 推进记录

| 日期 | 完成项 | 卡住的地方 / 收获 |
|---|---|---|
|  |  |  |
|  |  |  |
