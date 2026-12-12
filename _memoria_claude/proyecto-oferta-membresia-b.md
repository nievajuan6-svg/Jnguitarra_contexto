---
name: proyecto-oferta-membresia-b
description: Oferta B de la web (09/11/2026): una membresía en 3 accesos, sin Ruta única ni prueba; qué está hecho y qué falta probar
metadata:
  type: project
---

Juan eligió la «opción B»: UNA membresía en tres plazos — Mensual $12.000 (débito automático MP, solo Argentina), 3 meses $30.000 (USD 30) y 1 año $100.000 (USD 90), estos dos de pago único por Checkout Pro (pedido `suscripcion` con `producto_id` = meses). Sin Ruta única, sin subrutas, sin prueba gratis. Todas las landings son puertas a lo mismo; el prototipo `docs/prototipos/landing-tipica-ofertas.html` es la fuente de verdad de los textos. Cuentas creadas desde 10/11/2026 (`cuentasNuevasDesde`, ajustable) son gratis desde el día 1, sin avisos de corte.

**Why:** simplificar el negocio para testear qué ve la gente y trabajar ordenado.
**How to apply:** no reintroducir cobros por ruta; precios de 3m/1a salen de `ConfigMembresia` (o de fábrica). Pendiente de Juan: correr migraciones 0114 y 0115, cargar precio mensual, probar en real el débito automático (nunca probado) y el pago único; commit/push los hace él. Detalle en `docs/bitacora.md` (09/11/2026). Ver [[mudanza-2026-11-08]].
