---
name: revisar-pwa
description: Revisa si una app del repo APPS que sea o quiera ser PWA cumple estandares/checklist-profesional.md §5.6 (manifest, íconos, service worker, caché, actualización, modo sin conexión). Usar solo en apps que declaren ser PWA. No corrige.
---

# Revisar PWA

## Entradas
- Carpeta de la app (o la web si es ahí donde vive el manifest).

## Pasos
1. Leer `ESTADO.md`; si la app no es ni quiere ser PWA, «➖ no aplica» y terminar.
2. Manifest: campos obligatorios, `start_url`, `display`, íconos de todos los tamaños (incluido maskable).
3. Service worker: estrategia de caché por tipo de recurso, estrategia de **actualización de versión** (cómo se entera el usuario de una versión nueva), qué pasa sin conexión.
4. Comprobar lo que se pueda desde el código y con el servidor local sin conexión (`servidor-apps.mjs` ya sirve las apps sin internet). La instalación y el modo sin conexión en **Android e iOS reales** no se pueden verificar desde acá: «no verificable», con la lista de pasos para probarlo a mano.
5. Informe en `docs/revisiones/AAAA-MM-DD_<app>_pwa.md`.

## Reglas
- No modificar la app; evidencia en cada punto.
