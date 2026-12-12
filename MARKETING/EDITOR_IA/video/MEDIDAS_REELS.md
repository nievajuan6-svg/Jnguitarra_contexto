# Medidas de los reels reales (para armar las plantillas)

Tomadas de fotogramas de `EXPORT/REELS/09.mp4` y `10.mp4` (editados a mano por Juan, 1080×1080, 30 fps) y de `Los 3 acordes más importantes.mp4` (generado por `reels/scripts/render_reel.py`). Todas las medidas en píxeles del lienzo de 1080×1080.

## Estructura 1:1
Video 16:9 en el centro (y 233 a 846, 608 de alto) y dos barras negras: **arriba (0–233)** y **abajo (846–1080)**.

| Pieza | Dónde | Cómo se ve | Cuándo |
|---|---|---|---|
| **Texto superior** (aviso o CTA) | Barra de arriba, alineado a la izquierda en x≈197; 2 líneas (y≈99 a 191) | Blanco, sans en negrita, **tracking ancho**, ≈44 px. Ej.: "VIDEO COMPLETO EN YOUTUBE", "Comenta CHACARERA / Te envío un curso gratis" | El aviso, de 0 a ~4 s; el CTA, los últimos ~3–5 s. Entra y sale con fundido (~0,4 s) |
| **Título naranja + oscuro** | Abajo a la izquierda **sobre el video**, x≈190, pegado al borde inferior del video (~24 px arriba de y=846) | **Etiqueta**: caja naranja (x 192–398, y≈677–731), texto blanco ≈31 px negrita. **Título**: caja oscura `#29282B` (x 188–688, y≈748–822), texto blanco ≈40 px negrita | Entra a ~0,5 s con fundido, dura ~4 s. En `10` aparece primero la caja oscura y después la etiqueta |
| **Subtítulos** | Barra de abajo, centrados (x=540); caja de texto y≈902–987 | **Calibri negrita ≈100 px**, blanco `#F5F5F5`, 2–3 palabras por vez, minúsculas | Todo el reel. Con marquesina visible suben (0,28 en vez de 0,43 de la barra) |
| **Marquesina** | Barra de abajo, a la izquierda: franja blanca de **411×44**, en (121,938) a (532,981) | **Franja blanca que se desliza de izquierda a derecha (~100 px/s)** sobre el texto "JNGuitarra.com" (negro, negrita, tracking, ≈28 px), que queda **fijo** y solo se ve mientras la franja pasa por encima | Los últimos ~5 s, junto con el CTA |

## Estilo ya cargado en `reels/scripts/estilo.json`
Subtítulos Calibri Bold 100 px `#F5F5F5` (máx. 3 palabras, corte con pausa 0,5 s); título Segoe UI Bold (etiqueta 38 px, título 60–38 px, caja `#23202A`, etiqueta `#FF7A1A`, margen izq. 40, 4,2 s, entrada/salida 0,5 s); CTA Verdana Bold 44–28 px, tracking 3, 3 s; marquesina **estática** (caja blanca con letras vaciadas, Verdana Bold 30 px, abajo a la izquierda).

## Diferencias entre lo hecho a mano y lo generado
- Margen izquierdo del título: a mano ≈190 px; generado, 40 px.
- Marquesina: a mano **se desliza**; generada, **fija**.
- El naranja medido en el video (`#DE7011`) sale algo más oscuro que `#FF7A1A` por el color del video; se toma `#FF7A1A` de la marca.

## Zona de subtítulos
En 1:1 la barra de abajo (y 846–1080) es de los subtítulos (y≈902–987). Ningún gráfico animado debe tapar esa franja salvo la marquesina, que va a la izquierda.
