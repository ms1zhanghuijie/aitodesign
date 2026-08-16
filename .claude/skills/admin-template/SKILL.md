---
name: template-html
description: Admin system UI reference template skill. Provides design specifications, component library, and HTML templates for building consistent admin/management system interfaces. Use this skill when designing or developing admin dashboards, management system pages, data tables, form pages, or any back-office UI that should follow the standard admin system visual language (green sidebar, card-based layout, soft shadows, notification bar + breadcrumb).
agent_created: true
---

# Admin Template

## Overview

This skill provides a complete reference template for admin/management system UI design and development. It contains design tokens, component specifications, and ready-to-use HTML templates that ensure visual consistency across all admin system pages.

## When to Use

- Designing admin dashboard pages (工作台, 数据概览)
- Building data table pages (列表页, 机构管理, 用户管理)
- Creating form pages (新增, 编辑, 详情)
- Developing back-office management interfaces
- Converting Ardot design drafts to functional web applications
- Any task requiring the standard admin system visual language

## Design Language Summary

The admin system uses a **green-accented, card-based** visual language:

| Aspect | Specification |
|--------|--------------|
| **Sidebar** | Dark green gradient (#0A8754 → #066B41), 240px wide, fixed left |
| **Top bar** | White, 64px height, contains breadcrumb + notification + user avatar |
| **Background** | #F5F7FA light gray |
| **Cards** | White surface, 8px border-radius, soft shadow (0 2px 8px rgba(0,0,0,0.06)) |
| **Primary color** | #0A8754 (green) |
| **Accent colors** | Success #52C41A, Warning #FAAD14, Error #FF4D4F, Info #1890FF |
| **Typography** | PingFang SC / Microsoft YaHei, 14px base, 12px caption |
| **Table** | Header #FAFAFA, striped rows, 48px row height |

## Workflow

### 1. Identify Page Type

Determine which template category the page falls into:

| Page Type | Template File | Key Features |
|-----------|--------------|--------------|
| **Dashboard** | `assets/templates/dashboard.html` | Stat cards, charts, activity feed |
| **List/Table** | `assets/templates/list-page.html` | Search bar, data table, pagination, action buttons |
| **Form** | `assets/templates/form-page.html` | Form fields, validation, submit/cancel |
| **Detail** | `assets/templates/detail-page.html` | Info display, tabs, timeline |

### 2. Load Design Specifications

Before designing or coding, load the appropriate reference files:

| Reference File | When to Load |
|---------------|-------------|
| `references/design-tokens.md` | Always — contains all color, spacing, typography, shadow tokens |
| `references/components.md` | When building or modifying specific UI components |
| `references/layout-rules.md` | When setting up page structure, grid, responsive breakpoints |

### 3. Use Templates

Copy the appropriate HTML template from `assets/templates/` as a starting point. Templates are self-contained (inline CSS, no external dependencies except fonts) and can be opened directly in a browser for preview.

### 4. Customize

- Replace placeholder data with real content
- Adjust table columns and form fields as needed
- All design tokens are defined as CSS variables in `:root` — change them in one place to re-theme the entire system
- Add or remove sidebar menu items to match the actual navigation structure

## Design Tokens (Quick Reference)

All tokens are defined as CSS custom properties in every template:

```css
:root {
  --color-primary: #0A8754;
  --color-primary-dark: #066B41;
  --color-primary-light: #E6F7EE;
  --color-success: #52C41A;
  --color-warning: #FAAD14;
  --color-error: #FF4D4F;
  --color-info: #1890FF;
  --color-text-primary: #262626;
  --color-text-secondary: #8C8C8C;
  --color-text-disabled: #BFBFBF;
  --color-border: #E8E8E8;
  --color-bg-base: #F5F7FA;
  --color-bg-card: #FFFFFF;
  --sidebar-width: 240px;
  --topbar-height: 64px;
  --radius-card: 8px;
  --radius-button: 4px;
  --shadow-card: 0 2px 8px rgba(0, 0, 0, 0.06);
  --shadow-dropdown: 0 4px 16px rgba(0, 0, 0, 0.08);
  --font-family: "PingFang SC", "Microsoft YaHei", -apple-system, sans-serif;
  --font-size-base: 14px;
  --font-size-sm: 12px;
  --font-size-lg: 16px;
  --font-size-xl: 20px;
  --font-size-2xl: 24px;
}
```

## Component Inventory

The following components are specified in `references/components.md` and implemented in templates:

1. **Sidebar** — Logo, menu groups, menu items, collapse toggle
2. **Top bar** — Breadcrumb, notification bell, user dropdown
3. **Search bar** — Input fields, select dropdowns, date range picker, search/reset buttons
4. **Data table** — Selectable rows, sortable headers, status tags, action links, pagination
5. **Stat card** — Icon, label, value, trend indicator
6. **Form** — Label, input, textarea, select, radio, checkbox, switch, upload
7. **Status tag** — Success (green), Warning (orange), Error (red), Default (gray)
8. **Modal/Drawer** — Overlay, header, body, footer actions
9. **Button** — Primary, secondary, text, danger variants
10. **Empty state** — Icon, message, action button

## Resources

### references/
- `design-tokens.md` — Complete design token specification (colors, typography, spacing, shadows, radii, z-index)
- `components.md` — Component-by-component specification with anatomy, variants, states, and usage guidelines
- `layout-rules.md` — Page layout structure, grid system, spacing rules, responsive breakpoints

### assets/templates/
- `dashboard.html` — Full dashboard page with stat cards, chart placeholders, activity timeline
- `list-page.html` — Full list/table page with search bar, data table, pagination
- `form-page.html` — Full form page with various field types and validation
- `detail-page.html` — Full detail page with info cards and tab navigation
