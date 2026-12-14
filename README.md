# dotfiles
some <a href="https://www.freecodecamp.org/news/dotfiles-what-is-a-dot-file-and-how-to-create-it-in-mac-and-linux/">dotfiles</a> of all my systems.

## DMS UI patches

`quickshell/dms.patch` holds my tweaks to the DMS UI, made against the current release (bar text shadow and semibold, bar tint when a workspace has windows, smoother dock magnification, no hover bounce while magnifying, pill-shaped translucent spotlight). DMS runs them from `~/.config/quickshell/dms`, which `systemd/user/dms.service.d/shell-override.conf` points it at. DMS settings live in `dms/` (`~/.config/dms`).

After a DMS update, run `bin/dms-apply-patches` and then `systemctl --user restart dms`.

## Noctalia

`noctalia/config.toml` (`~/.config/noctalia/config.toml`) styles Noctalia v5 close to my DMS setup: transparent top bar, dot workspaces, glass panels, mac-style dock and a spotlight-style launcher. Only stock Noctalia settings, no patches.

It runs as a separate GDM session next to DMS:

- `niri/noctalia.kdl` is the niri config for that session (DMS includes swapped for `niri/binds-noctalia.kdl`, Noctalia started at login, wallpaper placed in the overview backdrop).
- `bin/niri-noctalia-session` goes to `~/.local/bin`, `noctalia/niri-noctalia.desktop` to `/usr/share/wayland-sessions/`.

`bin/shell-bench` measures the running shell (DMS or Noctalia): RAM, idle CPU, wakeups, panel-open cost and CPU package power. `shell-bench compare` prints the saved results.
