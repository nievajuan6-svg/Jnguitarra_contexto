---
name: feedback-devolucion-de-transcripciones
description: "Cómo quiere Juan la devolución cada vez que se transcribe un video de clase: ideas para reels, YouTube, curso y fichas del motor, todo junto"
metadata:
  node_type: memory
  type: feedback
  originSessionId: edc97da8-af6e-468b-8494-6860398394ce
  modified: 2026-11-24T21:32:55.391Z
---

Cada vez que se transcriben clases nuevas, Juan quiere **la misma devolución** (pedido el 2026-11-24):
1. Qué se encontró, clasificado según el **motor** (fichas de `MOTOR/biblioteca/conceptos/`) y según **marketing** (problemas de `VOZ_DEL_ALUMNO`, patrón de los 5 reels medidos).
2. Ideas de **reels** para que él grabe desde cero, con su forma de decirlo **casi textual** (frase + minuto de origen). Tabla con puntaje de parecido a los 5 medidos (nunca prometer «viral»).
3. **YouTube largo** para intermedios (1 o 2 videos con guion) y **curso** para la plataforma, con la plantilla de 11 etapas de Armonía Aplicada (retención).
4. Borrador para las **fichas del motor** en `MOTOR/biblioteca/conceptos/_propuestas/` (con minuto y sin nombres; Juan aprueba).
5. Todo en **un solo documento de propuesta** + guiones importables al Editor IA (`guion/<carpeta>/generar_*.py` → JSON; patrón en `guion/curso-triadas/`).

**Why:** las clases de alumnos no se publican (le bajaron las vistas); solo sirven como fuente de ideas. Repetir temas entre piezas no es problema si cambia el enfoque.
**How to apply:** antes de escribir, verificar la teoría por cálculo contra `MOTOR/data/` y, si algo de lo dicho en clase parece chocar con el motor, **preguntarle a Juan antes de marcarlo como error** (el disminuido es un acorde menor con quinta disminuida: ver [[feedback-teoria-tercera-triada-disminuido]]). Títulos y CTA en tabla para aprobar. Ver [[proyecto-editor-ia-app-madre]] y [[feedback-tablas-del-motor]].

**Actualización 2026-11-24:** primero van TABLAS para que Juan elija (ideas de reels, YouTube, curso, fichas); si pide los guiones, se generan en `guion/<carpeta>/generar_*.py` y **yo los importo al Editor IA por él** abriendo `http://127.0.0.1:8765/guion/guion.html` en Chrome y usando el input `#archivo` (importar solo agrega; los suyos no se pisan). Los reels recién grabados en CRUDOS van aparte: transcribir → ficha → UNA tabla de edición (tramos, retomas, títulos y CTA a aprobar) y recién con su OK se arma el proyecto.
