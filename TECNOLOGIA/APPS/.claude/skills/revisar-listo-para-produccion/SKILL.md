---
name: revisar-listo-para-produccion
description: Puerta final de una app del repo APPS: revisa la operación (estandares/checklist-profesional.md §5.7) y resume las demás revisiones para decidir si pasa a Producción. Usar cuando una app en Beta quiere publicarse o compartirse. No corrige.
---

# Revisar si está lista para producción

## Entradas
- Carpeta de la app.

## Pasos
1. Leer `ESTADO.md` y los informes previos en `docs/revisiones/` de esa app (seguridad, accesibilidad, rendimiento, datos, PWA). Si falta alguno que corresponde al perfil, **proponer correrlo** antes de seguir.
2. Operación (§5.7): ¿hay plan de reversión probado (`publicar-en-web.mjs --revertir`, marca de Git)? ¿entornos separados? ¿seguimiento de errores? ¿`PUBLICAR_EN_WEB.md` y las instrucciones de «qué hago si se cae» están al día? ¿inventario de servicios con costos y renovaciones?
3. Correr lo que se pueda: `node publicar-en-web.mjs <APP>` (**solo vista previa**, nunca `--aplicar`) para ver diferencias con la web; los tests de la app.
4. Resumir: hallazgos críticos y altos abiertos de los informes previos, y si la puerta de `estandares/definicion-de-terminado.md` se supera.
5. Informe en `docs/revisiones/AAAA-MM-DD_<app>_produccion.md`.

## Reglas
- Nunca ejecutar `--aplicar` ni publicar nada: eso lo decide Juan.
- No afirmar lo que no se comprobó; «no verificable» con lo que haría falta.
