---
name: proyecto-taller-verano-diciembre-2026
description: "Taller de verano (2 encuentros, bajo costo, lúdico) lunes 28 y martes 29/12 a las 20 hs; decisiones de Juan del 15/12/2026 y qué falta"
metadata:
  node_type: memory
  type: project
  originSessionId: 5e4bca24-876b-4485-a048-481aecae4397
  modified: 2026-12-15T20:32:58.628Z
---

Decisiones de Juan (15/12/2026):
- **ACTUALIZADO 15/12 (tarde):** Juan viaja a Buenos Aires la noche del 29, así que el taller pasa a **domingo 27 y lunes 28 de diciembre, 19 hs** (Juan confirmó 19 hs, no 20). Título: «Sutilezas en las zambas y chacareras» (portada en `MARKETING/EDITOR_IA/portadas/sutilezas en las zambas y chacareras.png`). Regalo opcional: membresía de 3 meses a quienes pagan el taller (a mano si son pocos). Landing = reutilizar Ritmos Folclóricos (`producto='ritmosfolk'`).
- **Estado 15/12 noche:** la cohorte del taller es la id 5 (`producto='ritmosfolk'`, «Sutilezas en las Zambas y Chacareras», $20.000, USD 20, cupo 50, 2 clases) pero estaba en **cerrada**: hay que pasarla a Abierta. Armado (sin publicar): migración `0140_cohorte_landing.sql` (Juan la corre a mano) + tarjeta «Landing de la cohorte» en `/admin/cohortes/[id]` → Ajustes; la landing `/cursos/ritmosfolk` y su `/inscripcion` leen esos textos. Pendiente: cuotas por cohorte (el pago ofrece 1 o 2 cuotas, fijo en código) y `/cursos/cohortes/[id]`. Arreglé el hook `python3` con un entorno en `C:\Users\dell\.claude\py3` (PATH de usuario; vale al reabrir Claude Code).
- **Taller de verano (versión anterior, lunes 28 y martes 29):** pago único, 2 encuentros de 1:30 hs. Tono lúdico, súper tranquilo, de bajo costo. Queda grabado en la plataforma, con PDF y apps complementarias. Precio sin definir (propuse $20.000, no lo confirmó).
- **Temática sugerida por los cuestionarios:** ritmos y rasgueos folclóricos (11 de 20 objetivos escritos); armonía es la segunda (4 de 20).
- **Ritmos Folclóricos se retoma, más corto y más barato** (la cohorte del 21/11 tuvo 0 inscriptos).
- **Membresía:** no es mensual. Se vende 3 meses ($30.000) y 1 año ($80.000), pago único por Mercado Pago; `suscripciones_mp` tiene 0 filas (nadie con débito automático). Las 3 membresías regaladas NO se marcan en la base: Juan dijo que no hace falta migración.
- **Venta por Tiendup:** el aviso de venta ya llega a la web (`/api/webhooks/tiendup-sale`) pero no da acceso ni manda mail. Hay que armar el mail automático con el acceso (zona crítica: pagos y mails; pedirle OK a Juan antes de tocar).
- **Pendiente de Juan:** numeración de las 4 ediciones de cohortes; si quiere `/cursos/cohortes` (listado + landing automática); inventario de documentación para archivar.

**Why:** foco único en vender; los activos de 30 días son el público más cercano.
**How to apply:** ver [[feedback-contar-bien-personas-y-etiquetas]] antes de dar cifras; textos de los mails en la voz de Juan (AVATAR.md) y en tabla para su aprobación.
