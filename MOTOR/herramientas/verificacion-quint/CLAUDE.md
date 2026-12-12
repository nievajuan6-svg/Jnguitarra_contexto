# src/debug — pantalla de verificación

> **UN SOLO MOTOR:** esta herramienta no tiene motor propio. Lo musical se lee del motor madre; lo que falte se agrega ahí. Norma: `../../NORMA_DEL_MOTOR.md` (leerla antes de tocar teoría).

## Qué contiene

La pantalla donde se comprueba que la teoría musical está bien. El proyecto **no usa framework de tests**: la verificación es mirar estas tablas y compararlas a mano contra las imágenes de `REFES/` y contra tabla de armonía.

- **`DebugScreen.tsx`** — arma la pantalla y el switch de notación (latino / americano).
- **`ScaleTable.tsx`** — una tonalidad por fila, sus 7 grados por columna, con la nota y la calidad de la tríada. Sirve tanto para mayores como para menores.
- **`ScaleCatalogTable.tsx`** — las 40 escalas del catálogo desde la tónica que se elija.
- **`IntervalTable.tsx`** — los 12 intervalos generadores, su ciclo, su figura y el anillo que arma cada uno desde Do.
- **`SecondaryDominantsTable.tsx`** — los 5 dominantes secundarios de las 12 tonalidades mayores.
- **`SubstituteDominantsTable.tsx`** — los 5 sustitutos tritonales (subV7) de las 12 tonalidades mayores, uno por dominante secundario. Fase G de `docs/plan_recategorizacion.md` (24/08/2026).
- **`ArabicNumeralsTable.tsx`** — `1 2 3 4 5 6 7` en las 12 mayores, más cromáticos de control (`b7`, `#4`, `b5`) contra `arabicNumeralsOf`.
- **`ChordLabelsTable.tsx`** — cifrado diatónico de Do mayor y Fa# mayor, tríadas y cuatríadas. Control: Fa# vii = `Mi#dim` / `E#ø`, nunca Fa.
- **`StarSpokeTable.tsx`** — una espiga de Tonalidad (Do mayor): 8 filas con nota, romano, arábigo, tríada y cuatríada.
- **`IntervalRingsTable.tsx`** — los anillos concéntricos de intervalo (`diagram/layers/shells.ts`): el anillo de 3ª mayor sobre las 7 diatónicas de Do, más la tríada menor de Do (3ª menor + 5ª justa).
- **`NegativeTable.tsx`** (Modo Negativa, Fase N0, 27/08/2026) — el espejo (`music/harmony/negative.ts`): los 12 pares de las 12 tonalidades mayores contra las 12 notas del cromático, la doble reflexión como identidad, la escala y la tríada de Do reflejadas, y 5 acordes de prueba cifrados con `chordSymbol.ts`/`identifyChord.ts`.
- **`KeyWheelTable.tsx`** (Modo Modulador, Fase M0, 28/08/2026) — la rueda de tonalidades (`diagram/layers/keyWheel.ts`): un anillo primario fijo (quintas desde Do, **con `preferSharps: false` explícito** — omitirlo cae en el signo de cada nota y da un anillo distinto, no "el default de siempre") y, para cada una de las 12 mayores, sus 7 acordes ubicados entre las 36 celdas, por grado (I a vii°) para que un hueco se vea bajo su propia columna en vez de correr las que siguen.
- **`TonnetzTable.tsx`** (Modo Tonnetz, Fase T0, 28/08/2026) — la retícula (`diagram/layers/tonnetz.ts`, `tonnetzTriads.ts`): mismo anillo primario fijo que `KeyWheelTable.tsx`. Tres tablas — las 48 celdas en su grilla sector × anillo, los 6 vecinos de cada una (con la cuenta en rojo si no da 6), y las 24 tríadas con sus tres notas. Fase T3 (mismo día) suma una cuarta sección: `tonnetzWindow()` para tres casos de mano (Do Mayor, La menor armónica, La menor melódica), grado por grado — el paso de verificación que confirmó, antes de tocar pantalla, que el aumentado (III+) cae en la celda y con la escritura enarmónica correctas.
- **`ModeLabelsTable.tsx`** (Modo Escala, Fase 10, 29/08/2026) — `modeLabelsOf()` contra las 4 familias heptatónicas: una fila por cada uno de los 7 grados que se puede cargar de cada familia, y las 7 columnas son el modo que le toca a cada posición de la escala cargada. Simétricas y Modos de Messiaen no aparecen — no tienen esta lectura.

## Cómo se lee

- **Tabla de tonalidades:** comparar contra `REFES/Círculo-de-quintas-grados-ampliados-Tonalidades-mayores.png` y `...-menores.png`. El caso de control es **Fa# → grado 7 = Mi# dism.**
- **Tabla de intervalos:** cada generador tiene que cerrar donde dice la columna "ciclo". 3ª mayor en 3 notas, 3ª menor en 4, 2ª mayor en 6, 5ª justa en 12, 8ª en 1.
- **Números arábigos:** las 7 diatónicas de cada mayor son `1` a `7`. Sib en Do es `b7`; Fa# es `#4`; Solb es `b5`.
- **Cifrado:** en Do, ii tríada = `Rem` / `D-`; vii cuatríada = `Sim7b5` / `Bø`. En Fa#, vii = `Mi#dim` / `E#ø`.
- **Espiga de Tonalidad:** el círculo es I / 1 / Do; afuera `ii…I`, `2…1`, `Rem Mim Fa Sol Lam Sidim Do`. La octava no dice 8.
- **Sustitutos tritonales:** en Do, sustituto de V7 (Sol7) = Reb7 (bII7), resuelve a Do — igual destino que V7. La raíz está a un tritono (5ª disminuida) del dominante secundario que reemplaza.
- **Anillos de intervalo:** Do→Mi, Re→Fa#, Mi→Sol#, Fa→La, Sol→Si, La→Do#, Si→Re# (3ª mayor). La tríada menor de Do da Do / Mib / Sol.
- **En ámbar y con asterisco:** notas que necesitan triple alteración o más, mostradas reescritas a su enarmónica más simple. No son un error: son el resultado literal de aplicar el mismo intervalo muchas veces. La política de escritura del anillo se decide en la Fase 3.
- **El espejo:** fila Do, columna Sol♯ tiene que dar **Do♭**, nunca Si — es el caso que separa una implementación correcta de una que dice una nota mal. `Mi7` tiene que cifrar `La♭m6`, con Do♭ adentro.
- **La rueda de tonalidades:** las 12 filas tienen que dar `7/7` en la columna "Celdas". Do = Do·Rem·Mim·Fa·Sol·Lam·Sidim; Mi = Mi·Fa#m·Sol#m·La·Si·Do#m·Re#dim; Sib = Sib·Dom·Rem·Mib·Fa·Solm·Ladim. Una tonalidad del lado de los sostenidos que devuelve una celda escrita con bemoles (Fa♯ pide su I y sale "Solb") no es un error: esa celda es la misma que ya usa otra tonalidad, y la rueda tiene una sola escritura por celda — ver `diagram/layers/CLAUDE.md`, `keyWheel.ts`.
- **La retícula del Tonnetz:** las 48 celdas sin ningún `undefined`, las 48 filas de vecinos con cantidad `6`, y las 24 tríadas sin raíz repetida. Casos de control: **Lam** = La·Do·Mi; **Dom** = Do·Mib·Sol. Una tríada que cruza el límite sostenidos/bemoles del anillo primario (p. ej. "Si mayor" sale `Si·Mib·Solb` en vez de `Si·Re♯·Fa♯`) no es un error de esta fase — es el mismo fenómeno que la rueda de tonalidades, para resolver en la Fase T6 con doble escritura enarmónica.
- **Los modos por grado:** la fila "grado 0" de cada familia (la escala madre, sin rotar) tiene que ser la lista de nombres de siempre — Jónico/Dórico/Frigio/Lidio/Mixolidio/Eólico/Locrio para la mayor. Cada fila siguiente arranca un nombre más adelante, en el mismo orden circular.

## Qué NO le corresponde

- **No es parte de la app.** Es una herramienta de trabajo; no se pule visualmente ni se cuida su diseño más allá de que se lea bien.
- **No tiene lógica musical propia.** Todo lo que muestra viene de `music/` o de `diagram/layers/` (las mismas funciones que dibuja el diagrama). Si una tabla necesita un cálculo nuevo, el cálculo va ahí, no acá.

## Cómo crece

Cada fase que toque teoría musical suma su tabla.
