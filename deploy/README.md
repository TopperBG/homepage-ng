# homepage-ng deployment

Two containers:

- `homepage`: the dashboard (`ghcr.io/topperbg/homepage-ng`). It publishes no ports.
- `caddy`: the edge in front of it:
  - `:80` (host port `CADDY_PORT`, default `8080`): the dashboard, behind HTTP Basic Auth.
  - `:8081`-`:8089`: one port per external site that refuses to load in an iframe. Caddy removes `X-Frame-Options` and `Content-Security-Policy` from those responses, so the `iframe` widget can show them.

```
existing proxy (TLS) ─┬─► caddy:80    ─basic auth─────────► homepage:3000
                      ├─► caddy:8081  ─cookie/basic auth──► site 1 (framing headers removed)
                      └─► caddy:8082  ─cookie/basic auth──► site 2 ...
```

## First start

1. Copy this folder to the server.
2. Create `.env`:
   ```sh
   cp .env.example .env
   docker run --rm caddy:2-alpine caddy hash-password --plaintext 'your-password'
   openssl rand -hex 32
   ```
   Put the hash in `BASIC_AUTH_HASH`, inside **single quotes**. Put the random hex value in `SESSION_TOKEN`. Set `HOMEPAGE_ALLOWED_HOSTS` to the host name the browser uses.
3. Put your Homepage config in `./config/`. On first start Homepage creates default files there. `config/services.yaml.example` shows an iframe example.
4. Start the stack:
   ```sh
   docker compose up -d
   ```
5. Point the existing reverse proxy at `<server>:8080`.

Update:

```sh
docker compose pull && docker compose up -d
```

## How the login works

- The browser asks for the user name and password once, on the dashboard.
- After a successful login, Caddy sets the `hng_session` cookie (HttpOnly, 30 days).
- Browsers send a host's cookies to every port of that host. The iframe ports accept this cookie, so the iframes do not ask for the password again. Without the cookie, an iframe port falls back to Basic Auth.
- To log out every browser, change `SESSION_TOKEN` and run `docker compose up -d`.
- `/api/healthcheck` stays open, for uptime monitors.

## Adding a site that refuses to be framed

1. In `Caddyfile`, copy the `:8081` block. Use a free port from `8081`-`8089`, and change the backend address:
   ```
   :8082 {
   	import frame_auth
   	reverse_proxy http://192.168.1.20:9000 {
   		import frameable
   	}
   }
   ```
   For an HTTPS backend with a self-signed certificate, see the commented example in `Caddyfile`.
2. Reload Caddy: `docker compose restart caddy`.
3. Point the widget at it, using the **same host name** as the dashboard:
   ```yaml
   widget:
     type: iframe
     name: mysite
     src: https://home.example.com:8082/
   ```
4. If you need more than 9 sites, widen the port range in `compose.yaml`.

## The existing reverse proxy

- **If the dashboard is served over HTTPS, the iframe URLs must also use HTTPS.** Browsers block `http://` iframes inside an `https://` page (mixed content). So the existing proxy must also terminate TLS on the iframe ports. For example, `home.example.com:8082` (TLS) forwards to `<server>:8082`.
- Keep the same host name for the dashboard and the iframe ports. If the host name differs, the session cookie is not sent.
- Pass the original `Host` header through. Most proxies do this by default.
- Basic Auth has no rate limiting. Add rate limiting or fail2ban/CrowdSec on the existing proxy if the dashboard is reachable from the internet.

## Limits

- Removing the framing headers turns off the site's protection against clickjacking. This is only acceptable because every port is behind the login.
- Some sites check `window.top !== window.self` in JavaScript and refuse to run inside a frame. The proxy cannot fix that.
- If the backend sends absolute redirects to its own address (`Location: http://192.168.1.20:9000/...`), the iframe leaves the proxy. Most apps use relative redirects. Otherwise, set the app's "base URL" to the proxied address.
