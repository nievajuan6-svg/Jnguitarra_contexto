# QUINT (antes CIRCULOS) — recuperado del build, 08/10/2026

La carpeta original (código fuente TypeScript/React de QUINT) se borró. Esta carpeta se armó **a partir del build publicado** en `JNGUITARRA_V2/public/apps/quint/`.

- `build-publicado/` — copia exacta de lo que sirve la web (index.html + assets). No editar.
- `recuperado/index.formateado.js` — el mismo JS con formato legible (prettier). Los nombres internos de variables siguen minificados (`e`, `t`, `D`…), pero los textos, props y estructura se leen. **No es el TypeScript original**: no tiene tipos ni la separación en archivos.

## Cómo se trabaja desde acá
Se edita `recuperado/index.formateado.js` (es JS válido y funciona tal cual). No hay paso de compilación. Para llevarlo a la web: `node ../publicar-en-web.mjs QUINT` (vista previa, respaldo y comprobaciones; ver `../PUBLICAR_EN_WEB.md`).

## Pendiente
- ~~Guardar esta carpeta en git~~ — hecho el 12/10/2026: `APPS/` es un repo con respaldo en GitHub (`APPS_BACKUP`, privado). Recordá que **la web solo sirve el build, no es el código fuente**.
- Si se quiere volver a un proyecto Vite + TS real, hay que reescribirlo por módulos a partir de este archivo.

## Nombre del acorde (09/10/2026)
El nombre del modo Acorde ya no sale de las 12 casillas de intervalo sino de `recuperado/nombreAcorde.mjs` (nombra por la **letra** de cada nota, dentro de la octava; lecturas alternativas abajo a la derecha). Regla escrita en `MOTOR_TEORIA/motor-teoria-musical.md` §8.
- `nombreAcorde.mjs` es la **fuente** de esa lógica; `index.formateado.js` lleva una copia entre los marcadores `nombreAcorde:inicio/fin`. **No editar el bloque pegado**: cambiar `nombreAcorde.mjs` y correr `node publicarNombreAcorde.mjs --copiar` (actualiza `index.formateado.js` y lo copia a `JNGUITARRA_V2/public/apps/quint/assets/index-Mod1008x.js`).
- Pruebas: `node nombreAcorde.test.mjs`.
- `build-publicado/` quedó como el build **anterior** a este cambio (copia de respaldo; ya no coincide con la web).
