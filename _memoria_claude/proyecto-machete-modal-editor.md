---
name: proyecto-machete-modal-editor
description: Machete Modal rehecho el 22/11/2026 como visor y editor de cifrado con 3 modos; decisiones de Juan y qué falta
metadata:
  type: project
---

Machete Modal (`TECNOLOGIA/APPS/MACHETE_MODAL`) se rehízo el 22/11/2026 con tres modos: Canciones (abre con AUTUMN LEAVES o el último tema), Progresiones (96 progresiones de más a menos usadas + «analizar») y Editor de cifrado (compases anclados, todo escrito sobre el SVG, N alterna escribir/seleccionar, guardar/abrir .json). Panel izquierdo solo de íconos con cartelito; acordes dentro del compás, grados arriba de la línea, anotaciones arriba; rótulo en caja arriba a la izquierda; texto libre.

**Why:** Juan quería un visor que sirva también para armar cifrados propios (él y otros alumnos), simple y bonito, sin tocar la versión publicada hasta que lo apruebe.

**How to apply:** trabajar sobre el original (no prototipos); no publicar sin su OK (3 conflictos de comentario esperados al publicar: tomar la versión de APPS); el publicador solo lleva `.js` a `public/herramientas`, por eso los datos van en `progresiones-datos.js`; no optimizar para celular todavía; Ctrl+N no se puede usar (lo reserva el navegador). Detalle: [[feedback-simple-y-fiel-a-referencias]], [[feedback-no-reemplazar-bloques-por-indice]].

**Dónde quedamos (22/11/2026):** Juan rechazó la tecla N (modos escribir/seleccionar). Propuesta pendiente de su OK: sin modos; clic elige, Shift/Ctrl+clic varios, doble clic o tipear escribe, Insert agrega compás, Supr elimina, Ctrl+C/V, clic derecho = menú del compás. Ya hechos: arpegios como mástiles únicos por acorde, «Agregar/Eliminar compás» sin «lugares». Detalle en `TECNOLOGIA/APPS/MACHETE_MODAL/ESTADO.md`. Cuando Juan diga «seguimos con Machete Modal», leer ese ESTADO.
