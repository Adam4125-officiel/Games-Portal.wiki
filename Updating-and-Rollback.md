# Updating and Rollback

Self-update is ported from status-portal's module of the same name (same author, same house style) - checks this repo's own GitHub Releases API, downloads the newest release for the selected channel, verifies it, backs up every file it's about to replace, installs it, then restarts.

## Channels

Two channels, chosen from `/admin/about`:

- **stable** (default) - final releases only.
- **unstable** - also offers `-rc.N` prereleases, cut for testing before being confirmed stable.

## Checking and installing

The background checker asks GitHub for the latest release on an interval (`PORTAL_UPDATE_CHECK_INTERVAL_SECONDS`, default 6 hours) - whether it runs at all is a DB toggle from `/admin/about`, default on. "Check now" asks immediately. "Update now" is enabled once a check finds something newer; pressing it downloads, verifies, backs up, installs, and restarts - briefly taking the portal offline.

Disabled automatically if this is a git checkout (updating would overwrite tracked files - use `git pull` instead) or if `PORTAL_ENABLE_INAPP_UPDATE=false` (a kill-switch requiring SSH access for any update instead - deliberately an env var, not a DB toggle, so someone who's gotten into the admin panel can't just switch it back on).

## Over SSH

`update.py` is a standalone CLI wrapper, usable when the web UI itself is broken:

```
python update.py check
python update.py apply                # asks for confirmation first
python update.py apply --yes
python update.py apply --channel unstable
python update.py rollback             # undo the last update
```

## Rollback

Every update backs up the files it replaces under `instance/update_backups/`, shown on `/admin/about` as a list of rollback points - restoring one is deliberately not a button there (the case it exists for is a portal that won't even start), done instead from a shell:

```
python update.py rollback --to <name>
```

If a normal update crashes badly enough that even `updater.py` can't be trusted to import, `update.py rollback --emergency` is a last-resort path that imports nothing from this app at all.

## What's protected

`instance/` (your database, secret key, backups) and `.env` are never touched by an update - both are on a hard deny-list that aborts the whole update if a release archive ever contains either. See [Security Notes](Security-Notes) for the rest of the update system's security posture.
