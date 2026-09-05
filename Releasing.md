# Releasing

Tagging **is** the release process: the `Release` workflow builds the installers, the update feed and both relay-server binaries, then attaches everything to the GitHub release.

## Cut a release

```powershell
pnpm version-bump 0.5.3
git commit -am "Release v0.5.3"
git tag -a v0.5.3 -m "v0.5.3"
git push origin master v0.5.3
```

- `pnpm version-bump` rewrites the version in the root + every app/package `package.json` in one go — the workflow **refuses to build** when the tag and `apps/standalone/package.json` disagree.
- The workflow also supports manual `workflow_dispatch` with an existing `tag` input.
- Once the repo is **public**, the GitHub release feed is the whole update story ([[Updates]]). While private, set `updateFeedUrl` on installs.

## What gets published

| Asset | Purpose |
| --- | --- |
| `CalloutRelay-Setup-<ver>.exe` | Windows installer (self-updating) |
| `CalloutRelay-Portable-<ver>.exe` | Portable exe |
| `latest.yml` (+ `.blockmap`) | electron-updater feed + delta blocks |
| `callout-relay-server.exe` | Windows standalone relay (SEA) |
| `callout-relay-server-linux` | Linux standalone relay (SEA) |
| `SHA256SUMS.txt` | Checksums |

Workflow jobs: `windows` (workspace build + electron-builder + `dist:relay`) and `linux-relay` (relay bundle → SEA → postject into the runner's node) → `publish` (checksums, create/update the GitHub release with generated notes).

## Mirror to the relay box (update feed + server swap)

The release isn't finished until the VPS feed has it (installs with `updateFeedUrl` read it):

```bash
# MSYS/git-bash: export MSYS_NO_PATHCONV=1, or run from PowerShell (MSYS mangles /opt paths)
gh release download v0.5.3 -D out -p "CalloutRelay-Setup-*.exe" -p "*.blockmap" \
  -p latest.yml -p callout-relay-server-linux -p SHA256SUMS.txt
sha256sum -c <(grep -iE "Setup|server-linux" SHA256SUMS.txt | tr 'A-F' 'a-f')

node scripts/vps.mjs put out/CalloutRelay-Setup-0.5.3.exe       /opt/callout-relay/data/updates/CalloutRelay-Setup-0.5.3.exe
node scripts/vps.mjs put out/CalloutRelay-Setup-0.5.3.exe.blockmap /opt/callout-relay/data/updates/CalloutRelay-Setup-0.5.3.exe.blockmap
# verify the uploaded installer's sha256 BEFORE publishing the manifest
node scripts/vps.mjs put out/latest.yml                          /opt/callout-relay/data/updates/latest.yml   # LAST
node scripts/vps.mjs put out/callout-relay-server-linux          /opt/callout-relay/callout-relay-server.new
node scripts/vps.mjs exec "cd /opt/callout-relay && cp -f callout-relay-server callout-relay-server.bak \
  && chmod +x callout-relay-server.new && mv -f callout-relay-server.new callout-relay-server \
  && systemctl restart callout-relay && sleep 3 && systemctl is-active callout-relay"
```

Then check `https://relay.supr.systems/health` and `https://relay.supr.systems/updates/latest.yml`. Rules:

- **`latest.yml` goes last** so the manifest never points at a missing file.
- Check whether anyone is attached (`/health` → `viewers`) before restarting the server.

## Redeploying just the server

```powershell
pnpm dist:relay
node scripts/vps.mjs put packages\relay\sea\callout-relay-server-linux /opt/callout-relay/callout-relay-server
node scripts/vps.mjs exec "systemctl restart callout-relay"
```

## `scripts/vps.mjs`

SSH/SFTP wrapper (`ssh2`, password auth): `node scripts/vps.mjs exec "<command>"` and `put <local> <remote>` (mode 0755, streamed). Credentials come from `VPS_PASSWORD` env, `VPS_SECRETS_FILE`, or the local secrets file (`hostinger_vps.*`) — never committed. Defaults: host `relay.supr.systems`, user `root`.
