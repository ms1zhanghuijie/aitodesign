# .ai/skills/ — 通用可执行 Skill 体系

本目录是 `.ai/` 通用抽象层里**可执行能力**（Skill）的唯一存放处。每个 Skill = 一个目录，内含 `SKILL.md`（frontmatter 声明 `name`/`description`）+ 按需 `references/ assets/ examples/`。

> **业务无关**：本目录不写任何具体项目/品牌/色值，具体资产在项目层 `.claude/`。
> 遵循 `.ai/README.md` 顶部"文件组织公约"（单文件优先、多文件才建目录）。

## Skill 地图

| Skill | 类型 | 作用 | 何时加载 |
|:---|:---|:---|:---|
| **nl-to-design** 🎯 | 编排核心 | 自然语言 → 出图动作编排（唯一入口） | 用语言描述要出图/还原时 |
| **design-restore** | 还原方法论 | 从设计稿精确还原/重建/补全页面 | 有 Figma/截图要还原时 |
| **design-spec** | 令牌装载器 | 从 Figma/截图/描述提取并沉淀设计规范 | 需要锁定颜色/字号/布局时 |
| **figma-bridge** | 工具适配 | 读写 Figma 节点的 MCP 契约 | 操作 Figma 时 |
| **design-audit** | 校验 | 出图/还原后一致性审计 | 交付前/审查时 |

> 🎯 `nl-to-design` 是入口：先加载它，由它分派到 design-restore / design-spec / figma-bridge / design-audit。

## 依赖关系

```
nl-to-design
   ├── design-restore（有稿） / design-spec（无稿）
   ├── figma-bridge（读写 Figma）
   └── design-audit（校验） → checklists
```

## 命名约定

- 目录 `kebab-case`（`figma-bridge`、`nl-to-design`）。
- `SKILL.md` frontmatter 必须含 `name` 与英文 `description`（供跨工具触发识别）。
- `references/` 数据、`assets/` 模板、`examples/` 示例，按需使用。

## 何时新建 Skill vs 沉淀

| 形态 | 位置 | 判定 |
|:---|:---|:---|
| 通用可执行能力 | `.ai/skills/<name>/` | 有清晰触发 + 稳定行为 + 可复用步骤 |
| 裸模板/骨架/提示词 | `.ai/templates/` | 可直接拷贝改用的骨架 |
| 单一踩坑/笔记 | `.ai/templates/` 或 `.claude/` | 单一问题，未到 Skill 程度 |
| 项目具体资产 | `.claude/` | 某项目特有的令牌/注册表/配置 |

> `.ai/skills/` 只承载通用 Skill 包；具体业务的 spec 别放这里，进 `.claude/`。
> 历史 `ardot-mcp` / `template-html` / 神慈版 `design-spec` 已迁 `.claude/` 归档。

## 与其它目录关系

- 工作流：`../workflows/nl-to-design-flow.md`
- 校验清单：`../checklists/page-delivery.md`（被 design-audit 调用）
- 通用基线：`../templates/page-skeleton.md`

