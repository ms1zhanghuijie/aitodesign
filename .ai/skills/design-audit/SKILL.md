---
name: design-audit
description: "Systematic consistency audit between a rendered/restored UI (screenshot, node tree, or canvas) and its authoritative design-spec tokens + project conventions. Use after design-restore or nl-to-design to verify geometry, color, typography, spacing and component semantics match; or before rebuilding to locate deviations. Outputs an audit table (each row ✅/❌ with expected vs actual). Business-agnostic: compares against whatever tokens the target project defines."
agent_created: true
---

# 设计一致性审计（design-audit）

## Overview

回答：**"还原/出图结果，到底对不对？"** 对照该项目 `design-spec` 的令牌与组件规则，逐项核查页面是否偏离。

## When to Use

- 出图/还原完成后的**交付前一致性校验**。
- 审查/重建既有页面，先定位偏离规范的地方。
- 用户质疑某个页面"不对"，快速定位问题区域。

## 审计维度（逐项比对，值来自该项目 design-spec）

### 1. 源与基准
- 确认比对基准：该项目 `design-spec` 的令牌表 / 变体 / 注册表（项目层 `.claude/`）。

### 2. 几何（几何 = 像素级硬校验）
- 画布/页面尺寸与设计稿一致。
- 每个节点 `x/y/width/height` 与源稿一致；间距、对齐、栅格符合规范。
- frame/组件尺寸、内边距、圆角一致。

### 3. 视觉令牌（对照项目 design-spec 令牌表）
- 填充色、描边色、文字色、阴影，一一对应令牌，**禁止硬编码/自造色值**。
- 字体家族/字重/字号/行高/字距与令牌表一致。
- hover/focus/disabled 状态若非还原目标则标注"未实现（不作为本次交付项）"。

### 4. 组件语义
- 按钮类型、状态、层级符合规范（主/次/描边/危险等语义）。
- 控件组合、顺序、命名符合项目规范。
- 图标风格（线型/实心）与规范一致，禁混用 emoji。

### 5. 节点卫生（针对设计工具还原）
- 无孤立/重复/冗余节点；命名有意义；无残留失败操作（batch 类操作）。
- 图层层级、命名、分组清晰，符合可维护性。

## 输出

产出**审计结果表**，每行 `✅ 通过 / ❌ 偏差（期望值 vs 实际值）` + 定位信息。有 ❌ 必须先修正后复跑，全部 ✅ 才能交付。

## 抽象边界

- 本 Skill 只给"怎么审"的维度，**不写死任何色值/尺寸**。
- 具体值一律取自该项目 `design-spec`（项目层 `.claude/`）。
- 校验对象可以是 Figma 还原结果、前端实现、或设计稿本身。

## Resources

- `../design-spec/` — 该项目令牌（比对基准）
- `../figma-bridge/` — 读取 Figma 节点做实测
- `../../checklists/page-delivery.md` — 交付自检清单
- `examples/审计报告.md` — 审计输出格式示例

