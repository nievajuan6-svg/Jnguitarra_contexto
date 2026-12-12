# MACHETE_MODAL/ — Machete Modal

## Qué es
**Visor y editor de cifrado** con tres modos (22/11/2026, pedido de Juan; plan: `PLAN_MEJORAS_2026-11-22.md`): **Canciones** (elegís un standard de los 1.410 y lo estudiás: acordes adentro del compás, grados, escalas posibles y arpegios; abre con AUTUMN LEAVES o el último tema que viste), **Progresiones** (una cadencia de la lista de más a menos usada + una tonalidad; la lupa «analiza»: modo de cada acorde, arpegios y escala alternativa) y **Editor** (cifrado a mano sobre una hoja tipo Real Book, todo escrito encima de la hoja; guardar/abrir un `.json`). Exporta PNG, PNG transparente, SVG y PDF, con las capas que estén prendidas (apagadas todas = «el cifrado solo»). En la web los temas vienen de Supabase (`/api/temas`); acá, del archivo `MOTOR_TEORIA/datos/repertorio/temas-v1.json`.

## Dónde vive y qué se publica
- **En la web:** `/apps/machete-modal`. Con cuenta gratis (lo decide la web).
- **Acá se edita**; a la web llega con `node ../publicar-en-web.mjs MACHETE_MODAL` (vista previa primero). Guía completa: `../PUBLICAR_EN_WEB.md`.
- **`app.json`** es el mapa de cada archivo de esta carpeta con su lugar en la web. Lo lee el servidor local y el script de publicación.

- `marcado.ts` — el HTML
- `ayuda.ts` — la ayuda guiada
- `machete-modal.js` — el script principal
- `modulos/` — buscador, dibujo, escalas-ui (escalas y arpegios), exportar, hoja (disposición, pura), `editor.js` (el documento del editor, puro, con historial), `progresiones.js` (grados → acordes, puro) y `progresiones-datos.js` (la lista de 96 progresiones; GENERADO desde `MOTOR/data/top-progressions.json`, ver abajo)
- `estilos.css` — los estilos (van encima de los de DIAGRAMAS_MASTIL)
- `tests/` — pruebas que corre la web
- `web-referencia/` — cómo la web arma la página alrededor de la app (`page.tsx`). **Solo para leer; no se publica.**

## Temas con estructura (formato v2)
Además de los 1.410 temas de jazz, la hoja entiende temas con `estructura` (ritornelos, casillas, `%` real, marcas, renglones fijos, posición de cada acorde): lo arman `hoja.js` + `dibujo.js` a partir de `tema.estructura`. Sin `estructura` todo es como siempre. Contrato: `../MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`. Los temas v2 salen de `../MOTOR_TEORIA/herramientas/lector-partituras/` (revisor → `exportar.mjs`) y en el servidor local se mezclan con los de jazz.

## Qué NO tocar
- No editar estos archivos en el repo de la web: se editan **acá** (si no, aparece un CONFLICTO al publicar).
- **La hoja se rediseñó el 22/11/2026 a propósito** (acordes dentro del compás, grados por encima de la línea de compás, banda de anotaciones arriba, rótulo en caja): ya no hay que dejarla idéntica a la versión vieja. La regla ahora es **de datos**: en los 1.410 temas cada acorde sigue en su compás, en su orden y dentro de él (`tests/hoja.test.ts`), y el editor importa los 1.410 sin perder nada (`tests/editor.test.ts`).
- Orden vertical de cada renglón: rótulo · anotaciones · grados · casilla · **compás con los acordes adentro**. Un acorde va en el primer tiempo; dos, en el 1 y el 3 (en 4/4 y 3/4; en 6/8, el 1 y el 4). Un compás escrito a mano acepta `.` para dejar un tiempo vacío, `R` (silencio) y `%` (repetir).
- No cambiar los `id` ni los nombres de los elementos del marcado sin cambiar el script: lo busca por id.
- No tocar `web-referencia/` (es una copia de la web).
- **Usa el motor compartido** (`_comun/`) y los estilos de `DIAGRAMAS_MASTIL`. Los temas son los de la siembra inicial: si cargaste otros en Supabase, no están acá.

## El editor (modo 3)
Todo manual: no reconoce ni sugiere escalas. Un renglón es una lista de compases: **«Agregar compás»** lo pone después del elegido y **«Eliminar compás»** lo saca, y **solo ese renglón** se reparte el ancho entre los que tiene (3 en uno, 4 en otro; máximo 8, el siguiente abre renglón nuevo). Se sacó el sistema de «lugares» vacíos (Juan, 22/11/2026: no le gustaba). Se escribe tocando el compás (Enter pasa al siguiente); **la tecla N cambia entre escribir y seleccionar** (Ctrl+N lo reserva el navegador: no se puede usar). Lo que se ve solo en pantalla (lugares vacíos, cajas punteadas) lleva la clase `h-hit` y **no sale al exportar**; lo que sale se dibuja en un `<svg>` aparte fuera de pantalla (`hojaParaExportar`). Se recuerda un borrador y el último tema en `localStorage` del navegador (nada va al servidor).

## Regenerar la lista de progresiones
`modulos/progresiones-datos.js` sale de `MOTOR/data/top-progressions.json` (las 8 mejores de cada categoría, sin repetir, ordenadas por cantidad de temas). Si cambia el motor, se vuelve a generar (`node generar-progresiones.mjs` desde esta carpeta). Es un `.js` porque el publicador solo lleva `.js` a esa carpeta.

## Cómo probar
`INICIAR_APPS.bat` y abrir `http://localhost:4200/apps/machete-modal`. Después de editar, recargar (Ctrl+F5). Pruebas: son de vitest y corren en el repo de la web (`ayuda`, `hoja`, `editor`); desde acá se pueden correr copiando todo a una carpeta temporal con la misma forma que la web.
