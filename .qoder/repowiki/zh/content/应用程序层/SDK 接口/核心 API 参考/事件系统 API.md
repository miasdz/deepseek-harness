# 事件系统 API

<cite>
**本文引用的文件**
- [packages/api/session-controller/src/client/contract/events.ts](file://packages/api/session-controller/src/client/contract/events.ts)
- [packages/core/tools/src/events.ts](file://packages/core/tools/src/events.ts)
- [docs/cordis-api/events.md](file://docs/cordis-api/events.md)
- [docs/cordis-tutorial/04-events.md](file://docs/cordis-tutorial/04-events.md)
- [docs/event-producer-consumer.md](file://docs/event-producer-consumer.md)
- [packages/session/session-projection-cache/tests/cache.spec.ts](file://packages/session/session-projection-cache/tests/cache.spec.ts)
- [packages/api/session-controller/tests/session.client.spec.ts](file://packages/api/session-controller/tests/session.client.spec.ts)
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
本文件面向 DeepSeek Harness SDK 的事件系统，聚焦事件发布与订阅的核心接口、事件类型规范、过滤器与过滤语义、异步处理与背压、批处理与节流配置，以及端到端示例。SDK 的事件能力由 Cordis 上下文提供，包括并发、串行、短路和瀑布流等多种分发模式；同时，会话控制器提供了面向客户端的连续事件窗口与同步快照机制，用于高效消费历史与实时事件。

## 项目结构
事件系统在仓库中呈现为“声明 + 分发 + 消费”三层：
- 声明层：通过合并 `Events` 接口声明事件名与监听器签名，并在子系统文档中生成参考。
- 分发层：Cordis 在上下文中注入 `emit`、`parallel`、`serial`、`bail`、`waterfall`、`on`、`once` 等 API。
- 消费层：业务模块通过 `ctx.on`/`ctx.once` 订阅；会话控制器暴露 `SessionEventSource` 与 `MutableSessionEventSource`，以同步快照形式对外发布事件窗口变更。

```mermaid
graph TB
subgraph "声明层"
EvtDecl["事件声明<br/>interface Events"]
SubDoc["子系统文档<br/>生成事件参考"]
end
subgraph "分发层"
CtxAPI["Cordis 上下文 API<br/>emit / parallel / serial / bail / waterfall"]
OnOnce["订阅 API<br/>on / once"]
end
subgraph "消费层"
SessionSrc["会话事件源<br/>SessionEventSource"]
MutableSrc["可变事件源<br/>MutableSessionEventSource"]
Consumer["消费者<br/>UI / 遥测 / 持久化"]
end
EvtDecl --> SubDoc
EvtDecl --> CtxAPI
CtxAPI --> OnOnce
OnOnce --> Consumer
MutableSrc --> SessionSrc
SessionSrc --> Consumer
```

**图示来源**
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [packages/api/session-controller/src/client/contract/events.ts:116-205](file://packages/api/session-controller/src/client/contract/events.ts#L116-L205)

**章节来源**
- [docs/cordis-api/events.md:1-208](file://docs/cordis-api/events.md#L1-L208)
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [packages/api/session-controller/src/client/contract/events.ts:1-206](file://packages/api/session-controller/src/client/contract/events.ts#L1-L206)

## 核心组件
- 事件声明与类型安全
  - 通过合并 `Events` 接口声明事件名与监听器签名，使 `ctx.emit`、`ctx.on` 具备完整类型提示。
- 分发模式
  - `emit`：同步广播，忽略返回值。
  - `parallel`：并发运行所有监听器并统一等待。
  - `serial`：按序等待，首个非空结果短路。
  - `bail`：同步版串行短路。
  - `waterfall`：中间件式链式调用，支持拦截与改写。
- 订阅与取消
  - `ctx.on(name, listener, options?)`：注册当前 fiber 拥有的监听器，返回清理函数。
  - `ctx.once(name, listener, options?)`：首次触发后自动注销。
  - `options.prepend`：插入到已有监听器之前。
  - `options.global`：绕过上下文过滤器检查。
- 会话事件窗口
  - `SessionEventSource`：只读快照视图，包含 `entries`、`hasMore`、`revision`、`change`。
  - `MutableSessionEventSource`：内部维护不可变树形窗口，提供 `replace`、`prepend`、`append`、`settleAssistant` 等同步更新方法，并通过 `subscribe` 通知订阅者。

**章节来源**
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [packages/api/session-controller/src/client/contract/events.ts:108-205](file://packages/api/session-controller/src/client/contract/events.ts#L108-L205)

## 架构总览
下图展示了从事件声明到消费的全链路：声明位于各子系统，分发由 Cordis 上下文完成，消费方既可通过 `ctx.on` 订阅，也可通过会话事件源获取连续窗口。

```mermaid
sequenceDiagram
participant Producer as "生产者<br/>业务模块"
participant Ctx as "Cordis 上下文"
participant Mode as "分发模式<br/>emit/parallel/serial/bail/waterfall"
participant Listener as "监听器<br/>ctx.on/ctx.once"
participant Session as "会话事件源<br/>SessionEventSource"
Producer->>Ctx : 调用 ctx.emit/parallel/...
Ctx->>Mode : 选择分发策略
Mode-->>Listener : 依次或并发调用监听器
Note over Listener : 可读取 exec/signal、next() 等参数
Producer->>Session : 写入事件窗口(append/prepend/replace)
Session-->>Listener : subscribe 回调推送最新快照
```

**图示来源**
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [packages/api/session-controller/src/client/contract/events.ts:116-205](file://packages/api/session-controller/src/client/contract/events.ts#L116-L205)

## 详细组件分析

### 组件 A：Cordis 事件分发与订阅
- 关键 API
  - `ctx.parallel(name, ...args)`：并发分发，Promise 在所有监听器完成后兑现。
  - `ctx.emit(name, ...args)`：同步分发，忽略返回值。
  - `ctx.serial(name, ...args)`：按序等待，首个非空结果短路。
  - `ctx.bail(name, ...args)`：同步串行短路。
  - `ctx.waterfall(name, ...args, next)`：链式中间件，支持拦截与改写。
  - `ctx.on(name, listener, options?)`：注册监听器，返回清理函数。
  - `ctx.once(name, listener, options?)`：一次性监听器。
- 选项
  - `options.prepend`：前置插入。
  - `options.global`：全局接收，绕过上下文过滤器。
- 分发模式
  - `emit`、`parallel`、`serial`、`bail`、`waterfall`。

```mermaid
classDiagram
class Context {
+parallel(name, ...args) Promise~void~
+emit(name, ...args) void
+serial(name, ...args) Promisify~ReturnType~
+bail(name, ...args) ReturnType
+waterfall(name, ...args, next) ReturnType
+on(name, listener, options) () => boolean
+once(name, listener, options) () => boolean
}
class EventOptions {
+boolean prepend
+boolean global
}
class DispatchMode {
<<type>>
+emit | parallel | serial | bail | waterfall
}
Context --> EventOptions : "使用"
Context --> DispatchMode : "遵循"
```

**图示来源**
- [docs/cordis-api/events.md:8-123](file://docs/cordis-api/events.md#L8-L123)
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [docs/cordis-api/events.md:189-208](file://docs/cordis-api/events.md#L189-L208)

**章节来源**
- [docs/cordis-api/events.md:1-208](file://docs/cordis-api/events.md#L1-L208)
- [docs/cordis-tutorial/04-events.md:80-145](file://docs/cordis-tutorial/04-events.md#L80-L145)

### 组件 B：工具执行事件（内置）
- 事件集合
  - `tools/pre-execute`：分发前决策，支持允许、拒绝、取消或询问。
  - `tools/execute`：分发前后置包装，支持超时、重试、指标收集。
  - `tools/post-execute`：接受、替换、增强或阻止标准化结果。
  - `tools/result`：最终结果的只读观察。
  - `tools/change`：工具注册表变更通知。
- 作用域过滤
  - 基于 agent 的作用域过滤，仅向对应 agent 的监听器派发。
- 信号与取消
  - 监听器需观察 `exec.signal`，确保取消传播与幂等性。

```mermaid
flowchart TD
Start(["进入 tools/execute"]) --> Pre["tools/pre-execute<br/>决策/拦截"]
Pre --> Exec{"是否放行?"}
Exec --> |否| Block["阻断/返回替代结果"]
Exec --> |是| Body["执行工具体"]
Body --> Post["tools/post-execute<br/>接受/替换/增强"]
Post --> Result["tools/result<br/>最终结果观察"]
Result --> End(["结束"])
Block --> End
```

**图示来源**
- [packages/core/tools/src/events.ts:1-66](file://packages/core/tools/src/events.ts#L1-L66)

**章节来源**
- [packages/core/tools/src/events.ts:1-66](file://packages/core/tools/src/events.ts#L1-L66)

### 组件 C：会话事件窗口（客户端侧）
- 数据结构
  - `SessionEventWindow`：包含 `entries`、`hasMore`、`revision`、`change`。
  - `SessionEventChange`：描述最近一次变更（`replace`、`prepend`、`append`、`settle-assistant`）。
- 可变事件源
  - `MutableSessionEventSource`：内部以不可变树维护窗口，提供 `replace`、`prepend`、`append`、`settleAssistant`。
  - `subscribe(listener)`：同步通知订阅者，返回清理函数。
- 物化与复杂度
  - `materialize` 将树形窗口展开为数组；`windowSnapshot` 惰性物化以减少重复计算。

```mermaid
classDiagram
class SessionEventWindow {
+entries : SessionEventLikeEntry[]
+hasMore : boolean
+revision : number
+change : SessionEventChange
}
class MutableSessionEventSource {
-listeners : Set~() => void~
-window : EventWindowNode
-snapshot : SessionEventWindow
+getSnapshot() SessionEventWindow
+subscribe(listener) () => void
+replace(entries, hasMore) void
+prepend(entries, hasMore) void
+append(entry) void
+settleAssistant(attemptId, entry?) void
-publish(hasMore, change) void
}
MutableSessionEventSource --> SessionEventWindow : "发布"
```

**图示来源**
- [packages/api/session-controller/src/client/contract/events.ts:97-205](file://packages/api/session-controller/src/client/contract/events.ts#L97-L205)

**章节来源**
- [packages/api/session-controller/src/client/contract/events.ts:1-206](file://packages/api/session-controller/src/client/contract/events.ts#L1-L206)

### 组件 D：事件过滤器与过滤语义
- 上下文过滤器
  - 默认情况下，监听器受上下文作用域过滤约束；可通过 `options.global = true` 强制全局接收。
- 作用域过滤
  - 例如工具事件按 agent 作用域过滤，仅向对应 agent 的监听器派发。
- 订阅选项
  - `options.prepend`：控制监听器插入顺序，影响 waterfall 链的执行次序。

**章节来源**
- [docs/cordis-api/events.md:125-187](file://docs/cordis-api/events.md#L125-L187)
- [packages/core/tools/src/events.ts:1-66](file://packages/core/tools/src/events.ts#L1-L66)

### 组件 E：事件批处理与节流
- 批处理阈值
  - 可通过 `writeEveryEvents` 配置每批事件数量阈值，达到阈值时触发写回。
- 时间间隔
  - 可通过 `writeIntervalMs` 配置时间间隔，未达阈值时按周期刷新。
- 测试覆盖
  - 用例验证了达到阈值时的立即刷新与超过间隔后的定时刷新行为。

```mermaid
flowchart TD
S(["开始"]) --> CheckCount["累计事件计数"]
CheckCount --> CountOK{"达到 writeEveryEvents ?"}
CountOK --> |是| Flush["立即写回"]
CountOK --> |否| WaitTimer["等待定时器"]
WaitTimer --> IntervalOK{"超过 writeIntervalMs ?"}
IntervalOK --> |是| Flush
IntervalOK --> |否| CheckCount
Flush --> S
```

**图示来源**
- [packages/session/session-projection-cache/tests/cache.spec.ts:376-404](file://packages/session/session-projection-cache/tests/cache.spec.ts#L376-L404)

**章节来源**
- [packages/session/session-projection-cache/tests/cache.spec.ts:376-404](file://packages/session/session-projection-cache/tests/cache.spec.ts#L376-L404)

### 组件 F：端到端示例（从产生到消费）
- 步骤概览
  - 声明事件：在模块中合并 `Events` 接口，定义事件名与监听器签名。
  - 发布事件：在服务方法中调用 `ctx.emit` 或 `ctx.parallel` 等分发 API。
  - 订阅事件：在另一个插件中通过 `ctx.on` 注册监听器，或使用 `ctx.once` 一次性监听。
  - 消费窗口：在 UI 或数据管道中订阅 `SessionEventSource`，根据 `change.kind` 增量更新。
- 参考路径
  - 教程中的统计服务与报告者示例展示了声明、发布与订阅的最小闭环。
  - 会话控制器示例展示了冷态/错误态下事件丢弃与恢复行为。

**章节来源**
- [docs/cordis-tutorial/04-events.md:1-145](file://docs/cordis-tutorial/04-events.md#L1-L145)
- [packages/api/session-controller/tests/session.client.spec.ts:1225-1251](file://packages/api/session-controller/tests/session.client.spec.ts#L1225-L1251)

## 依赖关系分析
- 事件矩阵
  - 仓库内大量子系统通过事件进行解耦协作，生产者和消费者形成多对多关系。
  - 生成的事件矩阵列出了每个事件的声明位置、分发方式、生产者与消费者。
- 典型依赖
  - 工具执行管线依赖 `tools/*` 系列事件。
  - 会话生命周期依赖 `session/*` 系列事件。
  - 工作流、调度、权限、凭证等子系统均通过事件进行跨模块通信。

```mermaid
graph LR
Tools["工具子系统<br/>tools/*"] --> Core["核心管线"]
Session["会话子系统<br/>session/*"] --> Core
Workflow["工作流子系统<br/>workflow/*"] --> Core
Schedule["调度子系统<br/>schedule/*"] --> Core
Auth["凭证与授权<br/>credentials/authorization"] --> Core
Remotes["远程适配层<br/>remotes"] --> Core
```

**图示来源**
- [docs/event-producer-consumer.md:10-125](file://docs/event-producer-consumer.md#L10-L125)

**章节来源**
- [docs/event-producer-consumer.md:1-153](file://docs/event-producer-consumer.md#L1-L153)

## 性能考虑
- 背压与内存管理
  - 会话事件窗口采用不可变树结构，避免频繁复制；`materialize` 惰性物化减少开销。
  - 冷态/错误态下丢弃实时事件，避免无意义维护。
- 去重与幂等
  - 状态翻转类事件（如 running 标志）会去重，避免重复渲染。
- 批处理与节流
  - 通过 `writeEveryEvents` 与 `writeIntervalMs` 组合实现批量写回与定时刷新，降低 I/O 压力。
- 优化建议
  - 优先使用 `waterfall` 做轻量拦截，避免阻塞主流程。
  - 对高频事件使用 `emit` 而非 `parallel`，除非需要聚合结果。
  - 在监听器中尽早 return 或短路，减少下游开销。
  - 合理设置批处理阈值与时间间隔，平衡延迟与吞吐。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 监听器未收到事件：检查事件声明是否正确、分发模式是否匹配、上下文过滤器是否生效。
  - 事件丢失：确认会话处于热态且已打开；冷态/错误态会丢弃实时事件。
  - 性能抖动：评估监听器耗时，必要时改用 `emit` 或拆分批处理。
- 定位方法
  - 查看事件矩阵，确认事件的生产者与消费者。
  - 检查 `SessionEventWindow.change` 的 `kind` 与 `entries`，判断增量更新是否正确。
  - 通过测试用例对照批处理阈值与时间间隔的行为。

**章节来源**
- [packages/api/session-controller/tests/session.client.spec.ts:1225-1251](file://packages/api/session-controller/tests/session.client.spec.ts#L1225-L1251)
- [packages/session/session-projection-cache/tests/cache.spec.ts:376-404](file://packages/session/session-projection-cache/tests/cache.spec.ts#L376-L404)

## 结论
DeepSeek Harness SDK 的事件系统以 Cordis 上下文为核心，提供类型安全、模式丰富、作用域可控的发布与订阅能力；会话控制器在此基础上提供高效的连续事件窗口与同步快照，便于 UI 与数据管道消费。结合批处理与节流配置，可在高吞吐场景下保持低延迟与稳定内存占用。

[本节为总结，不直接分析具体文件]

## 附录
- 术语
  - 分发模式：`emit`、`parallel`、`serial`、`bail`、`waterfall`。
  - 事件窗口：`SessionEventWindow`，包含 `entries`、`hasMore`、`revision`、`change`。
  - 批处理：`writeEveryEvents`、`writeIntervalMs`。
- 参考路径
  - Cordis 事件 API 参考：[docs/cordis-api/events.md](file://docs/cordis-api/events.md)
  - 事件教程：[docs/cordis-tutorial/04-events.md](file://docs/cordis-tutorial/04-events.md)
  - 事件矩阵：[docs/event-producer-consumer.md](file://docs/event-producer-consumer.md)
  - 会话事件源实现：[packages/api/session-controller/src/client/contract/events.ts](file://packages/api/session-controller/src/client/contract/events.ts)
  - 工具事件声明：[packages/core/tools/src/events.ts](file://packages/core/tools/src/events.ts)

[本节为补充信息，不直接分析具体文件]