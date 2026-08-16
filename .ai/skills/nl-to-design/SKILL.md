---
name: nl-to-design
description: "The core orchestrator that converts natural language (or NL intent) into concrete design-production actions: parse the request, decide whether to restore from an existing design or create from scratch, select the working tool, then drive the pipeline (design-restore or design-spec → figma-bridge → design-audit → checklist). Use this skill as the FIRST entry point whenever the user asks to generate/produce/design a UI from a spoken or written description ('帮我做个xxx','自动出图','设计一个xxx页面','照着描述做一个')."
agent_created: true
---

# 自然语言 → 设计出图编排核心（nl-to-design）

## Overview

这是整个 `.ai/` 体系的**唯一入口**。它的职责是把一条自然语言需求，翻译成一串**可执行的出图动作**，并分发给下游 Skill。

```
用户描述 (NL)
   ↓ ① 意图解析：出图 vs 还原 vs 规范咨询
   ↓ ② 输入分类：有设计稿 / 无稿 / 纯文字
   ↓ ③ 选工具：figma-bridge（或其它适配器）
   ↓ ④ 分发出图：design-restore（还原）或 design-spec（新建）
   ↓ ⑤ 校验:design-audit → checklist → 输出
```

## When to Use

- 用户用**自然语言描述**需求，要求"出图""做一个页面""设计个界面"。
- 用户给了**一句话 + 可选参考**（设计稿/截图/Figma 链接）。
- 需要把一段需求**消歧、补全约束、固化为设计规格**。

## 意图解析（第 1 步：先判输入类型）

| 触发词 | 判定 | 转交 |
|:---|:---|:---|
| "照着我发的图/这个 Figma/这个链接做" | 有设计稿还原 | `design-restore` |
| "做一个小程序首页/登录页/后台/商城" | 无稿新建 | `design-spec` + `figma-bridge` |
| "这套用什么颜色/排版/间距" | 规范咨询 | `design-spec` |
| "给我这张图提改进意见/是否规范" | 校验 | `design-audit` |
| "做一个 xx 风格 / 品牌色优先" | 有风格倾向新建 | `design-spec`（从描述提取令牌） |

## 出图动作编排（第 2 步）

拿到判定后，按以下模板产出动作清单：

```
输入：<用户原话>
目标类型：还原 / 新建 / 咨询 / 校验
载体工具：figma-bridge
需要的令牌来源：<无稿时从描述提取; 有稿时从稿中提取>
待产出：<页面清单/组件清单>
约束：<品牌色/尺寸/风格/无障碍>（无则走通用基线）
```

## NL→令牌提取（无稿时）

从自然语言中抽出可固化的设计约束，交给 `design-spec` 落成令牌：

| 用户说着 | 提取为 |
|:---|:---|
| "蓝色科技感" | 主色=蓝（可向设计对象确认色值） |
| "大字号/老年版" | 字号基线提升，如 base 16px |
| "紧凑密集的表格" | 行高压缩、间距收紧 |
| "圆角可爱风" | 圆角加大、卡片化 |
| 没有明确风格 | 采用通用设计基线（见 `templates/page-skeleton.md`） |

## 交付红线

- **不臆造色值**：NL 未给具体颜色时，先提出 1–3 个候选主色让用户确认，或标注"待确认令牌"。
- **不跳过校验**：任何出图都必须走 `design-audit` + 对应 checklist 才能交付。
- **抽象不耦合业务**：本 Skill 只负责"怎么把话变成图"，不含任何业务规范。

## Resources

- `../design-restore/` — 有稿还原
- `../design-spec/` — 令牌装载
- `../figma-bridge/` — 工具适配
- `../design-audit/` — 校验
- `../../workflows/nl-to-design-flow.md` — 完整闭环流程
