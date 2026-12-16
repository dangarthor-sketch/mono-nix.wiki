[English](Installation)

# Instalación

Los pasos detallados, comando a comando, están en el [README](https://github.com/dangarthor-sketch/mono-nix#qué-opción-es-la-mía). Esta página explica **qué opción elegir** y **qué pasa por debajo**, para que sepas lo que estás haciendo.

## Elige tu caso

| Situación | Opción | Resumen |
|---|---|---|
| Disco vacío o que vas a borrar | **A** | ISO mínima → particionar → `nixos-install --flake` |
| NixOS ya instalado **sin** escritorio | **B** | clonar → `nixos-rebuild switch --flake` |
| NixOS ya instalado **con** escritorio | **C** | clonar → `nixos-rebuild boot --flake` → reiniciar |

## Las tres cosas que siempre tienes que hacer

1. **Poner tu usuario** en `flake.nix`:
   ```nix
   user = "usuario";   # ← tu nombre de usuario
   ```
   En las opciones B y C tiene que ser **exactamente el que ya usas**. Si no, NixOS borra tu cuenta y crea una nueva sin contraseña.
2. **Generar el hardware** de tu equipo:
   ```sh
   nixos-generate-config --show-hardware-config > hosts/escritorio/hardware-configuration.nix
   ```
   El repo trae un marcador: mientras no lo cambies, la configuración se construye con un aviso, pero se niega a instalarse o aplicarse.
3. **`git add -A`**: los flakes solo ven los archivos que git conoce.

## Por qué `boot` y no `switch` en la opción C

`switch` activa el sistema nuevo **en caliente**. Si vienes de GNOME u otro escritorio, cambiaría el gestor de inicio de sesión (GDM → SDDM) con tu sesión abierta y te echaría a mitad. `boot` deja el sistema nuevo preparado para el siguiente arranque y no toca nada en ese momento.

Lo mismo si cambias de cargador de arranque: el instalador gráfico suele poner systemd-boot y Mono Nix usa **GRUB**.

## Comprobaciones antes de reconstruir (B y C)

- **`system.stateVersion`** en `hosts/escritorio/configuration.nix`: pon el de tu `/etc/nixos/configuration.nix`, no el del repo. No es la versión que vas a usar, sino la versión **con la que instalaste**, y sirve para migrar datos de servicios.
- **Partición EFI**: `findmnt /boot /boot/efi`. Si está en `/boot/efi`, añade `boot.loader.efi.efiSysMountPoint = "/boot/efi";`.
- **LUKS**: copia las líneas `boot.initrd.luks…` de tu configuración antigua.

## Qué ocurre en el primer arranque

1. **GRUB** con el tema Mono Nix.
2. **SDDM** con el fondo de onda. La sesión por defecto es **niri**; Plasma aparece en la lista.
3. Al entrar en niri se lanzan solos el fondo (`mono-wallpaper`), la barra y el dock (`quickshell`), las notificaciones (`mako`), el agente de contraseñas (polkit) y el salvapantallas y apagado de pantalla (`mono-idle`).
4. El escritorio está vacío, así que el dock se ve. Pulsa **Super** (un toque) para abrir el lanzador o **Super+Enter** para abrir una terminal.

## Después de instalar

- Si instalaste con la opción A, el repo está en `/etc/nixos`, que es de root. **Cópialo a tu carpeta**: sin esto, **Ajustes → Programas** (quitar programas) y **Actualizar el sistema** no pueden modificarlo:
  ```sh
  sudo cp -r /etc/nixos ~/mono-nix && sudo chown -R $USER: ~/mono-nix
  ```
  A partir de ahí reconstruye siempre desde `~/mono-nix`.
- **No hagas `git push`** de tu commit con `hardware-configuration.nix` a un fork público si no quieres publicar los detalles de tu equipo.
- Sigue en [[Primeros pasos]].
