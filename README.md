# WarpStrand-Web

A no-build web client for [WarpStrand-Server](https://github.com/KawasuTanku/WarpStrand-Server).
It speaks the same WebSocket + JSON protocol as the Textual TUI, so it needs
**zero** server changes to connect — just point it at a running game socket.

It also doubles as a lightweight **multi-user test harness**: open it in several
browser tabs / private windows, log in as different accounts, and watch shared
rooms, "arrives"/"leaves", and live stats update across sessions without spinning
up N TUI instances.

## Protocol (what the client sends/receives)

```
client → server:  {"line": "north"}
server → client:
   {"ch":"hello", "world_name":..., "federated":bool, "lines":[...]}
   {"ch":"room",  "name":..., "description":..., "exits":[...], "here":[...], "creatures":[...]}
   {"ch":"stats", "hp":..., "maxhp":..., "room":..., "level":..., ...}
   {"ch":"line",  "text": "..."}
   {"ch":"mail",  "event": "summary", ...}
```

Login is line-interactive over the same socket: connect → send name → server
prompts `Password:` → send password → a `room` frame means you're in.

## Run it locally

1. Start a WarpStrand-Server (default game port `4000`, standalone is fine):
   ```bash
   cd WarpStrand-Server
   WARPSTRAND_CONFIG=warpstrand_server/seed_config.yaml .venv-srv/bin/python -m warpstrand_server
   ```
2. Serve these static files. From this repo:
   ```bash
   python3 -m http.server 8080
   ```
   For production, serve them over HTTPS from any static web server.

3. Point `config.js` `WS_URL` at the game socket, e.g.
   `wss://zen.warpstrand.example:4000`.

## Production hosting

The browser connects **directly** to the game server, which terminates TLS
itself (`tls_cert`/`tls_key` in its `server.yaml`, renewed by an ACME tool;
see WarpStrand-Server's `server.yaml.example`). No reverse proxy is needed for
the game socket:

- `WS_URL` must be `wss://` when the page is served over `https://` (browsers
  block `ws://` from secure pages), and its host must match a name on the game
  server's certificate.
- Open the game port (e.g. 4000) in the firewall. Some strict networks only
  allow 443; players there need another route.
- Set the server's `allowed_origins` to the page's origin, e.g.
  `"https://play.warpstrand.example"`. The browser sends that `Origin` on the
  socket handshake and the server rejects any other site embedding the game
  (credential-harvest defense). The no-Origin Textual TUI is always allowed.

The static files themselves can be served by anything with HTTPS;
`deploy/Caddyfile.example` shows a minimal static-only Caddy site.

## Files

- `index.html` — the whole client (inline CSS + JS, no dependencies, no build).
- `config.js` — `WS_URL`, display title, ping interval.

## Notes / open items

- **Origin allow-list:** set `allowed_origins` on the game server before public
  hosting (see above). Never put a proxy in front that rewrites `Origin`: that
  makes every site look allowed.
- The admin TUI uses a separate admin socket — never expose that to the web.
- The wire protocol is the contract between this client and the server. If you
  add a new `ch` type on the server, surface/handle it here (unknown frames are
  printed to the Log pane so drift is visible rather than silent).
