# Installation

Callout Relay ships as ready-made Windows executables — no toolchain, no Node.js, no terminal. The desktop app embeds the relay, the viewer page and the local speech engine.

## Requirements

- **Windows 10/11 64-bit** (the desktop app uses Windows loopback capture for system audio and `sherpa-onnx-win-x64` for local models).
- A **Deepgram API key** for cloud speech-to-text (or download a **local model** to transcribe on-PC, free, offline).
- A **Gemini API key** only if you want translation. Translation starts off; captions in the language being spoken need no key.

## Ready-made executables

Every release attaches its own binaries: [github.com/imbafls/relay_translator/releases/latest](https://github.com/imbafls/relay_translator/releases/latest)

| File | What it is |
| --- | --- |
| `CalloutRelay-Setup-<ver>.exe` | Windows installer (desktop + Start Menu shortcuts, updates itself) |
| `CalloutRelay-Portable-<ver>.exe` | Portable single exe — run from anywhere, nothing installed |
| `callout-relay-server.exe` | Standalone relay server, Windows. Cloud-only — no local models |
| `callout-relay-server-linux` | The same relay, Linux |
| `latest.yml` | Update feed the installed app reads |
| `*.blockmap` | Lets an update download only the changed bytes |
| `SHA256SUMS.txt` | Checksums for the binaries |

**Windows will warn about an unknown publisher.** The installer is not code-signed. The sha512 in `latest.yml` is what the app checks before applying an update — see [[Updates]].

**Install:** run the Setup exe, launch **Callout Relay**, pick cloud or local speech in the setup wizard — done. See [[Getting Started]].

**Portable:** run the exe. The portable build cannot replace itself, so its updater reports "portable build" and links to the releases page instead (see [[Updates]]).

A relay you run yourself can also serve installers: it publishes `<dataDir>/updates` at `/updates/`, and `/download` redirects to whatever `latest.yml` names, which gives you one stable link to hand out. That is for hosting builds yourself; see [[Relay Server]] and [[Updates]].

## Build the executables yourself

```powershell
pnpm install
pnpm dist        # installer + portable -> apps/standalone/release/
                 # relay server exe     -> packages/relay/sea/
```

Details and prerequisites are on [[Development]].

## API keys

Two places, pick either:

1. **Paste them into the desktop app** — `SETTINGS` in the footer, or Ctrl and comma, or the setup wizard. Keys are stored in `%APPDATA%\callout-relay\config.json` on Windows.
2. **Put them in `.env`** at the repo root (gitignored, dev only):

```
DEEPGRAM_API_KEY=...
GEMINI_API_KEY=...
```

Get keys at [console.deepgram.com](https://console.deepgram.com) and [aistudio.google.com](https://aistudio.google.com). `SETTINGS` has direct `BALANCE` / `QUOTA` shortcut links to both.

## Where files live

Everything stateful sits in one data folder (override with the `CALLOUT_RELAY_DATA` env var):

| Path | Contents |
| --- | --- |
| `%APPDATA%\callout-relay\config.json` | Settings + API keys |
| `%APPDATA%\callout-relay\relay-state.json` | Publisher/viewer tokens (keeps links stable across restarts) |
| `%APPDATA%\callout-relay\models\<model-id>\` | Downloaded local speech models |

Full field reference: [[Configuration Reference]].
