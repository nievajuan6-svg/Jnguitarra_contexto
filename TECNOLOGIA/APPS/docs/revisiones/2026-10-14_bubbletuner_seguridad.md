# Informe de revisión: seguridad — bubbletuner (`BUBBLETUNER/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (dentro de un iframe de la web, con sesión) · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-seguridad) + validación de Juan
- **Contexto del despliegue:** `jnguitarra.com` con la CSP y las cabeceras de `JNGUITARRA_V2/next.config.ts` (CSP Report-Only; `Permissions-Policy: …microphone=()`), dentro de un `AppEmbed` (iframe con `allow="fullscreen"`).

## Resumen
El audio del micrófono **nunca sale del dispositivo** (no hay ninguna API de red en el código) y se pide con un gesto del usuario y se libera al detener. Hay **un bloqueo de funcionamiento** (no una vulnerabilidad): la web hoy **prohíbe el micrófono** en dos lugares, y sin cambiarlos el afinador no puede andar. Además: **2 hallazgos medios** (HTML armado con texto de dispositivos y con datos del almacenamiento) y **3 bajos**. **¿Se supera la puerta? Sí, condicionada** a los cambios de permisos de la web y a limpiar los dos `innerHTML`; los modos `?prueba/?debug/?demo` no deberían llegar a producción.

## Hallazgos
| # | Severidad | Área | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|
| 1 | Alto (funcional) | Config / permisos (A02) | El micrófono está **prohibido** por la web: `Permissions-Policy: microphone=()` en todo el sitio y el `<iframe>` de `AppEmbed` solo permite `fullscreen`. Con eso `getUserMedia` falla en el iframe. No es una brecha (es una protección) pero **hay que abrirla de forma mínima**. | `next.config.ts:103-105` (`microphone=()`); `src/ui/AppEmbed.tsx:45` (`allow="fullscreen"`); `afinador.js:248` (`getUserMedia({audio})`) | (a) Una entrada de cabeceras **solo para la ruta del afinador** con `microphone=(self)` y el resto igual; (b) `AppEmbed` con una opción `permisos` que agregue `allow="microphone"` solo para esta app. Nunca `microphone=*` ni delegar a terceros. Ambos cambios son de la web (`JNGUITARRA_V2`) y están en una zona crítica: se anotan en `docs/bitacora.md`. |
| 2 | Medio | Entradas (A05) | `llenarEntradas` arma `<option>` con `innerHTML` interpolando `d.deviceId` y `d.label` de `enumerateDevices()`. Esos textos los pone el hardware/sistema operativo (el nombre de un micrófono USB lo decide su fabricante): un nombre con `<`/`"` rompe el marcado. Hoy la CSP solo reporta, así que un `onerror=` en línea correría. Explotarlo exige un dispositivo malicioso: probabilidad baja, pero el arreglo es mínimo. | `afinador.js:236` | Construir las opciones con `document.createElement('option')` + `textContent`/`.value`. |
| 3 | Medio | Entradas / datos (A05) | El panel de pruebas arma su tabla con `innerHTML` mezclando datos que vienen de `localStorage` (`p.ext`, claves `k`, valores numéricos). **`localStorage` es por sitio: en la web lo comparten todas las páginas de `jnguitarra.com`**, así que cualquier otro script con acceso (p. ej. si algún día hay un XSS en otra página) podría dejar ahí texto que acá se interprete como HTML. Solo ocurre con `?prueba` (ver hallazgo 4). | `prueba.js:16` (lee `JSON.parse(localStorage…)`), `:108-111` (`value="${p.ext ?? ''}"`, `${nombre(k)}`), `:120` (`innerHTML = h`) | Eliminar `?prueba` de producción (hallazgo 4); si se conserva, escapar con `textContent` y validar tipos al leer. |
| 4 | Bajo | Config (A02) | Modos de desarrollo accesibles por URL en producción: `?debug` (muestra nivel y frecuencia cruda), `?prueba` (panel de calibración que guarda datos en `localStorage`) y `?demo` (simula una cuerda). El checklist pide «sin modo debug en producción». No filtran nada sensible, pero amplían la superficie (hallazgo 3). | `afinador.js:38` (`DEBUG`), `:306` (`?prueba`), `:322` (`?demo`) | En la versión publicada, dejar solo `?demo` (útil para probar sin micrófono) o quitar los tres; `prueba.js` no se publica. |
| 5 | Bajo | Validación | Al arrancar se confía en el valor guardado del La 4: `Number(localStorageSeguro('la4')) \|\| 440` sin límites; solo los botones lo acotan (430–450). Un valor alterado (otra página del sitio comparte `localStorage`) cambiaría la afinación o daría `NaN`. | `afinador.js:39` (sin `clamp`), `:314-315` (los botones sí acotan) | Acotar al leer: `clamp(…, LA4_MIN, LA4_MAX)`. |
| 6 | Bajo | Datos / colisión | Las claves `la4` y `clavijero` son genéricas y viven en el `localStorage` **de todo el sitio**: pueden chocar con otras apps. | `afinador.js:39,80,312` | Prefijarlas (`bubbletuner:la4`, `bubbletuner:clavijero`). |

## Checklist (§5.2, perfil pública)
| Punto | Resultado | Evidencia |
|---|---|---|
| Control de acceso verificado en el servidor *(A01)* | ➖ en la app / ✅ en la web | Sin servidor propio. Lo da `RUTAS_PROTEGIDAS` (`src/dominio/acceso/rutas.ts`); el middleware corre sobre HTML/JS/CSS/JSON (el matcher excluye imágenes, audio y fuentes: `src/middleware.ts:40`). |
| Configuración segura, sin modo debug *(A02)* | ❌ | Hallazgos 1 y 4. |
| Dependencias auditadas y lockfile *(A03)* | ➖ | Sin `package.json`; 5 scripts propios (`index.html:49-53`) y ninguna librería. |
| HTTPS y contraseñas *(A04)* | ✅ | El micrófono solo funciona en contexto seguro y la web usa HTTPS + HSTS (`next.config.ts:111-112`). Sin contraseñas. |
| Entradas validadas *(A05)* | ⚠️ | Hallazgos 2, 3 y 5. |
| Se pensó qué puede salir mal *(A06)* | ✅ | Errores del micrófono con mensaje claro (`afinador.js:280-284`), selector de entradas opcional (`:258`), `AudioContext` con tiempo máximo de espera (`:250`). |
| Autenticación con proveedor probado *(A07)* | ➖ | La da la web. |
| Despliegues de fuentes confiables *(A08)* | ✅ | `publicar-en-web.mjs` (lista explícita de archivos, respaldo, verificación). `clavijeros.js` es generado: se versiona. |
| Logs y alertas *(A09)* | ❔ | Sin seguimiento de errores en producción. |
| Errores sin filtrar información *(A10)* | ✅ | `explicarError(e)` muestra un texto humano; no vuelca el error interno al usuario. Un único `console.error('bubbletuner: error al dibujar', e)` (`afinador.js:204`), solo a la consola, sin datos personales. |
| **El audio no sale del dispositivo** | ✅ | Búsqueda de `fetch|XMLHttpRequest|WebSocket|sendBeacon|postMessage|importScripts|new Worker|AudioWorklet` en `BUBBLETUNER/*.js`: **cero coincidencias**. El flujo solo alimenta un `AnalyserNode` (`afinador.js:251-254`) y se detiene al cerrar (`:286-291`: `track.stop()` + `ctx.close()`). |
| Permiso del micrófono con gesto del usuario | ✅ | Se abre desde un botón/`pointerdown` (`afinador.js:324-329`). |
| Ningún secreto en el repo; `.env` ignorado | ✅ | Sin coincidencias de secretos en el árbol de la app; `.gitignore:10` ignora `.env`. |
| Compatible con la CSP del sitio | ✅ | Sin scripts ni estilos en línea, sin manejadores `on…=`, sin URLs externas (`grep` del `index.html`); todo `'self'`. |

## Lo que no se pudo verificar
- **El permiso real en el navegador dentro del iframe** (hallazgo 1): se comprueba abriendo la app ya publicada en un celular y en una PC, con la política cambiada.
- **Qué hace iOS/Safari** con `getUserMedia` dentro de un iframe del mismo origen: requiere una prueba en un iPhone real.
- **Seguimiento de errores en producción** (A09).

## Decisión
**Se aprueba condicionada:** antes de publicar, (1) cambiar los permisos del micrófono en la web de forma mínima, (2) reemplazar los dos `innerHTML` con datos externos (hallazgos 2 y 3), y (3) decidir qué modos de prueba se publican (hallazgo 4). Todo esto necesita la aprobación de Juan: las cabeceras y `AppEmbed` son del repo de la web, que no se toca sin su visto bueno.
