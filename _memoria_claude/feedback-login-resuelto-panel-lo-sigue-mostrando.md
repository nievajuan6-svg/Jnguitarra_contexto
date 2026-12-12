---
name: feedback-login-resuelto-panel-lo-sigue-mostrando
description: El problema de entrar a la web (clave/error y link auth/confirm repetido) ya está resuelto; el panel de Métricas lo sigue mostrando y no se puede quitar
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7be4d84d-76e3-4b72-a5ec-fab6f899aee2
  modified: 2026-12-01T14:23:52.704Z
---

Juan (2026-12-01): el problema de entrada a la web (comentario «probé un montón de veces con mi correo y la clave y me larga error» y clics repetidos en `/auth/confirm`) **ya está solucionado** en sesiones anteriores, pero no quedó anotado. El export de Métricas lo sigue mostrando (histórico) y Juan no puede quitarlo.

**Why:** Casi lo marco como bloqueo actual del embudo; era un dato viejo.
**How to apply:** al leer `metricas-panel-*.md`, ignorar ese comentario y los clics `auth/confirm` como señal de problema; no volver a avisarlo. Los clics `auth/confirm` tampoco cuentan como interés. Ver [[proyecto-oferta-diciembre-libro-membresia-3m]].
