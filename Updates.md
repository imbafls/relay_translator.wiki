# Updates

The installed app keeps itself current — a live session is never interrupted.

## How it works

- **Cadence**: first check **15 seconds after launch**, then every **6 hours** while running.
- **Download & install**: downloads in the background and installs **on the next restart** (`autoInstallOnAppQuit`). An update never lands mid-session — installing while live first stops the session ("a live session would be cut off mid-sentence").
- **Feed**: by default the GitHub release feed for `imbafls/relay_translator`. The app reads the release per tag.
- **States surfaced** (`KEYS → UPDATES`): `CHECKING…` / `DOWNLOADING N%` / `<ver> AVAILABLE` / `<ver> READY - RESTART TO INSTALL` / `UP TO DATE · CHECKED <time>` / `<reason> - UPDATE BY HAND`. Network problems are shown as "no release feed found", "no connection", or "feed refused the request".
- **Footer chip**: an amber `UPDATE <ver>` / `UPDATE N%` chip appears when actionable — clicking it installs (or jumps to KEYS while downloading). The tray menu carries a matching dynamic item (`Restart to update to <ver>` / `Downloading update… N%` / `Download the latest version`).

## UPDATES panel (`KEYS → UPDATES`)

| Control | What it does |
| --- | --- |
| Version line | `RUNNING x.y.z` + state line |
| `CHECK` | Manual check (disabled while checking/downloading) |
| `RESTART & INSTALL` | Only when an update is staged |
| `OPEN RELEASES` | Shown for portable/error states |
| `CHECK AUTOMATICALLY` | Toggle — off disables background checks only |
| `updateFeedUrl` | Override feed (see below) |

## Portable and dev builds

The portable exe **cannot replace itself**: the updater reports "portable build" and links to the releases page instead. Unpackaged dev builds report `unsupported` the same way. Update by downloading the new portable exe by hand.

## Private repo caveat

The default GitHub feed **only works once the repo is public** — GitHub answers 404 on a private release feed and the app reports "no release feed found" (with a releases-page link). While private — or to host builds yourself — set `updateFeedUrl` in `KEYS → UPDATES` to any static directory serving `latest.yml` next to the installer.

## Self-hosting the feed on your relay

The relay serves `<dataDir>/updates/` at `/updates/` and redirects `/download` to the installer named in `latest.yml`:

```
updateFeedUrl   https://relay.example.com/updates
download link   https://relay.example.com/download
```

Publishing a build there (see also [[Releasing]]):

1. Download from the GitHub release: the `CalloutRelay-Setup-*.exe`, its `.blockmap`, and `latest.yml`.
2. Upload installer + blockmap to `/opt/callout-relay/data/updates/`.
3. **Upload `latest.yml` last** — it's the manifest that tells installed apps a new version exists. Nothing needs restarting.
4. Verify `https://…/health` and `https://…/updates/latest.yml`.

The blockmap is required — electron-updater uses it for delta/range downloads.
