# 提示词模板：导出设计规范文档

## 用途
把 design-spec skill 中的规范导出为 HTML / Word 文档供团队分享。

## 提示词

```
把 design-spec skill 的设计规范导出为文档。

要求：
1. 读取 .ai/skills/design-spec/references/design-spec.md 全部内容。
2. 生成结构化 HTML：
   - 12 节框架：概述/色彩令牌/字体排印/布局尺寸/侧边栏/顶栏/按钮/筛选/表格/分页/图标/工作流
   - 3 种变体（A/B/C）对比表格
   - 色值用色块可视化
   - 尺寸用表格
3. 文件名：设计规范-v{{version}}-{{suffix}}.html，放工作根目录。
4. 转 Word：调用 html-to-docx skill，输出同名 .docx。
5. present_files 给用户预览。
```

## 版本约定

- v1 — 初版
- v2 — 整合机构管理+租户管理
- v3 — 实测修正版（字体统一、暗色变体、菜单项高度差异）
- 后续版本号在 ADR 中记录变更原因
