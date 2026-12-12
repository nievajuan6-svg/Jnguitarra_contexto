# Herramientas de la empresa — registro
estado: vigente · actualizado: 2026-11-22 · creado: 2026-11-08

Todo lo que Claude (o Juan) puede usar para trabajar, en un solo lugar: **qué hace, qué lee, qué puede cambiar y cómo se prueba**. Pedido de Juan: entender qué pasa en cada momento. Toda herramienta nueva (script, servidor, MCP, skill) se anota acá y en el `CLAUDE.md` de su área. Cada tanto: `python -I .claude/skills/cerrar/verificar_rutas.py` avisa qué rutas de este documento ya no existen.

**Cambia** = qué archivos o sistemas modifica. «Solo lee» es lo más seguro. «Sin dato» = no está registrado; completar al verlo.

## Cuáles son riesgosas (leer primero)
- **Publican afuera:** Calendario (`MARKETING/EDITOR_IA/publicar/`), solo al tocar SUBIR; publicador a la web (`publicar-en-web.mjs`), solo con pedido de Juan.
- **Escriben en una base o sistema externo:** MCP de Supabase (puede ejecutar SQL y migraciones).
- **Actúan en tu navegador real, con tus sesiones iniciadas:** Claude in Chrome, solo con permiso de Juan.
- **Gastan CPU o posibles créditos:** renders de Remotion (`render_*.sh`, solo a pedido), MCP Kinocut (operaciones de video e IA: preguntar antes).
- **Editan archivos de la biblioteca solos:** visor de árboles (guardado automático, solo en tu PC).
- Todo lo demás solo lee o escribe en su propia carpeta de salida.

## MOTOR (el centro)
| Herramienta | Qué hace | Lee | Cambia | Cómo se usa / prueba |
|---|---|---|---|---|
| **MAPA_V2** (`MAPA_V2/ABRIR_MAPA.bat`) | Tu única guía: tareas, novedades y ventas | `TABLERO.md`, `memory.md` | `MAPA_V2/mapa_v2.html` | Doble clic en `ABRIR_MAPA.bat` |
| **Verificador de rutas** (`.claude/skills/cerrar/verificar_rutas.py`) | Avisa qué rutas nombradas en este documento ya no existen | `HERRAMIENTAS.md` y las rutas que nombra | nada | `python -I .claude/skills/cerrar/verificar_rutas.py` (lo corre el skill `cerrar`) |
| **Aviso al abrir Claude** (`.claude/hooks/al_abrir.py`) | Pendientes ALTA y transcripciones nuevas | `memory.md`, `TRABAJO/TRANSCRIPCIONES/` | nada | Automático (`.claude/settings.json`) |
| Lector de partituras = **extractor de cifrados** (`MOTOR/herramientas/lector-partituras/`) | PDF de partituras → JSON de acordes por compás (con Claude) → SVG; revisor web para corregir y aprobar; exportador a Machete Modal | `TRABAJO/CANCIONEROS`, `libros` | `salida/` propia; con `--escribir`, crea el archivo de temas folklore v2 en `MOTOR/datos/repertorio/` (todavía no existe) | Su `CLAUDE.md`; revisor con `iniciar_revisor.bat` (puerto 4300) |
| **Notas de Gemini → Markdown** (`MOTOR/herramientas/notas-gemini/`) | 401 notas `.docx` → una nota por sesión, anonimizada y categorizada (temáticas, preguntas, tareas, canciones) + transcripciones | `MARKETING/EDITOR_IA/guion/notas gemini/` (no abre el registro de alumnos) | `MOTOR/datos/importados/notas-gemini/` y `TRABAJO/TRANSCRIPCIONES/GEMINI_HISTORICO/` (borradores, fuera de git) | `python -I convertir.py` (o `--prueba 20`) |
| **Visor de árboles** (`MOTOR/herramientas/visor-arboles/`, se abre con `MOTOR/ABRIR_VISOR_ARBOLES.bat`) | Los dos árboles (Folclore y Jazz) en tres vistas (árbol, grafo, por pasos) con filtros. Edita las fichas con guardado automático (`servidor.mjs`, solo en tu PC); `node construir.mjs` genera la copia de solo lectura y `biblioteca/INDICE.md` | Fichas `.md` de `biblioteca/conceptos/` | Esas fichas (al editar), `biblioteca/INDICE.md` y `MOTOR/visor-arboles.html` | Prototipo; ver su `CLAUDE.md`. `consultar.mjs` arma el «expediente» de una temática (lo que usan `/motor` y `/curso`); solo lee |
| **PDF → Markdown** (`MOTOR/herramientas/pdf-a-markdown/`) | Un `.md` por PDF con marca de página: `convertir_pdf.py` (con texto), `convertir_ocr.py` (escaneados, RapidOCR; con el Python de `MOTOR/.venv`), `inventario.py` | PDF de `MOTOR/datos/` | `MOTOR/datos/importados/libros-md/` (borradores, fuera de git) | Ver su `CLAUDE.md` |
| Importador OCR (`MOTOR/herramientas/importador-ocr/`) | Libros y partituras → borradores | PDFs de `MOTOR/datos/` | `MOTOR/datos/importados/` (borradores) | `iniciar.bat`; guía en su `LEEME.md` |
| Generador de acordes (`MOTOR/herramientas/generadordeacordes/`) | Tablas de tríadas e inversiones | `MOTOR/data/` | Su carpeta | Sin prueba registrada |
| *(futuro)* Extractor de conceptos | Transcripción o libro → fichas propuestas con cita | Transcripciones, libros | `MOTOR/biblioteca/` (en borrador) | Sin código todavía |
| *(futuro)* Generadores | Fichas de notas y acordes; preguntas de test | `MOTOR/data/`, biblioteca | `MOTOR/biblioteca/notas-y-acordes/` | Sin código todavía |

## MARKETING (EDITOR_IA)
| Herramienta | Qué hace | Lee | Cambia | Cómo se usa / prueba |
|---|---|---|---|---|
| Comando `/video` | Transcribe, arma ficha de texto y tabla de cortes; el entregable es el proyecto del Editor IA (el paquete DaVinci solo si Juan lo pide) | `CRUDOS/` | `reels/trabajo/`, `CRUDOS/<carpeta>/proyecto.json` | `MARKETING/EDITOR_IA/.claude/commands/video.md` |
| `generar_proyecto.py` (`video/herramientas/`) | Plan JSON → proyecto del Editor IA: cortes por palabra, subtítulos corregidos, componentes con texto editable, marcadores con el título de cada pieza, zoom suave y marcadores B/N con duración | La transcripción con tiempos por palabra, `video/componentes/`, el plan | `CRUDOS/<carpeta>/proyecto.json` (nuevo; **no pisa uno existente** salvo `--forzar`), `reels/trabajo/<slug>/propuesta-*.md` | `python -I video\herramientas\generar_proyecto.py video\planes\<slug>-editor.json` |
| `analizar_video.py` (`video/herramientas/`) | **Visión por computadora**: reconoce cara y manos (izquierda/derecha), mide el movimiento de la mano derecha y da sugerencias (lugar libre para el título, recortes para pantalla dividida, si la resolución alcanza). Solo lee el video | El video de `CRUDOS/` | `reels/trabajo/<slug>/vision.json` | `C:\Users\dell\tools\vision\.venv\Scripts\python.exe video\herramientas\analizar_video.py "CRUDOS\X.mp4" --ini 300 --fin 360`. Entorno en `C:\Users\dell\tools\vision\` (MediaPipe + OpenCV, sin internet). Plan: `MARKETING/EDITOR_IA/docs/PLAN_REELS_CON_VISION.md` |
| Editor de video (`edicion/`) | Línea de tiempo con Mástil, componentes editables en el Inspector, zoom suave de cámara, marcadores con flechas y exportación a DaVinci (PNG o .mov por paso) | `CRUDOS/<curso>/proyecto.json` | `proyecto.json` (lo guarda Juan desde el editor), `EXPORT/DAVINCI/` | `INICIAR_EDITOR.bat`; pruebas `edicion.html?prueba=todo`; captura sin tocar nada: `?prueba=captura&abrir=CRUDOS/<carpeta>/proyecto.json` |
| **Calendario** (`MARKETING/EDITOR_IA/publicar/`) | Calendario de subida de reels: tareas con filtros y colores, ver el video, editar texto y hashtags, y subir a Instagram y Facebook con el botón SUBIR (SUBIDO ✓ cuando sale). SINCRONIZAR solo lee Meta y marca lo ya subido por otro lado | `EXPORT/REELS/`, `publicar/_datos/reels.json`, `publicar/_datos/tareas.json`, token en `METRICAS/.env` | `publicar/_datos/reels.json`; publica **solo al tocar SUBIR** (sincronizar nunca publica) | `INICIAR_EDITOR.bat` → ficha Publicar; pruebas: `python -I -m unittest discover publicar/tests` y `publicar.html?prueba=todo` |
| Mástil (`mastil/`) | Diagramas y acordes animados → capa transparente | Su JSON | `mastil/pedidos/`, renders | `mastil.html?prueba=todo&limpio=1` |
| Editor de imágenes (`editor/`) | Carruseles, flyers, miniaturas | Sus plantillas | Sus exportaciones | `editor.html?prueba=todo` |
| GUION (`guion/guion.html`) | Guiones con plantillas | `localStorage` del navegador | `localStorage` | Exportar/importar copia |
| Reels (`reels/scripts/`), Remotion (`MARKETING/REMOTION_STUDIO/`), Fondos (`fondos/`) | Reels con ffmpeg y Whisper, animaciones, fondos de marca | Videos de `CRUDOS/` | `reels/trabajo/`, `EXPORT/REELS/` | Sus `CLAUDE.md` |
| **HojasLibro** (`MARKETING/REMOTION_STUDIO`, en el Studio) | Tapa y hojas del libro pasadas a mano | Sin dato | Sin dato | Abrir el Studio de Remotion |
| **LineaVentaLibro** (`MARKETING/REMOTION_STUDIO`, en el Studio) | Previsualiza el montaje de DaVinci con hojas, nube y subtítulos encima, sin renderizar | Cortes del `.fcpxml`, pasados con `herramientas/fcpxml_a_json.py` | Sin dato | Abrir el Studio de Remotion |
| **Subtítulos con Whisper** (`MARKETING/REMOTION_STUDIO/herramientas/`) | `transcribir_linea.py`: audio de la línea de tiempo → tiempo por palabra. `retimar_subtitulos.py`: reubica los subtítulos sin tocar el texto. `previa_linea.py`: une los cortes del `.fcpxml` en un solo mp4 liviano | Audio o `.fcpxml` de la línea de tiempo | Tiempos de los subtítulos y el mp4 de previa | Ver el `CLAUDE.md` de `REMOTION_STUDIO` |
| **Render para DaVinci** (`render_venta_libro.sh`, `render_subtitulos.sh`) | Renderiza el video con los subtítulos | Proyecto de Remotion | Archivos de video de salida | **Solo a pedido de Juan** (gasta CPU) |
| **LUT de prueba** (`MARKETING/DAVINCI/LUT_JNGuitarra/generar_luts.py`) | Genera los `.cube` de color | Sin dato | Los `.cube` de esa carpeta | `python -I generar_luts.py` |

## TECNOLOGIA
| Herramienta | Qué hace | Lee | Cambia | Cómo se usa / prueba |
|---|---|---|---|---|
| «Informe para Claude» (web, Métricas) | Informe completo de 7 o 30 días: cruces por canal, puerta, campaña y pieza | Base de la web (solo lectura) | Nada | Botón en Métricas; se pega en el chat |
| Links para redes (web, Marketing) | Links con utm (campaña + pieza) | — | Nada | Panel → Marketing → Links para redes |
| Servidor de apps (`TECNOLOGIA/APPS/servidor-apps.mjs`) | Usa las apps sin internet, como en la web | `APPS/`, `MOTOR/data`, `MOTOR/datos/repertorio` | Notas propias (`_notas/`) | `node servidor-apps.mjs` → http://localhost:4200 |
| **APPS.bat** (`TECNOLOGIA/APPS/`) | Pantalla con todas las apps juntas, sin internet, ventana propia maximizada (fichas abajo, solo íconos) | `TECNOLOGIA/APPS/` | Sin dato | Doble clic en `APPS.bat` |
| **TABLATURA** (`TECNOLOGIA/APPS/TABLATURA/`) | Editor de tablatura que exporta PNG, PNG transparente y SVG | Sin dato | Sus exportaciones | `INICIAR_TABLATURA.bat` |
| Publicador (`TECNOLOGIA/APPS/publicar-en-web.mjs`) | Lleva una app a la web | `APPS/<app>/app.json` | Archivos de `JNGUITARRA_V2/public/` | Solo con pedido de Juan |
| Revisión visual de Triadfall (`APPS/Juegos/triadfall/pruebas/visual_matriz.mjs`) | Recorre todas las pantallas en 10 tamaños de ventana y marca desbordes y cosas que se pisan, con capturas | El juego en `localhost:4200` | Solo las capturas (no van a git) | Con la skill de navegador de prueba; después mirar las capturas |
| Vista `uso_triadfall` (Supabase, migración 0120) | Quién usa más Triadfall: mail, partidas por modo, tríadas armadas, puntaje total, última vez | `progreso_juegos` | Nada (solo lee; cerrada, solo tu panel de Supabase) | `select * from public.uso_triadfall order by partidas_total desc;` en el SQL Editor |

## METRICAS
| Herramienta | Qué hace | Lee | Cambia | Cómo se usa / prueba |
|---|---|---|---|---|
| Fichas de campaña y `APRENDIZAJES.md` | El «cerebro» del sistema que aprende | Informes de la web | Las fichas (las actualiza Claude; Juan confirma) | `TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md` |
| `meta_diagnostico.py` | Prueba qué permisos y métricas de Meta funcionan hoy | API de Meta (token en `METRICAS/.env`, solo lectura) | `METRICAS/datos/capacidades.json` (sin tokens) | `python -I scripts/meta_diagnostico.py` (desde `METRICAS/`) |
| `meta_descargar.py` | Baja tus publicaciones de Instagram, el historial de seguidores, las métricas de página y la audiencia de Instagram (edad, género, país). No baja texto de comentarios | API de Meta (solo lectura) | `METRICAS/datos/meta/` | `python -I scripts/meta_descargar.py` (desde `METRICAS/`) |
| `meta_historias.py` | Lee las historias VIVAS de Instagram (alcance, vistas, respuestas, toques) y guarda una foto por corrida; hay que correrlo mientras duran (24 h) | Meta (solo lee) | `METRICAS/datos/meta/historias.json` | Doble clic en `METRICAS/MEDIR_HISTORIAS.bat` |
| `tiendup_ventas.py` | Lee los pedidos de Tiendup por su API (ventas, no visitas); guarda un resumen sin nombres ni mails | API pública de Tiendup (solo lee) | `METRICAS/datos/meta/tiendup_pedidos.json` | Doble clic en `METRICAS/VER_VENTAS_TIENDUP.bat` |
| `ga4_descargar.py` | Baja de Google Analytics (solo lee, rol Lector): de dónde llegan, páginas, eventos, celular/PC, campañas y páginas de venta; sin datos personales | API de datos de GA4; clave `METRICAS/ga-clave.json` + `GA4_PROPERTY_ID` en `.env` | `METRICAS/datos/ga4/` y una copia con fecha dentro de su subcarpeta `historial` | `python -I scripts/ga4_descargar.py [--dias 30] [--diagnostico]` desde `METRICAS` |
| `meta_importar_csv.py` | Suma los CSV exportados de Meta Business Suite (métricas de cada pieza) sobre las publicaciones, por ID | `METRICAS/datos/*.csv` y `datos/meta/publicaciones.json` | `METRICAS/datos/meta/` | `python -I scripts/meta_importar_csv.py` (desde `METRICAS/`) |
| *(futuro)* App de métricas en la PC | Resultados (calendario verde), Mercado, Campañas y Subida de reels | Los datos de `METRICAS/datos/meta/` | Por definir (publicar solo con OK de Juan) | Sin código todavía |

## Skills y comandos de Claude (se escriben con barra)
Las skills viven en `.claude/skills/`; los comandos, en `.claude/commands/`.

| Skill o comando | Qué hace | Lee | Cambia | Cómo se usa |
|---|---|---|---|---|
| `semana` (skill) | Lunes: informe de la semana y 3 propuestas. Solo lee y propone | Métricas (Meta, Google Analytics, comunidad, YouTube) y transcripciones nuevas | `TRABAJO/APRENDER/SEMANAS/` (el informe) y `PROPUESTAS.md` | Cada lunes, o «¿cómo fue la semana?» |
| `aprender <CSV o informe>` (skill) | Resultados → fichas de campaña → tarjetas propuestas | `METRICAS/datos/`, `METRICAS/campanas/` | Resultados en las fichas; tarjetas **propuestas** (Juan confirma); `TRABAJO/APRENDER/APRENDIZAJES.md` lo que Juan confirma | Después de publicar y exportar el CSV de Business Suite |
| `contenido <video>` (skill) | Video nuevo → lee métricas, voz, cursos y motor → propone en una tabla con el porqué → con OK arma el paquete | Ficha del video, `METRICAS/`, `guion/voz/`, `PRODUCTO/`, `MOTOR/` | `MARKETING/CONTENIDO/<slug>/`, proyectos del Editor IA, fichas de campaña (piezas), bitácora. **No publica, no genera PNG** | Abrir Claude en la carpeta de la empresa |
| `video` (skill) | Edita un video de Juan: transcribe, arma ficha, propone en tabla y arma el proyecto del Editor IA. Nunca abre el video | `CRUDOS/` | Proyectos del Editor IA | Abrir Claude en la carpeta de la empresa |
| `vivo` (skill) | Carga un vivo: crea la tarea en el Calendario con «En la comunidad», el link de Meet y el del video | Datos que pasa Juan | Tarea en el Calendario (`publicar/_datos/tareas.json`) | Recordar después: Exportar → Importar para que los alumnos lo vean en Vivos |
| `clase` (skill) | Transcripción de una clase 1 a 1 → resumen, borrador de tarea para el alumno y dudas sin nombres | La transcripción de la clase | Resumen y borrador; `PROPUESTAS.md` (dudas sin nombres) | Con la transcripción lista |
| `cerrar` (skill) | Al terminar algo que cambió archivos: deja al día `memory.md`, el ESTADO del proyecto y su bitácora; verifica las rutas de este documento | `memory.md`, ESTADO, bitácora, `TABLERO.md` | Esos archivos | Al terminar una sesión, o «cerremos» |
| `/curso <tema>` (comando, `.claude/commands/curso.md`) | Propuesta de curso o guion desde el árbol de fichas: todo lo relacionado, con criterio, los cuatro pilares y los huecos marcados | Árbol de fichas de `MOTOR/biblioteca/` | Solo propone | Manual |
| `/video`, `/reels-curso` (`MARKETING/EDITOR_IA/.claude/commands/`) | Cortes de cursos y reels de un módulo montado | Ver cada archivo | Proyectos del Editor IA | Abrir Claude en `MARKETING/EDITOR_IA` |

## MCP conectados hoy
| MCP | Qué hace | Cambia | Cuidado |
|---|---|---|---|
| **Supabase** | Tablas, SQL, migraciones, registros y asesores de la base de la web | **Sí**: `execute_sql` y migraciones escriben en la base | Mirar la tabla antes de escribir; los cambios de esquema los cierra Juan |
| **Kinocut** | Edición de video (cortes, texto, audio, extracción de fotogramas, controles de calidad) | Videos de salida | Preguntar antes de operaciones de IA de video; no publicar sin control de calidad |
| **Claude in Chrome** | Maneja tu Chrome real (clicks, formularios, capturas, consola) | La página que se maneje | Solo con permiso de Juan; con tus sesiones iniciadas |
- Sin iniciar sesión todavía (sin uso registrado): Canva, HubSpot, PayPal, Similarweb, Notion y Slack.

## MCP locales y aplicaciones a construir (futuro, ideas de Juan)
- **MCP propio, solo lectura:** `informe(dias)`, `aprendizajes_confirmados()`, `campañas_activas()`. Después: `buscar_concepto()`, `dudas_frecuentes()` sobre la biblioteca. Detalle: `DIRECCION/IDEAS_A_FUTURO.md`.
- **Planilla de audición en Python** y **extractor de cifrados + machete modal con SVG (folklore):** `TECNOLOGIA/APPS/ideas/planilla-audicion-y-extractor-machete/IDEA.md` (sin código todavía).
