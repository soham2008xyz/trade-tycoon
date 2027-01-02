# `apps/client`: Agent Notes

Rules for the Expo client. Rules that span workspaces are in the root
`AGENTS.md`.

Where this file and an installed skill disagree, this file wins. In particular,
the bottom sheet stays on `@gorhom/bottom-sheet`, and there is no React Native
Testing Library, jsdom or Storybook here.

## File-extension discipline

Tests run in plain Node, so anything you want to test must load there.

- **`.ts`** holds pure logic, with no import from `react`, `react-native`,
  `expo-*` or `@expo/*`. Put the test beside it and import the `.ts` file, never
  a `.tsx`. Hooks (`hooks/use*.ts`) are the exception and may import React;
  move any rule worth testing out of them.
- **`.tsx`** holds components, and helpers that need native or Expo APIs (such
  as `session-storage.tsx`).

`screens.ts` sits in `components/` because every file in `app/` becomes a route.

## Hotseat vs online gating

Ask: **does this control belong to the player whose turn it is?**

- **Yes** (roll, buy, end turn, pay fine, manage, bankruptcy): gate on
  `isMyTurn`. `LocalGame` passes the current player's id as the local player,
  so this works in both modes.
- **No** (auction bids, accepting or cancelling a trade): the actor may not be
  the turn holder, so `isMyTurn` is wrong. Use a predicate from
  `components/multiplayer-gating.ts` that takes `isMultiplayer` and the local
  player's id.

Components call these predicates and never repeat the rule in JSX. Test four
cases for each: hotseat shows it; online shows it to the actor; online hides it
from others; a missing id hides it online and shows it in hotseat.

## Modals

A `Modal` is a separate native root. It covers everything beside it and gets
nothing from providers above it on the native side.

- **Use `FullScreenModalShell`.** On phones it draws the title and ✕, so
  children must not draw their own title, ✕, backdrop or card when
  `useGameLayout() === 'phone'`. On wide layouts the children draw them.
- **Insets:** every `Modal` needs its own `SafeAreaProvider`, or its insets are
  0 and a full-screen header sits under the notch. The shell adds one.
- **Toasts** must be drawn inside the open modal. `getToastHost` picks it and
  the shell draws it through `overlay`. A new shell modal needs a slot there,
  and its flag in `GameUI` must match the modal's own mount condition. Draw
  toasts in one place only, or they are read and dismissed twice.
- **Don't open a second `Modal` while one is open or closing.** iOS can fail to
  show it. That is why `AuctionModal` confirms a removal inline and the
  game-over card is not a modal.
- **Don't use `<Modal visible>` as a page wrapper.** It crashes on iPad.

## Online play

- **Sync** lives in `components/online-sync.ts` (`startRoomSync`): SSE on web,
  polling on native. Add new events or poll fields there, with a test.
- **Don't write reconnect code for SSE.** `EventSource` retries by itself. Only
  a stream that is fully CLOSED needs the `/reconnect` check that is already
  there.
- **Presence changes don't bump `version`.** A poll that skips unchanged
  versions must still report them.
- **Judge "was I removed?" on the lobby roster**, never `gameState.players`:
  bankrupt players are still in the room.
- **Timers:** run every game state from the network through
  `localizeTurnTimer` and draw from `expiresAt`. `deadline` is on the server's
  clock. At 0:00, wait for the server to skip the turn.
- **Leaving:** stop the sync, then POST `/leave`, then go to the menu. Without
  the POST the player's token stays on everyone's board.
- **Session storage is async.** `await clearStoredSession()` before `onBack()`,
  or the menu offers a stale Resume button.
- **Resume stays opt-in:** only `initialMode="resume"` reads the stored session
  (root `AGENTS.md`, "Resume is opt-in").
- **Share text** holds the room code only, never the token. Hide Share on web
  without `navigator.share`, where the call rejects.
- **Connection banner:** keep it in flow at the top of each layout. At the
  bottom it covered the player list.

## Game over

`state.winner` is the only signal. Turn buttons hide themselves, but trade and
manage surfaces don't: gate any new surface that should stop after a win.
"New Game" is hotseat only, because clients can't send `RESET_GAME` online.

## Layout

- **Stacking:** the board uses `zIndex` values from 10 to over 100. Keep the
  `zIndex: 0` wrapper around it in `PhoneGameLayout`, or tiles paint over the
  sheet.
- **Safe area:** nothing pads the root, so each game layout adds
  `useSafeAreaInsets().top` itself. Put the padding _outside_ the view whose
  `onLayout` sizes the board, because `onLayout` includes padding.
- **Choose placement from the measured frame** (`board-size.ts`), not the
  layout name. Landscape desktop web also counts as "tablet".
- **`TabletCenter` has fixed slots** so controls don't move during a turn. Put
  a new button in a slot; don't add a row.
- **Phone sheet:** fixed snap points need `enableDynamicSizing={false}`, and
  nested scrolling breaks, so `Expanded` renders a plain `View` when jail makes
  the whole sheet scroll.
- **Side of the color bar:** tiles put it toward the board and tokens toward
  the outer edge. Change `Tile` and `token-position.ts` together.
- **Owner marks:** show only the player's shape on a tile. The owner's name
  goes in `TileInfoModal`.
- **Board text** needs `maxFontSizeMultiplier={1}`, icon glyphs included: tiles
  have fixed sizes. Panel text should scale and wrap.
- **Check tile changes at the 320px board** (`MIN_BOARD_SIZE`), where the space
  is tightest.
- **On web, `flex: 0` overrides `width`.** Use `flexGrow: 0`, `flexShrink: 0`
  and `flexBasis: 'auto'`.

## Platform traps

- **Worklets:** every helper called from a Reanimated worklet needs its own
  `'worklet'` directive. Web and vitest pass without it; iOS throws on the
  first token move. Run a token move on iOS after touching `token-position.ts`.
- **Web-only APIs:** guard `localStorage` and `EventSource`.
- **Android Back:** every screen except the main menu calls
  `useAndroidBack(handler)`. Without it Back closes the app.
- **Android opacity:** don't fade a container whose children have `elevation`
  or `boxShadow`; each shadow shows through as a box. Drop the shadow, or set
  `needsOffscreenAlphaCompositing`.
- **Text inputs:** wrap the screen in `ui/KeyboardAwareScreen` and give inner
  scroll views `keyboardShouldPersistTaps="handled"`.
- **Orientation:** keep `expo-screen-orientation` in the `app.json` plugins.
  Without it the native lock fails silently.
- **New native modules** need a dev-client rebuild. A "missing native module"
  crash after a pull means an old build.
- **Refs:** the React Compiler lint rejects writing `ref.current` during
  render. Assign it in an effect, as `useAndroidBack` does.
- **Resetting state when a prop changes:** do it during render
  (`if (changed) setX(...)`), not in an effect. `useDisplayedTrade` and
  `useTradeDraft` are deliberate exceptions; their comments say why.

## Theming

- **No color literals in components.** Use `useTheme()` with a
  `createStyles(theme)` factory. Add a token to both themes if none fits.
- **Choose a token by role, not value.** `#fff` was both a surface and a button
  label.
- **Every `Text` needs a color.** The default is black, which vanishes in dark
  mode. `TextInput`, the bottom sheet and the navigation card default to white.
- **The board stays light in dark mode:** group colors, tiles, buildings,
  tokens and dice don't theme. Text on the board keeps a fixed dark color.
- **Text on a group color** uses `textColorOn(fill)`, never fixed white.
- **Draw a player with `PlayerMarker`**, never a plain colored `View`: players
  are told apart by shape as well as color.

## Accessibility

- **Say in text what sighted players see.** Build the label in a tested `.ts`
  helper such as `tile-labels.ts` and pass it as `accessibilityLabel`.
- **Use `aria-checked`, `aria-disabled` and `aria-hidden`.** react-native-web
  ignores `accessibilityState`.
- **Toggle rows keep `role="button"` with `aria-pressed` on web.** Space does
  nothing on `role="checkbox"` there.
- **Tax tiles have a `price` but can't be owned.** Key owner text on tile type.

## Web document

`app/+html.tsx` replaces the generated HTML and is the only home for the
description and Open Graph / Twitter tags. Repeating them in a `<Head>` or a
bare `<meta>` ships duplicates. Keep `ScrollViewStyleReset`, the
`useServerDocumentContext()` spreads, the color-scheme styles and absolute URLs.
The host is `https://trade-tycoon.sohambanerjee.me`; `trade-tycoon.vercel.app`
belongs to someone else.

## Analytics

`components/analytics.ts` does nothing without `EXPO_PUBLIC_GA_MEASUREMENT_ID`
and a `document`. Check `document`, not `window`, which React Native also
defines. Send an event only after its request succeeds, and never include
names, room codes or tokens.

Read env vars by their full literal name
(`process.env.EXPO_PUBLIC_GA_MEASUREMENT_ID`), the only form Expo inlines.
Metro caches the value, so pass `--clear` to `expo export` after changing one.
