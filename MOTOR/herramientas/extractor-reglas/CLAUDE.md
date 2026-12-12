# extractor-reglas/ — de cualquier texto al motor (libros, clases, apuntes)

> **UN SOLO MOTOR:** esta herramienta no tiene teoría propia. Todo lo compara con el motor madre (`teoria.js`, `data/`, tablas de `datos/importados/`). Norma: `../../NORMA_DEL_MOTOR.md`.

## Qué es
Saca **afirmaciones de teoría** (cifrados, escalas, reglas de grados, escala-acorde, funciones, conceptos) de un `.md` con un LLM barato, cada una con su **cita y página**; las **compara con el motor** (sin LLM) y arma la **cola para Juan**. Plan: `../../docs/planes/PLAN_EXTRACTOR_DE_REGLAS.md`.

## Reglas de Juan (2026-11-23)
- **Choca → manda lo que dice Juan** (su tabla revisada en `data/`): si no, toda la teoría se vuelve un lío. La otra postura se registra en la ficha con su cita (`otra_postura`). Si Juan se equivoca, se le avisa con la cita y la prueba, pero decide él. Coincide y no choca → se agrega (cita como respaldo). Si falta algo, se revisa rápido y se agrega.
- **Siempre se suma, nunca una o la otra:** toda afirmación genera su **ficha teórica** (borrador, con cita) **Y**, cuando se puede, su **ecuación/regla** para las apps.
- **Una misma escala tiene nombres distintos según el lugar:** si la estructura coincide se ponen **ambos** nombres (uno entre paréntesis), nunca se reemplaza uno por otro.
- Se dice **REVISIÓN** (Juan, 2026-11-23).

## Uso
`node extraer.mjs <archivo.md> --paginas 5-13 --modelo haiku` → `node comparar.mjs <fuente>.afirmaciones.json` → `node cola.mjs` → decidir en `datos/importados/extractor/COLA_PARA_JUAN.md` → `node aplicar.mjs decisiones.json`.
Costo: Haiku ≈ US$ 0,004 por trozo de ~5.500 caracteres. `--tanda N` limita los trozos de la corrida. Lo ya extraído no se repite.

## Qué escribe
`datos/importados/extractor/` (afirmaciones, comparadas y la cola), `datos/importados/reglas-propuestas.json` (el registro), `datos/importados/escalas-nombres.json` (nombres de escalas), `datos/importados/escalas-propuestas.json` y `biblioteca/conceptos/_propuestas/` (borradores). **Nunca** escribe en `data/` ni en la biblioteca aprobada.

## Qué NO tocar
- `comparar.mjs` no puede traer tablas propias de teoría: si necesita algo, se agrega al motor.
- Los acordes que el motor no entiende no se inventan: `aplicar.mjs` los marca `pendiente_pieza` y la pieza (prefijo, número o alteración) se agrega a `notacion-cifrados.json`.

## Cómo probar
`node comparar.mjs` sobre `datos/importados/extractor/*.afirmaciones.json` y mirar el resumen; la coherencia del motor la prueba `node ../sincronizar-motor.mjs`.
