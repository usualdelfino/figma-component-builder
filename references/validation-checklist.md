# Validation Checklist

完成前检查：

- 是否读取了当前 Figma 文件变量和样式
- 是否读取并选定已有同类规范画布作为样式基准
- 是否先输出组件树并获得确认
- 是否使用组件级颜色变量
- 是否引用了字体、间距、圆角变量
- 组件内所有文本节点的 `textStyleId` 是否均不为空
- 设置文字样式后，文本颜色变量绑定是否仍然正确
- 是否避免了冗余变体
- 是否使用 Component Properties 管理可配置内容
- 是否通过 Remix Icon 组件实例引用图标
- 是否没有在组件内部直接创建临时图标
- 是否保证纯图标类组件为正方形
- 是否生成了 Markdown 规范文档
- 是否生成了 Figma 规范画布
- 规范画布是否使用 Auto Layout
- 规范画布是否引用变量和文字样式
- 规范画布根画布、Hero、Main Content 的背景是否与样式基准一致
- 如果样式基准 Hero 使用渐变，新规范画布是否复制了渐变 paint，而不是用语义色近似
- 规范画布 Card、Section Note、Preview Card、Instance Stage 是否对齐样式基准的 fill、stroke、radius、padding 和 gap
- Hero 插画是否已替换为 Imagegen 生成图
- 组件预览区是否使用真实实例
- 全部组件内容区是否包含组件集本体

## 汇报格式

```md
已完成：
- Figma 组件：...
- 组件变量：...
- 图标依赖：...
- Markdown 文档：...
- Figma 规范画布：...

已验证：
- ...

需要后续确认：
- ...
```
