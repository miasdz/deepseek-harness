# Cordis 插件 API

<cite>
**本文档引用的文件**
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)
- [上下文文档](file://docs/cordis-api/context.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [第一个插件教程](file://docs/cordis-tutorial/01-first-plugin.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)
- [配置教程](file://docs/cordis-tutorial/05-config.md)
- [Cordis 入门](file://docs/cordis-primer.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：插件开发示例](#附录插件开发示例)

## 简介

Cordis 是 DeepSeek Harness 底层使用的插件框架。它通过**上下文**组织服务、事件和生命周期，让插件以声明式方式提供能力、订阅事件并管理副作用。插件不需要编写框架启动代码；应用由 `cordis.yml` 组合，加载器负责解析模块、挂载插件、解析依赖并维护可逆的副作用。

对于插件作者而言，最重要的四个概念是：

- **插件**：函数、类或对象形式，导出 `apply(ctx)`，可选导出 `name`、`inject`、`Config`、`provide` 等元数据。
- **上下文**：服务的容器。插件通过 `ctx.<key>` 访问其他插件提供的能力，而不是直接导入具体实现。
- **依赖注入**：插件通过 `inject` 声明所需服务；Cordis 会等待这些服务就绪后再运行插件。
- **类型化事件**：插件通过 TypeScript 声明合并注册事件名，再以 `emit`、`parallel`、`serial`、`bail` 或 `waterfall` 分发。
- **可逆副作用**：通过 `ctx.effect()`、`ctx.on()`、`ctx.plugin()` 和注册 API 安装的资源会在卸载时按预期撤销。

本 API 文档聚焦服务注册、上下文管理、事件系统和生命周期钩子，并给出 ServiceDefinition、ServiceProvider、Consumer 的实现思路、插件间通信、配置管理和调试优化建议。

## 项目结构

Cordis 的公开 API 在仓库中以生成式文档形式维护，主要位于 `docs/cordis-api` 目录；教程位于 `docs/cordis-tutorial` 目录；入门说明位于 `docs/cordis-primer.md`。

```mermaid
graph TB
A["Cordis 入门<br/>docs/cordis-primer.md"] --> B["上下文 API<br/>docs/cordis-api/context.md"]
A --> C["服务 API<br/>docs/cordis-api/service.md"]
A --> D["事件 API<br/>docs/cordis-api/events.md"]
A --> E["纤维与生命周期<br/>docs/cordis-api/fiber.md"]
A --> F["注册表与依赖注入<br/>docs/cordis-api/registry.md"]
G["第一个插件教程<br/>docs/cordis-tutorial/01-first-plugin.md"] --> H["生命周期与副作用教程<br/>docs/cordis-tutorial/02-lifecycle-and-effects.md"]
H --> I["服务教程<br/>docs/cordis-tutorial/03-services.md"]
I --> J["事件教程<br/>docs/cordis-tutorial/04-events.md"]
J --> K["配置教程<br/>docs/cordis-tutorial/05-config.md"]
```

**图表来源**
- [Cordis 入门](file://docs/cordis-primer.md)
- [上下文文档](file://docs/cordis-api/context.md)
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [第一个插件教程](file://docs/cordis-tutorial/01-first-plugin.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)
- [配置教程](file://docs/cordis-tutorial/05-config.md)

**章节来源**
- [Cordis 入门](file://docs/cordis-primer.md)
- [上下文文档](file://docs/cordis-api/context.md)
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [第一个插件教程](file://docs/cordis-tutorial/01-first-plugin.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)
- [配置教程](file://docs/cordis-tutorial/05-config.md)

## 核心组件

Cordis 的核心组件包括上下文、服务、事件、纤维和注册表。它们共同构成插件的运行环境。

| 组件 | 职责 | 典型用法 |
|---|---|---|
| 上下文 | 服务、事件、副作用和插件调度的入口 | `ctx.tools`、`ctx.emit()`、`ctx.effect()`、`ctx.plugin()` |
| 服务 | 暴露稳定的 `ctx.<key>` 能力 | 继承 `Service`，构造函数中调用 `super(ctx, 'name')` |
| 事件 | 插件间解耦通信 | 声明 `interface Events`，使用 `emit`、`parallel`、`serial`、`bail`、`waterfall` |
| 纤维 | 单个插件实例的生命周期、配置和副作用 | `fiber.state`、`fiber.dispose()`、`fiber.update()`、`fiber.getEffects()` |
| 注册表 | 插件加载、依赖注入和服务发现 | `ctx.plugin()`、`ctx.inject()`、`Plugin`、`Inject` |

**章节来源**
- [上下文文档](file://docs/cordis-api/context.md)
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)

## 架构总览

下图展示插件、上下文、服务、事件和纤维之间的关系。

```mermaid
graph TB
Loader["YAML 加载器<br/>解析 cordis.yml"] --> RootCtx["根上下文"]
RootCtx --> FiberA["插件 A 的纤维"]
RootCtx --> FiberB["插件 B 的纤维"]
RootCtx --> FiberC["插件 C 的纤维"]
FiberA --> ServiceA["服务 A"]
FiberB --> ServiceB["服务 B"]
FiberC --> ServiceC["服务 C"]
ServiceA --> EventA["事件 A"]
ServiceB --> EventB["事件 B"]
EventA --> ListenerB["插件 B 监听器"]
EventB --> ListenerC["插件 C 监听器"]
FiberA --> EffectA["副作用 A"]
FiberB --> EffectB["副作用 B"]
FiberC --> EffectC["副作用 C"]
```

该架构的关键点是：

- 插件通过 `ctx.plugin()` 挂载到当前上下文。
- 服务通过 `Service` 子类或 `provide` 元数据注册到上下文。
- 事件通过 `interface Events` 声明，并通过 `ctx.emit()` 系列方法分发。
- 副作用通过 `ctx.effect()` 或注册 API 安装，并在卸载时按逆序释放。
- 依赖通过 `inject` 表达，未满足依赖的插件处于 PENDING 状态。

**图表来源**
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)

## 详细组件分析

### 上下文

上下文是 Cordis 的核心对象。所有服务、事件和生命周期 API 都通过 `ctx` 访问。上下文是一个代理：普通属性读取走服务解析器，而 `extend()`、`isolate()` 和 `intercept()` 创建作用域子上下文，不会修改父上下文。

常用能力包括：

- `ctx.extend(meta?)`：创建带有额外元数据的子上下文。
- `ctx.plugin(plugin, ...args)`：在当前上下文加载插件。
- `ctx.inject(deps, callback)`：当依赖服务可用时运行回调。
- `ctx.emit()`、`ctx.parallel()`、`ctx.serial()`、`ctx.bail()`、`ctx.waterfall()`：事件分发。
- `ctx.on()`、`ctx.once()`：注册受纤维生命周期管理的监听器。
- `ctx.effect()`：注册清理感知的副作用。

**章节来源**
- [上下文文档](file://docs/cordis-api/context.md)
- [事件文档](file://docs/cordis-api/events.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)

### 服务

服务是插件对外暴露的稳定能力。插件通过继承 `Service` 并在构造函数中调用 `super(ctx, name)` 完成注册。服务名称会成为 `ctx.<name>` 上的键。

`Service` 提供若干静态符号，用于扩展行为，例如：

- `Service.init`：构造后运行的实例方法。
- `Service.check`：传递给 `ctx.provide()` 的可用性谓词。
- `Service.invoke`：使服务可调用的调用体。
- `Service.metadata`：拦截元数据的幻影类型参数。
- `Service.extend`：派生扩展服务实例的辅助方法。
- `Service.tracker`：上下文追踪使用的跟踪器元数据。
- `Service.mergeIntercept`：拦截元数据合并钩子。
- `Service.resolveIntercept`：拦截元数据解析辅助方法。

服务注册是可逆副作用的一部分：卸载提供者时会移除服务，依赖该服务的消费者也会随之卸载并重新加载。

**章节来源**
- [服务文档](file://docs/cordis-api/service.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)

### 事件系统

事件允许插件在不了解监听者的情况下广播消息。事件名通过 TypeScript 声明合并加入 `interface Events`，从而获得完整类型提示。

可用的分发模式如下：

| 模式 | 调用方式 | 语义 |
|---|---|---|
| `emit` | `ctx.emit(name, ...args)` | 同步广播，不等待监听器返回值 |
| `parallel` | `await ctx.parallel(name, ...args)` | 所有监听器并发执行，一起等待 |
| `serial` | `await ctx.serial(name, ...args)` | 按顺序等待监听器，首个非空返回值停止后续 |
| `bail` | `ctx.bail(name, ...args)` | `serial` 的同步版本 |
| `waterfall` | `ctx.waterfall(name, ...args, next)` | 中间件式链式处理，支持短路否决 |

监听器通过 `ctx.on()` 或 `ctx.once()` 注册，并由当前纤维拥有。卸载插件时监听器会自动移除。

**章节来源**
- [事件文档](file://docs/cordis-api/events.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)

### 纤维与生命周期

纤维表示一个已加载插件实例。它跟踪依赖状态、原始配置、有效配置、生命周期副作用和清理逻辑。

关键成员包括：

- `fiber.uid`：注册表内的唯一标识，根纤维为 `0`，销毁后为 `null`。
- `fiber.ctx`：插件运行的上下文。
- `fiber.config`：保留供下次激活使用的原始插件输入。
- `fiber.state`：当前生命周期状态。
- `fiber.dispose()`：卸载插件并等待清理完成。
- `fiber.committed`：依赖卸载期间保留的必要实现。
- `fiber.provisions`：该纤维拥有的服务实现集合。
- `fiber.inertia`：当前正在进行的加载或卸载过渡。
- `fiber.name`：插件显示名称。
- `fiber.assertActive()`：若纤维已销毁则抛出错误。
- `fiber.effect()`：注册清理感知副作用。
- `fiber.getEffects()`：返回当前注册的副作用元数据。
- `fiber.rawConfig`：未求值和验证的原始输入。
- `fiber.effectiveConfig`：最近一次成功更新的有效配置。
- `fiber.resolveConfig(config)`：评估并校验候选配置。
- `fiber.await()`：等待当前生命周期工作并重新抛出启动错误。
- `fiber.restart()`：销毁并立即用当前配置重新加载。
- `fiber.update(config, noSave?)`：解析候选配置并通过更新瀑布流应用。

生命周期状态机如下：

```mermaid
stateDiagram-v2
[*] --> PENDING
PENDING --> LOADING : "依赖就绪"
LOADING --> ACTIVE : "apply 完成"
LOADING --> FAILED : "apply 或配置校验失败"
ACTIVE --> UNLOADING : "dispose 或依赖丢失"
UNLOADING --> DISPOSED : "清理完成"
FAILED --> DISPOSED : "进入终止状态"
```

**图表来源**
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)

**章节来源**
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)

### 注册表与依赖注入

注册表负责插件加载和依赖注入。插件可以是函数、类或对象形式。

- `ctx.inject(deps, callback)`：当请求的服务可用时运行回调。它是 `ctx.plugin({ inject, apply: callback })` 的简写。
- `ctx.plugin(plugin, ...args)`：在当前上下文加载插件，并返回可等待的纤维。

`Plugin` 命名空间定义了支持的插件形状：

- `Plugin.Function<T>`：函数插件，接收 `(ctx, config)`。
- `Plugin.Constructor<T>`：类插件，通过 `(ctx, config)` 构造。
- `Plugin.Object<T>`：对象插件，包含 `apply(ctx, config)`。
- `Plugin.Base<T>`：共享元数据，包括 `name`、`Config`、`inject`、`provide`、`intercept`。
- `Plugin.Runtime`：每个插件回调共享的可变注册表记录。

`Inject` 表示服务依赖声明，可以是数组形式或对象形式。对象形式可以为每个服务名指定拦截配置。

**章节来源**
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [第一个插件教程](file://docs/cordis-tutorial/01-first-plugin.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)

## 依赖关系分析

插件之间的耦合主要通过服务键和事件名建立，而不是直接导入实现。这种设计降低了模块间的硬耦合，同时保留了类型安全。

```mermaid
graph LR
Consumer["消费者插件<br/>inject: ['service']"] --> Registry["注册表<br/>ctx.plugin / ctx.inject"]
Provider["提供者插件<br/>Service 子类"] --> Registry
Registry --> Context["上下文<br/>ctx.service"]
Context --> Consumer
Provider --> Events["事件系统<br/>ctx.emit / ctx.on"]
Events --> Consumer
```

依赖关系的特点：

- 消费者只声明服务名，不关心具体实现。
- 提供者通过 `Service` 或 `provide` 注册服务。
- 事件作为横切通信通道，适合通知型交互。
- 依赖缺失时消费者保持 PENDING，不会部分运行。
- 依赖变化时，消费者会被卸载并重新加载。

**图表来源**
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [服务文档](file://docs/cordis-api/service.md)
- [事件文档](file://docs/cordis-api/events.md)

**章节来源**
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)

## 性能考虑

Cordis 的设计在多个层面考虑了性能和稳定性：

- **依赖驱动加载**：插件通过 `inject` 表达依赖，避免手动编排启动顺序，减少不必要的初始化。
- **PENDING 不阻塞事件循环**：没有可运行任务的 PENDING 插件不会阻止进程退出。
- **副作用逆序释放**：disposer 按注册逆序执行，保证资源释放顺序正确。
- **异步清理并发**：多个异步 disposer 并发执行，但同一 disposer 内部应保持顺序。
- **配置校验前置**：无效配置在进入 `apply` 前失败，避免半配置状态运行。
- **可变字段无重挂载**：标记为 `volatile()` 的配置字段变更不会重新挂载插件，仅更新引用。
- **事件选择合适模式**：纯观察使用 `emit`；需要并发结果使用 `parallel`；需要短路决策使用 `bail` 或 `waterfall`。

优化建议：

- 将昂贵初始化放入 `ctx.effect()`，确保卸载时释放。
- 对高频事件使用合适的分发模式，避免不必要的等待。
- 使用 `fiber.getEffects()` 诊断副作用树。
- 使用 `fiber.state` 判断插件是否处于 ACTIVE 状态。
- 对热重载场景，尽量把副作用集中在 disposer 中统一清理。

[本节为通用指导，不直接分析具体源码文件]

## 故障排查指南

常见问题及排查方向：

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| 插件没有任何输出 | 插件处于 PENDING 状态 | 检查 `inject` 声明的服务是否存在 |
| 插件加载失败 | `apply` 抛出异常 | 查看 Cordis 日志和 fiber 状态 |
| 配置报错 | 运行时 schema 校验失败 | 检查 `Config` 定义和 YAML 值 |
| 监听器未触发 | 事件名或分发模式不匹配 | 检查 `interface Events` 和调用方式 |
| 资源未释放 | 未使用 `ctx.effect()` 或注册 API | 将外部资源包装进 effect |
| 热重载后状态异常 | 副作用未在 disposer 中清理 | 检查 effect 返回的 disposer |
| 进程无法退出 | 仍有活跃任务或定时器 | 检查 effect、定时器、连接和监听器 |

调试技巧：

- 使用 `fiber.state` 判断插件生命周期。
- 使用 `fiber.getEffects()` 查看副作用树。
- 使用 `fiber.effectiveConfig` 查看最近一次有效配置。
- 使用 `fiber.rawConfig` 查看原始输入。
- 使用 `fiber.update()` 和 `fiber.restart()` 进行动态更新测试。
- 使用 `fiber.await()` 等待生命周期稳定并捕获启动错误。

**章节来源**
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)
- [配置教程](file://docs/cordis-tutorial/05-config.md)

## 结论

Cordis 通过上下文、服务、事件、纤维和注册表构建了一个类型安全、可组合、可热重载的插件框架。插件作者应遵循以下原则：

- 用 `inject` 声明依赖，而不是手动控制加载顺序。
- 用 `Service` 子类或 `provide` 暴露稳定能力。
- 用 `interface Events` 声明事件，并选择合适的分发模式。
- 用 `ctx.effect()` 管理外部资源，确保卸载时释放。
- 用 `Config` schema 校验配置，避免半配置运行。
- 用 `fiber` API 诊断状态、副作用和配置。

这套机制让插件既能独立开发，又能安全地组合成复杂应用。

[本节为总结性内容，不直接分析具体源码文件]

## 附录：插件开发示例

### 自定义服务

服务插件应继承 `Service`，并在构造函数中调用 `super(ctx, 'name')`。然后通过 TypeScript 声明合并将服务加入 `Context` 接口，使消费者获得类型提示。

参考路径：

- [服务文档](file://docs/cordis-api/service.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)

### 订阅事件和处理副作用

事件插件应：

1. 在 `interface Events` 中声明事件签名。
2. 使用 `ctx.on()` 或 `ctx.once()` 注册监听器。
3. 在 `ctx.effect()` 中管理定时器、连接或其他外部资源。
4. 在 disposer 中释放资源。

参考路径：

- [事件文档](file://docs/cordis-api/events.md)
- [事件教程](file://docs/cordis-tutorial/04-events.md)
- [生命周期与副作用教程](file://docs/cordis-tutorial/02-lifecycle-and-effects.md)

### 插件间通信

插件间通信推荐两种方式：

- **服务调用**：通过 `ctx.<serviceKey>` 直接调用对方能力。
- **事件广播**：通过 `ctx.emit()` 系列方法广播通知。

如果需要中间件式拦截或短路决策，使用 `waterfall`。

参考路径：

- [事件教程](file://docs/cordis-tutorial/04-events.md)
- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)

### 依赖注入机制

依赖注入通过 `inject` 声明。数组形式表示不需要拦截配置；对象形式可为每个服务指定拦截配置。`ctx.inject()` 是 `ctx.plugin({ inject, apply })` 的简写。

参考路径：

- [注册表与依赖注入文档](file://docs/cordis-api/registry.md)
- [服务教程](file://docs/cordis-tutorial/03-services.md)

### 配置管理

配置通过 `Config` schema 校验。无效配置会在 `apply` 之前失败。可变字段使用 `.volatile()` 标记，变更时不会重新挂载插件。

参考路径：

- [配置教程](file://docs/cordis-tutorial/05-config.md)
- [纤维与生命周期文档](file://docs/cordis-api/fiber.md)