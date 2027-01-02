# `packages/game-logic`: Agent Notes

Pure-TypeScript reducer and types for every game rule. The client uses it for
hotseat play; the server runs it as the authority online. Rules that span
workspaces are in the root `AGENTS.md`.

`src/` must not import React, React Native, Node APIs or browser globals. If a
rule needs a platform value (a clock, storage), the caller passes it in.

`LobbyState` (in `socket-types.ts`) holds the private `sessions` map on
purpose, though it is auth data: it shares the room record's atomic update and
TTL. The server strips it from everything it sends.

## Adding a game action

1. **Type.** Add a variant to `Action` in `reducer-types.ts`, with
   `playerId: string` if a player performs it. The server checks that field
   against the caller's token.
2. **Validator.** If clients can send it, add a case to `parseGameAction` in
   `validate-action.ts`. Without one it works in hotseat and never arrives
   online. Leave local UI actions such as `DISMISS_TOAST` out: online, one
   player's dismissal would clear the toast for everyone.
3. **Handler.** Add a case to the `reduce…Action` switch in the module that
   owns the rule, calling a small named function. Each switch returns
   `undefined` for other modules' actions, and `reducer.ts` tries them in turn.
4. **Test.** Cover success and every rejection.

When the UI mirrors a rule, export the rule and call it from both sides (as
`getBuildBlocker` does). The Build button once drifted from the reducer.

## Reducer rejections

- **Input state, same reference**: the default for who or when failures, such
  as acting out of turn. Stay silent; don't set `errorMessage`. (Bidding or
  folding out of turn in an auction is the exception: it sets a message.)
- **`errorMessage` set**: the right player tried something the game state
  forbids and could fix, such as not enough cash. Use short, clear text.
- **`ACTION_REJECTED`**: only the trade role checks (`ACCEPT_TRADE` by a
  non-target, `CANCEL_TRADE` by a non-initiator) and a `RESET_GAME` with no
  players or duplicate colors.

`reduceGameAction` can return the sentinel. `gameReducer`, for React's
`useReducer`, turns it back into the input state. Never throw. Clear
`errorMessage` on a successful action.

## Test idioms

- **Seed the randomness:** `reduceGameAction(state, action, mulberry32(42))`.
  Without an rng the reducer uses `Math.random` and dice tests turn flaky.
  `die1` / `die2` on `ROLL_DICE` force a roll.
- **Assert silent rejections by reference:** `expect(next).toBe(state)`. For
  trade role checks, also assert that `reduceGameAction` returns
  `ACTION_REJECTED`.

## Rules that bite

- **Interest:** use `getUnmortgageCost`, never `Math.ceil(x * 1.1)`. Floats
  make `50 * 1.1` round up to 56. The same holds for any "+N%" rule.
- **Debt:** charge through `chargePlayer` (`debt.ts`), which records
  `debtOwedTo` for player-to-player charges. `clearSettledDebts` runs after
  every action, so new money actions need no debt code. `delete` the key
  instead of setting `undefined`, so states survive a Redis round trip.
- **Winner:** bankrupt and departed players leave `state.players`, so after a
  win only the winner is left. There are no standings to show.
- **End Turn on an unowned tile** starts an auction. `auctionedPropertyId`
  marks a tile that was already auctioned; without it a no-sale tile would be
  auctioned forever.
- **Roll phase is not always the start of a turn:** `CONTINUE_TURN` returns to
  it with `doublesCount > 0`.
- **Property management** (build, sell, mortgage, unmortgage) is allowed in the
  phases `canManageInPhase` lists. Keep the client's Manage button
  (`useStatusPanelActions.ts`) in step, or it offers actions the server rejects.
- **Jail turns:** `jailTurns` counts failed rolls so far, from 0. Show rolls
  used, not the next attempt number.
- **Game Log:** `ROLL_DICE` logs the roll first and its effect second. Tests
  read the effect with `logs.at(-1)`.
- **Player names:** use the helpers in `player-names.ts` everywhere. In a
  `TextInput`, use `limitPlayerNameInput`, not `maxLength`, which counts
  leading spaces.
- **Player shapes** come from the color's palette index (`getPlayerShape`).
  A new color needs a new shape at the same index, or two players share one.

### Jail cards

Each deck has one Get Out of Jail Free card. `Player.getOutOfJailCards` is the
authoritative **count**; `GameState.jailCardHolders` records which **deck**
each came from.

- Read holders through `resolveJailCardHolders`, never raw. It rebuilds them
  for older rooms and for fixtures that only set a count.
- Code that moves a card between players must move its holder too, with
  `swapJailCards` or `moveJailCards`.
- A card draw makes exactly **one** rng call. Server tests script that order.

### Turn timers

The reducer never reads a clock. Only the server calls `stampTurnTimer` and
`expireTurnTimer`; both take `now`, so tests pass numbers, not fake timers.

- Stamp **after** checking for a rejection. Stamping makes a new reference, so
  a rejected action would look like a change.
- `getTimerSubject` decides when the clock restarts. Changing whose turn or bid
  it is restarts it with no extra code. An action that must not extend the
  clock must leave the subject alone.
- Expiry goes through the normal `END_TURN` and `CONCEDE_AUCTION` paths.
- Store only `deadline`. `remainingMs` is for the wire and `expiresAt` for the
  client.

## Where things live

```text
reducer.ts             entry points, debt settling, log cap, removePlayerFromGame
reducer-types.ts       Action, ACTION_REJECTED, Rng (handlers import from here,
                       never from reducer.ts, to avoid a cycle)
turn-actions.ts        reset, jail, END_TURN, bankruptcy
roll-dice.ts           ROLL_DICE: move, cards, tax, rent
property-actions.ts    buy, decline, build, sell, mortgage
auction-actions.ts     bid, concede, startAuction
trade-actions.ts       propose, accept, reject, cancel
player-removal.ts      cleanup for a leaver or bankrupt player
socket-types.ts        LobbyState (old name; no Socket.IO left)
```
