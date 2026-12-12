---
name: feedback-un-solo-motor
description: Juan exige UN solo motor (el motor madre en MOTOR/); nunca submotores ni reglas musicales dentro de una herramienta o app; lo que falta se agrega al motor y las apps se actualizan desde ahí
metadata:
  type: feedback
---

Hay **UN MOTOR SOLO** (`MOTOR/data` + `motor-teoria-musical.md` + `TECNOLOGIA/APPS/_comun/motor/teoria.js`). Las herramientas (lector de partituras, Machete, web, juegos) no tienen «su propio motor»: leen del motor madre, y lo que falta se agrega ahí (borrador a revisar + bitácora + `CAMBIOS_PARA_LA_WEB.md`). Las apps se actualizan en base a lo que se agrega.

**Why:** el 2026-11-23 resolví `B7(11)` / `Bm7b5(11)` / `mb5` con una regla escrita en el lector (de memoria, sin revisar el motor) y le dije que «Machete tiene su propio motor». Juan se enojó: no quiere «motores hijos» y exigió una norma escrita para todas las subcarpetas y sesiones.

**How to apply:** antes de tocar teoría leer `MOTOR/NORMA_DEL_MOTOR.md` (procedimiento §2: buscar en el motor → usarlo → si falta agregarlo ahí → probar contra el corpus → avisar a las apps). Nunca decir «X tiene su propio motor». Al cerrar, pasar la revisión §4 (la pide el skill `cerrar`). Ver [[feedback-tablas-del-motor]].

**Flujo (23/11/2026):** libros → filas con fuente en las tablas del motor (`MOTOR/datos/importados/notacion-cifrados.json`) → `node MOTOR/herramientas/generar-teoria/generar-teoria.mjs` escribe el bloque GENERADO de `teoria.js` → pruebas de guardia → apps. Nunca editar ese bloque a mano. Al editar archivos con scripts: calcular el texto nuevo ANTES de abrir el archivo para escribir (un fallo a mitad vació un CLAUDE.md).
