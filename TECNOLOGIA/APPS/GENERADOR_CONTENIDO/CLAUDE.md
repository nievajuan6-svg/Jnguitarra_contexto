# GENERADOR_CONTENIDO/ — panel local de organización y contenido

## Qué es
`panel-guitarra/`: panel que corre **en la PC de Juan** (Next.js + TypeScript, `localhost:3210`). Junta cuatro cosas: tareas de la semana («Hoy»), hoja de ruta de conversión, ideas de contenido sacadas de las notas de alumnos (con evidencia) y referencias (JustinGuitar). El plan original es `plan_generadorcontenido.md` (24/09/2026).

## Dónde vive y qué se publica
| Qué | Dónde |
|---|---|
| App | `panel-guitarra/` (`app/` pantallas: ruta, tablero, notas, ideas, referencias, youtube, ajustes; `lib/store.ts` = único acceso a datos; `components/`) |
| Datos | `panel-guitarra/data/` (`state.json` lo tildado + copia por hora en `data/backups`, `notes.json`, `roadmap.json`, `estructura-youtube.json`) |
| Arrancar / actualizar | `INICIAR.bat` / `ACTUALIZAR.bat` (tras cambiar `notes.json` o `roadmap.json`). Guía de uso: `panel-guitarra/LEEME.txt` |
| Material suelto | `hoja-de-ruta-conversion.html`, `ORDEN YOUTUBE.txt` (árbol de listas de JustinGuitar) |
| Publicación | **No se publica**. A futuro: una implementación del `Store` con Supabase sin tocar las pantallas |

## Qué NO tocar
- `panel-guitarra/data/` tiene los datos reales de Juan: no borrar ni reescribir `state.json` ni `backups/`.
- `notes.json` viene de notas históricas de **alumnos** (datos personales): no copiar a otros proyectos ni al chat.
- No mezclar con el kanban de alumnos ni con JNGUITARRA_V2 (datos y riesgo separados a propósito).

## Cómo probar
`cd panel-guitarra && npm run dev` (puerto 3210) o `INICIAR.bat`.
