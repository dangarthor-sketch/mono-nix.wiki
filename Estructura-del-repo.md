[English](Repository-layout)

# Estructura del repo

```
flake.nix
├── hosts/escritorio/configuration.nix     ← equipo: hostname, keyd, stateVersion
│   ├── hardware-configuration.nix         ← discos y módulos (lo generas tú)
│   └── modules/common.nix                 ← sistema: paquetes, idioma, usuario, Nix…
│       ├── modules/niri.nix               ← sesión niri + servicios de la barra
│       └── modules/boot-theme.nix         ← GRUB y SDDM
└── home-manager → home/default.nix        ← tu usuario
    ├── home/shell.nix                     ← bash, kitty, btop, fastfetch…
    ├── home/niri.nix                      ← config.kdl, fuzzel, mako, scripts mono-*
    └── home/kde.nix                       ← Plasma (plasma-manager)
```

## `flake.nix`

- **Entradas**: `nixpkgs` (rama `nixos-26.11`), `home-manager` (`release-26.11`), `plasma-manager` y `fetch`. Las versiones exactas quedan fijadas en `flake.lock`.
- `user`: tu nombre de usuario. Se pasa a todos los módulos como argumento.
- `mkHost "nombre"`: crea un sistema con `hosts/nombre/configuration.nix` más home-manager.
- Salida: `nixosConfigurations.escritorio`, de ahí el `.#escritorio` de los comandos.

## `modules/`

| Archivo | Contenido |
|---|---|
| `common.nix` | arranque, red, idioma y zona horaria, teclado, Plasma 6 y SDDM, sonido, usuario, paquetes, flakes, limpieza automática semanal (`nix.gc`, borra generaciones de más de 14 días), zram, Flatpak, KDE Connect |
| `niri.nix` | `programs.niri`, sesión por defecto, polkit, UPower, udisks2, power-profiles-daemon, Bluetooth, NetworkManager, PipeWire, portales XDG, fuente Nerd Font y los programas de la sesión |
| `boot-theme.nix` | temas de GRUB y SDDM |
| `artcraft.nix` | ofimática ArtCraft (WordCraft, GridCraft, DeckCraft, PdfCraft, DesignCraft) a partir de sus AppImage oficiales |

## `home/`

| Archivo | Contenido |
|---|---|
| `default.nix` | importa los demás; usuario, carpeta personal y `fetch` |
| `shell.nix` | bash (zoxide, fetch al abrir), kitty, btop y fastfetch con el tema |
| `niri.nix` | `config.kdl` completo (entrada, diseño, reglas, atajos), enlace de Quickshell, `mono-wallpaper`, `mono-idle`, `mono-screensaver`, fuzzel y mako |
| `kde.nix` | tema, paneles, atajos y efectos de Plasma |

## `dotfiles/`

| Carpeta | Contenido |
|---|---|
| `quickshell/` | toda la interfaz de la sesión niri (ver abajo) |
| `wallpapers/` | fondos; los que llevan `lock` son para la pantalla de bloqueo |
| `grub-theme/` | tema de GRUB |
| `sddm-theme/` | tema de SDDM (QML) |
| `plasma-theme/`, `color-schemes/`, `kwin-effect/`, `konsole/` | tema de Plasma |
| `plasmoid-usage/` | plasmoide de Plasma: uso de CPU, RAM y disco como icono + % |
| `kitty/`, `btop/`, `fastfetch/` | tema de la terminal y sus programas |

### `dotfiles/quickshell/`

| Archivo | Qué es |
|---|---|
| `shell.qml` | punto de entrada: crea una barra, un dock y un menú por pantalla, y el lanzador |
| `Bar.qml` | barra superior |
| `Dock.qml` | dock inferior con ocultación automática |
| `Launcher.qml` | lanzador (y contenedor del panel de Ajustes) |
| `SettingsPage.qml` | contenido del panel de Ajustes |
| `Settings.qml` | *singleton*: guarda los ajustes y genera `mono-settings.kdl` validado |
| `QuickPanel.qml` | menús desplegables de la barra (sonido, wifi, Bluetooth, CPU, RAM, disco, fondos y Herramientas) |
| `Niri.qml` | *singleton*: escritorios y ventanas de niri (lee `niri msg event-stream`) |
| `SysInfo.qml` | *singleton*: CPU y RAM |
| `Ui.qml` | *singleton*: estado compartido (lanzador abierto, menú abierto, grabación, herramientas, apps al iniciar) |
| `Theme.qml` | *singleton*: colores y tamaños |
| `Tr.qml` | *singleton*: traducciones e idioma |
| `PowerButton.qml` | botón redondo con icono (pie del lanzador) |
| `Jobs.qml` | *singleton*: tareas de mantenimiento sin terminal (actualizar, aplicar, limpiar) con `scripts/mono-apps.sh` |
| `JobCard.qml` | tarjeta con el progreso de esas tareas, dentro de Ajustes |

Quickshell se controla desde fuera con IPC:

```sh
qs ipc call launcher toggle     # open · close · settings
qs ipc call panel open wifi     # volume · bluetooth · tools · close
qs ipc call tools run shot-area # shot-screen · shot-window · rec-area · rec-screen · rec-stop · color
```

## `scripts/`

Generadores en Python del fondo de onda, del fondo de bloqueo, del arte de GRUB y SDDM (`gen_boot.py`) y del tema de panel de Plasma. Solo hacen falta si quieres rehacer el tema.

## Archivos que se crean al usar el sistema

| Ruta | Quién lo crea |
|---|---|
| `~/.config/niri/config.kdl` | home-manager (no lo edites: se sobrescribe) |
| `~/.config/niri/mono-settings.kdl` | panel de Ajustes |
| `~/.config/mono-nix/` | panel de Ajustes y home-manager |
| `~/Imágenes/Capturas/` | capturas de niri (`~/Pictures/Screenshots` con el sistema en inglés) |
| `~/Imágenes/Fondos/` · `~/Vídeos/Fondos/` | tus fondos extra (`~/Pictures/Wallpapers` y `~/Videos/Wallpapers` en inglés) |
| `*.hm-backup` | home-manager, al encontrar un archivo que ya existía |
