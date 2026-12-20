**Español** · [English](Home-(English))

# Mono Nix 🖤

Escritorio NixOS minimalista en blanco y negro (con toques de azul Nix), declarado entero en un flake. Usa **niri** (compositor Wayland de columnas desplazables) con una interfaz propia hecha en **Quickshell** (barra superior, dock, lanzador de apps y panel de Ajustes).

![Escritorio Mono Nix](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/desktop.png)

*Sesión niri con la interfaz de Quickshell.*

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
- **Salvapantallas**: el logo de NixOS girando en 3D con `fetch` cuando el equipo está inactivo (o a mano con su botón del lanzador, «Salvapantallas» en el menú de apps o `mono-screensaver`); se quita al mover el ratón o tocar una tecla.
- **Pantalla de bloqueo** (niri): swaylock con el tema Mono Nix, 5 minutos después del salvapantallas, al suspender o cerrar la tapa, con **Super+Alt+L** o con el botón «Bloquear» del lanzador.

  ![Salvapantallas](https://raw.githubusercontent.com/dangarthor-sketch/mono-nix/main/screenshots/screensaver.gif)
- **Interfaz en español e inglés**, según el idioma del sistema o lo que elijas.
- **Tema completo**: GRUB, SDDM, apps Qt, kitty, btop, fuzzel y mako con la misma paleta.
- **Todo reproducible**: un `nixos-rebuild` deja el equipo igual en cualquier PC.

## Requisitos

- PC x86_64 con arranque **UEFI**.
- Conexión a internet durante la instalación.
- Unos 20 GB libres como mínimo; 40 GB o más para ir holgado.
