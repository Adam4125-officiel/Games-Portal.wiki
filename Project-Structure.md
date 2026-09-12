# Project Structure

A tour of the codebase, not an exhaustive listing - see [CLAUDE.md](https://github.com/Adam4125-officiel/Games-Portal/blob/main/CLAUDE.md) in the repo for the full standing context this is drawn from.

```
CLAUDE.md                # standing context for future work on this repo
README.md                # short overview + quick start, links here for the rest
ROADMAP.md                # open ideas and unexplained symptoms only
VERSION                    # single source of truth for the running version
docs/HISTORY.md            # narrative archive: what broke, what shipped, what's verified
app.py                     # Flask routes (public + admin) - dev server entry point
serve_waitress.py          # production WSGI entry point (run this one, not app.py)
config.py                  # all env-var config, read in exactly one place
db.py                      # the entire SQLite layer - no ORM, hand-rolled schema management
steam.py                   # Steam storesearch + appdetails client
jellyfin_auth.py           # visitor identity - live Jellyfin credential check, login/logout only
updater.py                 # self-update: check/download/verify/backup/replace/rollback
update.py                  # CLI wrapper around updater.py, usable when the web UI is broken
scanner.py                 # games-folder scan + tag/fuzzy matching, installed_games table
status_portal_client.py    # notification delegation to status-portal, background worker thread
requirements.txt / requirements-dev.txt
.env.example                # every environment variable, documented
Dockerfile / docker-compose.yml / .dockerignore
static/css/style.css        # design tokens + layout, shared with status-portal
static/js/theme.js           # light/dark theme toggle
static/js/admin_confirm.js   # confirm() guard on any button[data-confirm]
static/js/scroll_restore.js  # restores scroll position after a refresh/redirect
static/js/rail_scroll.js     # arrow-scroll for horizontal rails (Recently added, Collections)
templates/                   # Jinja templates - admin_base.html holds the shared admin nav shell
tests/                       # pytest - one file per module, plus app.py's own route tests
instance/                    # portal.db + secret_key + update_backups/ + db_backups/ - gitignored, created at runtime
```

## A few orienting notes

- **No ORM.** `db.py` is plain SQL with hand-rolled schema management - a schema change to a table with real data needs an `_ensure_column()`-style call in `init_db()`, since `CREATE TABLE IF NOT EXISTS` is a silent no-op against an existing table.
- **Config split.** Secrets and deploy-shaped config are environment variables read only in `config.py`; routine admin-tunable settings (games folders, blacklist, request limits, status-portal integration) are DB-backed, editable live from `/admin`, no restart needed.
- **No slow I/O in a request handler.** The two exceptions - Steam search and the games-folder scan - either run with a tight timeout inline (search, since nothing can pre-fetch an unknown query) or on a background thread writing to a cache that handlers only read (the scanner). Notification delegation follows the same shape: an in-memory queue plus one background worker thread in `status_portal_client.py`.
- **Same visual identity as status-portal.** `static/css/style.css` starts from status-portal's own design tokens - new components add a token rather than hardcoding a value inline.
