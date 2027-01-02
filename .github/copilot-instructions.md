# Copilot Instructions for Trade Tycoon

The rules live in the `AGENTS.md` files. Read the root
[`AGENTS.md`](../AGENTS.md) first, then the one for each workspace you touch:

- [`packages/game-logic/AGENTS.md`](../packages/game-logic/AGENTS.md)
- [`apps/server/AGENTS.md`](../apps/server/AGENTS.md)
- [`apps/client/AGENTS.md`](../apps/client/AGENTS.md)

If you can't open them, keep to these:

- Game rules live only in `packages/game-logic`, each with a vitest test.
- The session `token` is the credential. Never render, log or broadcast it.
- A rejected action stores and broadcasts nothing; the caller gets a `409`.
- Auction and trade controls use the predicates in
  `apps/client/components/multiplayer-gating.ts`.

Don't add rules here. Put them in the matching `AGENTS.md`.
