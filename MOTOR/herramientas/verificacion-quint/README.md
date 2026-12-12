# verificacion-quint — la pantalla «Verificación» de QUINT

Exportada el 29/09/2026 desde `CIRCULOS/src/debug/` (pedido de Juan: esa tabla de verificación de teoría
musical solo tiene que vivir en la app del motor teórico, no en QUINT). En QUINT ya no existe: se sacó el
conmutador «Verificación» de la barra superior, la pantalla y esta carpeta.

## Qué hay

14 tablas para comprobar la teoría contra las referencias (`CIRCULOS/REFES/`) y contra la tabla de armonía:
intervalos, escalas, catálogo de escalas, etiquetas de acorde/modo, números arábigos, rueda de tonalidades,
anillos de intervalos, estrella, dominantes secundarios/sustitutos, armonía negativa y Tonnetz.
`DebugScreen.tsx` las junta; `CLAUDE.md` explica qué mirar en cada una (es el de la carpeta original).

## De qué dependen (importante)

Son componentes React que **leen el código de QUINT**, no datos sueltos:

- `../music/**` (notas, intervalos, escalas, catálogo, acordes, armonía, generador del anillo)
- `../diagram/layers/**` (`star`, `shells`, `tonnetzTriads`, `tonnetzWindow`)
- `../components/NotationToggle` (copia en `_NotationToggle.tsx`)
- React + Tailwind (clases como `text-muted`, `bg-ink-2`)

Las rutas relativas están tal como estaban en QUINT. Para usarlas en la app del motor hay que:
(a) apuntar esos imports a `CIRCULOS/src/music` y `CIRCULOS/src/diagram` (o a una copia), y (b) tener el tema
de Tailwind de QUINT. Como `MOTOR_TEORIA` dice de sí mismo «sin lógica ni build», estos archivos son código
de otra app guardado acá para no perderlo; no forman parte del motor documentado.
