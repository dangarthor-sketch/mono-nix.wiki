[English](Customization)

# Personalización

Todo lo que no está en el [[Panel de Ajustes]] se cambia en el repo y se aplica reconstruyendo:

```sh
cd ~/mono-nix
git add -A
sudo nixos-rebuild switch --flake .#escritorio
```

## Instalar o quitar programas

- **Para todo el sistema**: lista `environment.systemPackages` en `modules/common.nix`.
- **Los que usa la sesión niri**: `modules/niri.nix`.
- **Solo para tu usuario**: `home.packages` en `home/default.nix`.

Busca el nombre exacto en <https://search.nixos.org/packages> o con `nix search nixpkgs nombre`. Para probar algo sin instalarlo: `nix-shell -p nombre`.

Si algo no está en nixpkgs, tienes **Flatpak**: **Ajustes → Programas → Instalar programas** abre Discover con Flathub ya añadido (o `flatpak install flathub com.ejemplo.App`). Quitar, desde **Ajustes → Programas**.

## Apps fijadas en el dock (y favoritos del lanzador)

Sin tocar código: **clic derecho** en una app del dock o del lanzador → *Fijar en el dock*, **arrastra** las fijadas para ordenarlas, o usa **Ajustes → Dock e inicio** (ahí también eliges qué apps se abren al iniciar sesión). Se guarda en `~/.config/mono-nix/settings.json`.

Las que vienen fijadas de serie están en `dotfiles/quickshell/Settings.qml`:

```qml
property var pinned: [
    "firefox",
    "spotify",
    "kitty",
    "org.kde.dolphin",
    "code",
    "md.obsidian.Obsidian"
]
```

Solo valen mientras no cambies las fijadas desde el escritorio (después manda `settings.json`). Cada entrada es el nombre del archivo `.desktop` sin la extensión. Para ver los que tienes:

```sh
ls /run/current-system/sw/share/applications ~/.nix-profile/share/applications /var/lib/flatpak/exports/share/applications
```

## Colores y tamaños

El **color de acento**, el **tamaño del texto** y el **tamaño del dock** se eligen en **Ajustes → Apariencia**. El resto de la paleta de Quickshell está en `dotfiles/quickshell/Theme.qml`:

| Propiedad | Uso | Valor |
|---|---|---|
| `bg` / `bgBar` | fondo de menús / barra | `#0a0a0a` / `#d90a0a0a` |
| `dockBg` | fondo del dock (casi opaco) | `#e6101010` |
| `surface` | elementos resaltados | `#1e1e1e` |
| `fg` / `dim` / `faint` | texto normal / secundario / apagado | `#ebebeb` / `#8c8c8c` / `#4a4a4a` |
| `nix` / `nixDark` | acento (el elegido en `accents`; azul Nix por defecto) | `#7ebae4` / `#5277c3` |
| `barHeight`, `dockSize`, `fontSize` | tamaños | 32, 56, 10 |

La misma paleta está repetida al principio de `home/niri.nix` (fuzzel, mako) y en `home/kde.nix` (Plasma).

## Editar la interfaz en vivo

En el repo público, Quickshell se copia al **store** (`xdg.configFile."quickshell".source = ../dotfiles/quickshell;`). Funciona esté donde esté el repo, pero cada cambio en `dotfiles/quickshell` necesita reconstruir.

Si vas a tocar mucho la interfaz, enlázala directamente a tu copia del repo y Quickshell **recargará solo** cada vez que guardes. En `home/niri.nix`:

```nix
xdg.configFile."quickshell".source =
  config.lib.file.mkOutOfStoreSymlink "/home/${user}/mono-nix/dotfiles/quickshell";
```

(Cambia la ruta si tu repo está en otro sitio.) Para ver los errores: `qs log`.

## Idioma del sistema, zona horaria y teclado

En `modules/common.nix`:

```nix
time.timeZone = "Europe/Madrid";
i18n.defaultLocale = "es_ES.UTF-8";
services.xserver.xkb = { layout = "es"; … };
console.keyMap = "es";
```

y el teclado de niri, en `home/niri.nix` (`input { keyboard { xkb { layout "es" … } } }`). La distribución también se puede cambiar desde el panel de Ajustes.

## Traducir la interfaz a otro idioma

Los textos de Quickshell están escritos en español en el código y pasan por `Tr.t("…")`. Las traducciones están en `dotfiles/quickshell/Tr.qml`:

1. Copia el diccionario `en` con otro nombre, por ejemplo `fr`, y traduce los valores (las claves se quedan en español).
2. En `t()`, usa ese diccionario cuando `lang === "fr"`.
3. Ajusta `systemLang` para detectar `fr` en `LANG`, y añade la opción al selector de **Sistema → Idioma de la interfaz** en `SettingsPage.qml`.

Si añades un texto nuevo a la interfaz, escríbelo como `Tr.t("Texto en español")` y añade su traducción en `en`. Si falta la traducción, se muestra el texto en español.

## Atajos y comportamiento de niri

Todo está en `home/niri.nix`: atajos (`binds`), separaciones y anchos de columna (`layout`), reglas de ventana (`window-rule`), programas al iniciar (`spawn-at-startup`)… Documentación: <https://github.com/YaLTeR/niri/wiki>.

Ejemplo, para que una app siempre se abra flotante:

```kdl
window-rule {
    match app-id=r#"^org\.gnome\.Calculator$"#
    open-floating true
}
```

El `app-id` de una ventana se ve con `niri msg windows`.

## Fondo de pantalla por defecto, GRUB y SDDM

- **Por defecto**: `wallpaper` al principio de `home/niri.nix`.
- **Imagen del día**: `mono-potd` (en `home/niri.nix`) baja la imagen del día de Firefox (Wikimedia) a `~/.cache/mono-nix/potd/` y mira cada hora si hay una nueva. En niri sale en la lista de fondos como «Imagen del día»; en Plasma se pone sola (copia con fecha en `~/.local/share/wallpapers`) y deja de cambiarse si eliges otro fondo en KDE.
- **GRUB y SDDM**: comparten estética (el copo de NixOS en cristal y una tarjeta de cristal a la izquierda). GRUB está en `dotfiles/grub-theme/` y SDDM tiene su propio tema QML en `dotfiles/sddm-theme/` (reloj, usuario, contraseña, sesión y botones de energía; textos en español o inglés según el idioma del sistema; en GRUB, según `i18n.defaultLocale` al reconstruir). Los activa `modules/boot-theme.nix`.
- Para probar SDDM sin cerrar sesión: `sddm-greeter-qt6 --test-mode --theme dotfiles/sddm-theme` (desde la raíz del repo). El color de acento y el fondo se cambian en `dotfiles/sddm-theme/theme.conf`.
- Para generar fondos nuevos con la misma estética: `scripts/gen_wave.py` (escritorio), `scripts/gen_lock.py` (pantalla de bloqueo) y `scripts/gen_boot.py` (GRUB y SDDM).

## KDE Plasma (pensado para PC y de respaldo)

`home/kde.nix` configura Plasma con **plasma-manager**: tema, barra de tareas flotante abajo (con un plasmoide propio para el uso de CPU, RAM y disco, `dotfiles/plasmoid-usage`), panel autoocultable arriba con el selector de escritorios, atajos y escritorios virtuales. Si nunca usas Plasma, puedes quitarlo: elimina `./kde.nix` de `home/default.nix` y `services.desktopManager.plasma6` de `modules/common.nix`. Ten en cuenta que niri sigue usando apps de KDE (Dolphin, polkit-kde-agent, systemsettings), que se instalan aparte en `modules/niri.nix`.

## Añadir otro equipo

1. Copia `hosts/escritorio` a `hosts/portatil` y pon allí su `hardware-configuration.nix`.
2. En `flake.nix`, añade `portatil = mkHost "portatil";`.
3. Reconstruye con `--flake .#portatil`.

Así cada equipo tiene sus diferencias (keyd, hostname, hardware) y comparte todo lo demás.
