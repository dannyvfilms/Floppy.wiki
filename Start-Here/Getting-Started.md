# Getting Started

This guide focuses on the recommended path: Docker Compose with the prebuilt release image.

## Recommended path: Docker Compose
1. Clone the repo and enter the project root.
2. Pick a compose file:
   - `docker-compose.yml` (SQLite, simplest)
   - `docker-compose.postgres.yml` (Postgres, production)
3. Set required environment variables:
   - `SECRET` (required, long random string)
   - `REDIS_URL` (required for Docker, default in compose is `redis://redis:6379`)
   - `TZ` (recommended)
4. Optional metadata keys for richer matching:
   - `TMDB_API`, `MAL_API`, `IGDB_ID`, `IGDB_SECRET`, `STEAM_API_KEY`, `BGG_API_TOKEN`
   - See [Environment Variables](Environment-Variables) for the full list.
5. Start the stack:
   - `docker compose up -d`
6. Open `http://localhost:8000` and log in.

## First-run checklist
- Migrations
  - Docker images run `python manage.py migrate --noinput` on boot.
  - From source: `cd src && python manage.py migrate`.
- Create your first user
  - Use the "Register now" link on the login page (registration is enabled by default).
  - If registration is disabled (`REGISTRATION=False`), create a user from the CLI:
    - `cd src && python manage.py createsuperuser`
- Enable the admin (optional)
  - Set `ADMIN_ENABLED=True` in your environment.
  - Create or promote an admin user:
    - Docker: `docker exec -it yamtrack python manage.py createsuperuser`
    - Or promote an existing user:
      ```
      docker exec -it yamtrack python manage.py shell
      >>> from users.models import User
      >>> User.objects.filter(username="your_username").update(is_staff=True, is_superuser=True)
      ```
  - See [Admin Page](Admin-Page) for details.

## First login: what to do next
1. Connect integrations in Settings -> Integrations (Plex, Trakt, Pocket Casts, Last.fm, etc.).
2. Run your first import in Settings -> Import.
3. Visit [History](User-Guide/History) and [Statistics](User-Guide/Statistics); background caches may show "Refreshing ... in background" while they rebuild.
4. Tune [Preferences](User-Guide/Preferences) and Sidebar to control media types, sorting, and layout.

## Running from source (local dev)
If you are not using Docker, you will need Redis and a Celery worker/beat process for imports and cache refreshes.
See the AGENTS.md Quickstart or README for the full local dev flow.

## Upgrading?
If you are moving from `dev` to `release`, follow the Upgrade Guide:
- [Upgrade Guide (dev -> release)](Start-Here/Upgrade-Guide-dev-release)
