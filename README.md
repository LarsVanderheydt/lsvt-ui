# @lsvt/ui

React components, two themes (plain and dune) and design tokens. The
components are hand-built, style themselves with `ui-` classes and expose
`--ui-*` CSS custom properties as their only styling hooks.

MIT licensed. Up to 0.6.3 the package was named `@crew/ui` and was not on
npmjs.

## Install

Pin one version exactly; the [releases](https://github.com/LarsVanderheydt/lsvt-ui/releases)
list them:

```sh
pnpm add --save-exact @lsvt/ui@<version>
```

At the root of a pnpm workspace, add `-w`: pnpm can refuse the command there
without it.

React 19 and React DOM 19 are peer dependencies.

## Docs for coding agents

The package ships an MCP server with the docs of the installed version. In the
app's folder:

```sh
pnpm exec crew-ui init
```

This adds the server to `.mcp.json`, the package's agent rules to `CLAUDE.md`
and a skill for making a theme to `.claude/skills/`. It works in a monorepo too, with one server for all apps. The
server's `ds_check` tool lints TSX only when the app also has `eslint` and
`typescript-eslint`, and a stylesheet, when the call sets `language` to `css`,
only when it has `stylelint`. All three are optional peer dependencies.

For Claude Code, `pnpm exec crew-ui init rules-hook` also adds a hook that gives
the agent the rules of the components a file imports. It shows the change to
`.claude/settings.json` and asks first; `--remove` takes it out again.

## Telemetry

The lint plugins and the hooks log which rules an agent was shown and which
violations they found, in `.crew-ui/telemetry/` in your checkout;
`CREW_UI_TELEMETRY=0` stops that. Nothing is sent unless you run
`pnpm exec crew-ui telemetry on`. Totals per day and rule then go to
`https://crew-ui-telemetry.lsvt-labs.workers.dev` by themselves, seconds after
new activity, without paths or code. `crew-ui telemetry status` lists every field.

`crew-ui telemetry off` stops the sending for this repo from one folder, the one
that `off` and `status` name. `DO_NOT_TRACK=1` stops it from every folder, for
what runs with that variable set.

`CREW_UI_TELEMETRY_DIR` names another folder for the log, which several repos can
share. Each repo there needs a yes of its own: run `crew-ui telemetry on` in it, in
a terminal. Only the lines of that repo are then sent, as a project of its own.

A repo can log to two folders, for instance when only a hook sets the variable. It
then has a choice in each, and `off` in one leaves a yes in the other. To stop both,
run `crew-ui telemetry off` once with `CREW_UI_TELEMETRY_DIR` set to the folder the
hook uses and once without it.

## Use

Import one theme's CSS once, at the app root, then the components:

```tsx
import '@lsvt/ui/themes/plain.css'; // or '@lsvt/ui/themes/dune.css'
import { Button, Field, Input } from '@lsvt/ui';
```

Neither theme is your look? [Make your own](#your-own-theme).

`@lsvt/ui/tokens` holds the same design system as TypeScript, for code that
works outside CSS: density and shape values, palette presets and contrast
helpers.

```ts
import { COMPACT, PRESETS, tokensOf } from '@lsvt/ui/tokens';
```

`@lsvt/ui/testing` holds test harnesses: `buttonHarness(canvas)` and its
siblings return the queries a component's tests repeat. They run on
`storybook/test`, an optional peer dependency the app installs to use them.

```ts
import { tabsHarness } from '@lsvt/ui/testing';
```

`dist/` keeps extensionless imports and `import './X.css'` side-effect
imports, so the app needs a bundler (Vite, Bun). The `.d.ts` files carry no
CSS imports; a TypeScript app that type-checks its own CSS imports adds:

```ts
declare module '*.css';
```

## Your own theme

`plain` and `dune` are a start. To make a theme for your app, run this in the
app's folder and answer its questions:

```sh
pnpm exec crew-ui theme
```

It writes one CSS file with every token the components need, in dark and light
and in both densities. Import that file instead of `plain.css` or `dune.css`.

Every answer is also a flag, for a script or a coding agent:

```sh
pnpm exec crew-ui theme --name plant-shop --accent '#2f6f4e' --neutral warm --corners soft --font Figtree --out src/themes/plant-shop.css
```

- **Colour:** `--accent` takes your hex, `--preset` one of seven palettes. A hex
  sets the hue and the strength of the accent. The palette sets how light it is,
  so that text stays readable.
- **No surprises:** it never replaces a file without `--force`. Without a
  terminal it needs `--name` and a colour, and fails when they are missing.
- **Contrast:** it checks text, control edges, focus rings and chart colours in
  both modes. If button text on your accent would be too low in light mode, it
  makes that accent a little darker and says so.
- **Not checked:** placeholders and disabled text, which are faint on purpose,
  divider lines, and most settings of one component, such as
  `--ui-btn-primary-bg`.

After an upgrade or an edit, check that your theme sets every token and that its
colours still pass. This changes nothing:

```sh
pnpm exec crew-ui theme --check src/themes/plant-shop.css
```

It exits 0 when all is well, 1 when it did nothing and 2 when a token is missing
or a pair is too low. `pnpm exec crew-ui init` also gives a coding agent the
`ui-theme` skill, so it can take you through the same steps.

## License

[MIT](LICENSE). The bundled `crew-ui` command contains other packages; their
licence texts are in `dist/THIRD-PARTY-NOTICES.txt`.

## Versions

Semver, counted from the consumer's side: before 1.0.0 a breaking change
bumps the minor. Every version has a
[release page](https://github.com/LarsVanderheydt/lsvt-ui/releases) with what it
changed, and the package has the same list in `CHANGELOG.md`.

## Source

[LarsVanderheydt/lsvt-ui](https://github.com/LarsVanderheydt/lsvt-ui) has the
releases and takes [bug reports](https://github.com/LarsVanderheydt/lsvt-ui/issues).
The source is private for now.
