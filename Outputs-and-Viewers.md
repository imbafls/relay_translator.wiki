# Outputs and Viewers

`04 OUTPUT` chooses where captions appear: **Phone**, **OBS**, or **Both**. Both viewers are the same web page served by a relay — the phone view is the full caption history, the OBS view (`?obs=1`) is a transparent overlay with only the latest subtitle pair.

## The viewer link

```
http://<lan-ip>:8787/watch/<token>       (embedded relay, this network only)
https://textrelay.cc/watch/<token>       (hosted relay, opens anywhere)
```

- **The link is the token.** Whoever has it can watch; the page itself loads for any path, but the WebSocket underneath is token-gated.
- The footer's `LINK` switch chooses which URL you are looking at: `PHONE` gives the hosted link if you have claimed a room and the plain local one otherwise, `OBS` always gives the local link with `?obs=1`.
- `COPY` / `OPEN` / `NEW` in the footer: `NEW` **rotates** the token, instantly disconnecting every old viewer. With people reading, the first press turns the button into `SURE?` and says how many are connected; it disarms itself after five seconds.
- Link modes (`SETTINGS` → `VIEWER LINK`): `New each session` mints a fresh link every time you press `START SESSION`; `Fixed` keeps it stable across sessions, which is what an OBS browser source needs.
- Getting a link that opens outside your network is one press — `SETTINGS` → `WHO CAN OPEN IT` → `GET AN ADDRESS THAT WORKS ANYWHERE →`. See [[Sharing The Link]].

## Phone view

Mobile-friendly dark UI: status pill (`ON AIR` / `OFF AIR` / `RECONNECTING`), an `EN → VI` language label (the source language alone when translation is off), a session clock counted from when the stream went live, and the last few caption lines bottom-aligned. Original and translation sit on the same row; the newest line is highlighted, interim lines show a blinking amber cursor. Speaker tags (`YOU` / `CHAT` / `CH3`, or whatever they were renamed to under `SETTINGS` → `SPEAKER NAMES`) are coloured per speaker. Hovering or long-pressing a finished caption shows "X.Xs behind".

When the session stops, the page switches to `○ OFF AIR · ENDED HH:MM` with `TRY AGAIN` and `N LINES SAVED` — a connection drop on its own only flips the pill.

### The ended panel says why

The wording depends on the reason the relay sent with the disconnect, because the action differs:

| Heading | Sentence | What it means |
| --- | --- | --- |
| `SOMEONE ELSE IS READING` | "Someone else opened this link." | Another device took the link. `TRY AGAIN` takes it back, and disconnects them. |
| `THIS LINK HAS ENDED` | "A new link was made." | The token was rotated. Trying again cannot help; they need the current link. |
| `THIS LINK HAS ENDED` | "The session was stopped, or a new link was made." | Everything else, including a token the relay does not recognise. |

Display settings and the saved-line count survive all three.

## OBS overlay (`?obs=1`)

Add a **Browser source** in OBS pointing at the link with `?obs=1` appended (1920×1080 recommended). The footer's `OBS` link choice hands you that URL directly.

- Transparent background, bottom-left, inset scaling with the source size (`max(24px, 6.25vw)` across, `max(24px, 7.4vh)` down — 120 px and 80 px at 1920×1080), 8 px amber bar, text shadow built in.
- Only the **latest** subtitle pair shows: original ~34 px, translation ~46 px (both scale with the viewer's size setting).
- Theme defaults to `OBS clear` (fully transparent); `OBS black` adds a translucent backdrop behind the row.
- The `AA` button is revealed on hover rather than hidden. A browser source only receives hover while its Interact window is open, so it stays out of the broadcast and is one mouse-move away.
- `&settings=1` pins that HUD on screen instead of waiting for hover. `SETTINGS` → `CAPTION APPEARANCE` → `OPEN CAPTION VIEW →` opens the current link with `settings=1` already appended.
- `&bar=0` drops the amber marker beside the caption, and collapses the column it occupied so the text is not left indented.
- The ended panel never renders in OBS mode — a dead link goes blank rather than painting `THIS LINK HAS ENDED` onto the broadcast.

## Display settings (the `AA` button)

Tap `AA` on the phone view for the full-page display panel with a live preview:

| Setting | Range / options |
| --- | --- |
| Theme | Dark / Light / OBS black / OBS clear (picking one applies its colours) |
| Size | slider 14–40 px (default 18) |
| Show original / Show translation / Timestamps / Text shadow | toggles |
| Font | Relay (Archivo) / System default / Verdana (clear) / Georgia (serif) / Monospace (Martian Mono) / Impact (bold) |
| Alignment | Left / Center |
| Lines kept | 3–15 (default 8) |
| Colors | Text / Accent / Background pickers |

`RESET` restores defaults. Everything persists in `localStorage` on the viewer's device (`relay-style-v2`) — "SAVED ON THIS DEVICE". Nothing here reaches the streamer or any other viewer, so an OBS overlay and a phone reading the same session can look completely different. The OBS overlay honours the same settings.

## Reconnection

Viewers auto-reconnect every 2 s after an abnormal disconnect, show `RECONNECTING` in the header, and reconnect immediately when the tab becomes visible again. A malformed link shows `BAD LINK`. A token the relay refuses outright arrives as a `4401` close and goes straight to the ended panel rather than sitting on `RECONNECTING` for ever.

## Which output needs what

| Output | Needs a relay? | Notes |
| --- | --- | --- |
| OBS | **No** | Served entirely from this PC over the embedded relay's local port |
| Phone (same network) | Embedded relay only | Windows Firewall must allow inbound on port 8787 |
| Phone (internet) | A hosted room, your own relay, or a tunnel | `SETTINGS` → `WHO CAN OPEN IT` → `GET AN ADDRESS THAT WORKS ANYWHERE →`; see [[Sharing The Link]] |

## One device at a time — embedded relay only

The relay inside the desktop app keys viewers by token, so a second device opening the same link disconnects the first ("another device opened this link"). An OBS browser source counts as a viewer on that same token, so on a LAN-only setup a phone and an overlay fight each other.

The hosted relay has no such limit and broadcasts to as many viewers as you like — so once you have claimed a room, phones go there while OBS keeps the local link to itself. That is one of the two reasons to claim one. See [[Hosted Relay]].
