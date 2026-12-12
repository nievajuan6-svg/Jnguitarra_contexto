# Plantillas de mail de Supabase Auth (issue #1)

**No se pueden aplicar desde acá.** Supabase Auth no expone las plantillas de mail por
la API con la clave `service_role` — solo desde el panel (*Authentication → Emails*) o
con la Management API y un token personal que este entorno no tiene. Las cinco plantillas
que el sitio necesita:

| Archivo | Plantilla en el panel de Supabase | Estado |
|---|---|---|
| `confirmacion.html` | Confirm signup | ⏳ **Volver a pegar (13/09/2026): el link pasó de `.RedirectTo` a `.SiteURL`, ver bug de abajo** |
| `restablecer.html` | Reset Password | ⏳ **Volver a pegar (13/09/2026), mismo motivo** |
| `change_email.html` | Change Email Address | ⏳ **Volver a pegar (13/09/2026), mismo motivo** |

`magic_link.html` se borró (13/09/2026): se retiró "entrar sin contraseña"
del sitio — para el usuario era indistinguible de "olvidé mi contraseña",
sin ninguna ventaja real. Ya no hace falta pegar nada de eso en el panel;
si la plantilla "Magic Link" sigue cargada ahí, se puede dejar así, no la
dispara nada.

`invite_user.html` se retiró del uso (13/09/2026, unificación de
invitaciones): "Invitar usuario" ya no manda el mail nativo de Supabase —
usa el mismo motor y el mismo mail (Resend, `enviarMailConfirmacion`) que
ya usan Mercado Pago y las cohortes. El archivo queda de referencia
histórica; no hace falta pegarlo en ningún lado.

`confirmacion.html` dispara al registrarse (`/registro`), con el link que confirma la
cuenta y cae en `/auth/confirm`. `restablecer.html` dispara al pedir "olvidé mi
contraseña" (`/recuperar`), con el link que lleva a `/restablecer`.

Las otras tres, desde el 05/09/2026, también tienen su flujo en la app:
- `magic_link.html` → `/entrar-sin-clave` ("entrar sin contraseña"), Server Action
  `pedirMagicLink` en `src/acciones/auth.ts`.
- `invite_user.html` → botón "Invitar usuario" en `/admin`, Server Action
  `invitarUsuario` en `src/acciones/admin.ts`. El link cae en `/restablecer` (la
  persona invitada elige ahí su primera contraseña, igual que en "olvidé mi
  contraseña").
- `change_email.html` → tarjeta "Cambiar email" en `/mi-cuenta`, Server Action
  `cambiarEmail` en `src/acciones/cuenta.ts`.

**Falta correr `supabase/migrations/0010_auth_extendido.sql`** en el SQL Editor de
Supabase antes de probar estos tres flujos: sin eso, `registrar_intento` y
`registrar_evento` rechazan los tipos nuevos (`magiclink`, `invitar_usuario`,
`cambio_email`) con un error de CHECK constraint.

Supabase no tiene una plantilla nativa de "bienvenida" — solo las de su propio flujo
(las cinco de la tabla). Si en algún momento se quiere un mail de bienvenida real
(después de confirmar), eso es un envío propio (Resend u otro servicio, no Supabase
Auth) — no está armado, y no es parte de este issue.

## ⚠️ Bug encontrado y corregido (05/09/2026): el botón del mail llevaba a "enlace inválido"

Las cinco plantillas usaban `{{ .ConfirmationURL }}` en el botón, siguiendo la
instrucción de "no tocar" que tenía esta misma guía. Esa variable arma un link que va
directo al servidor de Supabase (`https://<proyecto>.supabase.co/auth/v1/verify?...`),
no a `/auth/confirm` de este sitio, y no le pasa a esa ruta el `token_hash` que necesita.
Resultado real: alguien pedía "olvidé mi contraseña", tocaba el botón del mail, y
terminaba en `/login?error=enlace-invalido` en vez de en el formulario de nueva
contraseña.

`/auth/confirm` (`src/app/auth/confirm/route.ts`) espera `token_hash` y `type` como
parámetros en la URL de este sitio para poder validar el token del lado del servidor
(`supabase.auth.verifyOtp`) — así lo pide el patrón SSR de Supabase para Next.js. Por
eso el link del mail hay que armarlo a mano con `{{ .TokenHash }}`, no con
`{{ .ConfirmationURL }}`.

**Corregido en `confirmacion.html` y `restablecer.html`** usando:
```
{{ .RedirectTo }}&token_hash={{ .TokenHash }}
```
`.RedirectTo` ya trae `/auth/confirm?type=recovery` (o `?type=signup`, desde que
`pedirRecuperar`/`registrarse` en `src/acciones/auth.ts` arman ese `redirectTo` /
`emailRedirectTo` con el `type` incluido) — así el link respeta el dominio real desde
donde se pidió (producción, o un preview de Vercel), en vez de quedar fijo al Site URL
del panel.

`magic_link.html`, `invite_user.html` y `change_email.html` arrancaron con
`{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=...` (el patrón oficial
de Supabase para cuando ningún flujo arma un `redirectTo` propio, que era el caso el
05/09/2026). Al agregar `pedirMagicLink`, `invitarUsuario` y `cambiarEmail` —que sí
arman su propio `emailRedirectTo`/`redirectTo` con el `type` incluido— las tres
pasaron al mismo patrón que `restablecer.html`/`confirmacion.html`:
```
{{ .RedirectTo }}&token_hash={{ .TokenHash }}
```

## ⚠️ Segundo bug encontrado y corregido (13/09/2026): `.RedirectTo` volvió a romper el link, ahora con 404

Un alumno se registró gratis (`/registro`), tocó el botón del mail de confirmación, y
le apareció un 404 — "esta página no existe". La cuenta quedó creada en `profiles` (el
disparador de la base la crea al toque, sin esperar la confirmación) pero sin confirmar,
así que después tampoco pudo loguearse (mismo mensaje genérico que una contraseña mal
escrita, a propósito, ver `src/acciones/auth.ts`).

Causa: `.RedirectTo` depende de que el `emailRedirectTo`/`redirectTo` armado en el código
(`${origen}/auth/confirm?type=signup`, con `origen` sacado del header `Origin` del
pedido) esté en la lista blanca de **Authentication → URL Configuration → Redirect
URLs** del panel de Supabase. Si no está (o no coincide exacto), Supabase lo ignora en
silencio y usa el "Site URL" a secas, **sin el `?type=signup`** — y como el botón del
mail arma `{{ .RedirectTo }}&token_hash=...` (esperando que `.RedirectTo` YA traiga un
`?`), el resultado queda sin el `?` que separa la ruta de los parámetros: algo como
`https://jnguitarra.com&token_hash=xxx&type=signup`. El navegador lo lee como una ruta
literal que no existe → 404 de Next.js.

**Corregido en las cinco plantillas**, usando `.SiteURL` a mano en vez de `.RedirectTo`
— no depende de ninguna lista blanca, es simplemente el dominio que configuraste como
Site URL:
```
{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=signup
```
(`type=` cambia por plantilla: `signup`, `recovery`, `magiclink`, `invite`,
`email_change` — el mismo valor que ya usaba cada Server Action en `emailRedirectTo`.)

Esto **no reemplaza** revisar la lista blanca en el panel (segundo paso, igual de
importante): Authentication → URL Configuration → confirmar que **Site URL** sea
`https://jnguitarra.com` — si esa configuración está mal, el problema persiste aunque
las plantillas ya estén arregladas.

Nota aparte: el flujo de alta por una compra (Mercado Pago, `src/datos/mapa/cuentaAcceso.ts`)
**no pasa por estas plantillas** — arma el link él mismo con `generateLink()` y lo manda
por Resend (`enviarMailConfirmacion`), no por el sistema de mail de Supabase Auth. Ese
flujo nunca tuvo este bug.

## Cómo aplicarlas (Juan)

1. Supabase → el proyecto → **Authentication → Emails**.
2. Elegir la plantilla de la tabla de arriba y pegar el asunto sugerido (primera línea
   del archivo, en un comentario HTML) y el cuerpo **completo, tal cual quedó en el
   archivo del repo** — el botón ya trae el link armado a mano, no hace falta (ni
   conviene) tocarlo.
3. **Las cinco hay que volver a pegarlas** (aunque ya estuvieran aplicadas antes): el
   13/09/2026 el link volvió a `.SiteURL` en las cinco (ver el bug de arriba) — la
   versión que esté pegada hoy en el panel todavía usa `.RedirectTo`, rota.
4. Antes de pegar, confirmar en **Authentication → URL Configuration** que **Site URL**
   sea `https://jnguitarra.com` — el link nuevo depende de ese valor, no de la lista de
   Redirect URLs.
5. Mandarse un mail de prueba (registrarse con una cuenta descartable, o disparar el
   flujo correspondiente) antes de dar por terminado — el preview del panel de Supabase
   no siempre coincide con lo que llega de verdad a la bandeja. Probar hasta el final,
   tocando el botón del mail y confirmando adónde cae: "olvidé mi contraseña" e
   "invitar usuario" tienen que abrir el formulario de nueva contraseña
   (`/restablecer`), nunca `/login?error=...`.

## ⚠️ El copy es un borrador, no texto aprobado

Escrito para que la estructura y las variables estén bien, con el tono del sitio — pero
es texto nuevo, y `AGENTS.md` dice que el copy lo aprueba Juan antes de publicarse. Leer
antes de pegar; cambiar lo que no convenza.
