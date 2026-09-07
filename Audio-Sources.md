# Audio Sources

Relay captures 16 kHz, 16-bit PCM — one channel per source, up to **three sources at once**, each transcribed on its own channel.

## Source types

| Source | How it works |
| --- | --- |
| `Default microphone` | Standard mic capture. Echo cancellation, noise suppression and auto-gain are all **off** (raw voice for the STT). |
| `System audio (game + comms)` | **Windows loopback capture** of the default output device — no stereo-mix fiddling. Works only in the Electron app on Windows; the capture prompt is auto-approved. Video from the capture is discarded immediately. |
| Any specific input device | Every enumerated audioinput is selectable by name (e.g. an Elgato Wave Link mix). `RESCAN` in 01 SOURCE refreshes the list. |

Loopback follows the *default* output device — route the voice chat (or the game) to the device you also game on if you want it captioned.

## More than one source, and speaker tags

`01 SOURCE` shows one picker, then a `+` row beneath it. Fill the second slot and a third `+` row appears; three is the cap (`MAX_CAPTURE_CHANNELS`). A common arrangement is mic + system audio, to caption your own callouts *and* the voice chat.

- With one source there is no tag at all — there is nobody to tell it apart from. The 01 SOURCE meta reads `MIC` or `SYSTEM` instead.
- With two or more, every caption row carries a condensed uppercase tag. The defaults are **`YOU`** for the first slot and **`CHAT`** for the second, with a system source always taking `CHAT` wherever it sits. The third slot has no role worth guessing and defaults to **`CH3`**. See `speakerTags()` in `packages/shared/src/index.ts`.
- Roles follow the **slot**, not the device kind. A virtual chat mix enumerates as a microphone exactly like a headset does, so the kind cannot tell "me" from "the others".
- Every slot's tag can be renamed, up to **12 characters**, and given its own colour: `SETTINGS` → `SPEAKER NAMES`, one row per filled slot showing which device it holds, a name box and a colour square. A blank box keeps the slot default. The defaults are three distinct colours, so three speakers stay distinguishable when the names are similar.
- **Names and colours are locked while a session is live** — they travel in the publisher hello, so a running session cannot pick up a change. The panel greys the boxes and says so. Stop, change, start again.
- Tags appear on the desktop stage, the phone viewer and the OBS overlay. On OBS the tag stacks above the line at a smaller size. The colour is carried per caption, so it is the tag colour that separates three speakers at a glance.
- Interim rows are per channel, so **one cursor per source** can blink at once.
- All streams are merged into one audio graph and share a clock; each source is downmixed to mono into its own merger input, channel 0 being the first slot.

With Deepgram and more than one source, the connection runs `multichannel=true` — **every channel is billed**. Two sources cost twice as much per minute as one, three cost three times.

## Elgato Wave Link routing (multi-source testing)

Only Wave Link **mixes** become Windows recording devices — individual channels do not:

- `Microphone FX` = your voice (source 1).
- `Chat Mix` = **your** mic going *out* to other people — not the other voices.
- `Voice chat` = the channel carrying Discord/Riot audio, routed into `Personal Mix` alongside Game, Music, Browser and System.
- `Stream Mix` = mic + Browser — selecting it as source 2 makes **both channels transcribe the same voice**, which reads as "the second source is broken".

To caption the other people cleanly, create a Wave Link mix containing only the Voice chat channel and select that as the second source.

## While live

- 01 SOURCE turns into a 12-segment **level meter** (dB-scaled, peak decay); the meta line and `RESCAN` are hidden.
- Chain selects are disabled; changes to sources bounce the session (stop + restart, viewer link survives).
- If a device disappears mid-session its tag is shown struck through as `<TAG> LOST` and the `LOG` names it — the other sources carry on. If the last one goes, the session stops with `every audio source disconnected`.
- Audio captured while the relay connection is down is **dropped** (not buffered).
- A zero-gain sink keeps the capture graph pulling while the app window is hidden, so tray-minimised sessions don't lose audio.

## Devices that go away between sessions

While idle, a configured source whose device is no longer enumerated is dropped from the config and named in the `LOG` by slot number. Without that, START would keep trying to open a device that is not there while the picker showed nothing wrong.
