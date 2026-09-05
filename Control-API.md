# Control API

The desktop app exposes a small **local control API** on `http://127.0.0.1:47477` — loopback-only, no auth by design. It's how the [[Stream Deck Plugin]] drives the app, and how you can script sessions yourself (start/stop on stream events, rotate links, patch config).

Port and header constants live in `packages/shared` (`CONTROL_PORT`, `CONTROL_CLIENT_HEADER`).

## Rules

- **Loopback only** — binds `127.0.0.1`.
- **Every POST** must send the header `x-callout-relay-client` (any value); missing → `403 {"error": …}`.
- **CORS allow-list**: requests with no `Origin` (curl/Node), `Origin: null` (file://), localhost/127.0.0.1/[::1], `file://`, `chrome-extension://`, `streamdeck://`. Anything else → `403 forbidden origin`.
- Methods: `GET`, `POST`, `OPTIONS`.

## Endpoints

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/status` | Full status object (see below) |
| GET | `/link` | `{ "viewerUrl": "…"\|null }` |
| GET | `/events` | **SSE** stream of `{type:"status", status}`; sends current status immediately, keep-alive every 15 s |
| POST | `/start` | Starts the session → status |
| POST | `/stop` | Stops the session → status |
| POST | `/config` | JSON body **patch** (max 256 KB) merged into config → patched status |
| POST | `/link/rotate` | Rotates the viewer link → `{viewerUrl}` |
| * | anything else | `404 {"error":"not found"}`; handler errors → `500` |

## Status object (abridged)

```json
{
  "companion":  { "version": "0.5.2" },
  "session":    { "state": "idle|starting|live|stopping|error", "error": null, "startedAt": null },
  "relay": {
    "mode": "embedded|remote",
    "url": "…",
    "viewerUrl": null, "localViewerUrl": null, "remoteViewerUrl": null,
    "uplinkState": "off|connecting|connected|disconnected|error",
    "uplinkRttMs": null, "viewers": null, "remoteViewers": null
  },
  "devices":    [ { "id": "default-mic", "label": "Default microphone", "kind": "mic" } ],
  "config":     { "…full AppConfig…": null },
  "usage":      { "deepgram": {"sttMinutes":0,"estCostUsd":0},
                  "local": {"sttMinutes":0},
                  "gemini": {"count":0,"cacheHits":0,"tokensIn":0,"tokensOut":0,"estCostUsd":0} },
  "update":     { "state": "idle|checking|available|downloading|ready|current|error|unsupported" },
  "localModels": [ { "id": "local-…", "downloaded": true, "sizeMb": 44 } ],
  "hardware":   { "threads": 0, "ramGb": 0 }
}
```

`config` accepts the same fields as `config.json` ([[Configuration Reference]]) — e.g. `{"stt":"deepgram-nova-3","translationEnabled":true}`. Deepgram/Gemini-key validation behaves as in the UI (async; check `/status` after).

## Examples

```powershell
# start a session
curl.exe -X POST http://127.0.0.1:47477/start -H "x-callout-relay-client: my-script"

# current status + viewer link
curl.exe http://127.0.0.1:47477/status -H "x-callout-relay-client: my-script"
curl.exe http://127.0.0.1:47477/link   -H "x-callout-relay-client: my-script"

# switch model + enable translation
curl.exe -X POST http://127.0.0.1:47477/config -H "x-callout-relay-client: my-script" ^
  -H "Content-Type: application/json" -d "{\"stt\":\"local-parakeet-tdt-0.6b-v3\",\"translationEnabled\":true}"

# rotate the viewer link
curl.exe -X POST http://127.0.0.1:47477/link/rotate -H "x-callout-relay-client: my-script"
```

A zero-dependency client (`ControlClient`) ships in `packages/companion` with `status() / link() / start() / stop() / patchConfig() / rotateLink()` and an auto-reconnecting `onStatus(cb)` SSE subscription (3 s retry) — reuse it instead of raw fetch in Node/browser tooling.
