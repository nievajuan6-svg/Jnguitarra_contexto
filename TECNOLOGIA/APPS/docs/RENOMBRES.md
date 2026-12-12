# Renombres y movimientos (antes → ahora)

Para traducir cualquier referencia vieja que aparezca en documentos históricos. Los documentos de `cerrados/`, `insumos-notebooklm/` e `importados/` **no se tocaron** y pueden nombrar las rutas viejas.
El orden empezó el 13/10/2026 con la marca de Git `antes-del-orden`. **No se renombró ninguna app** (QUINT, MACHETE_MODAL, BOMBO, DIAGRAMAS_MASTIL, HOJAS_ARREGLOS), ni `_comun/`, ni `MOTOR_TEORIA/`, ni `GENERADOR_CONTENIDO/`.

## Etapa 2 — ideas y documentos de la raíz (13/10/2026)
| Antes | Ahora |
|---|---|
| `_ideas/AFINADOR_RACK/` | `ideas/afinador-rack/` |
| `_ideas/AVATAR PROFE/` | `ideas/avatar-profe/` |
| `_ideas/ESQUEMAS WEB 2/` | `ideas/esquemas-web-2/` |
| `_ideas/MUSINOTICIAS/` | `ideas/musinoticias/` |
| `_ideas/VIDEO IA/` | `ideas/video-ia/` |
| `_ideas/comunidad-prototipo/` | `ideas/comunidad-prototipo/` |
| `_ideas/CLAUDE.md` | `ideas/CLAUDE.md` |
| `TESTS/` | `ideas/tests-sueltos/` |
| `TONNETZ PLANO/` | `ideas/tonnetz-plano/` |
| `METRONOMO CIRCULAR/` | `ideas/metronomo-circular/` |
| `PROXIMOS_PASOS.md` | `docs/PROXIMOS_PASOS.md` |
| `paleta_colores_jnguitarra.md` | `docs/diseno/paleta_colores_jnguitarra.md` |
| `docs/plan_profesionalismo.md` (duplicado) | se eliminó; queda `plan_profesionalismo.md` en la raíz |

## Etapa 5 — dos prototipos pasan a apps (14/10/2026)
Para publicarlos en la web (ver `docs/planes/publicacion-en-la-web.md`). Los nombres de la tabla de arriba (`ideas/afinador-rack/`, `ideas/metronomo-circular/`) son los de la Etapa 2; ahora:
| Antes | Ahora |
|---|---|
| `ideas/metronomo-circular/` (bubbletronome) | `BUBBLETRONOME/` |
| `ideas/afinador-rack/` (bubbletuner) | `BUBBLETUNER/` |

## Etapa 3 — datos de MOTOR_TEORIA (13/10/2026)
| Antes | Ahora |
|---|---|
| `MOTOR_TEORIA/repertorio/` | `MOTOR_TEORIA/datos/repertorio/` |
| `MOTOR_TEORIA/importados/` | `MOTOR_TEORIA/datos/importados/` |
| `MOTOR_TEORIA/insumos-notebooklm/` | `MOTOR_TEORIA/datos/insumos-notebooklm/` |
| `MOTOR_TEORIA/librosimport/` (PDF, fuera de Git) | `TRABAJO/LIBROS/` |
| `MOTOR_TEORIA/indice_pdfs.json` y `.py` | `MOTOR_TEORIA/datos/indice-pdfs/` |

## Etapa 4 — herramientas y planes de MOTOR_TEORIA (13/10/2026)
| Antes | Ahora |
|---|---|
| `MOTOR_TEORIA/extractor/` | `MOTOR_TEORIA/herramientas/importador-ocr/` |
| `MOTOR_TEORIA/extractor_claude/` | `MOTOR_TEORIA/herramientas/lector-partituras/` (con `editor/` = revisor, `exportar.mjs`, `nucleo/`) |
| `MOTOR_TEORIA/herramientas/json-a-svg/` | `MOTOR_TEORIA/herramientas/lector-partituras/nucleo/` |
| `MOTOR_TEORIA/plan_proximospasos.md` | `MOTOR_TEORIA/docs/planes/plan_proximospasos.md` |
| `MOTOR_TEORIA/plan_extractorclaude.md` | `MOTOR_TEORIA/docs/planes/plan_extractorclaude.md` |
| `MOTOR_TEORIA/plan_extractor.md` (motor propio) | `MOTOR_TEORIA/docs/planes/plan_extractor_motor_propio.md` (no confundir con `docs/cerrados/plan_extractor.md`, otro documento) |
| `MOTOR_TEORIA/INSTRUCCIONES_extractor_y_avatar_motor_teorico.md` | `MOTOR_TEORIA/docs/archivo/` |
| `MOTOR_TEORIA/autumn_leaves_realbook_p36.json` (esquema v0.1) | `MOTOR_TEORIA/docs/archivo/autumn_leaves_realbook_p36.v01.json` (el vigente es `lector-partituras/ejemplos/…v02.json`) |

Cambios de ruta del entorno de Python: los `.bat` del importador y del lector usan ahora `..\..\.venv` (el `.venv` sigue en `MOTOR_TEORIA/.venv`).
El buscador del importador dejó de excluir toda la carpeta `herramientas/` (ahora excluye `verificacion-quint`, `salida` y `entrada`), así que sigue indexando los `.md` de las herramientas.

## 2026-11-08 — el motor teórico salió de APPS
`MOTOR_TEORIA/` ya no está en este repo: se mudó a **`ESCUELA DE GUITARRA/MOTOR/`** (repo git propio, con su historia) como centro de la empresa. Lo que antes era `MOTOR_TEORIA/<algo>` ahora es `MOTOR/<algo>` (desde APPS, que vive en `TECNOLOGIA/APPS`: `../../MOTOR/<algo>`). Ya actualizado en `servidor-apps.mjs` (ruta `/MOTOR/…` y temas), `catalogo.json`, `estandares/verificar-docs.mjs` y las pruebas de Triadfall. Los PDF de `TRABAJO/LIBROS/` se juntaron con los demás libros en `TRABAJO/LIBROS/<género>/`.
