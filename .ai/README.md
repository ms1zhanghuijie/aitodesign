# .ai/ — 通用「自然语言 → 设计出图」AI 协作体系

> 本目录是**跨项目、跨业务**可复用的 AI 设计协作抽象层。不含任何具体业务（如某个后台系统）。具体业务的规范、令牌、资产请放**项目层**（`.claude/`）。

---

## 📐 文件组织公约（每次新增/新建前必读，硬性遵守）

> 这是本目录唯一的结构规则，任何新增内容前必须按下述判定执行。

1. **单文件优先**：一个文件能说清的事，就只建一个 `xxx.md`，**不要**为它特意建目录。
2. **多文件才建目录**：仅当内容无法用一个文件讲清（需拆 SKILL.md / references / assets / examples 等）时，才建目录。
3. **目录内必含入口**：任何目录必须能在 30 秒内被读明白"这是什么、怎么用"（`README.md` 或 `SKILL.md`）。
4. **Skill 目录范式**：可执行能力 = 目录，内含 `SKILL.md`（frontmatter 的 `name`/`description` 声明）+ 按需 `references/ assets/ examples/`。
5. **命名**：文件 `kebab-case.md`，目录 `kebab-case/`；中文只作业务内容，不作结构名。
6. **无冗余归并**：新建前先搜索是否已有同主题；有则并入，无则新建，禁止重复造轮子。
7. **抽象与实例分离**：方法论（怎么做）放在 `.ai/`；某项目的具体资产（做什么）放项目层 `.claude/`，禁止把业务值写进 `.ai/`。

---

## 🧭 体系地图:自然语言 → 出图(NL → Design)

```mermaid
flowchart TD
    NL[🧠 用户自然语言需求] --> NLP[nl-to-design<br/>意图解析 + 出图编排核心]
    NLP --> SRC{输入类型}
    SRC -- 有设计稿 --> RESTORE[design-restore<br/>从 Figma/截图还原]
    SRC -- 无稿新建 --> SPEC[design-spec<br/>装载设计令牌/规范]
    RESTORE --> BRIDGE[figma-bridge<br/>读写 Figma 节点]
    SPEC --> BRIDGE
    BRIDGE --> AUDIT[design-audit<br/>还原/出图后校验]
    AUDIT --> CHECK{checklists/<br/>交付门禁}
    CHECK -- 全 ✅ --> OUT[✅ 输出图 / 页面]
    CHECK -- 有 ❌ --> NL
    BRIDGE -.可替换.- ADAPTER[适配任意设计工具]
```

## 📁 结构速查（组织公约的实例）

```
.ai/
├── README.md            # 本文件（总入口 + 组织公约）
├── skills/              # 可执行 Skill（多文件，故为目录）
│   ├── nl-to-design/    # ★ 自然语言→出图 编排核心（入口）
│   ├── design-restore/  # 设计稿还原方法论
│   ├── design-spec/     # 设计令牌装载器
│   ├── design-audit/    # 出图一致性校验
│   └── figma-bridge/    # ★ Figma 读写适配
├── workflows/           # 复合流程（单文件优先）
├── templates/           # 可复用裸模板（单文件优先）
└── checklists/          # 交付自检清单（单文件）
```
> 单文件能说清的（模板、流程说明）→ 放 `templates/` 或 `workflows/` 下一个 `.md`，别建目录。只有必须拆多文件的 Skill 才建目录。

## 🎯 本体系要回答的问题

| 用户意图 | 打开 |
|:---|:---|
| "我描述需求，帮我自动出图" | `skills/nl-to-design/SKILL.md` |
| "照着这个 Figma / 设计稿还原一个页面" | `skills/design-restore/SKILL.md` |
| "这套设计用什么颜色 / 尺寸？" | `skills/design-spec/SKILL.md` |
| "给的稿够不够规范，差在哪" | `skills/design-audit/SKILL.md` |
| "怎么读写 Figma 节点" | `skills/figma-bridge/SKILL.md` |

## 🛠 工作流与模板入口

- `workflows/` — 复合流程（如"需求 → 出图"完整闭环）
- `templates/` — 可复用裸模板（页面骨架 / 提示词 / 工具调用模式）
- `checklists/` — 交付前自检清单

## ✅ 核心原则

1. **抽象与实例分离**：`.ai/` 只放方法论，业务值一律进项目层 `.claude/`。
2. **单文件优先**：能用一个文件说清就绝不建目录。
3. **每次交付前跑对应 checklist**。
