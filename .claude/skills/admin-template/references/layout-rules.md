# Layout Rules

Page layout structure, grid system, spacing rules, and responsive breakpoints for the admin system.

---

## Page Structure

Every admin page follows a three-zone shell layout:

```
┌──────────────────────────────────────────────┐
│ │ Top Bar (56px, fixed)                        │
├─┴──────────────────────────────────────────────┤
│ │                                             │
│ S │  Content Area (scrollable)                 │
│ i │                                             │
│ d │  ┌─────────────────────────────────┐      │
│ e │  │  Page Section (card)             │      │
│ b │  └─────────────────────────────────┘      │
│ a │                                             │
│ r │  ┌─────────────────────────────────┐      │
│   │  │  Page Section (card)             │      │
│ 220│  └─────────────────────────────────┘      │
│ px │                                             │
└───┴──────────────────────────────────────────────┘
```

### CSS Implementation

```css
.app-layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 220px;
  position: fixed;
  left: 0;
  top: 0;
  bottom: 0;
  z-index: 100;
  background: #FFFFFF;
  border-right: 1px solid #F2F2F5;
}

.main-area {
  flex: 1;
  margin-left: 220px;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: 56px;
  position: sticky;
  top: 0;
  z-index: 100;
  background: #FFFFFF;
  border-bottom: 1px solid #D9DBE0;
}

.content {
  flex: 1;
  padding: 24px;
  background: #F5F7FA;
}
```

---

## Grid System

### Content Area Grid

The content area uses a 24-column grid system (compatible with Ant Design):

| Container Width | Columns | Gutter |
|----------------|---------|--------|
| < 576px | 24 (stacked) | 16px |
| 576px - 768px | 24 | 16px |
| 768px - 992px | 24 | 16px |
| 992px - 1200px | 24 | 24px |
| > 1200px | 24 | 24px |

### Common Column Spans

| Layout | Column Spans | Usage |
|--------|-------------|-------|
| Full width | `{ span: 24 }` | Tables, full-width forms |
| Two equal | `{ span: 12 }` x2 | Side-by-side stat cards |
| Three equal | `{ span: 8 }` x3 | Dashboard stat row |
| Four equal | `{ span: 6 }` x4 | Compact stat row |
| 1/3 + 2/3 | `{ span: 8 } + { span: 16 }` | Sidebar + main content |

### Dashboard Grid

Dashboard pages typically use a vertical stack of horizontal rows:

```
Row 1: [Stat Card] [Stat Card] [Stat Card] [Stat Card]   ← 4 x span:6
Row 2: [Chart 2/3 width              ] [Activity 1/3]    ← span:16 + span:8
Row 3: [Data Table (full width)]                          ← span:24
```

---

## Spacing Rules

### Page-Level Spacing

| Area | Spacing |
|------|---------|
| Content area padding | `24px` all sides |
| Gap between cards | `24px` vertical |
| Card internal padding | `24px` all sides |
| Card header to body | `16px` |

### Component-Level Spacing

| Area | Spacing |
|------|---------|
| Form field rows | `24px` gap (vertical) |
| Form field columns | `24px` gap (horizontal) |
| Button group | `8px` gap between buttons |
| Table cell padding | `12px 16px` |
| Search bar field gap | `16px` |
| Tag gap in a group | `4px` |

---

## Responsive Breakpoints

| Breakpoint | Width | Behavior |
|-----------|-------|----------|
| `xs` | < 576px | Sidebar auto-collapses, single column, stacked cards |
| `sm` | 576px - 767px | Sidebar collapsed, 2-column grid for stats |
| `md` | 768px - 991px | Sidebar expanded, 2-column grid for stats |
| `lg` | 992px - 1199px | Sidebar expanded, 3-column grid for stats |
| `xl` | 1200px - 1599px | Sidebar expanded, 4-column grid for stats |
| `xxl` | >= 1600px | Sidebar expanded, 4-column grid, max content width 1600px |

### Mobile Adaptation

On screens below 768px:
- Sidebar becomes an overlay drawer (toggle via hamburger icon in top bar)
- Content padding reduces to `16px`
- All grid columns stack vertically
- Table scrolls horizontally with a sticky first column
- Search bar fields stack vertically

---

## Card Layout Patterns

### Pattern 1: Single Full-Width Card
Used for: Data tables, single forms, detail pages

```html
<div class="card">
  <div class="card-header">
    <h3>机构管理</h3>
  </div>
  <div class="card-body">
    <!-- content -->
  </div>
</div>
```

### Pattern 2: Card with Tabs
Used for: Detail pages with multiple sections

```html
<div class="card">
  <div class="card-header">
    <div class="tabs">
      <span class="tab active">基本信息</span>
      <span class="tab">操作日志</span>
      <span class="tab">关联数据</span>
    </div>
  </div>
  <div class="card-body">
    <!-- tab content -->
  </div>
</div>
```

### Pattern 3: Grid of Cards
Used for: Dashboard stat cards

```html
<div class="stat-grid">
  <div class="stat-card">...</div>
  <div class="stat-card">...</div>
  <div class="stat-card">...</div>
  <div class="stat-card">...</div>
</div>
```

```css
.stat-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}
```

---

## Scroll Behavior

| Area | Scroll | Sticky |
|------|--------|--------|
| Sidebar | Y-axis, hidden scrollbar | Fixed |
| Top bar | None | Sticky top |
| Content area | Y-axis | Scrollable |
| Table header | None | Sticky within card (if table is tall) |
| Table body | Y-axis (if max-height set) | None |
| Modal body | Y-axis | None |

---

## Z-Index Layering

```
Notification (2000)
    ↑
Modal / Drawer (1200)
    ↑
Dropdown / Popover (1000)
    ↑
Sticky Table Header (1100)
    ↑
Sidebar / Top Bar (100)
    ↑
Default Content (0)
```
