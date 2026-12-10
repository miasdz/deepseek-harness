# Cordis 插件框架

<cite>
**本文档引用的文件**   
- [docs/cordis-primer.md](file://docs/cordis-primer.md)
- [docs/cordis-tutorial/index.md](file://docs/cordis-tutorial/index.md)
- [docs/cordis-tutorial/01-first-plugin.md](file://docs/cordis-tutorial/01-first-plugin.md)
- [docs/cordis-tutorial/02-lifecycle-and-effects.md](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [docs/cordis-tutorial/03-services.md](file://docs/cordis-tutorial/03-services.md)
- [docs/cordis-tutorial/04-events.md](file://docs/cordis-tutorial/04-events.md)
- [docs/cordis-tutorial/05-config.md](file://docs/cordis-tutorial/05-config.md)
- [docs/cordis-tutorial/06-composition-and-hmr.md](file://docs/cordis-tutorial/06-composition-and-hmr.md)
- [docs/cordis-tutorial/07-into-the-harness.md](file://docs/cordis-tutorial/07-into-the-harness.md)
- [docs/cordis-api/context.md](file://docs/cordis-api/context.md)
- [docs/cordis-api/service.md](file://docs/cordis-api/service.md)
- [docs/cordis-api/events.md](file://docs/cordis-api/events.md)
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
10. [附录](#附录)

## 简介
Cordis 是 DeepSeek Harness 内置的插件框架，围绕“上下文 + 服务 + 事件 + 效果”构建。插件通过声明式配置加载，按依赖自动排序；服务以键名在上下文中暴露；事件提供类型化的广播与拦截能力；所有注册都作为可撤销的效果管理，从而支持热重载与有序清理。本指南面向初学者提供入门路径，同时为有经验的开发者梳理高级特性、最佳实践与排障方法。

## 项目结构
本仓库将 Cordis 的概念文档、教程与生成的 API 参考集中在 docs 目录下：
- 概念与原则：docs/cordis-primer.md
- 分步教程：docs/cordis-tutorial/*（从第一个插件到接入 Harness）
- 生成式 API 参考：docs/cordis-api/{context,service,events}.md

```mermaid
graph TB
A["概念与原则<br/>docs/cordis-primer.md"] --> B["教程索引<br/>docs/cordis-tutorial/index.md"]
B --> C["第1章 第一个插件<br/>01-first-plugin.md"]
B --> D["第2章 生命周期与效果<br/>02-lifecycle-and-effects.md"]
B --> E["第3章 服务<br/>03-services.md"]
B --> F["第4章 事件<br/>04-events.md"]
B --> G["第5章 配置<br/>05-config.md"]
B --> H["第6章 组合与HMR<br/>06-composition-and-hmr.md"]
B --> I["第7章 接入Harness<br/>07-into-the-harness.md"]
J["API 参考: Context<br/>docs/cordis-api/context.md"] --> K["API 参考: Service<br/>docs/cordis-api/service.md"]
J --> L["API 参考: Events<br/>docs/cordis-api/events.md"]
```

**图表来源** 
- [docs/cordis-primer.md:1-46](file://docs/cordis-primer.md#L1-L46)
- [docs/cordis-tutorial/index.md:1-61](file://docs/cordis-tutorial/index.md#L1-L61)
- [docs/cordis-api/context.md:1-369](file://docs/cordis-api/context.md#L1-L369)
- [docs/cordis-api/service.md:1-114](file://docs/cordis-api/service.md#L1-L114)
- [docs/cordis-api/events.md:1-208](file://docs/cordis-api/events.md#L1-L208)

**章节来源**
- [docs/cordis-primer.md:1-46](file://docs/cordis-primer.md#L1-L46)
- [docs/cordis-tutorial/index.md:1-61](file://docs/cordis-tutorial/index.md#L1-L61)

## 核心组件
- 插件对象
  - 函数插件：导出 apply(ctx)，由 Loader 挂载并执行。
  - 对象插件：包含 name 与 apply(ctx)。
  - 类插件：继承 Service，构造时向上下文注册自身。
- 上下文 Context
  - 代理式容器，提供 get/set/provide/accessor/mixin 等反射能力。
  - 扩展 extend()、隔离 isolate()、拦截 intercept() 创建子作用域。
  - 混入 events、logger、registry 等服务到 ctx。
- 服务 Service
  - 基类，构造时注册到 ctx.<name>，随 Fiber 卸载自动注销。
  - 支持 init/check/invoke/metadata/extend/tracker/mergeIntercept/resolveIntercept 等静态钩子。
- 事件系统 Events
  - emit/parallel/serial/bail/waterfall 五种分发模式。
  - on/once 注册监听器，返回 disposer，随 Fiber 卸载移除。
- 效果 Effect
  - ctx.effect(() => () => dispose) 统一管理资源生命周期。
  - 内置注册（on、plugin、服务注册、工具注册等）均作为效果。

**章节来源**
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [docs/cordis-api/context.md:1-369](file://docs/cordis-api/context.md#L1-L369)
- [docs/cordis-api/service.md:1-114](file://docs/cordis-api/service.md#L1-L114)
- [docs/cordis-api/events.md:1-208](file://docs/cordis-api/events.md#L1-L208)

## 架构总览
Cordis 以 Context 为中心，Loader 读取 cordis.yml 解析插件树，逐个挂载 Fiber。Fiber 负责状态机（PENDING→LOADING→ACTIVE→UNLOADING→DISPOSED），并在 ACTIVE 阶段完成服务注册、事件监听与效果安装。依赖通过 inject 声明，未满足则保持 PENDING；热重载时卸载旧实例并重新加载新代码。

```mermaid
sequenceDiagram
participant User as "用户"
participant Loader as "Loader(配置文件)"
participant Root as "根Context"
participant Fiber as "插件Fiber"
participant Registry as "RegistryService"
participant Events as "EventsService"
participant Reflect as "ReflectService"
User->>Root : 启动应用
Root->>Loader : 读取cordis.yml
Loader->>Root : 解析插件条目(name/config/disabled/id)
loop 每个插件条目
Root->>Fiber : 创建并进入LOADING
Fiber->>Registry : plugin(...) / inject[...]
alt 依赖未满足
Fiber-->>Root : 状态=PENDING
else 依赖已满足
Fiber->>Fiber : 执行apply(ctx, config)
Fiber->>Reflect : provide()/accessor()/mixin()
Fiber->>Events : on()/once()
Fiber->>Fiber : effect(()=>dispose)
Fiber-->>Root : 状态=ACTIVE
end
end
Note over Loader,Fiber : 热重载时卸载旧Fiber，重新加载新代码
```

**图表来源** 
- [docs/cordis-tutorial/02-lifecycle-and-effects.md:68-94](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L68-L94)
- [docs/cordis-tutorial/06-composition-and-hmr.md:23-59](file://docs/cordis-tutorial/06-composition-and-hmr.md#L23-L59)
- [docs/cordis-api/context.md:14-100](file://docs/cordis-api/context.md#L14-L100)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)

## 详细组件分析

### 插件对象与三种形态
- 函数插件：最简形式，仅导出 apply(ctx)。
- 对象插件：导出 { name, apply(ctx) }，便于诊断显示名称。
- 类插件：继承 Service，构造函数中调用 super(ctx, 'name') 注册服务，同时该类本身可作为插件被挂载。

```mermaid
classDiagram
class Context {
+get(name, strict?)
+set(name, value)
+provide(name, value)
+accessor(name, options)
+mixin(name, mixins)
+extend(meta)
+isolate(name, label)
+intercept(name, config)
}
class Service {
+name : string
+init
+check
+invoke
+metadata
+extend
+tracker
+mergeIntercept
+resolveIntercept
}
class FunctionPlugin {
+apply(ctx)
}
class ObjectPlugin {
+name : string
+apply(ctx)
}
class ClassPlugin extends Service {
+constructor(ctx, name)
}
FunctionPlugin --> Context : "使用"
ObjectPlugin --> Context : "使用"
ClassPlugin --> Context : "注册为ctx.<name>"
```

**图表来源** 
- [docs/cordis-tutorial/01-first-plugin.md:53-77](file://docs/cordis-tutorial/01-first-plugin.md#L53-L77)
- [docs/cordis-api/service.md:1-114](file://docs/cordis-api/service.md#L1-L114)
- [docs/cordis-api/context.md:239-369](file://docs/cordis-api/context.md#L239-L369)

**章节来源**
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)

### 服务声明与依赖注入
- 提供者：继承 Service，super(ctx, 'name') 注册；通过 declare module 合并 Context 类型，获得类型安全。
- 消费者：导出 inject = ['name']，Cordis 保证 apply 内该服务可用；若提供者缺失，消费者保持 PENDING。
- 可选依赖：使用 ctx.get('name', false) 探测是否存在，避免阻塞加载。

```mermaid
flowchart TD
Start(["插件加载"]) --> CheckInject["检查inject列表"]
CheckInject --> AllReady{"所有依赖已提供?"}
AllReady -- 否 --> Pending["保持PENDING"]
AllReady -- 是 --> RunApply["执行apply(ctx, config)"]
RunApply --> Provide["ctx.provide()/Service注册"]
Provide --> Active["状态=ACTIVE"]
Pending --> Wait["等待提供者出现或超时"]
Wait --> |提供者上线| RunApply
Wait --> |提供者消失| Unload["卸载依赖方并重新评估"]
```

**图表来源** 
- [docs/cordis-tutorial/03-services.md:44-79](file://docs/cordis-tutorial/03-services.md#L44-L79)
- [docs/cordis-api/context.md:241-318](file://docs/cordis-api/context.md#L241-L318)

**章节来源**
- [docs/cordis-tutorial/03-services.md:1-99](file://docs/cordis-tutorial/03-services.md#L1-L99)

### 事件通信与分发模式
- 声明：通过 declare module '@deepseek-ai/cordis' 中的 interface Events 声明事件签名。
- 分发：
  - emit：同步广播，忽略返回值。
  - parallel：并发运行，全部 await。
  - serial：顺序 await，首个非空/非false/非undefined 返回值短路。
  - bail：同步版 serial。
  - waterfall：around-middleware，最后一个参数为 next，不调用 next 即否决。
- 监听：ctx.on/once 注册，返回 disposer；卸载时自动移除。

```mermaid
sequenceDiagram
participant Producer as "生产者(StatsService)"
participant Bus as "EventsService"
participant Listener as "监听器(reporter)"
Producer->>Bus : emit('stats/report', name, count)
Bus->>Listener : 同步回调(忽略返回值)
Note over Producer,Bus : 也可使用parallel/serial/bail/waterfall
```

**图表来源** 
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [docs/cordis-api/events.md:8-187](file://docs/cordis-api/events.md#L8-L187)

**章节来源**
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)

### 效果注册与生命周期管理
- 效果：ctx.effect(() => dispose) 用于托管外部资源（定时器、连接、watcher）。
- 内置效果：ctx.on、ctx.plugin、服务注册、工具注册等都会自动附加到当前 Fiber。
- Fiber 状态机：PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED（失败分支 FAILED）。
- 卸载顺序：disposer 逆序启动，多个异步 disposer 并发执行；如需严格顺序，应在同一 disposer 内串行 await。

```mermaid
stateDiagram-v2
[*] --> PENDING
PENDING --> LOADING : "依赖满足"
LOADING --> ACTIVE : "apply完成"
LOADING --> FAILED : "apply或校验抛出"
ACTIVE --> UNLOADING : "卸载触发"
UNLOADING --> DISPOSED : "所有disposer完成"
FAILED --> DISPOSED : "清理后结束"
```

**图表来源** 
- [docs/cordis-tutorial/02-lifecycle-and-effects.md:68-94](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L68-L94)

**章节来源**
- [docs/cordis-tutorial/02-lifecycle-and-effects.md:1-99](file://docs/cordis-tutorial/02-lifecycle-and-effects.md#L1-L99)

### 配置解析与热重载机制
- 配置：cordis.yml 条目支持 id/name/config/disabled 等元数据；config 块由 Schema 校验，错误时立即失败。
- 动态字段：Schema.volatile() 标记可变字段，运行时更新不重装插件；通过 loader/volatile-update 通知。
- 表达式：!!js 标签仅在 config 和 disabled 中生效，disabled 在每个挂载决策点求值。
- 热重载：HMR 插件监听文件变更，卸载旧 Fiber 并重新加载新代码；id 稳定才能正确 diff。

```mermaid
flowchart TD
Load["读取cordis.yml"] --> Parse["解析条目(id/name/config/disabled)"]
Parse --> Validate["Schema校验config"]
Validate --> Valid{"是否有效?"}
Valid -- 否 --> Fail["FAILED并退出/报错"]
Valid -- 是 --> Mount["挂载插件(Fiber)"]
Mount --> HMR["HMR监听文件变更"]
HMR --> Diff["按id diff条目"]
Diff --> Reload["卸载旧Fiber并加载新代码"]
Reload --> ReMount["重新挂载并恢复依赖"]
```

**图表来源** 
- [docs/cordis-tutorial/05-config.md:1-112](file://docs/cordis-tutorial/05-config.md#L1-L112)
- [docs/cordis-tutorial/06-composition-and-hmr.md:23-59](file://docs/cordis-tutorial/06-composition-and-hmr.md#L23-L59)

**章节来源**
- [docs/cordis-tutorial/05-config.md:1-112](file://docs/cordis-tutorial/05-config.md#L1-L112)
- [docs/cordis-tutorial/06-composition-and-hmr.md:1-114](file://docs/cordis-tutorial/06-composition-and-hmr.md#L1-L114)

### 接入 Harness：工具与服务协作
- 工具注册：通过 ctx.tools.register(defineTool({...})) 注册，execute 返回标准输出，output.render 决定呈现内容。
- 事件观察：订阅 tools/result 事件，无需直接耦合工具提供方。
- 组合：在 cordis.yml 中列出 dsh-system-prompt、dsh-tools 等基础插件，确保依赖满足。

```mermaid
sequenceDiagram
participant Tool as "greet-tool(插件)"
participant Tools as "tools服务"
participant Pipeline as "工具执行管线"
participant Logger as "tool-logger(插件)"
Tool->>Tools : register(defineTool(...))
Tool->>Pipeline : execute({calls : [...], signal})
Pipeline-->>Tool : Promise{results}
Pipeline->>Logger : 触发tools/result事件
Logger-->>Logger : 解析content并打印
```

**图表来源** 
- [docs/cordis-tutorial/07-into-the-harness.md:1-110](file://docs/cordis-tutorial/07-into-the-harness.md#L1-L110)

**章节来源**
- [docs/cordis-tutorial/07-into-the-harness.md:1-110](file://docs/cordis-tutorial/07-into-the-harness.md#L1-L110)

## 依赖关系分析
- 插件间解耦：消费者通过 inject 声明对服务的依赖，而非直接导入实现；Loader 根据依赖图调度加载顺序。
- 事件驱动：生产者和消费者通过事件总线交互，降低耦合度。
- 作用域隔离：ctx.isolate() 可为特定服务创建独立作用域，避免跨插件污染。
- 拦截元数据：ctx.intercept() 为特定服务注入拦截元数据，供下游插件消费。

```mermaid
graph LR
A["插件A(提供者)"] --> |注册服务| S["服务键名"]
B["插件B(消费者)"] --> |inject: ['S']| S
C["插件C(观察者)"] --> |on('event')| E["事件总线"]
A --> |emit('event')| E
subgraph "作用域"
S
E
end
```

**图表来源** 
- [docs/cordis-tutorial/03-services.md:44-79](file://docs/cordis-tutorial/03-services.md#L44-L79)
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [docs/cordis-api/context.md:39-100](file://docs/cordis-api/context.md#L39-L100)

**章节来源**
- [docs/cordis-tutorial/03-services.md:1-99](file://docs/cordis-tutorial/03-services.md#L1-L99)
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [docs/cordis-api/context.md:1-369](file://docs/cordis-api/context.md#L1-L369)

## 性能考量
- 事件分发选择：
  - 纯观测场景优先 emit，避免不必要的 await。
  - 需要并行副作用时使用 parallel，注意异常聚合。
  - 决策型流程使用 serial/bail，尽早短路。
  - 拦截/包装使用 waterfall，务必在只观察的监听器中调用 next()。
- 依赖与 PENDING：
  - 未满足依赖会保持 PENDING，不会阻塞进程；诊断时可通过 registry 枚举 Fiber 状态。
- 热重载：
  - 使用稳定的 id，避免每次编辑导致全量重挂载。
  - 将相关清理逻辑放在同一 effect 内，确保有序释放。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 插件无输出：
  - 检查 inject 是否缺少提供者；使用 ctx.registry 枚举 Fiber 状态，定位 PENDING 插件。
- 配置无效：
  - Schema 校验失败会置 Fiber 为 FAILED；查看错误路径与字段提示。
- 热重载不生效：
  - 确认条目带有稳定 id；HMR 依赖 logger/timer 等支撑插件。
- 事件未触发：
  - 确认事件声明与分发模式匹配；waterfall 监听器必须调用 next()。

**章节来源**
- [docs/cordis-tutorial/06-composition-and-hmr.md:61-114](file://docs/cordis-tutorial/06-composition-and-hmr.md#L61-L114)
- [docs/cordis-tutorial/05-config.md:53-69](file://docs/cordis-tutorial/05-config.md#L53-L69)
- [docs/cordis-tutorial/04-events.md:94-141](file://docs/cordis-tutorial/04-events.md#L94-L141)

## 结论
Cordis 通过“上下文 + 服务 + 事件 + 效果”的组合，提供了高内聚、低耦合、可热重载的插件体系。初学者可从第一个插件开始，逐步掌握服务注入、事件通信与效果管理；进阶开发者可利用作用域隔离、拦截元数据、volatile 配置与 HMR 构建健壮可扩展的系统。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 快速上手清单
  - 编写插件：函数/对象/类三种形态任选其一。
  - 声明服务：继承 Service，super(ctx, 'name') 注册。
  - 声明依赖：导出 inject = ['name']。
  - 声明事件：declare module '@deepseek-ai/cordis' 中的 interface Events。
  - 注册效果：ctx.effect(() => dispose) 或依赖内置效果。
  - 配置校验：导出 Schema 类型的 Config，配合 cordis.yml 的 config 块。
  - 热重载：为条目添加稳定 id，加入 HMR 插件。
- 参考路径
  - 概念与原则：docs/cordis-primer.md
  - 教程：docs/cordis-tutorial/*
  - API 参考：docs/cordis-api/{context,service,events}.md

[本节为补充信息，不直接分析具体文件]