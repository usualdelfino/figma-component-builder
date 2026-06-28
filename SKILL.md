---
name: figma-component-builder
description: Use when building, extending, or documenting Figma design system components. This skill covers reading existing Figma variables/styles/components, discussing and confirming component trees, creating component variables and component sets, handling Remix Icon dependencies, generating Markdown usage docs, generating Figma specification canvases with auto layout, and adding Imagegen illustrations.
metadata:
  short-description: Build and document Figma design system components
---

# Figma Component Builder

用于搭建设计系统基础组件，包括组件分析、组件树整理、Figma 组件写入、Markdown 规范文档、Figma 规范画布，以及组件插画生成。

## 触发场景

当用户提出以下任务时使用本 skill：

- 搭建或扩展 Figma 基础组件
- 整理组件树、组件类型、变体、属性
- 基于现有 Figma 文件变量和样式搭建组件
- 生成组件使用规范 Markdown
- 生成组件规范画布
- 为组件规范画布生成插画
- 处理组件内图标依赖，尤其是 Remix Icon

## 必须配合的 skill

涉及 Figma 写入时：

- 调用 `use_figma` 前，必须先加载 `figma-use` skill。
- 写入 Figma 时传入 `skillNames: "figma-use"`。

涉及插画生成时：

- 使用 `imagegen` skill。
- 插画生成后，通过 Figma asset upload 写入规范画布 hero 区域。

## 核心原则

1. 先阅读当前 Figma 文件，不凭空创建体系。
2. 先讨论组件树，再写入组件。
3. 组件写入后需要二次确认，再同步规范文档和规范画布。
4. 组件必须引用当前文件内已有变量、文字样式、颜色样式、间距变量和圆角变量。
5. 组件颜色变量放入组件级颜色集合，不放入语义颜色集合。
6. 图标统一使用 Remix Icon 组件实例，不在业务组件内直接绘制图标。
7. 规范画布必须使用自动布局，并尽量保留可维护结构。
8. 规范画布右侧插画通过 Imagegen 生成，再写入 Figma。
9. 组件内所有文本节点必须绑定当前文件已有文字样式，即 `textStyleId` 不能为空；不能只手动设置 `fontName`、`fontSize` 和 `lineHeight`。
10. 新增规范画布必须先对照已有同类规范画布，复用根画布、Hero、Main Content、卡片和 Section 的关键填充、描边、圆角、间距和文字样式，不能只按语义变量自行近似。
11. 如果用户没有提供 Figma 链接，且 [project-context.md](references/project-context.md) 中仍包含 `<FIGMA_DESIGN_FILE_URL>`、`<FIGMA_FILE_KEY>` 或 `<FIGMA_COMPONENT_PAGE_NODE_ID>` 占位符，必须先提示用户提供目标 Figma 文件链接或 file key、目标页面或 node id、是否允许写入，以及规范文档输出目录；获得这些信息前不要继续读取或写入 Figma。

## 标准工作流

0. **读取项目默认上下文**
   - 如果存在 [project-context.md](references/project-context.md)，先读取里面的默认 Figma 文件、页面节点和本项目约定。
   - 当用户未提供新的 Figma 链接时，优先使用项目默认 Figma 文件。
   - 如果 [project-context.md](references/project-context.md) 仍是占位模板，必须先向用户索要目标 Figma 文件链接或 file key、目标页面或 node id、写入许可和规范文档输出目录；不要猜测这些信息。

1. **读取现有 Figma 文件**
   - 读取页面结构、变量集合、文字样式、效果样式、已有组件和已有图标。
   - 读取已有同类规范画布的根画布、Hero、Main Content、Section、Card 的填充、描边、圆角、间距和文字样式，用作后续规范画布基准。
   - 细节见 [figma-inspection.md](references/figma-inspection.md)。

2. **输出组件树并等待确认**
   - 先整理组件类型、变体、状态、尺寸、属性、插槽、依赖变量和依赖图标。
   - 模板见 [component-tree-template.md](references/component-tree-template.md)。

3. **创建或补充组件变量**
   - 组件私有颜色放入组件级变量集合，例如 `Component Colors`。
   - 细节见 [component-build-rules.md](references/component-build-rules.md)。

4. **处理图标依赖**
   - 先查找当前文件内 `Icon/Remix/*`。
   - 缺失时先补齐 Remix Icon 组件，再在目标组件内引用实例。
   - 细节见 [icon-dependency.md](references/icon-dependency.md)。

5. **写入 Figma 组件**
   - 使用 Auto Layout、Component Set、Component Properties 和变量引用。
   - 文本节点必须使用已有 Text Style 的 `textStyleId`，再绑定颜色变量；设置文字样式后需要重新确认颜色变量没有被样式覆盖。
   - 细节见 [component-build-rules.md](references/component-build-rules.md)。

6. **二次确认**
   - 汇报创建或更新的组件、变体、属性、变量、图标依赖和 Figma 节点。
   - 用户确认后再同步规范。

7. **生成 Markdown 规范文档**
   - 文档放入项目的 `docs/` 文件夹。
   - 模板见 [markdown-guideline-template.md](references/markdown-guideline-template.md)。

8. **生成 Figma 规范画布**
   - 参考已有规范画布的排版、层级和视觉风格。
   - 必须使用 Auto Layout，并引用当前文件变量和文字样式。
   - 必须对齐已有同类规范画布的根背景、Hero 背景、Main Content 背景和卡片样式。
   - 模板见 [spec-canvas-template.md](references/spec-canvas-template.md)。

9. **生成并写入 Hero 插画**
   - 使用 Imagegen 生成适合当前组件的 raster illustration。
   - 上传到 Figma，放入规范画布 hero 右侧。
   - 提示词规则见 [imagegen-illustration-prompt.md](references/imagegen-illustration-prompt.md)。

10. **完成校验**
    - 按 [validation-checklist.md](references/validation-checklist.md) 检查变量、组件、图标、文档和规范画布。

## 输出风格

- 与用户沟通时使用中文。
- 阶段性输出要短，只说明当前读取到什么、下一步准备做什么、哪些地方需要确认。
- 不要一次性把所有变量和样式完整贴出，只输出和当前组件决策相关的内容。
- 未获得用户确认前，不要直接进入 Figma 写入阶段。
