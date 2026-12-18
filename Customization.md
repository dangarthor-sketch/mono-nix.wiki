[Español](Personalización)

# Customization

Anything that isn't in the [[Settings panel]] is changed in the repo and applied by rebuilding:

```sh
cd ~/mono-nix
git add -A
sudo nixos-rebuild switch --flake .#escritorio
```

## Install or remove programs

- **System-wide**: the `environment.systemPackages` list in `modules/common.nix`.
- **Used by the niri session**: `modules/niri.nix`.
- **Just for your user**: `home.packages` in `home/default.nix`.

Find the exact name at <https://search.nixos.org/packages> or with `nix search nixpkgs name`. To try something without installing it: `nix-shell -p name`.

If it isn't in nixpkgs, there's **Flatpak**: **Settings → Programs → Install apps** opens Discover with Flathub already added (or `flatpak install flathub com.example.App`). Remove them from **Settings → Programs**.

## Pinned dock apps (and launcher favorites)

Without touching code: **right-click** an app in the dock or launcher → *Pin to dock*, **drag** pinned apps to reorder them, or use **Settings → Dock & startup** (where you also choose which apps open at login). It's saved in `~/.config/mono-nix/settings.json`.

The apps pinned out of the box are in `dotfiles/quickshell/Settings.qml`:

```qml
property var pinned: [
    "firefox",
    "spotify",
    "kitty",
    "org.kde.dolphin",
    "code",
    "md.obsidian.Obsidian"
]
```

They only apply until you change the pinned apps from the desktop (then `settings.json` wins). Each entry is the `.desktop` file name without the extension. To list yours:

```sh
ls /run/current-system/sw/share/applications ~/.nix-profile/share/applications /var/lib/flatpak/exports/share/applications
```

## Colors and sizes

The **accent color**, **text size** and **dock size** are chosen in **Settings → Appearance**. The rest of the Quickshell palette lives in `dotfiles/quickshell/Theme.qml`:

| Property | Use | Value |
|---|---|---|
| `bg` / `bgBar` | menu background / bar | `#0a0a0a` / `#d90a0a0a` |
| `dockBg` | dock background (nearly opaque) | `#e6101010` |
| `surface` | highlighted items | `#1e1e1e` |
| `fg` / `dim` / `faint` | normal / secondary / muted text | `#ebebeb` / `#8c8c8c` / `#4a4a4a` |
| `nix` / `nixDark` | accent (the one chosen in `accents`; Nix blue by default) | `#7ebae4` / `#5277c3` |
| `barHeight`, `dockSize`, `fontSize` | sizes | 32, 56, 10 |

The same palette is repeated at the top of `home/niri.nix` (fuzzel, mako) and in `home/kde.nix` (Plasma).

## Live-editing the interface

In the public repo, Quickshell is copied into the **store** (`xdg.configFile."quickshell".source = ../dotfiles/quickshell;`). That works wherever the repo lives, but every change in `dotfiles/quickshell` needs a rebuild.

If you'll be tweaking the interface a lot, link it straight to your copy of the repo and Quickshell will **reload by itself** every time you save. In `home/niri.nix`:

```nix
xdg.configFile."quickshell".source =
  config.lib.file.mkOutOfStoreSymlink "/home/${user}/mono-nix/dotfiles/quickshell";
```

(Adjust the path if your repo is elsewhere.) To see errors: `qs log`.

## System language, time zone and keyboard

In `modules/common.nix`:

```nix
time.timeZone = "Europe/Madrid";        # e.g. "Europe/London", "America/New_York"
i18n.defaultLocale = "es_ES.UTF-8";     # e.g. "en_US.UTF-8"
services.xserver.xkb = { layout = "es"; … };   # e.g. "us"
console.keyMap = "es";                  # e.g. "us"
```

Also check `i18n.extraLocaleSettings` in the same file. The niri keyboard is in `home/niri.nix` (`input { keyboard { xkb { layout "es" … } } }`); you can also change the layout from the Settings panel.

## Translating the interface to another language

Quickshell texts are written in Spanish in the code and go through `Tr.t("…")`. Translations live in `dotfiles/quickshell/Tr.qml`:

1. Copy the `en` dictionary under another name, e.g. `fr`, and translate the values (keys stay in Spanish).
2. In `t()`, use that dictionary when `lang === "fr"`.
3. Update `systemLang` to detect `fr` in `LANG`, and add the option to the **System → Interface language** selector in `SettingsPage.qml`.

When you add a new text to the interface, write it as `Tr.t("Spanish text")` and add its translation to `en`. Missing translations fall back to the Spanish text.

## niri shortcuts and behaviour

Everything is in `home/niri.nix`: shortcuts (`binds`), gaps and column widths (`layout`), window rules (`window-rule`), startup programs (`spawn-at-startup`)… Docs: <https://github.com/YaLTeR/niri/wiki>.

Example, always open an app floating:

```kdl
window-rule {
    match app-id=r#"^org\.gnome\.Calculator$"#
    open-floating true
}
```

You can find a window's `app-id` with `niri msg windows`.

## Default wallpaper, GRUB and SDDM

- **Default**: `wallpaper` at the top of `home/niri.nix`.
- **Picture of the day**: `mono-potd` (in `home/niri.nix`) downloads Firefox's picture of the day (Wikimedia) to `~/.cache/mono-nix/potd/` and checks hourly for a new one. In niri it shows up in the wallpaper list as “Picture of the day”; in Plasma it is set automatically (dated copy in `~/.local/share/wallpapers`) and stops changing once you pick another wallpaper in KDE.
- **GRUB and SDDM**: they share a look (the glass NixOS snowflake and a glass card on the left). GRUB lives in `dotfiles/grub-theme/` and SDDM has its own QML theme in `dotfiles/sddm-theme/` (clock, user, password, session and power buttons; Spanish or English text depending on the system language; for GRUB, on `i18n.defaultLocale` at rebuild time). `modules/boot-theme.nix` enables them.
- To try SDDM without logging out: `sddm-greeter-qt6 --test-mode --theme dotfiles/sddm-theme` (from the repo root). The accent color and background are set in `dotfiles/sddm-theme/theme.conf`.
- To generate new wallpapers in the same style: `scripts/gen_wave.py` (desktop), `scripts/gen_lock.py` (lock screen) and `scripts/gen_boot.py` (GRUB and SDDM).

## KDE Plasma (meant for PC, and fallback)

`home/kde.nix` sets up Plasma with **plasma-manager**: theme, floating taskbar at the bottom (with a custom plasmoid for CPU, RAM and disk usage, `dotfiles/plasmoid-usage`), auto-hiding top panel with the desktop pager, shortcuts and virtual desktops. If you never use Plasma, you can drop it: remove `./kde.nix` from `home/default.nix` and `services.desktopManager.plasma6` from `modules/common.nix`. Note that niri still uses some KDE apps (Dolphin, polkit-kde-agent, systemsettings), which are installed separately in `modules/niri.nix`.

## Adding another machine

1. Copy `hosts/escritorio` to `hosts/laptop` and put its `hardware-configuration.nix` there.
2. In `flake.nix`, add `laptop = mkHost "laptop";`.
3. Rebuild with `--flake .#laptop`.

Each machine keeps its own differences (keyd, hostname, hardware) and shares everything else.
