# Project Memory

Traps in tooling, CI, dependencies and devices. Rules about the code itself
live in the `AGENTS.md` files; the root one says where a new finding goes.

## Lint, format and tests

- **`expo lint` caches results.** An `import/no-unresolved` error recorded while
  `dist/` was missing keeps coming back after a rebuild. If `npx eslint <file>`
  passes and `expo lint` fails, delete `apps/client/.expo/cache/eslint/`.
- **`lint:md` and `format` skip every dot-directory** (`.github/`, `.claude/`
  and so on), because their globs ignore dotfiles. Pass those files by explicit
  path.
- **`npm run format -- --check` still rewrites files.** Use
  `npx prettier --check <files>`.
- **Don't start a wrapped markdown line with `+`, `-` or `*`.** Prettier turns
  it into a list item.
- **VS Code "Could not find config file."** comes from the ESLint extension
  probing root-level files, not from a missing `.eslintrc`.
  `.vscode/settings.json` limits `eslint.probe` for this. Don't use
  `eslint.validate` instead: it shows the same failure on every server and
  game-logic file.
- **New vitest configs** in the server and game-logic packages must be
  `vitest.config.mts`, or Vite warns about ESM in CommonJS.

## Codacy

It blocks a PR on any new issue, and runs rules the local lint doesn't.

- **Limits:** 50 lines of code and complexity 15 per function, 8 parameters
  (each destructured prop counts), 500 lines per file. A file also counts as
  complex when its functions' complexity adds up to more than 20. Check first:
  `uvx lizard -l typescript -T nloc=50 -C 15 -a 8 -w <files>`
- **Editing a function's first line** re-reports its old size findings as new.
- **A "huge function" is often Lizard losing where a function ends.** Look for
  one whose end line is the file's last. Known triggers:
  - an inline `React.FC<{ … }>`: use a named props interface
  - a JSX spread: pass one object prop
  - a bare attribute: write `transparent={true}`
  - a hyphenated attribute after a `{…}` one: put it first
  - `&apos;` in JSX text, or a comment between attributes
  - a `<` comparison in a `.ts` file: write `0 > money`
- **Rules to write for:**
  - mark an unawaited promise with `void`
  - give an arrow that calls a void function a block body
  - use a `switch`, not `record[variable]`
  - split `if (a || !b) return` into two `if`s
  - read a cancelled flag through a function, because a second check after an
    `await` is reported as always false
- **False positives:** it can't resolve `@trade-tycoon/game-logic` types. Turn
  the finding off in Codacy, not with an inline `eslint-disable`, which is
  itself a finding.
- **Excluding a root-level file:** `**/x` globs don't match it. Exclude it per
  engine: a global exclusion also hides the lockfile from the security scan.
- **A PR's issues are readable without a token** at
  `app.codacy.com/api/v3/analysis/organizations/gh/soham2008xyz/repositories/trade-tycoon/pull-requests/<n>/issues?status=new`.

## Dependencies and Expo upgrades

- **Never bump an Expo-pinned package alone.** They move with an SDK upgrade,
  together with the root `overrides`; a lone bump breaks `npm ci`.
  `.github/dependabot.yml` lists them, and why TypeScript 7 and ESLint 10 wait.
- **Every Dependabot `ignore` needs `update-types`.** A name-only rule also
  hides security PRs.
- **Dependabot security PRs skip those ignores** and can drag in an SDK bump.
  Revert the bump and keep the real fix.
- **SDK upgrades:** `npx expo install --fix` doesn't move packages pinned in
  `overrides` or `expo.install.exclude`. Update those by hand, then regenerate
  `package-lock.json` from scratch; old entries cause ERESOLVE.
- **Keep `react-native-reanimated` at 4.5.5 or later.** Older versions can
  leave the bottom sheet off screen after a few games, while its logs say it
  is open.
- **Keep the `@gorhom/bottom-sheet` patch** in `patches/` until an upstream
  release includes it.
- **Don't add back `expo-build-properties`** for the iOS scene lifecycle. The
  SDK 58 template covers it.
- **Use npm 11 (Node 24).** npm 10 rejects the lockfile, and `npm install`
  under it strips fields from it.

## Builds and deploys

- **`expo prebuild` edits `apps/client/package.json`.** Revert that.
- **`pod install` fails with an ASCII-8BIT error** unless `LANG=en_US.UTF-8` is
  set. If it refuses after `expo-modules-core` changed, run
  `pod update ExpoModulesCore ExpoModulesWorklets --no-repo-update` in
  `apps/client/ios`.
- **`npm run vercel-build` rewrites every PNG in `apps/client/public/`.**
  Restore the ones you didn't mean to change. The link-preview image has its
  own script, `generate:og`.
- **CI runs on Ubuntu**, so it can't catch iOS crashes.
- **The Render workspace has room for one free web service.** A second would
  use up the monthly hours and suspend them all.

## Checking UI by hand

- **Toasts last 3 s** and browser-pane screenshots can lag by seconds. Raise
  `Toast`'s `duration` for the check, then revert. Measure positions with
  `getBoundingClientRect`, not from screenshots.
- **Modals render outside `#root` on web.** Snapshot `document.body`.
- **To land on a tile,** pass `die1` / `die2` in the roll handler for the
  check, then revert.
- **After changing the simulator's text size, relaunch the app.** Text that
  didn't re-render keeps its old height and looks cut off.
- **Still unchecked on a device:** Android Back, Android opacity and sheet
  stacking, native Copy / Share, and VoiceOver.
