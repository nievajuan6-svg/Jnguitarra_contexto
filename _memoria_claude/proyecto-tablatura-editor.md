---
name: proyecto-tablatura-editor
description: TABLATURA, el editor de tablatura propio de Juan (TECNOLOGIA/APPS/TABLATURA): estética de sus apps, todo en español, exporta PNG transparente negro/blanco; faltan cifrado, ritmo arriba y ancho de compases
metadata:
  type: project
---

Juan (18/11/2026) pidió un editor de tablatura propio. Está en `TECNOLOGIA/APPS/TABLATURA/` (se abre con `INICIAR_TABLATURA.bat`, puerto 5273). Se partió de un editor de código abierto MIT; Juan pidió **eliminar toda referencia al nombre original** y llamarlo **TABLATURA** (solo queda el archivo `LICENSE`, que la licencia exige conservar).

**Why:** quiere usarlo para todo tipo de contenido (clases, flyers, carruseles, videos) y a corto plazo integrar todas sus apps con Remotion. Por ahora NO en EDITOR_IA. Estética tipo Diagramas de mástil / Hojas de arreglos y aspecto profesional tipo Sibelius; **cuerdas nunca punteadas**; **todo en español**.

**How to apply:** leer `APPS/TABLATURA/CLAUDE.md` (referencias: `TRABAJO/MATERIAL/ejercicios/Ejercicio Escalas nro 1.png` y `PRODUCTO/minitips/Bm7 - B7 - Em7/*.svg`). Pendiente pedido por Juan: cifrado arriba, ritmo arriba con barras, ancho de compases ajustable para flyers/carruseles/videos, cuadrícula con imán, marcas de ensayo, Remotion. No instalar ni descargar sin su OK. Relacionado: [[proyecto-editor-ia-app-madre]].

**Estado 18/11 (tarde):** menú completo arriba, Ctrl+K cifrado por nota, Ctrl+N/F2 escritura/selección, panel derecho solo de exportar, una sola guitarra, números grandes como los minitips, barra de cierre simple por defecto, exportación de ancho fijo. Pendiente: primer uso real de Juan, **lista de atajos de Sibelius** (Juan tiene Sibelius instalado: pedir captura de Archivo > Preferencias > Teclado) y el script para Remotion ("al final"). Detalle en `APPS/TABLATURA/ESTADO.md`.
