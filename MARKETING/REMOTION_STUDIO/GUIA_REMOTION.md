# Guía de Remotion para la escuela de Juan Nieva

Para Juan y para Claude. Explica **qué es Remotion, qué se puede hacer, cómo trabajamos y cómo está ordenada la carpeta**.
Contexto: Juan graba en horizontal y quiere plantillas de video (títulos, CTA, intros, animaciones) con la estética de jnguitarra, reutilizables y conectadas con sus apps.
Hoja de ruta (qué vamos armando y en qué orden): `HOJA_DE_RUTA.md`. Flujo entre apps y video: `INTEGRACION_APPS.md`.

> **Marcas de confianza:** ✅ = verificado en la documentación oficial instalada (las 12 skills de `remotion-dev/skills` en `.claude/skills/`, versión 4.0.539). ❔ = lo sé de Remotion pero **todavía no lo probé acá**: hay que verificarlo antes de prometerlo.

## 1. Qué es Remotion (en simple)
Un video se programa como una página web (React) donde **cada fotograma es una imagen que depende del número de fotograma**. Con eso se obtienen plantillas: una vez diseñado un título animado, se cambia el texto y sale otro video. Se previsualiza en el navegador (**Studio**) y se exporta a mp4, mov (con transparencia), webm, gif o imagen fija.
- Es **código**: lo que hacemos queda guardado, versionable y repetible. No es una línea de tiempo manual como DaVinci.
- Remotion **no reemplaza a DaVinci**: sirve para lo **repetitivo y diseñado** (títulos, CTA, subtítulos, animaciones didácticas, lotes). DaVinci sigue para el montaje fino.
- **Licencia:** el instalador informó "Remotion is free for teams of up to 3" (gratis para equipos de hasta 3). Juan trabaja solo. ❔ No pude leer la página de licencia completa: si la escuela crece o se contrata gente, revisar `remotion.pro/license`.

## 2. Qué se puede hacer
### Gráficos y texto animado
- ✅ Animar cualquier cosa con `interpolate()` y `spring` (rebotes, entradas, salidas). **No** se usan transiciones CSS ni animaciones CSS/Tailwind: no se renderizan bien.
- ✅ Títulos tipo *lower third* (etiqueta naranja + caja oscura), CTA con palabra clave, marquesinas con la web: todo con los colores de la marca.
- ✅ Resaltados dibujados a mano sobre texto: marcador, círculo, subrayado, tachado, caja, corchete (`@remotion/rough-notation`).
- ✅ Medir y ajustar texto a su caja (títulos largos que se achican solos).
- ✅ Tipografías: Google Fonts (recomendado) y archivos locales.
- ✅ Formas (círculos, estrellas, flechas, globos de texto: `@remotion/shapes`), Lottie, GIF/APNG/WebP animados, SVG propio, imágenes.
- ✅ 3D con Three.js; mapas animados (Mapbox, MapLibre, MapTiler, Cesium) — para una escuela de guitarra, 3D y mapas son opcionales.

### Video y audio
- ✅ Insertar clips (`<Video>`), recortar, acelerar, loop, volumen, silenciar; varias pistas y secuencias; transiciones entre escenas (`@remotion/transitions`).
- ✅ Recortar el cuadro visible (cropping) y componer varias capas (por ejemplo, video 16:9 centrado en lienzo 1:1 con barras, como en los reels actuales).
- ✅ Efectos de píxel/color: viñeta, brillo, contraste, saturación, desenfoque, brillo/glow, sombras, destellos de luz, grano, escaneo de TV, etc. (`@remotion/effects`), y **corrección de color con LUT `.cube`**. ❔ En `MARKETING/DAVINCI/LUT_JNGuitarra` hay un LUT de Juan: si es `.cube`, se podría aplicar el mismo look.
- ✅ Visualizadores de audio (barras, onda) y efectos de sonido (SFX).
- ✅ Detección de silencios con ffmpeg (para cortar muertos de los largos).
- ✅ Duración y medidas **calculadas del propio video** (`calculateMetadata`): el reel dura lo que dura el clip.
- ✅ Voz sintética (ElevenLabs): ❔ **no es prioridad**: la voz de Juan es el producto.

### Subtítulos
- ✅ Formato de subtítulos de Remotion: `{text, startMs, endMs, timestampMs, confidence}` con espacio inicial en cada palabra. Hay un componente "Basic Captions" y se pueden importar `.srt`.
- ✅ **Resaltado palabra por palabra** (estilo "karaoke"/redes) es posible con ese formato.
- **Transcripción:** la oficial (`@remotion/whisper-webgpu`) ✅ **exige GPU compatible**; la PC de Juan **no tiene GPU NVIDIA**. **Decisión: seguimos transcribiendo con `faster-whisper` (ya instalado, ver `reels`) y convertimos su JSON al formato de Remotion.** Un conversor chico alcanza (los tiempos por palabra ya existen).

### Plantillas y parámetros
- ✅ **Parámetros con Zod:** cada plantilla declara sus campos (título, etiqueta, palabra clave, colores, textos…) y el Studio muestra un panel para editarlos. Selector de color con `zColor()`.
- ✅ **Studio interactivo:** lo que se edita en el panel o en la línea de tiempo del Studio se escribe de vuelta al código.
- ✅ Una misma plantilla se registra muchas veces con distintos datos (`<Composition>`), se ordena en carpetas del Studio y soporta imágenes fijas (`<Still>`): **carruseles, portadas, miniaturas** salen del mismo sistema.

### Salidas
- ✅ **mp4** para redes. ✅ **ProRes 4444 (.mov) con transparencia**, pensado para **importar a DaVinci** como capa. ✅ **WebM (VP9) con transparencia** para el navegador.
- ✅ Render por **línea de comandos** (`npx remotion render`), por **API de Node** (`@remotion/renderer`, para lotes y servidores locales), en la **nube** (AWS Lambda, Vercel, etc.; ❔ no recomendado por ahora: cuesta y requiere cuenta AWS).
- ✅ **`@remotion/player`**: la misma animación se puede **incrustar en una web React** (por ejemplo `JNGUITARRA_V2`) con controles de reproducción, sin exportar video.

## 3. Cómo trabajamos (reglas para Claude)
1. **Al empezar:** leer este archivo, `CLAUDE.md` y `HOJA_DE_RUTA.md`. Para escribir código Remotion, cargar la skill **`remotion-best-practices`** (router) y luego la que corresponda (`remotion-markup`, `remotion-captions`, `remotion-render`…).
2. **Primero vista previa, no render:** abrir `npx remotion studio` y dejar que Juan mire. Solo se renderiza si Juan lo pide explícitamente ("renderizá", "exportá").
3. **Aprobación en tabla** de títulos, etiquetas, CTA y textos antes de ponerlos en un video (regla de Juan, vale también acá).
4. **No agregar nada que Juan no pidió** (música, efectos, textos, links). Si se ve algo útil, se pregunta.
5. **No pisar cambios de Juan** hechos fuera de la conversación en el código.
6. **Los videos originales (`CRUDOS/`) no se tocan.** Todo se genera como archivo nuevo.
7. **Nunca duplicar teoría musical:** los datos de acordes, escalas y tríadas salen de `MOTOR_TEORIA` (ver `INTEGRACION_APPS.md`).
8. **Una plantilla = un componente + un esquema Zod + un `defaultProps` inline** en `Root.tsx`. Nombre de cada composición en CamelCase sin espacios.
9. Comprobar siempre con `npm run lint` (eslint + tsc) antes de dar algo por terminado.
10. Al terminar una tanda: actualizar el estado en `HOJA_DE_RUTA.md` y anotar decisiones.

### Comandos
```
npx remotion studio                      # vista previa (puerto 3000)
npx remotion render <IdComposicion> <salida.mp4>      # render (solo si Juan lo pide)
npx remotion still <IdComposicion> <salida.png>       # imagen fija
npx remotion add @remotion/<paquete>     # instalar paquetes con la versión correcta
npm run lint                             # eslint + tsc
```
- Transparencia para DaVinci: `npx remotion render --image-format=png --pixel-format=yuva444p10le --codec=prores --prores-profile=4444 <Id> out/overlays/<nombre>.mov`.
- La primera vez que se renderiza o se abre el Studio, Remotion puede **descargar un Chrome sin interfaz**: con la conexión lenta de Juan puede tardar. Avisar antes.

## 4. Estructura de carpetas (objetivo)
Se crea cada carpeta **cuando se usa por primera vez** (regla de Juan: no crear por adelantado).
```
remotion/                    proyecto Remotion (tiene su propio git)
├─ CLAUDE.md                        ficha corta para Claude
├─ GUIA_REMOTION.md                 esta guía
├─ HOJA_DE_RUTA.md                  fases, catálogo de plantillas y estado
├─ INTEGRACION_APPS.md              flujo entre apps y video
├─ referencias/                     imágenes de referencia de estilo (hoy en la raíz: mover con permiso)
├─ .claude/skills/                  las 12 skills oficiales de Remotion
├─ public/                          archivos que usan los videos (se citan con staticFile)
│  ├─ marca/                        logo, QR, sellos
│  ├─ fuentes/                      tipografías locales
│  ├─ audio/                        música y efectos de sonido (solo los que Juan apruebe)
│  └─ clips/                        clips de prueba cortos (no los largos)
├─ datos/                           JSON de entrada de las plantillas
│  ├─ motor/                        copia de solo lectura de MOTOR_TEORIA/data (con script de sincronización)
│  ├─ diagramas/                    diagramas exportados desde DIAGRAMAS_MASTIL
│  ├─ planes/                       planes de reels (mismo formato que reels)
│  └─ subtitulos/                   subtítulos en formato Remotion
├─ scripts/                         conversores y lotes (transcripción→captions, render por lotes, sincronizar datos)
├─ src/
│  ├─ index.ts · Root.tsx           registro de composiciones, organizadas en carpetas del Studio
│  ├─ marca/                        tema: colores, tipografías, medidas (única fuente del estilo)
│  ├─ componentes/                  piezas reutilizables: Titulo, Cta, Marquesina, Subtitulos, Mastil, Compas…
│  ├─ plantillas/                   videos completos armados con las piezas: Reel, Intro, Outro, Leccion…
│  └─ utilidades/                   funciones chicas (tiempos, captions, formatos)
└─ out/                             renders temporales (fuera de git); lo definitivo va a la carpeta de destino
```
**Dónde va lo terminado:** reels → `EXPORT/REELS/<título exacto>.mp4`; capas con transparencia → `out/overlays/`; imágenes fijas (carruseles) → `MARKETING/flyers-carruseles/` **solo con aprobación de Juan**.

## 5. Convenciones de código
- Español en nombres de carpetas, comentarios y textos; los comentarios explican el **porqué**.
- Un archivo, una responsabilidad (~200 líneas).
- **Estilo de marca en un solo lugar:** `src/marca/tema.ts` con la paleta jnguitarra (`#0B0F19` fondo, `#1B1F2B` superficie, `#23202A` suave, `#FF7A1A` naranja, `#FF9B33` naranja 2, `#F5F5F5` texto, `#A0A7B4` texto 2). Ninguna plantilla define colores propios.
- **Tipografías:** la web usa **Montserrat** (títulos), **Inter** y **Manrope**; los reels actuales usan Calibri (subtítulos), Segoe UI y Verdana (títulos y CTA, por parecerse a su referencia). ❔ **Decisión pendiente de Juan:** unificar con Montserrat/Inter para que video y web coincidan. Hasta decidir, replicar la estética actual de los reels.
- `useCurrentFrame()` en el componente más chico que lo necesita; `fps` siempre desde `useVideoConfig()`; tiempos en segundos × `fps`.
- Animaciones inline con `interpolate()` + `Easing`; `scale`/`translate`/`rotate` en vez de `transform`.
- `defaultProps` **inline** en `<Composition>` (el Studio los guarda de vuelta).
- Props tipadas con `type`, no `interface`.

## 6. Cómo pedirlo (Juan)
- "Armá la plantilla del título con etiqueta, como mi reel."
- "Hacé el CTA de CHACARERA con esta frase."
- "Animá el mástil con la tríada de Do mayor en las tres posiciones."
- "Generá los 6 reels de `vivo 1` con Remotion, con los mismos planes."
Claude responde con una **tabla de aprobación** (textos, tiempos, colores) y abre el Studio para que lo veas antes de renderizar.

## 7. Riesgos y límites conocidos
- **Sin GPU NVIDIA:** nada de transcripción de Remotion; el render es por CPU (más lento, pero funciona).
- **Conexión lenta:** descargas grandes (Chrome headless, modelos) pueden tardar horas. Avisar antes de arrancarlas (pasó con Whisper `medium`).
- **Videos largos de 1,3 GB:** no se incrustan enteros en Remotion. Primero se recorta el clip (ffmpeg, `reels`) y se trabaja con ese clip.
- **Rutas con espacios y acentos** (`ESCUELA DE GUITARRA`): ya funcionan, pero entrecomillar siempre.
- **Dos sistemas conviviendo:** `reels` (ffmpeg) sigue siendo el que produce los reels **hasta que una plantilla Remotion lo iguale** y Juan lo apruebe. Ver `HOJA_DE_RUTA.md`.
- **Seguridad:** las skills instaladas "corren con los permisos del agente" (aviso del instalador); son del repositorio oficial. No pegar claves en el chat.
