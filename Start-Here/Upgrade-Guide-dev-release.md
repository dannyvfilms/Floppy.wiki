# Upgrade Guide: dev -> release

This guide covers the fork upgrade path from upstream `dev` into `release`.

## Before you upgrade
- Back up your database.
  - Docker (SQLite): copy `./db` or at least `./db/db.sqlite3`.
  - Docker (Postgres): dump the `postgres_data` volume or use `pg_dump`.
  - From source: copy `src/db/db.sqlite3` if you use SQLite locally.
- Save your `.env` or compose files.
- Note your current integrations (Plex, Trakt, Pocket Casts, Last.fm) and any webhook URLs.

## Upgrade steps
1. Update the code or image.
   - Docker: `docker compose pull` then `docker compose up -d`.
   - From source: `git pull` and update dependencies (`pip install -r requirements.txt`).
2. Apply migrations.
   - Docker runs `python manage.py migrate --noinput` on boot.
   - From source: `cd src && python manage.py migrate`.
3. Ensure Redis + Celery are running.
   - History/Statistics caches and import jobs rely on background tasks.

## Migrations and model additions
This release adds new data models and tables. Expect migrations for:
- New media types: Music, Podcast, Board Game.
- Music hierarchy (Artist, Album, Track) and podcast show/episode tracking.
- Collection metadata (CollectionEntry) and metadata backfill tracking.

## New caches: History and Statistics
[History](User-Guide/History) and [Statistics](User-Guide/Statistics) now use background caching. After upgrade you may see banners like
"Refreshing history in background..." or "Refreshing statistics in background...".
This is expected on first load or after a refresh:
- Keep Redis and Celery running to allow cache rebuilds.
- Use the in-page refresh buttons if data looks stale.

## Integration additions to configure
New or expanded integrations include:
- Plex (connect + history + collection metadata)
- Pocket Casts (connect + recurring import)
- Last.fm (connect + scheduled scrobble polling)
- Jellyfin / Emby / Jellyseerr webhooks

Environment variables you may need:
- `LASTFM_API_KEY`
- `BGG_API_TOKEN`
- Plex tuning: `PLEX_*` (client identifier, SSL verify, history page size)
See [Environment Variables](Environment-Variables) for the full list.

Webhook endpoints now include your user token. You can copy the correct URLs from
Settings -> Integrations.

## Common upgrade surprises and fixes
- History/Statistics look empty or stuck
  - Cause: caches are rebuilding or Celery is not running.
  - Fix: confirm Redis + Celery are up, then wait for the refresh banner to clear.
- Webhooks stop firing
  - Cause: webhook URLs need your user token.
  - Fix: update URLs from Settings -> Integrations; regenerate the token if needed.
- Signups are closed
  - Cause: `REGISTRATION=False` in env.
  - Fix: set `REGISTRATION=True` or create a user via `createsuperuser`.
- 403s behind a reverse proxy
  - Cause: missing `URLS` in env.
  - Fix: set `URLS` to your public base URL(s).

## See also
- [Getting Started](Start-Here/Getting-Started)
- [Environment Variables](Environment-Variables)
- [History](User-Guide/History)
- [Statistics](User-Guide/Statistics)
