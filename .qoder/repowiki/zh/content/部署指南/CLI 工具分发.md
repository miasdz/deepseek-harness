# CLI 工具分发

<cite>
**本文引用的文件**   
- [apps/cli/package.json](file://apps/cli/package.json)
- [package.json](file://package.json)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [scripts/build.ts](file://scripts/build.ts)
- [apps/cli/tsdown.config.ts](file://apps/cli/tsdown.config.ts)
- [scripts/release/pack.ts](file://scripts/release/pack.ts)
- [scripts/release/publish.ts](file://scripts/release/publish.ts)
- [scripts/release/bump.ts](file://scripts/release/bump.ts)
- [scripts/release/families.ts](file://scripts/release/families.ts)
- [scripts/release/tarball.ts](file://scripts/release/tarball.ts)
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
本文件面向 DeepSeek Harness CLI 工具的 npm 包发布与分发，覆盖版本管理、预发布策略、可执行文件打包、安装脚本生成、路径与环境检测、插件包发布与管理、以及自托管 npm 仓库与私有包方案。文档以仓库内真实实现为依据，提供流程化说明与可视化图示，帮助读者理解从构建到发布的完整链路。

## 项目结构
CLI 包位于 apps/cli，其 package.json 声明了二进制入口、发布配置、依赖与工作区引用；根 package.json 定义了工作区、脚本与 Node 引擎约束；CI 流水线负责静态检查、构建产物缓存与上传；发布脚本集中在 scripts/release，负责版本提升、打包与发布。

```mermaid
graph TB
A["根工作区<br/>package.json"] --> B["CLI 包<br/>apps/cli/package.json"]
A --> C["构建编排<br/>scripts/build.ts"]
A --> D["发布脚本<br/>scripts/release/*"]
E["CI 流水线<br/>.github/workflows/ci.yml"] --> C
E --> D
B --> F["tsdown 打包<br/>apps/cli/tsdown.config.ts"]
```

**图表来源**
- [package.json:1-349](file://package.json#L1-L349)
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)
- [apps/cli/tsdown.config.ts:1-17](file://apps/cli/tsdown.config.ts#L1-L17)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

## 核心组件
- CLI 包元数据与入口：定义包名、版本、bin 入口、files 白名单、exports 导出、engines 约束与 prepack/postpack 钩子。
- 构建编排：统一触发原生系统模块、库编译、Web 构建与聚合类型检查，并记录客户端构建环境。
- 发布家族与顺序：抽象 ReleaseFamily，按依赖与 peer 边计算发布顺序，校验版本基线与载荷。
- 打包与发布：串行或并行 pnpm pack，校验 tarball 内容与清单，按顺序发布并处理幂等与重试。
- 版本提升：dsh 家族共享版本，vendor 家族独立版本，支持显式版本与预发布标识。

**章节来源**
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)
- [scripts/release/pack.ts:1-124](file://scripts/release/pack.ts#L1-L124)
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)
- [scripts/release/bump.ts:1-449](file://scripts/release/bump.ts#L1-L449)

## 架构总览
下图展示从源码到 npm 分发的关键阶段：构建、打包、校验、发布。

```mermaid
flowchart TD
Start(["开始"]) --> Build["构建与类型检查<br/>scripts/build.ts"]
Build --> Pack["打包为 tarball<br/>scripts/release/pack.ts"]
Pack --> Validate["校验 tarball 与清单<br/>scripts/release/tarball.ts"]
Validate --> Publish["发布到 npm 仓库<br/>scripts/release/publish.ts"]
Publish --> End(["结束"])
```

**图表来源**
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)
- [scripts/release/pack.ts:1-124](file://scripts/release/pack.ts#L1-L124)
- [scripts/release/tarball.ts:1-64](file://scripts/release/tarball.ts#L1-L64)
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)

## 详细组件分析

### CLI 包元数据与安装脚本
- 包名与访问级别：@deepseek-ai/dsh，public 访问。
- 二进制入口：bin.dsh 指向 lib/bin.js，由 tsdown 产出。
- 发布文件：lib/*.js、*.map、types/*.d.ts、docs、src。
- 导出：profile-boot 与 lib/* 的运行时与类型导出。
- 引擎约束：Node ^24.22.3 || >=26.13.1。
- 预发布钩子：prepack/postpack 调用文档暂存脚本。

```mermaid
classDiagram
class PackageJson {
+name : "@deepseek-ai/dsh"
+version : "0.2.3-alpha.3"
+publishConfig.access : "public"
+bin.dsh : "lib/bin.js"
+files : ["lib/*.js", "lib/*.js.map", "lib/types/*.d.ts", "docs", "src"]
+exports["./profile-boot"]
+engines.node : "^24.22.3 || >=26.13.1"
+scripts.prepack
+scripts.postpack
}
```

**图表来源**
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)

**章节来源**
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)

### 构建与产物
- 构建范围：complete/artifacts/check/typecheck，分别对应全量构建、仅产物、仅聚合检查、仅类型检查。
- 步骤图：原生系统模块 -> 库编译 -> Web 构建 -> 聚合检查（host/client）。
- 客户端构建环境：写入 .dsh-build 记录，供后续发布验证。
- tsdown 配置：ESM、Node 平台、es2024 目标、输出 lib，不生成 dts。

```mermaid
flowchart TD
S(["输入参数"]) --> P["解析参数 scope/profile/serial"]
P --> G["生成 Gate 图"]
G --> N["pnpm run build:native-system"]
N --> L["编译库host/src"]
L --> W["构建 Web 产物"]
W --> H["Host/Client 聚合检查"]
H --> R["写入客户端构建记录"]
```

**图表来源**
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)
- [apps/cli/tsdown.config.ts:1-17](file://apps/cli/tsdown.config.ts#L1-L17)

**章节来源**
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)
- [apps/cli/tsdown.config.ts:1-17](file://apps/cli/tsdown.config.ts#L1-L17)

### 版本管理与预发布策略
- dsh 家族：所有成员共享同一版本号，tag 前缀 dsh-v，dist-tag 根据预发布通道选择 alpha/canary/next。
- vendor 家族：每个包独立版本，tag 前缀 vendor-，通过 last tagged version 决定基准。
- 版本提升：支持 major/minor/patch 或显式 x.y.z(-prerelease)，更新 manifest 与 lockfile，提交但不打 tag。
- 预发布：dsh 在 distTagForVersion 中识别 alpha/canary 通道；vendor 支持 --prerelease  rehearsal 发布。

```mermaid
flowchart TD
VStart(["版本提升入口"]) --> Family{"家族类型"}
Family --> |dsh| Shared["计算共享版本<br/>major/minor/patch/x.y.z(-prerelease)"]
Family --> |vendor| PerPkg["逐包计算下一版本<br/>基于上次标签与 prerelease"]
Shared --> Plan["计划重写 manifests"]
PerPkg --> Plan
Plan --> Commit["提交变更不含 tag"]
Commit --> TagHint["提示人工打 tag 并推送"]
```

**图表来源**
- [scripts/release/bump.ts:1-449](file://scripts/release/bump.ts#L1-L449)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)

**章节来源**
- [scripts/release/bump.ts:1-449](file://scripts/release/bump.ts#L1-L449)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)

### 可执行文件打包与多架构支持
- CLI 二进制：bin.dsh -> lib/bin.js，由 tsdown 产出 ESM 产物。
- 原生系统模块：构建流程包含 native/system 的 Node-API 扩展，CI 中按需重建以确保跨 runner 加载。
- 桌面端打包：根脚本暴露 desktop 打包命令，支持 macos arm64/x64、win x64、linux x64 等多架构。
- 嵌入与运行：测试用例演示嵌入式运行器通过 launch.executable 路径启动打包后的运行时。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant CI as "CI 流水线"
participant Build as "构建脚本"
participant Pack as "打包脚本"
participant Registry as "npm 仓库"
Dev->>CI : 触发构建与发布
CI->>Build : 执行构建与类型检查
Build-->>CI : 产出 lib/bin.js 与 Web 资源
CI->>Pack : 生成 tarball 并校验
Pack-->>Registry : 按顺序发布
Registry-->>Dev : 可用安装包
```

**图表来源**
- [apps/cli/tsdown.config.ts:1-17](file://apps/cli/tsdown.config.ts#L1-L17)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [scripts/release/pack.ts:1-124](file://scripts/release/pack.ts#L1-L124)
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)

**章节来源**
- [apps/cli/tsdown.config.ts:1-17](file://apps/cli/tsdown.config.ts#L1-L17)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)
- [scripts/release/pack.ts:1-124](file://scripts/release/pack.ts#L1-L124)
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)

### 安装脚本生成、路径配置与环境检测
- 安装脚本：package.json bin 字段将 dsh 命令映射到 lib/bin.js，npm/pnpm 在安装时创建符号链接。
- 路径配置：exports 字段暴露 profile-boot 与 lib/*，供消费者按路径导入。
- 环境检测：engines 字段声明 Node 版本要求；CI 使用固定 Node 版本与 pnpm store 缓存；构建记录用于验证客户端构建环境。

```mermaid
flowchart TD
I(["安装 @deepseek-ai/dsh"]) --> Bin["创建 dsh 命令 -> lib/bin.js"]
Bin --> Exports["解析 exports 路径"]
Exports --> Engines["读取 engines.node 约束"]
Engines --> Run["运行 CLI 命令"]
```

**图表来源**
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)

**章节来源**
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/build.ts:1-195](file://scripts/build.ts#L1-L195)

### 插件包的发布与管理
- 插件包作为 workspace 成员参与依赖解析与发布顺序计算。
- 发布顺序：install 边严格有序，peer 边尽力而为并在冲突时记录 droppedPeerEdges。
- 载荷校验：DshFamily.validatePayload 确保文档、升级指南与源码存在于 tarball。
- 依赖一致性：validatePackedManifest 强制 dsh-* 依赖等于当前发布版本。

```mermaid
classDiagram
class ReleaseFamily {
+members(root)
+publishOrder(members)
+verifyVersions(members)
+validatePayload(member, files)
+validatePackedManifest(member, manifest)
}
class DshFamily {
+verifyBuildArtifacts(root)
+distTagForVersion(version)
+installedEntry
}
ReleaseFamily <|-- DshFamily
```

**图表来源**
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)

**章节来源**
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)

### 自托管 npm 仓库与私有包管理
- 发布幂等：publish 先查询 registryState，若已存在且 integrity 一致则跳过；否则带退避重试。
- 通道绑定：可选 --dist-tag，校验现有标签与版本绑定关系，避免覆盖已有通道。
- 失败恢复：对 E409/E429/E5xx 等瞬态错误进行指数退避重试，最多 4 次。
- 私有包：package.json publishConfig.access=public，结合自托管仓库可实现企业内私有分发。

```mermaid
sequenceDiagram
participant Publisher as "发布脚本"
participant Registry as "npm 仓库"
Publisher->>Registry : view name@version dist.integrity
alt 不存在
Publisher->>Registry : publish tarball --tag
Registry-->>Publisher : 成功/瞬态失败
loop 重试
Publisher->>Registry : 再次 publish
end
else 已存在
Publisher->>Publisher : 比较 integrity
alt 相同
Publisher-->>Publisher : 跳过
else 不同
Publisher-->>Publisher : 报错内容不一致
end
end
```

**图表来源**
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)

**章节来源**
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)

## 依赖关系分析
- 工作区依赖：根 package.json 声明 workspaces，apps/cli 通过 workspace:* 引用内部包。
- 发布顺序：ReleaseFamily.publishOrder 依据 dependencies/optionalDependencies/peerDependencies 计算，保证消费者后于提供者发布。
- 外部依赖：CI 使用 pnpm 与 actions/cache 缓存依赖与 bubblewrap 归档，减少网络与构建时间。

```mermaid
graph LR
Root["@deepseek-ai/dsh-root"] --> Cli["@deepseek-ai/dsh"]
Cli --> Plugins["插件包集合"]
Cli --> Bundles["官方 bundle 包"]
CI["CI 流水线"] --> Root
```

**图表来源**
- [package.json:1-349](file://package.json#L1-L349)
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

**章节来源**
- [package.json:1-349](file://package.json#L1-L349)
- [apps/cli/package.json:1-197](file://apps/cli/package.json#L1-L197)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

## 性能考虑
- 构建并发：buildGates 支持 serial 模式与默认并行度，按 gate 数量限制 worker。
- 缓存策略：CI 使用 pnpm store 与 bubblewrap 归档缓存，显著降低安装与准备时间。
- 覆盖率合并：合并阶段设置 NODE_OPTIONS 堆大小，避免 OOM。
- 压缩与传输：构建产物使用 zstd 压缩，减少上传与下载开销。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 发布失败：查看 npm 输出中的错误码，区分瞬态失败与永久失败；检查 dist-tag 是否已被占用。
- 版本不一致：确认 packed identity 与预期一致，依赖范围必须等于当前版本。
- 原生模块加载失败：CI 会在需要时重建 native/system 扩展，确保在不同 runner 上可加载。
- 构建产物缺失：检查 build output 是否包含 lib/bin.js、web/dist/index.html 与构建环境记录。

**章节来源**
- [scripts/release/publish.ts:1-243](file://scripts/release/publish.ts#L1-L243)
- [scripts/release/families.ts:1-505](file://scripts/release/families.ts#L1-L505)
- [.github/workflows/ci.yml:1-800](file://.github/workflows/ci.yml#L1-L800)

## 结论
DeepSeek Harness CLI 的分发体系围绕“构建—打包—校验—发布”的闭环设计，通过家族化版本策略、严格的载荷校验与幂等发布机制，确保在多架构、多环境与私有仓库场景下的稳定交付。配合 CI 缓存与并发优化，整体流程兼顾效率与可靠性。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 常用命令
  - 构建：pnpm run build
  - 类型检查：pnpm run typecheck
  - 发布流程：release:bump -> release:pack -> release:publish
- 参考文件
  - CLI 包元数据：apps/cli/package.json
  - 构建编排：scripts/build.ts
  - 发布脚本：scripts/release/{bump,pack,publish,families,tarball}.ts

[本节为补充信息，不直接分析具体文件]