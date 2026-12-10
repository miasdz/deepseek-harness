# Cordis 插件基础

<cite>
**本文引用的文件**
- [Cordis 入门](file://docs/cordis-primer.md)
- [教程：第一个插件](file://docs/cordis-tutorial/01-first-plugin.md)
- [教程：生命周期与效果](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [教程：服务](file://docs/cordis-tutorial/03-services.md)
- [教程：事件](file://docs/cordis-tutorial/04-events.md)
- [教程：配置](file://docs/cordis-tutorial/05-config.md)
- [教程：组合与热重载](file://docs/cordis-tutorial/06-composition-and-hmr.md)
- [教程：接入 Harness](file://docs/cordis-tutorial/07-into-the-harness.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介

Cordis 是 DeepSeek Harness 内部使用的插件框架。它把应用拆成可加载、可卸载、可热重载的插件，并通过上下文暴露稳定的服务能力。插件作者不需要编写框架启动代码；`cordis.yml` 描述插件树，Cordis 负责解析、挂载、依赖等待、事件分发和资源清理。

本文件面向首次接触 Cordis 的开发者，说明插件的基本结构、函数式插件定义、加载机制、生命周期管理、服务注册与依赖注入、事件通信方式，以及调试技巧。文档中的示例路径来自官方教程，便于在仓库中直接对照阅读。

## 项目结构

Cordis 相关概念和示例集中在 `docs` 目录：

- `docs/cordis-primer.md` 给出五个核心思想、事件分发模式、Waterfall 语义、加载器配置规则和实践约定。
- `docs/cordis-tutorial/` 提供从零开始的七章教程，覆盖第一个插件、生命周期、服务、事件、配置、组合与热重载、以及接入真实 Harness 能力。

```mermaid
graph TB
Primer["Cordis 入门<br/>核心思想与约定"]
Tutorial["Cordis 教程<br/>逐步实践"]
FirstPlugin["第一个插件"]
Lifecycle["生命周期与效果"]
Services["服务与依赖注入"]
Events["事件与分发模式"]
Config["配置与校验"]
Composition["组合与热重载"]
Harness["接入 Harness 工具链"]
Primer --> Tutorial
Tutorial --> FirstPlugin
FirstPlugin --> Lifecycle
Lifecycle --> Services
Services --> Events
Events --> Config
Config --> Composition
Composition --> Harness
```

**图表来源**
- [Cordis 入门:7-13](file://docs/cordis-primer.md#L7-L13)
- [教程：第一个插件:5-31](file://docs/cordis-tutorial/01-first-plugin.md#L5-L31)
- [教程：生命周期与效果:5-96](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L5-L96)
- [教程：服务:5-96](file://docs/cordis-tutorial/03-services.md#L5-L96)
- [教程：事件:5-142](file://docs/cordis-tutorial/04-events.md#L5-L142)
- [教程：配置:5-109](file://docs/cordis-tutorial/05-config.md#L5-L109)
- [教程：组合与热重载:5-111](file://docs/cordis-tutorial/06-composition-and-hmr.md#L5-L111)
- [教程：接入 Harness:5-100](file://docs/cordis-tutorial/07-into-the-harness.md#L5-L100)

**章节来源**
- [Cordis 入门:1-46](file://docs/cordis-primer.md#L1-L46)
- [教程：第一个插件:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)

## 核心组件

Cordis 的核心由插件、上下文、服务、事件、效果和 Fiber 状态机组成。

| 概念 | 作用 | 关键行为 |
|---|---|---|
| 插件 | 描述插件贡献的能力 | 可以是函数、对象或继承 `Service` 的类 |
| 上下文 | 插件之间的稳定访问点 | 通过 `ctx.<key>` 获取已注册服务 |
| 服务 | 按名称暴露的稳定能力 | 通过 `super(ctx, 'name')` 注册，卸载时自动移除 |
| 依赖注入 | 声明必需服务 | 未满足时插件保持 `PENDING`，不崩溃 |
| 事件 | 插件间解耦通信 | 支持 `emit`、`parallel`、`serial`、`bail`、`waterfall` |
| 效果 | 可撤销的资源注册 | 通过 `ctx.effect()` 或内置 API 注册，卸载时回收 |
| Fiber | 单个插件实例的运行句柄 | 经历 `PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED` |

**章节来源**
- [Cordis 入门:7-13](file://docs/cordis-primer.md#L7-L13)
- [教程：生命周期与效果:68-83](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L68-L83)
- [教程：服务:5-96](file://docs/cordis-tutorial/03-services.md#L5-L96)
- [教程：事件:80-92](file://docs/cordis-tutorial/04-events.md#L80-L92)

## 架构总览

Cordis 的加载流程从根上下文开始，Loader 读取 `cordis.yml`，逐个解析插件条目并挂载。插件通过 `inject` 声明依赖，未满足时进入 `PENDING`；满足后执行 `apply`。插件注册的 effect、监听器和子插件会随父插件卸载而统一回收。

```mermaid
flowchart TD
Start["启动 Cordis"] --> RootContext["创建根上下文"]
RootContext --> MountLoader["挂载 Loader 插件"]
MountLoader --> ReadConfig["读取 cordis.yml"]
ReadConfig --> ResolveEntry["解析插件条目"]
ResolveEntry --> CheckInject{"所需服务是否就绪？"}
CheckInject --> |否| Pending["进入 PENDING"]
CheckInject --> |是| Apply["执行 apply(ctx)"]
Apply --> RegisterEffects["注册 effect、监听器、子插件"]
RegisterEffects --> Active["进入 ACTIVE"]
Active --> Runtime["运行期调用与事件"]
Runtime --> Unload{"触发卸载？"}
Unload --> |配置变更、热重载、依赖丢失| Disposing["执行反向释放"]
Disposing --> Disposed["进入 DISPOSED"]
Pending --> ServiceAvailable{"依赖变为可用？"}
ServiceAvailable --> |是| Apply
ServiceAvailable --> |否| Pending
```

**图表来源**
- [教程：第一个插件:45-51](file://docs/cordis-tutorial/01-first-plugin.md#L45-L51)
- [教程：生命周期与效果:68-83](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L68-L83)
- [教程：服务:74-78](file://docs/cordis-tutorial/03-services.md#L74-L78)

## 详细组件分析

### 插件基本结构与三种定义形式

Cordis 接受三种插件形式：

1. **函数插件**：导出 `apply(ctx)`，是最常用的形式。
2. **对象插件**：导出包含 `name` 和 `apply(ctx)` 的对象。
3. **类插件**：继承 `Service`，构造函数接收 `ctx` 和服务名。

函数插件适合只注册 effect 或简单副作用；当需要向 `ctx` 暴露方法时，应使用类插件。

```mermaid
classDiagram
class Context {
+plugin(child)
+effect(disposer)
+on(event, listener)
+emit(name, ...args)
+get(key)
}
class Service {
+constructor(ctx, name)
}
class FunctionPlugin {
+apply(ctx)
}
class ObjectPlugin {
+name
+apply(ctx)
}
class GreeterService {
+greet(who)
}
Context --> FunctionPlugin : "调用"
Context --> ObjectPlugin : "调用"
Context --> GreeterService : "作为插件挂载"
Service <|-- GreeterService : "继承"
```

**图表来源**
- [教程：第一个插件:53-77](file://docs/cordis-tutorial/01-first-plugin.md#L53-L77)
- [教程：服务:20-42](file://docs/cordis-tutorial/03-services.md#L20-L42)

**章节来源**
- [教程：第一个插件:53-77](file://docs/cordis-tutorial/01-first-plugin.md#L53-L77)

### 生命周期管理与 Fiber 状态机

插件的生命周期由 Cordis 管理。插件可能因配置编辑、热重载、显式释放或依赖服务消失而被卸载。所有通过 Cordis API 建立的注册都是 effect，会在所属插件卸载时自动撤销。

Fiber 的状态变化如下：

```mermaid
stateDiagram-v2
[*] --> PENDING
PENDING --> LOADING : "依赖就绪"
LOADING --> ACTIVE : "apply 完成"
LOADING --> FAILED : "apply 或配置校验失败"
ACTIVE --> UNLOADING : "触发卸载"
UNLOADING --> DISPOSED : "全部释放完成"
FAILED --> DISPOSED : "清理失败资源"
```

**图表来源**
- [教程：生命周期与效果:68-83](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L68-L83)

`ctx.effect()` 用于管理 Cordis 不直接管理的资源，例如定时器、连接或 watcher。effect 的执行体在加载阶段运行，返回的 disposer 在卸载阶段运行。多个异步 disposer 并发执行；若必须顺序释放，应在同一个 disposer 内 await。

**章节来源**
- [教程：生命周期与效果:5-96](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L5-L96)

### 服务注册与依赖注入

服务是插件之间共享能力的命名契约。提供者通过 `super(ctx, 'serviceName')` 注册实例，消费者通过 `ctx.serviceName` 访问。依赖通过 `inject` 声明，而不是通过 `cordis.yml` 的顺序决定加载顺序。

```mermaid
sequenceDiagram
participant Loader as "加载器"
participant Provider as "服务提供者插件"
participant Consumer as "服务消费者插件"
participant Ctx as "上下文"
Loader->>Provider : 解析并尝试挂载
Provider->>Ctx : super(ctx, 'greeter')
Ctx-->>Provider : 注册 greeter 服务
Loader->>Consumer : 解析并检查 inject
Consumer->>Ctx : 检查 greeter 是否存在
Ctx-->>Consumer : 存在则继续
Consumer->>Ctx : ctx.greeter.greet('world')
Ctx-->>Consumer : 返回结果
```

**图表来源**
- [教程：服务:20-42](file://docs/cordis-tutorial/03-services.md#L20-L42)
- [教程：服务:44-72](file://docs/cordis-tutorial/03-services.md#L44-L72)

如果依赖服务在运行期被卸载或替换，所有注入该服务的插件也会被卸载并重新加载，从而避免持有过期引用。可选依赖可通过 `ctx.get('name')` 探测，不会阻塞插件加载。

**章节来源**
- [教程：服务:5-96](file://docs/cordis-tutorial/03-services.md#L5-L96)

### 事件系统与 Waterfall 拦截

事件让插件在不互相导入的情况下通信。事件类型通过 TypeScript 声明合并加入 `Events` 接口，使 `ctx.emit` 和 `ctx.on` 具备完整类型提示。

| 分发模式 | 调用方式 | 语义 |
|---|---|---|
| `emit` | `ctx.emit(name, ...args)` | 同步广播，不收集返回值 |
| `parallel` | `await ctx.parallel(name, ...args)` | 所有监听器并行执行并一起等待 |
| `serial` | `await ctx.serial(name, ...args)` | 按注册顺序依次执行，首个非空返回值终止后续 |
| `bail` | `ctx.bail(name, ...args)` | `serial` 的同步版本 |
| `waterfall` | `ctx.waterfall(name, ...args, next)` | 中间件式拦截，可转换或短路 |

Waterfall 是拦截决策的主要机制。监听器可以调用 `next()` 委托给下游，也可以不调用 `next()` 直接返回，形成“否决”语义。只观察或标注的监听器必须调用 `next()`，否则会静默吞掉下游默认行为。

```mermaid
flowchart TD
Start["调用 ctx.waterfall"] --> Listener1["监听器 1 执行"]
Listener1 --> Decision1{"是否调用 next()？"}
Decision1 --> |是| Listener2["监听器 2 执行"]
Decision1 --> |否| Return1["返回监听器 1 的值"]
Listener2 --> Decision2{"是否调用 next()？"}
Decision2 --> |是| Default["执行默认实现"]
Decision2 --> |否| Return2["返回监听器 2 的值"]
Default --> Return3["返回默认值"]
Return1 --> End["结束"]
Return2 --> End
Return3 --> End
```

**图表来源**
- [教程：事件:94-138](file://docs/cordis-tutorial/04-events.md#L94-L138)

**章节来源**
- [教程：事件:5-145](file://docs/cordis-tutorial/04-events.md#L5-L145)
- [Cordis 入门:15-36](file://docs/cordis-primer.md#L15-L36)

### 配置校验与易变字段

插件可以通过导出 `Config` 声明运行时配置。配置在进入 `apply` 前被校验，错误会导致插件进入 `FAILED` 状态，而不是半配置运行。

- 普通字段在值变化时会走完整的更新流程。
- 标记为 `.volatile()` 的字段在每次操作时读取最新值，不会触发插件重新挂载。
- 易变字段的直接读取应保留引用，或使用 `.get()` 获取当前快照。
- 配置中的 `!!js` 表达式只在 `config` 和 `disabled` 字段中生效。

```mermaid
flowchart TD
Entry["cordis.yml 条目"] --> Parse["解析 name 与 config"]
Parse --> Validate{"Schema 校验通过？"}
Validate --> |否| Failed["插件进入 FAILED"]
Validate --> |是| Apply["传入已验证的配置执行 apply"]
Apply --> VolatileCheck{"字段是否 volatile？"}
VolatileCheck --> |是| LiveRead["运行时读取最新值"]
VolatileCheck --> |否| StableRef["使用稳定引用"]
```

**图表来源**
- [教程：配置:7-68](file://docs/cordis-tutorial/05-config.md#L7-L68)
- [教程：配置:70-109](file://docs/cordis-tutorial/05-config.md#L70-L109)

**章节来源**
- [教程：配置:1-112](file://docs/cordis-tutorial/05-config.md#L1-L112)
- [Cordis 入门:37-40](file://docs/cordis-primer.md#L37-L40)

### 组合、热重载与诊断

`cordis.yml` 是应用的插件树。每个条目可以有 `id`、`name`、`config`、`disabled`、分组和隔离等元数据。`id` 让加载器能区分“编辑现有条目”和“删除再新增”，从而只卸载和重新挂载真正变化的部分。

热重载依赖两个前提：

1. 卸载会释放 effect。
2. 加载遵循依赖关系。

因此，HMR 插件可以在保存时卸载旧实例、加载新代码，并重新执行 `apply`。

如果插件从未打印任何内容，最常见原因是 `inject` 声明的服务没有提供者，插件停留在 `PENDING`。可以通过遍历 `ctx.registry` 检查每个 Fiber 的状态来诊断。

**章节来源**
- [教程：组合与热重载:7-114](file://docs/cordis-tutorial/06-composition-and-hmr.md#L7-L114)

### 接入 Harness 的真实能力

教程第七章展示了如何注册一个模型可调用的工具：

- 通过 `inject: ['tools']` 等待工具注册表就绪。
- 使用 `ctx.tools.register(defineTool({...}))` 注册工具。
- 通过 `ctx.tools.execute(...)` 驱动一次真实工具调用。
- 通过 `ctx.on('tools/result', ...)` 观察结果事件。

这种设计让工具提供方和观察者插件互不感知对方，仅通过服务和事件连接。

**章节来源**
- [教程：接入 Harness:7-100](file://docs/cordis-tutorial/07-into-the-harness.md#L7-L100)

## 依赖关系分析

Cordis 插件之间的依赖不是静态导入，而是运行时声明：

- `inject` 声明硬依赖。
- `ctx.get` 探测可选依赖。
- 事件订阅是单向通知，不形成强耦合。
- 配置通过 `Config` schema 绑定到插件。
- 热重载通过 `id` 和 Fiber 状态进行增量更新。

```mermaid
graph LR
A["Hello 插件"] --> B["生命周期演示插件"]
B --> C["Greeter 服务"]
C --> D["Consumer 消费者"]
E["Stats 服务"] --> F["Reporter 观察者"]
G["Tools 服务"] --> H["Greet 工具"]
H --> I["Tool Logger 观察者"]
```

**图表来源**
- [教程：第一个插件:23-31](file://docs/cordis-tutorial/01-first-plugin.md#L23-L31)
- [教程：生命周期与效果:29-42](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L29-L42)
- [教程：服务:32-57](file://docs/cordis-tutorial/03-services.md#L32-L57)
- [教程：事件:23-63](file://docs/cordis-tutorial/04-events.md#L23-L63)
- [教程：接入 Harness:20-71](file://docs/cordis-tutorial/07-into-the-harness.md#L20-L71)

**章节来源**
- [教程：服务:44-78](file://docs/cordis-tutorial/03-services.md#L44-L78)
- [教程：事件:80-92](file://docs/cordis-tutorial/04-events.md#L80-L92)

## 性能注意事项

- 插件条目在配置中并发启动，顺序不应作为加载顺序依据。
- `PENDING` 插件不会阻止进程退出，也不会无谓地占用事件循环。
- 多个异步 disposer 并发执行；需要顺序释放时应放在同一个 disposer 中。
- 易变字段适合高频读取的配置，但应避免长期持有其快照值。
- Waterfall 监听器若只观察，必须调用 `next()`，否则会影响下游性能与正确性。
- 热重载会卸载并重新加载插件，频繁修改大插件会增加启动成本。

[本节为通用指导，不直接分析具体源码文件]

## 故障排查指南

| 现象 | 可能原因 | 排查方式 |
|---|---|---|
| 插件完全没输出 | `inject` 依赖未满足，插件处于 `PENDING` | 遍历 `ctx.registry` 检查 Fiber 状态 |
| 配置报错但插件没运行 | Schema 校验失败，插件进入 `FAILED` | 查看校验错误信息 |
| 热重载后行为异常 | 旧 effect 未释放或 dispose 顺序不正确 | 确认资源在 `ctx.effect()` 中释放 |
| 日志看不到 HMR 消息 | 缺少控制台日志插件 | 添加 `@deepseek-ai/cordis-plugin-logger-console` |
| 工具插件不执行 | 未注入 `tools` 服务 | 添加 `inject: ['tools']` |
| 事件监听器未触发 | 事件名或参数类型不匹配 | 检查 `interface Events` 声明合并 |
| 配置修改未生效 | 字段不是易变字段，或普通值未变化 | 使用 `.volatile()` 或检查有效值差异 |

**章节来源**
- [教程：第一个插件:79-93](file://docs/cordis-tutorial/01-first-plugin.md#L79-L93)
- [教程：生命周期与效果:94-96](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L94-L96)
- [教程：服务:72-78](file://docs/cordis-tutorial/03-services.md#L72-L78)
- [教程：组合与热重载:42-43](file://docs/cordis-tutorial/06-composition-and-hmr.md#L42-L43)
- [教程：组合与热重载:61-110](file://docs/cordis-tutorial/06-composition-and-hmr.md#L61-L110)
- [教程：配置:53-68](file://docs/cordis-tutorial/05-config.md#L53-L68)

## 结论

Cordis 通过插件、上下文、服务、事件、效果和 Fiber 状态机构建了一个可组合、可热重载、可卸载的应用框架。插件作者只需声明自己贡献什么、依赖什么、监听什么，而不必关心全局启动顺序。依赖通过 `inject` 表达，事件通过类型化声明保证安全，效果保证资源可逆释放，Fiber 状态帮助定位加载问题。

对于初学者，建议按以下顺序学习：

1. 先写一个只打印的函数插件。
2. 再用 `ctx.effect()` 管理外部资源。
3. 接着注册服务并通过 `inject` 消费。
4. 然后声明事件并使用 Waterfall 做拦截。
5. 最后接入 `tools` 等服务，观察真实 Harness 行为。

**章节来源**
- [Cordis 入门:7-46](file://docs/cordis-primer.md#L7-L46)
- [教程：第一个插件:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [教程：生命周期与效果:1-99](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L1-L99)
- [教程：服务:1-99](file://docs/cordis-tutorial/03-services.md#L1-L99)
- [教程：事件:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [教程：配置:1-112](file://docs/cordis-tutorial/05-config.md#L1-L112)
- [教程：组合与热重载:1-114](file://docs/cordis-tutorial/06-composition-and-hmr.md#L1-L114)
- [教程：接入 Harness:1-110](file://docs/cordis-tutorial/07-into-the-harness.md#L1-L110)

## 附录

### 快速上手清单

- 创建一个导出 `name` 和 `apply(ctx)` 的文件。
- 在 `cordis.yml` 中添加 `- name: './your-plugin.ts'`。
- 使用 `node --import tsx ../../vendor/cordis/bin.js` 运行。
- 需要外部资源时，使用 `ctx.effect()` 并返回 disposer。
- 需要其他插件能力时，使用 `inject` 声明依赖。
- 需要跨插件通信时，声明 `interface Events` 并使用 `ctx.emit` 或 `ctx.on`。
- 需要可热重载配置时，使用 `.volatile()`。
- 插件不工作时，检查 Fiber 是否为 `PENDING`。

### 推荐继续阅读

- [Cordis 入门](file://docs/cordis-primer.md)
- [教程：第一个插件](file://docs/cordis-tutorial/01-first-plugin.md)
- [教程：生命周期与效果](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [教程：服务](file://docs/cordis-tutorial/03-services.md)
- [教程：事件](file://docs/cordis-tutorial/04-events.md)
- [教程：配置](file://docs/cordis-tutorial/05-config.md)
- [教程：组合与热重载](file://docs/cordis-tutorial/06-composition-and-hmr.md)
- [教程：接入 Harness](file://docs/cordis-tutorial/07-into-the-harness.md)