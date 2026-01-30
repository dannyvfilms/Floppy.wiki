# Supported media types (at a glance)

Yamtrack tracks a mix of episodic, progress-based, and play-count media. Each type maps to one or more metadata providers and has a default “tracking unit” (episodes, pages, plays, etc.).

Highlights:
- Episodic media (TV, Anime, Podcasts) track plays per episode.
- Progress media (Books, Manga, Comics) track pages/chapters/issues.
- Play media (Movies, Games, Board Games, Music) track plays and/or time.
- Music and Podcasts include dedicated hierarchies (artist/album/track and show/episode).

# Providers per type (high-level)

- **TV / Seasons / Episodes**: TMDB
- **Movies**: TMDB
- **Anime**: MyAnimeList (MAL)
- **Manga**: MyAnimeList (MAL), MangaUpdates
- **Games**: IGDB
- **Books**: Hardcover, OpenLibrary
- **Comics**: ComicVine
- **Board Games**: BoardGameGeek (BGG)
- **Music**: MusicBrainz
- **Podcasts**: Pocket Casts

# What “tracking” means per type

- **TV / Seasons / Episodes**: track per-episode watches; seasons are grouped views of episodes.
- **Movies**: each play creates a history entry; repeat plays are counted.
- **Anime**: episode-based tracking similar to TV, sourced from MAL.
- **Manga**: chapter-based tracking (or progress value).
- **Games**: play sessions or repeats (based on your logging style).
- **Books**: page-based progress.
- **Comics**: issue-based progress.
- **Board Games**: play counts (and optional time).
- **Music**: track-level plays roll up to album and artist history.
- **Podcasts**: episode-level plays roll up to show history.

# Movies

Movies are play-based media. Each time you mark a movie as watched, Yamtrack records a play in History and updates your stats.

**Provider and IDs**
- **Primary provider:** TMDB.
- Movie items are keyed by TMDB IDs; searches and metadata refreshes come from TMDB.

**Tracking model**
- Movies do **not** use progress tracking. A watch is a completed play.
- Statuses still apply (Planning, In progress, Completed, Paused, Dropped).
- Scores/ratings are per movie and appear in lists and stats.
- Start/end dates are available for tracking, but the primary signal is a completed play.

**History behavior**
- Every watch creates a History entry.
- Repeat watches are preserved; the History card shows a play count for repeats.

**Details page behavior**
- The track/edit button is the main control for status and rating.
- The History button opens a filtered History view for the movie.
- Collection metadata (resolution/HDR/audio/bitrate) can appear when fetched from Plex/Jellyfin/Emby.

**Sorting and lists**
- Movie lists support the standard sort controls (Title, Rating, Start Date, End Date).
- Progress values are not used for movies, so progress-based sorts effectively fall back to title/date behavior.

**Imports and integrations**
- Imports (Trakt, Simkl, etc.) map plays to your movie History.
- Plex can supply both play history and collection metadata when connected.

**Common notes**
- If a movie appears without history after import, refresh History or confirm background tasks are running.
- Missing posters/metadata can be re-fetched via Sync Metadata on the detail page.

# Next up: per-type details

Each media type will get its own section (or dedicated page) with:
- What fields are tracked and how progress is stored
- Provider-specific quirks or limitations
- Import options and recommended integrations

For now, see the User Guide for how tracking and history work across types:
- [Search and Add](2-User-Guide#search-and-add)
- [Media Details and Tracking](2-User-Guide#media-details-and-tracking)
- [History](2-User-Guide#history)
