[Español](Mantenimiento)

# Maintenance

Run every command from the repo folder (`~/mono-nix`).

## Apply changes from the repo

```sh
git add -A
sudo nixos-rebuild switch --flake .#escritorio
```

Variants:

| Command | What for |
|---|---|
| `nixos-rebuild build --flake .#escritorio` | build without activating: checks there are no errors |
| `sudo nixos-rebuild test --flake .#escritorio` | activate without adding it to the boot menu: a reboot takes you back |
| `sudo nixos-rebuild boot --flake .#escritorio` | apply on next boot (login manager or bootloader changes) |

## Update the system

```sh
nix flake update                      # updates flake.lock (nixpkgs, home-manager…)
sudo nixos-rebuild switch --flake .#escritorio
git commit -am "Update flake.lock"
```

`flake.lock` pins exact versions: until you update it, rebuilding always produces the same system. To update just one input: `nix flake update nixpkgs`.

### Checking for updates (automatic)

When you log in to niri, as soon as there's internet, a window opens on the **last workspace** (4), without stealing focus, and checks:

- the flake inputs (`nixpkgs`, `home-manager`…) against the latest on GitHub;
- the **kernel**: the running one against the one nixpkgs ships;
- the **git repo**: commits on GitHub not pulled yet (e.g. from another machine), unpushed commits and uncommitted changes;
- **Flatpak** apps.

If there's something, a notification arrives (*Show* takes you to the window) and the window offers to pull from git, update the system (and commit the new `flake.lock`), update Flatpak or all of it. If everything is up to date, it closes by itself. By hand: **Settings → System → Check for updates** or `mono-updates-window now`. The script is `dotfiles/quickshell/scripts/mono-updates.sh`.

### Getting Mono Nix updates

If you cloned this repo and want the latest changes:

```sh
git stash                 # keeps your changes (user, hardware…)
git pull --rebase
git stash pop
```

If you committed your hardware config, `git pull --rebase` puts your commit on top of the new changes.

## Rolling back

Every rebuild creates a new **generation** and the previous ones are kept:

- **From the running system**: `sudo nixos-rebuild switch --rollback`
- **If it won't boot**: in GRUB, open *NixOS – All configurations* and pick an older one.
- **List generations**: `nixos-rebuild list-generations`

Since the repo is in git, you can also undo the change in the code (`git revert`, `git checkout file`) and rebuild.

## Freeing space

> Without a terminal: **Settings → Storage → Clean up** deletes versions older than 7 days, and the same page shows what each folder takes. **Settings → Programs** tells you how much removing each program would free. And **Settings → System → Update the system** runs `nix flake update` + `nixos-rebuild switch`. All of them ask for the password in a window and show progress in Settings and the bar (see [[Settings panel|Settings-panel]]).

The system already deletes generations older than 14 days every week (`nix.gc` in `modules/common.nix`) and deduplicates the store (`auto-optimise-store`). To do it by hand:

```sh
sudo nix-collect-garbage -d          # deletes ALL old generations
sudo nixos-rebuild boot --flake .#escritorio   # also cleans the boot menu
```

After `-d` you can no longer roll back.

To see what takes space: `ncdu /` or **Filelight**.

## ArtCraft office apps

WordCraft, GridCraft, DeckCraft, PdfCraft and DesignCraft aren't in nixpkgs, so `nix flake update` won't update them. To move to a new release, change each app's `version` and `hash` in `modules/artcraft.nix`. The hash is the `sha256` GitHub shows next to each release file, or get it with:

```sh
nix store prefetch-file https://github.com/storytold/wordcraft/releases/download/vX.Y.Z/wordcraft-X.Y.Z-linux-x86_64.AppImage
```

All of them are in **alpha**: some features are still missing and compatibility with Office and LibreOffice files isn't complete. If you need LibreOffice for a one-off: `nix-shell -p libreoffice --run libreoffice`.

## Flatpak

Flatpak apps aren't part of the flake and update separately:

```sh
flatpak update
```

## Seeing what's going on

| What | Command |
|---|---|
| Interface (Quickshell) errors | `qs log` |
| niri errors | `journalctl --user -u niri -b` |
| Check niri's config | `niri validate` |
| Restart the interface | `pkill quickshell; niri msg action spawn -- quickshell` |
| Windows and workspaces | `niri msg windows` · `niri msg workspaces` |
