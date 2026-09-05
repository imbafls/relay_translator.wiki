# Installation

Callout Relay ships as ready-made Windows executables — no toolchain, no Node.js, no terminal. The desktop app embeds the relay, the viewer page, the control API and the local speech engine.

## Requirements

- **Windows 10/11 64-bit** (the desktop app uses Windows loopback capture for system audio and `sherpa-onnx-win-x64` for local models).
- A **Deepgram API key** for cloud speech-to-text (or download a **local model** to transcribe on-PC, free, offline).
- A **Gemini API key** only if you want translation (optional — English-only captions work without it).

## Ready-made executables

Prebuilt installers are attached to each [GitHub release](https://github.com/imbafls/relay_translator/releases) and mirrored on the project's update server:

| File | What it is |
| --- | --- |
| `CalloutRelay-Setup-<ver>.exe` | Windows installer (desktop + Start Menu shortcuts, updates itself) |
| `CalloutRelay-Portable-<ver>.exe` | Portable single exe — run from anywhere, nothing installed |
| `callout-relay-server.exe` | Standalone relay server (for a VPS / second PC). Cloud-only — no local models |
| `latest.yml` | Update feed the installed app reads |
| `SHA256SUMS.txt` | Checksums for the above |

The quickest stable download link is the relay's own `/download` endpoint, which redirects to the installer named in `latest.yml` (see [[Relay Server]]).

**Install:** run the Setup exe, launch **Callout Relay**, pick cloud or local speech in the setup wizard — done. See [[Getting Started]].

**Portable:** just run the exe. The portable build cannot replace itself, so its updater reports "portable build" and links to the releases page instead (see [[Updates]]).

## Build the executables yourself

```powershell
pnpm install
pnpm dist        # -> release/ (installer + portable + callout-relay-server.exe)
```

Details and prerequisites are on [[Development]].

## API keys

Two places, pick either:

1. **Paste them into the desktop app** (`KEYS` view / setup wizard). Keys are stored in `%APPDATA%\callout-relay\config.json` on Windows.
2. **Put them in `.env`** at the repo root (gitignored, dev only):

```
DEEPGRAM_API_KEY=...
GEMINI_API_KEY=...
```

Get keys at [console.deepgram.com](https://console.deepgram.com) and [aistudio.google.com](https://aistudio.google.com). The KEYS view has direct `BALANCE` / `QUOTA` shortcut links to both.

## Where files live

Everything stateful sits in one data folder (override with the `CALLOUT_RELAY_DATA` env var):

| Path | Contents |
| --- | --- |
| `%APPDATA%\callout-relay\config.json` | Settings + API keys |
| `%APPDATA%\callout-relay\relay-state.json` | Publisher/viewer tokens (keeps links stable across restarts) |
| `%APPDATA%\callout-relay\models\<model-id>\` | Downloaded local speech models |

Full field reference: [[Configuration Reference]].
