# ADR-001: Todo en un solo repo, camino a una super app integrada

- **Fecha:** 2026-10-13
- **Estado:** Aceptada
- **Decide:** Juan

## Contexto
`plan_profesionalismo.md` dejaba abierta la decisión D1: monorepo o un repo por app cuando una pase a desarrollo real. Hoy `APPS` contiene las apps publicadas (QUINT, Machete Modal, bombo, diagramas de mástil, hojas de arreglos), herramientas de trabajo (revisor y lector de partituras, importador, panel de contenido) y el motor compartido (`_comun/`, `MOTOR_TEORIA/`).

## Opciones consideradas
1. **Un repo por app.** Historial y despliegue aislados; pero Juan no quiere muchas apps separadas y el motor compartido obligaría a sincronizar copias.
2. **Un solo repo (monorepo) con módulos.** Una sola copia del motor, cambios coordinados, y el camino natural hacia una app integrada.

## Decisión
Un solo repo. La visión de Juan es **una super app integrada con diversas funciones**, armada de a poco: primero para uso personal y, si resulta buena, se comparte (como hace con su web). Las apps actuales son módulos que se siguen publicando por separado mientras tanto con `publicar-en-web.mjs`; `_comun/` es el núcleo compartido.

## Consecuencias
- No se renombran las carpetas de las apps (QUINT no se puede renombrar, y los `app.json` las nombran). El orden se hace alrededor: documentos, datos, herramientas e ideas.
- Se declara el perfil de cada módulo (pública o interna) en su `ESTADO.md` para aplicar el checklist que corresponde.
- Lo que no se puede regenerar (correcciones del revisor, notas, bitácora) se versiona.
- La unificación en una super app es una decisión futura; no condiciona el orden de hoy.
