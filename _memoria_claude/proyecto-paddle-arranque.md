---
name: proyecto-paddle-arranque
description: "Qué hacer cuando Juan dice \"vamos a trabajar en Paddle\": archivos a leer, pasos para decirle, cuidados (cobros internacionales del libro y la oferta libro + membresía)"
metadata:
  node_type: memory
  type: project
  originSessionId: 5ac6076e-f50d-4009-9149-886d3eab2f5e
  modified: 2026-11-27T03:21:20.033Z
---

Juan abre sesión en la raíz del repo y dice «vamos a trabajar en Paddle». Hay que saber qué hacer y qué pedirle (2026-11-26).

**ACTUALIZACIÓN 2026-11-27 (Juan): Paddle YA NO es urgente.** No sobreingenierizar hasta las primeras 20-30 membresías: se cobra como hoy (Mercado Pago; afuera, PayPal a mano con formulario + botón «Habilitar acceso»). Modelo de referencia: Tus Clases de Guitarra (pago único por período). Si Juan dice «Paddle», preguntar si ya llegó al umbral antes de arrancar; los pasos de abajo valen cuando decida automatizar cobros del exterior. Ver `DIRECCION/IDEAS_A_FUTURO.md` → «Web como sistema de venta».

**Por qué importa:** Mercado Pago no cobra el libro a nivel internacional; Lemon Squeezy (el proveedor previsto) dejó de aceptar tiendas el 2026-11-16 y deja de cobrar el 2027-03-31. Paddle destraba vender el libro solo y la oferta LIBRO + membresía (3 meses o 1 año, «socio fundador») en su web. TiendUp (USD 9/mes) sigue vendiendo el libro hasta probar un cobro real con Paddle. Vercel Pro (USD 20/mes) antes de cobrar real: Hobby es no comercial.

**Leer primero (rangos, no enteros):**
- `TECNOLOGIA/JNGUITARRA_V2/docs/bitacora.md` líneas ~45-57 (entradas del 21/11/2026: 0118 y textos pensados para Paddle).
- `TECNOLOGIA/JNGUITARRA_V2/docs/plan_proxima_sesion.md` y `PLAN_MEMBRESIA.md` (buscar «Paddle»).
- Base del plan: documentos de Lemon en `_ARCHIVO/TECNOLOGIA_ARCHIVO/JNGUITARRA_V2/docs/archivo/` (`plan_leemon.md`, `lemonsqueezy-integracion-jnguitarra.md`).
- `DIRECCION/IDEAS_A_FUTURO.md` → bloque «Web como sistema de venta».

**Pasos para decirle a Juan (en este orden):**
1. Mandar la consulta a Paddle (ya escrita, en inglés): ¿aceptan libro digital y membresía como acceso a plataforma? Es lo que puede demorar y cambia todo. Paddle puede rechazar: la membresía se presenta como plataforma, los vivos son extra ocasional, las cohortes se pagan aparte sin Paddle.
2. Correr en Supabase las migraciones `0117` y `0118` (las corre Juan).
3. Crear cuenta sandbox (de prueba) y pasarme los datos sin pegar claves en el chat (van a `.env` local).
4. Claude construye: checkout, webhook con firma `Paddle-Signature` y acceso al libro y a la membresía; **nunca dar acceso sin cobro comprobado**. El código de Paddle todavía no está hecho («nada construido»): es más que «configurar».
5. Cobro de prueba de punta a punta en sandbox.
6. Activar cuenta real; antes, Vercel Pro.

**Reglas al tocar esto:** pagos es zona crítica (`docs/reglas/areas-criticas.md`): solo con pedido explícito de Juan, entrada en `docs/bitacora.md`, comparar con el tag `v-estable-pagos-mail-login-2026-09-14`; Juan corre migraciones y decide commit/push; decir «sin probar» lo que no se probó. Primero reportar qué falta y decir en 1 línea cómo se comprueba cada paso.

Relacionado: [[proyecto-oferta-membresia-b]], [[proyecto-foco-primera-venta]].
