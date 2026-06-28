# Component Build Rules

## 变量规则

组件变量必须放入组件级变量集合。

推荐集合名称：

```txt
Component Colors
```

命名规则：

```txt
{component}/{type}/{role}
{component}/{type}/{role}-{state}
```

示例：

```txt
button/primary/container
button/primary/container-pressed
button/primary/content
button/secondary/border
button/disabled/content
```

规则：

- 不把组件私有颜色放进语义颜色集合。
- 可以引用语义颜色作为变量值来源。
- 组件变量命名要稳定，避免和视觉描述绑定过死。
- 状态变量只在确实有视觉差异时创建。
- 不为每个临时组合创建变量。

## 组件结构规则

- 使用 Auto Layout。
- 使用 Component Set 管理变体。
- 优先用 Component Properties 减少冗余变体。
- 类型、状态、尺寸这类影响结构或视觉的差异，可作为 Variant。
- 文案、图标实例、是否显示图标、加载文案等，优先作为 Component Properties。
- 不通过隐藏文本的方式伪造纯图标组件。
- 纯图标类组件必须有独立结构，保证正方形。
- 嵌套基础组件时，优先使用实例，不重复绘制。
- 不创建无法维护的散装 frame。

## 文字样式规则

- 组件内所有文本节点必须绑定当前文件已有 Text Style，`textStyleId` 不能为空。
- 不允许只通过 `fontName`、`fontSize`、`lineHeight`、`fontWeight` 手动模拟文字样式。
- 设置 `textStyleId` 后，必须重新绑定或检查文本颜色变量，因为应用文字样式可能覆盖原有 fills。
- 文本内容可以通过 Component Property 暴露，例如 `Label`、`Placeholder`、`Helper text`；文字视觉样式仍必须来自 Text Style。
- 组件写入后的校验必须遍历组件集内所有 `TEXT` 节点，确认：
  - `textStyleId` 不为空。
  - `textStyleId` 对应当前文件已有 Text Style。
  - 文本 fills 仍绑定到正确的颜色变量。

## 命名规则

组件命名：

```txt
ComponentName
ComponentName / VariantName
```

示例：

```txt
Button
ButtonGroup
Input
Checkbox
Tabs
```

## 变体与属性取舍

适合作为 Variant：

- Type
- Size
- State
- Layout
- Count
- Platform

适合作为 Component Property：

- Label
- Placeholder
- Helper text
- Icon instance
- Leading icon visible
- Trailing icon visible
- Loading text
- Badge text
- Selected item
- Count text

判断标准：

- 如果会影响组件结构、尺寸、层级或状态视觉，优先 Variant。
- 如果只是替换内容或控制显隐，优先 Component Property。
- 如果会导致变体数量爆炸，优先改成属性或插槽。

## 二次确认输出

组件写入后，向用户汇报：

- 创建或更新了哪些组件
- 组件集包含哪些变体
- 使用了哪些核心变量
- 使用了哪些图标组件
- 是否有遗留兼容组件
- Figma 链接或节点信息
