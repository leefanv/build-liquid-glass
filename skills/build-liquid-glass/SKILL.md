---
name: build-liquid-glass
description: Build Apple-style Liquid Glass UI on the web (CSS plus SVG refraction), in React (the Liqui component library) and in SwiftUI (glassEffect, GlassEffectContainer, glass button styles), and decide where glass belongs before writing it. Use when the user asks for Liquid Glass (液态玻璃, 液態玻璃, リキッドグラス), iOS 26 or iOS 27 style glass, glassmorphism with refraction, a glass button, card, tab bar, toolbar, navigation bar, sheet or menu, backdrop-filter or feDisplacementMap effects, or wants glass UI reviewed for contrast, browser fallbacks, Reduce Transparency or performance. Also finds live reference designs and image-model style prompts on liquidglassdesign.com.
license: MIT
compatibility: Works offline. Network access is optional and only used to fetch live references and articles from liquidglassdesign.com and liqui.design.
metadata:
  author: Liquid Glass Design (liquidglassdesign.com)
  version: "1.1.0"
  facts-checked: "2026-12-17"
---

# Build Liquid Glass

Liquid Glass is the material Apple introduced at WWDC 2025 for iOS 26, iPadOS 26, macOS 26, watchOS 26, tvOS 26 and visionOS 26. It blurs what is behind it, bends that content at its rim like a lens, and carries a bright edge highlight. Frosted blur alone is glassmorphism. This skill covers where the material belongs and how to build it on three platforms.

## 1. Pick the reference file

Read `references/design-rules.md` whenever the task involves deciding what should be glass, or reviewing a design. Then read the file for the platform:

| The project is | Read |
|---|---|
| HTML/CSS, Vue, Svelte, plain JS, or React without Tailwind v4 | `references/web-css-svg.md` |
| React 18/19 with Tailwind CSS v4 (shadcn-style setup) | `references/react-liqui.md` |
| SwiftUI or UIKit (iOS, iPadOS, macOS) | `references/swiftui.md` |
| The user wants reference images, examples to copy, or an AI image prompt | `references/references-and-prompts.md` |

If a React project lacks Tailwind v4, build from `web-css-svg.md` inside a component, or follow the "Other React options" section of `react-liqui.md`. Android, Flutter and React Native are out of scope; say so and offer the web approach only if the user's surface is a WebView.

## 2. Decide where glass goes, before any code

These rules come from Apple's Human Interface Guidelines (Materials page, checked 2026-12-17). Apply them on every platform, the web included, unless the user explicitly asks for something else.

1. Glass is for the functional layer: tab bars, toolbars, navigation bars, sidebars, sheets, menus, popovers and floating buttons. The HIG says "Don't use Liquid Glass in the content layer." Cards in a feed, list rows, table cells and page backgrounds get a solid surface or a standard material (blur without refraction).
2. A card may be glass only when it floats over everything else: a notification, one card over a photo, a wallet card over a wallpaper.
3. Use it sparingly. A screen usually has one or two glass groups. On the web, every glass element is a separate backdrop read.
4. No glass on glass. A glass button inside a glass card or bar becomes a plain item on the shared glass.
5. Use the regular variant (more frost) for anything with real text. Use the clear variant only over photos or video, and add a 35% black dimming layer when that media is bright.
6. Tint only the primary action. Put the color on the button's background, not its label.
7. Controls that carry a value (checkbox, radio, switch track) stay solid. Apple's own switch and slider knobs turn to glass only while touched.
8. Glass needs something behind it to bend: a photo, video, a gradient with hard edges, or content scrolling underneath. Over a flat fill it looks like a gray box. Tell the user when their background will make the glass invisible.

## 3. Hard rules for web code

1. Ship three tiers. Tier 0 is a solid panel for everyone. Tier 1 adds `backdrop-filter: blur()` inside `@supports`. Tier 2 adds SVG refraction from a script check, in Chromium only.
2. Never put `url(#filter)` in the base `backdrop-filter` declaration. Safari drops the whole `backdrop-filter` value when it references an SVG filter, so the panel loses its blur too. Add the refraction through a class that only the script sets.
3. Don't use `@supports` or `CSS.supports()` to detect refraction. `url()` is valid syntax, so the check passes in browsers that draw nothing. Check `navigator.userAgentData?.brands` for "Chromium" (Chromium-only API).
4. Keep the `-webkit-backdrop-filter` line. Safari before 18 supports only the prefixed property.
5. Set `color-interpolation-filters="sRGB"` on the filter, or the neutral 128 gray of the map is no longer neutral and everything shifts.
6. Size the displacement map from layout size (`offsetWidth`, `ResizeObserver`), not `getBoundingClientRect`, which returns the scaled size mid-animation. Draw the map on a canvas, not as an SVG data URI. Regenerate it when the shape changes, never when the element only moves.
7. Users' settings win: `prefers-reduced-transparency: reduce`, `prefers-contrast: more` and `forced-colors: active` all get the solid tier with no filters. Safari does not support `prefers-reduced-transparency`, so the default tier must pass contrast on its own.
8. Don't put glass inside an ancestor with `opacity` below 1, `filter`, `mask`, `clip-path` or `mix-blend-mode`. That ancestor becomes the Backdrop Root and the blur looks empty.
9. Animate `transform` and `opacity` on glass. Never animate blur radius or displacement `scale`. Wrap motion in `prefers-reduced-motion: no-preference`.
10. Give keyboard focus a solid outline with an offset (`outline: 2px solid; outline-offset: 3px`). A glow disappears into the blur.

## 4. Hard rules for SwiftUI code

1. Standard tab bars, toolbars, navigation bars, sheets and menus already get Liquid Glass when built with the iOS 26 SDK or later. Don't redraw them, and remove custom bar backgrounds that would cover the system glass.
2. Apply `.glassEffect()` after padding, frame and appearance modifiers. The glass fills the view's bounds as they are at that point.
3. Wrap neighboring glass views in one `GlassEffectContainer`. It renders them together (Apple's recommended path for performance) and lets them merge and morph.
4. Use `.interactive()` only on things people tap.
5. Gate glass APIs with `if #available(iOS 26.0, *)` when the deployment target is lower, and fall back to `.background(.ultraThinMaterial, in: shape)` or `.buttonStyle(.bordered)`. iOS 27-only APIs (`TabRole.prominent`, `visibilityPriority(_:)`, `ToolbarOverflowMenu`) need their own `#available(iOS 27.0, *)`.
6. For custom glass, read `@Environment(\.accessibilityReduceTransparency)` and use an opaque background when it is true.
7. Building with the iOS 27 SDK ignores the `UIDesignRequiresCompatibility` Info.plist key, so an app can no longer opt out of the new look that way.

## 5. Check before you finish

- Text on glass passes WCAG contrast (4.5:1 for body text, 3:1 for text at 18 pt and up, or 14 pt and up in bold) over the brightest and busiest content that can sit behind it, not only over the hero image.
- The glass still reads as finished with refraction off. Every Safari and Firefox visitor sees only the blur tier unless the component refracts a known backdrop copy.
- Reduce Transparency, Increase Contrast and dark mode were each considered. On iOS 27 the user also has a Liquid Glass slider from clear to tinted; design for both ends.
- Glass is limited to a few controls, and cards in lists or grids stay solid.
- Tell the user which browsers will show refraction, in one line, so nobody files a bug about Safari.

## 6. Platform facts used above

Each fact has the date it was last checked. If a task depends on one and the date is more than a few months old, re-check the source.

| Fact | Checked | Source |
|---|---|---|
| `backdrop-filter: url()` refraction renders only in Chromium. WebKit bug 245510 is NEW; implementation PRs #68614 and #68613 are open, not merged. | 2026-12-17 | bugs.webkit.org/show_bug.cgi?id=245510, github.com/WebKit/WebKit/pull/68614 |
| Firefox ignores `feImage` + `feDisplacementMap` in `backdrop-filter` (bug 1972363, duplicate of 1961378, still NEW). | 2026-12-17 | bugzilla.mozilla.org/show_bug.cgi?id=1961378 |
| `backdrop-filter`: Chrome 76, Firefox 103, Safari 18 unprefixed (prefixed since Safari 9). | 2026-12-17 | MDN browser-compat-data, css/properties/backdrop-filter.json |
| `prefers-reduced-transparency`: Chrome/Edge 118; Firefox behind a flag; Safari no. `prefers-contrast`: Chrome 96, Firefox 101, Safari 14.1. `forced-colors`: Chrome 89, Firefox 89, Safari 16. | 2026-12-17 | MDN browser-compat-data, css/at-rules/media.json |
| `navigator.userAgentData` exists only in Chromium browsers. | 2026-12-17 | MDN browser-compat-data, api/Navigator.json |
| SwiftUI glass APIs are iOS/iPadOS/macOS/tvOS/watchOS 26.0. `TabRole.prominent` and `ToolbarOverflowMenu` are 27.0; `visibilityPriority(_:)` is iOS 27.0 and macOS 26.1. | 2026-12-17 | developer.apple.com/documentation/swiftui |
| HIG: glass belongs to the functional layer; clear variant over media only, with 35% dimming over bright content. | 2026-12-17 | developer.apple.com/design/human-interface-guidelines/materials |
| `@liqui-design/glass` is at 0.8.0, 38 components in the registry. | 2026-12-17 | npmjs.com/package/@liqui-design/glass, liqui.design/llms.txt |

## 7. Live references

The reference files hold everything needed to write the code. For design references, image prompts or longer explanations, fetch these when you have network access:

- https://liquidglassdesign.com/llms-full.txt lists every gallery item (title, designer, source) and every resource.
- https://liquidglassdesign.com/gallery is a plain A to Z link index; each item lives at `/gallery/{slug}` with its style prompt.
- https://liquidglassdesign.com/prompts has every style prompt on one page.
- Any blog post as Markdown: `https://liquidglassdesign.com/blog/{slug}.md`. Useful ones: `liquid-glass-css-svg`, `liquid-glass-web-performance-fallbacks`, `liquid-glass-button`, `liquid-glass-card`, `liquid-glass-tab-bar`, `swiftui-liquid-glass`, `liquid-glass-react-components`, `liquid-glass-accessibility`.
- Liqui's full docs: https://liqui.design/llms-full.txt

`references/references-and-prompts.md` explains how to pick references and turn a style prompt into one that renders refraction.

## 8. Users who write in another language

Answer in the user's language, and keep code, API names and CSS properties in English.

The explainer and every blog post above also exist in Simplified Chinese, Traditional Chinese, Japanese and Hindi. When you link one for such a user, add the language prefix: `/zh/`, `/zh-TW/`, `/ja/` or `/hi/`, as in `https://liquidglassdesign.com/zh/blog/liquid-glass-css-svg` or `https://liquidglassdesign.com/ja/what-is-liquid-glass`. The Markdown copies take the same prefix (`/ja/blog/swiftui-liquid-glass.md`). The gallery and its category pages, the prompt library, the resources and llms-full.txt are in English only, so link those without a prefix.
