---
name: feedback-edicion-en-crudos-export-solo-davinci
description: EXPORT es solo lo terminado (lo que Juan exporta de DaVinci); todo trabajo en marcha o desde cero va en CRUDOS junto a su .fcpxml
metadata:
  type: feedback
---

`EXPORT/` es solo lo TERMINADO (lo que Juan saca de DaVinci). Todo lo que está en marcha o se hace desde cero (subtítulos, paquetes, gráficos, planes) va en `EDITOR_IA/CRUDOS/<reel>/paquete_davinci/`. Claude no crea, copia ni borra nada en `EXPORT/` (30/11/2026).

**Why:** guardé los `.srt` nuevos de los reels 4–7 en `EXPORT/REELS/SUBTITULOS/` y Juan lo corrigió: «no juegues con esa carpeta». Además dejó dos `.srt` parecidos y se confundieron.

**How to apply:** archivos nuevos con nombre que no se confunda con los viejos (`<nombre>juan.srt`) y decirle cuál usar. Escrito en `EDITOR_IA/CLAUDE.md` (Reglas) y `video/CLAUDE.md`. Relacionado: [[feedback-hablarle-simple-a-juan]].
