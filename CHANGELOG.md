# Changelog

Every published version of `@lsvt/ui` has an entry here, newest first. Pin
one of these versions exactly. Up to 0.6.3 the package was `@crew/ui`.

Every change to the package adds its bullet under `## [Unreleased]` in the
same commit. Publishing turns that section into the new version's entry, and
is refused while it is empty, has no summary, or needs a larger bump than the
one asked for.

From 0.7.0 an entry opens with a summary: two or three sentences on what
matters to someone using the package. After it come
[Keep a Changelog](https://keepachangelog.com/) sections, each a list of
bullets, from this set only: `### Added`, `### Changed`, `### Fixed`,
`### Deprecated`, `### Breaking`, `### Removed`.

## Versioning

[Semver](https://semver.org/), counted from the consumer's side. The number
is resolved for real by the package manager of every app that installs it,
so it has to say what kind of change a consumer is taking.

- Before 1.0.0: a breaking change, a removal or a deprecation bumps the minor
  (`--minor`), anything additive or a fix bumps the patch (the default).
- From 1.0.0: major (`--major`) for breaking and removals, minor for additive
  and deprecations, patch for fixes.

A release is refused when its bump is smaller than its `### Breaking`,
`### Removed` or `### Deprecated` section needs. A larger one is fine.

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

## [0.10.0] — 2027-01-01

A `Link` or `Breadcrumbs` step to an `http(s)://` address now opens in a new tab;
pass `external={false}` for your own app. `crew-ui init` can add the lint hook and
the ESLint and stylelint rules, and `VisuallyHidden` and `useCopyToClipboard` are new.
With a yes from `crew-ui telemetry on`, daily totals now upload by themselves; a yes
from before this version no longer counts.

### Breaking

- `Link`, and the steps of `Breadcrumbs`: an `http://`, `https://` or `//`
  address opens in a new tab without `external`, with the ↗ and
  "(opens in a new tab)" in the accessible name. Pass `external={false}` for an
  absolute address of your own app, which `Link` cannot recognise. Where you
  pass a computed boolean, `false` keeps another site in the same tab. A test
  that finds such a link by its exact name needs the new name.

### Added

- `@lsvt/ui/lint/eslint`: the rule `ui/no-hand-formatted-numbers` reports a number
  formatted by hand: `%` or a currency sign glued to a value in a template or in JSX
  text, `toLocaleString` on a number, `Intl.NumberFormat`, and `formatPercent(x * 100)`,
  since `formatPercent` takes a ratio. Percents with decimals, dates, SQL and CSS values
  pass. `recommended` sets it to a warning, because it guesses without type information.
- The lint hook and `ds_check` run `ui/no-hand-formatted-numbers` too, and as an error:
  the hook sends each hit back to the agent. It is the one rule that also reads code
  without an `@lsvt/ui` import. The hook does that for a `.tsx` file whose nearest
  `package.json` lists the package, and never for a `.ts` file, so your own formatters
  stay out of it. The hook does not read your ESLint config: a rule you turn off there
  still runs, and a disable comment in the file does count.
- `Breadcrumbs`: `external` on an item, as on `Link`, to keep a step on an
  absolute address in the same tab or to open a path in a new one.
- `crew-ui init lint-hook`: adds `setup/lint-hook` to the project's
  `.claude/settings.json`, so Claude Code gets the contract violations in a file
  right after an edit. It shows the change and asks first (`--yes` skips the
  question), names `eslint` or `typescript-eslint` when it is missing, keeps a
  backup of the file, and `--remove` takes the hook out again. An entry you added
  by hand from the docs page is recognised. Plain `crew-ui init` writes what it
  did before.
- `crew-ui init lint-hook`: the `pnpm add` line it prints for a missing peer has
  `-w` when the app is the root of a pnpm workspace, where pnpm can refuse the
  command without it.
- `crew-ui init eslint`: adds the contract rules to the ESLint config of each app
  that uses the package. It shows the change and asks first (`--yes` skips the
  question), keeps a backup of the file, and `--remove` takes the lines out again.
  When a config is too custom to change safely, it prints the two lines to add and
  leaves the file alone.
- `crew-ui init stylelint`: adds the contract rules to the stylelint config of each
  app that uses the package, as one entry of `extends`. It shows the change and asks
  first (`--yes` skips the question), keeps a backup of the file, and `--remove` takes
  the entry out again. It prints the line to add when a config is YAML or too custom
  to change safely, and names `stylelint` when that is missing. It prints that line
  too when a config names the plugin `@lsvt/ui/lint/stylelint`, which turns no rule on
  by itself, but sets none of its rules. A config held in a variable with the entry
  only in `overrides` gets the line as well.
- Docs: the page "Docs MCP server" says that `ui/no-ui-selectors` does not report
  SCSS `@extend .ui-card` or `.ui { &-badge {} }`.
- `@lsvt/ui/lint/stylelint-config`: a config for `extends` with every stylelint rule
  of the package at the level its rules page gives it. Rules of your own config win.
- `@lsvt/ui/lint/eslint`: the named export `recommended`, a flat config with every
  ESLint rule of the package at the level its rules page gives it. It brings no
  TypeScript parser.
- `@lsvt/ui/lint/eslint`, `@lsvt/ui/lint/stylelint` and
  `@lsvt/ui/lint/stylelint-config` ship type declarations, so `tsc` accepts the
  import in a config written in TypeScript.
- `useCopyToClipboard`: copies text and returns `status` (`idle`, `copied` or
  `failed`), which resets after 1.5 seconds. It also copies where the browser's
  clipboard is missing or refused, such as on plain http, also inside a modal
  `<dialog>`. Text the user had selected stays selected, in the direction they
  dragged it.
- `VisuallyHidden`: text for screen readers only. `as` renders it as a `caption`,
  a heading, `p`, `div` or `span`, and `role` and other attributes pass through, so
  a `role="status"` line can stay mounted while its text changes.

### Deprecated

- The class `ui-link__hint` of `Link`: use `ui-visually-hidden`, the class of the
  `VisuallyHidden` that is now around the text. The old class stays on the text for
  now and no longer hides anything by itself.

### Changed

- Telemetry has a server address: with a yes, the daily totals go to
  `https://crew-ui-telemetry.lsvt-labs.workers.dev`, also for what was logged since
  that yes. Without a yes, in CI and with `DO_NOT_TRACK=1` nothing is sent.
- Telemetry of a git worktree now goes to `.crew-ui/telemetry/` in the main
  checkout, or in the repo's own folder when it is bare, so a repo and all its
  worktrees have one log and one sharing choice. Logs and choices already in a
  worktree stay there and are not read. A submodule is still a repo of its own,
  and `CREW_UI_TELEMETRY_DIR` still names another folder; a relative value now
  starts at the main checkout. A violation that lint finds in several worktrees
  counts once in each. Worktrees of a repo made with `git init --separate-git-dir`
  share a log in its git folder, apart from the main checkout.
- `crew-ui telemetry on` asks for more, so a yes from before this version does not
  count until you give it again; `crew-ui telemetry status` says so. A yes covers
  the whole repo with its worktrees and lets totals leave by themselves, today's
  included. It counts from the moment you give it, or from after the newest line in
  the log when a clock change made that later; `status` shows the time.
- In a folder that `CREW_UI_TELEMETRY_DIR` names, each repo has a yes, a token and
  days of its own, in `crew-ui-sharing/repos/`. `crew-ui telemetry on`, `off`,
  `status` and `send` are about the repo you run them in, with its worktrees; outside
  a project `on` and `off` exit 1. With a yes, the totals of that repo leave by
  themselves, as from its own folder, and no line of another repo goes along. An
  earlier yes for the whole folder no longer counts, and `status` says so: run
  `crew-ui telemetry on` in each repo that should share. The old token and days stay
  there, unused. A yes holds for the paths of the repo and the folder, so a copy of
  either sends nothing until it has a yes of its own.
- `crew-ui telemetry on` needs a terminal when `CREW_UI_TELEMETRY_DIR` names a folder
  that is not the repo's own, because a script or an agent can have the variable set
  for its log alone. Without a terminal it saves nothing and exits 1. `off`, `status`
  and `send` need none.
- `crew-ui telemetry on`, `off` and `status` say that the choice is only for the
  telemetry folder they name. A repo that also logs to another folder has a choice
  of its own there, and `off` does not change it. What is sent has not changed.
- A yes for a repo holds only where the repo was when you gave it. A repo that is
  moved or copied sends nothing until you run `crew-ui telemetry on` there, and
  `status` says so. It then gets a token of its own and starts clean, so a copy
  never replaces the days of the original. One checkout at two paths, as on your
  machine and in a dev container, keeps only the last yes: one given at either path
  ends the one at the other.
- What is logged in CI or with `DO_NOT_TRACK=1` is marked `isLocalOnly` in the log
  and is never sent, also not by a later run or by `crew-ui telemetry send`.
  `dailyTelemetryTotals` still counts it on your machine.
- With such a yes, a line that lint or a hook logs starts one
  short process of its own, which sends the totals about ten seconds later: once
  for a whole burst, never two at a time, and never from CI or with
  `DO_NOT_TRACK=1`. It ends within 90 seconds and prints nothing. After a failure
  the next activity tries again, at the earliest after five minutes. Lint and the
  hooks never wait for it. It also starts for a line that `appendTelemetry` of
  `setup/telemetry` writes to a folder named with `dir`, when the repo has a yes
  for that folder.
- `crew-ui telemetry send`: also uploads today, and the day of your yes from that
  moment on. Today is sent again when its totals changed, and one last time after
  it ended. A finished day is never counted again, and a day counted under an
  earlier yes, or by 0.9.3, is not sent. It waits up to half a minute for another
  run that is sending.
- Every telemetry line has a new `root` field, the path of the repo its file is in.
  It stays on your machine. Lines without it, as written up to 0.9.3, are still
  counted by `dailyTelemetryTotals`, but never sent: they belong to no repo.
- `setup/telemetry`: `telemetryPlaceOf` gives the folder that lines about a file go
  to, the repo they name, and whether that is the repo's own folder.
- `setup/telemetry-totals`: `dailyTelemetryTotals` takes `since`,
  `isTodayIncluded`, `lines` and `rules`. `telemetryLinesIn` reads the lines it
  counts and `telemetryRulesIn` the rules. Without them the totals are as before.
- `Menu`: the panel has a soft neutral shadow by default, stronger on a dark
  surface; `--ui-menu-shadow: none` removes it. The focused or hovered item has a
  stronger fill, `--ui-line` in place of `--ui-surface-2`.

### Fixed

- `Menu` with every item off shows a focus ring on its panel once a key is
  used, to open it or after a click.
- `crew-ui telemetry send`: a day the server refuses for good is not sent again on
  every run.
- `crew-ui telemetry send`: a day more than 366 days old by your machine's clock is
  held back, since the server takes none older than 365 days. A long backlog of such
  days no longer uses up the upload limit before newer days go. They stay on your
  machine, are counted in one line, and do not make the command exit 1.
- `ds_check`: for TSX that imports a stylesheet other than the package's own, which
  it does not see, `collapsible/one-left-edge` is now under `notChecked`, no longer
  under `checked`, with or without stylelint. That holds for a relative path and an
  alias, for `.css` and a preprocessor file such as `.scss`, and with a query such as
  `?inline`. A hit of that rule is then left out.
  The hint for a missing ESLint no longer asks for stylelint, which TSX does not need.
- `Progress` prints its percent in US English on every machine, as `formatPercent`
  does, where it followed the browser's language. `Table` prints a number that
  rounds to zero from below as `0`, not `-0`.
- `dailyTelemetryTotals`, and so what is sent with a yes, also counts lint and
  agent-error lines that were moved to `archive/<YYYY-MM-DD>/` in the telemetry
  folder, as `lint-ui-hits.jsonl.gz` and `lint-agent-errors.jsonl.gz`. Such a day
  no longer reads as one without violations. A folder without an archive counts as
  before, and a day that was sent is not sent again.
- `Table` inside a `Card`: column headers and column group headers wrap between words
  only, no longer in the middle of a word when their figures are short. A column is at
  least as wide as the longest word of its header, so a table with long header words on
  a narrow screen can now scroll sideways in its own region where it fitted before.
- Storybook: on a phone, the bar in the Anatomy of the `Meter` docs page stays
  inside its frame.
- `crew-ui init rules-hook` and `init lint-hook`: a hook with `$(…)` or backticks
  inside the quoted script path is shown and left alone. A second run or `--remove`
  took the command inside it out along with the path.
- `crew-ui init rules-hook` and `init lint-hook`: a hook that goes into the package
  folder and then runs the script from there is recognised, so no second entry is
  added beside it.
- `crew-ui init rules-hook`, `init lint-hook` and `init stylelint`: a file with a
  number such as `1.0`, `1e3` or `-0`, or with number-like keys out of order, is no
  longer refused. A key that is there twice and a number too long to keep exactly
  still are.
- `crew-ui init rules-hook --remove` and `init lint-hook --remove`: when your own
  form of the hook stands beside the entry `crew-ui` added, the message says to run
  the command again after you took yours out.
- `ds_check`, the docs MCP server and `crew-ui init stylelint`: the `pnpm add` line
  they print for a missing package works at the root of a pnpm workspace too, where
  pnpm can refuse the command without `-w`. `ds_check` does not know the folder, so
  it names both forms.

## [0.9.3] — 2026-12-28

`formatDuration` prints a length of time the same way everywhere, such as
`2m 19s` or `4d 3h`. It takes milliseconds and shows the two largest units, and
can leave the seconds out. Nothing else in the package changes.

### Added

- `formatDuration`: a plain function that prints a length in milliseconds as its
  two largest units, rounded down, such as `31s`, `2m 19s`, `1h 5m` and `4d 3h`.
  `{ smallest: 'minute' }` leaves the seconds out and prints `<1m` under a minute.
  Null, undefined and a number that is not finite print `—`.

## [0.9.2] — 2026-12-27

Three functions print numbers the same way everywhere: `formatNumber` for counts,
`formatMoney` for amounts and `formatPercent` for ratios. `crew-ui telemetry send`
is there to upload the daily totals once you have said yes, but this version has no
server address, so nothing leaves your machine.

### Added

- `formatNumber`, `formatMoney` and `formatPercent`: plain functions that print a
  count, an amount and a ratio in US English, such as `12,400`, `$1,234.50` and
  `12%`. `formatPercent` takes `0.12` for 12%. `formatMoney` takes a `currency`
  and `digits`. Null and undefined print `—`, and nothing prints as minus zero.
- `crew-ui telemetry send`: when you run it, uploads the totals of each finished
  day after the day of your yes, each day once, with a random project id. Without
  a yes, in CI or with `DO_NOT_TRACK=1` it sends nothing. This version has no server address yet,
  so the totals wait on your machine. The project id is a new field: a yes given
  before it was listed has to be given again.

## [0.9.1] — 2026-12-26

`@lsvt/ui/setup/lint-hook` shows an agent its own design-system lint errors right
after it edits a file, so it can fix them in the same turn. You switch it on by
hand. Telemetry stays on your machine: nothing is uploaded.

### Added

- `@lsvt/ui/setup/lint-hook`: a Claude Code `PostToolUse` hook on plain Node. It
  lints a file the agent just edited with only the contract rules, and gives the
  violations back as an error to fix. It needs `eslint` and `typescript-eslint`,
  both optional peers; without one it blocks nothing and logs a `not-run` line in
  `.crew-ui/telemetry/`. So does a file whose app installs 0.8.0 or older without
  `stylelint`. Add its settings entry by hand; the docs page "Docs MCP server"
  has it.

### Fixed

- The slowest of the package's own telemetry tests no longer times out on a busy
  machine.

## [0.9.0] — 2026-12-26

New components: `Breadcrumbs`, `Checkbox`, `Menu` and `ShowMoreList`.
`crew-ui init rules-hook` gives Claude Code the rules of the components a file
imports. The stylelint rules now read nested blocks and `@scope`, so CSS that
passed before can get an error, and a test that counts Tab presses past a `Tabs`
panel can need an update. Telemetry stays on your machine: nothing is uploaded.

### Added

- `Breadcrumbs`: the trail from the top page to the open one, above the page's
  heading. It takes `items` (`label` and an optional `href`) and draws each
  earlier step as a `Link`. The last step is the open page: text with
  `aria-current="page"`. Hooks: `--ui-breadcrumbs-fg`,
  `--ui-breadcrumbs-separator` and `--ui-breadcrumbs-gap`. Its test queries are
  `breadcrumbsHarness` in `@lsvt/ui/testing`.
- `Checkbox`: a yes-or-no value that a form saves on Save, where `Toggle` is for
  a setting that applies at once. It takes the same props as `Toggle` and is a
  native checkbox, so a form sends and resets it as any other. Its hooks start
  with `--ui-checkbox-`, and `checkbox/has-label` and `checkbox/controlled-pair`
  check it in ESLint. Its test queries are `checkboxHarness` in
  `@lsvt/ui/testing`.
- Docs MCP server: `ds_check` lints a stylesheet when the call sets `language` to
  `css`, with the rules of `@lsvt/ui/lint/stylelint`. It needs only `stylelint`
  in the app; without it the answer lists the rules as not checked. It refuses
  code that is not CSS, and says so when a stylesheet uses nothing of `@lsvt/ui`.
  `unknownHooks` lists each `--ui-*` property the stylesheet sets that the
  installed version does not have, with its line.
- `Table`: `rowHeaderWrap` wraps long row headers, such as keys and paths with
  no spaces, so on a narrow screen they no longer push the other columns out of
  view. The column gets no narrower than `--ui-table-rowheader-min` (`16ch` by
  default). A numeric row header stays on one line. Without the prop nothing
  changes.
- `ShowMoreList`: a list that shows its first `cap` items, with a ghost `Button`
  under it that shows the rest and hides them again. The button says how many
  are hidden ("Show 33 more"); opening moves focus to the first new item. Hooks:
  `--ui-show-more-list-columns` and `--ui-show-more-list-column-gap`. Its test
  queries are `showMoreListHarness` in `@lsvt/ui/testing`.
- `Menu`: a ⋯ button that opens a list of further actions. It takes `items`
  (`id`, `label`, an optional `note`, and a `disabledReason` for an action that
  is off) and calls `onPick` with the picked `id`. Enter, Space and Down open it
  on the first item, and Escape returns focus to the button. The panel is a
  native popover, so nothing covers or clips it. Hooks: `--ui-menu-min-width`,
  `--ui-menu-radius` and `--ui-menu-shadow`. Its test queries are `menuHarness`
  in `@lsvt/ui/testing`.
- `crew-ui init rules-hook`: adds `setup/rules-hook` to the project's
  `.claude/settings.json`, so Claude Code gets the rules of the components a
  file imports. It shows the change and asks first (`--yes` skips the question),
  keeps a backup of the file, and `--remove` takes the hook out again. Plain
  `crew-ui init` writes what it did before.
- `setup/telemetry-totals`: reads the local telemetry folder and returns totals
  per day, rule and package version, without paths, sessions or fingerprints.
  Lint-hit lines now carry a `version`. Nothing is uploaded.
- `crew-ui telemetry on`, `off` and `status`: store whether this project shares
  its daily totals, and show what decides that and every field it covers. Off
  until you turn it on, and always off in CI and with `DO_NOT_TRACK=1`. The
  choice sits beside the local log and stays out of git, so it is yours and not
  your team's. This version uploads nothing.

### Changed

- `Alert`: a `Link` in the message has the colour of the message, in each tone,
  instead of the accent colour. It keeps its underline and its hover colour. Set
  `--ui-alert-link-fg` for another colour; a `--ui-link-fg` you already set still
  wins.
- `field/one-input` also reports a `Checkbox` inside a `Field`.
- `alert/inline-link`, a new ESLint rule, reports a `standalone` `Link` inside an
  `Alert`: it has the colour of the message, so only an underline marks it. It
  reads the `title` too, and a `variant` written as a ternary or a plain template
  string.
- The theme check measures `--ui-link-fg` and `--ui-link-fg-hover` on the
  `--ui-alert-*-bg` fills a theme sets, not only on the default ones.
- Tabs: Tab from the row goes straight to the first control when the panel's
  content starts with one, so the page no longer scrolls to the panel first. A
  panel that starts with text, a picture or a disabled control stays a Tab stop.
  The panel checks again when its content loads late. In Safari, plain Tab skips
  native buttons, links, checkboxes, radios and file inputs that have no
  `tabindex`, so it passes a panel that starts with one and holds no other
  control Tab reaches; Option+Tab reaches it. A test that expects `tabindex="0"`
  on every panel, or counts Tab presses past one, needs an update.

- `setup/telemetry`: an agent-error record can carry `suppressed`, for a violation
  under a disable comment. `setup/telemetry-totals` then counts it as suppressed
  where it counted it as fixed.
- `setup/telemetry`: the types know a third kind of agent-error line, `not-run`, for
  a pass whose lint could not load or run. `setup/telemetry-totals` leaves it out.

### Fixed

- `setup/rules-hook`: a payload that starts with a byte order mark is read. It gave
  no rules before.
- `@lsvt/ui/lint/eslint` loads in an app that has no `stylelint`, so `ds_check`
  lints TSX there too. Without it `collapsible/one-left-edge` cannot read CSS and
  passes a file that imports a `.css` file. `@lsvt/ui/lint/stylelint` still needs
  `stylelint`.
- `Toggle`: the track and thumb show in forced colours, such as a Windows contrast
  theme. They vanished there, and only the label was left.
- `Meter`: the stacked bar fills its width when the parts add up to less than 1,
  such as a spend of $0.25 and $0.15. It stopped partway before.
- The examples of `Toggle` and `Card` match what they show: no shelf has more
  returns than sales, and the question of the long `Card` asks for the file that
  answers it.
- Docs: a hooks table lists a hook once for each fallback or property it sets, and
  no longer repeats a row.
- Docs: a hooks table shows the whole fallback of a hook, such as
  `calc(var(--ui-ctl-h) * 0.45)`, and names the CSS property a hook sets where it
  named a private `--_` one. The Alert page shows `color of Link` for
  `--ui-alert-link-fg`.
- Docs: a hooks table names every CSS property a hook sets, not only the first,
  on the Card, Checkbox and Table pages.
- Docs: the Skeleton page shows what a label says after "Loading", in the rules
  and in the props table; the words were missing.
- The rules of `Field` and `Input` agree on a filter above a list or table: it
  sits in a `Field`, or stands alone with an `aria-label` when it is the only
  control there and has a search glyph. `field/label-noun` allows a label such
  as "Search notes".
- The examples of `Input` follow its own rules: the seed packet and the door code
  sit in a `Field`, and the search example has an example value as placeholder.
- The disabled and long-value examples of `Input` sit in a `Field` too, and the
  disabled one has a hint that says why it is off.
- The rules of `Table` say that a click focuses the first revealed row header
  too; they said only a script could.
- The package's own telemetry tests pass in any order.
- The package's own test runs remove the temp folders they make, also when a
  run is killed. Nothing changes for an app that installs the package.
- `crew-ui init` keeps a `--root` that stands before `mcp` in your `.mcp.json`
  entry, and keeps the line ending most lines of a file have. A `CLAUDE.md` that
  is a folder, a link to itself, or a link into a folder that is not there, stops
  it before any file is written, with what to do.
- `crew-ui init` says so when a code fence or HTML comment that is never closed
  takes in the line it adds to `CLAUDE.md`, and no longer counts a line inside a
  closed comment. Apps whose `CLAUDE.md` links to one file all get their line in
  one run.
- Docs MCP server: the error for an unknown `app` names the folders it skipped
  as build output.
- The `flat-fill` stylelint rules report a border, outline or shadow in a nested
  block too, such as `.ui-badge { &:hover { border: … } }` or one in a nested
  `@media`. CSS that passed before can get an error.
- The stylelint rules read `@scope` too: `@scope (.ui-badge)` is reported as a
  `.ui-*` selector, and a border, outline or shadow inside it as an edge on the
  badge. A block named only in the limit, `to (.ui-badge)`, is a selector but not
  an edge. CSS that passed before can get an error.
- The stylelint rules find the limit of an `@scope` past a comment or a quoted
  bracket, and the selector rules read the `scope(…)` of an `@import`. CSS that
  passed before can get an error. The `flat-fill` rules no longer report a class
  named only in a comment or a string, such as `[title=".ui-badge"]`.

## [0.8.0] — 2026-12-23

Make a theme for your own app: `crew-ui theme` asks for a colour, a font and
corners, and writes one CSS file with every token the components need. It checks
that text and controls stay readable, and `crew-ui theme --check` tells you after
an upgrade what your theme misses. `plain` and `dune` are unchanged.

### Added

- `crew-ui theme`: makes a theme for your app. It asks for a name, a main colour
  (a preset or your own hex), a background tint, corners, a font and a file, or
  takes them as flags, and writes one CSS file that needs no other theme. It
  checks the contrast of text, control edges, focus rings and chart colours, and
  makes a light accent a little darker when button text on it would be too low.
  Placeholders, disabled text, divider lines and most settings of one component
  are not checked. It never replaces a file without `--force`.
- `crew-ui theme --check <file>`: names the tokens a theme of your own misses, so
  you notice when a new version needs one, and names each checked colour pair
  that is too low. It only reports.
- A `ui-theme` skill, in `skills/`, with which a coding agent takes a person
  through `crew-ui theme`. `crew-ui init` adds a pointer to it in
  `.claude/skills/`. Delete the marker line in that file to keep your own version.
- A public repository, linked from the npm page, with a release page per version
  and a place to report bugs.

### Changed

- The npm page shows what is new in the newest version and links to all releases,
  instead of the whole changelog. `CHANGELOG.md` in the package still has every
  version.

## [0.7.0] — 2026-12-23

The package has a new name, `@lsvt/ui`, and is on public npm under the MIT
licence. If you used `@crew/ui`, replace the name in your imports and config;
the components, CSS classes and theme tokens keep their names. New in this
version is a compact `Meter` for table cells.

### Breaking

- The package is now `@lsvt/ui`, on public npmjs. `@crew/ui` stops at 0.6.3. To
  move: replace `@crew/ui` with `@lsvt/ui` in `package.json`, imports, CSS
  imports and lint configs, drop the `@crew:registry` line from `.npmrc`, install,
  delete the `@crew/ui` line from `CLAUDE.md` and run `pnpm exec crew-ui init`
  again. The `crew-ui` command, the `ui-` classes and the `--ui-*` hooks keep
  their names. The lint plugins check imports from `@lsvt/ui` only.

### Added

- MIT license, in `LICENSE`. The licence texts of the packages inside the
  bundled `crew-ui` command are in `dist/THIRD-PARTY-NOTICES.txt`.
- `CREW_UI_TELEMETRY` set to `0`, `false` or `off` turns the telemetry off: no folder and no file is
  written.
- `crew-ui mcp` and `crew-ui init` also read an installed `@crew/ui`, so one
  server answers a workspace that is halfway through the move.
- `@lsvt/ui/setup/rules-hook`: a Claude Code `PostToolUse` hook on plain Node.
  When an agent reads or edits a file that imports from `@lsvt/ui`, it hands over
  the Contract lines of those components from the installed version, once per
  session. Nothing turns it on by itself.
- `@lsvt/ui/setup/telemetry`: the JSONL writer the hook and the lint plugins
  share, for rule exposures, lint hits and agent errors.
- `CREW_UI_TELEMETRY_DIR`: the folder telemetry goes to. A relative value starts
  at the project root.
- `Meter`: `layout="compact"` is a 56px bar with no legend for a table cell,
  hidden from assistive tech because the cell prints the count and the share.
  `total` sets the whole the segments are part of; what they leave is drawn as
  track. Hooks: `--ui-meter-width` and `--ui-meter-track`.
- `Meter`: contract rule `meter/compact-cell-text` (error, review), and
  `meter/legend-kept` covers the stacked layout only.
- `meterHarness`: `rest()`, the track a compact meter's `total` leaves.
- `Stat`: `value` also takes a node that draws the figure, such as a count-up
  or a toned number, and `children` holds one small inline chart under the
  hint. A string `value` renders as before.
- `Stat`: contract rule `stat/children-chart` (warning, review), and
  `stat/value-preformatted` allows a node.

### Changed

- The lint plugins log their hits to `.crew-ui/telemetry/` in the project, not to
  `~/.claude/crew-capture`, and no longer read `CREW_CAPTURE_DIR`. The folder
  ignores itself in git. In a lint-hit line the rule is `ruleId`, not `rule`.
- The examples in the rules files, the docs index and the prop docs use
  invented names, versions and figures, most of them from a plant shop.
- The examples in the stories, the rules files and the testing page have new
  labels, all set in a plant shop. Props, classes, hooks and rules are the same.
- The rules files say where the lint rules are: `@lsvt/ui/lint/eslint` and
  `@lsvt/ui/lint/stylelint`.
- `dist/` no longer holds `core/Table/tableStoryData`, which only stories used.

### Fixed

- `Tabs`: the row scrolls to the selected tab when `value` changes from
  outside, when a removed tab hands the selection on, and when items are added,
  removed, reordered or replaced. While a tab in the row has visible keyboard
  focus, that tab is kept in view instead. A render that changes only labels or
  panels leaves the row where the reader scrolled it.
- `Collapsible`: a meta longer than its row wraps under the label instead of
  overflowing a narrow card.
- `Stat`: a tile with no `value` stays level with its neighbours when
  `--ui-fs-stat` is taller than the control height.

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
