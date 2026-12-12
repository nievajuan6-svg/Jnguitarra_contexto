---
name: bitacora
description: Genera la entrada de docs/bitacora.md para el cambio de la rama actual, con el formato exacto de la casa. Usar antes de abrir un PR, o cuando el usuario pida "agregá la entrada a la bitácora" / "dejá esto anotado".
---

# /bitacora

Genera (o actualiza) la entrada de `docs/bitacora.md` correspondiente al trabajo hecho
en la sesión actual.

## Pasos

1. Mirá el diff de la rama actual contra `main` (`git diff main...HEAD`, o
   `git status`/`git diff` si todavía no hay commits) para saber qué cambió de verdad —
   no confíes solo en lo que se conversó, el diff es la fuente de verdad.
2. Leé las primeras ~30 líneas de `docs/bitacora.md` para el formato exacto: viñetas
   cortas, negrita en lo importante, referencias a archivos entre backticks, el
   porqué solo cuando no es obvio.
3. Escribí la entrada:
   - Encabezado `## DD/MM/AAAA — resumen de una línea` (fecha de hoy, la más nueva
     arriba de todo — nunca al final del archivo).
   - Un párrafo o lista corta: qué cambió, en qué archivos, y por qué si no es obvio
     mirando el diff.
   - Si el cambio resuelve un bug real, decilo explícito (qué estaba mal, por qué
     pasaba) — no solo "se corrigió X".
4. Insertala **arriba de todo**, justo después de la línea `---` que sigue a la
   introducción del archivo (nunca reemplaces entradas viejas).
5. No repitas el detalle largo de una decisión ya explicada en un comentario de código
   o en `docs/archivo/plan.md` — linkealo en vez de copiarlo.

## Qué NO hacer

- No inventes fechas: usá la fecha real de hoy.
- No mezcles dos cambios sin relación en una sola entrada — una entrada por tema.
- No toques entradas anteriores salvo que el usuario pida corregir una específica.
