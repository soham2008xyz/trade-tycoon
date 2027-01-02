# Guidelines for AI Agents

Trade Tycoon is a Monopoly-style trading game in an npm-workspaces monorepo:

- `packages/game-logic`: pure-TypeScript reducer and types, imported by both apps.
- `apps/server`: Express, REST plus Server-Sent Events.
- `apps/client`: Expo / React Native for iOS, Android and web.
- `site/`: plain HTML/CSS landing page on GitHub Pages, not a workspace.

## Read before you edit

Workspace rules are **not** loaded automatically. Before you touch a file in a
workspace, read its `AGENTS.md`:

- [`packages/game-logic/AGENTS.md`](packages/game-logic/AGENTS.md): adding an
  action, rejections, debt, jail cards, turn timers.
- [`apps/server/AGENTS.md`](apps/server/AGENTS.md): routes, SSE, presence,
  timers, Redis and Vercel traps.
- [`apps/client/AGENTS.md`](apps/client/AGENTS.md): hotseat vs online gating,
  modals, room sync, layout, theming, accessibility.

Read these when the task calls for them:

- [`.claude/memory/project.md`](.claude/memory/project.md): traps in tooling:
  lint and format, Codacy, dependency and Expo SDK upgrades, native builds,
  checking UI by hand. Read the matching section before that kind of work.
- `docs/adr/`: why the architecture is the way it is. Read before changing it.
- `docs/ARCHITECTURE.md`: multiplayer data flow.
- `docs/DEPLOY.md`: Vercel, Render standby, env vars, Pages, coverage upload.
- `docs/ANDROID.md`: native Android builds in cloud sessions.
- `docs/SPECIFICATION.md`: feature status.
- `docs/agents/`: issue tracker, triage labels and domain docs, for the
  engineering skills. Use the terms in `GLOSSARY.md`.

## Recording what you learn

Commit each durable finding in the same PR as the change that taught it.
Uncommitted notes are lost to the next session. Each fact has **one** home:

- A rule about code in one workspace → that workspace's `AGENTS.md`.
- A rule that spans workspaces → this file.
- A tooling, CI, dependency or device trap → `.claude/memory/project.md`.

Update the existing line instead of adding a second one. Record the rule and
its reason, not the story of the fix: `git log` keeps that.

## Workflow

**Logic first.** Every game rule and state change lives in
`packages/game-logic`; the client and server only consume it. Build a feature
in this order:

1. **Logic**, with vitest tests for the new rule (required).
2. **Server**, only if the action needs special authorization. Otherwise it
   goes through the reducer unchanged.
3. **Client**. Online, dispatch through `handleGameDispatch`
   (`hooks/useRoomActions.ts`); offline, through `LocalGame`.

Update `docs/SPECIFICATION.md` when a feature ships, and `docs/DEPLOY.md` when
env vars, Redis wiring or route shapes change.

## Verification

- Game-logic change: `npm test --workspace=packages/game-logic`
- Server change: `npm test --workspace=apps/server` (needs Redis on port 6379),
  plus `npm run build --workspace=apps/server` for entry points or wiring
- Client change: `npm test --workspace=apps/client`, `npm run lint` and
  `npm run type-check --workspace=apps/client`
- Anything else: `npm test`
- Markdown: `npm run lint:md`

`npm start` runs the API and the web client; `npm run start:native` swaps web
for Metro. The pre-commit hook runs lint, markdown lint, format and all tests.
Fix what it reports; don't bypass it.

## Contracts that span workspaces

Discuss with the human partner before changing any of these.

### Pluggable backends

The server reaches storage, broadcasts and presence only through `RoomStore`,
`EventBus` and `PresenceStore`. Each has an in-memory and a Redis version;
setting `REDIS_URL` picks Redis. `RoomStore.update(roomId, mutator)` is an
atomic compare-and-swap that may call the mutator more than once, so the
mutator must be pure.

### REST, SSE and auth

- Client to server is REST under `/api/rooms/*`; server to client is SSE at
  `GET /api/rooms/:id/events?token=…`. There is no Socket.IO or WebSocket:
  Vercel refuses the upgrade.
- Create and join return a public `playerId` and a private `token`. The token
  is the credential: never render, log or broadcast it. `playerId` proves
  nothing.
- Every other endpoint takes the token in the POST body (`/events` takes it in
  the query, because EventSource can't set headers). The server resolves it to
  a `playerId` and checks `action.playerId` against that before the reducer
  runs. The reducer then checks roles (host, trade target and so on).
- An unknown token is `401`, except on `/reconnect` and `/leave`, which return
  `404 session_expired`. The client's resume flow depends on that shape, so
  don't "fix" it to 401.

### Rejected actions

The reducer rejects in three ways: the `ACTION_REJECTED` sentinel, the same
state reference, or a state with `errorMessage` set. The server treats all
three alike: nothing is stored or broadcast, and only the acting player gets
the message, in a `409` body. If you change this, update "Reducer rejections"
in the game-logic file and "Test idioms" in the server file.

### Turn deadlines

Only the server stamps and settles `GameState.timer`; clients just draw the
countdown
([ADR 0013](docs/adr/0013-turn-deadlines-are-stamped-by-the-server-and-enforced-lazily.md)).

### Resume is opt-in

The "Resume Game" button is the only way back into a stored session. **Never
restore a session silently on Create or Join.** It once put a second browser
tab into the host's lobby _as the host_.

## Repo traps

- **Build game-logic before anything that imports it.** Its `main` points at
  the gitignored `dist/`. Client `lint` and server `build` / `test` do
  this. Client `test` and every `type-check` don't: run
  `npm run build:game-logic` first, or they report missing modules or use old
  rules.
- **A tsconfig with `src/` and `outDir` needs `"rootDir": "./src"`.**
  TypeScript 6 fails with `TS5011` without it.
- **Keep the script name `format`.** Calling it `prettier` shadows the binary
  and makes `expo-doctor` report a conflict.
- **Don't add a root `eslint.config.js`.** The only config is
  `apps/client/eslint.config.js`. Running `expo lint` from the root writes a
  template there; delete it.
- **Every `eslint-disable` needs a reason on the same line** and must suppress
  a real finding. Lint warns on unused ones.
- **The cloud session hook installs everything**: Node 24, dependencies, the
  Android SDK and Redis. It leaves `REDIS_URL` unset, so the dev server stays
  in memory. Keep repo setup in that hook, not in the cloud environment's
  Setup script, which runs outside the repo.

## Production

- `GET /api/health` is the cheapest check that the server starts.
- `FUNCTION_INVOCATION_FAILED` on every route is a crash at module load. Start
  with "Vercel + ioredis traps" in `apps/server/AGENTS.md`.
- State that differs between browsers means `REDIS_URL` is missing, so each
  instance keeps its own memory.
- Browser CORS failures with nothing in the server log mean `ALLOWED_ORIGINS`
  lacks the client's URL. Redeploy after changing it.
- For logs, use the Vercel MCP server with project `trade-tycoon-client` or
  `trade-tycoon-server`, filtered to `level=error`.

### MCP servers

Claude Code reads `.mcp.json` and OpenCode reads `opencode.json`. Change both
together.

- **Vercel** uses the bare `https://mcp.vercel.com` with OAuth. URLs with a
  team or project path fail.
- **Render and Codacy** load keys from the repo-root `.env`.
- **Codacy** installs about 1.5 GB, so a cold start passes Claude Code's 30 s
  limit and shows `CONNECT_TIMEOUT`. Keep the version pinned. After changing
  the pin, warm the cache once:
  `npx -y @codacy/codacy-mcp@<version> </dev/null`.
