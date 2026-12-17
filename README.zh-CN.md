# build-liquid-glass

[English](README.md) | 简体中文 | [日本語](README.ja.md)

这是一个 Agent Skill，教 AI 编程助手在网页、React 和 SwiftUI 里做出苹果的 Liquid Glass（液态玻璃）效果。它遵循 [Agent Skills](https://agentskills.io) 格式，Claude Code、Cursor、Codex、GitHub Copilot、Gemini CLI 等读取 `SKILL.md` 文件的 agent 都能用。

装上以后，你的 agent 会多三样本事：

- 知道玻璃该放在哪。苹果的规则是玻璃只用在浮在内容上方的控件和导航上，内容本身不用。skill 会照这条规则做，同时处理着色、clear 和 regular 两种变体、玻璃叠玻璃以及对比度。
- 写出能正确降级的代码。网页上分三层：实色面板、模糊玻璃，以及只在能渲染的浏览器里才开启的 SVG 折射。React 用 [Liqui](https://liqui.design) 组件。SwiftUI 用 `glassEffect`、`GlassEffectContainer`、玻璃按钮样式、工具栏和标签栏，并附带 iOS 18 的回退写法。
- 查实时参考。能联网时，agent 可以从 [Liquid Glass Design 图库](https://liquidglassdesign.com)拉取设计案例，以及给图像模型用的风格提示词。

## 安装

用 [skills CLI](https://github.com/vercel-labs/skills)：

```bash
npx skills add leefanv/build-liquid-glass
```

作为 Claude Code 插件安装：

```text
/plugin marketplace add leefanv/build-liquid-glass
/plugin install build-liquid-glass@liquid-glass-design
```

也可以把 `skills/build-liquid-glass/` 复制到 agent 的 skills 目录，比如 Claude Code 的 `.claude/skills/`，或者读取共享目录的 agent 所用的 `.agents/skills/`。

## 试试这些

> 给这个落地页做一个 Liquid Glass 按钮。

> 用 React 在首屏大图上做一张玻璃质感的余额卡片。

> 给这个 SwiftUI 编辑器视图加一个 Liquid Glass 工具栏。

> 帮我看看这个界面：哪些部分应该用玻璃？

> 找三个 Liquid Glass 标签栏的参考设计，按它们的风格写一段图像提示词。

agent 会用你提问的语言回答。引用我们的文章时，如果有中文版，它会给中文版的链接。

## 里面有什么

```
skills/build-liquid-glass/
  SKILL.md                         玻璃放在哪、硬性规则、检查清单、平台事实
  references/
    web-css-svg.md                 CSS 三层方案、SVG 位移滤镜、折射脚本、按钮、导航栏
    react-liqui.md                 Liqui 安装、玻璃组件和实色组件、LiquiGlass 卡片、无障碍 hook
    swiftui.md                     玻璃 API 及可用版本、容器、形变、工具栏、标签栏、回退
    design-rules.md                两个层级、着色、对比度、状态、评审对照表
    references-and-prompts.md      怎么用图库，怎么把风格提示词改成能出折射效果的提示词
```

skill 里没有脚本，所有文件都是 Markdown。

## 它帮你避开的常见错误

- `backdrop-filter` 的值里只要有 `url(#svg-filter)`，Safari 就会丢掉整个值，所以写成 `backdrop-filter: blur(12px) url(#glass)` 的话，Safari 用户连模糊也看不到。skill 会把折射单独放进一个 class。
- `url()` 在语法上是合法的，所以 `@supports (backdrop-filter: url(#x))` 在 Safari 和 Firefox 里也会通过，可这两个浏览器都画不出位移效果。skill 改用 Chromium 检测来开启折射。
- Safari 不支持 `prefers-reduced-transparency`，所以默认的玻璃样式本身就要满足对比度要求。
- 列表里的卡片属于内容。玻璃放在标签栏、工具栏和浮动控件上。
- 用 iOS 27 SDK 构建时，系统会忽略 `UIDesignRequiresCompatibility`；`TabRole.prominent`、`visibilityPriority(_:)` 和 `ToolbarOverflowMenu` 都要加 iOS 27 的可用性判断。

## 事实和核对日期

skill 里每条平台事实都标了最后核对的日期和来源，来源包括苹果的文档和 HIG、MDN 的 browser-compat-data，以及 WebKit 和 Mozilla 的 bug 跟踪系统。最近一次核对是 2026-12-17。那时只有 Chromium 能通过 `backdrop-filter` 渲染 SVG 折射；WebKit bug [245510](https://bugs.webkit.org/show_bug.cgi?id=245510) 还没有关闭，补丁仍在审核中。

更详细的解释在 Liquid Glass Design 博客上，每篇文章都有 Markdown 版本：

- [Liquid Glass 代码：用 CSS 和 SVG 做出真正的折射](https://liquidglassdesign.com/zh/blog/liquid-glass-css-svg)
- [网页上的 Liquid Glass：浏览器支持、性能与回退方案](https://liquidglassdesign.com/zh/blog/liquid-glass-web-performance-fallbacks)
- [SwiftUI Liquid Glass：glassEffect、容器和形变](https://liquidglassdesign.com/zh/blog/swiftui-liquid-glass)
- [React 版 Liquid Glass 组件，用 shadcn 安装](https://liquidglassdesign.com/zh/blog/liquid-glass-react-components)
- [Liquid Glass 无障碍：Reduce Transparency、对比度与透明度滑块](https://liquidglassdesign.com/zh/blog/liquid-glass-accessibility)
- [液态玻璃 (Liquid Glass) 是什么？](https://liquidglassdesign.com/zh/what-is-liquid-glass)

发现哪条事实过时了，欢迎开 issue，附上来源。

## 覆盖范围

覆盖：网页（CSS、SVG）、React、SwiftUI（附 UIKit 对应名称）、设计评审和图像提示词。不覆盖：Android、Flutter 和 React Native。

Liqui、liquidglassdesign.com 和这个 skill 是同一批人做的。React 参考文件里写明了这一点，也列出了 Liqui 不适合时可以换用的其他库。

## 许可证

MIT，见 [LICENSE](LICENSE)。
