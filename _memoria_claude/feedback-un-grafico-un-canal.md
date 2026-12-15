---
name: feedback-un-grafico-un-canal
description: En el editor de Videos cada gráfico va en su propio canal (cifrados juntos, diagramas de acordes juntos y editables, no Remotion); simple, con el mouse, dos vistas (HORIZONTAL/REEL); animaciones en DaVinci (12/12/2026)
metadata:
  type: feedback
---

Cada diagrama, gráfico o imagen va en **su propio canal** del editor de Videos (EDITOR_IA/edicion); los títulos pueden compartir canal. Todo proyecto que arme Claude se pasa por `video/herramientas/un_grafico_por_canal.py`.

**Acordes (12/12/2026):** siempre como DIAGRAMAS editables (modo Diagramas), nunca PNG de Remotion, cada vez que Juan habla de acordes, también en todos los videos de YouTube; debajo del cifrado si está en pantalla; todos juntos en el canal «Diagramas» (`video/herramientas/diagramas_de_acordes.py`).
**Pantalla (12/12/2026):** nada puede tapar la cara ni la guitarra ni solaparse: mirar siempre el visor (capturas en varios momentos) antes de entregar; zonas en `edicion/CLAUDE.md` y `video/herramientas/ordenar_pantalla.py`.
**Gráficos de teoría = del motor, no de memoria (12/12/2026):** la estructura de la chacarera la hice de memoria y Juan lo notó; los cuadros de formas folclóricas salen de `MOTOR/datos/importados/formas-folcloricas-cajita.json › cuadros` (Cajita de Música, págs. 18-22) y se muestran con el componente `forma` (vista «mapa» de colores de la marca, elegida por Juan).
**Flujo de edición (12/12/2026):** Juan dice qué cambiar → yo edito el archivo → él aprieta F5. En Imágenes el proyecto se guarda solo en `editor/proyectos/<nombre>.json` y `_actual.txt` apunta al que se abre; no pedirle que guarde, abra ni diga qué archivo es.

**Why:** en un mismo canal mover o pegar sobrescribe, y Juan no podía solapar ni acomodar los gráficos como quiere. Pidió además un editor simple: dos vistas (HORIZONTAL / REEL), todo con el mouse (doble clic, esquinas, rueda, Imán), sin números ni parámetros; las animaciones se hacen en DaVinci, el editor es solo para lo que DaVinci no hace (títulos y gráficos propios).
**How to apply:** si Juan ya cambió el proyecto, partir de su versión actual, hacer copia de respaldo y avisarle que cierre y reabra el editor (el autoguardado pisa el archivo). Detalle y código en `MARKETING/EDITOR_IA/edicion/CLAUDE.md` § «Reglas de Juan para el editor de Videos». Relacionado: [[feedback-simple-y-fiel-a-referencias]], [[flujo-editor-ia-proyecto]].
