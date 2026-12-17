**Español** · [English](Home-(English))

# Mono Nix 🖤

Escritorio NixOS minimalista en blanco y negro (con toques de azul Nix), declarado entero en un flake. Trae dos sesiones: **niri** (compositor Wayland de columnas desplazables) con una interfaz propia hecha en **Quickshell** (barra superior, dock, lanzador de apps y panel de Ajustes), y **KDE Plasma 6**, el escritorio clásico, que además sirve de respaldo si niri se rompe.

**¿niri o KDE?** Las dos sesiones vienen instaladas y se eligen en SDDM. **KDE Plasma** está pensado para el **PC de sobremesa** (pantalla grande, ratón, escritorio clásico) y **niri** para el **portátil** (ventanas en columnas, todo con el teclado, más ligero). Es solo una recomendación: usa la que te dé la gana, en el equipo que quieras. Además, Plasma hace de **sesión de respaldo**: si al tocar la configuración de niri o Quickshell algo se rompe (pasa a menudo al copiar dotfiles), entra con Plasma desde SDDM y arréglalo desde ahí.

![Escritorio Mono Nix](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/desktop.png)

*Sesión niri con la interfaz de Quickshell.*

![Escritorio KDE Plasma](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/kde.png)

*Sesión KDE Plasma 6 con el mismo tema: barra de tareas flotante abajo con apps, CPU, RAM y % de disco, wifi, brillo y reloj; los escritorios, arriba en un panel que se oculta solo.*

## Por dónde empezar

| Quiero… | Página |
|---|---|
| Instalarlo | [[Instalación]] |
| Aprender a usar el escritorio (niri, barra, dock, lanzador) | [[Primeros pasos]] |
| Ver todos los atajos | [[Atajos de teclado]] |
| Cambiar wifi, sonido, pantalla, fondo, ratón… sin tocar código | [[Panel de Ajustes]] |
| Cambiar apps del dock, colores, programas, idioma… | [[Personalización]] |
| Entender cómo está organizado el repo | [[Estructura del repo]] |
| Actualizar, volver atrás o liberar espacio | [[Mantenimiento]] |
| Arreglar algo que no va | [[Solución de problemas]] |

## Qué trae

- **niri**: las ventanas se colocan en columnas que se desplazan en horizontal; los escritorios van en vertical. Sin solapes, sin tener que ordenar nada.
- **Barra**: escritorios, ventana activa, botón de **fondos** (también animados), reloj, **Herramientas** (capturas, grabar la pantalla, selector de color e historial del portapapeles), CPU, RAM y disco (con gráficas y procesos), wifi, Bluetooth, volumen y batería, con menús desplegables.
- **Dock**: lanzador a la izquierda, apps fijadas y abiertas en medio y Ajustes a la derecha. Se esconde solo cuando hay ventanas. **Clic derecho** en una app: nueva ventana, fijar, abrir al iniciar sesión, mover a otro escritorio, cerrar… Las fijadas se **ordenan arrastrándolas**.
- **Lanzador**: búsqueda, favoritos, apps recientes, categorías y calculadora, y botones de salvapantallas, cerrar sesión, suspender, reiniciar y apagar.
- **Panel de Ajustes**: wifi, Bluetooth, sonido, pantalla (escala, resolución, giro) y luz nocturna, fondo, **color de acento** y tamaños, ventanas, **dock e inicio**, ratón y teclado, notificaciones, barra y reloj, energía, programas instalados (instalar con Discover, ver tamaño y quitar), almacenamiento, actualizaciones e idioma. Los cambios se aplican al momento y se validan con `niri validate` antes de guardarse.
- **Sin terminal**: actualizar el sistema, aplicar cambios y liberar espacio se hacen desde Ajustes, con la ventana de contraseña y el progreso a la vista.
- **Salvapantallas** (niri y KDE): el logo de NixOS girando en 3D con `fetch` cuando el equipo está inactivo (en KDE a los 5 min, antes del bloqueo) (o a mano con su botón del lanzador, «Salvapantallas» en el menú de apps o `mono-screensaver`); se quita al mover el ratón o tocar una tecla.
- **Pantalla de bloqueo** (niri): swaylock con el tema Mono Nix, 5 minutos después del salvapantallas, al suspender o cerrar la tapa, con **Super+Alt+L** o con el botón «Bloquear» del lanzador.

  ![Salvapantallas](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/screensaver.gif)
- **Interfaz en español e inglés**, según el idioma del sistema o lo que elijas.
- **Tema completo**: GRUB, SDDM, Plasma, kitty, Konsole, btop, fuzzel y mako con la misma paleta.
- **Todo reproducible**: un `nixos-rebuild` deja el equipo igual en cualquier PC.

## Requisitos

- PC x86_64 con arranque **UEFI**.
- Conexión a internet durante la instalación.
- Unos 20 GB libres como mínimo; 40 GB o más para ir holgado.
