Floppy is a self-hosted media tracker for movies, TV, anime, manga, books, comics, games, board games, music, and podcasts — built for people who want the workflows Trakt used to cover well. It focuses on daily usability: fast navigation on large libraries, a strong mobile experience, rich [History](2.-User-Guide#history) and [Statistics](2.-User-Guide#statistics) views, and deep integrations for imports and playback tracking.

# What's new in this release
- Music and podcast tracking with dedicated detail pages, stats, and import/scrobble pipelines.
- Board game support via BoardGameGeek.
- A Collection system with physical/format metadata (resolution, HDR, audio, bitrate) and server metadata sync.
- Rebuilt History and Statistics with background caching, range presets, and richer charts.
- UI and preferences upgrades: mobile layout options, sort direction toggles, time-left sorting, and new settings navigation.
- Expanded integrations: Plex, Pocket Casts, Last.fm, Seerr, Jellyfin, Emby, plus Trakt/Simkl/AniList/Steam imports.
- A REST API (`/api/v1/`) and MCP server for scripting and AI-agent access to your library.

# Quick links

- **[Mobile App Development](Mobile-App-Development)** — help build Floppy for iOS and Android, with Expo Go, simulator setup, and contributor guidance.
- [Getting Started](1.-Start-Here#getting-started) — install on Windows, macOS, Linux, or a NAS
- [Features](Features) — everything Floppy does
- [Integrations Overview](4.-Integrations#integrations-overview)
- [Import Overview](4.-Integrations#import-overview)
- [Media Types](3.-Media-Types#supported-media-types-at-a-glance)
- [History](2.-User-Guide#history)
- [Statistics](2.-User-Guide#statistics)
- [Home and Media Lists](2.-User-Guide#home-and-media-lists)
- [Media Details and Tracking](2.-User-Guide#media-details-and-tracking)
- [Lists](5.-Lists#lists-overview)
- [Admin and Operations](6.-Admin-and-Operations#admin-guide)
- [API and MCP Server](7.-API-and-MCP-Server)

# How this wiki is organized
Start here -> Use it -> Connect stuff -> Run it -> Deep reference.

If a link is missing, the page is queued in the reorg plan and will appear as the wiki is filled out.

# Coming from Yamtrack
Floppy began as a fork of [Yamtrack](https://github.com/FuzzyGrim/Yamtrack) and has diverged substantially since. Migration is one CSV away: Yamtrack exports import directly via [CSV Import](6.-Admin-and-Operations#csv-import-floppy--yamtrack-format). Existing containers keep working after the rename — the legacy `/yamtrack/db` mount path still resolves inside the image, and pre-rename `YAMTRACK_*` environment variables are still read. Update your image path to `ghcr.io/dannyvfilms/floppy` when convenient.

# Version and fork info
You can see the running version and commit hash in Floppy under Settings -> About. Public pages may also show the fork owner in the footer when configured. The version uses `COMMIT_SHA` when present.

# Supporting Floppy
Floppy is free and open source, with no paid features. If it has earned a place in your routine, [sponsoring on GitHub](https://github.com/sponsors/dannyvfilms?metadata_source=wiki) helps it keep improving for everyone.
