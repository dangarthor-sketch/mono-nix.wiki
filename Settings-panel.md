[Español](Panel-de-Ajustes)

# Settings panel

Open it with the **gear on the dock** (right side) or the **Settings** button in the launcher. It's meant for everyday changes **without touching code or opening a terminal**.

![Settings → Programs](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/settings.png)

## Sections

| Section | What you can change |
|---|---|
| **Wi-Fi** | turn on/off, list networks, connect (with password if needed), disconnect |
| **Bluetooth** | turn on/off, connect, pair new devices, see their battery. It only scans while the section is open |
| **Sound** | volume and microphone (click the icon to mute); default output and input |
| **Display** | brightness (if supported), per-monitor scale, **resolution** and **rotation** (0°, 90°, 180°, 270°); with several monitors, **turn each one on or off**; **night light** (off, 20:00 to 7:00 or always, with its warmth) and idle screensaver (5, 10, 15 or 30 min, or never; the screen turns off 10 min later) |
| **Appearance** | wallpaper (photos and **animated wallpapers**, or **any image or video** on disk with *Choose another image or video…*), **accent color** (9 colors), interface **text size**, **dock size**, window gaps, rounded corners, transparency of unfocused windows, shadows and animations |
| **Dock & startup** | **pinned apps** (reorder with ◀ ▶ or remove), **apps that open at login**, and a search box to add apps to either list |
| **Mouse & keyboard** | touchpad and mouse speed, tap to click, natural scrolling, disable touchpad while typing, keyboard layout and Num Lock |
| **Notifications** | **Do not disturb** (no pop-ups except urgent ones), show the last one again, dismiss all, and the recent ones |
| **Bar & clock** | 24 h or 12 h clock, with or without seconds and date; show or hide CPU, RAM and disk in the bar |
| **Power** | battery and remaining time; Power saver, Balanced or Performance mode (`power-profiles-daemon`) |
| **Programs** | **Install apps** (opens Discover, with Flathub), everything installed, sorted by size or name, with search; how much removing each one would free, and a **Remove** button (see below) |
| **Storage** | free space on each disk, **what each folder takes** (click to go inside), empty the trash and delete old system versions |
| **Users** | **add users**, make them administrators or not, **change passwords** and delete them (keeping their files or not); **shared programs** (see below) |
| **System** | machine info, **interface language**, **update the system**, copy the info, show the keyboard shortcuts, advanced KDE settings and reset |

![Settings → Appearance](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/appearance.png)

![Settings → Dock & startup](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/dock-settings.png)

## Programs

Lists everything installed and, for each program, **how much space removing it would free** (what only it uses; what it shares with others doesn't count). Click one to expand the details: the package, where it is (e.g. `modules/common.nix, line 128`) and the **Remove** and **Open** buttons.

On NixOS programs are declared in the configuration, so **Remove** deletes the package from its list in the `.nix` file (commenting the line out if it ends up empty). A “To remove: …” box then appears at the top with two buttons:

- **Apply changes**: runs `nixos-rebuild switch` without a terminal. It asks for your password in a window and shows progress right there (and in the bar); you can keep using the computer meanwhile.
- **Undo the last one**: puts the file back as it was, one step at a time.

To **install**, **Install apps** opens **Discover**: Flathub apps install instantly, with no password or rebuild, and then show up here to be removed.

It won't remove pieces of the desktop itself (what's in `modules/niri.nix`, `boot-theme.nix` and `gpu.nix`) or what comes with NixOS or Plasma. Things installed with **Flatpak** or `nix profile` are removed right away. The first time it takes a few seconds to compute the sizes; after that they're cached in `~/.cache/mono-nix`.

## Users

One account per person, all with the same Mono Nix desktop. New users are stored in `hosts/<host>/users.json` (read by `modules/users.nix`) and created when you press **Apply changes**, which rebuilds the system through the password window. Passwords never go into the repo: they're kept hashed until applied and set with `chpasswd` (`users.mutableUsers = true`). Only the account that owns the repo can add or remove users; changing a password takes effect immediately.

**Shared programs.** Whatever someone installs just for themselves (user Flatpak, `nix profile`, an AppImage with its `.desktop`…) shows up for everyone else in the launcher under **From other users**. Opening it asks for the **owner's password**, and it runs with the owner's account (their files and settings) inside your session. While it's open, that account can access your screen and sound; access is removed when it closes. It can be turned off in Settings → Users → *Let others use my programs*.

## Storage

![Settings → Storage](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/storage.png)

- **Disks**: free space on each partition.
- **What's taking space in your folder**: the biggest folders and files in your home folder. Click a folder to go inside (󰁝 to go up), a file to show it in Dolphin, where you can delete it, and **Open** to open the current folder.
- **Trash**: how much it takes, and a button to empty it (click it twice).
- **Old system versions**: how much Nix stores in total versus what the current system uses. **Clean up** deletes versions older than 7 days and updates the boot menu (asks for your password). See also [[Maintenance]].

## Maintenance tasks (no terminal)

**Update the system** (System or Programs), **Apply changes** (Programs) and **Clean up** (Storage) run in the background:

- The password is asked by the polkit window (via `run0`).
- A card under the button shows what's going on; *Show details* shows the full log and *Cancel* stops it.
- While it runs, the bar shows a spinning icon with the task name; a notification arrives when it ends.

> Don't edit the Quickshell files while a task is running: Quickshell reloads itself on save and would cut it off.

## Where it's stored

| File | Contents |
|---|---|
| `~/.config/mono-nix/settings.json` | everything chosen in the panel (also pinned apps, login apps, accent color and sizes) |
| `~/.config/niri/mono-settings.kdl` | the niri part (windows, input, displays, tab color), generated from the above |
| `~/.config/mono-nix/wallpaper` | path of the chosen wallpaper (read by `mono-wallpaper`) |
| `~/.config/mono-nix/idle-minutes` | minutes until the screensaver; the screen turns off 10 min later (read by `mono-idle`) |
| `~/.cache/mono-nix/` | program sizes, animated-wallpaper thumbnails and what's pending in Programs |

`config.kdl`, generated by `home/niri.nix`, ends with:

```kdl
include optional=true "mono-settings.kdl"
```

So whatever you set in the panel **overrides** the repo, and when that file doesn't exist, everything is as `home/niri.nix` says.

### Safety: validation before saving

Before writing `mono-settings.kdl`, the panel copies your config to a temporary folder, adds the new file and runs `niri validate`. The file is replaced **only if niri accepts it**. If it doesn't, a red “Not applied…” message appears at the top with the error and the previous file stays. A setting can never stop niri from starting.

## Wallpapers

![Wallpaper button next to the clock](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/en/wallpapers.png)

Change it in **Appearance** or, quicker, with the **button to the left of the clock** in the bar, which opens a menu with *All*, *Photos* and *Animated* tabs. It shows:

- the repo's wallpapers (`dotfiles/wallpapers`);
- the images in **`~/Pictures/Wallpapers`** (JPG, PNG or WebP; `~/Imágenes/Fondos` on a Spanish system);
- the videos and GIFs in **`~/Videos/Wallpapers`** (`~/Vídeos/Fondos` in Spanish; MP4, WebM, MKV, MOV…): these are **animated wallpapers**, played muted and looped with `mpvpaper`. They use some CPU and battery.

Files with `lock` in their name don't appear; those are for the lock screen. Click a thumbnail to switch.

## Night light

In **Display → Night light** (with `wlsunset`): *20:00 to 7:00* warms the colors gradually in the evening and brings them back in the morning; *Always* keeps them warm all the time. **Warmth** goes from 5500 K (a little) to 2500 K (very orange).

## Interface language

In **System → Interface language**:
- **Automatic**: Spanish if the system language (`LANG`) starts with `es`, English otherwise.
- **Español** or **English**: fixed, whatever the system language.

It affects the bar, dock, launcher and this panel. App names come from each app and follow the system language.

## Reset

**System → Reset these settings** deletes `mono-settings.kdl` and the chosen wallpaper and blanking time, going back to the repo's defaults. Use it if something gets weird.

## What's not in the panel

- **Fonts, printers, Qt app themes, accounts…**: **Advanced KDE settings** (button under System), which opens `systemsettings`.
- **Per-app mixer**: right-click the volume in the bar (pavucontrol).
- **Advanced networking** (VPN, static IP): “More network settings” in the bar's Wi-Fi menu, which opens KDE network settings. **Advanced Bluetooth**: “More settings” in its menu.
- **System monitor** (processes, killing a frozen one): button in the bar's CPU and RAM menus (Mission Center).
- **Shortcuts, system language, system-level programs**: changed in the repo. See [[Customization]]. (Flathub apps are installed from **Programs → Install apps**.)
