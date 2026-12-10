# Fiber 执行环境

<cite>
**本文引用的文件**
- [fiber.md](file://docs/cordis-api/fiber.md)
- [fiber.zh.md](file://docs/cordis-api/fiber.zh.md)
- [fiber.ts](file://vendor/cordis/src/fiber.ts)
- [cordis-core-api.ts](file://scripts/cordis-core-api.ts)
- [config-reload.spec.ts](file://packages/boot/app-boot/tests/config-reload.spec.ts)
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
本文件面向 Cordis Fiber 执行环境的 API 与实现，聚焦以下目标：
- Fiber 的创建、调度与生命周期管理
- Fiber 间通信机制、状态同步与资源隔离策略
- 并发控制、超时处理与取消机制的实现方法
- Fiber 池化配置与性能调优建议
- 错误恢复与故障转移策略
- 高并发场景下的使用模式与示例路径

Fiber 是已加载插件的运行实例，承载其生命周期状态、已校验的配置以及注册的作用。`ctx.fiber` 是当前 Fiber，`ctx.effect()` 会委托给该 Fiber 进行清理感知式的效果注册与回收。

## 项目结构
Cordis Fiber 的核心定义位于 vendor 包中，API 文档由脚本生成并维护中英双语版本。测试用例展示了在 HMR/热更新等场景下对 Fiber 状态与配置的恢复行为。

```mermaid
graph TB
A["文档生成脚本<br/>scripts/cordis-core-api.ts"] --> B["英文 API 文档<br/>docs/cordis-api/fiber.md"]
A --> C["中文 API 文档<br/>docs/cordis-api/fiber.zh.md"]
D["Fiber 运行时实现<br/>vendor/cordis/src/fiber.ts"] --> B
D --> C
E["HMR 配置重载测试<br/>packages/boot/app-boot/tests/config-reload.spec.ts"] --> D
```

**图表来源**
- [cordis-core-api.ts:45-79](file://scripts/cordis-core-api.ts#L45-L79)
- [fiber.ts:1-843](file://vendor/cordis/src/fiber.ts#L1-L843)
- [config-reload.spec.ts:198-218](file://packages/boot/app-boot/tests/config-reload.spec.ts#L198-L218)

**章节来源**
- [cordis-core-api.ts:45-79](file://scripts/cordis-core-api.ts#L45-L79)
- [fiber.md:1-453](file://docs/cordis-api/fiber.md#L1-L453)
- [fiber.zh.md:1-412](file://docs/cordis-api/fiber.zh.md#L1-L412)

## 核心组件
- Fiber 类：插件运行时的实例，负责依赖状态、原始与有效配置、生命周期效果与清理。
- Effect/Disposable：作用体与释放器，支持同步/异步与迭代器形式，按逆序回收。
- 错误类型：ValidationError（配置校验失败）与 CordisError（框架错误码）。
- 上下文扩展：Context 暴露 fiber 与 effect 能力，effect 委托给当前 Fiber。

关键要点：
- `fiber.state` 表示生命周期状态，转换时发出 `internal/status` 事件。
- `fiber.dispose` 卸载插件并在清理完成后 settle。
- `fiber.update(config, noSave?)` 解析候选配置并通过更新水线应用；可抑制持久化通知。
- `fiber.restart()` 立即以当前配置重新加载。
- `fiber.await()` 等待当前生命周期工作并抛出启动错误。

**章节来源**
- [fiber.ts:17-204](file://vendor/cordis/src/fiber.ts#L17-L204)
- [fiber.ts:214-361](file://vendor/cordis/src/fiber.ts#L214-L361)
- [fiber.ts:430-600](file://vendor/cordis/src/fiber.ts#L430-L600)
- [fiber.ts:670-843](file://vendor/cordis/src/fiber.ts#L670-L843)
- [fiber.md:8-35](file://docs/cordis-api/fiber.md#L8-L35)
- [fiber.zh.md:8-35](file://docs/cordis-api/fiber.zh.md#L8-L35)

## 架构总览
下图展示 Fiber 在 Context 树中的位置、生命周期事件与清理流程。

```mermaid
classDiagram
class Context {
+fiber : Fiber
+effect(execute, label) : Disposable|AsyncDisposable
}
class Fiber {
+uid : number|null
+ctx : Context
+config : any
+state : FiberState
+committed : Readonly~Dict~Impl~~|undefined
+provisions : Set~Impl~
+inertia : Promise~void~|undefined
+dispose() : Promise~void~
+await() : Promise~Fiber~
+restart() : Promise~void~
+update(config, noSave?) : Awaitable~void~
+resolveConfig(config) : unknown
+getEffects() : EffectMeta[]
}
class ValidationError {
+issues : StandardSchemaV1.Issue[]
+static is(error) : boolean
+static normalizePath(path)
+static formatPath(path)
}
class CordisError {
+code : Code
}
class EffectMeta {
+label : string
+children : EffectMeta[]
}
Context --> Fiber : "持有"
Fiber --> Context : "扩展上下文"
Fiber --> ValidationError : "抛出"
Fiber --> CordisError : "抛出"
Fiber --> EffectMeta : "诊断元数据"
```

**图表来源**
- [fiber.ts:9-14](file://vendor/cordis/src/fiber.ts#L9-L14)
- [fiber.ts:17-66](file://vendor/cordis/src/fiber.ts#L17-L66)
- [fiber.ts:186-204](file://vendor/cordis/src/fiber.ts#L186-L204)
- [fiber.ts:214-361](file://vendor/cordis/src/fiber.ts#L214-L361)
- [fiber.ts:596-600](file://vendor/cordis/src/fiber.ts#L596-L600)

## 详细组件分析

### Fiber 生命周期与调度
- 生命周期状态：PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED，异常路径进入 FAILED。
- 状态转换通过 `_setEpoch` 驱动，触发 `_reload` 或 `_unload`。
- `dispose` 将自身从运行时纤维列表移除，发出 `internal/plugin` 事件，随后进入卸载阶段。
- `await` 等待所有 in-flight 生命周期任务，若存在错误则抛出。

```mermaid
flowchart TD
Start(["创建 Fiber"]) --> Pending["PENDING"]
Pending --> Loading["LOADING<br/>执行插件回调"]
Loading --> Active{"激活成功?"}
Active --> |是| Running["ACTIVE"]
Active --> |否| Failed["FAILED"]
Running --> Update["update()/restart()"]
Update --> Reloading["_reload/_unload"]
Reloading --> Running
Running --> Dispose["dispose()"]
Dispose --> Unloading["UNLOADING<br/>逆序清理 effects"]
Unloading --> Disposed["DISPOSED"]
Failed --> Recover{"update() 修复?"}
Recover --> |是| Running
Recover --> |否| Disposed
```

**图表来源**
- [fiber.ts:177-184](file://vendor/cordis/src/fiber.ts#L177-L184)
- [fiber.ts:292-361](file://vendor/cordis/src/fiber.ts#L292-L361)
- [fiber.ts:602-668](file://vendor/cordis/src/fiber.ts#L602-L668)
- [fiber.ts:703-768](file://vendor/cordis/src/fiber.ts#L703-L768)
- [fiber.ts:776-843](file://vendor/cordis/src/fiber.ts#L776-L843)

**章节来源**
- [fiber.ts:177-184](file://vendor/cordis/src/fiber.ts#L177-L184)
- [fiber.ts:292-361](file://vendor/cordis/src/fiber.ts#L292-L361)
- [fiber.ts:602-668](file://vendor/cordis/src/fiber.ts#L602-L668)
- [fiber.ts:703-768](file://vendor/cordis/src/fiber.ts#L703-L768)
- [fiber.ts:776-843](file://vendor/cordis/src/fiber.ts#L776-L843)

### 效果系统与资源清理
- `effect(execute, label?)` 立即执行，收集返回的释放器，按逆序在显式调用或 Fiber 卸载时执行。
- 支持同步/异步返回值、迭代器/异步迭代器，统一通过 `_execute` 分发。
- 二次调用释放器为幂等操作；无效形状抛出 `TypeError`。
- `getEffects()` 返回带标签的 EffectMeta 树，便于诊断。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Fiber as "Fiber"
participant Runner as "EffectRunner"
participant Store as "_disposables"
Caller->>Fiber : effect(execute, label)
Fiber->>Fiber : assertActive()
Fiber->>Store : push(wrapper)
Fiber->>Runner : execute()
Runner-->>Fiber : dispose 或 iterable
Fiber->>Store : collect(dispose)
Note over Fiber,Store : 注册完成，wrapper 可 await 获取 disposer
Caller->>Fiber : wrapper.then(...)
Fiber->>Store : 逆序执行 dispose
Store-->>Caller : 清理完成
```

**图表来源**
- [fiber.ts:430-589](file://vendor/cordis/src/fiber.ts#L430-L589)
- [fiber.ts:384-428](file://vendor/cordis/src/fiber.ts#L384-L428)
- [fiber.ts:596-600](file://vendor/cordis/src/fiber.ts#L596-L600)

**章节来源**
- [fiber.ts:384-428](file://vendor/cordis/src/fiber.ts#L384-L428)
- [fiber.ts:430-589](file://vendor/cordis/src/fiber.ts#L430-L589)
- [fiber.ts:596-600](file://vendor/cordis/src/fiber.ts#L596-L600)

### 配置解析与更新水线
- `rawConfig` 保留未求值输入；`effectiveConfig` 返回最近一次成功激活或更新的配置对象。
- `resolveConfig(config)` 通过 `internal/config` 水线与运行时 schema 校验，不替换 raw input。
- `update(config, noSave?)` 先解析（若已加载），可选抑制持久化通知，再通过 `internal/update` 水线应用；监听器可 veto 重启。
- `restart()` 递增 revision 并刷新 epoch，触发重新加载。

```mermaid
flowchart TD
UStart(["update(config, noSave?)"]) --> Assert["assertActive()"]
Assert --> CheckLoaded{"已加载?"}
CheckLoaded --> |是| Resolve["resolveConfig(config)"]
CheckLoaded --> |否| SkipResolve["跳过解析"]
Resolve --> EmitCommit["emit('internal/commit')"]
SkipResolve --> EmitCommit
EmitCommit --> SaveRaw["保存 config / 清除 _error / 递增 _configRevision"]
SaveRaw --> Waterfall["waterfall('internal/update', resolved, restart)"]
Waterfall --> Veto{"监听器 veto?"}
Veto --> |是| Publish["publish effectiveConfig"]
Veto --> |否| Task["Promise.resolve(result).then(publish)"]
Publish --> End(["结束"])
Task --> End
```

**图表来源**
- [fiber.ts:670-701](file://vendor/cordis/src/fiber.ts#L670-L701)
- [fiber.ts:805-843](file://vendor/cordis/src/fiber.ts#L805-L843)

**章节来源**
- [fiber.ts:670-701](file://vendor/cordis/src/fiber.ts#L670-L701)
- [fiber.ts:805-843](file://vendor/cordis/src/fiber.ts#L805-L843)

### 错误恢复与故障转移
- 配置校验失败抛出 `ValidationError`，包含 issues 与路径工具方法。
- 插件回调或初始化失败进入 FAILED；可通过 `update()` 清除 `_error` 并尝试恢复。
- `await()` 等待生命周期工作并在有错误时抛出。
- HMR 场景下，兄弟 Fiber 在必需依赖缺失或同步/异步 apply 失败后仍保持存活，体现“尽力而为”的恢复策略。

```mermaid
flowchart TD
EStart(["插件启动/更新"]) --> Validate["schema 校验"]
Validate --> Valid{"通过?"}
Valid --> |否| ThrowVE["抛出 ValidationError"]
Valid --> |是| RunInit["执行 init/apply"]
RunInit --> Ok{"成功?"}
Ok --> |是| Active["ACTIVE"]
Ok --> |否| Fail["FAILED"]
Fail --> Await["await() 抛出错误"]
Fail --> UpdateFix["update() 重试/切换配置"]
UpdateFix --> Active
```

**图表来源**
- [fiber.ts:17-66](file://vendor/cordis/src/fiber.ts#L17-L66)
- [fiber.ts:703-768](file://vendor/cordis/src/fiber.ts#L703-L768)
- [fiber.ts:776-782](file://vendor/cordis/src/fiber.ts#L776-L782)
- [config-reload.spec.ts:198-218](file://packages/boot/app-boot/tests/config-reload.spec.ts#L198-L218)

**章节来源**
- [fiber.ts:17-66](file://vendor/cordis/src/fiber.ts#L17-L66)
- [fiber.ts:703-768](file://vendor/cordis/src/fiber.ts#L703-L768)
- [fiber.ts:776-782](file://vendor/cordis/src/fiber.ts#L776-L782)
- [config-reload.spec.ts:198-218](file://packages/boot/app-boot/tests/config-reload.spec.ts#L198-L218)

### 并发控制、超时与取消
- 并发控制：`inertia` 字段保证同一时刻只有一个 load/unload 过渡在进行；`_setEpoch` 避免重复触发。
- 超时处理：Fiber 本身不提供内置超时；可在 effect 内结合外部信号（如 AbortSignal）或包装 Promise.race 实现。
- 取消机制：effect 的 wrapper 支持 await 获取 disposer；在 effect 内部检查外部取消信号，必要时提前释放资源。

实践建议：
- 在 effect 中捕获长耗时任务，监听外部取消信号，及时中断 I/O 或计算。
- 使用 `fiber.await()` 确保在退出前等待所有生命周期工作完成。

[本节为通用指导，无需源码引用]

### Fiber 池化与性能调优
- 池化：Fiber 由运行时管理，`runtime.fibers` 数组持有当前运行的 Fiber；卸载时从数组移除，空运行时清理 registry 条目。
- 性能要点：
  - 避免在 effect 中做阻塞操作；尽量使用异步与迭代器批量注册释放器。
  - 利用 `getEffects()` 输出 EffectMeta 树定位慢速或泄漏的资源。
  - 合理拆分插件，减少单 Fiber 的依赖图规模，降低 reload/unload 成本。
  - 谨慎使用 update/restart，避免频繁触发全量重建。

[本节为通用指导，无需源码引用]

### 高并发使用模式与示例路径
- 在测试与基准中，常见模式包括：
  - 通过 `ctx.plugin(...)` 创建 Fiber，并使用 `await client` 等待稳定状态。
  - 在 after/beforeEach 钩子中批量 dispose 所有 Fiber，确保隔离。
  - 在 HMR 场景中验证失败恢复与兄弟 Fiber 存活。

示例路径：
- [gateway.client.spec.ts](file://packages/api/gateway/tests/gateway.client.spec.ts) 中构造 Fiber 并等待稳定。
- [config-reload.spec.ts](file://packages/boot/app-boot/tests/config-reload.spec.ts) 中验证 HMR 失败恢复。

**章节来源**
- [config-reload.spec.ts:198-218](file://packages/boot/app-boot/tests/config-reload.spec.ts#L198-L218)

## 依赖关系分析
- Fiber 依赖 Context 扩展，提供 fiber 与 effect 能力。
- Fiber 通过 `internal/status`、`internal/plugin`、`internal/commit`、`internal/update`、`internal/config` 等事件与水线与宿主集成。
- 错误类型 ValidationError 与 CordisError 被上层用于诊断与恢复。

```mermaid
graph LR
Context["Context"] --> Fiber["Fiber"]
Fiber --> Events["internal/* 事件与水线"]
Fiber --> Errors["ValidationError / CordisError"]
Fiber --> Registry["运行时 fibers 与 registry"]
```

**图表来源**
- [fiber.ts:9-14](file://vendor/cordis/src/fiber.ts#L9-L14)
- [fiber.ts:149-167](file://vendor/cordis/src/fiber.ts#L149-L167)
- [fiber.ts:292-361](file://vendor/cordis/src/fiber.ts#L292-L361)
- [fiber.ts:602-668](file://vendor/cordis/src/fiber.ts#L602-L668)

**章节来源**
- [fiber.ts:9-14](file://vendor/cordis/src/fiber.ts#L9-L14)
- [fiber.ts:149-167](file://vendor/cordis/src/fiber.ts#L149-L167)
- [fiber.ts:292-361](file://vendor/cordis/src/fiber.ts#L292-L361)
- [fiber.ts:602-668](file://vendor/cordis/src/fiber.ts#L602-L668)

## 性能考虑
- 避免在 effect 同步块中进行阻塞 I/O；优先使用异步与迭代器批量注册释放器。
- 使用 `getEffects()` 定期审计 EffectMeta 树，识别未释放或深层嵌套的资源。
- 控制 update/restart 频率，合并配置变更以减少全量重建。
- 在 HMR 与热更新场景，关注失败恢复的成本与兄弟 Fiber 的存活状态。

[本节为通用指导，无需源码引用]

## 故障排查指南
- 配置校验失败：检查 `ValidationError.issues` 与 `formatPath` 输出，定位具体字段。
- 插件启动失败：调用 `fiber.await()` 捕获错误，确认是否因依赖缺失或初始化逻辑异常。
- HMR 失败恢复：参考测试用例，确认兄弟 Fiber 状态与根 Fiber 状态是否符合预期。
- 资源泄漏：通过 `getEffects()` 对比期望的 EffectMeta 树，定位未释放的 effect。

**章节来源**
- [fiber.ts:17-66](file://vendor/cordis/src/fiber.ts#L17-L66)
- [fiber.ts:596-600](file://vendor/cordis/src/fiber.ts#L596-L600)
- [config-reload.spec.ts:198-218](file://packages/boot/app-boot/tests/config-reload.spec.ts#L198-L218)

## 结论
Fiber 提供了稳定的插件运行时抽象，涵盖生命周期管理、配置解析、效果系统、错误恢复与事件水线。在高并发场景中，应结合外部取消信号、合理的 update/restart 策略与 EffectMeta 诊断，确保资源隔离与性能可控。HMR 与失败恢复路径已在测试中得到验证，可作为生产部署的参考基线。

[本节为总结性内容，无需源码引用]

## 附录
- API 文档生成与维护：
  - 英文与中文文档由脚本生成并保持配对一致性。
  - 修改实现后需重新生成文档并校验翻译配对。

**章节来源**
- [cordis-core-api.ts:45-79](file://scripts/cordis-core-api.ts#L45-L79)
- [fiber.md:1-35](file://docs/cordis-api/fiber.md#L1-L35)
- [fiber.zh.md:1-35](file://docs/cordis-api/fiber.zh.md#L1-L35)