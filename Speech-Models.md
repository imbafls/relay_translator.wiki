# Speech Models

Relay transcribes with **cloud Deepgram models** or **local sherpa-onnx models** that run on your own CPU. Choose under `02 TRANSCRIBE` (cloud models on top, local models beneath) or in the `KEYS → LOCAL SPEECH MODELS` manager and setup step 1.

## Cloud · Deepgram

| Model id | Label | Languages | Notes |
| --- | --- | --- | --- |
| `deepgram-nova-3` | Deepgram Nova-3 | English (+ multi) | Fastest, best for English comms. **Default.** |
| `deepgram-nova-3-multi` | Nova-3 Multi | en/es/fr/de/pt/it/… | Multilingual; sends `language=multi` |
| `deepgram-nova-2` | Nova-2 | widest language support | Includes Vietnamese STT |

Requires a Deepgram key ([[Translation]]-style paste validation in KEYS). Roughly **$0.0043 / minute** per channel after the free credit — two sources means both channels are billed.

## Local · this PC (sherpa-onnx)

Local models are free, private (audio never leaves the PC) and run in a worker thread so the relay never stalls. **Streaming** models decode word-by-word as you speak; **offline** models segment speech with a shared 1 MB silero VAD and decode each utterance, re-decoding the open one every ~1.2 s for a partial.

| Model id | Engine | Kind | Languages | Size | Tier | Speed / Accuracy | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `local-zipformer-en-20m` | zipformer (streaming) | streaming | en | 44 MB | light | 5 / 2 | Live word-by-word, tiny CPU; misses names/slang |
| `local-parakeet-tdt-0.6b-v3` | Parakeet TDT 0.6B v3 | offline | en + 24 European | 670 MB | heavy | 3 / 5 | Best accuracy; auto language detect. Decodes 6 s of speech in ~0.6 s on a desktop CPU |
| `local-sense-voice` | SenseVoice Small | offline | zh en ja ko yue | 240 MB | medium | 4 / 4 | Fast CJK + English |
| `local-moonshine-tiny` | Moonshine | offline | en | 103 MB | light | 5 / 3 | Archive download |
| `local-whisper-tiny-en` | Whisper tiny.en | offline | en | 113 MB | light | 3 / 2 | Classic; slow for its size. Archive |
| `local-zipformer-en` | zipformer (streaming) | streaming | en | 296 MB | medium | 4 / 3 | Live words, wider vocab. Archive |
| `local-moonshine-base` | Moonshine | offline | en | 240 MB | medium | 4 / 4 | Archive |
| `local-parakeet-tdt-0.6b-v2` | Parakeet TDT 0.6B v2 | offline | en | 460 MB | heavy | 3 / 5 | EN-only Parakeet, smaller download. Archive |
| `local-nemotron-streaming` | Nemotron (streaming) | streaming | en + 24 European | 453 MB | heavy | 2 / 5 | Word-by-word at heavy accuracy; wants 8 fast cores. Archive |
| `local-whisper-turbo` | Whisper large-v3 turbo | offline | ~100 incl. vi | 537 MB | heavy | 1 / 5 | Every language, seconds per phrase. Archive (128 mel bins) |

> `local-whisper-small` (375 MB) was **removed** from the catalogue: sherpa-onnx aborts the process while constructing its recognizer. The app now probe-loads every local model in a throwaway child process first, so this class of failure shows as "could not be loaded on this PC" instead of taking the app down.

### Tiers

`LIGHT / MEDIUM / HEAVY` filter the list; the suggested tier is derived from your hardware at setup: **≥12 CPU threads & ≥16 GB RAM → heavy; ≥6 threads & ≥8 GB → medium; otherwise light**. Each model shows 1–5 `SPEED` and `ACCURACY` cell ratings.

## Downloading local models

Models live in `%APPDATA%\callout-relay\models\<model-id>\`.

- **Per-file models** (zipformer-en-20m, parakeet-v3, sense-voice) stream file-by-file from the `csukuangfj/*` Hugging Face sherpa-onnx mirrors.
- **Archive models** (all others) download one `tar.bz2` from the k2-fsa sherpa-onnx GitHub releases, then extract strictly-validated entries into a staging folder and publish with a single atomic rename — a half-finished model can never look installed.
- Every **offline** model additionally fetches the shared 1 MB silero VAD (`models/local_vad/`).
- Progress is byte-based with a percentage; `CANCEL` aborts; `REMOVE` deletes the model (the shared VAD stays). `FAILED`/`CANCELLED` badges carry the full error in their tooltip; leftover `<id>.part` staging folders are cleared on the next attempt.
- A model shows **`NOT DOWNLOADED`** (amber) until every file is on disk.

> Known issue: in-app **archive** downloads can fail (e.g. `Error in bzip2: crc32 do not match`); per-file downloads from Hugging Face are unaffected. If an archive model keeps failing in the UI, use a per-file model. See [[Troubleshooting]].

## Picking a model

- English comms, lowest latency → `local-zipformer-en-20m` (streaming) or cloud `deepgram-nova-3`.
- Best offline accuracy → `local-parakeet-tdt-0.6b-v3`.
- CJK comms → `local-sense-voice`.
- Vietnamese or any other language offline → `local-whisper-turbo` (slow) or cloud `deepgram-nova-2`.

The standalone **relay server exe has no local engine** — local models only work in the desktop app ([[Relay Server]]).

If the config names a model that no longer exists (e.g. after an update drops it), the app logs it and falls back to Nova-3.
