---
name: feedback-sin-png-hasta-exportar
description: Editor IA — componentes y subtítulos son JSON editable; ningún PNG hasta que Juan toca Exportar; subtítulos solo en ST1
metadata:
  node_type: memory
  type: feedback
  originSessionId: 996f2da9-9f80-47b8-9b7e-c29a700476be
  modified: 2026-11-08T18:13:18.487Z
---

En el Editor IA, **nunca generar ni guardar PNG de componentes o subtítulos mientras Juan edita**: todo es JSON dentro del clip y el editor lo dibuja en memoria; los PNG salen **solo cuando Juan toca Exportar**. Los subtítulos van **solo en el canal ST1** (texto plano editable), nunca como imágenes.

**Why:** el 2026-11-08 Claude generó miles de PNG de subtítulos (canal V5) y de componentes sin que Juan los pidiera; no podía editar los textos y ocupaban espacio. Pidió borrarlos y que el flujo sea todo JSON hasta exportar para DaVinci.

**How to apply:** al armar un proyecto (`generar_proyecto.py`) no usar `subtitulos_animados` ni dibujar PNG (nada de `captura&guardar=1`); ver `docs/FLUJO_VIDEO_NUEVO.md`. Una sola botonera/botón por función (no repetir controles en varios lugares). No agregar cosas que Juan no pidió; ofrecer y preguntar. Las capturas con `&area=` guardan las preferencias del editor (`edicion/_datos/entorno.json`): no usarlas con el servidor real. Ver [[flujo-editor-ia-proyecto]] y [[feedback-probar-de-punta-a-punta]].
