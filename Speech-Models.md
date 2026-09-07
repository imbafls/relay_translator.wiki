# Speech Models

Relay transcribes with **cloud Deepgram models** or **local sherpa-onnx models** that run on your own CPU. Choose under `02 TRANSCRIBE` (cloud models on top, local models beneath), in the `SETTINGS` → `LOCAL SPEECH MODELS` manager, or in setup step 1.

## Cloud · Deepgram

| Model id | Name in the app | Languages | Notes |
| --- | --- | --- | --- |
| `deepgram-nova-3` | Deepgram Nova-3 | en (+ multi) | Fastest, English-first. **Default.** |
| `deepgram-nova-3-multi` | Deepgram Nova-3 Multi | multilingual | en/es/fr/de/pt/it…; sends `language=multi` |
| `deepgram-nova-2` | Deepgram Nova-2 | wide, incl. vi | Widest language support |

Requires a Deepgram key (paste-validated in `SETTINGS`). Roughly **$0.0043 / minute** per channel after the free credit — every extra source adds a channel, and every channel is billed.

## Local · this PC (sherpa-onnx)

Local models are free, private (audio never leaves the PC) and run in a worker thread so the relay never stalls. **Streaming** models decode word-by-word as you speak; **offline** models segment speech with a shared 1 MB silero VAD and decode each utterance, re-decoding the open one every ~1.2 s for a partial.

The table below is the catalogue in `STT_MODELS` order — the order the pickers show. **Download** is what comes over the wire; **on disk** is what it occupies once installed, which for an archive is a different number in both directions (an archive carries files the app does not keep, and unpacks the ones it does).

| Model id | Name in the app | Kind | Languages | Download | On disk | Tier | Speed / Accuracy | Fetched as |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `local-zipformer-en-20m` | Zipformer 20M | streaming | en | 44 MB | 44 MB | light | 5 / 2 | per-file |
| `local-parakeet-tdt-0.6b-v3` | Parakeet 0.6B | offline | en + 24 European | 670 MB | 671 MB | heavy | 3 / 5 | per-file |
| `local-sense-voice` | SenseVoice | offline | zh en ja ko yue | 240 MB | 240 MB | medium | 4 / 4 | per-file |
| `local-moonshine-tiny` | Moonshine Tiny | offline | en | 108 MB | 125 MB | light | 5 / 3 | archive |
| `local-whisper-tiny-en` | Whisper Tiny EN | offline | en | 118 MB | 104 MB | light | 3 / 2 | archive |
| `local-zipformer-en` | Zipformer EN | streaming | en | 310 MB | 71 MB | medium | 4 / 3 | archive |
| `local-moonshine-base` | Moonshine Base | offline | en | 251 MB | 288 MB | medium | 4 / 4 | archive |
| `local-parakeet-tdt-0.6b-v2` | Parakeet 0.6B v2 | offline | en | 482 MB | 662 MB | heavy | 3 / 5 | archive |
| `local-nemotron-streaming` | Nemotron 0.6B | streaming | en + 24 European | 475 MB | 682 MB | heavy | 2 / 5 | archive |
| `local-whisper-turbo` | Whisper Turbo | offline | ~100 incl. vi | 564 MB | 1037 MB | heavy | 1 / 5 | archive |

What the catalogue says about each, in its own words:

- **Zipformer 20M** — live word-by-word captions for almost no CPU. Misses names and slang.
- **Parakeet 0.6B** — top of the open leaderboards, and quick for its size. Auto-detects the language.
- **SenseVoice** — fast across Chinese, Japanese, Korean, Cantonese and English.
- **Moonshine Tiny** — beats Whisper Tiny at the same size. Whole phrases land a beat after you stop talking.
- **Whisper Tiny EN** — familiar Whisper output at the smallest size. Slower than its size suggests.
- **Zipformer EN** — live words with a wider vocabulary. The pick if you want captions while you speak.
- **Moonshine Base** — on par with much larger models for English, at a fraction of the CPU.
- **Parakeet 0.6B v2** — the English-only Parakeet. Same accuracy as v3 on English, smaller download.
- **Nemotron 0.6B** — word-by-word captions at heavy-tier accuracy. Wants eight fast cores to keep up.
- **Whisper Turbo** — Whisper's best. Every language, but each phrase takes seconds on a CPU. Exported with 128 mel bins.

> `local-whisper-small` (375 MB) was **removed** from the catalogue: sherpa-onnx aborts the process while constructing its recognizer. The app now probe-loads every local model in a throwaway child process first, so this class of failure shows as a model that could not be loaded on this PC instead of taking the app down.

### Tiers

`LIGHT / MEDIUM / HEAVY` say how much of the machine a model wants — a game is usually running on the same CPU. Setup derives a suggestion from your hardware — **≥12 CPU threads & ≥16 GB RAM → heavy; ≥6 threads & ≥8 GB → medium; otherwise light** — and its picker filters the list by tier. The `SETTINGS` → `LOCAL SPEECH MODELS` list is unfiltered and shows all ten. Each model shows 1–5 `SPEED` and `ACCURACY` cell ratings.

## Downloading local models

Models live in `%APPDATA%\callout-relay\models\<model-id>\`.

- **Per-file models** (Zipformer 20M, Parakeet 0.6B, SenseVoice) stream file-by-file from the `csukuangfj/*` Hugging Face sherpa-onnx mirrors.
- **Archive models** (all others) download one `tar.bz2` from the k2-fsa sherpa-onnx GitHub releases, then extract strictly-validated entries into a staging folder and publish with a single atomic rename — a half-finished model can never look installed. The archive streams through memory and never lands on disk.
- Because of that, **the download size is no guide to whether a model will fit**. `modelDiskBytes()` in `packages/shared/src/index.ts` gives the installed size, and the app checks free space against it before starting: Whisper Turbo fetches 564 MB and leaves 1037 MB behind. Running out part way through means a long wait, a failure deep in the extract, and a full disk.
- Every **offline** model additionally fetches the shared 1 MB silero VAD into `models/local-vad-silero/`, which is counted in the on-disk figures above.
- Progress is byte-based with a percentage; `CANCEL` aborts; `REMOVE` deletes the model (the shared VAD stays). `FAILED` / `CANCELLED` badges carry the full error in their tooltip; a per-file download streams to `<file>.part` and renames on completion, and a leftover `<id>.part` archive staging folder is cleared on the next attempt.
- A model shows **`NOT DOWNLOADED`** (amber) until every file is on disk. In `02 TRANSCRIBE` the same states read `DOWNLOADING n%`, `DOWNLOAD FAILED`, `READY` or `NOT DOWNLOADED`, with a `DOWNLOAD <n> MB` / `CANCEL` / `MODELS` action beside them.

> Archive downloads were once reported failing with `Error in bzip2: crc32 do not match`. That **could not be reproduced on 2026-09-07** on the runtime the app ships: `local-zipformer-en` (310 MB) and `local-whisper-tiny-en` (118 MB, the model the report names) both installed cleanly, and the installed Whisper model then passed the worker's probe against the real sherpa-onnx engine. It was reported on a different machine and network, and the path has changed since, so it is recorded as unreproduced rather than fixed — `docs/OPEN-WORK.md` B6. If an archive model does keep failing, a per-file model is a working fallback. See [[Troubleshooting]].

## Picking a model

- English comms, lowest latency → `local-zipformer-en-20m` (streaming) or cloud `deepgram-nova-3`.
- Best offline accuracy → `local-parakeet-tdt-0.6b-v3`.
- CJK comms → `local-sense-voice`.
- Vietnamese or any other language offline → `local-whisper-turbo` (slow) or cloud `deepgram-nova-2`.

The standalone **relay server exe has no local engine** — local models only work in the desktop app ([[Relay Server]]).

If the config names a model that no longer exists (e.g. after an update drops it), the app logs it and falls back to Nova-3 (`FALLBACK_STT`).
