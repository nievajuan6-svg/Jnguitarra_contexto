# Reglas para cuando se trabaja en el motor de teoría

Escritas el 30/09/2026 (pedido de Juan). Aplican cada vez que se toque el motor de teoría
(`MOTOR/`, fuera de este repo) o cualquier cosa que lo alimente: `teoria.js`, la
tabla `temas` o las herramientas que los usan. Contexto: `docs/plan_machetemodal.md`,
`docs/plan_skillteoria.md`.

*(2026-11-23: la norma completa vive en `MOTOR/NORMA_DEL_MOTOR.md`.)*

1. **Una sola teoría.** Ninguna herramienta define escalas, acordes ni transposición por su
   cuenta: lo comparten desde `public/herramientas/comun/teoria.js` (módulo puro, sin DOM).
   `diagramas-mastil` aún tiene su catálogo propio; migrarlo es un paso aparte, con su
   golden set.
2. **`teoria.js` se genera, no se edita a mano** (desde 2026-11-23, de verdad): la tabla de acordes, grafías, equivalencias y tensiones está en `MOTOR/datos/importados/notacion-cifrados.json` y el bloque `GENERADO` de `teoria.js` lo escribe `node MOTOR/herramientas/generar-teoria/generar-teoria.mjs`. Cambiar la teoría = agregar la fila (con su fuente), correr el generador y las pruebas (`notacion.test.ts` falla si no coinciden).
3. **El cifrado real es la fuente de verdad.** Los grados, escalas y tensiones se derivan.
   Nunca se reconstruye un acorde desde el grado (así se rompía `D9` → `D7`).
4. **El formato de los temas lo define el motor.** Al cambiarlo se sube `formato_version`
   en la tabla `temas`; la app lee la versión y no adivina. Nunca cambiar el formato sin
   subirla.
5. **Sin dato, `REVISION`.** Un acorde o un tema que el motor no reconoce se marca
   `estado = 'revision'` y se informa; jamás se guarda ni se imprime como si estuviera bien.
6. **Enharmónicos:** nunca dobles alteraciones. `Bbbm7` se escribe `Am7`, y el archivo lo
   avisa con una nota.
7. **Todo cambio del motor corre el golden set** de las herramientas afectadas (acordes del
   corpus, tokens de grado, transposición a las 5 bemoles más usadas) y explica cada
   diferencia: un cambio de salida se acepta solo si era el propósito.
8. **Datos vs. código.** Los temas no van dentro de un archivo de código. Se importan a
   Supabase; la escritura masiva solo con `service_role`, fuera del navegador y fuera del repo.
9. **Toda fuente de datos anota su `origen`** (columna de `temas`). Qué se atribuye y cómo lo
   decide Juan.
10. **Cada cambio deja huella** en `docs/bitacora.md` y, si toca una regla, en esta lista.
