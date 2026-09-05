# Architecture

How Callout Relay works end to end. Types referenced here live in `packages/shared/src/index.ts`; the server in `packages/relay/src/`.

## Data flow

```
capture (packages/companion)
  mic via getUserMedia (EC/NS/AGC off)
  system audio via getDisplayMedia loopback (video discarded)
  1–2 sources -> mono downmix -> ChannelMerger -> AudioWorklet "pcm-downcaster"
  linear-interp resample to 16 kHz, s16le, 100 ms frames, zero-copy transfer
        │
        ▼  WebSocket /ws/publisher?token=… (binary frames = raw PCM; text = JSON control)
relay (packages/relay)
  STT: Deepgram streaming (cloud) | sherpa-onnx worker (local) | mock
  per source channel -> partial -> final "subtitle" (source text) broadcast immediately
  translation: Gemini REST (thinkingBudget 0, temp 0.15, LRU cache 500/30 min)
  translation PATCHes the same segment id when it lands
        │
        ▼  WebSocket /ws/viewer?token=…
viewer (packages/viewer)  phone history view | ?obs=1 transparent overlay
```

## Latency budget

| Stage | Target |
| --- | --- |
| Deepgram streaming (endpointing 300 ms, utterance_end 1000 ms) | ~300 ms |
| Gemini flash-class | ~400–900 ms |
| Network + render | ~300 ms |
| **Utterance end → subtitle** | **< 1.5 s** |

Local STT trades latency differently: streaming models emit word-by-word partials; offline models (VAD-segmented) re-decode the open utterance every ~1.2 s. Parakeet decodes 6 s of speech in ~0.6 s on a desktop CPU.

## Wire protocol

Text frames are JSON; binary frames are **raw PCM s16le 16 kHz** (mono, or interleaved stereo per the hello).

### Publisher → server
- `hello {stt, translation, languages:{source,target}, translationEnabled?, latencyVisible?, channels?:1|2, channelLabels?:["YOU","CHAT"]}` — re-sent on settings changes; the session rebuilds in place (viewer link survives).
- `ping` → `pong`.

### Server → publisher
- `ready {sampleRate:16000}` · `partial {id, source, channel?, speaker?}` · `subtitle {id, source, target?, latency?, channel?, speaker?}` (echo) · `error {message}` · `pong`.

### Server → viewer
- `hello {languages, live, translates, since?}` — `since` epoch ms drives the viewer's session clock.
- `partial {id, source, channel?, speaker?}` · `subtitle {id, source, target?, final:true, latency?:{stt?, translate?}, channel?, speaker?}` — sent **twice per segment**: source-only on STT final, then patched with `target` under the **same id**.
- `status {live, message?, since?}` · `kicked {reason}` · `pong`. Viewer may send `ping` / `sync` (re-hello).

### Uplink (desktop app → remote relay)
- App sends `hello {languages, translates, since}` / `subtitle` / `status` / `ping`; relay replies `ready` / `error` / `pong` / `viewers {count}`. The remote relay does **no** STT/translation — it only fans finished subtitles out to viewers. Uplink disconnect broadcasts `status live:false`.

`latency.stt` = speech-end → STT-final (computed from Deepgram word timings); `latency.translate` = final → translation.

## Session & auth model

- Tokens are 32-hex random strings. The **viewer URL is the token** (`/watch/<token>`); the page loads for any path — enforcement happens at the WS upgrade.
- One **publisher** connection at a time (new kicks old, close **4409** "replaced by another session"); one **viewer** per token (second device kicks first, 4409); one **uplink**. 30 s ping heartbeat on all clients.
- Tokens persist in `relay-state.json` → `fixed` link mode keeps links stable across restarts; rotation kicks every old-token viewer.
- Admin: `GET /admin/viewer-token` and `POST /admin/rotate-viewer-token` with `Authorization: Bearer <publisher token>`.

## STT selection

Per session, in order: `RELAY_MOCK_STT=1` → local model (if `stt` starts with `local-`; sherpa-onnx in a **worker thread**, every model probe-loaded once in a throwaway child process so native aborts can't kill the app) → mock (no Deepgram key — silent!) → Deepgram cloud. Two sources with Deepgram run `multichannel=true` (both channels billed).

## Deepgram & Gemini details

- Deepgram: `wss://api.deepgram.com/v1/listen` with `punctuate`, `smart_format`, `interim_results`, `endpointing=300`, `utterance_end_ms=1000`, `linear16/16000`; model id maps from config (`deepgram-nova-3-multi` → `language=multi`).
- Gemini: REST `generateContent`, gaming-callout system prompt, `thinkingBudget: 0`, `temperature 0.15`, max 120 output tokens, 6 s per-attempt timeout, retries with backoff on 429/5xx, in-process LRU cache (500 entries / 30 min, normalized-text key).

## Desktop app composition

`apps/standalone` glues everything: renderer drives capture + UI and reports session state over IPC; the main process owns the embedded relay (via `companion` config store), the uplink client, the tray, the power-save blocker (while live), the loopback `setDisplayMediaRequestHandler`, and the control API handlers (`/start` and `/stop` forward to the renderer). Auto-update runs in the main process ([[Updates]]).

## Error signalling

- STT errors are forwarded to the publisher as `error` messages.
- Gemini errors are logged once per session, then subtitles stay source-only.
- Audio captured while disconnected is dropped; the publisher client reconnects with exponential backoff (1 s → 10 s cap); the uplink backs off 1 s → 15 s.
- Viewers auto-reconnect every 2 s and on tab focus.
