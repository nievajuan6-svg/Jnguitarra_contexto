# Motor de teoría musical — especificación exportable

> Snapshot del motor de teoría musical de **APP_CIRCULOS**, commit `1a709bb` (30/08/2026). Documento hermano: `motor-teoria/data/*.json` (tablas puras). Ver `CLAUDE.md` de esta carpeta para qué es y cómo se mantiene.

## 1. Propósito y cómo usar este documento

Esto **no es una traducción línea por línea de código TypeScript**. Es la especificación de un motor de teoría musical, escrita para que se pueda reimplementar en cualquier lenguaje (Python, Rust, Swift, otro proyecto TS que no comparta código con este) sin tener que leer `src/music/` del repo original.

Cada sección algorítmica trae: el modelo de datos, el algoritmo en pseudocódigo, y casos de control verificados (números y notas concretas) contra los que probar la implementación. La Sección 14 junta todos los casos de control en un solo lugar, como un "golden set" de regresión.

Los archivos `data/*.json` traen las tablas que este documento describe, ya volcadas — evitan transcribir a mano el catálogo de 50 escalas, los 26 acordes, etc.

**Qué NO resuelve este motor** (fuera de alcance, documentado así a propósito): audio, notación en pentagrama, digitación de instrumento, octavas/registro (una `Note` es una clase de nota, no un sonido en un registro concreto), dominantes secundarios/prestados en tonalidad menor, Coltrane changes, ejes de Bartók fuera del sistema de 24 posiciones descrito en la Sección 10.

## 2. Principios de diseño

1. **Nota = letra + alteración, nunca un número 0-11 (pitch class).** Un pitch class no distingue Fa# de Solb, y el séptimo grado de Fa# mayor se escribiría "Fa disminuido" en vez de "Mi# disminuido" — un error real de teoría, no un detalle estético. Todo el motor gira alrededor de preservar esta distinción.
2. **Motor generativo, no tablas fijas.** Nada se escribe a mano si se puede calcular: los modos de una escala se generan rotando la escala madre, las tríadas diatónicas se generan apilando terceras dentro de la escala activa, las 12 tonalidades se generan subiendo y bajando quintas. Las únicas tablas escritas a mano son las que **no se pueden derivar** — las escalas simétricas y los modos de Messiaen, donde no hay una letra por grado (ver Sección 5).
3. **El motor no corrige al usuario.** Si se pide un anillo de 12 nodos por 3ª mayor (que cierra su ciclo en solo 3 sonidos), el motor da 12 nodos con 4 vueltas al mismo triángulo — no rechaza el pedido ni lo "arregla".
4. **Notación conmutable**, no fija: cifrado americano (`C`, `F#`, `Bb`) y latino (`Do`, `Fa#`, `Sib`) son dos tradiciones de escritura de calidad de acorde que no se mezclan (`CΔ` sí, `Dom7` con un triángulo al lado no se lee en ninguna tradición). Grados romanos y arábigos son una tercera forma de leer las mismas notas, relativa a una tonalidad.
5. **Cualquier fórmula (grado + alteración) se resuelve con transposición, nunca con aritmética de semitonos sueltos.** Es la regla que hace que `bIII` en Reb dé Fab (no Mi) y que el reflejo de armonía negativa dé nombres de acorde reales en vez de "Si" cuando debería ser "Dob".

## 3. Notas y ortografía

### Modelo

```
Letter = C | D | E | F | G | A | B     (orden de escala natural, empezando en Do)

Note = { letter: Letter, accidental: number }
```

`accidental` cuenta semitonos: `-1` bemol, `+1` sostenido, `-2` doble bemol, `+2` doble sostenido. No se limita a ese rango: transponer repetidamente puede salir de él (ver Sección 14, caso "Do + 3ªM × 3 da Si#"). Lo convencional es `-2..2`.

```
NATURAL_PITCH_CLASS = { C:0, D:2, E:4, F:5, G:7, A:9, B:11 }

pitchClass(note) = (NATURAL_PITCH_CLASS[note.letter] + note.accidental) mod 12
letterIndex(letter) = posición de letter en [C,D,E,F,G,A,B]   // C=0 ... B=6
letterAt(letter, steps) = letra en índice (letterIndex(letter) + steps) mod 7, dando la vuelta

isSameNote(a, b)   = a.letter == b.letter AND a.accidental == b.accidental
isEnharmonic(a, b)  = pitchClass(a) == pitchClass(b)
```

`isSameNote` y `isEnharmonic` **no son lo mismo**: Fa# y Solb son enarmónicas (mismo sonido) pero no la misma nota (distinta escritura).

### `centeredSemitones`

Lleva una diferencia de semitonos al rango `[-6, 6)` — el camino más corto entre dos sonidos. Sib está un semitono debajo de Si (`-1`), no once arriba (`+11`). La usan la transposición, la reescritura enarmónica y el cálculo de grados alterados — es la misma cuenta en los tres lugares.

```
centeredSemitones(semitones) = ((semitones + 6) mod 12 + 12) mod 12 - 6
```

### Escritura (`noteName`, `respell`)

```
Notation = 'americano' | 'latino'
LATIN_NAME = { C:'Do', D:'Re', E:'Mi', F:'Fa', G:'Sol', A:'La', B:'Si' }

accidentalSymbol(n) = '#' repetido n veces (n>0), 'b' repetido -n veces (n<0), '' si n=0

noteName(note, notation) = (notation=='latino' ? LATIN_NAME[note.letter] : note.letter) + accidentalSymbol(note.accidental)
```

`respell(note, preferSharps)` reescribe una nota con la alteración más simple posible para el mismo sonido (`pitchClass`). Recorre las 7 letras, calcula qué alteración le tocaría a cada una para llegar al mismo `pitchClass` (usando `centeredSemitones`), descarta las que necesitarían más de doble alteración, y se queda con la de menor `|accidental|`. En caso de empate (dos letras a igual distancia — el caso clásico es pitch class 1: Do# o Reb), `preferSharps` decide el lado.

```
respell(note, preferSharps default = note.accidental > 0):
  target = pitchClass(note)
  best = null
  para cada letter en [C,D,E,F,G,A,B]:
    accidental = centeredSemitones(target - NATURAL_PITCH_CLASS[letter])
    si |accidental| > 2: descartar
    candidate = { letter, accidental }
    si best es null o candidate es "mejor escritura" que best:
      best = candidate
  devolver best

"candidate es mejor escritura que current" cuando preferSharps:
  - |candidate.accidental| < |current.accidental|, o
  - empatan en |accidental| y candidate.accidental >= 0 mientras current.accidental < 0
(criterio simétrico con bemoles si preferSharps es false)

respellIfExtreme(note, preferSharps) = note si |note.accidental| <= 2, si no respell(note, preferSharps)
```

Casos de control (Sección 14.1): `respell(Mi#, preferSharps=false) → Fa`; `respell(Do##, preferSharps=false) → Re`; `respell(Fa#, preferSharps=false) → Solb`; `respell(Solb, preferSharps=true) → Fa#`.

## 4. Intervalos y transposición

### Modelo

Un intervalo necesita **dos medidas que no se pueden confundir**: cuántas letras avanza y cuántos semitonos mide. Do→Fa# (4ª aumentada) y Do→Solb (5ª disminuida) miden los mismos 6 semitonos pero avanzan 3 y 4 letras respectivamente — un modelo que solo guarde semitonos no puede hacer esa diferencia, y por eso no puede escribir bien una escala.

```
Interval = { steps: number, semitones: number }
```

`steps`: 0 = misma letra (unísono), 1 = la letra siguiente, ..., 7 = la octava. `semitones`: tamaño real.

### Calidad de intervalo

```
REFERENCE_SEMITONES = [0, 2, 4, 5, 7, 9, 11]   // indexado por steps mod 7: intervalos justos/mayores de referencia
PERFECT_STEPS = {0, 3, 4}                       // unísono/8a, 4a, 5a: admiten "justa" en vez de "mayor/menor"

octaveParts(steps):
  octaves = floor(steps / 7)
  simpleSteps = steps - octaves*7
  devolver (octaves, simpleSteps)

intervalQuality(i):
  (octaves, simpleSteps) = octaveParts(i.steps)
  difference = i.semitones - (REFERENCE_SEMITONES[simpleSteps] + octaves*12)
  si simpleSteps está en PERFECT_STEPS:
    difference==0 → "justa"; +1 → "aumentada"; -1 → "disminuida"
  si no:
    difference==0 → "mayor"; -1 → "menor"; +1 → "aumentada"; -2 → "disminuida"
  (cualquier otro difference: "+N semitonos" / "-N semitonos", caso raro)
```

### Construcción de intervalos a partir de una fórmula escrita a mano

Cómo se escribe una fórmula ("1 b3 4 5 b7") a intervalos concretos, soportando grados extendidos (9, 11, 13 = 2, 4, 6 más una octava):

```
intervalFromDegree(degree, accidental=0):
  steps = degree - 1
  (octaves, simpleSteps) = octaveParts(steps)
  devolver Interval(steps, REFERENCE_SEMITONES[simpleSteps] + octaves*12 + accidental)
```

Y su inverso, el intervalo como texto de fórmula (usado también para leer anillos concéntricos sin tonalidad de referencia — Sección 9):

```
intervalFormulaName(i):
  (octaves, simpleSteps) = octaveParts(i.steps)
  difference = i.semitones - (REFERENCE_SEMITONES[simpleSteps] + octaves*12)
  mark = 'b' repetido -difference veces (si difference<0) o '#' repetido difference veces (si difference>0)
  devolver mark + (i.steps + 1)          // ej "b3", "#4", "7"

intervalRomanName(i) = igual pero el número final canjeado por romano: "bII", "V", "#IV"
```

**Dentro de la octava / sobre la octava** (regla de Juan, 09/10/2026): `steps` 0-6 se escriben 1-7 (la 2ª es 2ª, la 6ª es 6ª). Solo cuando la nota **pasa la octava** (`steps` ≥ 7) el grado se escribe 9, 11 o 13 — y únicamente esos tres: no existen el 14 ni el 15. Una app sin octavas (QUINT, el anillo) no puede distinguirlos por el sonido, así que lee todo dentro de la octava y deja 9/11/13 como lectura alternativa de la superestructura (§8).

**No aplana enarmónicos**: la 4ª aumentada es `#4`/`#IV` y la 5ª disminuida es `b5`/`bV` — intervalos distintos aunque midan lo mismo.

### `transpose` — la función central de todo el motor

> Si esta función está mal, todo lo demás está mal: escalas, acordes, campo armónico y el anillo generativo se apoyan en ella.

**La regla**: la letra la decide `steps`; la alteración la decide la diferencia entre los semitonos que pide el intervalo y los que ya trae el salto de letra. Re + 3ª mayor tiene que dar Fa# — nunca Solb — porque de Re a Fa hay dos letras (`steps=2`) y de Re a Sol hay tres.

```
transpose(note, interval):
  letter = letterAt(note.letter, interval.steps)
  naturalDistance = wrap12(NATURAL_PITCH_CLASS[letter] - NATURAL_PITCH_CLASS[note.letter])
  wantedDistance = wrap12(interval.semitones)
  adjustment = centeredSemitones(wantedDistance - naturalDistance)
  devolver { letter, accidental: note.accidental + adjustment }

wrap12(x) = ((x mod 12) + 12) mod 12

transposeRepeatedly(start, interval, times):
  notes = [start]
  repetir (times - 1) veces: notes.push(transpose(último elemento de notes, interval))
  devolver notes
```

### `intervalBetween` — el inverso, para medir dos notas ya conocidas

Da el intervalo (reducido a una octava, `steps` 0-6) tal que `transpose(a, intervalBetween(a,b))` **suena** igual que `b` (no reconstruye necesariamente la escritura exacta de `b` — para eso ya está `transpose`). Sirve para medir dos notas cercanas entre sí, como las de un mismo anillo — no para intervalos compuestos.

```
intervalBetween(a, b):
  steps = ((letterIndex(b.letter) - letterIndex(a.letter)) mod 7 + 7) mod 7
  semitones = ((pitchClass(b) - pitchClass(a)) mod 12 + 12) mod 12
  devolver Interval(steps, semitones)
```

Invariante verificada (Sección 14.2): para cualquier `a` e `i`, `intervalBetween(a, transpose(a, i)) == i`.

### Los 12 intervalos generadores + la 5ª disminuida

Tabla completa en `data/intervals.json`. Cada uno tiene un `cycle = 12 / mcd(semitonos, 12)` (cuántos nodos hasta volver a la nota inicial) y una `figure` (qué dibuja ese ciclo): cromático (ciclo 12), tonos enteros (ciclo 6, hexágono), 3ª menor (ciclo 4, cuadrado — disminuido), 3ª mayor (ciclo 3, triángulo — aumentado), 4ª justa (ciclo 12, círculo de cuartas), tritono (ciclo 2, eje), **5ª justa (ciclo 12, círculo de quintas)**, y sus espejos en la otra dirección. La 5ª disminuida (`interval(4,6)`) es el mismo sonido que la 4ª aumentada pero otra escritura — ambas tienen ciclo 2.

## 5. Escalas y acordes por fórmula

### El generador común

```
ScaleFormula = { name: string, degrees: Interval[] }   // un intervalo por grado, desde la tónica; el primero es el unísono

buildScale(tonic, formula) = formula.degrees.map(degree => transpose(tonic, degree))
```

`buildScale` es genérico: sirve igual para escalas que para acordes (un acorde es, en este modelo, una `ScaleFormula` de 3 o 4 grados con un `symbol` de cifrado adicional — ver más abajo).

### Modos generados por rotación (escalas de 7 notas)

Un modo es la misma escala empezada en otro grado — el dórico es la escala mayor desde su segunda nota. Se **rota** la escala madre en vez de escribir 7 tablas de 7 notas (7 oportunidades de errata por la misma información repetida):

```
modesOf(parent: ScaleFormula, names: string[]):     // names trae 7 nombres, uno por modo
  semitones = parent.degrees.map(d => d.semitones)
  size = semitones.length                            // 7
  devolver names.map((name, from) => {
    degrees = (0..size-1).map(step => {
      source = from + step
      raw = semitones[source mod size] + (source >= size ? 12 : 0) - semitones[from]
      devolver Interval(step, raw)
    })
    devolver ScaleFormula(name, degrees)
  })
```

Esto **solo vale para escalas de 7 notas**, donde cada grado usa una letra distinta y rotar no cambia eso.

### Las 4 familias heptatónicas del catálogo (28 escalas)

Cada familia se define por su escala madre (semitonos por grado) y sus 7 nombres de modo, verificados contra fuente (regla del proyecto: no se implementa teoría nueva de memoria). Fórmulas completas en `data/scale-catalog.json`; resumen:

| Familia | Semitonos de la madre | Modos (grado 1 → 7) |
|---|---|---|
| Mayor | `0 2 4 5 7 9 11` | Jónico, Dórico, Frigio, Lidio, Mixolidio, Eolio (menor natural), Locrio |
| Menor armónica | `0 2 3 5 7 8 11` | Menor armónica, Locrio 6, Jónico #5, Dórico #11, Frigio dominante, Lidio #9, Superlocrio bb7 |
| Mayor armónica | `0 2 4 5 7 8 11` | Mayor armónica (jónico b6), Dórico b5, Frigio b4, Lidio b3, Mixolidio b2, Lidio aumentado #2, Locrio bb7 |
| Menor melódica | `0 2 3 5 7 9 11` | Menor melódica, Dórico b2, Lidio aumentado, Lidio dominante, Mixolidio b6, Locrio 2, Superlocrio (alterada) |

### Escalas simétricas y modos de Messiaen (12 escalas, escritas a mano)

Repiten su patrón antes de la octava (6, 8, 9 o 10 notas), así que **no hay una letra por grado**: la disminuida desde Do pasa dos veces por Mi (Mib y Mi). Cuántas letras avanza cada grado es una decisión de escritura que no se deduce de los semitonos solos, así que cada grado se escribe a mano como `[steps, semitones]` — nunca generado. Fórmulas completas en `data/scale-catalog.json`; resumen (grados como pares steps-semitones, empezando siempre en 0-0):

- **Por tonos** (6 notas, ciclo cada 2 semitonos): `[0,0][1,2][2,4][3,6][4,8][5,10]` — Do Re Mi Fa# Sol# La#.
- **Disminuida tono-semitono** (8 notas): `[0,0][1,2][2,3][3,5][4,6][5,8][5,9][6,11]` — Do Re Mib Fa Solb Lab La Si (La aparece dos veces).
- **Disminuida semitono-tono** (8 notas): `[0,0][1,1][2,3][2,4][3,6][4,7][5,9][6,10]` — Do Reb Mib Mi Fa# Sol La Sib (Mi aparece dos veces).
- **Aumentada simétrica 3-1** (6 notas): Do Mib Mi Sol Lab Si.
- **Aumentada simétrica 1-3** (6 notas): Do Reb Mi Fa Sol# La.
- **Los 7 modos de Messiaen** (verificados contra Wikipedia y Research Catalogue): patrones de paso `2-2-2-2-2-2` (modo 1 = por tonos), `1-2-1-2-1-2-1-2` (modo 2 = disminuida semitono-tono), `2-1-1-2-1-1-2-1-1` (modo 3, 9 notas), `1-1-3-1-1-1-3-1` (modo 4, 8 notas), `1-4-1-1-4-1` (modo 5, 6 notas), `2-2-1-1-2-2-1-1` (modo 6, 8 notas), `1-1-1-2-1-1-1-1-2-1` (modo 7, 10 notas).

### Pentatónicas, blues y cromática (4 escalas, sumadas 14/09/2026)

Faltaban en el catálogo entero — ni en QUINT ni en este documento — hasta el pedido de
`JNGUITARRA_V2/docs/plan_diagramasmastil2.md` (motor de "Diagramas de mástil"). Se
verificaron sin escrituras de triple alteración en las 12 tónicas de uso corriente
(`debug/ScaleCatalogTable.tsx` de QUINT) antes de sumarlas acá. Fórmulas completas en
`data/scale-catalog.json`; resumen:

- **Pentatónica mayor** (5 notas): `[0,0][1,2][2,4][4,7][5,9]` — Do Re Mi Sol La. La
  mayor sin 4ª ni 7ª grado, una letra por grado, sin necesidad de escritura a mano.
- **Pentatónica menor** (5 notas): `[0,0][2,3][3,5][4,7][6,10]` — Do Mib Fa Sol Sib. La
  menor natural sin 2ª ni 6ª grado.
- **Blues** (6 notas): `[0,0][2,3][3,5][4,6][4,7][6,10]` — Do Mib Fa Solb Sol Sib. La
  pentatónica menor con la "nota azul" (♭5) agregada — comparte grado (`steps=4`) con la
  5ª justa, mismo caso de letra repetida que las escalas simétricas.
- **Cromática** (12 notas): `[0,0][0,1][1,2][1,3][2,4][3,5][3,6][4,7][4,8][5,9][5,10][6,11]`
  — sostenidos ascendiendo (Do Do# Re Re# Mi Fa Fa# Sol Sol# La La# Si), reusando la
  letra natural en cada nota alterada.

### Sumadas el 29/09/2026 (pedido de "Diagramas de mástil", plan_diagramas.md F9)

- **Grupo "Exoticas y bebop" (6 escalas)**, con fuente: **Bebop mayor** `0 2 4 5 7 8 9 11` (`1 2 3 4 5 b6 6 7`, Bellora — ya decidida el 17/09), **Bebop dominante** `0 2 4 5 7 9 10 11` (Wikipedia, *Bebop scale*), **Húngara menor** `0 2 3 6 7 8 11` y **Húngara mayor** `0 3 4 6 7 9 10` (Wikipedia, *Hungarian minor/major scale*), **Enigmática** `0 1 4 6 8 10 11` (Wikipedia, *Enigmatic scale*: Do Re♭ Mi Fa♯ Sol♯ La♯ Si) y **Kumoi** `0 2 3 7 9` (`1 2 b3 5 6`, jazz-guitar-licks). **Diagramas de mástil NO las incluye por ahora** (Juan, 29/09/2026: las estudia con el motor antes; solo tomó el Bebop). Siguen pendientes de fuente: Española heptatónica, Flamenca, Napolitanas, Bizantina, Hirajoshi, In-Sen, Iwato, Egipcia y Prometheus (sesión de revisión de teoría, `bitacora.md`).
- **Modos de Messiaen 1 y 2** se llaman ahora "Messiaen modo 1 (por tonos)" y "Messiaen modo 2 (disminuida)": son la misma escala que "Por tonos" y "Disminuida (semitono - tono)" y llevan el nombre de la repetida entre paréntesis. Quien identifique escalas (analizador) **no debe contarlas dos veces**.
- **Acordes (10 nuevos, total 26):** `sus2`, `add9`, `6/9`, `9`, `m9`, `maj9`, `11`, `13`, `7#9` y `7#5`, decididos en `plan_motor.md` (Capa 1) o ya presentes en `chord-shapes.json`. **Power chord (`0 7`): descartado por Juan (29/09/2026)**, no se agrega. Las extensiones usan `steps` ≥ 7 (9ª = 8, 11ª = 10, 13ª = 12) y sus semitonos pasan de 12 (14, 17, 21), así que el grado se mide con `steps mod 7` y la alteración contra la escala mayor.

### Catálogo de acordes básicos

`ChordDefinition = ScaleFormula & { symbol: string }` — el `symbol` es el sufijo interno de cifrado (no el de `chordSymbolByQuality` de la Sección 8; ver la nota de "dos convenciones" más abajo). Tabla completa en `data/chord-formulas.json`:

| Acorde | symbol | Fórmula |
|---|---|---|
| Tríada mayor | `` | 1 3 5 |
| Tríada menor | `m` | 1 b3 5 |
| Tríada disminuida | `dim` | 1 b3 b5 |
| Tríada aumentada | `aum` | 1 3 #5 |
| 7ma dominante | `7` | 1 3 5 b7 |
| 7ma mayor | `maj7` | 1 3 5 7 |
| 7ma menor | `m7` | 1 b3 5 b7 |
| 6ta (sexta mayor) | `6` | 1 3 5 6 |
| Menor con 6ta | `m6` | 1 b3 5 6 |
| 7ma disminuida | `dim7` | 1 b3 b5 bb7 |
| Disminuida con 7ma mayor | `dimMaj7` | 1 b3 b5 7 |
| Tríada suspendida | `sus4` | 1 4 5 |
| 7ma dominante suspendida | `7sus4` | 1 4 5 b7 |
| Menor con 7ma mayor | `mMaj7` | 1 b3 5 7 |
| Semidisminuida | `m7b5` | 1 b3 b5 b7 |
| 7ma mayor con 5ª aumentada | `maj7#5` | 1 3 #5 7 |

**Dos convenciones de "mayor" que conviven a propósito, no intercambiables**: el `symbol` de arriba no lleva nada para la tríada mayor (`Do` ya es Do mayor, así se cifra un acorde real). Para *describir la calidad* de una tríada en un análisis (no para cifrarla), se usa otro sufijo donde el mayor sí se escribe: `qualitySuffix('mayor') = 'M'`, `'menor' = 'm'`, `'disminuida' = 'dism.'`, `'aumentada' = 'aum.'`. Es la diferencia entre escribir un acorde en una partitura ("Do", "Dom7") y rotular una tonalidad o un grado en una tabla ("Do M", "Do dism.").

## 6. Armonía diatónica

### Tonalidad

```
Mode = 'major' | 'minor'
Key = { tonic: Note, mode: Mode }

relativeOf(key):
  si key.mode == 'major': devolver { tonic: transpose(key.tonic, 6ta_Mayor), mode: 'minor' }
  si no:                  devolver { tonic: transpose(key.tonic, 3ra_menor), mode: 'major' }

parallelOf(key) = { tonic: key.tonic, mode: opuesto(key.mode) }   // misma tónica, el otro modo

keyName(key, notation) = noteName(key.tonic, notation) + qualitySuffix(key.mode=='major' ? 'mayor' : 'menor')
```

El modo se escribe **siempre**, también el mayor (`keyName` da "DoM", no "Do"): a diferencia del cifrado de un acorde suelto, acá el nombre rotula una tonalidad al lado de un nodo que ya dice la nota sola, y "Do" pelado se leería como repetición.

### Campo armónico diatónico

Las tríadas se arman apilando terceras **dentro de la propia escala activa** — grados 1, 3, 5 contando índices de la escala, módulo su tamaño — nunca escritas a mano:

```
triadOnDegree(scale, degree):
  root  = scale[degree mod scale.length]
  third = scale[(degree+2) mod scale.length]
  fifth = scale[(degree+4) mod scale.length]
  devolver { root, third, fifth, quality: triadQuality(root, third, fifth) }

triadQuality(root, third, fifth):
  toThird = distanciaEnSemitonos(root, third)     // mod 12, siempre positiva
  toFifth = distanciaEnSemitonos(root, fifth)
  (4,7) → mayor · (3,7) → menor · (3,6) → disminuida · (4,8) → aumentada · si no → desconocida

romanNumeral(degree, quality):
  numeral = ['I','II','III','IV','V','VI','VII'][degree mod 7]
  mayor → numeral · aumentada → numeral+'+' · disminuida → minúscula(numeral)+'°' · menor → minúscula(numeral)
  desconocida → numeral+'?'   (nunca se confunde con menor: antes caía en el mismo caso por defecto y era un bug)
```

Cuatríadas: el mismo patrón, grados 1-3-5-7, con su propia tabla de shapes (`data/chord-shapes.json`, sección `fourNoteShapes`).

```
diatonicChords(key):
  formula = key.mode=='major' ? MAJOR_SCALE : NATURAL_MINOR_SCALE
  scale = buildScale(key.tonic, formula)
  devolver [0..scale.length-1].map(degree => {
    triad = triadOnDegree(scale, degree)
    devolver { degree, root: triad.root, quality: triad.quality, roman: romanNumeral(degree, triad.quality) }
  })

dominantChord(key) = diatonicChords(key)[4]     // el V
```

**Ojo en modo menor**: el V diatónico de la menor **natural** es menor (Mim en La menor), no el dominante con sensible — ese sale de la menor armónica, que es una escala distinta (Sección 5) y no se cruza automáticamente acá.

### Grado de cualquier nota, diatónica o no

Dos cuentas separadas que se combinan en la etiqueta final:

1. La **alteración** se mide siempre contra la escala **mayor** de la tónica (no contra la escala activa) — así es como se escriben las fórmulas: el eólico es `1 2 b3 4 5 b6 b7`.
2. El **grado** lo decide la **letra**, no el sonido: Sib y Si son ambos grado 7 (misma letra); Fa# sale `#IV` y Solb sale `bV` aunque suenen igual.

```
scaleOf(key) = buildScale(key.tonic, key.mode=='major' ? MAJOR_SCALE : NATURAL_MINOR_SCALE)

degreesOf(notes, key):
  reference = buildScale(key.tonic, MAJOR_SCALE)      // siempre mayor, para medir alteración
  active = scaleOf(key)
  tonicLetterIndex = letterIndex(key.tonic.letter)
  devolver notes.map(note => {
    degree = ((letterIndex(note.letter) - tonicLetterIndex) mod 7 + 7) mod 7
    alteration = centeredSemitones(pitchClass(note) - pitchClass(reference[degree]))
    inScale = pitchClass(note) == pitchClass(active[degree])
    devolver { degree, alteration, inScale }
  })

romanNumeralsOf(notes, key):
  triads = triadsOfScale(scaleOf(key))
  devolver degreesOf(notes, key).map(d => accidentalSymbol(d.alteration) + romanNumeral(d.degree, d.inScale ? triads[d.degree].quality : 'mayor'))
  // una nota fuera de la escala no tiene tríada que consultar: sale siempre en mayúscula

arabicNumeralsOf(notes, key) = degreesOf(notes, key).map(d => accidentalSymbol(d.alteration) + (d.degree+1))
```

Caso de control: en Do menor, Mib es `bIII` (no `III`) porque se mide contra Do mayor.

## 7. Dominantes secundarios y sustitutos tritonales

**Solo definidos para tonalidad mayor** — en menor, ambas funciones devuelven lista vacía (los dominantes secundarios de una menor piden prestado de la menor armónica, fuera del alcance de este motor).

### Dominantes secundarios

Los grados que aceptan uno: ii, iii, IV, V, vi (se excluyen I, que ya es tónica, y vii°, disminuido). Cada dominante secundario es una 5ª justa arriba de la tríada a la que resuelve — la misma relación que I tiene con V, aplicada a cada grado:

```
TARGET_DEGREES = [1, 2, 3, 4, 5]   // índices 0-based: ii, iii, IV, V, vi

secondaryDominants(key):
  si key.mode != 'major': devolver []
  chords = diatonicChords(key)
  devolver TARGET_DEGREES.map(degree => {
    target = chords[degree]
    devolver {
      label: "V/" + target.roman,        // sin "7": la séptima es de la capa de cuatríadas, no de esta etiqueta
      root: transpose(target.root, 5ta_justa),
      targetDegree: degree, targetRoot: target.root, targetRoman: target.roman
    }
  })
```

Caso de control (Sección 14.4): en Do mayor, `V/ii V/iii V/IV V/V V/vi` sobre raíces `A B C D E`.

### Sustitutos tritonales (subV7)

Uno por cada dominante que existe en la tonalidad: el principal (V, resuelve a I) más los 5 secundarios de arriba — **6 en total**. La raíz de cada sustituto está a una 5ª disminuida (el tritono, escritura estándar de jazz para esta sustitución) del dominante que reemplaza, y resuelve al mismo destino por semitono descendente:

```
substituteDominants(key):
  si key.mode != 'major': devolver []
  primary = { root: dominantChord(key).root, targetDegree: 0, targetRoot: key.tonic, targetRoman: 'I' }
  targets = [primary, ...secondaryDominants(key)]
  devolver targets.map(target => {
    root = transpose(target.root, 5ta_disminuida)     // interval(4, 6)
    roman = romanNumeralsOf([root], key)[0]
    devolver { label: roman + "7", root, targetDegree: target.targetDegree, targetRoot: target.targetRoot, targetRoman: target.targetRoman }
  })
```

Caso de control: en Do mayor, V=Sol7, su sustituto = Reb7 (`bII7`), resolviendo igual a Do.

## 8. Identificación y cifrado de acordes

El problema inverso a "armar un acorde": dado un conjunto de notas del que no se sabe cuál es la fundamental (típicamente, el resultado de reflejar un acorde en armonía negativa), encontrar todas las lecturas de acorde válidas.

```
SHAPES = {                          // distancias en semitonos, ordenadas asc, unidas con '-' -> calidad
  "4-7": mayor, "3-7": menor, "3-6": disminuida, "4-8": aumentada,
  "4-7-11": maj7, "4-7-10": dominante7, "3-7-10": m7, "3-6-10": m7b5, "3-6-9": dim7,
  "3-7-11": mMaj7, "4-8-11": maj7#5, "4-8-10": 7#5,
  "3-7-9": m6, "4-7-9": maj6
}                                    // tabla completa en data/chord-shapes.json

identifyChord(notes):
  matches = []
  para cada (root, index) en notes:
    distances = notes (menos root) . map(n => distanciaEnSemitonos(root, n)) . sort(asc)
    quality = SHAPES[distances.join('-')]
    si quality existe: matches.push({ root, quality })
  devolver matches                  // puede tener 0, 1, o más de una lectura

identifyChordName(notes, notation):
  matches = identifyChord(notes)
  si matches vacío: devolver null
  devolver matches.map(m => chordName(m.root, m.quality, notation)).join(' / ')
```

**Puede haber más de una lectura válida a propósito**: un m6 y el m7b5 de su 6ta son el mismo conjunto de sonidos con otra fundamental (`Fam6` y `Rem7b5` son las mismas 4 notas). El motor no elige una — devuelve todas y quien consuma el resultado decide qué mostrar (unidas con `" / "` en el cifrado final).

### Cifrado (`chordSymbol` / `chordName`)

Las dos tradiciones de cifrado, lado a lado (tabla completa en `data/chord-shapes.json`, `chordSymbolByQuality`): `menor` → latino `m` / americano `-`; `disminuida` → `dim` / `°`; `maj7` → `maj7` / `Δ`; `m7b5` → `m7b5` / `ø`; `dominante7` → `7` / `7` (igual en las dos). La tríada mayor no lleva sufijo en ninguna.

```
chordSymbol(quality, notation) = tabla[quality][notation]
chordName(root, quality, notation) = noteName(root, notation) + chordSymbol(quality, notation)
```

### Nombrar un conjunto de notas ya escrito (por letra, dentro de la octava)

Sumada el 09/10/2026 (pedido de Juan, bug de QUINT: Do + Mi + Sol# decía «Do b13»). **No es lo mismo que `identifyChord`**: aquél responde por **sonido** (clases de altura, `SHAPES`) y no distingue Sol# de Lab; éste recibe las notas **con su escritura** y responde cómo se **llama** ese acorde. Do-Mi-Sol# y Do-Mi-Lab suenan igual (`4-8`), pero son dos acordes distintos para quien los lee.

**Reglas**

1. **El grado lo decide la letra** (§3-§4, ya vigente). Do-Re y Do-Re# son siempre una 2ª; Do-Mib es una 3ª. Do-Sol# es una 5ª aumentada; Do-Lab es una 6ª menor. `grado(raiz, nota) = (steps + 1, alteración)`, con `alteración = centeredSemitones(semitonos - REFERENCE_SEMITONES[steps])`.
2. **Dentro de la octava** (no hay octavas en el anillo): se leen los grados 2, 3, 4, 5, 6, 7 con sus alteraciones. La 6ª es 6ª, no 13ª.
3. **9, 11 y 13 son superestructura** (la nota pasa la octava): solo esos, nunca 14 ni 15. Sin 7ª, la 2ª y la 4ª quedan `add9` / `add11`; la 6ª sigue siendo 6ª.
4. **Jerarquía de lecturas.** El primer nombre (el del triángulo y el de la barra) es la lectura de la regla 2 con la fundamental elegida. Después, por orden: (a) la misma fundamental con la superestructura (tríada fundamental + 7ª si hay + 9/11/13), (b) las lecturas con otra fundamental (`identifyChord`, escritas con las letras del anillo).

**Algoritmo** (la fundamental es la tónica elegida; `G` = conjunto de `(grado, alteración)` de las demás notas, sin repetir):

```
3ª:      3 → mayor · b3 → menor · sin 3ª: 2 y 4 → sus2sus4, 4 → sus4, 2 → sus2, ninguno → "no3"
5ª:      5 → justa · b5 · #5
tríada:  mayor+#5 → aum · menor+b5 → dim · mayor+b5 → mayor con (b5) · menor+#5 → menor con (#5)
         sin 3ª: fundamental + 5ª justa sola → "5" (Do5; también se dice «Do(no3)» u «omit3», se muestra como lectura alternativa); si no, se avisa «(no3)»
7ª:      b7 · 7 · bb7 (solo sobre dim → dim7). Excepción: sobre una tríada disminuida la 6ª mayor ES la 7ª disminuida
         (Do Mib Solb La = Do dim7), porque el anillo no puede escribir Sibb.
calidad: tríada + 7ª → 7 · maj7 · m7 · mMaj7 · m7b5 · dimMaj7 · dim7 · 7#5 · maj7#5 · 7sus4 · maj7sus4
6ª:      sin 7ª y tríada mayor/menor: 6 / m6 (6ª mayor) · b6 y #6 quedan como alteración
         con 7ª o sobre otra tríada: (add6)
2ª / 4ª: (add2) · (add4) · alteradas: (b2) (#2) (#4)…
resto:   cada grado que no entró en una regla se agrega tal cual, en orden ascendente (nunca se pierde una nota)
formato: símbolo de calidad + grupo entre paréntesis. Solo una 6ª alterada sola va sin paréntesis («Dob6»);
         «Do#2» o «Dob5» se leerían como Do sostenido / Do bemol.
latino:  aum, dim y sus van separados de la nota («Do aum»); americano: «C+», «C°», «CΔ», «C-6».
superestructura (regla 3, lectura alternativa): con 7ª, 2ª→9, 4ª→11, 6ª→13 («Do9», «Dom9», «Domaj9», «Do11», «Do13»;
         alteradas: «Do7(b9)», «Do7(#11)», «Do7(b13)»); sin 7ª, (add9) y (add11).
```

Símbolos (igual que la tabla de cifrado de arriba): `aum` → latino `aum` / americano `+`; `dimMaj7` → `dimMaj7` / `°Δ`; `sus2`, `sus4`, `5` iguales en ambos.

Implementación de referencia: `APPS/CIRCULOS/recuperado/nombreAcorde.mjs` (con `nombreAcorde.test.mjs`, más de 60 casos, incluidas las 14 tónicas con sostenidos y bemoles). Devuelve `{ principal, alternativas[] }`.

## 9. El anillo generativo

Cualquier anillo del proyecto se define por **tres datos**: nota inicial, intervalo generador, cantidad de nodos.

```
generateRing(start, interval, count, spellingPolicy='simplify', preferSharps):
  notes = transposeRepeatedly(start, interval, count)
  devolver applySpelling(notes, spellingPolicy, preferSharps)
```

El anillo primario **no valida** que `count` sea múltiplo del ciclo del intervalo (Sección 4): si no lo es, repite notas sin avisar — es la decisión de diseño "el motor genera lo que se le pide" (Sección 2.3).

### Las 3 políticas de escritura

Aplicar el mismo intervalo muchas veces acumula alteraciones — una 4ª justa repetida 12 veces da, literalmente, `Do Fa Sib Mib Lab Reb Solb Dob Fab Sibb Mibb Labb`. No hay una única respuesta correcta (depende de si se quiere ver la teoría cruda o la escritura convencional), así que es un parámetro, no una decisión fija del motor:

```
SpellingPolicy = 'literal' | 'simplify' | 'simplify-when-extreme'

applySpelling(notes, policy, preferSharps):
  literal                 → notes tal cual, sin tocar la escritura
  simplify                → notes.map(n => respell(n, preferSharps))
  simplify-when-extreme   → notes.map(n => respellIfExtreme(n, preferSharps))   // literal hasta doble alteración
```

`applySpelling` está separada de `generateRing` porque también se aplica a un anillo que **no** vino del generador — uno editado a mano o cargado desde una escala: cambiar la preferencia de sostenidos/bemoles tiene que reescribir las notas existentes, no regenerar el anillo desde una receta y perder ediciones manuales.

## 10. Armonía negativa

> Atribución histórica: la teoría de la polaridad es de Ernst Levy (*A Theory of Harmony*, sin usar el término "armonía negativa"); el nombre lo acuñó Steve Coleman en los 70; la popularizó Jacob Collier en 2017. Antecedentes en Zarlino, Tartini y el dualismo de Riemann. Fuente: `docs/claude_negativa.md` del proyecto original, con cita cruzada a Wikipedia y otras fuentes.

### La regla, en intervalos (no en pitch class)

**No usar clases de altura para esta cuenta** — pierde la escritura y da nombres imposibles. Caso de control: Mi7 en Do refleja a `[Mib, Dob, Lab, Fa]` — con pitch class dobre daría "Si" en vez de "Dob", y el acorde resultante no se podría nombrar como acorde real.

La regla correcta invierte el **intervalo** medido desde el eje: el intervalo de la primera ancla a la nota se refleja, midiéndolo desde la segunda ancla hacia abajo (su complemento a la octava).

```
AxisAnchors = { a: Note, b: Note }              // las dos notas que definen el eje; iguales si el eje pasa justo por una nota

negativeAxis(tonic) = { a: tonic, b: transpose(tonic, 5ta_justa) }     // el eje automático: tónica-dominante

negativeNoteAtAxis(note, anchors):
  i = intervalBetween(anchors.a, note)
  devolver transpose(anchors.b, descending(i))

descending(i):
  si i.steps==0 y i.semitones==0: devolver i     // el unísono es su propio complemento
  devolver Interval(7 - i.steps, 12 - i.semitones)

negativeNote(note, tonic) = negativeNoteAtAxis(note, negativeAxis(tonic))
negativeNotesAtAxis(notes, anchors) = notes.map(n => negativeNoteAtAxis(n, anchors))
```

Propiedades verificadas (Sección 14.7): reflejar dos veces vuelve al punto de partida; el eje tónica-dominante manda la tónica al dominante.

### El sistema completo: 24 posiciones de eje libre

El eje tónica-dominante es **un caso particular**, no toda la teoría: cualquier par de anclas define un eje válido. Fundamento matemático: un eje queda definido por la suma `S = pitchClass(a) + pitchClass(b) mod 12` — reflejar `x` da `S - x`. Dos pares de anclas *distintos* que sumen el mismo `S` producen exactamente el mismo reflejo nota por nota, así que alcanza con una tabla cromática fija de 12 notas para reconstruir cualquiera de las 24 posiciones, sin guardar qué par exacto de notas definió cada eje.

```
CHROMATIC = las 12 notas cromáticas, escritas con sostenidos (chromaticNotes(true))

axisAtPosition(position):          // 0-23, cicla
  p = position mod 24 (siempre positivo)
  k = floor(p / 2)
  si p es par:  devolver { a: CHROMATIC[k], b: CHROMATIC[k] }              // eje "sobre nota"
  si no:        devolver { a: CHROMATIC[k], b: CHROMATIC[(k+1) mod 12] }   // eje "entre nota"

isOnNotePosition(position) = (position mod 24) es par

defaultAxisPosition(tonic):
  dominant = transpose(tonic, 5ta_justa)
  devolver (pitchClass(tonic) + pitchClass(dominant)) mod 12   // siempre cae en posición impar: "entre nota"
```

12 posiciones "sobre nota" (el eje pasa justo por esa nota y su tritono opuesto, las dos quedan fijas al reflejarse) y 12 "entre nota" (ninguna nota queda fija), intercaladas — es el sistema completo de ejes de Bartók/Levy.

### Reflejo de un acorde completo, y de una progresión entera

Para reflejar un acorde real (no una nota suelta) hay que construir sus notas completas primero (Sección 5, `buildScale` con la fórmula de la calidad — nunca a mano), reflejarlas nota por nota, y **volver a identificar el resultado** con `identifyChord` (Sección 8) — nunca asumir de antemano cuál es la fundamental del reflejo.

```
negativeProgressionChords(chords, anchors, notation):
  para cada chord en chords:
    notes = buildScale(chord.root, formulaDe(chord.quality))     // acorde completo, no solo la raíz
    reflected = negativeNotesAtAxis(notes, anchors)
    matches = identifyChord(reflected)
    negativeName = matches vacío ? null : matches.map(m => chordName(m.root, m.quality, notation)).join(' / ')
    // un paso sin lectura válida no se dibuja — no se aproxima ningún nombre
```

## 11. Rueda del Modulador

Modelo cerrado de 3 anillos concéntricos sobre las 12 raíces de un anillo primario de quintas — la rueda de tonalidades mayores. No calcula armonía nueva: **coloca** acordes ya conocidos en celdas fijas.

```
sector s = 0..11, raíz(s) = ringNotes[s]     // el anillo primario (círculo de quintas)

anillo 0 = acorde MAYOR sobre raíz(s)
anillo 1 = acorde menor sobre raíz(s) + 6ta Mayor        (el relativo menor de esa tonalidad)
anillo 2 = acorde DISMINUIDO sobre raíz(s) + 7ma Mayor   (el vii° de esa tonalidad)
```

36 celdas totales (12 sectores × 3 anillos). Los 7 acordes de una tonalidad concreta se ubican **buscando** entre esas 36 celdas por fundamental (enarmónica) y calidad — nunca asumiendo una posición fija — con el patrón: IV en `(anillo0, k-1)`, I en `(anillo0, k)`, V en `(anillo0, k+1)`, ii en `(anillo1, k-1)`, vi en `(anillo1, k)`, iii en `(anillo1, k+1)`, vii° en `(anillo2, k)`, donde `k` es el sector de la tónica. **Cada celda tiene una sola escritura fija** (la del anillo primario): pedir los acordes de Fa# devuelve la celda I escrita "Solb" si esa es la escritura fija del anillo, no "Fa#" — son la misma celda física.

Fuera de alcance de este modelo (documentado así en el proyecto original): tonalidades menores, préstamos modales (bIII/bVI/bVII de la paralela menor), dominantes secundarios/sustitutos sobre la rueda.

## 12. Tonnetz y transformaciones neo-riemannianas

> Origen: Euler (1739, *Tentamen novae theoriae musicae*), desarrollado por Riemann. Las fórmulas P/L/R están atribuidas a Cannas & Andreatta, *Bridges 2018* (paper académico citado con página exacta en el proyecto original).

Retícula de 12 sectores × 4 anillos = 48 celdas, topología de toro (cada nota aparece 4 veces):

```
celda(s, r) = ringNotes[s] transportada por offset(r)

s = 0..11   sector, dirección angular — el anillo primario mismo (círculo de quintas)
r = 0..3    anillo, dirección radial

offset(0) = nada (la raíz misma)
offset(1) = 3ra menor
offset(2) = 5ta disminuida  (= 3ra menor + 3ra menor; ambigüedad de escritura: también se puede escribir 4ta aumentada — se elige una sola por `preferSharps`, nunca las dos a la vez)
offset(3) = 6ta Mayor       (= 3ra menor × 3)
```

Cada anillo es **un único transporte fijo** desde la raíz del sector (no 3ª menor encadenada `r` veces), para no acumular alteraciones de más al dar la vuelta al toro completo — mismo sonido, mejor escritura.

### Vecinos consonantes y aristas

Cada celda tiene exactamente 6 vecinos consonantes — las tres familias de consonancia, cada una en sus dos direcciones:

| Familia | Movimiento | Intervalo |
|---|---|---|
| Quinta | `s±1`, mismo anillo | 5ta justa |
| 3ª menor | `r±1`, mismo sector | 3ra menor |
| 3ª Mayor | diagonal: `(s+1,r-1)` / `(s-1,r+1)` | 3ra Mayor (una 5ta menos una 3ra menor) |

144 aristas totales (48 celdas × 3 familias, contando cada arista una sola vez desde un extremo).

### Las 24 tríadas consonantes

Cada uno de los 24 triángulos de la malla (12 mayores + 12 menores) es una tríada consonante real: ancladas siempre en el anillo 0 (que ya tiene las 12 clases de altura), recorriendo sus 12 sectores — no hace falta anclar en los otros anillos para cubrir las 24.

### Transformaciones P/L/R (mod 12, en pitch class puro — no en el modelo letra+alteración)

```
P (paralela):  [x, x+4, x+7]  <->  [x, x+3, x+7]     // mayor <-> menor, misma fundamental
R (relativa):  [x, x+4, x+7]  <->  [x, x+4, x+9]     // mayor <-> su relativa menor
L (de conducción/Leittonwechsel): [x, x+4, x+7]  <->  [x-1, x+4, x+7]
```

### Ventana de tonalidad (recorte, no recálculo)

La tonalidad activa se recorta como una **ventana que gira** sobre la malla ya calculada — nunca se recalcula la malla entera al cambiar de tonalidad ("se pierde entero si se recalcula en vez de girar", cita del proyecto original). Se calcula el patrón de la ventana **una sola vez** (como desplazamientos de sector relativos a una tónica de referencia fija), y para cualquier otra tónica se aplica el mismo patrón rotado — es el mismo hecho de teoría que "una escala transportada es la misma escala corrida un número fijo de quintas".

Contenido de la ventana por forma de escala (verificado contra tabla de armonía, apilando terceras dentro de cada escala — Sección 6, sin tocar la lógica de campo armónico): la **Mayor** da 6 tríadas consonantes (I..vi) + vii° disminuido; la **menor armónica** y la **menor melódica** dan cada una 4 consonantes + 2 disminuidos + 1 aumentado (III+) — más "afuera del bloque" que la mayor, por la naturaleza de esas escalas, no un error del modelo.

## 13. Progresiones funcionales

### Gramática de grados (estilo iReal Pro)

Un token es `[alteración opcional][romano I-VII][sufijo]`. **El caso del romano es la mitad de la información**: mayúscula = acorde mayor o dominante, minúscula = menor o disminuido — la misma cadena `"7"` significa dominante en `V7` y séptima menor en `ii7`. Gramática completa (170 tokens = 12 raíces × 11 sufijos, relevados de un corpus real) en `data/progression-grammar.json`.

```
parseDegreeToken(raw):
  token = raw.trim(); si vacío devolver null
  accidental = 0
  si empieza con 'b': accidental=-1, consumir
  si empieza con '#': accidental=+1, consumir
  para cada (roman, degree) en [VII,III,VI,IV,II,V,I] ordenados de más largo a más corto:
    si el resto empieza con roman (may. o min.):
      suffix = resto sin el roman
      table = (coincidió en mayúscula) ? MAJOR_SUFFIX : MINOR_SUFFIX
      quality = table[suffix]
      si quality no existe: devolver null      // nunca se aproxima
      devolver { label: token, degree, accidental, quality }
  devolver null

degreeInterval(token) = intervalFromDegree(token.degree, token.accidental)

parseProgression(text):                          // "ii7-V7-Imaj7"
  tokens = text.split('-').map(parseDegreeToken)
  si algún token es null: devolver null           // no se dibuja media progresión
  devolver tokens
```

### Resolución de grados a notas concretas

```
chordsOf(tokens, key):
  devolver tokens.map((token, i) => ({
    degree: token.label,
    root: transpose(key.tonic, degreeInterval(token)),   // nunca aritmética de semitonos: bIII en Reb debe dar Fab, no Mi
    quality: token.quality,
    step: i + 1
  }))
```

Caso de control (Sección 14.5): `ii7-V7-Imaj7` en Fa mayor da `Sol-Do-Fa`; la misma progresión en Reb mayor da `Mib-Lab-Reb`. Y `bIII` en Reb da `Fab`, no `Mi` (aunque suenen igual) — el motor es literal con el grado.

## 14. Casos de control verificados

Golden set extraído de `tests/music.test.ts` del proyecto original (14 pruebas, corridas con el runner nativo de Node). Cualquier reimplementación debería reproducir estos resultados exactos.

**14.1 — Nota ≠ pitch class**
`noteName({F,+1})='F#'`, `noteName({G,-1})='Gb'`; son enarmónicas (`pitchClass` igual = 6) pero no la misma nota. `pitchClass({B,+1})=0` (Si# da la vuelta a Do); `pitchClass({C,-1})=11` (Dob da la vuelta a Si).

**14.2 — `respell` con desempate**
`respell(Mi#, false)='F'`; `respell(Do##, false)='D'`; `respell(Fa#, false)='Gb'`; `respell(Solb, true)='F#'`.

**14.3 — `transpose` no simplifica solo**
`transpose(C, 3M)='E'`; `transpose(E, 3M)='G#'`. Encadenar 3 terceras mayores desde Do (`C+3M+3M+3M`) da **`B#`, no `C`** — aunque suenen igual (enarmónicas). Para cualquier `a` e intervalo `i` de la lista `{3m, 3M, 5J, 2M}`: `intervalBetween(a, transpose(a,i)) == i` exacto.

**14.4 — Círculo de quintas desde Do**
`generateRing({start:C, interval:5taJusta, count:12})` (política `simplify` por defecto) da exactamente: `C G D A E B F# C# G# D# A# F` — 12 clases de altura distintas.

**14.5 — El motor no corrige al usuario**
Tonos enteros: 6 nodos, 6 sonidos distintos. Cuadrado disminuido (4 nodos por 3ª menor, escritura literal): `C Eb Gb Bbb`. 12 nodos por 3ª mayor (política por defecto): 12 nodos, pero solo **3** clases de altura distintas — 4 vueltas al triángulo, sin error.

**14.6 — Escala mayor y campo armónico**
`buildScale(C, MAJOR_SCALE) = C D E F G A B`. **Caso de control central del proyecto**: `buildScale(F#, MAJOR_SCALE) = F# G# A# B C# D# E#` — el VII grado es **`E#` disminuido, nunca `F`**.

**14.7 — Grados de Do mayor**
`diatonicChords({C, major})` da romanos `I ii iii IV V vi vii°` sobre raíces `C D E F G A B`.

**14.8 — Relativa y paralela**
`relativeOf(DoM) = Lam`; `relativeOf(Lam) = DoM`; `parallelOf(DoM) = Dom`.

**14.9 — Dominantes secundarios de Do mayor**
Exactamente `V/ii V/iii V/IV V/V V/vi` sobre raíces `A B C D E`. En modo menor: lista vacía.

**14.10 — Armonía negativa**
`negativeNotes([E,G#,B,D], tonic=C) = [Eb, Cb, Ab, F]` (Mi7 en Do → Labm6, con Dob adentro — no "Si"). `negativeNotes([C,E,G,Bb], tonic=F) = [F, Db, Bb, G]` (Do7 en Fa → Sibm6). El eje tónica-dominante manda la tónica al dominante: `negativeNote(C, C)` suena como `G`. Reflejar dos veces vuelve al original, para cualquier nota de prueba.

**14.11 — Progresiones**
`ii7-V7-Imaj7` en Do da `D G C`; en Re, Mib, Fa# da respectivamente `E A D`, `F Bb Eb`, `G# C# F#`. `bIII` en Reb da `Fb` (no `Mi`). `II7` (dominante secundario) y `ii7` (segundo grado diatónico) comparten el mismo `degree` pero **distinta** `quality`.

**14.12 — Modos generados (Fase 10)**
`modeLabelsOf('0:0')` (Jónico cargado) da la lista clásica completa en orden: Jónico, Dórico, Frigio, Lidio, Mixolidio, Eolio, Locrio. `modeLabelsOf('0:1')` (Dórico cargado) rota la lista un lugar. Las Simétricas y los Modos de Messiaen devuelven `null` — no son "la misma escala vista desde otro grado".

**14.13 — Cifrado**
`chordName(C, mayor, americano) = 'C'` (sin sufijo — a diferencia de `keyName`, que sí escribe siempre el modo). `chordName(A, menor, americano) = 'A-'`. `chordName(B, disminuida, americano) = 'B°'`. `chordName(C, mayor, latino) = 'Do'`.

**14.14 — Nombre de un conjunto de notas ya escrito** (§8, «por letra, dentro de la octava»)
Do Mi Sol# → `Do aum` / `C+`. Do Mi Lab → `Dob6` / `Cb6` (no `aum`: el sonido es el mismo pero la escritura no). Do Mi Sol → `Do`. Do Mib Sol → `Dom`. Do Mib Solb → `Do dim`. Do Mib Solb La → `Do dim7` (6ª mayor sobre disminuida = 7ª disminuida). Do Mi Sol Si → `Domaj7`. Do Mi Sol La → `Do6`. Do Mi Sol Re → `Do(add2)` y, como alternativa, `Do(add9)`. Do Mi Sol Sib Re → `Do7(add2)` y alternativa `Do9`. Do Mi Sol Sib La → `Do7(add6)` y alternativa `Do13`. Grados: Do-Re# = 2ª aumentada (no 3ª), Do-Mib = 3ª menor, Do-Sol# = 5ª aumentada, Do-Lab = 6ª menor. Nunca aparece un 14 ni un 15. En las 14 tónicas con sostenidos y bemoles: M3 + #5 siempre termina en `+` (americano) y M3 + 6ª menor siempre en `b6`.

## 15. Fuentes y grado de confianza

Ranking de canonicidad de cada pieza de teoría, tal como fue relevado en el proyecto original — útil para saber cuánto pesa cada afirmación al portarla a otro proyecto:

1. **Máxima**: fórmulas verificadas contra fuente académica o histórica citada explícitamente — las transformaciones P/L/R (Cannas & Andreatta, *Bridges 2018*), los modos de Messiaen (Wikipedia + Research Catalogue, dos fuentes que coinciden), la atribución histórica de la armonía negativa (Levy, Coleman, Collier).
2. **Alta**: fórmulas matemáticas deducidas y verificadas nota por nota contra ejemplos concretos, con fuente primaria del propio proyecto — la regla de escritura de la armonía negativa (intervalos, no pitch class), el sistema de 24 ejes.
3. **Alta, empírica**: el corpus de progresiones de jazz (Sección 16) — dato estadístico de 1410 canciones reales con metodología documentada y verificación manual contra standards canónicos, pero es frecuencia de uso, no regla de teoría.
4. **Media-alta**: modelos cerrados matemáticamente pero cuya fuente primaria son objetos físicos comerciales fotografiados y verificados celda por celda (la rueda del Modulador), no literatura académica.
5. **Advertencia explícita del proyecto original, vale para cualquier extensión futura de este motor**: *"Antes de implementar Bartók o teoría neo-riemanniana [más allá de lo ya verificado acá], verificar las fórmulas contra una fuente académica — no alcanza con la memoria del asistente."* Aplica a cualquier IA o desarrollador que extienda este documento: no agregar fórmulas de memoria sin citar de dónde salen.

**Explícitamente fuera de este motor** (no implementado en el proyecto original, no inventar): dominantes secundarios/prestados en tonalidad menor, ejes de Bartók más allá del sistema de 24 posiciones de la Sección 10, patrón Coltrane, polichords, flechas de cadencia automáticas (se probaron y se descartaron).

## 16. Anexo: progresiones más frecuentes del repertorio de jazz

Dato **empírico**, no regla universal — corpus específico de jazz (334 progresiones funcionales, destiladas de 25.480 patrones extraídos de 1410 standards reales, dataset iReal Pro). Sirve como referencia de "qué es común tocar", no como teoría a implementar. Tabla completa con top 8 por categoría en `data/top-progressions.json`.

### Las progresiones más tocadas, por categoría (top 1 de cada una)

| Categoría | Progresión | % de las 1410 canciones |
|---|---|---|
| ii-V mayor (sin resolver) | `ii7-V7` | 82.7% |
| Cadencia dominante-tónica | `V7-Imaj7` | 64.54% |
| Cadencia ii-V-I mayor | `ii7-V7-Imaj7` | 55.39% |
| ii-V menor (sin resolver) | `iiø7-V7alt` | 39.65% |
| Dominante secundario | `II7-V7` / `VI7-ii7` | 38.09% |
| Turnaround | `VI7-ii7-V7` | 36.88% |
| Cadencia ii-V-i menor | `iiø7-V7alt-i7` | 16.52% |
| Ciclo de quintas (dominantes) | `VI7-II7-V7` | 15.67% |
| Disminuido de paso | `biii°7-ii7` | 10.57% |
| Cadencia backdoor | `bVII7-Imaj7` | 8.72% |
| Sustitución tritonal | `bII7-i7` / `bII7-Imaj7` | 6.38% |
| Coltrane changes (3ras Mayores) | `Imaj7-iii7-Imaj7` | 0.43% (rarísimo en standards estándar) |

### Grados y familias de acorde más frecuentes (todo el corpus)

Grados: `V7` (10.19%) > `ii7` (9.8%) > `Imaj7` (6.95%) > `I6` (4.74%) > `VI7` (3.56%). Familias de acorde: dominante7 (30.33%) > m7 (26.25%) > maj7 (14%) > 7alt (8.93%) > maj6 (5.84%).

### Tonalidades más usadas

Fa (18.16%), Do (16.81%), Mib (15.18%), Sib (12.2%), Sol (8.51%) — estas 5 suman el 71% del corpus. Consistente con el rango cómodo de instrumentos de viento transpositores del jazz clásico.

## 17. Archivos de datos (`data/*.json`)

| Archivo | Contenido | Relacionado con |
|---|---|---|
| `intervals.json` | Los 12 intervalos generadores + 5ª disminuida: nombre, fórmula, steps, semitones, ciclo, figura | Sección 4 |
| `scale-catalog.json` | Las 50 escalas del catálogo (4 familias heptatónicas × 7 modos, 5 simétricas, 7 Messiaen, 4 pentatónicas/blues/cromática, 6 exóticas y bebop), cada grado como `[steps, semitones]` y como fórmula de texto | Sección 5 |
| `chord-formulas.json` | Catálogo de acordes básicos: fórmula de intervalos + símbolo de cifrado | Sección 5 |
| `chord-shapes.json` | Tabla de distancias en semitonos → calidad (construcción e identificación de acordes) + los dos cifrados (americano/latino) | Secciones 6, 8 |
| `progression-grammar.json` | Gramática de grados tipo iReal Pro: tabla de sufijos mayúscula/minúscula, mapeo a fórmulas de acorde | Sección 13 |
| `top-progressions.json` | Corpus empírico de jazz: progresiones/categorías/grados/tonalidades más frecuentes | Sección 16 |
| `triadas-juego.json` | Tríadas por tonalidad y qué grados/calidades valen en cada tramo del juego `Juegos/triadfall` (las 12 tonalidades mayores del círculo de quintas, con su campo armónico, y la progresión del juego I → V → IV → vi → ii → iii → vii°; borrador pendiente de revisión, generado y verificado en `Juegos/triadfall/pruebas/`). No define teoría nueva: nombra lo de las secciones 6 y 14 y las fórmulas de `chord-formulas.json` | Secciones 6, 14 |

## 18. Mantenimiento

Este documento es un **snapshot manual**, no generado automáticamente — consistente con el principio "nunca sobreingenierizar" del proyecto original. Si el motor de origen cambia de forma que afecte alguna fórmula, tabla o caso de control documentado acá, hay que actualizar este documento a mano, contrastando contra el código fuente y sus pruebas — no existe ningún mecanismo que los mantenga sincronizados solos.

Referencia de origen: `src/music/` de APP_CIRCULOS, commit `1a709bb` (30/08/2026). Ver `CLAUDE.md` de esta carpeta.
