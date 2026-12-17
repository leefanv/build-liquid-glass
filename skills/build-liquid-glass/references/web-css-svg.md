# Liquid Glass on the web: CSS, SVG refraction and fallbacks

Facts checked 2026-12-17. Sources are listed at the end.

Web Liquid Glass is built in three tiers, best last:

| Tier | What it draws | Who sees it |
|---|---|---|
| 0. Solid | Near-opaque panel with a hairline edge | Everyone first; users who asked for less transparency or more contrast; browsers without `backdrop-filter` |
| 1. Blur glass | `backdrop-filter: blur() saturate()`, tint, rim highlight, sheen | Every current browser |
| 2. Refraction | An SVG `feDisplacementMap` filter on the backdrop that bends content at the rim | Chromium browsers only (Chrome, Edge, Opera, Brave, Arc, Android WebView) |

Tier 1 has to look finished on its own, because every Safari and Firefox visitor stops there.

## The CSS (tiers 0 and 1, plus the user overrides)

```css
/* Tier 0: solid. Readable everywhere, no filter work. */
.glass {
  position: relative;
  isolation: isolate;
  color: #fff;
  background: rgb(28 28 32 / 0.94);
  border: 1px solid rgb(255 255 255 / 0.12);
  border-radius: 24px;
}

/* Tier 1: blur glass where backdrop-filter exists. */
@supports (backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)) {
  .glass {
    background: rgb(255 255 255 / 0.12);
    border-color: transparent;
    -webkit-backdrop-filter: blur(8px) saturate(160%);
    backdrop-filter: blur(8px) saturate(160%);
    box-shadow:
      inset 0 1px 0 rgb(255 255 255 / 0.55),  /* lit top rim */
      inset 0 -1px 0 rgb(255 255 255 / 0.12), /* faint bottom rim */
      inset 0 0 0 1px rgb(255 255 255 / 0.18), /* hairline edge */
      0 8px 24px rgb(0 0 0 / 0.22);           /* lift */
  }

  /* Soft sheen toward the light. */
  .glass::before {
    content: "";
    position: absolute;
    inset: 0;
    z-index: -1;
    border-radius: inherit;
    pointer-events: none;
    background: radial-gradient(120% 70% at 25% 0%, rgb(255 255 255 / 0.3), transparent 55%);
  }
}

/* The user's settings win over every tier, including the script's inline refraction. */
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  .glass {
    -webkit-backdrop-filter: none !important;
    backdrop-filter: none !important;
    background: rgb(28 28 32 / 0.97);
    border: 1px solid rgb(255 255 255 / 0.5);
    box-shadow: none;
  }
  .glass::before { display: none; }
}

@media (forced-colors: active) {
  .glass {
    -webkit-backdrop-filter: none !important;
    backdrop-filter: none !important;
    background: Canvas;
    color: CanvasText;
    border: 1px solid CanvasText;
  }
}
```

Notes on the values:

- Keep the blur small (6 to 12px). A large radius turns it back into frosted glassmorphism, and the refraction tier has nothing sharp left to bend.
- The colors above assume a dark or photographic background with white text. On a light page, flip to a dark text color, a light tint such as `rgb(255 255 255 / 0.28)` and a light solid tier such as `rgb(242 242 247)`.
- `isolation: isolate` keeps the `::before` sheen behind the content without a wrapper element.
- `prefers-reduced-transparency` works only in Chromium. `prefers-contrast: more` also works in Safari and Firefox, and on Apple devices it follows the Increase Contrast setting. An iPhone user with Reduce Transparency on sends Safari no signal, so tier 1 must pass contrast by itself. A site-level "solid surfaces" toggle that forces tier 0 is cheap to add.

## The SVG filter and the displacement map (tier 2)

`feDisplacementMap` moves each pixel by an amount read from a second image. The spec formula is `P'(x,y) ← P(x + scale * (XC(x,y) - .5), y + scale * (YC(x,y) - .5))`: red moves pixels horizontally, green vertically, 128 means "stay put", and `scale` is the largest shift in pixels. The map is neutral gray in the flat middle and pushes pixels along the edge normal near the rim.

This function draws the map on a canvas using a signed distance to a rounded rectangle, so it covers pills, cards and circles:

```js
function makeDisplacementMap(w, h, r, bezel) {
  const canvas = document.createElement("canvas");
  canvas.width = w;
  canvas.height = h;
  const ctx = canvas.getContext("2d");
  const img = ctx.createImageData(w, h);

  // Signed distance to a rounded rectangle: negative inside, positive outside.
  const sdf = (x, y) => {
    const qx = Math.abs(x - w / 2) - (w / 2 - r);
    const qy = Math.abs(y - h / 2) - (h / 2 - r);
    return Math.hypot(Math.max(qx, 0), Math.max(qy, 0)) + Math.min(Math.max(qx, qy), 0) - r;
  };

  for (let y = 0; y < h; y++) {
    for (let x = 0; x < w; x++) {
      const inset = -sdf(x, y); // distance in from the edge
      let dx = 0, dy = 0;
      if (inset > 0 && inset < bezel) {
        const nx = sdf(x + 1, y) - sdf(x - 1, y); // gradient points outward
        const ny = sdf(x, y + 1) - sdf(x, y - 1);
        const len = Math.hypot(nx, ny) || 1;
        const t = 1 - inset / bezel; // 1 at the rim, 0 where the flat top starts
        const strength = t * t;
        dx = (-nx / len) * strength; // sample toward the center near the rim
        dy = (-ny / len) * strength;
      }
      const i = (y * w + x) * 4;
      img.data[i] = 128 + dx * 127;
      img.data[i + 1] = 128 + dy * 127;
      img.data[i + 2] = 128;
      img.data[i + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);
  return canvas.toDataURL();
}
```

`bezel` is how far in from the edge the bending reaches; `scale` on the filter is how hard it bends. Starting points: buttons and pills `bezel` 10 to 16 with `scale` 40 to 60; bars and cards `bezel` 20 to 28 with `scale` 60 to 90. The squared falloff keeps the middle flat, so labels in the center stay undistorted.

Each glass element needs its own filter, because the map must match the element's size. The script below creates one filter per element in a shared hidden `<svg>`, switches refraction on only in Chromium, and turns it off when the user's settings ask for less transparency:

```js
const SVG_NS = "http://www.w3.org/2000/svg";
const isChromium =
  navigator.userAgentData?.brands?.some((b) => b.brand === "Chromium") ?? false;
const wantsSolid = matchMedia(
  "(prefers-reduced-transparency: reduce), (prefers-contrast: more), (forced-colors: active)"
);

let defs;
let filterCount = 0;
const applied = new WeakMap(); // element -> size and optics of its current map
const pending = new WeakMap(); // element -> the refract() call allowed to finish

function filterFor(el) {
  if (!defs) {
    const svg = document.createElementNS(SVG_NS, "svg");
    svg.setAttribute("width", "0");
    svg.setAttribute("height", "0");
    svg.setAttribute("aria-hidden", "true");
    svg.style.position = "absolute";
    defs = document.createElementNS(SVG_NS, "defs");
    svg.append(defs);
    document.body.append(svg);
  }
  el.dataset.lgFilter ||= `lg-refract-${++filterCount}`;
  let filter = document.getElementById(el.dataset.lgFilter);
  if (!filter) {
    filter = document.createElementNS(SVG_NS, "filter");
    filter.id = el.dataset.lgFilter;
    for (const [k, v] of Object.entries({
      x: "0", y: "0", width: "100%", height: "100%",
      "color-interpolation-filters": "sRGB", // the map's 128 must stay 0.5
    })) filter.setAttribute(k, v);
    const image = document.createElementNS(SVG_NS, "feImage");
    image.setAttribute("x", "0");
    image.setAttribute("y", "0");
    image.setAttribute("preserveAspectRatio", "none");
    image.setAttribute("result", "map");
    const displace = document.createElementNS(SVG_NS, "feDisplacementMap");
    displace.setAttribute("in", "SourceGraphic");
    displace.setAttribute("in2", "map");
    displace.setAttribute("xChannelSelector", "R");
    displace.setAttribute("yChannelSelector", "G");
    filter.append(image, displace);
    defs.append(filter);
  }
  return filter;
}

async function refract(el) {
  // Layout size, not getBoundingClientRect: a rect measured during a scale
  // animation bakes an undersized map.
  const w = el.offsetWidth;
  const h = el.offsetHeight;
  if (!w || !h) return;
  const radius = Math.min(parseFloat(getComputedStyle(el).borderTopLeftRadius) || 0, w / 2, h / 2);
  const bezel = Number(el.dataset.bezel ?? 24);
  const scale = Number(el.dataset.scale ?? 60);
  const key = `${w}x${h}x${radius}x${bezel}x${scale}`;
  if (applied.get(el) === key) return; // same shape: keep the current map

  const run = {};
  pending.set(el, run);
  const filter = filterFor(el);
  const url = makeDisplacementMap(w, h, radius, bezel);
  // Decode first: while feImage decodes, Chromium treats the whole
  // url() blur() chain as inert and the blur would pop in late.
  const probe = new Image();
  probe.src = url;
  await probe.decode();
  // A settings change or a newer resize may have landed while decoding.
  if (pending.get(el) !== run) return;
  applied.set(el, key);

  const [image, displace] = filter.children;
  image.setAttribute("width", w);
  image.setAttribute("height", h);
  image.setAttribute("href", url);
  displace.setAttribute("scale", scale);
  el.style.backdropFilter = `url(#${filter.id}) blur(1px) saturate(160%)`;
  el.classList.add("is-refracting");
}

function unrefract(el) {
  pending.delete(el);
  applied.delete(el);
  el.style.backdropFilter = "";
  el.classList.remove("is-refracting");
}

function applyTier() {
  for (const el of document.querySelectorAll("[data-refract]")) {
    if (isChromium && !wantsSolid.matches) refract(el);
    else unrefract(el);
  }
}

// Regenerate only when the shape changes, debounced. refract() skips
// elements whose size and optics are unchanged.
let resizeTimer;
const resizeObserver = new ResizeObserver(() => {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(applyTier, 150);
});
document.querySelectorAll("[data-refract]").forEach((el) => resizeObserver.observe(el));

applyTier();
wantsSolid.addEventListener("change", applyTier);
```

Markup: `<div class="glass" data-refract data-bezel="24" data-scale="70">…</div>`. Any element with `data-refract` and a `backdrop-filter` blur of its own can refract; elements without it stay on tier 1.

Why the switch is a script and not CSS: `url()` is part of `backdrop-filter`'s grammar, so `@supports (backdrop-filter: url(#x))` and `CSS.supports()` pass in Safari and Firefox, which then draw nothing. Safari goes further and drops the whole `backdrop-filter` value when it contains an SVG reference, so a single declaration like `backdrop-filter: blur(12px) url(#glass)` leaves Safari users with no blur at all. `navigator.userAgentData` exists only in Chromium, so the brand check is cheap and accurate enough. Every browser on iPhone and iPad is WebKit, apart from the alternative engines Apple allows in the EU and, since iOS 26.2, in Japan, so Chrome on iOS normally cannot refract the backdrop either.

The map costs one pass over every pixel of the element. It is fine for buttons, bars and cards. For a full-screen surface, generate it at half resolution and scale the `feImage` up.

## A glass button with states

```html
<button class="glass-btn">Skip</button>
<button class="glass-btn is-primary">Continue</button>
```

```css
.glass-btn {
  --tint: 255 255 255;
  padding: 0.75rem 1.5rem;
  border: 1px solid rgb(255 255 255 / 0.45);
  border-radius: 999px;
  background: rgb(var(--tint) / 0.18);
  -webkit-backdrop-filter: blur(12px) saturate(160%);
  backdrop-filter: blur(12px) saturate(160%);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 0.6),
    inset 0 -1px 0 rgb(0 0 0 / 0.1),
    0 6px 20px rgb(0 0 0 / 0.18);
  color: #fff;
  font: 600 1rem/1.2 system-ui, sans-serif;
  text-shadow: 0 1px 2px rgb(0 0 0 / 0.35);
  cursor: pointer;
}
.glass-btn.is-primary { --tint: 10 132 255; background: rgb(var(--tint) / 0.6); }

@media (hover: hover) {
  .glass-btn:hover { background: rgb(var(--tint) / 0.3); }
  .glass-btn.is-primary:hover { background: rgb(var(--tint) / 0.72); }
}
.glass-btn:active {
  transform: scale(0.97);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 0.4), 0 2px 8px rgb(0 0 0 / 0.2);
}
.glass-btn:focus-visible { outline: 2px solid #fff; outline-offset: 3px; }
.glass-btn:disabled {
  background: rgb(var(--tint) / 0.08);
  color: rgb(255 255 255 / 0.55);
  box-shadow: none;
  cursor: not-allowed;
  transform: none;
}

@media (prefers-reduced-motion: no-preference) {
  .glass-btn { transition: transform 160ms ease, background-color 160ms ease, box-shadow 160ms ease; }
}
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass-btn { background: rgb(40 40 48 / 0.9); }
}
@media (prefers-contrast: more), (prefers-reduced-transparency: reduce) {
  .glass-btn {
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    background: #1c1c1e;
    border-color: #fff;
    text-shadow: none;
  }
  .glass-btn.is-primary { background: rgb(0 64 160); }
}
```

What each state should do, following Apple's descriptions of the material:

- Rest: quiet, but the outline must be visible against the background (WCAG non-text contrast asks 3:1 for what identifies a control).
- Hover: only on pointer devices, so keep it inside `@media (hover: hover)`. A small rise in fill opacity or highlight is enough.
- Press: Apple's glass "illuminates from within" under the finger. On the web, a slight scale-down and a tighter shadow is the honest approximation.
- Focus: a solid outline outside the glass.
- Disabled: lower the fill and label opacity, drop the shadow, keep the shape.
- Only the primary action is tinted. The tint goes on the background, and the label stays white or near-black.

To add refraction to a button, add `data-refract data-bezel="12" data-scale="45"` to it and load the script above. Keep `bezel` small so the label is not bent.

## Glass navigation bars

A sticky glass header is the most common web case and the most expensive one, because a full-width panel filters every pixel under it while the page scrolls.

- Use tier 1 only, or refraction with a small `bezel`. The map is generated once, but the filter runs again on every scroll frame because the content under the header moves.
- One bar can sit half on a dark photo and half on white. Its text can only be one color, so either keep the text over the region it was designed for or raise the tint until both halves pass contrast.
- Put the glass on the bar, not on each link. Twelve separately blurred items cost twelve backdrop reads.

## Refraction in Safari and Firefox

All three engines draw `filter: url()` on content the element owns. Only the backdrop path is Chromium-only. So when the glass sits over something known in advance (a hero image, a slider track, an album cover), render a copy of that content inside the glass, offset to line up with the original, and apply the same displacement filter to the copy with `filter: url()`. The trade-off is that it bends the copy, not the live page under a floating panel.

Known Safari quirks for this path: Safari caches filter output by filter ID, so change the ID when the map changes, and it won't run an SVG filter over a live `<video>`. In React, Liqui's `LiquiBackdrop` and Sam Asante's `@samasante/liquid-glass` package this approach (see `react-liqui.md`).

## Performance

Per the Filter Effects Level 2 draft, each element with `backdrop-filter` makes the browser paint everything behind it (up to the nearest Backdrop Root) into a buffer, filter a copy, clip it to the rounded box and composite it.

- Area matters as much as count. One full-width header can cost more than three small buttons.
- Each glass element is its own backdrop read. Put one glass bar behind a row of icons instead of glass on each icon.
- Moving content under glass (video, parallax, a list scrolling underneath) forces the work every frame. Still backgrounds are cheap.
- Large blur radii widen the sampled area. Keep blur small.
- Don't animate blur or `scale`. Animate `transform` and `opacity`.
- Profile on a mid-range Android phone in Chrome DevTools, not only on a laptop.

An empty-looking blur usually means a Backdrop Root: any ancestor with `filter`, `opacity` below 1, a mask, `clip-path`, `mix-blend-mode` or its own `backdrop-filter` limits what the glass can see. Glass inside a parent that fades in with `opacity` sees only that parent. Glass nested in glass does the same.

## Browser support (checked 2026-12-17)

| Feature | Chromium | Safari | Firefox |
|---|---|---|---|
| `backdrop-filter: blur()` | 76+ | 18+ (9+ with `-webkit-`) | 103+ (before 123, off on unknown GPU vendors) |
| `backdrop-filter: url()` with `feDisplacementMap` | Yes | No. Drops the whole value. WebKit bug 245510 is NEW; PRs #68614 and #68613 are open | No. Fails silently (bug 1961378, NEW) |
| `filter: url()` on the element's own content | Yes | Yes | Yes |
| `prefers-reduced-transparency` | 118+ | No | Behind a flag |
| `prefers-contrast` | 96+ | 14.1+ | 101+ |
| `forced-colors` | 89+ | 16+ | 89+ |
| `navigator.userAgentData` | 90+ | No | No |

Safari's private `-apple-visual-effect: -apple-system-glass-material` is sometimes shared as "native Liquid Glass CSS". It does not work on websites, and inside a `WKWebView` it needs a private setting that risks App Store rejection. Don't use it.

## Checklist before you ship

- The glass reads well with refraction off.
- Text passes contrast over the busiest background it can sit on.
- The filter has `color-interpolation-filters="sRGB"`.
- The map matches the element's layout size and is regenerated on resize, not every frame.
- Refraction is switched on by script, never by `@supports`, and never sits in the base `backdrop-filter` declaration.
- Reduced transparency, more contrast and forced colors each get a solid surface with no filters.
- Glass is limited to a few controls.

## Sources

- Liquid Glass Design, "Liquid Glass code in CSS and SVG, with real refraction": https://liquidglassdesign.com/blog/liquid-glass-css-svg
- Liquid Glass Design, "Liquid Glass on the web: support, performance, fallbacks": https://liquidglassdesign.com/blog/liquid-glass-web-performance-fallbacks
- Liquid Glass Design, "Liquid Glass button design": https://liquidglassdesign.com/blog/liquid-glass-button
- Liquid Glass Design, "Liquid Glass accessibility": https://liquidglassdesign.com/blog/liquid-glass-accessibility
- Liqui handbook, Glass (layer split, measuring, map generation): https://liqui.design/docs/handbook/glass
- Filter Effects Module Level 1, feDisplacementMap: https://drafts.csswg.org/filter-effects-1/#feDisplacementMapElement
- Filter Effects Module Level 2, backdrop root: https://drafts.csswg.org/filter-effects-2/
- MDN browser-compat-data (backdrop-filter, media features, Navigator): https://github.com/mdn/browser-compat-data
- WebKit bug 245510: https://bugs.webkit.org/show_bug.cgi?id=245510
- WebKit PRs: https://github.com/WebKit/WebKit/pull/68614, https://github.com/WebKit/WebKit/pull/68613
- Mozilla bugs 1972363 and 1961378: https://bugzilla.mozilla.org/show_bug.cgi?id=1961378
- Apple, alternative browser engines in the EU and in Japan: https://developer.apple.com/support/alternative-browser-engines/, https://developer.apple.com/support/alternative-browser-engines-jp/
- Sam Asante, liquid-glass browser notes: https://github.com/samasante/liquid-glass/blob/main/BROWSERS.md
- Aave, "Building Glass for the Web": https://aave.com/design/building-glass-for-the-web
- alastair.is on `-apple-visual-effect`: https://alastair.is/apple-has-a-private-css-property-to-add-liquid-glass-effects-to-web-content/
