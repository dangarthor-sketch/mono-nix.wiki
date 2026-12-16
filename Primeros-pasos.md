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
[] [● ● ○ ○] Título de la ventana     [󰸉] sáb 12 dic 22:45     [CPU RAM disco] [Wi-Fi] [BT] [Vol] [Bat]
```

| Elemento | Clic izquierdo | Otros |
|---|---|---|
|  (logo de Nix) | abre o cierra el lanzador | |
| Puntos | ir a ese escritorio | el punto alargado es el actual; los grises tienen ventanas |
| 󰸉 (junto al reloj) | **fondos de pantalla**: fotos y fondos animados (vídeo/GIF) | ver [[Panel de Ajustes|Panel-de-Ajustes]] |
| CPU · RAM · disco | cada uno abre su desplegable: gráfica de los últimos 2 min, núcleos y temperatura, memoria y swap, discos y actividad, y lo que más gasta | se pueden ocultar en Ajustes → Barra y reloj |
| 󰂛 | aparece con **No molestar** activado; clic para quitarlo | |
| Wi-Fi | menú de redes: conectar, contraseña, activar/desactivar | «Más ajustes de red» abre `nmtui` |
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
- **Derecha**: Ajustes.
- Flota sobre el borde inferior, translúcido y esmerilado (niri difumina lo que hay detrás), sin líneas.
- **Se esconde solo** cuando el escritorio tiene ventanas. Para sacarlo, lleva el ratón al borde inferior de la pantalla.

Para cambiar las apps fijadas, mira [[Personalización]].

## El lanzador

Se abre con un **toque corto de Super**, **Super+Espacio**, **Super+D** o el botón del dock o de la barra.

- **Escribe** para buscar en nombre, descripción y palabras clave. **Intro** abre el primer resultado.
- **Flechas** para moverte y **Tab / Shift+Tab** para cambiar de categoría.
- **Esc** borra la búsqueda; si ya está vacía, cierra el lanzador.
- **Calculadora**: escribe una cuenta (`2+2*3`, `2^10`, `(1,5+2)*4`) y sale el resultado; **Intro** lo copia. O pulsa el **botón de calculadora** del pie (junto a Ajustes) para un teclado en pantalla: **Intro** da el resultado, **Esc** sale.
- En **Favoritos**, debajo, salen las **apps recientes** que abriste desde aquí.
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

Se copian al portapapeles y se guardan en `~/Imágenes/Capturas` (`~/Pictures/Screenshots` si el sistema está en inglés).

## Terminal

**Super+Enter** o **Ctrl+Alt+T** abren **kitty**. Al abrirse muestra `fetch` con la información del sistema. Comandos útiles que ya están instalados: `btop` (monitor), `z carpeta` (saltar a directorios), `lazygit`, `tldr comando`.

Siguiente: [[Atajos de teclado]] · [[Panel de Ajustes]]
