# build-liquid-glass

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

An agent skill for building Apple's Liquid Glass look on the web, in React and in SwiftUI. It follows the [Agent Skills](https://agentskills.io) format, so it works with Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI and the other agents that read `SKILL.md` files.

It gives your agent three things:

- Where glass belongs. Apple's rule is glass for the controls and navigation that float above content, never for the content itself. The skill applies it, along with the rules for tint, the clear and regular variants, glass on glass and contrast.
- Code that degrades correctly. On the web that means a solid tier, a blur tier, and SVG refraction that only switches on in browsers that draw it. In React it uses [Liqui](https://liqui.design) components. In SwiftUI it uses `glassEffect`, `GlassEffectContainer`, glass button styles, toolbars and tab bars, with iOS 18 fallbacks.
- Live references. When it has network access, the agent can pull example designs and image-model style prompts from the [Liquid Glass Design gallery](https://liquidglassdesign.com).

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add leefanv/build-liquid-glass
```

As a Claude Code plugin:

```text
/plugin marketplace add leefanv/build-liquid-glass
/plugin install build-liquid-glass@liquid-glass-design
```

Or copy `skills/build-liquid-glass/` into your agent's skills folder, such as `.claude/skills/` for Claude Code or `.agents/skills/` for agents that read the shared folder.

## Try it

> Make a Liquid Glass button for this landing page.

> Build a glass balance card in React over the hero photo.

> Add a Liquid Glass toolbar to this SwiftUI editor view.

> Review this screen: which parts should be glass?

> Find three Liquid Glass tab bar references and write an image prompt in their style.

The agent answers in the language you write in. When it links one of our articles, it uses the Chinese, Japanese or Hindi version if there is one.

## What's inside

```
skills/build-liquid-glass/
  SKILL.md                         where glass goes, hard rules, checklist, platform facts
  references/
    web-css-svg.md                 three CSS tiers, SVG displacement filter, refraction script, button, nav bars
    react-liqui.md                 Liqui install, glass vs solid components, LiquiGlass cards, accessibility hooks
    swiftui.md                     glass APIs with availability, containers, morphing, toolbars, tab bars, fallbacks
    design-rules.md                the two layers, tint, contrast, states, a review table
    references-and-prompts.md      using the gallery and turning style prompts into refraction prompts
```

The skill contains no scripts. Every file is Markdown.

## Common mistakes it avoids

- Safari drops the whole `backdrop-filter` value when it contains `url(#svg-filter)`, so `backdrop-filter: blur(12px) url(#glass)` leaves Safari users with no blur at all. The skill keeps refraction in a separate class.
- `@supports (backdrop-filter: url(#x))` passes in Safari and Firefox because `url()` is valid syntax, even though neither draws the displacement. The skill switches refraction on from a Chromium check instead.
- `prefers-reduced-transparency` does nothing in Safari, so the default glass has to pass contrast without it.
- Cards in a list are content. Glass goes on the tab bar, the toolbar and the floating controls.
- Building with the iOS 27 SDK ignores `UIDesignRequiresCompatibility`, and `TabRole.prominent`, `visibilityPriority(_:)` and `ToolbarOverflowMenu` need iOS 27 availability checks.

## Facts and dates

Every platform fact in the skill carries the date it was last checked and a source: Apple's documentation and HIG, MDN's browser-compat-data, and the WebKit and Mozilla bug trackers. The current pass was on 2026-12-17. At that point SVG refraction through `backdrop-filter` rendered only in Chromium; WebKit bug [245510](https://bugs.webkit.org/show_bug.cgi?id=245510) was still open, with patches under review.

The longer explanations behind the skill are on the Liquid Glass Design blog, each also available as Markdown:

- [Liquid Glass code in CSS and SVG](https://liquidglassdesign.com/blog/liquid-glass-css-svg)
- [Liquid Glass on the web: support, performance, fallbacks](https://liquidglassdesign.com/blog/liquid-glass-web-performance-fallbacks)
- [SwiftUI Liquid Glass](https://liquidglassdesign.com/blog/swiftui-liquid-glass)
- [Liquid Glass components for React](https://liquidglassdesign.com/blog/liquid-glass-react-components)
- [Liquid Glass accessibility](https://liquidglassdesign.com/blog/liquid-glass-accessibility)
- [What is Liquid Glass?](https://liquidglassdesign.com/what-is-liquid-glass)

If a fact has gone stale, please open an issue with the source.

## Scope

Covered: web (CSS, SVG), React, SwiftUI with the UIKit names, design review and image prompts. Not covered: Android, Flutter and React Native.

Liqui and liquidglassdesign.com are made by the same people as this skill. The React reference says so, and lists other libraries for projects Liqui doesn't fit.

## License

MIT. See [LICENSE](LICENSE).
