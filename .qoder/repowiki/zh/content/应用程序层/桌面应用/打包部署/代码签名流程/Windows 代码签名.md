# Windows 代码签名

<cite>
**本文引用的文件**   
- [apps/desktop/windows-signing/README.zh.md](file://apps/desktop/windows-signing/README.zh.md)
- [apps/desktop/scripts/windows-signing-preflight.ts](file://apps/desktop/scripts/windows-signing-preflight.ts)
- [apps/desktop/scripts/windows-sign.mjs](file://apps/desktop/scripts/windows-sign.mjs)
- [apps/desktop/scripts/windows-timestamp.mjs](file://apps/desktop/scripts/windows-timestamp.mjs)
- [apps/desktop/scripts/windows-signature-cache.mjs](file://apps/desktop/scripts/windows-signature-cache.mjs)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs](file://apps/desktop/scripts/windows-signature-cache-directory.mjs)
- [apps/desktop/scripts/sign-primary-runtime.ts](file://apps/desktop/scripts/sign-primary-runtime.ts)
- [apps/desktop/tests/windows-sign.spec.ts](file://apps/desktop/tests/windows-sign.spec.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发](#性能与并发)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：CI/CD 自动化配置要点](#附录cicd-自动化配置要点)

## 简介
本文件面向 Windows 桌面产物代码签名，覆盖安全原理、EV 证书重要性、PFX/证书导入与安全管理、批量签名流程、签名状态检查、RFC 3161 时间戳、预检（Preflight）、错误处理策略、签名缓存管理、CI/CD 自动化以及常见失败原因和调试方法。文档同时给出可追溯的源码路径与流程图，帮助非专业读者理解关键机制，并指导发布操作人员在共享 runner 环境中安全运维 EV Token 与签名流水线。

## 项目结构
Windows 签名相关能力集中在 desktop 应用的 scripts 与 windows-signing 文档中：
- 文档与运维说明：apps/desktop/windows-signing/README.zh.md
- 预检探针编译与验证：apps/desktop/scripts/windows-signing-preflight.ts
- 硬件签名、环境清理与错误脱敏：apps/desktop/scripts/windows-sign.mjs
- 时间戳完成与原子替换：apps/desktop/scripts/windows-timestamp.mjs
- 签名缓存策略与维护：apps/desktop/scripts/windows-signature-cache.mjs
- 缓存目录解析与权限校验：apps/desktop/scripts/windows-signature-cache-directory.mjs
- 主运行时签名编排：apps/desktop/scripts/sign-primary-runtime.ts
- 测试用例（Token 分离行为）：apps/desktop/tests/windows-sign.spec.ts

```mermaid
graph TB
A["打包目标<br/>package-target"] --> B["预检<br/>windows-signing-preflight.ts"]
A --> C["主运行时签名<br/>sign-primary-runtime.ts"]
C --> D["令牌签名器<br/>windows-sign.mjs"]
D --> E["时间戳完成<br/>windows-timestamp.mjs"]
C --> F["签名缓存<br/>windows-signature-cache.mjs"]
F --> G["缓存目录解析<br/>windows-signature-cache-directory.mjs"]
A --> H["测试<br/>windows-sign.spec.ts"]
```

**图示来源** 
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)
- [apps/desktop/scripts/sign-primary-runtime.ts:1-80](file://apps/desktop/scripts/sign-primary-runtime.ts#L1-L80)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/windows-signature-cache-directory.mjs#L1-L39)
- [apps/desktop/tests/windows-sign.spec.ts:50-75](file://apps/desktop/tests/windows-sign.spec.ts#L50-L75)

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:1-147](file://apps/desktop/windows-signing/README.zh.md#L1-L147)

## 核心组件
- 预检（Preflight）：在编译或准备依赖前，使用本地 .NET Framework C# 编译器生成一个“永不执行”的小探针，仅签名一次，再校验证书指纹与 RFC 3161 时间戳，证明当前签名路径可用。该阶段不执行探针，也不重复调用硬件；超时、验签失败或硬件报错会立即停止本轮流程。
- 令牌签名器：对每个产物串行调用 SignTool，指定 SafeNet 容器、CSP 与 SHA-256 摘要；随后进入时间戳完成阶段。首次失败后拒绝排队任务，避免耗尽 PIN 重试次数。
- 时间戳完成：对已验证的主签名副本进行最多三次 RFC 3161 时间戳尝试（间隔 1s/2s），每次从同一份已验证字节开始，最终通过 Windows 信任、证书、时间戳及规范化全文件相等检查。
- 签名缓存：以“未签名文件字节 + 公钥证书 + 工具链身份”为键，缓存完整签名产物。命中时仍逐文件校验信任、时间戳与证书；无效项停止打包，不回退到硬件签名。
- 目录与凭据安全：环境变量按前缀清洗，SignTool 输出中的敏感字段被脱敏；PIN 不得包含特定分隔符；缓存目录必须为当前账户独占的绝对本地磁盘路径。

**章节来源**
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/windows-signature-cache-directory.mjs#L1-L39)

## 架构总览
Windows 签名流水线由“预检 → 硬件签名 → 时间戳完成 → 缓存写入/恢复 → 最终验证”组成。预检确保硬件路径可用；正式签名串行化以避免耗尽 PIN；时间戳独立于私钥操作，且支持有限重试；缓存命中仍需严格校验。

```mermaid
sequenceDiagram
participant Builder as "构建/打包"
participant Preflight as "预检<br/>windows-signing-preflight.ts"
participant Signer as "令牌签名器<br/>windows-sign.mjs"
participant Timestamp as "时间戳完成<br/>windows-timestamp.mjs"
participant Cache as "签名缓存<br/>windows-signature-cache.mjs"
participant OS as "Windows 信任/时间戳服务"
Builder->>Preflight : 启动预检
Preflight->>OS : 读取公钥/匹配证书
Preflight->>Signer : 签名一次探针
Signer->>Timestamp : 完成时间戳
Timestamp-->>Preflight : 成功/失败
Preflight-->>Builder : 通过或终止
Builder->>Cache : 尝试恢复
alt 命中
Cache-->>Builder : 校验通过后直接返回
else 未命中
Builder->>Signer : 硬件签名
Signer->>Timestamp : 最多三次时间戳
Timestamp-->>Signer : 成功/失败
Signer->>Cache : 写入新条目
Cache-->>Builder : 完成
end
```

**图示来源** 
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)

## 详细组件分析

### 预检（Preflight）与安全边界
- 目的：在不执行探针的前提下，验证编译器、证书有效期、审计存储、SignTool 可达性、公开密钥容器匹配与时间戳服务器连通性。
- 关键约束：
  - 整体期限约 60 秒，包含时间戳尝试；失败不再次调用硬件。
  - 公开身份查询要求 PATH 中存在 PowerShell 7；失败即停止。
  - 独立进程以只读方式读取固定 CSP 的公钥，不接收 PIN 或签名凭据。
  - `--check`、仅准备与 `--unsigned` 模式跳过硬件预检，但产物不可发布。
- 证据记录：静态配置、编译器与证书摘要、探针哈希、签名与时间戳结果均写入运行目录事件日志。

```mermaid
flowchart TD
Start(["预检入口"]) --> CheckEnv["检查运行目录/锁/编译器/证书有效期"]
CheckEnv --> Identity["读取公开密钥并匹配证书"]
Identity --> Compile["编译小探针(不执行)"]
Compile --> SignOnce["仅签名一次"]
SignOnce --> Verify["校验证书指纹与时间戳"]
Verify --> |成功| Record["记录成功证据"]
Verify --> |失败| Stop["停止本轮流程"]
```

**图示来源** 
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:90-103](file://apps/desktop/windows-signing/README.zh.md#L90-L103)
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)

### 令牌签名器与批量化串行控制
- 职责：
  - 校验 SHA-256、禁止追加签名。
  - 构建最小 CMD 环境，仅暴露必要字段，并在启动前清除敏感变量。
  - 首次失败后拒绝所有排队任务，避免耗尽 PIN 重试次数。
  - 将失败信息脱敏后上报，保留互锁证据。
- 集成点：
  - 与 electron-builder 钩子配合，先调用 SignTool 完成主签名，再交由时间戳完成模块。
  - 安装 NSIS 引导程序签名钩子，在企业代码完整性评估前完成签名。

```mermaid
classDiagram
class WindowsTokenSigner {
+create(options)
+sign(configuration)
-resolveCertificateFile()
-resolveSignTool()
-resolveTokenIdentity()
-buildEnvironment()
-redactOutput()
}
class CompleteSignature {
+complete(path, options)
-normalize(path)
-timestamp(path)
}
WindowsTokenSigner --> CompleteSignature : "委托时间戳完成"
```

**图示来源** 
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

**章节来源**
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)

### 时间戳处理与 RFC 3161
- 策略：
  - 对已验证的主签名副本进行最多三次时间戳尝试，间隔 1s/2s。
  - 每次从同一份已验证字节开始，失败不修改输入。
  - 最终必须通过 Windows 信任、证书、时间戳与规范化全文件相等检查。
  - 启动错误、不确定终止或验签失败立即停止；尝试耗尽保留证据并停止打包。
- 服务器：默认使用 DigiCert SHA-256 RFC 3161 时间戳服务。

```mermaid
flowchart TD
S(["开始时间戳"]) --> Copy["复制已验证副本"]
Copy --> Try1{"尝试 1"}
Try1 --> |失败| Wait1["等待 1s"]
Wait1 --> Try2{"尝试 2"}
Try2 --> |失败| Wait2["等待 2s"]
Wait2 --> Try3{"尝试 3"}
Try3 --> |失败| Fail["保留证据并停止"]
Try1 --> |成功| Verify["校验签名/时间戳/指纹"]
Try2 --> |成功| Verify
Try3 --> |成功| Verify
Verify --> |通过| Replace["原子替换原文件"]
Verify --> |失败| Fail
```

**图示来源** 
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:100-103](file://apps/desktop/windows-signing/README.zh.md#L100-L103)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

### 签名缓存目录管理与清理
- 键设计：未签名文件字节 + 公钥证书 + 工具链身份（证书、SignTool、脚本、实现）。
- 恢复流程：命中后校验摘要、Windows 信任、时间戳与证书；无效则停止打包，不回退到硬件签名。
- 目录约束：必须是当前账户独占的绝对本地磁盘路径；拒绝链接、网络路径与重定向覆盖。
- 维护命令：
  - 查看结构与用量：`pnpm --dir apps/desktop run cache:windows-signatures --usage`
  - 迁移旧缓存：`--from <绝对旧目录>`
  - 显式删除完整项：`--clear`（在阶段锁保护下）
  - 指定维护目录：`--directory <绝对目录>`（无需加载发布凭据）
- 并发：恢复与信任检查使用有界工作数（默认 4，范围 1–8）；全部完成后才进入串行硬件签名。

```mermaid
flowchart TD
A["计算输入摘要与策略身份"] --> B{"缓存命中?"}
B --> |是| C["校验摘要/信任/时间戳/证书"]
C --> |有效| D["原子替换未签名文件"]
C --> |无效| E["停止打包，不降级到硬件"]
B --> |否| F["串行硬件签名"]
F --> G["写入新条目(记录+载荷)"]
G --> H["统计与审计"]
```

**图示来源** 
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/windows-signature-cache-directory.mjs#L1-L39)

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:114-131](file://apps/desktop/windows-signing/README.zh.md#L114-L131)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/windows-signature-cache-directory.mjs#L1-L39)

### 批量签名流程与签名状态检查
- 批量策略：
  - 预检、主要运行时签名、应用运行时签名与产物生成分别持有账户级阶段锁，直到受监督子进程结束。
  - 并行打包第一方与 vendor tarball，随后逐个校验产物并记录发布顺序。
  - 运行时签名阶段向标准输出与打包日志写入汇总统计（命中/未命中/签名请求/验证失败等）。
- 状态检查：
  - 预检阶段记录静态配置、编译器与证书摘要、探针哈希、签名与时间戳结果。
  - 时间戳完成阶段记录每次尝试、失败码与证据目录。
  - 缓存层记录命中、未命中、发布/保留与验证失败。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:116-129](file://apps/desktop/windows-signing/README.zh.md#L116-L129)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)

### 错误处理与互锁策略
- 首次失败即停止：出现“无可用私钥”等错误时，立即停止所有签名尝试，由操作者检查配置与 Token 状态后再继续。
- 互锁保护：
  - 调用命令解释器前原子获取 `%USERPROFILE%/.dsh-desktop-signing/attempt.json`，记录本次尝试。
  - 仅当主签名验证成功后释放该文件；失败、中断、已有锁定文件或审计存储不可用都会阻止再次访问硬件。
  - 登录令牌或替换 PIN 文件不会自动清除互锁。
- 错误脱敏：SignTool 输出中的 PIN 等敏感值被替换为 `<redacted>`，诊断不包含命令行参数。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:104-113](file://apps/desktop/windows-signing/README.zh.md#L104-L113)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)

### 证书与 EV 的重要性、PFX 导入与安全管理
- EV 证书：
  - 用于生成 updater 的发布者身份（CN/O/C），允许证书续期而不固定叶证书指纹。
  - 预检需证书当前有效；时间戳与 Windows 信任链必须完整。
- PFX 与 Token：
  - 私钥保留在 USB Token；不要把证书或本地凭据提交到 Git。
  - PIN 不得包含 `]`、引号或换行；CMD 禁用延迟展开，含 `!` 的 PIN 可原样到达 SafeNet。
  - 机器上填写 `.env.windows` 或 secrets 模板，限制文件访问权限；CI 从 checkout 外读取并在任务结束后保留。
- 公开身份查询：
  - 构建账户 PATH 中需有 PowerShell 7；失败即停止。
  - 独立进程以只读方式读取固定 CSP 的公钥，不接收 PIN 或签名凭据。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:80-99](file://apps/desktop/windows-signing/README.zh.md#L80-L99)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)

### CI/CD 自动化签名配置
- 前置条件：
  - 工具链检查在构建前验证 Authenticode 支持；运行时签名检查使用此引擎处理超长路径。
  - 预检在编译或准备依赖前执行；`--check`、仅准备与 `--unsigned` 模式跳过硬件预检，但产物不可发布。
- 环境变量：
  - `DSH_DESKTOP_WINDOWS_CER_FILE`、`DSH_DESKTOP_WINDOWS_SIGNTOOL`、`DSH_DESKTOP_WINDOWS_KEY_CONTAINER`、`DSH_DESKTOP_WINDOWS_TOKEN_PIN`。
  - 可选：`DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_DIR`、`DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_CONCURRENCY`、`DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY`。
- 流水线建议：
  - 在打包前执行预检；失败即中止。
  - 使用阶段锁与互锁，避免并发导致 PIN 耗尽。
  - 保留运行目录证据（run.json、events.jsonl、stdout/stderr、result.json、fatal.json）。
  - 时间戳失败最多三次重试；最终必须通过 Windows 信任与规范化检查。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:80-103](file://apps/desktop/windows-signing/README.zh.md#L80-L103)
- [apps/desktop/scripts/package-target.ts:1-60](file://apps/desktop/scripts/package-target.ts#L1-L60)

### 常见失败原因与调试方法
- 无可用私钥：视为签名失败，立即停止所有尝试；检查证书、容器、SafeNet 提供程序与用户 PIN。
- 时间戳失败：
  - 仅对正常退出但返回失败或警告的命令重试，最多三次；启动错误、不确定终止或验签失败立即停止。
  - 保留证据目录，检查网络连通性与时间戳服务可用性。
- 预检失败：
  - 编译器缺失、证书过期、公开身份不匹配、探针签名或时间戳校验失败。
  - 检查 PATH 中的 PowerShell 7、.NET Framework 编译器与 CSP 公钥可读性。
- 缓存问题：
  - 目录非绝对本地路径、存在链接或重定向、权限不足或记录损坏。
  - 使用维护命令检查结构、迁移旧缓存或显式删除不完整项。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:104-131](file://apps/desktop/windows-signing/README.zh.md#L104-L131)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)

### 证书过期处理与轮换策略
- 预检强制证书当前有效；过期将阻止预检与后续签名。
- 更新证书后，重新执行预检；若时间戳服务或信任链变更，需验证最终完整性。
- 发布者身份基于证书的 CN/O/C，允许续期而无需固定叶证书指纹；已安装应用的更新清单保存预期发布者。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:88-99](file://apps/desktop/windows-signing/README.zh.md#L88-L99)
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)

## 依赖关系分析
- 组件耦合：
  - 预检依赖令牌签名器与公开身份查询；签名器委托时间戳完成；缓存层封装签名器并提供恢复。
  - 目录解析负责校验缓存路径与权限，不读取内容。
- 外部依赖：
  - SignTool（SafeNet 兼容）、DigiCert RFC 3161 时间戳服务、PowerShell 7、.NET Framework C# 编译器。
- 潜在循环：
  - 各模块单向依赖，未见循环引用。
- 接口契约：
  - 签名器接受 `{path, hash, isNest}`；时间戳完成接受回调（sign/normalize/timestamp/inspect/record/evidenceDirectory）。
  - 缓存层对外暴露 `restore`、`summary` 与内部统计。

```mermaid
graph LR
Preflight["预检"] --> Signer["令牌签名器"]
Signer --> Timestamp["时间戳完成"]
Signer --> Cache["签名缓存"]
Cache --> Dir["缓存目录解析"]
Test["测试"] --> Signer
```

**图示来源** 
- [apps/desktop/scripts/windows-signing-preflight.ts:1-107](file://apps/desktop/scripts/windows-signing-preflight.ts#L1-L107)
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)
- [apps/desktop/scripts/windows-signature-cache-directory.mjs:1-39](file://apps/desktop/scripts/windows-signature-cache-directory.mjs#L1-L39)
- [apps/desktop/tests/windows-sign.spec.ts:50-75](file://apps/desktop/tests/windows-sign.spec.ts#L50-L75)

**章节来源**
- [apps/desktop/scripts/windows-sign.mjs:1-329](file://apps/desktop/scripts/windows-sign.mjs#L1-L329)
- [apps/desktop/scripts/windows-signature-cache.mjs:1-221](file://apps/desktop/scripts/windows-signature-cache.mjs#L1-L221)

## 性能与并发
- 预检期限：约 60 秒，包含时间戳尝试。
- 时间戳重试：最多三次，间隔 1s/2s。
- 缓存恢复：并发度由 `DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_CONCURRENCY` 控制（默认 4，范围 1–8）。
- 打包并发：`DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY`（默认 4）；设为 1 时 tarball worker 串行。
- 统计指标：签名、恢复、信任验证耗时分开记录；阶段锁事件单独记录等待时间。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:116-129](file://apps/desktop/windows-signing/README.zh.md#L116-L129)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

## 故障排查指南
- 快速定位：
  - 检查运行目录下的 `run.json`、`events.jsonl`、`stdout.log`、`stderr.log`、`result.json` 与 `fatal.json`。
  - 时间戳失败时查看证据目录（`signature-failure-*`）。
- 常见问题：
  - “无可用私钥”：立即停止，检查证书、容器、SafeNet 提供程序与 PIN。
  - 预检失败：确认编译器、证书有效期、PowerShell 7、CSP 公钥可读性与时间戳服务连通。
  - 缓存无效：检查目录是否为当前账户独占的绝对本地路径，记录是否损坏。
- 恢复步骤：
  - 管理员检查互锁证据与 Token 状态后明确授权恢复；登录令牌或替换 PIN 文件不会自动清除互锁。
  - 使用缓存维护命令迁移或清理；必要时重新执行预检。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:104-131](file://apps/desktop/windows-signing/README.zh.md#L104-L131)
- [apps/desktop/scripts/windows-timestamp.mjs:1-108](file://apps/desktop/scripts/windows-timestamp.mjs#L1-L108)

## 结论
该签名体系以“预检先行、硬件串行、时间戳独立、缓存可信、证据可溯”为核心原则，在共享 runner 环境下最大限度降低 PIN 耗尽与凭据泄露风险。通过严格的目录与权限校验、有限重试与原子替换、以及完整的审计记录，可在保证安全性的同时提升批量签名效率与可恢复性。

## 附录：CI/CD 自动化配置要点
- 环境变量：
  - 必填：`DSH_DESKTOP_WINDOWS_CER_FILE`、`DSH_DESKTOP_WINDOWS_SIGNTOOL`、`DSH_DESKTOP_WINDOWS_KEY_CONTAINER`、`DSH_DESKTOP_WINDOWS_TOKEN_PIN`。
  - 可选：`DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_DIR`、`DSH_DESKTOP_WINDOWS_SIGNATURE_CACHE_CONCURRENCY`、`DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY`。
- 流水线阶段：
  - 构建前执行预检；失败即中止。
  - 打包阶段启用阶段锁与互锁；保留运行证据。
  - 时间戳失败最多三次重试；最终必须通过 Windows 信任与规范化检查。
- 运维建议：
  - 定期巡检证书有效期与时间戳服务可用性。
  - 使用缓存维护命令监控容量与迁移旧缓存。
  - 出现互锁或首次失败时，由操作者检查证据与 Token 状态后再恢复。

**章节来源**
- [apps/desktop/windows-signing/README.zh.md:80-103](file://apps/desktop/windows-signing/README.zh.md#L80-L103)
- [apps/desktop/scripts/sign-primary-runtime.ts:1-80](file://apps/desktop/scripts/sign-primary-runtime.ts#L1-L80)