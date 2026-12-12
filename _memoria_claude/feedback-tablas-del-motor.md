---
name: feedback-tablas-del-motor
description: No armar tablas a mano en el código de una herramienta; revisar si el motor ya tiene una y, si no, crearla en el motor y leerla de ahí
metadata:
  type: feedback
---

Regla de Juan (23/11/2026): «no se arma ninguna tabla a mano nueva; se revisa siempre si hay una tabla en el motor y si no hay se hace y se agrega al motor». Ejemplo que lo disparó: la tabla de estilos que armé dentro del sugeridor del lector (estilos, variantes, catálogo de Rossi) y las tablas del campo armónico escritas a mano.

**Why:** el motor (`MOTOR/`) es la fuente de verdad de la teoría y los datos; si cada herramienta guarda sus tablas, se duplican y se contradicen. Lo que entra a `data/` pide el revisión de Juan, así que lo nuevo va como borrador en `datos/importados/`.
**How to apply:** antes de escribir un diccionario o lista en una herramienta, buscar en `MOTOR/data/`, `MOTOR/datos/` y la biblioteca. Si no existe, crearlo en el motor con su fuente y generar el módulo de la herramienta desde ahí (patrón: `generar-estilos.mjs`, `generar-campos-armonicos.mjs`). Estructura de estilos: género madre → estilo → variante (Folklore argentino, Jazz, Brazil…). También: «si es seguro se pone, si es dudoso se sugiere/marca» ([[proyecto-lector-folcloreishon]]).
