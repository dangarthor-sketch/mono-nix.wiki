[English](Keyboard-shortcuts)

# Atajos de teclado (niri)

**Super** es la tecla de Windows. Con **Super+K** tienes en pantalla la chuleta de los atajos principales.

Están definidos en `home/niri.nix`, en el bloque `binds { … }`.

## Programas

| Atajo | Acción |
|---|---|
| **Super** (toque corto) | lanzador de apps |
| **Super+Espacio** · **Super+D** | lanzador de apps |
| **Super+Shift+D** | fuzzel (lanzador en lista) |
| **Super+Enter** · **Ctrl+Alt+T** | terminal (kitty) |
| **Super+E** | archivos (Dolphin) |
| **Super+B** | navegador (Firefox) |
| **Super+K** | mostrar atajos |

> El toque corto de Super funciona gracias a **keyd**. Si la pulsas menos de 250 ms sin otra tecla, envía F13, que abre el lanzador. Si la mantienes, sigue siendo Super normal.

## Ventanas

La ventana activa es **la que tiene el ratón encima** (sin desplazar la vista si solo se ve en parte). Con el teclado, el ratón salta a la ventana que recibe el foco.

| Atajo | Acción |
|---|---|
| **Super+Q** | cerrar ventana |
| **Super+←/→** · **Super+H/L** | foco a la columna de la izquierda/derecha |
| **Super+↑/↓** · **Super+J** | foco arriba/abajo (o al escritorio de arriba/abajo) |
| **Super+Ctrl+←/→** · **Super+Ctrl+H/L** | mover la columna |
| **Super+Ctrl+↑/↓** · **Super+Ctrl+K/J** | mover la ventana arriba/abajo o a otro escritorio |
| **Super+Inicio / Fin** | ir a la primera/última columna |
| **Super+Ctrl+Inicio / Fin** | mover la columna al principio/final |
| **Super+,** · **Super+.** | meter la ventana en la columna de al lado o sacarla |
| **Super+R** | cambiar ancho: ⅓ → ½ → ⅔ → completo |
| **Super+Shift+R** | cambiar alto de la ventana dentro de la columna |
| **Super+−** · **Super++** | ancho −10 % / +10 % |
| **Super+F** | maximizar columna |
| **Super+Shift+F** | pantalla completa |
| **Super+C** | centrar columna |
| **Super+V** | ventana flotante / en mosaico |
| **Super+Shift+V** | alternar el foco entre flotantes y mosaico |
| **Super+T** | columna en pestañas |
| **Super+W** · **Super+O** | vista general |

## Escritorios

| Atajo | Acción |
|---|---|
| **Super+1…5** | ir al escritorio 1…5 |
| **Super+Shift+1…5** | mover la columna al escritorio 1…5 |
| **Super+RePág / AvPág** | escritorio de arriba/abajo |
| **Super+Ctrl+RePág / AvPág** | mover la columna arriba/abajo |
| **Super+Tab** | escritorio anterior |
| **Super+rueda** | cambiar de escritorio |
| **Super+Shift+rueda** | cambiar de columna |

## Capturas, multimedia y sistema

| Atajo | Acción |
|---|---|
| **Impr** / **Ctrl+Impr** / **Alt+Impr** | captura de zona / pantalla / ventana |
| **Super+Shift+S** | captura de zona |
| **Shift+Impr** / **Ctrl+Shift+Impr** | grabar una zona / la pantalla (el mismo atajo otra vez = detener) |
| **Super+Shift+C** | selector de color (copia `#rrggbb`) |
| **Super+Ctrl+V** | Herramientas e historial del portapapeles |
| Teclas de volumen y silencio | volumen (también con la pantalla bloqueada) |
| Reproducir / Siguiente / Anterior | `playerctl` |
| Teclas de brillo | `brightnessctl` |
| **Super+Shift+P** | apagar los monitores |
| **Super+Esc** | dejar pasar los atajos a la app (p. ej. máquinas virtuales) |
| **Super+Alt+L** | bloquear la pantalla (pide tu contraseña) |
| **Super+Shift+E** · **Ctrl+Alt+Supr** | cerrar sesión |

## Cambiar un atajo

Edita el bloque `binds` de `home/niri.nix`, por ejemplo:

```kdl
Mod+B hotkey-overlay-title="Navegador (Firefox)" { spawn "firefox"; }
```

y reconstruye (ver [[Mantenimiento]]). `hotkey-overlay-title` es el texto que aparece en la chuleta de **Super+K**. La lista de acciones está en la [wiki de niri](https://github.com/YaLTeR/niri/wiki/Configuration:-Key-Bindings).
