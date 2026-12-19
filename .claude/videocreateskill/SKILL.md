---
name: business-mini-movie
description: Make long-form (25-45 min) faceless "business mini-movie" documentaries in the cinematic 3D + motion-graphics + news-evidence style (reverse-engineered from a MagnatesMedia-style company-history video). Covers script and storytelling structure, voiceover, chapter system, editing rhythm, camera movement, color grade, typography, every graphic type, audio/BGM/SFX mix, and a shot-by-shot tool map saying which shots to make in Google Flow (Veo), Blender, After Effects, Photoshop or stock/archive. Triggers on: "mini movie", "business documentary", "company story video", "magnates style", "documentary edit style", "shot list", "chapter title", "logo morph", "blender documentary shot", "google flow shot", "after effects documentary".
---

# Business Mini-Movie Skill (cinematic documentary style)

This skill is a **style bible + production system**. It was built by analysing a 39:38 reference video
(`The INSANE Truth About OpenAI`, 1080p30, 5,769 spoken words, 10 chapters) frame-by-frame
(595 frames at 1 per 4 s, 188 hard cuts, motion strips, full transcript, loudness analysis).

Use it to make **your own original stories** in the same *style*. Copy the craft, never the
footage, scripts, music, logo or channel identity of the reference channel.

---

## 0. The style in one paragraph

A calm, wry, British-sounding narrator tells a company's story like a thriller in **10 numbered
"Parts"**. Each sentence gets its own visual, so the picture changes every **2-4 seconds**, while
the camera **never stops moving** (slow push-ins, parallax, fly-throughs). Visuals mix five layers:
**(1) real evidence** (news clips, tweets, articles, documents with highlighter),
**(2) AI-generated cinematic "reconstruction" shots** (Google Flow/Veo),
**(3) Blender 3D scenes** (chrome logos, faceless mannequin people, holograms, dark rooms),
**(4) After Effects motion graphics** (kinetic text, cutout portraits, lower thirds, icon diagrams, HUDs),
**(5) a heavy finishing pass** (grade per chapter, grain, dust particles, glow, vignette, light leaks).
Each chapter is colour-coded (the subject's brand colour = "home", **red = conflict/danger**,
**B&W + one accent colour = people/evidence**, orange/gold = sponsor/money). Audio is a loud,
compressed, cinematic music bed under the VO with a whoosh or hit on nearly every graphic, and a
15-20 s **music-only chapter break** with a 3D logo morph into a glowing "PART N" title.

---

## 1. How to use this skill (workflow)

When the user asks for a video in this style, work through these files in order:

| Step | Read | Output |
|---|---|---|
| 1. Topic & angle | `references/01-storytelling-script.md` §1 | 1-line thesis + "the twist" |
| 2. Research → beat sheet | `references/01-storytelling-script.md` §2-3 | 10-part outline with cliffhanger kickers |
| 3. Script | `references/01-storytelling-script.md` §4-8 + `templates/script-template.md` | 5,000-6,500 words |
| 4. Voiceover | `references/02-voiceover.md` | VO WAV, 150-160 wpm |
| 5. Shot list | `references/08-shot-tool-map.md` + `templates/shot-list-template.csv` | 1 row per sentence, tool assigned |
| 6. Build assets | `references/09-blender-recipes.md`, `references/10-google-flow-prompts.md`, `references/05-graphics-library.md` | Blender renders, Flow clips, AE comps |
| 7. Edit | `references/03-editing-pacing.md`, `references/04-camera-movement.md` | Rough cut → fine cut |
| 8. Look | `references/06-color-typography.md` | Graded, finished picture |
| 9. Sound | `references/07-audio-bgm-sfx.md` | Final mix (-14 LUFS, -1 dBTP) |
| 10. QC & publish | `references/11-production-checklist.md` | Upload package |

The full timestamped breakdown of the reference video is in
`references/12-reference-breakdown.md`. Use it to check "how did they do X?".
Visual references are in `reference-frames/` (65 labelled stills) and `reference-motion/`
(11 motion strips, 8 frames per 4 s, showing how a camera move or transition plays out).
`reference-frames/INDEX.md` lists every frame with what it teaches.

---

## 2. The 12 non-negotiable rules of the style

1. **One sentence = one visual.** New image or new graphic beat every 2-4 s. No shot holds longer than about 6 s unless it is an archival quote clip.
2. **Nothing is static.** Every still gets a push-in (100→106 % over the shot), parallax, or drift. 3D shots always have a moving camera.
3. **Show the evidence.** Every claim is backed on screen by a tweet, headline, document, quote card or real clip, with the key words **highlighted** (yellow marker or red box).
4. **People are cutouts.** Real people appear as B&W cutouts with glow edges, on dark grid backgrounds, with a white-on-black name label. In reconstructions they are **faceless** (mannequins, silhouettes, backs of heads).
5. **Brand objects become 3D.** The company logo is a chrome/glass 3D object that morphs, shatters, glows, and is used as the chapter transition device.
6. **10 Parts, each with a title card.** "PART N" plus a curiosity title. Preceded by a cliffhanger line, 15-20 s of music only, and a logo-morph flythrough.
7. **Colour = meaning.** Home colour (subject brand) → normal story. Red → betrayal, danger, conflict. B&W → archive and people. Gold/orange → money and the sponsor segment.
8. **Real voices as receipts.** Every 1-3 minutes, play a 3-10 s archival soundbite (interview, podcast, keynote), subtitled small at the bottom. When video isn't usable, use a **"Voice of X" waveform card**.
9. **Every graphic has a sound.** Whoosh in, hit on land, riser into reveals, typing on UI, paper on documents.
10. **Simple analogies for complex ideas** (e.g. "hot dog / not hot dog"), each visualised with a dedicated graphic.
11. **Finishing layers on everything**: film grain, floating dust particles, vignette, bloom/glow, occasional light-leak flashes.
12. **End on the present + a hand-off.** "So, where are we up to?" → present-day update → end-screen pitch for a related video ("Trust me, it's a crazy one").

---

## 3. Key numbers (measured from the reference)

| Metric | Value |
|---|---|
| Runtime | 39:38 (10 parts + intro + sponsor) |
| Words | 5,769 → **≈155 wpm** speaking rate (excluding music breaks) |
| Intro (cold open) | 46 s (archival quote 10 s → thesis → stakes) |
| Chapter length | 2-8 min (avg 3.5 min) |
| Music-only chapter break | 14-20 s (×9) |
| Visual change | every 2-4 s (hard cuts are only 188; most changes are camera-move transitions inside continuous comps) |
| Sponsor | at 17:57 (45 % mark), 60 s, own orange visual style |
| Archival soundbites | ≈25 across the video, 3-15 s each |
| Loudness | Integrated -13.1 LUFS, LRA 5.2 LU (very compressed), VO sections ≈ -12.5 LUFS, music-only breaks ≈ -16 LUFS, cold-open hype ≈ -10 LUFS |
| Frame | 1920×1080, 30 fps (make it 4K/30 if you can) |

---

## 4. Tool split (what to make where)

| Tool | Approx. share of screen time | Used for |
|---|---|---|
| **After Effects** (or HyperFrames / Motion Canvas) | ~40 % | Kinetic text, cutout portraits, lower thirds, tweet/article cards with highlights, icon diagrams, maps, charts, HUD titles, waveform voice cards, photo-print 3D layers, every composite and transition |
| **Blender** | ~20 % | 3D chrome logo morphs, PART title environments, faceless mannequin reconstructions (board room, protest, office), hologram wireframe people, server halls, top-down tables, diorama rooms, tunnels |
| **Google Flow (Veo)** | ~15 % | Photoreal cinematic reconstructions: a founder at a desk at night, a silhouette at a window, an eye macro, money, parachutes, crowds. Always faceless or unidentifiable people |
| **Archive / news / stock** | ~20 % | Interviews, keynotes, TV news, product demos, screen recordings, real headlines |
| **Photoshop** | prep | Cutouts, B&W portraits, printed-photo textures, sign and paper props, thumbnails |

See `references/08-shot-tool-map.md` for the full decision table, with the reference timestamp for each shot type.

---

## 5. Legal and ethics guardrails (always apply)

- **Archival clips:** keep them short (3-15 s), transform them (grade, frame, subtitle, comment on them) and attribute the source on screen. Never let long stretches of someone else's footage play.
- **AI shots of real people:** never generate a photoreal real person doing something they didn't do. Use faceless mannequins, silhouettes, backs of heads, or real photos.
- **Logos and trademarks** can be shown for commentary. Don't imply endorsement.
- **Disclose** the sources (books, articles) in the description and say you're presenting research, not breaking news. The reference does this.
- **Don't clone** the reference channel's name, intro, logo, end screen, music or exact titles. Build your own brand colour, title font and sonic logo (see `references/06-color-typography.md` §5).
