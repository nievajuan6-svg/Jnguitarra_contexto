---
name: feedback-sin-zoom-suave-automatico
description: Reels del Editor IA sin zoom suave automático; Juan hace el zoom a mano en DaVinci
metadata:
  type: feedback
---

No poner `zoom_suave` en los planes de reels (ni dejar zoom en los clips): a Juan no le gusta el efecto de zoom automático, prefiere hacerlo manual en DaVinci (20/11/2026).

**Why:** el zoom suave de `generar_proyecto.py` parte el video en «pasos» con keyframes zx/zy; dijo «no me gusta nada como queda».
**How to apply:** en planes nuevos usar `zoom_suave: 0` (o no ponerlo; el generador ya lo toma como 0). No copiar el 6 de `vivo-2-editor.json`. Título de reels: estilo clásico por defecto, ver [[feedback-estetica-sobria-berklee]].
