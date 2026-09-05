# Testing and Debugging

## Tests (no API keys needed)

```powershell
pnpm smoke
```

Full relay e2e with **mock STT + mock Gemini**: health, viewer page, token auth, publisher kick, hello/sync, subtitle flow (with and without translation), 2-channel YOU/CHAT tags, and viewer-token rotation. Exits non-zero on failure.

## Real-pipeline scripts

```powershell
# WAV -> real Deepgram streaming -> real Gemini (needs keys in repo .env)
node packages/relay/scripts/real-pipeline.mjs <wav>

# local model through the real worker (--stereo fakes a second source, 1.5 s offset)
node packages/relay/scripts/local-stt-test.mjs local-parakeet-tdt-0.6b-v3 <16k-mono.wav> --stereo
```

Other scripts in `packages/relay/scripts/`:

| Script | What |
| --- | --- |
| `internet-e2e.mjs` | WAV through a public/VPS relay with real APIs; prints per-line latency. Env: `RELAY_HOST`, `RELAY_PUBLISHER_TOKEN`, `RELAY_VIEWER_TOKEN` |
| `uplink-e2e.mjs` | Production path: desktop app's embedded relay → uplink → remote viewer. Reads tokens from `%APPDATA%\callout-relay\*.json` (or `RELAY_URL`/`RELAY_VIEWER_TOKEN`) |
| `live-mic-test.mjs` | Passive viewer collecting subtitles/latency for N seconds. Env: `RELAY_HOST`, `RELAY_VIEWER_TOKEN` |
| `model-compare.mjs` | Benchmarks Gemini models for latency/tokens (`GEMINI_API_KEY=… node model-compare.mjs [models…]`) |

## Dev helpers (repo `scripts/`)

| Script | What |
| --- | --- |
| `mock-relay.mjs` | Runs the built relay CLI with mock STT + mock Gemini, throwaway data dir, port 8790 |
| `diag-renderer.mjs` | Launches the packaged app with a CDP debug port (9333), captures renderer console, presses start via the control API, prints UI log/errors |
| `memory-soak.mjs` | 3 start/stop cycles against the control API while tracking the Electron process tree's working set |
| `check-renderer-ids.mjs` | Static check: every element id referenced by renderer scripts exists in its HTML (desktop, viewer, Stream Deck PI). Runs in CI |
| `make-icons.ps1` | Regenerates Stream Deck + tray icons (GDI+) |
| `vps.mjs` | SSH/SFTP wrapper to the VPS — see [[Releasing]] |

## Verifying UI work in the packaged app

**The browser harness lies about window size** — a plain-browser tab is not the real 964×761 Electron window. Verify against the packaged app over the Chrome DevTools Protocol:

```powershell
pnpm dist:app
"apps\standalone\release\win-unpacked\Callout Relay.exe" --remote-debugging-port=9333
# GET http://127.0.0.1:9333/json/list -> webSocketDebuggerUrl -> Runtime.evaluate
```

Gotchas that cost real time:

- Handlers fire on hidden elements — `document.getElementById('keysSetup').click()` opens setup without navigating.
- **Only one instance runs**: a second launch exits immediately and the debug port won't answer. Kill the running app first.
- **Driving the app writes the real config** (`%APPDATA%\callout-relay\config.json`). Read it back afterwards and restore.
- `ELECTRON_ENABLE_LOGGING=1` puts main-process output on stderr; the local-STT worker's errors appear **only there**, never in the UI.

## Renderer layout traps

- `.ob-actions` uses `margin-top:auto`, so panes always fill — trimming copy above a list buys nothing.
- A flex child that shrinks below its content **overflows and paints over** siblings instead of clipping — use a fixed height for a scrolling list in a short pane.

## Mock modes

`RELAY_MOCK_STT=1` (canned callout lines every ~2 s of audio) and `RELAY_MOCK_GEMINI=1` (mock translator) let the whole pipeline run keyless — that's what `pnpm smoke` and `pnpm mock-relay` use. Remember the standalone server **also silently mocks when its API keys are missing** ([[Troubleshooting]]).
