# Índice de la documentación de APPS

Un solo lugar para encontrar cualquier documento del repo. Última actualización: **13/10/2026**. Si agregás, movés o cerrás un documento, actualizá este índice y corré `node estandares/verificar-docs.mjs` (comprueba que las rutas escritas en los documentos existan).

**Para una sesión nueva (persona o LLM): leé primero `CONTEXTO_PARA_SESIONES.md`, después `PROXIMOS_PASOS.md`.**

Estados: 🟢 vivo (se mantiene) · 🔵 referencia (estable) · 🟡 borrador · ⚫ cerrado/histórico (no usar para trabajar).

## 1. Empezar acá
| Documento | Para qué | Estado |
|---|---|---|
| `CONTEXTO_PARA_SESIONES.md` | Quién es Juan, reglas, mapa del repo, decisiones, trampas del entorno | 🟢 |
| `PROXIMOS_PASOS.md` | Cómo abrir todo, estado por sistema, qué sigue, pendientes de Juan | 🟢 |
| `../README.md` | Qué es el repo y cómo usarlo (la cara pública del repo) | 🟢 |
| `../CLAUDE.md` | Índice de módulos con estado y reglas de oro (lo lee Claude Code solo) | 🟢 |
| `../INVENTARIO.md` | Todo lo que hay y su estado. **Se genera** desde `../catalogo.json` | 🟢 generado |
| `RENOMBRES.md` | De dónde a dónde se movió cada cosa el 13/10/2026 | 🔵 |

## 2. Reglas, estándares y decisiones
| Documento | Para qué | Estado |
|---|---|---|
| `../plan_profesionalismo.md` | Marco: etapas de una app, checklist, skills de revisión, plantillas | 🟢 |
| `../estandares/checklist-profesional.md` | Checklist por perfil (pública / interna) que corren las skills | 🟢 |
| `../estandares/definicion-de-terminado.md` | Etapas y puertas de calidad | 🟢 |
| `../estandares/plantillas/` | `ESTADO.md`, `ADR.md`, `informe-revision.md` | 🔵 |
| `decisiones/ADR-001-super-app-en-un-solo-repo.md` | Un solo repo, camino a la super app | 🟢 |
| `decisiones/ADR-002-sistema-de-partituras.md` | Reglas del lector, revisor y exportador | 🟢 |
| `decisiones/ADR-003-teoria-de-triadfall-en-motor-teoria.md` | La teoría del juego triadfall vive en `MOTOR_TEORIA` (fuente de verdad) | 🟢 |
| `revisiones/` | Informes de las skills. 14/10/2026: bubbletronome y bubbletuner (seguridad, datos, accesibilidad, rendimiento, producción) | 🟢 |
| `planes/publicacion-en-la-web.md` | **Propuesta** para publicar bubbletronome, bubbletuner y triadfall en la web (herramientas, categoría y menú «Juegos», orden y puertas). Espera la aprobación de Juan | 🟡 |
| `../.claude/skills/` | Las 7 skills de revisión | 🟢 |
| `../PUBLICAR_EN_WEB.md` | **Cómo llevar una app a la web sin romper nada** (leer antes de publicar) | 🟢 |
| `../_comun/REGLAS_MOTOR.md` | Reglas para tocar el motor de teoría (se publica a la web tal cual) | 🔵 |

## 3. Guías de uso
| Documento | Para qué |
|---|---|
| `../MOTOR_TEORIA/herramientas/lector-partituras/TUTORIAL_PASO_A_PASO.md` | De un PDF a SVG editables en Machete Modal, para quien recién empieza (incluye la terminal desde cero) |
| `aprender_oficio.md` | 12 lecciones del oficio con ejemplos de este repo + rutina semanal + glosario |
| `../MOTOR_TEORIA/herramientas/importador-ocr/LEEME.md` | Guía del importador OCR |
| `../GENERADOR_CONTENIDO/panel-guitarra/LEEME.txt` | Uso del panel de contenido |

## 4. Por módulo (cada carpeta de código: ficha + estado)
| Módulo | Ficha (`CLAUDE.md`) | Estado (`ESTADO.md`) |
|---|---|---|
| QUINT (**no se toca por ahora**) | `../QUINT/CLAUDE.md`, `../QUINT/LEEME.md` | todavía no tiene |
| Machete Modal | `../MACHETE_MODAL/CLAUDE.md` | `../MACHETE_MODAL/ESTADO.md` |
| Metrónomo de bombo | `../BOMBO/CLAUDE.md` | `../BOMBO/ESTADO.md` |
| Diagramas de mástil | `../DIAGRAMAS_MASTIL/CLAUDE.md` | `../DIAGRAMAS_MASTIL/ESTADO.md` |
| Hojas de arreglos | `../HOJAS_ARREGLOS/CLAUDE.md` | `../HOJAS_ARREGLOS/ESTADO.md` |
| Motor compartido | `../_comun/CLAUDE.md` | `../_comun/ESTADO.md` |
| Panel de contenido | `../GENERADOR_CONTENIDO/CLAUDE.md` | `../GENERADOR_CONTENIDO/ESTADO.md` |
| Teoría, datos y herramientas de partituras | `../MOTOR_TEORIA/CLAUDE.md` | `../MOTOR_TEORIA/ESTADO.md` |
| Lector de partituras (revisor, exportador) | `../MOTOR_TEORIA/herramientas/lector-partituras/CLAUDE.md` | `../MOTOR_TEORIA/herramientas/lector-partituras/ESTADO.md` |
| Núcleo del SVG | `../MOTOR_TEORIA/herramientas/lector-partituras/nucleo/CLAUDE.md` | — |
| Importador OCR | `../MOTOR_TEORIA/herramientas/importador-ocr/LEEME.md` | `../MOTOR_TEORIA/herramientas/importador-ocr/ESTADO.md` |
| Ideas (9 carpetas) | `../ideas/CLAUDE.md` | `../ideas/ESTADO.md` |

## 5. Planes (lo que se quiere hacer)
| Documento | De qué se trata | Estado |
|---|---|---|
| `../MOTOR_TEORIA/docs/planes/plan_extractorclaude.md` | Lector de cifrados con Claude (el enfoque que se construyó) | 🟡 ver `decisiones/ADR-002…` para lo decidido |
| `../MOTOR_TEORIA/docs/planes/plan_1410.md` | Revisar y unificar los 1.410 standards de jazz | 🟡 borrador de Juan |
| `../MOTOR_TEORIA/docs/planes/plan_proximospasos.md` | Camino del importador a la base única de temas | 🟢 (importador) |
| `../MOTOR_TEORIA/docs/planes/plan_motor.md` | Plan del motor de teoría (fases M1–M9) | 🟢 |
| `../MOTOR_TEORIA/docs/planes/plan_niveles.md` | Framework de niveles del alumno (inicial / intermedio / avanzado) | 🟡 |
| `../MOTOR_TEORIA/docs/planes/plan_extractor_motor_propio.md` | Enfoque anterior del lector (reconocimiento propio, sin Claude) | ⚫ reemplazado |
| `../GENERADOR_CONTENIDO/plan_generadorcontenido.md` | Plan del panel de contenido | 🔵 |
| `../ideas/tonnetz-plano/plan_tonnetz2d.md`, `../ideas/tonnetz-plano/claude_tonnetz2d.md` | App «Plano» (Tonnetz en el plano): concepto y fases | 🟡 solo documentación |
| `../ideas/avatar-profe/plan_de_desarrollo_avatar_profe_de_guitarra.md` | Avatar de profe con RAG | 🟡 |

## 6. Especificaciones y contratos
| Documento | De qué se trata | Estado |
|---|---|---|
| `../MOTOR_TEORIA/docs/contrato/formato_tema_v2.md` | **Formato de tema con estructura** (ritornelos, casillas, `%`, posiciones): lo que producen el revisor y el exportador y lee Machete | 🟢 |
| `../MOTOR_TEORIA/motor-teoria-musical.md` | Especificación del motor de teoría (notas, intervalos, escalas, acordes, casos de control) | 🔵 si discrepa, gana el código de QUINT |
| `../MOTOR_TEORIA/docs/contrato/GUIA_MOTOR.md` | Contrato con las apps (borrador) | 🟡 |
| `../MOTOR_TEORIA/docs/contrato/loquenececitanlasherramientas.md` | Lo que necesitan las herramientas del motor (borrador) | 🟡 |
| `../MOTOR_TEORIA/docs/bitacora.md` | Ideas de mejora y decisiones de nombres del motor | 🟢 |
| `../MOTOR_TEORIA/docs/import_notebooklm.md` | Manual para alimentar el motor con NotebookLM | 🔵 |
| `../_comun/web-referencia/` | Copias **de solo lectura** de documentos de la web (plan de Machete Modal, ayuda guiada, skill de teoría) | 🔵 |
| `diseno/paleta_colores_jnguitarra.md` | Paleta de colores de la web | 🔵 |

## 7. Historia (no usar para trabajar)
| Documento | Qué fue |
|---|---|
| `cerrados/plan_orden.md` | Plan de orden del repo (ejecutado el 13/10/2026) |
| `../MOTOR_TEORIA/docs/cerrados/` | Plan del importador, plan del extractor (diseño pesado, no se construyó) y bitácora de cierre del 01/10/2026 |
| `../MOTOR_TEORIA/docs/archivo/` | Instrucciones viejas del extractor + avatar y el esquema v0.1 de Autumn Leaves |
| `../MOTOR_TEORIA/datos/insumos-notebooklm/` | Borradores de NotebookLM antes de revisión |

## 8. Convenciones de los documentos
- **Dónde va cada cosa:** lo que se usa todos los días y las guías de entrada, en la raíz de `APPS/` o en `docs/`; la ficha de un módulo, en su carpeta (`CLAUDE.md` + `ESTADO.md`); los planes y contratos de la teoría y el sistema de partituras, en `MOTOR_TEORIA/docs/`; lo terminado, en una carpeta `cerrados/` con un encabezado «⚫ CERRADO el … — no usar para trabajar».
- **Un documento, un lugar.** No hay copias: si dos dicen lo mismo, uno se borra y queda la historia en Git.
- **Nombres:** minúsculas con guiones para lo nuevo; los documentos de entrada van en MAYÚSCULAS (`LEEME`, `PROXIMOS_PASOS`, `INVENTARIO`) para que se vean.
- **Estados en los planes:** `[Verificado]` · `[Propuesta]` · `[Pendiente]`.
- **Documentos que no se editan acá:** los de `_comun/web-referencia/` (copias de la web: se traen con `publicar-en-web.mjs --traer`) y `_comun/REGLAS_MOTOR.md` (se publica a la web con las rutas de aquel repo).
- **Qué se genera solo:** `INVENTARIO.md` (desde `catalogo.json`), `salida/…/revision.html`, la bitácora del panel (desde Git).
- **Nombre viejo:** `CIRCULOS/` fue el nombre de QUINT hasta el 12/10/2026; los textos históricos que lo nombran se refieren a QUINT. `APPS_HOME/`, `JAZZ_MACHETE_MODAL/` y `APPS NUEVAS/` son nombres de la época anterior a este repo.

## 9. Cómo mantenerlo al día
1. Al terminar una tanda de trabajo: `PROXIMOS_PASOS.md`, el `ESTADO.md` de lo tocado y, si hubo una decisión, un ADR (`estandares/plantillas/ADR.md`).
2. Si agregaste, moviste o cerraste un documento: este índice y `RENOMBRES.md` si fue un movimiento.
3. Comprobar: `node estandares/verificar-docs.mjs` (rutas), `node estandares/verificar-repo.mjs --comparar foto.json` (panel y apps).
