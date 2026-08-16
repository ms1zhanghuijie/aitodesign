# batch_edit 操作模式速查

> Ardot MCP `batch_edit` 的 `operations` 必须是**换行分隔的字符串**，不是 JSON 数组。

## 1. 插入节点 I()

```
I(父节点ID, {name: "节点名", type: "FRAME", x: 0, y: 0, width: 220, height: 900, fills: [{type: "SOLID", color: "#FFFFFF"}]})
```

## 2. 更新节点 U()

```
U(节点ID, {name: "新名字", fills: [{type: "SOLID", color: "#00A870"}]})
```

## 3. 删除节点 D()

```
D(节点ID)
```

## 4. 克隆节点 C()

```
C(源节点ID, 父节点ID, {name: "新名字"})
```

> 注意：`descendants` 覆盖对普通 frame 无效，克隆后必须逐节点 `U()` 改文字/颜色。

## 5. 组合操作（多行）

```
I(84:88, {name: "Sidebar", type: "FRAME", x: 0, y: 0, width: 220, height: 900})
I(84:89, {name: "Logo", type: "FRAME", x: 0, y: 0, width: 220, height: 56})
U(84:91, {name: "LogoIcon"})
```

每行一个操作，换行分隔。

## 常见坑

1. **不支持变量赋值**：`main=I(...)` 会失败，必须用 Ardot 返回的真实 ID。
2. **SVG 双引号转义**：长 icon 路径含双引号时易触发 400，换短路径图标规避。
3. **NO_ADAPTER**：先用空参 `fetch_editor_state`（传 `{}`）确认适配器已连。
4. **克隆后子节点 ID 偏移**：克隆完先 `batch_read` 确认子节点真实 ID，再 `U()` 更新。
