---
name: qa
description: Genera la sección QA de un PR (pasos por área + esperado) a partir del diff de la rama actual, al estilo del PR #3. Usar cuando el cambio toca un flujo de usuario (login, compra, progreso, panel de admin) y hace falta describir cómo probarlo a mano.
---

# /qa

Genera la sección "QA" del template de PR (`.github/pull_request_template.md`) para el
cambio de la rama actual.

## Cuándo usarla

Solo cuando el cambio toca un **flujo de usuario real** — algo que alguien clickea o
navega. Un refactor interno, un cambio de config o un ajuste de documentación no
necesita esta sección (el template ya dice que se borra en esos casos).

## Pasos

1. Mirá el diff de la rama actual (`git diff main...HEAD`) para identificar qué
   pantallas, roles y acciones toca el cambio.
2. Para cada área tocada, escribí: **rol de cuenta necesario** (sin sesión / gratis /
   ruta / suscriptor / admin), **pasos concretos** (numerados, qué clickear, qué
   escribir), y **qué se espera que pase**.
3. Si el cambio toca una regla de acceso o seguridad, agregá el caso negativo también
   (qué tendría que SEGUIR sin funcionar).
4. Si el cambio es visual/estético sin lógica nueva, alcanza con "cargar la pantalla X
   con el rol Y y confirmar que se ve/anima como se pidió" — no hace falta inventar
   pasos de interacción que no existen.
5. Cerrá con un criterio general de aceptación en una línea.

## Estilo

Corto y accionable — cada paso tiene que poder ejecutarse sin releer el código. Mirá
`docs/onboarding.md` §4 ("Probar que la protección funciona") como referencia de tono:
numerado, un paso = una acción = un resultado esperado.
