# PLAN_VIDEOS_VENTA_E_INTROS — escenas animadas para intros, presentaciones y reels de venta

> Estado: **PROPUESTA (2026-11-05), sin aprobar ni construir.** Pedido de Juan: una sección nueva del EDITOR_IA con Remotion para hacer **intros** (YouTube y cursos), **presentaciones** y **reels de venta** (comunidad, libro), animar imágenes y **hojas del libro**, usar un **video suyo tocando** como si leyera el libro, **automatizar cosas de DaVinci** (zoom, transiciones) y armar los **guiones para la voz en off**, en **vertical y horizontal**, reutilizando láminas, componentes y diagramas.
> Se apoya en `docs/PLAN_REMOTION.md` (aprobado 2026-11-01; **no lo reemplaza**: este plan es su rama «venta e intros» con el foco nuevo) y en `docs/PLAN_ANIMADOR_MASTIL.md` / `docs/PROMPT_REMOTION_MASTIL.md`.

## 1. La idea en una frase
**Un video = una lista de ESCENAS.** Cada escena junta capas que ya tenés (láminas, componentes animados, diagramas del mástil, imágenes, hojas del libro, un clip tuyo), una cámara (zoom/paneo), una transición a la siguiente y **el texto de la voz en off**. Se escribe como un `.json`, se ve en vivo, y se renderiza en el tamaño que quieras (9:16, 16:9, 1:1, 4:5) desde el mismo archivo.

## 2. Lo que ya está y se reusa (verificado en el repo)
| Pieza | Dónde | Para qué sirve acá |
|---|---|---|
| **Láminas** (flyers, carruseles, portadas) | Biblioteca del `editor/` (`editor-ia-biblioteca-v1`; `mastil/js/lamina.js` ya sabe leerla y dibujarla) | Una lámina = una escena o una capa, sin rehacerla |
| **Componentes animados** (título con etiqueta, lista, marquesina, CTA…) | `editor/` + `video/componentes/*.json` + `video/herramientas/render_anim.py` | Textos animados con tu estética, ya probados |
| **Diagramas de mástil y acordes animados** | `mastil/` (`dibujo.js` puro, `.mastil.json`, `render_capa.py`) | Escenas didácticas dentro de un reel o intro |
| **Transcripción con palabras y tiempos** | `reels/scripts/transcribir.py` (Whisper local) | Subtítulos animados y **ajustar las escenas a tu voz grabada** |
| **Paquete DaVinci** (`.fcpxml` + `.mov` con transparencia) | `video/herramientas/exportar_fcpxml.py`, `graficos.py` | Base de las automatizaciones de DaVinci |
| **Marca, Estilos A/B, tipografías** | `MARCA.md`, `editor/` | Todo se ve «de la casa» sin diseñar de nuevo |
| **Remotion 4.0.539** | `MARKETING/REMOTION_STUDIO/` | Instalado, plantilla vacía, **nunca se renderizó nada** |

## 3. Cómo proceder (decisión técnica, en simple)
Hoy hay dos caminos que funcionan o casi:
- **A. Motor propio (ya anda):** el dibujo del editor/mástil + Chrome sin ventana → cuadros PNG → ffmpeg (`.mov` con transparencia o `.mp4`). Es lo que usa `render_anim.py`/`render_capa.py`. **Bueno para capas y piezas cortas; limitado para cámara, 3D y transiciones elegantes.**
- **B. Remotion (instalado, sin probar):** pensado justo para esto: escenas en secuencia, **zoom/paneo**, **transiciones**, **video de fondo**, **páginas que se dan vuelta en 3D**, subtítulos palabra por palabra, mismo archivo en varios tamaños.

**Propuesta:** **Remotion arma la escena** (cámara, orden, transiciones, video) y **los motores del editor y del mástil aportan las piezas** (una lámina como imagen, un diagrama dibujado en vivo con `dibujo.js`, un componente como secuencia de cuadros). Así no se rehace nada y el aspecto es el tuyo. **Se confirma con la Fase 0** (si algo no cierra, se baja a la opción A para esa pieza).

## 4. El modelo de datos (borrador)
```json
{ "version": 1, "nombre": "reel-libro-01", "formatos": ["9:16", "16:9"], "estilo": "A",
  "escenas": [
    { "id": "e1", "dur": 3.0,
      "fondo": { "tipo": "color|imagen|video", "ref": "…" },
      "capas": [
        { "tipo": "lamina", "ref": "biblioteca:<id>", "anim": { "entra": "izquierda", "ini": 0.2, "dur": 0.6 } },
        { "tipo": "texto",  "comp": "titulo_video", "set": { "titulo": "…" } },
        { "tipo": "libro",  "pdf": "…", "paginas": [3, 4], "efecto": "pasar|zoom|escribir|resaltar" },
        { "tipo": "mastil", "json": "…mastil.json" },
        { "tipo": "video",  "archivo": "CRUDOS/…", "desde": 12.0, "modo": "fondo|pip|dividido" } ],
      "camara": { "zoom": [1, 1.15], "mover": [0, -40], "curva": "suave" },
      "transicion": { "tipo": "fundido|deslizar|zoom|corte", "dur": 0.4 },
      "vo": "Texto de la voz en off de esta escena" } ] }
```
Un campo por decisión de Juan; todo lo que sea texto va a **tabla de aprobación** antes de renderizar (regla vigente).

## 5. Qué se va a poder hacer (catálogo inicial)
| # | Plantilla | Formatos | Qué lleva |
|---|---|---|---|
| 1 | **Intro de YouTube / curso** (3–6 s) | 16:9 y 9:16 | Logo, nombre del curso, número de clase, entrada con movimiento de cámara |
| 2 | **Presentación de curso** | 16:9, 1:1 | Portada → temario → «qué vas a lograr» → CTA; usa tus láminas |
| 3 | **Reel de venta de la comunidad** | 9:16 | Gancho, 3–4 beneficios que entran de a uno, prueba (capturas), CTA con palabra clave |
| 4 | **Reel del libro** | 9:16, 4:5 | Tapa → páginas que se pasan → zoom a un acorde o ejercicio → resaltado → CTA |
| 5 | **«Leyendo el libro mientras toco»** | 9:16, 16:9 | Un clip tuyo tocando de fondo + hojas del libro flotando/entrando + textos que acompañan |
| 6 | **Animar una imagen** | todos | Zoom lento (Ken Burns), paneo, entrada de elementos, resaltado, marca de agua |
| 7 | **Escena didáctica** | todos | Diagrama de mástil o acordes animado (el que ya armás) dentro de la escena |
| 8 | **Subtítulos animados** | todos | Palabra por palabra, desde tu voz grabada |

**Efecto «como si lo estuviera haciendo» (hojas del libro):** la página se **va dibujando** (revelado progresivo con una máscara, líneas del pentagrama/acordes que aparecen) y un **lápiz/resaltador** marca lo que importa. La página que se da vuelta en 3D es posible (a probar la calidad en Fase 3).

## 6. Voz en off: del guion al video
1. Cada escena lleva su `vo` (lo escribe Claude con vos; **vos lo aprobás**).
2. Sale un **guion para grabar** (`.md`/PDF): una línea por escena, con duración estimada, para que grabes con calma.
3. Grabás la voz (vos, en tu audio).
4. **Whisper** la transcribe con tiempos y un script **ajusta la duración de cada escena a su frase** (y arma los subtítulos).
5. Render. Si cambiás una frase, se regenera en minutos.
*Sin música ni sonidos que no pidas (regla de Juan): solo tu voz.*

## 7. Automatizaciones de DaVinci (lo que sí y lo que hay que comprobar)
| Idea | Camino | Estado |
|---|---|---|
| **Zoom suave que entra y sale** sobre el video hablado | `.fcpxml` con **keyframes de escala/posición** por frase (usa la transcripción) | **A probar** en tu DaVinci gratuito (el importador del `.fcpxml` ya funciona; los keyframes hay que verificarlos) |
| **Transiciones entre clips** (fundido, etc.) | `.fcpxml` con `<transition>` | A probar |
| **Cortes y marcadores** | Ya los hace `/video` + `exportar_fcpxml.py` | ✅ funciona |
| **Capas animadas encima** (títulos, diagramas, intros) | `.mov` ProRes 4444 con alfa | ✅ funciona |
| Control de DaVinci por programa (scripting) | La API de scripting de Resolve **parece requerir la versión Studio (paga)** | **A confirmar**; por eso se prefiere importar archivos |
**Principio:** DaVinci sigue siendo el lugar del montaje final y del color; de acá salen archivos que él importa.

## 7b. Dónde vive en el EDITOR_IA
- **Ficha nueva «ESCENAS»** (nombre a definir) en `EDITOR_IA.html`, al lado de GUION · VIDEOS · IMÁGENES · MÁSTIL. Es el «panel de animaciones» del plan aprobado, con el foco de venta e intros: lista de escenas a la izquierda, escena abierta al centro, **vista previa en vivo** a la derecha, plantillas y Biblioteca (★ favoritos, más usados).
- **Al principio se arma sin pantalla:** Claude escribe el `.json` a partir de un pedido corto («armame un reel de venta del libro: …»), tabla de textos para aprobar, vista previa en el Studio. **La pantalla del editor viene después** (cuesta más y conviene hacerla cuando el catálogo ya sirva).

## 8. Fases (cada una con tu OK antes de seguir; se puede parar en cualquiera)
| Fase | Qué se hace | Resultado que ves | Tamaño |
|---|---|---|---|
| **0 · Prueba de humo** | Abrir Remotion por primera vez; **un render real corto** (5 s, 1080p, y otro con transparencia) y medir el tiempo en tu PC; dibujar **una lámina de tu Biblioteca** y **un diagrama del mástil** dentro de Remotion y compararlos con los originales; probar en tu DaVinci | Un clip que ves vos, tiempos de render, ✅/❌ de cada camino | 1 sesión |
| **1 · Núcleo de escenas** | El `.json` de §4, la composición que lo lee, capas `imagen`, `lamina`, `texto`, `fondo`, **cámara** (zoom/paneo) y 3 transiciones; el mismo archivo en 9:16 y 16:9 | Una escena animada de ejemplo en los dos formatos | 1–2 sesiones |
| **2 · Intros y presentaciones** | Plantillas 1 y 2 con tus textos (tabla de aprobación) y tu marca | Intro de YouTube/curso, horizontal y vertical, y una presentación de curso | 1–2 sesiones |
| **3 · El libro** | PDF → imágenes de página (**a comprobar qué herramienta hay**); efectos `pasar`, `zoom`, `escribir`, `resaltar`; capa de **video tuyo** (`fondo`/`pip`) | Reel del libro y «leyendo el libro mientras toco» | 2 sesiones |
| **4 · Reels de venta + voz** | Plantilla de comunidad; guion de voz → grabás → Whisper ajusta escenas → subtítulos animados | Un reel de venta completo con tu voz | 2 sesiones |
| **5 · Automatizaciones DaVinci** | Zoom automático por frases y transiciones en el `.fcpxml`; botón en `/video` | Paquete DaVinci con zooms ya puestos | 1–2 sesiones |
| **6 · La ficha ESCENAS** | La pantalla del editor para armar y ver todo sin tocar archivos | La sección nueva que imaginás | 2–3 sesiones |
**Para gastar bien la semana:** Fases 0 a 2 se pueden hacer enteras (dan un resultado vistoso rápido: la intro); la 3 y la 4 son lo que más valor de venta tiene.

## 9. Lo que está confirmado y lo que hay que comprobar
**Confirmado en el repo:** el motor del editor y del mástil son funciones puras del tiempo (se pueden llamar desde otro lado), la transcripción con palabras y tiempos existe, el paquete `.fcpxml` con capas `.mov` con alfa se importa bien en tu DaVinci, `lamina.js` ya dibuja láminas de la Biblioteca.
**Hay que comprobar (Fase 0):** que Remotion renderice en tu PC y **cuánto tarda** (sin placa de video; anotamos segundos de render por segundo de video); que las piezas de tu motor se vean **idénticas** dentro de Remotion; que el `.mov` con transparencia de Remotion entre bien en DaVinci; si los keyframes del `.fcpxml` los toma tu DaVinci gratuito; la **licencia de Remotion** para uso comercial (hoy se entiende gratuita para individuos y equipos muy chicos: **confirmarlo en remotion.dev/license antes de vender con esto**); cómo pasar el PDF del libro a imágenes en tu PC (puede requerir instalar algo: **te aviso antes**, conexión lenta).

## 10. Riesgos
| Riesgo | Qué hacemos |
|---|---|
| Render lento por CPU | Vista previa en vivo; borradores a baja calidad; solo se renderiza al pedirlo; piezas cortas completas, largas como capas |
| Remotion no replica el dibujo del editor/mástil | Fase 0 lo prueba; si falla, esa pieza va como imagen/secuencia (camino A) |
| Páginas 3D poco prolijas | Empezar por «deslizar y zoom»; el 3D solo si se ve bien |
| Todo crece y se pierde el foco | Una plantilla por vez, siempre con resultado visible y tu ✅ antes de seguir |
| Textos de venta sin aprobar | **Tabla de aprobación obligatoria** (regla vigente) |

## 11. Reglas que se mantienen
Primero vista previa, **sin renderizar sin que lo pidas** (la Fase 0 pide un render corto: se te avisa) · textos en tabla para aprobar · nada que no pediste (sin música ni efectos de sonido) · teoría solo de `MOTOR_TEORIA` · no se toca `APPS/`, `JNGUITARRA_V2`, `CRUDOS/` · nada de videos ni imágenes al repo · acciones en redes solo con tu OK.

## 12. Decisiones que necesito de Juan
1. **Orden de prioridad:** ¿qué querés ver primero? (a) intro de YouTube/curso · (b) reel del libro · (c) reel de la comunidad. *(Propuesta: a, para ver resultado rápido, y después b.)*
2. **Nombre de la ficha:** «ESCENAS», «VIDEOS PRO», «ANIMACIONES»…
3. **Material que existe:** logo/intro actual (archivo), **PDF del libro** (dónde está), capturas o textos de la **comunidad**, y **qué clip tuyo tocando** usarías (nombre en `CRUDOS/`; no lo abro, trabajo con metadatos).
4. **Salida:** ¿los reels y intros salen **terminados en `.mp4`** (para subir directo) o **como capa/clip para DaVinci**? *(Propuesta: ambos; mp4 en cortos.)*
5. **Voz en off:** ¿grabás vos antes (y el video se ajusta a tu voz) o primero armamos el video y grabás encima?
6. **Verticales y horizontales:** ¿el mismo contenido en los dos tamaños, o piezas distintas?
7. **Autorización** para la **Fase 0** (un render corto de prueba y, si hace falta, descargar el Chrome de Remotion: te aviso antes).
