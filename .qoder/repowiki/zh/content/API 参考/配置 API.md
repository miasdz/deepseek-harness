# 配置 API

<cite>
**本文引用的文件**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/settings/settings/src/types.ts](file://packages/settings/settings/src/types.ts)
- [packages/settings/settings/src/schema.ts](file://packages/settings/settings/src/schema.ts)
- [docs/config-catalog.md](file://docs/config-catalog.md)
- [apps/cli/config/examples/ptc.yml](file://apps/cli/config/examples/ptc.yml)
- [apps/cli/config/examples/team-mode.yml](file://apps/cli/config/examples/team-mode.yml)
- [LEARNING-PATH.md](file://LEARNING-PATH.md)
- [apps/desktop/README.zh.md](file://apps/desktop/README.zh.md)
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
10. [附录](#附录)

## 简介
本文件为 DeepSeek Harness 配置系统的 API 文档，聚焦 Profile 配置结构、环境变量映射、动态配置更新机制、配置文件格式、验证规则与默认值管理。文档同时说明配置读取、写入与监听方式，解释配置优先级、继承关系与热重载能力，并给出安全配置、敏感信息处理以及配置迁移的实践建议。

## 项目结构
配置系统由“插件声明的配置类型”“运行时 Schema 投影”“用户设置服务”三部分组成：
- 插件通过 JSDoc 声明其 `Config` 类型，并由生成器产出可部署的配置目录（配置目录即“部署轴”参考）。
- 运行时将插件的 Schema 投影为可编辑表单，区分“基础层（继承）”“用户层（覆盖）”，并对标记为“机密”的字段进行脱敏。
- 用户设置服务提供描述、路径级变更、替换与合并等写操作，并通过事件通知前端或远程调用方。

```mermaid
graph TB
A["插件声明<br/>JSDoc Config"] --> B["Schema 投影<br/>volatileForm / projectForm"]
B --> C["SettingsForms 服务<br/>describe/update/mutate/replace"]
C --> D["Cordis Loader 配置编辑器<br/>entry.edit()"]
D --> E["YAML settings.yaml<br/>用户层持久化"]
C --> F["事件: settings/document-updated"]
G["Profile patches / cordis.yml"] --> H["inherited 基础层"]
I["环境变量 / 凭据"] --> H
H --> C
```

**图示来源**
- [packages/settings/settings/src/index.ts:222-433](file://packages/settings/settings/src/index.ts#L222-L433)
- [packages/settings/settings/src/schema.ts:1-80](file://packages/settings/settings/src/schema.ts#L1-L80)
- [docs/config-catalog.md:1-10](file://docs/config-catalog.md#L1-L10)

**章节来源**
- [docs/config-catalog.md:1-10](file://docs/config-catalog.md#L1-L10)
- [packages/settings/settings/src/index.ts:222-433](file://packages/settings/settings/src/index.ts#L222-L433)
- [packages/settings/settings/src/schema.ts:1-80](file://packages/settings/settings/src/schema.ts#L1-L80)

## 核心组件
- SettingsForms：暴露 describe、update、replace、mutate 等方法，负责从 Cordis Loader 中读取当前 entry 的原始配置、基础层与用户层，生成带修订号的视图，并在写回时做 JSON 形状校验、路径合法性校验与冲突检测。
- Schema 工具：plainConfig、volatileForm、projectForm、isVolatilePath 等函数用于剥离运行时引用、筛选可编辑字段、投影表单视图和校验路径。
- 类型定义：SettingsNamespaceView、SettingsSecretView、SettingsDescribeValue 等定义了跨进程/跨边界的安全视图。

关键职责
- 只读侧：describe 返回每个插件 entry 的 schema、value、base、user、secrets 与 revision。
- 写入侧：update/replace/mutate 在 edit 回调内完成“当前快照 → 变更 → 校验 → 合并 → 写回”的原子流程，并通过 expectedRevision 防止并发覆盖。
- 热更新：当 Loader 触发 app-boot/config-reload 或 entry 变化时，自动重新 describe 并广播 document-updated 事件。

**章节来源**
- [packages/settings/settings/src/index.ts:19-64](file://packages/settings/settings/src/index.ts#L19-L64)
- [packages/settings/settings/src/index.ts:222-433](file://packages/settings/settings/src/index.ts#L222-L433)
- [packages/settings/settings/src/schema.ts:1-80](file://packages/settings/settings/src/schema.ts#L1-L80)
- [packages/settings/settings/src/types.ts:1-78](file://packages/settings/settings/src/types.ts#L1-L78)

## 架构总览
配置系统围绕“插件声明 → Schema 投影 → 用户设置服务 → Loader 配置编辑器 → YAML 持久化”的链路工作。Profile 与 bundle 的组合结果构成 inherited 基础层；settings.yaml 的用户层覆盖基础层；环境变量与凭据在更上游参与解析，但不直接出现在用户层。

```mermaid
sequenceDiagram
participant UI as "配置界面/远程调用"
participant S as "SettingsForms"
participant L as "Loader 配置编辑器"
participant P as "Profile 组合"
participant Y as "settings.yaml"
UI->>S : describe()
S->>L : configuration()
L-->>S : {entry, inherited, override}
S->>S : plainConfig / volatileForm / projectForm
S-->>UI : {schema, value, base, user, secrets, revision}
UI->>S : update(ns, patch, expectedRevision)
S->>L : edit(entry, callback)
L->>P : 读取当前 entry 原始配置
S->>S : cloneJsonShaped + validatePaths
S->>L : 写回 mergeLayers(strip(raw), next)
L->>Y : 持久化用户层
S-->>UI : 触发 settings/document-updated
```

**图示来源**
- [packages/settings/settings/src/index.ts:298-424](file://packages/settings/settings/src/index.ts#L298-L424)
- [packages/settings/settings/src/schema.ts:10-79](file://packages/settings/settings/src/schema.ts#L10-L79)

## 详细组件分析

### Profile 配置结构与配置文件格式
- 插件配置以 TypeScript 接口形式声明，并通过生成器粘贴到配置目录中，作为部署轴参考。
- Profile 补丁使用 YAML 列表项，每项包含 id 与可选 config 子树，示例见 ptc.yml 与 team-mode.yml。
- 可通过 `dsh --profile <name> --dump-config` 查看最终组合结果，理解 profile/bundle/patch 的优先级关系。

```mermaid
flowchart TD
Start(["开始"]) --> Read["读取 cordis.yml / profile patches"]
Read --> Merge["合并 bundle 与 patch 层"]
Merge --> Resolve["解析 ${env:...} 与凭据"]
Resolve --> Inherited["得到 inherited 基础层"]
Inherited --> UserLayer["叠加 settings.yaml 用户层"]
UserLayer --> Effective["得到 effective 配置"]
Effective --> End(["结束"])
```

**图示来源**
- [docs/config-catalog.md:1-10](file://docs/config-catalog.md#L1-L10)
- [apps/cli/config/examples/ptc.yml:1-6](file://apps/cli/config/examples/ptc.yml#L1-L6)
- [apps/cli/config/examples/team-mode.yml:1-4](file://apps/cli/config/examples/team-mode.yml#L1-L4)
- [LEARNING-PATH.md:94-102](file://LEARNING-PATH.md#L94-L102)

**章节来源**
- [docs/config-catalog.md:1-10](file://docs/config-catalog.md#L1-L10)
- [apps/cli/config/examples/ptc.yml:1-6](file://apps/cli/config/examples/ptc.yml#L1-L6)
- [apps/cli/config/examples/team-mode.yml:1-4](file://apps/cli/config/examples/team-mode.yml#L1-L4)
- [LEARNING-PATH.md:94-102](file://LEARNING-PATH.md#L94-L102)

### 环境变量映射与安全配置
- 环境变量与凭据在更上游参与解析，不直接出现在 settings.yaml 用户层；API 键等敏感值通过凭据服务写入 `.env` 派生变量，避免明文落盘。
- 桌面端在首次启动前会探测登录 shell 的环境，并将非保留变量注入 Host 环境，供后续 profile 与终端使用。

实践要点
- 不要将密钥放入 settings.yaml；使用凭据服务与 apiKeyEnv 派生机制。
- 对需要随环境变化的值，优先使用环境变量或凭据，而非硬编码。

**章节来源**
- [apps/desktop/README.zh.md:188-190](file://apps/desktop/README.zh.md#L188-L190)

### 动态配置更新机制与热重载
- SettingsForms 在构造时订阅 app-boot/config-reload 事件，并在 Loader 就绪后导入旧版 settings.yaml 片段。
- describe 计算 revision，并在 entry 变化时广播 settings/document-updated 事件，客户端据此刷新 schema、value 与 revision。
- 写操作通过 Loader 的 edit 回调完成，保证“读当前快照 → 校验 → 合并 → 写回”的原子性。

```mermaid
flowchart TD
A["app-boot/config-reload 或 entry 变化"] --> B["invalidate() 调度 describe()"]
B --> C{"fiber 仍活跃?"}
C --> |是| D["describe() 计算 revision"]
D --> E["emit('settings/document-updated')"]
C --> |否| F["跳过刷新"]
```

**图示来源**
- [packages/settings/settings/src/index.ts:222-287](file://packages/settings/settings/src/index.ts#L222-L287)
- [packages/settings/settings/src/index.ts:298-341](file://packages/settings/settings/src/index.ts#L298-L341)

**章节来源**
- [packages/settings/settings/src/index.ts:222-287](file://packages/settings/settings/src/index.ts#L222-L287)
- [packages/settings/settings/src/index.ts:298-341](file://packages/settings/settings/src/index.ts#L298-L341)

### 配置读取、写入与监听示例（代码路径）
- 读取描述：调用 describe(options?)，传入 redactSecrets=true 以获取脱敏视图。
- 路径级写入：调用 mutate(ns, ops[], expectedRevision)，ops 支持 set/unset。
- 全量替换：调用 replace(ns, section, expectedRevision)。
- 增量合并：调用 update(ns, patch, expectedRevision)。
- 监听变更：订阅 settings/document-updated(ns, revision) 事件。

请参见以下源码位置了解具体实现细节与参数约定：
- [packages/settings/settings/src/index.ts:298-424](file://packages/settings/settings/src/index.ts#L298-L424)
- [packages/settings/settings/src/types.ts:1-78](file://packages/settings/settings/src/types.ts#L1-L78)

**章节来源**
- [packages/settings/settings/src/index.ts:298-424](file://packages/settings/settings/src/index.ts#L298-L424)
- [packages/settings/settings/src/types.ts:1-78](file://packages/settings/settings/src/types.ts#L1-L78)

### 验证规则与默认值管理
- 写入前执行 JSON 形状克隆与校验，拒绝循环引用、非有限数字、非普通对象等非法输入。
- 仅允许修改被标记为“volatile”的路径；非 volatile 字段不可通过表单写入。
- 基础层（inherited）与用户层（override）分离，base 展示继承后的默认值与组合结果，user 展示用户覆盖部分。
- 对 role('secret') 的字段，默认值与 required 元数据会被移除，并在输出中脱敏。

```mermaid
flowchart TD
S(["write(ns, change, expected)"]) --> V["cloneJsonShaped(patch)"]
V --> W["edit(entry, callback)"]
W --> X["projectForm(form, raw/base)"]
X --> Y["validatePaths(next, form)"]
Y --> Z["strip(raw, form) 剔除 volatile 字段"]
Z --> M["mergeLayers(stripedRaw, next)"]
M --> R["写回 Loader 并持久化"]
R --> E["describe() 刷新视图"]
```

**图示来源**
- [packages/settings/settings/src/index.ts:378-424](file://packages/settings/settings/src/index.ts#L378-L424)
- [packages/settings/settings/src/schema.ts:10-79](file://packages/settings/settings/src/schema.ts#L10-L79)

**章节来源**
- [packages/settings/settings/src/index.ts:123-185](file://packages/settings/settings/src/index.ts#L123-L185)
- [packages/settings/settings/src/index.ts:378-424](file://packages/settings/settings/src/index.ts#L378-L424)
- [packages/settings/settings/src/schema.ts:10-79](file://packages/settings/settings/src/schema.ts#L10-L79)

### 配置优先级、继承关系与热重载
- 优先级：环境变量/凭据 → Profile 组合（bundle + patch）→ settings.yaml 用户层。
- 继承：inherited 表示基础层（不含 profile 覆盖），user 表示用户层覆盖，effective 为二者合并结果。
- 热重载：config-reload 或 entry 变化触发 describe 刷新，并通过事件通知消费者。

**章节来源**
- [packages/settings/settings/src/index.ts:208-220](file://packages/settings/settings/src/index.ts#L208-L220)
- [packages/settings/settings/src/index.ts:298-341](file://packages/settings/settings/src/index.ts#L298-L341)

### 安全配置与敏感信息处理
- 所有 wire 读取必须开启 redactSecrets，确保 role('secret') 字段不出现在远端视图。
- 删除或更新凭据时，应通过凭据服务写入派生环境变量，而不是把密钥写入 settings.yaml。
- 模型页面对 provider 的增删改走 settings.mutate 最小路径操作，避免发送未收到的密钥。

**章节来源**
- [packages/settings/settings/src/index.ts:33-36](file://packages/settings/settings/src/index.ts#L33-L36)
- [packages/settings/settings/src/index.ts:302-341](file://packages/settings/settings/src/index.ts#L302-L341)

### 配置迁移指南
- 旧版 settings.yaml 会在首次加载时尝试迁移至新的条目命名空间，失败则记录警告并保留原文件。
- 迁移完成后，旧文件重命名为 .imported，避免重复导入。

**章节来源**
- [packages/settings/settings/src/index.ts:238-258](file://packages/settings/settings/src/index.ts#L238-L258)

## 依赖关系分析
- SettingsForms 依赖 Cordis 的 Context、Fiber、resolveConfig、loader 等能力，以及 schemastery 的 Schema 序列化。
- Schema 工具依赖 cosmokit 的 isVolatile 判断与 schemastery 的 Schema 遍历。
- 类型定义导出给 Remote 与 UI 消费，确保跨边界一致性与安全性。

```mermaid
classDiagram
class SettingsForms {
+writable
+documentPath
+prepareDocument()
+describe(options)
+update(ns, patch, expectedRevision)
+replace(ns, section, expectedRevision)
+mutate(ns, ops, expectedRevision)
}
class SchemaTools {
+plainConfig(value)
+volatileForm(schema)
+projectForm(schema, value)
+isVolatilePath(schema, path)
}
class Types {
+SettingsNamespaceView
+SettingsSecretView
+SettingsDescribeValue
}
SettingsForms --> SchemaTools : "使用"
SettingsForms --> Types : "导出"
```

**图示来源**
- [packages/settings/settings/src/index.ts:222-433](file://packages/settings/settings/src/index.ts#L222-L433)
- [packages/settings/settings/src/schema.ts:1-80](file://packages/settings/settings/src/schema.ts#L1-L80)
- [packages/settings/settings/src/types.ts:1-78](file://packages/settings/settings/src/types.ts#L1-L78)

**章节来源**
- [packages/settings/settings/src/index.ts:222-433](file://packages/settings/settings/src/index.ts#L222-L433)
- [packages/settings/settings/src/schema.ts:1-80](file://packages/settings/settings/src/schema.ts#L1-L80)
- [packages/settings/settings/src/types.ts:1-78](file://packages/settings/settings/src/types.ts#L1-L78)

## 性能与并发特性
- describe 使用微任务队列防抖，避免频繁刷新；仅在 fiber 处于 ACTIVE 状态时生效。
- write 路径在 edit 回调内完成快照、校验与合并，减少外部竞争窗口。
- 并发写通过 expectedRevision 保护，冲突时抛出 SettingsConflictError，避免静默覆盖。

**章节来源**
- [packages/settings/settings/src/index.ts:279-287](file://packages/settings/settings/src/index.ts#L279-L287)
- [packages/settings/settings/src/index.ts:378-424](file://packages/settings/settings/src/index.ts#L378-L424)

## 故障排查指南
常见问题与定位方法
- 写入冲突：检查 describe 返回的 revision 是否与提交时的 expectedRevision 一致；不一致将抛出 SettingsConflictError。
- 非 volatile 字段写入失败：确认目标字段是否位于 volatile 节点之下；否则将被拒绝。
- 非法输入：确保 patch 为纯 JSON 形状对象，不包含循环引用或非有限数字。
- 旧版 settings.yaml 迁移失败：查看日志中的警告，确认段名与目标命名空间映射是否正确。

**章节来源**
- [packages/settings/settings/src/index.ts:44-64](file://packages/settings/settings/src/index.ts#L44-L64)
- [packages/settings/settings/src/index.ts:388-410](file://packages/settings/settings/src/index.ts#L388-L410)
- [packages/settings/settings/src/index.ts:238-258](file://packages/settings/settings/src/index.ts#L238-L258)

## 结论
DeepSeek Harness 的配置系统以插件声明为根，结合 Schema 投影与用户设置服务，实现了安全的读写、严格的校验与可靠的热重载。通过环境变量与凭据分离、revision 冲突保护与路径级变更，系统在易用性与安全性之间取得平衡。遵循本文档的优先级、继承与迁移建议，可在生产环境中稳定地管理 Profile 配置。

## 附录
- 配置目录生成与校验：运行生成脚本并执行校验任务，确保声明与运行时 Schema 一致。
- 示例 Profile：参考 apps/cli/config/examples 下的 ptc.yml 与 team-mode.yml，理解 patch 语法与优先级。
- 学习路径：通过 LEARNING-PATH.md 中的练习，掌握 profile/bundle/patch 的组合与 dump-config 的使用。

**章节来源**
- [docs/config-catalog.md:1-10](file://docs/config-catalog.md#L1-L10)
- [apps/cli/config/examples/ptc.yml:1-6](file://apps/cli/config/examples/ptc.yml#L1-L6)
- [apps/cli/config/examples/team-mode.yml:1-4](file://apps/cli/config/examples/team-mode.yml#L1-L4)
- [LEARNING-PATH.md:94-102](file://LEARNING-PATH.md#L94-L102)