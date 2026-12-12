---
tipo: ficha-de-area
area: marketing
estado: vigente
actualizado: 2026-11-08
---
# MARKETING/CONTENIDO/ — del video grabado al paquete de contenido (v0, 2026-11-08)

**Qué es:** el lugar donde, por cada material nuevo (vivo, clase 1 a 1, módulo de curso…), queda **un paquete**: qué se decidió hacer con él, por qué, qué se armó y cómo le fue. Lo arma `/contenido` (`../../.claude/commands/contenido.md`) y lo cierra `/aprender` (`../../.claude/commands/aprender.md`). Puerta de entrada de todo el sistema: [CEREBRO](../../TRABAJO/APRENDER/COMO_APRENDE.md).

## Qué hay
| Archivo / carpeta | Qué es |
|---|---|
| `../../TRABAJO/APRENDER/FORMATOS.md` | Catálogo de lo que se puede sacar de un video: para qué sirve cada formato, cuándo conviene y **si hoy está construido o pendiente** |
| `../../TRABAJO/APRENDER/CRITERIOS.md` | Cómo elegir qué hacer con un material, cómo se cita la prueba y cómo se afina con el tiempo (señales aprendidas) |
| `_plantilla_paquete.md` | La ficha `PLAN.md` de cada paquete (copiar y completar) |
| `<video-slug>/PLAN.md` | **Un paquete por material.** Creado al aprobar la tabla: contexto leído, piezas aprobadas, entregables y resultados. Junto a él, los textos aprobados (`.md`) |

Los **videos editables** (reels, YouTube, comunidad) **no viven acá**: son proyectos del Editor IA en `../EDITOR_IA/CRUDOS/<carpeta>/proyecto.json` y el paquete los enlaza.

## Flujo (resumen)
1. `/contenido <video>`: Claude lee ficha + métricas + voz + cursos + motor y propone en **una tabla** (con el porqué de cada pieza).
2. Juan ajusta y aprueba → Claude arma el paquete (JSON editable, textos para aprobar) y registra las piezas en su campaña.
3. Juan edita en el Editor IA, exporta y pasa por DaVinci; **publica él** (con link de pieza).
4. `/aprender <CSV>`: resultados → fichas de campaña → tarjetas en `TRABAJO/APRENDER/APRENDIZAJES.md` → mejores propuestas la próxima vez.

## Reglas de esta área
- Nada se publica sin el OK de Juan, cada vez. Textos para publicar, en tabla y con su OK.
- **Ningún PNG hasta que Juan exporta**; subtítulos solo en ST1 (ver `../EDITOR_IA/docs/FLUJO_VIDEO_NUEVO.md`).
- Nunca datos de alumnos. Código de pieza único: `<campaña>-<formato>-<NN>`.
- No agregar piezas ni formatos que Juan no aprobó. Lo pendiente de construir se entrega como texto y se anota en `../../DIRECCION/PLAN_CEREBRO_DE_CONTENIDO.md`.
- Crear la carpeta del paquete al aprobar, no antes. Sin espacios en los nombres nuevos (`armonia-m2`, `vivo-3`).

## Qué NO tocar
`../EDITOR_IA/CRUDOS/` (solo lectura) · `../../ADMIN/` · `.env*`.

## Cómo probar
Con un material real: `/contenido <video>` debe terminar en una **tabla única** con porqué y confianza por pieza, sin generar nada antes del OK. Revisar que cite lo que **no** pudo usar y que no aparezca ningún PNG. Primera prueba pendiente (ver `ESTADO.md`).

## Proyectos y dónde retomarlos
Estado y próximo paso: `ESTADO.md`. Historia: `BITACORA.md`. Lo que falta construir: [PLAN_CEREBRO_DE_CONTENIDO](../../DIRECCION/PLAN_CEREBRO_DE_CONTENIDO.md). Tablero de la empresa: [PROYECTOS](../../memory.md).

## Herramientas
Los comandos `/contenido` y `/aprender`; los scripts de `../EDITOR_IA/video/herramientas/` (`generar_proyecto.py`) y de `../../METRICAS/scripts/` (`meta_importar_csv.py`). Registro: `../../HERRAMIENTAS.md`.

Siguiente ficha: `../EDITOR_IA/CLAUDE.md` (cómo se arma el video) · `../../METRICAS/CLAUDE.md` (cómo se mide).
