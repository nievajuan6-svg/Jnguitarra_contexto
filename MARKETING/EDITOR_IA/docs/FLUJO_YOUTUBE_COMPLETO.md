# Video de YouTube ya cortado por Juan → batería completa de contenido
estado: vigente · actualizado: 2026-12-10

Es la tarea más compleja y la más importante (Juan, 10/12/2026). Primer caso completo: **Chacarera trunca / Chacarera del Pensador**, en `CRUDOS/CHACARERA TRUNKA/`.
Juan entrega el video ya cortado en DaVinci (`.fcpxmld` + `.drt`). **Los cortes no se tocan.**

## Qué se entrega (Juan quiere todo esto)
| # | Pieza | Dónde queda | Modelo |
|---|---|---|---|
| 1 | Subtítulos, editables en el Studio y después `.srt` | `CRUDOS/<video>/…-subtitulos-final.srt` | `REMOTION_STUDIO/src/chacarera/Subtitulos.tsx` |
| 2 | Animaciones sobre el video, editables en el Studio | `REMOTION_STUDIO/src/<video>/` | `src/chacarera/` |
| 3 | Cada animación en `.mov` transparente + `SOLO-ANIMACIONES.fcpxml` (render **solo cuando lo pide**) | `CRUDOS/<video>/animaciones/` | ver «DaVinci» |
| 4 | Texto de YouTube: títulos, texto de miniatura, descripción con link con utm, capítulos, etiquetas, comentario fijado | `CRUDOS/<video>/YOUTUBE_<video>.txt` | el de chacarera |
| 5 | Portada de YouTube, portada de la comunidad, flyer de Instagram, flyer de historia | `editor/proyectos/*.json` (editables en Imágenes, con fotogramas HD para cambiar) + PNG en `CRUDOS/<video>/portadas/` | `portada-youtube-chacarera-trunca.json`, `portada-comunidad-…`, `flyer-instagram-…`, `flyer-historia-…` |
| 6 | 2 carruseles hechos con los gráficos de las animaciones, un concepto cada uno | `editor/proyectos/` | `carrusel-chacarera-golpe-que-no-se-toca.json`, `carrusel-chacarera-sutilezas.json` |
| 7 | 3 shorts cortados del video, con título y cierre, en **un solo proyecto y un solo `.fcpxml`**, con **5 minutos o más** de espacio entre uno y otro | `CRUDOS/SHORTS <video>/paquete_davinci/` | `video/planes/shorts-chacarera-trunca.py` |
| 8 | 3 reels **nuevos** para Instagram (se graban aparte, no salen del video), cargados en Guion | `guion/reels-instagram-<fecha>/` | `reels-instagram-2026-12/armar.py` |

## Gráficos: lo que Juan aprobó y corrigió
- **Acordes = DIAGRAMAS editables del editor de Videos, no Remotion ni PNG (Juan, 12/12/2026).** Cada vez que habla de acordes va un diagrama (clip del modo Diagramas) con los acordes estimativos, y debajo del cifrado si está en pantalla. Cómo y con qué herramienta: `edicion/CLAUDE.md` § «Reglas de Juan para el editor de Videos».
- Solo lo que muestra algo que se está enseñando (regla del `CLAUDE.md` raíz).
- **Mientras toca, diagrama quieto.** Las flechas animadas al pulso no quedan sincronizadas.
- El golpe/chasquido se dibuja con una **X**, no con flecha. Una sola barra entre compases.
- En la montaña de volumen, flechas en vez de palabras.
- Si el cifrado ya está en la imagen del video, **resaltar encima de él** (recuadro naranja sobre los compases), no dibujar otro abajo. Los nombres (INTRODUCCIÓN, ESTROFA, ESTRIBILLO) van dentro del recuadro, sin números de compás, y sin tapar su cara.
- Un solo cartel «ADENTRO», igual en todos lados, justo antes de que entre la voz.
- El volumen se muestra como automatización de un programa de audio y baja recién cuando entra la voz.
- Título apenas se da play. Subtítulo animado del principio: lindo y no muy grande.
- Sin barra de avance (parecía un cuadrado naranja suelto).
- Juan edita en el Studio: doble clic para el texto, arrastrar, achicar y borrar con Delete. Cada gráfico es un `<Interactive.Div>` escrito literal, sin bucles ni listas.

## DaVinci
- **Nunca meter las animaciones dentro del `.fcpxml` que exporta DaVinci:** escribe mal el audio de los cortes superpuestos (tres canales por clip, tiempos cruzados) y al reimportar queda desfasado (10/12/2026).
- Entregar **solo las animaciones**: `python -I herramientas/solo_animaciones.py <carpeta animaciones> <salida.fcpxml>` (desde `REMOTION_STUDIO`).
- Juan: abre su línea de tiempo original → importa `SOLO-ANIMACIONES.fcpxml` → la arrastra a una pista nueva arriba de todo, al principio → «Descomponer en el lugar» si quiere moverlas sueltas.
- Subtítulos: Archivo → Importar → Subtítulo → arrastrar al principio.
- **Sin probar todavía en DaVinci:** el archivo de solo animaciones y el de los shorts. Preguntarle cómo le fue.

## Herramientas (desde `REMOTION_STUDIO`)
- Exportar las animaciones: `node herramientas/exportar_animaciones.cjs . <carpeta>` (entrada: `src/chacarera/exportarEntrada.tsx`; ~30 min las 52).
- Shorts: el plan pasa los minutos del video editado a los de la grabación original; después `video/herramientas/generar_proyecto.py`. Se exporta **desde el editor en el navegador** (los títulos se dibujan ahí). La parte cantada va sin subtítulos de la letra.

## Elegir reels con datos
Mirar antes `METRICAS/datos/meta/publicaciones.json` (Instagram; bajado el 16/11/2026), `METRICAS/datos/reels_exitosos_2026-11-16.md` y las transcripciones de `reels/trabajo/exitosos/`. Lo que respaldó los de diciembre:
| Reel de Juan | Vistas | Qué tiene |
|---|---|---|
| Diagonales del mástil | 440.860 | una idea para ver el diapasón |
| «Qué lindo es tocar la guitarra» | 81.815 (1.226 compartidos) | tocando chacarera, sin explicar |
| Chacarera, swing y brazo | 69.622 | método para el ritmo |
| Mini lección de chacarera | 13.371 (460 guardados) | el golpe imaginario |
| Piedra y camino | 53.243 reproducciones en Facebook, 1.057 en Instagram | enseña un tema entero |
