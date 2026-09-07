# Releasing

Tagging **is** the release process: the `Release` workflow builds the installers, the update feed and both relay-server binaries, then attaches everything to the GitHub release. Latest release is **v0.5.10**.

## 1. Write the changelog entry first

Add the entry to `packages/shared/src/changelog.ts`, newest first, with a `version` that matches the tag exactly.

This is not optional and it is not last. `versions.test.ts` fails the gate when there is no entry for `apps/standalone/package.json`'s version, so a release with no changelog cannot get past `pnpm test`. The same entry becomes both the in-app what's-new panel and the GitHub release notes, so the two cannot drift.

The changelog tests also enforce what it may contain: three change kinds (`added`, `fixed`, `changed`), a headline and at least one line per release, a `YYYY-MM-DD` date, no emoji, and no AI tooling credit. It is read by users, not contributors.

## 2. Cut the release

```powershell
pnpm version-bump 0.5.11
git commit -am "Release v0.5.11"
git tag -a v0.5.11 -m "v0.5.11"
git push origin master v0.5.11
```

- `pnpm version-bump` rewrites the version in the root and every `apps/*` and `packages/*` `package.json` in one go. The workflow **refuses to build** when the tag and `apps/standalone/package.json` disagree.
- That guard is also why **an `rc` tag can never build**: `v0.5.11-rc1` will never equal `v` + the package version. To exercise the workflow, use `workflow_dispatch` with an existing tag.

## 3. Replace the generated notes

The publish job creates the release with `--generate-notes`, which is a bare compare link. Replace it with the prose from the changelog:

```powershell
node scripts/release-notes.mjs 0.5.11 | gh release edit v0.5.11 --notes-file -
```

## What the workflow runs

Three jobs in `.github/workflows/release.yml`.

1. **`windows`** (windows-latest). Checks out the tag, then the tag/version guard, then the same six-command gate CI runs — `pnpm -r build`, `pnpm -r typecheck`, `pnpm typecheck:test`, `pnpm test`, `node scripts/check-renderer-ids.mjs`, `pnpm smoke` — and only then builds. `electron-builder --win --publish never`, because the publish job owns the release so both build jobs attach to one. Then `pnpm dist:relay`.
2. **`linux-relay`** (ubuntu-latest). Build, `vitest run packages/relay packages/shared`, smoke, then SEA-inject into the runner's own node to produce `callout-relay-server-linux`. A tag can be cut from any commit, so CI having been green on `master` proves nothing about this one.
3. **`publish`** (needs both). Lays out the assets, generates `SHA256SUMS.txt`, and creates or updates the GitHub release.

## What gets published

| Asset | Purpose |
| --- | --- |
| `CalloutRelay-Setup-<ver>.exe` | Windows installer (self-updating) |
| `CalloutRelay-Portable-<ver>.exe` | Portable exe |
| `latest.yml` (+ `.blockmap`) | electron-updater feed + delta blocks |
| `callout-relay-server.exe` | Windows standalone relay (SEA) |
| `callout-relay-server-linux` | Linux standalone relay (SEA) |
| `SHA256SUMS.txt` | Checksums |

The repo is public, so the GitHub release feed is the whole update story ([[Updates]]). Nothing has to be mirrored anywhere for an install to find an update. An install only reads somewhere else if it explicitly sets `updateFeedUrl`.

## Deploying the hosted relay

This is a **separate action from a release**, and neither one implies the other. The Worker is deployed when the Worker changes; a release ships the app. The app moves to a different relay address only when a release changes `HOSTED_RELAY_URL`, which is the point of keeping the old names answering.

```powershell
pnpm deploy:hosted
node apps/hosted-relay/scripts/verify-deploy.cjs    https://textrelay.cc
node apps/hosted-relay/scripts/verify-isolation.cjs https://textrelay.cc
```

Run both verify scripts after every deploy. They cover what unit tests cannot reach — the Durable Object runtime — and they have each caught a failure that only existed once deployed. `verify-deploy` is 14 checks (uplink handshake, a viewer joining mid-stream, segment ids, viewer count, per-room `/health`, 4401 on a bad credential either way, rotation killing the old link); `verify-isolation` is 9 (two streamers at once, neither room's captions reaching the other).

The Worker serves the viewer page straight from `packages/viewer/public`, so deploying from a dirty tree publishes whatever is in the tree. That is how the live page once ended up several fixes behind the repo.

Details, cost and the open questions: [[Hosted Relay]] and `apps/hosted-relay/README.md`.

## The VPS is gone

Earlier versions of this page described mirroring each release to a Hostinger box — `/opt/callout-relay/data/updates/`, a `systemd` restart, `scripts/vps.mjs`. **That machine was stopped on 2026-09-06.** `relay.supr.systems` now resolves to Cloudflare's edge, so `scripts/vps.mjs` would point SSH at a CDN; its own header says as much, and it is kept only because a doc guard test checks that every path the docs name exists.

Nothing about a release is pending on a server any more. When the workflow goes green and the notes are replaced, the release is finished.
