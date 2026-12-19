# The YouTube Algorithm — Deep Model, Signal Engineering & Marketing Playbook

Most "algorithm secrets" online are guesses. This file separates what is **known** from what is **inferred**,
then turns it into actions. Every claim is tagged:

- **[OFFICIAL]**  YouTube has said it (Help Center, How YouTube Works, YouTube staff interviews)
- **[RESEARCH]** published by YouTube/Google engineers in peer-reviewed papers
- **[INFERENCE]** strong logical conclusion from the above + creator data; not confirmed
- **[MYTH]** widely believed, contradicted by YouTube

When advising the user, keep these tags in mind. Never present an inference as a fact.

---

## PART 1 — How the machine actually works

### 1.1 It's not one algorithm — it's a stack of models per surface
Home (Browse), Suggested (Watch Next), Search, Shorts feed, Subscriptions, notifications, and TV each have
their own ranking logic and their own signals. **[OFFICIAL]** e.g. Search weights relevance to the query plus which videos drove engagement *for that query*; the Shorts feed may weight recency; the Subscriptions tab is ordered by most recent.

### 1.2 Two stages: Candidate generation → Ranking [RESEARCH]
From Google's paper *Deep Neural Networks for YouTube Recommendations* (Covington et al., RecSys 2016):
1. **Candidate generation:** from billions of videos, pick a few hundred likely relevant to *this viewer*,
   based mostly on their watch history, searches, and similar viewers' behavior (collaborative filtering).
2. **Ranking:** score those few hundred with many more features and order them. The 2016 ranking model was
   trained to predict **expected watch time per impression**, not clicks — because optimizing clicks rewarded clickbait.
   It also used a feature for the **age of the video** so fresh content could be surfaced.

**What this means for you:**
- To be recommended at all, your video must first become a *candidate* for a viewer — that happens when viewers
  similar to them have watched it, or when it's closely related to what they just watched. → **Audience and topic
  consistency is how you enter candidate pools.**
- To win the ranking, the system must predict **this viewer will click AND watch a lot AND be satisfied**.

### 1.3 Multi-objective ranking: engagement + satisfaction [RESEARCH]
*Recommending What Video to Watch Next: A Multitask Ranking System* (Zhao et al., RecSys 2019):
- The ranking model predicts several things at once — **engagement objectives** (click, watch time) and
  **satisfaction objectives** (likes, shares, survey-style signals; dismissals as negative) — and combines them.
- It explicitly models **position bias**: a video clicked because it was at the top of a list gets less credit
  than one clicked from a lower slot. → Clicks from a low position = a strong quality signal.

### 1.4 Satisfaction is explicitly measured [OFFICIAL]
YouTube says recommendations use *"viewing behaviour, likes, dislikes, subscriptions and feedback, including from
satisfaction surveys"*, plus the *"reputation and the quality of a channel"*, with external human evaluators
judging how an average viewer perceives content. Viewers sometimes get "How satisfied were you with this video?" surveys.
YouTube staff (Todd Beaupré, 2025) describe the system as **pulling** videos to each viewer, not pushing them out.

### 1.5 Context matters [OFFICIAL]
Time of day and device type are signals. A video that historically performs better for a viewer on TV is more
likely to rank there. → **TV viewers (huge in the US) get different recommendations than mobile viewers.** Long,
lean-back videos tend to fit TV sessions; Shorts fit mobile.

### 1.6 Formats are learned together but ranked separately [OFFICIAL]
- Shorts and long-form have separate recommendation systems. YouTube has said it has not seen evidence that Shorts
  hurt long-form performance, and Shorts can drive traffic to long-form.
- YouTube says trying new formats *"will not inherently confuse the algorithm or negatively impact a channel's overall performance."*
  Each video is evaluated individually.

### 1.7 Content understanding is getting smarter [OFFICIAL/INFERENCE]
YouTube has said it is applying large language models to better understand what videos are about. **[INFERENCE]**
Spoken words, on-screen text, visuals and captions increasingly tell the system the topic — not just tags.
→ Say your topic clearly in the first 30 seconds; good captions help.

### 1.8 Recent policy-level shifts
- **[OFFICIAL, Oct 2026]** Channels that mainly re-upload or aggregate other creators' videos without significant
  changes will likely get less distribution in the Shorts feed. Originality is rewarded.
- **[OFFICIAL]** Realistic altered/synthetic (AI) content must be disclosed; labels appear on the video.
- **[OFFICIAL]** For news, finance and medical topics, YouTube elevates "high-quality voices" — authority and accuracy matter more in these niches.
- **[OFFICIAL]** Auto-dubbing / multi-language audio is expanding; YouTube advises translating titles and descriptions too.

---

## PART 2 — The signal map (what the system "sees")

| Signal | Level | Tag | How to improve it |
|---|---|---|---|
| Impressions → click (CTR), position-adjusted | video × viewer | RESEARCH/OFFICIAL | Package (title + thumbnail); idea with broad appeal |
| Watch time per impression (expected watch time) | video × viewer | RESEARCH | Hook + retention + length the content needs |
| Average % viewed / retention curve | video | OFFICIAL (in Studio) | Story structure, cutting, re-hooks |
| Likes / dislikes | video | OFFICIAL | Over-deliver; a genuine peak near the end; ask naturally once |
| Satisfaction surveys | video × viewer | OFFICIAL | Keep the promise; no bait; a strong ending |
| "Not interested", "Don't recommend channel" | viewer → channel | OFFICIAL | Never mislead; stay on-audience |
| Shares | video | RESEARCH/OFFICIAL | Emotion, usefulness, "send this to a friend" moments |
| Comments | video | INFERENCE (engagement) | Questions, opinions, debate prompts, pin a question |
| Subscriptions after watching | channel | OFFICIAL (subscriptions are a signal) | Promise a series / clear channel identity |
| Session continuation (they keep watching YouTube) | video | INFERENCE | End screens, series, no "go to my website" exits mid-video |
| Returning viewers to your channel | channel | OFFICIAL (repeated non-watching hurts) | Series, consistency, personality |
| Channel reputation/quality | channel | OFFICIAL | Consistent quality, accuracy, original content |
| Freshness / video age | video | RESEARCH | Timely topics, upload when your audience is active |
| Device / time-of-day fit | viewer context | OFFICIAL | Make TV-worthy long-form; Shorts for mobile |
| Query relevance + engagement for that query | search | OFFICIAL | Exact search phrase in title/first lines/spoken; answer fast |

### Key official clarifications
- **One weak video does NOT penalize the channel.** [OFFICIAL] Long-term harm comes when viewers *repeatedly*
  skip your recommended videos, or their interest moves to other channels.
- **Strong CTR + AVD don't guarantee impressions** — competition, topic interest and seasonality also matter. [OFFICIAL]
- **There is no universal ideal length.** Use the length the content needs; no filler. [OFFICIAL]
- **Monetization on/off doesn't affect recommendations or search.** [OFFICIAL]
- **Uploading unlisted then making it public should not significantly impact performance.** [OFFICIAL]
- **Don't change what's working.** Change title/thumbnail when CTR is low *and* impressions are below normal. [OFFICIAL]
- **Judge trends over 90+ days**, account for seasonality; dips are normal. [OFFICIAL, YouTube staff]
- **Old videos can be resurfaced** when interest returns (trends, nostalgia). [OFFICIAL] There's no hard "48-hour window" that decides everything.
- **New channels:** build a "critical mass" of quality videos so new viewers can keep watching. [OFFICIAL]
- **Audience size = Unique Viewers**, not subscriber count. [OFFICIAL]

### Myths
- [MYTH] "Tags are crucial" — minimal role.
- [MYTH] "Shorts kill your long-form" — no evidence per YouTube.
- [MYTH] "Taking a break / one flop kills the channel" — each video is evaluated on its own.
- [MYTH] "Shadowbans" — almost always packaging, retention, or audience mismatch.
- [MYTH] "Turning off monetization gets more views" — no effect.
- [MYTH] "Delete underperforming videos to help the channel" — not needed; it can remove videos that later get resurfaced.
- [MYTH] "There's one magic CTR/retention number" — performance is relative to the viewer, surface, and topic.

---

## PART 3 — The expansion model (how a video spreads) [INFERENCE from official + research]

Think of distribution as **concentric rings of viewers**:

```
Ring 1: Core — subscribers/returning viewers who watch you often (+ notifications, Subscriptions tab)
Ring 2: Warm — viewers who watched similar videos/channels (candidate pools you're already in)
Ring 3: Adjacent — viewers of related topics (Suggested next to bigger videos, Browse)
Ring 4: Cold / broad — general audience (big viral spread)
```

- The system keeps showing the video to more people **as long as each new group is predicted to click, watch and be
  satisfied** relative to the other options it could show them.
- CTR usually **falls** as the video reaches colder rings — normal. What must stay healthy is watch time and satisfaction *per impression*.
- Viral = the video performs well even in Rings 3–4. That needs: **broad-appeal idea + package understandable without
  knowing you + retention that holds for strangers.**
- A video that only works for super-fans stops at Ring 1–2.

**Design rule [INFERENCE]:** every video should be watchable by a stranger who has never heard of you —
no inside jokes required, context given quickly.

---

## PART 4 — Signal engineering playbook (use the algorithm on purpose)

### 4.1 Before filming — engineer the "candidate pool"
1. **Pick your neighbors.** List 5–10 channels your ideal American viewer already binges ("Audience also watches"
   / Research tab). Your videos should sit naturally next to theirs in Suggested.
2. **Outlier topics from neighbors** (3x+ their normal views) = topics the system has already proven people want.
   Make your own better/different version — never a copy.
3. **Package-first:** write title + thumbnail before the script; if they're not exciting, kill the idea.
4. **Broad × deep:** the idea must work for strangers (broad) and deliver real substance (deep → satisfaction).

### 4.2 Packaging for each surface
- **Browse/Home:** emotion + curiosity; the thumbnail does most of the work.
- **Suggested:** look like it *belongs* next to the big video it's related to, but better or different; a title that continues the viewer's interest ("You watched X — here's what happened next").
- **Search:** exact query phrase, clear promise, answer quickly.
- **TV:** premium thumbnail, short clear title, long-form "episode" feel.

### 4.3 The first 30 seconds = the expected-watch-time lever
- Confirm the click in the first 5 seconds (the thumbnail/title moment). Remove all intros.
- Say the topic clearly (helps content understanding and reassures the viewer).

### 4.4 Satisfaction engineering (the hidden half)
Satisfaction ≠ retention. A viewer can watch to the end and still feel cheated. Boost satisfaction by:
- **Delivering the promise in full** — and a bit more than expected (bonus insight, extra reveal).
- **A strong peak and a clean ending** (peak–end rule) — the moment someone might be asked "how satisfied were you?".
- **No bait-and-switch, no padding.** Padding to raise watch time can lower satisfaction.
- **Usefulness or emotion** — the viewer leaves smarter, moved, or entertained.
- **Accuracy and sources** in finance/health/news.

### 4.5 Session engineering (keep them on YouTube, ideally on you)
- End screen → the single most related video (or a playlist), introduced verbally with a reason.
- Series and numbered parts; playlists ordered for bingeing.
- Avoid sending viewers off-platform in the middle of the video.
- Pinned comment pointing to the next video.

### 4.6 Returning-viewer engineering (channel-level health)
- Recurring formats/series viewers can expect.
- A consistent promise ("this channel = X for Y people").
- Personality and community: reply to comments, community posts, polls.
- Don't train your audience to skip you: avoid off-topic uploads that your core doesn't want. If you expand, do it
  through adjacent topics or a second channel.

### 4.7 Post-publish operations
| Time | Check | Action |
|---|---|---|
| First hours–2 days | Impressions + CTR vs your last 10 videos (same traffic source) | If CTR is low *and* impressions are below normal → test a new thumbnail/title (or have Test & Compare running from the start) |
| Day 2–7 | Retention curve, first-30s retention, drop-off points | Lessons for the next script; trim a dead section with the Studio editor if it's a clear cliff |
| Week 2+ | Traffic sources (Browse vs Suggested vs Search), Unique Viewers, returning viewers | Double down on what surface works |
| 90 days | Trends, seasonality | Judge strategy on 90-day windows, not single days |
| Anytime | Old video suddenly getting views | Pin a comment / update end screen to your newest related video; make a follow-up |

### 4.8 Shorts done right
- Use Shorts for **reach and testing hooks/topics**; originality is now explicitly rewarded.
- Each Short must stand alone; link a related long video (related-video feature) on the *same topic*.
- Don't expect most Shorts viewers to convert; topic-matched Shorts convert best [INFERENCE].

### 4.9 Multi-language growth
- Auto-dubbing / multi-language audio + translated titles and descriptions can open non-US audiences without hurting US performance [OFFICIAL guidance on translations].
- Keep the primary package American English.

---

## PART 5 — Marketing strategy (beyond the algorithm)

The algorithm amplifies what humans already want. Marketing decides *what* you make and *who* it's for.

### 5.1 Positioning — the "one-sentence channel"
"**[Channel] is where [specific American viewer] goes to get [result/feeling] through [unique angle].**"
- Example: "Where 25–35-year-old Americans stuck in debt learn to fix money with real-number experiments."
- If a stranger can't tell what your channel is from 3 thumbnails, the positioning is unclear.

### 5.2 Category design — own a format
Big channels are remembered for a **signature format** (a repeatable concept + visual style + title pattern).
Create 1–3 formats you can repeat 20+ times with fresh topics, e.g. "$X vs $Y", "I lived like...", "The rise and fall of...".

### 5.3 Content portfolio (Google's own "Hero / Hub / Help" model, adapted)
| Type | Purpose | Share of uploads |
|---|---|---|
| **Hero** (big, broad-appeal, high-production) | reach Rings 3–4, new subscribers | ~10–20% |
| **Hub** (signature series for fans) | returning viewers, loyalty | ~40–50% |
| **Help** (search-driven, evergreen how-to/explainers) | steady search traffic for years | ~30–40% |
Adjust to the niche; entertainment channels are more Hero/Hub, education more Help.

### 5.4 The flywheel / funnel
```
Shorts + clips (TikTok, Reels, X, Reddit)  →  discovery
     ↓
Long-form Hero & Help videos              →  trust + watch time
     ↓
Hub series + community posts + comments   →  loyalty, returning viewers
     ↓
Email list / Discord / membership         →  owned audience (algorithm-proof)
     ↓
Products, sponsors, affiliates            →  revenue that funds bigger videos
```

### 5.5 Launch strategy for a big video
1. Tease it 3–7 days early (community post, Shorts with a behind-the-scenes hook).
2. Poll the audience on the title/thumbnail concept (community post) — informs Test & Compare options.
3. Publish when your audience is active (US: check Analytics; often afternoon ET).
4. Notify owned channels (email, Discord) right away — good early viewers = good early signals.
5. Cut 3–5 Shorts that point to it.
6. Engage with comments in the first hours.
7. Seed in relevant communities only where self-promotion is welcome (no spam — low-quality external traffic
   that bounces can hurt more than help [INFERENCE]).

### 5.6 Collaborations
- Collaborate with channels whose audience overlaps yours by ~30–60% [INFERENCE] — similar enough to care,
  different enough to be new.
- Make the collab video valuable on *both* channels; cross-reference in end screens.

### 5.7 Trend-jacking (fast but careful)
- Watch Google Trends, YouTube Trending/Explore, the Research tab, X, Reddit and US news.
- Speed matters: a good video in 48 hours beats a perfect video in 2 weeks for trends.
- Always add your unique angle; stay accurate.

### 5.8 Evergreen compounding
- Search-driven videos and "explainer" topics can get views for years. Update packaging occasionally;
  link them to newer videos via end screens and pinned comments.

### 5.9 Brand assets
- Consistent visual identity (colors, fonts, thumbnail style), a recognizable intro *line* (not an intro animation),
  recurring catchphrases or segments, channel trailer for new visitors, organized playlists on the channel page.

### 5.10 Audience research (do it monthly)
- Read 100+ comments on your and your neighbors' top videos: list desires, fears, questions, words they use.
- Use their exact words in titles and hooks.
- Survey via community posts ("What's your biggest problem with ___?").

---

## PART 6 — Channel Signal Audit (template to run for the user)

```
CHANNEL: ...               NICHE: ...           US TARGET VIEWER: ...
POSITIONING SENTENCE: ...  (clear? Y/N)

1. Candidate-pool fit
   - Neighbor channels: ...
   - Are our topics adjacent to theirs? ...
2. Packaging
   - CTR vs own baseline by traffic source: ...
   - Thumbnail consistency + 1-second readability: ...
3. Watch time per impression
   - First-30s retention: ...   Avg % viewed: ...   Biggest cliff: ...
4. Satisfaction
   - Like ratio trend, comment sentiment, promise delivered? ...
5. Session & return
   - End screens/playlists/series: ...   Returning viewers trend: ...
6. Channel consistency
   - Off-topic uploads in last 10: ...
7. Surface mix
   - Browse / Suggested / Search / Shorts split: ...
8. Top 3 fixes (ranked by impact):
   1. ...
   2. ...
   3. ...
```

---

## Sources
- YouTube Help — "Good to know about recommendations": https://support.google.com/youtube/answer/16559651
- How YouTube Works — Recommendations: https://www.youtube.com/howyoutubeworks/recommendations/
- Covington, Adams, Sargin — *Deep Neural Networks for YouTube Recommendations*, RecSys 2016
- Zhao et al. — *Recommending What Video to Watch Next: A Multitask Ranking System*, RecSys 2019: https://research.google/pubs/pub49380/
- Search Engine Journal — How YouTube's recommendation system works in 2025 (Todd Beaupré interview): https://www.searchenginejournal.com/how-youtubes-recommendation-system-works-in-2025/538379/
- Social Media Today — Shorts originality update (2026): https://www.socialmediatoday.com/news/youtube-updates-shorts-algorithm-to-put-more-focus-on-original-content/831976/
