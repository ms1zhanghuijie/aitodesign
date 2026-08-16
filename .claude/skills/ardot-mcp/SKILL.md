---
name: ardot-mcp
description: "Authoritative operational contract for the Ardot MCP adapter used in the 神慈互联网医院 admin system. Use this skill whenever performing Ardot node operations: inserting/updating/cloning/deleting nodes via batch_edit, reading node trees via batch_read, verifying adapter connection via fetch_editor_state, or troubleshooting NO_ADAPTER / multi-file jitter / SVG escaping issues. Companion to design-restore and design-spec."
agent_created: true
---

# Ardot MCP 操作契约

## Overview

固化与 Ardot MCP 交互时的**语法、参数、踩坑点**。任何对 Ardot 节点的读改写都必须遵循本契约，否则易触发 400 / NO_ADAPTER / 节点错乱。

## Core Constraints（最高优先级）

1. **`batch_edit` 的 `operations` 必须是「换行分隔的字符串」**，不是 JSON 数组。
   ✅ `I(84:88, {...})\nU(84:89, {...})`
   ❌ `[{op:"I",...},{op:"U",...}]`
2. **不支持变量赋值**：`main=I(...)` 会失败，必须用 Ardot 返回的真实 ID。
3. **克隆 `C()` 的 `descendants` 覆盖对普通 frame 无效**，克隆后必须逐节点 `U()` 更新文字/颜色。
4. **SVG 双引号**在 JSON 参数中必须转义；长 path 图标（如齿轮）换短路径图标规避 400。
5. **`NO_ADAPTER`** 常因 `fileUrl` 与当前打开文件不符：先用**不带 fileUrl** 的 `fetch_editor_state`（传 `{}` 空对象）确认适配器已连，再操作目标文件。

## Operations 速查

| 操作 | 语法 | 说明 |
|:---|:---|:---|
| 插入 | `I(父ID, {name, type, x, y, width, height, fills:[...]})` | 建 frame/文本 |
| 更新 | `U(节点ID, {name, fills:[...]})` | 改属性 |
| 删除 | `D(节点ID)` | 删节点 |
| 克隆 | `C(源ID, 父ID, {name})` | 复制；需逐节点改文字 |
| 读取 | `batch_read({nodeIds:[...]})` | 拿节点树/真实子 ID |

## 常用陷阱与对策

- **克隆后子节点 ID 偏移**：克隆完先 `batch_read` 确认真实子 ID，再 `U()` 更新。
- **克隆后必去重**：复制筛选区控件后，核对是否产生重复按钮（Btn-查询/重置/新增 常因克隆目标错误被复制多份）。
- **多文件抖动**：文件内含多个变体（A/B/C）时，适配器在多文件间切换会断连。持续用空参 `fetch_editor_state` 重连，或显式指定 `fileUrl` 锁定。
- **颜色用 hex**：`"#00A870"` 直接给，无需再转 rgb。

## 工作流衔接

- 还原页面时：常规读改写交给本 Skill 的语法；流程编排交给 `design-restore`。
- 建好 1 行模板后克隆：先精修源行 → `C()` 克隆 → `batch_read` 拿新 ID → `U()` 逐节点改。

## Resources

- `../../templates/batch-edit-pattern.md` — 更完整的 batch_edit 语法范例与坑位
