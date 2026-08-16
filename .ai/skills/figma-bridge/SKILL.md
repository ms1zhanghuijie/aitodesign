---
name: figma-bridge
description: "Read/write contract between an AI coding agent (Cline/Cursor/Codex) and Figma via MCP (Model Context Protocol). Use whenever we need to pull structured design data from a Figma file (nodes, variables, styles, coordinates) for pixel-precise restoration, OR write back into Figma to rebuild/complete pages (create/update frames, text, shapes, components). Covers both official Dev Mode MCP (read-focused) and community Framelink MCP (read+write). Keeps the .ai layer abstract: tokens/configs live in the project layer, never here."
agent_created: true
---

# Figma 桥接适配（figma-bridge）

## Overview

`figma-bridge` 是 `.ai/` 与 **Figma 设计工具** 之间的统一读写契约。它不绑定具体业务，只回答三件事：

1. **怎么把 Figma MCP 接进来**（配置、token、运行）
2. **怎么读** Figma 数据（做精确还原的输入）
3. **怎么写** 回 Figma（重建/补全页面这一步的关键能力）

```
Cline / Cursor / Codex
   │  MCP (stdio)
   ▼
figma-bridge 契约
   │  ┌─ 官方 Dev Mode MCP  (只读为主)
   ├──┤
   │  └─ Framelink MCP (读写，还原进 Figma 首选)
   ▼
Figma 文件
```

## 一、接入：不需要 Figma 内插件，只需要 token

> 两条路线**都无需在 Figma 里安装第三方插件**。只需生成一个 **Figma REST API personal access token**。

| 方案 | 读写能力 | 额外条件 | 适用 |
|:---|:---|:---|:---|
| 官方 Dev Mode MCP | 主要**读**（dev 消费） | 需 Dev / Pro 订阅 + 文件开 Dev Mode | 提取规格、看变量 |
| **Framelink MCP**（`figma-developer-mcp`） | **读 + 写** | 仅 token（免费） | **还原进 Figma、在 Figma 里重建/补全** ★ |

> 结论：目标是"**还原进 Figma 本身**" → 用 **Framelink**（可写）。若仅需读取规范，官方 Dev Mode 也够。

### Framelink 配置（Cline / Cursor 均适用）

Cline 用项目级 MCP 配置 `.mcp.json`（或 `~/.cline/mcp_settings.json`）：

```jsonc
{
  "mcpServers": {
    "Framelink MCP for Figma": {
      "command": "npx",
      "args": [
        "-y",
        "figma-developer-mcp",
        "--figma-api-key=FIGMA_TOKEN",
        "--stdio"
      ]
    }
  }
}
```

- **token**：Figma 账号 → Settings → Security → Personal access tokens → 生成。权限只需 `Files:content`（读/写文件内容）。
- **token 是敏感信息**：用环境变量 `FIGMA_API_KEY` 注入，**切勿写进仓库**（放 `.gitignore` 或项目层 `.claude/.env`）。
- 首次运行会 `npx` 下载包；需本机有 Node.js。

### 官方 Dev Mode MCP（仅读时可选）

```
npx -y @figma/mcp-server-figma --figma-api-key=FIGMA_TOKEN --stdio
```
> 要求 Figma Dev/Pro 订阅，并在 Figma 文件右上角开启 Dev Mode。

## 二、常用工具（以 Framelink 为代表，读+写）

### 读取（还原输入）
| 工具 | 作用 |
|:---|:---|
| `figma_get` | 按 URL 获取 frame/group 的结构与布局信息 |
| `figma_node` | 读取指定节点的子节点树（坐标/尺寸/填充/文本/字体/间距） |
| `figma_variables` / `figma_styles` | 读取设计令牌（色板/字距/字重） |
| `figma_list` | 列出文件里的页面/frame 清单 |

### 写入（还原/补全输出）★
| 工具 | 作用 |
|:---|:---|
| `figma_create_frame` | 建 frame（页面容器） |
| `figma_create_rectangle` / `figma_create_ellipse` | 建图形占位 / 形状 |
| `figma_create_text` | 建文本（可设 font） |
| `figma_create_component` | 建组件 |
| `figma_update_*` | 更新节点属性（fill/尺寸/位置） |

## 三、极致还原的读取规范（企业级标准）

要做到像素级还原，读取任何节点时**必须取全**以下字段，缺一不可：

- `absoluteBoundingBox`（绝对坐标 x/y/w/h）
- `fills`（含 opacity、gradient 的精确色值）
- `strokes` / `strokeWeight`
- `cornerRadius`（含每角）
- `textNode`：`characters` + `style`（`fontName`/`fontSize`/`fontWeight`/`letterSpacing`/`lineHeight`）
- `children`：逐层递归，直到叶子
- 组内 `layoutMode`/`primaryAxisAlignItems`/`counterAxisSizing`（自动布局、主轴对齐）

## 四、写回 Figma 的黄金法则

1. **先读后写**：写回前先 `figma_node` 读目标画布/页面现状，别盲写。
2. **坐标对齐**：用 `absoluteBoundingBox` 反推，写回时以画布 0 点为基准计算相对坐标。
3. **令牌复用**：能用 `figma_variables` 里已有色板/字距的，就引用变量 ID，而非硬编码 hex（保证后续改主题联动）。
4. **幂等与补偿**：多次运行前先清理上次产生的 frame/节点，避免累积。
5. **校验闭环**：写回后立即 `figma_node`/截图回读验证，异常即回滚重做。

## 五、抽象边界

- 本 Skill 只写"如何读/写 Figma"——**不含**任何项目的具体色值/页面/业务。
- 具体某项目的 tokens、配置、目标文件 URL → 放项目层 `.claude/`。
- 需要写 Figma 时，若当前工具不支持 MCP 写入，则退化为"导出设计说明文档"由人代填（记入 workflow 备选路径）。

## Resources

- `../design-restore/` — 还原进 Figma 的方法论（读节点→重建）
- `../nl-to-design/` — 自然语言→出图编排（入口）
- `../../workflows/nl-to-design-flow.md` — 完整闭环
- 接入参考：Framelink 文档 / Figma Dev Mode MCP 文档（token 生成步骤见 Figma Account Settings → Security）
