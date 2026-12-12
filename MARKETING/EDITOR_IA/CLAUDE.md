# EDITOR_IA: todo el sistema de contenido de Juan Nieva

**Vive en `ESCUELA DE GUITARRA/MARKETING/EDITOR_IA` desde el 2026-11-08** (antes `05_EDITOR_IA`). Mapa de la empresa: `../../CLAUDE.md`; el motor teórico y la biblioteca: `../../MOTOR/`; métricas y campañas: `../../METRICAS/`.

**Desde el 2026-11-15 el código de esta carpeta se guarda en el repo unificado de toda la escuela (`https://github.com/nievajuan6-svg/EscuelaJNGUITARRA`, privado, rama `main`, raíz `ESCUELA DE GUITARRA/`).** El repo viejo `nievajuan6-svg/EDITOR_IA` quedó como copia sin actualizar y su historial local está en `.git.respaldo/`. Es un **backup de aplicaciones y configuraciones**: **no se suben fotos, videos ni audio** (ver `.gitignore`). Todo lo que sea video vive solo en la PC de Juan y, publicado, en redes, YouTube y Bunny. Idioma de trabajo: español.

**Para abrir Claude sin gastar tokens buscando: doble clic en `ABRIR_CLAUDE.bat` (deja la sesión parada en esta carpeta).**

## Estructura
```
EDITOR_IA/
├ CLAUDE.md  LEEME.md  ESTADO.md  BITACORA.md  MARCA.md
├ EDITOR_IA.html  pantalla raíz con fichas arriba (GUION, IMÁGENES…): abre cada herramienta. Acceso directo del escritorio. Para sumar una ficha, una línea en `HERRAMIENTAS`
├ guion/      guiones rápidos con plantillas: reel, YouTube, curso (guion.html; ver guion/CLAUDE.md)
├ video/      panel VIDEOS + herramientas de edición (procesar_curso.py, cortar.py) y criterios de cursos. **Flujo de video: comando `/video <video> [curso|reels|youtube]`** (`.claude/commands/video.md`); leer `video/CLAUDE.md`. `PROCESAR_CURSO.bat` en la raíz. Guía para Juan: `docs/COMO_HACER_UN_CURSO.md`
├ docs/       planes (PLAN_REMOTION, PLAN_VIDEOS_DE_PRUEBA_REMOTION) y guías (GUIA_CURSOS)
├ editor/     editor HTML de piezas gráficas (carruseles, flyers, miniaturas, portadas). Uso diario de Juan
├ remotion.html  **ficha REMOTION (2026-11-15)**: muestra el Studio de Remotion (`MARKETING/REMOTION_STUDIO`, `localhost:3000`) adentro; si está apagado ofrece «Arrancar el Studio» (por el servidor, `POST /api/remotion/iniciar`) o `INICIAR_STUDIO.bat`
├ edicion/    **EDITOR DE VIDEO (ficha «Videos», construido 2026-11-06)**: línea de tiempo estilo DaVinci + Mástil + componentes + exportación única. Necesita el servidor local: `INICIAR_EDITOR.bat`. Leer `edicion/CLAUDE.md`; guía de Juan en `edicion/LEEME.md`
├ mastil/     ANIMADOR DE MÁSTIL (ya no es ficha: vive dentro de Videos como panel «Acordes»; sigue abriéndose solo): diapasón y acordes animados sobre el video → JSON + capa .mov transparente para DaVinci (`render_capa.py`). Leer `mastil/CLAUDE.md`; guía de Juan en `mastil/LEEME.md`
├ (kit para otras personas: un solo archivo, `EXPORT/KIT_EDICION.zip`, con la guía en PDF y md adentro; ya no hay carpeta fuente en el repo. Para cambiarlo: descomprimir, editar y volver a comprimir)
├ publicar/   **CALENDARIO (antes PUBLICAR; ficha «Calendario»)**: un solo calendario con todo —reels para subir (vista del video, texto editable, SUBIR → SUBIDO ✓ a Instagram y Facebook, SINCRONIZAR) y tareas de grabar, editar, publicar, membresía y otras— con filtros por tipo y colores. Datos en `publicar/_datos/reels.json` y `tareas.json`. **EDITOR_IA es la aplicación madre de Juan: se ajusta siempre para que el flujo sea simple.** Leer `publicar/CLAUDE.md`
├ metricas/   **pestaña MÉTRICAS (MVP 16/11/2026)**: barras y líneas con los datos de `METRICAS/datos/meta/` y el recorrido semanal; leer `metricas/CLAUDE.md`
├ reels/      sistema de reels: ffmpeg + Whisper (guía, scripts, planes y transcripciones)
(Remotion ya no está acá: se mudó a `MARKETING/REMOTION_STUDIO/`, en paralelo, el 2026-11-15)
├ marca/      logos, referencias, miniaturas viejas (lo pesado queda solo en la PC)
├ fondos/     fondos de imagen con la marca (prompts para Gemini + recorte a 16:9, 9:16, 1:1 y 4:5; leer `fondos/CLAUDE.md`; guía de Juan: `fondos/LEEME.md`)
├ CRUDOS/     solo grabaciones de OBS (originales, solo lectura). NO va a git
└ EXPORT/     lo terminado. NO va a git: REELS/ (reels) y LARGOS/ (cursos, YouTube, vivos)
```
Juan trabaja **un proyecto a la vez** y prefiere pocas carpetas: no crear subcarpetas por curso o pieza salvo que lo pida. Los guiones los ordena él a mano; los IDs de Bunny los carga en la web. **Entregable de un video largo (curso/YouTube/varios reels): `EXPORT/DAVINCI/<video>/<video>.fcpxml`**, una línea de tiempo con todas las clases separadas por un espacio vacío, gráficos en `graficos/`; Juan lo importa en DaVinci, ajusta y exporta (flujo: `/video`, `video/CLAUDE.md`). `MARKETING/DAVINCI` (fuera de esta carpeta) guarda los proyectos de DaVinci, que se enlazan a `CRUDOS/` y `EXPORT/`.

## El ciclo de trabajo de Juan (16/11/2026) — EDITOR_IA es su app madre
Las fichas van **en este orden, que es la línea de tiempo de producción**: **Guion → Imágenes → Videos → Gráficos → Remotion → Calendario → Métricas → (vuelve a Guion)**. Métricas es el eslabón final y **alimenta el siguiente guion** (qué funcionó, qué ajustar). El orden vive en `HERRAMIENTAS` de `EDITOR_IA.html`: **no reordenarlo sin que Juan lo pida**. Juan decidió dejarlo así, sin numerar fichas ni conectar Métricas con Guion dentro de la pantalla: el aprendizaje lo sigue armando Claude con `/aprender` (`TRABAJO/APRENDER/APRENDIZAJES.md`).
- EDITOR_IA engloba **todo lo que Juan hace en la PC** menos las aplicaciones y juegos (`TECNOLOGIA/APPS`) y la web (`JNGUITARRA_V2`). Es su backend de trabajo personal: métricas, ventas y producción.
- `TECNOLOGIA/CALENDARIO_LOCAL` se **eliminó** (16/11/2026): el calendario de la comunidad vive en la ficha Calendario (campo «En la comunidad», botón ⬇ Exportar → Importar en la web).
- **Pendientes de este frente:** calendario de Luisina (la «URL pública» da 404: necesita su dirección secreta iCal en `METRICAS/.env` como `GOOGLE_ICAL_URL_LUISINA`; Juan dijo «después»); Google Analytics por API (etapa 2 de Métricas); mudar `METRICAS/` dentro de EDITOR_IA (después de aprobar la pestaña).

## Leer antes de trabajar
- **`ESTADO.md`** (qué está abierto, el próximo paso y qué espera a Juan) y **`BITACORA.md`** (la entrada más nueva). Al cerrar la sesión se actualizan los dos (`../../DIRECCION/REGLAS_DEL_CEREBRO.md`).
- **Video nuevo (largo → reels / YouTube / comunidad / reto), todo el flujo y las reglas vigentes: `docs/FLUJO_VIDEO_NUEVO.md`.** Regla: **ningún PNG hasta que Juan toque Exportar** (componentes = JSON; subtítulos solo en ST1).
- **Video de YouTube ya cortado por Juan (animaciones, subtítulos, texto de YouTube, portadas, flyers, carruseles, shorts y reels): `docs/FLUJO_YOUTUBE_COMPLETO.md`. Leerlo primero: es la tarea más importante.**
- **Reels a partir de videos largos:** `reels/GUIA_REELS.md` y `reels/CAMPANAS.md`. Atajo: "Procesá `<video>.mp4` de CRUDOS, campaña `<X>`, `<N>` reels".
- **Piezas gráficas (carruseles, flyers, miniaturas, portadas):** `editor/CLAUDE.md`; correr `editor/editor.html?prueba=todo` antes de dar algo por terminado. `MARCA.md` antes de cualquier pieza.
- **Animaciones del mástil (diapasón y acordes sobre el video):** `mastil/CLAUDE.md` (correr `mastil/mastil.html?prueba=todo` antes de dar algo por terminado), `docs/PLAN_ANIMADOR_MASTIL.md`. El tramo con Remotion y `extras` está listo para otra sesión en `docs/PROMPT_REMOTION_MASTIL.md`.
- **Videos de venta, intros y presentaciones (propuesta 2026-11-05, sin construir):** `docs/PLAN_VIDEOS_VENTA_E_INTROS.md` (escenas con Remotion, libro, voz en off, automatizaciones de DaVinci; espera las decisiones de Juan del §12).
- **Retomar trabajo (resumen de la sesión del 2026-11-06, con qué se hizo, decisiones y qué sigue):** `docs/RESUMEN_SESION_2026-11-06.md`.
- **Editor de video (hecho 2026-11-06):** `edicion/CLAUDE.md` (estructura, modelo, atajos, pruebas). Leerlo antes de tocar `edicion/`, el puente de `mastil/js/app.js` (`?integrado=1`) o el servicio `?servicio=1` de `editor/`. **Después de cambiar un `.py` de `edicion/`, reiniciar el servidor.**
- **EDITOR_IA v2 (plan; el editor de video ya está construido):** `docs/PLAN_EDITOR_IA_V2.md` — tres pantallas (GUION · VIDEOS = editor de video propio con componentes y Mástil · IMÁGENES sin animación) y exportación única para DaVinci. Leerlo antes de tocar `video/`, `mastil/` o la animación de `editor/`.
- **Animaciones con Remotion:** `MARKETING/REMOTION_STUDIO/CLAUDE.md`, `docs/PLAN_REMOTION.md` (vigente, aprobado 2026-11-01; el mástil va al final) y `docs/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md`.
- **Cursos en Bunny:** `docs/GUIA_CURSOS.md`.

## Reglas
- **Títulos, CTA, marquesina y textos de un video o pieza se muestran en una tabla para que Juan los apruebe antes de usarlos**, con sugerencias.
- **Subtítulos (Juan, 2026-11-30):** el nombre de un acorde va entero en un mismo subtítulo; no partir frases que se entienden juntas; no comer pronombres ni preposiciones (revisar contra la transcripción en la próxima tanda). Detalle en `video/CLAUDE.md` § Reglas de subtítulos.
- **`EXPORT/` es solo lo TERMINADO, lo que Juan saca de DaVinci. Todo trabajo en marcha o hecho desde cero (subtítulos, paquetes `.fcpxml`, gráficos, planes) va en `CRUDOS/`, junto al `.fcpxml` de cada reel o video. Claude no crea, copia ni borra nada en `EXPORT/`** (Juan, 2026-11-30). *Pendiente:* las herramientas viejas (`graficos.py --davinci`, `srt_reel.py`, `textos.py`, `exportar_componente.py`) todavía escriben en `EXPORT/` y hay que cambiarlas.
- No agregar nada que Juan no pidió (música, efectos, textos, componentes, botones). Preguntar primero.
- No abrir los videos: trabajar con metadatos, transcripción y fotogramas. `CRUDOS/` es solo lectura (no modificar los originales).
- **Todo componente nuevo de `editor/` debe poder animarse** (`docs/PLAN_REMOTION.md` §4b).
- **Antes de procesar, listar `CRUDOS/` y `EXPORT/`:** Juan mueve y reemplaza archivos entre sesiones.
- **Cada reel lleva una descripción de Instagram sugerida + 4 ideas, con hashtags por defecto (CHACARERA: `#chacarera #guitarra #clasesdeguitarra`)** (`reels/DESCRIPCIONES.md`). Al exportar se actualiza `EXPORT/REELS/TEXTOS <video>.txt`; `python -I reels\scripts\textos.py --todos` saca el de toda la carpeta.
- Nunca subir al repo: videos, audio, fotos, `.env` ni claves (Bunny, Resend, Supabase). Antes de un `git add`, mirar `git status`.
- Nombres: sin espacios en carpetas nuevas, fechas `YYYY-MM-DD`, nada de "copia"/"final2": usar git.
- Crear carpetas al usarlas, no por adelantado.
- Revisar la web en el navegador solo al final y preguntándole a Juan primero.

## Ideas a futuro (anotadas)
- **Flujo de mis clases a ideas de contenido y banco de ideas** (transcribir clases, extraer momentos para reels, sistema de ideas para videos): anotado el 2026-11-04, no construido. Ver `docs/IDEA_FLUJO_DE_CLASES_A_IDEAS.md`.
