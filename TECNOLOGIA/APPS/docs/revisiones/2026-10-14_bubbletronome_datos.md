# Informe de revisión: datos y privacidad — bubbletronome (`BUBBLETRONOME/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web, con sesión) · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-datos-y-privacidad) + validación de Juan

## Resumen
**La app no guarda ni envía ningún dato**: sin `localStorage`, sin red, sin cuentas, sin pagos, sin audio de terceros (los sonidos se sintetizan en el navegador). Está versionada, sin cambios pendientes, y el único material de terceros (una captura de referencia) **no debe publicarse**. Hallazgos: **0 críticos/altos/medios**, **2 bajos** (falta su `ESTADO.md`; la captura de referencia sin procedencia anotada). **¿Se supera la puerta? Sí.**

## Inventario de datos
| Dato | Dónde | Personal | Regenerable | Evidencia |
|---|---|---|---|---|
| Nada se persiste: tempo, compases, volúmenes y posiciones viven solo en memoria y se pierden al cerrar | — | No | — | Cero usos de `localStorage`/`sessionStorage`/`indexedDB`/`fetch`/`XMLHttpRequest`/`WebSocket` en los 8 `.js` (búsqueda; el único parámetro de la URL es `?calidad`, `rendimiento.js`). |
| Audio: lo que se oye lo genera el propio navegador (Web Audio), sin archivos de sonido de terceros ni micrófono | memoria | No | Sí | `sonidos.js` (recetas de síntesis); `index.html` no referencia ningún `.mp3/.wav`. |
| Pagos / Supabase / cuentas | — | — | — | ➖ No aplica: la app no habla con ningún servidor. |

## Hallazgos
| # | Severidad | Área | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|
| 1 | Bajo | Documentación | No tiene `ESTADO.md`, y el catálogo y `ideas/CLAUDE.md` todavía dicen «solo una imagen de referencia» (el código completo está desde `f9a6158`). Sin ficha de estado no hay perfil declarado ni etapa. | `ls BUBBLETRONOME/ESTADO.md` → no existe; `ideas/CLAUDE.md` fila `metronomo-circular` | Al sacarla de `ideas/`: crear `ESTADO.md` (perfil **pública**, etapa Beta), y corregir las dos fichas desfasadas. |
| 2 | Bajo | Contenido de terceros | `metronomo_refe.webp` (2026-08-21, 47 KB) es la «referencia visual de controles (app móvil)»: una captura de **otra app**, sin autor ni fuente anotados. Es material de trabajo, no parte del producto. | `CLAUDE.md` de la app, tabla de archivos; `git ls-files` la incluye | No publicarla (el `app.json` solo lista los archivos de la app) y anotar su origen o dejarla fuera del repo. |

## Checklist (§5.3)
| Punto | Resultado | Evidencia |
|---|---|---|
| Esquema con migraciones versionadas en Git | ➖ | Sin base de datos. |
| Backups y restauración probada | ✅ | Está en `APPS_BACKUP` (privado, rama `main`); último commit `f9a6158` (2026-10-13), sin cambios pendientes (`git status` vacío). Restauración probada: ❔ (clonar y abrir). |
| Se sabe qué datos personales se guardan | ✅ | Ninguno (inventario). |
| Lo que no se puede regenerar se versiona | ✅ | Todo el código está en Git; no hay trabajo del usuario que guardar. |
| Pagos delegados | ➖ | Sin pagos. |
| Contenido de terceros: autor y fuente | ⚠️ | Hallazgo 2. Sin repertorio ni obras: ➖ la parte de «temas y acordes». |
| Formatos de datos con versión | ➖ | No define formatos. |

## Lo que no se pudo verificar
- **Si esta app aparece en el aviso de privacidad de la web:** no hace falta mencionarla (no recoge datos), pero conviene confirmar que `/legal/privacidad` no promete algo que contradiga (lo escribe Juan).
- **Restauración desde `APPS_BACKUP`:** no se probó clonar el repo en otra carpeta.

## Decisión
**Se aprueba la puerta de datos y privacidad.** Pendientes menores: la ficha `ESTADO.md` (hallazgo 1) y anotar el origen de la captura de referencia o dejarla fuera (hallazgo 2).
