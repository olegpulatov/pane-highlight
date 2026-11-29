# pane-highlight manifest

source of truth for goals and decisions. agents check their work against it and discuss core changes with the owner before applying them.

## what it is

tern window plugin that marks the active pane in split views (optionally also a pane shown alone) and recolors it while it works as a given user or on a given host. made to be shared as open source: published defaults are universal (`root`, `prod-*`, `dev-*`); personal rules live in each user's `config.json`.

features:

- active pane: inset border and a tint of the accent color over the terminal background, tint % separate for light and dark appearance (`light-dark()`). the tint is an opaque background on purpose: in a translucent window the active pane reads better, and the translucent inactive panes keep focus on it. never turn it into a translucent layer. the body border is a `.tn-body::after` overlay above the content, so it shows on every pane type (file and similar panes fill the body with an opaque view that covered a plain box-shadow); the tint stays under such views
- single pane: off by default; config `single: true` marks also a pane shown alone (the only pane of a tab, or a zoomed pane), so it stands out of a translucent window. tern classes: alone `.on.lone`, zoomed `.on`, split `.on.multi`
- tab bar: config `tabs` (`"pills"`, `"bar"`, `"off"`, default `"pills"`): `"pills"` gives each tab, session chip and button a frosted `--tv-bg` pill, dims inactive tab names, and marks the active tab with an opaque `--tv-bg` pill bordered with the accent and tinted with it (tinted with `--tc` when the tab has its own color), so it stands out also in an opaque window; `"bar"` puts a frosted `--tv-bg` strip across `#tabbar` with an opaque active tab; `"off"` installs an empty sheet
- inactive panes: dimmed
- rules: ordered `{user?, host?, color}`; colors are palette names or css colors; user palette entries add to the built-in one. the innermost login decides (`sudo -i` inside `ssh deploy@web1` is root); for it, the first matching rule wins
- detection: running command line from `cx.session:pane("@focused")` and command events, split into commands at `;`, `&&`, `||`, `|` (`ssh`, `tern ssh`, `su`, `sudo`, `sudo su`; no user = root); remembered logins per pane (a line that is one interactive login: `ssh host`, `su`, `sudo -i`; not `ssh host cmd` or lines with separators), taken off on `exit`/`logout`, on a non-zero finish of the line that added them, and on a `cwd` event back to a directory a login was typed in (Ctrl-D; ignored while a command runs or within `CWD_GUARD_MS` of a command start/finish, and right after `exit`); the pane's foreground program from `tern process <pane> --json` (outermost ssh; foreground pid = child pid means the pane's own shell, which clears remembered logins); remoting host name and login user from `cx.hosts`; tern's own user. checked again on focus, command start/finish and `cwd` change
- cost: only the focused pane is checked and only its events update state; panes without a program (browser, file, git, …; not terminal, agent, plugin) get no `tern process` lookup; the window key that answered is remembered (one plugin copy per window), so a check costs one `tern process`; a pane no key knows is not asked again; the style sheet is installed only when the color changes

limits, by tern: inactive panes have no per-pane css hook, so only the active pane takes a rule color; panes without shell integration report no command line; sudo credential caching is per terminal, so it is not detected.

## open work

- the window half cannot learn its window key (`TERN_WINDOW_KEY` is unset in the VM, no api field), and `tern process` without `--window` asks the first window. workaround approved by the owner: ask without `--window`, then `--window 1..MAX_WINDOWS`, until status 0. assumes small numeric keys and pane ids that differ across windows; neither is documented. drop it when tern exposes the window key (bug report to file)
- tern bug report to file: in some panes `cx.session:pane(cx.session:focused())` is nil and `tern process` rejects the id (see quirks; which panes is a hypothesis). drop the `@focused` workaround and the "not asked again" rule's main use when fixed
- known gaps: Ctrl-D between two hops in the same directory sends no event; in panes `tern process` cannot find, Ctrl-D then `exit` can leave a stale color at the local shell until reload (chosen over dropping a live login's color)

testing: the plugin uses luau-only syntax, so there is no `check.lua`; verify live with `tern plugin reload` in a test window. css rendering can be checked without touching user windows: `tern serve --control SOCK`, `tern ctl --control SOCK css pane-highlight FILE`, `split right`, `dump SELECTOR`, `appearance dark`, `shot NAME`

styling relies on tern's internal pane and tab-bar selectors (`.tn-pane.on`, `.tn-pane.headed`, `.tn-head`, `.tn-body`, `.tn-veil`, `#tabbar`, `.tt`, `.tb-fill`, `.tn-session-tab`, `.tn-host-tab`); they are undocumented and may change between tern versions.

keep it readable and maintainable for future contributors. code, tooling, and documentation must earn their place.

## parts

- plugin package: `plugin.toml` + luau entry file(s), `--!strict`, at repo root
- user config: defaults in code, optional user file overrides them
- justfile: link, reload, edit-config, types, test, lint, fmt, bump
- offline check: optional `check.lua` with a fake `tern`, run by stock lua. it never shapes the plugin code: when the entry file needs luau-only features, delete the check and verify live
- texts: `README.md` (what, install, config), `CHANGELOG.md` (user-visible changes per version), `LICENSE`, `.agents/AGENTS.md`, this manifest
- tern awareness: agent rules point to public tern docs (https://docs.stencil.so/tern/), `tern help`, generated api types

## key decisions

layout

- one plugin per repo, package at repo root -> `tern plugin install github.com/OWNER/REPO` works with no path
- copy, not dependency: nothing from this repo is loaded at run time, so plugins never break when the base changes
- portable: runs wherever tern runs plugins (macos, linux, windows; window half also on ios). no owner-specific paths, nothing depends on files around the repo. paths from tern apis are fine

code

- tern apis first: before own helpers or os-specific code, use what tern docs, api types, and cli offer
- tunable numbers and values are named constants in a header block at the top of the file
- api types come from `tern plugin types .` (writes `tern.d.luau` for luau-lsp); generated per tern version, not committed

config

- tern has no per-plugin settings, so the plugin reads its own file
- defaults = the constants in the header block. user-facing ones are documented in README
- user overrides live in `config.json` in the plugin data folder (`tern.plugin.data`). tern resolves this path on every os, and the folder survives reinstall and update
- users must find the file without reading code: README gives its full path for each os
- json only, because tern decodes it; other formats need a parser copied into every plugin. a missing file or key means the default. changes apply on `tern plugin reload`

versioning

- `plugin.toml` `version` is the only version
- each finished change to plugin code or `plugin.toml` gets one bump, not each edit. docs-only or tooling-only changes may skip it
- each bump gets a `CHANGELOG.md` entry: what a user sees, newest first
- `just bump` bumps patch; an argument picks minor or major

## development

- order: finish the whole change -> run tests -> lint -> format (lint and format may swap)
- all checks run locally through `just`. no ci, no git hooks: hooks that rewrite files force agents to reread them
- lint = `luau-lsp analyze` with the generated types; format = `stylua`
- live check: `tern plugin reload` reloads host and window halves; its exit code reports host failures, window failures show as a toast

## tests

no test is better than a bad test. keep tests few.

- a test proves a claim: a decision in this manifest, a promise in README, or a bug a user really hit
- test behavior a user or caller sees, not how the code is split inside
- no copied logic: expected values are written by hand, not computed the way the code computes them
- a fake `tern` stubs only what tern provides; never mock the behavior under test
