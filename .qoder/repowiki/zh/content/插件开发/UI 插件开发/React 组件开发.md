# React 组件开发

<cite>
**本文档引用的文件**
- [slots.md](file://docs/subsystems/slots.md)
- [client-components.md](file://docs/defensive-patterns/client-components.md)
- [index.ts](file://packages/client/ui-slots/src/client/index.ts)
- [renderer.ts](file://packages/client/ui-renderer/src/client/renderer.ts)
- [2026-07-22-slot-type-chain-implementation.md](file://.agents/notes/implemented/architecture/2026-07-22-slot-type-chain-implementation.md)
- [2026-09-10-component-factories-and-local-slots.md](file://.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md)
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
本指南面向在 UI 插件中开发 React 组件的工程师，围绕“插槽系统”这一核心机制，说明如何创建、注册和扩展 React 组件。内容涵盖：
- 组件结构与 Props 来源（所有者数据、作用域标准属性、注入面、本地化翻译函数）
- 状态管理（声明式 store、窄接口注入、hooks 槽位）
- 事件处理与副作用（通过注入回调、避免在 effect 中反向推送）
- 插槽类型定义与使用（single/list/keyed/chain/hoc、scope 根/会话可选/会话严格）
- 工厂型插槽（registerFactory/renderFactorySlot/useFactorySlot）
- 常见 UI 模式（面板、对话框、按钮等）的实现思路
- 生命周期、错误边界与性能优化最佳实践

## 项目结构
UI 插槽体系由两个关键包协作完成：
- ui-slots：纯 TypeScript 的插槽契约、类型代数与注册 API（无 React 运行时依赖）
- ui-renderer：将可观察源绑定为 hooks、渲染树并持有 React 上下文

```mermaid
graph TB
A["ui-slots<br/>插槽契约与注册API"] --> B["ui-renderer<br/>渲染器与上下文绑定"]
B --> C["React 应用根<br/>挂载/卸载/错误捕获"]
A --> D["插件代码<br/>ctx.slots.register / inject / renderSlot"]
D --> E["业务组件<br/>Props 来自注册装配"]
```

**图表来源**
- [index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [renderer.ts:66-99](file://packages/client/ui-renderer/src/client/renderer.ts#L66-L99)

**章节来源**
- [slots.md:1-31](file://docs/subsystems/slots.md#L1-L31)
- [index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [renderer.ts:66-99](file://packages/client/ui-renderer/src/client/renderer.ts#L66-L99)

## 核心组件
- 插槽声明与注册
  - 通过 `ctx.slots.register()` 注册一个组件，同时声明子插槽、store 座位、注入面和国际化命名空间
  - 子插槽声明即授权该父级调用 `renderSlot`/`renderSlotChain`
- 插槽基数与作用域
  - 基数：single、list、keyed、chain、hoc
  - 作用域：root、session-maybe、session
- 组件输入装配
  - 所有者数据 + 作用域标准属性 + 子插槽渲染器 + store 选择器/动作 + 注入面（含 hooks 槽位）+ 本地化 t + chain 匹配结果 + hoc children
- 框架提供的标准钩子
  - 如 useSessions、useTheme、useMediaQuery 等，按插槽作用域可用
- 开发者注入
  - 注册项的 `inject` 工厂闭包 ctx，返回纯数据、回调与 reserved `hooks` 槽位；渲染器将其转换为 `useXxx` 选择器钩子

**章节来源**
- [slots.md:23-31](file://docs/subsystems/slots.md#L23-L31)
- [slots.md:58-74](file://docs/subsystems/slots.md#L58-L74)
- [slots.md:130-188](file://docs/subsystems/slots.md#L130-L188)
- [index.ts:251-263](file://packages/client/ui-slots/src/client/index.ts#L251-L263)
- [index.ts:536-630](file://packages/client/ui-slots/src/client/index.ts#L536-L630)

## 架构总览
插槽是 Web Client 的类型化 React 组合系统。ui-slots 提供零运行时依赖的注册与类型代数；ui-renderer 负责绑定 observable 到 hooks、渲染树并持有 React 上下文。插件通过 `ctx.slots.register()` 贡献 UI，不直接导入其他特性包的组件。

```mermaid
sequenceDiagram
participant P as "插件"
participant S as "Slots 注册表(ui-slots)"
participant R as "渲染器(ui-renderer)"
participant C as "业务组件"
P->>S : register({ name, children, store, inject }, Component)
Note over S : 编译期 SlotMap 合并 + 运行时分发规格
R->>S : 读取注册信息并装配 Props
R->>C : 传入 owner 数据/标准属性/store/hook/t 等
C-->>R : 渲染 JSX，必要时调用 renderSlot(key, owner, opts)
R-->>P : 生命周期随 Cordis effect 管理
```

**图表来源**
- [slots.md:1-31](file://docs/subsystems/slots.md#L1-L31)
- [index.ts:25-40](file://packages/client/ui-slots/src/client/index.ts#L25-L40)
- [renderer.ts:66-99](file://packages/client/ui-renderer/src/client/renderer.ts#L66-L99)

## 详细组件分析

### 插槽系统与类型链
- 唯一先验插槽为 `'root'`，其余均由父级通过 `renderSlot`/`renderSlotChain` 渲染
- 注册即声明：children 键决定可渲染的子插槽集合，未声明则报错
- 作用域决定 Provider 绑定与 remount 语义（root/session-maybe/session）
- 基数决定分发策略（single 覆盖、list 有序、keyed 按 entryKey、chain 选举、hoc 包裹）

```mermaid
flowchart TD
Start(["注册入口"]) --> Decl["声明 children 子插槽"]
Decl --> Scope{"作用域?"}
Scope --> |root| Root["根作用域实例"]
Scope --> |session-maybe| Maybe["会话可选"]
Scope --> |session| Strict["会话严格"]
Root --> Kind{"基数?"}
Maybe --> Kind
Strict --> Kind
Kind --> |single| Single["单占位"]
Kind --> |list| List["列表(ordered by id/order)"]
Kind --> |keyed| Keyed["按 entryKey 分发"]
Kind --> |chain| Chain["select(owner) 选举"]
Kind --> |hoc| Hoc["多层包裹(children)"]
Single --> End(["渲染装配"])
List --> End
Keyed --> End
Chain --> End
Hoc --> End
```

**图表来源**
- [2026-07-22-slot-type-chain-implementation.md:17-35](file://.agents/notes/implemented/architecture/2026-07-22-slot-type-chain-implementation.md#L17-L35)
- [slots.md:58-74](file://docs/subsystems/slots.md#L58-L74)

**章节来源**
- [slots.md:23-31](file://docs/subsystems/slots.md#L23-L31)
- [slots.md:58-74](file://docs/subsystems/slots.md#L58-L74)
- [2026-07-22-slot-type-chain-implementation.md:17-35](file://.agents/notes/implemented/architecture/2026-07-22-slot-type-chain-implementation.md#L17-L35)

### 组件输入与 Props 来源
- 所有者数据：父级在 `renderSlot` 处传入
- 作用域标准属性：由框架/适配器按 scope 注入（如 useSession、useTheme）
- 子插槽渲染器：由注册项的 `children` 键限定
- Store 选择器与动作：由注册的 store 生成
- 注入面：注册项的 `inject` 工厂返回的数据与回调；reserved `hooks` 转为 `useXxx` 选择器
- 本地化：声明 `locale` 命名空间后获得 `t`

```mermaid
classDiagram
class 组件Props {
+owner数据
+作用域标准属性
+子插槽渲染器
+store选择器/动作
+注入面(含hooks)
+本地化t
+chain匹配值/children
}
class 注册项 {
+name
+children
+store
+inject()
+locale
}
注册项 --> 组件Props : "装配"
```

**图表来源**
- [slots.md:130-188](file://docs/subsystems/slots.md#L130-L188)
- [index.ts:251-263](file://packages/client/ui-slots/src/client/index.ts#L251-L263)
- [index.ts:536-630](file://packages/client/ui-slots/src/client/index.ts#L536-L630)

**章节来源**
- [slots.md:130-188](file://docs/subsystems/slots.md#L130-L188)
- [index.ts:251-263](file://packages/client/ui-slots/src/client/index.ts#L251-L263)
- [index.ts:536-630](file://packages/client/ui-slots/src/client/index.ts#L536-L630)

### 工厂型插槽（Component Factory）
- 用 `registerFactory()` 安装可复用定义，`renderFactorySlot()` 渲染一次 occurrence
- 定义内部通过 `useFactorySlot(name, fallback)` 读取调用方选择的局部组件
- 每次 `renderFactorySlot()` 调用创建 occurrence，其 identity 由 React 位置与 key 决定
- 定义替换会重新挂载 occurrence；错误归属定义或调用方注册，嵌套保持同一 owner

```mermaid
sequenceDiagram
participant U as "调用方"
participant F as "Factory 定义"
participant L as "局部插槽选择"
U->>F : renderFactorySlot(name, props, { slots })
F->>L : useFactorySlot('title', TitleFallback)
L-->>F : 返回局部组件引用
F-->>U : 渲染 occurrence
```

**图表来源**
- [2026-09-10-component-factories-and-local-slots.md:17-67](file://.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md#L17-L67)

**章节来源**
- [2026-09-10-component-factories-and-local-slots.md:17-67](file://.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md#L17-L67)

### 常见 UI 组件开发示例（思路与要点）
- 面板（Panel）
  - 使用 list 或 keyed 插槽承载多行/多标签
  - 通过 store 维护展开/折叠、选中态；通过注入暴露 open/close 回调
  - 使用 scoped styles（CSS Modules）与 data-* 属性表达状态
- 对话框（Dialog）
  - 使用 hoc 层包裹或 portal 挂载至文档 body
  - 通过 chain 插槽实现“覆盖层”选择（overlay），fallbackOnly 保留草稿
- 按钮（Button）
  - 作为基础控件消费 ui-primitives，业务逻辑通过注入回调
  - 禁用态、加载态通过 className/data-* 表达，避免内联 style 分支

以上示例遵循以下原则：
- 组件只接收数据与回调，React 节点通过子插槽传递
- 注册值为模块作用域的稳定函数组件，避免在渲染时创建新组件类型
- 资源读取通过 useResource 或注入的选择器钩子，避免自建缓存

**章节来源**
- [slots.md:75-127](file://docs/subsystems/slots.md#L75-L127)
- [client-components.md:55-102](file://docs/defensive-patterns/client-components.md#L55-L102)
- [client-components.md:188-228](file://docs/defensive-patterns/client-components.md#L188-L228)

### 生命周期管理与错误处理
- 注册与声明跟随 Cordis effect 生命周期；dispose 时递归折叠已声明的子插槽
- 使用 `ctx.slots.inject(key, callback)` 在另一个包的插槽上贡献，随 owner 生命周期自动清理
- 渲染器在挂载/卸载阶段统一捕获根错误，失败时清理 root 与样式资源

```mermaid
flowchart TD
A["插件 apply(ctx)"] --> B["ctx.slots.inject(key, () => register(...))"]
B --> C["注册生效/失效"]
C --> D["Cordis 效果结束 -> dispose"]
D --> E["递归折叠子插槽"]
E --> F["渲染器 unmount + 释放样式/Portal"]
```

**图表来源**
- [slots.md:23-31](file://docs/subsystems/slots.md#L23-L31)
- [renderer.ts:72-99](file://packages/client/ui-renderer/src/client/renderer.ts#L72-L99)

**章节来源**
- [slots.md:23-31](file://docs/subsystems/slots.md#L23-L31)
- [renderer.ts:72-99](file://packages/client/ui-renderer/src/client/renderer.ts#L72-L99)

## 依赖关系分析
- ui-slots 提供纯类型与注册 API，ui-renderer 在其之上绑定上下文与渲染
- 插件通过 ctx.slots 访问注册能力，不直接依赖其他特性包的运行时值
- 标准钩子由各领域适配器（如 ui-session、ui-theme）合并进全局标准属性

```mermaid
graph LR
Slots["ui-slots"] --> Renderer["ui-renderer"]
Plugins["插件"] --> Slots
Adapters["领域适配器<br/>ui-session/ui-theme 等"] --> Renderer
Renderer --> App["React 应用"]
```

**图表来源**
- [slots.md:1-31](file://docs/subsystems/slots.md#L1-L31)
- [renderer.ts:66-99](file://packages/client/ui-renderer/src/client/renderer.ts#L66-L99)

**章节来源**
- [slots.md:1-31](file://docs/subsystems/slots.md#L1-L31)
- [renderer.ts:66-99](file://packages/client/ui-renderer/src/client/renderer.ts#L66-L99)

## 性能注意事项
- 注入面要窄：仅暴露组件渲染所需的字段与回调，避免整库/服务句柄下传
- 稳定的组件身份：注册值必须是模块作用域的函数组件，不要在渲染时创建新组件类型
- 资源订阅集中：通过 useResource 或注入的选择器钩子，避免每个组件自建订阅与缓存
- 布局测量最小化：优先 CSS 表达；确需测量时放入注入 hook，返回单一值
- 避免 effect 反向推送：可在渲染期决定的值不要通过 effect 推回父级
- 选择器与 key：使用类名或属性选择器，避免昂贵的 :has/:not/:empty；key 必须代表实体稳定 ID

**章节来源**
- [client-components.md:7-14](file://docs/defensive-patterns/client-components.md#L7-L14)
- [client-components.md:95-102](file://docs/defensive-patterns/client-components.md#L95-L102)
- [client-components.md:188-228](file://docs/defensive-patterns/client-components.md#L188-L228)
- [client-components.md:310-347](file://docs/defensive-patterns/client-components.md#L310-L347)
- [client-components.md:348-381](file://docs/defensive-patterns/client-components.md#L348-L381)
- [client-components.md:417-444](file://docs/defensive-patterns/client-components.md#L417-L444)
- [client-components.md:446-478](file://docs/defensive-patterns/client-components.md#L446-L478)

## 故障排查指南
- 注册未声明的插槽：激活时报错；确认父级已在 children 中声明对应键
- 重复拥有者：同一子插槽被多处声明会冲突；确保只有一个拥有者
- 作用域不满足：session 插槽需要当前 Provider 绑定；检查外层 SessionProvider 或改用 session-maybe
- 组件类型不稳定：渲染点传入内联箭头导致重挂载；改为模块作用域组件并通过 props 传值
- 资源泄漏：组件直接订阅外部 observable 而未通过注入面；改为 hooks 槽位或 store
- 渲染两次：effect 中向父级 setter 推送派生值；改为渲染期决定或通过手势更新自身状态
- 样式性能：使用 :has/:not/:empty 且无右端键会导致全量重算；为元素添加类名或 data-* 属性

**章节来源**
- [slots.md:23-31](file://docs/subsystems/slots.md#L23-L31)
- [client-components.md:95-102](file://docs/defensive-patterns/client-components.md#L95-L102)
- [client-components.md:135-169](file://docs/defensive-patterns/client-components.md#L135-L169)
- [client-components.md:348-381](file://docs/defensive-patterns/client-components.md#L348-L381)
- [client-components.md:417-444](file://docs/defensive-patterns/client-components.md#L417-L444)

## 结论
通过“插槽系统”，React 组件在 UI 插件中以类型安全的方式被注册、装配与扩展。遵循“窄注入、稳定组件身份、集中订阅、声明式布局、精确选择器”的原则，可获得清晰的所有权、良好的性能与可靠的错误隔离。工厂型插槽进一步支持可复用定义与局部组件选择，使复杂 UI 的组合更灵活可控。

## 附录
- 常用插槽约定参考
  - 会话路径与工厂插槽层级见“对话层次结构”
  - 扩展规则强调：仅以 type import 引用其他特性包，新增子插槽仅在拥有者组件中声明
- 调试建议
  - 使用客户端检查目录查询插槽树与占用情况
  - 对样式选择器运行校验脚本，及时收敛昂贵选择器

**章节来源**
- [slots.md:190-297](file://docs/subsystems/slots.md#L190-L297)