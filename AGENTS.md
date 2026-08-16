# admin_system 项目 AI 工作基准规范 (AGENTS.md)

> **本文件是本项目所有 AI 协作（WorkBuddy / Claude / Cursor 等）的唯一集成入口规范**。
> 本项目的设计与开发规范已完全整合至统一规范文件 **`outputs/ADMIN_SYSTEM_SPEC.md`** 中。任何 AI 在进入本项目工作时，必须优先完整阅读该统一规范。

---

## 1. 项目背景与统一入口

- **项目名**：admin_system（神慈互联网医院后台管理系统设计工程）
- **唯一整合规范**：**`outputs/ADMIN_SYSTEM_SPEC.md`** (或 `.ai/skills/design-spec/references/design-spec.md`，两者已保持同步)
- **核心文件索引**：
  - **权威设计与开发规范**：`outputs/ADMIN_SYSTEM_SPEC.md`（包含色彩/字体令牌、布局尺寸、核心组件、表格列定义、开发红线等全部内容）
  - **AI 协作决策库 (ADR)**：`.ai/decisions/`
  - **交付自检清单 (Checklists)**：`outputs/ADMIN_SYSTEM_SPEC.md` §8 及 `.ai/checklists/`
  - **统一 Skill 体系**：`.ai/skills/`（含 `design-restore` 还原入口 / `design-spec` / `ardot-mcp` / `design-audit` / `template-html`）
  - **输出目录**：`outputs/`

---

## 2. 项目目录结构

```
admin_system/
├── AGENTS.md                      # 本文件 — AI 协作入口规范
├── .ai/                           # 统一 AI 协作资产（Skill 包 / 模板 / 清单 / ADR / 截图）
│   ├── README.md                  # .ai 体系总入口
│   ├── skills/                    # ★ 可执行 Skill 包（唯一事实源）
│   │   ├── design-restore/        # 设计稿还原核心工作流（入口）
│   │   ├── design-spec/           # 设计规范 Skill（硬基准）
│   │   ├── ardot-mcp/             # Ardot 操作契约 Skill
│   │   ├── design-audit/          # 还原校验 Skill
│   │   └── template-html/         # 页面 HTML 模板 Skill
│   ├── templates/                 # 裸模板与页面骨架（page-skeleton / batch-edit / prompt-*）
│   ├── workflows/                 # 复合流程（还原页面完整闭环）
│   ├── decisions/                 # ADR — 架构决策记录
│   ├── checklists/                # 交付与操作自检清单
│   └── screenshots/               # 开发验证截图归档
└── outputs/                       # 交付物输出目录
    ├── ADMIN_SYSTEM_SPEC.md       # 唯一权威集成设计规范（v4.0 整合版）
    └── DESIGN_SPEC.md             # 设计规范入口（指向统一规范）
```
> 注：原 `.workbuddy/` 已合并进 `.ai/skills/`（design-spec + template-html），不再单独存在。

---

## 3. AI 协作效率模板

### 3.1 页面节点骨架 (page-skeleton)
在构建新页面或还原设计时，默认遵循以下组件层级及布局边界：
- Canvas: `1440 × 900`
- Sidebar: `220 × 900`
- Content: `1220 × 900`
- GlobalBar: `1220 × 56`
- BreadcrumbBar: `1220 × 56`
- FilterRow: `1188 × 56` (或 40px)
- TableCard: `1188 × 687` (含 TableHeader `40px` / Row `48px` / TableFooter `56px` / CopyrightRow `40px`)

---

## 4. 变更记录

| 日期 | 版本 | 变更摘要 | 责任人 |
|------|------|----------|--------|
| 2026-08-13 | v1.0 | 初始建立，确立 AI 协作基本规范 | AI + 用户 |
| 2026-08-14 | v2.0 | 集成 checklists 交付自检清单和 Ardot 接口契约 | GLM 5.2 |
| 2026-08-15 | v3.0 | 登记 5 个新页面；新增 4px 栅格、按钮语义矩阵、无障碍基准 | AI + 用户 |
| 2026-08-15 | v3.1 | 实测复核：修正列数、placeholder 与分页条数；补登医生/订单/药品/日志列定义；登记 101:1 与 101:7377 缺陷 | AI |
| 2026-08-15 | v4.0 | 整合精简，将全部细节收口至统一规范 outputs/ADMIN_SYSTEM_SPEC.md | GLM 5.2 |
| 2026-08-16 | v5.0 | 统一 Skill 体系：合并 .workbuddy 与 .ai；新增 design-restore/ardot-mcp/design-audit 核心 Skill 与 workflows | AI |
| 2026-08-16 | v5.1 | 对齐 template-html 与 design-spec 令牌（主色 #00A870/白侧边栏/4px 圆角）；补齐 form/detail 模板；为各 Skill 新增 examples/；补充 Mermaid 依赖关系图 | AI |
