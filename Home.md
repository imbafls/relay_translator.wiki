# Callout Relay

**Live captions of what is being said, on someone else's phone.** Capture your mic, the sound your PC is playing, or up to three sources at once; transcribe it in the cloud (Deepgram) or on your own PC (local sherpa-onnx models); optionally translate it with Gemini. Whoever you send the link to opens it in a browser and reads along, about a second behind. They install nothing, and there is no account and no sign-in on their side.

Two things people use it for:

- **Reading rather than listening.** Someone who is deaf or hard of hearing, or in another room, or on a call they cannot hear well — they open a link on a phone and read what is being said.
- **Translated game comms.** Your callouts in English, your friend reading Vietnamese, neither of you leaving the game.

The same captions can go on a stream instead, as a transparent OBS browser source.

```
 up to 3 audio sources (PCM 16 kHz, interleaved 1-3 channels)
        │  WebSocket (token-authed)
        ▼
┌───────────────────┐      ┌──────────────────────────────┐
│  relay server     │      │  viewer page (phone / OBS)   │
│  Deepgram nova-3  │      │  dual subtitles:             │
│   or local model  │─────▶│    YOU / CHAT / CH3 tag      │
│  Gemini Flash     │  WS  │    EN caption (dim)          │
└───────────────────┘      │    VI translation (big)      │
        ▲                  └──────────────────────────────┘
        │
┌───────┴───────────┐
│  companion        │      claims a room on the hosted relay
│  (standalone app) │      capture, tray, settings, updates
└───────────────────┘
```

## Latency budget

| Stage | Target |
| --- | --- |
| Deepgram streaming (endpointing 300 ms) | ~300 ms |
| Gemini 3.1 Flash-Lite (thinkingBudget 0) | ~400–900 ms |
| Network + render | ~300 ms |
| **Total (utterance end → subtitle)** | **< 1.5 s** |

Source text is broadcast the instant the STT finalizes; the translation patches the same segment id when Gemini returns.

## Documentation index

### Using the app
- [[Installation]] — installers, portable exe, checksums, requirements
- [[Getting Started]] — the first-run wizard and your first session
- [[Desktop App Guide]] — every screen and control in the caption console
- [[Audio Sources]] — mic, system audio, up to three sources, `YOU` / `CHAT` / `CH3` tags
- [[Speech Models]] — cloud Deepgram + local sherpa-onnx model catalogue
- [[Translation]] — Gemini keys, languages, models, costs
- [[Outputs and Viewers]] — phone viewer, OBS overlay, display settings
- [[Sharing The Link]] — who can open the link, and how to get one that works anywhere

### Hosting & configuration
- [[Relay Server]] — the embedded relay, LAN, running your own, tunnels
- [[Hosted Relay]] — `textrelay.cc`, the Cloudflare Worker the app claims a room on
- [[Configuration Reference]] — config.json, env vars, state files
- [[Updates]] — auto-update behaviour and self-hosted update feeds

### Help & internals
- [[Troubleshooting]] — common problems and fixes
- [[Testing and Debugging]] — smoke tests, scripts, CDP debugging
- [[Architecture]] — how the pieces fit, wire protocol, latency
- [[Development]] — repo layout, building, CI
- [[Releasing]] — the changelog entry, version bump, tag, and what the workflow builds

There is also a user guide in the repo, [`docs/GUIDE.md`](https://github.com/imbafls/relay_translator/blob/master/docs/GUIDE.md), written for the person setting this up rather than the person working on the code.

## The one-paragraph mental model

The **desktop app** (Electron, Windows) is the whole product: it captures audio, runs speech-to-text (cloud or local), calls Gemini for translation, and pushes finished captions to anyone holding a viewer link. It embeds the **relay server** — the same software as the standalone `callout-relay-server` exe — which serves the viewer page and speaks WebSockets. That embedded relay reaches anyone on the same network, and an OBS browser source on the same PC, but only one device at a time. To get a link that opens anywhere, press `SETTINGS → WHO CAN OPEN IT → GET AN ADDRESS THAT WORKS ANYWHERE`: one press claims a private room on the hosted relay and stores the address and token for you, and that relay broadcasts to as many viewers as you like. Pointing the app at a relay you run yourself is the fallback, under `SETTINGS → ADVANCED`. The whole UI is a single signal chain: `01 SOURCE → 02 TRANSCRIBE → 03 TRANSLATE → 04 OUTPUT`.
