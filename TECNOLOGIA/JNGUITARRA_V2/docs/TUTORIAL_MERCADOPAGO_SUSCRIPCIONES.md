# Tutorial: activar el débito automático de la membresía en Mercado Pago

**Escrito el 04/11/2026.** Para Juan, paso a paso. El código ya está hecho y probado con simulaciones (`src/datos/suscripcionesMp.ts`); lo que falta es **configurar tu cuenta de Mercado Pago** y **comprobar tres cosas con una compra de prueba** antes de abrir la venta. Nada de esto toca los pagos de rutas, subrutas ni cohortes, que siguen igual.

## Cómo funciona (en tres líneas)
1. La persona toca «Sumarme a la membresía» y va a **la página de Mercado Pago** a autorizar el débito con su tarjeta.
2. **Mercado Pago cobra solo cada mes, siempre el mismo día** (el del primer cobro), como cualquier suscripción.
3. Nosotros **no cobramos ni contamos nada**: cada vez que Mercado Pago nos avisa (y una vez por día de repaso) **le preguntamos cómo está la suscripción** y dejamos el acceso al día. Si la persona cancela, deja de cobrarse y **conserva lo ya pagado** hasta el próximo cobro.

## Qué necesitás hacer vos

### 1. ¿Una API nueva? En principio no
Según la documentación de Mercado Pago, las suscripciones usan **la misma aplicación y el mismo Access Token** que ya tenés cargado para los pagos (`MERCADOPAGO_ACCESS_TOKEN` en Vercel). No hay variables de entorno nuevas. **A comprobar en tu panel** (paso 4): si al crear la primera suscripción Mercado Pago responde un error de permisos, avisame y vemos qué pide tu cuenta.

### 2. Correr las dos migraciones (SQL Editor de Supabase)
Pegá y ejecutá, en este orden: `supabase/migrations/0111_membresia.sql` y `supabase/migrations/0112_suscripciones_mp.sql`. Después, `supabase/verificar_migraciones.sql` tiene que decir OK en las dos.

### 3. Activar los avisos de suscripciones (esto es lo importante)
1. Entrá a <https://www.mercadopago.com.ar/developers/panel> → tu aplicación → **Webhooks** → **Configurar notificaciones**.
2. En **Modo productivo**, la URL tiene que ser `https://jnguitarra.com/api/webhooks/mercadopago` (la misma de siempre).
3. En **Eventos**, además de **Pagos** (ya tildado), tildá **Planes y suscripciones** (los tres: `subscription_preapproval`, `subscription_preapproval_plan` y `subscription_authorized_payment`).
4. Guardá. La «clave secreta» no cambia (es la misma `MERCADOPAGO_WEBHOOK_SECRET`).

> Aunque los avisos de suscripción no llegaran, hay dos redes de seguridad: el aviso de **pago** de cada cobro mensual también dispara el repaso, y un **cron diario** (`/api/cron/suscripciones`, 9:00 de Argentina) re-consulta todas las suscripciones vivas.

### 4. Cargar el precio y probar (en este orden)
1. En el panel: **Contenido web → Mapa de cursos → Membresía**. Cargá el **precio mensual** (por ejemplo `15000`). Si querés, el **precio de fundador del primer mes** y las **fechas** (lanzamiento y corte). Dejá la membresía **apagada** por ahora.
2. Verificá que **«Modo prueba»** está puesto (así solo vos podés pagar).
3. **Prendé** la membresía y entrá a `/membresia` con tu cuenta de admin. Tocá **«Sumarme a la membresía»**.
4. Vas a la página de Mercado Pago. Pagá con **tu tarjeta** (es un cobro real; después lo cancelás desde «Mis compras» y, si querés, pedís el reintegro) o con una **cuenta de prueba** de Mercado Pago si ya tenés credenciales de prueba cargadas.
5. Volvé al panel y revisá el **checklist de abajo**.

## Checklist de la primera compra de prueba

Las tres primeras son las **cosas que no pude comprobar sin una cuenta real** (la documentación no las confirma). Si alguna falla, no se rompe nada ni se regala acceso: el código queda en «esperar» y lo dice. Pasame lo que veas y lo corrijo en un solo lugar (`dominio/membresia/suscripcionMp.ts → leerSuscripcionMp`).

| # | Qué mirar | Cómo | Si falla |
|---|---|---|---|
| 1 | **Te lleva a la página de Mercado Pago** (el link `init_point`) | Al tocar el botón | Aparece «No se pudo conectar con Mercado Pago…». Mirá el log de Vercel: dice el error de Mercado Pago. |
| 2 | **Mercado Pago informa los cobros** (`summarized.charged_quantity`) | Después de pagar, en Supabase: `select preapproval_id, estado, cobros, proximo_cobro from suscripciones_mp order by creada_en desc limit 3;` → `estado = autorizada`, `cobros = 1` | Si `cobros` queda en 0, la nota del aviso dice «no informó cuántos cobros hubo» y **no hay acceso**: pasame la respuesta (`select payload, nota from webhooks_mercadopago order by id desc limit 5;`). |
| 3 | **Los avisos llegan y se entienden** (a qué corresponde cada `data.id`) | `select * from webhooks_mercadopago order by id desc limit 10;` → una fila de `subscription_preapproval` y/o `subscription_authorized_payment`, con la nota «Acceso al día hasta …» | Si dice «No hay ninguna suscripción registrada con el id…», pasame esa fila. |
| 4 | **Hay acceso** | `select user_id, status, expires_at from subscriptions order by activated_at desc limit 3;` → `status = active`, `expires_at` ≈ **próximo cobro + 3 días** | — |
| 5 | **La venta quedó anotada** (o no, en modo prueba) | Métricas → Ventas. En modo prueba **no** aparece (es a propósito). | — |
| 6 | **Llegó el mail** de bienvenida a la membresía | Tu casilla | Revisá Resend. |
| 7 | **Cancelar conserva lo pagado** | «Mis compras» → «Cancelar membresía». En Mercado Pago la suscripción figura **cancelada**; en `subscriptions` queda `active` hasta `expires_at` | Si Mercado Pago no pudo cancelar, la web lo dice y **no** muestra «cancelada». |
| 8 | **Precio de fundador** (si lo cargaste) | Con una cuenta anterior al lanzamiento: la página de pago muestra el precio de fundador; después del primer cobro, `suscripciones_mp.monto_ars` vuelve al precio común | Si dice «NO se pudo pasar al precio común», se reintenta solo; si persiste, avisame. |

**Lo que no se puede probar en un día:** el **segundo cobro** (un mes después). Está cubierto por tests y por el repaso diario; **mirá la suscripción el día del segundo cobro** (`proximo_cobro`): `cobros` tiene que pasar a 2 y `expires_at` correrse un mes.

## Abrir la venta
Cuando el checklist esté bien: **Configuración → «Modo prueba / Real»** en «Real». Recién ahí cualquiera puede pagar. Antes de eso, mandá el aviso a la base (con la fecha de corte) y escribí los mails de miembro.

## Si algo sale mal
- **Alguien pagó y no tiene acceso:** buscá su mail en `suscripciones_mp`. Si `cobros = 0` con la suscripción autorizada, mirá la última nota en `webhooks_mercadopago`. Mientras se resuelve, podés dar el acceso a mano desde su ficha (Personas).
- **Alguien quiere que no se le cobre más y la web falla:** cancelala desde tu panel de Mercado Pago (Suscripciones). Al próximo repaso diario el acceso se ajusta solo.
- **Un cobro rechazado:** Mercado Pago reintenta. El acceso aguanta 3 días después de la fecha de cobro; si no se cobra, se cierra solo.
