---
name: similar-songs
description: Find songs similar to a song the user names. Use this whenever the user gives a song title (with or without artist) and asks for recommendations, similar tracks, "songs like this", a playlist starter, or anything implying "more music like X" — even if they don't use the word "similar" explicitly. Combines Claude's own music knowledge with web search to verify and supplement recommendations, then returns a straight numbered list with Spotify links — no grouping or extended explanation.
---

# Similar Songs Finder

Given a song (and optionally an artist, to disambiguate), recommend other songs that are musically or stylistically similar.

## Workflow

1. **Identify the seed song.** If the artist isn't given and the title is ambiguous (covers, remakes, common titles), ask which artist/version before proceeding — don't guess.

2. **Analyze the seed song** using your own knowledge first: genre, subgenre, era/decade, mood/energy, tempo, instrumentation, vocal style, lyrical themes, and the artist's broader scene or influences. This forms the basis for *why* each recommendation fits.

3. **Search the web** to verify and supplement this analysis — don't rely on memory alone. Useful angles:
   - `"[song title]" "[artist]" sounds like` or `similar to`
   - `"[song title]" [artist] genre style` (to confirm subgenre/scene classification)
   - Critic or fan lists ("songs like X", "if you like X you'll love")
   - The artist's associated acts, scene, or "similar artists" info
   
   Use search results to catch things your own knowledge might miss (deep cuts, newer artists post-cutoff, niche subgenre peers) and to sanity-check your classification of the seed song.

4. **Find a Spotify link for each recommended track.** Search for `"[artist]" "[song title]" spotify` (or fetch open.spotify.com search/track pages) to get the real track URL — never fabricate or guess a Spotify link/ID. If a reliable link can't be found for a track, drop that track and pick another instead of showing a broken/guessed link.

5. **Compile exactly 10 recommendations** (default; adjust if the user specifies a different number) as one straight list — no categories or grouping headers. Order them roughly best-fit first.

6. **Never recommend the seed song's own artist's other songs** unless the user asks specifically for that — the point is discovery, not a deeper cut from the same artist.

## Output format

A single numbered list, no grouping, no headers, no preamble beyond maybe one intro line. Each line: linked "Artist – Title" (linking the title to its Spotify URL), then a short dash and a one-line reason it fits. Example shape:

```
1. Artist – [Title](https://open.spotify.com/track/...) – why it fits, one line
2. Artist – [Title](https://open.spotify.com/track/...) – why it fits, one line
...
```

Keep reasons concrete (specific sonic/lyrical qualities) rather than generic ("great song", "similar vibe"). Skip closing commentary — the list is the answer.

## Notes

- If the user gives a whole list of songs/artists (not just one), treat it as a taste profile rather than picking just one seed — find songs that fit the pattern across all of them.
- If the user reacts to results ("more upbeat", "less mainstream", "no [genre]"), refine and regenerate rather than just appending more songs.
- Respect copyright: never reproduce lyrics when explaining why a song fits — describe themes/style in your own words.
