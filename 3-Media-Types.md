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

# Next up: per-type details

Each media type will get its own section (or dedicated page) with:
- What fields are tracked and how progress is stored
- Provider-specific quirks or limitations
- Import options and recommended integrations

For now, see the User Guide for how tracking and history work across types:
- [Search and Add](2-User-Guide#search-and-add)
- [Media Details and Tracking](2-User-Guide#media-details-and-tracking)
- [History](2-User-Guide#history)
