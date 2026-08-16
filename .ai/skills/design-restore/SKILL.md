---
name: design-restore
description: "Methodology for pixel-precise restoration of UI from a design source (Figma file/frame or screenshot) into Figma (or another target view). Use when the user says '照着这个设计稿精确还原/重建/补全页面', provides a Figma link/frame or screenshot, and we must rebuild/complete it faithfully. Chain: reads design tokens via design-spec, reads/writes nodes via figma-bridge, verifies via design-audit + checklist. Business-agnostic."
agent_created: true
---

# 设计稿精确还原方法论（design-restore）

## Overview

把一份**设计稿**（Figma 节点 / 截图）还原成**可在 Figma 中精确重建/补全的页面**。核心是"读全数据 → 按坐标系重建 → 逐项校验"。

```
输入: Figma URL / frame / 截图
  ↓ ① 读取（figma-bridge）结构化节点数据
  ↓ ② 定规范基线（design-spec：令牌/栅格/组件）
  ↓ ③ 在 Figma 里重建（figma-bridge 写入）
  ↓ ④ 校验（design-audit + checklist）
输出: Figma 中可交付的页面
```

## When to Use

- "照着这个 Figma 帧，一像素不差地重建"。
- "给我的设计稿补全缺失的页面/组件"。
- "把这张截图还原成可编辑的 Figma 图层"。
- 日常"极致还原、企业级标准"类任务。

## 流程

### 1. 读取（输入侧）
用 `figma-bridge` 的读取工具，取全节点四要素（坐标/尺寸/填充/文本，含子层逐层递归）。截图输入则退化为"视觉解读 + 提取令牌去 design-spec"。

### 2. 抽取设计令牌
把读到的色值/字号/间距归入 `design-spec` 的令牌表（有变量直接用变量 ID）。**抽象要求**：不写死某业务，而是产出"这套稿的令牌"。

### 3. 重建（写回 Figma）
- 先 `figma_create_frame` 建目标画布。
- 按读取的相对坐标逐层 `figma_create_rectangle/text/component`。
- 引用令牌变量，保持可控、可改主题。

### 4. 校验闭环
还原完成后交给 `design-audit` 用 checklist 逐项比对（坐标/色值/字号/间距），有偏差回改，直到全过。

## 企业级还原红线

- **读不全不写**：坐标、填充、圆角、字号、间距四要素缺一不可。
- **像素级而非目测**：一切以 MCP 返回的结构化数值为准，不靠肉眼估。
- **令牌优先于硬编码**：能引用变量就不写死 hex。
- **校验不过不交付**：design-audit + checklist 全过才算完成。
- **每次还原前查该项目的页面注册表**（避免重复重建，注册表在项目层 `.claude/`）。

## 抽象边界

- 本 Skill 写"还原这一套方法论"，不写任何具体页面/品牌/文件 URL。
- 具体目标文件、页面清单、该项目的注册表 → 项目层 `.claude/`。
- 工具可以是 Figma（默认）或其它可替代适配器。

## Resources

- `../figma-bridge/` — 读写 Figma 的契约
- `../design-spec/` — 令牌装载
- `../design-audit/` — 校验
- `../../workflows/nl-to-design-flow.md` — 完整闭环

