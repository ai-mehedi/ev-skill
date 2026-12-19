# 09 — Blender Recipes (3D documentary shots)

Blender 4.x, Cycles for hero shots (logo, titles), EEVEE for fast character scenes.
Render settings for every recipe unless stated: 1920×1080 (or 3840×2160), 30 fps, motion blur ON (shutter 0.5),
Filmic/AgX view transform, "High Contrast" look, PNG sequence or ProRes 4444 with alpha where needed.

---

## B1 — Hero 3D chrome logo (the "logo morph" asset)
Ref: frames 02, 03 · motion `3d-logo-hands-lightning-then-flythrough`
1. **Model:** import the logo as an SVG (File > Import > SVG) → Convert to Mesh → Extrude 0.1-0.2 m → Bevel modifier (amount 0.01-0.02, segments 4) → Weighted Normal modifier. (For an interlocking logo, extrude each strand separately and offset them in Z so they weave.)
2. **Material "Chrome-Glass":** Principled BSDF: Metallic 1.0, Roughness 0.12-0.2, base colour light grey. Add a **second material on the bevel faces**: Emission in the brand colour (green #19C37D, strength 5-15) → glowing edges. Optional glass core: Transmission 1, IOR 1.45, with a coloured volume absorption.
3. **World:** black, plus an **HDRI** (studio) at low strength purely for reflections. Use the Light Path > Is Camera Ray trick to hide it from the camera.
4. **Lights:** 2 area lights (rim left in the brand colour, rim right cold white) + one small spot from the top.
5. **Atmosphere:** a Volume Scatter cube (density 0.01-0.03) for light beams. Fog green-tinted.
6. **Camera animation (5-8 s):** start wide, slow orbit 20° + dolly in → end in a **macro pass through a gap in the logo** (focal length 85-135 mm, DOF f/1.4 on the near strand).
7. **Morph variant:** keyframe a Shape Key (or a Geometry Nodes "Set Position" with noise) so the strands twist and unfold; or use a Boolean/Remesh dissolve. Simplest morph: 3 separate logo objects scale/rotate past each other while the camera passes through.
8. **Shatter variant:** Cell Fracture add-on (built-in, enable it) → rigid body with a small explosion force field → render shards with motion blur over black, with alpha for AE.
9. **Hands + lightning:** comp in AE (silhouette hands from Flow/stock, Saber lightning) or model low-poly hands with a black rim-lit material.

## B2 — Logo "presence" plate
Logo floating above a round table of silhouettes (ref 19:56): the B1 logo + 4-6 dark mannequins around a table, top light, fog. Slow orbit.

## B3 — Logo as a 3D wall/sign
Big extruded logo text on a concrete wall (ref 19:52, 21:24): Text object, extrude 0.05, brushed-metal material, a grazing area light, slight push-in.

## B4 — PART title environment
Ref frames 06, 12
- Text object in a heavy wide font, extrude 0.08, bevel 0.01, chrome material + emission rim (as B1).
- Small "PART N" pill above (a rounded box with emission).
- A **HUD ring**: thin torus/curve circles + arrows (curve objects with emission), slowly rotating.
- Volumetric fog + particles (a particle system of tiny emissive spheres, slow random velocity).
- Animation: the camera starts behind the logo (B1), flies through it, then the title appears as the logo strands pull apart. Hold 3 s with a 2 % push.
- Render the title on alpha so the text can be re-typed in AE for each chapter. **Or:** render ONE environment + logo pass, then do the chapter text in AE (faster, recommended).

## B5 — Faceless mannequin characters (the reconstruction cast)
Ref frames 40, 42, 52, 53, 59
- **Characters:** Mixamo "X Bot/Y Bot" or any free low-poly human → give them a **smooth white or silver mannequin material** (Roughness 0.3, Metallic 0.3-0.6) with **no face features**. Clothes: simple black/red/khaki shirts (MB-Lab, MakeHuman, or Mixamo characters with masked faces).
- **Animation:** Mixamo (free): talking with gestures, pointing, sitting, typing, clapping, celebrating, holding a sign, walking. Import the FBX → Action → NLA to blend clips.
- **Look:** dark set, 1 key light, coloured rim light (red for conflict, green for the company), floor reflection (roughness 0.2), volumetric haze.
- **Camera:** slow orbit or handheld (Noise modifier), 50-85 mm, shallow DOF.

## B6 — Office / whiteboard scene
Ref frame 40 · motion `blender-mannequin-handheld-orbit`
- A room with a window (sunlight + volumetric shafts), a whiteboard plane with an **image texture of handwritten notes** (write it on paper or in Procreate, scan it, use it as a texture), 3 mannequins gesturing.
- Animate the whiteboard text appearing: a Mix shader driven by a black→white gradient mask moving left→right.

## B7 — Protest / crowd / celebration
Ref frames 42, 56 + 31:00, 33:20
- **Crowd:** Geometry Nodes "Instance on Points" with 3-5 Mixamo variants (baked to Alembic or use animation-nodes offsets) or a particle system with collection instances + a random rotation.
- **Signs:** a plane with cardboard material + an image texture of a hand-drawn slogan.
- Red/orange back light for anger, mixed party lights for a celebration. Camera at eye level, slow truck.

## B8 — Hologram people and objects
Ref frames 28, 29 · 12:08-12:44
- Shader: **Wireframe node** (pixel size 0.5-1) → Emission (cyan/blue, strength 10) mixed with a **Layer Weight Fresnel** emission rim + transparency (Mix with Transparent BSDF via a noise texture for a flicker).
- Add a slow-scrolling **noise or wave texture** in Z (driven by #frame) for the "data scan".
- Particles: point cloud on the surface (Geometry Nodes Distribute Points on Faces → Instance tiny icospheres) for a "made of data" look.
- Sets: a dark room with a red floor glow (vs a human playing chess), or a server hall (B11). Colour-code multiple AIs (red/blue/yellow).

## B9 — Top-down round table, crane down
Ref frame 17 · motion `blender-topdown-crane-down-light-reveal`
- A round table (cylinder, dark wood) + 10 chairs + 10 mannequins (sitting animation) in a circle (Array with an Empty for rotation). Glasses/plates as small props.
- Camera: straight down (rotation X 0°), animate Z from 9 m → 5 m over 4 s. A spotlight above (cone 60°, power ramps 0 → full over the first second = "lights come on").
- Grade later: cold green-grey, vignette, grain.

## B10 — Diorama room on a pedestal + date label
Ref frame 50 · 27:12
- A miniature living-room set (sofa, table, TV, plant: free BlenderKit/Poly Haven assets) **cut open like a dollhouse**, sitting on a white pedestal box in an infinite grey studio.
- Camera pulls back to reveal the pedestal. Date label ("FRIDAY / November 17th 2023") is added in AE, tracked onto a floating card.

## B11 — Server hall / giant screen flythrough
Ref 08:52-09:00
- Array of server racks (boxes with emissive green LED strips: an image texture or small emissive planes), a reflective floor, fog.
- Silhouette mannequins (black material) standing before a big emissive screen plane; the screen has an **image sequence** from your AE graphic.
- Camera dollies toward the screen and pushes through it (cut to the AE graphic full frame).

## B12 — Dark red "interrogation" room with floating screens
Ref frame 53 · 28:32-29:24
- A dark grey box room, one faceless red-lit figure in a chair, 10-20 floating emissive white planes (screens) at random angles around them (Geometry Nodes scatter on a sphere).
- Screens show images (applied as textures) of the theories being discussed. Slow orbit + push.
- The same set is re-used for multiple shots: wide (screens in a dome), medium (figure), close (one screen).

## B13 — Long board table with day labels
Ref frame 59 · 32:32
- A very long black table with red emissive under-glow strips, 4-8 mannequins seated, a dark floor. Camera: a high three-quarter angle, slow truck. Big day word ("MONDAY") either as 3D text lying on the table or added in AE.

## B14 — Car / object vignette
Ref 19:32-19:48: a free car model (Sketchfab CC0/BlenderKit), a top-down shot driving away down a dark road through trees, headlight glow. A speech bubble with money is added in AE.

---

### Free asset sources
Mixamo (characters + animations), Poly Haven (HDRIs, textures, models), BlenderKit, Sketchfab (check licences), Quixel (via Fab).

### Render-time tips
- EEVEE (Next) for mannequin scenes: ≈ 2-6 s/frame. Cycles only for the logo/title hero shots, with denoise on and 128-256 samples.
- Render **passes with alpha** (logo, shards, text) and comp the glow, fog and particles in AE. Faster and easier to tweak.
- Build one "studio" .blend per set (table, red room, server hall) and re-shoot many angles from it. That's how the reference gets so many 3D shots.
