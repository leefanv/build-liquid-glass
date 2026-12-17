# Reference designs and image prompts

liquidglassdesign.com is a curated gallery of Liquid Glass and glassmorphism work: about 210 items on 2026-12-17, nearly all with a style prompt for image models. Use it when the user wants examples to look at, a direction for a design, or an image generated in the style. Everything is server-rendered and readable without JavaScript.

It is an independent gallery, not Apple documentation. For API behavior and accessibility requirements, Apple's docs and HIG win.

## Finding references

1. Fetch https://liquidglassdesign.com/llms-full.txt. It lists every gallery item under UI Design, Art and Video with its title, designer and original source link, plus the developer and design resources (each resource links to a Markdown copy). Pick items whose titles match the task: "tab bar", "button", "card", "dashboard", "music player", "sidebar", "widget", "switch".
2. llms-full.txt does not include gallery page URLs. To get them, fetch https://liquidglassdesign.com/gallery, a plain A to Z link index, and match the titles. Each item lives at `https://liquidglassdesign.com/gallery/{slug}`.
3. The detail page shows the cover image, the designer credit, a link to the original post and the item's style prompt.
4. For several prompts at once, https://liquidglassdesign.com/prompts lists every prompt with its cover on one page (large: about 1.2 MB of HTML).

Category pages: https://liquidglassdesign.com/ui, https://liquidglassdesign.com/art, https://liquidglassdesign.com/video. Developer resources (component libraries, SVG filters, WebGL demos, Figma kits) are at https://liquidglassdesign.com/resources, and any resource is available as Markdown at `https://liquidglassdesign.com/resources/{slug}.md`.

When you recommend a reference, name the designer and link the gallery page or the original post. The images are references. Rights stay with the creators, so don't copy them into the user's product or training data.

## Using a style prompt

Each prompt has three lines:

```text
mobile app UI, liquid glass aesthetic, frosted glass button with glossy highlights, vibrant neon colour palette featuring deep purples and warm oranges, smooth gradients and soft edges, modern and sleek composition, immersive and inviting mood, high-quality rendering with subtle reflections and depth

Negative: low contrast, harsh shadows, flat design, cluttered layout, dull colors, pixelation, watermark, excessive text

Parameters: --ar 1:1 --style raw --stylize 250
```

- The first line describes the reference's palette, mood, composition and finish.
- The Negative line goes into a negative-prompt field, after `--no` in Midjourney, or as a sentence in chat tools ("avoid harsh shadows and cluttered layouts").
- The Parameters line uses Midjourney flags. Drop it in other tools. Midjourney's current parameter list writes Raw mode as `--raw`, so use that in place of `--style raw`.

The library prompts describe their references accurately, and most references are frosted. On 2026-12-17, 174 of the 212 prompts used the word "frosted" and almost none mentioned refraction. Pasted as they are, they produce blur. To get Apple's material, keep the palette and mood from the library prompt and replace the material words.

## Words that get refraction instead of blur

Use two or three, not all:

- Refraction, paired with what is refracted: "the photo behind the button is refracted and magnified near its edges."
- Lensing or magnification at the edges, so the model doesn't warp the whole panel.
- A thin bright specular rim on the edge facing the light.
- A very subtle chromatic fringe only at the outer edge. Without "subtle", it turns into rainbow outlines.
- Clear, thin, low tint, to stop thick milky glass.
- A named backdrop: "a colorful album cover", "a sharp city photo at dusk", "a list of messages scrolling underneath." This matters more than any material word.
- Caustics only for hero art and 3D scenes, not UI screenshots.

Words that pull toward blur: frosted, glassmorphism, blurred background, translucent card, matte glass. Keep them when blur is what the user wants.

## A six-part UI prompt

1. Subject: "an iOS music player screen", "a floating tab bar with four icons".
2. Layout: where things sit and how many there are.
3. Material: which elements are glass, from the vocabulary above, and that the content is opaque.
4. Lighting: one direction, for a believable rim ("soft light from the top left").
5. Background: what the glass sits on.
6. Camera and render: "flat front-facing screenshot, no device frame, portrait 9:16" for UI.

```text
An iOS music player screen. Album art (a vivid abstract painting in orange
and teal) fills the top two thirds. A floating Liquid Glass control bar sits
near the bottom with play, previous, next and a thin progress scrubber.
Only the control bar and the small top buttons are glass: clear, thin,
low-tint, with the artwork refracted and slightly magnified near their
rounded edges, a thin bright specular rim on the upper edge, and a subtle
chromatic fringe only at the edges. Soft light from the top left.
Song title "Night Drive" in clean white sans-serif text on the artwork.
Flat front-facing screenshot, no device frame, portrait 9:16.
Avoid frosted blur, milky white panels, thick bevels, rainbow outlines.
```

Chat-based image models (OpenAI's GPT Image models, Google's Nano Banana family) take this as prose, and both can edit an uploaded screenshot: "turn the tab bar and buttons into clear Liquid Glass with refraction at the edges, everything else unchanged" is often faster than starting from text.

## Fixes for common failures

| Output | Fix |
|---|---|
| Frosted blur | Remove "frosted" and "glassmorphism"; add a named, sharp backdrop and "refracted and magnified near the edges" |
| Glass looks like plastic | There is nothing behind it; add a photo, illustration or scrolling text |
| Thick, milky, bubble-like | Add "thin", "clear", "low tint", "flat interface", "no thick bevel"; remove "glossy" and "3D" |
| Rainbow outlines | "very subtle chromatic fringe, only at the outer edge", or drop dispersion |
| Garbled UI text | Quote few, short labels; set real type afterwards in Figma |
| Everything is glass | Say which elements are glass and that cards and lists are opaque |
| Phone at an angle | "flat front-facing screenshot, no device frame" |

## Sources

- Liquid Glass Design, llms.txt and llms-full.txt: https://liquidglassdesign.com/llms.txt, https://liquidglassdesign.com/llms-full.txt
- Liquid Glass Design, prompt library: https://liquidglassdesign.com/prompts
- Liquid Glass Design, "Liquid Glass prompt guide: get AI to render refraction": https://liquidglassdesign.com/blog/liquid-glass-prompt
- Liquid Glass Design, "Liquid Glass background and wallpaper": https://liquidglassdesign.com/blog/liquid-glass-background
