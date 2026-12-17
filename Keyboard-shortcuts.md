[Español](Atajos-de-teclado)

# Keyboard shortcuts (niri)

**Super** is the Windows key. **Super+K** shows a cheat sheet of the main shortcuts on screen.

They're defined in `home/niri.nix`, inside the `binds { … }` block.

## Programs

| Shortcut | Action |
|---|---|
| **Super** (short tap) | app launcher |
| **Super+Space** · **Super+D** | app launcher |
| **Super+Shift+D** | fuzzel (list launcher) |
| **Super+Enter** · **Ctrl+Alt+T** | terminal (kitty) |
| **Super+E** | files (Dolphin) |
| **Super+B** | browser (Firefox) |
| **Super+K** | show shortcuts |

> The Super tap works thanks to **keyd**. Pressed for less than 250 ms with no other key, Super sends F13, which opens the launcher. Held down, it's a normal Super key.

## Windows

The active window is **the one under the mouse** (without scrolling the view if it's only partly visible). With the keyboard, the mouse jumps to the window that gets focus.

| Shortcut | Action |
|---|---|
| **Super+Q** | close window |
| **Super+←/→** · **Super+H/L** | focus column left/right |
| **Super+↑/↓** · **Super+J** | focus up/down (or the workspace above/below) |
| **Super+Ctrl+←/→** · **Super+Ctrl+H/L** | move column |
| **Super+Ctrl+↑/↓** · **Super+Ctrl+K/J** | move window up/down or to another workspace |
| **Super+Home / End** | first/last column |
| **Super+Ctrl+Home / End** | move column to the start/end |
| **Super+,** · **Super+.** | pull the window into the neighbouring column or push it out |
| **Super+R** | cycle width: ⅓ → ½ → ⅔ → full |
| **Super+Shift+R** | cycle window height inside the column |
| **Super+−** · **Super++** | width −10 % / +10 % |
| **Super+F** | maximize column |
| **Super+Shift+F** | fullscreen |
| **Super+C** | center column |
| **Super+V** | toggle floating / tiled |
| **Super+Shift+V** | switch focus between floating and tiled |
| **Super+T** | tabbed column |
| **Super+W** · **Super+O** | overview |

## Workspaces

| Shortcut | Action |
|---|---|
| **Super+1…5** | go to workspace 1…5 |
| **Super+Shift+1…5** | move column to workspace 1…5 |
| **Super+PgUp / PgDn** | workspace above/below |
| **Super+Ctrl+PgUp / PgDn** | move column up/down |
| **Super+Tab** | previous workspace |
| **Super+wheel** | switch workspace |
| **Super+Shift+wheel** | switch column |

## Screenshots, media and system

| Shortcut | Action |
|---|---|
| **Print** / **Ctrl+Print** / **Alt+Print** | screenshot region / screen / window |
| **Super+Shift+S** | screenshot region |
| **Shift+Print** / **Ctrl+Shift+Print** | record an area / the screen (same shortcut again = stop) |
| **Super+Shift+C** | color picker (copies `#rrggbb`) |
| **Super+Ctrl+V** | Tools and clipboard history |
| Volume and mute keys | volume (also when locked) |
| Play / Next / Previous | `playerctl` |
| Brightness keys | `brightnessctl` |
| **Super+Shift+P** | turn monitors off |
| **Super+Esc** | let shortcuts through to the app (e.g. virtual machines) |
| **Super+Alt+L** | lock the screen (asks for your password) |
| **Super+Shift+E** · **Ctrl+Alt+Del** | log out |

## Changing a shortcut

Edit the `binds` block in `home/niri.nix`, for example:

```kdl
Mod+B hotkey-overlay-title="Browser (Firefox)" { spawn "firefox"; }
```

and rebuild (see [[Maintenance]]). `hotkey-overlay-title` is the text shown in the **Super+K** cheat sheet. The list of actions is in the [niri wiki](https://github.com/YaLTeR/niri/wiki/Configuration:-Key-Bindings).
