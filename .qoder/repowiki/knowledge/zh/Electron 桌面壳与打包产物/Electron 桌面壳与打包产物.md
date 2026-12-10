---
kind: external_dependency
name: Electron 桌面壳与打包产物
slug: electron
category: external_dependency
category_hints:
    - framework_behavior
scope:
    - '**'
---

### 角色

### 集成点
- `apps/desktop/scripts/electron-builder-config.mjs`：`electronDist: buildPaths.electron`、`electronFuses.runAsNode = true`，并通过 `extraResources` 把 `runtime`、`icon.png`、`tray.ico` / `tray.png` 拷入产物。

### 稳定用法要点
- **不能跳过下载**：没有开关可绕过 `prepareElectron`，产物必须解压到 `BUILD_PATHS.electron` 才能读取内嵌 Node。
- **缓存目录脱离工作区**：通过环境变量 `DSH_DESKTOP_PACKAGE_CACHE_DIR` 覆盖 `downloads` 与 `pnpm-store` 根（见 `desktop-build-paths.mjs`），切 worktree / `git clean -fdx` 不会清掉。
- **镜像与代理**：`@electron/get` 走 Node 24 内置 `fetch`，默认不读 `HTTPS_PROXY`，需 `NODE_USE_ENV_PROXY=1`；可通过 `ELECTRON_MIRROR` 替换 GitHub releases 地址（如 npmmirror），`ELECTRON_BUILDER_BINARIES_MIRROR` 覆盖 electron-builder 自身拉取的辅助二进制（nsis、winCodeSign、fpm、snap 等）。
- **校验**：命中缓存后仍会校验同目录的 `SHASUMS256.txt`，SHA 不一致会重下。
- verify exact API/params against official docs for `@electron/get` and electron-builder config fields.