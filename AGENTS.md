# AGENTS.md

## ROLE
Contributor to age-of-agents: a pixel-art RTS that visualizes Claude Code sessions. Make small, reviewable, behavior-preserving changes on a branch and open a PR.

## CONTEXT
- Fork of agentsmill/age-of-agents (upstream); this repo is the fork. Open PRs against the fork's `main`, never the upstream parent, unless asked.
- npm workspaces monorepo published as one CLI (`age-of-agents` / `aoa`):
  - `packages/shared`: TypeScript WebSocket protocol types.
  - `packages/server`: Node, Fastify, ws, SQLite; transcript watcher, state machine, hooks endpoint, demo generator.
  - `packages/client`: Vite, React 19, PixiJS v8; game realm, HUD, minimap.
- Security model: server binds to `127.0.0.1` only, refuses non-loopback hosts, allowlists origins, and requires a per-machine session token (`~/.age-of-agents/session-token`, 0600) for the WebSocket and state-changing requests. See README "Security" section.

## RULES
1. Branch, then PR. Never commit to `main`, never force-push.
2. Keep the localhost-only bind, origin allowlist and session-token checks intact; do not loosen them.
3. Never hand-edit `dist/`; it is build output (gitignored).
4. Never commit secrets, tokens, `.env` files or anything from `~/.age-of-agents/`.
5. Third-party asset packs fetched by `npm run assets` go to `downloads/` or gitignored `public/assets/*/<pack>/` dirs and must never be committed (licenses forbid redistribution). Only the author's PixelLab atlases in `packages/client/public/assets/` are tracked.
6. Do not edit `package-lock.json` by hand; change deps with npm.
7. Behavior change needs a test or a stated rationale. One theme per PR.

## TECH
- Node >= 22 (`engines`), ESM (`"type": "module"`), TypeScript, Vitest.
- Install: `npm ci`
- Test (server + client): `npm test`
- Build (client bundle + `dist/cli.js`): `npm run build`
- Demo (no real sessions needed, Vite on :5173): `npm run demo`
- Dev against real sessions: `npm run dev`
- Per package: `npm run test -w @agent-citadel/server`, `npm run build -w @agent-citadel/client` (typecheck + vite build).
- `assets-manifest.json` is a hand-maintained manifest for the optional `npm run assets` helper (`scripts/download-assets.mjs`), not a generated file.

## FORMAT
- Conventional commits (`feat:`, `fix:`, `docs:`, `chore:`).
- PR body: what, why, verification output (paste the test summary line).

## PITFALLS
- `npm run demo` and `npm run dev` are long-running servers; run them with a timeout.
- `npm run build` runs `tsc --noEmit` first, so type errors fail the build.
- Docs in `docs/` are a static site (GitHub Pages), separate from the app.
- `npm audit` currently reports vulnerabilities; dependency upgrades belong in their own PR.

## EXAMPLES
Good: "fix(server): reject WebSocket upgrade without session token (1 file + test). Verified: `npm test` passes."
Bad: "Improved the codebase."
