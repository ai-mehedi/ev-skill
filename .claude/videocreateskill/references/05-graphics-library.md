# 05 — Graphics & Animation Library

Every graphic type seen in the reference, with a frame to look at and a build recipe.
Frames are in `../reference-frames/`. Build each once as an **AE template comp** and reuse it.

---

## G1 — Chapter title "PART N" (3D chrome)
Frames: `12_part-title-green-chrome`, `06_part-title-minimal-grey`, motion `send-button-to-part-title-glow`
- Small "PART 3" in a pill or bar above. The TITLE in a heavy, wide, all-caps sans (Druk Wide / Montserrat Black / Clash Display Bold).
- Material: chrome bevel with a brand-colour inner glow + outer bloom. A thin HUD frame ring around it (arrows, crosshairs).
- **Build:** Blender (extruded text 0.15 depth, bevel 0.02, metallic 1, roughness 0.15, emission rim) **or** AE Cinema 4D renderer / Element 3D. Glow via Deep Glow or Glow ×2. Animate: scale 115→100 %, blur 30→0, light sweep across it (CC Light Sweep), then hold with a push-in. Exit: opacity + blur + scale 100→95 %.

## G2 — 3D logo morph / logo flythrough
Frames: `02_3d-chrome-logo-hands-lightning`, `03_3d-logo-macro-flythrough`, motion `3d-logo-hands-lightning-then-flythrough`
- The company logo as a thick chrome/glass object with a brand-colour emissive core. Dark-green fog BG. Black silhouette **hands** reaching toward it, **lightning** arcs.
- Used: cold open, every chapter break, and as a recurring "presence" in scenes (logo floating over a table of silhouettes).
- **Build:** Blender. See `09-blender-recipes.md` §B1.

## G3 — B&W cutout portrait on a dark grid
Frames: `16_bw-cutout-name-3d-logo`, `13_year-kinetic-text-bw-cutout`, `39_year-number-with-cutout`, `61_bw-cutout-kinetic-label`
- Real photo → cut out (Photoshop Select Subject) → B&W, high contrast → 2-4 px white or brand-colour **outer glow/stroke**.
- BG: near-black with a subtle **grid** (40-60 px squares at 8 % opacity) + stars/noise. Optionally a big 3D object (logo, year number) behind the person.
- Name: bold sans, white, often with a smaller grey sub-line ("didn't seem all that worried about AI").
- Animation: parallax push-in. The name types or slides in. A brand-coloured element (e.g. a coloured Google "G") pops in with an overshoot.

## G4 — Lower-third name label
Frame: `23_lower-third-name-label`
- Dark grey or brand-colour rectangle, white name (Inter SemiBold 28-36 px), a tiny role line underneath ("AI Genius", "Management Expert").
- Slides in from the left with a mask, 10 frames, ease-out. Sits near the person's head, not at the bottom of the frame.

## G5 — Kinetic quote text next to a speaker
Frame: `01_coldopen-interview-kinetic-quote`
- Key words of the quote in **white, heavy, all caps, 3 stacked lines**, placed in empty space beside the speaker, with slight depth blur. Each word pops in on the spoken word (scale 80→100 %, opacity, 3-frame stagger).

## G6 — "Voice of X" waveform audio card
Frames: `21_voice-of-waveform-card`, `25_voice-of-waveform-blurred-face`, `27_mic-voice-card-kinetic-text`
- When you have audio but no usable video: a card with an icon or avatar, "Voice of ___" label in small italics, and an **animated waveform line** driven by the audio (AE: Audio Spectrum/Waveform effect, or keyframes from Convert Audio to Keyframes). A subtitle line underneath.
- Variants: a clean white glass UI pill with a mic icon; a waveform over a blurred, darkened face; a waveform plus big kinetic text of the quote sitting in 3D below it.

## G7 — Tweet / social post card
Frames: `26_tweet-card-highlight`, `43_quote-card-yellow-highlight`
- Recreate the post as a clean card (dark or light mode) at 1.5× readable size. The camera tilts and pushes. The key phrase gets a **green or yellow highlight bar** wiping across it.
- Multiple posts: stack and cascade them (each enters 6 frames after the previous, with a slight rotation).

## G8 — Article / document highlight
Frames: `36_article-red-highlight`, `51_document-yellow-highlight`, `57_news-headline-push-in`, `30_document-on-desk-shallow-dof`
- A screenshot of a real article or statement, placed in 3D. A **yellow marker** (classic) or **red box with white text** (danger version) animates over the quote as it's read. Everything else blurs or darkens.
- Physical version: the document is a printed paper on a desk (Blender/Flow), with shallow DOF and a rack focus.

## G9 — Photo print (polaroid) layers
Frames: `10_photo-print-on-desk-3d`, `11_photo-handwritten-annotation`, motion `ai-video-shot-zoomthrough-to-photo-print`
- Archive photos as **printed photos with a white border**, a slight tilt, a drop shadow, a warm paper/dust texture, floating over a blurred, warm background.
- **Handwritten annotations** (marker font, or a hand-drawn stroke with a Trim Paths write-on) circle the people: names, arrows, quotes ("Sam is extremely good…").

## G10 — Year / number slam
Frames: `13_year-kinetic-text-bw-cutout`, `39_year-number-with-cutout`, `41_big-money-number-silhouette`
- A huge number (2015, $1,000,000,000) in heavy sans with brand-colour glow or chrome. Scale-in with motion blur. A person cutout or silhouette overlaps it (depth sandwich). Money numbers count up (Slider Control).
- Danger version: a red word ("terrified") with a chalky/brush texture next to white text.

## G11 — Keyword with silhouettes + coloured smoke
Frame: `14_silhouettes-red-smoke-keyword`
- Row of black crowd silhouettes in the foreground, back-lit; a big keyword ("AI") behind them, with red smoke/ink bursts (stock ink-in-water or smoke elements, Screen/Add blend).

## G12 — Flat icon infographic world
Frames: `24_flat-icon-infographic-mint`, `54_icon-grid-infographic`
- A single-colour background (mint green for the AGI section), white rounded icons with an outline style, a typewriter mono font (Courier Prime / IBM Plex Mono), and thin connector lines that draw on. The camera drifts and rotates slightly, then zooms through into the next diagram.
- Grid version: a repeating grid of person icons, with red X's popping in to show job loss. Central keyword in white.

## G13 — Annotated callout diagram
Frame: `31_annotation-callout-lines`
- Central logo + thin lines branching out to small caps labels ("MAKE OUTLANDISH COMMENTS", "LEGAL AND REGULATORY RISKS"). Lines write on (Trim Paths), then the labels fade in. Use for "reasons why" lists.

## G14 — HUD tech title
Frames: `44_hud-title-gpt3`, motions `hud-title-build-on`, `hud-to-date-text`
- Sci-fi UI frame: angled tab shapes, arrows (>>>), crosshair corner ticks, scan lines, small "@OPENAI" label. Text glows. It builds piece by piece (8-15 elements, 2-frame stagger). Glitch flicker on entry.
- Used for product/version names and dates ("30TH NOVEMBER 2022").

## G15 — Comparison bars / chart
Frame: `45_bar-comparison-chart`
- Two tall glass bars in 3D perspective, brand colour vs competitor colour, with small axis labels ("2 MONTHS" vs "4.5 YEARS"). The bars grow up with an ease-out. Keep it to 2-4 data points.

## G16 — Neon logo lineup
Frame: `46_neon-logo-lineup`
- Competitor logos as neon line icons over glowing vertical light bars, on black. They pop in one by one with a flicker and an SFX tick each.

## G17 — Photo grid with glow frames
Frame: `47_photo-grid-glow-frames`
- A grid of faceless avatar placeholders inside teal glowing frames. One frame flies forward and the real photo fades in (reveal). Good for "a group of 9 employees…".

## G18 — People board with stamps
Frame: `55_people-board-fired-stamp`
- Row of B&W portraits with name tags on a dark teal background, like an evidence board. Stamps slam onto faces: **FIRED / RESIGNED / SIGNED / LEAVE / NEW CEO**, in red or green with a white sans, a rotation of -6° and a 2-frame scale punch. The camera trucks along the row.

## G19 — Timeline
Frame: `60_timeline-days`
- Thin line with dots, labels ("FRIDAY — FIRED") and a big counter text ("5 DAYS"). Dots light up in sequence.

## G20 — Map with pins and connections
Frame: `08_map-pins-logo-motiongraphic`
- A stylised teal map, location pins pop in, lines connect to a central white logo circle. The camera drifts. Used for location-based products.

## G21 — UI recreation (chat box, search bar, phone app)
Frames: `05_ui-prompt-typing-chapter-reveal`, `49_3d-laptop-video-call`
- Rebuild the product UI cleanly in AE/Figma (don't screen-record at a low resolution). Type the text on with a cursor and a typing SFX. Put it in 3D with DOF and floating dust.

## G22 — Real vs Fake split / A-B comparison
Frame: `63_real-vs-fake-split`
- Two cards side by side with coloured labels (yellow "Real", red "Fake"). A cursor hovers and picks one.

## G23 — Retro CRT question screen
Frame: `34_retro-crt-question`
- A rhetorical question shown on an old computer monitor (Flow/Blender render with the text composited onto the screen, with scanlines and bloom). Use when the script asks "Now, you may wonder…".

## G24 — Light streaks / abstract tech transitions
Frame: `35_light-streaks-icon`
- Thin white light lines shoot across a dark gradient and converge into an icon (©). Saber / Trapcode Particular / stock light-streak elements.

## G25 — Neon diagram on brick wall
Frame: `62_neon-red-diagram`
- Red neon lines and icons on a dark brick wall, crossing to show conflict or deception. Neon flicker on entry + a buzz SFX.

## G26 — Sponsor segment world
Frame: `38_sponsor-orange-style`
- Same techniques, but in the sponsor's colour (orange/gold): sunburst rays, 3D logo badge, flying papers, hands holding icons, "1 MILLION+" number slam, the channel logo + sponsor logo lock-up at the end.

## G27 — End screen
Frame: `65_end-screen`
- "THANK YOU FOR WATCHING" in condensed bold, the channel logo in a circle, "SUBSCRIBE", an arrow pointing at the end-screen element slot. A dark textured background. 20 s.

## G28 — Text scramble / decode
Motion: `hud-to-date-text`
- Dates and codes appear or disappear through random-character scrambling (AE: Text Animator > Character Offset with a Wiggly selector, or a "decoder" expression). Glow green, tiny "x" crosses scattered on a dark grid.

## G29 — Logo → app-icon morph
Motion: `hud-to-date-text`
- The 3D chrome logo spins in (Y-rotation 180→0) and a rounded-square glass/metal tile grows behind it, so the logo "becomes" the app icon. HUD crosshair lines extend outward and the product name fades in beside it. Build it in Blender (tile = rounded cube, bevel 0.15) or AE Element 3D.

## G30 — "Lights-on" character reveal + 3D name
Motion: `blender-camera-dolly-name-labels`
- The person (real footage, or a Blender/Flow figure) starts as a silhouette. An exposure/key-light ramp over 20-30 frames reveals them, then their name appears as glowing extruded 3D text on the table in front of them. AE: Exposure keyframes + a light-sweep matte. Blender: animate the area light strength.

---

### Plugins and assets that make this faster
- **Glow:** Deep Glow (or native Glow ×2: radius 20 + 150).
- **3D in AE:** Element 3D / Cinema 4D Lite (or render in Blender).
- **Particles:** Trapcode Particular / native CC Particle World (floating dust: small, slow, low opacity).
- **Lightning:** Saber or Advanced Lightning.
- **Transitions:** native camera + motion blur (avoid cheesy preset packs).
- **Stock overlays:** film grain, dust and scratches, light leaks, smoke/ink, lens flares (any licensed overlay pack).
