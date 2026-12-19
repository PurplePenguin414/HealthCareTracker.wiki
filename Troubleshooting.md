# "Incorrect password" but I'm sure it's right

With Docker Compose, every `$` in `APP_PASSWORD_HASH` must be written as `$$` in `.env`. Edit it, then `docker compose up -d --force-recreate`.

To check what the container actually received:

```bash
docker exec med-tracker printenv APP_PASSWORD_HASH
```

It should start with `$2a$` or `$2b$` (single dollar signs).

# I updated but nothing changed in the browser

The browser cached the old CSS and JavaScript. Fully close and reopen the page, or hard refresh. On iPhone, close the tab or app completely. If you use Cloudflare, purge its cache.

# I'm logged out after a restart

Make sure `SESSION_SECRET` is set to a fixed value in `.env`. If it changes, everyone is logged out.

# Reminders arrive at the wrong time

Check `REMINDER_TIMEZONE` (and `REMINDER_CRON_SCHEDULE`) in `.env`. Times are interpreted in that timezone. Restart after changing it.

# No Discord reminders

- Check `DISCORD_WEBHOOK_URL` is set and the container was restarted.
- Use **Test Discord reminder** in the menu. If that works, the webhook is fine and there may simply be nothing due.
- Daily med reminders stay quiet when nothing is due soon or overdue.
- Look at `docker logs med-tracker` for webhook errors.

# I got duplicate Discord reminders

Make sure only one instance of the app is using that webhook. Check:

```bash
docker ps -a | grep -i med
```

Also make sure the medication and appointment reminders use **different** webhooks. If a webhook URL may have been shared or leaked, delete it in Discord and create a new one.

# Another container gets "fetch failed" / ENOTFOUND

The two containers aren't on the same Docker network, so the name doesn't resolve. See "Letting another container reach the app" in [[Reverse Proxy and HTTPS]]. Check with:

```bash
docker inspect med-tracker --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

# Uploading an attachment fails

Allowed types are PDF, PNG, JPEG, WEBP, HEIC and TXT, up to 25 MB. If you're behind nginx, raise `client_max_body_size`. See [[Reverse Proxy and HTTPS]].

# Printing the Emergency Info card looks wrong

Hard refresh first (stale CSS is the usual cause). Then use your browser's print preview, and turn off "Headers and footers" for a clean page.

# Port already in use

Change the host port in `docker-compose.yml` (the `3030` in `127.0.0.1:3030:3000`), or stop whatever else is using it.

# Looking at the logs

```bash
docker logs --tail 100 med-tracker
```

# Resetting your password

Make a new hash (see [[Installation]]), put it in `.env` as `APP_PASSWORD_HASH` (remember `$$`), and recreate the container.

# Still stuck?

Open an issue on GitHub with what you tried and the relevant log lines. **Don't paste your `.env`, password hash, keys, webhook URLs, or any health data.** For security problems, don't open a public issue. See `SECURITY.md`.
