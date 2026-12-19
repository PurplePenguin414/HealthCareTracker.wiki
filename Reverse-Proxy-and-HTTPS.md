# Reverse Proxy and HTTPS

The container only listens on `127.0.0.1:3030`, so it can't be reached from the internet until you put a reverse proxy in front of it. **Always use HTTPS.** This app holds health data.

The examples use `health.example.com`. Replace it with your domain, and point that domain's DNS A record at your server first.

## Caddy (easiest, automatic HTTPS)

```
health.example.com {
    reverse_proxy 127.0.0.1:3030
}
```

## Apache

Enable the modules, then create a site:

```bash
sudo a2enmod proxy proxy_http headers
```

```apache
<VirtualHost *:80>
    ServerName health.example.com
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:3030/
    ProxyPassReverse / http://127.0.0.1:3030/
    RequestHeader set X-Forwarded-Proto "https"
</VirtualHost>
```

```bash
sudo a2ensite health.example.com
sudo systemctl reload apache2
sudo certbot --apache -d health.example.com
```

## nginx

```nginx
server {
    server_name health.example.com;
    client_max_body_size 30m;          # appointment attachments are up to 25 MB

    location / {
        proxy_pass http://127.0.0.1:3030;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Then `sudo certbot --nginx -d health.example.com`.

## Using Cloudflare

Keep the DNS record **grey-cloud (DNS only)** until your certificate is issued, then switch to proxied if you like. After a deploy, a stale browser or CDN cache is the most common reason a change doesn't appear. Hard refresh, or fully close and reopen the page.

## Letting another container reach the app

If another Docker app (a dashboard, for example) needs to call this one by name, join both to the same Docker network. Don't edit the tracked `docker-compose.yml`, since that blocks `git pull`. Create a `docker-compose.override.yml` next to it instead. It is merged automatically and ignored by git:

```yaml
services:
  med-tracker:
    networks:
      - shared-net
networks:
  shared-net:
    external: true
```

Create the network once with `docker network create shared-net` if it doesn't exist, then `docker compose up -d --force-recreate`. The other container can then use `http://med-tracker:3000`.

## Rate limiting

There is no built-in rate limiting. If the site is reachable from the internet, add a rule at your proxy or CDN (for example limiting `POST /api/login`).
