# EDITOR_IA — guía para Juan

Todo lo que tiene que ver con **crear contenido**: reels, YouTube, cursos, vivos, carruseles, flyers, portadas y animaciones. (Para Claude hay otro archivo, más técnico: `CLAUDE.md`.)

## Mapa de la carpeta
| Carpeta | Para qué |
|---|---|
| `EDITOR_IA.html` | **La pantalla de entrada**: fichas arriba (hoy GUION e IMÁGENES). Hacele un acceso directo en el escritorio (clic derecho → Enviar a → Escritorio). Mejor abrirlo con Chrome. |
| `video/` | Panel **Videos**: elegís o arrastrás el video, decís qué querés (curso, reels, YouTube) y copia el pedido para Claude; muestra los pasos hasta la web. Guía paso a paso: `docs/COMO_HACER_UN_CURSO.md`. |
| `ABRIR_CLAUDE.bat` | Doble clic: abre Claude Code ya parado en esta carpeta (no gasta nada buscando). Usalo siempre para pedirle cosas de videos. |
| `guion/` | Guiones rápidos con plantillas (reel, YouTube, curso) y el guion completo siempre a la vista. |
| `editor/` | **Tu editor de piezas gráficas** (carruseles, flyers, miniaturas de YouTube, portadas de curso y de libro, imagen para compartir). Se abre con `editor/ABRIR_EDITOR.bat`. Guía: `editor/LEEME.md`. |
| `reels/` | El sistema para sacar reels de un video largo (transcribe, elige momentos, subtitula, título/CTA/marquesina). Guía: `reels/GUIA_REELS.md`. |
| `MARKETING/REMOTION_STUDIO/` | Plantillas y animaciones de video con Remotion. Guías: `GUIA_REMOTION.md`, `HOJA_DE_RUTA.md`, `INTEGRACION_APPS.md`. |
| `docs/` | Los planes (`PLAN_REMOTION.md`, `PLAN_VIDEOS_DE_PRUEBA_REMOTION.md`) y la guía de cursos en Bunny (`GUIA_CURSOS.md`). |
| `marca/` | Logos, referencias y miniaturas viejas. `MARCA.md` (en esta carpeta) es tu kit de marca. |
| `CRUDOS/` | Solo las grabaciones de OBS (no se suben a GitHub). |
| `EXPORT/` | Lo terminado (no se sube a GitHub): `REELS/` (cada reel con el nombre exacto de su título) y `LARGOS/` (cursos, YouTube, vivos). |
| `BITACORA.md` | Qué se hizo en cada sesión, decisiones y pendientes. Es lo primero que se lee para retomar. |

## Qué se guarda en GitHub y qué no
El repo `EDITOR_IA` es un **respaldo liviano de las aplicaciones y configuraciones**. **No se suben videos, audio ni fotos** (ni PDF, ZIP, PSD/KRA). Eso queda en tu PC y, ya publicado, en redes, YouTube y Bunny.
- Si se pierde la PC: se recupera todo el código, los planes, las transcripciones y los textos. **No se recuperan las fotos y videos**, porque no están en el repo.
- Para volver a tener las 47 fotos del editor: copiar las fotos a `editor/fotos/` y correr `editor/ACTUALIZAR_RECURSOS.bat`.
- Después de clonar el repo en otra PC: en `MARKETING/REMOTION_STUDIO/` correr `npm install`.

## Cómo pedir las cosas
**Sacar reels de un video largo:**
> "Procesá `vivo 2.mp4` de CRUDOS. Campaña REGALO. 4 reels."
Claude te hace las preguntas de arranque, te muestra una **tabla** con tiempos, títulos, etiqueta y CTA para que apruebes, y recién ahí genera.

**Subtitular reels ya editados:** "Agregale subtítulos a los reels 16 al 20".

**Descripciones de Instagram:** cada reel sale con una descripción sugerida (**sin hashtags**) y 4 ideas. Para el TXT con todas: "Sacame el TXT con las descripciones de todos los reels."

**Subir un curso a Bunny:** ver `docs/GUIA_CURSOS.md`.

**Animaciones con Remotion:** "Retomamos Remotion. Leé `docs/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md` y empezamos por la Sesión A."

## Las reglas que siempre se cumplen
1. Los títulos, el CTA, la marquesina y cualquier texto se aprueban en tabla antes de entrar a un video.
2. No se agrega nada que no pediste (música, efectos, logos, textos).
3. Tus videos originales no se tocan. Todo sale como archivo nuevo.
4. La teoría musical sale de tu motor de teoría, nunca se inventa en un video.
5. No se toca ninguna app ni la web sin tu permiso.
6. Primero vista previa, después render. De a una prueba, una plantilla, una fase.

## Qué viene
Ver `MARKETING/REMOTION_STUDIO/HOJA_DE_RUTA.md` y `docs/PLAN_REMOTION.md`: plantillas de marca, reels con Remotion, intros y cierres, animaciones didácticas; **lo del mástil va al final**.
