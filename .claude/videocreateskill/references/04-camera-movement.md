# 04 — Camera Movement

Rule: **the camera is always moving**, but slowly. Fast moves happen only at transitions.

## 1. Move library

| # | Move | Where it's used in the reference | Settings |
|---|---|---|---|
| C1 | **Slow push-in** | every still, cutout, document, title | Scale 100→106 % (or AE camera Z +150 px) across the shot, linear or ease-out. Never ease-in-out on long holds (it feels like it stops) |
| C2 | **2.5D parallax** | cutout portraits on grid BG (03:46), photo prints on a desk (01:29) | Split into 3-5 layers (BG / mid / subject / FG particles) at different Z depths. AE 1-node camera, 2-5 s, 50-200 px dolly |
| C3 | **Fly-through / zoom-through** | logo macro (00:16), into the eye (01:17), into the screen (09:00), into the photo (01:28) | Push until the object fills the frame. Expo ease-in on the last 12 frames + motion blur. The next scene starts already moving |
| C4 | **Orbit** | 3D logo (00:12), Blender mannequin scenes (20:08), hologram people (12:36) | Blender: camera parented to an empty that rotates 10-25° over 4-6 s |
| C5 | **Top-down crane down** | round-table meeting (04:52) | Blender: camera looking straight down, descending (Z -2 m over 4 s), lights fade up |
| C6 | **Slow dolly + rack focus** | documents on a desk (13:50), office scenes | Blender/Flow: f/1.8-2.8 DOF, focus pulls from FG object to subject |
| C7 | **Handheld micro-shake** | AI cinematic reconstructions, mannequin scenes | AE Wiggle on the camera position (freq 0.5-1, amp 3-8 px) + rotation (0.3°) |
| C8 | **Tilt-and-push on a 3D card** | tweets, articles, chat UI (00:48, 27:24) | Card on a 3D layer at Y-rot 15-25°, X-rot -5°. The camera pushes toward the key line while the rotation eases to 5° |
| C9 | **Lateral track (truck)** | people lineups (29:48, 31:44), timeline (33:08) | Camera X move 200-600 px across a row of cards, linear |
| C10 | **Snap zoom / punch-in** | climax label slams (FIRED, SIGNED) | 2-4 frame scale 100→112 %, then settle. Paired with an impact SFX |
| C11 | **Rotation drift** | logo close-ups, AGI flat graphics | Z-rotation 0→3° over the shot + push-in |
| C12 | **Pull-out reveal** | the 3D diorama room with a date label (27:12), "OpenAI" crowd shots | Start tight on a detail, pull back to reveal the whole set and the label |

## 2. Motion feel
- **Easing:** default to **ease-out (decelerating)** for entrances and **linear** for long drifts. Use the AE Graph Editor: influence 70-85 % on the landing keyframe.
- **Overshoot** on landing cards and labels: 1-2 frames past, then settle (bounce expression, low amplitude).
- **Motion blur ON** for every moving layer (shutter 180°, 16 samples).
- **Depth of field ON** in any 3D comp with depth (aperture large, blur 40-80 %).

## 3. AE expressions
```js
// Constant push-in for any layer (scale), from layer in-point to out-point
s = linear(time, inPoint, outPoint, 100, 106); [s, s]

// Handheld camera wiggle (put on Camera Position)
wiggle(0.8, 6)

// Gentle overshoot settle (on Position/Scale after the last keyframe)
amp=.06; freq=2.5; decay=6;
n=0; if (numKeys>0){ n=nearestKey(time).index; if(key(n).time>time) n--; }
if (n==0) value; else { t=time-key(n).time; v=velocityAtTime(key(n).time-thisComp.frameDuration/10);
value + v*amp*Math.sin(freq*t*2*Math.PI)/Math.exp(decay*t); }
```

## 4. Camera in Google Flow / Veo prompts
Always put the camera move in the prompt: *"slow dolly-in"*, *"slow orbit right"*, *"top-down crane descending"*,
*"handheld, subtle shake"*, *"rack focus from foreground to subject"*, *"macro push into the eye"*.
Keep Flow clips to 4-8 s. You'll use 2-4 s of each.

## 5. Camera in Blender
- Camera focal length: 35 mm for rooms, 50-85 mm for characters, 100 mm+ macro for logos.
- Use a "Track To" constraint on an empty, and animate the empty for smooth orbits.
- Add a Noise F-modifier on the camera rotation (strength 0.2-0.5) for a handheld feel.
- Render 24-30 fps with motion blur on. Render at 1.5× the shot length you need, so you have room to trim.
