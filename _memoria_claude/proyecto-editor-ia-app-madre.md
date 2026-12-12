---
name: proyecto-editor-ia-app-madre
description: EDITOR_IA es la app madre de Juan (todo lo que hace en la PC menos apps/juegos y la web); fichas = ciclo de producción Guion→…→Métricas→Guion; decisiones del 16/11/2026
metadata:
  type: project
---

EDITOR_IA es la **aplicación madre** de Juan: engloba todo su trabajo en la PC (guion, imágenes, videos, gráficos, remotion, calendario, métricas y ventas) **menos** las aplicaciones/juegos (`TECNOLOGIA/APPS`) y la web (`JNGUITARRA_V2`). Es su backend de trabajo personal.

Las fichas van en orden de **línea de tiempo de producción** y es un ciclo: Guion → Imágenes → Videos → Gráficos → Remotion → Calendario → Métricas → vuelve a Guion (Métricas alimenta el siguiente guion). Juan decidió dejarlo así, sin numerar ni conectar pantallas; el aprendizaje lo hace Claude con `/aprender` y lo anota en `.md`.

Decisiones del 16/11/2026: un solo calendario (se eliminó `TECNOLOGIA/CALENDARIO_LOCAL`; la comunidad se exporta desde la ficha Calendario y se importa en la web); Google Calendar solo lectura (Juan por iCal secreto; Luisina pendiente: su «URL pública» da 404); pestaña Métricas MVP minimalista (barras y líneas, sin gráficos complicados) y **después** mudar `METRICAS/` adentro de EDITOR_IA; falta enlazar Google Analytics por API.

**Why:** Juan se cansó de armar gráficos que no entiende; quiere ver rápido si lo que hace funciona y no tener dos lugares para lo mismo.
**How to apply:** ante un pedido nuevo de PC/contenido, pensarlo como una ficha o dato dentro de EDITOR_IA; no reordenar fichas ni sumar pantallas sin pedido (ver [[feedback-hacer-solo-lo-pedido]]); mantener simple. Detalle: `MARKETING/EDITOR_IA/CLAUDE.md` (sección «El ciclo de trabajo») y `metricas/CLAUDE.md`.
