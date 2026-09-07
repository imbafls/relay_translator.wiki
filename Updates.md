# Updates

The installed app keeps itself current — a live session is never interrupted.

## How it works

- **Cadence**: first check **15 seconds after launch**, then every **6 hours** while running.
- **Download & install**: downloads in the background and installs **on the next restart** (`autoInstallOnAppQuit`). An update never lands mid-session — pressing `RESTART & INSTALL` while live stops the session first, because "a live session would be cut off mid-sentence".
- **Feed**: by default the GitHub release feed for `imbafls/relay_translator`, from the `app-update.yml` electron-builder writes into the package. The repo is public, so this needs no configuration.
- **States surfaced** (`SETTINGS` → `UPDATES`): `CHECKING…` / `DOWNLOADING <ver> · N%` / `<ver> AVAILABLE` / `<ver> READY - RESTART TO INSTALL` / `UP TO DATE · CHECKED <time>` / `NOT CHECKED YET`. A build that cannot update itself reads `<reason> - UPDATE BY HAND`; a failed check shows the reason on its own, shortened to one line — "no release feed found", "no connection", or "feed refused the request".
- **Footer chip**: an amber `UPDATE <ver>` / `UPDATE N%` chip appears when there is something to act on. Clicking it installs when the update is ready, and otherwise opens `SETTINGS`. The tray menu carries a matching dynamic item (`Restart to update to <ver>` / `Downloading update… N%` / `Download the latest version` / `Check for updates`).

## UPDATES panel (`SETTINGS` → `UPDATES`)

`SETTINGS` is the footer button, or `Ctrl` and comma.

| Control | What it does |
| --- | --- |
| Version line | `RUNNING x.y.z` + the state line |
| `CHECK` | Manual check (disabled while checking or downloading) |
| `RESTART & INSTALL` | Only when an update is staged |
| `OPEN RELEASES` | Shown for portable and error states |
| `CHECK AUTOMATICALLY` | Toggle — off disables background checks only; `CHECK` still works |

The feed override is **not** in this panel. `UPDATE FEED` is its own field under `SETTINGS` → `ADVANCED`, alongside the relay URL, publish token, public base URL and local port. `ADVANCED` ships shut, and none of it is needed to run Relay.

## WHAT'S NEW

After the app has updated itself and restarted, a panel says what changed before you get back to the console. It is driven by `packages/shared/src/changelog.ts`, compared against `lastSeenVersion` in the config:

- `changesSince()` returns every entry newer than `lastSeenVersion`, up to and including the running version, so a jump across several releases shows all of them, newest first.
- Entries written ahead of a release are held back until the running version reaches them.
- A **fresh install** has no `lastSeenVersion` and sees nothing — there is no "what's new" for someone who has never run it. The version is recorded silently instead.
- The version is written back before the panel is dismissed, so a crash while it is open does not show it twice.

Each release has a headline and a list of lines tagged `NEW`, `FIXED` or `CHANGED`. `GOT IT` closes it for good.

## Which feeds are allowed

`isAllowedUpdateFeed()` in `packages/shared/src/index.ts` decides whether `updateFeedUrl` may be used at all:

- **unset** — the packaged GitHub feed. Allowed.
- **`https:`** — allowed.
- **`http:`** — allowed **only** for loopback (`localhost`, `127.0.0.1`, `[::1]`, `::1`), on the grounds that that is a developer serving their own build.
- anything else, including an unparseable URL — refused. The app logs `refusing update feed "<url>" - staying on the release feed` and carries on against the release feed.

The reason is that this build is **not code-signed**. `apps/standalone/package.json` sets no `publisherName` and ships no certificate, so electron-updater's signature check returns early and the only integrity proof for an update is the sha512 in the feed's own `latest.yml`. Whatever the feed names is what gets downloaded and run with your privileges, so a plain-http feed would hand a LAN attacker the installer. See [[Relay Server]] and the repo's `docs/OPEN-WORK.md`.

One asymmetry to know about: **clearing an override that has already been applied takes a restart.** electron-updater has no public way back to the packaged `app-update.yml` once `setFeedURL` has replaced it, so the app logs `update feed cleared - the release feed comes back when the app restarts` rather than leaving you to guess. Setting or changing a feed takes effect on the next check.

## Portable and dev builds

The portable exe **cannot replace itself**: the updater reports "portable build" and links to the releases page instead. Unpackaged dev runs report "development build" the same way. Update by downloading the new portable exe by hand.

The two are told apart at runtime by `app-update.yml`: a packaged NSIS install ships it, the portable target does not.

## Self-hosting the feed on your own relay

The relay in `packages/relay` serves `<dataDir>/updates/` at `/updates/` and redirects `/download` to the installer named in `latest.yml`:

```
updateFeedUrl   https://relay.example.com/updates
download link   https://relay.example.com/download
```

Publishing a build there (see also [[Releasing]]):

1. Download from the GitHub release: the `CalloutRelay-Setup-*.exe`, its `.blockmap`, and `latest.yml`.
2. Upload the installer and its blockmap into that relay's `updates/` directory.
3. **Upload `latest.yml` last** — it is the manifest that tells installed apps a new version exists, and it must never point at a file that is not there yet. Nothing needs restarting.
4. Verify `https://…/health` and `https://…/updates/latest.yml`.

The blockmap is required — electron-updater uses it for delta and range downloads.

This is the Node relay only. The hosted relay at `textrelay.cc` is a Cloudflare Worker with no directory to serve: it answers exactly `/updates/latest.yml` and `/download`, both of which resolve to the same GitHub release the packaged feed already uses. It is what the landing page reads to name the current version, not a feed to point `updateFeedUrl` at.
