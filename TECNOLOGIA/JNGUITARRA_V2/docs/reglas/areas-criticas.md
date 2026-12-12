# Áreas críticas — pagos, mail y login

Escrito el 14/09/2026, a pedido de Juan. Estas tres áreas mueven dinero real,
dejan o no dejan entrar gente al sitio, y mandan (o dejan de mandar) mails a
alumnos. Un bug acá no se nota en un review superficial — se nota cuando
alguien pagó y no quedó inscripto, o no pudo entrar a su cuenta, o nunca
recibió la confirmación. El costo es dinero o confianza, no una pantalla fea.
Por eso tienen su propio documento en vez de vivir mezcladas en
`seguridad.md` o `integraciones.md`: acá no importa el cómo general, importa
qué archivo puntual no se toca sin cuidado extra.

## Punto de retorno

El commit `b761c8e` (14/09/2026, working tree limpio, los tres sistemas
verificados funcionando) quedó marcado en GitHub como:

- Tag: `v-estable-pagos-mail-login-2026-09-14`
- Rama: `backup/pagos-mail-login-2026-09-14`

Ninguno de los dos se toca después — si hace falta otro punto de retorno más
adelante, se crea uno nuevo con su fecha, este queda como está.

Antes de asumir que un cambio en cualquiera de las áreas de abajo es seguro,
comparar contra ese punto:

```bash
git diff v-estable-pagos-mail-login-2026-09-14 -- <ruta del archivo>
```

## Pagos — Mercado Pago

- `src/datos/mercadopago.ts` — envoltorio único contra la API de Mercado
  Pago (Checkout Pro, consulta de pagos).
- `src/app/api/webhooks/mercadopago/route.ts` — recibe los avisos de pago,
  valida la firma HMAC, dispara la confirmación de inscripción.
- `src/app/api/webhooks/tiendup-sale/route.ts` — webhook de la otra vía de
  venta (Tiendup).
- `src/acciones/cohortes.ts` — arma el flujo de compra de cohortes.
- `src/acciones/compras.ts`, `src/datos/{pedidos,pedidosConfirmar,productoVenta,ventasAbiertas}.ts` y
  `src/dominio/ventas/{precios,pedidos,mensajes}.ts` (25/10/2026) — el flujo de compra de **subrutas, rutas y suscripción**
  (`/comprar/...`). Misma pantalla de pago que las cohortes; otra tabla (`pedidos`, migración 0086) y una **rama aparte** del
  webhook: un pago cuyo `external_reference` empieza con `pedido-` lo resuelve `confirmarPedidoAprobado`, el resto sigue por la
  rama de cohortes sin tocarse. El precio sale SIEMPRE de `precios_venta` en el momento de crear el pago (nunca del navegador), el
  acceso se da solo si el pago aprobado cubre el monto del pedido, y con el interruptor «Modo prueba» solo el admin puede pagar.
  Tests: `pedidosConfirmar.test.ts`, el caso de pedidos de `route.test.ts` y el de `crearPreferencia` en `mercadopago.test.ts`.
- `src/datos/suscripcionesMp.ts`, `src/dominio/membresia/{membresia,suscripcionMp}.ts`, `src/datos/{membresiaBase,membresiaAdmin,membresiaOferta}.ts`,
  la rama `subscription_*` / `suscripcion-<pedido>` de `webhooks/mercadopago/route.ts` y `src/app/api/cron/suscripciones/` (04/11/2026) — la
  **membresía con débito automático de Mercado Pago** (tabla `suscripciones_mp`, migración 0112; `docs/PLAN_MEMBRESIA.md`). Reglas propias:
  (1) **el acceso sale de re-consultar la suscripción a la API**, nunca de contar avisos ni del regreso del navegador (`reconciliarSuscripcion`);
  (2) **jamás se da acceso sin un cobro aprobado comprobado** (`summarized.charged_quantity ≥ 1`); si Mercado Pago no informa los cobros, se
  espera y se dice; (3) lo que va una sola vez por cobro (venta `sus:<id>:<n>`, mail, pedido) se reserva con un compare-and-set sobre
  `suscripciones_mp.cobros`; (4) cancelar se cancela **en Mercado Pago** primero y conserva lo ya pagado; (5) el precio de fundador se calcula
  en el servidor con la sesión y el pedido guarda ese monto. Lo que no se pudo verificar sin una cuenta real está listado en
  `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md` (checklist de la compra de prueba): no abrir «Modo real» antes de hacerla.
  Tests: `suscripcionMp.test.ts`, `suscripcionesMp.test.ts`, `compras.test.ts` y los casos de suscripción de `route.test.ts`.

**Regla:** todo cambio en estos archivos corre `mercadopago.test.ts`,
`webhooks/mercadopago/route.test.ts`, `pedidosConfirmar.test.ts`, `suscripcionesMp.test.ts` y `compras.test.ts` antes de mergear. Si el cambio toca la
validación de firma del webhook o el cálculo de montos, se pide una segunda
lectura humana — no alcanza con la revisión del agente que lo escribió.
**Por qué:** un fallo silencioso acá significa cobrar sin inscribir, o
inscribir sin haber cobrado.

## Mail — Resend

- `src/datos/resend.ts` — envoltorio único contra la API de Resend
  (confirmación de pago, recordatorio de clase, avisos del admin). Por
  regla propia del archivo, nunca lanza excepción: devuelve `boolean`.
- Consumidores: `src/acciones/admin.ts`, `src/acciones/cohortes.ts`,
  `src/app/api/cron/recordatorios-cohorte/route.ts`, `src/datos/cohortes.ts`,
  `src/datos/marketing.ts`, `src/datos/mapa/contacto.ts`,
  `src/datos/mapa/appFeedback.ts`, `src/datos/mapa/preguntas.ts`.

- Meta / Conversions API (21/09/2026): `src/datos/meta.ts` se llama al FINAL del webhook de Mercado Pago
  (`src/app/api/webhooks/mercadopago/route.ts`) y no puede afectar la compra (no lanza, tope de 4 s, `try/catch`).
  `iniciarInscripcion` guarda datos de la visita (`meta_*`) solo con consentimiento y, si faltan las columnas,
  reintenta sin ellas. Ver `integraciones.md` §Meta.
- Flujo de una cohorte (21/09/2026): pago → mail 1 (link al formulario) → `completarInscripcion`
  (`src/acciones/cohortes.ts`) → mail 2 «Acceso a tu curso» vía `src/datos/accesoCurso.ts`, que registra
  `acceso_enviado_en`/`acceso_error` en la inscripción (`0029`). El admin lo reenvía a mano desde
  `/admin/cohortes/[id]`. Ver `integraciones.md` §Resend.

**Regla:** `resend.ts` **no tiene test hoy** (no existe `resend.test.ts`).
Hasta que se agregue, todo cambio se prueba a mano contra una casilla real
antes de mergear, y se anota en `docs/bitacora.md` que se probó así.
**Por qué:** sin test automático, la única red de seguridad es la prueba
manual — saltearla es mandar el cambio a ciegas.

## Login / sesión — Supabase Auth

- `src/acciones/auth.ts` — Server Actions de login, registro, recuperar y
  restablecer contraseña, con rate-limiting y verificación Turnstile.
- `src/app/(acceso)/*` — páginas de login, registro, recuperar, restablecer.
- `src/app/auth/confirm/route.ts` — confirma el enlace de verificación por
  mail (corre sin sesión previa, excluido del middleware).
- `src/datos/supabase/servidor.ts`, `admin.ts`, `middleware.ts`,
  `sesionNav.ts`, `seguridad.ts` — clientes Supabase server-side y lógica de
  sesión.
- `src/middleware.ts` — la puerta del sitio, delega en
  `src/datos/supabase/middleware.ts`.
- `src/dominio/acceso/rutas.ts` — qué rutas son públicas o protegidas.
- `src/dominio/cuentas/roles.ts` — los 4 roles (`gratis`/`ruta`/`suscriptor`/`admin`).

**Regla:** `auth.ts` y el middleware de sesión tampoco tienen test unitario
— la cobertura real es `e2e/proteccion.spec.ts` (Playwright, corre en CI).
Si el cambio toca alguno de estos archivos, correr `npm run test:e2e` local
antes de mergear; `npm test` solo no alcanza.
**Por qué:** un agujero acá deja entrar a quien no debería, o deja afuera a
quien ya pagó.

**02/10/2026 (auditoría de velocidad):** la sesión se valida con `getClaims()` (verifica la firma del token; con la clave vieja simétrica cae al mismo `getUser()` de antes) en `datos/supabase/middleware.ts` y en `perfilActual()`. El middleware deja pasar sin validar los POST de Server Actions (`Next-Action`): cada acción valida la sesión por su cuenta (`exigirAdmin`/`exigirSesion`). Nunca `getSession()` a secas.

## Regla general para las tres áreas

Todo cambio en cualquiera de los archivos listados arriba se anota en
`docs/bitacora.md` **aunque el motivo parezca obvio** — es la única
excepción a la regla general de `AGENTS.md` §6 ("solo si no es obvio"),
justificada por lo sensible del área: acá interesa el rastro, no si hacía
falta explicarlo.

Lo que se descarta de este documento no se borra: se tacha con fecha y
motivo, como en el resto de `docs/reglas/`.
