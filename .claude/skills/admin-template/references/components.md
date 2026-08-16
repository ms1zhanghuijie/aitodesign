# Components Specification

Component-by-component specification for the admin system. Each component includes anatomy, variants, states, and usage guidelines.

---

## 1. Sidebar

Fixed left navigation panel with **white background** (变体 A/B；变体 C 为 `#001529` 暗色)。

### Anatomy
- **Logo area** (top, 56px height): App logo + name，图标 32×32 `#00A870` 圆角 8
- **Menu items**: Icon (20px) + label (14px), `40px` height (A), `44px` (B), 16px horizontal padding
- 激活菜单底色 `#E8F8F2`，文字 `#1D2129`

### States
| State | Background | Text Color |
|-------|-----------|------------|
| Default | transparent | `#1D2129` |
| Hover | `#FAFBFC` | `#1D2129` |
| Active | `#E8F8F2` | `#1D2129` |

### Variants
- **Expanded**: 240px wide, icon + label visible
- **Collapsed**: 64px wide, icon only, label appears in tooltip on hover

---

## 2. Top Bar

White horizontal bar at the top of the content area.

### Anatomy
- **Breadcrumb** (left): Page path, `首页 / 机构管理 / 列表`, 14px, links in primary color
- **Notification bell** (right): Icon with red badge dot
- **User avatar** (right): 32px circle, dropdown with profile/logout

### Specs
- Height: 64px
- Background: `#FFFFFF`
- Border-bottom: `1px solid #E8E8E8`
- Padding: `0 24px`

---

## 3. Search Bar / Filter Bar

Horizontal card above the data table containing filter controls.

### Anatomy
- **Filter fields**: Input, select, date range picker (3-6 fields per row)
- **Action buttons**: Search (primary), Reset (secondary), placed at the end of the row

### Layout
```
┌─────────────────────────────────────────────────┐
│ [机构名称____] [状态 ▾] [日期范围 📅]  [搜索] [重置] │
└─────────────────────────────────────────────────┘
```
- Background: `#FFFFFF`
- Padding: `24px 24px 0 24px`
- Border-radius: `8px`
- Field gap: `16px` horizontal, `16px` vertical (wraps to next row if needed)
- Label width: `72px` (right-aligned)

---

## 4. Data Table

Primary data display component for list pages.

### Anatomy
- **Header row**: `#FAFAFA` background, 48px height, `font-weight: 500`
- **Body rows**: 48px height, striped (`#FAFBFC` on odd rows)
- **Selection column**: Checkbox, 48px width
- **Action column**: Right-aligned text links (查看 / 编辑 / 删除), no width constraint
- **Status column**: Status tag component
- **Empty state**: Centered icon + message + optional action button

### Header Cell
- Text align: left (default), center (for selection / number columns)
- Sortable: Click toggles ascending/descending, chevron icon appears
- Padding: `12px 16px`

### Body Cell
- Text color: `#262626` (primary), `#8C8C8C` (secondary/timestamp)
- Padding: `12px 16px`
- Truncation: Single line, ellipsis on overflow, tooltip on hover

### Pagination (below table)
- Left: Total count text (`共 86 条`)
- Right: Page size selector (10/20/50), page number buttons, jump-to input
- Aligned with table bottom, `16px` margin top

---

## 5. Stat Card

Dashboard summary card showing a key metric.

### Anatomy
```
┌──────────────────────┐
│  📊  总机构数         │
│                      │
│  1,286               │
│                      │
│  ↑ 12% vs 上周       │
└──────────────────────┘
```

### Specs
- Background: `#FFFFFF`
- Border-radius: `8px`
- Padding: `24px`
- Shadow: `var(--shadow-card)`
- Icon: 48px circle with light-colored background (color varies by metric type)
- Label: 14px, `--color-text-secondary`
- Value: 32px, `font-weight: 600`, `--color-text-primary`
- Trend: 12px, green for positive, red for negative, with arrow icon

---

## 6. Form

Form layout for add/edit pages.

### Layout
- **Single column**: Label (right-aligned, 120px width) + input field, `24px` row gap
- **Double column**: Two field pairs per row, `24px` column gap
- **Submit area**: Right-aligned buttons at the bottom, `确定` (primary) + `取消` (secondary)

### Field Types
| Type | Component | Width |
|------|-----------|-------|
| Text input | `<input>` with 4px radius, 32px height | 320px default |
| Textarea | `<textarea>`, 4 rows min | 100% of form area |
| Select | Custom dropdown with chevron | 320px default |
| Date picker | Input with calendar icon | 200px |
| Radio group | Horizontal radio buttons | Auto |
| Checkbox group | Horizontal checkboxes | Auto |
| Switch | Toggle switch | 44px x 22px |
| Upload | Drag-drop area or button | 100% or 400px |

### Validation
- Error state: Red border (`#FF4D4F`), error message below field (12px, red)
- Required field: Red asterisk (*) before label

---

## 7. Status Tag

Small colored label for status display in tables and detail pages.

### Variants
| Variant | Background | Text Color | Border |
|---------|-----------|------------|--------|
| Success | `#F6FFED` | `#52C41A` | `#B7EB8F` |
| Warning | `#FFFBE6` | `#FAAD14` | `#FFE58F` |
| Error | `#FFF1F0` | `#FF4D4F` | `#FFA39E` |
| Info | `#E6F7FF` | `#1890FF` | `#91D5FF` |
| Default | `#FAFAFA` | `#595959` | `#D9D9D9` |

### Specs
- Border-radius: `2px`
- Padding: `1px 8px`
- Font-size: `12px`
- Line-height: `20px`

---

## 8. Modal / Dialog

Overlay dialog for confirmations and quick forms.

### Anatomy
- **Overlay**: `rgba(0, 0, 0, 0.45)`, full screen, `z-index: 1200`
- **Container**: Centered, 420px default width, white background, `8px` radius, `var(--shadow-modal)`
- **Header**: 54px height, title (16px, semibold) + close button (right)
- **Body**: Scrollable, `24px` padding
- **Footer**: Right-aligned buttons, `16px` padding

### Sizes
| Size | Width |
|------|-------|
| Small | `400px` |
| Default | `520px` |
| Large | `720px` |

---

## 9. Button

### Variants (对齐 design-spec 四态)
| Variant | Background | Text | Border | Usage |
|---------|-----------|------|--------|-------|
| Primary 主 | `#00A870` | `#FFFFFF` | none | 主操作（提交/查询/新增） |
| Secondary 次 | `#FFFFFF` | `#4E5969` | `1px solid #D9DBE0` | 次操作（重置/取消） |
| Primary-ghost 主描边 | `#FFFFFF` | `#00A870` | `1px solid #00A870` | 导出等次主操作 |
| Text 文字 | transparent | `#00A870` | none | 表格操作（查看/编辑） |
| Danger 危险柔红 | `#FFF1F0` | `#F5222D` | `1px solid #FFCCC7` | 删除 |

### Specs
- Height: `28px` (变体 A/B)，`32px` (变体 C)
- Padding: 左右主按钮 `16px`，次级/描边/危险 `12px`
- Border-radius: `4px`
- Font-size: `13px`；Hover 主按钮加深 `#00965f`

---

## 10. Empty State

Displayed when a table or list has no data.

### Anatomy
```
┌──────────────────┐
│                  │
│      📭          │
│                  │
│   暂无数据        │
│                  │
│  [新建机构]       │
│                  │
└──────────────────┘
```

### Specs
- Icon: 64px, gray (`#BFBFBF`)
- Message: 14px, `--color-text-secondary`
- Action button: Optional, primary variant, 16px margin-top
- Centered alignment, 64px padding all around
