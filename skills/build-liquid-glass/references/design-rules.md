# Design rules for Liquid Glass

Use this file to decide what should be glass, to review a design, or to explain a choice to the user. Apple guidance checked 2026-12-17 against the Human Interface Guidelines (Materials, Toolbars, Tab bars) and the WWDC25 session "Meet Liquid Glass".

## What the material is

Apple's documentation describes Liquid Glass as "a material that blurs content behind it, reflects color and light of surrounding content, and reacts to touch and pointer interactions in real time." It does blur. What it adds over glassmorphism is refraction at the rim (content bends like it would through a lens), a specular highlight with a light direction, and adaptive tint and shadow: small elements such as tab bars switch between a light and a dark look depending on what is underneath, and the shadow gets stronger over text and softer over a plain light background.

Glassmorphism, the term Michal Malewicz coined in November 2020, is a fixed recipe: translucent fill, background blur, a hairline light border, a soft shadow, usually over a colorful gradient. It is a fine choice for a web product that doesn't need to look like iOS. Say which one you are building.

## Two layers

The HIG splits an interface into a content layer and a functional layer that floats above it.

| Layer | Examples | Surface |
|---|---|---|
| Functional | Tab bar, toolbar, navigation bar, sidebar, sheet, menu, popover, floating action button, media controls | Liquid Glass |
| Content | Feed cards, list rows, table cells, article text, app background, dashboard panels | Solid surface or a standard material (ultra-thin, thin, regular, thick on iOS) |

The HIG: "Don't use Liquid Glass in the content layer." The exception is controls in the content layer with a transient interactive element, like sliders and toggles, whose knob takes on glass while someone touches it.

Cards that float above everything can be glass: notifications, a single card over a photo, a wallet card over a wallpaper, widgets. An alert feed that behaves like notifications counts too.

## Rules

1. Use glass sparingly. The HIG: "Limit these effects to the most important functional elements in your app." One or two glass groups per screen is typical.
2. No glass on glass. Apple's session advises against glass "within or on top of other glass elements." Items on a glass bar are plain buttons on the shared glass.
3. Regular variant for text-heavy components (alerts, sidebars, popovers) and wherever the background could hurt legibility. Clear variant only for components over photos and video. Over bright media, add a dark dimming layer at 35% opacity; over dark media or AVKit controls you don't need one.
4. Tint sparingly. The session: "Tinting should only be used to bring emphasis to primary elements and actions in the UI," and "When every element is tinted, nothing stands out." Tint the primary action's background, not its symbol or label. A selected tab is the exception: its icon and label take the accent and the bar stays neutral.
5. Value-carrying controls are solid. A checkbox, radio, switch track or segmented value reads as on or off; a lens over a changing backdrop makes that state harder to read.
6. Content scrolls under bars. Let it pass under the glass, with a scroll edge effect to keep the bar legible. Don't stop content dead at the bar edge or paint the bar opaque.
7. Concentric corners. Custom items inside a bar or sheet use a radius equal to the container's radius minus the inset, so the gap stays even.
8. Give glass something to refract. Over a flat fill the material shows the flat fill. Glass needs photos, video, illustration, hard-edged gradients or scrolling content behind it.
9. Glass never carries the affordance alone. A button needs a shape and a label that still read with the highlight and blur removed.

## Contrast and accessibility

- WCAG AA as used by Apple's Accessibility Inspector: 4.5:1 for body text, 3:1 for text at 18 pt and larger, or 14 pt and larger in bold. Non-text parts that identify a control need 3:1.
- Measure against the lightest pixel behind the text after blur, on the brightest content that can realistically sit behind it, not the hero image in the mockup.
- Keep the area behind numbers and paragraphs close to solid and let the background show at the edges. A near-opaque inner panel for the figures with glass only on the action row works well in dashboards.
- Use system label colors on materials. The HIG warns against quaternary label colors on thin and ultra-thin materials.
- On iOS 27 there are at least five glass states to design for: the default, both ends of the Liquid Glass slider (ultraclear to fully tinted), Reduce Transparency and Increase Contrast. Dark mode doubles some of them. Treat the accessibility settings as overrides that win.
- On the web, Safari has no `prefers-reduced-transparency`, so an iPhone user with Reduce Transparency on still gets the glass. Make the default legible and consider a site setting for solid surfaces.
- Anything that morphs or stretches falls back to a fade under Reduce Motion.

A test matrix that fits in one Figma page: five backgrounds (bright mostly white photo, dark photo, black body text scrolling under the bar, saturated high-detail image, brand color at full strength) against six states (default light, slider clear end, slider tinted end, Reduce Transparency, Increase Contrast, dark default).

## States for glass controls

- Rest: quiet. Apple describes elements that "lift up into Liquid Glass temporarily" when touched so "the resting state stay[s] visually quiet."
- Hover (pointer only): a small rise in fill opacity or highlight brightness.
- Press: the material "illuminates from within" starting under the finger. In SwiftUI, `.interactive()`. On the web, a slight scale-down and a tighter shadow.
- Focus: a visible solid ring outside the glass.
- Disabled: Apple documents no separate disabled glass. Lower fill and label opacity, drop the shadow, keep the shape. WCAG has no contrast requirement for inactive components, but people still need to see the control exists.
- Selected: a color change people read at a glance, or the system's selection pill.

## Telling Liquid Glass from glassmorphism in a screenshot

1. Find a straight line behind the panel edge (a street, a line of text, a horizon). If it kinks at the rim and runs straight through the middle, that is refraction. If it fades into blur, it is glassmorphism.
2. Look at the border. A uniform 1px semi-white stroke all the way round is glassmorphism. A highlight that is bright on one side and thin on the other has a light direction.
3. Check whether the blur is even. Refraction-led glass is often clearer in the center and distorted toward the rim.
4. A faint rainbow fringe at the edge is chromatic dispersion, a lens-style imitation.
5. Ask what the glass is attached to. Whole cards, dashboards and app backgrounds of glass are glassmorphism thinking. Glass reserved for floating controls follows Apple's model.

## Common failures to catch in review

| Failure | Fix |
|---|---|
| Every card in a grid is glass | Cards become solid or a standard material; glass stays on the bar and the primary floating control |
| Glass buttons on a glass panel | Plain buttons on the panel, or one solid accent button |
| White label over a bright photo through clear glass | Regular variant, 35% dimming, or a darker tint behind the text |
| Three tinted buttons in one toolbar | Tint only the primary action |
| Glass over a flat pastel background looks like plastic | Put an image or scrolling content behind it, or use a plain material |
| A web nav bar half over a dark photo, half over white, with one text color | Keep text over the part it was designed for, or raise the tint until both halves pass |
| Blur radius of 30px or more | 6 to 12px on the web; refraction needs a sharp backdrop |
| A "More" tab holding sections that didn't fit | Fewer tabs; five or fewer if people can customize them on iPad |

## Sources

- Apple HIG, Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- Apple HIG, Toolbars and Tab bars: https://developer.apple.com/design/human-interface-guidelines/toolbars, https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Apple, WWDC25 "Meet Liquid Glass": https://developer.apple.com/videos/play/wwdc2025/219/
- Apple, SwiftUI `Glass`: https://developer.apple.com/documentation/swiftui/glass
- W3C, WCAG 2.2 Understanding 1.4.3 and 1.4.11: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html, https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- Liquid Glass Design: "What is Liquid Glass?" https://liquidglassdesign.com/what-is-liquid-glass, "Liquid Glass vs glassmorphism" https://liquidglassdesign.com/blog/liquid-glass-vs-glassmorphism, "Liquid Glass card design" https://liquidglassdesign.com/blog/liquid-glass-card, "Liquid Glass button design" https://liquidglassdesign.com/blog/liquid-glass-button, "Liquid Glass accessibility" https://liquidglassdesign.com/blog/liquid-glass-accessibility, "Liquid Glass tab bar and navigation bar" https://liquidglassdesign.com/blog/liquid-glass-tab-bar
