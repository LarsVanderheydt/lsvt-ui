# Changelog

Every published version of `@lsvt/ui` has an entry here, newest first. Pin
one of these versions exactly. Up to 0.6.3 the package was `@crew/ui`.

Every change to the package adds its bullet under `## [Unreleased]` in the
same commit. Publishing turns that section into the new version's entry, and
is refused while it is empty or has no summary.

From 0.7.0 an entry opens with a summary: two or three sentences on what
matters to someone using the package. After it come
[Keep a Changelog](https://keepachangelog.com/) sections, each a list of
bullets, from this set only: `### Added`, `### Changed`, `### Fixed`,
`### Deprecated`, `### Breaking`, `### Removed`.

## Versioning

[Semver](https://semver.org/), counted from the consumer's side. The number
is resolved for real by the package manager of every app that installs it,
so it has to say what kind of change a consumer is taking.

- Before 1.0.0: a breaking change bumps the minor (`--minor`), anything
  additive or a fix bumps the patch (the default).
- From 1.0.0: major (`--major`) for breaking, minor for additive, patch for
  fixes.

A published version is never reused: npm refuses a second publish of
the same number, so a bad release is fixed by the next one.

## Public API

`api.snapshot.json` is the public surface: every export of `.` and
`./tokens` with a component's own props, the `ui-` classes and the `--ui-*`
hooks the component CSS declares or reads.

## Deprecation

A consumer pins an exact version and upgrades on its own schedule, so a
name it uses never disappears without one release that warns first.

- Deprecating, in a minor (`--minor`): the old export, prop, class or hook
  keeps working and names its replacement. An export or prop gets a
  `@deprecated` JSDoc tag; a class stays in the selector beside the new one
  and a hook stays as the fallback (`var(--ui-new, var(--ui-old, …))`), each
  with a `/* @deprecated use … */` comment. The entry lists it under
  `### Deprecated`; the snapshot keeps the name.
- Removing, in a later release than the one that deprecates it, once web
  no longer uses it: a minor (`--minor`) before 1.0.0, a major (`--major`)
  from 1.0.0, as Versioning says. The entry lists it under `### Breaking`
  and `### Removed`.

## [0.6.3] — 2026-12-23

### Added

- `crew-ui init` and `crew-ui mcp`: the package ships its own docs MCP server.
  `pnpm exec crew-ui init` adds it to `.mcp.json` and points each app's
  `CLAUDE.md` at the agent rules. It runs on plain Node over stdio, and in a
  monorepo one server answers each app from the version that app installs.
- Optional peer dependencies `eslint` and `typescript-eslint`, beside
  `stylelint`: the server's `ds_check` needs all three to lint.
- Docs for that server: a "Docs MCP server" page in the Storybook and a section
  in the README.
- `Progress`: `layout="inline"` puts the label and the track on one line, with
  no visible percent, for a list row whose label already says the amount. A
  long label wraps and leaves the track at least 48px.
- `Collapsible`: contract rule `collapsible/one-left-edge` (error, ESLint). Folds
  in one list share one left edge; the lint reports an element in a `.map`
  callback whose start padding or margin, inline or from an added class, is
  there for some items only.
- `Link`: a native anchor in the theme's accent ink. `variant="inline"` (the
  default) is underlined at rest, `variant="standalone"` on hover only, and
  `external` opens a new tab with a ↗ and "(opens in a new tab)" in the
  accessible name. Hooks: `--ui-link-fg` and `--ui-link-fg-hover`.
- `linkHarness` in `@crew/ui/testing`.

### Changed

- Lint: `alert/no-commit-inside`, `card/one-action` and
  `collapsible/plain-summary` count a `Link` as they count an `a`.

### Fixed

- The docs index (`dist/ds-index.json`) names the version it ships in. In 0.6.0
  to 0.6.2 it named the version before, so docs tools warned about a mismatch.
- `Tabs`: a row too long for its box fades at each edge that hides tabs, and a
  focused or selected tab scrolls clear of the fade. The second press of a
  double-click or double-tap does nothing, so it cannot select the neighbour.

## [0.6.2] — 2026-12-22

### Fixed

- `plain.css`: a comment marks `--ui-label-size`, `--ui-label-case` and
  `--ui-label-track` as shared base tokens, not Field hooks: Field, KeyValue,
  Stat and Table labels read all three, Badge size and track.
- `SegmentedControl`: under a classic scrollbar the options keep their height and
  the root grows by the scrollbar, instead of the options shrinking and a
  vertical scrollbar appearing.
- `Chip`: the label no longer cuts off the bottom of g, p and y. The chip's
  height is unchanged.

### Added

- `Collapsible`: two hooks, `--ui-collapsible-pad-block` (summary block
  padding and chevron offset, default `4px`) and `--ui-collapsible-label-grow`
  (label flex-grow, default `0`), so a host can lay a full-width grid in the
  summary without selecting `.ui-collapsible*`.
- `KeyValue`: `layout="inline"` sets the pairs side by side in a wrapping
  row, label above value and left-aligned, with no divider, for 2–5 short
  facts about one record; `--ui-key-value-inline-gap` sets its gaps
  (default `12px 40px`).
- The contract lint plugins ship in the package: `@crew/ui/lint/eslint` and
  `@crew/ui/lint/stylelint`, each with the plugins as default export and
  `lintLevels` for the rule levels the rules files set. They need
  `stylelint`, now an optional peer dependency.

### Changed

- Dev tooling: Storybook 11.0.7, Vite 8.4.4, Vitest 5.1.2, `@vitejs/plugin-react`
  6.3.1, `@types/react` 19.3.4. No change to the published code.

- The published `dist` is emitted by TypeScript 7.1.2: the `typescript`
  devDependency is a plain 7.1.2 pin instead of the `@typescript/typescript6`
  alias, and `@typescript/native` is gone. The Storybook docs helpers
  `hostTagsOf` and `snippetMarkup` parse and transpile snippets through
  `typescript/sync` and `typescript/ast`.

## [0.6.1] — 2026-12-19

### Added

- Alert and Button: `style` is the documented layout hook. It lands on the
  root, so a max-width, margin or alignment places the component without a
  wrapper; there is still no `className`. Rules files gain
  `alert/style-places-the-box` and `button/style-places-the-button`.

### Changed

- Dune theme: `--ui-ok-soft` and `--ui-warn-soft` mix in srgb at 22% (was
  oklch at 18%), so the ok alert reads warm cream and the warn alert
  gold-brown instead of grey and mauve.
- 0.6.0 already shipped this, its entry missed it: the plain theme's
  compact density (the default) sets `--ui-radius: 0` (was `8px`), so
  Alert, Card, Skeleton and Stat have square corners unless the app sets
  their radius hook (`--ui-alert-radius`, `--ui-card-radius`,
  `--ui-skeleton-radius`, `--ui-stat-radius`).

## [0.6.0] — 2026-12-19

### Added

- `AGENTS.md` and per-component `rules/*.md` ship in the package, so
  agents in consumer apps can read each component's Contract lines.
- `ds-index.json`: one entry per component with its props, defaults,
  `@deprecated` tags, the base tokens it reads and up to 3 story snippets.
- `@crew/ui/testing`: harnesses for every component (Alert, Badge, Button,
  Card, Chip, Collapsible, Field, Input, KeyValue, Meter, Progress,
  SegmentedControl, Skeleton, Stat, Table, Tabs, Toggle).
- Input: a decorative `leading` slot.
- Field: `FieldControl` and `FieldControlContext`.
- Dune theme skin for Chip.

### Changed

- Button, Input, Field and Tabs are hand-built on native elements;
  `@base-ui/react` is no longer a dependency.
- SegmentedControl: right-to-left arrow keys, a dev warning on duplicate
  values, fixed widths.
- Tabs falls back to a remaining tab when the selected one is removed and
  keeps a tab stop when items shrink.
- Meter keeps its proportions with many parts, tiny shares and bad counts,
  and prints >99.9% for a share just short of the whole.
- Toggle returns to `defaultChecked` on form reset and keeps a click made
  right after a reset.
- The plain theme's compact density uses the Dune spacing scale.
- `storybook` is an optional peer dependency.

### Breaking

- Button and Input props no longer extend Base UI's props: `render` and
  `nativeButton` are gone; the props are the native element's.
- `FieldDescribedByContext` is removed; use `FieldControlContext`.

### Removed

- `FieldDescribedByContext`.
- The `@base-ui/react` dependency.

## [0.5.0] — 2026-12-10

### Added

- README with install and usage, published with the full changelog
  appended, so every version page in the registry shows its history.
- UiProvider: a theme root that sets `data-mode` and `data-density`, hosts
  portalled content inside the theme (`usePortalContainer`) and carries a
  CSP nonce (`useUiNonce`).
- `useMediaQuery`, `useReducedMotion` and `REDUCED_MOTION_QUERY`.
- Input: an aria-hidden "!" mark (`--ui-input-invalid-mark`) shows while
  the input is invalid, inside an always-rendered `.ui-input__frame`.

### Changed

- Changelog entries use Keep a Changelog sections; 0.1.1 to 0.4.0 are
  rewritten into them.
- Input: `style` lands on the frame, not the native input, so a width or
  flex moves the field and its mark together; `--ui-input-*` hooks set
  there still reach the input.
- Button: text children truncate on one line in `.ui-btn__label`; an
  element child such as an icon sits beside it in `.ui-btn__icon`. The
  secondary edge uses `--ui-line-ctl`.
- Toggle and Progress are hand-built without Base UI, with the same
  classes, ARIA and `data-*` attributes; Toggle renders its hidden input
  only when given a `name`.
- Dune: the Toggle thumb keeps the plain fallback, since a cream thumb is
  under 3:1 on the amber and gold tracks.

### Fixed

- Tabs: with every tab disabled the first is selected, instead of none;
  a disabled tab is never the default.
- Tabs: a leaving panel is hidden at once, and the tab rule no longer
  clips the selected tab's mark when the list scrolls.
- Toggle: the switch inherits the font, so it lines up with its label.
- Input: a disabled invalid input shows no mark.
- `contrastBetween` composites a part-transparent text colour over the
  fill, as Chromium paints it.

### Breaking

- Button no longer accepts `render` or `nativeButton`: it is always a
  native button.
- Input `style` takes a plain `CSSProperties` object only; Base UI's
  state function form is no longer accepted.

### Removed

- Button `render` and `nativeButton` props.

## [0.4.0] — 2026-12-09

### Added

- SegmentedControl: a single-choice radio group (WAI-ARIA radio pattern)
  with roving tabindex, arrow keys that wrap, Home/End, optional counts,
  controlled and uncontrolled value and disabled options; the count ink has
  the `--ui-segmented-count-fg` hook.
- Input: a read-only Input drops its edge and hover lift for a flat tint
  (`--ui-input-readonly-bg`), so it no longer looks editable.

### Fixed

- Input: a caller's `aria-describedby` no longer replaces Field's hint and
  error ids in server markup; the caller's ids come first, as Base UI orders
  them once mounted.

## [0.3.0] — 2026-12-09

### Added

- Table: a semantic table in a labelled scroll region, with column and row
  groups, a sticky header row and row header column, controlled sort
  (`aria-sort`, Table never sorts itself), right-aligned numeric columns
  with muted zeros, and a row cap with a Show all button.
- `--ui-text-faint` theme token for disabled text and placeholders, so they
  stay as far from live text as before the `--ui-text-3` lift.

### Changed

- `--ui-text-3` is lifted in plain light and Dune, so muted text meets AA
  on the page, a Card and the raised fill.
- Field: a hint or error with a long unbroken value wraps instead of
  overflowing its column.

### Breaking

- Field's hooks are renamed: `--ui-label-fg` to `--ui-field-label-fg`,
  `--ui-label-font` to `--ui-field-label-font`, `--ui-hint-fg` to
  `--ui-field-hint-fg`, `--ui-hint-error-fg` to `--ui-field-error-fg`.

### Removed

- The old Field hook names `--ui-label-fg`, `--ui-label-font`,
  `--ui-hint-fg` and `--ui-hint-error-fg`.

## [0.2.0] — 2026-12-09

### Added

- Meter: one flat bar of segments sized by share of the sum, with a legend
  of swatch, label, count and share; tones read `--ui-meter-tone-1` to
  `--ui-meter-tone-6`.

### Changed

- The plain theme follows `prefers-color-scheme` when no `data-mode` is
  set; an explicit `data-mode` on `<html>` or any ancestor still wins.

## [0.1.1] — 2026-12-09

### Added

- First published version: the core components Alert, Badge, Button, Card,
  Chip, Collapsible, Field, Input, KeyValue, Progress, Skeleton, Stat, Tabs
  and Toggle.
- The plain and dune themes and `@crew/ui/tokens`.
- JS, `.d.ts` and CSS in `dist/`.
