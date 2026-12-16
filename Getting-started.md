[Español](Primeros-pasos)

# Getting started

## How niri works (in one minute)

niri doesn't stack windows or shrink them to fit. It places them in **columns side by side** on an endless strip that scrolls horizontally:

```
 ← screen →
┌──────────┬──────────┐┌──────────┐┌──────────┐
│ column 1 │ column 2 ││ column 3 ││ column 4 │ …
└──────────┴──────────┘└──────────┘└──────────┘
```

- Opening a window **adds a column** to the right of the current one; the others keep their size.
- **Super+←/→** moves focus between columns; the strip scrolls by itself.
- **Super+R** cycles the column width (⅓, ½, ⅔, full). **Super+F** maximizes it.
- **Super+, / Super+.** pulls the window into the neighbouring column (stacked) or pushes it out.
- **Workspaces** are **vertical**: **Super+↑/↓**, or the mouse wheel while holding Super. There's always an empty one at the end.
- **Super+W** opens the **overview** with every workspace as a thumbnail.

By default each window takes the whole screen (100 % column). Press **Super+R** to make it narrower and see two or three at once.

## The bar

```
[] [● ● ○ ○] Window title     [󰸉] Sat 12 Dec 22:45     [CPU RAM disk] [Wi-Fi] [BT] [Vol] [Bat]
```

| Item | Left click | Other |
|---|---|---|
|  (Nix logo) | opens/closes the launcher | |
| Dots | go to that workspace | the long dot is the current one; grey ones have windows |
| 󰸉 (next to the clock) | **wallpapers**: photos and animated wallpapers (video/GIF) | see [[Settings panel|Settings-panel]] |
| CPU · RAM · disk | each one opens its menu: 2-minute graph, cores and temperature, memory and swap, disks and activity, and what uses the most | can be hidden in Settings → Bar & clock |
| 󰂛 | shows up with **Do not disturb** on; click to turn it off | |
| Wi-Fi | network menu: connect, password, on/off | “More network settings” opens `nmtui` |
| Bluetooth | device menu: connect or pair | “Scan” looks for new devices |
| Volume | sound menu: volume, mic, output | **wheel**: up/down · **middle click**: mute · **right click**: pavucontrol |
| Battery | | laptops only |

## The dock

```
( ⊞  pinned apps · open apps  ⚙ )
```

- **Left**: app launcher.
- **Middle**: pinned apps first, then open apps that aren't pinned. A dot underneath means the app is open; a blue bar means it has focus.
  - **Click** a closed app: launch it. An open one: focus it. Already focused: go to its next window.
  - **Middle click**: open a new window of that app.
- **Right**: Settings.
- It floats above the bottom edge, translucent and frosted (niri blurs what's behind it), with no lines.
- **Auto-hides** when the workspace has windows. Move the mouse to the bottom edge of the screen to bring it back.

To change the pinned apps, see [[Customization]].

## The launcher

Open it with a **short tap of Super**, **Super+Space**, **Super+D**, or the button on the dock or bar.

- **Type** to search names, descriptions and keywords. **Enter** launches the first result.
- **Arrows** to move and **Tab / Shift+Tab** to switch category.
- **Esc** clears the search; if it's already empty, it closes the launcher.
- **Calculator**: type a sum (`2+2*3`, `2^10`, `(1.5+2)*4`) and the result appears; **Enter** copies it. Or press the **calculator button** in the footer (next to Settings) for an on-screen keypad: **Enter** gives the result, **Esc** exits.
- Under **Favorites** you get your **recent apps** opened from here.
- At the bottom: **Settings** on the left and **screensaver, lock, log out, suspend, restart and shut down** on the right. Log out, restart and shut down ask for a second click to confirm.

![Launcher](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/launcher.png)

![CPU menu](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/cpu.png)

**Super+Shift+D** opens **fuzzel**, a more compact list-style launcher.

## Notifications

**mako** shows them top-right and they disappear after 6 seconds; critical ones, with a red border, stay until you click them. **Settings → Notifications** has **Do not disturb**, a button to dismiss them all and the recent ones (or `makoctl dismiss -a`).

## Screenshots

| Key | Captures |
|---|---|
| **Print** | a region you choose (with preview) |
| **Ctrl+Print** | the whole screen |
| **Alt+Print** | the active window |

They're copied to the clipboard and saved in `~/Pictures/Screenshots` (`~/Imágenes/Capturas` if the system is in Spanish).

## Terminal

**Super+Enter** or **Ctrl+Alt+T** opens **kitty**, which shows system info with `fetch` when it opens. Useful tools already installed: `btop` (monitor), `z folder` (jump to directories), `lazygit`, `tldr command`.

Next: [[Keyboard shortcuts]] · [[Settings panel]]
