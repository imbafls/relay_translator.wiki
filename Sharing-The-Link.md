# Sharing The Link

Everything on this page is about one URL — the address you send to whoever is
reading. They open it in a browser and the captions appear. There is nothing
else on their side: no app, no install, no account, no sign-in.

This is the wiki's version of part two of the repo's user guide,
[`docs/GUIDE.md`](https://github.com/imbafls/relay_translator/blob/master/docs/GUIDE.md).

## Who it is for

Two things people use this for. Someone who is deaf or hard of hearing, or who
is in another room, or on a call they cannot hear well, reads what is being said
on a phone. Or a friend who does not speak your language reads the translation
while you talk. In both cases the reader does nothing but open a link, and the
whole setup is on your machine.

## A fresh install is LAN-only, by construction

The desktop app runs its own relay on your PC. That serves anyone on the same
wifi, and an OBS browser source on the same machine. **A phone on mobile data,
or in another house, cannot reach it.** That is the default, not a fault and not
a misconfiguration.

The app says so in two places, in the same words:

- `04 OUTPUT` in the signal chain reads `THIS NETWORK ONLY` and
  `ONE DEVICE AT A TIME`.
- `SETTINGS` → `WHO CAN OPEN IT` reads `THIS NETWORK ONLY`.

If someone reports that the link will not open, look at those two chips before
anything else.

## The two states

`WHO CAN OPEN IT` in `SETTINGS` has one line that tells you which world you are
in:

| Status | What it means |
| --- | --- |
| `THIS NETWORK ONLY` | The link is served from your PC. Same wifi only, one device at a time. |
| `ANYONE WITH THE LINK` | You hold a room on the hosted relay. The link opens from any network, for as many people as you like. |
| `ADDRESS NOT ACCEPTED` | The stored address is no longer accepted — the uplink came back with an error. The claim button reappears so you can get a new one. |

## Getting an address that works anywhere

One press, and nothing to type.

1. Press `SETTINGS` at the bottom right, or hold Ctrl and press comma.
2. Find `WHO CAN OPEN IT` in the left-hand column.
3. Press `GET AN ADDRESS THAT WORKS ANYWHERE →`.

The note beside the button reads `ASKING FOR A ROOM...` and then `READY`. The
status changes to `ANYONE WITH THE LINK`, and the button disappears — there is
nothing left to press, and claiming a second room would orphan a link you may
already have sent.

Under the surface this is a `POST /claim` to the hosted relay at
`textrelay.cc`. It answers with a publisher token and a viewer token, and the
app stores both itself. No relay URL to paste, no token to copy. See
[[Hosted Relay]] for what that service is and what it does not do.

Pointing the app at a relay you run yourself is the other way to leave your
network, and it lives under `SETTINGS` → `ADVANCED` (which ships shut). See
[[Relay Server]].

## Sending it

1. Press `✕ BACK TO STAGE`.
2. Press `START SESSION`. The badge at the top right changes from `STANDBY` to
   `ON AIR`.
3. In the footer beside `LINK`, check that `PHONE` is selected rather than
   `OBS`. The `OBS` choice hands you the local overlay URL with `?obs=1` on the
   end, which is not what you want on a phone.
4. Press `COPY`, and send it the way you would send anything else.

The link shown on screen has its middle replaced by dots. Click it to read it
in full; it re-hides itself after twenty seconds. `COPY` always copies the real
one.

`SETTINGS` → `VIEWER LINK` decides whether that link survives. `New each
session` mints a fresh one every time you press `START SESSION`, so yesterday's
link is dead. `Fixed` keeps one alive, which is what an OBS browser source
needs and what a friend who reads along every evening wants.

## What the person reading sees

A dark page filled with captions, a badge at the top reading `ON AIR` while you
are talking and `OFF AIR` when you stop, and a session clock.

At the top right is a button marked `AA`. It opens a display panel that belongs
to their device alone: size, font (Verdana among them, which many people find
easiest to read), alignment, how many lines stay on screen, colours,
timestamps, text shadow, and four one-press themes. With translation on there
are also **Show original** and **Show translation**, so they can hide either.

The footer of that panel reads `SAVED ON THIS DEVICE`, which is literal. Their
choices are stored in their own browser and change nothing on your screen or on
anyone else's — your OBS overlay and their phone can look completely different.
`RESET` puts it back. Full detail on [[Outputs and Viewers]].

## The link is the only credential

There is no password, no expiry and no check on who opens it. Anyone holding
the link can read everything said while a session is running — and on a `Fixed`
link, on later days too.

- Send it privately, to the person who needs it, the way you would send a
  password.
- Keep it off screen in a stream, a screenshot or a shared call. That is why
  the app masks it in the footer.
- If it gets out, replace it.

## `NEW` replaces the link

`NEW`, beside `COPY` and `OPEN` in the footer, mints a fresh link and
disconnects everyone on the old one immediately. Send the new link to whoever
should still have it.

Because that costs somebody something, the button arms before it fires: with
people reading, the first press turns it into `SURE?` and the log says how many
are connected. It disarms itself after five seconds. With nobody watching there
is nothing to lose, and the first press fires. The tray menu offers the same
thing as **Rotate viewer link**.

## One device at a time — on the local relay only

The app's own relay keys viewers by token, so a second device opening the same
link kicks the first. An OBS browser source counts as a viewer on that same
token, so on a LAN-only setup a phone and an overlay fight each other.

**Claiming an address removes the limit.** The hosted relay broadcasts to as
many viewers as you like, so phones can go there while OBS keeps the local link
to itself. This is one of the two reasons to claim an address; reaching a phone
that is not on your wifi is the other.

## When the reader's page says the link ended

The panel they get depends on why, and the difference matters because the
action differs:

| What they see | Why | What to do |
| --- | --- | --- |
| `SOMEONE ELSE IS READING` — "Someone else opened this link." | Another device took the link on the local relay. Nothing was stopped and no new link was made. | `TRY AGAIN` takes it back, and disconnects them. Claim an address to stop this happening. |
| `THIS LINK HAS ENDED` — "A new link was made." | The link was rotated with `NEW`, or by the tray. | Trying again cannot help. Send them the current link. |
| `THIS LINK HAS ENDED` — "The session was stopped, or a new link was made." | The session stopped, or the relay does not recognise the token. | Start a session, then send the current link. |

Their display settings and the count of lines they had are kept in every case.

## Related

- [[Outputs and Viewers]] — the viewer page itself, the OBS overlay, display settings
- [[Hosted Relay]] — what `textrelay.cc` is, and what it deliberately does not do
- [[Relay Server]] — running a relay of your own instead
- [[Troubleshooting]] — when nothing opens at all
