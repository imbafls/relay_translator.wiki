# Configuration Reference

## Where things live

| File | Location | Contents |
| --- | --- | --- |
| `config.json` | `%APPDATA%\callout-relay\` (override: `CALLOUT_RELAY_DATA` env; non-Windows: `~/.config/callout-relay`) | All settings + API keys |
| `relay-state.json` | same dir | `publisherToken` + `viewerToken` — keeps viewer links stable across restarts |
| `models\<model-id>\` | same dir | Downloaded local speech models (+ `local_vad\` silero VAD) |
| `.env` | repo root (dev) | `DEEPGRAM_API_KEY`, `GEMINI_API_KEY` fallbacks |

Environment fallbacks: `DEEPGRAM_API_KEY` and `GEMINI_API_KEY` are used when the config has no key; token resolution order is **config opts → env (`RELAY_PUBLISHER_TOKEN` / `RELAY_VIEWER_TOKEN`) → state file → newly generated**. Unknown config keys are preserved across versions (forward-compatible), and old layouts are migrated automatically (pre-0.3 `obsOverlay` → `output`; pre-0.4 saved-key → `setupDone`).

## config.json schema

```json
{
  "stt": "deepgram-nova-3",
  "translation": "gemini-3.1-flash-lite",
  "audioSource": "default-mic",
  "audioSource2": "system-loopback",
  "languages": { "source": "en", "target": "vi" },
  "translationEnabled": false,
  "showLatency": true,
  "linkMode": "unique",
  "autoUpdate": true,
  "output": "phone",
  "setupDone": true,
  "relayPort": 8787
}
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `stt` | string | `deepgram-nova-3` | STT model id (cloud or `local-*` — [[Speech Models]]) |
| `translation` | string | `gemini-3.1-flash-lite` | Gemini model id ([[Translation]]) |
| `audioSource` | string | `default-mic` | `default-mic`, `system-loopback`, or a device id |
| `audioSource2` | string? | *(unset)* | Second capture channel (empty = off). Tagged `CHAT` |
| `languages` | `{source, target}` | `{en, vi}` | Language codes — en vi es pt fr de ru ja ko zh th id |
| `translationEnabled` | boolean | `false` | Gemini translation on/off (starts off) |
| `showLatency` | boolean | `true` | Latency badges on viewer captions (`BADGES` toggle) |
| `linkMode` | `unique` \| `fixed` | `unique` | Fresh viewer link per session vs stable link |
| `autoUpdate` | boolean | `true` | Background update checks (manual CHECK still works) — [[Updates]] |
| `updateFeedUrl` | string? | *(unset)* | Static dir serving `latest.yml` + installer; blank = GitHub release feed |
| `obsOverlay` | boolean | — | **Deprecated** (pre-0.3), superseded by `output` |
| `output` | `phone` \| `obs` \| `both` | `phone` | Where captions show |
| `setupDone` | boolean | `false` | First-run wizard completed (re-runnable from KEYS/tray) |
| `deepgramApiKey` | string? | — | Secret; never synced or shipped |
| `geminiApiKey` | string? | — | Secret |
| `relayUrl` | string? | *(unset)* | Remote relay `ws(s)://host:port`; empty = embedded relay |
| `relayPort` | number | `8787` | Embedded relay port (1024–65535) |
| `publicBaseUrl` | string? | *(unset)* | Viewer-link base override for tunnels (ngrok/cloudflared) |
| `publisherToken` | string? | — | Remote-relay token override (embedded relay manages its own) |
| `viewerToken` | string? | — | Remote-relay viewer token override |

## Live-apply behaviour

- **Config keys that restart the relay/uplink**: `deepgramApiKey`, `geminiApiKey`, `relayPort`, `relayUrl`, `publisherToken`, `viewerToken`.
- **Session-affecting changes** (audio sources, STT model, translation model, languages, translate/badges toggles) bounce the session without rotating the link; language/toggle changes also flow into a live uplink immediately.
- **Output target** changes apply instantly, no restart.
- Clearing a secret field in the UI writes an explicit empty string so it really clears.

## Editing by hand

Stop the session and quit the app (tray → Quit) before editing `config.json` — the app rewrites the file on save and on migration. Keep JSON valid; unknown keys are tolerated but wrong-typed known keys can break startup.
