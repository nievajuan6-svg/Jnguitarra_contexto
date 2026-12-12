---
tipo: guia
---
# Biblioteca de Juan — empezá acá

Esta carpeta es una **bóveda de Obsidian**: tu teoría y tu forma de enseñar, una ficha por cosa y todas conectadas. Las mismas fichas las leen Claude, las herramientas (MCP) y, a futuro, Mini-Juan.

## Cómo abrirla (una sola vez)
1. Abrí Obsidian → **«Abrir carpeta como bóveda»** → elegí `ESCUELA DE GUITARRA\MOTOR\biblioteca`.
2. Si pregunta por los plugins: **Configuración → Plugins principales → activá «Plantillas»**. La carpeta de plantillas ya está configurada (`plantillas`).

## Lo mínimo para usarla
| Quiero… | Cómo |
|---|---|
| Enlazar una ficha con otra | Escribí `[[` y el nombre: `[[Tríada mayor]]`. Si no existe, se crea al tocarla |
| Ver todas las relaciones | Botón del **grafo** (barra de la izquierda) o `Ctrl+G` |
| Crear una ficha con su forma | Ficha nueva → `Ctrl+P` → «Plantillas: insertar» → elegí el tipo (concepto, canción, clase, duda, nota o acorde) |
| Filtrar (nivel, canción, categoría) | Las **propiedades** de arriba de cada ficha; buscá con `Ctrl+Shift+F` |
| Armar un curso a mano | **Canvas** (ficha nueva → «Nuevo canvas»): arrastrás fichas y las unís con flechas |

## Las carpetas
- `conceptos/` — tríada, inversiones, dominante, Drop 2, notas guía…
- `canciones/` — Jangadero, Alfonsina, Piedra y camino…: qué conceptos usan, tonalidad, en qué clase aparecen.
- `clases/` — cada clase de tus cursos: qué enseña, minuto a minuto, qué pregunta deja abierta.
- `metodo/` — tu método: P.A.T., M.M.M., «tocar antes de explicar», capas.
- `dudas/` — lo que preguntan los alumnos (**sin nombres**).
- `notas-y-acordes/` — las genera el motor teórico (exactas); no se escriben a mano.
- `plantillas/` — la forma de cada tipo de ficha.

## Reglas
- Cada ficha dice de **dónde sale** (`fuentes`): libro y página, clase y minuto, CANON.
- La teoría que se calcula (notas, intervalos, grados) sale del motor (`../data/`), nunca de memoria.
- El CANON viejo (`../canon/`, junio 2026) ya no manda y se rehace; si algo choca con él, se marca para que Juan decida.
- Una ficha nueva propuesta por Claude queda en `estado: borrador` hasta que Juan la aprueba (`estado: aprobada`).

Estado (2026-11-10): **64 fichas esqueleto en `estado: borrador`** en `conceptos/`, ordenadas en dos árboles (**Folclore**, orientado a LEMPA, y **Jazz**, orientado a Berklee) y cuatro pilares que se estudian a la vez: Teoría, Audiopercepción, Técnica y Ensamble (incluye repertorio); Tecnología queda reservada y Filosofía (tu forma de enseñar) atraviesa todo. Los pilares no son pasos ni van en orden: cada ficha dice en qué «se apoya» (`requiere`), así se arman cursos con criterio. Los géneros (chacarera, zamba…) son estilos y viven en Ensamble › Repertorio. Mapa: `INDICE.md` (se genera solo); para verlas y **editarlas con guardado automático**: `../ABRIR_VISOR_ARBOLES.bat` (`../herramientas/visor-arboles/CLAUDE.md`). El `dominio` de cada ficha (si la enseñás o la estás aprendiendo) lo confirmás vos.
