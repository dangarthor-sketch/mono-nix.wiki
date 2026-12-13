[English](Settings-panel)

# Panel de Ajustes

Se abre con el **engranaje del dock** (a la derecha) o con el botón **Ajustes** del lanzador. Está pensado para cambiar lo de todos los días **sin tocar código ni reconstruir**.

![Panel de Ajustes](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/settings.png)

## Secciones

| Sección | Qué se puede cambiar |
|---|---|
| **Wi-Fi** | activar/desactivar, ver redes, conectar (con contraseña si hace falta) y desconectar |
| **Bluetooth** | activar/desactivar, conectar, emparejar dispositivos nuevos y ver su batería. Busca solo mientras la sección está abierta |
| **Sonido** | volumen y micrófono (clic en el icono = silenciar); salida y entrada predeterminadas |
| **Pantalla** | brillo (si hay control), escala de cada monitor (100–200 %) y salvapantallas por inactividad (5, 10, 15 o 30 min, o nunca; la pantalla se apaga 10 min después) |
| **Apariencia** | fondo de pantalla, separación entre ventanas, esquinas redondeadas, transparencia de las ventanas sin foco, sombras y animaciones |
| **Ratón y teclado** | velocidad del touchpad y del ratón, tocar para hacer clic, desplazamiento natural, desactivar el touchpad al escribir, distribución del teclado y Bloq Num |
| **Energía** | batería y tiempo restante; modo Ahorro, Equilibrado o Rendimiento (`power-profiles-daemon`) |
| **Sistema** | información del equipo, **idioma de la interfaz**, ajustes avanzados de KDE y restablecer |

## Dónde se guarda

| Archivo | Contenido |
|---|---|
| `~/.config/mono-nix/settings.json` | todo lo elegido en el panel |
| `~/.config/niri/mono-settings.kdl` | lo que afecta a niri (ventanas, entrada, escala), generado desde lo anterior |
| `~/.config/mono-nix/wallpaper` | ruta del fondo elegido (la lee `mono-wallpaper`) |
| `~/.config/mono-nix/idle-minutes` | minutos hasta el salvapantallas; la pantalla se apaga 10 min después (los lee `mono-idle`) |

`config.kdl`, que genera `home/niri.nix`, termina con:

```kdl
include optional=true "mono-settings.kdl"
```

Por eso lo que pongas en el panel **manda sobre** lo del repo, y si ese archivo no existe, todo vale lo que diga `home/niri.nix`.

### Seguridad: validación antes de guardar

Antes de escribir `mono-settings.kdl`, el panel copia tu configuración a una carpeta temporal, le añade el archivo nuevo y ejecuta `niri validate`. **Solo si niri lo acepta** se sustituye el archivo. Si no lo acepta, aparece en rojo arriba «No se aplicó…» con el error y se queda el archivo anterior. Así un ajuste nunca puede dejar niri sin arrancar.

## Fondos de pantalla

El panel muestra los fondos del repo (`dotfiles/wallpapers`) y las imágenes que pongas en **`~/Imágenes/Fondos`** (JPG, PNG o WebP). Los archivos con `lock` en el nombre no aparecen, porque son los de SDDM. Clic en una miniatura para cambiar el fondo.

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
- **Redes avanzadas** (VPN, IP fija): «Más ajustes de red» en el menú wifi de la barra, que abre `nmtui`.
- **Programas instalados, atajos, idioma del sistema**: se cambian en el repo. Ver [[Personalización]].
