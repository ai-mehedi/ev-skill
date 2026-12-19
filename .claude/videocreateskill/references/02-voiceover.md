# 02 — Voiceover

## 1. What the reference narrator sounds like
- **Male, British (London/Southern English) accent**, mid-20s to 30s, friendly "smart mate explaining" energy.
- **Pace ≈155 wpm** (5,769 words over ≈37 min of speaking). Brisk but never rushed. Faster in action sequences (climax ≈165 wpm), slower on kicker lines (≈120 wpm, with a pause before the last 3-4 words).
- **Dynamics:** small. Recorded close-mic, heavily compressed, no room sound. He *understates* the shocking lines; the music does the drama.
- **Pauses:** 0.3-0.5 s between sentences. 0.8-1.2 s before a kicker. A hard stop, then music, at chapter ends.
- **Emphasis words:** numbers ("**100 million** users"), contrast words ("**but**", "**closed**"), and the last word of the kicker.
- **Personality touches:** "kinda", "basically", "Cheers!", a light laugh on the fake-out twist.

## 2. Recording your own (best option)
- Dynamic or large-diaphragm condenser, 10-15 cm from the mouth, pop filter, treated corner (duvet works).
- Record at 48 kHz / 24-bit. Read each chapter as its own take. Re-read any line you stumble on from the start of the sentence.
- Mark the script: `/` = short pause, `//` = long pause, **bold** = stress, `↓` = drop the pitch on the kicker.

## 3. AI voice (ElevenLabs or similar)
Ask the user before generating anything that spends paid credits.

| Setting | Value for this style |
|---|---|
| Voice type | Calm male narrator, British accent, documentary/storyteller category. If the user's preferred voice is an energetic American (e.g. Nolan), keep it but use the settings below to calm it down |
| Model | Highest-quality multilingual/v2-class model |
| Stability | 45-55 % (enough variation to sound human) |
| Similarity | 75-80 % |
| Style exaggeration | 10-20 % |
| Speed | 1.0-1.05 (aim for ≈155 wpm) |

Generate **paragraph by paragraph** (not the whole script at once), so you can re-roll single lines.
Put kickers in their own generation with a leading "..." to get a natural pause and pitch drop.

## 4. VO processing chain (DAW, Audition or Resolve Fairlight)
1. Noise reduction (light). Mouth-click removal.
2. High-pass at 80 Hz.
3. EQ: cut 200-300 Hz by 2-3 dB (mud), +2 dB shelf at 3-5 kHz (presence), de-esser at 6-8 kHz.
4. Compressor: 3:1-4:1, fast attack, about 6 dB gain reduction (the reference is *very* compressed: LRA 5 LU for the full mix).
5. Limiter at -1 dBTP. VO-alone loudness about -16 LUFS before the music goes in.

## 5. Archival soundbites inside the VO
- Leave a gap in the VO for each clip. Duck the music by a further 3 dB under the soundbite.
- Clean clips with a high-pass at 100 Hz, light noise reduction, and loudness matched to the VO (±1 LU).
- **Always subtitle soundbites** (small white sans, bottom centre, no box). Viewers often can't make out interview audio.
