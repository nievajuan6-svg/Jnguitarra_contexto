# DIAGRAMAS_MASTIL/ — Diagramas de mástil

## Qué es
Diagramas de acordes, escalas y posiciones sobre el mástil, para descargar en PNG o imprimir.

## Dónde vive y qué se publica
- **En la web:** `/herramientas/diagramas-mastil`. Con cuenta gratis (lo decide la web: `RUTAS_PROTEGIDAS`).
- **Acá se edita**; a la web llega con `node ../publicar-en-web.mjs DIAGRAMAS_MASTIL` (vista previa primero). Guía completa: `../PUBLICAR_EN_WEB.md`.
- **`app.json`** es el mapa de cada archivo de esta carpeta con su lugar en la web. Lo lee el servidor local y el script de publicación.

- `marcado.ts` — el HTML
- `ayuda.ts` — la ayuda guiada
- `diagramas-mastil.js` — el script
- `estilos.css` — los estilos. **Los usa también Machete Modal**
- `tests/` — pruebas que corre la web (`npm test`)
- `web-referencia/` — cómo la web arma la página alrededor de la app (`page.tsx`). **Solo para leer; no se publica.**

## Qué NO tocar
- No editar estos archivos en el repo de la web: se editan **acá** (si no, aparece un CONFLICTO al publicar).
- No cambiar los `id` ni los nombres de los elementos del marcado sin cambiar el script: lo busca por id.
- No tocar `web-referencia/` (es una copia de la web).
- **Cuidado:** `estilos.css` también lo carga Machete Modal. Si lo cambiás, probá las dos apps.

## Cómo probar
`INICIAR_APPS.bat` y abrir `http://localhost:4200/herramientas/diagramas-mastil`. Después de editar, recargar (Ctrl+F5).
