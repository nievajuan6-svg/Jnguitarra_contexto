# Plan: extractor de reglas (de TODO lo que lee el motor hacia el motor)
estado: CONSTRUIDO (piezas 1-4) · actualizado: 2026-11-23 · pedido de Juan (2026-11-23)

## Qué quiere Juan
Un extractor que **no lea solo Herrera: lee de todo** (libros, cancioneros, transcripciones de sus clases, sus notas, los temas que importa el lector de partituras) y **alimenta el motor**; el motor alimenta a las apps (Diagramas de mástil y Machete Modal sobre todo; QUINT aparte). Cada cosa que lee se **compara con el motor**:

| Resultado | Qué pasa |
|---|---|
| **COINCIDE** (lo que dice la fuente ya sale del motor) | Se agrega la cita como respaldo (fuente) a la regla; no se pregunta. |
| **CHOCA** (la fuente dice otra cosa que el motor, o Juan dice otra cosa que el libro) | **Manda lo que dice Juan** (su tabla revisada en `data/`): si no, toda la teoría se vuelve un lío. La otra postura queda registrada en la ficha con su cita. Si Juan se equivoca, el sistema se lo dice con la cita y la prueba, pero decide él. |
| **NUEVA y con lógica** (no está en el motor y pasa las pruebas de coherencia) | Se suma **siempre las dos cosas**: la ficha teórica (biblioteca) y, cuando se puede, la ecuación/regla para las apps (tabla del motor). Nunca una o la otra. |
| **NUEVA y no verificable** (no se puede probar con una ecuación) | Va como ficha teórica con su cita, en borrador. |
| **FALTA algo para decidir** | Se revisa rápido (otra fuente, el corpus) y se agrega. |

Una clase de Juan se compara igual: el sistema lo puede **corregir** («esto choca con el motor y con Herrera p. 14») o **preguntarle** («esto no está en el motor, ¿se agrega? ¿como ecuación o como ficha?»).

## Flujo
```
FUENTES (libros-md, transcripciones, notas de Juan, importaciones del lector)
   │  1. trocear por capítulo / sección / página (cada trozo conserva libro + página)
   ▼
EXTRACCIÓN (LLM, barato: Haiku; Sonnet para lo dudoso)   → «afirmaciones» con esquema fijo:
   │   { tipo: notación | grados | acorde-escala | función | concepto, texto, ejemplo, fuente {libro, página}, confianza }
   ▼
COMPARACIÓN CON EL MOTOR (determinista, sin LLM)
   │   notación  → se pasa por teoria.js (normalizarCifrado + parsearAcorde + notasDeAcorde) y se comparan las notas con lo que dice la fuente
   │   grados    → se comparan contra ecuaciones y reglas_de_grados
   │   escala-acorde / función → contra data/scale-catalog.json, chord-formulas.json y las reglas de escalas.js
   │   concepto  → contra las fichas de biblioteca/conceptos (por título y por «se apoya en»)
   ▼
COLA PARA JUAN (tabla)  COINCIDE / CHOCA / NUEVA / NO VERIFICABLE, con la cita y la prueba
   ▼  Juan decide (en el visor, o en una tabla de Claude)
APLICAR:  fila en la tabla del motor (notacion-cifrados.json) → generar-teoria → sincronizar-motor → apps
          ó ficha teórica en biblioteca/conceptos con `fuentes:` (el visor de temáticas la muestra)
REGISTRO: MOTOR/datos/importados/reglas-propuestas.json (cada regla: estado, fuente, quién decidió, fecha)
```

## Pruebas de coherencia (Juan, 2026-11-23)
- **Algo choca → se pregunta.** No se decide solo.
- **No choca y coincide → se agrega.** Si tiene lógica va a andar bien.
- **Si Juan está equivocado, se le dice** (con la cita y la prueba).
- **Si falta algo, se revisa rápido y se agrega.**
- Toda regla nueva entra con su prueba en `APPS/_comun/tests/notacion.test.ts` (o la que corresponda) y con el chequeo `node MOTOR/herramientas/sincronizar-motor.mjs`.

## Cómo se usa (construido el 2026-11-23, en `MOTOR/herramientas/extractor-reglas/`)
```
node extraer.mjs <archivo.md> [--paginas 5-13] [--modelo haiku] [--tanda N]   # saca afirmaciones con cita (LLM barato; no repite lo ya hecho)
node comparar.mjs <fuente>.afirmaciones.json                                     # las compara con el motor (sin LLM): COINCIDE / CHOCA / NUEVA / NO_VERIFICABLE
node cola.mjs                                                                    # arma COLA_PARA_JUAN.md y las anota en reglas-propuestas.json
node aplicar.mjs decisiones.json   |   node aplicar.mjs --coinciden              # lleva al motor lo decidido (nombres de escala, fichas en borrador…)
```
Prueba piloto: Herrera Vol. II, pp. 5-13 (Haiku): 31 afirmaciones por US$ 0,008; 8 coinciden, 3 nuevas, 1 choca (Herrera dice que «C4» es una suspensión; Juan decidió que C4 = Cadd4), 19 para ficha. De ahí salieron al motor la raya larga (`D–`), `omit` y lo escrito después del bajo (`D-/C omit 5`).
Funciona con cualquier `.md`: libros (`datos/importados/libros-md/`), transcripciones de clases (`TRABAJO/TRANSCRIPCIONES/`), apuntes.

## Piezas (en orden; cada una usable sola)
1. **Comparador determinista** (sin LLM): recibe afirmaciones ya estructuradas y las clasifica contra el motor. Se prueba con Herrera Vol. II cap. I (cifrados) y con las notaciones de los libros de folklore, que ya tienen respuesta.
2. **Extractor** de afirmaciones desde los `.md` (LLM + esquema), por capítulo, con cita. Corre sobre `MOTOR/datos/importados/libros-md/` y `TRABAJO/TRANSCRIPCIONES/`.
3. **Cola y decisión:** tabla para Juan; luego una vista en el visor de temáticas (`herramientas/visor-arboles`) con las reglas pendientes por fuente.
4. **Aplicador:** pasa lo aprobado a las tablas del motor y a las fichas, y corre la sincronización.
5. **Conexión con la biblioteca:** cada ficha lista las reglas del motor que salieron de sus fuentes; `biblioteca/notas-y-acordes/` (hoy vacía) se genera desde el motor.

## Límites conocidos
- Herrera Vol. II está transcripto con OCR: los ejemplos de pentagrama se perdieron (basura como `oopob`); las reglas en prosa se pueden sacar, las fórmulas dibujadas no. Vol. I (texto) está limpio.
- Herrera no dice todo lo que necesita Juan: es el banco de pruebas, no el límite.
- QUINT es otro código (y su fuente TypeScript se perdió): queda para después; el detector de motores hijos lo ignora por ahora.

## Primera tanda ya registrada
`MOTOR/datos/importados/reglas-propuestas.json` (ver ahí): lo encontrado el 2026-11-23 con estado y pregunta para Juan.
