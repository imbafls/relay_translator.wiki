# Getting Started

The first run of the desktop app walks you through a three-step wizard: how Relay hears you, whether to translate, and where captions go. The wizard stays until a valid Deepgram key is saved (or a local model is picked and downloaded) — you can re-run it any time from `KEYS → RUN SETUP AGAIN` or the tray menu.

## Step 1 — Speech (required)

Choose **Cloud · Deepgram** or **Local · this PC**:

- **Cloud**: paste a Deepgram key. It is validated as you paste (a test request is made) and shows `VALID · $X CREDIT` or an amber error. Nova-3 costs about **$0.0043 per minute** of audio after the free credit.
- **Local**: pick a model from the list (filtered by a `LIGHT / MEDIUM / HEAVY` tier suggested from your CPU/RAM) and hit `DOWNLOAD <size>`. CONTINUE unlocks once the picked model is fully on disk. Local models run on your CPU through sherpa-onnx, cost nothing, and never send audio anywhere. See [[Speech Models]].

## Step 2 — Translation (optional)

Paste a **Gemini API key** to get a second subtitle column in your target language, or `SKIP · ENGLISH ONLY` to caption without translation (translation can be enabled later; 03 TRANSLATE greys out with "Needs a Gemini key" until a key exists).

Flash-Lite's free tier covers a typical evening of callouts. Details: [[Translation]].

## Step 3 — Source and output

- **Audio source**: `Default microphone` or `System audio (game + comms)` — system audio uses Windows loopback capture, no stereo-mix fiddling. See [[Audio Sources]].
- **Second source (optional)**: `+` adds a second capture, e.g. mic **and** system audio. Every line is then tagged `YOU` / `CHAT` (two mics become `A` / `B`).
- **Show captions on**: Phone, OBS, or Both. OBS reads a local link and never needs a relay; phone links need one to leave your LAN.

Hit **OPEN CONSOLE**.

## Your first session

1. On the console, check the signal chain strip along the bottom — `01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT` — everything is adjustable here (see [[Desktop App Guide]]).
2. Hit **START SESSION** (footer). The status dot turns amber **ON AIR** and the session clock starts.
3. **COPY** the link in the footer (`LINK` row) and send it to your friend — they open it on their phone ([[Outputs and Viewers]]).
4. Speak. Lines appear on the stage; the friend sees the same captions.
5. **STOP** to end. Closing the window only hides it to the tray — capture keeps running mid-game.

## Link modes

- `unique` (default) — a fresh viewer link is minted at every session start; rotate any time with **NEW**.
- `fixed` — the link is stable across sessions (tokens persist on disk); rotate only when you want to kick everyone off.

Set it under `KEYS → LINK MODE`.

## Remote play (internet, not LAN)

By default phone links only work on your local network. To let a friend on the internet watch, set `KEYS → RELAY URL` to a hosted relay (e.g. `wss://relay.supr.systems`) and paste the matching publish token. The phone link's `https://` base derives from the relay URL. Full guide: [[Relay Server]].

## Stream Deck

If you use a Stream Deck, drop **Callout Relay → Toggle Relay** on a key and control start/stop/rotate without alt-tabbing: [[Stream Deck Plugin]].
