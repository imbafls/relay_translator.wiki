# Translation

Translation turns source captions into a second language with **Google Gemini**. It is **off by default** — a fresh install captions what it hears and nothing else.

## Enabling

1. Add a **Gemini API key** (`SETTINGS` view or setup step 2 — get one at [aistudio.google.com](https://aistudio.google.com)). It validates on paste like the Deepgram key.
2. Flip the **03 TRANSLATE** toggle ON and pick the language pair.

With no key, 03 shows "Needs a Gemini key" with an `ADD KEY` link and the stage stays a single caption column.

## Models

| Model id | Label | Notes |
| --- | --- | --- |
| `gemini-3.1-flash-lite` | Gemini 3.1 Flash-Lite | Cheapest, big free quota. **Default.** |
| `gemini-flash-latest` | Gemini Flash (latest) | Best quality |
| `gemini-2.5-flash` | Gemini 2.5 Flash | Legacy (free tier ~20 requests/day) |

The id is used verbatim as the Google API model name. Requests are tuned for latency: `thinkingBudget: 0`, `temperature 0.15`, short outputs, and a gaming-callout system prompt (Valorant slang, keep proper nouns).

## Languages

Twelve languages are offered on both sides of the pair (native labels in the app):

`en` · `vi` · `es` · `pt` · `fr` · `de` · `ru` · `ja` · `ko` · `zh` · `th` · `id`

## How it flows

- Source text is broadcast **immediately** when STT finalizes; the translation **patches the same segment id** when Gemini returns. Viewers never wait for the translation to see the original.
- Typical translation leg: **~400–900 ms** (total end-to-end budget < 1.5 s — see [[Architecture]]).
- Per-line latency is shown as `X.Xs` / `+X.Xs` on the stage, and hovering a viewer caption shows "X.Xs behind". `SHOW LATENCY BADGES`, under `SETTINGS` → `CAPTIONS`, decides whether the figures are sent to viewers at all; your own console keeps them either way. The toggle is locked while a session is live, because viewers are told how to render captions when the session opens.

## Caching and cost

- Translations are cached in an in-process LRU (500 entries, 30-minute TTL) keyed by normalized text + language pair — repeated callouts ("rotating", "one low", …) are free and instant. Cache hits are counted separately in the usage readout.
- Cost estimate shown in the UI assumes Flash-Lite-class pricing; the footer shows `TRN n` lines and `EST $`. The 03 block shows `N LINES · N CACHED · $0.XXX` while live.
- Gemini errors are logged at most once every 30 seconds and otherwise swallowed — subtitles stay source-only.
- If translation is off, the relay never calls Gemini at all (meta: `BYPASSED · $0.000`).
