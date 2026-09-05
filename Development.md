# Development

Callout Relay is a pnpm monorepo (Node ≥ 20). **Windows is required for the desktop app** (Electron + `sherpa-onnx-win-x64`); the relay server also builds on Linux.

## Repo layout

```
apps/standalone/     Electron app: settings UI, audio picker, copy-link, tray
apps/streamdeck/     @elgato/streamdeck plugin: toggle key + 3-step PI wizard
packages/companion/  shared capture + relay client + local control API
packages/relay/      Node server: audio in -> Deepgram -> Gemini -> WS out
packages/shared/     types, config schema, wire protocol, model catalogue
packages/viewer/     phone page, token-gated, OBS transparent mode
scripts/             build/deploy/diagnostic helpers
deploy/traefik/      copy of the VPS TLS route
.github/workflows/   CI + Release
```

## First run on a new machine

```bash
pnpm install
pnpm --filter @callout-relay/shared build   # REQUIRED: other packages import its dist/
pnpm build
pnpm typecheck && node scripts/check-renderer-ids.mjs && pnpm smoke
```

`@callout-relay/shared` is consumed as built `dist/` (its `.d.ts` feeds every other package's typecheck) — a stale build shows up as phantom "has no exported member" errors in `apps/standalone`.

## Scripts

| Command | What |
| --- | --- |
| `pnpm build` | Build all workspace packages in dependency order |
| `pnpm typecheck` | `tsc --noEmit` per package |
| `pnpm dev:relay` | Run the built relay CLI (`node dist/cli.js`) — build first |
| `pnpm dev:app` | Build + `electron .` for the desktop app |
| `pnpm dist` | Full Windows distribution: `dist:app` + `dist:relay` → `release/` |
| `pnpm dist:app` | typecheck + build + `electron-builder --win` (installer + portable) |
| `pnpm dist:relay` | Relay bundle → Node SEA → `packages/relay/sea/callout-relay-server.exe` |
| `pnpm build:sd` | Typecheck + esbuild bundle of the Stream Deck plugin |
| `pnpm smoke` | Keyless e2e — [[Testing and Debugging]] |
| `pnpm version-bump <x.y.z>` | Set the version in every workspace package.json — [[Releasing]] |
| `node scripts/mock-relay.mjs` | Keyless relay on :8790 (mock STT + mock Gemini) |

`dist:relay` = relay `tsc` → esbuild bundle (`scripts/build-relay-bundle.mjs`, sherpa-onnx external → why the SEA server is cloud-only) → Node SEA blob + postject injection into a copy of `node.exe` (`scripts/inject-sea.mjs`, viewer assets embedded).

## Workspace packages & build order

| Package | Role | Depends on |
| --- | --- | --- |
| `@callout-relay/shared` | types, config schema, wire protocol, STT/translation catalogues | — |
| `@callout-relay/viewer` | viewer page static assets (no build step) | — |
| `@callout-relay/relay` | relay server (`bin: callout-relay-server`); optional peer `sherpa-onnx-node` | shared, viewer |
| `@callout-relay/companion` | capture, relay/uplink clients, config store, control API (browser + node entries) | shared |
| `@callout-relay/standalone` | Electron app (esbuild main/preload + renderer; electron-builder NSIS+portable; GitHub auto-update feed) | companion, relay, shared (dev) |
| `@callout-relay/streamdeck` | Stream Deck plugin | companion, shared |

Topological order: `shared` + `viewer` → `relay` + `companion` → `standalone` + `streamdeck`.

## CI

`.github/workflows/ci.yml` (Windows runner, Node 22, pnpm 9, frozen lockfile) on every push to `master` and all PRs: build → typecheck → `check-renderer-ids.mjs`. Concurrency-cancels superseded runs.

## Conventions

- **Rebase merges only** — history is linear, no merge commits.
- `tsconfig.base.json`: ES2022, strict, CommonJS/Node resolution.
- UI work follows `DESIGN.md` (the caption-console spec shared by desktop, viewer and PI). Verify in the **packaged app**, not a browser tab — see [[Testing and Debugging]].
- Reference docs in-repo: `README.md` (product), `DESIGN.md` (UI spec), `HANDOFF.md` (session handoff notes), `docs/superpowers/specs/` (design specs).

## Useful internals

- [[Architecture]] — data flow, wire protocol, latency budget.
- [[Control API]] — the loopback API your tooling can reuse.
- [[Configuration Reference]] — config store behaviour, migrations, env fallbacks.
