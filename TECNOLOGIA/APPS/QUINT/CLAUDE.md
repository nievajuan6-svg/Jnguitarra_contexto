# QUINT/ — círculo de quintas (antes `CIRCULOS/`)

Ficha de orientación. El detalle de la recuperación y del nombre de acorde está en `LEEME.md` (leerlo antes de tocar).

## Qué es
QUINT, la app de círculo de quintas. En la web vive en `/apps/quint` (página con header del sitio + `<iframe>` a `/apps/quint/embed`). Pide sesión.

## Dónde vive y qué se publica
| Qué | Dónde |
|---|---|
| **Lo que sirve la web** (build) | `JNGUITARRA_V2/public/apps/quint/` (`index.html` + `assets/index-Mod1008x.js`, etc.). Acá hay una copia en `build-web/` (solo lectura: la usa el servidor local para mostrar QUINT). |
| **Con lo que se trabaja** | `recuperado/index.formateado.js` (el mismo JS con formato legible; **no es el TypeScript original**, que se borró). |
| Lógica del nombre del modo Acorde | `recuperado/nombreAcorde.mjs` (fuente) + `nombreAcorde.test.mjs` (pruebas) |
| Armar el JS | `node recuperado/publicarNombreAcorde.mjs` (pega `nombreAcorde.mjs` dentro de `index.formateado.js`; solo escribe acá) |
| Publicar en la web | `node ../publicar-en-web.mjs QUINT` (vista previa) y después `--aplicar`. Ver `../PUBLICAR_EN_WEB.md` |
| `build-publicado/` | Copia de respaldo del build **anterior**; ya no coincide con la web. No editar. |
| Ayuda guiada de Quint (en V2) | `JNGUITARRA_V2/src/herramientas/quint-ayuda.ts`; ilumina zonas del iframe: si cambia el diseño, se ajusta ahí |

## Qué NO tocar
- No editar a mano el JS minificado de `public/apps/quint/assets/` (se pisa al publicar).
- No editar el bloque pegado entre los marcadores `nombreAcorde:inicio/fin` de `index.formateado.js`: se cambia `nombreAcorde.mjs` y se republica.
- **No hay paso de compilación ni `npm run build`** (aunque `JNGUITARRA_V2/docs/arquitectura.md` lo decía antes: ya se corrigió).

## Cómo probar
`node recuperado/nombreAcorde.test.mjs`. Abrir `http://localhost:4200/apps/quint` (`INICIAR_APPS.bat`) y probar el modo Acorde; recargar con Ctrl+F5 después de editar. Para verlo en la web: publicar con `../publicar-en-web.mjs` y probar `/apps/quint` con sesión.

## Pendiente (anotado en `LEEME.md`)
Hecho el 12/10/2026: `APPS/` es un repo git con respaldo en GitHub (`APPS_BACKUP`, privado). Mientras tanto, la web sigue sirviendo solo el build, no el código fuente.

## Carpetas nuevas (12/10/2026)
- `app.json` — el mapa de publicación (el JS editable, la ayuda guiada y sus estilos). Tiene una **comprobación**: la web tiene que seguir cargando `assets/index-Mod1008x.js`; si no, el script se niega a publicar.
- `ayuda-web/` — `quint-ayuda.ts` y `quint.css`, copiados de la web: se editan acá y se publican.
- `build-web/` — el resto del build de la web (html, css, imágenes) para mostrar QUINT sin conexión. **No se publica.**
- `web-referencia/` — la página `page.tsx` de la web. Solo para leer.
