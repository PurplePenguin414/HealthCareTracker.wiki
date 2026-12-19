# Installation

## What you need

- A server or computer that can run Docker with Docker Compose v2 (`docker compose`, no hyphen), **or** Node.js 20+
- A domain name if you want to use it away from home (see [[Reverse Proxy and HTTPS]])

## Option 1: Docker (recommended)

```bash
git clone https://github.com/PurplePenguin414/HealthCareTracker.git my-health
cd my-health
cp .env.example .env
```

### 1. Create your password hash

The app never stores your password, only a bcrypt hash of it.

```bash
docker run --rm -it -v "$PWD":/app -w /app node:20-alpine \
  sh -c "npm install --silent bcryptjs && node hash-password.js 'yourPassword'"
```

Copy the printed hash.

### 2. Edit `.env`

Open `.env` and set at least:

```
APP_PASSWORD_HASH=<the hash you just copied>
SESSION_SECRET=<a long random string>
APP_URL=https://health.example.com
REMINDER_TIMEZONE=America/Chicago
```

- Make a secret with `openssl rand -hex 32`.
- **Escape every `$` in the hash as `$$`.** Docker Compose treats `$` as a variable. A hash like `$2a$10$abc...` becomes `$$2a$$10$$abc...`. If you skip this you will get "incorrect password" even though the password is right.
- `REMINDER_TIMEZONE` is an [IANA timezone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List). It decides what "today" means and when reminders fire.

### 3. Start it

```bash
docker compose up -d --build
```

The app listens on `127.0.0.1:3030` (only on the machine itself). Check it:

```bash
curl -I http://127.0.0.1:3030
```

You should get `HTTP/1.1 200 OK`. Next, put a reverse proxy in front of it: [[Reverse Proxy and HTTPS]].

## Option 2: Without Docker

```bash
git clone https://github.com/PurplePenguin414/HealthCareTracker.git my-health
cd my-health
npm install
cp .env.example .env
node hash-password.js "yourPassword"     # paste the hash into .env (no $$ escaping needed here)
node server.js
```

Set `PORT` in `.env` if 3000 is taken. To keep it running, use a process manager such as systemd or pm2.

## Where your data lives

Everything is in the `data/` folder next to `docker-compose.yml`:

- `data/meds.db`: the SQLite database (all tabs)
- `data/appointment-uploads/`: attachments you add to appointments

Your settings live in `.env`. Back up both. See [[Updating and Backups]].

## First login

Open your URL and sign in with the password you chose. Sessions last 30 days.
