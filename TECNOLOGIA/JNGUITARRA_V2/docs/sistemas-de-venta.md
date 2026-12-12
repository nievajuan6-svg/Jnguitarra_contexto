# Sistemas de venta y acceso — el mapa ordenado

> **Actualización 09/11/2026:** las **subrutas ya no se venden** (nunca se había vendido una): la ruta se compra completa o se entra con la membresía; sus cursos pasaron a llamarse **módulos**. Las filas de «Subruta» de abajo describen lo que había y quedan solo como historia. Además: **sin candado por nivel**, **la primera clase de cada ruta es gratis y sin cuenta**, y la membresía se puede dar **a mano** (30 días, 1 año o sin vencimiento) desde la ficha de la persona. Detalle en `docs/plan_landing_unica.md` y `docs/bitacora.md`.

**Escrito el 04/11/2026** (auditoría de los cinco sistemas, a pedido de Juan: «ordenar y empaquetar»). Es el documento que faltaba: dice **qué se vende, quién cobra, dónde queda el acceso, cuánto dura y qué pantalla lo muestra**. Si cambiás uno de estos sistemas, actualizá esta página.

## La regla que ordena todo
Hay **cuatro formas de acceso** y se nombran siempre igual:

| Para la gente | Interno (tabla / código) | Cuánto dura | Cómo se paga |
|---|---|---|---|
| **Ruta** | `enrollments` · `ruta` | **1 año** desde la compra (`DIAS_COMPRA_RUTA`), días fijos | Pago único, Mercado Pago (Checkout Pro) |
| **Subruta** | `subruta_enrollments` · `subruta` | **1 año** | Pago único, Mercado Pago |
| **Membresía** | `subscriptions` + `suscripciones_mp` · `suscripcion` | **Mientras se siga pagando.** Mercado Pago cobra solo cada mes, el mismo día. Si se cancela o el cobro falla, conserva lo ya pagado (hasta el próximo cobro + 3 días de gracia) | **Débito automático** de Mercado Pago |
| **Cohorte** (EGC, Ritmos) | `cohorte_inscripciones` · `cohorte` | **Sin vencimiento en el código** (confirmada = acceso). Es una decisión a documentar, no un olvido | Mercado Pago (ARS) o Tiendup/a mano (USD) |
| **Libro** | `contactos.compro_libro` · `libro` | Sin vencimiento (el link lo desactiva el admin) | Tiendup (Zapier → webhook) |

«1 año» es de **rutas y subrutas**; la **membresía no tiene «1 año»**: es mensual y se renueva sola, como cualquier suscripción (así debe ser). Las pantallas lo dicen por separado (`BENEFICIOS_COMPRA` y `BENEFICIOS_MEMBRESIA`).

## Quién cobra y por qué camino de código

| Producto | Compra | Cobro | Confirmación |
|---|---|---|---|
| Ruta, subruta | `/comprar/ruta/[id]`, `/comprar/subruta/[id]` | `acciones/compras.ts → iniciarCompra` → `pedidos` → Checkout Pro | Webhook (`type=payment`) → `datos/pedidosConfirmar.ts` |
| Membresía | `/membresia` → `/comprar/suscripcion` | `iniciarCompra` → `datos/suscripcionesMp.ts` → **suscripción de Mercado Pago** | Webhook (`subscription_*` o el pago) → `reconciliarSuscripcion` (re-consulta la API); cron diario `/api/cron/suscripciones` |
| Cohorte | `/cursos/*/inscripcion` | `acciones/cohortes.ts → iniciarInscripcion` → Checkout Pro | Webhook (rama de cohortes de `route.ts`) |
| Libro | `/libros` (link de Tiendup) | Tiendup | `webhooks/tiendup-sale` |

**No se tocó** `iniciarInscripcion`, la rama de cohortes del webhook, `crearPreferencia`, la firma ni el flujo de Tiendup.

## De dónde sale el precio (un solo lugar por producto)
- Ruta, subruta y **membresía**: `precios_venta` (Contenido web → Mapa de cursos). El precio de fundador del primer mes y las fechas de la membresía: `admin_preferencias` (clave `membresia`), en el mismo panel.
- Cohorte: `cohortes.precio_ars` y `precio_usd`. Libro: lo define Tiendup.
- Se sacó (04/11/2026) el viejo «Precio de suscripción (USD / 30 días)» de Configuración: no cambiaba nada de lo que se cobra y confundía.

## Cómo se anotan las ventas (Métricas → Ventas)
`registrarVenta` (`datos/ventas.ts`, `pago_ref` único). Rutas y subrutas se anotan como `ruta` (el nombre queda en `detalle`); la membresía, como `suscripcion`, **un cobro por mes** (`sus:<id>:<n>`); el libro, `libro`. Las compras en **«Modo prueba» ya no se anotan como ventas reales** (corregido el 04/11/2026: antes ensuciaban Métricas). **Cohortes de Mercado Pago no pasan por `ventas`**: Métricas las cuenta aparte, con ingreso **aproximado** (pagos × precio actual).

## Lo que se arregló en este orden (04/11/2026)
- Textos falsos: «las 6 rutas» (Mis compras, selector de rol) → «todo el mapa»; cancelar la membresía ya no dice «perdés el acceso de inmediato».
- «Suscripción» → **«Membresía»** en todo lo que ve la gente (el código y la base conservan `subscription`/`suscripcion`: renombrarlos no vale el riesgo).
- La regla «suscripción vigente» estaba escrita a mano en cuatro lugares: ahora es una sola función (`dominio/membresia/membresia.ts → suscripcionVigente`).
- Compras de prueba fuera de las ventas reales.
- Tests nuevos: `iniciarCompra` (antes sin ninguno), el reconciliador de suscripciones, el webhook de suscripciones.

## Lo que queda (en orden de importancia; nada es urgente)
1. **Idempotencia de `pedidosConfirmar`** (rutas/subrutas): el acceso se otorga *antes* de marcar el pedido; con dos avisos simultáneos podrían insertarse dos filas de `enrollments` y salir el mail dos veces. Riesgo bajo. Arreglo: marcar el pedido primero con `update … where estado = 'pendiente'` (cambio de orden de dos bloques). Requiere ajustar sus tests; lo hago cuando lo pidas.
2. **Tests de `datos/mapa/acceso.ts`** (la función más crítica del acceso, sin ningún test): `tieneAccesoARuta`, `tieneAccesoAlCursoDe`, duraciones.
3. **Cohortes sin vencimiento**: confirmar si es lo que querés o si deben vencer.
4. **Cohortes de Mercado Pago en `ventas`** con el monto real (uniformaría Métricas): toca el webhook de cohortes, solo con tests y tu OK.
5. «Mis compras» muestra el precio de hoy en las rutas y 0 en subrutas/membresía (no queda guardado lo pagado).
6. Fusionar `otorgarEnrollment` y `otorgarEnrollmentSubruta` (casi idénticas), y borrar 4 carpetas vacías (`app/checkout/*`, `app/compra-ok`, `app/(plataforma)/compra-ejecutar`).
7. El webhook de cohortes no compara el monto cobrado con el precio (los pedidos sí).
