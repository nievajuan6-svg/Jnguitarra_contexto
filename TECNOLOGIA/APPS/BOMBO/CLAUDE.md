# BOMBO/ — Metrónomo de bombo legüero

## Qué es
Chacarera, zamba, vidala, cueca y chaya: elegís el ritmo, ajustás el tempo y armás tu patrón. Usa audio (`recursos/*.mp3`) y dos imágenes.

## Dónde vive y qué se publica
- **En la web:** `/herramientas/bombo`, con cuenta gratis desde el 17/10/2026. La **demo** de la landing de Ritmos Folclóricos (`marcado-demo.ts`) es pública.
- **Acá se edita**; a la web llega con `node ../publicar-en-web.mjs BOMBO` (vista previa primero). Guía completa: `../PUBLICAR_EN_WEB.md`.
- **`app.json`** es el mapa de cada archivo de esta carpeta con su lugar en la web. Lo lee el servidor local y el script de publicación.

- `marcado.ts` — el HTML de la herramienta (se entrega tal cual: el script busca los elementos por id)
- `ayuda.ts` — los pasos de la ayuda guiada
- `bombo.js` — el script (también el de la demo: con `data-bombo-demo` en el marcado usa chacarera a 135 bpm y la velocidad entre 70 y 175)
- `marcado-demo.ts` + `estilos-demo.css` — el bombo como juguete de la landing de Ritmos Folclóricos (`/cursos/ritmosfolk`): bombo, «Tocar» y velocidad; lo demás va escondido porque el script lo busca por id
- `estilos.css` — los estilos
- `recursos/` — audio e imágenes
- `web-referencia/` — cómo la web arma la página alrededor de la app (`page.tsx`). **Solo para leer; no se publica.**

## Qué NO tocar
- No editar estos archivos en el repo de la web: se editan **acá** (si no, aparece un CONFLICTO al publicar).
- No cambiar los `id` ni los nombres de los elementos del marcado sin cambiar el script: lo busca por id.
- No tocar `web-referencia/` (es una copia de la web).

## Cómo probar
`INICIAR_APPS.bat` y abrir `http://localhost:4200/herramientas/bombo`. Después de editar, recargar (Ctrl+F5).
