[Español](Estructura-del-repo)

# Repository layout

```
flake.nix
├── hosts/escritorio/configuration.nix     ← machine: hostname, keyd, stateVersion
│   ├── hardware-configuration.nix         ← disks and modules (you generate it)
│   └── modules/common.nix                 ← system: packages, locale, user, Nix…
│       ├── modules/niri.nix               ← niri session + bar services
│       └── modules/boot-theme.nix         ← GRUB and SDDM
└── home-manager → home/default.nix        ← your user
    ├── home/shell.nix                     ← bash, kitty, btop, fastfetch…
    ├── home/niri.nix                      ← config.kdl, fuzzel, mako, mono-* scripts
    └── home/kde.nix                       ← Plasma (plasma-manager)
```

## `flake.nix`

- **Inputs**: `nixpkgs` (`nixos-26.11` branch), `home-manager` (`release-26.11`), `plasma-manager` and `fetch`. Exact versions are pinned in `flake.lock`.
- `user`: your username, passed to every module as an argument.
- `mkHost "name"`: builds a system from `hosts/name/configuration.nix` plus home-manager.
- Output: `nixosConfigurations.escritorio`, hence the `.#escritorio` in commands. (*Escritorio* is Spanish for “desktop”.)

## `modules/`

| File | Contents |
|---|---|
| `common.nix` | boot, network, locale and time zone, keyboard, Plasma 6 and SDDM, audio, user, packages, flakes, weekly automatic cleanup (`nix.gc`, deletes generations older than 14 days), zram, Flatpak, KDE Connect |
| `niri.nix` | `programs.niri`, default session, polkit, UPower, udisks2, power-profiles-daemon, Bluetooth, NetworkManager, PipeWire, XDG portals, Nerd Font and the session's programs |
| `boot-theme.nix` | GRUB and SDDM themes |
| `artcraft.nix` | ArtCraft office apps (WordCraft, GridCraft, DeckCraft, PdfCraft, DesignCraft) from their official AppImages |

## `home/`

| File | Contents |
|---|---|
| `default.nix` | imports the rest; user, home folder and `fetch` |
| `shell.nix` | bash (zoxide, fetch on open), kitty, btop and fastfetch with the theme |
| `niri.nix` | full `config.kdl` (input, layout, rules, binds), Quickshell link, `mono-wallpaper`, `mono-idle`, `mono-screensaver`, fuzzel and mako |
| `kde.nix` | Plasma theme, panels, shortcuts and effects |

## `dotfiles/`

| Folder | Contents |
|---|---|
| `quickshell/` | the whole niri-session interface (see below) |
| `wallpapers/` | wallpapers; those with `lock` are for the lock screen |
| `grub-theme/` | GRUB theme |
| `sddm-theme/` | SDDM theme (QML) |
| `plasma-theme/`, `color-schemes/`, `kwin-effect/`, `konsole/` | Plasma theme |
| `plasmoid-usage/` | Plasma plasmoid: CPU, RAM and disk usage as icon + % |
| `kitty/`, `btop/`, `fastfetch/` | terminal theme and its tools |

### `dotfiles/quickshell/`

| File | What it is |
|---|---|
| `shell.qml` | entry point: one bar, dock and menu per screen, plus the launcher |
| `Bar.qml` | top bar |
| `Dock.qml` | bottom dock with auto-hide |
| `Launcher.qml` | launcher (and host of the Settings panel) |
| `SettingsPage.qml` | Settings panel contents |
| `Settings.qml` | *singleton*: stores settings and writes a validated `mono-settings.kdl` |
| `QuickPanel.qml` | bar drop-down menus (sound, Wi-Fi, Bluetooth, CPU, RAM, disk, wallpapers and Tools) |
| `Niri.qml` | *singleton*: niri workspaces and windows (reads `niri msg event-stream`) |
| `SysInfo.qml` | *singleton*: CPU and RAM |
| `Ui.qml` | *singleton*: shared state (launcher open, menu open, recording, tools, login apps) |
| `Theme.qml` | *singleton*: colors and sizes |
| `Tr.qml` | *singleton*: translations and language |
| `PowerButton.qml` | round icon button (launcher footer) |
| `Jobs.qml` | *singleton*: maintenance tasks without a terminal (update, apply, clean up) via `scripts/mono-apps.sh` |
| `JobCard.qml` | card showing the progress of those tasks, inside Settings |

Quickshell can be driven from outside through IPC:

```sh
qs ipc call launcher toggle     # open · close · settings
qs ipc call panel open wifi     # volume · bluetooth · tools · close
qs ipc call tools run shot-area # shot-screen · shot-window · rec-area · rec-screen · rec-stop · color
```

## `scripts/`

Python generators for the wave wallpaper, the lock background, the GRUB and SDDM art (`gen_boot.py`) and the Plasma panel theme. Only needed if you want to rebuild the theme.

## Files created while using the system

| Path | Created by |
|---|---|
| `~/.config/niri/config.kdl` | home-manager (don't edit: it gets overwritten) |
| `~/.config/niri/mono-settings.kdl` | Settings panel |
| `~/.config/mono-nix/` | Settings panel and home-manager |
| `~/Pictures/Screenshots/` | niri screenshots (`~/Imágenes/Capturas` on a Spanish system) |
| `~/Pictures/Wallpapers/` · `~/Videos/Wallpapers/` | your extra wallpapers (`~/Imágenes/Fondos` and `~/Vídeos/Fondos` in Spanish) |
| `*.hm-backup` | home-manager, when it finds a file that already existed |
