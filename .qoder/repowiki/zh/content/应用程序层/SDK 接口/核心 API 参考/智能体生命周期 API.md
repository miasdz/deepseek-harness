# 智能体生命周期 API

<cite>
**本文引用的文件**
- [packages/core/agent-loop/src/index.ts](file://packages/core/agent-loop/src/index.ts)
- [packages/core/agent/src/index.ts](file://packages/core/agent/src/index.ts)
- [docs/agent-lifecycle.zh.md](file://docs/agent-lifecycle.zh.md)
- [docs/subsystems/core.zh.md](file://docs/subsystems/core.zh.md)
- [packages/core/agent-loop/README.zh.md](file://packages/core/agent-loop/README.zh.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：接口速查](#附录接口速查)

## 简介

本文面向 DeepSeek Harness SDK 的智能体生命周期管理 API，重点说明 `AgentLoop` 类如何创建、恢复、启动、暂停、继续和销毁智能体实例。文档围绕以下目标展开：

- 完整说明 `createAgent()`、`resume()`、`create()` 等工厂方法以及 `AgentHandle.dispose()` 的接口规范。
- 明确参数类型、返回值格式、Promise 语义和错误处理机制。
- 描述从创建到销毁的状态转换流程，包括会话持久化、作用域初始化、注册发布、驱动停止和资源回收。
- 解释异步操作的处理方式，包括 `AbortSignal`、Promise 组合、取消传播和失败收集。
- 提供常见使用场景的最佳实践和性能优化建议。

当前代码库中并未暴露名为 `startAgent()`、`pauseAgent()`、`resumeAgent()` 或 `disposeAgent()` 的独立方法；实际生命周期控制由 `AgentLoop.create()`、`AgentLoop.createAgent()`、`AgentLoop.resume()` 以及返回的 `AgentHandle.dispose()` 共同完成。智能体的运行状态由内部驱动器和事件流维护，外部通常通过 `Agent.cancel()`、`Agent.abort()` 和 `AgentHandle.dispose()` 进行控制。

## 项目结构

智能体生命周期相关实现主要位于 `packages/core/agent-loop` 和 `packages/core/agent` 两个包中：

| 路径 | 职责 |
|---|---|
| `packages/core/agent-loop/src/index.ts` | 定义 `AgentLoop` 服务、配置校验、会话准备、持久化存储、初始化流程和工厂方法。 |
| `packages/core/agent/src/index.ts` | 定义 `AgentHandle`、`CreateAgentOptions`、`ResumeAgentOptions`、`AgentSetup`、`AgentFactory` 等对外契约。 |
| `docs/agent-lifecycle.zh.md` | 描述 Agent 轮次与步骤的生命周期时序。 |
| `docs/subsystems/core.zh.md` | 汇总 `ctx.agentLoop` 的公开方法签名。 |
| `packages/core/agent-loop/README.zh.md` | 说明新建与恢复的初始化回滚、注册发布和清理顺序。 |

```mermaid
graph TB
A["调用方"] --> B["AgentLoop<br/>工厂与服务"]
B --> C["SessionPreparation<br/>会话准备"]
B --> D["SessionPersistence<br/>持久化层"]
B --> E["AgentRegistry<br/>智能体注册表"]
B --> F["ReactLoopAgent<br/>具象智能体"]
F --> G["会话写句柄"]
F --> H["作用域上下文"]
B --> I["AgentHandle<br/>拥有者释放能力"]
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:289-325](file://packages/core/agent-loop/src/index.ts#L289-L325)
- [packages/core/agent-loop/src/index.ts:672-755](file://packages/core/agent-loop/src/index.ts#L672-L755)
- [packages/core/agent/src/index.ts:157-200](file://packages/core/agent/src/index.ts#L157-L200)

**章节来源**
- [packages/core/agent-loop/src/index.ts:1-38](file://packages/core/agent-loop/src/index.ts#L1-L38)
- [packages/core/agent/src/index.ts:1-34](file://packages/core/agent/src/index.ts#L1-L34)
- [docs/subsystems/core.zh.md:549-581](file://docs/subsystems/core.zh.md#L549-L581)

## 核心组件

### AgentLoop

`AgentLoop` 是具体的智能体工厂和服务实现。它负责：

- 解析并校验插件配置。
- 在 Cordis 上下文中注册模型选择投影和收件箱投影。
- 将自身注册为 `agents` 工厂。
- 在初始化阶段启动声明式配置的 agent。
- 提供 `create()`、`createAgent()`、`resume()` 三个入口。
- 统一管理工厂级资源、取消信号、启动任务和已发布 agent 的有序清理。

```mermaid
classDiagram
class AgentLoop {
+config
+create(id, options, meta) Promise~Agent~
+createAgent(ownerCtx, options) Promise~AgentHandle~
+resume(ownerCtx, options) Promise~AgentHandle~
-initializeAgent(ownerCtx, options) Promise~AgentHandle~
-createStoredSession(session, signal, parentSource) Promise~StoredSession~
-appendUnstoredSuffix(stored, session) Promise~void~
-resumeWith(ownerCtx, persistence, options) Promise~AgentHandle~
}
class FactoryOwnership {
+signal
+isActive() boolean
+track(dispose) () => void
+trackStartup(job) void
+trackWrapper(job) void
+waitWhileActive(job) Promise~void~
+dispose() Promise~void~
}
class AgentHandle {
+agent
+dispose() Promise~void~
}
AgentLoop --> FactoryOwnership : "管理工厂级生命周期"
AgentLoop --> AgentHandle : "返回拥有者释放能力"
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:53-108](file://packages/core/agent-loop/src/index.ts#L53-L108)
- [packages/core/agent-loop/src/index.ts:289-325](file://packages/core/agent-loop/src/index.ts#L289-L325)
- [packages/core/agent/src/index.ts:157-174](file://packages/core/agent/src/index.ts#L157-L174)

### AgentHandle

`AgentHandle` 表示一个被拥有的智能体及其释放能力。只有持有该 handle 的调用方才能执行最终销毁。其语义包括：

- `agent` 字段暴露裸 `Agent` 对象。
- `dispose()` 是一个异步能力，用于停止循环、等待退出、注销智能体、移除会话记录并撤销作用域。
- 普通消费者通过 `ctx.agents.get(id)` 只能拿到裸 `Agent`，无法直接销毁。

**章节来源**
- [packages/core/agent/src/index.ts:157-174](file://packages/core/agent/src/index.ts#L157-L174)

### AgentLoop 配置

`AgentLoop` 支持以下配置项：

| 配置键 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `maxParallelToolCalls` | `Volatile<number>` | `DEFAULT_MAX_PARALLEL_TOOL_CALLS` | 每个 agent 步骤内最大并行工具调用数。 |
| `agents[].id` | `string` | 必填 | 稳定配置标签，也作为新会话组合 id 的前缀。 |
| `agents[].sessionId` | `string` | 可选 | 精确会话 id；首次使用时创建新会话。 |
| `agents[].cwd` | `string` | 可选 | 新会话的工作目录元数据。 |
| `agents[].resumeSessionId` | `string` | 可选 | 恢复已有持久化会话，而不是创建新会话。 |
| `agents[].provider` | `string` | 可选 | 模型提供方路由。 |
| `agents[].model` | `string` | 可选 | 模型名称。 |
| `agents[].reasoningEffort` | `ReasoningEffortId` | 可选 | 推理强度标识。 |
| `agents[].maxTokens` | `number` | 可选 | 正安全整数输出上限。 |

配置校验会拒绝同时设置 `sessionId` 和 `resumeSessionId`，也会拒绝多个 agent 使用相同的精确会话身份。

**章节来源**
- [packages/core/agent-loop/src/index.ts:250-305](file://packages/core/agent-loop/src/index.ts#L250-L305)
- [packages/core/agent-loop/src/index.ts:270-286](file://packages/core/agent-loop/src/index.ts#L270-L286)

## 架构总览

智能体生命周期不是单一方法完成的线性过程，而是由“会话准备 → 持久化存储 → 具象 agent 构造 → 作用域初始化 → 注册发布 → 驱动运行 → 取消或销毁”组成的有状态流水线。

```mermaid
flowchart TD
Start["调用 createAgent 或 resume"] --> Prepare["会话准备"]
Prepare --> Persistence{"是否挂载持久化层"}
Persistence --> |是| Store["创建或打开写句柄"]
Persistence --> |否| Initialize["进入初始化流程"]
Store --> Initialize
Initialize --> Construct["构造 ReactLoopAgent 与作用域"]
Construct --> Announce["进入 SessionStore 并发布会话"]
Announce --> Setup["执行可选 setup 与 commit"]
Setup --> Register["进入 AgentRegistry 并发布 agent"]
Register --> Running["驱动开始运行"]
Running --> Control{"外部控制"}
Control --> |cancel 或 abort| Drain["停止并排空驱动器"]
Control --> |dispose| Teardown["撤销作用域、关闭写句柄、detach 会话"]
Drain --> Teardown
Teardown --> End["生命周期结束"]
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:463-660](file://packages/core/agent-loop/src/index.ts#L463-L660)
- [packages/core/agent-loop/src/index.ts:672-755](file://packages/core/agent-loop/src/index.ts#L672-L755)
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)

## 详细组件分析

### createAgent：以调用方 Context 拥有会话事务

`createAgent()` 适用于需要显式传入 `ownerCtx` 的场景，例如 ACP、测试夹具或上层编排器。它的主要行为如下：

1. 通过 `SessionPreparation.create()` 准备会话。
2. 如果挂载了持久化层，则创建写句柄；若存在 `signal`，则使用 `raceAbortCall` 保证取消时能关闭尚未就绪的句柄。
3. 调用 `initializeAgent()` 完成具象 agent 构造、注册和发布。
4. 将发布的 Promise 加入工厂包装任务，使工厂销毁时可以等待其完成或被终止。
5. 返回 `AgentHandle`，其中包含 `agent` 和 `dispose()`。

#### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `ownerCtx` | `Context` | 是 | 拥有事务和活跃句柄的调用方上下文。 |
| `options.sessionId` | `SessionId` | 是 | 智能体与会话共享的身份。 |
| `options.seed` | `readonly SessionEvent[]` | 否 | 初始回放历史。 |
| `options.meta` | `{ cwd?, parentSession?, isSeeded?, origin?, delegationDepth?, agentPreset? }` | 否 | 会话元数据。 |
| `options.inheritedEventCount` | `SessionLogOffset` | 否 | 继承前缀长度。 |
| `options.parentSource` | `{ sessionId, endSeq }` | 否 | 父会话来源。 |
| `options.agentOptions` | `AgentOptions` | 否 | 路由回退和输出控制。 |
| `options.signal` | `AbortSignal` | 否 | 创建期取消信号。 |
| `options.setup` | `AgentSetup` | 否 | 作用域组装回调。 |

#### 返回值

返回 `Promise<AgentHandle>`。Promise 在 agent 成功发布后 resolve；失败时抛出初始化错误。

#### 错误处理

- 未挂载持久化层时不会抛错，但不会获得写句柄。
- 持久化写入失败会向 `initializeAgent()` 传播。
- 调用方取消会优先抛出 `AbortSignal.reason` 或包装后的错误。
- 工厂销毁期间，未完成的任务会被中止。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Loop as "AgentLoop"
participant Prep as "SessionPreparation"
participant Persist as "SessionPersistence"
participant Init as "initializeAgent"
participant Handle as "AgentHandle"
Caller->>Loop : createAgent(ownerCtx, options)
Loop->>Prep : 准备会话
alt 挂载持久化层
Loop->>Persist : 创建写句柄
Persist-->>Loop : 句柄
else 未挂载持久化层
Loop-->>Init : 跳过持久化句柄
end
Loop->>Init : 初始化具象 agent
Init-->>Loop : AgentHandle
Loop-->>Caller : Promise~AgentHandle~
Caller->>Handle : dispose()
Handle-->>Loop : 停止、注销、撤销作用域
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:727-755](file://packages/core/agent-loop/src/index.ts#L727-L755)
- [packages/core/agent-loop/src/index.ts:463-660](file://packages/core/agent-loop/src/index.ts#L463-L660)

**章节来源**
- [packages/core/agent-loop/src/index.ts:727-755](file://packages/core/agent-loop/src/index.ts#L727-L755)
- [packages/core/agent/src/index.ts:66-132](file://packages/core/agent/src/index.ts#L66-L132)

### resume：从持久化会话恢复智能体

`resume()` 要求已挂载 `sessionPersistence`。如果未挂载，会立即抛出错误。内部通过 `resumeWith()` 完成：

1. 合并调用方 `signal`、所有者 fiber 卸载信号和工厂销毁信号。
2. 以写模式打开持久化会话。
3. 读取冷数据并生成中断轮次的合成收尾事件。
4. 使用 `SessionPreparation.create()` 重建会话。
5. 追加未存储后缀后进入 `initializeAgent()`。
6. 返回 `AgentHandle`。

#### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `ownerCtx` | `Context` | 是 | 拥有加载、setup 和活跃生命周期的上下文。 |
| `options.resumeSessionId` | `SessionId` | 是 | 要恢复的持久化会话 id。 |
| `options.agentOptions` | `AgentOptions` | 否 | 路由回退和输出控制。 |
| `options.signal` | `AbortSignal` | 否 | 加载与 setup 期的取消信号。 |
| `options.setup` | `AgentSetup` | 否 | 恢复时的作用域组装回调。 |

#### 返回值

返回 `Promise<AgentHandle>`。

#### 错误处理

- 未挂载持久化层时抛出“cannot resume: session persistence is not configured”。
- 持久化读取失败、冲突或后端异常会向上抛出。
- 取消会在打开句柄、读取或初始化阶段提前拒绝。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Loop as "AgentLoop"
participant Persist as "SessionPersistence"
participant Prep as "SessionPreparation"
participant Init as "initializeAgent"
participant Handle as "AgentHandle"
Caller->>Loop : resume(ownerCtx, options)
Loop->>Loop : 检查持久化层
Loop->>Persist : open(id, write)
Persist-->>Loop : 句柄
Loop->>Persist : read(0)
Persist-->>Loop : 事件
Loop->>Prep : 重建会话
Loop->>Init : 初始化具象 agent
Init-->>Loop : AgentHandle
Loop-->>Caller : Promise~AgentHandle~
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)

**章节来源**
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)

### create：简单创建新智能体

`create()` 是更轻量的入口，适合不需要显式 `ownerCtx` 的场景。它会：

1. 创建 `SessionPreparation`。
2. 尝试创建持久化写句柄。
3. 调用 `initializeAgent()`。
4. 返回 `Promise<Agent>`。

该方法不返回 `AgentHandle`，因此不适合需要显式调用的 `dispose()` 的场景。

#### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | `SessionId` | 是 | 智能体与会话共享的身份。 |
| `options` | `AgentOptions` | 否 | 路由和输出控制。 |
| `meta` | `Pick<SessionHeader, 'cwd'>` | 否 | 新会话工作目录元数据。 |

#### 返回值

返回 `Promise<Agent>`。

#### 错误处理

- 会话准备失败会抛出。
- 持久化写入失败会抛出。
- 初始化失败会抛出，并在清理完成后拒绝。

**章节来源**
- [packages/core/agent-loop/src/index.ts:672-681](file://packages/core/agent-loop/src/index.ts#L672-L681)

### 启动、暂停与继续：API 映射

当前仓库没有名为 `startAgent()`、`pauseAgent()`、`resumeAgent()` 的方法。生命周期控制的实际映射如下：

| 文档目标 | 实际 API | 行为 |
|---|---|---|
| 创建智能体 | `AgentLoop.create()` 或 `AgentLoop.createAgent()` | 准备会话、存储、构造 agent、注册并发布。 |
| 恢复智能体 | `AgentLoop.resume()` | 打开持久化会话、重建历史、初始化并发布。 |
| 启动智能体 | 无独立方法 | 创建或恢复成功后，agent 即处于可运行状态。 |
| 暂停智能体 | `Agent.cancel(cause, { keepInbox?: boolean })` | 停止并排空驱动器；默认丢弃待处理输入，可通过选项保留收件箱。 |
| 继续智能体 | 再次提交下一步输入或触发后续轮次 | 由驱动器和收件箱投影协调。 |
| 销毁智能体 | `AgentHandle.dispose()` | 停止驱动、撤销作用域、关闭写句柄、detach agent 和会话。 |

**章节来源**
- [packages/core/agent-loop/src/index.ts:463-660](file://packages/core/agent-loop/src/index.ts#L463-L660)
- [packages/core/agent-loop/src/index.ts:672-755](file://packages/core/agent-loop/src/index.ts#L672-L755)
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)
- [packages/core/agent/src/index.ts:157-174](file://packages/core/agent/src/index.ts#L157-L174)

### 状态转换流程

智能体从创建到销毁的典型状态转换如下：

```mermaid
stateDiagram-v2
[*] --> 未发布
未发布 --> 已初始化 : "构造 agent 与作用域"
已初始化 --> 已注册 : "进入 SessionStore 并发布会话"
已注册 --> 已发布 : "进入 AgentRegistry 并发布 agent"
已发布 --> 运行中 : "驱动开始执行轮次"
运行中 --> 运行中 : "工具调用、消息流、重试"
运行中 --> 空闲 : "轮次结束且无下一步输入"
空闲 --> 运行中 : "收到下一步输入"
运行中 --> 已停止 : "cancel 或 abort"
空闲 --> 已停止 : "cancel 或 abort"
已停止 --> 已销毁 : "dispose 完成清理"
已发布 --> 已销毁 : "dispose 完成清理"
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:463-660](file://packages/core/agent-loop/src/index.ts#L463-L660)
- [packages/core/agent-loop/src/index.ts:672-755](file://packages/core/agent-loop/src/index.ts#L672-L755)
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)

### 异步操作与取消模型

`AgentLoop` 大量使用 Promise 和 `AbortSignal` 组合来保证取消、工厂销毁和调用方所有权的一致性：

- `raceAbort()` 将操作与取消信号竞速，取消时抛出结构化错误。
- `raceAbortCall()` 在取消时关闭尚未就绪的持久化句柄，避免资源泄漏。
- `FactoryOwnership.trackWrapper()` 让工厂销毁可以等待未完成创建或恢复。
- `FactoryOwnership.waitWhileActive()` 让任务在工厂 teardown 时提前放弃等待。
- `throwCollectedFailures()` 把单个失败原样抛出，或多个失败聚合为 `AggregateError`。

```mermaid
flowchart TD
Op["异步操作"] --> Race["raceAbort 或 raceAbortCall"]
Race --> Signal{"信号是否中止"}
Signal --> |是| Abort["抛出 AbortSignal.reason 或包装错误"]
Signal --> |否| Result["返回结果"]
Result --> Cleanup{"是否需要清理句柄"}
Cleanup --> |是| Close["关闭持久化句柄"]
Cleanup --> |否| Done["完成"]
Close --> Done
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:110-148](file://packages/core/agent-loop/src/index.ts#L110-L148)
- [packages/core/agent-loop/src/index.ts:53-108](file://packages/core/agent-loop/src/index.ts#L53-L108)

### 错误处理机制

| 场景 | 行为 |
|---|---|
| `maxTokens` 非法 | 抛出 `TypeError`。 |
| 配置同时设置 `sessionId` 和 `resumeSessionId` | 抛出错误。 |
| 多个 agent 使用相同精确会话身份 | 抛出错误。 |
| 未挂载持久化层调用 `resume()` | 抛出“cannot resume: session persistence is not configured”。 |
| 工厂 teardown | 中止所有受控任务，收集失败并抛出聚合错误。 |
| 初始化失败 | 先保持已存储事件和收件箱输入，再释放作用域和写句柄，最后抛出主错误。 |
| 多失败清理 | 使用 `throwCollectedFailures()` 聚合。 |

**章节来源**
- [packages/core/agent-loop/src/index.ts:46-50](file://packages/core/agent-loop/src/index.ts#L46-L50)
- [packages/core/agent-loop/src/index.ts:150-156](file://packages/core/agent-loop/src/index.ts#L150-L156)
- [packages/core/agent-loop/src/index.ts:270-286](file://packages/core/agent-loop/src/index.ts#L270-L286)
- [packages/core/agent-loop/src/index.ts:763-769](file://packages/core/agent-loop/src/index.ts#L763-L769)
- [packages/core/agent-loop/src/index.ts:94-108](file://packages/core/agent-loop/src/index.ts#L94-L108)

## 依赖关系分析

`AgentLoop` 依赖 Cordis 服务、会话系统、LLM、工具、系统提示词和会话投影。它还通过 `FactoryOwnership` 管理工厂级资源，并通过 `AgentHandle` 暴露拥有者释放能力。

```mermaid
graph LR
Cordis["Cordis Context / Service"] --> AgentLoop
Sessions["dsh-session"] --> AgentLoop
Persistence["dsh-session-persistence"] --> AgentLoop
LLM["dsh-llm"] --> AgentLoop
Tools["dsh-tools"] --> AgentLoop
SystemPrompt["dsh-system-prompt"] --> AgentLoop
Projections["dsh-session-projection"] --> AgentLoop
AgentLoop --> AgentRegistry["dsh-agent"]
AgentLoop --> AgentHandle["AgentHandle"]
```

**图表来源**
- [packages/core/agent-loop/src/index.ts:7-37](file://packages/core/agent-loop/src/index.ts#L7-L37)
- [packages/core/agent-loop/src/index.ts:289-325](file://packages/core/agent-loop/src/index.ts#L289-L325)
- [packages/core/agent/src/index.ts:1-34](file://packages/core/agent/src/index.ts#L1-L34)

**章节来源**
- [packages/core/agent-loop/src/index.ts:7-37](file://packages/core/agent-loop/src/index.ts#L7-L37)
- [packages/core/agent-loop/src/index.ts:289-325](file://packages/core/agent-loop/src/index.ts#L289-L325)

## 性能与并发特性

- `maxParallelToolCalls` 控制每个 agent 步骤内的最大并行工具调用数。
- 工厂级 teardown 使用 `Promise.allSettled` 并行等待所有 live agent 和启动任务，再收集失败。
- 创建和恢复共享同一初始化流程，减少重复逻辑。
- 持久化写入失败不会吞掉错误；初始化失败会先完成资源清理再抛出主错误。
- 取消信号贯穿创建、恢复、持久化打开、读取和初始化阶段，避免长时间阻塞。

最佳实践：

- 使用 `createAgent()` 时始终保存 `AgentHandle`，并在不再需要时调用 `dispose()`。
- 对长耗时创建或恢复操作传入 `AbortSignal`，以便 UI 或上层编排器取消。
- 不要依赖 `create()` 返回的 `Agent` 做显式销毁；如需显式生命周期控制，应使用 `createAgent()` 或 `resume()`。
- 合理设置 `maxParallelToolCalls`，避免过多并发导致下游 LLM 或工具过载。
- 在 `setup` 中只做作用域装配，不要在 setup 中驱动 agent。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| `resume()` 立即报错 | 未挂载 `sessionPersistence` | 确认已加载 dsh-session-persistence 后端。 |
| 创建或恢复长时间挂起 | 持久化后端未响应 | 传入 `AbortSignal` 并观察取消原因。 |
| 工厂销毁后仍有任务 | 未使用 `trackWrapper` 或 `waitWhileActive` | 检查工厂级任务是否正确登记。 |
| 初始化失败但日志显示部分成功 | 初始化失败会先清理再抛错 | 查看 `throwCollectedFailures()` 聚合的错误链。 |
| 配置启动失败 | `sessionId` 与 `resumeSessionId` 冲突或重复身份 | 检查 `validateConfiguredAgents()` 抛出的错误。 |
| `maxTokens` 无效 | 非正安全整数 | 检查 `assertAgentOptions()` 抛出的 `TypeError`。 |

**章节来源**
- [packages/core/agent-loop/src/index.ts:46-50](file://packages/core/agent-loop/src/index.ts#L46-L50)
- [packages/core/agent-loop/src/index.ts:150-156](file://packages/core/agent-loop/src/index.ts#L150-L156)
- [packages/core/agent-loop/src/index.ts:270-286](file://packages/core/agent-loop/src/index.ts#L270-L286)
- [packages/core/agent-loop/src/index.ts:763-769](file://packages/core/agent-loop/src/index.ts#L763-L769)
- [packages/core/agent-loop/src/index.ts:94-108](file://packages/core/agent-loop/src/index.ts#L94-L108)

## 结论

DeepSeek Harness SDK 的智能体生命周期由 `AgentLoop` 统一编排，而不是由一组命名上完全对应的 `startAgent()`、`pauseAgent()`、`resumeAgent()`、`disposeAgent()` 方法组成。实际 API 是：

- `create()`：轻量创建。
- `createAgent()`：带拥有者上下文的创建。
- `resume()`：从持久化会话恢复。
- `AgentHandle.dispose()`：显式销毁。
- `Agent.cancel()` 与 `Agent.abort()`：运行时暂停或中断。

理解这些方法的参数、返回值、Promise 语义和取消模型，有助于正确构建健壮的智能体生命周期管理代码。

[本节为总结，不直接分析具体文件]

## 附录：接口速查

| 方法 | 所在类 | 主要用途 | 返回值 |
|---|---|---|---|
| `create(id, options, meta)` | `AgentLoop` | 创建新智能体 | `Promise<Agent>` |
| `createAgent(ownerCtx, options)` | `AgentLoop` | 以调用方 Context 创建智能体 | `Promise<AgentHandle>` |
| `resume(ownerCtx, options)` | `AgentLoop` | 从持久化会话恢复智能体 | `Promise<AgentHandle>` |
| `dispose()` | `AgentHandle` | 停止、注销、撤销作用域 | `Promise<void>` |
| `cancel(cause, options?)` | `Agent` | 停止并排空驱动器 | 由 Agent 契约定义 |
| `abort()` | `Agent` | 仅中断当前步骤 | 由 Agent 契约定义 |

**章节来源**
- [docs/subsystems/core.zh.md:549-581](file://docs/subsystems/core.zh.md#L549-L581)
- [packages/core/agent/src/index.ts:157-200](file://packages/core/agent/src/index.ts#L157-L200)
- [packages/core/agent-loop/src/index.ts:672-755](file://packages/core/agent-loop/src/index.ts#L672-L755)
- [packages/core/agent-loop/src/index.ts:763-842](file://packages/core/agent-loop/src/index.ts#L763-L842)