[English](Getting-started)

# Primeros pasos

## Cómo funciona niri (en un minuto)

niri no apila ventanas ni las encoge para que quepan todas. Las pone en **columnas una al lado de otra** sobre una tira infinita que se desplaza en horizontal:

```
 ← pantalla →
┌──────────┬──────────┐┌──────────┐┌──────────┐
│ columna 1│ columna 2││ columna 3││ columna 4│ …
└──────────┴──────────┘└──────────┘└──────────┘
```

- Abrir una ventana **añade una columna** a la derecha de la actual; las demás no cambian de tamaño.
- **Super+←/→** mueve el foco entre columnas; la tira se desplaza sola.
- **Super+R** cambia el ancho de la columna (⅓, ½, ⅔, completo). **Super+F** la maximiza.
- **Super+, / Super+.** mete la ventana en la columna de al lado (quedan apiladas) o la saca.
- Los **escritorios** van en **vertical**: **Super+↑/↓** o la rueda del ratón con Super. Siempre hay uno vacío al final.
- **Super+W** abre la **vista general** con todos los escritorios en miniatura.

Al principio cada ventana ocupa la pantalla entera (columna al 100 %). Pulsa **Super+R** para hacerla más estrecha y ver dos o tres a la vez.

## La barra

```
[] [● ● ○ ○] Título de la ventana     [󰸉] sáb 12 dic 22:45     [󱁤] [CPU RAM disco] [Wi-Fi] [BT] [Vol] [Bat]
```

| Elemento | Clic izquierdo | Otros |
|---|---|---|
|  (logo de Nix) | abre o cierra el lanzador | |
| Puntos | ir a ese escritorio | el punto alargado es el actual; los grises tienen ventanas |
| 󰸉 (junto al reloj) | **fondos de pantalla**: fotos y fondos animados (vídeo/GIF) | ver [[Panel de Ajustes|Panel-de-Ajustes]] |
| CPU · RAM · disco | cada uno abre su desplegable: gráfica de los últimos 2 min, núcleos y temperatura, memoria y swap, discos y actividad, y lo que más gasta | se pueden ocultar en Ajustes → Barra y reloj |
| 󱁤 | **Herramientas**: capturas, grabar la pantalla, selector de color, vista general, atajos e historial del portapapeles | también con **Super+Ctrl+V** |
| 󰑊 0:12 (rojo) | aparece mientras **grabas la pantalla**; clic para detener | |
| 󰑐 Actualizar… | aparece mientras se **actualiza, aplica o limpia** el sistema; clic para ver el progreso | |
| 󰂛 | aparece con **No molestar** activado; clic para quitarlo | |
| Wi-Fi | menú de redes: conectar, contraseña, activar/desactivar | «Más ajustes de red» abre los ajustes de red de KDE (VPN, IP fija…) |
| Bluetooth | menú de dispositivos: conectar o emparejar | «Buscar» busca dispositivos nuevos |
| Volumen | menú de sonido: volumen, micrófono, salida | **rueda**: subir/bajar · **clic central**: silenciar · **clic derecho**: pavucontrol |
| Batería | | solo aparece en portátiles |

## El dock

```
( ⊞  apps fijadas · apps abiertas  ⚙ )
```

- **Izquierda**: lanzador de apps.
- **Centro**: apps fijadas primero y, después, las abiertas que no están fijadas. Un punto debajo indica que la app está abierta; si es una raya azul, tiene el foco.
  - **Clic** en una app cerrada: la abre. En una abierta: le da el foco. Si ya lo tiene, pasa a su siguiente ventana.
  - **Clic central**: abre una ventana nueva de esa app.
  - **Clic derecho**: menú con *Nueva ventana*, *Fijar en el dock / Quitar del dock*, *A la izquierda / A la derecha*, *Abrir al iniciar sesión* y, si está abierta, *Pantalla completa*, *Ventana flotante*, *Mover a* otro escritorio, *Cerrar ventana* y *Cerrar todas*.
  - **Arrastrar** una app fijada la cambia de sitio: los demás iconos se apartan y al soltar se guarda el orden.
- **Derecha**: Ajustes.
- Flota sobre el borde inferior, oscuro y casi opaco, sin líneas.
- **Se esconde solo** cuando el escritorio tiene ventanas: se desliza hacia abajo. Para sacarlo, lleva el ratón al borde inferior de la pantalla.

Las apps fijadas y las que se abren al iniciar sesión también se eligen en **Ajustes → Dock e inicio**.

![Menú de clic derecho del dock](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/dock-menu.png)

## El lanzador

Se abre con un **toque corto de Super**, **Super+Espacio**, **Super+D** o el botón del dock o de la barra.

- **Escribe** para buscar en nombre, descripción y palabras clave. **Intro** abre el primer resultado.
- **Flechas** para moverte y **Tab / Shift+Tab** para cambiar de categoría.
- **Esc** borra la búsqueda; si ya está vacía, cierra el lanzador.
- **Calculadora**: escribe una cuenta (`2+2*3`, `2^10`, `(1,5+2)*4`) y sale el resultado; **Intro** lo copia. O pulsa el **botón de calculadora** del pie (junto a Ajustes) para un teclado en pantalla: **Intro** da el resultado, **Esc** sale.
- En **Favoritos**, debajo, salen las **apps recientes** que abriste desde aquí.
- **Clic derecho** en una app: *Abrir*, *Fijar en el dock* y *Abrir al iniciar sesión*.
- Abajo: **Ajustes** a la izquierda y **salvapantallas, bloquear, cerrar sesión, suspender, reiniciar y apagar** a la derecha. Cerrar sesión, reiniciar y apagar piden un segundo clic para confirmar.

![Lanzador](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/launcher.png)

![Desplegable de CPU](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/cpu.png)

**Super+Shift+D** abre **fuzzel**, un lanzador alternativo más compacto, en forma de lista.

## Notificaciones

Las muestra **mako** arriba a la derecha y desaparecen a los 6 segundos; las críticas, con borde rojo, se quedan hasta que hagas clic. En **Ajustes → Notificaciones** está **No molestar**, el botón para cerrarlas todas y las recientes (o `makoctl dismiss -a`).

## Capturas de pantalla

| Tecla | Captura |
|---|---|
| **Impr** | zona a elegir (con vista previa) |
| **Ctrl+Impr** | pantalla entera |
| **Alt+Impr** | ventana activa |
| **Super+Shift+S** | zona a elegir |

Se copian al portapapeles y se guardan en `~/Imágenes/Capturas` (`~/Pictures/Screenshots` si el sistema está en inglés). También están en el botón **Herramientas** (󱁤) de la barra.

![Herramientas](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/tools.png)

## Grabar la pantalla

En **Herramientas** (󱁤): *Grabar zona* o *Grabar pantalla*. También con **Shift+Impr** (zona) y **Ctrl+Shift+Impr** (pantalla). Mientras graba sale un botón rojo con el tiempo en la barra: púlsalo (o repite el atajo) para detener. El vídeo, sin sonido, se guarda en `~/Vídeos/Grabaciones` (`~/Videos/Recordings` en inglés) y llega un aviso con *Ver* y *Abrir carpeta*.

## Portapapeles y selector de color

- **Historial del portapapeles**: en **Herramientas** o con **Super+Ctrl+V**. Clic en un elemento para volver a copiarlo, 󰅖 para borrarlo, *Borrar todo* para vaciarlo. Guarda texto e imágenes (`cliphist`).
- **Selector de color**: *Color* en Herramientas o **Super+Shift+C**. Haz clic en cualquier punto de la pantalla y su código `#rrggbb` queda copiado.

## Terminal

**Super+Enter** o **Ctrl+Alt+T** abren **kitty**. No hace falta para el día a día: instalar, actualizar, liberar espacio, redes, Bluetooth y monitor del sistema están en Ajustes y en la barra. Al abrirse muestra `fetch` con la información del sistema. Comandos útiles que ya están instalados: `btop` (monitor), `z carpeta` (saltar a directorios), `lazygit`, `tldr comando`.

## Editor de texto

El editor predeterminado es **VS Code**: los archivos de texto se abren con él al hacer doble clic, y también lo usan `git commit`, `sudoedit` y cualquier programa que pida un editor (`$EDITOR`). Se ha elegido porque es el más sencillo para empezar: menús, ratón, `Ctrl+S` para guardar y `Ctrl+Z` para deshacer, como en cualquier programa.

**vim** (y **neovim**) también vienen instalados para quien los prefiera. Son más rápidos una vez que te acostumbras, pero tienen modos y atajos propios que al principio confunden. Si te quedas atrapado dentro de vim: pulsa `Esc`, escribe `:q!` y Enter para salir sin guardar (`:wq` guarda y sale). Para aprender lo básico, ejecuta `vimtutor`.

Para que **vim** sea el predeterminado, edita `home/shell.nix`: cambia `"code --wait"` por `"vim"` en las variables `EDITOR`, `VISUAL` y `SUDO_EDITOR`, y `editor = "code.desktop"` por `editor = "vim.desktop"`. Después reconstruye y vuelve a iniciar sesión.

> El `--wait` de `code --wait` hace que el comando espere a que cierres la pestaña. Sin él, `git commit` y `sudoedit` creerían que ya has terminado de editar.

Siguiente: [[Atajos de teclado]] · [[Panel de Ajustes]]
