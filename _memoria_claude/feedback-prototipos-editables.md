---
name: feedback-prototipos-editables
description: Todo prototipo HTML de landing o pantalla lleva modo EDITAR para que Juan edite los textos y guarde en el mismo archivo
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7a2af4a3-60ec-43e1-b4dc-6d3f11bce727
  modified: 2026-11-09T15:31:39.308Z
---

Todo prototipo HTML nuevo (landings y otras pantallas) se arma con un botón **EDITAR** arriba a la derecha: Juan escribe sus textos y guarda en el mismo archivo; después me avisa y yo reviso. Su copia `<nombre>-juan.html` es la fuente de verdad y no se pisa.

**Why:** Juan lo probó con `landing-ruta-unificada` y dijo que le ahorra muchísimo tiempo y tokens frente a iterar por chat (2026-11-09).

**How to apply:** copiar el sistema de `TECNOLOGIA/JNGUITARRA_V2/docs/prototipos/landing-ruta-unificada.html` (bloques marcados «MODO EDITAR»). Reglas completas en `docs/prototipos/REGLA_PROTOTIPOS_EDITABLES.md`: sin emojis (íconos SVG propios), forma de la marca de `tokens.css`, textos como borrador, y al revisar su copia entregar ortografía + frases que prometen algo + contradicciones + qué falta decidir, sin corregir sus textos por mi cuenta. Probar con la skill `browser-automation` antes de dar algo por terminado. Relacionado: [[feedback-explicar-todo-a-juan]].
