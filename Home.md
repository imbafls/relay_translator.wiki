# Callout Relay

**Real-time translated comms for games.** Capture your mic, the game audio, or both at once, transcribe it in the cloud (Deepgram) or on your own PC (local sherpa-onnx models), translate it with Gemini, and your friend reads the subtitles on their phone or as a transparent OBS overlay — while you never leave the game.

```
 mic + system audio (PCM 16 kHz, 1 or 2 channels)
        │  WebSocket (token-authed)
        ▼
┌───────────────────┐      ┌──────────────────────────────┐
│  relay server     │      │  viewer page (phone / OBS)   │
│  Deepgram nova-3  │      │  dual subtitles:             │
│   or local model  │─────▶│    YOU / CHAT tag            │
│  Gemini Flash     │  WS  │    EN callout (dim)          │
└───────────────────┘      │    VI translation (big)      │
        ▲                  └──────────────────────────────┘
        │
┌───────┴───────────┐
│  companion        │◀──── Stream Deck plugin (toggle key + PI wizard)
│  (standalone app) │      local control API on 127.0.0.1:47477
└───────────────────┘
```

## Latency budget

| Stage | Target |
| --- | --- |
| Deepgram streaming (endpointing 300 ms) | ~300 ms |
| Gemini Flash-class (thinkingBudget 0) | ~400–900 ms |
| Network + render | ~300 ms |
| **Total (utterance end → subtitle)** | **< 1.5 s** |

Source text is broadcast the instant the STT finalizes; the translation patches the same segment id when Gemini returns.

## Documentation index

### Using the app
- [[Installation]] — installers, portable exe, checksums, requirements
- [[Getting Started]] — the first-run wizard and your first session
- [[Desktop App Guide]] — every screen and control in the caption console
- [[Audio Sources]] — mic, system audio, two sources, YOU/CHAT tags
- [[Speech Models]] — cloud Deepgram + local sherpa-onnx model catalogue
- [[Translation]] — Gemini keys, languages, models, costs
- [[Outputs and Viewers]] — phone viewer, OBS overlay, display settings
- [[Stream Deck Plugin]] — toggle key + property inspector

### Hosting & configuration
- [[Relay Server]] — embedded relay, LAN, VPS, tunnels, TLS
- [[Control API]] — local automation API on 127.0.0.1:47477
- [[Configuration Reference]] — config.json, env vars, state files
- [[Updates]] — auto-update behaviour and self-hosted update feeds

### Help & internals
- [[Troubleshooting]] — common problems and fixes
- [[Testing and Debugging]] — smoke tests, scripts, CDP debugging
- [[Architecture]] — how the pieces fit, wire protocol, latency
- [[Development]] — repo layout, building, CI
- [[Releasing]] — version bumps, tags, publishing, VPS mirror

## The one-paragraph mental model

The **desktop app** (Electron, Windows) is the whole product: it captures audio, runs speech-to-text (cloud or local), calls Gemini for translation, and pushes finished subtitles to anyone holding a viewer link. It embeds the **relay server** — the same software as the standalone `callout-relay-server` exe — which serves the viewer page and speaks WebSockets. If your friend is on the same network the embedded relay is enough; for the internet you point the app at a hosted relay (**Relay URL** in the KEYS view) or run one yourself. A **Stream Deck plugin** can start/stop sessions and rotate links through a loopback-only control API, and the whole UI is a single "signal chain": `01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT`.
