# Testing and Debugging

## The gate

Six commands, in this order. They are what CI runs and what a release has to pass.

```powershell
pnpm -r build                      # first on a clean checkout: shared emits the
                                   # .d.ts everything else typechecks against
pnpm -r typecheck
pnpm typecheck:test                # tests live outside each package's rootDir,
                                   # so `pnpm -r typecheck` does not see them
pnpm test
node scripts/check-renderer-ids.mjs
pnpm smoke
```

CI adds a second job that builds and tests the relay on Linux, because that is where it ships and every other check runs on Windows.

After any deploy of the hosted relay, two more — they exercise the Durable Object runtime, which no unit test reaches:

```powershell
node apps/hosted-relay/scripts/verify-deploy.cjs    https://textrelay.cc
node apps/hosted-relay/scripts/verify-isolation.cjs https://textrelay.cc
```

## Smoke (no API keys needed)

```powershell
pnpm smoke
```

Full relay e2e with **mock STT + mock Gemini**, against a real `startRelay` on an ephemeral port: health, the viewer page (including that it serves any path, since the token is enforced at the WS upgrade), publisher token auth, the single-connection viewer kick, publisher hello and `ready` at 16 kHz, language sync, the subtitle pipeline with and without translation, two channels tagged `YOU` and `CHAT` with unique ids and channels on the partials, and viewer-token rotation plus admin-endpoint auth. Exits non-zero on failure. Needs `packages/relay/dist`, so build first.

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
| `internet-e2e.mjs` | WAV through a relay with real Deepgram + Gemini keys; prints per-line latency. Env: `RELAY_HOST` (default `127.0.0.1:8787`), `RELAY_PUBLISHER_TOKEN`, `RELAY_VIEWER_TOKEN`. It publishes audio, so it needs a relay that does STT — the embedded one or your own `packages/relay` instance. The hosted relay does neither, and this builds plain `ws://` URLs, so it cannot be pointed at `textrelay.cc` |
| `uplink-e2e.mjs` | The production path: the app's embedded relay → uplink → a viewer on the remote relay. Reads `relayUrl` and `viewerToken` from `%APPDATA%\callout-relay\config.json` and the local tokens from `relay-state.json`; override with `RELAY_URL` / `RELAY_VIEWER_TOKEN`. This is the one that works against the hosted relay |
| `live-mic-test.mjs` | Passive viewer collecting subtitles and latency for N seconds. Env: `RELAY_HOST`, `RELAY_VIEWER_TOKEN` |
| `model-compare.mjs` | Benchmarks Gemini models for latency and tokens (`GEMINI_API_KEY=… node model-compare.mjs [models…]`) |
| `frame-probe.cjs` | Does a text frame that parses to something other than an object make the relay throw? Separate process on purpose: the standalone server catches exceptions, so "still alive" proves nothing — this looks for the throw in stderr |
| `leak-probe.cjs` | Do aborted installer downloads leave read streams open? Patches CJS `fs` before the relay loads, which cannot be done from inside vitest |

## Dev helpers (repo `scripts/`)

| Script | What |
| --- | --- |
| `mock-relay.mjs` | Runs the built relay CLI with mock STT + mock Gemini, throwaway data dir, port 8790. Tokens are printed on start |
| `check-renderer-ids.mjs` | Static check over two HTML/JS pairs — the desktop renderer and the phone/OBS viewer. Every id a script looks up must exist in the markup. A missing HTML file is a failure, not a skip. Runs in CI |
| `release-notes.mjs` | Prints a version's changelog entry as release notes — [[Releasing]] |
| `version-bump.mjs` | Sets the version across every workspace `package.json` |
| `make-icons.ps1` | Regenerates the tray and app icons with GDI+ |
| `vps.mjs` | **Retired.** The box it talked to was stopped on 2026-09-06 and `relay.supr.systems` now resolves to Cloudflare, so its default host points SSH at a CDN. Kept only because a doc guard test checks that every path the docs name exists |

## Verifying UI work in the packaged app

**The browser harness lies about window size** — a plain browser tab is not the real Electron window, which opens at 980 × 800 with a 720 minimum. Verify against the packaged app over the Chrome DevTools Protocol:

```powershell
pnpm dist:app
"apps\standalone\release\win-unpacked\Callout Relay.exe" --remote-debugging-port=9333
# GET http://127.0.0.1:9333/json/list -> webSocketDebuggerUrl -> Runtime.evaluate
```

Gotchas that cost real time:

- Handlers fire on hidden elements — `document.getElementById('settingsSetup').click()` opens setup without navigating there.
- **Only one instance runs**: a second launch exits immediately and the debug port will not answer. Kill the running app first.
- **Driving the app writes the real config** (`%APPDATA%\callout-relay\config.json`). Read it back afterwards and restore it.
- `ELECTRON_ENABLE_LOGGING=1` puts main-process output on stderr; the local-STT worker's errors appear **only** there, never in the UI.

## Renderer layout traps

- `.ob-actions` uses `margin-top:auto`, so panes always fill — trimming copy above a list buys nothing.
- A flex child that shrinks below its content **overflows and paints over** siblings instead of clipping — use a fixed height for a scrolling list in a short pane.

## Mock modes

`RELAY_MOCK_STT=1` (canned callout lines every ~2 s of audio) and `RELAY_MOCK_GEMINI=1` (mock translator) let the whole pipeline run keyless — that is what `pnpm smoke` and `mock-relay.mjs` use. Remember the standalone server **also silently mocks when its API keys are missing** ([[Troubleshooting]]).

## Habits worth keeping

- **A test that goes green first time, when you expected red, has probably not run.** Watch a new guard test fail against the old code before you trust it.
- **Liveness is the wrong observable for a crash** once anything catches exceptions. Look for the throw — that is why `frame-probe.cjs` reads stderr.
- Nothing here mocks the relay or the translation state machine. The relay tests stand up a real server on an ephemeral port; the renderer and viewer tests run under happy-dom against the real markup. Mocking the thing under test is what hid several of these bugs in the first place.
