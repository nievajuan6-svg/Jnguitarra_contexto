# integraciones.md — cómo se habla con servicios de afuera

**Todo servicio externo es una dependencia que un día se va a caer, va a cambiar sus reglas o va a
subir sus precios.** Se integra pensando en eso desde el principio, no cuando pasa.

Escrito el 31/08/2026. Está en dos partes: las reglas que valen para **cualquier** servicio, y una
ficha corta por proveedor. Cuando aparezca un servicio nuevo, se agrega una ficha — la Parte A no se
vuelve a escribir.

---

# Parte A — Reglas para cualquier servicio externo

1. **Las claves secretas viven solo del lado del servidor.** Ver `seguridad.md` §2. Sin excepciones,
   sin "es solo para probar".

2. **Un servicio, un archivo envoltorio.** Todo lo que hable con Supabase pasa por un solo archivo;
   todo lo que hable con Mercado Pago, por otro. **Ninguna página llama directo a un servicio
   externo.**
   **Por qué:** el día que el servicio cambie su forma de trabajar —y va a pasar— se toca un archivo,
   no quince. Y es el único lugar donde poner el manejo de errores y los reintentos una sola vez.

3. **Nunca se confía en lo que llega de afuera sin verificarlo.** Un aviso de pago que dice "este
   señor pagó" es, hasta que se demuestre lo contrario, alguien escribiendo en tu dirección web.
   Ver §3 de este documento.

4. **Timeout siempre.** Ninguna llamada a un servicio externo espera para siempre: 5 segundos como
   mucho.
   **Por qué:** una función serverless del hosting se corta pasado un tiempo límite (verificar el valor real en el plan de Vercel). Si el servicio externo tarda, se
   lleva puesto el pedido del usuario, que ve un error sin explicación.

5. **Reintentos solo cuando es seguro reintentar.** Consultar el estado de un pago se puede
   reintentar; crear un cobro, **no** — se cobraría dos veces.

6. **Todo servicio se prueba en modo sandbox primero.** La clave de producción entra recién cuando el
   circuito completo funcionó de punta a punta con la de prueba (`servidores.md` §3).

7. **Si el servicio está caído, el sitio no se cae.** La home, el catálogo y las herramientas gratis
   son estáticas: siguen funcionando aunque Supabase esté pausado. Lo que dependa del servicio avisa
   con un mensaje claro.

8. **Todo servicio que se conecta queda anotado** en la tabla de la Parte B: para qué se usa, quién
   tiene la cuenta, y qué pasa si se cae. Nunca un servicio "de prueba" conectado y olvidado.
   **Por qué:** en seis meses nadie se acuerda de por qué está conectado algo, y desconectarlo da
   miedo. Anotarlo lleva dos minutos.

9. **Cambiar de proveedor tiene que ser posible.** Nada del modelo de datos propio depende de cómo
   nombra las cosas el proveedor. Se guardan sus identificadores en un campo aparte, no se usan como
   clave.

---

# Parte B — Ficha por proveedor

## Supabase — base de datos y cuentas

| | |
|---|---|
| Para qué | Usuarios, contraseñas, todos los datos de la plataforma, archivos |
| Plan | Gratuito |
| Claves | URL y `anon` (públicas) · `service_role` (**secreta**) |
| Si se cae | El sitio público sigue; no se puede entrar ni ver contenido bajo llave |

**Reglas propias:**
1. **Row Level Security activada en todas las tablas.** Una tabla sin RLS es pública. Ver
   `seguridad.md` §5.
2. La clave `service_role` **saltea todos los permisos**: se usa lo mínimo indispensable, y solo en
   el servidor.
3. ⚠️ **Trampa de este servicio:** el plan gratuito **pausa el proyecto tras 7 días sin ninguna
   consulta**. Con visitas reales no pasa; en semanas de desarrollo sin tocarlo, sí. Se despierta con
   un clic y no se pierde nada.

## Vercel — publicación y funciones

| | |
|---|---|
| Para qué | Publicar el sitio y correr las funciones del backend |
| Plan | Gratuito, 300 créditos ≈ 15 GB de tráfico |
| Si se cae | El sitio no se ve. No hay plan B, y está bien: no vale la pena tener dos |

**Reglas propias:**
1. Las variables secretas se **marcan como secretas** para que el escaneo falle el deploy si una
   clave se cuela en los archivos publicados.
2. Las variables se definen **por contexto** (producción y preview usan proyectos distintos de
   Supabase, `servidores.md` §3).

## Mercado Pago — cobros en Argentina

| | |
|---|---|
| Para qué | Cobrar en pesos, con cuotas y efectivo. Es lo que todo el mundo tiene en Argentina |
| Costo | 3,99 % a 5,99 % + IVA por operación, según el plazo de acreditación |
| Cómo | Checkout Pro. Código en `src/datos/mercadopago.ts` (crear preferencia, consultar pago, verificar firma) y `src/app/api/webhooks/mercadopago/route.ts` (el webhook) |

**Reglas propias:**
1. ⚠️ **Trampa de este servicio, y es la importante:** su documentación de seguridad de avisos es más
   pobre que la de Stripe. **Regla dura: nunca se otorga un acceso por lo que dice el aviso.** Se
   recibe el aviso, se le vuelve a preguntar a la API de Mercado Pago el estado real de ese pago, y
   recién con esa respuesta se otorga.
2. Las suscripciones avisan cada renovación. **Cada renovación extiende el acceso**; una renovación
   fallida lo corta según la regla del negocio, no en el acto.
3. ⚠️ **Manda avisos en DOS formatos distintos a la misma URL, y hay que entender los dos** (bug
   real, sesión del 07/09/2026 — ver `docs/bitacora.md` esa fecha para la historia completa):
   - **Webhook (nuevo)**: query `?data.id=...&type=payment`. El único formato cuyo `x-signature` se
     puede verificar contra la clave secreta.
   - **IPN (viejo)**: query `?id=...&topic=payment`. **Puede traer igual un header `x-signature`**
     — pero Mercado Pago documenta explícito que ese header **no se puede validar** con la clave
     secreta en este formato. Intentarlo igual da "Firma inválida" para siempre, con la clave
     perfecta. Por eso `route.ts` decide si verificar la firma mirando si hay `data.id` en la query
     (formato nuevo), nunca la sola presencia de `x-signature`. La autenticidad del IPN se garantiza
     re-consultando el pago a la API (regla #4 de la Parte C, más abajo) — no por firma.
4. **La "Clave secreta" para verificar la firma está en el panel de Mercado Pago Developers → tu
   aplicación → Webhooks → pestaña "Modo de prueba" (o "Modo productivo") → scrolleando hasta abajo
   de los checkboxes de eventos** — no arriba, y el campo se llama **"Clave secreta"**, no "Firma
   secreta" (nombre distinto al que usa la documentación pública). Al lado tiene un ícono de ojo para
   revelarla y uno de flecha circular para **regenerarla** — no tocar ese segundo si no hace falta,
   invalida la que ya está guardada en todos lados.
5. El panel tiene botón **"Simular notificación"** en esa misma pantalla de Webhooks — manda un
   aviso de prueba real y firmado sin gastar un pago de prueba. Útil para probar el circuito de
   verificación de firma aislado, pero **no reproduce el formato IPN** (siempre simula el formato
   nuevo) — no sirve para probar la regla #3 de acá arriba.
6. Diagnóstico para el día que la firma vuelva a fallar sin explicación: `detalleFirma()` (en
   `mercadopago.ts`) guarda en `webhooks_mercadopago.nota` el manifest exacto, los primeros dígitos
   de cada firma y el largo del secreto — nunca el secreto en sí. `scripts/recomputar-firma-mp.mjs`
   prueba un secreto candidato contra una muestra real, en la terminal, sin gastar un pago de prueba
   ni un redeploy.
7. `MERCADOPAGO_ACCESS_TOKEN` — revisar el nombre exacto de la variable en Vercel carácter por
   carácter si el pago "no hace nada" (no redirige, sin error visible salvo el genérico de
   `crearPreferencia()`). Un typo en el nombre (no en el valor) no tira ningún error de Mercado Pago
   — la función ni siquiera llega a llamarlo.

### Toda venta real se anota en `ventas` (15/10/2026, `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_metricasclaude.md`)

Métricas → Ventas lee **solo** cobros reales. Regla para cualquier venta nueva (rutas, suscripción, o lo que venga):

- El webhook que confirma el cobro llama a `registrarVenta()` (`src/datos/ventas.ts`) con el tipo, el proveedor, el **id del
  pago del proveedor** (`pagoRef`, es la clave de idempotencia), el email o la cuenta y, si se conocen, monto y moneda.
  `registrarVenta` nunca lanza: una venta que no se pudo anotar no tumba el webhook.
- Los accesos que da el admin a mano (`otorgarEnrollmentAdmin`, `activarSuscripcionAdmin`) **no** son ventas y no se anotan.
- Los pagos de cohorte por Mercado Pago no se anotan ahí: Métricas los lee de `cohorte_inscripciones.mp_payment_id`.
- Así una venta nueva aparece sola en Métricas, sin tocar la pantalla.

## Stripe — cobros internacionales *(pendiente, sin fecha)*

| | |
|---|---|
| Para qué | Tarjetas de afuera |
| Cómo | Firma HMAC-SHA256 en cada aviso |

**Reglas propias:**
1. **La firma se verifica siempre con la librería oficial, nunca a mano.** Ella se encarga de la
   comparación segura y de la tolerancia de tiempo, que son justo las dos cosas que uno hace mal
   escribiéndolo por su cuenta.
2. Es el proveedor con mejor documentación de los cuatro. Si hay que aprender el circuito de pagos
   con alguno, conviene que sea con este.

## PayPal — cobros internacionales *(pendiente, sin fecha)*

| | |
|---|---|
| Para qué | Ya es uno de los medios que Juan usa a mano para alumnos del exterior |

**Reglas propias:**
1. ⚠️ **Trampa:** firma **RSA-SHA256 con certificado**, distinta de la de Stripe. El código que
   verifica avisos de Stripe **no sirve** para PayPal. Son dos verificaciones distintas.
2. Tiene dos formas de verificar: por su API (más simple, más lenta) o por cuenta propia (más rápida,
   más fácil de hacer mal). **Se usa la de su API.**

## Bunny Stream — video protegido *(en uso desde el 21/09/2026)*

| | |
|---|---|
| Para qué | Alojar los videos de los cursos. Reemplaza a YouTube (que sigue funcionando para lo ya cargado) |
| Costo | Por peso guardado y entregado (USD 0,01/GB y 0,005/GB al mes, mínimo USD 1). Estimado: ~USD 10/mes con toda la biblioteca |
| Variables | `BUNNY_LIBRARY_ID`, `BUNNY_CDN_HOSTNAME`, `BUNNY_API_KEY` (secreta), `BUNNY_TOKEN_KEY` (secreta) · biblioteca de cohortes: `BUNNY_LIBRARY_COHORTES` y `BUNNY_TOKEN_KEY_<biblioteca>` (secreta) |

**Reglas propias:**
1. **El video nunca es un archivo público.** La biblioteca tiene la «Embed view token authentication» activa
   y los dominios permitidos (`jnguitarra.com`, `www.jnguitarra.com`, `localhost`): el reproductor solo abre con
   un enlace firmado que caduca.
2. **El enlace se firma en el servidor** (`src/datos/bunny.ts`), después de verificar que la persona tiene
   acceso a esa clase (`src/datos/mapa/curso.ts`). Nunca en el navegador. Fórmula (docs de Bunny):
   `SHA256_HEX(token_key + video_id + expires)` → `iframe.mediadelivery.net/embed/<biblioteca>/<id>?token=…&expires=…`.
   Vigencia: 6 horas (es el tiempo para ABRIR el reproductor, no para verlo).
3. **Cómo se guarda:** en `lessons.video_url` como `bunny:<id>` (sin migración). El admin puede pegar el ID
   suelto o cualquier link de Bunny: se normaliza al guardar (`src/dominio/mapa/bunny.ts`). Lo que ya está en
   YouTube sigue igual (soporte dual).
4. **Sin clave configurada no se firma nada:** el video no carga y queda un `console.error`. Nunca se
   devuelve un enlace sin firmar.
5. **La landing** (`ui/VideoLanding.tsx`) pide el enlace firmado al tocar «play» (`datos/videoLanding.ts`),
   atado a UN solo video (`src/contenido/video-landing.ts` desde el 02/10/2026; antes la variable
   `BUNNY_VIDEO_LANDING_ID`), nunca un ID que mande el navegador. Si la firma falla, cae al YouTube de respaldo.
6. **Biblioteca de cohortes (10/10/2026):** las clases grabadas de las cohortes y de los alumnos viven en una biblioteca
   propia, con su clave `BUNNY_TOKEN_KEY_<número de la biblioteca>` y la variable `BUNNY_LIBRARY_COHORTES` (el número).
   En Cohortes → Sesiones el admin pega **solo el ID** del video: se guarda como `bunny:<biblioteca>/<id>` en
   `cohorte_sesiones.grabacion_url` (`dominio/cohortes/grabacion.ts`). Se firma en `datos/cohortesClases.ts`, solo para
   inscripciones `confirmada` de esa cohorte (o admin); la referencia guardada no sale del servidor. Un link de Drive
   también se ve adentro (`/preview`).
7. CSP: `frame-src` incluye `https://iframe.mediadelivery.net` y `https://drive.google.com` (grabaciones viejas de cohorte). El aviso de «terminó el video» usa
   `postMessage` (protocolo player.js), sin cargar ningún script externo.

## Servicio de email — verificación y recuperación *(a elegir)*

| | |
|---|---|
| Para qué | Confirmar el email al registrarse y recuperar contraseña. **Sin esto no hay registro** |

**Reglas propias:**
1. ⚠️ **Trampa:** si los mails caen en spam, el registro no funciona y nadie se entera — la persona
   simplemente no vuelve. Hay que configurar los registros del dominio (SPF, DKIM) y probar contra
   Gmail, que es donde está tu público.
2. Los emails del sistema son **cortos y sin venta**. Un email de verificación no es una newsletter.
3. ⚠️ Ojo con la regla del sitio: `JNGUITARRA_V1/CLAUDE.md` §1 dice **"sin email de contacto"
   visible**. Eso sigue valiendo para la web. Los emails del sistema son otra cosa: salen de una
   dirección del dominio que no se publica en ninguna página.

## Cloudflare Turnstile — bots en el registro

| | |
|---|---|
| Para qué | Que no se registren robots |
| Costo | Gratis. Funciona aunque el sitio no esté en Cloudflare |

**Regla propia:** el token se valida **en el servidor**. Mostrar el cuadrito y no verificarlo no
protege nada (`seguridad.md` §7.4).

## Resend — los mails de una cohorte (21/09/2026)

Una compra de cohorte genera **dos mails** (`src/datos/resend.ts`, ninguno lanza: devuelven `boolean`):

1. **Confirmación de pago** (`enviarMailConfirmacion`): lo manda el webhook de Mercado Pago; trae el link
   de un solo uso al formulario `/inscripcion/completar` (elegir contraseña + datos).
2. **«Acceso a tu curso»** (`enviarMailAccesoCurso`): se manda UNA vez cuando la persona completa el
   formulario y entra a su panel (`completarInscripcion`, `src/acciones/cohortes.ts`). Botón permanente a
   `/login?volverA=/dashboard` + instrucciones paso a paso. El link del mail 1 vence; este no.

El envío del mail 2 pasa siempre por `src/datos/accesoCurso.ts` (`enviarAccesoCurso`), que además anota en
`cohorte_inscripciones.acceso_enviado_en` / `acceso_error` (`0029`). El admin lo ve y lo reenvía desde
`/admin/cohortes/[id]` → Inscriptos (una persona o «los que faltan»). «Enviado» = Resend lo aceptó, no
que la persona lo abrió: un rebote o spam se ve en el panel de Resend.

### Mails de marketing: consentimiento y baja (02/10/2026, `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_embudo.md` §3)

Regla: **ningún mail de marketing sale sin pasar por `puedeRecibir()`** (`src/dominio/marketing/consentimiento.ts`),
y **todos** salen por `enviarLoteMarketing()` (`src/datos/resend.ts`), que agrega el pie "Dejar de recibir estos
mails" y los headers `List-Unsubscribe` + `List-Unsubscribe-Post` (baja de un clic, RFC 8058).

- El consentimiento vive en la tabla `contactos` (`0047_embudo.sql`): `estado` (`sin_respuesta` / `acepta` / `baja`)
  y `preferencia` (`todo` / `solo_cohortes`). Solo la propia persona lo sube (`/regalo`, lista de espera,
  `/preferencias`); nada del código lo marca "acepta" por su cuenta. Quien está de `baja` no recibe nada de marketing.
- Novedades y campañas por segmento: solo `acepta` + `todo`. Lanzamientos: `acepta`. Libro: compró y no está de baja.
  Carrito y mails 1 a 1 de Juan: cualquiera que no esté de baja. Tabla completa en el plan.
- La baja nunca se hace con un GET (los antivirus abren los links solos): `/api/baja` solo da de baja por POST y
  `/preferencias` pide un botón.
- Los textos son plantillas editables (`plantillas_mail`); una plantilla en **borrador nunca se envía**.
- Los mails transaccionales (pago, acceso, recordatorio de clase, avisos de cohorte) **no cambian** y no pasan por esto.
- Se usa `/emails/batch` de Resend (hasta 100 por pedido) para no chocar con el límite de pedidos por segundo.

## Meta Pixel + Conversions API — medir la publicidad de Instagram *(en uso desde el 21/09/2026)*

| | |
|---|---|
| Para qué | Que Meta sepa qué hace la gente que llega desde un anuncio (visita, consulta, inicio de pago) y optimice la campaña |
| Pixel ID | `980021411306320` (no es secreto). Variable: `NEXT_PUBLIC_META_PIXEL_ID`, **solo en Vercel → Production** |
| Código | `dominio/marketing/meta.ts` (reglas puras), `componentesmapa/marketing/MetaPixel.tsx` (carga y eventos), `ui/BannerCookies.tsx` + `ui/BotonCookies.tsx` (aviso) |

**Reglas propias:**
1. **Solo con consentimiento.** El Pixel es seguimiento de terceros: no se descarga nada de Meta hasta que la persona
   acepta el aviso de cookies (cookie `jn_cookies=si`, un año). «Rechazar» pesa igual que «Aceptar» y se puede cambiar
   desde el botón «Cookies» del pie. Si pasa de aceptar a rechazar, la página se recarga (es la única forma limpia de
   sacar el script ya cargado).
2. **Solo en la vidriera.** Nunca en el panel del alumno, el admin, la cuenta ni el flujo de inscripción
   (`debeSeguirse()`); ahí tampoco aparece el aviso.
3. **Solo en producción.** Sin `NEXT_PUBLIC_META_PIXEL_ID` (desarrollo) no hay Pixel ni aviso.
4. **Eventos del navegador:** `PageView` (cada página pública), `Lead` (clic a WhatsApp), `InitiateCheckout`
   (botón «Inscribirme y pagar»). Se detectan con listeners delegados: no se toca el HTML de la landing.
5. **`Purchase` NO sale del navegador** (no sabe si se pagó): lo manda el servidor (Conversions API, **etapa 2, en
   uso desde el 21/09/2026**) cuando el webhook de Mercado Pago confirma el pago. Cómo funciona:
   - Al **iniciar la inscripción** (`iniciarInscripcion`) se guardan, **solo si la persona aceptó las cookies**, la
     marca de consentimiento, `_fbp`, `_fbc`, IP y navegador (`cohorte_inscripciones.meta_*`, migración `0032`).
     Sin consentimiento no se guarda nada y no se envía nada.
   - Al final del webhook, `enviarCompraAMeta` (`src/datos/meta.ts`) arma el evento (`dominio/marketing/meta.ts`,
     `armarEventoCompra`) y lo manda a Meta. `event_id` = `compra-<id de inscripción>` (estable: si el aviso llega
     dos veces, Meta cuenta una), email y nombre **hasheados** (SHA-256), moneda ARS, monto real del pago.
   - **Nunca puede afectar una compra:** no lanza, tiene tope de 4 s, va DESPUÉS de otorgar el acceso, mandar el mail
     y crear la tarjeta, y el webhook lo llama dentro de un `try/catch`. Si falla, queda `meta_error` en la
     inscripción y un `console.error` en los logs de Vercel; la compra sigue igual. El estado se ve en la columna
     «Compra avisada a Meta» del Excel de `/admin/personas` (`estadoMeta`, `dominio/compras/reporteCompras.ts`).
   - Si la migración `0032` no está corrida, la compra tampoco se rompe: `iniciarInscripcion` reintenta sin los datos
     de Meta y lo deja en el log.
   - Variables: `META_CAPI_TOKEN` (secreta), `META_TEST_EVENT_CODE` (opcional, para probar), `META_API_VERSION`
     (opcional). Es un área crítica (`areas-criticas.md`): tests en `mercadopago/route.test.ts` (se llama una vez;
     Meta roto no cambia la respuesta; no se llama si el pago no está aprobado ni si ya estaba procesado).
6. **CSP:** `script-src` suma `connect.facebook.net`; `connect-src` suma `www.facebook.com` y `connect.facebook.net`;
   `img-src` suma `www.facebook.com`.
7. El texto de `/legal/cookies` y `/legal/privacidad` (editables desde el admin) tiene que mencionar el Pixel de Meta.

## Comunidad — propia, dentro de la plataforma *(Skool ya no existe)*

**Desde el 07/10/2026 la comunidad es propia** (`/comunidad`, abierta a cuentas gratis y cohortes) y Skool está
fuera de la web: no queda ningún link ni mención en `src/` ni en `public/`. Juan migró la gente y el contenido a mano.
Plan y especificación: `ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md` y `docs/comunidad/`.

Reglas que siguen vigentes: la comunidad **no manda mails** (sus avisos van a una campanita dentro del panel), es
**independiente de las rutas del mapa**, no agrega nada a `/admin` y no toca pagos, mail de acceso ni login.
No hay links a plataformas externas en el panel del alumno ni en los mails (pedido de Juan, 21/09/2026).

~~Decisión del 31/08/2026: «Skool es aparte, no se integra ni se sincroniza».~~ Reemplazada el 06/10/2026 (Skool se
cierra) y cumplida el 07/10/2026.

---

# Parte C — La regla de oro de los pagos

Aplica igual a Mercado Pago, Stripe y PayPal. Está aparte porque **es donde se pierde plata**, y
porque las seis reglas se rompen siempre en el mismo orden.

1. **Verificar la firma de todo aviso que llega.** Sin firma válida, se descarta y se anota.
   **Por qué:** la dirección que recibe los avisos es pública. Sin verificar la firma, cualquiera que
   la descubra se regala una suscripción mandando un mensaje.

2. **El mismo aviso puede llegar dos, tres o diez veces.** Procesarlo de nuevo **nunca** puede dar
   acceso doble ni cobrar doble. Cada aviso trae un identificador: si ya se procesó, se responde que
   sí y no se hace nada más.
   **Por qué:** los reenvíos no son una falla, son cómo funcionan estos servicios. Si tu código
   asume que llega una sola vez, tu código está roto desde el primer día.

3. **Responder rápido, trabajar después.** Se contesta que se recibió, y recién ahí se hace el
   trabajo pesado.
   **Por qué:** si tardás, el proveedor asume que falló y reenvía. Terminás con el problema del
   punto 2, multiplicado.

4. **Antes de otorgar el acceso, preguntarle al proveedor el estado real del pago.** No alcanza con
   lo que dice el aviso.

5. **El acceso se otorga por el aviso, nunca porque el navegador volvió a la página de "gracias".**
   **Por qué:** esa página se abre escribiendo la dirección. Y al revés: mucha gente paga y cierra el
   navegador antes de volver — si dependés de eso, pagaron y no tienen acceso.

6. **Todo aviso recibido se guarda, aunque se descarte.**
   **Por qué:** el día que alguien diga "pagué y no me dieron acceso", eso es lo único que permite
   saber qué pasó de verdad.

**Y la regla que rige hoy, mientras nada de esto exista:** todo botón de compra sin sistema real
detrás dice **exactamente `REVISION`**. Ningún botón simula un checkout, pide datos de pago ni inventa
una pasarela (`JNGUITARRA_V1/CLAUDE.md` §6).

---

## Qué NO le corresponde a este documento

- **Qué claves son secretas y cómo se guardan** → `seguridad.md` §2.
- **Dónde corre el código que llama a estos servicios** → `servidores.md` §1.
- **Cómo se organiza ese código** → `backend.md` §1.
- **Qué proveedor se elige y cuándo** → es una decisión abierta, en `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) §9.
