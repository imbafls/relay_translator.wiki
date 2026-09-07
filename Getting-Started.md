# Getting Started

The first run of the desktop app walks you through a three-step wizard: how Relay hears you, whether to translate, and where captions go. The wizard stays until a valid Deepgram key is saved (or a local model is picked and downloaded) — you can re-run it any time from `SETTINGS → RUN SETUP AGAIN` or the tray menu.

## Step 1 — Speech (required)

Choose **Cloud · Deepgram** or **Local · this PC**:

- **Cloud**: paste a Deepgram key. It is validated as you paste (a test request is made) and shows `VALID · $X.XX CREDIT`, or `KEY REJECTED` / `COULD NOT REACH DEEPGRAM` in amber. `CONTINUE →` stays disabled until the key is accepted. Nova-3 costs about **$0.0043 per minute** of audio after the free credit.
- **Local**: pick a model from the list (filtered by a `LIGHT / MEDIUM / HEAVY` tier suggested from your CPU/RAM) and hit `DOWNLOAD <size>`. CONTINUE unlocks once the picked model is fully on disk. Local models run on your CPU through sherpa-onnx, cost nothing, and never send audio anywhere. See [[Speech Models]].

## Step 2 — Translation (optional)

Paste a **Gemini API key** to get a second subtitle column in your target language, or `SKIP · ENGLISH ONLY` to caption without translation. Translation can be enabled later; `03 TRANSLATE` greys out with "Needs a Gemini key" until a key exists.

Flash-Lite's free tier covers a typical evening of callouts. Details: [[Translation]].

## Step 3 — Source and output

- **`AUDIO SOURCE`**: `Default microphone` or `System audio (game + comms)` — system audio uses Windows loopback capture, no stereo-mix fiddling. See [[Audio Sources]].
- **`SECOND SOURCE · OPTIONAL`**: e.g. mic **and** system audio, so your own voice and everyone else's are both captioned. With two or more sources every caption carries a tag: a mic is `YOU` and system audio is `CHAT`. A third source can be added on the console and is tagged `CH3`. Rename the tags and pick their colours under `SETTINGS → SPEAKER NAMES` (up to twelve characters each).
- **`SHOW CAPTIONS ON`**: Phone, OBS, or Both. OBS reads a local link and never needs a relay; phone links need one to leave your network.

Hit **OPEN CONSOLE**.

## Your first session

1. On the console, check the signal chain strip along the bottom — `01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT` — everything is adjustable here (see [[Desktop App Guide]]). The `+` rows under the first source picker add a second and a third capture.
2. Hit **START SESSION** (footer). The badge at the top right changes to `ON AIR` and the session clock starts.
3. **COPY** the link in the footer (`LINK` row) and send it to whoever is reading — they open it on their phone ([[Outputs and Viewers]]). The link is masked on screen; COPY still copies the real one.
4. Speak. Lines appear on the stage; the reader sees the same captions.
5. **STOP** to end. Closing the window only hides it to the tray — capture keeps running mid-game.

## Link modes

- `New each session` (the default) — a fresh viewer link is minted at every session start; rotate any time with **NEW**.
- `Fixed` — the link is stable across sessions (tokens persist on disk), which is what an OBS browser source needs. Rotate only when you want to kick everyone off.

Set it under `SETTINGS → VIEWER LINK`.

## One device at a time, on your own network

The relay the app runs serves **one viewer at a time**. A second device opening the same link disconnects the first, which then reads `THIS LINK HAS ENDED`. An OBS browser source counts as that one viewer, so a phone and an overlay fight each other on a local link. `04 OUTPUT` says so while the link is local: `THIS NETWORK ONLY` and `ONE DEVICE AT A TIME`.

Claiming an address (below) lifts the limit — the hosted relay broadcasts to as many viewers as you like.

## Watching from anywhere, not just the LAN

By default phone links only work on your own network. A phone on mobile data cannot open them. That is how a fresh install behaves, not a fault.

> `SETTINGS` → **WHO CAN OPEN IT** → **GET AN ADDRESS THAT WORKS ANYWHERE →**

One press. It claims a private room on the hosted relay and stores the address and token itself, the status beside `WHO CAN OPEN IT` changes from `THIS NETWORK ONLY` to `ANYONE WITH THE LINK`, and the button disappears — claiming a second room would orphan a link you may already have sent. Nothing to type, no account.

That relay does no transcription and no translation and holds no keys; it passes finished captions on to whoever holds the link. See [[Sharing The Link]] and [[Hosted Relay]].

To point the app at a relay you run yourself instead, use `SETTINGS → ADVANCED` (`RELAY URL`, `PUBLISH TOKEN`, `PUBLIC BASE URL`, `LOCAL PORT`). ADVANCED ships shut, and none of it is needed to run Relay. Full guide: [[Relay Server]].
