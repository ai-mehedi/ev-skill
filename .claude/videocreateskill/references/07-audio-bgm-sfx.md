# 07 — Audio: BGM, SFX & Mix

## 1. What was measured in the reference
| Section | Integrated loudness | Notes |
|---|---|---|
| Full video | **-13.1 LUFS**, LRA **5.2 LU**, true peak +0.8 dBFS | very loud and compressed (YouTube turns it down to -14) |
| Cold open (VO + hype music) | **≈ -10 LUFS** | the loudest part: full-band music under the VO |
| Body VO + bed | **≈ -12.5 LUFS** | the music bed sits well under the VO |
| Music-only chapter break | **≈ -14 to -16.5 LUFS** | the music swells, but stays below the VO sections |

The spectrogram of the first 2 minutes shows: a dense full-band music bed under the cold open,
then a **music-only break** with a riser and SFX build at 46-58 s, **a hard cut to near-silence at 60 s**,
then the VO comes back with a thinner bed and **many transient SFX spikes** (whooshes, hits, clicks) roughly every 1-3 s.

## 2. Music (BGM) system
- **Genre:** cinematic hybrid trailer / dark ambient / documentary tension: pulsing synths, low strings, piano motifs, big drums at peaks. Lighter "curious" pizzicato/plucks for explainer sections, and uplifting electronic for success moments.
- **One track per chapter** (sometimes two). Change the track at each chapter break. **Match the mood to the colour world** (green tech = pulsing synth; red conflict = dark drones + heartbeat drums; warm past = soft piano; sponsor = upbeat).
- **Cold open:** the most energetic track in the video. It builds to a peak exactly on the title promise.
- **Chapter break:** the bed rises to full volume → riser (2-4 s) → **impact/boom on the PART title** → ring-out → new bed starts under the first VO line.
- **Dramatic beats:** cut the music to **silence** for 0.5-1 s before a shocking line ("…Sam Altman was fired."), then hit.
- **Sources (licensed):** Epidemic Sound, Artlist, Musicbed, Soundstripe (search "dark documentary", "tension pulse", "cinematic hybrid", "investigation"). Keep the licence for every track.

## 3. SFX system (the hidden secret of this style)
Every visual event gets a sound. Build a library with these folders:

| Category | When | Examples |
|---|---|---|
| Whoosh (short, airy) | card or label slides in, camera move | swish, air pass |
| Whoosh (big, cinematic) | zoom-through transition, chapter break | sub whoosh, reverse whoosh |
| Impact / hit | title land, number slam, stamp (FIRED) | boom, sub drop, metal hit, punch |
| Riser | before reveals and titles | synth riser, reverse cymbal, tension build |
| UI | typing, cursor click, notification, send | keyboard clicks, mouse click, pop, ding |
| Paper | documents, photo prints | paper slide, page flip, photo drop |
| Glass / shatter | shatter transitions | glass break, crystal hit |
| Electric | logo lightning, neon, hologram | zap, hum, neon flicker buzz, digital glitch |
| Money | money shots, numbers | cash register, coin, bill riffle |
| Crowd / ambience | crowds, offices, protests, parties | room tone, crowd murmur, chant |
| Heartbeat / drones | tension | low heartbeat, sub drone |
| Camera / tech | photo appears | shutter, scanner beep |

Placement rules:
- SFX lands **1-2 frames before** the visual hit (the ear perceives sound a bit late).
- Whoosh peak = the moment of fastest movement.
- SFX sit **6-10 dB under the VO**. Hits can be louder in music-only breaks.
- Don't put SFX on top of a VO's key word. Nudge them into the gaps.

## 4. Mix chain and targets
```
VO bus:     EQ → compressor (3:1) → de-esser → limiter      (≈ -16 LUFS alone)
Music bus:  EQ dip 1-4 kHz by 3 dB (makes room for the voice) → sidechain duck from VO (-6 to -10 dB, attack 20 ms, release 300 ms)
SFX bus:    light compression, high-pass 40 Hz
Archive bus: HPF 100 Hz, noise reduction, loudness-matched to VO
Master:     glue compressor 2:1 → limiter
Targets:    -14 LUFS integrated (YouTube), true peak -1 dBTP, VO always intelligible
```
Music level under VO: **-18 to -22 dB** below the VO peaks in the body. **-6 to -10 dB** in the cold open. Full level in breaks.
(The reference is mastered hotter, at -13 LUFS with peaks above 0. Don't copy the clipping.)

## 5. Audio checklist per chapter
- [ ] new music bed matching the colour world
- [ ] chapter break: swell → riser → impact → ring-out
- [ ] SFX on every graphic entrance and transition
- [ ] silence before the biggest line of the chapter
- [ ] archival clips cleaned and subtitled
- [ ] no music clashing with the VO (sidechain on)
