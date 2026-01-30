# Statistics

The Statistics page is a high-level view of your media activity. It aggregates plays and progress across your library, then groups the results into charts and top lists. It is cache-backed for speed.

## Range picker (predefined + custom + all time)
The range picker drives every card and chart on the page.

Predefined ranges include:
- Today / Yesterday
- This Week / Last 7 Days
- This Month / Last 30 Days / Last 90 Days
- This Year / Last 6 Months / Last 12 Months
- All Time

Custom ranges:
- Use the Custom tab to set explicit start/end dates.
- Custom ranges compute on demand (they are not stored as long-lived cached pages).

Default range:
- The page defaults to your **Statistics default range** preference (see [Preferences](User-Guide/Preferences)).

## Refresh button + cache banners
- The refresh button forces a rebuild of the current range.
- While rebuilding, the page shows a banner:
  - "Refreshing statistics in background..."
  - or "Updating metadata in background..." (when a metadata refresh is running)
- When the refresh completes, the page auto-reloads to show new data.

## What's in Statistics (high-level)
You’ll see a mix of overview cards, distributions, and media-specific sections. The exact cards shown depend on what you’ve tracked in the selected range.

Highlights and activity:
- First/last play callouts and “Today in History” highlights.
- Activity History visualization (heatmap/stacked view based on Preferences).
- Played hours by media type plus summary cards.

Distributions:
- Media type distribution.
- Status distribution (overall and by media type).
- Score distribution by media type.

Top lists:
- Top played and top rated media.
- Per-media top sections (e.g., most played, top genres, top albums/artists/tracks).

Per‑media sections:
- **TV, Movies, Games, Music, Podcasts**: full activity breakdowns and top lists.
- **Anime and Board Games**: appear in top-played sections and hours-by-media cards when present.

## Why Statistics may differ from raw [History](User-Guide/History)
Statistics are aggregated and cached, so they can look different from a raw History timeline:
- **Aggregation:** repeated plays are counted and grouped (e.g., music by album/day, podcasts by show/episode).
- **Game logging style:** “sessions” vs “repeats” changes how game activity is spread across days.
- **Runtime estimation:** some totals rely on stored runtime metadata or progress values.
- **Caching:** predefined ranges use cached data; new activity may appear after the next refresh.

## See also
- [History](User-Guide/History)
- [Preferences](User-Guide/Preferences)
- [Search and Add](User-Guide/Search-and-Add)
