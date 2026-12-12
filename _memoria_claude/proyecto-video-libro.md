---
name: proyecto-video-libro
description: Decisiones de Juan para el video de venta del libro (18/11/2026): CTA con link directo a Tiendup, sin precio, sin canción ni tonalidad; temas y estado de Remotion
metadata:
  type: project
---

Video de venta de «Entender la Guitarra · Arreglando canciones» (Remotion en `MARKETING/REMOTION_STUDIO`, guion en `MARKETING/EDITOR_IA/guion/venta-libro/`).

**Decisiones de Juan (18/11/2026):**
- **Cierre = link a la compra directa (Tiendup). Nada de palabra clave** (descarta C3 «escribí LIBRO»).
- **No decir ni mostrar el PRECIO** en el video: lo ven al entrar a Tiendup (descarta los cierres C1/C2 con 25 USD / 20.000 ARS).
- **Hablar de lo que tiene el libro**, no de una canción específica ni de una tonalidad (descarta «Canción del Jangadero» como eje del antes/después).
- El video también tiene que hablar de: **la comunidad, las aplicaciones, los vivos y los cursos gratis**.
- Pidió traer la tapa y algunas hojas animadas «como si se corriera a mano» → composición `HojasLibro` (`src/libro/HojasLibro.tsx`, imágenes en `public/libro/pNNN.png`), reutilizable.

**Why:** la palabra clave solo trajo mails, no ventas (APRENDIZAJES 16/11); el precio se ve en Tiendup.
**How to apply:** al ajustar el guion/PLAN_VIDEO_LIBRO no proponer palabra clave, precio ni canción/tonalidad; textos siempre en tabla para su OK; voz en `guion/voz/AVATAR.md` (voseo). Ver [[proyecto-plan-90-dias-membresia]] y [[proyecto-editor-ia-app-madre]].

**Actualización 18/11 (tarde):** el video largo se reemplazó por **5 historias seguidas** (estructura de META IA: gancho con encuesta → dolor → método/nube → libro → comunidad y cierre; clips 1-2 = nube, clip 3 = `HojasLibro`). Guion en `guion/venta-libro/guion_venta_libro.json` (Juan lo importa en Mis guiones). META IA es la fuente de Juan para estadísticas de Instagram: **sus cifras no están verificadas** (están como pista en `TRABAJO/APRENDER/PROPUESTAS.md`). Los stickers de historias solo se agregan a mano en Instagram (la API no los permite).

**Actualización 18/11 (noche) — dónde quedamos:** Juan grabó el crudo `CRUDOS/VIDEO VENTA LIBRO.mp4` y lo editó él en DaVinci (`EXPORT/DAVINCI/VENTA LIBRO COMPLETO/`, fcpxml suyo: 7 historias, 5 gaps de 13–22 s para clips Remotion). Yo le generé `…_DAVINCI.srt` (204 subtítulos) sobre su línea de tiempo. Proyecto mío del Editor IA: `CRUDOS/VENTA LIBRO COMPLETO/proyecto.json`. **Regla de corte (Juan): cortar SOLO repetido, equivocado y silencios; incluir antes que cortar de más.** Pendiente al retomar: que diga qué va en cada gap; clips Remotion (nube 1-2, hojas, tapa+link) con [[feedback-estetica-sobria-berklee]]; preguntar si sacó a propósito «tres canciones arregladas» (9:47); faltan vivos, cursos gratis y «lo comprás y descargás». Subtítulos animados Remotion: AL FINAL. Sin renders hasta su pedido. Detalle en `MARKETING/EDITOR_IA/BITACORA.md`.

**Actualización 19/11 — 6 historias, animaciones y subtítulos:** no son «huecos»: son **6 historias** separadas (51, 57, 32, 22, 30 y 27 s; `fcpxml` de Juan, crudo `CRUDOS/VIDEO VENTA LIBRO.mp4`). Regla de Juan: **la animación tapa su imagen y queda solo su voz**, es corta y dinámica (que pase algo desde el primer cuadro); él aparece hablando antes/entre/después. Historia 2 = hojas en 2 bloques (3 + 4 hojas); historia 3 = nube en 2 partes (C-G-E-A-D hasta «casillero 5»; desde «una nota sola» hasta «tapa todo el diapasón»). Previsualización en Remotion: composición `LineaVentaLibro` (lee su `.fcpxml` con `REMOTION_STUDIO/herramientas/fcpxml_a_json.py`; copia liviana del crudo en `public/fondo/`). **Quedó:** nube parte 2 rota (0,62 s por gráfico es poco), Juan aprueba la tabla de subtítulos, historias 4 (¿hoja 10 min/día o la saca?), 5 (comunidad/plataforma, ¿graba pantalla en OBS?) y 6 (tapa + link) sin definir. Detalle en `MARKETING/EDITOR_IA/BITACORA.md` (19/11). Ver [[feedback-subtitulos-remotion]].

**Actualización 19/11 (tarde):** Juan aprobó la tabla de subtítulos (blanco con borde negro, sin movimiento, sin naranja, 10 frases grandes al centro), historia 4 = solo él (sin hoja), historia 5 = `PlataformaHistoria5` en Remotion (comunidad + aplicaciones, sin OBS), historia 6 = `TapaHistoria6` (tapa; link a mano en Instagram), nube parte 2 reducida a 6 gráficos. Todo sin ver en el Studio ni renderizar; falta su revisión. Ver [[feedback-subtitulos-remotion]].

**Actualización 19/11 (noche) — exportado:** Juan sacó la historia 4 (hoja de 10 min/día): quedaron **5 historias** (1080×1920, 27–57 s, 74–260 MB) en `MARKETING/EDITOR_IA/EXPORT/HISTORIAS VENTA LIBRO/` («Venta del libro - 01…05.mp4»). Las sube él (Meta Business Suite o celular) para poner stickers a mano (link de compra Tiendup en la última, encuesta en la primera). LUTs de prueba en `MARKETING/DAVINCI/LUT_JNGuitarra/`. Subtítulos retimados con Whisper contra el audio real (herramientas `transcribir_linea.py` / `retimar_subtitulos.py` en REMOTION_STUDIO).

**CAMBIA una decisión (19/11 noche):** para la **próxima tirada** Juan quiere **«ESCRIBÍ LIBRO»** (y él manda el link) además de grabar **4–5 ganchos de prueba** (grabó uno solo, lo reconoce como error). Esto reemplaza lo de «nada de palabra clave» del 18/11 solo para esas tomas nuevas. Anotado en `memory.md` y `BITACORA.md`. Recordárselo al armar el guion/la tirada de la semana del 23/11.
