# Development

Callout Relay is a pnpm monorepo (Node ≥ 20). **Windows is required for the desktop app** (Electron + `sherpa-onnx-win-x64`); the relay server also builds on Linux, and the hosted relay is a Cloudflare Worker that builds anywhere.

## Repo layout

```
apps/standalone/     Electron app: caption console, settings, tray, embedded relay, updater
apps/hosted-relay/   Cloudflare Worker: one Durable Object per room, caption fan-out
packages/companion/  capture + relay client + uplink client + config store + room claim
packages/relay/      Node server: audio in -> Deepgram/local STT -> Gemini -> WS out
packages/shared/     types, config schema, wire protocol, model catalogue, changelog
packages/viewer/     phone page, token-gated, OBS transparent mode
docs/                GUIDE.md, OPEN-WORK.md, the 2026-09-05 audit, specs
scripts/             build/release/diagnostic helpers
deploy/              DNS records, and the retired Traefik route kept as a record
.github/workflows/   CI + Release
```

`deploy/traefik/` describes the VPS that was stopped on 2026-09-06 — its own README says so. Read it in the past tense; applying it would route a name Cloudflare serves at a machine that does not exist.

## First run on a new machine

```bash
pnpm install
pnpm -r build        # shared emits the .d.ts every other package typechecks against
pnpm -r typecheck && pnpm typecheck:test && pnpm test
node scripts/check-renderer-ids.mjs && pnpm smoke
```

`@callout-relay/shared` is consumed as built `dist/`, so a stale build shows up as phantom "has no exported member" errors in `apps/standalone`. Both workflows build before they typecheck for exactly that reason.

`pnpm dev:app` also needs Electron's own binary, which pnpm's postinstall may never have fetched. If every Electron entry point dies with "Electron failed to install correctly", run `node_modules/.pnpm/electron@<v>/node_modules/electron/install.js` once — it downloads `dist/` (~190 MB) and writes `path.txt`.

## Scripts

Every one of these is in the root `package.json`.

| Command | What |
| --- | --- |
| `pnpm build` | `pnpm -r build` — every workspace package in dependency order |
| `pnpm typecheck` | `pnpm -r typecheck` — `tsc --noEmit` per package |
| `pnpm typecheck:test` | `tsc -p tsconfig.test.json --noEmit`. Separate on purpose: the tests live outside each package's `rootDir`, so `pnpm -r typecheck` does not see them |
| `pnpm test` | `vitest run` — the whole suite |
| `pnpm test:watch` | `vitest` in watch mode |
| `pnpm smoke` | Keyless relay e2e — [[Testing and Debugging]]. Needs `packages/relay/dist`, so build first |
| `pnpm dev:relay` | Run the built relay CLI (`node dist/cli.js`) — build first |
| `pnpm dev:app` | Build the desktop app, then `electron .` |
| `pnpm dist` | `dist:app` then `dist:relay` |
| `pnpm dist:app` | typecheck + build + `electron-builder --win` → `apps/standalone/release/` (NSIS installer, portable exe, `latest.yml`, `.blockmap`) |
| `pnpm dist:relay` | Relay bundle → Node SEA → `packages/relay/sea/callout-relay-server.exe` |
| `pnpm deploy:hosted` | `wrangler deploy` for `apps/hosted-relay` — [[Hosted Relay]] |
| `pnpm version-bump <x.y.z>` | Set the version in the root and every workspace `package.json` — [[Releasing]] |
| `node scripts/release-notes.mjs <ver>` | Print the changelog entry as release notes — [[Releasing]] |
| `node scripts/check-renderer-ids.mjs` | Static check: every element id a renderer script looks up exists in its markup. Runs in CI |
| `node scripts/mock-relay.mjs` | Keyless relay on :8790 (mock STT + mock Gemini), throwaway data dir |

`dist:relay` = relay `tsc` → esbuild bundle (`scripts/build-relay-bundle.mjs`; `sherpa-onnx-node` is external, which is why the SEA server is cloud-only) → Node SEA blob + postject injection into a copy of `node.exe` (`scripts/inject-sea.mjs`, viewer assets embedded).

## Workspace packages & build order

| Package | Role | Depends on |
| --- | --- | --- |
| `@callout-relay/shared` | types, config schema, wire protocol, STT/translation catalogues, changelog | — |
| `@callout-relay/viewer` | viewer page static assets (no build step; `build` and `typecheck` are no-ops) | — |
| `@callout-relay/relay` | relay server (`bin: callout-relay-server`); optional peer `sherpa-onnx-node` | shared, viewer |
| `@callout-relay/companion` | capture, relay/uplink clients, config store, room claim (browser + node entries) | shared |
| `@callout-relay/standalone` | Electron app (esbuild main/preload + renderer; electron-builder NSIS+portable; GitHub auto-update feed) | companion, relay, shared (dev) |
| `@callout-relay/hosted-relay` | Cloudflare Worker; no workspace dependency, but `wrangler.toml` serves `packages/viewer/public` as its asset bundle | — |

Topological order: `shared` + `viewer` → `relay` + `companion` → `standalone`. `hosted-relay` has no `build` script, so `pnpm -r build` skips it; its `typecheck` runs with the rest, and `wrangler deploy` type-checks it again against the real Workers definitions.

Because the Worker serves the viewer page straight out of the repo, deploying from a dirty tree publishes whatever is in the tree.

## CI

`.github/workflows/ci.yml` runs on every push to `master` and on all PRs, and cancels superseded runs. Two jobs.

**`check`** (windows-latest, Node 22, pnpm 9, frozen lockfile) is the gate, six commands in this order:

```
pnpm -r build
pnpm -r typecheck
pnpm typecheck:test
pnpm test
node scripts/check-renderer-ids.mjs
pnpm smoke
```

**`linux-relay`** (ubuntu-latest) builds the workspace, runs `vitest run packages/relay packages/shared`, and runs the smoke test. The relay ships to Linux and every other check runs on Windows, so this is what catches a Windows-authored file that Linux reads differently. `apps/standalone` is Windows-only and stays out of it.

The `Release` workflow runs the same six commands, plus a tag/version guard, before it builds anything — [[Releasing]].

## Conventions

- **Rebase merges only** — history is linear, no merge commits.
- `tsconfig.base.json`: ES2022, strict, CommonJS/Node resolution.
- **A guard test per fix.** A fix without a test that fails against the old code has not been demonstrated. This extends to docs and config: `versions.test.ts`, `workflows.test.ts`, `lineEndings.test.ts`, `handoff.test.ts` and `checkRendererIds.test.ts` all guard non-source facts.
- **No mocking of the relay or the translation state machine.** No test file mocks either: the relay tests stand up a real `startRelay` on an ephemeral port and talk to it over real WebSockets, and the renderer and viewer tests run under happy-dom against the real markup.
- Workflow YAML is CRLF in the working tree and must be **LF in the index** — `.gitattributes` sets it and `lineEndings.test.ts` asserts it by parsing `git ls-files --eol`.
- Every `dist/` is gitignored and regenerates. So is `packages/relay/sea/`, which is build output.
- UI work follows `DESIGN.md`, which predates the SETTINGS rework — read it as intent. Verify in the **packaged app**, not a browser tab: see [[Testing and Debugging]].

## Docs in the repo

- `docs/GUIDE.md` — the user guide, written for someone setting this up rather than working on it.
- `CLAUDE.md` — orientation: architecture, commands, the release process, and the traps.
- `docs/OPEN-WORK.md` — the consolidated backlog and the known-open risks.
- `ITERATION_LOG.md` — what was found and fixed, and how each fix was proved.
- `apps/hosted-relay/README.md` — the Worker: what it costs, what it does not do, and what only deploying could catch.
- `README.md` (product), `DESIGN.md` (UI spec), `HANDOFF.md` (session notes, partly stale).

## Useful internals

- [[Architecture]] — data flow, wire protocol, latency budget.
- [[Hosted Relay]] — the Worker, rooms, and `POST /claim`.
- [[Configuration Reference]] — config store behaviour, migrations, env fallbacks.
