---
name: design-spec
description: "Design token & convention loader. Turns any design source (Figma file/variables, screenshots, or natural-language description) into a concrete, reproducible design spec — color palette, typography, spacing, radii, component semantics — that the rest of the pipeline (design-restore / design-audit) consumes. Holds only the METHOD for extracting & organizing tokens; the actual tokens for a specific project live in the project layer (.claude/). Use whenever we need to 'lock down' what colors/sizes/styles a design uses, or define a baseline for building from a description."
agent_created: true
---

# 设计令牌装载器（design-spec）

## Overview

把**任意设计来源**转成一个**清晰、可复用、可校验的设计规范**（色板 / 字体 / 间距 / 圆角 / 组件语义）。它是流水线的"规范地基"。

```
设计来源（Figma 变量 / 截图 / 自然语言）
   ↓ 提取
令牌表（color / typography / spacing / radius / 组件语义）
   → 由 design-restore 消费（还原时） / design-audit 消费（校验时）
```

## When to Use

- "这套稿用什么颜色 / 字号 / 间距，固化成规范"。
- 无稿新建：从**需求描述**提取一套默认令牌基线。
- 出图前：确定风格基线（品牌色 / 圆角 / 密度）。

## 令牌来源与提取方式

| 来源 | 提取路径 | 产物 |
|:---|:---|:---|
| **Figma 变量** | `figma-bridge` 读 `figma_variables/styles` | 拿到变量 ID 与命名色板/字距/字重 |
| **Figma 节点** | `figma_node` 读实际填充/文本/间距 | 反向归集成令牌（若未用变量） |
| **截图** | 视觉取色 + 测量 | 归并到色板/间距表（需二次确认） |
| **自然语言描述** | NL→令牌提取（见 nl-to-design §NL→令牌） | 通用基线令牌 |

## 令牌分类（至少覆盖这几类）

| 令牌分组 | 典型字段 | 说明 |
|:---|:---|:---|
| **color** | `primary` / `text-primary,secondary,tertiary` / `bg` / `border` / `semantic(success,warning,danger,info)` | 含 hover/disabled 派生态 |
| **typography** | `font-family` / `font-weight` / `font-size`(scale) / `line-height` / `letter-spacing` | 产出字号 scale |
| **spacing** | 4px 基线的 `xs/sm/md/lg/xl`、栅格、内边距 | 建议 4px 栅格 |
| **radius** | button / card / checkbox / logo 圆角 | 可统一或分级 |
| **shadow** | 卡片 / 下拉 / 弹窗 阴影 | 扁平体系则 = none |
| **components** | 按钮语义矩阵 / 状态开关 / 输入框 / 分页等 | 组件级语义规则 |

## 落地规范

1. **优先用变量**：Figma 已有 variables → 记录变量 ID 引用，而非硬编码 hex（改主题联动）。
2. **一次一项目一份令牌**：某项目的令牌放项目层 `.claude/spec/<project>/`，`.ai/` 不存任何值。
3. **缺省给基线**：无样式倾向时给出通用基线（见 `../../templates/page-skeleton.md` 的通用设计基线）。
4. **变更留痕**：令牌变更记入项目 ADR，避免"为什么变这样"成谜。

## 抽象边界

- 本 Skill 只有"装载方法"，**其内不得出现任何业务色值/字号常量**。
- 具体令牌值、变量 ID、某套稿的 spec → 项目层 `.claude/`。
- 消费者：`design-restore`、`design-audit`、`nl-to-design`。

## Resources

- `../figma-bridge/` — 从 Figma 读取 variables/styles/节点
- `../nl-to-design/` — 从自然语言提取令牌
- `../../templates/page-skeleton.md` — 通用设计基线/骨架
