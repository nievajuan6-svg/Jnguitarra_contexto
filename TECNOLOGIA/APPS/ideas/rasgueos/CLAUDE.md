# rasgueos/ — «rasgueo_», aprender el rasgueo mirando (prototipo, 2026-12-11)

## Qué es
Pedido de Juan: una guitarra de líneas vista de frente y entera, con el acorde marcado en el diapasón (doble clic pone o quita una nota, para variar el acorde; se pierde al recargar) y un brazo (una línea con un círculo) que sube y baja, para aprender los rasgueos **por capas** (una lista a la derecha con el compás de cada una). Abajo, un bombo de líneas con dos palitos y una consola de volumen. **Sin textos explicativos en pantalla y animaciones delicadas** (Juan, 2026-12-11). Al tocar «tocar» cuenta 1, 2, 3 en negras con clic y después arranca el rasgueo. Dos modos:
- **ritmos:** una lista por estilo y nivel (hoy Chacarera Nivel 1 y Zamba Nivel 1), 8 capas cada uno, un cifrado blanco de 4 compases (dibujado con Machete Modal) con el recuadro naranja corriendo; tocando un compás se elige su acorde (la lista está en el motor), la partitura con los bloques de la capa (agudos en naranja, como las primas en la guitarra; graves en azul, como las bordonas), tempo, y bombo legüero o cometa.
- **canciones:** la hoja de Machete Modal con un recuadro naranja en el compás que suena (primero Zamba por vos y Chacarera del Pensador; están las 68 chacareras y zambas del motor). Tocar un compás salta ahí. «importar» abre un `.json` del Editor de Machete Modal.

## Cómo abrirlo
`../../INICIAR_APPS.bat` → `http://localhost:4200/ideas/rasgueos/index.html` (también desde el panel, sección Ideas).

## Archivos
| Archivo | Qué hace |
|---|---|
| `datos.js` | **GENERADO** desde el motor. No editar |
| `ritmo.js` | Cuentas puras: movimiento del brazo y de los palitos, orden de compases, qué digitación va |
| `guitarra.js` | La guitarra, el acorde en el diapasón y el brazo (SVG) |
| `tambor.js` | El bombo de líneas y sus dos palitos |
| `cometa.js` | El círculo con el cometa de bubbletronome (receta copiada); el botón COMETA lo muestra en lugar del bombo (y pasa a decir BOMBO, sin moverse), y entonces suena el cometa y no el bombo (3/4 y la birritmia 6/8) |
| `bombo-muestras.js` | Los audios de parche y aro del metrónomo de bombo, copiados para que suenen también con doble clic |
| `partitura.js` | El compás escrito como en las partituras de Juan, y los bloques |
| `sonido.js` | Guitarra (la cuerda cálida del modo Cascadas de triadfall, copiada), chasquido, bombo y cometa |
| `app.js` · `index.html` · `estilos.css` | Pantalla |

Reusa sin copiar: `_comun/motor/teoria.js` (acordes), `MACHETE_MODAL/modulos/` (hoja, dibujo, editor), `BUBBLETRONOME/sonidos.js` (clic) y `mezclador.js` (consola). Si cambian, cambia acá.

## Agregar un ritmo (blues, jazz…)
Una entrada en `MOTOR/datos/importados/rasgueos-borrador.json` (compás de 12 semicorcheas, con su `nombre` = estilo y su `nivel`; un nivel 2 de chacarera es otra entrada con `id` `chacarera-2`) y `node MOTOR/herramientas/generar-rasgueos/generar-rasgueos.mjs`. Aparece solo en la lista, agrupado por estilo. Un compás de 4/4 pide además cambiar la grilla en `ritmo.js` y `partitura.js`.

## Liviana
Sin filtros de brillo en el SVG (traban en PC lentas): el resplandor son líneas anchas y tenues. El brazo va en su propia capa, y si la máquina no llega a unos 40 cuadros por segundo la app apaga sola los adornos (clase `liviano`).

## Cómo probar
`node --test pruebas/rasgueos.test.mjs` (las capas contra las partituras, el brazo, las 68 canciones) y en el navegador.

## Qué NO tocar
Los patrones salen de las partituras de Juan y las posiciones de los acordes de `MOTOR/datos/importados/digitaciones-abiertas-borrador.json`: se corrigen en el motor, no acá. No está publicado en la web.
