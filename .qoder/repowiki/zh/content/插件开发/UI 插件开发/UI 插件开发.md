# UI 插件开发

<cite>
**本文引用的文件**
- [packages/client/ui-slots/src/client/index.ts](file://packages/client/ui-slots/src/client/index.ts)
- [packages/client/ui-renderer/src/client/renderer.ts](file://packages/client/ui-renderer/src/client/renderer.ts)
- [docs/subsystems/slots.md](file://docs/subsystems/slots.md)
- [docs/cordis-tutorial/01-first-plugin.md](file://docs/cordis-tutorial/01-first-plugin.md)
- [docs/core-guidelines/frontend.md](file://docs/core-guidelines/frontend.md)
- [docs/defensive-patterns/client-components.zh.md](file://docs/defensive-patterns/client-components.zh.md)
- [.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md](file://.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md)
- [apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js](file://apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js)
- [packages/client/ui-schedule/src/client/PickerPopover.module.css](file://packages/client/ui-schedule/src/client/PickerPopover.module.css)
- [.agents/skills/dsh-responsive-ui/SKILL.md](file://.agents/skills/dsh-responsive-ui/SKILL.md)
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
本指南面向 DeepSeek Harness 的 UI 插件开发者，围绕 React 组件开发、插槽系统使用与主题定制展开，同时覆盖 UI 状态管理、路由集成、国际化支持、常见 UI 元素（面板、对话框、菜单）的开发示例、样式定制、响应式设计与可访问性，以及 UI 插件与后端服务的通信和数据同步机制。文档以仓库中的插槽子系统、渲染器、Cordis 插件教程和前端规范为依据，提供从概念到代码级实现的系统化说明。

## 项目结构
UI 插件相关能力主要分布在以下位置：
- 插槽系统与类型契约：`packages/client/ui-slots`
- React 渲染与挂载：`packages/client/ui-renderer`
- Web Client 插槽文档与约定：`docs/subsystems/slots.md`
- Cordis 插件生命周期与注册：`docs/cordis-tutorial/01-first-plugin.md`
- 前端规则与防御性模式：`docs/core-guidelines/frontend.md`、`docs/defensive-patterns/client-components.zh.md`
- 响应式与交互技能：`.agents/skills/dsh-responsive-ui/SKILL.md`
- 示例与测试夹具：`apps/web/tests/fixtures/plugins/...`

```mermaid
graph TB
subgraph "插槽系统"
A["ui-slots<br/>SlotMap / SlotFactoryMap / 类型代数"]
B["ui-renderer<br/>React 挂载 / 根错误捕获 / 文档样式"]
end
subgraph "Web Client"
C["slots.md<br/>插槽所有权 / 扩展点 / 已交付层级"]
D["客户端插件夹具<br/>settings slots custom"]
end
subgraph "插件框架"
E["Cordis 教程<br/>apply(ctx) / 组合配置"]
end
A --> B
C --> A
C --> B
D --> A
E --> A
E --> B
```

**图示来源**
- [packages/client/ui-slots/src/client/index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js:1-15](file://apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js#L1-L15)

**章节来源**
- [packages/client/ui-slots/src/client/index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js:1-15](file://apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js#L1-L15)

## 核心组件
- 插槽系统（ui-slots）
  - 定义无 React 依赖的注册表与类型代数，通过 `SlotMap`、`SlotFactoryMap`、`LocaleNamespaceMap`、`ResourceProtocolMap` 等声明式合并扩展。
  - 提供 `register()`、`renderSlot()`、`renderSlotChain()`、`renderFactorySlot()`、`useFactorySlot()` 等 API，支持 single/list/keyed/chain/hoc 多种插槽形态。
  - 注入面（inject）、会话作用域（root/session-maybe/session）、本地工厂插槽（FactoryLocalSlotDef）与选择器 Hook（KeyedSnapshotSelectorHook）构成完整的类型安全装配体系。
- 渲染器（ui-renderer）
  - 负责 React 根挂载、SSR 水合、根错误捕获、文档样式与作用域注入。
  - 通过 `UiRenderer.mount()` 建立应用根并暴露 `useDocumentPortal`、`useDocumentViewport` 等根级能力。
- Web Client 插槽文档
  - 明确插槽所有权、组件输入、扩展 API 与已交付层级；插件通过 `ctx.slots.register()` 贡献 UI，不直接导入其他特性插件的组件。
- Cordis 插件
  - 插件导出 `apply(ctx)`，由 Cordis 加载器调用；三种插件形状（函数、对象、类 Service）。
- 防御性模式
  - 强调注册项持有稳定引用，变化的值经注入到达；局部组件由渲染点传入，避免内联箭头导致重挂载与状态重置。

**章节来源**
- [packages/client/ui-slots/src/client/index.ts:1-800](file://packages/client/ui-slots/src/client/index.ts#L1-L800)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [docs/defensive-patterns/client-components.zh.md:104-133](file://docs/defensive-patterns/client-components.zh.md#L104-L133)

## 架构总览
UI 插件在 Cordis 上下文中注册，插槽系统维护类型安全的注册表与分发逻辑，渲染器负责 React 挂载与上下文注入。Web Client 通过 `ctx.slots.register()` 将 UI 贡献到既定层级，插件之间通过插槽契约协作而非直接组件导入。

```mermaid
sequenceDiagram
participant Loader as "Cordis 加载器"
participant Plugin as "UI 插件 apply(ctx)"
participant Slots as "插槽注册表(ui-slots)"
participant Renderer as "渲染器(ui-renderer)"
participant React as "React 应用"
Loader->>Plugin : 调用 apply(ctx)
Plugin->>Slots : ctx.slots.register() / registerFactory()
Plugin->>Renderer : 可选地提供根级能力
Renderer->>React : mountApp(buildRenderApp(...))
React-->>Slots : renderSlot()/renderSlotChain()/renderFactorySlot()
Slots-->>React : 按 kind/scope/inject/locale 分派组件
```

**图示来源**
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)
- [packages/client/ui-slots/src/client/index.ts:1-800](file://packages/client/ui-slots/src/client/index.ts#L1-L800)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

## 详细组件分析

### 插槽系统（ui-slots）
- 类型与契约
  - `SlotMap`、`SlotFactoryMap`、`LocaleNamespaceMap`、`ResourceProtocolMap` 通过声明式合并扩展，保证键域与字典类型的编译期校验。
  - `SlotKind` 与 `SlotScope` 决定插槽的分发策略与作用域；`SlotEntryDef` 描述 owner、keyProps、hookContext、inject 等。
- 分发与渲染
  - `renderSlot()` 支持 keyed 分发、only 过滤、fallback 与 hookContext。
  - `renderSlotChain()` 支持链式选择器（priority 升序），首个非 null 匹配成为 `matched`，全部为 null 回退至 fallback。
  - `renderFactorySlot()` 与 `useFactorySlot()` 支持“工厂 + 本地插槽”的可复用 UI 装配，每个出现点独立选择本地组件并保持全局普通子贡献。
- 注入与会话作用域
  - `SessionStandardProps`、`SessionMaybeStandardProps`、`GlobalStandardProps` 按作用域注入标准能力；`SessionProviderComponent` 用于显式 Session 作用域区域。
  - `InjectFace` 将 `hooks` 与 `keyedHooks` 转为 `useXxx` 选择器 Hook，业务数据通过 `apply` 闭包访问。
- 工厂与本地插槽
  - `SlotFactoryDef` 声明 scope、props、children、store、inject、locale、slots；`FactoryLocalSlotDef` 声明本地插槽的作用域与 props。
  - 工厂注册选项 `RegisterFactoryOptions` 对 children、store、inject、locale、slots 进行严格检查，防止属性冲突与子插槽不匹配。

```mermaid
classDiagram
class SlotMap {
<<interface>>
}
class SlotFactoryMap {
<<interface>>
}
class LocaleNamespaceMap {
<<interface>>
}
class ResourceProtocolMap {
<<interface>>
}
class SlotEntryDef {
+kind
+scope
+inline?
+owner
+keyProps?
+hookContext?
+inject?
}
class FactoryLocalSlotDef {
+scope
+props?
}
class SlotFactoryDef {
+scope
+props?
+children?
+store?
+inject?
+locale?
+slots?
}
class RegisterFactoryOptions {
+name
+scope
+children?
+store?
+inject?
+locale?
+slots?
}
SlotFactoryDef --> SlotEntryDef : "children 映射"
SlotFactoryDef --> FactoryLocalSlotDef : "slots 声明"
RegisterFactoryOptions --> SlotFactoryDef : "校验"
```

**图示来源**
- [packages/client/ui-slots/src/client/index.ts:25-157](file://packages/client/ui-slots/src/client/index.ts#L25-L157)
- [packages/client/ui-slots/src/client/index.ts:754-794](file://packages/client/ui-slots/src/client/index.ts#L754-L794)

**章节来源**
- [packages/client/ui-slots/src/client/index.ts:1-800](file://packages/client/ui-slots/src/client/index.ts#L1-L800)

### 渲染器（ui-renderer）
- 挂载与水合
  - `mountApp()` 优先尝试 SSR 水合，失败时同步创建根并渲染；未捕获初始渲染错误会阻止挂载。
  - `UiRenderer.mount()` 建立当前挂载资源（样式、错误捕获、文档属性释放），返回卸载回调。
- 根级能力
  - 通过 `ctx.slots.provideRoot()` 注入 `useDocumentPortal` 与 `useDocumentViewport`，供上层组件使用。
- 清理与错误聚合
  - `unmount()` 聚合根卸载与样式释放过程中的异常，抛出 `AggregateError`。

```mermaid
flowchart TD
Start(["开始挂载"]) --> CheckBoot["检测引导 DOM"]
CheckBoot --> |存在| Hydrate["hydrateRoot(...)"]
CheckBoot --> |不存在| CreateRoot["createRoot(...)"]
CreateRoot --> RenderSync["flushSync(render)"]
Hydrate --> Ready["就绪"]
RenderSync --> Ready
Ready --> ProvideRoot["provideRoot(文档能力)"]
ProvideRoot --> End(["完成"])
```

**图示来源**
- [packages/client/ui-renderer/src/client/renderer.ts:18-99](file://packages/client/ui-renderer/src/client/renderer.ts#L18-L99)

**章节来源**
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

### Web Client 插槽约定
- 插槽是 Web Client 的类型化 React 组合系统；`dsh-client-ui-slots` 定义无 React 的注册表与类型代数，`dsh-client-ui-renderer` 绑定可观察源到 Hook、渲染树并内部拥有 React Context。
- 插件通过 `ctx.slots.register()` 贡献 UI，不导入其他特性插件的组件。
- 已交付层级包括 `plugins.bundle.config`、`plugins.bundle.activation`、`conversation.input.activity`、`plugins.add.actions` 等。

**章节来源**
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)

### Cordis 插件与生命周期
- 插件模块导出 `apply(ctx)`，Cordis 加载器调用它并通过 `ctx` 注册所有贡献。
- 三种插件形状：函数、对象（含 `apply`）、类（继承 `Service`）。
- 插件加载失败会抛出错误；无法解析的配置条目通过 Cordis 日志服务报告。

**章节来源**
- [docs/cordis-tutorial/01-first-plugin.md:1-96](file://docs/cordis-tutorial/01-first-plugin.md#L1-L96)

### 防御性模式与本地插槽最佳实践
- 注册项持有对模块作用域组件的稳定引用，变化值经注入到达；局部组件由渲染点传入。
- 避免在渲染调用中传入内联箭头组件，否则每次渲染产生新组件类型，导致重挂载与局部状态重置。
- 工厂定义必须全局唯一；本地插槽仅支持一个选定的 Component；API 本身不创建独立寻址的 Session 作用域。

**章节来源**
- [docs/defensive-patterns/client-components.zh.md:104-133](file://docs/defensive-patterns/client-components.zh.md#L104-L133)
- [.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md:93-106](file://.agents/notes/implemented/architecture/2026-09-10-component-factories-and-local-slots.md#L93-L106)

### 常见 UI 元素示例
- 面板与弹出层
  - 使用 CSS 锚点与视口限制定位，如任务菜单、日期/时间选择器、会话头部气泡遵循嵌套悬停几何；固定定位、z-index、滚动与最大宽高约束见示例样式。
- 菜单与行项
  - 插件目录声明 `plugins.add.actions`，作为安装后 Add 插件菜单中的 `MenuItemButton` 行；所有者需提供 `onDismiss()` 以在启动动作前关闭菜单。
- 设置页插槽
  - 测试夹具展示设置插槽分隔符组合与样式隔离，插槽行包含标签、详情与开关控件，并使用 `aria-label` 提升可访问性。

**章节来源**
- [packages/client/ui-schedule/src/client/PickerPopover.module.css:1-33](file://packages/client/ui-schedule/src/client/PickerPopover.module.css#L1-L33)
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js:1-15](file://apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js#L1-L15)

### 样式定制与主题
- 使用设计令牌（如 `--dsw-*`）与 CSS 变量实现主题化；面板背景、阴影、滚动条拇指颜色等通过变量统一控制。
- 文档样式由渲染器统一管理，插件应通过插槽与样式作用域组织，避免全局污染。

**章节来源**
- [packages/client/ui-schedule/src/client/PickerPopover.module.css:1-33](file://packages/client/ui-schedule/src/client/PickerPopover.module.css#L1-L33)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

### 响应式设计
- 最小视口宽度建议为 390 CSS px；优先调整空间分配或换行，其次考虑文本截断、图标按钮或移入更多菜单。
- 主操作与主状态不得省略；禁止通过全局裁剪、缩小字号或缩小点击目标隐藏冲突。
- 重要信息不可被截断丢失；单行截断适用于导航、可见选择器、按钮、标签等。

**章节来源**
- [.agents/skills/dsh-responsive-ui/SKILL.md:1-26](file://.agents/skills/dsh-responsive-ui/SKILL.md#L1-L26)

### 可访问性考虑
- 为交互控件提供语义化 `aria-label`，确保键盘导航与焦点顺序合理。
- 面板与弹出层需支持外部点击关闭与键盘退出；滚动区域保持可聚焦与可操作。

**章节来源**
- [apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js:1-15](file://apps/web/tests/fixtures/plugins/fixture-settings-slots-custom/client.js#L1-L15)

### 路由集成
- Web Client 的路由与页面组合由宿主与插槽层级共同决定；插件通过插槽贡献内容，不直接耦合具体路由实现。
- 根级能力（如文档门户、视口）由渲染器注入，便于弹窗与浮层正确定位。

**章节来源**
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

### 国际化支持
- 通过 `LocaleNamespaceMap` 声明命名空间与字典键域；组件通过注入的 `t` 翻译函数获取文案。
- 工厂注册可声明 `locale`，使注册位与本地化命名空间对齐。

**章节来源**
- [packages/client/ui-slots/src/client/index.ts:31-99](file://packages/client/ui-slots/src/client/index.ts#L31-L99)

### UI 插件与后端服务通信及数据同步
- 插件通过 `ctx` 访问服务；UI 侧通过注入面（inject）与选择器 Hook（`useXxx`）订阅可观察源，实现响应式数据同步。
- 会话作用域（session/session-maybe/root）决定数据可见性与生命周期；`SessionProviderComponent` 用于显式作用域区域。
- 远程控制器（Remote controller）与服务抽象（如 `ctx.settingsController`、`ctx.sessionController`）由宿主提供，UI 插件通过注入面消费。

**章节来源**
- [packages/client/ui-slots/src/client/index.ts:215-249](file://packages/client/ui-slots/src/client/index.ts#L215-L249)
- [packages/client/ui-slots/src/client/index.ts:537-630](file://packages/client/ui-slots/src/client/index.ts#L537-L630)

## 依赖关系分析
- ui-slots 与 ui-renderer 解耦：前者提供纯类型与注册表，后者负责 React 挂载与上下文注入。
- Web Client 插槽文档约束插件协作方式：通过 `ctx.slots.register()` 贡献 UI，避免跨插件组件导入。
- Cordis 插件作为装配入口，驱动整个 UI 插件生态。

```mermaid
graph LR
Cordis["Cordis 插件"] --> Slots["ui-slots 注册表"]
Slots --> Renderer["ui-renderer 渲染器"]
Renderer --> React["React 应用"]
Docs["slots.md"] --> Slots
Docs --> Renderer
```

**图示来源**
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [packages/client/ui-slots/src/client/index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

**章节来源**
- [docs/subsystems/slots.md:1-11](file://docs/subsystems/slots.md#L1-L11)
- [packages/client/ui-slots/src/client/index.ts:1-120](file://packages/client/ui-slots/src/client/index.ts#L1-L120)
- [packages/client/ui-renderer/src/client/renderer.ts:1-132](file://packages/client/ui-renderer/src/client/renderer.ts#L1-L132)

## 性能考虑
- 避免在渲染路径中创建新的组件类型（如内联箭头组件），以减少不必要的重挂载与状态重置。
- 使用选择器 Hook 精确订阅所需数据，降低无关更新带来的渲染开销。
- 合理使用链式插槽的选择器优先级，减少无效计算与分支。

[本节为通用指导，无需特定文件来源]

## 故障排查指南
- 插件加载失败
  - `apply` 抛错会导致进程退出；无法解析的配置条目通过 Cordis 日志服务报告，注意拼写与路径。
- 渲染错误
  - 渲染器在挂载阶段捕获未捕获错误并阻止挂载；卸载过程可能聚合多个异常。
- 插槽行为异常
  - 检查插槽 kind/scope/inject/locale 声明是否一致；确认 `renderSlot`/`renderSlotChain`/`renderFactorySlot` 的参数与选项。

**章节来源**
- [docs/cordis-tutorial/01-first-plugin.md:79-96](file://docs/cordis-tutorial/01-first-plugin.md#L79-L96)
- [packages/client/ui-renderer/src/client/renderer.ts:34-132](file://packages/client/ui-renderer/src/client/renderer.ts#L34-L132)

## 结论
DeepSeek Harness 的 UI 插件体系以插槽系统为核心，结合 Cordis 插件装配与渲染器的 React 挂载能力，提供了类型安全、可扩展且可维护的前端扩展方案。开发者应遵循插槽契约、防御性模式与响应式/可访问性规范，利用注入面与选择器 Hook 实现与后端服务的通信和数据同步，从而构建高质量、可定制的 UI 插件。

[本节为总结，无需特定文件来源]

## 附录
- 前端规则
  - 前端规则部分当前为空，后续将补充客户端包与应用的具体规范。

**章节来源**
- [docs/core-guidelines/frontend.md:1-6](file://docs/core-guidelines/frontend.md#L1-L6)