---

> **UN SOLO MOTOR:** esta herramienta no tiene motor propio. Lo musical se lee del motor madre; lo que falte se agrega ahí. Norma: `../../NORMA_DEL_MOTOR.md` (leerla antes de tocar teoría).
tipo: ficha-de-herramienta
area: motor
estado: borrador
actualizado: 2026-11-28
---
# diagramas-de-libros — diagramas de mástil y textos de un libro escaneado → datos del motor

## Qué hace
Toma un **PDF escaneado** (sin texto) y, página por página, saca:
1. **Cada mini-mástil** (grilla de 6 cuerdas y 4-5 casilleros) con sus **puntos** (negros, grises y huecos).
2. Los **títulos** de cada bloque de diagramas («Root in bass», «diminished», «(0,4,6,1)»…) y el **título de la página**.
3. Los **textos explicativos** (OCR local), **unidos por posición** al bloque de diagramas más cercano.

No guarda teoría: solo geometría y texto. **Qué conjunto de notas es cada diagrama lo comprueba `integrar_okazaki.py` contra el motor.**

## Los dos pasos (Python del motor: tiene OpenCV, PyMuPDF y RapidOCR)
```
MOTOR\.venv\Scripts\python.exe -I extraer_diagramas.py <pdf> --paginas 1-167 --salida <carpeta>      # lee el PDF (solo lectura)
MOTOR\.venv\Scripts\python.exe -I integrar_okazaki.py --entrada <carpeta>                            # verifica y escribe en datos/importados/okazaki/
```
`extraer_diagramas.py`: `--sin-ocr` (solo diagramas), `--anotadas` (guarda `pNNN-anotada.png` para mirar a ojo qué detectó; pesan ~1 MB), `--dpi` (200), `--cuerdas` (6). Usar **ruta absoluta** al PDF. ~10 minutos para 167 páginas con OCR.
`integrar_okazaki.py` es del libro de Okazaki (lee `okazaki-conjuntos.json` y `chord-shapes.json`). **Para otro libro:** se copia y se cambian los encabezados que reconoce; la extracción es la misma.

## Cómo comprueba que no inventa (por eso se puede confiar)
- Cada diagrama es un conjunto de notas: con la afinación estándar se calcula su **forma** (`4-7` = mayor, como `shape` de `data/chord-shapes.json`).
- Esa forma tiene que coincidir con la que dice **el título impreso** (`(0,1,2)`, `(0,4,8) + 1`), o con la de **su bloque**, o con el **nombre que el motor le da** («dominant 7» → `dominante7`). Estados: `ok_titulo`, `ok_bloque`, `corregido_a_mano`, `reparado`, `revisar`, `sin_verificar`.
- **Libro de Okazaki completo (167 páginas):** 1.437 diagramas en 53 páginas. 1.179 coinciden con el conjunto impreso en su título, 65 con su bloque, 46 con una forma que el motor conoce, 3 reparados, 1 corregido a mano mirando la imagen (`correcciones-diagramas.json`); 59 son plantillas vacías; **18 para revisar** y 66 sin verificar. Páginas piloto (67, 99, 102, 108, 109): 198 diagramas, 0 para revisar.
- Se probó también la orientación: con la cuerda grave a la izquierda (como dibuja el libro) todos los bloques dan una sola forma; al revés, casi ninguno.

## Convención de salida (la del motor)
`cuerda` 0 = la 1.ª (aguda) … 5 = la 6.ª (como `Mastil.AFINACION`); `traste` = casillero **dentro del diagrama** (1 = el de arriba), **no el traste absoluto**: los diagramas del libro son movibles. Se dibujan con **`Mastil.dibujar`** (`_comun/motor/mastil.js`, el de Diagramas de mástil) como si estuvieran en primera posición. `hojas` = el mismo diagrama en el formato de Hojas de arreglos (`dots["cuerda-traste"]`, mapeo propuesto: negro→negro, blanco→circulo, gris→cuadrado).

## Diagramas de acordes dibujados a mano (Ted Greene)
`extraer_acordes.py` (distinto de `extraer_diagramas.py`): endereza cada diagrama escaneado torcido, mide cuerdas y casilleros y lee puntos y X; `integrar_greene.py` los une con la lectura de la letra (`datos/importados/ted-greene/lectura-pNN.json`), los verifica con el motor y escribe `progresiones-pNN.json` y `hoja-pNN.json` (formato de Hojas de arreglos). Resultado en la hoja 16: 70 de 70 diagramas encontrados; 50 dan exactamente las notas de su símbolo. Ficha del libro: `../../datos/importados/ted-greene/LEEME.md`. No lee letra manuscrita ni los círculos sin pintar. En Ted Greene la X es una nota posible y el círculo sin pintar una nota de melodía posible (no cuerda muteada).

**Clasificador de casillas (2026-12-01):** `clasificador_casillas.py` + `reentrenar_ted_greene.py` (reentrena con todas las hojas corregidas y mide). `extraer_acordes.py` lo usa por defecto (`--sin-modelo` = umbrales) y entrega `circulos`; `integrar_greene.py` los guarda como `melodia`. Pasos y límites: sección «Clasificador reentrenado y próxima extracción» del `LEEME.md` de Ted Greene. Al terminar de corregir cada capítulo nuevo: volver a correr `reentrenar_ted_greene.py`.

**Antes de pasar más páginas de Ted Greene (hoja 25 en adelante):** leer la sección «Lo que aprendimos de las correcciones de las hojas 16 a 24» de `datos/importados/ted-greene/LEEME.md` (casillero 5 casi siempre falso, reentrenar con las 9 páginas, círculos sin pintar y cuerdas al aire sin detectar, «ok» no garantiza). Las hojas 17-24 se detectaron sin usar el clasificador entrenado.

## Regla de Juan (2026-11-29): respetar la rejilla del libro
Cada renglón del libro es un renglón de la hoja digital, con la misma cantidad de casilleros, y **los diagramas vacíos se dejan como en el original** (también los huecos entre progresiones). Nada de reacomodar de a 5. En `integrar_greene.py` se activa con `"rejilla": true` en `lectura-pNN.json`: `rejilla_de()` ubica cada diagrama en su casillero (falla si dos caen en el mismo o si se rompe el orden), cada acorde guarda `fila` y `col`, y `hoja-pNN.json` y el visor (`cajasDe`) dibujan la rejilla completa con los vacíos. Hojas 17-24 hechas así; la 16 sigue con 5 por renglón (pendiente de pasar a rejilla).

## Límites (decirlos siempre)
- Lee **vertical** (cuerda grave a la izquierda, 6 cuerdas). Diagramas horizontales, de 4 cuerdas o con tablatura: no todavía.
- Los **grafos y mandalas** (págs. 86-93, 110-113: nodos unidos por líneas) **no** se leen: son otra clase de dato (nodo = conjunto, arista = movimiento de una nota). Los **círculos de alturas** dibujados a mano tampoco: se recalculan desde la forma.
- Los **pentagramas y la tablatura** de la Parte II (ritmo) tampoco: van a un formato nuevo para TABLATURA.
- El OCR trae errores de lectura (es borrador). Los escaneos débiles pierden alguna línea de la grilla; la herramienta la completa con el espaciado real y lo avisa.
- Los libros son de terceros: sirven para estudiar y verificar con cita de página, no para copiar largos pasajes a contenido público.

## Qué lee y qué escribe
Lee el PDF (nunca lo modifica). Escribe **borradores** en `datos/importados/okazaki/` (`okazaki-diagramas.json`, `okazaki-textos.json`, `extraccion-cruda/`). Nada va a `data/` sin la revisión de Juan.

Siguiente ficha: `../../CLAUDE.md`.
