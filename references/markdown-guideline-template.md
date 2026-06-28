# Markdown Guideline Template

组件规范文档放入当前项目的 `docs/` 文件夹。

命名规则：

```txt
docs/{component-name}-guidelines.md
```

## 模板

```md
# {ComponentName} 组件使用规范

## 组件说明

说明组件用途、适用场景和移动端使用原则。

## 组件结构

列出组成部分：

- Container
- Label
- Icon
- Helper / Badge / Slot
- State Layer

## 类型

说明 Type：

- Primary
- Secondary
- Ghost
- Text
- Icon Only
- 其他按组件实际情况补充

## 尺寸

| Size | Height | Padding | Radius | Typography |
| --- | --- | --- | --- | --- |

## 状态

- Default
- Pressed
- Disabled
- Loading
- Selected
- Error

## 属性

| Property | Type | Usage |
| --- | --- | --- |

## 图标规则

说明是否使用 Remix Icon，引用哪些图标组件。

## 变量引用

说明颜色、字体、间距、圆角变量。

## 使用建议

说明推荐用法。

## 禁止事项

说明不要如何使用。
```

## 写作规则

- 写清楚真实组件结构，不写理想但未实现的能力。
- 保持面向使用者，不写实现脚本细节。
- 涉及变量时使用真实变量名。
- 涉及图标时使用真实图标组件名。
- 如果某能力是后续规划，需要明确标注为待补充。

