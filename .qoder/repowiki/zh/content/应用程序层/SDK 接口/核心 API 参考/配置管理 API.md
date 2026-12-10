# 配置管理 API

<cite>
**本文引用的文件**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [docs/config-catalog.md](file://docs/config-catalog.md)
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
本文件为 DeepSeek Harness SDK 的配置管理 API 提供权威文档，聚焦配置的读取、写入与动态监听能力。围绕以下目标展开：
- 全面介绍 getConfig()、setConfig()、watchConfig() 等关键接口的职责、输入输出与使用场景
- 说明配置的层级结构与优先级（全局/用户/项目）
- 解释配置验证机制（类型检查、默认值处理、迁移策略）
- 文档化动态更新能力（热重载、实时监听）
- 规范配置文件格式（YAML、JSON、环境变量）
- 给出安全最佳实践（敏感信息加密、权限控制、审计日志）
- 提供多场景的完整示例路径与调用序列

## 项目结构
配置管理涉及多个子系统：
- settings 包：暴露插件配置的投影、修订版编辑与变更应用
- app-boot：解析并加载配置层（包含 .env 与环境变量合并、补丁层组合、快照回放）
- hmr：对配置文件进行文件系统监听与热重载协调
- settings-controller：对外暴露设置控制器服务（远程/进程内均可访问）
- desktop settings-file：桌面端持久化存储实现
- config-catalog：生成式插件配置清单（声明式字段、JSDoc、引用类型）

```mermaid
graph TB
subgraph "运行时"
A["settings 索引<br/>packages/settings/settings/src/index.ts"]
B["app-boot 入口<br/>packages/boot/app-boot/src/index.ts"]
C["HMR 监听<br/>packages/boot/hmr/src/watch-config.ts"]
D["HMR 协调器<br/>packages/boot/hmr/src/index.ts"]
E["SettingsController<br/>packages/api/settings-controller/src/index.ts"]
F["桌面设置文件<br/>apps/desktop/src/settings-file.ts"]
G["插件配置清单<br/>docs/config-catalog.md"]
end
B --> A
B --> C
C --> D
A --> E
E --> F
A --> G
```

**图表来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [docs/config-catalog.md](file://docs/config-catalog.md)

**章节来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [docs/config-catalog.md](file://docs/config-catalog.md)

## 核心组件
- 配置投影与修订版编辑（settings）
  - 提供按命名空间（ns）划分的配置段，支持 get/update/mutate 等操作，并通过 revision 保证并发安全
- 配置加载与组合（app-boot）
  - 解析基础 YAML/JSON 配置，应用补丁层（profile patches），合并 .env 与环境变量，支持快照回放
- 配置监听与热重载（hmr）
  - watchConfig 监听配置文件变化，触发刷新回调；协调器确保同一文件仅注册一次监听
- 设置控制器（settings-controller）
  - 作为可注入服务，对外暴露统一的设置读写接口，供 UI 或远端调用
- 桌面持久化（desktop settings-file）
  - 将设置序列化到本地文件，封装错误类型与读写语义
- 插件配置清单（config-catalog）
  - 自动生成每个插件的 Config 声明与 JSDoc，用于校验与文档展示

**章节来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [docs/config-catalog.md](file://docs/config-catalog.md)

## 架构总览
下图展示了从“配置源”到“运行时消费”的端到端流程，包括环境变量、YAML/JSON 配置、补丁层、监听与热重载、以及设置控制器对外暴露的能力。

```mermaid
sequenceDiagram
participant U as "调用方"
participant S as "settings 索引"
participant BC as "app-boot 配置加载"
participant H as "HMR 监听"
participant SC as "SettingsController"
participant DF as "桌面设置文件"
U->>S : "getConfig(ns)"
S-->>U : "当前配置快照"
U->>S : "setConfig(ns, patch, revision?)"
S->>SC : "提交变更(含revision)"
SC->>DF : "持久化/合并"
DF-->>SC : "结果"
SC-->>S : "成功/冲突"
S-->>U : "返回新revision/错误"
BC->>BC : "解析YAML/JSON + 补丁层"
BC->>H : "watchConfig(file, refresh)"
H-->>BC : "文件变更 -> 触发refresh()"
BC->>S : "应用新的补丁/配置"
S-->>U : "事件通知/订阅者收到新值"
```

**图表来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)

## 详细组件分析

### 配置读取与写入：getConfig() / setConfig()
- 读取
  - 通过 settings 索引提供的 getConfig(ns) 获取指定命名空间的当前配置快照
  - 适合在组件初始化、表单渲染、服务启动时读取
- 写入
  - setConfig(ns, patch, revision?) 提交局部变更
  - 若传入 revision，服务端会进行乐观锁校验；冲突时抛出异常，提示“自读取后已变更”
  - 未传 revision 时，以最后一次写入为准（注意并发风险）

```mermaid
flowchart TD
Start(["开始"]) --> Read["读取配置 getConfig(ns)"]
Read --> Patch{"需要修改?"}
Patch -- "否" --> End(["结束"])
Patch -- "是" --> Rev{"是否带 revision?"}
Rev -- "是" --> TryUpdate["setConfig(ns, patch, revision)"]
Rev -- "否" --> Update["setConfig(ns, patch)"]
TryUpdate --> Conflict{"是否冲突?"}
Conflict -- "是" --> HandleConflict["捕获异常并重试/提示用户"]
Conflict -- "否" --> Persist["持久化/合并"]
Update --> Persist
Persist --> Done(["完成"])
HandleConflict --> Read
```

**章节来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)

### 配置监听与热重载：watchConfig()
- 监听
  - 通过 HMR 模块的 watchConfig(file, refresh) 监听配置文件变化
  - 同一文件重复注册会被拒绝（避免重复监听）
- 热重载
  - 当配置文件发生变化时，触发 refresh() 回调
  - app-boot 内部在刷新中重新组合补丁层并应用，随后发出配置重载事件

```mermaid
sequenceDiagram
participant App as "应用"
participant HMR as "HMR 协调器"
participant W as "watchConfig"
participant Boot as "app-boot"
App->>HMR : "watchConfig(file, refresh)"
HMR->>W : "注册监听"
W-->>HMR : "监听就绪"
Note over W : "文件变更"
W->>HMR : "回调 refresh()"
HMR->>Boot : "触发重新组合/应用补丁"
Boot-->>App : "emit('app-boot/config-reload')"
```

**图表来源**
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)

**章节来源**
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)

### 配置层级与优先级
- 环境变量层
  - 支持 .env 文件与环境变量合并，遵循“进程环境 > 项目 .env > 用户 .env”的优先级
  - 某些名称被限制为仅可由父进程环境设置（如 PATH、NODE_OPTIONS 等），防止不安全覆盖
- 配置文件层
  - 支持 YAML/JSON 的基础配置，配合补丁层（profile patches）进行叠加
  - 补丁层顺序决定最终生效值（后者覆盖前者）
- 用户/项目/全局
  - 项目层：工作目录下的 .env 与 cordis.yml/cordis.snapshot.yml
  - 用户层：Harness home 下的 .env 与用户补丁
  - 全局层：进程环境与系统级环境变量

```mermaid
flowchart TD
Env["进程环境"] --> Merge["合并规则"]
Proj[".env(项目)"] --> Merge
User[".env(用户)"] --> Merge
Base["YAML/JSON 基础配置"] --> Patches["补丁层(ordered)"]
Patches --> Final["最终配置"]
Merge --> Base
```

**章节来源**
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)

### 配置验证与迁移
- 类型检查
  - 插件配置通过声明式 Config 类型与 schema 校验，不合法字段或值会在加载阶段报错
- 默认值处理
  - 缺失字段由 schema 或插件默认值补齐
- 迁移策略
  - 快照回放模式（replay）下，配置基名替换为 snapshot 版本，便于回滚与对比
  - 补丁层与 include 的组合算法保证向后兼容，新增字段不影响旧配置

**章节来源**
- [docs/config-catalog.md](file://docs/config-catalog.md)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)

### 配置文件格式规范
- YAML/JSON
  - 基础配置采用 YAML 或 JSON 数组形式，描述 entry 列表与 include/group 等内置节点
  - 补丁层为 YAML 数组，支持 !!js 表达式（在加载时求值）
- 环境变量
  - .env 文件键值对，遵循标准 dotenv 语法
  - 受保护的环境变量名不允许在 .env 中设置（仅允许父进程环境）

**章节来源**
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)

### 安全最佳实践
- 敏感信息
  - 避免在仓库中提交 .env；优先使用用户层 Harness home 的 .env
  - 对密钥类环境变量进行掩码处理（CI 流水线示例）
- 权限控制
  - 通过 SettingsController 统一读写，结合命名空间隔离不同模块的配置
  - 使用 revision 进行乐观锁，避免并发覆盖
- 审计日志
  - 配置变更应记录操作者、时间戳与 diff（可在上层封装）
  - 失败与冲突需上报诊断信息，便于追踪

[本节为通用指导，不直接分析具体文件]

## 依赖关系分析
- settings 索引依赖 SettingsController 进行持久化与合并
- app-boot 负责解析与组合配置，并在变更时触发 HMR 刷新
- HMR 协调器统一管理 watchConfig 的生命周期
- 桌面设置文件提供底层 IO 抽象

```mermaid
graph LR
S["settings 索引"] --> SC["SettingsController"]
SC --> DF["桌面设置文件"]
AB["app-boot"] --> HMRC["HMR 协调器"]
HMRC --> WC["watchConfig"]
AB --> S
```

**图表来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)

**章节来源**
- [packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- [apps/desktop/src/settings-file.ts](file://apps/desktop/src/settings-file.ts)
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)

## 性能考虑
- 批量更新
  - 尽量合并多次 setConfig 调用，减少持久化与重组开销
- 监听粒度
  - watchConfig 针对具体文件，避免全量扫描
- 快照与回放
  - replay 模式下使用 snapshot 文件，降低误写风险
- 并发控制
  - 使用 revision 进行乐观锁，避免无效重试

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误
  - 环境变量名被拒绝：检查是否为受保护名称（如 PATH、NODE_OPTIONS 等）
  - 配置冲突：setConfig 携带 revision 但已被其他写入覆盖，需重新读取后重试
  - 重复监听：同一文件重复调用 watchConfig 会抛错，确保只注册一次
- 定位方法
  - 查看 app-boot 的诊断输出（加载/解析/应用阶段的警告与错误）
  - 检查 HMR 监听是否成功注册与回调是否触发
  - 确认 SettingsController 的持久化路径与权限

**章节来源**
- [packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- [packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
- [packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)

## 结论
DeepSeek Harness SDK 的配置管理以“声明式 + 补丁层 + 环境变量”为核心，结合 settings 索引与 SettingsController 提供一致的读写体验；HMR 监听与 app-boot 的组合逻辑实现了安全的动态热重载。通过严格的类型校验、revision 乐观锁与环境变量白名单，系统在易用性与安全性之间取得平衡。建议在生产环境中遵循本文的安全最佳实践，并结合审计日志完善变更追踪。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 典型使用模式与示例路径
- 读取配置
  - 参考：[packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
- 写入配置（带 revision）
  - 参考：[packages/settings/settings/src/index.ts](file://packages/settings/settings/src/index.ts)
  - 参考：[packages/api/settings-controller/src/index.ts](file://packages/api/settings-controller/src/index.ts)
- 监听配置文件并热重载
  - 参考：[packages/boot/hmr/src/watch-config.ts](file://packages/boot/hmr/src/watch-config.ts)
  - 参考：[packages/boot/hmr/src/index.ts](file://packages/boot/hmr/src/index.ts)
  - 参考：[packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- 环境变量与补丁层组合
  - 参考：[packages/boot/app-boot/src/index.ts](file://packages/boot/app-boot/src/index.ts)
- 插件配置清单（字段与默认值）
  - 参考：[docs/config-catalog.md](file://docs/config-catalog.md)