# Project Context

这是当前项目的默认上下文模板。使用本 skill 处理当前设计系统时，如果用户没有提供新的 Figma 链接，且本文件仍然保留占位符，必须先向用户索要目标 Figma 文件信息，不能继续读取或写入 Figma。

## 默认 Figma 文件

设计系统文件：

```txt
<FIGMA_DESIGN_FILE_URL>
```

File key：

```txt
<FIGMA_FILE_KEY>
```

默认组件页面节点：

```txt
<FIGMA_COMPONENT_PAGE_NODE_ID>
```

## 必填信息规则

如果上面的任意值仍为占位符，或者用户没有提供新的 Figma 链接，AI 必须先询问用户并获得以下信息后才能继续：

- 目标 Figma 文件链接，或 file key。
- 组件所在页面或目标 node id。
- 是否允许写入该 Figma 文件。
- 规范文档输出目录，例如 `docs/`。

不要猜测 Figma 文件、file key、node id 或写入位置。

## 当前项目约定

- 基础组件默认写入 `组件` 页面。
- 搭建组件前先读取当前文件内变量、样式、组件和图标。
- 组件颜色变量放入组件级颜色集合，例如 `Component Colors`。
- 图标统一使用 Remix Icon 组件实例。
- 规范文档写入当前项目的 `docs/` 文件夹。
- 规范画布参考当前 Figma 文件已有规范页的排版风格。

## 覆盖规则

- 如果用户提供了新的 Figma 链接，以用户提供的链接为准。
- 如果当前 skill 被复制到其他项目，需要更新本文件中的占位符，或在每次任务开始时向用户询问目标 Figma 信息。
