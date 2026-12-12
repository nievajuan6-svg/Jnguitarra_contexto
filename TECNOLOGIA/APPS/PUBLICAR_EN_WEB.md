# Cómo llevar una app de APPS a la web (sin romper nada)

Este es **el documento que evita errores**. Si lo seguís, la web (`jnguitarra.com`) no se rompe. Escrito el 12/10/2026.

## La idea, en cuatro líneas

1. **Las apps se editan SOLO acá, en `APPS`.** Nunca a mano en el repo de la web.
2. **La web recibe cambios solo cuando vos lo decidís**, con un comando: `publicar-en-web.mjs`.
3. El comando **primero te muestra qué va a hacer** y no escribe nada hasta que le digas `--aplicar`.
4. Si algo sale mal, **se deshace con un comando**. Y la web además tiene su propio historial en git.

```
  APPS (se edita acá)  ──►  publicar-en-web.mjs  ──►  JNGUITARRA_V2 (web)
         ▲                   vista previa → respaldo → copia        │
         └──────────  --traer (solo si cambiaste algo en la web) ◄──┘
```

## Cómo está ordenado

Cada app tiene **una sola carpeta** con todo adentro, aunque en la web esté repartida en varios lugares:

```
BOMBO/  DIAGRAMAS_MASTIL/  HOJAS_ARREGLOS/  MACHETE_MODAL/  QUINT/  _comun/
   └─ app.json      ← el «mapa»: dice qué archivo de acá va a qué lugar de la web
```

- **`app.json`** tiene la lista `publicar` (cada archivo: `aqui` → `web`). Es lo único que el script mira.
- **`_comun/`** es el motor compartido (teoría, mástil, escalas, ayuda guiada). **Lo usan todas las herramientas.**
- **`web-referencia/`** (en cada app) guarda cómo se arma la web *alrededor* de la app (la página `page.tsx`, los permisos). Es **solo para leer**: no se publica.

## Antes de empezar: las tres cosas que tienen que estar bien

- [ ] La web está **al lado** de APPS (`TECNOLOGIA/JNGUITARRA_V2`).
- [ ] En la web **no hay cambios sin guardar** en los archivos de la app (`git status` limpio). El script se niega si los hay.
- [ ] Probaste la app en `http://localhost:4200` (`INICIAR_APPS.bat`) y anda.

## La receta (siempre igual)

**1. Mirá qué pasaría** (no escribe nada):
```
node publicar-en-web.mjs BOMBO
```
Cada archivo sale con un estado (ver la tabla de abajo). Tiene que decir *PUBLICAR* para lo que cambiaste y *igual* para el resto.

**2. Publicalo** (copia a la web, con respaldo y con verificación):
```
node publicar-en-web.mjs BOMBO --aplicar --verificar
```
`--verificar` corre `typecheck` y los tests de la web. **Si fallan, deshace solo** y la web queda como estaba.

**3. A mano, en la web** (el script NO hace esto por vos):
```
cd ../JNGUITARRA_V2
npm run build
npm run dev          → abrir la app en el navegador y probarla (con y sin sesión)
```
Después: anotar en `docs/bitacora.md`, y recién ahí `git add`, `git commit` y `git push`. **El deploy de Vercel arranca con el push**, no antes.

**4. Si algo no te gusta antes del commit:**
```
node publicar-en-web.mjs --revertir <sello>
```
(el sello lo imprime el script, o lo ves con `--estado`). Si ya hiciste commit: `git revert` en la web.

## Los estados de cada archivo

| Estado | Qué significa | Qué hace el script |
|---|---|---|
| **igual** | Acá y en la web son lo mismo. | Nada. |
| **PUBLICAR** | Cambiaste el archivo acá y la web sigue como la dejaste. | Lo copia (con `--aplicar`). |
| **NUEVO** | El archivo todavía no existe en la web. | Lo crea. |
| **web más nueva** | La web cambió y acá no. APPS quedó atrasada. | No publica. Traelo con `--traer --aplicar`. |
| **CONFLICTO** | Cambiaron **las dos**, o no hay registro de la última publicación. | **No toca nada.** Ver abajo. |

## Qué hago si hay un conflicto

Un conflicto es que el mismo archivo cambió en la web y acá. **No hay que apurarse**: no se pisa nada solo.

1. Mirá qué cambió en la web: `git -C ../JNGUITARRA_V2 log -p -- <archivo>`.
2. Elegí **una** de estas tres salidas:
   - **Quedarte con lo de la web:** `node publicar-en-web.mjs <APP> --traer --forzar --aplicar` copia la web a APPS (pisa tu cambio de acá: hacé una copia antes si lo querés).
   - **Quedarte con lo de acá:** `node publicar-en-web.mjs <APP> --forzar --aplicar` pisa la web (se guarda respaldo igual).
   - **Juntar los dos a mano:** abrí los dos archivos en VS Code (*Comparar archivos seleccionados*), armá la versión final **acá**, y repetí la receta. Si hay un conflicto raro, pedime ayuda.
3. Para que no vuelva a pasar: **no edites esas apps directo en la web.**

## Qué se puede y qué NO se puede tocar de la web

El script solo escribe en estos lugares (está **cableado**, no depende de que te acuerdes):
`src/herramientas/`, `src/estilos/herramientas/`, `src/estilos/quint.css`, `public/herramientas/`, `public/audio/bombo-*.mp3`, `public/imagenes/herramientas/`, `public/apps/quint/assets/index-*.js`.

**Jamás** toca (aunque lo pongas por error en un `app.json`, el script se niega): pagos y Mercado Pago, mails, login y sesión, permisos (`registro.ts`, `rutas.ts`), la base de datos (`supabase/`), `.env`, `package.json`, `next.config`, ni nada de `src/app`, `src/acciones`, `src/datos`, `src/ui`.

> Por eso **qué apps piden login, quién las ve y a qué precio** se decide en la web, no desde APPS.

## Reglas por tipo de cambio

| Si cambiaste… | Hacé además |
|---|---|
| **Una sola app** (por ejemplo BOMBO) | Probar esa app. |
| **`_comun/` (el motor compartido)** | **Probar las cuatro herramientas.** El script te lo recuerda en amarillo. |
| **DIAGRAMAS_MASTIL/estilos.css** | Probar también **Machete Modal**: usa esos estilos. |
| **Un archivo nuevo** | Agregarlo a la lista `publicar` del `app.json` de esa app; sin eso, no viaja. |
| **QUINT** | Mirar la sección de QUINT, abajo. |

## QUINT es especial

- La web sirve **un build con nombre fijo** (`assets/index-Mod1008x.js`) que es el mismo código que `QUINT/recuperado/index.formateado.js`.
- El `app.json` de QUINT tiene una **comprobación**: la web tiene que seguir cargando justo ese archivo. Si algún día ese nombre cambia, el script se **niega** a publicar (así no copia el código a un archivo que ya no se usa).
- El viejo `publicarNombreAcorde.mjs --copiar` **se retiró**: escribía en la web sin ninguna de estas protecciones. Ahora `publicarNombreAcorde.mjs` solo arma `index.formateado.js` y se publica con `node publicar-en-web.mjs QUINT`.
- El navegador guarda el JS en memoria: después de publicar, recargá con **Ctrl+F5**.

## Sumar una app nueva

1. Crear su carpeta (`APPS/MI_APP/`) con su `CLAUDE.md`, sus archivos y un `app.json` (copiá el de BOMBO como molde).
2. Agregar su tarjeta en `index.html`.
3. Hacer **en la web, a mano y una sola vez**, lo que el script no hace: la página (`page.tsx`), el permiso (`rutas.ts`) y el registro (`registro.ts`). Guardá una copia de eso en `MI_APP/web-referencia/`.
4. Recién ahí, `publicar-en-web.mjs MI_APP` para el resto.

El script revisa los `app.json` **cada vez** y se niega a seguir si algo está mal armado (archivo que no existe, ruta prohibida, un archivo de la web con dos dueños).

## Receta: una app estática dentro de un iframe (bubbletronome, bubbletuner, triadfall)

Para apps de HTML/JS plano que se muestran dentro del sitio (no una página de Next):

1. **Archivos de la app → `public/<herramientas|juegos>/<id>/`** (los lista `app.json`, sección `publicar`; el publicador solo acepta rutas permitidas en `_publicacion/nucleo.mjs`). Todo lo que la app lea tiene que ser **relativo** y vivir dentro de su carpeta (por eso triadfall lleva una copia de la teoría en `datos/`).
2. **La página `page.tsx`** vive en la web (`src/app/herramientas/<id>/page.tsx`, con `AppEmbed`); su copia de referencia está en `<APP>/web-referencia/`. El `src` del iframe termina en `/index.html` para que los archivos relativos se resuelvan sin reescrituras. Si la app necesita un permiso del navegador (micrófono), va como `permisos` del `AppEmbed` **y** una cabecera `Permissions-Policy` más específica para esa ruta en `next.config.ts`.
3. **Con sesión:** sumar la ruta en `src/dominio/acceso/rutas.ts` (`RUTAS_PROTEGIDAS`) y su prueba.
4. **Modos de desarrollo** (`?debug`, `?prueba`, parámetros que alteran el juego) solo en localhost; lo que se guarda en `localStorage` lleva prefijo y versión (el almacenamiento es de todo el sitio).
5. Vista previa → `--aplicar --verificar` (solo con la decisión de Juan) → probar en la vista previa de Vercel de la rama → recién después, unir a `main`.

### Qué hago si se cae una app publicada
- **Deshacer lo publicado:** `node publicar-en-web.mjs --estado` lista los respaldos; `node publicar-en-web.mjs --revertir <sello>` restaura los archivos de la web a ese punto. Después, commit y push en la web (el deploy de Vercel arranca con el push a `main`).
- **Sin tocar archivos:** `git revert` del commit de publicación en `JNGUITARRA_V2`, o volver a la versión anterior desde el panel de Vercel (Deployments → promover el anterior).
- **Seguimiento de errores:** la web todavía no tiene un servicio de errores; lo que hay es el botón de comentarios/bugs de cada herramienta (`FeedbackAppBoton`, tabla `app_feedback`) y las analíticas de Vercel. Un error de consola de un alumno solo llega si lo reporta.
- La reversión con `--revertir` está probada con tests (`_publicacion/nucleo.test.mjs`); **falta hacer una reversión de práctica contra la web real** antes de pasar a Producción.

## Si algo sale raro

| Qué pasa | Qué hacer |
|---|---|
| «No encuentro el repo de la web» | La carpeta `JNGUITARRA_V2` tiene que estar al lado de `APPS`. No toca nada. |
| «Hay cambios SIN GUARDAR en archivos que voy a pisar» | En la web, hacé commit o descartá esos cambios. |
| «Hay problemas en los app.json» | Arreglar lo que dice. No publica nada hasta entonces. |
| Todo figura como CONFLICTO | Se perdió `_publicacion/estado.json`. Si la web y APPS están bien, `node publicar-en-web.mjs --estado` y avisame: se puede reconstruir. |
| La verificación falló | Ya se deshizo sola. Leé el error, arreglalo acá y repetí. |
| Quiero ver qué se publicó antes | `node publicar-en-web.mjs --estado` (lista los respaldos). |

## Los archivos de este sistema

- `publicar-en-web.mjs` — el comando.
- `_publicacion/nucleo.mjs` — la lógica (probada). `_publicacion/nucleo.test.mjs` — sus pruebas: `node --test _publicacion/nucleo.test.mjs`.
- `_publicacion/estado.json` — la «foto» de cada archivo de la web en la última publicación. **No se edita a mano.** Está en git.
- `_publicacion/respaldos/` — lo que se pisó, para poder deshacer. Queda solo en tu compu (no se sube).
