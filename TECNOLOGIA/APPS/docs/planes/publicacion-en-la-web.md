# Propuesta: publicar bubbletronome, bubbletuner y triadfall en la web

- **Fecha:** 2026-10-14 · **Estado:** aprobada por Juan y **ejecutada hasta la puerta de publicar**. Lado APPS terminado (carpetas renombradas, correcciones de las revisiones, `app.json`, ESTADO/CLAUDE, pruebas, publicador). Lado web escrito en la rama `juegos-y-apps-nuevas` de `JNGUITARRA_V2` (sin commit, sin push; ver su `docs/bitacora.md`). **Falta, y lo decide Juan:** `node publicar-en-web.mjs <APP> --aplicar --verificar` de las tres, ejecutar la migración `0058` a mano en Supabase, probar la vista previa de Vercel (micrófono y guardado), revisar el JSON de teoría de triadfall, corregir los textos propuestos. Además se arregló un error de `publicar-en-web.mjs` (descartaba el primer nombre de app y `… BOMBO --aplicar` publicaba **todas**).
- **Decisiones de Juan (14/10/2026):** los tres con sesión (acceso `gratis`); un menú nuevo **Juegos** arriba, con su categoría y su carpeta; orden: bubbletronome → bubbletuner → triadfall (el juego, último); lo más fácil de migrar y lo más ordenado, donde convenga.
- **Insumo:** las revisiones de `docs/revisiones/2026-10-14_*` (seguridad, datos, accesibilidad, rendimiento y producción de bubbletronome y bubbletuner). triadfall se revisa en su turno.

## 1. Por qué hay «apps» y «herramientas» (y qué hacemos con eso)
En la web hay dos lugares **solo por historia**: `/herramientas/*` es donde nacieron las tres herramientas chicas (bombo, diagramas, hojas) y `/apps/*` es donde se pusieron QUINT y Machete Modal (builds ajenos dentro de un iframe). Hoy el menú «Herramientas» ya las junta a todas en una lista (se arma sola desde `src/herramientas/registro.ts`) y la página `/apps` las muestra juntas. **No se mueve nada de lo que ya anda** (hay links compartidos y SEO). Lo nuevo va ordenado así:

| Qué | Dirección | Dónde viven sus archivos | Menú |
|---|---|---|---|
| bubbletronome (metrónomo) | `/herramientas/bubbletronome` | `public/herramientas/bubbletronome/` | Herramientas |
| bubbletuner (afinador) | `/herramientas/bubbletuner` | `public/herramientas/bubbletuner/` | Herramientas |
| **Juegos** (hub) | `/juegos` | página de Next | **Juegos** (nuevo) |
| triadfall | `/juegos/triadfall` | `public/juegos/triadfall/` | Juegos |

Regla simple para el futuro: **si se practica con ella, es una herramienta; si se juega, es un juego.** Cada app nueva es una carpeta con sus archivos y una página fina que la muestra en un iframe (el molde de QUINT, `AppEmbed`).

## 2. Qué cambia en cada lado

### En APPS (lo hago yo, con tu aprobación, sin tocar la web)
1. Sacar bubbletronome y bubbletuner de `ideas/` a la raíz (`BUBBLETRONOME/`, `BUBBLETUNER/`, como `BOMBO/`), cada una con `ESTADO.md` (perfil **pública**), `app.json` (lista **explícita** de lo que viaja: sin fotos de referencia, sin `prueba.js`, sin `.vscode`) y su ficha. Corregir las fichas desfasadas.
2. Las correcciones de las revisiones (ver §4).
3. Ampliar `publicar-en-web.mjs` para que pueda escribir en `public/herramientas/<id>/` y `public/juegos/<id>/` (hoy solo escribe en zonas fijas), **con sus pruebas** (`_publicacion/nucleo.test.mjs`). Las páginas (`page.tsx`) y los permisos siguen siendo a mano, como en Quint; se guarda una copia en `web-referencia/`.
4. Actualizar `PUBLICAR_EN_WEB.md` con la receta del «iframe estático» y un apartado «qué hago si se cae».

### En la web (`JNGUITARRA_V2`; una sola vez, a mano, **en una rama** y con bitácora)
| Archivo | Cambio |
|---|---|
| `src/herramientas/registro.ts` | Agregar `categoria: 'herramienta' \| 'juego'` (por defecto herramienta) y las 3 entradas con `acceso: 'gratis'`, `externa: true`. |
| `src/dominio/acceso/rutas.ts` | Sumar `/herramientas/bubbletronome`, `/herramientas/bubbletuner` y `/juegos/triadfall` a `RUTAS_PROTEGIDAS` (el hub `/juegos` queda público, como `/apps`: «se ven, y al entrar piden login»). Su prueba `rutas.test.ts`. |
| `src/contenido/nav.json` + `src/ui/Header.tsx` | Menú nuevo **Juegos** (`fuente: 'juegos'`) después de Herramientas. En `Header.tsx` se generaliza `conHerramientas` para filtrar por categoría; así una herramienta o un juego nuevo aparece solo. |
| `src/app/juegos/page.tsx` (hub) y 3 páginas con `AppEmbed` | Basadas en `/apps` y `/apps/quint`. El hub de juegos usa el mismo diseño de tarjetas; las portadas (16:10, 1600×1000) las armo yo con capturas reales y vos las aprobás. |
| `src/ui/AppEmbed.tsx` | Una opción `permisos` (por ejemplo `microphone`) que agrega `allow="microphone"` **solo** al afinador. |
| `next.config.ts` (**zona crítica**) | `Permissions-Policy: microphone=(self)` solo para la ruta del afinador (hoy `microphone=()` en todo el sitio). Se evalúa si `worker-src` hace falta (no, si el Worker pasa a ser un archivo propio). |
| `src/app/legal/privacidad/page.tsx` | Una línea sobre el micrófono (texto tuyo). |
| (opcional pero recomendado) migración `0039` | Sumar los 3 ids al `check` de `app_feedback` para que aparezca el botón «comentarios / bugs» de cada app: **es el único seguimiento de errores que existe hoy**. Se ejecuta a mano en el SQL Editor. |
| `src/dominio/analitica/eventos.ts` | (opcional) sumar los 3 ids para medir el uso. |

Todo se prueba en la **vista previa de Vercel de la rama** (con celulares reales) antes de unir a `main`; el deploy a producción arranca recién con el merge.

## 3. Orden de trabajo y puertas
| Fase | Qué | Puerta para seguir |
|---|---|---|
| **0** | Juan aprueba esta estructura y los textos nuevos (menú, privacidad, descripciones). | OK de Juan |
| **1** | bubbletronome: mudanza + correcciones + test de humo + `app.json` (en APPS). | Pruebas verdes, `verificar-docs` y `verificar-repo` en verde |
| **2** | Ampliar el publicador (con pruebas) y crear en la web, en una rama, la **estructura** (registro, rutas, menú Juegos, hub, `AppEmbed`) sin tocar permisos del micrófono. | `typecheck`, `npm test`, `npm run build` en la web |
| **3** | Publicar bubbletronome a la rama; probar en la vista previa y en un celular; **hacer una reversión de práctica** (publicar y revertir una vez). Unir a `main`. | Probada en celular + reversión probada |
| **4** | bubbletuner: mudanza + correcciones + cambios de permisos del micrófono (zona crítica, con bitácora). Prueba con guitarra real. | Idem + permiso funcionando en Android e iOS |
| **5** | triadfall: revisión de Juan del JSON de teoría, copia del JSON al juego publicado, parámetros de prueba solo en `localhost`, guardado atado al mail (listener + tabla `progreso_juegos` con RLS), revisiones propias. | Todo lo anterior + revisión de seguridad/datos con la tabla nueva |

## 4. Correcciones previas a publicar (resumen de las revisiones)
- **bubbletronome:** Worker a archivo propio; controles ≥ 24 px; color de los símbolos; arrancar en calidad 1 en equipos modestos; `defer`; sacar `.vscode/` del repo; test de humo.
- **bubbletuner:** contraste de `.ctl`/`.msg`; mensaje de estado para lectores de pantalla; controles ≥ 24 px; sin `innerHTML` con nombres de dispositivo ni con datos guardados; `?prueba` y `?debug` fuera de producción; prefijo y versión en `localStorage`; **Juan confirma el origen de las fotos**; tests del detector (YIN) y del suavizado.
- **triadfall (adelanto, sin revisión formal todavía):** parámetros `?aciertos`, `?ayuda`, `?reiniciar` y `?tonalidad` solo en `localhost`; ruta del JSON de teoría; el listener de guardado.

## 5. Riesgos y cómo se cubren
| Riesgo | Cobertura |
|---|---|
| Romper pagos, mails o login | No se tocan (el publicador se niega). El único archivo crítico que se edita es `next.config.ts` (permiso del micrófono): cambio mínimo, con bitácora y comparado contra el punto de retorno `v-estable-pagos-mail-login-2026-09-14`. |
| La CSP pasa de «solo avisar» a bloquear | Se evita el `blob:` (Worker a archivo propio); se mira la consola de la vista previa. |
| Un error en un celular de un alumno que nadie ve | El botón de comentarios/bugs (migración `0039`) y, a futuro, una herramienta de errores. |
| Algo sale mal tras publicar | `publicar-en-web.mjs --revertir` y `git revert` en la web; se practica una vez en la fase 3. |
| Publicar archivos de más (fotos, panel de pruebas) | `app.json` con lista explícita; el publicador se niega si algo no coincide. |

## 6. Lo que necesito de Juan
1. **Aprobar la estructura** de §1 (herramientas / juegos, y que lo existente no se mueve).
2. **El origen de las fotos** del clavijero (`CLAVIJERO ACUSTICA/ELECTRICA.jpg`) y del rack Korg, para anotarlo.
3. **El texto** del menú «Juegos», del hub y del aviso de privacidad del micrófono (yo propongo, vos corregís).
4. **Un celular Android y uno iPhone** para la prueba de la fase 3 y 4.
5. El visto bueno para **trabajar en una rama de `JNGUITARRA_V2`**.
