# Relay Server

The relay is the hub: audio in over a token-authed WebSocket → STT → Gemini → subtitles out to viewers over WebSockets, plus the static viewer page and the update feed. It ships in two forms, and they are the same software:

| Form | Where | Notes |
| --- | --- | --- |
| **Embedded** | inside the desktop app | Full engine including **local models**; serves viewers on your network from `<lan-ip>:<relayPort>` (default 8787) |
| **Standalone** | `callout-relay-server.exe` (Windows) / `callout-relay-server-linux` (Linux) on every release, or `pnpm dev:relay` | Cloud-only — no local models. For a second PC or a server you control |

**It serves exactly one streamer.** There is one publisher slot, one viewer map and one set of current languages, so a second publisher connecting evicts the first. That is structural, not a setting: this program cannot be shared between people. The multi-tenant answer is [[Hosted Relay]], and it is what the app's own one-press button uses.

## You probably do not need to run one

The desktop app already carries a relay, and it starts on its own with no configuration. That covers everyone on your network and an OBS browser source on the same PC. To reach a phone that is not on your network, `SETTINGS` → `WHO CAN OPEN IT` → `GET AN ADDRESS THAT WORKS ANYWHERE →` claims a room on the hosted relay in one press, with nothing to type — see [[Sharing The Link]].

Running your own is for pointing the app at a relay you control instead. Everything below is that case.

## How the desktop app uses one

- **No relay URL set** → the app runs the embedded relay locally. Phone links work on your own network (`http://<lan-ip>:8787/watch/<token>`); OBS works always.
- **A relay URL set** → the app connects to that relay as an **uplink publisher** and pushes *finished subtitles*. The remote relay does no STT and no translation in that role; the transcription and the translation happened on your PC.
- The fields live under `SETTINGS` → `ADVANCED`, which ships shut and is labelled `REMOTE RELAY · PORT · UPDATE FEED`:

  | Field | Value |
  | --- | --- |
  | `RELAY URL` | `ws://your-server:8787` or `wss://…` |
  | `PUBLISH TOKEN` | must match the relay's `RELAY_PUBLISHER_TOKEN` |
  | `PUBLIC BASE URL · OPTIONAL` | overrides the viewer-link base, for tunnels (`ngrok`, `cloudflared`) |
  | `LOCAL PORT` | the port the embedded relay binds |
  | `UPDATE FEED` | blank means the project's own feed |

- Viewer tokens are fetched from the remote relay automatically on connect. Key, token and port changes restart the embedded relay and the uplink live.

## Running it

1. Put `callout-relay-server-linux` (or the `.exe`) on the machine and make it executable.
2. Give it its environment, either as real environment variables or in a `.env` beside the binary. `packages/relay/sea/vps.env.example` is the tracked template.
3. Open `RELAY_PORT` (default 8787). The server binds `0.0.0.0`.
4. It speaks plain HTTP and WebSocket. To reach it as `https://` / `wss://`, terminate TLS at a reverse proxy in front of it and forward WebSocket upgrades through.

On start it prints the viewer URL, the health URL and the path to the token file.

### Environment variables

| Var | Default | Purpose |
| --- | --- | --- |
| `RELAY_PORT` | `8787` | HTTP + WebSocket listen port (binds `0.0.0.0`) |
| `DEEPGRAM_API_KEY` | — | Cloud STT. **Without it the server silently falls back to mock STT** — if a server "works but shows canned lines", the key did not load |
| `GEMINI_API_KEY` | — | Translation. Without it a mock translator is used |
| `RELAY_PUBLISHER_TOKEN` | generated | Publisher/uplink WebSocket + admin API auth (persisted) |
| `RELAY_VIEWER_TOKEN` | generated | Viewer WebSocket + the `/watch/<token>` link (persisted) |
| `RELAY_MOCK_STT=1` | off | Canned callout lines, no Deepgram (dev) |
| `RELAY_MOCK_GEMINI=1` | off | Mock translation (dev) |
| `CALLOUT_RELAY_DATA` | `%APPDATA%\callout-relay` or `~/.callout-relay` | Data dir root (state, updates dir) |

A small dotenv loader reads `.env` from the working directory, the binary's own directory, and the repo root. Existing environment variables always win.

### Set both tokens, or you cannot point the app at it

`loadState()` resolves each token in this order, first hit wins: an explicit option, then the environment variable, then the persisted `relay-state.json`, then a freshly generated 16 random bytes. It always writes the result back.

So if the environment sets neither, the relay mints random tokens that exist **only on that machine**. You cannot fill in `PUBLISH TOKEN` in the app without logging into the box to read the value, and wiping the data dir mints a new pair, invalidating every viewer link already handed out. Set `RELAY_PUBLISHER_TOKEN` and `RELAY_VIEWER_TOKEN` yourself:

```
node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"
```

State persists in `relay-state.json` in the data dir, written temp-file-then-rename so a crash cannot leave a truncated file. That is what makes the viewer link survive a restart.

## HTTP endpoints

| Route | Auth | Purpose |
| --- | --- | --- |
| `GET /health` | none | `{ok, live, viewers}` — monitoring |
| `GET /admin/viewer-token` | Bearer publisher token | Current `{viewerToken}` |
| `POST /admin/rotate-viewer-token` | Bearer publisher token | Rotate; disconnects all old-token viewers |
| `GET /download` | none | 302 → `/updates/<installer named in latest.yml>` — one stable share link |
| `GET /updates/<file>` | none | Serves `<dataDir>/updates/` with Range support (electron-updater). 404 until files exist |
| `GET /` and `/watch` | none | Landing page: `ONLINE` / `OFFLINE` chip from `/health`, version and download button |
| `GET /watch/<token>` | token checked at the WebSocket | Viewer page |
| `GET /watch/<file>`, `GET /fonts/<file>` | none | Viewer assets. A token has no dot and a filename always does, which is how the two are told apart |

An unparseable request target is answered with `400 bad request target` rather than throwing.

## WebSocket routes

All authenticated via `?token=` in the URL:

| Route | Token | Behaviour |
| --- | --- | --- |
| `/ws/publisher` | publisher | Audio + settings in, subtitles echoed back. One publisher; a new one evicts the old (close 4409). A wrong token is refused with HTTP 401 |
| `/ws/viewer` | viewer | Captions out. **One connection per token** — a second device disconnects the first ("another device opened this link"). A wrong token is refused with close `4401` |
| `/ws/uplink` | publisher | Remote-relay mirroring from a desktop app. Single connection. A wrong token is refused with close `4401` |

The two refusals that use a close code do so deliberately: the client reads a close code and stops, but a failed HTTP handshake reaches it as 1006, indistinguishable from a dropped network, and it would retry forever.

A 30 s ping heartbeat keeps connections alive. Message shapes are documented on [[Architecture]].

## Self-hosted update feed

The relay doubles as a static update host: it serves `<dataDir>/updates/` at `/updates/`, and `/download` redirects to whatever `latest.yml` names.

```
updateFeedUrl   https://relay.example.com/updates
download link   https://relay.example.com/download
```

To publish a build: copy the installer, its `.blockmap` and `latest.yml` into `<dataDir>/updates/`. **Upload `latest.yml` last** — it is what tells installed apps a new version exists. Nothing needs restarting. Details: [[Updates]].

Auto-update defaults to the GitHub feed, and the repository is public, so nothing has to be configured for updates to work. A self-hosted feed only serves installs that explicitly set `UPDATE FEED`.

## Running for development

```powershell
pnpm -r build && pnpm dev:relay    # node dist/cli.js; prints the viewer URL and the tokens file
node scripts/mock-relay.mjs        # mock STT + mock Gemini, no keys needed (port 8790)
pnpm smoke                         # keyless end-to-end test — see [[Testing and Debugging]]
```

`pnpm dev:relay` runs `dist/cli.js`, so the build has to come first.

The standalone binary is a Node **SEA** (single executable) built by `pnpm dist:relay` — viewer assets are embedded and `sherpa-onnx` is excluded, which is why it is cloud-only.
