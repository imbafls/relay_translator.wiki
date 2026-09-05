# Stream Deck Plugin

The Stream Deck plugin (action **Callout Relay → Toggle Relay**) starts/stops the session and mirrors the app state on a key — it goes green **LIVE** whenever a session is running, regardless of whether it was started from the app, the tray, or the key itself.

## Install

1. Build it (or grab `com.callout-relay.sdPlugin` from a release):
   ```powershell
   pnpm build:sd
   ```
2. Copy `apps/streamdeck/com.callout-relay.sdPlugin/` into `%appdata%\Elgato\StreamDeck\Plugins\`
3. Restart Stream Deck.
4. Drop **Callout Relay → Toggle Relay** on a key.

Requires Stream Deck **≥ 6.4** on Windows ≥ 10. The **desktop app must be running** (it lives in the tray anyway) — the plugin talks to its local control API on `127.0.0.1:47477`, loopback-only. If the app isn't reachable the property inspector shows "RELAY APP NOT REACHABLE - START THE DESKTOP APP" and the key flashes red on a failed press.

## The key

| State | Title | Image |
| --- | --- | --- |
| Session live | `LIVE` | key-on (green) |
| Idle | `RELAY` | key-off |

Pressing the key **toggles** the session. State stays in sync via the control API's SSE stream (with a 10 s poll fallback), so external starts/stops are reflected too.

## Property inspector

Selecting the key opens an inspector mirroring the app's signal chain:

- **Header**: status dot (`ON AIR` / `STARTING` / `ERROR` / `STANDBY` / `OFFLINE`) + hint `KEY = START` / `KEY = STOP`.
- **LINK** row: the viewer URL, `COPY`, and `NEW` (rotates the link) — copy or rotate right from the PI. Shown while live or in fixed link mode.
- **01 SOURCE**: audio device select from the live device list.
- **02 TRANSCRIBE**: Deepgram Nova-3 / Nova-3 Multi / Nova-2, plus local models — but only ones already downloaded.
- **03 TRANSLATE**: ON/OFF toggle (disabled without a Gemini key — tooltip sends you to the app's KEYS view) + language pair (12 languages).
- **04 MODEL**: Gemini Flash-Lite / Flash / 2.5 Flash.
- Footer hint: "SYSTEM AUDIO relays game + comms instead of mic".

Every change PATCHes the app's config immediately — no save button. Updates stream back over SSE.

## Under the hood

The plugin is a plain `@elgato/streamdeck` plugin whose single action calls the [[Control API]]: `GET /status` (SSE `/events` for live updates), `POST /start`, `POST /stop`, `POST /config`, `POST /link/rotate`. Build output is esbuild-bundled to `com.callout-relay.sdPlugin/bin/plugin.js`.
