# SynthWave '84 — a theme for [herdr](https://herdr.dev)

Neon pink and cyan over a purple dusk: a port of Robb Owen's
[SynthWave '84](https://github.com/robb0wen/synthwave-vscode) VS Code theme.

![herdr's terminal UI running SynthWave '84](screenshots/herdr.png)

<sub>The terminal UI with demo workspaces, rendered with
[VHS](https://github.com/charmbracelet/vhs) using the Ghostty palette.</sub>

There are two flavours, one for each herdr:

- [`synthwave-84.toml`](synthwave-84.toml) for the terminal UI (`herdr`), as `[theme.custom]` tokens
- [`desktop/synthwave-84.json`](desktop/synthwave-84.json) for the Herdr desktop app

The matching terminal theme is
[ghostty-synthwave-84](https://github.com/sntxrr/ghostty-synthwave-84). It
uses the same 16 ANSI colors as the desktop theme.

## Install: terminal UI

```sh
curl -fsSL https://raw.githubusercontent.com/sntxrr/herdr-synthwave-84/main/install.sh | bash
```

The installer backs up `~/.config/herdr/config.toml` next to itself and
replaces the `[theme]` section, along with the header comment a previous
theme installer left above it. It then validates the result and reloads a
running herdr. Nothing else in your config is touched. Add `--dry-run` to
see the diff first:

```sh
curl -fsSL https://raw.githubusercontent.com/sntxrr/herdr-synthwave-84/main/install.sh | bash -s -- --dry-run
```

By hand: delete your `[theme]` and `[theme.custom]` tables (TOML allows
each table only once), paste in [`synthwave-84.toml`](synthwave-84.toml),
then run `herdr server reload-config`.

## Install: desktop app

```sh
mkdir -p ~/.config/herdr-app/themes
curl -fsSL https://raw.githubusercontent.com/sntxrr/herdr-synthwave-84/main/desktop/synthwave-84.json \
     -o ~/.config/herdr-app/themes/synthwave-84.json
herdr-app do app.theme --name synthwave-84
```

Or pick **synthwave-84** in Settings. Theme files show up there without a
restart. The theme applies to the layout you're looking at. A layout that
ships its own theme keeps that theme in its other states.

## Uninstall

- **Terminal UI**: restore the `config.toml.bak-<timestamp>` the installer
  wrote, then run `herdr server reload-config`.
- **Desktop**: pick another theme in Settings, then delete
  `~/.config/herdr-app/themes/synthwave-84.json`.

## Palette

![SynthWave '84 palette](screenshots/palette.svg)

| role | TUI token | desktop color | value |
|---|---|---|---|
| editor / sidebar / activity bar | `panel_bg` `sidebar_bg` `surface_dim` | `background` `chrome` `canvas` | `#262335` `#241b2f` `#171520` |
| widgets, inputs | `surface0` `surface1` | `surface` `raised` | `#2a2139` `#34294f` |
| focused row / selection | `active_row_bg` `selection_bg` | `selected` `selection` | `#3a2540` `#413e4e` |
| text / muted / comment | `text` `subtext0` `overlay1` | `foreground` `muted` `dim` | `#e3e2e5` `#b6b1b1` `#848bbd` |
| the glow | `accent` | `accent` | `#ff7edb` |
| done / working / needs attention | `green` `yellow` `red` | `done` `working` `blocked` | `#72f1b8` `#fede5d` `#fe4450` |
| everything else | `teal` `blue` `mauve` `peach` | | `#36f9f6` `#2ee2fa` `#b893ce` `#f97e72` |

Every value comes from the original theme file. There are two
adjustments:

- `overlay0` draws borders, and also dim glyphs that have to stay readable.
  The original's border purple (`#495495`) is only 2.2:1 against the
  background, so it is lifted to `#6a6fa8` (3.2:1). The desktop theme keeps
  `#495495`, where it is only a border.
- The famous glow is a CSS effect that the original injects into VS Code.
  Terminals can't draw it, so the neon is carried by the colors alone.

## Notes

- Terminal UI: herdr 0.9 or newer (`[theme.custom]`). Desktop: any build
  that reads `~/.config/herdr-app/themes/*.json`.
- Unofficial. The SynthWave '84 palette is © Robb Owen, MIT licensed. This
  port is also MIT licensed.
