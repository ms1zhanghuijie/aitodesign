# ADR-003：统一 Skill 体系，合并 `.workbuddy/` 与 `.ai/`

- 日期：2026-08-16
- 状态：已采纳

## 背景

`.workbuddy/skills/`（admin-design-spec、admin-template 两个 Skill 包）与 `.ai/skills/`（仅 README 空壳说明）职责重叠且分散，导致：
1. `.ai/skills/` 名义上存放"裸笔记"，但实际为空壳，名不符实。
2. `.workbuddy/` 是 WorkBuddy 专有命名，跨工具（Claude/Cursor）不通用，AGENTS.md 目录结构里却以它为主。
3. 交付自检清单既有独立 `.ai/checklists/`，又散落在 `outputs/ADMIN_SYSTEM_SPEC.md` §8，维护点分散。
4. "设计稿还原"这一核心工作流缺少统一的编排入口与校验闭环，全靠人肉串联各 Skill。

## 决策

1. **以 `.ai/` 为唯一统一体系根**，将 `.workbuddy/skills/` 两个 Skill 包迁入并重组：
   - `admin-design-spec` → `.ai/skills/design-spec/`
   - `admin-template` → `.ai/skills/template-html/`
2. **新增 3 个核心 Skill**：
   - `design-restore/` — 设计稿还原核心工作流（编排入口，串联其余 Skill）
   - `ardot-mcp/` — Ardot 操作契约（batch_edit/batch_read/适配器连接语法与踩坑）
   - `design-audit/` — 还原后一致性审计
3. **新增 `.ai/workflows/restore-page-flow.md`** 复合流程；新增 `.ai/README.md` 体系总入口。
4. **Skill 名统一**为目录名（`design-spec`、`template-html`），并同步更新所有 prompt 模板/checklists 中的引用。
5. **删除 `.workbuddy/`** 目录（迁移完成后不再保留）。
6. **更新 `AGENTS.md` 与 `outputs/AGENTS.md`** 的目录结构与路径引用，指向新体系。

## 理由

- **单一事实源**：Skill 只放一处（`.ai/skills/`），避免 `.workbuddy` 与 `.ai` 双份维护。
- **跨工具通用**：`.ai/` 命名被 Claude/Codex/Cursor 等普遍识别；`.workbuddy/` 是专有命名，不利于多工具协作。
- **闭环化**：新增 `design-restore` 作为编排入口，配合 `design-audit` 校验 + `checklists` 门禁，把"还原→校验→交付"串成一条可执行链路。
- **Skill 包一致性**：统一用 Anthropic-style Skill 目录（`SKILL.md` + `references/` + `assets/`）标准。

## 影响

- `.workbuddy/` 下全部内容迁移至 `.ai/skills/`，`AGENTS.md` 目录结构更新。
- 所有"加载 admin-design-spec skill"的引用改为"加载 design-spec skill"。
- 涉及路径：`AGENTS.md`、`outputs/AGENTS.md`、`outputs/DESIGN_SPEC.md`、`.ai/templates/*`、`.ai/checklists/*`、`.ai/workflows/*`。

## 相关

- ADR-001（建立 .ai 目录与 AGENTS.md 基准）
- AGENTS.md v4.1（本重构后更新）
