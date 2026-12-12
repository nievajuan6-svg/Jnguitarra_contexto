# nucleo/ (json-a-svg) — JSON de partitura (esquema v0.2) → SVG editable estilo Machete Modal

## Qué es
`json-a-svg.mjs` convierte el JSON del esquema `../esquema.json` en un SVG con el formato de la hoja de Machete Modal (Caveat, acorde arriba, grado abajo, barras gruesas, `%`), más ritornelos, casillas (`1.`, `1.2.`, `3.`), marcas (Fine, x3…) y un `?` rojo en lo dudoso. Todo es `<text>`/`<line>` con `id` y grupos por renglón y compás (editable en Inkscape/Illustrator). Lo usa `herramientas/lector-partituras/extraer.py`.

## Dónde vive y qué se publica
Solo acá. No se publica. Reutiliza `_comun/motor/teoria.js` (solo lectura) y copia constantes de geometría de `MACHETE_MODAL/modulos/hoja.js` y `dibujo.js`.

## Qué NO tocar
- No editar Machete Modal ni `_comun` desde acá: si esto se integra, se hace allá.
- Este conversor no deduce la tonalidad: grados solo con `key` en el JSON o `--tonalidad`. La sugerencia vive aparte, en `sugerir-tonalidad.mjs`, y la confirma una persona.

## Cómo probar
`node json-a-svg.mjs ..\ejemplos\autumn_leaves_realbook_p36.v02.json salida-prueba pr --grados`
(el SVG no incrusta la fuente: para verlo con Caveat, abrirlo con la fuente instalada o dentro de la web/servidor local).
