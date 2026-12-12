---
name: feedback-probar-de-punta-a-punta
description: "Antes de entregarle algo a Juan en EDITOR_IA, correr todas las baterías y probar los flujos que él usa (play/pausa, Stop, modo Acordes), no solo lo nuevo"
metadata:
  node_type: memory
  type: feedback
  originSessionId: acb10c5c-3e22-4113-9994-ab5ce38b0375
  modified: 2026-11-06T22:52:37.412Z
---

Antes de decirle a Juan que algo está listo en `MARKETING/EDITOR_IA`, revisar de punta a punta: batería del editor de video (`edicion.html?prueba=todo`), exportación real (`?prueba=acordes`), Mástil (`mastil.html?prueba=todo&limpio=1`), editor de imágenes (`editor.html?prueba=todo`) y capturas de cada área buscando errores de consola. Probar sobre todo los caminos que él usa a diario: play/pausa con la barra, Stop, modo Acordes (el video que se ve ahí es el del Mástil, en un iframe), gráficos solo dentro de su tiempo.

**Why:** el 2026-11-06 dijo «se vienen rompiendo cosas» y pidió revisar todo antes de entregar: la pausa y el Stop no paraban el video del Mástil y el gráfico se veía fuera de su tiempo, cosas que las pruebas de lo nuevo no cubrían.

**How to apply:** cada arreglo lleva su prueba en `edicion/js/pruebas2.js`; si algo depende de lo que pasa en el iframe del Mástil, la prueba lo mide ahí (mensajes o píxeles), no solo en el editor. No inventar comportamientos de otras apps (Krita, DaVinci) de memoria: buscarlos. Relacionado: [[feedback-explicar-todo-a-juan]].
