# uidesign-qa-review

**AIGC-Xavier · UI 设计走查技能**

对照设计稿检查开发页面、截图或前端源码，将视觉还原偏差整理成有证据、可定位、便于开发修复的问题清单。

关注布局、尺寸、间距、圆角、字体、颜色和状态表现，忽略文案措辞、真实数据及图片主题的差异。

## 三种使用方式

| 输入材料 | 检查方式 | 交付重点 |
| --- | --- | --- |
| 设计稿＋实现截图 | 在相同尺度和状态下进行视觉对照 | 差异位置、截图证据和修正方向 |
| 设计稿＋页面链接 | 访问页面并采集对应状态，再与设计比对 | 页面与状态覆盖、视觉问题、无法检查的项目 |
| 设计稿＋前端源码 | 定位组件与样式来源，对照设计属性；能够运行时核验实际画面 | 文件与行号、组件或变量、偏差原因和修复位置 |

三种方式可以组合使用，适合设计验收、前端开发自查，以及修复后的回归检查。

## 核心能力

- **视觉还原检查**：检查容器布局、控件尺寸、字体层级、颜色、边框、圆角、阴影与图标样式。
- **源码定位**：将设计区域对应到页面组件、样式文件和设计变量，定位真正生效的代码。
- **样式追踪**：检查继承、优先级、组件变体、主题覆盖、断点及条件分支，避免只看某条样式声明就下结论。
- **多状态对照**：按需覆盖浅深色、焦点、悬停、禁用、加载、异常及浮层状态。
- **证据分级**：区分浏览器渲染确认、源码静态确认与待验证项，不把未运行的代码审查当作完整视觉验收。
- **开发交付**：提供影响程度、设计与实现差异、代码位置及修正方向；相同原因的问题合并记录。

## 走查维度

| 维度 | 具体检查内容 |
| --- | --- |
| 布局与对齐 | 页面结构、容器宽度与栏宽比例、水平和垂直对齐、并列项目的分布 |
| 尺寸与间距 | 控件宽高、横纵间隔、内容区边距，以及卡片和列表项的内边距 |
| 字体与排版 | 分别检查标题、正文、辅助文字的字体、字号、字重、行高和对齐方式 |
| 色彩与填充 | 页面及组件背景、各层级文字、图标、分割线、边框、按钮和标签填充色 |
| 圆角与形态 | 卡片、按钮、输入框、图片容器的边角，以及圆角与组件尺寸的关系 |
| 叠放与效果 | 元素前后关系、阴影、投影、背景模糊及遮罩表现 |
| 图标规格 | 图标尺寸、实际占用范围、线条粗细、颜色及与文字的对齐 |

检查需在对应的主题和状态下进行。文案和图片主题差异不作为还原问题，图片容器的比例、裁切和布局仍在检查范围内。

## 工作流程

1. **确定基准**：确认设计版本、目标页面、视口、主题与检查状态。
2. **取得材料**：读取设计和实现截图；提供源码时定位路由、组件及依赖的样式。
3. **逐层比对**：先检查页面结构，再检查组件几何、文字、色彩与状态表现。
4. **核验原因**：追踪适用样式；具备运行条件时，用浏览器截图和计算样式确认最终效果。
5. **整理报告**：按影响排序，提供证据和代码定位，列明阻塞与未覆盖范围。
6. **修复复查**：沿用问题编号，记录已修正、仍存在或无法复测的结果。

## 快速安装

先安装 Git，再在终端执行对应命令（适用于 macOS、Linux 或 Windows WSL）。

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/AIGC-Xavier/uidesign-qa-review.git "${CODEX_HOME:-$HOME/.codex}/skills/uidesign-qa-review"
```

安装后新建对话，输入 `$uidesign-qa-review` 并附上设计稿、页面链接或源码路径。

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/AIGC-Xavier/uidesign-qa-review.git "$HOME/.claude/skills/uidesign-qa-review"
```

安装后输入 `/uidesign-qa-review` 并附上走查材料。技能会在本机的各个项目中可用，详见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

下方示例采用 Codex 的 `$uidesign-qa-review` 写法；在 Claude Code 中改用 `/uidesign-qa-review` 即可。

## 使用示例

### 截图对照

```text
使用 $uidesign-qa-review 对比这两张截图。
第一张是设计稿，第二张是开发页面。忽略文案和图片内容差异，
检查颜色、字号、间距、圆角与布局，输出开发可执行的问题清单。
```

### 页面与多状态走查

```text
使用 $uidesign-qa-review 检查这个测试页面与 Figma 设计。
对齐视口与主题，覆盖默认、已输入、加载、错误及浮层状态。
记录无法触发的状态，并输出带内嵌证据图、可直接转发的 PDF 报告。
```

### 前端源码与设计稿比对

```text
使用 $uidesign-qa-review 检查当前项目中指定页面或组件的源码，
与我提供的 Figma 设计稿进行比对。
定位实际使用的组件、样式、主题变量及响应式规则，
检查布局、按钮尺寸、输入框高度、字体、间距、圆角和状态样式。
能启动预览时再验证实际画面；不能运行的部分标明只做了静态检查。
每条问题给出文件与行号、设计依据、实现差异和具体修正方向。
本次先输出报告，不修改代码。
```

### 修复后复查

```text
使用 $uidesign-qa-review 复查这批已修复问题。
对照原问题编号、设计稿和当前源码，检查相关页面及浅深色状态，
记录哪些已修正、哪些仍存在、哪些缺少测试条件。
```

## 报告内容

- **检查概况**：设计基准、实现版本、环境、检查方式及覆盖范围。
- **问题统计**：确认问题数量、影响程度分布；区分渲染确认与源码确认。
- **问题明细**：位置、状态、设计表现、实现表现、证据与修正建议。
- **代码定位**：提供源码时，附文件与行号、组件、选择器或变量及受影响范围。
- **待验证事项**：无法访问、无法运行、状态无法触发或证据不足的部分。

需要独立转发的 PDF 或 Word 报告时，要求把证据图片嵌入文件，避免转发后图片丢失。

## 特殊检查规则

- **同步核对设计规范**：提供设计规范或 Design Token 文档时，一并检查实现是否符合要求，并在问题中标明具体条目或变量。
- **谨慎判断拍照色差**：屏幕拍照可能受角度和光线影响，降低颜色判断精度；轻微差异需用直接截图或样式属性复核。
- **合并重复问题**：同一原因造成的多处偏差合并为一条“全局性问题”，列明已确认的影响范围，避免重复计数。
- **只列确认的偏差**：问题清单不罗列“检查通过”的维度；检查范围与待验证项分别说明。

## 工具与范围

这是供 AI 助手使用的工作指令，不附带浏览器、Figma 连接器、源码运行环境或文档生成器。页面访问、源码读取、预览启动和文档导出取决于所用工具与权限。

走查默认不修改代码和设计稿；用户要求修复时才执行对应修改。源码静态检查不能证明最终渲染效果，视觉报告也不能替代完整业务测试。仅有截图时，不把目测估计写成精确测量。

---

# English

# uidesign-qa-review

**AIGC-Xavier · UI design review skill**

Compare a developed page, screenshots, or frontend source code against the design mockups, and turn visual-fidelity gaps into an evidence-backed, locatable issue list that developers can fix.

It focuses on layout, sizing, spacing, border radius, typography, colour and state presentation, and ignores copy wording, real data and image subject matter.

Reports are delivered in Chinese.

## Three ways to use it

| Input | How it is checked | What the delivery focuses on |
| --- | --- | --- |
| Design mockups + implementation screenshots | Visual comparison at the same scale and state | Where the differences are, screenshot evidence, and how to fix them |
| Design mockups + page link | Visit the page, capture the matching states, then compare with the design | Page and state coverage, visual issues, and items that could not be checked |
| Design mockups + frontend source | Locate the component and style source, compare against the design properties; verify the actual rendering when it can run | File and line numbers, components or variables, why the difference exists, and where to fix it |

The three ways can be combined. Suitable for design acceptance, frontend self-checks, and regression checks after fixes.

## Core capabilities

- **Visual-fidelity check**: container layout, control sizes, type hierarchy, colours, borders, border radius, shadows and icon styles.
- **Source location**: map a design area to its page component, style file and design variables to find the code that actually applies.
- **Style tracing**: check inheritance, specificity, component variants, theme overrides, breakpoints and conditional branches, instead of judging from a single style declaration.
- **Multi-state comparison**: cover light/dark themes, focus, hover, disabled, loading, error and overlay states as needed.
- **Evidence grading**: distinguish browser-rendering confirmation, static source confirmation and items still to verify; do not present an unrun code review as a complete visual acceptance.
- **Developer handoff**: impact level, design-vs-implementation differences, code location and fix direction; issues with the same cause are recorded together.

## Review dimensions

| Dimension | What is checked |
| --- | --- |
| Layout & alignment | Page structure, container and column widths, horizontal and vertical alignment, distribution of side-by-side items |
| Sizes & spacing | Control width and height, horizontal and vertical gaps, content-area margins, and padding inside cards and list items |
| Typography | Font, size, weight, line height and alignment, checked separately for headings, body and supporting text |
| Colour & fill | Page and component backgrounds, text at each level, icons, dividers, borders, button and tag fills |
| Radius & shape | Corners of cards, buttons, inputs and image containers, and how radius relates to component size |
| Stacking & effects | Element order, shadows, background blur and mask rendering |
| Icon specs | Icon size, actual occupied area, stroke weight, colour and alignment with text |

Checks must be done in the matching theme and state. Copy and image-subject differences are not fidelity issues, but an image container's ratio, cropping and layout are still in scope.

## Workflow

1. **Set the baseline**: confirm the design version, target page, viewport, theme and states to check.
2. **Gather materials**: read the design and implementation screenshots; when source is provided, locate the routes, components and styles they depend on.
3. **Compare layer by layer**: check page structure first, then component geometry, text, colour and state presentation.
4. **Verify the cause**: trace the styles that apply; when it can run, confirm the final result with browser screenshots and computed styles.
5. **Write up the report**: order by impact, give evidence and code locations, and list blocking and uncovered items.
6. **Re-check after fixes**: reuse the issue numbers and record what is fixed, what remains, or what could not be retested.

## Quick install

Install Git first, then run the matching commands in a terminal (macOS, Linux or Windows WSL).

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/AIGC-Xavier/uidesign-qa-review.git "${CODEX_HOME:-$HOME/.codex}/skills/uidesign-qa-review"
```

After installation, start a new conversation and type `$uidesign-qa-review` with the design mockups, page link or source path attached.

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/AIGC-Xavier/uidesign-qa-review.git "$HOME/.claude/skills/uidesign-qa-review"
```

After installation, type `/uidesign-qa-review` with the review materials attached. The skill is available across projects on this machine; see the [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

The examples below use Codex's `$uidesign-qa-review` form; in Claude Code, use `/uidesign-qa-review` instead.

## Usage examples

### Screenshot comparison

```text
Use $uidesign-qa-review to compare these two screenshots.
The first is the design mockup, the second is the developed page. Ignore copy and image-content differences,
check colours, font sizes, spacing, border radius and layout, and output an actionable issue list for developers.
```

### Page and multi-state review

```text
Use $uidesign-qa-review to check this test page against the Figma design.
Align viewport and theme, and cover the default, filled, loading, error and overlay states.
Record the states that cannot be triggered, and output a PDF report with embedded evidence images that can be forwarded as-is.
```

### Frontend source vs design mockup

```text
Use $uidesign-qa-review to check the source of the specified page or component in the current project
against the Figma design I provided.
Locate the components, styles, theme variables and responsive rules actually used,
and check layout, button sizes, input heights, fonts, spacing, border radius and state styles.
Verify the actual rendering when a preview can run; mark the parts that cannot run as static-only checks.
For each issue, give the file and line number, the design basis, the implementation difference and a concrete fix direction.
Output the report only this time; do not change code.
```

### Re-check after fixes

```text
Use $uidesign-qa-review to re-check this batch of fixed issues.
Against the original issue numbers, the design mockups and the current source, check the affected pages and light/dark states,
and record what is fixed, what remains, and what lacks test conditions.
```

## Report contents

- **Review overview**: design baseline, implementation version, environment, how it was checked, and coverage.
- **Issue counts**: number of confirmed issues and their impact distribution; rendering-confirmed vs source-confirmed.
- **Issue details**: location, state, design presentation, implementation presentation, evidence and fix suggestions.
- **Code locations**: when source is provided, file and line numbers, components, selectors or variables, and the affected scope.
- **Items to verify**: parts that could not be accessed, could not run, could not trigger a state, or lacked evidence.

When a PDF or Word report needs to be forwarded on its own, ask for the evidence images to be embedded in the file so they are not lost in forwarding.

## Special review rules

- **Check against the design spec too**: when a design spec or Design Token document is provided, check whether the implementation follows it as well, and cite the specific item or variable in the issue.
- **Be careful judging colour from photos**: photos of a screen can be affected by angle and lighting, which lowers colour-judgement accuracy; slight differences need to be re-checked with a direct screenshot or style values.
- **Merge duplicate issues**: several deviations with the same cause are merged into one "global issue" listing the confirmed affected scope, instead of counting them repeatedly.
- **List only confirmed deviations**: the issue list does not enumerate dimensions that passed; the checked scope and the items to verify are stated separately.

## Tools and scope

These are working instructions for an AI assistant; no browser, Figma connector, source runtime or document generator is bundled. Page access, source reading, preview startup and document export depend on the tools and permissions in use.

By default the review does not change code or design mockups; it only makes the changes the user asks for. Static source checks cannot prove the final rendered result, and a visual report cannot replace a full functional test. With screenshots only, do not write estimated measurements as exact figures.
