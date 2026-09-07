# Architecture

How Callout Relay works end to end. Types referenced here live in `packages/shared/src/index.ts`; the local server in `packages/relay/src/`; the hosted one in `apps/hosted-relay/src/`.

## Data flow

```
capture (packages/companion)
  mic via getUserMedia (EC/NS/AGC off)
  system audio via getDisplayMedia loopback (video discarded)
  1–3 sources -> each downmixed to mono -> ChannelMerger -> AudioWorklet "pcm-downsampler"
  resample to 16 kHz, s16le, 100 ms frames per lane, interleaved, zero-copy transfer
        │
        ▼  WebSocket /ws/publisher?token=… (binary frames = raw PCM; text = JSON control)
relay (packages/relay)
  STT: Deepgram streaming (cloud) | sherpa-onnx worker (local) | mock
  per source channel -> partial -> final "subtitle" (source text) broadcast immediately
  translation: Gemini REST (thinkingBudget 0, temp 0.15, LRU cache 500/30 min)
  translation PATCHes the same segment id when it lands
        │
        ├──▼  WebSocket /ws/viewer?token=…   LAN phone | ?obs=1 transparent overlay
        │
        └──▼  WebSocket /ws/uplink?token=…   finished subtitles only
hosted relay (apps/hosted-relay)
  Cloudflare Worker, one Durable Object per room -> /watch/<token> anywhere
```

The embedded relay does the work. The hosted relay is fan-out and nothing else — [[Hosted Relay]].

## Latency budget

| Stage | Target |
| --- | --- |
| Deepgram streaming (endpointing 300 ms, utterance_end 1000 ms) | ~300 ms |
| Gemini flash-class | ~400–900 ms |
| Network + render | ~300 ms |
| **Utterance end → subtitle** | **< 1.5 s** |

Local STT trades latency differently: streaming models emit word-by-word partials; offline models (VAD-segmented) re-decode the open utterance every ~1.2 s. Parakeet decodes 6 s of speech in ~0.6 s on a desktop CPU.

## Wire protocol

Text frames are JSON; binary frames are **raw PCM s16le 16 kHz** — mono, or up to three interleaved lanes per the hello. The lane count is not a preference: it is how many samples each frame holds, so reading a frame at the wrong stride puts a different voice in every lane. `clampChannels()` collapses anything it cannot interleave to mono rather than rounding down.

### Publisher → server
- `hello {stt, translation, languages:{source,target}, translationEnabled?, latencyVisible?, profanityFilter?, channels?:1|2|3, channelLabels?, channelColors?}` — re-sent on settings changes; the session rebuilds in place (viewer link survives).
- `ping` → `pong`.

### Server → publisher
- `ready {sampleRate:16000}` · `status {live, message?}` · `partial {id, source, channel?, speaker?, color?}` · `subtitle {id, source, target?, latency?, channel?, speaker?, color?}` (echo) · `error {message}` · `pong`.

### Server → viewer
- `hello {languages, live, translates, since?, elapsedMs?}` — `elapsedMs` drives the viewer's session clock; `since` is the streamer's own clock and is kept only for older viewers.
- `partial {id, source, channel?, speaker?, color?}` · `subtitle {id, source, target?, final:true, latency?:{stt?, translate?}, channel?, speaker?, color?}` — sent **twice per segment**: source-only on STT final, then patched with `target` under the **same id**.
- `status {live, message?, since?, elapsedMs?}` · `kicked {reason}` · `pong`. Viewer may send `ping` / `sync` (re-hello).

### Uplink (desktop app → remote relay)
- App sends `hello {languages, translates, since}` / `subtitle` / `status` / `ping`; relay replies `ready` / `error` / `pong` / `viewers {count}`. The remote relay does **no** STT and **no** translation — it fans finished subtitles out to viewers. Uplink disconnect broadcasts `status live:false`.

`latency.stt` = speech-end → STT-final (computed from Deepgram word timings); `latency.translate` = final → translation.

## Speaker tags

`speakerTags()` in `packages/shared/src/index.ts` decides the tag per slot. One source gets no tag at all — there is nobody to tell it apart from. Two or three get `YOU` and `CHAT`, and `CH3` for a third slot, since past the second slot nothing in the device list says which microphone is whose. A system source is always the other voices, whichever slot it sits in.

Any slot's tag can be overridden by the user (`sourceLabels`, 12 characters, sliced to `MAX_SPEAKER_TAG`), and its colour with `sourceColors`; both are set under `SETTINGS → SPEAKER NAMES`. Defaults come from `SPEAKER_COLORS`.

## What is filtered before it leaves

Two things sanitise the caption stream on its way to an audience.

- **`profanityFilter`** (on by default) masks profanity in the **source** line for every viewer — the phone link, the OBS overlay, and the uplink, since the uplink bridges the same viewer broadcast. `maskProfanity()` keeps the first letter and the length, so the line does not reflow. The translated line is not filtered, and the **publisher echo is not filtered either**: the streamer's own console shows what the STT actually heard, which is the only place a mishearing can be spotted.
- **`safeSpeakerColor()`** takes the per-channel colours out of the publisher hello and drops anything that is not plainly `#rrggbb`. On a hosted relay the publisher is whoever holds a publish token, so this is untrusted input on its way into a style attribute on the viewer. The viewer page applies the same test again before writing `style.color`.

## Session & auth model

- Tokens are random strings. The **viewer URL is the token** (`/watch/<token>`); the page loads for any path — enforcement happens at the WS upgrade.
- **In `packages/relay`** — the embedded relay and any self-hosted one — there is one **publisher** at a time (new kicks old, close **4409** "replaced by another session"), one **viewer per token** (a second device kicks the first, 4409), and one **uplink**. That single-viewer limit is the local relay's, not the protocol's: the hosted relay has no such cap, which is one reason to claim an address rather than hand out a LAN link.
- 30 s ping heartbeat on all clients.
- Tokens persist in `relay-state.json` → `fixed` link mode keeps links stable across restarts; rotation kicks every old-token viewer.
- Admin: `GET /admin/viewer-token` and `POST /admin/rotate-viewer-token` with `Authorization: Bearer <publisher token>`. Both relays answer these.

## The hosted relay

`apps/hosted-relay` is a Cloudflare Worker with **one Durable Object per room**, and it is where the uplink normally terminates now. `packages/relay` holds one publisher, one flat viewer map and one global `currentLanguages`, so it serves exactly one streamer; a Durable Object gives those three globals per room for free, and isolation stops being something to enforce.

- **Getting credentials.** `POST /claim` mints a room and answers `{publisherToken, viewerToken}` (`RoomClaim`). `SETTINGS → WHO CAN OPEN IT → GET AN ADDRESS THAT WORKS ANYWHERE` posts it and stores both — nobody types a relay URL or a token. `claimUrlFor()` derives the claim URL from the stored `wss://host`, and refuses anything that is not a bare host, so a half-accepted address cannot end up quietly handing out the LAN link.
- **Where it answers.** `HOSTED_RELAY_URL` is `wss://textrelay.cc`. The Worker serves the landing page at `/` and the viewer at `/watch/<token>`, which is why it is the apex rather than a `relay.` subdomain. `relay.supr.systems` still answers, so rooms claimed before the move keep working.
- **Tokens carry the room.** `p1_<rid>_<secret>` publishes, `v1_<rid>_<secret>` views. The room id comes out of the token, never the path, so there is no way to address a room you hold no credential for. Both secrets are stored random values, not derived, which is what makes `POST /admin/rotate-viewer-token` real: it mints a new viewer secret and closes every viewer socket.
- **Hibernation is the design.** A Durable Object is billed for wall-clock duration while it holds an accepted WebSocket, so rooms hibernate between messages. Nothing a viewer depends on may live in an instance field: `languages`, `translates`, `since` and `live` are read from `ctx.storage` on every wake, because eviction is normal, mid-stream, and happens to every room on every deploy.

## STT selection

Per session, in order: `RELAY_MOCK_STT=1` → local model (if `stt` starts with `local-`; sherpa-onnx in a **worker thread**, every model probe-loaded once in a throwaway child process so native aborts can't kill the app) → mock (no Deepgram key — silent) → Deepgram cloud. More than one source with Deepgram runs `multichannel=true`, and every channel is billed.

## Deepgram & Gemini details

- Deepgram: `wss://api.deepgram.com/v1/listen` with `punctuate`, `smart_format`, `interim_results`, `endpointing=300`, `utterance_end_ms=1000`, `linear16/16000`; model id maps from config (`deepgram-nova-3-multi` → `language=multi`).
- Gemini: REST `generateContent`, gaming-callout system prompt, `thinkingBudget: 0`, `temperature 0.15`, bounded output tokens, 6 s per-attempt timeout, retries with backoff on 429/5xx, in-process LRU cache (500 entries / 30 min, normalized-text key).

## Desktop app composition

`apps/standalone` glues everything: the renderer drives capture and the UI and reports session state over IPC; the main process owns the embedded relay (via the `companion` config store), the uplink client, the room claim, the tray, the power-save blocker (while live), and the loopback `setDisplayMediaRequestHandler`. Auto-update runs in the main process ([[Updates]]).

`ControlStatus` in `packages/shared` keeps its name because that is what the whole app calls the shape. It was once the payload of a loopback HTTP API a Stream Deck plugin read; that plugin and that API are both gone, and it is now purely what the main process hands its own renderer over IPC.

## Error signalling

- STT errors are forwarded to the publisher as `error` messages.
- Gemini errors are logged once per session, then subtitles stay source-only.
- Audio captured while disconnected is dropped; the publisher client reconnects with exponential backoff (1 s → 10 s cap); the uplink backs off 1 s → 15 s, and stops entirely on a `4401` close because that means the credential is wrong, not that the network is.
- Viewers auto-reconnect every 2 s and on tab focus.
