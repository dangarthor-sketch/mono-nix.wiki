[Español](Instalación)

# Installation

The detailed, command-by-command steps are in the [README](https://github.com/dangarthor-sketch/mono-nix/blob/main/README.en.md#which-option-is-mine). This page explains **which option to pick** and **what happens under the hood**, so you know what you're doing.

## Pick your case

| Situation | Option | Summary |
|---|---|---|
| Empty disk, or one you'll wipe | **A** | minimal ISO → partition → `nixos-install --flake` |
| NixOS already installed **without** a desktop | **B** | clone → `nixos-rebuild switch --flake` |
| NixOS already installed **with** a desktop | **C** | clone → `nixos-rebuild boot --flake` → reboot |

## Three things you always have to do

1. **Set your user** in `flake.nix`:
   ```nix
   user = "usuario";   # ← your username
   ```
   In options B and C it must be **exactly the one you already use**. Otherwise NixOS removes your account and creates a new one with no password.
2. **Generate your machine's hardware config**:
   ```sh
   nixos-generate-config --show-hardware-config > hosts/escritorio/hardware-configuration.nix
   ```
   The repo ships a placeholder: until you replace it, the configuration builds with a warning but refuses to be installed or applied.
3. **`git add -A`**: flakes only see files git knows about.

## Language

The system defaults are Spanish (`es_ES`, `Europe/Madrid`, Spanish keyboard). Change them **before** installing if you prefer: see [[Customization#system-language-time-zone-and-keyboard|Customization]]. The interface switches to English by itself when the system locale isn't Spanish.

## Why `boot` and not `switch` in option C

`switch` activates the new system **live**. Coming from GNOME or another desktop, it would swap the login manager (GDM → SDDM) under your open session and kick you out halfway. `boot` prepares the new system for the next boot and doesn't touch anything right now.

The same applies when switching bootloaders: the graphical installer usually sets up systemd-boot and Mono Nix uses **GRUB**.

## Checks before rebuilding (B and C)

- **`system.stateVersion`** in `hosts/escritorio/configuration.nix`: use the one from your `/etc/nixos/configuration.nix`, not the repo's. It isn't the version you'll run but the one you **installed with**, and it's used to migrate service data.
- **EFI partition**: `findmnt /boot /boot/efi`. If it's at `/boot/efi`, add `boot.loader.efi.efiSysMountPoint = "/boot/efi";`.
- **LUKS**: copy the `boot.initrd.luks…` lines from your old configuration.

## What happens on first boot

1. **GRUB** with the Mono Nix theme.
2. **SDDM** with the wave background. The default session is **niri**; Plasma is in the list.
3. When niri starts it launches the wallpaper (`mono-wallpaper`), bar and dock (`quickshell`), notifications (`mako`), the password agent (polkit) and the screensaver and screen blanking (`mono-idle`).
4. The workspace is empty, so the dock is visible. **Tap Super** to open the launcher or press **Super+Enter** for a terminal.

## After installing

- With option A the repo lives in `/etc/nixos`, which belongs to root. **Copy it to your home folder**: without this, **Settings → Programs** (removing programs) and **Update the system** can't modify it:
  ```sh
  sudo cp -r /etc/nixos ~/mono-nix && sudo chown -R $USER: ~/mono-nix
  ```
  From then on, always rebuild from `~/mono-nix`.
- **Don't `git push`** your commit with `hardware-configuration.nix` to a public fork unless you want your machine's details public.
- Continue with [[Getting started]].
