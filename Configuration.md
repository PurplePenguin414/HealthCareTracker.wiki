# How To Set Up The Configuration

All settings live in `.env`. Restart after changing it:

```bash
docker compose up -d --force-recreate
```

## Required

| Variable | Meaning |
|---|---|
| `APP_PASSWORD_HASH` | bcrypt hash of your password. Escape `$` as `$$` when using Docker Compose. |
| `SESSION_SECRET` | Long random string used to sign login cookies. Changing it logs everyone out. |

## Recommended

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | Port inside the container or process. |
| `APP_URL` | (empty) | Your public URL. Used for links in Discord messages. |
| `REMINDER_TIMEZONE` | `America/Detroit` | Your timezone. **Set this**, or "today" and reminder times will follow the default. |

## Medication reminders

| Variable | Default | Meaning |
|---|---|---|
| `ALERT_LEAD_DAYS_WITH_REFILL` | `3` | Days before the next call-in date a medication becomes "due soon" when the pharmacy still has refills. |
| `ALERT_LEAD_DAYS_NO_REFILL` | `5` | Same, but when you need a new prescription (more lead time for the doctor). |
| `DISCORD_WEBHOOK_URL` | (empty) | Daily reminder channel. Blank turns reminders off. |
| `REMINDER_CRON_SCHEDULE` | `0 8 * * *` | When to check, in 5-field cron syntax, in `REMINDER_TIMEZONE`. Default is 8:00 AM daily. |

The daily message is only sent when something is due soon, overdue, or an as-needed medication is out of refills. On quiet days nothing is posted.

## Appointment reminders

| Variable | Default | Meaning |
|---|---|---|
| `DISCORD_APPT_WEBHOOK_URL` | (empty) | Use a **different** webhook than the medication one. Blank turns appointment reminders off. |
| `APPT_REMINDER_LEAD_DAYS` | `1,3` | Remind this many days before an appointment. |

Appointment reminders also run once at startup to catch anything missed while the app was off. Each appointment is only reminded once per lead time.

### Making a Discord webhook

In Discord: channel **Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL**. Use a private channel, since messages contain medication and appointment names. Treat the URL like a password.

Use **Test Discord reminder** in the app's menu to check a webhook right away.

## Optional integrations (blank = off)

| Variable | Enables |
|---|---|
| `WIDGET_API_KEY` | The iOS widget endpoint. See [[iPhone Widget and Home Screen]]. |
| `APPT_API_KEY` | A read-only appointments API for other apps (below). |
| `EMERGENCY_SHARE_KEY` | A no-login share link for the Emergency Info card. |

Generate each with `openssl rand -hex 16` (or `-hex 32` for the share key).

### Appointments API

With `APPT_API_KEY` set:

```
GET /api/external/appointments?key=<key>&start=YYYY-MM-DD&end=YYYY-MM-DD
```

Returns upcoming appointments as JSON (id, type, provider, date, time, location, status). `start` and `end` are optional. You can also send the key in an `x-api-key` header instead of the URL.

If another Docker container will call this, put both on a shared Docker network and use the container name, for example `http://med-tracker:3000`. See [[Reverse Proxy and HTTPS]].

### Emergency share link

With `EMERGENCY_SHARE_KEY` set, the Emergency Info tab shows a link you can print or turn into a QR code. Anyone with the link can see that card (name, date of birth, blood type, allergies, conditions, contacts, current medications). Nothing from the Period or Therapy Notes tabs is included. To revoke old links, change the key and restart.
