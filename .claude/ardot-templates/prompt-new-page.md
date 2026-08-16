# 提示词模板：按规范新建页面

## 用途
用户给出页面名（如"角色管理"），但无截图，要求按 design-spec 规范新建。

## 提示词

```
在 Ardot 文件 711841193284818 中新建【{{pageName}}】页。

要求：
1. 加载 design-spec skill，按变体 {{variant}}（A标准白底/B长菜单白底/C暗色侧边栏）构建。
2. 侧边栏：8 项一级菜单 + 系统管理展开（4 子项）+ 平台管理展开（11 子项），{{pageName}} 菜单项激活（绿底 #00A870 白字）。
3. 双层顶栏：全局条（汉堡/九宫格/5Tab 胶囊/用户区）+ 面包屑条（{{parentMenu}} / {{pageName}}）。
4. 筛选区：{{filterFields}}，按钮组 查询(主)/重置(次)/新增(主)。
5. 表格：{{columns}} × {{rows}} 行，类型标签按语义配色（目录橙/菜单绿）。
6. 分页栏：共 N 条 + 翻页 + 跳转 + 20条/页。
7. 页脚：Copyright © 2021-present 神慈. All rights reserved.
8. 图标一律 SVG 线型（stroke #4E5969, stroke-width 1.5），禁用 emoji。
9. 模板克隆模式：先精修 1 行，再克隆，逐节点改文字。
10. 完成后 capture_screenshot 验证。
```

## 占位符

- `{{pageName}}` — 新页面名
- `{{variant}}` — A / B / C
- `{{parentMenu}}` — 父菜单（如"系统管理"）
- `{{filterFields}}` — 筛选字段列表
- `{{columns}}` — 列定义
- `{{rows}}` — 行数
