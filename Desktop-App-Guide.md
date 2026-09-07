# Desktop App Guide

The window is a **caption console**: the live transcript is the whole stage, and every control sits in one signal-chain strip underneath it (`01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT`). Window is 980×800 (min width 720).

## Top bar

| Element | Behaviour |
| --- | --- |
| Wordmark `RELAY` | left |
| Session clock | `HH:MM:SS`, centered; dim when idle, ticking while live |
| Status pill | `STANDBY` (dim) / `ON AIR` (amber, pulsing dot) / `STARTING` / `STOPPING` / `ERROR`; reads `SETUP` with a `1 SPEECH · 2 TRANSLATION · 3 READY` stepper during onboarding |

## Stage

Two columns — `<SOURCE LANG> · SOURCE` and `<TARGET LANG> · TRANSLATION` — lines bottom-aligned, newest last. Older lines fade; the newest interim line shows an amber timestamp and a blinking amber cursor.

- **Timestamps**: mono `MM:SS` gutter on the source column.
- **Speaker tags** appear on every row once more than one source is active: `YOU` / `CHAT` by default, `CH3` for a third, or whatever you named the slot. See [[Audio Sources]].
- **Latency**: per-line `X.Xs`, plus an `avg X.Xs` in the column head over the last 12 final lines. The translation column carries the translate figure; the source column shows its STT average only when translation is off.
- The last 12 final lines are kept on screen. Open interim rows do not count against that.
- **Idle state**: ghost waveform, "Nothing on air", and a one-line chain summary (`sources → stt → translation → output`). A failed start shows "Could not start" plus the reason in place of the summary.
- Translation off: the stage collapses to one `<LANG> · CAPTIONS` column at larger size and the 03 block is hatched.

## Signal-chain strip

Four blocks. While live every select in the strip is disabled, and each block shows live readouts instead of its controls. Source, model and language changes **apply live**: the session restarts but the viewer link survives.

### 01 SOURCE

- Primary select: `Default microphone` or `System audio (game + comms)`, or any specific input device. `RESCAN` re-enumerates devices.
- A `+` row adds a **second source**, and filling it reveals a third. Three is the cap. See [[Audio Sources]].
- Meta shows `MIC` or `SYSTEM` with one source, and the speaker tags joined with `+` once there is more than one (`YOU + CHAT`), with ` LOST` appended to a slot whose device has gone.
- While live the meta and `RESCAN` are hidden and the block becomes a 12-segment input **level meter**.

### 02 TRANSCRIBE

- Model select with two groups: `CLOUD · DEEPGRAM` and `LOCAL · THIS PC`. Catalogue: [[Speech Models]].
- Meta line for a cloud model shows language + tag (`FASTEST`, `MULTILINGUAL`, `WIDE LANGUAGE`) and key state: `KEY NEEDED` / `CHECKING…` / `KEY OK` / `KEY INVALID` / `KEY ?` (checked but could not reach Deepgram).
- Local models show their tag (`STREAMING · EN`, `BEST · EN +24`, …), `ON THIS PC`, and one of `READY` / `NOT DOWNLOADED` (amber) / `DOWNLOADING n%` / `DOWNLOAD FAILED`, with a `DOWNLOAD <n> MB`, `CANCEL` or `MODELS` action beside it.
- While live: `X.X MIN` transcribed and estimated cost (`LOCAL · $0.000` for local models).
- **Switching to cloud mid-session**: `BACK TO CLOUD` stays clickable while live and restarts the session on Deepgram. With no Deepgram key it reads `CLOUD NEEDS A KEY` and opens `SETTINGS` on the key field.

### 03 TRANSLATE

- `ON` / `OFF` toggle (starts **off** — a fresh install captions what it hears and nothing else).
- Language pair (source → target) and translation-model select ([[Translation]]).
- With no Gemini key: value "Needs a Gemini key" with an underlined `ADD KEY` link and meta `FREE TIER`; with a key but the toggle off, meta `BYPASSED · $0.000`.
- While live: `N LINES · N CACHED · $0.XXX`.

### 04 OUTPUT

- `Phone / OBS / Both` segment. OBS is served entirely from this PC and never needs a relay; phone links need a relay to leave your LAN.
- Meta states:
  - `LOCAL · NO RELAY NEEDED` (OBS output, idle) / `LOCAL` (OBS, live).
  - `THIS NETWORK ONLY` + `ONE DEVICE AT A TIME` (amber) when no relay is set. Both facts matter: the local relay keys viewers by token, so a second device opening the link kicks the first. The panel that fixes this says the same words — `SETTINGS` → `WHO CAN OPEN IT`.
  - `RELAY OK` (idle) / `UPLINK OK` (live), followed by the round-trip in `N MS` when the relay reports one.
  - `RELAY CONNECTING…` while the uplink is dialling or reconnecting.
  - `RELAY ERROR · CHECK SETTINGS` (amber).
- While live the segment is replaced by `Phone · N watching` (local and remote viewers combined).

## Footer

- **START SESSION** (ink-filled block) becomes **STOP** when live.
- **LINK row**: a `PHONE` / `OBS` mini-segment picks which link the row shows — both destinations always exist, so both are always reachable. The URL is **masked**: the token is replaced by dots, and clicking the URL reveals it for 20 seconds. `COPY` copies the real link, `OPEN` opens it in the default browser. Shows `— appears on start` until live in `unique` link mode; always visible in `fixed` mode.
- **NEW** rotates the link and disconnects everyone reading. When somebody is watching it arms first: one press turns it into `SURE?` for five seconds, and a second press fires. With nobody watching it goes straight away.
- **Readouts**: update chip, `STT x.x min`, `TRN n` (lines translated, cache hits included), `EST $0.000` (Deepgram + Gemini estimated cost). `STT` and `TRN` are hidden while live — the 02 and 03 blocks carry those figures then — and `TRN` is hidden whenever translation is not active. The update chip installs a ready update, or opens `SETTINGS` if there is nothing to install yet.
- **LOG** and **SETTINGS** open the other two views.

## SETTINGS view

One way in: the `SETTINGS` button at the bottom right, or `Ctrl` + `,`. The subbar reads `SETTINGS` · `STORED ON THIS PC` · `✕ BACK TO STAGE`.

Two columns. The left is what a streamer changes; the right is accounts and machinery.

### Left column — `WHAT VIEWERS SEE`

- **CAPTIONS** — two toggles. `HIDE SWEARING` masks profanity in what viewers are sent; your own console keeps the words as heard. `SHOW LATENCY BADGES` puts a millisecond figure on each viewer caption. Both are **locked while live** — they travel in the publisher hello, so a running session cannot pick up a change, and the panel says so instead of pretending.
- **SPEAKER NAMES** — one row per filled source slot: the device it holds, a name box of up to 12 characters, and a colour square for the tag. Blank uses the slot default. Locked while live, for the same reason. The devices themselves are picked under `01 SOURCE`.
- **CAPTION APPEARANCE** — size, font and colours belong to the device that is watching, not to this panel, so a phone and an OBS source can differ. `OPEN CAPTION VIEW →` opens the current link with the viewer's display panel pinned (in OBS that panel is hover-only, and a browser source never hovers). Enabled once there is a link — while a session runs, or straight away on a fixed link.
- **VIEWER LINK** — `New each session` or `Fixed`. New each session kills the old link every time you start; fixed keeps one link alive, which is what an OBS browser source needs.
- **WHO CAN OPEN IT** — the status reads `THIS NETWORK ONLY`, `ANYONE WITH THE LINK`, or `ADDRESS NOT ACCEPTED` if a stored room was refused. `GET AN ADDRESS THAT WORKS ANYWHERE →` claims a room on the hosted relay in one press: the note beside it reads `ASKING FOR A ROOM...` then `READY`, the status changes, and the button disappears — claiming a second would orphan the first and quietly kill a link you may already have sent. Nothing to type, and no account. A second button links to the user guide.
- **UPDATES** — the version, a state line, `CHECK`, `RESTART & INSTALL` when one is ready, `OPEN RELEASES`, and a `CHECK AUTOMATICALLY` toggle. See [[Updates]].

### Right column — `ACCOUNTS & ENGINE`

- **DEEPGRAM API KEY** — password field with `SHOW` (which becomes `HIDE`) and `CLEAR`; validates on paste with status `NOT SET` / `CHECKING…` / `INVALID` / `COULD NOT CHECK` / `VALID · $X.XX CREDIT`. A revealed key re-hides itself after 20 seconds, and every secret field is re-hidden whenever the panel is opened.
- **GEMINI API KEY** — same behaviour.
- Shortcut buttons: `BALANCE → console.deepgram.com`, `QUOTA → aistudio.google.com`.
- **LOCAL SPEECH MODELS** — the model manager ([[Speech Models]]). Picking a row there switches the engine straight away, the same as choosing it under 02.
- **ADVANCED** — a disclosure that **ships shut**, summarised `REMOTE RELAY · PORT · UPDATE FEED`. None of it is needed to run Relay; it is for pointing the app at somebody else's relay instead of the one it carries.
  - **RELAY URL** — `ws://host:port` or `wss://host:port`. Empty = the embedded relay. Status `NOT SET` / `SET` / `CONNECTED` / `ERROR`, or `USE ws:// OR wss://` while the text is not a bare WebSocket origin.
  - **PUBLISH TOKEN** — the token for a remote relay (the environment variable the relay reads is `RELAY_PUBLISHER_TOKEN`).
  - **PUBLIC BASE URL · OPTIONAL** — viewer-link base override for tunnels; **LOCAL PORT** for the embedded relay (default 8787, accepted range 1024–65535).
  - **UPDATE FEED** — blank means the project update server.
  - `DEPLOY GUIDE →`.
- Actions: `SAVE` (Enter in any SETTINGS field saves too) and `RUN SETUP AGAIN`, which stops a live session and reopens the wizard.

A note under the left column: "Without a relay URL, phone links only reach devices on your own network. An OBS browser source never needs one."

`✕ BACK TO STAGE` in the subbar (or `Esc`) returns to the stage.

## LOG view

`SESSION LOG` with a running line count. Timestamped events (relay connect state, capture started, config saves, update events, a device disconnecting) plus every subtitle as `▸ speaker: text [stt Xms]` and `[+Xms]` translation. Ring buffer of 400 lines. `✕ BACK TO STAGE` / `Esc` returns.

## WHAT'S NEW

After the app updates itself, a panel opens once listing what changed in every release between the version you were on and the one you are now running, each line tagged by kind, with `GOT IT` to dismiss it. A fresh install gets nothing — there is no "what's new" for someone who has never run it — so the version is recorded silently and the panel waits for a real update.

## Tray & window behaviour

- **Closing the window hides to tray** — capture keeps running mid-game. Quit from the tray menu.
- Tray menu: `Show Callout Relay`, `Start session`, `Stop session`, `Rotate viewer link` (which opens the new link in the default browser), `Run setup again`, a dynamic update item, `Quit`.
- The tray icon switches to a **live** variant while a session is running; the tooltip shows the session state.
- **Single instance**: launching a second copy reveals the existing window.
- A **power-save blocker** keeps the PC awake while a session is live.

## Keyboard

| Key | Action |
| --- | --- |
| `Ctrl` + `,` | Open SETTINGS, or close it back to the stage. Ignored during setup |
| `Esc` | Back to stage (from SETTINGS, LOG, and re-entered setup) |
| `Enter` | Save, when focused in any SETTINGS input |

## Visual language

The UI is a "broadcast caption encoder" design: warm black surfaces, square corners, one amber accent used only for live/attention states (`ON AIR`, warnings like `THIS NETWORK ONLY` / `NOT SET` / `KEY NEEDED`, download progress, latest-row speaker tag). No green/red anywhere — STOP is ink-outlined. The full spec lives in the repo's `DESIGN.md`.
