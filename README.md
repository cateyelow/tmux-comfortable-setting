# tmux-comfortable-setting

Comfortable tmux configuration for daily use.

## Features

- Scroll buffer 50,000 lines
- Mouse support (click, scroll, resize)
- 256 color terminal
- No ESC delay
- Window/pane index starts from 1
- **`prefix + G`** — instant 3x2 grid layout (3 columns, 2 rows)
- **Pane titles in the border** — every pane shows its title in a multi-pane
  grid, so you can tell panes apart at a glance (e.g. `1: nvim ~/.tmux.conf`).
  Works with any program that sets its pane title.
- **Session save/restore** — [resurrect] + [continuum] auto-save every 15 min
  and restore your last session (including pane contents) on tmux start.

[resurrect]: https://github.com/tmux-plugins/tmux-resurrect
[continuum]: https://github.com/tmux-plugins/tmux-continuum

## Install

```bash
# 1) config
cp .tmux.conf ~/.tmux.conf

# 2) plugin manager (tpm) — required for the session save/restore feature
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# 3) load the config, then install plugins with  prefix + I
tmux source-file ~/.tmux.conf
```

Inside tmux, press **`prefix + I`** (capital i) once to fetch the plugins
(the default prefix is **`Ctrl-b`**). After that, sessions are auto-saved every
15 minutes and restored when tmux next starts.

> Just want the basics without plugins? Delete the `--- Plugins ---` section of
> `.tmux.conf` (everything from `set -g @plugin` to the final `run` line).
