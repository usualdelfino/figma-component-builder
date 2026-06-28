# figma-component-builder

`figma-component-builder` 是一个用于搭建、扩展和文档化 Figma 设计系统组件的 Codex Skill。它帮助 Codex 在真实 Figma 文件上下文中读取变量、样式、组件和图标资源，先和用户确认组件树，再创建组件、补充变量、生成 Markdown 规范文档，并输出对应的 Figma 规范画布。

这个 Skill 适合用于设计系统工程化、组件库补全、组件规范沉淀，以及 Figma 文件中基础组件的系统化建设。

## 解决什么问题

搭建设计系统组件时，常见问题不是“画一个按钮”这么简单，而是：

- 组件没有复用当前 Figma 文件里的变量、颜色样式、文字样式和效果样式。
- 组件树、变体、状态、尺寸、属性和插槽没有先讨论清楚，写入后返工成本高。
- 图标依赖混乱，业务组件里直接绘制图标，后续无法统一维护。
- 文本节点只手动设置字体和字号，没有绑定现有 Text Style。
- 组件创建完成后缺少 Markdown 使用规范和 Figma 规范画布。
- 新规范画布和已有同类规范页面的视觉风格不一致。
- 缺少完成前的校验清单，容易漏掉变量绑定、图标依赖、组件属性和文档同步。

`figma-component-builder` 用固定流程约束这些环节：先读取现有文件，再确认组件树，然后创建变量和组件，最后同步文档与规范画布。

## 适合什么时候用

当你希望 Codex 完成以下任务时，可以使用这个 Skill：

- 搭建或扩展 Figma 基础组件。
- 基于现有 Figma 变量、样式和组件创建新组件。
- 整理组件树、组件类型、变体、状态、尺寸、属性、插槽和依赖。
- 处理组件中的 Remix Icon 依赖。
- 为组件生成 Markdown 使用规范。
- 为组件生成 Figma 规范画布。
- 为规范画布 Hero 区域生成插画。
- 校验组件是否正确绑定变量、文字样式、图标和规范文档。

## 推荐使用方式

示例提示词：

```text
使用 $figma-component-builder，帮我基于当前 Figma 文件搭建 Button 组件。先读取现有变量、样式和同类规范画布，然后输出组件树给我确认，不要直接写入。
```

```text
使用 $figma-component-builder，为 Input 组件整理组件树、变体、状态和属性，并生成 Markdown 使用规范。
```

```text
使用 $figma-component-builder，扩展当前 Figma 文件里的 Tabs 组件，补齐 hover、active、disabled 状态，并同步规范画布。
```

```text
使用 $figma-component-builder，为 Modal 组件生成 Figma 规范画布，并在 Hero 区域加入适合该组件的插画。
```

## 工作流

这个 Skill 会引导 Codex 按以下顺序工作：

1. **读取项目默认上下文**
   - 如果存在 `references/project-context.md`，先读取默认 Figma 文件、页面节点和项目约定。
   - 当用户没有提供新的 Figma 链接时，优先使用项目默认 Figma 文件。
   - 如果 `project-context.md` 仍包含 `<FIGMA_DESIGN_FILE_URL>`、`<FIGMA_FILE_KEY>` 或 `<FIGMA_COMPONENT_PAGE_NODE_ID>` 占位符，Codex 必须先向用户索要目标 Figma 文件链接或 file key、目标页面或 node id、是否允许写入，以及规范文档输出目录，不能继续读取或写入 Figma。

2. **读取现有 Figma 文件**
   - 检查页面结构、变量集合、文字样式、效果样式、已有组件和图标。
   - 对照已有同类规范画布的布局、背景、卡片、圆角、间距和文字样式。

3. **输出组件树并等待确认**
   - 先整理组件类型、变体、状态、尺寸、属性、插槽、依赖变量和依赖图标。
   - 未获得用户确认前，不直接写入 Figma。

4. **创建或补充组件变量**
   - 组件私有颜色放入组件级变量集合，例如 `Component Colors`。
   - 避免把组件私有颜色混入语义颜色集合。

5. **处理图标依赖**
   - 优先查找当前文件内 `Icon/Remix/*`。
   - 缺失时先补齐 Remix Icon 组件，再在目标组件内引用实例。

6. **写入 Figma 组件**
   - 使用 Auto Layout、Component Set、Component Properties 和变量引用。
   - 文本节点必须绑定已有 Text Style，不能只手动设置 `fontName`、`fontSize` 和 `lineHeight`。

7. **二次确认**
   - 汇报创建或更新的组件、变体、属性、变量、图标依赖和 Figma 节点。
   - 用户确认后再同步规范文档和规范画布。

8. **生成 Markdown 规范文档**
   - 文档放入项目的 `docs/` 文件夹。
   - 内容包括组件用途、属性、变体、状态、使用建议和注意事项。

9. **生成 Figma 规范画布**
   - 参考已有同类规范画布的视觉风格。
   - 使用 Auto Layout，并引用当前文件变量和文字样式。

10. **生成并写入 Hero 插画**
    - 使用 Imagegen 生成组件主题插画。
    - 通过 Figma asset upload 写入规范画布 Hero 区域。

11. **完成校验**
    - 检查变量、组件、图标、Markdown 文档和 Figma 规范画布是否一致。

## 依赖的能力

这个 Skill 通常需要配合以下能力使用：

- **Figma 写入能力**
  - 调用 `use_figma` 前必须加载 `figma-use` Skill。
  - 写入 Figma 时需要传入 `skillNames: "figma-use"`。

- **Imagegen 插画生成能力**
  - 需要生成规范画布 Hero 插画时使用 `imagegen` Skill。
  - 插画生成后再上传到 Figma 并放入画布指定区域。

- **Remix Icon 依赖**
  - 组件内图标优先使用当前文件中的 `Icon/Remix/*` 组件实例。
  - 不建议在业务组件里直接绘制图标。

## 关键原则

- 先读取当前 Figma 文件，不凭空创建组件体系。
- 先讨论组件树，再写入组件。
- 新组件必须引用当前文件已有变量、文字样式、颜色样式、间距变量和圆角变量。
- 组件颜色变量放入组件级颜色集合，不放入语义颜色集合。
- 图标统一使用 Remix Icon 组件实例。
- 规范画布必须使用 Auto Layout，并尽量保留可维护结构。
- 组件内所有文本节点必须绑定当前文件已有 Text Style。
- 新增规范画布必须对照已有同类规范画布，复用关键视觉规则。

## 目录结构建议

如果你把这个 Skill 发布到 GitHub，推荐仓库结构如下：

```text
figma-component-builder/
├─ README.md
├─ SKILL.md
└─ references/
   ├─ project-context.md
   ├─ figma-inspection.md
   ├─ component-tree-template.md
   ├─ component-build-rules.md
   ├─ icon-dependency.md
   ├─ markdown-guideline-template.md
   ├─ spec-canvas-template.md
   ├─ imagegen-illustration-prompt.md
   └─ validation-checklist.md
```

其中 `README.md` 面向 GitHub 用户，`SKILL.md` 和 `references/` 面向 Codex 使用。

## 安装

将 Skill 文件夹复制到 Codex skills 目录：

macOS / Linux:

```bash
mkdir -p ~/.codex/skills
cp -R ./figma-component-builder ~/.codex/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse .\figma-component-builder "$env:USERPROFILE\.codex\skills\"
```

如果设置了 `CODEX_HOME`，可以放到：

```text
$CODEX_HOME/skills/figma-component-builder
```

安装后重启 Codex，再用 `$figma-component-builder` 调用。

## 注意事项

- 这个 Skill 强调“先确认，再写入”，适合对设计系统质量要求较高的场景。
- 如果用户没有确认组件树，不应直接进入 Figma 写入阶段。
- 如果缺少项目默认上下文或 Figma 链接，或者 `project-context.md` 仍是占位模板，需要先确认目标 Figma 文件、目标页面或 node id、写入许可和规范文档输出目录。
- 如果当前文件中缺少 Remix Icon 组件，应先补齐图标依赖。
- 如果没有已有同类规范画布，需要先和用户确认规范画布的视觉基准。

## License

请根据你的发布计划补充许可证，例如 MIT、Apache-2.0 或其他适合你的开源协议。
