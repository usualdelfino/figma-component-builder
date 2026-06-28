# Spec Canvas Template

规范画布应参考当前文件已有规范画布风格。

## 画布结构

```txt
{ComponentName} 组件规范
├─ Hero
│  ├─ 左侧：组件名称、简介、关键信息
│  └─ 右侧：Imagegen 生成的组件插画
├─ 组件解释
├─ 组件结构
├─ 组件预览
│  ├─ 基础组件实例
│  ├─ 常用组合实例
│  └─ 可切换变体的实例
├─ 尺寸与间距
├─ 颜色变量
├─ 类型与状态
├─ 使用场景
├─ 禁止事项
└─ 全部组件内容
   ├─ Component Set
   └─ Related Component Set
```

## 画布规则

- 使用 Auto Layout。
- 使用当前文件变量控制颜色、间距、圆角。
- 使用当前文件文字样式。
- 不手动写死大面积颜色，除非当前文件没有对应变量。
- 创建前必须选定一个已有同类规范画布作为样式基准，优先使用最近创建且结构完整的组件规范画布。
- 新规范画布必须对齐样式基准的关键容器样式：
  - 根画布 fill。
  - Hero 区 fill，包括渐变类型、渐变 stops 和方向。
  - Main Content fill。
  - Section Header、Section Note、Card、Preview Card、Instance Stage 的 fill、stroke、radius、padding 和 gap。
- 如果基准画布使用渐变、图片或非变量 paint，不要用语义色近似替代，应复制 paint 对象。
- 组件预览区必须放真实组件实例。
- 全部组件内容区放组件集本体。
- 图标组件合集默认不放入该画布。
- Hero 插画为 raster image，由 Imagegen 生成后上传到 Figma。

## 规范画布校验

创建后必须用脚本对比新画布与样式基准，至少检查：

- 根画布 fill 类型与绑定变量。
- Hero fill 类型；若为渐变，需要检查同为 `GRADIENT_*`。
- Main Content fill 类型与绑定变量。
- Section/Card/Preview 容器的文字样式、圆角、描边和背景变量。
- 预览区是否使用真实组件实例，且全部组件内容区是否包含组件集本体。

## 推荐内容区

组件解释：

- 用途
- 适用场景
- 不适用场景

组件结构：

- 容器
- 文案
- 图标
- 状态层
- 插槽

组件预览：

- 基础实例
- 带图标实例
- 组合实例

尺寸与间距：

- Size
- Height
- Padding
- Gap
- Radius
- Typography

颜色变量：

- Container
- Content
- Border
- State

全部组件内容：

- 主组件集
- 组合组件集
- 相关基础组件
