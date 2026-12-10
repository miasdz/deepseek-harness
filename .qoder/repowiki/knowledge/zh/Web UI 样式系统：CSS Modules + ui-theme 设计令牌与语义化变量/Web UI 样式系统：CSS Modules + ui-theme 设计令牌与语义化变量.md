---
kind: frontend_style
name: Web UI 样式系统：CSS Modules + ui-theme 设计令牌与语义化变量
category: frontend_style
scope:
    - '**'
source_files:
    - docs/web-styling.md
    - packages/client/ui-theme/src/styles/base.css
    - packages/client/ui-theme/src/styles/corner-shape.css
    - packages/client/ui-theme/src/styles/scrollbar.css
    - packages/client/ui-theme/src/styles/design-platform.css
    - apps/web/vite.config.ts
    - apps/web/src/main.ts
    - apps/desktop/renderer/assets/window-material.css
    - apps/desktop/renderer/update-dialog.css
    - apps/desktop/renderer/mandatory-update.css
    - scripts/verify-css-selectors.ts
    - scripts/verify-theme-attributes.ts
---

## 1. 使用的系统与工具

- **构建器**：Vite（`apps/web/vite.config.ts`），通过 `@vitejs/plugin-react` 处理 React，无 Tailwind、无 PostCSS 配置。
- **样式组织**：组件样式使用 **CSS Modules**（`.module.css`），全局主题/基础样式放在 `packages/client/ui-theme/src/styles/`。
- **类名拼接**：组件侧使用 `clsx`（见文档规则“Use CSS Modules and `clsx`; do not add a component library or Tailwind.”）。
- **主题包**：`ui-theme` 拥有全部 `--dsw-*` 静态刻度、语义别名 `--dsw-alias-*`、排版、动效、渐变、阴影、滚动条与明暗偏好；`ui-layout` 负责把解析后的主题快照应用到 document。
- **校验门禁**：仓库级脚本 `scripts/verify-css-selectors.ts`、`scripts/verify-theme-attributes.ts` 在 CI 中强制样式约束。

## 2. 关键文件

- `docs/web-styling.md` — Web UI 样式所有权与组件规则的权威参考。
- `packages/client/ui-theme/src/styles/base.css` — 字体栈、圆角半径等基础变量定义。
- `packages/client/ui-theme/src/styles/` 目录下的 `brand-font.css`、`corner-shape.css`、`design-platform.css`、`focus.css`、`gradient-shadow-text.css`、`scrollbar.css`、`shiki.css`、`onboarding.css`。
- `apps/web/vite.config.ts` — Vite 构建配置，仅引入 `react()` 插件，无 Tailwind/PostCSS；手动 chunk 拆分 vendor/index/langs/fonts。
- `apps/web/src/main.ts` — 入口导入 `@deepseek-ai/dsh-client-ui-theme/brand-font.css`。
- `apps/desktop/renderer/assets/window-material.css`、`apps/desktop/renderer/update-dialog.css`、`apps/desktop/renderer/mandatory-update.css` — 桌面端渲染进程中的样式，同样消费 `--dsw-alias-*` 语义令牌。
- `scripts/verify-css-selectors.ts`、`scripts/verify-theme-attributes.ts` — 样式相关的质量门禁。

## 3. 架构与约定

### 3.1 所有权分层

- **ui-theme** 是唯一的全局主题所有者：静态刻度、语义别名、排版、动效、渐变、阴影、滚动条、明暗偏好都在此维护。
- **ui-layout** 负责把主题快照应用到 document。
- **feature 包**（如 `ui-chat`、`ui-conversation`、`ui-schedule` 等）只消费语义别名，不定义新的全局主题。
- 全局样式表必须放在 `ui-theme/src/styles/`；组件样式与组件同目录放置为 CSS Modules。

### 3.2 令牌使用约定

- 组件内使用 `--dsw-alias-*` 语义令牌，禁止复制静态调色板值或写死颜色字面量。
- 明暗差异在 CSS 中通过 `light-dark()` 包裹主题变量表达，跟随根 `color-scheme`；其他明暗差异（图片、canvas 绘制、第三方库主题）在 JavaScript 中实现，读取 `useTheme` 标准 prop 和 `ctx.theme.getTheme()` / `theme/change`。
- 分支只能基于 `active.colorScheme`（`'light'` 或 `'dark'`），不能基于 `preference`（可能是 `system`）或 theme id。
- feature plugin 不得读写 `body[data-ds-dark-theme]` 或 `html[data-ds-theme-source]`。

### 3.3 选择器与可访问性约定

- 选择器的最右复合项必须以 class/id/attribute/type 结尾，避免用 `:not()`、`:empty`、`:has()` 匹配；`:has()` 只能用于被样式元素本身。由 `verify-css-selectors` 的 keyed-selector rule 强制执行。
- `:hover` 需置于 `@media (hover: hover)` 内；selected、expanded、pressed、keyboard-focus 样式保持在该条件之外。
- 圆角继承 `corner-shape.css` 的超椭圆平滑；全圆 `border-radius`（`50%`、`100%`、pill 半径）需配对 `corner-shape: round`。
- 悬浮表面（菜单、弹出层、模态、面板、浮动按钮、composer）设置 `border: 0` 并使用 `box-shadow: var(--dsw-elevation-panel|prominent|soft)`；中性 `--dsw-alias-border-*` 边框统一画在 `0.5px`，虚线/状态色边框保持 `1px`。
- 点击型 artifact 链接通过 `--dsw-alias-link` 着色，`font-weight: 500`，默认无下划线，hover/focus 时显示点状 3px 偏移下划线。

### 3.4 输入能力查询

- `(pointer: coarse)` 用于依赖指向精度的展示（触摸尺寸控件、文本字段）。
- CSS hover 效果保持在 `(hover: hover)` 内；JS hover 预览使用 `(any-hover: hover)` 接受鼠标进入但忽略触摸进入。

### 3.5 资源与构建

- 插件样式表中相对 `url()` 指向包内 `src/client/assets/`，构建期重写为 package asset URL；`data:`、`#fragment`、`/` 根路径、scheme、空 `url('')` 保持不变。
- 品牌字体许可证随 Montserrat 字体一起分发（`brandFontLicense()` 插件）。

## 4. 约定与约束（描述性 + 已验证的强制规则）

### 观察到的模式

- 所有 `ui-*` 客户端包的组件样式以 `.module.css` 形式与组件并列存放。
- 样式中大量使用 `--dsw-alias-*` 语义变量而非硬编码颜色。
- 桌面端渲染进程样式同样消费 `--dsw-alias-*` 令牌。
- 明暗切换通过 `light-dark()` 与 `color-scheme` 配合，而非直接操作 `body[data-ds-dark-theme]`。

### 明确被门禁强制的规则

1. **禁止 Tailwind / 组件库**：`docs/web-styling.md` 规定 “Use CSS Modules and `clsx`; do not add a component library or Tailwind.”
2. **禁止静态调色板引用与十六进制颜色**：ui-theme color-token spec 拒绝 feature stylesheets 中的静态调色板引用与 hex、color-function、`white`、`black` 字面量（`box-shadow` 值、mask 属性、alpha-0 字面量及列出的 artwork 与 pre-theme 文件除外）。
3. **禁止直接读写主题 data 属性**：`verify-theme-attributes.ts` 在 hygiene gates 中拒绝 `ui-*` 与 experimental Client plugins 的样式表和脚本中出现 `body[data-ds-dark-theme]` 或 `html[data-ds-theme-source]`。
4. **Keyed selector 规则**：`verify-css-selectors.ts` 强制执行 `defensive-patterns/client-components.md#keyed-selectors` 的选择器命名规则。
5. **Elevation 与 border 配对拒绝**：ui-theme elevation spec 拒绝将 `--dsw-alias-border-*` 边框与 lv/elevation 阴影配对；中性实心边框宽度被拒绝超出规范允许范围。
6. **Menu 材质不可覆盖**：ui-theme menu spec 拒绝未包装的 menu/listbox renderer、材质覆盖与 token 重定义；schedule 拥有的 `TaskMenu` 与 `ClockPicker` 是显式例外。
7. **相对 url() 重写策略**：插件样式表中相对 `url()` 指向包内 `src/client/assets/`，构建期重写；带 fragment/query 的相对文件引用会失败构建。
8. **圆角配对**：ui-theme corner-shape spec 强制全圆 `border-radius` 与 `corner-shape: round` 配对。
9. **共享控件优先复用**：ui-primitives 是跨 feature 包的唯一通道，视觉差异应作为 prop 传入而非复制一份组件。

## 5. 总结

该仓库的 Web UI 样式体系以 **Vite + React + CSS Modules + clsx** 为基础，通过 `ui-theme` 集中管理 `--dsw-*` 设计令牌与 `--dsw-alias-*` 语义别名，`ui-layout` 应用主题快照，feature 包仅消费语义令牌。样式质量由 `verify-css-selectors.ts` 与 `verify-theme-attributes.ts` 等脚本在 CI 中强制，形成从令牌到选择器、从明暗切换到资源引用的完整约束闭环。