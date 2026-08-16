# 完整闭环：自然语言 → 设计出图（nl-to-design-flow）

> 入口 Skill：`nl-to-design`。串联 `design-spec`（令牌）→ `design-restore` 或创建 → `figma-bridge`（读写 Figma）→ `design-audit`（校验）→ `checklists/`（门禁）。
> 单文件复合流程，符合"单文件优先"公约。

## 一、入口判定

用户自然语言进来，先由 `nl-to-design` 做三分类：

| 意图 | 转交 | 输出 |
|:---|:---|:---|
| 还原已有稿 | `design-restore` | 在 Figma 里重建/补全 |
| 无稿新建 | `design-spec` + `figma-bridge` | 从描述生成页面 |
| 校验审查 | `design-audit` | 一致性报告 |

## 二、标准六步

1. **意图解析** — `nl-to-design`：判定还原/新建/咨询，消歧补全约束。
2. **取令牌** — `design-spec`：有稿则从 Figma（变量/节点）提取，无稿则从描述提取基线。
3. **读或建** —
   - 还原：`figma-bridge` 读全节点 → `design-restore` 重建。
   - 新建：`design-spec` 给基线 → `figma-bridge` 新建 frame/组件。
4. **写回 Figma** — `figma-bridge` 写入（建 frame / text / rectangle / component），引用令牌变量。
5. **校验** — `design-audit` 对照令牌逐项比对，产出审计表。
6. **交付门禁** — 跑 `checklists/page-delivery.md`，全 ✅ 才可交付。

## 三、关键回滚保障

- 写 Figma 前先 `figma_node` 读目标现状（幂等）。
- 重复跑前清理上次 frame，避免累积。
- 校验不过 → 回到第 4 步重写，直到通过。

## 四、红线检查

- [ ] 色值/字号/间距对照项目 `design-spec`，禁硬编码
- [ ] 有稿时像素级还原（读坐标/尺寸/填充/文本），非目测
- [ ] 无稿时给出无语义冲突的基线并标注"待确认令牌"入口
- [ ] 图标风格统一（线型/实心不混），禁 emoji
- [ ] 校验报告全 ✅ 才交付
