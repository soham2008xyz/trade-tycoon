# `apps/server`: Agent Notes

Rules for the Express server. The wire contract, auth model and rejection rules
are in the root `AGENTS.md`.

`index.ts` wires the backends, `RoomManager.ts` owns the business logic,
`routes/` adapts it to HTTP, and `store/`, `events/` and `presence/` each hold
an interface with an in-memory and a Redis version.

## Adding a REST endpoint

Follow `routes/rooms.ts`:

1. **Validate.** Normalize the room id with
   `String(req.params.roomId).trim().toUpperCase()` (Express 5 types params as
   `string | string[]`). Read body strings with `parseNonEmptyString` and
   actions with `parseGameAction`. Return `400` for bad input.
2. **Settle timers.** If the route touches a running game, call
   `expireAndPublish` first.
3. **Change state through `RoomManager`**, never the store. It returns a
   `RoomResult`; map its `reason` through `STATUS_BY_REASON` instead of
   re-reading the room to choose a status.
4. **Publish** a typed `RoomEvent` on the `EventBus`, only after success.
5. **Send only public state.** Everything returned or published goes through
   `serialize.ts`, which strips `sessions` and `errorMessage`.

Statuses: `401` unknown token, `404` no room, `409` the state forbids it.

`RoomManager.handleGameAction` refuses `RESET_GAME` from clients and discards
their `die1` / `die2`. Keep both checks: without them a player could wipe the
game or choose a roll.

`leaveRoom` keeps `gameState` once there is a winner. Resetting it takes the
game-over screen away from everyone still in the room.

## Store mutators

A mutator may run more than once, so it must be pure. Before the update, read
the clock (`const now = this.clock()`) and make the rng seed, then pass them
in. After the update, touch presence.

## Presence

`PresenceStore` records who has gone quiet, outside the room record
([ADR 0012](../../docs/adr/0012-presence-lives-outside-the-room-record.md)).

- **Touches are best-effort.** A presence failure must not fail the request.
  Reads fail open (`[]`), and the removal route checks the target again.
- **Judge disconnection on the lobby roster** (`room.players`), not
  `gameState.players`. Bankrupt players leave the game but stay in the room.
- **The `presence` SSE event is not a `RoomEvent`.** `routes/events.ts` writes
  it straight to the stream; it never goes on the `EventBus`.

## Turn timers

- `RoomManager.expireIfDue` is the only place a deadline is applied. It has no
  bus, which is why routes call `expireAndPublish`.
- In `RoomManager`, build public state with `publicRoom` / `publicGame`. Calling
  `toPublic*` directly uses the real clock, so `remainingMs` is wrong under a
  test clock.

## SSE

`routes/events.ts` is the example to follow.

- **Clean up on `res.on('close')`, not `req`.** On a GET, the request's own
  `close` fires at once, not when the client leaves.
- **Register cleanup before the first write.** A failed write must call it too,
  or the Redis subscriber connection leaks.
- **Send the snapshot before subscribing:** `lobby_update`, then
  `game_state_update` if a game is running.
- **Write each frame with one `res.write`.** Two calls can split across chunks.
- **Keep the 15 s heartbeat**, so proxies don't drop the stream.

## Test idioms

- **Routes:** use `buildApp()` in `routes/rooms.test.ts`. Subscribe to the bus
  before calling the route, then assert on the events received.
- **Rejected actions:** assert the `409`, the unchanged state and that nothing
  was published. Test impersonation (`action.playerId` is not the caller)
  separately from role checks, and an unknown token as `401`.
- **SSE:** copy `routes/events.test.ts` (real HTTP server, `fetch`, a small
  frame parser). Use one long-lived reader that fills a buffer. Racing
  `reader.read()` against a timer swallows the next chunk.
- **Time:** use `setupGame()` from `test-utils/room-game.ts` and move
  `ctx.clock.now`; never sleep through a timeout. Only `routes/timers.test.ts`
  uses real, tiny limits.
- **Redis:** tests need a real server at `REDIS_TEST_URL` (default
  `redis://127.0.0.1:6379/15`). Clear it with `flushdb()`, **never
  `FLUSHALL`**, and never point it at a shared database. Files run one at a
  time because they share it.

## Vercel + ioredis traps

Some of these took production down.

- **Don't call `attachDatabasePool(redis)`** from `@vercel/functions`. Its docs
  claim ioredis support, but it throws at module load, so every request fails
  with `FUNCTION_INVOCATION_FAILED`.
- **Don't set `enableOfflineQueue: false`.** On a cold start the first command
  runs before the connection is ready and fails with `Stream isn't writeable`.
  Use `maxRetriesPerRequest` to bound a hung Redis.
- **Process memory isn't shared.** Each request can reach a different instance.
  If something works locally but differs between browsers in production, look
  here first.
- **Keep `export default app` and the `require.main === module` guard** around
  `listen` in `index.ts`. Vercel imports the export; listening at load breaks
  the mount and takes a port in tests.
- **Keep `protocol: 2`** on every ioredis client. Version 6 defaults to RESP3;
  RESP2 keeps the behavior production already runs on.
- **Run Lua through `redis.defineCommand`**, as `roomCas` in
  `RedisRoomStore.ts` does, not `EVAL`.
- **Give each subscriber its own connection** with `redis.duplicate()`, and
  release it on unsubscribe. A subscribed connection rejects other commands.

## CORS and rate limits

- **`ALLOWED_ORIGINS`** falls back to localhost when unset, never `*`. A
  deployed server without it blocks the web client.
- **`TRUST_PROXY_HOPS`** must match the host: 1 on Vercel, 3 on Render. Too low
  puts players in shared rate-limit buckets; too high lets a client dodge the
  limit by faking `X-Forwarded-For`. `docs/DEPLOY.md` has the live check.
