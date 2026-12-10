# 事件 API

<cite>
**本文引用的文件**
- [docs/cordis-api/events.md](file://docs/cordis-api/events.md)
- [docs/cordis-api/events.zh.md](file://docs/cordis-api/events.zh.md)
- [docs/event-producer-consumer.md](file://docs/event-producer-consumer.md)
- [docs/cordis-tutorial/04-events.md](file://docs/cordis-tutorial/04-events.md)
- [docs/cordis-primer.md](file://docs/cordis-primer.md)
- [docs/subsystems/system-prompt.md](file://docs/subsystems/system-prompt.md)
- [docs/subsystems/boot.zh.md](file://docs/subsystems/boot.zh.md)
- [docs/subsystems/session.zh.md](file://docs/subsystems/session.zh.md)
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
10. [附录](#附录)

## 简介
本文件为 DeepSeek Harness 事件系统的 API 文档，聚焦事件的发布、订阅与消费机制，覆盖事件类型定义、数据结构、生命周期管理、过滤与路由、批处理与高级用法，以及事件驱动架构的实现示例。同时说明事件持久化、回放与调试工具的使用方式，帮助读者在插件与子系统之间构建稳定、可观测、可扩展的事件驱动流程。

## 项目结构
事件系统由两部分组成：
- 框架层：每个上下文混入统一的事件分发 API，包括 emit、parallel、serial、bail、waterfall 等模式，以及 on/once 的监听注册与自动清理。
- 应用层：各子系统和包通过声明式合并 Events 接口来声明事件名称与签名，并在子系统页面中生成事件参考；仓库还维护“生产者-消费者矩阵”，用于追踪事件的声明位置、分发点与监听者。

```mermaid
graph TB
A["上下文 Context"] --> B["事件分发 API<br/>emit / parallel / serial / bail / waterfall"]
A --> C["监听注册<br/>on / once"]
D["子系统页面<br/>事件参考生成"] --> E["Events 接口声明<br/>declare module 'cordis'"]
F["生产者-消费者矩阵"] --> G["事件清单<br/>名称/模式/声明位置/分发者/监听者"]
B --> H["监听器执行模型"]
C --> H
E --> D
D --> F
```

[该图为概念性结构图，不直接映射具体源码文件]

## 核心组件
- 事件分发 API
  - ctx.emit：同步广播，忽略返回值。
  - ctx.parallel：并发运行所有监听器并等待全部完成。
  - ctx.serial：按序等待监听器，首个非空返回值终止后续。
  - ctx.bail：同步版本的 serial。
  - ctx.waterfall：以 next 回调组合监听器，支持拦截、转换与短路。
- 监听注册
  - ctx.on：在当前 fiber 上注册监听，返回 disposer；布尔选项等价于 prepend。
  - ctx.once：仅触发一次的 on。
  - EventOptions：prepend（前置插入）、global（绕过上下文过滤器）。
- 分发模式
  - DispatchMode：emit、parallel、serial、bail、waterfall，决定监听器的执行语义与返回值收集策略。

这些能力在 Cordis 上下文中可用，并通过 TypeScript 声明合并获得完整类型提示。

章节来源
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [docs/cordis-api/events.md:189-207](file://docs/cordis-api/events.md#L189-L207)
- [docs/cordis-api/events.zh.md:10-195](file://docs/cordis-api/events.zh.md#L10-L195)

## 架构总览
事件系统采用“声明 + 分发”的两段式架构：
- 声明阶段：在模块中通过 declare module 'cordis' 合并 Events 接口，声明事件名与监听器签名。
- 分发阶段：调用 ctx.emit/ctx.parallel/ctx.serial/ctx.bail/ctx.waterfall 进行分发，框架根据事件模式调度监听器。
- 订阅阶段：使用 ctx.on/ctx.once 注册监听器，监听器随插件生命周期自动清理。
- 文档与治理：子系统页面自动生成事件参考；仓库维护生产者-消费者矩阵，确保事件契约与实现一致。

```mermaid
sequenceDiagram
participant P as "发布者"
participant C as "上下文 Context"
participant M as "分发模式"
participant L1 as "监听器1"
participant L2 as "监听器2"
P->>C : "ctx.emit(name, ...args)"
C->>M : "选择 emit 模式"
M-->>L1 : "同步调用"
M-->>L2 : "同步调用"
Note over M,L1,L2 : "忽略返回值，不等待"
P->>C : "await ctx.parallel(name, ...args)"
C->>M : "选择 parallel 模式"
M-->>L1 : "并发调用"
M-->>L2 : "并发调用"
M-->>P : "全部完成后 Promise 兑现"
P->>C : "await ctx.serial(name, ...args)"
C->>M : "选择 serial 模式"
M-->>L1 : "按序调用并等待"
alt "首个非空返回值"
M-->>P : "返回第一个 bailing 值"
else "无 bailing 值"
M-->>P : "等待所有监听器后返回"
end
P->>C : "ctx.waterfall(name, ...args, next)"
C->>M : "选择 waterfall 模式"
M-->>L1 : "传入 next 回调"
L1-->>M : "调用 next() 或短路"
M-->>L2 : "若未短路则继续"
M-->>P : "返回最外层监听器的结果"
```

[该图为概念性时序图，展示分发模式的通用行为]

## 详细组件分析

### 事件分发 API 与监听注册
- ctx.emit：适用于无需等待、无需回值的广播场景，如状态变更通知。
- ctx.parallel：适用于需要并行处理且需等待全部完成的场景，如批量副作用。
- ctx.serial：适用于顺序处理且允许短路决策的场景，如审批链。
- ctx.bail：同步短路的串行分发，适合快速失败路径。
- ctx.waterfall：适用于中间件式拦截与转换，如请求预处理、结果后处理。
- ctx.on/ctx.once：监听注册与一次性订阅，返回 disposer；支持 prepend 与 global 选项。

```mermaid
flowchart TD
Start(["进入分发"]) --> Mode{"选择分发模式"}
Mode --> |emit| Emit["同步广播<br/>忽略返回值"]
Mode --> |parallel| Parallel["并发调用<br/>等待全部完成"]
Mode --> |serial| Serial["按序等待<br/>首个非空返回值短路"]
Mode --> |bail| Bail["同步串行<br/>首个非空返回值短路"]
Mode --> |waterfall| Waterfall["next 回调组合<br/>支持拦截与短路"]
Emit --> End(["结束"])
Parallel --> End
Serial --> End
Bail --> End
Waterfall --> End
```

[该图为概念性流程图，描述分发模式的选择与执行语义]

章节来源
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [docs/cordis-api/events.zh.md:10-195](file://docs/cordis-api/events.zh.md#L10-L195)

### 事件类型定义与数据结构
- 事件声明：通过 declare module 'cordis' 合并 Events 接口，声明事件名与监听器参数类型。
- 命名约定：推荐使用 namespace/action 风格，保持扁平命名空间的可读性。
- 类型安全：ctx.emit 与 ctx.on 的参数类型由 Events 接口推导，避免运行时错误。
- 全局与局部：EventOptions.global 可绕过上下文过滤器，适用于全局变更通知。

章节来源
- [docs/cordis-tutorial/04-events.md:9-44](file://docs/cordis-tutorial/04-events.md#L9-L44)
- [docs/cordis-api/events.md:173-187](file://docs/cordis-api/events.md#L173-L187)
- [docs/subsystems/system-prompt.md:257-272](file://docs/subsystems/system-prompt.md#L257-L272)

### 生命周期管理与自动清理
- 监听器归属：ctx.on/ctx.once 注册的监听器属于当前 fiber，插件卸载时自动移除。
- 效果集成：监听注册作为 effect 的一部分，保证加载与卸载的可预测性。
- 一次性订阅：ctx.once 在首次触发后自动注销，避免手动 removeListener。

章节来源
- [docs/cordis-api/events.md:125-171](file://docs/cordis-api/events.md#L125-L171)
- [docs/cordis-tutorial/04-events.md:78-79](file://docs/cordis-tutorial/04-events.md#L78-L79)

### 事件过滤、路由与批处理
- 过滤：EventOptions.global 可绕过上下文过滤器；默认情况下监听器受上下文作用域约束。
- 路由：waterfall 模式可用于请求级路由与中间件式转发，如 webserver/request。
- 批处理：parallel 模式适合批量副作用；session/flush 等事件用于批量持久化与遥测。

章节来源
- [docs/cordis-api/events.md:173-187](file://docs/cordis-api/events.md#L173-L187)
- [docs/event-producer-consumer.md:85-90](file://docs/event-producer-consumer.md#L85-L90)
- [docs/event-producer-consumer.md:107-112](file://docs/event-producer-consumer.md#L107-L112)

### 事件驱动架构示例：异步操作与状态同步
- 异步操作：agent-loop 使用 emit/parallel/serial/waterfall 组合不同语义的事件，如 agent/status、agent/pre-step。
- 状态同步：session-controller 通过 api-session/* 事件向 remotes 同步会话状态。
- 审批与拦截：approval/request 使用 waterfall 模式，允许策略插件替代用户决策。

```mermaid
sequenceDiagram
participant S as "会话控制器"
participant R as "远程端 Remotes"
participant A as "Agent 循环"
participant U as "用户审批"
S->>R : "api-session/added"
S->>R : "api-session/status"
A->>A : "agent/pre-step (waterfall)"
A->>U : "approval/request (waterfall)"
U-->>A : "策略返回或 next()"
A-->>S : "agent/status (emit)"
S-->>R : "api-session/activity"
```

[该图为概念性时序图，展示事件驱动的异步与状态同步流程]

章节来源
- [docs/event-producer-consumer.md:13-35](file://docs/event-producer-consumer.md#L13-L35)
- [docs/event-producer-consumer.md:32-32](file://docs/event-producer-consumer.md#L32-L32)

### 事件持久化、回放与调试
- 持久化：session/flush 事件触发 JSONL 与 SQLite 持久化写入；session/event 被多订阅者消费用于投影与遥测。
- 回放：llm/stream 事件被 llm-replay 测试支持捕获与回放。
- 调试：plugin-manager/operation 提供并行操作日志，便于诊断安装与更新过程。

章节来源
- [docs/event-producer-consumer.md:85-90](file://docs/event-producer-consumer.md#L85-L90)
- [docs/event-producer-consumer.md:74-74](file://docs/event-producer-consumer.md#L74-L74)
- [docs/event-producer-consumer.md:80-80](file://docs/event-producer-consumer.md#L80-L80)
- [docs/subsystems/boot.zh.md:752-783](file://docs/subsystems/boot.zh.md#L752-L783)

## 依赖关系分析
事件系统在仓库内形成多对多的生产者-消费者关系，以下图展示关键事件与其订阅者的依赖方向。

```mermaid
graph LR
subgraph "会话与代理"
SE["session/event"] --> AC["acp"]
SE --> AL["agent-loop"]
SE --> SC["session-controller"]
SE --> SP["session-projection"]
SE --> ST["session-telemetry"]
end
subgraph "工具与执行"
TE["tools/execute"] --> BR["browser-use-runtime"]
TE --> CP["compaction-basic"]
TE --> TO["timeout-policy"]
end
subgraph "Web 与服务"
WR["webserver/request"] --> AT["authentication-token"]
WR --> DA["deepseek-account"]
WR --> MC["mcp-client"]
WR --> RC["remote-connection"]
end
subgraph "插件市场与管理"
PM["plugin-manager/operation"] --> DI["diagnostics"]
PS["plugin-market/changed"] --> RM["remotes"]
end
```

[该图为概念性依赖图，基于事件矩阵中的订阅关系抽象]

章节来源
- [docs/event-producer-consumer.md:13-125](file://docs/event-producer-consumer.md#L13-L125)

## 性能考虑
- 选择合适模式：高频低开销的通知优先使用 emit；需要等待副作用完成时使用 parallel；需要顺序控制或短路时使用 serial/bail；需要拦截与转换时使用 waterfall。
- 避免阻塞：emit 不等待监听器，适合热路径；parallel 会等待全部完成，注意监听器耗时。
- 减少重复：waterfall 中观察型监听器必须调用 next()，避免无意短路导致下游失效。
- 批量处理：session/flush 等事件集中触发持久化与遥测，降低 I/O 频率。

[本节为通用指导，不直接分析具体源码文件]

## 故障排查指南
- 监听器未触发：检查事件名拼写与 Events 接口声明是否匹配；确认 ctx.on 是否在正确的作用域注册。
- waterfall 短路：确认观察型监听器是否调用了 next()；短路将阻止默认行为与下游监听器。
- 性能问题：评估 parallel 的监听器耗时；必要时拆分事件或使用 emit 降低耦合。
- 调试日志：使用 plugin-manager/operation 等并行事件获取操作日志；结合 session/flush 与 session/event 定位持久化与投影问题。

章节来源
- [docs/cordis-tutorial/04-events.md:136-140](file://docs/cordis-tutorial/04-events.md#L136-L140)
- [docs/event-producer-consumer.md:80-80](file://docs/event-producer-consumer.md#L80-L80)
- [docs/event-producer-consumer.md:85-90](file://docs/event-producer-consumer.md#L85-L90)

## 结论
DeepSeek Harness 事件系统通过统一的分发 API、声明式类型系统与丰富的分发模式，为插件与子系统提供了高内聚、低耦合的通信机制。配合生产者-消费者矩阵、子系统事件参考与持久化/回放能力，开发者可以构建健壮的事件驱动架构，实现异步操作、状态同步与可观测性。

[本节为总结性内容，不直接分析具体源码文件]

## 附录
- 教程与入门：Cordis Primer 与事件教程提供基础概念与实践示例。
- 子系统参考：各子系统页面包含生成的事件参考与类型链接。
- 矩阵与维护：事件矩阵由脚本从 TypeScript Program 解析，确保声明与实现一致。

章节来源
- [docs/cordis-primer.md:1-13](file://docs/cordis-primer.md#L1-L13)
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [docs/event-producer-consumer.md:152-153](file://docs/event-producer-consumer.md#L152-L153)