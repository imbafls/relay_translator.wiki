# Audio Sources

Relay captures 16 kHz, 16-bit PCM — one channel per source, up to **two sources at once**, each transcribed on its own channel.

## Source types

| Source | How it works |
| --- | --- |
| `Default microphone` | Standard mic capture. Echo cancellation, noise suppression and auto-gain are all **off** (raw voice for the STT). |
| `System audio (game + comms)` | **Windows loopback capture** of the default output device — no stereo-mix fiddling. Works only in the Electron app on Windows; the capture prompt is auto-approved. Video from the capture is discarded immediately. |
| Any specific input device | Every enumerated audioinput is selectable by name (e.g. an Elgato Wave Link mix). `RESCAN` in 01 SOURCE refreshes the list. |

Loopback follows the *default* output device — route the voice chat (or the game) to the device you also game on if you want it captioned.

## Two sources and speaker tags

Add a second source with the `+` row under 01 SOURCE (e.g. mic + system audio to caption your own callouts *and* the voice chat).

- Every caption row carries a condensed uppercase tag: **`YOU`** (first source) / **`CHAT`** (second source); two microphones become **`A`** / **`B`**.
- Roles follow the **slot**, not the device kind — system audio always plays the "others" role wherever it sits. (A virtual chat mix enumerates as a microphone, so kinds can't tell the two apart.)
- Tags appear on the desktop stage, the phone viewer and the OBS overlay (on OBS the tag stacks above the line at half size). The other speaker's tag gets its own colour in the viewer.
- Interim rows are per channel, so **two cursors** can blink at once.
- Both streams are merged into one audio graph and share a clock; channel 0 is the first source.

With Deepgram and two sources, the connection runs `multichannel=true` — **both channels are billed**.

## Elgato Wave Link routing (two-source testing)

Only Wave Link **mixes** become Windows recording devices — individual channels do not:

- `Microphone FX` = your voice (source 1).
- `Chat Mix` = **your** mic going *out* to other people — not the other voices.
- `Voice chat` = the channel carrying Discord/Riot audio, routed into `Personal Mix` alongside Game, Music, Browser and System.
- `Stream Mix` = mic + Browser — selecting it as source 2 makes **both channels transcribe the same voice**, which reads as "the second source is broken".

To caption the other people cleanly, create a Wave Link mix containing only the Voice chat channel and select that as the second source.

## While live

- 01 SOURCE turns into a 12-segment **level meter** (dB-scaled, peak decay).
- Chain selects are disabled; changes to sources bounce the session (stop + restart, viewer link survives).
- Audio captured while the relay connection is down is **dropped** (not buffered).
- A zero-gain sink keeps the capture graph pulling while the app window is hidden, so tray-minimised sessions don't lose audio.
