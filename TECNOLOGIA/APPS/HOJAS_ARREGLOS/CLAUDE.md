# HOJAS_ARREGLOS/ — Hojas de arreglos

## Qué es
Hojas de arreglo completas, acorde por acorde, para descargar o imprimir.

## Dónde vive y qué se publica
- **En la web:** `/herramientas/hojas-de-arreglos`. Con cuenta gratis (lo decide la web).
- **Acá se edita**; a la web llega con `node ../publicar-en-web.mjs HOJAS_ARREGLOS` (vista previa primero). Guía completa: `../PUBLICAR_EN_WEB.md`.
- **`app.json`** es el mapa de cada archivo de esta carpeta con su lugar en la web. Lo lee el servidor local y el script de publicación.

- `marcado.ts` — el HTML
- `ayuda.ts` — la ayuda guiada
- `hojas-de-arreglos.js` — el script
- `estilos.css` — los estilos
- `tests/` — pruebas que corre la web
- `web-referencia/` — cómo la web arma la página alrededor de la app (`page.tsx`). **Solo para leer; no se publica.**

## Qué NO tocar
- No editar estos archivos en el repo de la web: se editan **acá** (si no, aparece un CONFLICTO al publicar).
- No cambiar los `id` ni los nombres de los elementos del marcado sin cambiar el script: lo busca por id.
- No tocar `web-referencia/` (es una copia de la web).

## Cómo probar
`INICIAR_APPS.bat` y abrir `http://localhost:4200/herramientas/hojas-de-arreglos`. Después de editar, recargar (Ctrl+F5).
