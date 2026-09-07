# Troubleshooting

## Friend can't open the link

Look at `04 OUTPUT` first.

- **`THIS NETWORK ONLY`** — the link only works on your own wifi, and that is the whole problem. Go to `SETTINGS` → `WHO CAN OPEN IT` and press `GET AN ADDRESS THAT WORKS ANYWHERE`. One press: the app claims a room on the hosted relay and stores the address and token itself. The status line changes to `ANYONE WITH THE LINK`. Nothing needs typing, and nobody needs to know what a publish token is.
- **`RELAY OK` / `UPLINK OK`** — the address is working, so make sure they have the current link. Press `COPY` again and resend; `NEW` and `New each session` both kill the previous one.
- **Same wifi and it still fails** — Windows Firewall is most likely blocking the app. Check for an inbound rule for Node/Electron on **port 8787** (the embedded relay).

Running your own relay instead is the `ADVANCED` path in `SETTINGS`; tunnelling the local one (`publicBaseUrl` for ngrok/cloudflared) still works. See [[Relay Server]].

## Two people cannot watch at once

On your own network the app serves **one viewer per link**. A second device opening the same link disconnects the first, which then reads `SOMEONE ELSE IS READING` — "Only one device at a time can read a link on this network. TRY AGAIN takes it back - and disconnects them." So two readers take it from each other in turn.

This is a limit of the local relay only. Claiming an address under `SETTINGS` → `WHO CAN OPEN IT` removes it: after that any number of people can read along at once. `04 OUTPUT` warns about it in advance, next to `THIS NETWORK ONLY`, as `ONE DEVICE AT A TIME`.

## A device is unplugged mid-session

The `LOG` names it — "<device> disconnected - that source has stopped captioning. Stop and start to pick another." — and its tag in `01 SOURCE` is struck through, so a lost source is visible rather than silently dead. The other sources carry on. Stop and start to pick a replacement.

If it was the **last** remaining source, the session stops on its own and the state goes to `error`.

## No system audio option / system audio silent

- Loopback capture needs the **Electron app running on Windows**; the capture prompt is auto-approved.
- Loopback follows the **default output device** — route the voice chat (or game) there, or to the device you also game on, if you want it captioned. Press `RESCAN` in `01 SOURCE` after changing it.
- Using Elgato Wave Link? See the routing notes on [[Audio Sources]] — picking the wrong mix makes two channels transcribe the same voice.

## Local model won't start

- `02 TRANSCRIBE` says **`NOT DOWNLOADED`** until every file is on disk; a failed download shows `DOWNLOAD FAILED` — retry from `SETTINGS` → `LOCAL SPEECH MODELS`.
- A model that can't load on your PC shows "could not be loaded on this PC" (each model is probe-loaded in a child process first, so a bad native model can't crash the app).
- The **standalone relay server exe has no local engine** — local models only work in the desktop app.

**Archive-model downloads** (the ones fetched as one `tar.bz2` rather than as loose files) were once reported failing in-app with `Error in bzip2: crc32 do not match`. That is tracked as B6 in `docs/OPEN-WORK.md` and **could not be reproduced**: on 2026-09-07, on the runtime the app ships, two archive models installed and unpacked cleanly and one then passed the engine probe. If it does recur the error message now names which half failed — the download or the decode — instead of always blaming the transport. Per-file models ([[Speech Models]]) do not go near that path.

## `replaced by another session`

A second publisher took over — usually a **second app instance** or another device using your publish token. Only one publisher connection is allowed. Close the other one and start again. The uplink reports the same thing against a remote relay as `replaced by another machine`.

## Kicked viewers

- Someone opened the **same link on another device** — on the local relay only, where one token means one viewer. They see `SOMEONE ELSE IS READING`, and `TRY AGAIN` takes it back.
- Or the link was **rotated** (`NEW`, `New each session`, or the relay's admin rotate). They see `THIS LINK HAS ENDED` and trying again cannot help — send them the fresh link.

The two are drawn apart on purpose, because the action differs.

## Captions appear but no translation

- Translation starts **off** — flip `03 TRANSLATE` on.
- No Gemini key → 03 shows "Needs a Gemini key" (`ADD KEY`).
- Gemini errors are logged once per session, then subtitles simply stay source-only. Check the `LOG` view.

## Server "works" but shows canned callout lines

The relay **falls back to mock STT when no Deepgram key is present** (and to a mock translator without a Gemini key). Check the `.env` beside the server exe, or the environment the relay was started in. `RELAY_MOCK_STT=1` turns the mock on deliberately. See [[Relay Server]].

## Relay error / phone link limited to this network

- `04 OUTPUT` shows `RELAY ERROR · CHECK SETTINGS` — the remote relay URL or publish token is wrong, or the relay is down. Check `https://your-relay/health`. If the address was claimed rather than typed, `SETTINGS` → `WHO CAN OPEN IT` reads `ADDRESS NOT ACCEPTED` and offers the claim button again: a room nobody ever used can be removed at the far end, and the config still carries the address either way.
- `THIS NETWORK ONLY` and `ONE DEVICE AT A TIME` mean no relay address is set. OBS works — a browser source never needs one — and phone links reach one device on your own network.

## Update problems

- **"no release feed found"** — the app got a 404 from the feed. If `SETTINGS` → `ADVANCED` → `UPDATE FEED` is set, check that URL serves `latest.yml`; if it is blank, open the releases page from `OPEN RELEASES`.
- **Feed refused** — a feed that is not `https:` (or `http:` on loopback) is refused before it is used, and the app stays on the release feed and logs it. See [[Updates]].
- **Portable exe** — cannot self-update by design; download the new one.
- Staged updates install on the next restart; `RESTART & INSTALL` in `SETTINGS` → `UPDATES` stops a live session first, on purpose.

## Wrong model after an update

If the config names a model that no longer exists, the app logs it and falls back to Nova-3 — re-pick your model under `02 TRANSCRIBE`.

## Debugging deeper

Per-line latency, relay events and errors are all in the `LOG` view (`ELECTRON_ENABLE_LOGGING=1` also puts main-process output on stderr; worker errors only appear there). For scripts, mock relays and CDP debugging see [[Testing and Debugging]].
