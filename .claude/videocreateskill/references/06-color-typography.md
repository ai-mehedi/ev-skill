# 06 — Colour Grade, Look & Typography

## 1. Chapter colour scripting (colour = meaning)

| Mood/world | Palette | Reference chapters | Use for |
|---|---|---|---|
| **Home (subject brand)** | Black + teal/emerald green (#10A37F-ish, glow #5CFFC8) | intro, Part titles, Parts 3, 6, 8 | the company itself, tech, "the mission" |
| **Archive / people** | B&W, high contrast, with ONE colour accent (a logo in full colour) | Part 2 (Google section), Part 9 lineups | real people, evidence |
| **Warm past** | Golden hour orange, sepia, light leaks | Part 1 (founder origin) | childhood, early days, nostalgia |
| **Flat explainer** | Mint green flat BG + white icons + mono type | Part 4 (AGI) | defining a concept |
| **Clean grey/white studio** | light grey, soft shadows | Part 4 early days, Part 9 news | neutral facts, documents |
| **Danger / betrayal** | **red** smoke, red rim light, dark-red 3D rooms | money burning, the board coup | conflict, lies, threat |
| **Money / sponsor** | gold/orange sunburst on black | sponsor, funding numbers | money |
| **Blue sci-fi** | electric blue hologram | Part 5 (AI history) | futuristic / AI concepts |

**Rule:** change world → change palette. Inside one paragraph, keep one palette.

## 2. Base grade recipe (DaVinci Resolve or AE Lumetri)
1. Contrast +15-25, blacks crushed slightly (lift -0.03), **highlights rolled off** (no clipping).
2. Saturation 80-90 % overall, then push the **one accent hue** (green/red) back up with a qualifier.
3. Teal shadows / warm highlights for photoreal Flow shots. Pure palette tint for graphic worlds.
4. **Vignette** 25-40 % (oval, feathered). Almost every frame has one.
5. **Bloom/glow** on all highlights and emissive elements (threshold 70 %, radius 60-150).
6. **Film grain** 8-12 % (35 mm, size 1.2), on top of everything, including graphics.
7. **Floating dust/particles** layer (screen blend, 20-40 % opacity) on dark scenes.
8. Occasional **chromatic aberration** (1-2 px) on the edges of 3D titles and glitch moments.
9. **Light leak / flare** flashes at transitions (additive, 6-10 frames).

Make one adjustment layer per "world" in AE/Premiere and save each as a preset (Home-Green, Archive-BW, Danger-Red, Warm-Past, Flat-Mint, Gold-Sponsor).

## 3. Typography system (the reference uses 6 type roles)

| Role | Look | Free/low-cost font suggestions |
|---|---|---|
| Chapter title | Heavy, wide, all caps, chrome + glow | Druk Wide*, **Clash Display Bold**, **Montserrat Black**, **Archivo Black** |
| Kinetic keywords / labels | Bold, all caps, white, tight tracking | **Inter Black**, **Bebas Neue** (condensed), **Anton** |
| UI / body / subtitles | Clean neutral sans | **Inter**, **SF Pro**, **Open Sans** |
| Tech/explainer | Typewriter mono | **Courier Prime**, **IBM Plex Mono** |
| Annotations | Handwritten marker | **Caveat**, **Permanent Marker**, or real handwriting traced |
| Headlines/articles | Serif (it's what the real press uses) | **Playfair Display**, **Source Serif** |
| End screen | Tall condensed | **Bebas Neue**, **Oswald Bold** |
(*Druk is paid. The bold free options give 90 % of the look.)

Type rules: white on dark, max 6 words on screen at once (except documents), all caps for labels,
sentence case for quotes, always a soft shadow or glow so text never looks flat.

## 4. Texture and depth checklist (per shot)
- [ ] background has texture (grid, noise, fog, paper or bokeh), never flat
- [ ] foreground element or particles for depth
- [ ] vignette
- [ ] glow on highlights
- [ ] grain
- [ ] motion (camera or element)

## 5. Build YOUR own identity (don't clone the reference)
Pick: **1 brand accent colour** (e.g. electric orange or royal blue), **1 title font**, **1 sonic logo** (a 2 s hit + whoosh),
**1 chapter-break device** (e.g. your own 3D emblem instead of the subject's logo), **1 end-screen layout**.
Keep the *style system* (meaningful colour worlds, chrome titles, cutouts, evidence) but make the surface yours.
