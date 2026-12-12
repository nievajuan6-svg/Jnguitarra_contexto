# TABLATURA — editor de tablatura para guitarra (ficha de Juan, 2026-11-18)

## Qué es
El **editor de tablatura** de Juan: corre en el navegador (TypeScript + Vite, sin framework) y sirve para **todo tipo de contenido** (clases, tareas, carruseles, flyers, videos). Es propio: se modifica libremente según lo que Juan busque, **con la estética de sus apps** (Diagramas de mástil, Hojas de arreglos). A corto plazo se integra con **Remotion** junto con el resto de sus apps. **Desde el 2026-11-25 se usa dentro de EDITOR_IA (modo TAB, `?integrado=1`; puente al final de `app/app.ts`: mensajes `tab: cargar | png | anim | musicxml | zoom | cambio | listo`; con `body.integrado` la hoja es transparente y de tinta blanca). Tras cambiarla, `npm run app:build`. «Abrir…» también importa partituras de **Sibelius exportadas como MusicXML** (`.mxl`/`.xml`, `app/musicxml.ts`: cuerda y traste del pentagrama TAB, ritmos, silencios, tempo, cifra, repeticiones, barra final, cifrado y marcas de ensayo; importa ligaduras de unión, hammer-on, pull-off, ligados largos, slide, armónico natural y vibrato; no importa bends).** **Ligadura de unión (2026-11-25):** técnica nueva `GuitarTechniqueType.Tie` (token `tie`, tecla U, menú Técnicas): arco entre dos notas de la misma cuerda y el MISMO traste (el ligado `Legato` y el slide siguen pidiendo traste distinto); en la reproducción la nota unida no se vuelve a tocar y la primera suena el tiempo de las dos. Las técnicas que unen una nota con la siguiente (tie, legato, slide) se restauran DESPUÉS de armar toda la partitura (`deserializeScore`), así pueden cruzar la barra de compás. Pruebas: 1061 (`tests/unit/model/tie-serialization.spec.ts`). Referencia de comparación: `MARKETING/EDITOR_IA/refes/Introduccion - Chamame.xml` y su PDF de Sibelius. Todo el texto de la pantalla va en **español**.

## Cómo se abre
`INICIAR_TABLATURA.bat` (abre `http://localhost:5273`; cerrar la ventana lo apaga). La primera vez, o si falta `node_modules`, hace falta `npm install --ignore-scripts` en esta carpeta. El borrador se guarda solo en el navegador (`localStorage 'tablatura-borrador'`).

## Estructura
| Carpeta | Qué hay |
|---|---|
| `app/` | **La aplicación**: `index.html`, `app.ts` (arranque, tema, exportar, archivo), `app.css` (la estética), `exportar.ts` (PNG/SVG) |
| `src/` | El motor del editor (modelo de la partitura, dibujo en SVG, controles, reproducción). `notation/render/svg/` dibuja; `ui/` son los paneles; `config/` el tema. Leer `docs/domain.md` y `docs/code-style.md` antes de tocar la notación |
| `assets/` | Íconos (`img`, `img-dark`), sonidos de guitarra (`samples`, 3,5 MB) y las fuentes Inter y Montserrat (`fuentes`, copiadas de `APPS/_comun/base-web/fuentes`) |
| `demo/data/` | Partituras de ejemplo que usan las pruebas (y sirven para probar a mano desde la consola: `window.__tablatura.reemplazar(score)` solo en desarrollo) |
| `tests/unit/` | 1053 pruebas (`npm test`). `npm run verificar` = tipos + pruebas |

## Cambios del 18/11/2026 (tarde) — lo que manda sobre el resto de esta ficha
La pantalla se rehízo: **barra de menús** (`app/menu.ts`: Archivo, Edición, Nota, Técnicas, Compás, Cifrado, Ver, Ayuda, con submenús), **panel derecho solo de exportar** (con plegado), **cifrado por nota con Ctrl+K** (cuadro arriba de la nota; ya no hay «Cifrado y marcas» en el panel), **modos escritura/selección con Ctrl+N o F2** (`editor.setEditMode`; en selección, clic en el compás lo elige), tempo junto al play/stop, **sin pistas ni otros instrumentos**. Motor nuevo: `layout.noteFontScale` (números grandes), `showClef`, `showTimeSignature`, `showTempo`; barra de cierre por compás (`MasterBar.endBar`: single/double/final, comando `SetBarEndCommand`; **simple por defecto**); en automático los compases se aprietan hasta un 22 % para que entren más por renglón (`score-layout-plan.ts`); la exportación se arma aparte con ancho fijo (`app.ts › imagen`). API: `setChord`, `setBarMark`, `setBarEnd`, `setScoreTempo`, `run`, `selectBar`. Tras cambiar un cifrado/marca/barra la hoja se redibuja (`render()`). Pruebas: 1053. Referencias de tamaño: `PRODUCTO/minitips/Bm7 - B7 - Em7.png` (números ≈ 0,9 de la separación entre cuerdas).

## Qué hace hoy
- Edición con mouse, teclado y toque, deshacer/rehacer, varias pistas y voces, silencios, puntillos, grupos irregulares, técnicas (bending, ligado, deslizamiento, vibrato…), repeticiones, cifra de compás y tempo, reproducción con audio.
- **Estética de las apps**: fondo azul oscuro, naranja de acento, hoja blanca con tinta oscura; **cuerdas continuas y nítidas (nunca punteadas)**, clave **TAB** en negrita en cada línea, números sans-serif con el hueco limpio detrás (las cuerdas se parten donde hay un número), **barra final gruesa** en el último compás.
- **Cifrado** (acordes) arriba de las notas: se escribe en el panel «Cifrado y marcas» después de tocar un pulso (Enter para aplicar, vacío lo borra, se deshace). El motor lo dibuja como en una partitura: raíz y calidad en línea base, **extensión en superíndice** (Bm⁷, F#m⁷⁽ᵇ⁵⁾/D, el bajo `/D` vuelve a la línea base). Está en el modelo (`Beat.chord`, `MasterBar.mark`) y se guarda en el `.tablatura.json`. El espacio de arriba se reserva solo en las líneas que lo usan.
- **Marcas de ensayo** («Ej 1») en caja arriba del compás, y **número de compás** al comienzo de cada línea (opción).
- **Tipografía** del cifrado, las marcas y los títulos: **Imprenta** (Montserrat) · **Partitura** (serif) · **Manuscrita** (Caveat, la misma de Diagramas de mástil). Se cambia en vivo.
- **Disposición**: **compases por línea** (auto, 1–8), **ancho de cada compás** (200–520 px, o automático) y **ritmo arriba del pentagrama** (los palitos cuelgan de las barras, como en los minitips de Sibelius). Todo se recuerda.
- **Exportar** (panel de la derecha): **PNG**, **PNG fondo transparente con dibujo negro o blanco**, **SVG**; título (en la tipografía elegida) y autor a la derecha; **solo un rango de compases** (ej. del 2 al 5): se arma aparte, en una hoja del ancho justo, **cerrada con su barra final** (si los compases tienen muchas notas, la hoja se ensancha hasta que entren en una línea); **tamaño de la imagen**: ajustado al dibujo o lámina de flyer/carrusel 4:5, cuadrado, historia/reel o video 16:9; el tempo («♩ = 120») es opcional y por defecto no sale.
- **Armar lámina…**: la lámina del tamaño elegido con la tablatura encima; se **arrastra** con **cuadrícula de 3 niveles e imán** (se pega a la cuadrícula, a los márgenes, al centro y a los bordes; línea celeste), tamaño del dibujo, fondo/tinta y descarga en PNG (a 1×–4×). Las guías son solo de pantalla.
- Guardar/abrir la tablatura (`.tablatura.json`), **Nueva tablatura (vacía)**, borrador automático en el navegador, panel lateral plegable.

## Opciones del motor (`config.layout`)
`chordRowHeight` (alto de la fila del cifrado; 0 = sin) · `noteSpacing` (1 = normal) · `barsPerLine` (0 = auto) · `rhythmAbove` · `showBarNumbers` · `width` (ancho fijo de la hoja). Las usa `app/app.ts › construirConfig`. En el código: `renderer svg/svg-bar-renderer.ts` dibuja cifrado, marcas, números y barra final; `svg/chord-format.ts` parte el cifrado; la fila reservada vive en `staff/tech-gap-container.ts` y en `track/track-element-skeleton-builder.ts` (**si cambia una, cambiar la otra**: el motor comprueba que la altura predicha coincida); el ritmo arriba espeja las filas con `VoiceBarRhythmContainer.mirrorY`.

## Referencias de Juan (mirarlas antes de tocar la estética)
- `TRABAJO/MATERIAL/ejercicios/Ejercicio Escalas nro 1.png` (y su `.sib`): partitura de Sibelius con títulos «Ej 1», números de compás, TAB en negrita, ritmo con barras.
- `PRODUCTO/minitips/Bm7 - B7 - Em7/Bm7 - B7 - Em7.svg`: **el formato de los minitips**: cifrado (Bm7, B7, Em7, con la extensión en superíndice) **arriba**, **el ritmo con barras gruesas arriba del pentagrama** (palitos que bajan hasta la cuerda), números en Arial negrita de ~1,2 veces el tamaño de la separación, cifra 4/4 en serif, barra final gruesa.

## Pendiente
1. **Script para Remotion** (Juan: «eso al final»): dibujar la tablatura sin pantalla (hoy `app/exportar.ts` lo hace desde el navegador).
2. Probar con Juan el primer uso real: qué se ve distinto de Sibelius (la cifra de compás es grande, no hay tipografía «Opus»), marcas de ensayo y números en distintas disposiciones.
3. Pruebas automáticas de la pantalla (`app/`, hoy comprobada a mano + pruebas de lo puro: `tests/unit/app`).

## Reglas
- **Nada de nombres del código original** en archivos, pantalla ni documentos: la app se llama **TABLATURA**. La licencia MIT del código base exige conservar el archivo **`LICENSE`** tal cual: **no borrarlo ni editarlo**.
- Textos de la interfaz siempre en español (los valores internos que se guardan en los archivos `.json` no se traducen). Si se suma texto nuevo, en español.
- La estética sale de las apps de Juan (`APPS/_comun/base-web/tokens.css`, `HOJAS_ARREGLOS/estilos.css`); no inventar colores.
- **PC primero, web liviana** (regla del 13/11/2026): corre local; nada pesado en Vercel. Si algún día se publica en la web, con `publicar-en-web.mjs`.
- Cada decisión de diseño de Juan se anota en `ESTADO.md`.
