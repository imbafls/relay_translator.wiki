# Hosted Relay

The relay the app claims a room on when you press
`SETTINGS` → `WHO CAN OPEN IT` → `GET AN ADDRESS THAT WORKS ANYWHERE →`.

A Cloudflare Worker with **one Durable Object per streamer**, in
`apps/hosted-relay/`. It answers on **`textrelay.cc`** — the apex, because it
serves the landing page at `/` and the viewer at `/watch/<token>`, and the
viewer link is the most-shared thing this project makes. `relay.supr.systems`
still answers, deliberately: rooms claimed before the move keep working, and the
app changes names when a release changes `HOSTED_RELAY_URL`, not when a deploy
happens. The `workers.dev` name stays up as a fallback.

## Why it exists

`packages/relay` is single-tenant by construction — one publisher slot, one flat
viewer map, one global set of languages. A second streamer connecting evicts the
first. That is not a configuration problem; the program cannot serve two people.
See [[Relay Server]].

A Durable Object gives you those three globals per room for free, so isolation
stops being something to enforce and becomes structural.

## What it deliberately does not do

- **No speech recognition.** None.
- **No translation.** None.
- **No API keys.** It holds none, so it has no per-user API cost.
- **No audio.** A non-string frame is dropped; only text crosses it.
- **No copy.** It forwards captions to whoever is connected and keeps nothing
  but the room's own small record.

The uplink carries **finished** captions. Your PC did the transcription and the
translation, on your own Deepgram and Gemini keys. That is the whole reason this
is cheap to run.

## Claiming a room

```
POST https://textrelay.cc/claim
-> { "publisherToken": "p1_...", "viewerToken": "v1_..." }
```

No account and no body. The room id is minted by the server, so a caller cannot
choose one and squat on somebody else's. The desktop app calls this for you and
stores both tokens; you never see them.

`POST /claim` is rate limited by a Cloudflare rate-limit binding — 5 per 60 s,
keyed on `CF-Connecting-IP`, checked before any room id is minted so a refused
claim wakes no Durable Object. Know what that buys: measured against the
deployed service on 2026-09-06, **the 25th sequential claim was the first to be
refused.** That is the documented behaviour of the API, which Cloudflare
describes as permissive and eventually consistent, with counters cached per
location. It caps sustained abuse; it does not stop a burst.

## Tokens

```
p1_<rid>_<secret>    publisher - the uplink and the admin routes
v1_<rid>_<secret>    viewer    - the token in a /watch/<token> link
```

`rid` is 16 characters of `[a-z0-9]` and is public: it appears in the object
name and in logs, and knowing it grants nothing. `secret` is 32 hex characters
and is a bearer credential.

Both secrets are **stored random values, not derived**, which is what makes
rotation real: `POST /admin/rotate-viewer-token` mints a new viewer secret and
closes every viewer socket with 4410, and old links are dead. An HMAC over a
fixed room id could not do that without invalidating every room sharing the key.

**The room id comes out of the token, never out of the path**, so there is no
way to address a room you hold no credential for. Tokens stay inside
`[A-Za-z0-9_-]` and contain no dot — both are load-bearing, because
`packages/relay/src/server.ts` and `packages/viewer/public/app.js` each match
`/watch/([A-Za-z0-9_-]+)`, and the dot is how a filename is told from a token.

## Routes

| Route | Auth | Behaviour |
| --- | --- | --- |
| `POST /claim` | none, rate limited | Mints a room; answers with both tokens |
| `GET /health` | optional `?token=` | `{ok, live, viewers}` — per room with a token, a liveness answer for the service without one |
| `GET /admin/viewer-token` | Bearer publisher token | Current `{viewerToken}` |
| `POST /admin/rotate-viewer-token` | Bearer publisher token | Rotate; closes every viewer socket (4410) |
| `GET /` and `/watch` | none | Landing page |
| `GET /watch/<token>` | none for the page | Viewer page; the token is checked when its script opens the socket |
| `GET /updates/latest.yml` | none | The release feed the landing page reads, served same-origin |
| `GET /download` | none | 302 to the installer named in that feed |
| `/ws/uplink?token=` | publisher | One publisher per room; a second evicts the first (close 4409) |
| `/ws/viewer?token=` | viewer | Captions out. **No viewer limit** |

Plain HTTP is redirected to HTTPS in the Worker itself — a viewer token in a
cleartext request line is the credential handed to the network. WebSocket
upgrades and loopback are left alone: an upgrade cannot follow a 301, and
`wrangler dev` has no certificate to redirect to.

A bad credential, or a room that no longer exists, is refused **after** the
upgrade with a `4401` close rather than an HTTP status. The desktop client stops
retrying on a close code, and treats an HTTP failure as a transport error it
retries forever.

## One publisher, unlimited viewers

The room evicts a second publisher, exactly as the single-tenant relay did.
Viewers are not limited at all — that is the reason to claim an address rather
than serve from your own PC, where the local relay allows one viewer per token.
See [[Sharing The Link]].

## Hibernation is the design, not an optimisation

Cloudflare bills a Durable Object for wall-clock duration while it holds an
accepted WebSocket. A room resident through a four-hour stream would be billed
for four hours of compute to forward some text. Hibernation evicts the object
between messages, so it is billed only when it runs.

The consequence is the thing most likely to bite: **eviction is normal and
mid-stream, and every deploy evicts every room.** Nothing a viewer depends on
may live in an instance field — `languages`, `translates`, `since` and `live`
are read from storage on every wake. A field would pass local testing perfectly
and blank every live overlay the first time the service was redeployed.

## Cost, measured

One room held live for 22 minutes with an uplink and a viewer, publishing 527
captions (one every 2.5 s), read back from the GraphQL analytics API on
2026-09-06:

| per hour of live room | measured |
| --- | --- |
| captions | 1,436 |
| billed requests | 1,597 |
| billed duration | **3.83 GB-s** |
| active time | 30 s |

An idle hour on the same account was 0.04 GB-s, so essentially all of that is
the room.

Hibernation works, and works well enough that duration stopped being the
question: 3.83 GB-s/hr against the free plan's 13,000 GB-s/day is about 3,400
room-hours a day.

**The binding constraint is requests, not duration.** Every inbound WebSocket
message on a hibernating object is a billed request, so a caption is a request.
At 1,597/hr against the free plan's 100,000/day that is about **63 room-hours a
day** — two or three people streaming a full evening. Duration allows fifty
times more. On the Workers Paid plan the included 1M requests/month is roughly
626 room-hours, and past that the whole cost is about **29 cents per 1,000
room-hours**. The lever that would move that number is batching or debouncing
captions, not anything about hibernation.

Reproduce with `scripts/measure-cost.cjs` then `scripts/read-cost.cjs`, which
print the exact window to query.

## Which rooms are removed

The rule is lopsided on purpose, because the two kinds of room are not alike.

- **A room somebody has used is kept for ever.** Its viewer token may be sitting
  in someone's messages. Deleting it would break a link its owner believes
  works, silently, at a time they did not choose. An idle room costs nothing,
  because the billing is per request.
- **A room nobody has ever touched is removed thirty days after it was
  claimed.** That is a test, a measurement, a mistake or an abuse.

"Used" means **any authenticated touch**: a publisher connecting, a viewer
connecting, or the owner reading or rotating the viewer token. A viewer link
works from the moment the room is claimed, so sharing it before the first stream
is the ordinary way to use this — an earlier definition of "a publisher
connected" would have deleted a link its owner had already handed out. The touch
is recorded once, so a room costs one extra write in its life rather than one
per reconnect. An open socket when the alarm fires counts as use on its own.

## Deploying

Pinned to one Cloudflare account in `wrangler.toml`. `wrangler` is fetched on
demand rather than added to the workspace, so `pnpm install --frozen-lockfile`
in CI is untouched.

```powershell
pnpm deploy:hosted
node apps/hosted-relay/scripts/verify-deploy.cjs    https://textrelay.cc
node apps/hosted-relay/scripts/verify-isolation.cjs https://textrelay.cc
```

**Run both verify scripts after any deploy.** They reach the Durable Object
runtime, which the unit tests cannot.

- `verify-deploy` — 14 checks: the uplink handshake, a viewer joining mid-stream
  and receiving the state it missed, captions arriving with their segment id
  intact, the viewer count reaching the uplink, per-room `/health`, 4401 on a
  bad credential for either role, and rotation actually killing the old link. It
  claims its own room each run, because reusing a fixture makes a successful
  rotation look like a failure.
- `verify-isolation` — 9 checks with two streamers at once: both uplinks stay
  up, each viewer gets its own room's languages, neither room's captions reach
  the other, one room's secret cannot open another, and each room counts only
  its own viewers.

The Worker serves the viewer page straight from `packages/viewer/public`, so
deploying from a dirty tree publishes whatever is in it. That is how the live
page once ended up four fixes behind the repo.

Two failures only deploying could catch, both fixed and both worth knowing
about. Cloudflare serves any path matching an asset **before** the Worker runs,
and its directory-index handling answered `/` with the viewer page instead of
the landing page; `run_worker_first = true` fixes it. And a socket for a room
that does not exist answered HTTP 404, which the uplink client retries forever;
an unknown room now refuses with a 4401 close, which is what stops the client.

Unit tests live in `apps/hosted-relay/test/` and cover routing, the
token-versus-filename disambiguation, traversal refusal, the token round-trip,
malformed-token rejection, constant-time comparison, and the reap rule.

## Still open

- **An unexplained viewer socket, seen once.** The first room the desktop app
  attached to reported one viewer with nothing watching; a room claimed after
  the domain change reported zero from the same app, so it was that object
  rather than the service. Cosmetic — the number only appears in the app's own
  readout — but it was never explained.

## Related

- [[Sharing The Link]] — the user-facing side of claiming a room
- [[Relay Server]] — the single-tenant relay, and running one yourself
- [[Architecture]] — the wire protocol the uplink speaks
