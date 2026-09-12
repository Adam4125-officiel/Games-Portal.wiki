# Configuration Reference

Every environment variable this app reads, with its default and what it does. Copy `.env.example` to `.env` and fill in what you need - everything has a sane default except `PORTAL_JELLYFIN_URL`. Anything not listed here is not read by the app at all; routine admin-tunable settings (games folders, blacklist, request limits, status-portal integration settings) live in the database instead, editable live from `/admin`, with no `.env` edit or restart needed.

| Variable | Default | Description |
|---|---|---|
| `PORTAL_SECRET_KEY` | *(generated)* | Signs session cookies. Left unset, a key is generated once and saved to `instance/secret_key`. |
| `PORTAL_PORT` | `5001` | Port the app listens on. Not 5000, so it doesn't collide with status-portal's default on the same host. |
| `HOST_PORT` | `5001` | Docker Compose only - the port published on the host, mapped to `PORTAL_PORT` inside the container. |
| `GAMES_FOLDER_HOST_PATH` | `./games` | Docker Compose only - host path bind-mounted as your games folder. Enter the container-side path into the admin UI afterward. |
| `PORTAL_WAITRESS_THREADS` | `8` | Request-handling threads for the production server (`serve_waitress.py`). |
| `PORTAL_BEHIND_PROXY` | `false` | Set true if a reverse proxy sits in front of this app, to trust its `X-Forwarded-*` headers. |
| `PORTAL_FORCE_HTTPS_COOKIES` | `false` | Set true once served over HTTPS - marks the session cookie `Secure`. |
| `PORTAL_JELLYFIN_URL` | *(blank)* | Your Jellyfin server's base URL. Blank disables visitor sign-in (and requesting) entirely; search still works. |
| `PORTAL_JELLYFIN_AUTH_TIMEOUT_SECONDS` | `10` | HTTP timeout for the sign-in call to Jellyfin. |
| `PORTAL_STEAM_SEARCH_TIMEOUT_SECONDS` | `6` | Timeout for the Steam catalog search call. |
| `PORTAL_STEAM_DETAILS_TIMEOUT_SECONDS` | `4` | Timeout for each per-app Steam details lookup. |
| `PORTAL_STEAM_DETAILS_WORKERS` | `5` | Max concurrent Steam details lookups per search. |
| `PORTAL_STEAM_SEARCH_RESULT_LIMIT` | `10` | How many search results are shown (and detail-fetched) per query. |
| `PORTAL_SEARCH_RATE_LIMIT` | `30` | Per-session search rate limit, over the window below. |
| `PORTAL_SEARCH_RATE_WINDOW_SECONDS` | `60` | Window (seconds) the search rate limit above applies over. |
| `PORTAL_ENABLE_INAPP_UPDATE` | `true` | Kill-switch for the in-app "Update now" button. The standalone `update.py` script over SSH always works regardless. |
| `PORTAL_UPDATE_CHECK_INTERVAL_SECONDS` | `21600` | How often the background checker asks GitHub for the latest release (6 hours). |
| `PORTAL_STATUS_NOTIFY_TIMEOUT_SECONDS` | `10` | HTTP timeout for an outbound notify call to status-portal (see [Daily Use: Admin Panel Guide](Daily-Use-Admin-Panel-Guide)). |
| `PORTAL_LOG_LEVEL` | *(blank)* | Overrides the per-entry-point default log level (`INFO` for `app.py`, `WARNING` for `serve_waitress.py`). One of `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. |
