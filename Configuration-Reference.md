# Configuration Reference

## Where things live

| File | Location | Contents |
| --- | --- | --- |
| `config.json` | `%APPDATA%\callout-relay\` (override: `CALLOUT_RELAY_DATA` env; non-Windows: `~/.config/callout-relay`) | All settings + API keys |
| `config.json.bak` | same dir | The last copy that parsed. Written before every save, and used if the live file is unreadable |
| `relay-state.json` | same dir | `publisherToken` + `viewerToken` — keeps viewer links stable across restarts |
| `models\<model-id>\` | same dir | Downloaded local speech models (+ `models\local-vad-silero\` for the silero VAD every offline model needs) |
| `.env` | repo root (dev), or beside the relay binary | `DEEPGRAM_API_KEY`, `GEMINI_API_KEY` fallbacks |

Environment fallbacks: `DEEPGRAM_API_KEY` and `GEMINI_API_KEY` are used when the config has no key, and they are applied on the read path only — they are never written into `config.json`, so clearing a key in `SETTINGS` really clears it. Relay token resolution order is **explicit opts → env (`RELAY_PUBLISHER_TOKEN` / `RELAY_VIEWER_TOKEN`) → state file → newly generated**. Unknown config keys are preserved across versions (forward-compatible), and old layouts are migrated automatically (pre-0.3 `obsOverlay` → `output`; pre-0.4 saved-key → `setupDone`). Saves are written to a temp file and renamed over the top, so a crash mid-write cannot leave torn JSON.

## config.json schema

```json
{
  "stt": "deepgram-nova-3",
  "translation": "gemini-3.1-flash-lite",
  "sources": ["default-mic", "system-loopback"],
  "sourceLabels": ["", "", ""],
  "sourceColors": ["", "", ""],
  "audioSource": "default-mic",
  "audioSource2": "system-loopback",
  "languages": { "source": "en", "target": "vi" },
  "translationEnabled": false,
  "showLatency": true,
  "profanityFilter": true,
  "linkMode": "unique",
  "autoUpdate": true,
  "output": "phone",
  "setupDone": true,
  "lastSeenVersion": "0.5.10",
  "relayPort": 8787
}
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `stt` | string | `deepgram-nova-3` | STT model id (cloud or `local-*` — [[Speech Models]]) |
| `translation` | string | `gemini-3.1-flash-lite` | Gemini model id ([[Translation]]) |
| `sources` | string[]? | *(derived)* | **The authoritative source list**, in slot order, at most 3. Each entry is `default-mic`, `system-loopback` or a device id |
| `sourceLabels` | string[]? | *(unset)* | Speaker name per slot, parallel to `sources`, 12 characters max. Blank means "use the slot's default tag" |
| `sourceColors` | string[]? | *(unset)* | `#rrggbb` per slot, parallel to `sources`. Blank uses the built-in colour for that slot; anything that is not plainly `#rrggbb` is dropped |
| `audioSource` | string | `default-mic` | **Deprecated**, superseded by `sources`. Still written and still read as a fallback |
| `audioSource2` | string? | *(unset)* | **Deprecated**, superseded by `sources` |
| `languages` | `{source, target}` | `{en, vi}` | Language codes — en vi es pt fr de ru ja ko zh th id |
| `translationEnabled` | boolean | `false` | Gemini translation on/off (starts off) |
| `showLatency` | boolean | `true` | Latency badges on viewer captions (`SHOW LATENCY BADGES`) |
| `profanityFilter` | boolean | `true` | Masks profanity in the source captions sent to viewers (`HIDE SWEARING`). The app's own console keeps the words as heard, and the translated line is not filtered |
| `linkMode` | `unique` \| `fixed` | `unique` | Fresh viewer link per session vs stable link |
| `autoUpdate` | boolean | `true` | Background update checks (manual `CHECK` still works) — [[Updates]] |
| `updateFeedUrl` | string? | *(unset)* | Static dir serving `latest.yml` + installer; blank = the packaged GitHub release feed |
| `obsOverlay` | boolean | `false` | **Deprecated** (pre-0.3), superseded by `output` |
| `output` | `phone` \| `obs` \| `both` | `phone` | Where captions show |
| `setupDone` | boolean | `false` | First-run wizard completed (re-runnable from `SETTINGS` or the tray) |
| `lastSeenVersion` | string? | *(unset)* | The version whose changelog has already been shown. Absent means a fresh install, which is how "never run before" is told from "updated since last run" |
| `deepgramApiKey` | string? | — | Secret; never synced or shipped |
| `geminiApiKey` | string? | — | Secret |
| `relayUrl` | string? | *(unset)* | Remote relay `ws(s)://host`; empty = the embedded relay only |
| `relayPort` | number | `8787` | Embedded relay port |
| `publicBaseUrl` | string? | *(unset)* | Viewer-link base override for tunnels (ngrok/cloudflared) |
| `publisherToken` | string? | — | Remote-relay publish token (the embedded relay manages its own) |
| `viewerToken` | string? | — | Remote-relay viewer token override |

`relayUrl` and `publisherToken` are normally written for you. `SETTINGS` → `WHO CAN OPEN IT` → `GET AN ADDRESS THAT WORKS ANYWHERE` claims a room on the hosted relay and stores both. The claim itself returns only those two: the viewer token is then pulled from the relay's `/admin/viewer-token` with the publish token and cached in `viewerToken`, so the relay stays the one authority for it. The fields under `ADVANCED` exist for pointing the app at a relay you run yourself — see [[Relay Server]].

## How the source list resolves

`resolveSourceIds()` in `packages/shared/src/index.ts` is what every layer reads:

- `sources` wins whenever it is a usable list. Otherwise the deprecated `audioSource` / `audioSource2` pair is folded in. That order matters: the pair is what an older config carries, so preferring it would silently drop a third source on upgrade.
- Blank entries are dropped, a device named twice is collapsed to one, and entries that are not strings are ignored rather than coerced.
- The list is capped at three (`MAX_CAPTURE_CHANNELS`), so nothing ends up with more.
- If nothing usable is left, the answer is `["default-mic"]`.

Every save writes both shapes: `sources` normalised, and `audioSource` / `audioSource2` set from its first two entries so an older build still reads something sensible. A patch that names only the legacy pair is treated as naming slots 0 and 1 — a third source already configured survives it.

Speaker tags come from `speakerTags()`: `YOU` and `CHAT` for the first two slots, `CH3` for a third, with `sourceLabels` overriding per slot. See [[Audio Sources]].

## Port validation and rollback

`relayPort` goes through `validRelayPort()` before anything is written: it must be an **integer between 1024 and 65535**. Below 1024 needs privileges the app does not have and should not ask for. `SAVE` refuses a value outside that range and says so in the log rather than persisting it — the input's `min` and `max` attributes are inert, because there is no form and nothing calls `checkValidity()`.

If a valid-looking port still cannot be bound, the config has already been written by the time the relay restart fails. `relayRollbackPatch()` puts the relay-shaped fields back to what they were and the relay is restarted on the previous settings, so a port that is already in use does not become the saved port. Only the relay fields are reverted — the same save can carry a language change, and reverting that too would be its own bug. A field that was *cleared* comes back as `""` rather than `undefined`, because a merge skips `undefined` and the bad value would simply stay.

## Live-apply behaviour

- **Config keys that restart the relay and the uplink** (`RELAY_CONFIG_KEYS`): `deepgramApiKey`, `geminiApiKey`, `relayPort`, `relayUrl`, `publisherToken`, `viewerToken`.
- **Session-affecting changes** — the source list, speaker names and colours, the STT model, the translation model, the languages, and the translate / badges / swearing toggles — bounce the session without rotating the link. Language and toggle changes also flow into a live uplink immediately.
- **`HIDE SWEARING`, `SHOW LATENCY BADGES` and `SPEAKER NAMES` cannot be changed while live.** They travel in the publisher hello, so a running session cannot pick up a change to any of them. The controls are disabled and the panel says why. Stop the session, change them, start again.
- **Output target** and `VIEWER LINK` mode apply instantly, no restart.
- Clearing a secret field in the UI writes an explicit empty string so it really clears.

## Editing by hand

Stop the session and quit the app (tray → Quit) before editing `config.json` — the app rewrites the file on save and on migration. Keep JSON valid; unknown keys are tolerated, but wrong-typed known keys can break startup. A `languages` value that is not an object with two string fields is repaired to the default on the way in, and a file that does not parse falls back to `config.json.bak` before it falls back to defaults.
