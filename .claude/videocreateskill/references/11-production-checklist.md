# 11 — Production Pipeline & Checklist

## 1. Timeline (solo creator, 1 video ≈ 35-40 min)
| Phase | Days | Output |
|---|---|---|
| Research (2 books/long reads + 15-30 articles + interviews) | 3-5 | source doc with timestamps of usable soundbites |
| Beat sheet + script + fact check | 3-4 | 5-6.5k-word shot script |
| VO record/generate + clean | 1 | VO stems per chapter |
| Shot list + asset plan | 1 | CSV with ~500-650 rows (one per sentence) |
| Archive pull (clips, screenshots, tweets, headlines) | 1-2 | `/archive` folder, named by shot id |
| Flow generation (40-70 shots) | 2 | `/flow` |
| Blender sets + renders (8-12 sets, 40-80 shots) | 4-7 | `/blender` |
| AE graphics (templates first, then fill in) | 5-8 | `/ae` |
| Edit: radio edit → assembly → fine cut | 3-4 | locked picture |
| Grade + finishing + SFX + music mix | 2 | master |
| Thumbnail + title + description + chapters | 1 | upload package |
The reference creator says "we spend hundreds of hours editing". A team (writer, 3D artist, motion designer, editor) can do this in 2-3 weeks.

## 2. Folder structure
```
/PROJECT_TopicName
  /01_research   sources.md, quotes.md (with links + timestamps)
  /02_script     script_v1.md, shot_script.md
  /03_vo         ch00_coldopen.wav … ch10.wav
  /04_shotlist   shotlist.csv
  /05_assets
     /archive  /flow  /blender  /ae_renders  /photos_cutout  /sfx  /music
  /06_project    premiere/resolve, ae, blender files
  /07_exports    master.mov, youtube.mp4, thumbnails
```

## 3. Pre-publish QC checklist
**Story**
- [ ] Cold open under 50 s, with a soundbite in the first 5 s
- [ ] 8-10 Parts, each ending on a kicker
- [ ] At least 2 plant/payoff callbacks
- [ ] Sponsor placed after a cliffhanger, ≈45 %
- [ ] Ends with a present-day update + a hand-off to the next video
- [ ] Allegations hedged ("reportedly", "it's believed"), facts double-sourced

**Picture**
- [ ] No still is ever static
- [ ] No shot over 6 s without a new element (except soundbites)
- [ ] Every chapter has its own colour world
- [ ] Every claim has on-screen evidence with a highlight
- [ ] Real people are only shown via real photos/clips; reconstructions are faceless
- [ ] Grain + vignette + glow on everything; titles are legible on a phone
- [ ] Archival clips are short, transformed and attributed

**Sound**
- [ ] -14 LUFS integrated, -1 dBTP
- [ ] VO clear over the music everywhere (check on phone speakers)
- [ ] SFX on every graphic. Silence before the biggest line
- [ ] Chapter break: swell, riser, impact on the title

**Upload package**
- [ ] Title (≤60 chars, curiosity + a CAPS hype word): `The INSANE Truth About ___`
- [ ] Thumbnail: subject cutout + the brand logo in 3D/glow + 2-4 words max, dark background, one accent colour
- [ ] Description: hook paragraph, sponsor link, sources ("most influential: Book A, Book B"), disclaimer, chapters (00:00 Intro, 00:46 Part 1: …)
- [ ] Chapters exactly match the PART titles
- [ ] End screen links a related "crazy story" video
