# Troubleshooting

## Friend can't open the link

- **Same Wi-Fi?** Check Windows Firewall has an inbound rule for Node/Electron on **port 8787** (the embedded relay).
- **Different network** → set `KEYS → RELAY URL` to a hosted relay, or tunnel the local one (`publicBaseUrl` for ngrok/cloudflared). See [[Relay Server]].

## No system audio option / system audio silent

- Loopback capture needs the **Electron app running on Windows**; the capture prompt is auto-approved.
- Loopback follows the **default output device** — route the voice chat (or game) there, or to the device you also game on, if you want it captioned.
- Using Elgato Wave Link? See the routing notes on [[Audio Sources]] — picking the wrong mix makes both channels transcribe the same voice.

## Local model won't start

- `02 TRANSCRIBE` says **`NOT DOWNLOADED`** until every file is on disk; a failed download shows `DOWNLOAD FAILED` — retry from `KEYS → LOCAL SPEECH MODELS`.
- A model that can't load on your PC shows "could not be loaded on this PC" (each model is probe-loaded in a child process first, so a bad native model can't crash the app).
- **Archive-model downloads failing in-app** (e.g. `Error in bzip2: crc32 do not match`) are a known issue; per-file Hugging Face downloads are unaffected. Prefer a per-file model ([[Speech Models]]).
- The **standalone relay server exe has no local engine** — local models only work in the desktop app.

## `replaced by another session`

A second publisher took over — usually a **second app instance** or another device using your publish token. Only one publisher connection is allowed. Close the other one and start again.

## Kicked viewers

- Someone opened the **same link on another device** (one connection per token — the newest wins), **or**
- the link was **rotated** (`NEW` / unique link mode / admin rotate).
- Send them the fresh link. Kicked viewers see "THIS LINK HAS ENDED" with `TRY AGAIN`.

## Captions appear but no translation

- Translation starts **off** — flip 03 TRANSLATE on.
- No Gemini key → 03 shows "Needs a Gemini key" (`ADD KEY`).
- Gemini errors are logged once per session, then subtitles simply stay source-only. Check the **LOG** view.

## Server "works" but shows canned callout lines

The relay **silently falls back to mock STT when `DEEPGRAM_API_KEY` is missing** (and to a mock translator without `GEMINI_API_KEY`). Check the `.env` next to the server exe / environment of the systemd service. See [[Relay Server]].

## Relay error / phone link LAN-only

- `04 OUTPUT` shows `RELAY ERROR · CHECK KEYS` — the remote relay URL or publish token is wrong, or the server is down. Check `https://your-relay/health`.
- `LAN ONLY` amber warning means no relay URL is set: OBS works, phone links only reach LAN viewers.

## Update problems

- **"no release feed found"** — the repo is private (GitHub 404s on private release feeds). Set `updateFeedUrl` ([[Updates]]) or open the releases page manually.
- **Portable exe** — cannot self-update by design; download the new one.
- Staged updates install on the next restart; `RESTART & INSTALL` in `KEYS → UPDATES` stops a live session first, on purpose.

## Wrong model after an update

If the config names a model that no longer exists, the app logs it and falls back to Nova-3 — re-pick your model under 02.

## Debugging deeper

Per-line latency, relay events and errors are all in the **LOG** view (`ELECTRON_ENABLE_LOGGING=1` also puts main-process output on stderr; worker errors only appear there). For scripts, mock relays and CDP debugging see [[Testing and Debugging]].
