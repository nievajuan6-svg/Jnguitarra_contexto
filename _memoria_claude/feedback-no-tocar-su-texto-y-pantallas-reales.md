---
name: feedback-no-tocar-su-texto-y-pantallas-reales
description: Subtítulos: el texto de Juan no se modifica ni se corta, solo se ajustan los tiempos con Whisper; si dice que algo está bien dicho, es la transcripción la que falló; usar capturas reales en vez de dibujos (19/11/2026)
metadata:
  type: feedback
---

1. **No modificar ni cortar lo que dijo Juan** en los subtítulos: se retiman contra el audio (Whisper sobre la línea de tiempo unida) y solo se corrigen faltas de ortografía o palabras que sí se oyen (con su OK).
2. **Si Juan dice que algo está bien dicho, creerle:** «tocar acá abajo *y* que quieren» y «Entender la guitarra arreglando canciones» estaban en su audio; los errores eran del `.srt` que armé yo (tiempos corridos hasta 1,7 s). No marcar como sospechoso lo que no entiendo del contexto.
3. **Animaciones de producto: pantallas reales** (capturas de las apps y de la comunidad) y no dibujos abstractos. Si hay una app con su formato propio (ej. `#d=j…` en Diagramas de mástil), cargar el dato real.

**Why:** correcciones de Juan el 19/11 («los dibujos son demasiado abstractos, ¿por qué no copiás…?», «no modifiques lo que está en el subtítulo, no cortes nada»).
**How to apply:** `MARKETING/REMOTION_STUDIO/herramientas/transcribir_linea.py` + `retimar_subtitulos.py`. Ver [[feedback-subtitulos-remotion]] y [[proyecto-video-libro]].
