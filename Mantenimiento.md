[English](Maintenance)

# Mantenimiento

Todos los comandos se ejecutan en la carpeta del repo (`~/mono-nix`).

## Aplicar cambios del repo

```sh
git add -A
sudo nixos-rebuild switch --flake .#escritorio
```

Variantes:

| Comando | Para qué |
|---|---|
| `nixos-rebuild build --flake .#escritorio` | compilar sin activar: sirve para comprobar que no hay errores |
| `sudo nixos-rebuild test --flake .#escritorio` | activar sin añadirlo al menú de arranque: al reiniciar vuelves a lo anterior |
| `sudo nixos-rebuild boot --flake .#escritorio` | dejarlo para el siguiente arranque (cambios de gestor de sesión o de cargador) |

## Actualizar el sistema

```sh
nix flake update                      # actualiza flake.lock (nixpkgs, home-manager…)
sudo nixos-rebuild switch --flake .#escritorio
git commit -am "Actualizar flake.lock"
```

`flake.lock` fija las versiones exactas: mientras no lo actualices, reconstruir da siempre el mismo sistema. Para actualizar solo una entrada: `nix flake update nixpkgs`.

### Buscar actualizaciones (automático)

Al entrar en niri, en cuanto hay internet, se abre en el **último escritorio** (el 4), sin quitarte el foco, una ventana que mira:

- las entradas del flake (`nixpkgs`, `home-manager`…) frente a lo último en GitHub;
- el **kernel**: el que está en marcha frente al que trae nixpkgs;
- el **repo en git**: cambios en GitHub sin traer (por ejemplo desde otro equipo), commits sin subir y cambios sin guardar;
- las apps **Flatpak**.

Si hay algo, llega un aviso (*Ver* te lleva a la ventana) y la ventana ofrece traer los cambios de git, actualizar el sistema (y guardar el `flake.lock` nuevo en git), actualizar Flatpak o todo. Si está todo al día, se cierra sola. A mano: **Ajustes → Sistema → Buscar actualizaciones** o `mono-updates-window now`. El script es `dotfiles/quickshell/scripts/mono-updates.sh`.

### Recibir los cambios de Mono Nix

Si clonaste este repo y quieres traer las novedades:

```sh
git stash                 # guarda tus cambios (usuario, hardware…)
git pull --rebase
git stash pop
```

Si tienes tu propio commit con el hardware, `git pull --rebase` lo pone encima de los cambios nuevos.

## Volver atrás

Cada reconstrucción crea una **generación** nueva y las anteriores se conservan:

- **Desde el sistema**: `sudo nixos-rebuild switch --rollback`
- **Si no arranca**: en el menú de GRUB, entra en *NixOS – All configurations* y elige una anterior.
- **Ver las generaciones**: `nixos-rebuild list-generations`

Como el repo está en git, también puedes deshacer el cambio en el código (`git revert`, `git checkout archivo`) y reconstruir.

## Liberar espacio

> Sin terminal: **Ajustes → Almacenamiento → Limpiar** borra las versiones de hace más de 7 días, y ahí mismo ves qué ocupa cada carpeta. **Ajustes → Programas** dice cuánto liberaría quitar cada programa. Y **Ajustes → Sistema → Actualizar el sistema** hace `nix flake update` + `nixos-rebuild switch`. Todo pide la contraseña en una ventana y muestra el progreso en Ajustes y en la barra (ver [[Panel de Ajustes|Panel-de-Ajustes]]).

El sistema ya borra solo, cada semana, las generaciones de más de 14 días (`nix.gc` en `modules/common.nix`) y deduplica el store (`auto-optimise-store`). Para hacerlo a mano:

```sh
sudo nix-collect-garbage -d          # borra TODAS las generaciones antiguas
sudo nixos-rebuild boot --flake .#escritorio   # limpia también el menú de arranque
```

Después de `-d` ya no puedes volver a generaciones anteriores.

Para ver qué ocupa espacio: `ncdu /` o **Filelight**.

## Ofimática ArtCraft

WordCraft, GridCraft, DeckCraft, PdfCraft y DesignCraft no están en nixpkgs, así que `nix flake update` no las actualiza. Para pasar a una versión nueva, cambia `version` y `hash` de cada una en `modules/artcraft.nix`. El hash es el `sha256` que GitHub muestra junto a cada archivo de la release, o lo puedes obtener con:

```sh
nix store prefetch-file https://github.com/storytold/wordcraft/releases/download/vX.Y.Z/wordcraft-X.Y.Z-linux-x86_64.AppImage
```

Todas están en fase **alfa**: todavía les faltan funciones y la compatibilidad con archivos de Office y LibreOffice no es completa. Si necesitas LibreOffice para algo puntual: `nix-shell -p libreoffice --run libreoffice`.

## Flatpak

Las apps de Flatpak no forman parte del flake y se actualizan aparte:

```sh
flatpak update
```

## Ver qué pasa

| Qué | Comando |
|---|---|
| Errores de la interfaz (Quickshell) | `qs log` |
| Errores de niri | `journalctl --user -u niri -b` |
| Comprobar la config de niri | `niri validate` |
| Recargar la interfaz | `pkill quickshell; niri msg action spawn -- quickshell` |
| Ventanas y escritorios | `niri msg windows` · `niri msg workspaces` |
