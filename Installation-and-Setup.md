# Installation and Setup

## Native Python

```
pip install -r requirements.txt
cp .env.example .env   # fill in PORTAL_JELLYFIN_URL to enable visitor sign-in
python app.py               # dev server
python serve_waitress.py    # production - run this one at system startup (systemd, Task Scheduler, supervisord...)
```

`app.py` is Flask's own dev server - fine for trying things out, not meant to run 24/7. `serve_waitress.py` runs the same app under waitress, a real WSGI server, and is what should actually be kept running.

## Docker

```
cp .env.example .env
docker compose up -d --build
```

The compose file only forwards the specific `PORTAL_*` variables it lists into the container's environment - anything added to `config.py` later needs a matching line there too, or it's silently invisible under Docker even if it's correctly set in `.env`. If you're using the games-folder scanner, bind-mount your games folder via `GAMES_FOLDER_HOST_PATH` first (see `docker-compose.yml`'s own comments for adding more than one, e.g. one per disk) - you then enter the *container-side* path into the admin UI, same as the native install.

## First run

The admin password is set the first time you visit `/admin` - there's no default credential and no separate setup step. Whoever gets there first sets it, so don't expose `/admin` before you've done this yourself.

The session-signing key is generated once on first start and saved to `instance/secret_key` (mode `0600`) so sessions survive a restart; set `PORTAL_SECRET_KEY` explicitly only if you want to control it yourself or run more than one instance against the same sessions.

## Enabling visitor sign-in

Without `PORTAL_JELLYFIN_URL` set, the portal runs in browse-only mode: search and Collections work, but there's no way to sign in, and therefore no way to request anything. Set it to your Jellyfin server's base URL (e.g. `http://192.168.1.10:8096`) to enable sign-in - visitors authenticate with their real Jellyfin username and password, checked live against Jellyfin on every sign-in and never stored here. See [Configuration Reference](Configuration-Reference) for the exact variable and [Security Notes](Security-Notes) for what this app does and doesn't do with a Jellyfin account beyond that.

Sign-in works against Jellyfin 10.6 through 12.0 (Jellyfin's legacy-auth-header deprecation in 12.0 doesn't affect this app - it was never using those headers to begin with; see `tests/test_jellyfin_12_compat.py` for the verification against Jellyfin's own source).

## Session durations

Admin and visitor sessions each expire after a configurable idle period (from `/admin/about` - 12 hours for admins, a week for visitors, by default) rather than lasting the full 30-day cookie lifetime regardless of use. Set either to `0` to disable the idle timeout and rely on the cookie's own expiry instead.

## Publishing beyond your LAN

This app has no built-in TLS - put a reverse proxy (nginx, Caddy) or a tunnel (Tailscale, Cloudflare Tunnel) in front of it for anything beyond a trusted local network, and set `PORTAL_BEHIND_PROXY=true` plus `PORTAL_FORCE_HTTPS_COOKIES=true` once you do. See [Security Notes](Security-Notes) for the full picture.
