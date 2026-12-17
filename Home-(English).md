[Español](Home) · **English**

# Mono Nix 🖤

A minimalist black-and-white NixOS desktop (with a touch of Nix blue), declared entirely in one flake. It ships two sessions: **niri** (a scrollable-tiling Wayland compositor) with a custom **Quickshell** interface (top bar, dock, app launcher and Settings panel), and **KDE Plasma 6**, the classic desktop, which also serves as a fallback if niri breaks.

**niri or KDE?** Both sessions are installed and you pick one in SDDM. **KDE Plasma** is meant for the **desktop PC** (big screen, mouse, classic desktop) and **niri** for the **laptop** (column tiling, keyboard-driven, lighter). It's just a suggestion: use whichever you like, on whatever machine you want. Plasma also works as a **fallback session**: if tweaking the niri or Quickshell config breaks something (it happens a lot when copying dotfiles), log into Plasma from SDDM and fix it from there.

![Mono Nix desktop](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/desktop.png)

*niri session with the Quickshell interface.*

![KDE Plasma desktop](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/kde.png)

*KDE Plasma 6 session with the same theme: floating taskbar at the bottom with apps, CPU, RAM and disk usage, Wi-Fi, brightness and clock; virtual desktops at the top in an auto-hiding panel.*

## Where to start

| I want to… | Page |
|---|---|
| Install it | [[Installation]] |
| Learn the desktop (niri, bar, dock, launcher) | [[Getting started]] |
| See every shortcut | [[Keyboard shortcuts]] |
| Change Wi-Fi, sound, display, wallpaper, mouse… without code | [[Settings panel]] |
| Change dock apps, colors, programs, language… | [[Customization]] |
| Understand how the repo is organized | [[Repository layout]] |
| Update, roll back or free up space | [[Maintenance]] |
| Fix something that doesn't work | [[Troubleshooting]] |

## What you get

- **niri**: windows are laid out in columns that scroll horizontally; workspaces are stacked vertically. No overlapping and no rearranging.
- **Bar**: workspaces, active window, **wallpaper** button (animated ones too), clock, **Tools** (screenshots, screen recording, color picker and clipboard history), CPU, RAM and disk (with graphs and processes), Wi-Fi, Bluetooth, volume and battery, with drop-down menus.
- **Dock**: launcher on the left, pinned and open apps in the middle, Settings on the right. It hides itself when there are windows. **Right-click** an app: new window, pin, open at login, move to another workspace, close… Pinned apps are **reordered by dragging**.
- **Launcher**: search, favorites, recent apps, categories and a calculator, plus screensaver, log out, suspend, restart and shut down.
- **Screensaver** (niri and KDE): the NixOS logo spinning in 3D with `fetch` when the computer is idle (on KDE after 5 min, before the lock screen) (or by hand from its launcher button, “Salvapantallas” in the app menu or `mono-screensaver`); moving the mouse or pressing a key dismisses it.
- **Lock screen** (niri): swaylock with the Mono Nix theme, 5 minutes after the screensaver, on suspend or lid close, with **Super+Alt+L** or the launcher's “Lock” button.

  ![Screensaver](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/screensaver.gif)
- **Settings panel**: Wi-Fi, Bluetooth, sound, display (scale, resolution, rotation) and night light, wallpaper, **accent color** and sizes, windows, **dock & startup**, mouse and keyboard, notifications, bar and clock, power, installed programs (install with Discover, size and remove), storage, updates and language. Changes apply instantly and are checked with `niri validate` before they're saved.
- **No terminal needed**: updating the system, applying changes and freeing space are done from Settings, with a password window and visible progress.
- **Spanish and English interface**, following the system language or your choice.
- **Full theme**: GRUB, SDDM, Plasma, kitty, Konsole, btop, fuzzel and mako share the same palette.
- **Fully reproducible**: one `nixos-rebuild` gives you the same desktop on any PC.

## Requirements

- An x86_64 PC with **UEFI** boot.
- An internet connection during install.
- At least ~20 GB free; 40 GB or more to be comfortable.
