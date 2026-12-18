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
[] [● ● ○ ○] Window title     [󰸉] Sat 12 Dec 22:45     [󱁤] [CPU RAM disk] [Wi-Fi] [BT] [Vol] [Bat]
```

| Item | Left click | Other |
|---|---|---|
|  (Nix logo) | opens/closes the launcher | |
| Dots | go to that workspace | the long dot is the current one; grey ones have windows |
| 󰸉 (next to the clock) | **wallpapers**: photos and animated wallpapers (video/GIF) | see [[Settings panel|Settings-panel]] |
| CPU · RAM · disk | each one opens its menu: 2-minute graph, cores and temperature, memory and swap, disks and activity, and what uses the most | can be hidden in Settings → Bar & clock |
| 󱁤 | **Tools**: screenshots, screen recording, color picker, overview, shortcuts and clipboard history | also **Super+Ctrl+V** |
| 󰑊 0:12 (red) | shows up while **recording the screen**; click to stop | |
| 󰑐 Update… | shows up while the system is **updating, applying or cleaning up**; click to see progress | |
| 󰂛 | shows up with **Do not disturb** on; click to turn it off | |
| Wi-Fi | network menu: connect, password, on/off | “More network settings” opens KDE network settings (VPN, static IP…) |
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
  - **Right click**: menu with *New window*, *Pin to dock / Unpin from dock*, *Move left / Move right*, *Open at login* and, if it's open, *Fullscreen*, *Floating window*, *Move to* another workspace, *Close window* and *Close all*.
  - **Drag** a pinned app to move it: the other icons make room and the new order is saved when you drop it.
- **Right**: Settings.
- It floats above the bottom edge, dark and nearly opaque, with no lines.
- **Auto-hides** (slides down) when the workspace has windows. Move the mouse to the bottom edge of the screen to bring it back.

Pinned apps and apps that open at login can also be chosen in **Settings → Dock & startup**.

![Dock right-click menu](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/dock-menu.png)

## The launcher

Open it with a **short tap of Super**, **Super+Space**, **Super+D**, or the button on the dock or bar.

- **Type** to search names, descriptions and keywords. **Enter** launches the first result.
- **Arrows** to move and **Tab / Shift+Tab** to switch category.
- **Esc** clears the search; if it's already empty, it closes the launcher.
- **Calculator**: type a sum (`2+2*3`, `2^10`, `(1.5+2)*4`) and the result appears; **Enter** copies it. Or press the **calculator button** in the footer (next to Settings) for an on-screen keypad: **Enter** gives the result, **Esc** exits.
- Under **Favorites** you get your **recent apps** opened from here.
- **Right-click** an app: *Open*, *Pin to dock* and *Open at login*.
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
| **Super+Shift+S** | a region you choose |

They're copied to the clipboard and saved in `~/Pictures/Screenshots` (`~/Imágenes/Capturas` if the system is in Spanish). They're also in the bar's **Tools** button (󱁤).

![Tools](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/tools.png)

## Recording the screen

In **Tools** (󱁤): *Record area* or *Record screen*. Also **Shift+Print** (area) and **Ctrl+Shift+Print** (screen). While recording, a red button with the elapsed time shows in the bar: click it (or repeat the shortcut) to stop. The video, without sound, is saved in `~/Videos/Recordings` (`~/Vídeos/Grabaciones` in Spanish) and a notification offers *Play* and *Open folder*.

## Clipboard and color picker

- **Clipboard history**: in **Tools** or with **Super+Ctrl+V**. Click an item to copy it again, 󰅖 to delete it, *Clear all* to empty it. It keeps text and images (`cliphist`).
- **Color picker**: *Color* in Tools or **Super+Shift+C**. Click anywhere on the screen and its `#rrggbb` code is copied.

## Terminal

**Super+Enter** or **Ctrl+Alt+T** opens **kitty** (not needed day to day: installing, updating, freeing space, networks, Bluetooth and the system monitor are in Settings and the bar), which shows system info with `fetch` when it opens. Useful tools already installed: `btop` (monitor), `z folder` (jump to directories), `lazygit`, `tldr command`.

## Text editor

The default editor is **VS Code**: text files open with it on double click, and it is also what `git commit`, `sudoedit` and any program that asks for an editor (`$EDITOR`) use. It was chosen because it is the easiest to start with: menus, mouse, `Ctrl+S` to save and `Ctrl+Z` to undo, like any other app.

**vim** (and **neovim**) are installed too for those who prefer them. They are faster once you get used to them, but they have their own modes and shortcuts that are confusing at first. If you get stuck inside vim: press `Esc`, type `:q!` and Enter to quit without saving (`:wq` saves and quits). To learn the basics, run `vimtutor`.

To make **vim** the default, edit `home/shell.nix`: change `"code --wait"` to `"vim"` in the `EDITOR`, `VISUAL` and `SUDO_EDITOR` variables, and `editor = "code.desktop"` to `editor = "vim.desktop"`. Then rebuild and log in again.

> The `--wait` in `code --wait` makes the command wait until you close the tab. Without it, `git commit` and `sudoedit` would think you had already finished editing.

Next: [[Keyboard shortcuts]] · [[Settings panel]]
