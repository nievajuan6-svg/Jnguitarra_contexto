---
name: proyecto-mapa-v2-caso-de-exito
description: "MAPA_V2 (vista de celular, un solo lugar que abre todo) es un experimento de uso personal de Juan; USO.log mide si le sirve; solo para Claude"
metadata:
  node_type: memory
  type: project
  originSessionId: f3c3e4d6-93cc-435b-8294-c85df1e7591c
  modified: 2026-12-02T23:44:08.701Z
---

`MAPA_V2/` (2026-12-02): `ABRIR_MAPA.bat` regenera y abre `mapa_v2.html` (tabs Hoy · Tareas · Mi día · Apps, tarjetitas con «+» para agregar tareas propias (Juan sacó el panel de campaña: no le interesa, no volver a ponerlo), colores verde = clave → rojo = puede esperar; «Mi día» mide tiempo con Claude por sesiones y código por git). Es el **caso de éxito de uso personal** de Juan: él pidió medir si de verdad le sirve.

**Medición (solo para Claude, Juan no lo ve ni lo lee):** `MAPA_V2/USO.log`, una línea por apertura con el .bat (fecha, min con Claude hoy, %verde, %rojo, tareas pendientes). No cuenta aperturas directas del .html ni toques dentro de la página (un HTML local no puede escribir archivos).

**Qué hizo Juan en el mapa (para leer si pregunta «¿qué hice?»):** `MAPA_V2/HISTORIAL.log` (una línea por acción: hecha, restaurada, +1 venta, color, foco) y `MAPA_V2/estado.json` (tareas hechas, ventas, tema). Los escribe `servidor_mapa.py` (127.0.0.1:8770, lo prende ABRIR_MAPA.bat y se apaga solo al cerrar la pestaña). Un HTML suelto no puede escribir archivos; por eso el servidor. Las tareas siguen en `TABLERO.md`: marcar «hecha» en el mapa NO la saca de ahí. Los botones de apps prenden su .bat si el servidor está apagado.

**Medidor de la PC (2026-12-02, pedido de Juan):** `MAPA_V2/medidor_pc.py` arranca con Windows (acceso directo «MapaV2 medidor.lnk» en la carpeta Inicio, con pythonw), anota cada 5 s programa + título de ventana al frente en `MAPA_V2/uso_pc.jsonl` (ausente = 2 min sin tocar nada; ~16 MB, prioridad baja, sin GPU). Los títulos pueden ser sensibles: el archivo está en `.gitignore`, no mostrarlo ni subirlo. Frenar: `DETENER_MEDIDOR.bat`. «Día» muestra PC o Claude (usa PC cuando junta ≥30 min). La clasificación por área sale de palabras del título (`CLAVES` en el generador) y es aproximada; lo no clasificado es gris.

**Celular (2026-12-02):** Android Redmi Note 11 con ActivityWatch; Juan exporta a mano `MAPA_V2/aw-buckets-export.json` (en `.gitignore`, datos personales) y el botón «Celular» de Día lo lee. **Regla de Juan (02/12):** en «Día», PC y Celular van SIN colores ni categorías: solo tiempo por día y por programa/app; los colores son solo para las tarjetas (tareas). Solo la vista «Claude» conserva áreas coloreadas. Hay 10 días de historial (23/11–2/12): ~2 h/día, Instagram ~1 h/día.

**Why:** si no le es útil, se implementa otro sistema; Juan quiere decidir con datos, no con impresión.
**How to apply:** al empezar una sesión de ajustes del mapa (o si Juan dice que no lo usa / que lo usa mucho), leer `USO.log`: días abiertos por semana, si el %verde sube, y preguntarle en 1 línea si le sirve. Sin ese dato, no sumar funciones. Relacionado: [[feedback-hacer-solo-lo-pedido]], [[proyecto-foco-primera-venta]].
