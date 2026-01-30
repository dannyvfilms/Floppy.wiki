# Using Yamtrack (Overview)

Yamtrack is built around a simple loop: track items as you watch, read, or play them, and Yamtrack turns that activity into [History](User-Guide/History) and [Statistics](User-Guide/Statistics). Imports and webhooks can automate most of this, while [Preferences](User-Guide/Preferences) and Collection let you shape how everything is displayed.

## The mental model

### Track items -> generates History
- You add items by searching, importing, or creating custom entries.
- Tracking progress (plays, episodes, pages, status changes) creates History entries.
- Status values include Planning, In progress, Completed, Paused, and Dropped.
- Integrations (Plex, Trakt, Pocket Casts, Last.fm, etc.) can add plays and updates automatically.

### History and Statistics are cached
- History and Statistics are cached for speed, especially on large libraries.
- When a cache is stale, the UI shows a "Refreshing ... in background" banner and updates when ready.
- Cache refreshes run in the background via Redis + Celery.
- Some filtered views may bypass caches and compute on demand.

### Collection is a metadata layer
- Collection tracks physical or format metadata (resolution, HDR, audio, bitrate, etc.).
- It is separate from tracking status and progress.
- Metadata can be added manually or populated from integrations (Plex, Jellyfin, Emby).
- Collection data can drive filters and display badges in list and detail views.

## Core pages
- [Getting Started](Start-Here/Getting-Started)
- [Search and Add](User-Guide/Search-and-Add)
- [Home and Media Lists](User-Guide/Home-and-Media-Lists)
- [Media Details and Tracking](User-Guide/Media-Details-and-Tracking)
- [History](User-Guide/History)
- [Statistics](User-Guide/Statistics)
- [Preferences](User-Guide/Preferences)
- [Integrations Overview](Integrations-Overview)
- [Media Types Overview](Media-Types-Overview)
- [Collection](Collection)
