# Outputs and Viewers

`04 OUTPUT` chooses where captions appear: **Phone**, **OBS**, or **Both**. Both viewers are the same web page served by the relay — the phone view is the full caption history, the OBS view (`?obs=1`) is a transparent overlay with only the latest subtitle pair.

## The viewer link

```
http://<lan-ip>:8787/watch/<token>          (embedded relay, LAN)
https://relay.example.com/watch/<token>     (hosted relay)
```

- **The link is the token.** Whoever has it can watch; the page itself loads for any path, but the WebSocket underneath is token-gated.
- `COPY` / `OPEN` / `NEW` in the footer: `NEW` **rotates** the token, instantly kicking every old viewer.
- **One device per link** — opening the same link on a second device kicks the first ("another device opened this link").
- Link modes ([[Desktop App Guide]]): `unique` mints a fresh link per session; `fixed` keeps it stable across sessions. Rotate deliberately to kick everyone off.
- Viewers who are kicked see the **ended screen** ("THIS LINK HAS ENDED") with a `TRY AGAIN` button and their `N LINES SAVED`; their display settings are kept.

## Phone view

Mobile-friendly dark UI: status pill (`ON AIR` / `OFF AIR` / `RECONNECTING`), `EN → VI` language label, session clock counted from when the stream went live, and the last few caption lines bottom-aligned. Original and translation sit on the same row; the newest line is highlighted, interim lines show a blinking amber cursor. Speaker tags (`YOU`/`CHAT`) are coloured per speaker. Hovering/long-pressing a finished caption shows "X.Xs behind".

When the session stops, the page switches to `○ OFF AIR · ENDED HH:MM` with `TRY AGAIN` and `N LINES SAVED` — the connection drop itself just flips the pill.

## OBS overlay (`?obs=1`)

Add a **Browser source** in OBS pointing at the link with `?obs=1` appended (1920×1080 recommended).

- Transparent background, bottom-left with 120 px inset, 8 px amber bar, text shadow built in.
- Only the **latest** subtitle pair shows: original ~34 px, translation ~46 px (both scale with the viewer's size setting).
- Theme defaults to `OBS clear` (fully transparent); `OBS black` adds a translucent backdrop behind the row.
- The settings button is hidden in OBS mode unless you add `?settings=1`.

## Display settings (the `AA` button)

Tap `AA` on the phone view for the full-page display panel with a live preview:

| Setting | Range / options |
| --- | --- |
| Theme | Dark / Light / OBS black / OBS clear (picking one applies its colours) |
| Size | slider 14–40 px (default 18) |
| Show original / Show translation / Timestamps / Text shadow | toggles |
| Font | Relay (Archivo) / System default / Verdana / Georgia / Monospace (Martian Mono) / Impact |
| Alignment | Left / Center |
| Lines kept | 3–15 (default 8) |
| Colors | Text / Accent / Background pickers |

`RESET` restores defaults. Everything persists in `localStorage` on the viewer's device (`relay-style-v2`) — "SAVED ON THIS DEVICE". The OBS overlay honours the same settings.

## Reconnection

Viewers auto-reconnect every 2 s after an abnormal disconnect, show `RECONNECTING` in the header, and reconnect immediately when the tab becomes visible again. A malformed link shows `BAD LINK`.

## Which output needs what

| Output | Needs a relay? | Notes |
| --- | --- | --- |
| OBS | **No** | Served entirely from this PC over the embedded relay's local port |
| Phone (same Wi-Fi) | Embedded relay only | Windows Firewall must allow inbound on port 8787 |
| Phone (internet) | Hosted relay or tunnel | Set `KEYS → RELAY URL`; see [[Relay Server]] |
