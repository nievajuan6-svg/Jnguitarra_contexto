---
name: proyecto-okazaki-motor
description: "Libro de Okazaki (Fundamentals of Guitar) digitalizado al motor: dónde está, qué se hizo, qué decide Juan (28/11/2026)"
metadata:
  node_type: memory
  type: project
  originSessionId: f24c4be2-1d6d-4fc7-a76b-95e86897bb54
  modified: 2026-11-28T15:43:42.965Z
---

Libro escaneado de 167 págs. (`TRABAJO/LIBROS/nuevos/toaz.info-fundamentals-of-guitar-miles-okazaki.pdf`) categorizado por su índice (libro = PDF − 6) y pasado a datos en `MOTOR/datos/importados/okazaki/` (borrador, ver su `LEEME.md`). Se ve en `MOTOR/visor-arboles.html` → Modo → Libro Okazaki.

**Why:** Juan quiere que el motor y las apps (DIAGRAMAS_MASTIL, HOJAS_ARREGLOS, QUINT, TABLATURA, BUBBLETUNER) se alimenten con todo el libro; «alimentar el motor» = agregar tablas con fuente y página, no copiar puntos.
**How to apply:** los diagramas se calculan desde definiciones cortas (escala = grados, conjunto = forma `'4-7'`, anillo = inicio+intervalo+nodos) con la convención del motor; se verifican contra el escaneo (la pág. 44 coincide 100 %). Parte II (ritmo y púa, págs. 115-161) va a un formato nuevo para TABLATURA, que aún no tiene dirección de púa. Pendientes de Juan: qué pasa a `data/`, regla o tabla para las regiones, digitaciones por cuerda de díadas/tríadas/tétradas. Detalle en `MOTOR/docs/bitacora.md` (2026-11-28). Errores del libro no se copian (págs. 15 y 23). Ver [[proyecto-biblioteca-motor-fuentes]] y [[feedback-un-solo-motor]].

**Actualización 28/11 (tarde):** herramienta `MOTOR/herramientas/diagramas-de-libros/` (extrae diagramas de mástil + títulos + texto OCR de PDF escaneados, para varios libros); 1.437 diagramas de Okazaki verificados por cálculo; se dibujan con `Mastil.dibujar` (Juan: «usá el motor de diagramas de mástil, no crees algo desde cero»; no importa que se vean iguales al libro). El visor tiene cuaderno donde Juan escribe (`notas-de-juan.json`, se lee al empezar). Pendiente: grafos/mandalas, 18 diagramas a revisar, qué pasa a `data/`.
