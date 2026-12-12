---
tipo: plan
area: motor
estado: borrador
actualizado: 2026-11-20
---
# Plan: biblioteca de acordes y progresiones dentro del motor (libro de Ted Greene + tríadas del libro de Juan)

**Pedido de Juan (20/11/2026):** pasar a código, dentro del motor, (1) todas las tríadas como están en su libro, y (2) todos los acordes y progresiones del libro **Modern Chord Progressions** de Ted Greene. Que el detector de acordes (ver `TECNOLOGIA/APPS/detectordededos/PLAN.md`) y los gráficos del Mástil se apoyen en eso. Es una etapa **grande**: acá queda todo armado y escrito; no está construido.

## Qué se sabe (confirmado)
- El libro está en `TRABAJO/LIBROS/LIB_MODERN-CHORD-PROGRESSIONS-AND-CLASSICAL.pdf`: 106 páginas, 36 MB, **escaneado (imágenes, sin texto)**. En `MOTOR/datos/importados/libros-md/INVENTARIO.md` figura «pendiente de OCR».
- Según Juan: **no tiene pentagrama, todo son diagramas de acordes** (tipo hoja de arreglos), y la app Hojas de arreglos está basada en este libro. El autor comparte el libro gratis y Juan quiere **citarlo**.
- El motor **no tiene digitaciones**: `MOTOR/data/chord-shapes.json` solo identifica la calidad de un acorde por la distancia entre sus notas (no dice en qué cuerda ni traste). `MOTOR/docs/contrato/loquenececitanlasherramientas.md` (fila 8) lo confirma: formas CAGED, «No». Esta biblioteca llena ese hueco.
- No se abrió el PDF (regla de PDFs grandes). **A comprobar:** cómo se ven las páginas; Juan autorizó mirar unas pocas cuando llegue el momento.

## Qué se va a guardar (formato propuesto, a ajustar viendo las páginas)
Todo como JSON, con la **fuente en cada entrada** (autor, libro, página). **Regla del motor: `data/` es impoluto.** Por eso todo nace como **borrador en `MOTOR/datos/importados/acordes-greene/`** y pasa a `MOTOR/data/` solo cuando Juan lo aprueba con el doble chequeo del motor.
1. **`formas-acordes.json`** — una entrada por diagrama:
   `{ id, cuerdas: [traste|null ×6, de la 6.ª a la 1.ª], dedos?, raiz: {cuerda, traste}, calidad, notas: [...], fuente: {autor, libro, pagina} }`.
   Las notas y la calidad **no se copian de memoria: se calculan** de cuerda + traste (afinación estándar) y se comparan con `chord-formulas.json` / `chord-shapes.json`.
2. **`triadas-juan.json`** — las tríadas del libro de Juan (Entender la guitarra…), mismo formato. Fuente: su libro.
3. **`progresiones-greene.json`** — cada progresión o cadencia: `{ id, nombre, tonalidad base, acordes: [{grado, calidad, forma: id-de-forma}], fuente }`. Los grados y las calidades se verifican con `progression-grammar.json`.
4. **Formato común «lista de acordes de una canción»** (propuesta): `{ tonalidad, compases: [{acorde, forma?}] , fuente? }`. Lo leerían Hojas de arreglos, el Mástil (arma los pasos solo) y el detector (escribe sus sugerencias).

## Etapas
| # | Etapa | Quién | Notas |
|---|---|---|---|
| 0 | Mirar 2–3 páginas y decidir cómo leerlas | Claude con OK de Juan | Define si alcanza con leer cada página como imagen o hace falta una herramienta de visión para los puntos del diagrama |
| 1 | Pasar las páginas a imágenes (no a git); revisar si `herramientas/pdf-a-markdown/` (OCR local) o `importador-ocr/` sirven para el texto del libro | Claude | Carpeta aparte; solo lectura |
| 2 | Leer cada diagrama → JSON (por lotes de páginas) | Claude | Un OCR de texto no lee los puntos de un diagrama: se lee la imagen y se anota cuerda y traste |
| 3 | **Verificación automática** con el motor | script | Por cada forma: calcula las notas y busca la calidad; marca **ok** o **revisar**. Lo que no cierra no entra como «confirmado» |
| 4 | Revisión de Juan por lotes (solo los «revisar») y **paso a `data/`** | Juan | En una tabla corta, no página por página. Lo aprobado se promueve de `datos/importados/` a `data/` con su fuente anotada |
| 5 | Progresiones y cadencias | Claude + script | Se arman sobre las formas ya verificadas |
| 6 | Integración | Claude | Mástil (escribir «Am Dm G C» y que arme los pasos), Hojas de arreglos, detector de acordes |

## Reglas
- **Cita al autor** en cada entrada y en cualquier pantalla o publicación que use el contenido. Juan dice que el autor lo comparte libremente; **antes de publicar en la web, anotar la fuente y revisar el aviso de uso que figure en el sitio del autor** (a comprobar).
- Lo que se calcula sale del motor, nunca de memoria. Si una forma no verifica, se marca y no se corrige «a ojo».
- Un archivo, un lugar: borradores en `MOTOR/datos/importados/acordes-greene/`, aprobados en `MOTOR/data/`; las imágenes de páginas, fuera de git. Regla de Juan (15/11/2026): toda fuente termina en `.md`, `.json` o `.py`; el PDF original no se borra.
- Hacer exactamente lo pedido: la biblioteca guarda lo que está en el libro; no se agregan acordes inventados.

## Relación con lo que ya existe
- Mástil: ya reconoce el acorde que forman los botones usando `chord-shapes.json` (hecho el 20/11/2026). Cuando esta biblioteca exista, además podrá **proponer la digitación** de un acorde escrito por nombre.
- Detector de dedos: usa esta biblioteca para **comprobar** que lo que sugiere es una forma que existe y para ordenar los candidatos.
