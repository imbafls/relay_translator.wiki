# Relay Server

The relay is the hub: audio in over a token-authed WebSocket → STT → Gemini → subtitles out to viewers over WebSockets, plus the static viewer page and the update feed. It ships in two forms:

| Form | Where | Notes |
| --- | --- | --- |
| **Embedded** | inside the desktop app | Full engine incl. **local models**; serves LAN viewers on `127.0.0.1:<localPort>` (default 8787) |
| **Standalone** | `callout-relay-server.exe` (Windows) / `callout-relay-server-linux` (Linux), or `pnpm dev:relay` | Cloud-only — no local models. For a VPS / second PC |

## How the desktop app uses it

- **No Relay URL set** → the app runs the embedded relay locally. Phone links work on your LAN (`http://<lan-ip>:8787/watch/<token>`); OBS works always.
- **Relay URL set** (`KEYS → RELAY URL`, `ws://host:port` / `wss://…`) → the app connects to the remote relay as an **uplink publisher** and pushes *finished subtitles*; the remote relay does no STT/translation. Paste the matching publish token; viewer tokens are fetched automatically on connect.
- Keys/token/port changes restart the embedded relay + uplink live. `PUBLIC BASE URL` overrides the viewer-link base for tunnels.

## Hosting on a VPS

The project's own relay runs on Ubuntu 24.04 behind Traefik; the shape works on any box:

1. Copy `callout-relay-server-linux` to the box (e.g. `/opt/callout-relay/callout-relay-server`), `chmod +x`.
2. Provide keys next to the binary in `.env` (see `packages/relay/sea/vps.env.example`):
   ```
   DEEPGRAM_API_KEY=...
   GEMINI_API_KEY=...
   RELAY_PORT=8787
   ```
3. Run it as a systemd service (`systemctl status callout-relay`; auto-start on boot, restart on crash). Logs: `journalctl -u callout-relay -f`.
4. **TLS**: terminate at a reverse proxy and forward to `127.0.0.1:8787` (WebSockets included). The repo keeps its Traefik route in `deploy/traefik/` — a file-provider rule on `websecure` → the local port, watched for changes, so editing it needs no restart.
5. Keep port 8787 reachable directly too if you want a plain-HTTP LAN fallback.

State (tokens) persists in `data/relay-state.json` next to the install (`relay-state.json` on disk; `%APPDATA%` equivalent if set), so the viewer link survives restarts.

### Environment variables

| Var | Default | Purpose |
| --- | --- | --- |
| `RELAY_PORT` | `8787` | HTTP + WebSocket listen port (binds `0.0.0.0`) |
| `DEEPGRAM_API_KEY` | — | Cloud STT. **Without it the server silently falls back to mock STT** — if a server "works but shows canned lines", the key didn't load |
| `GEMINI_API_KEY` | — | Translation. Without it a mock translator is used |
| `RELAY_PUBLISHER_TOKEN` | generated | Publisher/uplink WS + admin API auth (persisted) |
| `RELAY_VIEWER_TOKEN` | generated | Viewer WS + the `/watch/<token>` link (persisted) |
| `RELAY_MOCK_STT=1` | off | Canned callout lines, no Deepgram (dev) |
| `RELAY_MOCK_GEMINI=1` | off | Mock translation (dev) |
| `CALLOUT_RELAY_DATA` | `%APPDATA%\callout-relay` or `~/.callout-relay` | Data dir root (state, updates dir) |

A tiny dotenv loader reads `.env` from the cwd, the exe's directory, and the repo root — existing environment variables always win.

## HTTP endpoints

| Route | Auth | Purpose |
| --- | --- | --- |
| `GET /health` | none | `{ok, live, viewers}` — monitoring |
| `GET /admin/viewer-token` | Bearer publisher token | Current `{viewerToken}` |
| `POST /admin/rotate-viewer-token` | Bearer publisher token | Rotate; kicks all old-token viewers |
| `GET /download` | none | 302 → `/updates/<installer named in latest.yml>` — one stable share link |
| `GET /updates/<file>` | none | Serves `<dataDir>/updates/` with Range support (electron-updater). 404 until files exist |
| `GET /` and `/watch` | none | Landing page (ON AIR status, download button) |
| `GET /watch/<token>` | token checked at WS | Viewer page |

## WebSocket routes

All authenticated via `?token=` in the URL (401 on mismatch):

| Route | Token | Behaviour |
| --- | --- | --- |
| `/ws/publisher` | publisher | Audio + settings in, subtitles echoed back. One publisher; a new one kicks the old (close 4409 "replaced by another session") |
| `/ws/viewer` | viewer | Captions out. **One connection per token** — a second device kicks the first (4409) |
| `/ws/uplink` | publisher | Remote-relay mirroring from a desktop app. Single connection |

A 30 s ping heartbeat keeps connections alive. Message shapes are documented on [[Architecture]].

## Self-hosted update feed

The relay doubles as a static update host: it serves `<dataDir>/updates/` at `/updates/`, and `/download` redirects to whatever `latest.yml` names.

```
updateFeedUrl   https://relay.example.com/updates
download link   https://relay.example.com/download
```

To publish a build: copy the installer, its `.blockmap` and `latest.yml` into `<dataDir>/updates/`. **Upload `latest.yml` last** — it's what tells installed apps a new version exists. Nothing needs restarting. Details: [[Updates]].

## Running for development

```powershell
pnpm build && pnpm dev:relay          # node dist/cli.js, prints viewer URL + tokens file
node scripts/mock-relay.mjs           # mock STT + mock Gemini, no keys needed (port 8790)
pnpm smoke                            # keyless e2e test — see [[Testing and Debugging]]
```

The standalone binary is a Node **SEA** (single executable) built by `pnpm dist:relay` — viewer assets are embedded; `sherpa-onnx` is excluded, which is why it is cloud-only.
