# ideas/tonnetz-plano/ — proyecto de la app "Plano"

## Qué es

Carpeta de un **proyecto independiente**, hermana de `CIRCULOS/` (QUINT) y de las demás apps de `APPS NUEVAS/`: **Plano**, el Tonnetz de Euler desplegado en el plano infinito, con paneo y zoom. Hoy solo tiene documentación (concepto + plan); el código todavía no arrancó.

| Archivo/carpeta | Qué es |
|---|---|
| `claude_tonnetz2d.md` | Concepto de Plano: qué es, la geometría verificada contra la lámina, las cuatro interacciones, la enarmonía, y cómo se monta sobre el motor exportado (`../../MOTOR_TEORIA/`). |
| `plan_tonnetz2d.md` | El paso a paso: mapa de archivos y diez fases (T2D-0 a T2D-9) con verificación y criterios de éxito. |
| `referencias/` | Material de consulta: el PDF de Cannas & Andreatta (ya copiado); falta la lámina TONNETZ de goodmoodgroup (ver "Pendiente" abajo). |

## Historia — de submodo a proyecto propio, dos revisiones el mismo día

1. **Primera versión**: Plano como submodo del `PanelMode` "Tonnetz" de QUINT — un segundado Toro/Plano dentro del sector "Retícula". Se revisó contra el código real: de las piezas de QUINT que Plano necesita, **ninguna** es de las que gobiernan el Toro (`TonnetzState.ts`, `PanelModeState.ts`, `useTonnetz.ts`, `RingSvg.tsx`/`DiagramCanvas.tsx`), así que forzar un sub-selector ahí era fricción sin beneficio.
2. **Segunda versión**: "app aparte, pero todavía dentro del repo de QUINT" (`src/tonnetz2d/`).
3. **Estado actual (30/08/2026)**: **proyecto totalmente independiente**, sacado del repo de QUINT y subido a `APPS NUEVAS/TONNETZ_PLANO/` — decisión del usuario sobre la arquitectura del conjunto: cada app del portfolio es su propio proyecto, con un portal (`APPS_HOME/`) que las lista. Consecuencia directa: Plano ya no importa código de QUINT — reimplementa el motor de teoría siguiendo `../../MOTOR_TEORIA/` (ver ese `CLAUDE.md` y `claude_tonnetz2d.md`, sección "Cómo se monta").

## Qué expone

Nada de código todavía. Cuando arranque (Fase T2D-0 de `plan_tonnetz2d.md`), va a exponer su propio `package.json` y su propia app — no importa nada de `CIRCULOS/` ni lo importa nadie de ahí.

## Qué no le corresponde

- **No vive dentro del repo de QUINT.** Es un proyecto hermano, no una subcarpeta de `CIRCULOS/src/`.
- **No importa código de QUINT.** El motor de teoría se reimplementa siguiendo `../../MOTOR_TEORIA/motor-teoria-musical.md` — ver `claude_tonnetz2d.md`, "Cómo se monta sobre el motor exportado".
- **No reemplaza al Modo Tonnetz de QUINT (el Toro).** Ese sigue viviendo en `CIRCULOS/`, sin tocarse — el toro y el plano son la misma retícula con dos presentaciones distintas, dos proyectos distintos.
- **No es material de consulta.** Las imágenes/PDFs de referencia van en `referencias/`, dentro de esta misma carpeta (ya no en `newmodes/` de QUINT — se copió lo que hacía falta el 30/08/2026, al independizar el proyecto).

## Pendiente antes de arrancar

La lámina física **TONNETZ** de goodmoodgroup (2020) todavía no está guardada. Sin ella (`referencias/tonnetz_goodmoodgroup.png`), la Fase T2D-0 no se puede verificar y la T2D-1 no se puede cerrar — ver `plan_tonnetz2d.md`, "Antes de escribir la primera línea".

## Documentos relacionados

- `../../MOTOR_TEORIA/` — el motor de teoría que este proyecto reimplementa. Prerrequisito de lectura.
- `../APPS_HOME/` — el portal desde donde se accede a Plano, junto a QUINT y Machete Modal.
- `../CIRCULOS/docs/claude_tonnetz.md` y `../CIRCULOS/docs/plan_tonnetz.md` — el Modo Tonnetz circular (el Toro) de QUINT. Prerrequisito de lectura: ahí ya está verificada la teoría de base (celdas, tríadas como triángulos, P/L/R explícitamente fuera de ese plan) que Plano hereda.
- `../CIRCULOS/CLAUDE.md` — las reglas de trabajo de QUINT, que este proyecto sigue por costumbre aunque ya no viva en ese repo.
