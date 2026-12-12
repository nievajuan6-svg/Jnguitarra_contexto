# Hoja de ruta: de cero a una biblioteca de plantillas de video

Para Juan y para Claude. Se va armando **de a poco**: una fase por vez, cada pieza con su aprobación.
Guía técnica: `GUIA_REMOTION.md` · Flujo entre apps: `INTEGRACION_APPS.md` · Reels actuales (ffmpeg): `../reels/GUIA_REELS.md`.

> ## ⚠ Orden vigente: `docs/PLAN_REMOTION.md` (aprobado por Juan el 2026-11-01)
> Esa hoja manda sobre el **orden de las fases** de abajo. Esta hoja conserva el catálogo de plantillas y el plan de pruebas P1–P8. Lo que cambió:
> - **Motor compartido con el EDITOR_IA:** las animaciones usan los mismos componentes y la misma forma de editar (Estilo A por defecto, B disponible; Montserrat + Calibri). **Regla: todo componente nuevo del editor es animable.**
> - **El mástil va AL FINAL** (Fase 7): diagramas de acordes, diapasón de 12/24 trastes con puntos que se mueven y una **segunda app propia, "Editor de animaciones del mástil"** (decisión de Juan, 2026-11-01). Primero van los textos y el panel.
> - **Panel propio tipo editor** (vista previa de la animación sola; opción **"Sobre un video ya editado con Kinocut"**, exportando solo la capa o el video final; ver `docs/PLAN_REMOTION.md` §7b), con Biblioteca de favoritos y más usados.
> - **Tamaños:** 16:9 (1920×1080), 1:1, 9:16 y 4:5. **DaVinci gratuito:** capas ProRes 4444 con transparencia + 2–3 plantillas Fusion simples.
> - Nuevo orden: 0 verificación y prueba de concepto → 1 motor compartido y movimiento → 2 panel → 3 marca y reels → 4 marca YouTube/cursos → 5 más gráficos didácticos → 6 plantillas DaVinci → **7 mástil (componentes + segunda app + sincronizado)** → 8 flujo entre apps.

**Estado:** `[ ]` pendiente · `[~]` en curso · `[x]` hecho y aprobado por Juan.

## Fases
**Fase 0 · Base** — `[x]`
- Proyecto Remotion (plantilla blank) creado en `remotion`, `npm run lint` sin errores.
- 12 skills oficiales instaladas en `.claude/skills/`.
- Guías escritas (esta carpeta). Chrome sin interfaz para renders **descargado** (2026-11-01, `npx remotion browser ensure`). Pendiente de esta fase: abrir el Studio por primera vez `[ ]`.

**Fase 1 · Marca y reemplazo de lo que hoy hace ffmpeg** — `[ ]`
- `src/marca/tema.ts` con la paleta jnguitarra y las tipografías (decisión pendiente, ver abajo).
- Piezas: **Título con etiqueta**, **CTA** (REGALO · CHACARERA · MAGIA · ZAMBA), **Marquesina JNGuitarra.com**, **Subtítulos** de 2–3 palabras.
- Criterio de éxito: que el resultado sea **igual de bueno o mejor** que lo que sale hoy de `reels` (compararlo cuadro a cuadro).

**Fase 2 · Reel completo en Remotion** — `[ ]`
- Reel = clip + barras negras 1:1 + subtítulos animados + título + CTA + marquesina, **dirigido por un plan JSON** (mismo formato que `reels`).
- Render de varios reels en lote.
- Hasta que Juan apruebe la paridad, **`reels` sigue siendo el que produce los reels**.

**Fase 3 · Intros, outros y piezas de marca** — `[ ]`
- Intro/outro de 3–5 s, cortinas y transiciones, tarjeta "Video completo en YouTube", numeración de clases/capítulos, barra de progreso.
- Versión con **transparencia** (ProRes 4444) para usar como capa en DaVinci.

**Fase 4 · Animaciones didácticas desde las apps** — `[ ]`  (**lo que más diferencia a la escuela**)
- Mástil animado (acordes, tríadas, escalas), campo armónico, círculo de quintas, blues de 12 compases, patrones de rasgueo/bombo, metrónomo visual.
- Los datos salen de `MOTOR_TEORIA`; la imagen se parece a las apps.

**Fase 4b · App de marcas y animaciones sincronizadas con lo que Juan toca** — `[ ]`  (decidida el 2026-11-01)
- Una app mínima de Juan para **marcar los cambios de acorde sobre el clip** y exportar una línea de tiempo en JSON (detalle en `INTEGRACION_APPS.md`).
- Animaciones **lindas** que reaccionan a esos tiempos: acorde que se ilumina, puntos del mástil que se desplazan con suavidad, resplandor naranja de la marca, trazos dibujados a mano para señalar, números de grado que aparecen al ritmo. Cada estilo se muestra en el Studio y se aprueba antes de usarlo.
- Primero con **reels**; después, con los videos de **cursos más largos**.

**Fase 5 · Flujo entre apps** — `[ ]`
- "Exportar para video" desde `DIAGRAMAS_MASTIL` (y otras apps), con aprobación de Juan para tocarlas y publicarlas.
- Un panel local con botón "Crear video" que elige plantilla + datos y deja el mp4 en `EXPORT/REELS`.

**Fase 6 · Imágenes fijas y web** — `[ ]`
- Carruseles de Instagram y portadas con `<Still>` (usando las plantillas de `MARKETING/flyers-carruseles`).
- `@remotion/player` dentro de `JNGUITARRA_V2` (animaciones didácticas dentro de cursos o herramientas). **Toca la web: solo con pedido y aprobación explícitos.**

**Fase 7 · Extras a evaluar (sin compromiso)** — `[ ]`
- Cortar silencios automáticamente de los largos, zooms/reencuadres a la guitarra, aplicar el LUT de DaVinci, visualizador de audio, audiogramas para clips solo-audio.

## Catálogo de plantillas
| Plantilla | Para qué | Datos de entrada | Fase | Estado |
|---|---|---|---|---|
| `Titulo` (etiqueta + caja oscura) | Abrir cada reel | etiqueta, título | 1 | `[ ]` |
| `Cta` | Cierre con palabra clave | palabra (REGALO/CHACARERA/MAGIA/ZAMBA), 2 líneas | 1 | `[ ]` |
| `Marquesina` | Web en todos los reels | texto (JNGuitarra.com) | 1 | `[ ]` |
| `Subtitulos` | 2–3 palabras, con palabra activa resaltada | captions (`transcripcion → Remotion`) | 1 | `[ ]` |
| `Reel` | Reel completo en 1:1 | plan JSON + clip | 2 | `[ ]` |
| `Intro` / `Outro` | Marca al empezar/cerrar | texto, curso | 3 | `[ ]` |
| `Transicion` | Entre clips o escenas | tipo | 3 | `[ ]` |
| `Capitulo` / `NumeroClase` | Series y cursos | número, título | 3 | `[ ]` |
| `TarjetaYoutube` | "Video completo en YouTube" | texto | 3 | `[ ]` |
| `Mastil` | Mástil animado: acorde, tríada, escala | notas, tonalidad, posiciones | 4 | `[ ]` |
| `CampoArmonico` | Los 7 acordes de una tonalidad | tonalidad (del motor) | 4 | `[ ]` |
| `CirculoQuintas` | Tonalidades y vecinas IV–V | tonalidad (del motor) | 4 | `[ ]` |
| `Blues12` | 12 compases con cursor | tonalidad, tempo | 4 | `[ ]` |
| `PatronRasgueo` | Chacarera/zamba: agudo-grave | patrón, compás, tempo | 4 | `[ ]` |
| `MetronomoVisual` | Pulso visible | tempo, compás | 4 | `[ ]` |
| `Resaltado` | Círculo/subrayado sobre lo que se dice | texto, momento | 4 | `[ ]` |
| `AcordesSincronizados` | Gráficos (nombre del acorde, mástil, grado) que cambian con lo que toca Juan | línea de tiempo JSON (de la app de marcas) | 4b | `[ ]` |
| **App `Marcador`** (app de Juan, aparte de Remotion) | Marcar cambios de acorde sobre el clip y exportar el JSON | clip + tonalidad | 4b | `[ ]` |
| `Carrusel` (Still) | Diapositivas de Instagram | textos, imágenes | 6 | `[ ]` |
| `Portada` (Still) | YouTube / cursos | texto, imagen | 6 | `[ ]` |

## Plan de videos de prueba
> **Versión detallada, paso por paso y por sesión (para retomar sin explicar nada): `docs/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md`.** Esta tabla es el resumen.

Cada prueba verifica **una** capacidad con material real. Se hacen en orden; **ninguna se renderiza ni se publica sin la aprobación de Juan** (tabla de textos antes de arrancar). Todas en `1080×1080`, salvo aclaración, y **sin música ni efectos de sonido** (regla de Juan: no agregar nada sin pedirlo).

| # | Prueba | Qué comprobamos | Datos / material | Resultado esperado | Complejidad |
|---|---|---|---|---|---|
| **P1** | **Marca**: título, CTA y marquesina | Que Remotion iguale el diseño actual de `reels`; que el Studio y el render funcionen en esta PC (incluye la descarga de Chrome) | El reel *Los 3 acordes más importantes* (textos de su plan) | Imagen fija + 5 s de capa transparente (`.mov` ProRes 4444) para probar en DaVinci | Baja |
| **P2** | **Reel con subtítulos animados** | Convertir la transcripción de `faster-whisper` al formato Remotion; resaltar la palabra que se dice; tiempo de render por CPU | Clip del vivo 1 (07:22–07:53, 31 s, recortado con ffmpeg) + `reels/trabajo/vivo-1/transcripcion_small_clips.json` | Mismo reel que ya existe, hecho en Remotion, para comparar lado a lado | Media |
| **P3** | **Campo armónico de Do mayor** | Animación **dirigida por datos del motor**: los 7 acordes con número romano y notas (Do-Mi-Sol), destacando I · IV · V | `MOTOR_TEORIA/data/triadas-juego.json` (`C-mayor`) | 15–20 s que acompañen el reel "Los 3 acordes más importantes" | Media |
| **P4** | **Tríada en el mástil** | Componente `Mastil` (6 cuerdas, trastes, puntos con T·3·5) y las 3 posiciones de Do mayor que Juan dibuja en su pizarrón ("T35 / 3 5 T / 5 T 3") | Notas Do-Mi-Sol (del motor) + afinación estándar E A D G B E; compararlo con `DIAGRAMAS_MASTIL` | 20 s con los puntos apareciendo y moviéndose de una posición a otra | Media-alta |
| **P5** | **Blues de 12 compases con cursor** | Animación sincronizada con el tiempo: 12 casillas con los acordes C F C C / F F C C / G F C G y un cursor que avanza a un tempo elegido | `top-progressions.json` / `progression-grammar.json` + la forma que Juan enseña (reel *Improvisar un Blues*) | 28,8 s a 100 bpm (2,4 s por compás; a 80 bpm serían 36 s), transponible a otras tonalidades | Media |
| **P6** | **Círculo de quintas** | Ver I con IV a su izquierda y V a su derecha (el "por qué" de 1-4-5) | Las 12 tonalidades de `triadas-juego.json` (orden del círculo). Referencia visual: QUINT | 15–20 s | Media |
| **P7** | **Carrusel de Instagram** (imágenes fijas) | Que `<Still>` genere 3 diapositivas 1080×1350 con la estética de la marca (hoy los carruseles se arman en `EDITOR_IA`; esta prueba queda como opción) | Contenido: "Los 3 acordes más importantes" | 3 PNG para mirar (no se guardan en la carpeta de marketing sin aprobación) | Baja |
| **P8** | **Patrón de rasgueo de chacarera** | Animar "agudo, grave, grave" en compás de 3 (como en los reels 9 y 10) | **Falta definir los datos**: los patrones están dentro de `BOMBO/bombo.js`, no en un JSON. Hay que leerlos con Juan | 15–20 s con la rejilla y los golpes resaltándose | Media-alta (después de definir los datos) |

**Orden recomendado:** P1 → P2 → P3 → P4 (las cuatro primeras alcanzan para sentir todo el potencial) → P5 → P6 → P7 → P8.
**Primera sesión de prueba sugerida:** P1 y P3 (rápidas y vistosas). **Segunda:** P2 y P4.

### Cómo evaluamos cada prueba
- ¿Se ve bien en pantalla de celular (texto grande, contraste)? ¿Respeta la paleta y la tipografía?
- Comparación con lo existente (P1, P2) y con las apps/diagramas de Juan (P4).
- **Tiempo de render por CPU** y peso del archivo (anotarlos acá).
- ¿Cuánto se reutiliza del componente para otra tonalidad o video? (la señal de que vale la pena).
- Juan marca ✅ aprobada / ✏️ cambiar / ❌ descartada.

## Decisiones pendientes de Juan
1. ~~**Tipografía:**~~ **Resuelta (2026-11-01):** la del EDITOR_IA (Montserrat + Calibri). Preguntas vigentes en `docs/PLAN_REMOTION.md` §12.
2. **Logo, QR y sellos** de la marca para intros y cierres: ¿dónde están los archivos? (hay `QR SKOOL.png` en `03_SKOOL_MINICURSOS`, pero Skool se cerró.)
3. **Mover las dos imágenes de referencia** (`CTA referencia.png`, `REFERENCIA TITULO VIDEOS.png`) a `remotion/referencias/`. (Los nombres de archivo no cambian; los menciona `reels`.)
4. **Respaldo:** `remotion` ya tiene su propio git; ¿lo subimos como repo privado en GitHub (como `APPS_BACKUP`)?
5. **Sonido:** ¿las animaciones didácticas llevan un clic de metrónomo? Hoy no se agrega ninguno.
6. **Qué videos de prueba** y en qué orden (propuesta arriba).
8. **App de marcas:** ¿vive primero en `remotion/herramientas/marcador/` (propuesta) o directamente en `APPS/`? ¿Qué teclas prefiere para marcar?
7. **LUT de DaVinci** (`MARKETING/DAVINCI/LUT_JNGuitarra`): ¿lo aplicamos en Remotion también?

## Registro
- 2026-11-01 · Fase 0: proyecto, skills y guías. Plan de pruebas definido, sin renderizar nada todavía.
