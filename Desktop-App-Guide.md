# Desktop App Guide

The window is a **caption console**: the live transcript is the whole stage, and every control sits in one signal-chain strip underneath it (`01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT`). Window is 980×800 (min width 720).

## Top bar

| Element | Behaviour |
| --- | --- |
| Wordmark `RELAY` | left |
| Session clock | `HH:MM:SS`, centered; dim when idle, ticking while live |
| Status pill | `○ STANDBY` (dim) / `● ON AIR` (amber, pulsing dot) / `STARTING` / `STOPPING` / `ERROR`; reads `SETUP` with a `1 SPEECH · 2 TRANSLATION · 3 READY` stepper during onboarding |

## Stage

Two columns — `<SOURCE LANG> · SOURCE` and `<TARGET LANG> · TRANSLATION` — lines bottom-aligned, newest last. Older lines fade; the newest interim line shows an amber timestamp and a blinking amber cursor.

- **Timestamps**: mono `MM:SS` gutter on the source column.
- **Speaker tags** (`YOU` / `CHAT`, or `A` / `B` for two mics) appear on every row when two sources are active. See [[Audio Sources]].
- **Latency**: per-line `X.Xs` in the translation column plus an `avg X.Xs` header over the last 12 final lines.
- The last 12 final lines are kept on screen.
- **Idle state**: ghost waveform, "Nothing on air", and a one-line chain summary (`sources → stt → translation → output`). A failed start shows "Could not start" plus the reason here.
- Translation off: the stage collapses to one `ENGLISH · CAPTIONS` column at larger size and the 03 block is hatched.

## Signal-chain strip

Four blocks. While live, the strip goes read-only (dim) except OUTPUT, and each block shows live readouts. All source/model/language changes **apply live**: the session restarts but the viewer link survives.

### 01 SOURCE

- Primary select: `Default microphone` or `System audio (game + comms)`, or any specific input device. `RESCAN` re-enumerates devices.
- The `+` row adds a **second source** (see [[Audio Sources]]). Meta shows `MIC`/`SYSTEM` or `MIC + SYSTEM`.
- While live the block becomes a 12-segment input **level meter**.

### 02 TRANSCRIBE

- Model select with two groups: `CLOUD · DEEPGRAM` and `LOCAL · THIS PC`. Catalogue: [[Speech Models]].
- Meta line shows language + tag (`FASTEST`, `STREAMING · EN`, …) and key state: `KEY NEEDED` / `CHECKING…` / `KEY OK` / `KEY INVALID`; local models show `READY`, `NOT DOWNLOADED` (amber, with a `DOWNLOAD <n> MB` action), or `DOWNLOADING n%` / `CANCEL`.
- While live: `X.X MIN` transcribed and estimated cost (`LOCAL · $0.000` for local models).
- **Switching to cloud mid-session**: `BACK TO CLOUD` stays clickable while live and restarts the session on Deepgram.

### 03 TRANSLATE

- ON/OFF toggle (starts **off** — a fresh install captions what it hears and nothing else).
- Language pair (source → target) and translation-model select ([[Translation]]).
- With no Gemini key: value "Needs a Gemini key" with an underlined `ADD KEY` link; meta `BYPASSED · $0.000` when toggled off.
- While live: `N LINES · N CACHED · $0.XXX`.

### 04 OUTPUT

- `Phone / OBS / Both` segment. OBS is served entirely from this PC and never needs a relay; phone links need a relay to leave your LAN.
- `BADGES` toggle: latency badges on viewer captions.
- Meta states: `LOCAL · NO RELAY NEEDED` (OBS), `LAN ONLY` / `RELAY NOT SET · LAN ONLY` (amber warning), `RELAY CONNECTING…`, `UPLINK OK · N MS`, `RELAY ERROR · CHECK KEYS`.
- While live the segment shows `Phone · N watching`.

## Footer

- **START SESSION** (ink-filled block) becomes outlined **■ STOP** when live.
- **LINK row**: the viewer URL (mono) with `COPY` / `OPEN` (default browser) / `NEW` (rotates the link — old links die immediately). Shows `— appears on start` until live in `unique` mode; always visible in `fixed` mode. With output = Both, a `PHONE`/`OBS` mini-segment picks which link the row shows.
- **Readouts**: update chip, `STT x.x min`, `TRN n` (lines translated), `EST $0.000` (Deepgram + Gemini estimated cost).
- **LOG** and **KEYS** open the other two views.

## KEYS view (keys & relay settings)

Left column:

- **DEEPGRAM API KEY** — password field with `SHOW`/`HIDE` and `CLEAR`; validates on paste with status `NOT SET / CHECKING… / INVALID / COULD NOT CHECK / VALID · $X.XX CREDIT`.
- **GEMINI API KEY** — same behaviour.
- **LOCAL SPEECH MODELS** — the model manager ([[Speech Models]]). Picking a row there is the same as choosing it under 02.
- **UPDATES** panel — see [[Updates]].
- Footer shortcuts: `BALANCE →` console.deepgram.com, `QUOTA →` aistudio.google.com.

Right column:

- **RELAY URL** — `ws://host:port` or `wss://host:port` (validated; inline `USE ws:// OR wss://` hint). Empty = the embedded relay. Status `NOT SET / SET / CONNECTED / ERROR`.
- **PUBLISH TOKEN** — the token for a remote relay.
- **PUBLIC BASE URL · OPTIONAL** — viewer-link base override for tunnels (ngrok/cloudflared); **LOCAL PORT** for the embedded relay (default 8787).
- **LINK MODE** — `New each session` (unique) / `Fixed`.
- Note: "Without a relay, phone links only work on your local network. OBS output never needs one."
- Actions: `SAVE` (Enter in any field saves too), `RUN SETUP AGAIN` (stops a live session and reopens the wizard), `DEPLOY GUIDE →`.

`✕ BACK TO STAGE` in the header (or `Esc`) returns to the stage.

## LOG view

`SESSION LOG` with a running line count. Timestamped events (relay connect state, capture started, config saves, update events) plus every subtitle as `speaker: text [stt Xms]` and `[+Xms]` translation. Ring buffer of 400 lines. `✕ BACK TO STAGE` / `Esc` returns.

## Tray & window behaviour

- **Closing the window hides to tray** — capture keeps running mid-game. Quit from the tray menu.
- Tray menu: `Show Callout Relay`, `Start session`, `Stop session`, `Rotate viewer link` (opens the new link in the browser), `Run setup again`, a dynamic update item, `Quit`.
- The tray icon switches to a **live** variant while a session is running; tooltip shows the session state.
- **Single instance**: launching a second copy just reveals the existing window.
- A **power-save blocker** keeps the PC awake while a session is live.

## Keyboard

| Key | Action |
| --- | --- |
| `Esc` | Back to stage (from KEYS, LOG, and re-entered setup) |
| `Enter` | Save, when focused in any KEYS input |

## Visual language

The UI is a "broadcast caption encoder" design: warm black surfaces, square corners, one amber accent used only for live/attention states (`ON AIR`, warnings like `NOT SET` / `LAN ONLY` / `KEY NEEDED`, download progress, latest-row speaker tag). No green/red anywhere — STOP is ink-outlined. The full spec lives in the repo's `DESIGN.md`.
