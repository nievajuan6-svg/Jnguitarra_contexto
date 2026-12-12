# _comun/ — el motor compartido de las herramientas

## Qué es
Lo que **usan todas las herramientas** (Diagramas, Hojas, Machete Modal y, en parte, el bombo):
- `motor/` — **`node MOTOR/herramientas/sincronizar-motor.mjs` deja todo al día** (genera `teoria.js` y los catálogos, corre las pruebas). `teoria.js` (la teoría musical pura; **su bloque GENERADO sale de `MOTOR/datos/importados/notacion-cifrados.json`**: `node MOTOR/herramientas/generar-teoria/generar-teoria.mjs`), `escalas.js`, `mastil.js`, `paneles.js`, `zoom.js`.
- `ayuda-guiada/` — el motor del recorrido guiado (`ayuda-guiada.js` + `.css`) y los tipos (`ayuda.ts`).
- `tests/` — las pruebas de teoría, escalas y mástil (las corre la web con `npm test`).
- `REGLAS_MOTOR.md` — las reglas para tocar el motor (lectura obligatoria).
- `base-web/` — colores (`tokens.css`), estilos globales y tipografías de la web, para que las apps se vean igual. `actualizar-base.mjs` las refresca (solo lee la web).
- `web-referencia/` — cómo se arma la web alrededor (`Herramienta.tsx`, `registro.ts`, el acceso a temas, los planes). **Solo para leer.**

## Dónde vive y qué se publica
Se publica con `node ../publicar-en-web.mjs _comun`. Es el **motor compartido**: el script avisa en amarillo cuando lo vas a cambiar.

## Qué NO tocar
- **Leer `MOTOR/NORMA_DEL_MOTOR.md` (UN solo motor) y no editar a mano el bloque GENERADO de `teoria.js`.**
- **No cambiar `teoria.js` sin leer `REGLAS_MOTOR.md`**: el cifrado real es la fuente de verdad y un acorde dudoso va a «revisión», nunca se «arregla» en silencio.
- Cualquier cambio acá puede afectar a **todas** las herramientas: probar las cuatro y correr los tests de la web (`--verificar`).
- No editar `web-referencia/` ni `base-web/tokens.css`/`global.css` a mano (se pisan al actualizar).

## Cómo probar
`INICIAR_APPS.bat`, abrir cada herramienta. Las pruebas automáticas corren en la web: `node ../publicar-en-web.mjs _comun --aplicar --verificar`.
