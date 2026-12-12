---
name: revisar-accesibilidad
description: Revisa la accesibilidad (WCAG 2.2 AA) de una app pública del repo APPS según estandares/checklist-profesional.md §5.4. Usar antes de Beta o Producción. No aplica a herramientas internas. Genera un informe con evidencia; no corrige.
---

# Revisar accesibilidad

## Entradas
- Carpeta de la app (su HTML/TS y estilos) y, si se puede levantar, su dirección local.

## Pasos
1. Leer `ESTADO.md`. Si el perfil es **interna**, informar «➖ no aplica» y terminar.
2. Revisar en el código: HTML semántico y jerarquía de títulos; etiquetas de formularios y mensajes de error; texto alternativo de imágenes informativas; `aria-*` correctos (los de `ayuda-guiada` incluidos); orden de tabulación y foco visible; atajos de teclado que no choquen.
3. Contraste: calcular las relaciones de contraste de los pares de colores definidos en `_comun/base-web/tokens.css` y en el CSS de la app (texto chico ≥ 4,5:1, texto grande ≥ 3:1); registrar los cálculos.
4. Si hay navegador disponible (skill `browser-automation`), recorrer con teclado y registrar lo que no se pueda operar. Lo que requiera lector de pantalla real: «no verificable», indicando qué probar a mano.
5. Informe en `docs/revisiones/AAAA-MM-DD_<app>_accesibilidad.md`.

## Reglas
- No modificar la app. Evidencia (archivo y línea, valores de contraste) en cada hallazgo.
- No afirmar cumplimiento de lo que no se probó.
