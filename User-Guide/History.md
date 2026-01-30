# History

History is the timeline of your activity across media types. It pulls in manual tracking, imports, and webhook plays, then groups everything by day for fast browsing.

## What gets logged
- TV: each completed episode (episodes with an end date).
- Movies: each play creates a History entry; repeat plays show a play count on the card.
- Music: track plays (manual or scrobbled) are recorded and grouped by album/day.
- Podcasts: episode plays are logged from history records and grouped under their show.
- Games + board games: entries reflect your logging style (sessions or repeats).

History respects your enabled media types (Settings -> Sidebar). If a type is disabled, it is hidden here too.

## Filters and navigation
The History page does **not** have its own filter UI. Instead, it opens filtered views when you arrive from other pages (via History buttons/links).

Common entry points to filtered history:
- **[Media details pages](User-Guide/Media-Details-and-Tracking)** (TV/Season/Movie/Music/Podcast/Game/Board Game) -> "History" or "Activity History" links.
- **Media cards** (grid/list cards include a History button).
- **[Statistics](User-Guide/Statistics) cards** (e.g., genre cards and other “view history” links).
- **Music artist/album detail pages** (History button; see [Media Details and Tracking](User-Guide/Media-Details-and-Tracking)).

Once filtered, History switches to a paginated day list instead of the default month view.

The History page still supports both a fast month view and filtered views:
- **Month view (default):** when no filters are active, History shows one month at a time with previous/next navigation.
- **Filtered views:** when filters are applied, History switches to paginated day lists.

Filters are usually applied by clicking History buttons in the UI (detail pages, cards, or stats). Supported filters include:
- Media type (movie, tv, music, podcast, game, board game)
- Specific items (media_id + source)
- TV season (season_number)
- Music artist or album
- Podcast show
- Genre
- Date range (start-date, end-date)
- Logging style override for games (logging_style=sessions|repeats)

There is also a **Release view** (`history_mode=release`) used for anniversary-style browsing (e.g., from Statistics).

## Caching behavior
History is cached for speed:
- **Unfiltered activity view** uses per-day caches and a month index.
- If the cache is rebuilding, a "Refreshing history in background..." banner appears.
- The page polls cache status; when refresh completes it automatically reloads to show fresh data.
- **Filtered views** bypass the cache and compute on demand, so they skip the refresh banner.

## Game logging styles (sessions vs repeats)
You can choose a default game logging style in [Preferences](User-Guide/Preferences):
- **Sessions:** one entry per play session with a date range and total time/plays.
- **Repeats:** spreads total time/plays across each day between start and end dates.

You can also override the style for a specific History view using `logging_style=sessions` or `logging_style=repeats`.

## See also
- [Search and Add](User-Guide/Search-and-Add)
- [Statistics](User-Guide/Statistics)
- [Preferences](User-Guide/Preferences)
