# Component Tree Template

写入 Figma 前，必须先输出组件树，并等待用户确认。

## 组件树需要包含

- 组件名称
- 组件用途
- 搭建优先级
- 类型 Type
- 变体 Variant
- 状态 State
- 尺寸 Size
- 属性 Properties
- 插槽 Slots
- 依赖图标
- 依赖变量
- 是否需要新增组件变量

## 推荐格式

```txt
ComponentName
├─ Purpose
│  └─ ...
├─ Priority
│  ├─ P0: ...
│  ├─ P1: ...
│  └─ P2: ...
├─ Type
│  ├─ ...
├─ Variant
│  ├─ ...
├─ State
│  ├─ ...
├─ Size
│  ├─ ...
├─ Properties
│  ├─ Label
│  ├─ Icon instance
│  ├─ Show left icon
│  ├─ Show right icon
│  └─ ...
├─ Slots
│  ├─ ...
├─ Icon Dependencies
│  ├─ Icon/Remix/...
└─ Tokens
   ├─ Color
   ├─ Typography
   ├─ Spacing
   └─ Radius
```

## 优先级建议

P0 是必须先搭建的内容：

- 常用类型
- 常用尺寸
- 基础状态
- 核心属性
- 必要变量

P1 是高频但可以第二步补充的内容：

- 组合组件
- 加载状态
- 更复杂插槽
- 业务常见场景

P2 是低频或后续扩展内容：

- 特殊场景
- 复杂动效
- 高风险操作专用样式
- 平台差异细节

