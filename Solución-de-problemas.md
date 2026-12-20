[English](Troubleshooting)

# Solución de problemas

## Al instalar o reconstruir

**«hardware-configuration.nix es un marcador»**
No has generado el hardware de tu equipo (sale como aviso al construir y como «Pre-switch check failed» al instalar o aplicar):
```sh
nixos-generate-config --show-hardware-config > hosts/escritorio/hardware-configuration.nix
git add -A
```

**«path '…' does not exist» o un archivo nuevo «no existe»**
Los flakes solo ven archivos añadidos a git. Haz `git add -A`.

**«experimental feature 'flakes' is disabled»**
En la primera reconstrucción todavía no están activados. Usa
`sudo env NIX_CONFIG="experimental-features = nix-command flakes" nixos-rebuild …`.
Después ya quedan activados.

**«warning: Git tree … is dirty»**
Es solo un aviso: hay cambios sin commit. Desaparece al hacer `git commit`.

**«Existing file … is in the way»**
No debería ocurrir: home-manager renombra los archivos que ya existían a `*.hm-backup`. Si ya existe también ese `.hm-backup`, bórralo y reconstruye.

**No arranca después de reconstruir**
En GRUB, elige una generación anterior (ver [[Mantenimiento]]). Las causas más comunes son una partición EFI en `/boot/efi` sin indicarlo, un disco cifrado sin las líneas `boot.initrd.luks…` o un `stateVersion` distinto del original. Ver [[Instalación]].

**Me he quedado sin poder entrar (usuario distinto)**
Si pusiste en `flake.nix` un usuario que no era el tuyo, arranca la generación anterior desde GRUB, corrige `user` y reconstruye.

## En el escritorio

**No hay barra ni dock**
- Mira los errores con `qs log`.
- Comprueba que `~/.config/quickshell` existe y tiene `shell.qml`: `ls -l ~/.config/quickshell/`.
- Lánzalo a mano: `quickshell`.

**El dock no aparece**
Se esconde cuando hay ventanas. Lleva el ratón al borde inferior de la pantalla, cambia a un escritorio vacío (`Super+↓`) o abre el lanzador.

**Una app recién instalada sale con un icono genérico en el dock o el lanzador**
Quickshell lee los iconos al arrancar. Cierra sesión y vuelve a entrar, o reinícialo:
`pkill quickshell; niri msg action spawn -- quickshell`.

**El toque de Super no abre el lanzador**
Usa **Super+Espacio**. El toque corto lo gestiona `keyd` (`hosts/escritorio/configuration.nix`): comprueba que el servicio funciona con `systemctl status keyd`. Si mantienes Super más de 250 ms, ya no cuenta como toque.

**Un ajuste del panel no se aplica y sale un aviso rojo**
niri ha rechazado la configuración y el panel no la ha guardado: el sistema sigue como estaba. Usa **Sistema → Restablecer estos ajustes**, o borra `~/.config/niri/mono-settings.kdl`.

**La lista de fondos está vacía**
Comprueba `cat ~/.config/mono-nix/default-wallpaper`: la ruta debe existir. Los fondos se buscan en esa carpeta y en `~/Imágenes/Fondos` (`~/Pictures/Wallpapers` con el sistema en inglés).

**La interfaz sale en inglés y la quiero en español (o al revés)**
Ajustes → Sistema → Idioma de la interfaz. En «Automático» sigue a `LANG` (`echo $LANG`).

**Una app X11 no se abre**
niri usa `xwayland-satellite`, que debe estar en el PATH (viene en `modules/niri.nix`). Comprueba `which xwayland-satellite`.

**Las apps de KDE o Qt se ven con otro tema**
La sesión niri exporta `QT_QPA_PLATFORMTHEME=kde` y cada reconstrucción vuelve a poner los colores MonoNix en `~/.config/kdeglobals` (`monoQtTheme` en `home/niri.nix`). Si se ven mal, reconstruye y vuelve a abrir la app.

**No hay sonido o falta un dispositivo**
Menú de sonido de la barra → elige la salida. Para más control, clic derecho en el volumen (pavucontrol). Desde la terminal: `wpctl status`.

**El wifi no aparece**
`nmcli device` debe mostrar el adaptador. Si no lo muestra, tu tarjeta puede necesitar firmware: añade `hardware.enableRedistributableFirmware = true;` en tu `configuration.nix`.

**La pantalla se apaga demasiado pronto o nunca**
Ajustes → Pantalla → «Apagar la pantalla si no se usa». El bloqueo va 5 minutos después del salvapantallas.

**No puedo quitar programas ni actualizar desde Ajustes**
El repo está en `/etc/nixos` (opción A) y es de root. Cópialo a tu carpeta: `sudo cp -r /etc/nixos ~/mono-nix && sudo chown -R $USER: ~/mono-nix`.

**La barra, el dock o la tecla Super dejan de responder**
Quickshell está bloqueado. Reinícialo: `qs kill; niri msg action spawn -- quickshell`. Si estaba en marcha una tarea de Ajustes (actualizar, limpiar…), vuelve a lanzarla después.

**«Limpiar», «Actualizar» o «Aplicar cambios» fallan sin pedir la contraseña**
Necesitan el agente de polkit (`polkit-kde-authentication-agent-1`, lo arranca niri) y `run0` (systemd 256 o posterior). Pulsa *Ver detalles* en la tarjeta de la tarea para ver el error.

## Pedir ayuda

Abre un [issue](https://github.com/dangarthor-sketch/mono-nix/issues) con:
- qué opción de instalación usaste,
- el comando y el error completo,
- la salida de `qs log` si es algo de la interfaz.
