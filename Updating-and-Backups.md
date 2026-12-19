# Updating

```bash
cd my-health
git pull
docker compose build
docker rm -f med-tracker
docker compose up -d
```

Your data in `data/` and your `.env` are not touched by an update.

After updating, **fully close and reopen the page** (or hard refresh). Browsers cache the CSS and JavaScript, and the new version won't show until they reload.

## `git pull` says local changes would be overwritten

You edited a tracked file on the server. Save your changes aside, then pull:

```bash
git stash
git pull
```

`git stash show -p` shows what you saved. To keep server-specific settings across updates, use `.env` and a `docker-compose.override.yml` instead of editing tracked files.

# What to back up

| What | Where |
|---|---|
| Database (all tabs) | `data/meds.db` |
| Appointment attachments | `data/appointment-uploads/` |
| Your settings | `.env` |

Back up all three. Without `.env` you can still recover your data, but you'd need to set a new password hash and secrets.

## Simple manual backup

```bash
docker compose stop
tar czf my-health-backup-$(date +%F).tar.gz data .env
docker compose start
```

Stopping the container briefly makes sure the database file is copied in a consistent state.

## Automatic backups

Any file backup tool pointed at the `data/` folder and `.env` works: borgmatic, restic, rsync, or your VPS provider's snapshots. Store a copy **off the server**, and encrypt it since it contains health data.

# Restoring

```bash
docker compose stop
tar xzf my-health-backup-YYYY-MM-DD.tar.gz      # restores data/ and .env
docker compose up -d
```

Test a restore once, before you need it.

# Moving to a new server

1. Install Docker and clone the repo on the new server.
2. Copy `data/` and `.env` over from a backup.
3. `docker compose up -d --build`
4. Update your DNS and reverse proxy.
