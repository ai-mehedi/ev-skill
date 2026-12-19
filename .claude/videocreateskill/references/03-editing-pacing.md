# 03 — Editing & Pacing

## 1. The rhythm
- **Picture changes every 2-4 s.** Only 188 hard cuts in 39 min. Most changes happen *inside* a continuous comp: the camera pushes through a logo into the next scene, a new element builds on, the frame wipes or shatters. Think "**one long camera move per paragraph**", not "cut, cut, cut".
- **Paragraph = one scene/world.** E.g. the Loopt paragraph lives on a teal map, the AGI paragraph on a mint-green flat-icon world, the board coup in a dark-red Blender room. When the paragraph ends, transition to a new world.
- **Hold longer** (5-15 s) only for archival soundbites, documents being read, and the climax's 3D reconstructions.
- **Speed up** in the climax: pacing in Part 9 is 1.5-2 s per beat, with many label slams (FIRED, RESIGNED, SIGNED, LEAVE).

## 2. Edit layer stack (top to bottom, in every sequence)
```
V8  Finishing: grain (8-12 %), dust/particles (screen), vignette, light-leak flashes
V7  Subtitles for soundbites
V6  Kinetic text / labels / highlights
V5  Graphics: cards, icons, lower thirds, cutouts
V4  Overlays: glow, smoke, sparks, lightning, lens flares
V3  Main picture (Flow clip / Blender render / archival)
V2  Background (dark grid, gradient, paper, texture)
A1  VO          A2  Archival audio
A3  Music bed   A4  SFX whooshes/hits   A5  SFX ambience/foley   A6  Risers/stingers
```

## 3. Transition toolkit (and how often the reference uses each)

| Transition | Frequency | How |
|---|---|---|
| **Zoom-through** (push the camera into an object until it fills frame, revealing the next shot inside it) | ★★★★★ | AE: 3D camera dolly or scale 100→400 % with Motion Blur on, an expo ease, 12-18 frames. Next shot starts at 130 % scaling down to 100 % |
| **Match cut on shape** (round logo → round eye; brain → glowing orb) | ★★★★ | line up the shapes' positions and sizes across the cut. Add a 4-frame flash |
| **Shatter / glass break** (logo explodes into shards, reveals the eye) | ★★★ | AE Shatter, or a Blender cell-fracture render with alpha, plus a glass-break SFX |
| **Light-leak / white flash** | ★★★ | 6-10 frame additive light leak over the cut |
| **Blur dissolve** | ★★★ | Gaussian blur 0→40 out, 40→0 in, 10 frames |
| **Whip pan** | ★★ | 8 frames of directional blur + position offset, whoosh |
| **Fade to black** | at every chapter end | 12-20 frames, then 0.5-1 s of black before the logo morph |
| **Hard cut on a beat** | in climaxes | cut on the music hit or SFX impact |
| **Photo-print slide** (the photo slides in over the previous shot like a print dropped on a table) | ★★★ | 3D layer, slight rotation of 5-12°, drop shadow, settle overshoot |

## 4. Chapter break recipe (14-20 s, used 9 times)

```
t=0.0   VO kicker line ends. Its last word lands on a music hit
t=0.0   picture: last image pushes in slowly, then fades to black (0.5 s)
t=1.0   3D logo (chrome/glass, brand colour glow) fades up in the dark, rotating
t=3-8   camera flies through/around the logo: macro surface, lightning arcs, morph
t=8-11  logo opens and reveals "PART N" (small, in a pill/bar) + TITLE (huge, chrome extrude, bloom)
t=11-14 title holds with slow push-in, particles drift, light sweep across the letters
t=14-16 title fades and drops away into black (title dissolve with a glow trail)
t=16    hard cut to the first visual of the new chapter as the VO starts. Music switches to the next bed
```
Audio: the music bed rises to full volume (no VO) → riser into the title → impact/boom on the title reveal → tail ring-out → silence or a new bed.

Variant (used for Part 1): a fake **chat UI**. The camera drifts over a prompt box, a cursor types
"Tell me the name of Part 1", clicks send, and the answer glows up as the title.
Make your own variant that fits your topic (search bar, phone notification, terminal, newspaper).

## 5. Archival clip handling
- Never full-frame and raw. Do at least two of these: **desaturate 30-100 %**, **vignette**, **slight push-in**, **letterbox/rounded frame on a dark BG**, **subtitle**, **source-logo visible**.
- Interview clips often get **kinetic quote text** next to the speaker (e.g. "INCREDIBLE AMOUNT OF POWER" in white bold, with depth of field).
- TV news: keep the network chyron visible (it's proof). Crop to 3-10 s.

## 6. "Evidence" sequences (tweets, articles, documents)
1. Show the whole artefact small, on a dark or blurred background (2 s).
2. Camera pushes in and tilts (3D layer at a 10-20° Y rotation) toward the key sentence.
3. The highlight animates across the key words (yellow marker, left→right, 10-15 frames) **exactly as the VO says those words**.
4. Optional: blur the rest of the document. Add a cursor or a red box.

## 7. Rough → fine cut process
1. Lay the VO and archival clips first (radio edit). Lock the timing.
2. Drop chapter-break music and titles in.
3. Place a placeholder card for **each sentence** with its tool tag (from the shot list).
4. Replace placeholders with real assets, in this order: archival → AE graphics → Blender → Flow.
5. Add the transitions, then the SFX pass, then the grade and finishing layers, then the music mix.
6. Watch at 1.5× speed. Anywhere you get bored, add a beat (a new element, a camera change or an SFX).

## 8. Software options
- **Premiere Pro + After Effects** (closest to the reference workflow), or **DaVinci Resolve** (Fusion for comps), or **HyperFrames** (HTML→video, programmable kinetic text and cards; see the hyperframes skills).
- Keep a **template project** with: PART title comp, lower third, tweet card, article highlight, voice-of card, cutout-portrait rig, grain/dust adjustment layer, chapter-break audio stack.
