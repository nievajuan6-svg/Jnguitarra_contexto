# ADR-003: MOTOR_TEORIA es el sistema de teoría de todos los juegos y apps (empezando por triadfall)

- **Fecha:** 2026-10-14
- **Estado:** Aceptada
- **Decide:** Juan

## Contexto
`Juegos/triadfall` es un juego de 3 en línea donde el enlace entre células son las tríadas. Habrá niveles por tonalidad, con sostenidos, bemoles y distintas escalas y calidades. Si cada juego o app define esa teoría por su cuenta, aparecen varias fuentes de verdad que se desfasan. La ficha de `MOTOR_TEORIA` decía «no lo importa ningún módulo»; Juan la anuló: el motor existe justamente para que lo usen todos sus proyectos.

## Decisión
1. **`MOTOR_TEORIA/` es el sistema de teoría musical** para los juegos, apps y proyectos de Juan, y la fuente de verdad de lo que ahí se defina. Los proyectos pueden usarlo directamente (leer `data/*.json` o reimplementar su lógica); no definen teoría propia aparte.
2. **El motor es impoluto.** No se modifica así nomás: nada entra sin estar revisado (fuente anotada, casos de control de §14, doble revisión humana). Lo que no pasó el control queda como borrador.
3. Para triadfall: los datos viven en `MOTOR_TEORIA/data/triadas-juego.json`, que nombra lo de `motor-teoria-musical.md` §6 y §14 y las fórmulas de `chord-formulas.json` sin duplicarlas. El juego los lee con `fetch` mediante un adaptador mínimo (`triadas.js`) sin teoría propia.
4. Los niveles futuros (tonalidades, alteraciones, escalas, calidades) se agregan en ese JSON **después de revisarlos**, no en el código del juego.
5. Si hay discrepancia con el motor, se avisa a Juan; no se arregla en silencio.

## Consecuencias
- Reemplaza la regla «ningún módulo importa MOTOR_TEORIA» de su `CLAUDE.md` y de `docs/planes/plan_motor.md` §3.
- `data/triadas-juego.json` es nuevo contenido del motor: **hay que revisarlo** antes de darlo por definitivo (hoy sale de §6 y del campo armónico de Do mayor).
- El juego pide servidor local (por el `fetch`), igual que las demás apps.
- Cambiar las reglas de un nivel no requiere tocar código del juego, pero sí pasar por el control del motor.
