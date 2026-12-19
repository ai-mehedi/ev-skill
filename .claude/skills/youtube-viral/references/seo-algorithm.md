# YouTube SEO & the Algorithm — What Actually Matters

> For the deep model of how ranking works, signal engineering, and marketing strategy, see `algorithm-deep.md`.

Truth first: **YouTube is a recommendation engine more than a search engine.** For most channels,
most views come from Browse (home feed) and Suggested, not Search. Metadata helps YouTube
*understand* the video; viewer behaviour decides how far it spreads.

---

## 1. How recommendations work (simplified, based on YouTube's public statements)

- The system matches **videos to viewers**, not "pushes videos". It predicts what each person will
  watch and be satisfied with.
- Signals include: what the viewer clicks, how long they watch (watch time, average view duration,
  % viewed), likes/dislikes, shares, comments, "not interested", satisfaction surveys,
  and the viewer's history (topics, channels, time of day, device).
- A video is tested on small audiences first (often existing viewers/similar viewers). If those people
  click and watch well, it gets shown to wider, colder audiences.
- **CTR alone is not the goal.** High CTR + low watch time = not recommended for long.
  CTR typically drops as a video reaches colder audiences — that's normal.
- Views can come months later (evergreen/search content, or a later suggested-video wave).

**Practical meaning:** packaging gets the test click; retention and satisfaction earn the next audience.

---

## 2. Traffic sources and what each needs

| Source | What drives it | What to optimise |
|---|---|---|
| **Browse (Home)** | viewer interest + strong package | thumbnail, title, idea, retention, returning viewers |
| **Suggested** | relation to videos the viewer just watched | topic adjacency to popular videos, similar packaging style, binge pathways |
| **Search** | query match + performance | exact keywords in title/description, answering the query fast, chapters |
| **Shorts feed** | swipe-through vs. swipe-away, watch %, loops | first frame, hook in 1s, loopability |
| **External** | shares | shareable emotion, communities |
| **Channel / subscriptions / notifications** | relationship | consistency, series, community posts |

---

## 3. Keyword research (for search & topic understanding)

1. **YouTube search autocomplete** — type the topic, note suggestions (try "a, b, c..." after the keyword).
2. **YouTube Studio → Research tab / Inspiration** — what your audience and viewers search for; content gaps.
3. **Competitor videos** — sort a channel by Popular; look at outlier videos (views far above that channel's average). Outliers = proven demand.
4. **Google Trends (YouTube Search filter)** — rising topics, seasonality.
5. **Comments** — questions people ask in comments are video ideas and title phrases.
6. **Tools (optional):** vidIQ, TubeBuddy, etc. for volume/competition estimates — treat numbers as rough.

Pick: one **primary keyword** (exact phrase people search), 3–5 **secondary** (related phrases), plus entities (brands, places, names).

---

## 4. Metadata checklist

### Title
- See `titles.md`. For search videos, include the primary keyword naturally, early.

### Description
- **First 1–2 lines** show in search/under video: restate the promise + primary keyword naturally. Write for humans.
- Then 2–3 short paragraphs describing the video using secondary keywords naturally (no stuffing).
- **Chapters/timestamps** (0:00 first, at least 3, each ≥10s) — descriptive keyword-rich chapter names
  can appear in Google results and "key moments"; also help viewers navigate (avoid if your story relies on suspense — chapters can spoil; use them for tutorials).
- Links: related videos/playlist, resources, socials (keep below the fold).
- 2–3 relevant **hashtags** (the first ones may show above the title).

### Tags
- YouTube says tags play a **minimal role** in discovery — mainly helpful for common misspellings.
  Add a few (primary keyword, variations, misspellings) and move on. Don't waste time here.

### Captions / subtitles
- Upload accurate captions (SRT) — accessibility, better understanding of content, and translated subtitles
  reach other-language audiences. Consider multi-language audio/subtitles if available for your channel.

### File & other
- Rename the video file with the keyword before upload (minor, harmless).
- Pick the correct category, language (English, US), and location.
- **Paid promotion:** tick "includes paid promotion" for sponsorships (FTC rules in the US).
- Add to a relevant **playlist** (playlists increase session time; series playlists drive binge watching).
- **End screen** (last 5–20s): one specific video/playlist + subscribe. **Cards** at the moment a related topic comes up (not too early — cards can pull people away).
- **Pinned comment:** a question that invites comments, or a link to the next video.

---

## 5. "Hidden" strategies most creators miss

1. **Outlier mining:** find videos in your niche with views 3–10x the channel's average — the *idea*
   works. Make a better/different version for your audience (don't copy; improve the angle).
2. **Suggested-video piggybacking:** make videos on the same topic as trending/popular videos your
   audience watches, with a different angle and a package that fits beside them, so you appear in their Suggested panel.
3. **Binge pathways:** series (Part 1/2/3), playlists, end screens to the *most related* video, verbal
   bridges ("in the next video..."). Session time helps the whole channel.
4. **Test & Compare titles AND thumbnails:** YouTube Studio can split-test up to 3 titles, thumbnails, or combos,
   judged by watch time. Use it on every important upload.
4b. **Title/thumbnail refresh on old videos:** if an old video has good retention but low CTR,
   new packaging can bring it back to life. Use Test & Compare.
5. **First 24–72 hours:** watch CTR and average view duration by traffic source. If CTR is clearly
   below your normal, swap the thumbnail (and/or title) early.
6. **Consistency of audience:** don't randomly switch topics — the system learns *who* your viewers are.
   Off-topic videos confuse the audience signal. Expand to adjacent topics gradually.
7. **Evergreen + trending mix:** evergreen search videos bring steady views for years; trending/timely videos bring spikes and new subscribers.
8. **Shorts → long-form bridge:** Shorts reach new people; use related-video link on Shorts to a long video on the same topic.
9. **Community posts / polls:** keep the audience active between uploads; test video ideas and titles by poll.
10. **Upload timing (US):** most US audience weight is in Eastern + Central time; a common default is early-to-mid
    afternoon ET so the video is warmed up by US evening/prime time. Weekends/evenings = more TV viewing. Always
    confirm with your own data. Publish a little before your audience's peak (see Analytics → "When your viewers are on YouTube"). It matters less than the package, but it helps initial momentum.
11. **Don't delete and re-upload** under-performing videos as a habit; improve packaging instead.
12. **Comment engagement early:** reply to early comments — builds community and conversation.

---

## 6. Things that do NOT work / myths

- Keyword-stuffing titles, descriptions or tags (can look spammy, hurts readability).
- Sub4sub, view bots, buying views — fake engagement can get videos removed and damages audience signals.
- "Shadowban" fears — almost always the real issue is packaging, retention, or audience mismatch.
- Uploading more low-quality videos to "feed the algorithm" — quality and audience satisfaction win.
- Misleading thumbnails — short-term clicks, long-term distrust and poor satisfaction.

---

## 7. SEO metadata output template

```
PRIMARY KEYWORD: ...
SECONDARY: ..., ..., ...
TITLE: ...
DESCRIPTION:
  Line 1–2 (hook + keyword): ...
  Body: ...
  Chapters:
    0:00 ...
    ...
  Links / playlist: ...
  #hashtag1 #hashtag2 #hashtag3
TAGS: ...
PLAYLIST: ...
END SCREEN → ...
PINNED COMMENT: ...
CAPTIONS: language(s) ...
```
