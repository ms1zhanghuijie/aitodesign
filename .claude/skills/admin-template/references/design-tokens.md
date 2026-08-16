# Design Tokens

Complete design token specification for the admin system. All tokens are implemented as CSS custom properties in every template.

## Color Palette

### Primary (Green) — 对齐 design-spec 品牌主色

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#00A870` | 品牌主色：主按钮、激活态文字、功能链接、页码胶囊 |
| `--color-primary-dark` | `#00965f` | 主按钮 hover 态背景 |
| `--color-primary-light` | `#E8F8F2` | 激活 Tab 胶囊/菜单底色、选中行背景 |
| `--color-tab-active` | `#E8F8F2` | 顶栏激活 Tab 胶囊背景 |
| `--color-tab-inactive` | `#F3F7F5` | 非激活 Tab 胶囊背景 |

### Semantic Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-success` | `#00A870` | 启用状态、正向指示 |
| `--color-warning` | `#D48806` | 「目录」类型标签文字、橙色标注 |
| `--color-error` | `#F5222D` | 危险操作文字（删除）、错误提示 |
| `--color-error-bg` | `#FFF1F0` | 危险按钮底色 |
| `--color-error-border` | `#FFCCC7` | 危险按钮描边 |
| `--color-info` | `#1890FF` | 信息提示、中性高亮 |

### Neutral / Text

| Token | Value | Usage |
|-------|-------|-------|
| `--color-text-primary` | `#1D2129` | 主文本、标题、激活面包屑 |
| `--color-text-secondary` | `#4E5969` | 次要描述、placeholder、图标描边 |
| `--color-text-tertiary` | `#868C9B` | 辅助文字、页脚版权、禁用态 |
| `--color-text-disabled` | `#C9CDD4` | 禁用文字、开关关闭底 |

### Background & Surface

| Token | Value | Usage |
|-------|-------|-------|
| `--color-bg-base` | `#F5F7FA` | 内容区页面底色 |
| `--color-bg-card` | `#FFFFFF` | 卡片表面 |
| `--color-bg-table-header` | `#FAFBFC` | 表头行底色 |
| `--color-bg-hover` | `#FAFBFC` | 列表项悬停背景（亦用于隔行） |
| `--color-bg-selected` | `#E8F8F2` | 选中项背景 |

### Border

| Token | Value | Usage |
|-------|-------|-------|
| `--color-border` | `#D9DBE0` | 输入框、次级按钮、复选框、分页描边 |
| `--color-border-light` | `#F2F2F5` | 表格行分割线、表头分割线 |

### Sidebar — 变体 A（默认，白底）

| Token | Value | Usage |
|-------|-------|-------|
| 侧边栏底色 | `#FFFFFF` | 侧边栏背景（变体 A/B 白底），右描边 `#F2F2F5` |
| 侧边栏宽 | `220px` | 固定宽度 |
| Logo 区高 | `56px` | 图标 32×32 `#00A870` 圆角 8 |
| 菜单项高 | A `40px` / B `44px` | 激活底色 `#E8F8F2`，文字 `#1D2129` |
| 菜单文字 | `#1D2129` | 一级文字色 |
| 菜单 hover | `#FAFBFC` | 悬停背景 |

> **变体 C（暗色侧边栏，可选）**：底色 `#001529`，激活菜单 `#00A854` 白字，非激活文字 `#A6A6A6`，菜单项高 `40px`（无图标）。切换时改 `--sidebar-width` 下的 `--color-sidebar-*` 同款覆盖类而非 `:root` 全局。

## Typography

| Token | Value | Usage |
|-------|-------|-------|
| `--font-family` | `"PingFang SC", "Microsoft YaHei", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` | Global font stack |
| `--font-size-base` | `14px` | Body text, table cells, form inputs |
| `--font-size-sm` | `12px` | Captions, tags, secondary info |
| `--font-size-lg` | `16px` | Section titles, modal headers |
| `--font-size-xl` | `20px` | Card titles, page section headers |
| `--font-size-2xl` | `24px` | Dashboard stat values |
| `--font-size-3xl` | `32px` | Large dashboard numbers |
| `--font-weight-normal` | `400` | Body text |
| `--font-weight-medium` | `500` | Table headers, labels |
| `--font-weight-semibold` | `600` | Section titles, buttons |
| `--line-height-base` | `1.5715` | Body line height (22px / 14px) |
| `--line-height-tight` | `1.2` | Headings |

## Spacing

Based on a 4px base unit:

| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Icon-text gap, tight padding |
| `--spacing-sm` | `8px` | Button padding, form field gaps |
| `--spacing-md` | `12px` | Card internal padding, list item gaps |
| `--spacing-lg` | `16px` | Card padding, section gaps |
| `--spacing-xl` | `24px` | Page section spacing |
| `--spacing-2xl` | `32px` | Major section breaks |
| `--spacing-3xl` | `48px` | Dashboard grid gaps |

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-checkbox` | `2px` | 复选框圆角 |
| `--radius-button` | `4px` | 按钮、输入框、卡片、分页统一圆角 |
| `--radius-card` | `4px` | 卡片圆角（与按钮一致，扁平风格） |
| `--radius-logo` | `8px` | Logo 图标圆角 |
| `--radius-pill` | `999px` | 胶囊、头像、圆形状态 |

## Shadows

> design-spec 采用**扁平化**卡片（无投影 `none`）。仅下拉/弹窗保留遮罩层级。

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-card` | `none` | 卡片默认无阴影 |
| `--shadow-dropdown` | `0 4px 16px rgba(0, 0, 0, 0.08)` | 下拉、popover |
| `--shadow-modal` | `0 8px 32px rgba(0, 0, 0, 0.12)` | Modal、drawer |

## Layout Dimensions

| Token | Value | Usage |
|-------|-------|-------|
| `--sidebar-width` | `220px` | 侧边栏固定宽度 |
| `--topbar-height` | `56px` | 单层顶栏高度（双层×2 时为 112px） |
| `--breadcrumb-height` | `40px` | 面包屑条高度 |
| `--filter-row-height` | `56px` | 筛选行高度（A/B），C 为 40px |
| `--table-header-height` | `40px` | 表头高（A/B），C 为 44px |
| `--table-row-height` | `48px` | 数据行高（A/B），C 为 50px |

## Z-Index

| Token | Value | Usage |
|-------|-------|-------|
| `--z-sidebar` | `100` | Sidebar |
| `--z-topbar` | `100` | Top bar |
| `--z-dropdown` | `1000` | Dropdowns, popovers |
| `--z-sticky` | `1100` | Sticky table headers |
| `--z-modal` | `1200` | Modal overlay |
| `--z-drawer` | `1200` | Drawer overlay |
| `--z-notification` | `2000` | Toast notifications |

## Transitions

| Token | Value | Usage |
|-------|-------|-------|
| `--transition-fast` | `0.15s ease` | Hover states, color changes |
| `--transition-base` | `0.25s ease` | Dropdowns, collapses |
| `--transition-slow` | `0.35s ease` | Sidebar expand/collapse, page transitions |
