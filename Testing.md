# Testing

## Running the suite

```
pip install -r requirements.txt -r requirements-dev.txt
pytest tests/
```

291 tests as of this writing, across ten files - one per module (`db.py`, `steam.py`, `jellyfin_auth.py`, `updater.py`, `scanner.py`, `status_portal_client.py`) plus `app.py`'s own route tests, a dedicated Jellyfin 12.0 compatibility file, and config tests. `tests/conftest.py` provides the shared fixtures: `isolated_db` points `db.DB_PATH` at a fresh `tmp_path` SQLite file per test (never the real `instance/portal.db`), `client` wraps a Flask test client around it, `admin_client` completes first-run admin login, and `visitor_session` mocks a Jellyfin sign-in without needing a real Jellyfin server.

## What's covered, and what isn't

The suite covers request/response behavior for every route, the scanner's tag/fuzzy-match/prune logic against real `tmp_path` folder trees, notification delegation's enqueue/delivery/failure-swallowing behavior, and a dedicated regression file proving the Jellyfin 12.0 legacy-auth-header change doesn't affect this app's own sign-in flow - verified against a real local stand-in server that enforces that rule, not a mocked response.

What the automated suite does **not** substitute for: a real Jellyfin server, a real Docker Compose run, and a real deployment. This project's own convention (see `CLAUDE.md`) is explicit that passing `pytest` is necessary before calling a change done, but it is not sufficient on its own - merging to `main` requires separately confirmed real end-to-end testing against an actual instance. `docs/HISTORY.md` has more than one case where a mocked-only test suite missed something a real server caught immediately (a case-sensitivity bug in the folder scanner's fuzzy matching, and a database-restore path that leaked real files outside test isolation).

## UI changes

Any change touching a template or `static/css/style.css` gets a real Playwright pass before being called done - screenshots at a desktop width (1280px) and a phone width (375px), both themes if the change touches anything color-related, plus an explicit check for browser console/page errors (not just a visual look). Playwright isn't a project dependency; install it ad hoc when needed:

```
pip install playwright
python -m playwright install --with-deps chromium
```

## Live smoke testing

Beyond `pytest`, changes get exercised against a real running dev server before being called done - a real `curl` session with a cookie jar (both `-b` and `-c` on every request), or the real browser via Playwright for anything JS-dependent. Two recurring gotchas worth knowing: a `curl -X POST` combined with `-L` against a CSRF-protected route can look exactly like a failure (the redirect gets re-followed with a stale token), and a cookie jar opened with `-b` but not also `-c` never picks up a session cookie the server just set, so a flash message written server-side never makes it back to the client.
