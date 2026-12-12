---
estado: propuesta para que Juan decida · NADA se movió todavía
actualizado: 2026-11-28
---
# Respaldo y disco externo: qué se archiva, qué se respalda y qué se queda

## ESTADO AL 2026-11-28 (noche) — leer esto primero en la próxima sesión
- **Backup hecho:** Juan copió la carpeta entera a `D:\ESCUELA DE GUITARRA` (quedó colgada al 80 %). Claude completó con `robocopy /E /XO` (log `D:\OLLAMA\logs\completar-copia.log`, 41.241 archivos / 3,9 GB copiados, 0 errores de archivo). Verificado por **cantidad y tamaño** en TRABAJO, _ARCHIVO, TECNOLOGIA, MARKETING, MOTOR (idénticos). **NO se verificó por hash** todavía.
- **Disco D:** 114 GB libres; contiene `ESCUELA DE GUITARRA`, `OLLAMA` (Ollama portátil + modelos, NO tocar), y carpetas viejas `JUAN`, `PRODU`, `PC ACER`, `PC LU`. No hay choque de letra.
- **HECHO 2026-11-28 23:14 (OK de Juan: cursos ya en Bunny, PNG borrables, copia del repo en GitHub):** grupos A, C y E borrados de la PC (A solo tras comparar ruta+tamaño con D, todo idéntico). C: libre pasó de 50,2 a 71,8 GB (+21,6). Log: `D:\OLLAMA\logs\liberar-espacio.log`; lista en `MARKETING/EDITOR_IA/LEEME_DONDE_ESTA.md`. **Quedó a propósito:** `MARKETING/REMOTION_STUDIO/node_modules` (trae el Chrome headless que usa Claude para probar el visor; regenerable con `npm install`). Falta: hash de lo sensible (ADMIN, MI_LIBRO, SOPORTE) y rutina de backup semanal. Lo de abajo es el plan original.
- ~~Nada se borró de la PC.~~
- **Cuando Juan diga «continuamos con el disco»:** (1) re-sincronizar con `robocopy "<origen>" "D:\ESCUELA DE GUITARRA" /E /XO` por si cambió algo; (2) verificar con hash (Get-FileHash) ADMIN, TRABAJO/MI_LIBRO, SOPORTE, y una muestra de EXPORT y CRUDOS; (3) preguntar las 4 decisiones; (4) recién entonces mover/borrar grupo por grupo, con OK explícito en cada uno, dejando `LEEME_DONDE_ESTA.md` en lo archivado.
- **Medidas actuales en la PC (subcarpetas > 300 MB):** MARKETING/EDITOR_IA 25,3 GB · MOTOR/herramientas 1,6 · TECNOLOGIA/JNGUITARRA_V2 1,4 · TRABAJO/CANCIONEROS 1,3 · TRABAJO/LIBROS 1,1 · SOPORTE/cohortes 0,9 · MARKETING/REMOTION_STUDIO 0,8 · MARKETING/DAVINCI 0,6 · TECNOLOGIA/APPS 0,5 · MOTOR/.venv 0,3. C: tenía 48,5 GB libres (188 GB usados).
- La lista A–E de abajo sigue vigente (A ≈17 GB, C ≈4 GB, E ≈1,6 GB → unos 22 GB liberados). Los videos solo se pasan al disco **como archivo** (quedan en D); el backup de lo que queda en la PC se repite cada tanto.

**Pedido de Juan (2026-11-28):** pasar los videos pesados y lo que se pueda al disco externo para liberar la PC; el disco es **lento y económico**, así que no se trabaja directo ahí: se organiza, se hace **backup de todo** y en la PC quedan las cosas de trabajo diario.
**Lo que ya había escrito:** no había un plan en los pendientes. Solo la intención en `PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` («lo pesado y terminado → Drive/disco externo») y el respaldo del libro en `PLAN_ORDEN_Y_FLUJO_2026-11-16.md`. Este es el plan.

## El hecho que más importa
**Casi todo lo pesado está fuera de git** (`EXPORT`, `CRUDOS`, `DAVINCI`, `LIBROS`, `CANCIONEROS`, `SOPORTE`): hoy **solo existe en esta PC, sin ninguna copia**. Si el disco de la PC falla, se pierde. Por eso el **backup va primero**, antes de liberar nada.

## Medidas (PC: C: 237 GB, 39 GB libres)
`MARKETING` 27 GB · `TRABAJO` 2,5 GB · `MOTOR` 2,1 GB · `TECNOLOGIA` 1,9 GB · `SOPORTE` 0,9 GB. **El 86 % es video** (`MARKETING/EDITOR_IA`: `EXPORT` 15,8 GB + `CRUDOS` 6,7 GB).

## A. Archivar en el disco externo (terminado o publicado) — unos 17 GB
| Qué | GB | Fecha | Nota |
|---|---|---|---|
| `EXPORT/LARGOS/Armonia Aplicada` | 7,5 | 08/11 | curso exportado. **Juan confirma que ya está en Bunny** |
| `EXPORT/LARGOS/CURSO GRATIS RASGUEO DE CHACARERA` | 2,0 | 02/11 | idem |
| `EXPORT/DAVINCI/VENTA LIBRO COMPLETO` | 1,4 | 19/11 | proyecto de venta del libro (terminado según la memoria) |
| `EXPORT/DAVINCI/marco-04-reels`, `miguel-escobedo-04-reels`, `curso-rasgueo-*`, `capas-mastil` | 1,6 | 02-05/11 | líneas de tiempo viejas |
| `EXPORT/HISTORIAS VENTA LIBRO` | 0,7 | 19/11 | historias exportadas |
| `EXPORT/instagramefectiv` | 0,3 | 16/11 | |
| `EXPORT/REELS/SUBIDOS` + reels viejos de noviembre (06, 07, Marco 03, Miguel Escobedo…) | ~0,5 | 03-05/11 | ya subidos |
| `CRUDOS`: `VIDEO VENTA LIBRO.mp4` (1,0), `Walter Rios 04` (0,5), `EGC 08` (1,3) | ~2,8 | 18-21/11 | originales de proyectos cerrados; **solo después de verificar la copia** |
Al mover cada uno se deja en su lugar un archivo `LEEME_DONDE_ESTA.md` con la ruta nueva, para no perderlo.

## B. Se queda en la PC (trabajo diario) y se respalda con copia
`EXPORT/LARGOS/VIVO 3` y `VIVO 4` (1,3 GB, 24-26/11) · reels recientes sin subir (`Reel 1`, `Reel 3`, `Reel 1 02`, ~0,7 GB) · `CRUDOS` de la última semana: `REEL_01_introducciones`, `REELS 01-07`, `Walter Rios 01`, `Luis Guardiola 02`, `VIVO 04` (~4,3 GB) · `DAVINCI` proyectos, LUT y respaldos de proyecto · `edicion/_datos` (13 mp4, 0,5 GB, en uso).
Cuando un reel o vivo se publica, **pasa de B a A**.

## C. Se puede borrar o regenerar (no hace falta respaldar) — unos 4 GB
| Qué | GB | Cómo vuelve |
|---|---|---|
| `TECNOLOGIA/JNGUITARRA_V2/.next` | 0,8 | `next build` |
| `MARKETING/REMOTION_STUDIO/node_modules`, `TECNOLOGIA/JNGUITARRA_V2/node_modules` | 1,0 | `npm install` |
| `MARKETING/DAVINCI/CacheClip` (y `CRUDOS/CacheClip`) | 0,7 | DaVinci lo regenera; **solo con DaVinci cerrado** y con OK de Juan (hoy dice «no tocar») |
| `MARKETING/EDITOR_IA/video/componentes` | 1,7 | 38.343 PNG del 06/11. **Confirmar con Juan:** hoy la regla es «sin PNG hasta exportar», así que parecen restos |

## D. Se respalda pero NO se mueve
- `TRABAJO/LIBROS` (1,1 GB) y `TRABAJO/CANCIONEROS` (1,3 GB): PDFs de las fuentes del motor; **las herramientas los leen de ahí** y no están en git. Copia sí, mover no.
- `SOPORTE/cohortes` (0,9 GB): **datos de alumnos, sensible**. Copia a un lugar privado; nunca a un servicio en la nube sin que Juan lo decida.
- `TRABAJO/MI_LIBRO`: el libro que se vende, con copia por versión (ya lo decía el plan del 16/11).
- `ADMIN/`: no se toca. `.git`: no se mueve.
- `MOTOR/.venv` (0,3 GB): regenerable pero engorroso; se deja.

## E. Archivable sin pérdida
`MOTOR/herramientas/github` (1,6 GB): copia del curso MIT 21M.383, material de consulta que se vuelve a bajar; ignorada por git.

## Cuánto se libera
A (≈17 GB) + C (≈4 GB) + E (≈1,6 GB) ≈ **22 GB**: C: pasaría de 39 GB libres a unos **61 GB**.

## Pasos (con el OK de Juan en cada uno)
1. **Conectar el disco** y confirmar capacidad y letra (los 164 GB libres de `D:` ¿son ese disco o es interno?).
2. **Backup completo** de lo que no está en git (A + B + D) con `robocopy` y **verificación** (cantidad y tamaño de archivos, y control por suma de verificación en lo importante).
3. Recién entonces, **mover A** y dejar `LEEME_DONDE_ESTA.md`.
4. Limpiar **C** con OK explícito.
5. Rutina: al publicar, pasar de B a A; repetir el backup de B y D cada tanto (idea: una vez por semana, un `.bat`).

## Decisiones que necesita de Juan
1. ¿El **curso de Armonía Aplicada** y el **curso gratis** ya están en Bunny? (si sí, se archivan sin miedo).
2. ¿Qué disco es? (letra y capacidad).
3. ¿Los PNG de `video/componentes` se pueden borrar?
4. ¿Una copia del backup también en la nube, o solo disco?
