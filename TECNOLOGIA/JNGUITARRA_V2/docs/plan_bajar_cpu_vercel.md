# Bajar el uso de CPU de Vercel — lista de posibilidades (13/11/2026)

**Estado:** borrador para que Juan elija. Nada de esto está construido. Pedido de Juan (13/11/2026): que lo que haga la web, la comunidad y las métricas pase lo menos posible por Vercel, y que lo que se pueda se resuelva **entre su PC y la PC del visitante**. Lo que sí tiene que pasar por Vercel: login, pasarela de pago, webhooks.

Cómo leerlo: cada punto dice **qué verifiqué en el código**, **qué hay que comprobar** y **qué se pierde**. El impacto en CPU es una estimación mía (opinión), hasta medir.

## 0. Lo primero: medir (sin esto, todo lo de abajo es adivinar)
- En Vercel → proyecto → *Usage* / *Observability*, ver **qué funciones y rutas gastaron «Fluid Active CPU»** (la cuota de 4 horas de `instrucciones_audit_vercel_cpu.md`). Anotar las 5 primeras. **Lo hace Juan** (yo no tengo acceso al panel).
- En `docs/instrucciones_audit_vercel_cpu.md` hay un prompt para que Copilot haga una auditoría. No encontré ningún informe guardado: si lo tiene, pasámelo.
- Dato conocido por la doc de Vercel, **a comprobar en tu plan**: «Active CPU» cuenta el tiempo en que el código trabaja, no el que espera la respuesta de la base. Por eso pesan más las **cosas que se renderizan o procesan muchas veces** que las consultas lentas.

## 1. Lo que ya está bien (verificado, no hace falta tocarlo)
| Cosa | Dónde | Nota |
|---|---|---|
| El middleware solo corre en rutas privadas y de acceso | `src/middleware.ts` | Cambio del 11/11 (`b1e9e52`) |
| Datos de la escuela cacheados 10 min | `src/datos/negocioBase.ts` | `unstable_cache` |
| Sin polling con reloj en pantallas públicas | `docs/reglas/servidores.md` §5 | Regla del 08/10 |
| Solo 3 crons, una vez por día | `vercel.json` | Pesan poco |
| Tipografías propias, imágenes con medidas | `layout.tsx` | — |

## 2. Posibilidades, ordenadas de más a menos ahorro estimado (opinión)

### A. Métricas desde el navegador a Google Analytics (ya decidido por Juan)
- **Hoy (verificado):** `Rastreador.tsx` manda cada vista, sesión y clic marcado a `/api/medir` (lotes de hasta 20 eventos o 12 s) y ahí se guarda en Supabase (`eventos_uso`). **Cada lote es una ejecución en Vercel.** Además `<Analytics />` de Vercel está activo (manda a Vercel, no a la base).
- **Idea:** usar GA4 con `gtag` en el navegador del visitante. Esa parte no pasa por Vercel.
- **Verificado, hay que cambiarlo:** el CSP de `next.config.ts` hoy **no permite** Google (`script-src` y `connect-src` solo listan Cloudflare, YouTube, Facebook y Supabase). Hay que sumar los dominios de Google Analytics, o el navegador los bloqueará (hoy el CSP está en modo «solo avisa»; si se activa, bloquea).
- **Verificado:** ya existe un banner de cookies (`BannerCookies`) y el Pixel de Meta se carga solo con consentimiento; GA4 podría usar el mismo permiso. **A comprobar:** hoy el banner solo aparece si hay Pixel.
- **Qué se pierde (verificado en `docs/reglas/metricas.md`):** todo el panel de Métricas EdTech, el «Informe para Claude» y los widgets leen `eventos_uso`. El cruce *«visita anónima → mail → cuenta»* (`visitante_id`, `contacto_visitantes`) no existe en GA4 sin un identificador propio. Sin `eventos_uso`, esos widgets quedan vacíos.
- **Opciones (Juan elige):**
  | Opción | Qué hace | Vercel | Se pierde |
  |---|---|---|---|
  | A1. Todo a GA4, se apaga `/api/medir` | Cero eventos por Vercel | Ahorro máximo | El panel propio de Métricas y el cruce visita→mail |
  | A2. GA4 para todo lo común; la base guarda solo hechos clave (alta, mail dejado, pago, membresía) | Esos hechos ya pasan por Vercel porque son acciones del servidor | Ahorro casi total | Clics y vistas del panel propio; se leen en GA4 |
  | A3. Muestreo: se manda a `/api/medir` solo una fracción de las visitas | Menos ejecuciones, el panel sigue | Ahorro parcial | Exactitud de los números |
- **Falta definir (Juan):** qué números del panel quiere conservar; si se usa el ID de usuario de GA4 para unir con la cuenta (a comprobar con Google, sobre todo en privacidad).
- **Opinión mía:** A2 es lo que mejor se parece a lo que escribiste el 11/11 en `memory.md`.

### B. Calendario a la PC de Juan con botón «Sincronizar» (ya decidido por Juan)
- **Hoy (verificado):** el calendario se edita en `/admin/calendario` (página `force-dynamic`); la comunidad lo lee en `/comunidad/calendario` (página dinámica que consulta la base en cada visita, `datos/calendario/lecturaComunidad.ts`); Google lo lee por `/api/calendario/<token>.ics` con `cache-control: no-store`, o sea que **cada refresco de Google ejecuta la función**.
- **Idea:** Juan edita el calendario en su PC; al tocar **Sincronizar** se sube un **archivo ya armado** (JSON y `.ics`) a un lugar que sirve archivos sin ejecutar código (Supabase Storage o similar). La web de la comunidad y Google leen ese archivo directo del navegador: cero CPU en Vercel.
- **Hay que decidir (Juan), no está resuelto:**
  1. **Privacidad por cohorte:** hoy cada persona ve «las clases de **sus** cohortes» (`lecturaComunidad.ts`), y las notas, alumnos y clases 1 a 1 **no llegan** al calendario de la comunidad. Con archivos estáticos, o hay un archivo por cohorte con una dirección imposible de adivinar (menos seguro), o el archivo con todo es público y solo contiene lo que puede ver cualquiera. Con las cohortes en pausa, esto se simplifica (el calendario sería general).
  2. **Qué es «la PC»:** una pantalla local (como las APPS) con el mismo editor del admin, o un archivo/planilla. **No leí** cómo está armado el editor (`PantallaCalendario.tsx`, `useArrastre.ts`, `GrillaSemana.tsx`, etc.); moverlo es un trabajo grande. Alternativa más chica: el editor **sigue en `/admin`** (solo lo usa Juan) y «Sincronizar» publica el archivo. Ahí el ahorro sale igual, porque el costo está en las visitas de los alumnos y de Google, no en las de Juan.
  3. **Las clases de Vivos** (`comunidad/vivos`) y los **recordatorios por cohorte** (cron `recordatorios-cohorte`) leen el calendario de la base: **a comprobar** si se pueden alimentar del archivo o si la base debe seguir siendo la fuente.
- **Regla en conflicto (a decidir):** `docs/reglas/servidores.md` §3 regla 3 dice que las claves de producción no existen en la máquina de nadie. Para subir un archivo desde la PC se necesita una clave con permiso **solo de escritura en ese lugar**, no la clave maestra.

### C. Páginas públicas que se regeneran seguido (verificado)
- `revalidate = 60` en la home, `/ruta/[id]`, `/cursos/egc`, `/cursos/ritmosfolk` y sus inscripciones: cada una puede rearmarse (y consultar la base) **hasta una vez por minuto**.
- **Idea:** subirlo a horas o a un día, y que se rearme **al guardar** desde el admin (`revalidateTag`, que ya se usa para `negocio`). **Se pierde:** un cambio hecho a mano directo en la base tardaría en verse.
- `force-dynamic` en `/subruta/[id]`, `/comprar/subruta/[id]` y `/libro/[codigo]`: **a comprobar** si `subruta` sigue en uso (el 09/11 se retiraron las subrutas del sitio) o si se puede borrar. `/libro/[codigo]` depende de un código personal; quizá deba quedar dinámica.

### D. Pantallas de la plataforma que se recargan al volver a la pestaña
- **Verificado:** `useRecargarAlVolver` repite el pedido cada vez que la persona vuelve a la pestaña; en `ChatCanal.tsx` eso es un `router.refresh()`, que vuelve a **renderizar la página en el servidor**.
- **Ideas:** (1) no recargar si pasaron menos de unos minutos desde el último pedido; (2) en el chat, usar **Supabase Realtime** directo desde el navegador (ya está nombrado como «Fase 6» en `servidores.md`). **Se pierde:** inmediatez; Realtime exige reglas de acceso (RLS) bien armadas, y eso es un riesgo para revisar.

### E. Lo que se puede preparar en la PC de Juan y subir ya hecho
| Qué | Hoy | Idea | A comprobar |
|---|---|---|---|
| Temas del Machete Modal (`/api/temas`, `/api/temas/filtros`, `/api/temas/[id]`) | Función + base en cada consulta | Un JSON estático generado en la PC al cambiar los temas | Cuánto se usa y cada cuánto cambian |
| Informe para Claude y análisis de Métricas | Se arma en el servidor cuando se pide | Un script en la PC que lee la base y arma el informe | Tipo de clave (solo lectura) para la PC |
| Resumen de Métricas del panel | `Lienzo.tsx` ya guarda 24 h | Precalcular en la PC y guardar el resultado | Qué widgets pesan más (ver punto 0) |
| Backups | Pendiente | `pg_dump` en la PC | Ya está en pendientes (ALTA) |
| Imágenes | `next/image` con medidas | Preparar los tamaños en la PC y servirlas sin optimización de Vercel | **No verificado** que hoy usen la optimización de Vercel; es otra cuota, no la de CPU |
| Descargas (`dashboard/descargas*`, `curso/pdf`, `libro/.../descargar`) | Rutas de servidor | Enlaces firmados directos a Supabase Storage | **No leí** si hoy el archivo pasa por la función o redirige |

### F. Más afuera de Vercel (decisión de Juan, cambia el esquema)
- **Cloudflare delante de Vercel como CDN/caché:** la nota del 28/10 (`plan_proxima_sesion.md` §1) decía que no hacía falta. **Esa nota es previa al problema actual**; si se retoma, hay que revisar que no rompa el login ni los webhooks.
- **Robots y bots:** limitar buscadores y bots en rutas pesadas (`robots.txt`, reglas de firewall de Vercel). **A comprobar** cuánto tráfico automático hay (el panel de Vercel lo muestra).
- **Leer directo de Supabase desde el navegador** (clave `anon` + RLS) en pantallas de comunidad. Permitido por `servidores.md` §1, pero **más riesgo de seguridad si una regla RLS falla**; solo con pruebas y OK de Juan.

## 3. Lo que NO conviene mover (queda en Vercel)
Login y sesión, `/auth/confirm`, pasarela de pago y sus webhooks (`webhooks/mercadopago`, `resend`, `tiendup-sale`, `meet-notas`), `cron/*`, y todo lo que decide quién puede ver qué. Son áreas críticas (`reglas/areas-criticas.md`): solo con pedido explícito de Juan.

## 4. Orden que propongo (opinión; Juan lo cambia)
1. Medir en Vercel (punto 0).
2. C (cambio chico, sin riesgo) y D (throttle).
3. A (Google Analytics): primero el CSP y el consentimiento.
4. B (calendario) con la decisión de privacidad resuelta.
5. E y F, solo si el panel de Vercel muestra que valen la pena.

Cada paso toca algo medible: antes y después, mirar el uso de CPU en Vercel durante unos días.
