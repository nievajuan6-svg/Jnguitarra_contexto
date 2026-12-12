---

> **UN SOLO MOTOR:** esta herramienta no tiene motor propio. Lo musical se lee del motor madre; lo que falte se agrega ahí. Norma: `../../NORMA_DEL_MOTOR.md` (leerla antes de tocar teoría).
tipo: ficha-de-herramienta
area: motor
estado: vigente
actualizado: 2026-11-08
---
# pdf-a-markdown — PDF → Markdown (un archivo por PDF)

## Qué hace
Pasa los PDF de `MOTOR/datos/` (libros, material de clases, cancioneros de texto) a **Markdown**, **uno por PDF**, con una marca `<!-- p.N -->` al empezar cada página para poder **citar libro y página**.
- **PDF con texto** → `convertir_pdf.py` (PyMuPDF; arregla cortes de palabra, saca ruido de partituras, marca títulos por numeración).
- **PDF escaneado (sin texto)** → `convertir_ocr.py` (OCR local **RapidOCR**, ~3 s por página; las filas de acordes quedan entre comillas invertidas). Se corre con el Python del motor: `MOTOR\.venv\Scripts\python.exe -I convertir_ocr.py <pdf>`; guarda el avance cada 10 páginas y **retoma** si se corta.
- **Inventario** → `INVENTARIO.md` en `datos/importados/libros-md/`: cada PDF con su clase (texto / mixto / imagen) y su estado (convertido / pendiente de OCR / revisar).

## Qué lee y qué escribe
Lee los PDF (solo lectura). Escribe **borradores** en `MOTOR/datos/importados/libros-md/` (no en `data/` ni en `biblioteca/`). Esa carpeta está **fuera de git**: los libros son de terceros.

## Límites (decirlos siempre)
- Los **ejemplos en pentagrama, diagramas y figuras son imágenes**: no pasan al texto. Lo que sí pasa son los cifrados de acordes escritos como texto.
- Los libros escaneados por terceros traen errores de reconocimiento (`l(j`, `]5`): es un borrador, no una edición.
- Los libros son material con derechos de autor: sirven para **estudiar y verificar** (cita con página), no para copiar largos pasajes a contenido público.

## Reglas
- Sin modificar los PDF originales. No sobrescribir un `.md` que Juan ya revisó (estado `revisado`).
- Si un libro choca con el CANON (`../../canon/`), se marca para que Juan decida. La teoría que se calcula sale de `data/`.

Siguiente ficha: `../../CLAUDE.md`.
