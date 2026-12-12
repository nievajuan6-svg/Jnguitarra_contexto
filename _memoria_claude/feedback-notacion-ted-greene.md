---
name: feedback-notacion-ted-greene
description: Cómo se leen las marcas de los diagramas de Ted Greene (X, círculo sin pintar); corrección de Juan 28/11/2026
metadata:
  type: feedback
---

En los diagramas de Ted Greene: **punto lleno** = nota del acorde; **X** = nota **posible** (no cuerda muteada); **círculo sin pintar** = nota de **melodía** posible, a veces no coincide con el acorde exacto.

**Why:** Juan me corrigió el 28/11/2026 después de que yo había tratado las X como cuerdas muteadas. Hojas de arreglos está basada en ese libro y admite estas marcas (`x`, `circulo`).
**How to apply:** al verificar un acorde con el motor, mirar solo los puntos llenos; guardar las X (`posibles`) y los círculos (`melodia`) sin exigir que cierren. Todo gráfico del libro (X, círculos, números de traste, líneas, textos) tiene que quedar anotado en el diagrama digital. Ver [[proyecto-okazaki-motor]] (misma herramienta `diagramas-de-libros`) y `MOTOR/datos/importados/ted-greene/LEEME.md`.
