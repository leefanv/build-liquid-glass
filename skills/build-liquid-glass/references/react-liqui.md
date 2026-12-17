# Liquid Glass in React with Liqui

Facts checked 2026-12-17 against `@liqui-design/glass` 0.8.0 and https://liqui.design/llms-full.txt. Liqui is MIT-licensed and made by the people behind liquidglassdesign.com, the publisher of this skill. Say so if the user asks why it is recommended, and use the alternatives at the end when it does not fit.

## When Liqui fits

- React 18 or 19 with Tailwind CSS v4. It uses the same Base UI base as shadcn/ui (`shadcn init -b base`), so an existing `components.json`, `cn()` helper and token setup carry over.
- Components arrive as TSX source in the repo through the shadcn CLI. The only npm dependency is the refraction kernel, `@liqui-design/glass`, which holds the displacement maps, a shared SVG filter registry and the browser fallbacks. Don't edit or re-implement the kernel.
- Refraction: Chromium bends whatever is behind a surface. Safari and Firefox bend a copy of a known backdrop inside a `LiquiBackdrop`, and frost everywhere else.

If the project is React without Tailwind v4, skip to "Other React options".

## Install

One component by URL:

```bash
npx shadcn@latest add https://liqui.design/r/button.json
```

That writes `components/ui/button.tsx`, adds the `--lq-*` tokens to `globals.css` and installs `@liqui-design/glass`. For several components, register the namespace once in `components.json`:

```json
{
  "registries": {
    "@liqui-design": "https://liqui.design/r/{name}.json"
  }
}
```

```bash
npx shadcn@latest add @liqui-design/button @liqui-design/toolbar @liqui-design/tab-bar
```

`@liqui-design/button` is a registry item resolved by the shadcn CLI. `npm i @liqui-design/button` fails; only `@liqui-design/glass` is on npm.

For custom surfaces built directly on `LiquiGlass` (a card, a panel), install the theme on its own:

```bash
npx shadcn@latest add https://liqui.design/r/liqui.json
```

The registry has 38 components: Accordion, Alert Dialog, Autocomplete, Avatar, Button, Checkbox, Checkbox Group, Collapsible, Combobox, Context Menu, Dialog, Drawer, Field, Fieldset, Form, Input, Menu, Menubar, Meter, Navigation Menu, Number Field, OTP Field, Popover, Preview Card, Progress, Radio Group, Scroll Area, Select, Separator, Slider, Switch, Tab Bar, Tabs, Toast, Toggle, Toggle Group, Toolbar, Tooltip. The item name is the kebab-case name (`tab-bar`, `alert-dialog`). There is no Card component; build cards with `LiquiGlass` as below. Per-component docs: `https://liqui.design/docs/components/{name}`.

## What is glass and what is solid

Liqui draws the line Apple draws: glass is for a surface you act through, a solid fill is for a control that carries a value.

- Glass: Button (default variant), menus, popovers, selects, dialogs, drawer, toolbar, tab bar, toasts, tooltips.
- Solid: Checkbox, Radio, Toggle, Switch (an opaque pill that turns to glass under the finger), and Button's `accent` and `danger` variants. A tinted lens changes color with whatever is behind it, so a brand color stays solid.
- Items placed on a surface flatten. Toolbar items, Toggle Group items and Menubar triggers are color washes on the strip's glass, never a second surface on top. Don't wrap a Liqui component in another `LiquiGlass`.

```tsx
import { Button } from '@/components/ui/button';

<Button>Skip</Button>                      {/* glass */}
<Button variant="accent">Continue</Button>  {/* solid primary */}
<Button variant="danger">Delete</Button>    {/* solid destructive */}
```

The glass Button renders as a `div` with `role="button"` (it passes `nativeButton={false}` to Base UI, because the glass layers are `div`s that a native `<button>` may not contain). `accent` and `danger` are real `<button>` elements and submit forms. When composing with a Base UI trigger, pass `nativeButton={false}` only for the glass variant:

```tsx
<DialogClose nativeButton={false} render={<Button>Cancel</Button>} />
<DialogClose render={<Button variant="accent">Copy link</Button>} />
```

## A custom glass card with LiquiGlass

```tsx
import { LiquiBackdrop, LiquiGlass } from '@liqui-design/glass';

export function BalanceCard() {
  return (
    <LiquiBackdrop
      className="relative grid min-h-[420px] place-items-center overflow-hidden rounded-3xl"
      backdrop={
        <img src="/wallpaper.jpg" alt="" className="absolute inset-0 size-full object-cover" />
      }
    >
      <LiquiGlass
        radius={28}
        frost={0.7}
        bezel={24}
        refraction={120}
        elevated
        className="w-80"
        contentClassName="p-6"
      >
        <p className="text-sm text-[var(--lq-text-dim)]">Total balance</p>
        <p className="text-4xl font-semibold tabular-nums text-[var(--lq-text)]">$12,480</p>
      </LiquiGlass>
    </LiquiBackdrop>
  );
}
```

- Wrap the area in `LiquiBackdrop` and pass the image as `backdrop`, or Safari and Firefox users get frost only.
- A card is glass only when it floats over something (one card over a photo, a notification, a wallet card). Cards in a list or grid are content: use a plain opaque or lightly blurred panel and keep `LiquiGlass` for the controls.
- Text on glass uses `--lq-text` and `--lq-text-dim`. Raise `frost` (toward 1, Apple's regular) when the card carries numbers or paragraphs; low `frost` (toward 0, Apple's clear) only suits bold content over media.
- Don't put glass Buttons on a glass card. Use the `accent` variant, or make the card's buttons plain text buttons on the card's surface.
- If something inside the backdrop moves by a CSS transform (a drag), pass a changing `revision` to `LiquiBackdrop`, since no observer sees transforms.

## The dials

| Prop | Default | What it does |
|---|---|---|
| `material` | `'auto'` | `auto` refracts where it can, copies a `LiquiBackdrop` where it cannot, frosts elsewhere. `frost` forces blur only. `clear` is tint and rim with no backdrop filter (cheapest). |
| `frost` | `0.54` | Material density. `0` is close to Apple's clear, `1` to regular. |
| `refraction` | `140` | Displacement scale, how hard the rim bends. |
| `bezel` | `26` | Width of the refracting rim in px. Menus want about 28, buttons about 11. |
| `radius` | `16` | Corner radius; also shapes the map. Capsules and discs stay true semicircles. |
| `blur` | `2` | Base blur. `frost` adds up to 14px on top. |
| `dispersion` | `0` | Chromatic aberration. Roughly triples the filter work; hero surfaces only. |
| `specular` | `0.85` | Rim light opacity. |
| `finish` | `'classic'` | `classic` lights top and bottom edges. `prism` is one key light with a dark far rim. |
| `elevated` | `false` | Raises the tint and adds the `--lq-shadow` drop. |
| `corner` | `'squircle'` | Continuous corner where `corner-shape` renders (Chromium 139+); round elsewhere. `'round'` opts out. |
| `contentClassName` | | Classes for the content wrapper above the glass layers. |

Geometric dials (`radius`, `refraction`, `bezel`) are set per component, scaled to its size. To change them app-wide, multiply them in the provider instead of overriding each one:

```tsx
import { LiquiThemeProvider } from '@liqui-design/glass';

<LiquiThemeProvider theme={{ glass: { frost: 0.2, refractionScale: 1.25 } }}>
  {children}
</LiquiThemeProvider>
```

Color is fourteen `--lq-*` custom properties in `globals.css` (`--lq-text`, `--lq-text-dim`, `--lq-tint`, `--lq-tint-deep`, `--lq-rim-hi`, `--lq-rim-lo`, `--lq-shadow`, `--lq-highlight`, `--lq-control`, `--lq-control-rim`, `--lq-accent`, `--lq-danger`, `--lq-danger-text`, `--lq-scrim`). Dark mode is keyed on both `.dark` and `[data-theme='dark']`; always write overrides for both selectors. The theme editor at https://liqui.design/theme exports both halves.

## Accessibility: the kernel does not read user settings

`@liqui-design/glass` 0.8.0 has no `prefers-reduced-transparency` or `prefers-contrast` handling of its own. Add it in the app:

```css
/* globals.css */
@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  :root, .dark, [data-theme='dark'] {
    --lq-tint: rgb(242 242 247);
    --lq-tint-deep: rgb(242 242 247);
    --lq-text: #000;
    --lq-text-dim: #3a3a3c;
  }
  .dark, [data-theme='dark'] {
    --lq-tint: rgb(28 28 30);
    --lq-tint-deep: rgb(28 28 30);
    --lq-text: #fff;
    --lq-text-dim: #d1d1d6;
  }
}
```

```tsx
'use client';
import { useSyncExternalStore } from 'react';

const QUERY = '(prefers-reduced-transparency: reduce), (prefers-contrast: more)';

export function useSolidGlass() {
  return useSyncExternalStore(
    (onChange) => {
      const mq = matchMedia(QUERY);
      mq.addEventListener('change', onChange);
      return () => mq.removeEventListener('change', onChange);
    },
    () => matchMedia(QUERY).matches,
    () => false,
  );
}

// In a custom surface:
const solid = useSolidGlass();
<LiquiGlass material={solid ? 'clear' : 'auto'} frost={solid ? 1 : 0.7} … />
```

`material="clear"` removes the backdrop filters, and the token override makes the tint opaque. Safari ignores `prefers-reduced-transparency`, so the default look must pass contrast by itself: check it over the brightest backdrop. Look at the UI in Safari: a surface tuned to `frost: 0` can be unreadable where it frosts instead of refracting, because the lens was doing the work the tint now has to do alone.

## Performance

- Maps are cached by size and optics, so ten same-sized buttons share one map. Filters live in one hidden SVG registry, so reopened menus refract on their first frame.
- `dispersion` above 0 triples the filter work.
- A dozen large backdrop-filtered surfaces on one screen cost more than one large one. Prefer one strip of glass with flat items on it.
- Measure surfaces with `offsetWidth` or `ResizeObserver` if you write your own; `getBoundingClientRect` during a `scale()` transition bakes an undersized map.

## Other React options

| Need | Use |
|---|---|
| A single glass panel, no Tailwind v4 | The CSS and script from `web-css-svg.md` in a component, with the script in a `useEffect` |
| Refraction in Safari over a specific image or the lens's own children | `@samasante/liquid-glass` (headless lens; pass `refract={<img … />}` or give it `size` and `center`). It switches to WebGL for `<video>` and `<canvas>`. |
| A Chromium-heavy demo with mouse-following elasticity | `liquid-glass-react` (Chromium only; its README says Safari and Firefox show no displacement) |
| Glass over a canvas, 3D scene or video | A shader (see Liquid Glass Studio for the maths) |

## Sources

- Liqui docs, quick start and Glass handbook: https://liqui.design/docs, https://liqui.design/docs/handbook/glass
- Liqui theming: https://liqui.design/docs/handbook/theming
- Liqui Button and Toolbar: https://liqui.design/docs/components/button, https://liqui.design/docs/components/toolbar
- `@liqui-design/glass` 0.8.0 README and type definitions: https://www.npmjs.com/package/@liqui-design/glass
- Liquid Glass Design, "Liquid Glass components for React, installed with shadcn": https://liquidglassdesign.com/blog/liquid-glass-react-components
- Liquid Glass Design, "Liquid Glass React libraries compared (2026)": https://liquidglassdesign.com/blog/liquid-glass-react-libraries
