# Web 前端应用

<cite>
**本文引用的文件**
- [apps/web/package.json](file://apps/web/package.json)
- [apps/web/vite.config.ts](file://apps/web/vite.config.ts)
- [apps/web/index.html](file://apps/web/index.html)
- [apps/web/src/main.ts](file://apps/web/src/main.ts)
- [apps/web/src/preview.ts](file://apps/web/src/preview.ts)
- [apps/web/product-isolation.ts](file://apps/web/product-isolation.ts)
- [apps/web/katex-fonts.ts](file://apps/web/katex-fonts.ts)
- [packages/client/web/src/boot-client.ts](file://packages/client/web/src/boot-client.ts)
- [packages/client/web/src/boot-page.ts](file://packages/client/web/src/boot-page.ts)
- [packages/client/web/src/boot.ts](file://packages/client/web/src/boot.ts)
- [packages/client/web/src/mount.ts](file://packages/client/web/src/mount.ts)
- [packages/client/web/src/apply-injections.ts](file://packages/client/web/src/apply-injections.ts)
- [packages/api/gateway/README.md](file://packages/api/gateway/README.md)
- [docs/subsystems/web-client.md](file://docs/subsystems/web-client.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件面向 DeepSeek Harness 的 Web 前端应用，聚焦基于 Vite + React 的前端架构与构建体系。内容涵盖：
- 应用入口、插件化壳层装配、主题与国际化接入点
- 路由与导航（由客户端壳层提供）、状态管理（由客户端服务与远程 API 驱动）
- 构建配置、开发服务器约束、生产优化与产物隔离策略
- 与后端的通信机制（HTTP + WebSocket）、实时连接与数据同步策略
- 主题定制、插件集成与性能优化实践
- 常见问题与排错建议

该 Web 应用本身是薄壳，真正的 UI 渲染、模块装载、远程通信与插件生态由 @deepseek-ai/dsh-client-web 等客户端包提供；Vite 负责将壳层与必要的第三方依赖打包为可部署产物。

## 项目结构
Web 应用位于 apps/web，采用 Vite 工程组织方式：
- index.html 提供页面骨架与根节点
- src/main.ts 作为浏览器入口，初始化 AppWebEntry 并注入桌面端桥接逻辑
- vite.config.ts 集中定义插件、构建目标、分包策略、别名与 define 常量
- product-isolation.ts 与 katex-fonts.ts 提供产品级构建期校验与字体裁剪
- package.json 声明脚本、依赖与导出约定

```mermaid
graph TB
A["index.html<br/>页面骨架"] --> B["src/main.ts<br/>浏览器入口"]
B --> C["@deepseek-ai/dsh-client-web<br/>AppWebEntry / applyIndexInjections"]
C --> D["客户端壳层<br/>boot-client / boot-page / mount"]
D --> E["主题与样式<br/>ui-theme"]
D --> F["远程通信<br/>Connection / Gateway"]
G["vite.config.ts<br/>构建与插件"] --> H["分包: vendor / index / langs"]
G --> I["资源: assets/fonts / preview"]
J["product-isolation.ts<br/>产物隔离"] --> H
K["katex-fonts.ts<br/>WOFF2 字体选择"] --> H
```

图表来源
- [apps/web/index.html:1-19](file://apps/web/index.html#L1-L19)
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/product-isolation.ts:1-106](file://apps/web/product-isolation.ts#L1-L106)
- [apps/web/katex-fonts.ts:1-34](file://apps/web/katex-fonts.ts#L1-L34)

章节来源
- [apps/web/package.json:1-87](file://apps/web/package.json#L1-L87)
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/index.html:1-19](file://apps/web/index.html#L1-L19)

## 核心组件
- 浏览器入口 main.ts
  - 挂载 #root 元素，创建 AppWebEntry 实例并启动
  - 在桌面端环境下通过 dshDesktopBoot 获取 injections 与 streamBaseUrl，动态加载注入脚本，并通过 __DSH_TRANSPORT__ 暴露给壳层
  - 统一错误上报到桌面端或抛出异常
- 预览 Worker 引导 preview.ts
  - 选择 Worker Host Source，建立 Worker 握手，复用已构建页面的共享 chunk
- 构建与插件
  - rejectStandaloneServe：禁止裸 Vite serve 暴露无引导清单的壳
  - clientDocumentTitle：注入 HTML title
  - brandFontLicense：输出品牌字体许可
  - katexWoff2Fonts：仅保留 KaTeX WOFF2 字体源
  - emitPreviewPage：生成 preview.html 并在其中插入 worker bootstrap 脚本
  - productWebBundleIsolation：记录 chunk/asset/CSS/worker 输入，校验实验性输入不可达
- 分包与资源
  - 手动分包 vendor（数学、语法高亮、Markdown 解析等），langs 按需懒加载
  - 字体资源路由至 assets/fonts，Worker 产物路由至 preview/
  - dedupe react/react-dom，确保单例
- 环境常量
  - 通过 define 注入 process.* 与 CORDIS_SHARED 等常量，适配浏览器运行环境

章节来源
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [apps/web/src/preview.ts:1-15](file://apps/web/src/preview.ts#L1-L15)
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/product-isolation.ts:1-106](file://apps/web/product-isolation.ts#L1-L106)
- [apps/web/katex-fonts.ts:1-34](file://apps/web/katex-fonts.ts#L1-L34)

## 架构总览
Web 前端以 Vite 构建，React 作为 UI 运行时，UI 渲染、模块装载、远程通信与插件生态由客户端壳层提供。后端通过 Connection/Gateway 暴露 Remote 方法，Client 侧通过生成的远端代理调用。

```mermaid
graph TB
subgraph "浏览器"
HTML["index.html"]
Entry["main.ts"]
Shell["dsh-client-web<br/>AppWebEntry / 壳层"]
Theme["ui-theme<br/>主题/图标/本地化"]
Modules["Modules<br/>模块装载/样式安装"]
Conn["Connection<br/>HTTP/WebSocket 载体"]
Gateway["Gateway<br/>Remote 调度/流式"]
end
subgraph "主机(Host)"
APIGW["API Gateway<br/>RPC/事件转发"]
Services["业务服务<br/>Typert Remote"]
end
HTML --> Entry --> Shell
Shell --> Theme
Shell --> Modules
Shell --> Conn
Conn --> Gateway
Gateway --> APIGW
APIGW --> Services
```

图表来源
- [apps/web/index.html:1-19](file://apps/web/index.html#L1-L19)
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [packages/client/web/src/boot-client.ts](file://packages/client/web/src/boot-client.ts)
- [packages/client/web/src/boot-page.ts](file://packages/client/web/src/boot-page.ts)
- [packages/client/web/src/boot.ts](file://packages/client/web/src/boot.ts)
- [packages/client/web/src/mount.ts](file://packages/client/web/src/mount.ts)
- [packages/api/gateway/README.md:85-98](file://packages/api/gateway/README.md#L85-L98)
- [docs/subsystems/web-client.md:28-34](file://docs/subsystems/web-client.md#L28-L34)

## 详细组件分析

### 浏览器入口与桌面端桥接
- 入口职责
  - 查找 #root 节点，构造 AppWebEntry 并调用 run
  - 若存在 dshDesktopBoot，则等待 ready 回调，注入 injections 并动态加载脚本，设置 __DSH_TRANSPORT__
  - 捕获异常并通过 desktop.failed 或 throw 上报
- 关键路径
  - 主流程：index.html → main.ts → AppWebEntry.run
  - 桌面端增强：desktop.ready → applyIndexInjections → 动态 script 注入 → gate.resolve

```mermaid
sequenceDiagram
participant U as "用户"
participant HTML as "index.html"
participant M as "main.ts"
participant S as "AppWebEntry"
participant D as "桌面端(dshDesktopBoot)"
participant I as "applyIndexInjections"
U->>HTML : 打开页面
HTML->>M : 执行模块入口
M->>S : new AppWebEntry(root).run()
alt 桌面端环境
M->>D : 调用 ready()
D-->>M : { injections, streamBaseUrl }
M->>I : applyIndexInjections(injections, loader)
I-->>M : 完成
M->>M : 设置 __DSH_TRANSPORT__
end
S-->>U : 应用就绪
```

图表来源
- [apps/web/index.html:1-19](file://apps/web/index.html#L1-L19)
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [packages/client/web/src/apply-injections.ts](file://packages/client/web/src/apply-injections.ts)

章节来源
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)

### 预览 Worker 引导
- 作用
  - 在 preview.html 中插入一个模块脚本，选择 Worker Host Source 并与 Worker 建立握手
  - 复用 index 构建产物的共享 chunk，仅额外引入 worker bootstrap
- 流程
  - chooseWorkerHostSource({ image }) → connectWorkerHost(worker, { image, overlays })

```mermaid
flowchart TD
Start(["preview.ts 入口"]) --> Choose["chooseWorkerHostSource({ image })"]
Choose --> Connect["connectWorkerHost(DshWorker, { image, overlays })"]
Connect --> End(["Worker 握手完成"])
```

图表来源
- [apps/web/src/preview.ts:1-15](file://apps/web/src/preview.ts#L1-L15)

章节来源
- [apps/web/src/preview.ts:1-15](file://apps/web/src/preview.ts#L1-L15)

### 构建配置与插件
- 关键插件
  - rejectStandaloneServe：阻止裸 serve 暴露无引导清单的壳
  - clientDocumentTitle：替换 HTML title
  - brandFontLicense：输出品牌字体许可
  - katexWoff2Fonts：仅保留 KaTeX WOFF2 字体源
  - emitPreviewPage：生成 preview.html 并插入 worker bootstrap
  - productWebBundleIsolation：记录 chunk/asset/CSS/worker 输入，校验实验性输入不可达
- 分包策略
  - manualChunks：按 npm 包名划分 vendor，langs 按需懒加载
  - entryFileNames/chunkFileNames/assetFileNames：控制输出布局
  - target es2022：支持 top-level await
  - dedupe react/react-dom：保证单例
- 环境变量
  - define：process.* 与 CORDIS_SHARED 等常量注入，适配浏览器

```mermaid
flowchart TD
A["vite.config.ts"] --> B["plugins: 标题/字体/预览页/隔离"]
A --> C["build.rollupOptions: 分包/布局/别名"]
A --> D["define: 环境常量"]
B --> E["rejectStandaloneServe"]
B --> F["clientDocumentTitle"]
B --> G["brandFontLicense"]
B --> H["katexWoff2Fonts"]
B --> I["emitPreviewPage"]
B --> J["productWebBundleIsolation"]
C --> K["manualChunks/vendor/langs"]
C --> L["entryFileNames/chunkFileNames/assetFileNames"]
C --> M["dedupe react/react-dom"]
D --> N["process.* / CORDIS_SHARED"]
```

图表来源
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/product-isolation.ts:1-106](file://apps/web/product-isolation.ts#L1-L106)
- [apps/web/katex-fonts.ts:1-34](file://apps/web/katex-fonts.ts#L1-L34)

章节来源
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/product-isolation.ts:1-106](file://apps/web/product-isolation.ts#L1-L106)
- [apps/web/katex-fonts.ts:1-34](file://apps/web/katex-fonts.ts#L1-L34)

### 与后端的通信机制与数据同步
- 通信载体
  - HTTP 与 WebSocket 双通道，Connection 负责 URL 解析、关联、信任检查与路由
  - Gateway 负责 Remote 调度、取消、逻辑流与部分 Host 事件转发
- 协议与类型
  - Host 使用 Typert Remote 装饰器标注方法，Client 侧生成严格描述符、编解码与类型合并
  - Client 通过 ctx.remote 与 agentCtx.remote 调用
- 实时性与重连
  - 心跳与压缩可配置；断线重连会重建流 ID，恢复事件需按领域语义处理
  - uplink 窗口容量与帧开销可通过 invocation.uplinkWindow 暴露

```mermaid
sequenceDiagram
participant FE as "前端(FE)"
participant Conn as "Connection"
participant GW as "Gateway"
participant Host as "Host 服务"
FE->>Conn : 发起 RPC / 订阅流
Conn->>GW : 通过 /api 载体发送请求
GW->>Host : 分发到具体 Remote 方法
Host-->>GW : 返回结果/事件
GW-->>Conn : 响应/事件流
Conn-->>FE : 反序列化为业务对象/流式更新
Note over Conn,GW : 心跳/压缩/重连策略由 Gateway 与 Connection 共同保障
```

图表来源
- [docs/subsystems/web-client.md:28-34](file://docs/subsystems/web-client.md#L28-L34)
- [packages/api/gateway/README.md:85-98](file://packages/api/gateway/README.md#L85-L98)

章节来源
- [docs/subsystems/web-client.md:28-34](file://docs/subsystems/web-client.md#L28-L34)
- [packages/api/gateway/README.md:85-98](file://packages/api/gateway/README.md#L85-L98)

### 主题定制、插件集成与国际化
- 主题
  - 入口导入品牌字体 CSS，ui-theme 提供主题、图标与样式安装
- 插件
  - 通过客户端模块系统装载插件包，静态库与 entry 包在构建期进入 shell，运行时插件通过宿主模块表注册
- 国际化
  - i18n 作为客户端 entry 之一，由壳层在启动阶段装载并提供翻译能力

章节来源
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [docs/subsystems/web-client.md:28-34](file://docs/subsystems/web-client.md#L28-L34)

## 依赖关系分析
- 应用内依赖
  - index.html 引入 main.ts
  - main.ts 依赖 @deepseek-ai/dsh-client-web 提供的 AppWebEntry 与 applyIndexInjections
  - vite.config.ts 依赖多个内部脚本与插件（如 clientBuildEnvironmentDefines、productWebBundleIsolation、katexWoff2Fonts）
- 外部依赖
  - React、Vite、@vitejs/plugin-react
  - 第三方库（katex、shiki、micromark/mdast 系列）被纳入 vendor 分包
- 构建期依赖
  - lightningcss（用于 KaTeX 字体裁剪）
  - http-server（预览服务）

```mermaid
graph LR
Index["index.html"] --> Main["main.ts"]
Main --> ClientWeb["@deepseek-ai/dsh-client-web"]
Config["vite.config.ts"] --> Plugins["内置插件/脚本"]
Plugins --> Vendor["vendor 分包"]
Plugins --> Preview["preview 产物"]
ClientWeb --> Runtime["客户端运行时/壳层"]
Runtime --> Gateway["Gateway/Connection"]
```

图表来源
- [apps/web/index.html:1-19](file://apps/web/index.html#L1-L19)
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)

章节来源
- [apps/web/package.json:1-87](file://apps/web/package.json#L1-L87)
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)

## 性能考量
- 分包与缓存
  - 将重型第三方库（math/highlight/markdown）放入 vendor，减少 index 体积并提升长期缓存命中率
  - langs 按需懒加载，避免首屏冗余
- 字体与资源
  - 仅保留 KaTeX WOFF2 字体源，减小字体体积
  - 资源路由清晰，便于 CDN 与缓存策略
- 构建目标
  - target es2022 支持 top-level await，避免 polyfill 膨胀
- 单例与去重
  - dedupe react/react-dom，避免多份 React 导致 hook 身份不一致
- 网络与实时
  - 合理配置心跳间隔与压缩阈值，避免反向代理缓冲导致的误判
  - 关注 uplink 窗口容量，必要时在领域协议层实现背压与确认

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 无法独立 serve
  - 现象：直接使用 Vite serve 报错
  - 原因：rejectStandaloneServe 插件阻止裸 serve 暴露无引导清单的壳
  - 解决：通过 dsh web 或 pnpm dev:web 启动
- 缺少 #root 或引导失败
  - 现象：main.ts 抛出 missing #root 或 __DSH_BOOT_READY__ 缺失
  - 排查：检查 index.html 是否包含 #root，桌面端引导是否成功
- 预览页面无法加载 Worker
  - 现象：preview.html 缺少 bootstrap 脚本或找不到 preview/ 目录
  - 排查：确认 emitPreviewPage 插件写入 preview.html，且 bootstrap 文件名正确
- KaTeX 字体构建失败
  - 现象：构建时报 KaTeX font face requires a WOFF2 source
  - 排查：确保 katexWoff2Fonts 插件生效，且字体源包含 WOFF2
- 远程连接不稳定
  - 现象：频繁重连或事件丢失
  - 排查：调整 heartbeatIntervalMs 与压缩策略；检查 uplink 窗口与背压；确认 Host 侧未长时间阻塞事件循环

章节来源
- [apps/web/vite.config.ts:1-268](file://apps/web/vite.config.ts#L1-L268)
- [apps/web/src/main.ts:1-41](file://apps/web/src/main.ts#L1-L41)
- [apps/web/katex-fonts.ts:1-34](file://apps/web/katex-fonts.ts#L1-L34)
- [packages/api/gateway/README.md:85-98](file://packages/api/gateway/README.md#L85-L98)

## 结论
DeepSeek Harness 的 Web 前端以 Vite + React 为基础，结合客户端壳层提供完整的 UI 渲染、模块装载、远程通信与插件生态。构建配置通过精细的分包、资源路由与环境常量注入，兼顾首屏性能与长期缓存。与后端的通信由 Connection 与 Gateway 协同完成，支持心跳、压缩与重连。遵循本文的配置与实践，可在开发与生产环境中获得稳定、高效且可扩展的前端体验。