# Daily Use: Admin Panel Guide

## Public pages

- **Search** (`/`) - a search bar against Steam's public catalog (name, icon, short description). No sign-in needed to search; a **Request** button appears next to each result only once a visitor is signed in. A game already installed shows an "Available" badge instead. The landing view (no active search) also shows a **Recently added** rail of the most recently recognized installed games.
- **Collections** (`/collections`) - every game the folder scanner currently recognizes as installed, filterable, grouped into Jellyfin-style rows by Steam genre. Public, no sign-in needed, same as search.
- **My requests** (`/my-requests`) - a signed-in visitor's own request history and current statuses, strictly scoped to their own data.
- **Sign in** (`/login`) - Jellyfin username/password, checked live against your Jellyfin server. Only shown when `PORTAL_JELLYFIN_URL` is configured.

![Search results with home links, a request button, and an available game](images/search-results.png)

## Admin panel

Every admin page lives under `/admin`, password-protected (set on first visit).

- **Requests** - review every request, filter by status, change status (pending → approved → downloading → done, or rejected) with an optional note, or delete one outright. This is what drives notification delegation - see below.
- **Folder Scanner** - configure and run the games-folder scanner. See its own section below.
- **Blacklist** - block a Steam AppID from ever being requested again, with an optional admin-only reason.
- **Request Limits** - an optional cap (day/week/month) on how many games one visitor can request, a global default plus per-visitor overrides.
- **Integrations** - status-portal's health check, home links, and notification delegation. See its own section below.
- **About** - version, self-update controls and channel, session-timeout settings, database backup/restore, and this install's basic info. See [Updating and Rollback](Updating-and-Rollback).

![The Requests page showing every status: pending, approved, downloading, done, rejected](images/admin-requests.png)

## Games-folder scanner

A background scan of one or more configured root folders - one subfolder per installed game, same idea as Sonarr/Radarr's library scan - recognizes what's already installed so it's never re-requested. Matching happens two ways:

1. **A tag already in the folder name**, e.g. `Half-Life 2 {steamapp-220}`. Recognized instantly, no network call.
2. **A fuzzy match against Steam's catalog** for anything untagged. Never auto-accepted - a confident guess (default confidence 82) surfaces as "awaiting review" for the admin to confirm or correct. Confirming it renames the folder on disk to add the tag, so the next scan recognizes it directly.

Add one folder entry per disk if your library spans more than one - each is scanned independently, so one being temporarily unplugged never affects the others. Each folder also has an optional **label** (shown as "Available on `<label>`" on the search page) and **client path** - what a visitor is told when they ask "where is it?", since the server's own path (`D:\Games`) is frequently not what a visitor should type (`\\HOMESERVER\Games`, or a different mapped drive).

If a game's folder is deleted server-side, the next scan marks it **deleted** rather than silently forgetting it - it immediately becomes re-requestable, while the admin keeps a visible record until dismissing it with "Forget," or until the same tagged folder reappears (which flips it straight back to "matched").

![The Folder Scanner page: a configured folder, scan settings, one folder awaiting review, one unmatched](images/admin-scanner.png)

## status-portal integration

Configured from the **Integrations** page - this app's link to its sibling project, [status-portal](https://github.com/Adam4125-officiel/Status-Portal), same author/server:

- **Health check** - `GET /health` requires an `X-Api-Key` header (401 if missing/wrong) and returns `{"status": "ok", "version": "...", "pending_requests": <int>}`. The key is generated (view/regenerate) here and handed to status-portal by hand.
- **Home links** - one or more (label, URL) pairs pointing at status-portal (e.g. "LAN", "Tailscale", "Public"), rendered permanently in the top-left of the page header. Nothing is shown if none are configured.
- **Notification delegation** - instead of this app running its own Discord bot or email sender, a new request POSTs to status-portal's `/api/notify/admin`, and a request's status changing POSTs to `/api/notify/user` (only for a request tied to a signed-in Jellyfin identity - an anonymous one is never sent anywhere). Both run on a background worker thread and are fire-and-forget: a slow or unreachable status-portal is logged, never surfaced as an error. The URL and API key here are issued by status-portal, in the opposite direction from - and kept separate from - the health-check key above.
- **Per-event toggles** - new-request and status-change notifications can each be switched off independently, without clearing the URL/key. Both default to enabled.
- **Send test notification** - fires one real, synchronous call through the chain above and reports the actual result, so a broken connection to status-portal is obvious immediately rather than only discovered when a real request silently fails to notify anyone.

![The Integrations page: health check key, home links, and notification delegation with both toggles on](images/admin-integrations.png)

## Blacklist and Request Limits

![The Blacklist page with one entry and a reason](images/admin-blacklist.png)

![The Request Limits page: a global weekly cap and one per-user monthly override](images/admin-limits.png)

## About

![The About page: version, update channel, and this install's info](images/admin-about.png)
