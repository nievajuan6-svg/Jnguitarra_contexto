# Integración: del código de tus apps a tus videos

La idea de Juan: **que lo que ya existe en sus apps (diagramas de mástil, motor de teoría, QUINT, bombo, metrónomo) alimente los videos**, sin volver a dibujar ni a escribir teoría a mano.
Guía técnica: `GUIA_REMOTION.md` · Pasos y pruebas: `HOJA_DE_RUTA.md`.
Se hizo después de leer las fichas de `APPS/`, `MOTOR_TEORIA/`, `DIAGRAMAS_MASTIL/`, `BOMBO/` y `QUINT/` (2026-11-01).

## Qué hay en las apps y cómo sirve para video
| Pieza | Qué es hoy | Qué se puede reutilizar | Estado de los datos |
|---|---|---|---|
| **`MOTOR_TEORIA/data/`** | JSON de teoría: `chord-formulas`, `chord-shapes` (calidades por intervalos), `scale-catalog` (50 escalas con grados y fórmula, incluye pentatónicas y blues), `intervals`, `progression-grammar`, `top-progressions` (334 progresiones, de 1.410 standards de jazz) y **`triadas-juego.json`** (las 12 tonalidades mayores con escala, **campo armónico completo**: grado, número romano, nombre, calidad y notas; más el solfeo `C→Do`) | **Fuente de verdad de la teoría.** Remotion la lee y **nunca define teoría propia** | `triadas-juego.json` es **borrador pendiente de revisión de Juan** |
| **`DIAGRAMAS_MASTIL/`** | App web (JS en el DOM) para dibujar acordes, escalas y posiciones en el mástil y bajarlos en PNG. Sus estilos también los usa Machete Modal | La **estética** del mástil y la lógica de colocar notas. **Hoy no exporta datos** (solo PNG) | Falta un "exportar para video" (ver Nivel 2) |
| **`QUINT/`** | Círculo de quintas (publicada en `/apps/quint`). **No hay código fuente**, solo el JS ya armado; **no se toca** | Su aspecto como **referencia visual**. Los datos del círculo salen del motor | Referencia visual, sin tocar |
| **`BOMBO/`** | Metrónomo de bombo legüero: chacarera, zamba, vidala, cueca, chaya, con patrón editable | Los **patrones de golpes** (agudo/grave) para animar rasgueos | Los patrones están dentro de `bombo.js`, no en JSON |
| **`BUBBLETRONOME/`** | Metrónomo de burbujas-célula, hasta 5 "cometas" con compás propio | Su estética de burbujas para un pulso visual | Beta, sin publicar |
| **`GENERADOR_CONTENIDO/panel-guitarra`** | Panel local (`localhost:3210`) de organización y contenido | Posible **panel de control** de renders (Nivel 3) | Uso local |
| **`MACHETE_MODAL/`** y `lector-partituras/` | Temas armónicos y partituras en formato v2 | Progresiones y compases animables (futuro) | En desarrollo |
| **`MARKETING/flyers-carruseles/`** | Flyers y miniaturas anteriores de Juan | Solo como referencia: Juan descartó varios de esos estilos y los carruseles hoy se arman en `editor` | Imágenes |
| **`MARKETING/DAVINCI/LUT_JNGuitarra`** | LUT de color de Juan | Remotion puede aplicar un `.cube` (a verificar el formato) | A confirmar |

## Principios
1. **Las apps son la fuente de verdad; Remotion consume.** Una plantilla de video **nunca** inventa acordes, escalas ni ortografía: los pide al motor (decisión de Juan del 14/10/2026, ADR-003 de `APPS/docs/decisiones/`). Si falta algo, se agrega **al motor**, con su proceso de chequeo, no al video.
2. **No se toca ninguna app sin permiso.** `APPS/` es un repo con respaldo en GitHub y con un camino de publicación a la web (`publicar-en-web.mjs`); un cambio ahí puede llegar a la web. Cualquier modificación a una app se **propone**, se aprueba y se hace en su propia carpeta siguiendo su `CLAUDE.md`.
3. **Copia de solo lectura, no un enlace.** Remotion trabaja con una **copia** de los JSON en `datos/motor/` generada por un script (`scripts/sincronizar-datos`) que anota fecha y huella. Así el proyecto de video no se rompe si se reordena `APPS/`, y se ve cuándo los datos cambiaron.
4. **QUINT no se toca.** Se usa solo como referencia de cómo se ve.
5. **Un formato de datos con versión** para todo lo que viaje entre apps y video (ejemplo abajo), así se puede evolucionar sin romper.
6. **Todo lo que dice un video lo aprueba Juan** (tabla de aprobación), aunque salga de un dato.

## Niveles de integración (de más fácil a más ambicioso)
### Nivel 1 · Hoy, sin tocar ninguna app
Remotion lee la copia de `MOTOR_TEORIA/data/*.json` y dibuja.
- **Campo armónico y círculo de quintas:** salen directo de `triadas-juego.json` (tonalidades, grados, notas y solfeo).
- **Mástil con tríadas:** las notas vienen del motor (por ejemplo Do-Mi-Sol); el **mapeo a cuerdas y trastes** (afinación E A D G B E, 24 trastes) es geometría del instrumento y se implementa en el componente `Mastil`. **Hay que contrastarlo con `DIAGRAMAS_MASTIL` en la prueba P4** para que nunca discrepe de la app. Los motivos de las 3 posiciones (T·3·5 / 3·5·T / 5·T·3) ya los dibuja Juan en su pizarrón.
- **Blues y progresiones:** de `progression-grammar` / `top-progressions` y de la forma de 12 compases que enseña Juan.

### Nivel 2 · Exportar desde las apps (requiere aprobar cambios en la app)
Agregar a `DIAGRAMAS_MASTIL` un botón **"Exportar para video"** que descargue un JSON con lo que está en pantalla. Se suelta en `remotion/datos/diagramas/` y Remotion lo anima.
Borrador del formato (**solo propuesta**, sin implementar):
```json
{
  "version": 1,
  "origen": "DIAGRAMAS_MASTIL",
  "tipo": "triada",
  "tonica": "C",
  "calidad": "mayor",
  "afinacion": ["E", "A", "D", "G", "B", "E"],
  "puntos": [
    { "cuerda": 3, "traste": 5, "nota": "C", "rol": "T" },
    { "cuerda": 2, "traste": 5, "nota": "E", "rol": "3" },
    { "cuerda": 1, "traste": 3, "nota": "G", "rol": "5" }
  ],
  "etiquetas": "rol"
}
```
Haría falta: leer `diagramas-mastil.js`, agregar el botón, probar, **y publicar con `publicar-en-web.mjs`** (vista previa primero). Cuidado: `estilos.css` lo comparte Machete Modal.
Lo mismo para **BOMBO** (exportar el patrón de golpes) cuando se quiera animar rasgueos.

### Nivel 3 · Un panel con botón "Crear video"
Un servicio local de Node (`@remotion/renderer`) que, desde el panel de `GENERADOR_CONTENIDO` o una página propia: elige la plantilla, carga el JSON (de una app o de un plan de `reels`), muestra la **tabla de aprobación** y deja el `.mp4` en `EXPORT/REELS` con el título exacto. Encaja con el flujo actual: el plan JSON de un reel ya es la "receta".

### Nivel 4 · La web
`@remotion/player` dentro de `JNGUITARRA_V2`: las animaciones didácticas pueden verse **sin exportar video**, con controles, dentro de un curso o de una herramienta. **Toca la web:** solo con pedido de Juan, por el camino de `publicar-en-web` y respetando `docs/reglas/` del proyecto.

## La app de marcas (decisión de Juan, 2026-11-01)
**Problema:** el sistema no puede "reconocer" lo que Juan toca; hay que **declararlo**. Los acordes y su forma se pueden declarar (motor + `DIAGRAMAS_MASTIL`), pero falta la forma más exacta de decir **cuándo** cambia cada cosa.
**Decisión:** Juan va a armar **una app lo más sencilla posible, solo para esta tarea**: reproducir un clip y **marcar a mano los momentos** (cambio de acorde, inicio de una animación). La salida es un JSON que Remotion usa para sincronizar los gráficos.

### Cómo sería (borrador, a definir en la Sesión E del plan)
- **Una sola página** (HTML + JS, sin instalar nada, que funcione sin internet), como las apps de `APPS/`. Se abre desde el navegador.
- **Entrada:** el clip (se elige desde la PC, no se sube a ningún lado) y, opcionalmente, la tonalidad para mostrar los acordes de su campo armónico como botones (los toma de `triadas-juego.json`).
- **Controles mínimos:** reproducir/pausar (barra espaciadora), retroceder/avanzar 1 s, velocidad 0,5× / 0,75× / 1×, **una tecla por acorde** (1 a 7 = grados del campo armónico), una tecla para una **marca de animación** genérica, deshacer la última marca.
- **Lista de marcas** con el tiempo y el acorde, editable (corregir un tiempo, cambiar un acorde, borrar) y clic en una marca para saltar a ese momento.
- **Salida:** un JSON (formato versionado, ejemplo abajo) que se guarda en `remotion/datos/lineas-de-tiempo/<video>.json`.
- **Ayuda opcional:** una "pre-marcación" con los acordes que Juan dice en voz alta (sacados de la transcripción, con la hora de cada palabra) que él corrige, en vez de partir de cero.
- **No hace:** no reconoce audio, no genera video, no toca otras apps ni la web.

### Formato de la línea de tiempo (versión 1, **borrador**)
```json
{
  "version": 1,
  "video": "vivo 1.mp4",
  "inicio": "07:22.0",
  "tonalidad": "C-mayor",
  "marcas": [
    { "t": 2.4, "tipo": "acorde", "acorde": "C", "forma": "tonica-cuerda-5" },
    { "t": 5.0, "tipo": "acorde", "acorde": "F", "forma": "tonica-cuerda-4" },
    { "t": 7.4, "tipo": "animacion", "nombre": "mostrar-mastil" }
  ]
}
```
Los tiempos son **relativos al clip** y las notas de cada acorde **no se guardan acá**: salen del motor.

### Dónde viviría la app
- **Al principio:** en `remotion/herramientas/marcador/` (junto a Remotion), sin tocar `APPS/`.
- **Más adelante, si Juan quiere:** pasarla a `APPS/` con su `CLAUDE.md`, su `ESTADO.md` y una entrada en `catalogo.json`, siguiendo las reglas de ese repo. **Eso se decide con Juan; no se hace sin su aprobación.**

### Orden de uso previsto
1. **Reels** (clips cortos): marcar 5–10 cambios en cada uno. Es el lugar ideal para probar y pulir.
2. **Videos de cursos más largos:** el mismo JSON con muchas marcas, dividido en tramos. Más adelante se evalúa pre-marcar con la voz o con la guía de la clase para no marcar a mano durante 20 minutos.

## El flujo con lo que ya existe (reels)
```
vivo largo (CRUDOS) ──ffmpeg──▶ clip ─┐
transcripción (faster-whisper) ───────┼─▶ [Remotion] ─▶ EXPORT/REELS/<título>.mp4
plan JSON del reel (reels) ─────┘      ▲
datos del motor / diagramas de las apps ─────┘ (animaciones didácticas)
```
- La transcripción de `faster-whisper` ya trae **tiempo por palabra**: un conversor chico la pasa al formato de subtítulos de Remotion (sin GPU).
- Los planes de `reels/trabajo/*/planes/*.json` pueden **alimentar directamente** las plantillas de Remotion cuando lleguemos a la Fase 2.

## Riesgos y cuidados
- **Duplicar teoría** (peor error posible): se evita leyendo siempre del motor.
- **Datos en borrador:** `triadas-juego.json` está pendiente de revisión; las animaciones que lo usen son **de prueba** hasta que Juan lo confirme.
- **Divergencia visual** entre la app y el video: se resuelve con la comparación de la prueba P4.
- **Rutas absolutas en la PC de Juan** y `APPS` con su propio git: no mezclar repos; la copia de datos es explícita y con fecha.
- **Dependencias de las apps:** ninguna app importa a Remotion ni viceversa; el contacto es solo a través de archivos JSON.
