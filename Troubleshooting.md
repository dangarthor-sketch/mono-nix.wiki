[Español](Solución-de-problemas)

# Troubleshooting

## Installing or rebuilding

**“hardware-configuration.nix es un marcador”** (is a placeholder)
You haven't generated your machine's hardware config (it shows as a warning when building and as “Pre-switch check failed” when installing or applying):
```sh
nixos-generate-config --show-hardware-config > hosts/escritorio/hardware-configuration.nix
git add -A
```

**“path '…' does not exist”, or a new file “doesn't exist”**
Flakes only see files added to git. Run `git add -A`.

**“experimental feature 'flakes' is disabled”**
They aren't enabled yet on the first rebuild. Use
`sudo env NIX_CONFIG="experimental-features = nix-command flakes" nixos-rebuild …`.
They stay enabled afterwards.

**“warning: Git tree … is dirty”**
Just a warning: there are uncommitted changes. It goes away after `git commit`.

**“Existing file … is in the way”**
It shouldn't happen: home-manager renames pre-existing files to `*.hm-backup`. If that `.hm-backup` also exists, delete it and rebuild.

**It doesn't boot after a rebuild**
Pick an older generation in GRUB (see [[Maintenance]]). The usual causes are an EFI partition at `/boot/efi` that wasn't declared, an encrypted disk without its `boot.initrd.luks…` lines, or a `stateVersion` that differs from the original. See [[Installation]].

**I can't log in (wrong user)**
If you set a `user` in `flake.nix` that wasn't yours, boot the previous generation from GRUB, fix `user` and rebuild.

## On the desktop

**No bar or dock**
- Check the errors with `qs log`.
- Make sure `~/.config/quickshell` exists and contains `shell.qml`: `ls -l ~/.config/quickshell/`.
- Start it by hand: `quickshell`.

**The dock doesn't show up**
It hides when there are windows. Move the mouse to the bottom edge of the screen, switch to an empty workspace (`Super+↓`) or open the launcher.

**A newly installed app shows a generic icon in the dock or launcher**
Quickshell reads icons when it starts. Log out and back in, or restart it:
`pkill quickshell; niri msg action spawn -- quickshell`.

**Tapping Super doesn't open the launcher**
Use **Super+Space**. The short tap is handled by `keyd` (`hosts/escritorio/configuration.nix`): check the service with `systemctl status keyd`. Holding Super longer than 250 ms no longer counts as a tap.

**A setting doesn't apply and shows a red message**
niri rejected the configuration and the panel didn't save it: the system is as it was. Use **System → Reset these settings**, or delete `~/.config/niri/mono-settings.kdl`.

**The wallpaper list is empty**
Check `cat ~/.config/mono-nix/default-wallpaper`: that path must exist. Wallpapers are looked up in that folder and in `~/Pictures/Wallpapers` (`~/Imágenes/Fondos` on a Spanish system).

**The interface is in Spanish and I want English (or the other way round)**
Settings → System → Interface language. “Automatic” follows `LANG` (`echo $LANG`).

**An X11 app won't open**
niri uses `xwayland-satellite`, which must be on the PATH (it's in `modules/niri.nix`). Check `which xwayland-satellite`.

**KDE/Qt apps use a different theme**
The niri session exports `QT_QPA_PLATFORMTHEME=kde` and every rebuild writes the MonoNix colors back to `~/.config/kdeglobals` (`monoQtTheme` in `home/niri.nix`). If they look wrong, rebuild and reopen the app.

**No sound, or a device is missing**
Bar sound menu → choose the output. For more control, right-click the volume (pavucontrol). From a terminal: `wpctl status`.

**Wi-Fi doesn't show up**
`nmcli device` should list the adapter. If it doesn't, your card may need firmware: add `hardware.enableRedistributableFirmware = true;` to your `configuration.nix`.

**The screen turns off too soon, or never**
Settings → Display → “Turn the screen off when idle”. The lock comes 5 minutes after the screensaver.

**I can't remove programs or update from Settings**
The repo is in `/etc/nixos` (option A) and belongs to root. Copy it to your home folder: `sudo cp -r /etc/nixos ~/mono-nix && sudo chown -R $USER: ~/mono-nix`.

**The bar, dock or Super key stop responding**
Quickshell is stuck. Restart it: `qs kill; niri msg action spawn -- quickshell`. If a Settings task was running (update, clean up…), start it again afterwards.

**“Clean up”, “Update” or “Apply changes” fail without asking for the password**
They need the polkit agent (`polkit-kde-authentication-agent-1`, started by niri) and `run0` (systemd 256 or later). Click *Show details* on the task card to see the error.

## Getting help

Open an [issue](https://github.com/dangarthor-sketch/mono-nix/issues) with:
- which install option you used,
- the command and the full error,
- the output of `qs log` if it's about the interface.
