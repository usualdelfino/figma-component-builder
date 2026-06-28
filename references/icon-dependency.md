# Icon Dependency

统一图标库使用 Remix Icon。

组件内部不得直接绘制、新建或粘贴临时图标。

## 处理顺序

1. 先读取当前 Figma 文件内已有的 `Icon/Remix/*` 图标组件。
2. 如果所需图标已存在，组件只通过实例引用该图标组件。
3. 如果所需图标不存在，先从 Remix Icon 官方资源获取对应 SVG。
4. 将 SVG 按当前文件图标组件规范写入图标组件区。
5. 命名为 `Icon/Remix/{icon-name}`。
6. 再回到目标组件中，通过嵌套实例引用该图标组件。

## Remix Icon 获取规则

优先使用官方来源：

- Remix Icon 官方网站
- Remix Icon 官方 GitHub 仓库
- 项目中已安装的 `remixicon` 包

下载或读取 SVG 后，需要先整理为图标组件，再进入业务组件搭建。

## 图标组件约束

- 图标 frame 保持透明。
- 不给整个图标画框添加颜色。
- 只对 SVG path / vector 设置图标颜色。
- 默认尺寸建议为 `24x24`。
- 图标颜色不要写死为按钮、表单、导航等组件状态色。
- 组件内通过实例覆盖或组件变量控制图标颜色。
- 不把图标合集放进非图标类组件规范画布，除非用户明确要求整理图标组件库。

## 业务组件引用规则

业务组件中只引用图标组件实例：

```txt
Icon/Remix/add-line
Icon/Remix/arrow-right-line
Icon/Remix/loader-4-line
```

不要在业务组件中：

- 粘贴 SVG path
- 重新绘制图标
- 给图标外层 frame 设置状态色
- 把图标作为一次性装饰元素

