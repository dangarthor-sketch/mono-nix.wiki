[English](Settings-panel)

# Panel de Ajustes

Se abre con el **engranaje del dock** (a la derecha) o con el botón **Ajustes** del lanzador. Está pensado para cambiar lo de todos los días **sin tocar código ni abrir la terminal**.

![Ajustes → Programas](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/settings.png)

## Secciones

| Sección | Qué se puede cambiar |
|---|---|
| **Wi-Fi** | activar/desactivar, ver redes, conectar (con contraseña si hace falta) y desconectar |
| **Bluetooth** | activar/desactivar, conectar, emparejar dispositivos nuevos y ver su batería. Busca solo mientras la sección está abierta |
| **Sonido** | volumen y micrófono (clic en el icono = silenciar); salida y entrada predeterminadas |
| **Pantalla** | brillo (si hay control), escala, **resolución** y **orientación** (0°, 90°, 180°, 270°) de cada monitor; con varios, **encender o apagar** cada uno; **luz nocturna** (desactivada, de 20:00 a 7:00 o siempre, con su calidez) y salvapantallas por inactividad (5, 10, 15 o 30 min, o nunca; la pantalla se apaga 10 min después) |
| **Apariencia** | fondo de pantalla (fotos y **fondos animados**, o **cualquier imagen o vídeo** del disco con *Elegir otra imagen o vídeo…*), **color de acento** (9 colores), **tamaño del texto** de la interfaz, **tamaño del dock**, separación entre ventanas, esquinas redondeadas, transparencia de las ventanas sin foco, sombras y animaciones |
| **Dock e inicio** | **apps fijadas** (ordenar con ◀ ▶ o quitarlas), **apps que se abren al iniciar sesión** y un buscador para añadir apps a cualquiera de las dos listas |
| **Ratón y teclado** | velocidad del touchpad y del ratón, tocar para hacer clic, desplazamiento natural, desactivar el touchpad al escribir, distribución del teclado y Bloq Num |
| **Notificaciones** | **No molestar** (los avisos no salen, salvo los urgentes), mostrar la última otra vez, cerrar todas y las recientes |
| **Barra y reloj** | reloj de 24 h o 12 h, con segundos o sin ellos, con fecha o sin ella; mostrar u ocultar CPU, RAM y disco en la barra |
| **Energía** | batería y tiempo restante; modo Ahorro, Equilibrado o Rendimiento (`power-profiles-daemon`) |
| **Programas** | **Instalar programas** (abre Discover, con Flathub), todo lo instalado ordenado por tamaño o nombre, con buscador; cuánto liberarías al quitar cada uno y botón **Quitar** (ver abajo) |
| **Almacenamiento** | espacio libre de cada disco, **qué ocupa cada carpeta** (pulsa para entrar), vaciar la papelera y borrar versiones antiguas del sistema |
| **Usuarios** | **añadir usuarios**, hacerlos administradores o no, **cambiar contraseñas** y eliminarlos (conservando sus archivos o no); **programas compartidos** (ver abajo) |
| **Sistema** | información del equipo, **idioma de la interfaz**, **actualizar el sistema**, copiar la información, ver los atajos de teclado, ajustes avanzados de KDE y restablecer |

![Ajustes → Apariencia](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/appearance.png)

![Ajustes → Dock e inicio](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/dock-settings.png)

## Programas

Lista todo lo que hay instalado y, para cada programa, **cuánto espacio liberarías al quitarlo** (lo que solo usa él; lo que comparte con otros no cuenta). Pulsa uno para desplegar el detalle: el paquete, dónde está (por ejemplo `modules/common.nix, línea 128`) y los botones **Quitar** y **Abrir**.

En NixOS los programas se declaran en la configuración, así que **Quitar** borra el paquete de su lista en el archivo `.nix` (comentando la línea si se queda vacía). Arriba aparece entonces «Para quitar: …» con dos botones:

- **Aplicar cambios**: hace `nixos-rebuild switch` sin abrir terminal. Te pide la contraseña en una ventana y el progreso sale ahí mismo (y en la barra); puedes seguir usando el equipo mientras.
- **Deshacer el último**: devuelve el archivo a como estaba, uno a uno.

Para **instalar**, **Instalar programas** abre **Discover**: apps de Flathub que se instalan al momento, sin contraseña ni reconstruir, y que luego aparecen aquí para quitarlas.

No deja quitar las piezas del propio escritorio (lo de `modules/niri.nix`, `boot-theme.nix` y `gpu.nix`) ni lo que trae NixOS o Plasma. Lo instalado con **Flatpak** o `nix profile` se quita al momento. La primera vez tarda unos segundos en calcular los tamaños; después se guardan en `~/.cache/mono-nix`.

## Usuarios

Cada persona con su cuenta y el mismo escritorio Mono Nix. Los usuarios nuevos se guardan en `hosts/<equipo>/users.json` (lo lee `modules/users.nix`) y se crean al pulsar **Aplicar cambios**, que reconstruye el sistema con la ventana de contraseña. Las contraseñas no van al repo: se guardan cifradas hasta aplicar y se ponen con `chpasswd` (`users.mutableUsers = true`). Solo la cuenta dueña del repo puede añadir o quitar usuarios; cambiar una contraseña es inmediato.

**Programas compartidos.** Lo que alguien instala solo para sí (Flatpak de usuario, `nix profile`, AppImage con su `.desktop`…) aparece a los demás en el lanzador, en **De otros usuarios**. Para abrirlo hay que escribir la **contraseña del dueño**, y se abre con su cuenta (sus archivos y sus ajustes) dentro de tu sesión. Mientras está abierto, esa cuenta tiene acceso a tu pantalla y tu sonido; se retira al cerrarlo. Se puede desactivar en Ajustes → Usuarios → *Dejar que los demás usen mis programas*.

## Almacenamiento

![Ajustes → Almacenamiento](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/storage.png)

- **Discos**: espacio libre de cada partición.
- **Qué ocupa espacio en tu carpeta**: las carpetas y archivos más grandes de tu carpeta personal. Pulsa una carpeta para entrar (󰁝 para subir), un archivo para verlo en Dolphin, donde puedes borrarlo, y **Abrir** para abrir la carpeta actual.
- **Papelera**: cuánto ocupa y botón para vaciarla (hay que pulsarlo dos veces).
- **Versiones antiguas del sistema**: cuánto guarda Nix en total frente a lo que usa el sistema actual. **Limpiar** borra las versiones de hace más de 7 días y actualiza el menú de arranque (pide la contraseña). Ver también [[Mantenimiento]].

## Tareas de mantenimiento (sin terminal)

**Actualizar el sistema** (Sistema o Programas), **Aplicar cambios** (Programas) y **Limpiar** (Almacenamiento) se hacen en segundo plano:

- La contraseña la pide la ventana de polkit (con `run0`).
- Debajo del botón sale una tarjeta con lo que está pasando; *Ver detalles* muestra el registro completo y *Cancelar* la para.
- Mientras dura, la barra muestra un icono girando con el nombre de la tarea; al acabar llega un aviso.

> No edites los archivos de Quickshell mientras una tarea está en marcha: Quickshell se recarga solo al guardar y la cortaría.

## Dónde se guarda

| Archivo | Contenido |
|---|---|
| `~/.config/mono-nix/settings.json` | todo lo elegido en el panel (también apps fijadas, apps al iniciar, color de acento y tamaños) |
| `~/.config/niri/mono-settings.kdl` | lo que afecta a niri (ventanas, entrada, pantallas, color de las pestañas), generado desde lo anterior |
| `~/.config/mono-nix/wallpaper` | ruta del fondo elegido (la lee `mono-wallpaper`) |
| `~/.config/mono-nix/idle-minutes` | minutos hasta el salvapantallas; la pantalla se apaga 10 min después (los lee `mono-idle`) |
| `~/.cache/mono-nix/` | tamaños de los programas, miniaturas de los fondos animados y lo pendiente de aplicar en Programas |

`config.kdl`, que genera `home/niri.nix`, termina con:

```kdl
include optional=true "mono-settings.kdl"
```

Por eso lo que pongas en el panel **manda sobre** lo del repo, y si ese archivo no existe, todo vale lo que diga `home/niri.nix`.

### Seguridad: validación antes de guardar

Antes de escribir `mono-settings.kdl`, el panel copia tu configuración a una carpeta temporal, le añade el archivo nuevo y ejecuta `niri validate`. **Solo si niri lo acepta** se sustituye el archivo. Si no lo acepta, aparece en rojo arriba «No se aplicó…» con el error y se queda el archivo anterior. Así un ajuste nunca puede dejar niri sin arrancar.

## Fondos de pantalla

![Botón de fondos junto al reloj](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/wallpapers.png)

Se cambian en **Apariencia** o, más rápido, con el **botón que hay a la izquierda del reloj** en la barra, que abre un desplegable con pestañas *Todos*, *Fotos* y *Animados*. Aparecen:

- los fondos del repo (`dotfiles/wallpapers`);
- las imágenes de **`~/Imágenes/Fondos`** (JPG, PNG o WebP; `~/Pictures/Wallpapers` si el sistema está en inglés);
- los vídeos y GIF de **`~/Vídeos/Fondos`** (`~/Videos/Wallpapers` en inglés; MP4, WebM, MKV, MOV…): son **fondos animados**, se ven sin sonido y en bucle con `mpvpaper`. Gastan algo de procesador y batería.

Los archivos con `lock` en el nombre no aparecen, porque son los de la pantalla de bloqueo. Clic en una miniatura para cambiar el fondo.

## Luz nocturna

En **Pantalla → Luz nocturna** (con `wlsunset`): *De 20:00 a 7:00* calienta los colores poco a poco al anochecer y los devuelve por la mañana; *Siempre* los deja cálidos todo el rato. **Calidez** va de 5500 K (poco) a 2500 K (muy anaranjado).

## Idioma de la interfaz

En **Sistema → Idioma de la interfaz**:
- **Automático**: español si el idioma del sistema (`LANG`) empieza por `es`; inglés en cualquier otro caso.
- **Español** o **English**: fijo, sea cual sea el idioma del sistema.

Afecta a la barra, el dock, el lanzador y este panel. Los nombres de las apps vienen de cada app y siguen el idioma del sistema.

## Restablecer

**Sistema → Restablecer estos ajustes** borra `mono-settings.kdl`, el fondo y el tiempo de apagado elegidos, y vuelve a los valores del repo. Sirve si algo se ha quedado raro.

## Lo que no está en el panel

- **Fuentes, impresoras, temas de las apps Qt, cuentas…**: **Ajustes avanzados de KDE** (botón en Sistema), que abre `systemsettings`.
- **Mezclador por app**: clic derecho en el volumen de la barra (pavucontrol).
- **Redes avanzadas** (VPN, IP fija): «Más ajustes de red» en el menú wifi de la barra, que abre los ajustes de red de KDE. **Bluetooth avanzado**: «Más ajustes» en su menú.
- **Monitor del sistema** (procesos, cerrar uno colgado): botón en los desplegables de CPU y RAM de la barra (Mission Center).
- **Atajos, idioma del sistema, programas del propio sistema**: se cambian en el repo. Ver [[Personalización]]. (Las apps de Flathub se instalan desde **Programas → Instalar programas**.)
