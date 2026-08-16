# ADR-001：建立 .ai 目录与 AGENTS.md 工作基准

- 日期：2026-08-13
- 状态：已采纳

## 背景

admin_system 项目此前在 WorkBuddy 临时工作目录（`~/WorkBuddy/2026-08-12-16-20-54/`）下运作，存在以下问题：
1. 工作目录随会话变化，无法沉淀长期资产。
2. 缺乏统一的 AI 工作规范，每次协作都靠对话临时约定。
3. 设计规范 skill 与项目本体分离，迁移成本高。
4. 决策无记录，规范为什么变成现在这样难以回溯。

## 决策

1. 在 `/Users/shizhiliujiu/WorkSpace/admin_system` 建立固定工作根目录。
2. 将 `admin-design-spec` skill 从临时项目目录迁入此项目的 `.workbuddy/skills/`。
3. 建立 `.ai/` 目录，含 `templates/`、`decisions/`、`skills/`、`checklists/` 子目录。
4. 建立 `AGENTS.md` 作为本项目所有 AI 协作的唯一基准文件。

## 理由

- **固定根目录**：避免临时目录随会话消失，所有产出物有家。
- **`.ai/` 而非 `.workbuddy/`**：`.workbuddy/` 是 WorkBuddy 专有，`.ai/` 是跨工具通用约定（Claude/Codex/Cursor 都认），便于多工具协作。
- **AGENTS.md**：是当前 AI 编码协作的事实标准文件名（类似 CONTRIBUTING.md），多数 AI 工具会自动读取。
- **ADR 机制**：强制决策留痕，避免"规范为什么是这样"成谜。

## 影响

- 后续所有 admin_system 相关工作必须在 `/Users/shizhiliujiu/WorkSpace/admin_system` 下执行。
- 任何对设计规范、AGENTS.md、目录结构的修改必须先写 ADR。
- `.ai/templates/` 提供可复用模板，减少重复劳动。
- `.ai/checklists/` 提供交付自检清单，强制质量门禁。

## 相关

- AGENTS.md v1.0
- `.workbuddy/skills/admin-design-spec/`（已迁入）
