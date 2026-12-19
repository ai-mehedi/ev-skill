# 10 — Google Flow (Veo) Prompts for the Cinematic Shots

Google Flow generates the photoreal "reconstruction" and mood shots. Rules:
- **Never** generate an identifiable real person. Use: the back of a head, silhouettes, hands, eyes (generic), crowds, faceless figures, or objects.
- **8 s clips, 16:9, 1080p.** You'll use 2-4 s of each. Generate 2-4 variations and pick the best.
- Every prompt names: **subject + action + setting + lighting + camera move + lens + mood + colour palette + "cinematic documentary, film grain"**.
- Keep a consistent "film look" suffix so all clips match:

```
STYLE SUFFIX:
cinematic documentary reconstruction, shot on ARRI Alexa, 35mm anamorphic lens, shallow depth of field,
volumetric haze, soft film grain, high contrast, crushed blacks, subtle vignette, no text, no logos
```
(Add the chapter palette: "teal and emerald green colour palette", "warm golden hour amber palette", "deep red danger lighting", "desaturated grey palette".)

---

## Prompt bank (by shot job)

### Founder origin / early days
1. `A young man seen from behind wearing a backpack, standing on a university lawn looking at historic sandstone buildings at sunset, sun flare, slow dolly-in toward him, warm golden hour amber palette. + STYLE`
2. `A young programmer seen from the side in silhouette, typing at an old desktop computer in a dark bedroom at night, desk lamp glow, the monitor lighting his face only as a rim, slow push-in, 2000s era. + STYLE`
3. `Back view of a young man in a dark shirt drawing on a whiteboard full of messy diagrams, cup noodles and empty cups stacked on the desk beside him, late night, warm lamp, slow handheld push. + STYLE`
4. `A garage startup at night, two figures seen from behind working at laptops among boxes and cables, a single bulb, slow lateral track. + STYLE`

### Metaphors (literal images of figurative phrases)
5. `A lone parachutist descending toward a tropical island at golden hour, the sky orange, wide shot, slow tilt down. + STYLE` (→ "parachute him into an island")
6. `Silhouetted tribal figures around a fire at night on a beach under a huge full moon, embers rising, slow push. + STYLE`
7. `A chess board in a dark room, a hand moving the king piece, dramatic top light, macro slow dolly. + STYLE` (power games)
8. `A ship's captain's wheel in a storm, rain, lightning flashes. + STYLE` (takes control)

### Eyes, hands and faces (emotion without identity)
9. `Extreme macro of a human eye opening slowly, iris detail, a reflection of a glowing screen in the pupil, dark background, slow push into the pupil. + STYLE`
10. `Two hands shaking firmly in silhouette against a bright green-lit background, smoke, slow motion. + STYLE`
11. `Hands pressed together pleading, warm orange side light, black background, slow push. + STYLE`
12. `Black silhouette hands reaching toward a glowing object in darkness, lightning arcs, green light. + STYLE` (plate for the logo comp)

### Groups and silhouettes
13. `Three executives seen from behind in silhouette standing before a giant glowing screen in a dark room, haze, slow dolly forward. + STYLE`
14. `A group of anonymous people in silhouette pressing their palms against a glass wall, a bright light behind the glass, slow push. + STYLE`
15. `A crowd of silhouettes at a night rally holding up signs, backlit by orange stage light, slow truck. + STYLE`
16. `Office workers celebrating, seen from behind in silhouette against a bright window, confetti, slow motion. + STYLE`

### Money and power
17. `A hand fanning out a thick stack of hundred-dollar bills toward the camera, black background, slow motion, rim light. + STYLE`
18. `Stacks of cash catching fire on a dark table, embers flying, deep red danger lighting, slow push. + STYLE`
19. `An empty boardroom with a long black table at night, city lights through the windows, red accent light, slow dolly down the table. + STYLE`
20. `A man in a suit seen from behind sitting in a large leather chair surrounded by piles of money in a dark room, single top light. + STYLE`

### Places and atmosphere
21. `A modern glass office building at night, a few lit windows, rain, slow crane up. + STYLE`
22. `An empty open-plan office at night with a single worker at a glowing monitor far away, cold blue light, slow push. + STYLE`
23. `An endless server room with blinking green lights and fog, slow dolly forward between the racks. + STYLE`
24. `Rain on a window at night with blurred city lights behind it, a figure silhouette inside, slow push. + STYLE`
25. `An old 1990s CRT computer on a wooden desk in a dim study, glowing screen, slow push toward the screen. + STYLE` (comp the question text in AE)

### Future / sci-fi (final chapter)
26. `A person wearing a VR headset standing in a dark modern living room, the TV glowing, slow orbit. + STYLE`
27. `A surfer riding a huge turquoise wave next to towering cliffs, aerial drone shot, hyperreal. + STYLE` (virtual-world fantasy)
28. `A lone figure in a hat walking through a golden wheat field toward the camera at sunset, wind, wide. + STYLE`
29. `Planet Earth from space at night with glowing city lights, slow rotation, a subtle red solar glow at the edge. + STYLE`

---

## Flow workflow tips
- Use **Frames to Video** (start/end frame) when you need a precise composition: make the start frame in Photoshop/an image model, then let Flow animate it.
- Use **Extend** to make a longer camera move, and **Jump to** to keep the same scene for a reverse angle.
- Generate the **plate without text**, then do all text/labels in AE (AI text looks wrong).
- Upscale to 4K (Topaz or Flow's own upscaler) when you push in heavily.
- Grade Flow clips with the same world adjustment layer as everything else, so they match the Blender and archive shots.
- Keep a `flow_prompts.csv` (shot id, prompt, seed/version, chosen take) for re-generation.

Ask the user before spending generation credits on a big batch. Estimate the count first (≈40-70 Flow shots per 40-min video).
