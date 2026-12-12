# Guía: pasar las métricas a Google Analytics (13/11/2026)

**Estado (13/11/2026, actualizado):** Juan ya creó la propiedad (ID `G-6R0318B569`). **El código de la primera etapa (solo páginas públicas) está escrito y probado en local, sin publicar** (`docs/bitacora.md`, 13/11). Faltan los pasos de Juan del recuadro de abajo. Las secciones «Paso 1» a «Paso 6» son la guía original; donde dicen «[Claude] armar el código» ya está hecho. Juan arranca de cero con Google Analytics (GA4) y pidió todos los pasos.

> **Lo que falta, en orden [Juan]:**
> 1. En Google Analytics: **Administrar → Flujos de datos → tu flujo Web → «Medición mejorada» (el engranaje) → «Vistas de página» → engranaje → desactivar «Cambios de página basados en eventos del historial del navegador».** Si queda activado, cada página cuenta doble. **[comprobar]** nombres.
> 2. En Vercel → Settings → Environment Variables: `NEXT_PUBLIC_GA_ID` = `G-6R0318B569`, solo **Production**.
> 3. Publicar el código (commit y push a `main`, como siempre) y esperar el deploy.
> 4. Probar en «Tiempo real» (Paso 4 de abajo).
> 5. Revisar el texto del aviso de cookies y la página de Privacidad: hoy hablan solo de «medir publicidad» y de Meta.
>
> **Nota sobre el script que pegaste:** usaba `googletagmanager.com/gtm.js?id=G-…`. Ese es el cargador de **Google Tag Manager** (otro producto, IDs `GTM-…`); con un ID `G-` no funciona. El correcto para Analytics es `gtag/js?id=G-…`, que es el que usa el código nuevo. No hace falta que pegues ningún script a mano. Criterio de Juan: tercerizar gratis todo lo que se pueda y bajar la CPU de Vercel en general (`docs/plan_bajar_cpu_vercel.md`).

Marcas: **[Juan]** lo hacés vos · **[Claude]** lo hago yo en el código · **[comprobar]** Google cambia sus pantallas seguido; si algo no se llama igual, mandame una captura y lo ajustamos.

## Qué es y por qué ayuda
Google Analytics 4 es el contador de visitas gratuito de Google. La página del visitante le avisa a Google **directo desde su navegador**: no pasa por Vercel ni por tu base. Hoy cada vista y cada clic marcado viaja a `/api/medir` (una ejecución en Vercel por cada envío).

## Lo que se pierde (leer antes de decidir)
- **Verificado en el código:** el panel de Métricas del admin, los widgets EdTech y el «Informe para Claude» leen la tabla `eventos_uso`, que se llena por `/api/medir`. Si se apaga, esos números **quedan congelados** en la fecha en que se apague.
- **Verificado:** el cruce «esta visita anónima → dejó su mail → creó su cuenta» (`visitante_id`, `contacto_visitantes`) es propio; **GA4 no lo hace solo**.
- **Lo que sí queda en la base** (no pasa por `/api/medir`): altas de cuenta, mails, pagos y membresías, porque son acciones del servidor. **[comprobar]** que cada una deje su propio registro sin depender de `eventos_uso`.
- Por eso se pide el último «Informe para Claude» antes de apagar: queda como foto de lo que había.

## Orden de trabajo
0. **[Juan]** Exportar el último «Informe para Claude» (Métricas → botón arriba, junto al período; período lo más largo que deje). Guardarlo en un archivo (por ejemplo dentro de `METRICAS/`) y avisarme dónde quedó.
1. **[Juan]** Crear la cuenta, la propiedad y el flujo de datos en Google Analytics (pasos abajo) y pasarme el **ID de medición** (empieza con `G-`).
2. **[Claude]** Armar el código y mostrártelo antes de publicar (sección «Mi parte»).
3. **[Juan]** Cargar el ID en Vercel y publicar (pasos abajo).
4. **[Juan + Claude]** Probar en «Tiempo real».
5. **[Claude]** Con tu OK, apagar `/api/medir` y `<Analytics />` de Vercel.
6. **[Juan]** Marcar los eventos clave en Google Analytics.

## Paso 1 — Crear la cuenta de Google Analytics [Juan] [comprobar]
1. Entrá a **analytics.google.com** con una cuenta de Google. Conviene una que no vayas a perder (la tuya de siempre).
2. **Empezar a medir** / **Crear cuenta**. Nombre de la cuenta: «Escuela de Guitarra Juan Nieva». Dejá marcadas solo las opciones de compartir datos que quieras; ninguna es obligatoria.
3. **Crear propiedad:** nombre «jnguitarra.com», zona horaria **Argentina**, moneda **Peso argentino (ARS)**.
4. **Detalles de la empresa:** sector «Educación», tamaño «Pequeña». Objetivos: elegí «Generar clientes potenciales» y «Examinar el comportamiento de los usuarios».
5. **Aceptar** los términos.
6. **Flujo de datos → Web:** URL `https://jnguitarra.com`, nombre «Web». Dejá activada la **«Medición mejorada»** (cuenta solos los desplazamientos, los clics a otros sitios, las descargas y los videos de YouTube).
7. Al terminar aparece el **ID de medición**: `G-` y diez caracteres. **No es secreto** (cualquiera lo ve en el código de una web con Analytics). **Mandámelo por el chat.**
8. Dos ajustes que conviene hacer ya, en **Administrar** (la rueda abajo a la izquierda):
   - **Recopilación de datos → Retención de datos:** pasar de 2 a **14 meses**.
   - **Señales de Google (Google Signals):** dejarlas **apagadas** (si preguntan). Piden más consentimiento y no hacen falta.

## Paso 2 — Mi parte en el código [Claude]
Lo que hay que construir (nada de esto está hecho; te lo muestro antes de publicar):
1. **Componente de Google Analytics** que se carga **solo si la persona aceptó las cookies** y solo si existe la variable `NEXT_PUBLIC_GA_ID`. **Verificado:** el sitio ya tiene el aviso de cookies (`BannerCookies`, cookie `jn_cookies`) y el Pixel de Meta ya respeta esa respuesta; se reutiliza.
2. **Cambio en el aviso de cookies:** **verificado** que hoy solo aparece si hay Pixel de Meta (`HAY_PIXEL`); hay que hacerlo aparecer también cuando haya Google Analytics.
3. **CSP (`next.config.ts`):** **verificado** que hoy no permite a Google. Hay que sumar los dominios de Google Analytics a `script-src` y `connect-src`; si no, el navegador los bloquea.
4. **No medir tu propio navegador:** el sistema ya tiene `esNavegadorDelAdmin()` (`marca.ts`); se reutiliza, así no hace falta que me pases tu IP.
5. **Clics importantes:** hoy `Rastreador.tsx` envía los clics de los botones con `data-analitica` y las vistas. La idea es que esos mismos eventos salgan hacia Google en vez de ir a `/api/medir`. Así las etiquetas actuales (y los `utm` de `LINKS_MEDIDOS`) siguen sirviendo.
6. **Dónde se mide:** hoy el Pixel de Meta solo corre en la vidriera (páginas públicas). **Decisión tuya:** ¿Google Analytics también dentro del panel del alumno y la comunidad, o solo en lo público? (Opinión mía: solo en lo público al principio, es más liviano y simple.)
7. **Lo que no puedo ver:** si el texto de «Privacidad» ya menciona a Google. Ese texto lo escribís vos; hay que incluir Google Analytics.

## Paso 3 — Cargar el ID en Vercel [Juan] [comprobar]
1. Entrá a **vercel.com** → tu proyecto → **Settings** → **Environment Variables**.
2. **Name:** `NEXT_PUBLIC_GA_ID` · **Value:** tu ID `G-XXXXXXXXXX` · marcá solo **Production**.
3. **Save**. Después, **Redeploy** (o publicá el cambio de código; las variables nuevas recién se leen al publicar de nuevo).

## Paso 4 — Probar [Juan]
1. En Google Analytics: **Informes → Tiempo real**.
2. Abrí `jnguitarra.com` en una ventana privada, **aceptá las cookies** y navegá. En «Tiempo real» tendría que aparecer 1 usuario.
3. Tocá un botón importante. En «Tiempo real» → eventos tendría que verse.
4. Sin aceptar cookies, **no** tendría que aparecer nada.

## Paso 6 — Eventos clave (lo que antes llamaba «conversiones») [Juan] [comprobar]
En **Administrar → Eventos** (o «Eventos clave»), marcar como **evento clave** los que importan: alta de cuenta, dejó su mail, inicio de pago, compra. Los nombres exactos los definimos cuando esté el código.

## Cosas a tener presente
- **GA4 muestra datos con demora** (en «Tiempo real» casi al instante; en los informes puede tardar un día).
- **El panel propio de Métricas se queda sin datos nuevos.** Alternativa: mirar Google Analytics y, para que yo analice, exportar un informe en CSV o PDF y dármelo, como hacés ahora con el «Informe para Claude». Conectar Google Analytics a Claude/PC por su API es otra etapa (**a comprobar**; requeriría una credencial en tu PC).
- **Meta Pixel y Vercel Analytics** siguen activos hasta que decidas. `<Analytics />` de Vercel (`layout.tsx`) manda a Vercel; **[comprobar]** si cuenta contra algún límite de tu plan.
