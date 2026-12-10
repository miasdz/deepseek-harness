---
kind: external_dependency
name: Electron 产物来源（GitHub Releases）
slug: github-releases
category: external_dependency
category_hints:
    - client_constraint
scope:
    - '**'
---

### 角色
`prepareElectron` 从 `https://github.com/electron/electron/releases/download/` 拉取 Electron 官方 zip，同时要求同目录下的 `SHASUMS256.txt` 做完整性校验。

### 稳定约束
- 直连在部分网络环境下不可达（被墙），需要 `ELECTRON_MIRROR` 指向布局一致的镜像（如 npmmirror），或通过 `NODE_USE_ENV_PROXY=1` + `HTTPS_PROXY` 走代理。
- 该路径是硬编码的，无法通过配置关闭；只能通过镜像/代理/本地缓存规避。