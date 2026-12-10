# UI 测试

<cite>
**本文引用的文件**   
- [文档：测试策略](file://docs/testing.md)
- [Vitest 根配置](file://vitest.config.ts)
- [Web 浏览器测试配置](file://vitest.web.config.ts)
- [性能测试配置](file://vitest.web.perf.config.ts)
- [期望输出测试配置](file://vitest.expected.config.ts)
- [客户端测试运行时入口](file://packages/test-support/client-runtime/src/index.ts)
- [UI 渲染器客户端组件测试](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx)
- [Web 端到端测试示例：访问确认](file://apps/web/tests/access-confirmation.e2e.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

本文面向 DeepSeek Harness 中的 UI 插件与 Web 界面测试，目标是帮助开发者编写可维护的单元测试、集成测试和端到端测试。仓库采用分层测试策略：单元测试覆盖包内源码，真实 API 端到端测试验证完整产品路径，快照测试固定用户可见输出，Web 浏览器快照测试比较构建产物，性能基准测试约束 CPU、内存和时间预算。

对于 UI 插件，推荐优先使用真实实现，只对昂贵或不确定边界进行 Mock；对组件测试，推荐使用客户端测试运行时装配真实 Slot 注册表、Session 服务和 React 渲染链路；对异步行为，应通过 `act`、等待器和超时预算稳定调度；对视觉回归，应使用 Web 快照流水线并在 CI 中只允许受控刷新。

## 项目结构

仓库将测试按“层”组织，而不是把所有 UI 测试放在单一目录：

- **单元测试**位于各包的 `tests/**` 下，由根 Vitest 配置统一收集。
- **Web 浏览器端到端测试**位于 `apps/web/tests/**/*.e2e.ts`，由 Web 专用配置串行化执行并生成快照。
- **性能测试**位于 `apps/web/tests/**/*.perf.ts` 以及客户端包的 `.perf.client.ts` 文件。
- **期望输出测试**位于 CLI 和包的 `*.expected.e2e.ts` 文件中。
- **客户端测试运行时**位于 `packages/test-support/client-runtime`，为 UI 插槽、Session、Store 和主题提供测试装配能力。

```mermaid
graph TB
A["根 Vitest 配置"] --> B["线程安全项目"]
A --> C["进程绑定项目"]
D["Web 浏览器配置"] --> E["端到端测试"]
D --> F["快照测试"]
G["性能配置"] --> H["性能测试"]
I["期望输出配置"] --> J["CLI 与包期望测试"]
K["客户端测试运行时"] --> L["插槽测试"]
K --> M["Session 与 Store 测试"]
K --> N["主题与响应式测试"]
```

**图表来源**
- [Vitest 根配置:233-288](file://vitest.config.ts#L233-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)
- [期望输出测试配置:6-20](file://vitest.expected.config.ts#L6-L20)
- [客户端测试运行时入口:1-13](file://packages/test-support/client-runtime/src/index.ts#L1-L13)

**章节来源**
- [文档：测试策略:7-17](file://docs/testing.md#L7-L17)
- [Vitest 根配置:147-157](file://vitest.config.ts#L147-L157)
- [Web 浏览器测试配置:7-16](file://vitest.web.config.ts#L7-L16)

## 核心组件

### 分层测试策略

| 层级 | 命令 | 目标 | 关键规则 |
|---|---|---|---|
| 单元测试 | `pnpm run test` | 包源码、脚本和示例规格 | 测试与代码同域；每个注册点应有生命周期清理测试；优先覆盖边缘情况、错误路径、事件顺序和并发竞争 |
| 覆盖率门禁 | `pnpm run test:coverage` | `packages/*/*/src` 每文件 100% | 未覆盖行常被视为死代码；行覆盖率必要但不充分 |
| 真实 API 端到端 | `pnpm run test:e2e` | 带密钥的真实模型调用 | 无密钥时自跳过；覆盖写入、多轮对话、工具调用和中途取消 |
| 期望输出 | `pnpm run test:expected` | 无会话往返的组装输出 | CLI 使用 `test`，浏览器使用 `test:web` |
| 性能基准 | `pnpm run test:bench` | `benchmarks/` 用户路径 | 在 Node 中运行计时代码；强制时间、堆和缩放预算 |
| 快照 | `pnpm run test:snapshot` | 记录会话回放结果 | 父级文件名与子级角色需一致；变更需审查差异 |
| Web 浏览器快照 | `pnpm run test:web` | Chromium 与 WebKit 快照 | CI 只允许回放；本地记录或刷新后必须审查差异 |

**章节来源**
- [文档：测试策略:7-17](file://docs/testing.md#L7-L17)

### 测试环境搭建

根 Vitest 配置通过 `setupFiles` 注入代理环境、DOM 环境和官方列表守卫，使测试在统一环境中运行。它同时定义两个项目：

- **线程安全项目**：默认使用 fork 池，避免共享线程上的 Node 解析问题。
- **进程绑定项目**：单独运行需要 VM 模块或进程全局状态的测试。

Web 浏览器测试配置则加载环境变量、启用 Web 快照序列器，并将 `apps/web/tests` 下的端到端和快照测试放入串行项目。

```mermaid
flowchart TD
Start["启动测试"] --> Setup["加载 setupFiles"]
Setup --> Project{"选择项目"}
Project --> |"线程安全"| ThreadSafe["fork 池 + 通用 include/exclude"]
Project --> |"进程绑定"| ProcessBound["VM 模块 + 受限 include"]
ThreadSafe --> Run["执行规格"]
ProcessBound --> Run
Run --> Cleanup["清理资源"]
```

**图表来源**
- [Vitest 根配置:233-288](file://vitest.config.ts#L233-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)

**章节来源**
- [Vitest 根配置:236-288](file://vitest.config.ts#L236-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)

### Mock 策略

仓库明确偏好真实实现，只在以下边界使用 Mock：

- 外部 LLM 适配器
- 网络请求
- 时钟
- 昂贵或不确定副作用

对于桥接工具调用，推荐保留真实工具注册表和管线，仅用 Mock 适配器替换模型输入。这样断言的是数据是否真正流动，而不是手写替身是否满足假设。

**章节来源**
- [文档：测试策略:27-31](file://docs/testing.md#L27-L31)

### 异步测试处理

UI 组件测试应遵循以下模式：

1. 使用 `@testing-library/react` 的 `act` 包裹状态更新。
2. 使用 `vi.waitFor` 等待异步副作用完成。
3. 使用 `afterEach` 清理 DOM、恢复 Mock 和卸载 React 树。
4. 对插槽测试，使用客户端测试运行时提供的 `stabilizer`，避免直接操作微任务批处理。

```mermaid
sequenceDiagram
participant Test as "测试"
participant Runtime as "客户端测试运行时"
participant React as "React 渲染"
participant Store as "Store 与 Session"
Test->>Runtime : "mount 插件"
Runtime->>React : "act 包装 fiber.await"
React->>Store : "订阅状态"
Test->>Runtime : "触发交互"
Runtime->>React : "act 更新 owner props"
React-->>Test : "稳定后的视图"
Test->>Runtime : "dispose 释放"
```

**图表来源**
- [客户端测试运行时入口:255-257](file://packages/test-support/client-runtime/src/index.ts#L255-L257)
- [客户端测试运行时入口:335-356](file://packages/test-support/client-runtime/src/index.ts#L335-L356)
- [UI 渲染器客户端组件测试:1-23](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx#L1-L23)

**章节来源**
- [UI 渲染器客户端组件测试:1-23](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx#L1-L23)
- [客户端测试运行时入口:255-257](file://packages/test-support/client-runtime/src/index.ts#L255-L257)

## 架构总览

UI 测试体系由四层组成：

1. **配置层**：根 Vitest、Web 浏览器、性能和期望输出配置分别管理不同测试类型。
2. **运行时层**：客户端测试运行时装配 Cordis Context、SlotRegistry、Session、Workspace、Remote 和主题。
3. **组件层**：组件测试通过 `renderRoot`、`declare`、`renderSlot` 和 `storeOf` 断言声明、注册、作用域、Store 和销毁。
4. **端到端层**：Web 端到端测试驱动真实应用入口，并通过快照比较构建产物。

```mermaid
graph TB
Config["测试配置"] --> Runtime["客户端测试运行时"]
Runtime --> Component["插槽与组件"]
Component --> Store["Store 与 Session"]
Component --> Theme["主题与响应式"]
Runtime --> EndToEnd["Web 端到端测试"]
EndToEnd --> Snapshot["浏览器快照"]
Performance["性能配置"] --> Bench["性能测试"]
```

**图表来源**
- [Vitest 根配置:233-288](file://vitest.config.ts#L233-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)
- [客户端测试运行时入口:1-13](file://packages/test-support/client-runtime/src/index.ts#L1-L13)

## 详细组件分析

### 客户端测试运行时

客户端测试运行时是 UI 插件测试的核心。它提供：

- `SlotTestRuntime.create()`：创建包含真实 Context、SlotRegistry、Renderer、Session 和 Workspace 的双倍对象。
- `mount(plugin)`：挂载插件 Fiber，并在缺少依赖时快速失败。
- `declare(children, frame)`：声明根插槽及其子插槽。
- `renderSlot(key, owner, opts)`：渲染指定插槽并返回局部视图。
- `storeOf(key, session)`：获取插槽对应的 Store 实例。
- `dispose()`：卸载 React 树、释放 Fiber、清理 Session 作用域和本地存储。

```mermaid
classDiagram
class SlotTestRuntime {
+ctx
+slots
+root
+sessions
+remote
+workspaces
+panelInfo
+theme
+fileUpload
+create()
+mount(plugin, config)
+declare(children, frame)
+renderSlot(key, owner, opts)
+storeOf(key, session)
+factoryOf(name)
+flush()
+dispose()
}
class TestRoot {
+declare(children, frame)
+release()
}
class FeatureHandle {
+fiber
+dispose()
}
SlotTestRuntime --> TestRoot : "拥有"
SlotTestRuntime --> FeatureHandle : "创建"
```

**图表来源**
- [客户端测试运行时入口:194-227](file://packages/test-support/client-runtime/src/index.ts#L194-L227)
- [客户端测试运行时入口:235-325](file://packages/test-support/client-runtime/src/index.ts#L235-L325)
- [客户端测试运行时入口:335-356](file://packages/test-support/client-runtime/src/index.ts#L335-L356)
- [客户端测试运行时入口:404-428](file://packages/test-support/client-runtime/src/index.ts#L404-L428)
- [客户端测试运行时入口:441-464](file://packages/test-support/client-runtime/src/index.ts#L441-L464)
- [客户端测试运行时入口:521-535](file://packages/test-support/client-runtime/src/index.ts#L521-L535)

#### 组件测试流程

```mermaid
flowchart TD
Create["创建运行时"] --> Mount["挂载插件"]
Mount --> Declare["声明插槽"]
Declare --> Render["渲染插槽"]
Render --> Assert["断言 Store、DOM 和副作用"]
Assert --> Update["更新 owner props"]
Update --> Assert
Assert --> Dispose["释放运行时"]
```

**图表来源**
- [客户端测试运行时入口:312-325](file://packages/test-support/client-runtime/src/index.ts#L312-L325)
- [客户端测试运行时入口:335-356](file://packages/test-support/client-runtime/src/index.ts#L335-L356)
- [客户端测试运行时入口:404-428](file://packages/test-support/client-runtime/src/index.ts#L404-L428)
- [客户端测试运行时入口:441-464](file://packages/test-support/client-runtime/src/index.ts#L441-L464)
- [客户端测试运行时入口:521-535](file://packages/test-support/client-runtime/src/index.ts#L521-L535)

**章节来源**
- [客户端测试运行时入口:1-13](file://packages/test-support/client-runtime/src/index.ts#L1-L13)
- [客户端测试运行时入口:194-227](file://packages/test-support/client-runtime/src/index.ts#L194-L227)
- [客户端测试运行时入口:235-325](file://packages/test-support/client-runtime/src/index.ts#L235-L325)
- [客户端测试运行时入口:335-356](file://packages/test-support/client-runtime/src/index.ts#L335-L356)
- [客户端测试运行时入口:404-428](file://packages/test-support/client-runtime/src/index.ts#L404-L428)
- [客户端测试运行时入口:441-464](file://packages/test-support/client-runtime/src/index.ts#L441-L464)
- [客户端测试运行时入口:521-535](file://packages/test-support/client-runtime/src/index.ts#L521-L535)

### 插槽测试

插槽测试应遵循以下原则：

- 使用 `declare` 声明插槽，而不是手工构建框架。
- 使用 `renderSlot` 渲染单个插槽，并使用 `[data-slot="key"]` 作为快照根。
- 使用 `update` 替换 owner props 并触发重新渲染。
- 使用 `storeOf` 获取 Store 实例，断言动作驱动的写入。
- 在 `afterEach` 中调用 `dispose`，确保 Fiber、Session 作用域和 DOM 被正确清理。

**章节来源**
- [客户端测试运行时入口:103-122](file://packages/test-support/client-runtime/src/index.ts#L103-L122)
- [客户端测试运行时入口:394-428](file://packages/test-support/client-runtime/src/index.ts#L394-L428)
- [客户端测试运行时入口:441-464](file://packages/test-support/client-runtime/src/index.ts#L441-L464)
- [客户端测试运行时入口:475-492](file://packages/test-support/client-runtime/src/index.ts#L475-L492)
- [客户端测试运行时入口:521-535](file://packages/test-support/client-runtime/src/index.ts#L521-L535)

### 用户交互测试

用户交互测试应通过真实渲染路径驱动，而不是直接调用内部方法。推荐做法：

1. 使用 `renderRoot` 或 `renderSlot` 获得 Testing Library 视图。
2. 使用 `fireEvent` 或 `userEvent` 模拟点击、输入和键盘操作。
3. 使用 `act` 包裹交互，确保 React 状态更新完成。
4. 使用 `vi.waitFor` 等待异步副作用。
5. 断言 Store 状态、DOM 结构和用户可见输出。

```mermaid
sequenceDiagram
participant Test as "测试"
participant View as "Testing Library 视图"
participant Runtime as "客户端测试运行时"
participant Store as "Store"
Test->>View : "fireEvent.click"
View->>Runtime : "触发组件回调"
Runtime->>Store : "写入状态"
Store-->>View : "通知重新渲染"
View-->>Test : "稳定后的 DOM"
Test->>Store : "断言状态"
```

**图表来源**
- [UI 渲染器客户端组件测试:1-23](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx#L1-L23)
- [客户端测试运行时入口:388-392](file://packages/test-support/client-runtime/src/index.ts#L388-L392)
- [客户端测试运行时入口:441-464](file://packages/test-support/client-runtime/src/index.ts#L441-L464)

**章节来源**
- [UI 渲染器客户端组件测试:1-23](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx#L1-L23)
- [客户端测试运行时入口:388-392](file://packages/test-support/client-runtime/src/index.ts#L388-L392)

### 端到端测试

Web 端到端测试位于 `apps/web/tests`，由 Web 浏览器配置串行执行。它们：

- 加载真实宿主入口。
- 构建插件 CSS。
- 比较 `snapshots/web/` 和 `apps/web/tests/expected/` 输出。
- 在 CI 中只允许回放模式。
- 在无密钥时自跳过真实模型用例。

```mermaid
sequenceDiagram
participant CI as "CI"
participant WebConfig as "Web 浏览器配置"
participant Browser as "Chromium / WebKit"
participant App as "Web 应用"
participant Snapshot as "快照对比"
CI->>WebConfig : "执行 test : web"
WebConfig->>Browser : "串行运行 e2e"
Browser->>App : "启动应用"
App-->>Browser : "渲染页面"
Browser->>Snapshot : "生成截图"
Snapshot-->>CI : "比对基线"
```

**图表来源**
- [Web 浏览器测试配置:7-16](file://vitest.web.config.ts#L7-L16)
- [Web 浏览器测试配置:26-42](file://vitest.web.config.ts#L26-L42)

**章节来源**
- [Web 浏览器测试配置:7-16](file://vitest.web.config.ts#L7-L16)
- [Web 浏览器测试配置:26-42](file://vitest.web.config.ts#L26-L42)

### 快照测试

快照测试用于固定用户可见输出。规则包括：

- 非平凡模型、协议或人类可见变更应在同一 PR 中添加或更新记录会话场景。
- 父级文件名为 `session[.vN].jsonl`，子级角色为 `session.<ordinal>[.vN].jsonl`。
- 变更时使用 `test:snapshot:record` 或 `test:snapshot:refresh`，并审查所有差异。
- Web 渲染证据与相同 Session 并存。

**章节来源**
- [文档：测试策略:14-17](file://docs/testing.md#L14-L17)

### 性能测试

性能测试由 `vitest.web.perf.config.ts` 管理，支持：

- `apps/web/tests/**/*.perf.ts`
- `packages/client/ui-conversation/tests/**/*.perf.client.ts`
- `packages/experimental/client-ui-stats/tests/**/*.perf.client.ts`

性能测试使用 `--expose-gc` 暴露垃圾回收，以便进行内存诊断。钩子超时为 180 秒，测试超时为 600 秒，适合长时间运行的性能测量。

```mermaid
flowchart TD
Start["启动性能测试"] --> GC["暴露垃圾回收"]
GC --> Include["匹配 .perf.ts 文件"]
Include --> Measure["测量 CPU、内存和时间"]
Measure --> Report["报告样本和聚合结果"]
```

**图表来源**
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)

**章节来源**
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)

## 依赖关系分析

UI 测试依赖关系如下：

- 根 Vitest 配置负责测试发现、项目划分、覆盖率收集和平台排除。
- Web 浏览器配置依赖 Web 快照序列器和项目拆分脚本。
- 客户端测试运行时依赖 Cordis、React、SlotRegistry、Session 和 Store。
- 端到端测试依赖 Web 应用构建产物和浏览器环境。
- 性能测试依赖 Node 的 `--expose-gc` 标志。

```mermaid
graph TB
Root["根 Vitest 配置"] --> Projects["线程安全项目"]
Root --> Process["进程绑定项目"]
Web["Web 浏览器配置"] --> Sequencer["快照序列器"]
Web --> Projects
ClientRuntime["客户端测试运行时"] --> Cordis["Cordis Context"]
ClientRuntime --> Slots["SlotRegistry"]
ClientRuntime --> React["React"]
ClientRuntime --> Session["Session 服务"]
E2E["端到端测试"] --> Web
Perf["性能测试"] --> GC["垃圾回收"]
```

**图表来源**
- [Vitest 根配置:233-288](file://vitest.config.ts#L233-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)
- [客户端测试运行时入口:18-53](file://packages/test-support/client-runtime/src/index.ts#L18-L53)
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)

**章节来源**
- [Vitest 根配置:233-288](file://vitest.config.ts#L233-L288)
- [Web 浏览器测试配置:18-42](file://vitest.web.config.ts#L18-L42)
- [客户端测试运行时入口:18-53](file://packages/test-support/client-runtime/src/index.ts#L18-L53)
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)

## 性能考量

性能测试应避免测量模型和网络延迟，只关注本地开销。推荐做法：

- 在 Node 中运行已构建的 JavaScript，而不是 TSX。
- 使用新鲜数据和私有临时根进行冷启动采样。
- 显式保留缓存以进行热启动采样。
- 保持输入、验证、完成条件和可达输出一致。
- 报告所有样本和决定结果的聚合值。
- 不在浏览器基准中引入生产导出，也不复制算法到“基准实现”。

**章节来源**
- [性能测试配置:11-26](file://vitest.web.perf.config.ts#L11-L26)

## 故障排查指南

常见 UI 测试问题及处理方式：

| 问题 | 可能原因 | 处理方式 |
|---|---|---|
| 组件未卸载 | `afterEach` 未调用 `dispose` | 在清理阶段卸载 React 树并释放 Fiber |
| 异步状态不稳定 | 未使用 `act` 或 `vi.waitFor` | 包裹状态更新并等待副作用完成 |
| 快照不一致 | 随机数据或未清理本地存储 | 使用确定性 fixture 并在 `dispose` 中清理 |
| 端到端超时 | 并行执行导致资源竞争 | 使用 Web 配置的串行项目 |
| 覆盖率缺失 | 分支需要浏览器级 harness | 补充组件测试或使用已记录的豁免说明 |
| 性能波动 | 未控制缓存或输入 | 固定输入并区分冷启动与热启动 |

**章节来源**
- [客户端测试运行时入口:521-535](file://packages/test-support/client-runtime/src/index.ts#L521-L535)
- [UI 渲染器客户端组件测试:14-19](file://packages/client/ui-renderer/tests/ui-renderer.client.spec.tsx#L14-L19)
- [Web 浏览器测试配置:34-40](file://vitest.web.config.ts#L34-L40)

## 结论

DeepSeek Harness 的 UI 测试体系以分层策略为核心：单元测试保证源码质量，端到端测试验证真实产品路径，快照测试固定用户可见输出，性能测试约束资源预算。对于 UI 插件，推荐使用客户端测试运行时装配真实 Slot、Session 和 Store，只对昂贵或不确定边界进行 Mock。对于异步行为，应通过 `act`、等待器和超时预算稳定调度。对于视觉回归，应使用 Web 快照流水线并在 CI 中只允许受控刷新。