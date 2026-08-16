# Figma MCP 接入配置说明（Cline）

> 目标：Cline 通过 MCP 连接 Figma，实现"自然语言 → 自动出图/还原进 Figma"。
> 方案：**Framelink MCP**（`figma-developer-mcp`）—— 免费、无需 Figma 内插件、**可读写**（还原/补全页面必需）。

---

## ⚠️ 安全须知（必读）

- 本 token 曾在对话中出现，**强烈建议尽快在 Figma → Account Settings → Security 吊销并重新生成**。
- token 已写入 `.mcp.json`（已被 `.gitignore` 忽略，不会提交）。
- 更稳妥：把 token 移出 `.mcp.json`，改用环境变量 `FIGMA_API_KEY` 注入（见文末）。

---

## 前置：安装 Node.js（当前缺失，必装）

> 当前机器**没有 node**，`npx` 无法运行，这是"未能直接用起来"的唯一原因。

任选其一（本次建议用 nvm，Intel Mac x86_64，macOS 12.7.6）：

### 方式 A：nvm（推荐，可多版本切换）
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# 重开终端后
nvm install 20
nvm use 20
node -v   # 应显示 v20.x
```

### 方式 B：官方安装包
到 https://nodejs.org 下载 **v20 LTS** 的 `.pkg`（macOS 并双击安装。
```bash
node -v   # 确认
```

### 方式 C：Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install node
```

> 安装后用 `node -v` 与 `npx -v` 验证。

---

## 在 Cline 中启用

`.mcp.json` 已写在项目根目录。Cline(VS Code) 添加 MCP 的方式：

1. 打开 Cline 面板 → **MCP Servers**（连接图标）。
2. 选择 **项目级 / .mcp.json** 方式（Cline 会自动读取项目根 `.mcp.json`）。
3. 点击添加/启用名为 **"Framelink MCP for Figma"** 的 server。
4. Cline 会自动 `npx -y figma-developer-mcp`（**首次会下载包，需已装 node**）。
5. 状态变为 ✓ 即连接成功。可用 `figma_get` / `figma_node` 读取，`figma_create_*` 写入。

> 若 Cline 插件的项目级 MCP 不自动发现 `.mcp.json`，可将同一份 server 配置粘贴进 Cline 的全局 MCP 设置（`~/.cline` 或插件 settings → MCP Servers → 手动添加）。

---

## 验证

```bash
# 若想先在命令行验证 MCP 能否拉起（装好 node 后）：
npx -y figma-developer-mcp --figma-api-key=figd_xxx --stdio
# 再以固定文件 URL 测试读取：
# figma_get "https://www.figma.com/design/<FILEKEY>/<NAME>?node-id=<NODE>"
```

---

## 建议的最终形态（token 不落地）

把 token 从 `.mcp.json` 提出来，改为环境变量（更安全）：

```jsonc
{
  "mcpServers": {
    "Framelink MCP for Figma": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp", "--stdio"],
      "env": { "FIGMA_API_KEY": "${FIGMA_API_KEY}" }
    }
  }
}
```
启动 Cline 前：
```bash
export FIGMA_API_KEY="figd_xxx"   # 或写入 ~/.zshrc
```
> `${FIGMA_API_KEY}` 由 Cline/MCP 从环境变量展开。

---

## 层级归属

- **配置与 token** → 项目层，勿进 `.ai/`（符合"抽象与实例分离"）。
- **接入契约/方法论** → `.ai/skills/figma-bridge/`（通用，已抽象）。
- **历史 Ardot 模板** → `.claude/ardot-templates/`（弃用归档）。
