# claude_tonnetz2d.md — la app "Plano": qué es y qué hace

Documento de concepto. Acá está **qué es** la app, **de dónde sale su geometría** y **qué hace**. El paso a paso para construirla está en `plan_tonnetz2d.md`, en esta misma carpeta.

**Fecha:** 30/08/2026. **Estado:** concepto cerrado, sin código escrito. Revisado dos veces el mismo día: primero pasó de "submodo del Modo Tonnetz" a "app aparte del launcher, dentro del repo de QUINT"; después, al sacar `tonnetzmodeon/` del repo de QUINT y subirlo a `APPS NUEVAS/`, pasó a ser **un proyecto totalmente independiente** — hermano de `CIRCULOS/` (QUINT), no una carpeta adentro. Ver la nota de abajo y `CLAUDE.md` de esta carpeta.

---

## Nota de arquitectura — proyecto independiente, hermano de QUINT

Dos revisiones el mismo día, cada una alejando más a Plano de vivir "adentro" de algo:

1. **Primera revisión**: de submodo del `PanelMode` "Tonnetz" a app aparte, pero todavía dentro del repo de QUINT (`src/tonnetz2d/`). Motivo: ninguna pieza que Plano necesita es de las que gobiernan el Toro —`TonnetzState.ts`, `PanelModeState.ts`, `RingSvg.tsx`/`DiagramCanvas.tsx`, `useTonnetz.ts`—, así que forzar un sub-selector ahí adentro era fricción sin beneficio real.
2. **Segunda revisión**: de "carpeta aparte dentro de QUINT" a **proyecto propio**, en `APPS NUEVAS/TONNETZ_PLANO/`, hermano de `APPS NUEVAS/CIRCULOS/` (QUINT) y de las demás apps del portfolio (`JAZZ_MACHETE_MODAL/`, `AFINADOR_RACK/`, etc.). Motivo: el usuario define la arquitectura real del conjunto — cada app es un proyecto independiente, con un portal liviano (`APPS_HOME/`) que las lista y las lanza, no un monolito React con vistas internas.

La consecuencia práctica de la segunda revisión: Plano **ya no puede importar código de QUINT** (son repos/proyectos separados). Lo que antes era "reuso directo de `music/`" pasa a ser **reimplementación siguiendo el motor exportado** — `MOTOR_TEORIA/`, la carpeta hermana que ya existe justo para esto: una especificación en prosa + tablas JSON, pensada desde el principio para que "cualquier IA/dev lo reimplemente en otro lenguaje o proyecto sin leer el código TS" (`MOTOR_TEORIA/CLAUDE.md`). Ver la sección "Cómo se monta" más abajo — es la que más cambió con esta revisión.

**El toro y el plano siguen siendo la misma retícula con dos presentaciones**, eso no cambió — lo que cambió es dónde vive cada código: el toro adentro de QUINT (Modo Tonnetz, sin tocar), el plano como proyecto propio en `TONNETZ_PLANO/`, listado desde `APPS_HOME/`.

En el código el sufijo sigue siendo `2d` en los nombres de archivo (`tonnetz2d.ts`) — ya no evita ninguna colisión real (Plano vive en su propio repo), pero se mantiene por continuidad con este documento y porque distingue con claridad "la malla del plano" de "la malla del toro" en la prosa. En la UI la app se llama **Plano**, botón del portal (`APPS_HOME/`) al lado de **QUINT** y **Machete Modal**.

---

## En una frase

Una app propia, listada desde el portal (`APPS_HOME/`), que dibuja la retícula de Euler desplegada en el plano —infinita, con paneo y zoom, en vez de enrollada en cuatro anillos— y convierte un catálogo de acordes, escalas y modos (reimplementado a partir de `MOTOR_TEORIA/`) en **formas geométricas** que se previsualizan al pasar el mouse, se fijan con clic, se arrastran para transponer y se encadenan en progresiones. Solo visual, como el resto de las apps del portfolio.

## De dónde sale

De la lámina **TONNETZ** de goodmoodgroup (2020) que trajo el usuario: un póster con la retícula triangular en el centro, el catálogo de acordes a la izquierda, el de escalas a la derecha y los siete modos abajo, cada uno dibujado como una figura sobre la malla.

La lámina es **material de consulta**, mismo criterio que tuvo `CIRCULOS/newmodes/tonnetz/rueda_armonica.jpg` para el Modo Tonnetz circular y las imágenes de `a_eliminar/REFES/` para el resto de QUINT: se mira para verificar **qué nota va dónde y qué forma tiene cada acorde**, no para copiar cómo se ve. La paleta, la tipografía y los rótulos salen del motor reimplementado y de una estética propia inspirada en la de QUINT (ver "Cómo se monta"), no del póster.

**Esto no reemplaza al Modo Tonnetz que ya existe dentro de QUINT.** El toro y el plano son la misma retícula con dos presentaciones, y las dos enseñan cosas distintas: el toro muestra que la malla **se cierra** —Do aparece cuatro veces, la ventana de tonalidad gira en vez de recalcularse—; el plano muestra que las formas de los acordes **son invariantes** —la misma figura, arrastrada a cualquier lado, es el mismo acorde en otra fundamental—. Ninguna de las dos cosas se ve bien en la otra presentación, y por eso conviene que sean dos experiencias separadas, no una comprimida adentro de la otra.

---

## El modelo geométrico

### Cómo se dedujo

No de memoria: **midiendo la lámina**. Se recortó la región central del PNG, se amplió 4× y se leyeron las coordenadas de los nodos fila por fila. Lo que se lee:

| Fila | Nodos, de izquierda a derecha |
|---|---|
| 1 | E · B · F♯ · C♯ · G♯ · D♯ · A♯ |
| 2 | G♯ · D♯ · A♯ · F · C · G |
| 3 | F · C · G · D · A · E · B |
| 4 | A · E · B · F♯ · C♯ · G♯ |
| 5 | F♯ · C♯ · G♯ · D♯ · A♯ · F · C |

Dos hechos medidos, no supuestos:

1. **Dentro de cada fila el paso es de 7 semitonos** (5ª justa): `E → B → F♯ → C♯ …`.
2. **Cada fila está corrida media celda a la derecha respecto de la de arriba.** El paso horizontal entre nodos vecinos mide ~245 px y el corrimiento entre filas ~125 px, la mitad. Por eso cada nodo tiene **dos** vecinos en la fila de arriba y **dos** en la de abajo, no uno.

De ahí salen las diagonales, verificadas nodo por nodo:

- `G♯` (fila 2) está debajo y a la derecha de `E` (fila 1): **E → G♯ = +4 semitones, 3ª Mayor.**
- El mismo `G♯` está debajo y a la izquierda de `B` (fila 1): **B → G♯ = −3 semitones, 3ª menor.**
- Se repite entre las filas 2 y 3: `G♯ → C = +4` (abajo-derecha), `G♯ → F = −3` (abajo-izquierda).

### El modelo, cerrado

```
nota(i, j) = origen  +  i · 5ª justa  +  j · 3ª Mayor          (mod 12 en la escritura)

    i ∈ ℤ   columna, eje horizontal
    j ∈ ℤ   fila, eje que baja hacia la derecha

pantalla:   x = i · W  +  j · (W / 2)
            y = j · H
```

Las **tres direcciones canónicas** del Tonnetz, que son las tres familias de aristas de la malla:

| Dirección en pantalla | Paso en índices | Intervalo | Semitonos |
|---|---|---|---|
| Horizontal → | `(i+1, j)` | 5ª justa arriba | +7 |
| Abajo-derecha ↘ | `(i, j+1)` | 3ª Mayor arriba | +4 |
| Arriba-derecha ↗ | `(i+1, j−1)` | 3ª menor arriba | +3 |

Los seis vecinos de cualquier nodo (las tres de arriba y sus inversas) son **los seis intervalos consonantes** — el mismo hecho que ya sostiene al Modo Tonnetz circular dentro de QUINT, ver `../CIRCULOS/docs/claude_tonnetz.md`.

### Los dos triángulos

Cada arista horizontal (una 5ª justa) es el lado compartido de dos triángulos:

| Triángulo | Vértices | Desde C | Acorde |
|---|---|---|---|
| Apunta **arriba** ▲ | `(i,j)` · `(i+1,j)` · `(i+1,j−1)` | C · G · D♯ | **menor** (0-3-7) |
| Apunta **abajo** ▼ | `(i,j)` · `(i+1,j)` · `(i,j+1)` | C · G · E | **Mayor** (0-4-7) |

**Verificado contra la lámina**, que rotula los triángulos por dentro: la `c` roja minúscula cae en el triángulo de vértices C, G y D♯; la `C` azul mayúscula en el de C, G y E. Igual con `a` entre A, E y C, y `A` entre A, E y C♯.

Esto fija dos convenciones de la lámina que la app hereda:

- **Minúscula roja = acorde menor, Mayúscula azul = acorde Mayor.** Los colores salen del tema de QUINT (naranja de acento sobre fondo oscuro), pero la distinción mayúscula/minúscula es la misma que ya usa `romanNumeral()` en `music/collections/triads.ts` para los grados.
- **El triángulo que apunta arriba es el menor**, al revés de la mayoría de las láminas publicadas. No es un error: es consecuencia de que acá el eje de 3ª Mayor **baja** hacia la derecha. Si en algún momento se quisiera la orientación más común basta invertir el signo de `j` — es un solo cambio en la función de posición, no en el modelo.

### La celda unidad y por qué el plano es infinito

Como `nota(i,j) ≡ 7i + 4j (mod 12)`, hay exactamente **12 clases de nota** y el patrón se repite: `(i+4, j)` y `(i, j+3)` devuelven la misma nota. La lámina lo dice con todas las letras —*"the shadowed parallelogram represents the unit cell, the block of notes that is repeated infinitely in both directions of the plane"*— y sombrea un paralelogramo de **12 nodos**.

De ahí la decisión de retícula tomada con el usuario: **plano infinito con paneo y zoom**, no una lámina acotada. El usuario nunca llega a un borde; la malla se genera por procedimiento a partir del rectángulo visible. Que la misma nota aparezca muchas veces no es un defecto a esconder: es lo que hace que las formas de acorde sean invariantes y que una progresión se pueda dibujar como un camino continuo.

---

## Qué hace la app

### 1. La trama

La retícula con los nodos y las líneas de consonancia, **prendibles por familia** —quintas, 3ª menores, 3ª Mayores—, mismo concepto que los tres interruptores que ya tiene `TonnetzControl.tsx` para el toro dentro de QUINT (no el mismo componente: Plano tiene el suyo propio, ver `plan_tonnetz2d.md`). Es la respuesta visual a *"¿qué notas suenan bien con cuál?"*.

### 2. El catálogo de figuras

Lo que en la lámina está a los costados: cada acorde y cada escala es un **conjunto de desplazamientos `(Δi, Δj)`** respecto de la fundamental. Un acorde Mayor es siempre el mismo triángulo; una pentatónica menor es siempre la misma tira. Esa invariancia **es** el contenido didáctico del plano.

El catálogo se navega en el panel, agrupado como en la lámina: **Acordes** (tríadas, cuatríadas, suspendidos, aumentados, disminuidos), **Escalas**, **Modos** (los siete, con sus grados romanos).

### 3. Las cuatro interacciones — las cuatro pedidas por el usuario

| Interacción | Qué hace |
|---|---|
| **Hover = previsualización, clic = fija** | Con una figura elegida en el catálogo, pasar el mouse por un nodo la dibuja en tiempo real usando ese nodo como fundamental, y se borra al salir. El clic la deja fijada; se pueden acumular varias. Es el mismo gesto que ya tiene QUINT en los anillos. |
| **Selección libre → la app nombra** | Cliquear nodos sueltos, sin elegir nada del catálogo, y que el motor diga qué acorde forman. **Esto ya está resuelto en el repo**: `identifyChordName()` en `music/collections/identifyChord.ts` prueba cada nota como fundamental y devuelve todas las lecturas válidas (*"Fam6 / Rem7♭5"*), que es exactamente la respuesta honesta. |
| **Figura arrastrable** | Una vez fijada, la figura se arrastra por la malla. Como la forma es invariante por traslación, arrastrarla **transpone** el acorde sin recalcular geometría: solo cambia `(i,j)` y se vuelve a leer la nota. Es la demostración visual de por qué la retícula existe. |
| **Recorridos y progresiones** | Cliquear triángulos sucesivos dibuja el camino entre ellos. Cuando dos triángulos consecutivos comparten un lado, el movimiento es una de las tres transformaciones neo-riemannianas y se rotula como tal. |

### 4. Las transformaciones P, L y R

En el Modo Tonnetz circular de QUINT quedaron explícitamente **afuera del plan** (`../CIRCULOS/docs/claude_tonnetz.md`, "Qué no le corresponde": *"Queda explícitamente afuera de este plan... las transformaciones neo-riemannianas P/L/R —que sobre esta malla son un movimiento de un solo vértice—"*). **El plano es donde entran**, porque acá se ven: cada una voltea el triángulo sobre uno de sus lados y mueve **un solo vértice**.

| Operación | Fórmula (mod 12) | Sobre la malla | Ejemplo |
|---|---|---|---|
| **P** — paralela | `[x, x+4, x+7] ↔ [x, x+3, x+7]` | Voltea sobre el lado de 5ª (horizontal) | C ↔ Cm |
| **R** — relativa | `[x, x+4, x+7] ↔ [x, x+4, x+9]` | Voltea sobre el lado de 3ª Mayor | C ↔ Am |
| **L** — *leading tone* | `[x, x+4, x+7] ↔ [x−1, x+4, x+7]` | Voltea sobre el lado de 3ª menor | C ↔ Em |

Son la conducción de voces más económica que existe entre dos tríadas, y verlo como un triángulo que se da vuelta sobre un lado es precisamente el tipo de cosa para la que esta app existe.

### 5. La tonalidad

Un botón **Tonalidad**, propio de Plano (no el `KeyState` transversal de QUINT — Plano no vive adentro de QUINT, así que no lo hereda gratis; ver "Cómo se monta" abajo), ilumina en el plano el bloque de nodos de la tonalidad activa y pone los **grados romanos** sobre sus triángulos diatónicos, con `romanNumeralsOf()` y `diatonicChords()`, que ya existen en `music/harmony/`. Los seis acordes consonantes de una tonalidad Mayor (I, ii, iii, IV, V, vi) forman un bloque contiguo; el vii° queda afuera, que es el mismo hecho que ya documenta `../CIRCULOS/docs/claude_tonnetz.md` para el toro.

---

## Escritura de las notas: la decisión enarmónica

Este es el punto delicado del plano, y hay que decidirlo antes de escribir código.

El Tonnetz de Euler es una retícula de quintas y terceras **reales**: en afinación justa, `C` y `B♯` no son el mismo sonido y ocupan nodos distintos. En temperamento igual sí lo son, y la malla se cierra. QUINT trabaja en temperamento igual —el modelo `{ letter, accidental }` de `music/notes/note.ts` es justamente lo que permite escribir bien `Mi♯ 5ª dism.` en Fa♯ mayor— pero en un plano **infinito** la escritura literal se degrada rápido: encadenar `transpose()` desde el origen acumula alteraciones y a diez columnas de distancia aparecen dobles y triples sostenidos. Es el mismo fenómeno que la Fase T0 del Modo Tonnetz circular ya encontró y documentó (`Do → Mi♭ → Sol♭ → Si♭♭`, no `La`).

**Dos políticas, y el motor ya tiene el mecanismo para las dos** — `SpellingPolicy` en `music/generator/generateRing.ts` es `'literal' | 'simplify' | 'simplify-when-extreme'`, y `applySpelling()` la aplica:

| Política | Qué hace | Cuándo |
|---|---|---|
| **Convencional** *(por defecto)* | Cada nodo se escribe con una de las 12 notas convencionales, según un interruptor Sostenidos/Bemoles propio de Plano (mismo criterio que `RingState.preferSharps` de QUINT, pero como estado propio, no compartido). Es lo que hace la lámina, que usa sostenidos en todo el plano. | Uso normal. Es lo legible. |
| **Literal** *(opcional)* | Se transporta de verdad desde el origen y se deja lo que salga, dobles sostenidos incluidos. | Para mostrar por qué la retícula "se cierra" y qué se pierde al cerrarla. Es un contenido didáctico en sí mismo. |

`isConventional()` y `MAX_CONVENTIONAL_ACCIDENTAL` (en `note.ts`) son las que deciden cuándo una escritura se fue de rango. **Por defecto va Convencional**, y Literal queda como interruptor, no como comportamiento sorpresa.

---

## Cómo se monta sobre el motor exportado (`MOTOR_TEORIA/`)

Plano **no trae motor propio de teoría musical**, pero tampoco importa el de QUINT — son proyectos separados. Reimplementa el motor que necesita **siguiendo la especificación de `MOTOR_TEORIA/motor-teoria-musical.md`** (prosa + pseudocódigo, escrita justamente para esto) y sus tablas en `MOTOR_TEORIA/data/*.json` (intervalos, catálogo de escalas, fórmulas de acorde, shapes de identificación) — copiadas o leídas directo, sin transcribir a mano. Es una reimplementación chica: la mayoría de lo que Plano necesita son un puñado de funciones puras (transponer, nombrar, identificar), no todo el motor de QUINT.

| Lo que Plano necesita | Qué sección de `MOTOR_TEORIA/motor-teoria-musical.md` lo especifica |
|---|---|
| Modelo de nota que escriba bien | Sección 3 — `Note = { letter, accidental }`, `pitchClass()`, `isEnharmonic()`, `isConventional()` |
| Transportar por un intervalo | Sección 4 — `transpose()`, `intervalBetween()` |
| Los intervalos de los tres ejes | Sección 4 y `data/intervals.json` — 5ª justa, 3ª Mayor, 3ª menor |
| Nombrar un acorde | Sección 8 — `chordName(root, quality, notation)`, tabla de sufijos en `data/chord-shapes.json` |
| **Nombrar un conjunto de notas sin fundamental conocida** | Sección 8 — `identifyChord()`/`identifyChordName()`, tabla de shapes en `data/chord-shapes.json` |
| Catálogo de acordes | `data/chord-formulas.json` — ya trae los 15 menos `sus2` (ver más abajo, "Lo que hay que agregar") |
| Catálogo de escalas y modos | `data/scale-catalog.json` — ya trae las 40 de QUINT; **faltan las 8 de la lámina** (ver más abajo) |
| Construir una escala sobre una tónica | Sección 5 — `buildScale(tonic, formula)` |
| Tonalidad, grados y acordes diatónicos | Sección 6 — `romanNumeralsOf()`, `arabicNumeralsOf()`, `diatonicChords()` |
| Tríadas y números romanos | Sección 6 — `triadQuality()`, `romanNumeral()`, `qualitySuffix()` |
| Notación americana / latina | Sección 3 — `Notation`, `noteName()` |

**Verificación cruzada, no solo copia**: los casos de control de la Sección 14 de `motor-teoria-musical.md` (el "golden set") sirven para probar la reimplementación de Plano contra los mismos resultados exactos que ya vale QUINT — mismo criterio que usaría cualquier otra app que reuse este motor exportado.

### Chrome — estética propia, inspirada en QUINT, sin importar sus componentes

Al ser proyecto aparte, Plano tampoco importa `components/shell/Panel.tsx` ni ningún `.tsx` de QUINT. Lo que sí conviene llevarse, copiado, no importado:

| Lo que Plano necesita | De dónde lo copia |
|---|---|
| Colores | Los mismos valores de los tokens de `CIRCULOS/src/index.css` (`--color-ink #0b0f19`, `--color-surface #1b1f2b`, `--color-accent #ff7a1a`, etc.) — se copian los **valores**, en el `index.css` propio de Plano; no hay forma de "importar" un archivo CSS de otro proyecto sin un paquete compartido, que no existe todavía. |
| Tarjetas, chips, botones segmentados | El **patrón visual** (tarjeta con borde `surface-2`, chip chico, segmentado tipo pill) — Plano escribe sus propios componentes livianos, mirando `Panel.tsx`/`panelChip.ts` de QUINT como referencia de estilo, no como código a importar. |
| Gestos de pan/zoom | El **patrón** (agrupar eventos de mouse con `requestAnimationFrame`, que ya usa `useDiagramGestures.ts` de QUINT) — Plano escribe el suyo, con sus propias constantes de zoom mínimo/máximo, calibradas para un plano infinito, no para un anillo. |
| Exportar imagen | Función propia, pensada desde el origen para una relación de aspecto libre (no cuadrada) — QUINT exporta a un lienzo cuadrado fijo porque su contenido es un círculo centrado; Plano no tiene ese problema porque nunca compartió el código. |
| Guardar y cargar | Documento propio, en su propia clave de `localStorage`, con su propio esquema — no hay `DiagramDoc` que reusar ni romper. |
| Pantalla de verificación | Propia de Plano — tablas contrastadas contra la lámina, mismo espíritu que la de QUINT, implementación separada desde el día uno. |

**Si en algún momento conviene un kit de estilo compartido de verdad** (no solo copiar valores) — por ejemplo si sale una tercera o cuarta app con la misma estética — ahí valdría la pena un paquete npm publicado o un monorepo con `workspaces`. No hace falta para esto: es una decisión para cuando haga falta, no una que se toma de antemano (regla 4 del `CLAUDE.md` raíz de QUINT: nunca sobreingenierizar).

**Lo que no existe todavía y hay que escribir, sin importar la arquitectura:** la geometría del plano (posición de un nodo, culling por rectángulo visible), las formas de acorde y escala como conjuntos de `(Δi, Δj)`, el catálogo de formas que la lámina tiene y `MOTOR_TEORIA/` todavía no, el arrastre de figuras, el camino de progresiones y las tres transformaciones P/L/R.

### El punto no trivial: una figura tiene muchas representaciones

Como `7i + 4j ≡ n (mod 12)`, **cada nota de un acorde se puede colocar en infinitos nodos de la malla**. La 3ª Mayor de C está en `E` en `(0,1)`, pero también en `(3,−1)`, `(−1,4)`… La "forma" de un acorde no es un dato dado: es **la representación más compacta** de su conjunto de intervalos.

Por eso la app necesita una función que, dada una fórmula de intervalos en semitonos, devuelva las coordenadas `(Δi, Δj)` que minimizan el diámetro de la figura. Es una búsqueda chica —cada intervalo tiene una sola solución dentro de una ventana de `i ∈ [−4,4]`, `j ∈ [−3,3]`— y se puede **precalcular una vez** por acorde y por escala. No es un detalle de implementación: si esto se resuelve mal, una pentatónica sale desparramada por medio plano y la lámina que el usuario quiere reproducir no aparece nunca.

**La lámina es el criterio de verificación**: dibuja las 15 formas de acorde y las 12 de escala. Si el algoritmo devuelve otra figura para alguna, el algoritmo está mal.

---

## Lo que hay que agregar al motor exportado (`MOTOR_TEORIA/`)

Auditado contra `MOTOR_TEORIA/data/*.json`: de las figuras que dibuja la lámina, **al motor exportado le faltan estas**. Es la pieza que conviene actualizar **en paralelo, en dos lugares**: primero en `CIRCULOS/src/music/` (la fuente de verdad ejecutable, que sigue beneficiándose de tenerlas — aparecen solas en "Cargar escala" de QUINT), y después re-sincronizar el snapshot de `MOTOR_TEORIA/data/*.json` con lo nuevo (`MOTOR_TEORIA/CLAUDE.md`, "Cómo se mantiene" — es un snapshot manual, no se actualiza solo). Plano reimplementa desde el snapshot ya actualizado, no desde QUINT directo.

**Acordes** — `chord-formulas.json` ya cubre catorce de las quince de la lámina: Mayor, menor, disminuida, aumentada, 7, Maj7, m7, mMaj7, Maj6, m6, dim7, dimMaj7, m7♭5, Maj7♯5 y sus4. **Falta `sus2`** (0-2-7). En QUINT, no se agrega directo a la lista `CHORDS` de `music/collections/chords.ts` (esa alimenta el desplegable "Cargar acorde" existente); va en su propio export, mismo criterio que ya usa el repo con `fourNoteChords.ts`. En el snapshot exportado, se suma como una entrada más de `chord-formulas.json`.

**Escalas** — `scale-catalog.json` tiene las 40 de QUINT (4 familias heptatónicas × 7 modos, simétricas, Messiaen). **No tiene ninguna de estas ocho, que la lámina sí trae**: pentatónica menor, pentatónica Mayor, blues, húngara menor, húngara Mayor, española heptatónica, flamenca, enigmática.

Las fórmulas de esas escalas **no se escriben de memoria**: la regla 9 del `CLAUDE.md` raíz de QUINT pide verificarlas contra fuente antes de implementarlas, y acá hay dos fuentes independientes disponibles —la propia lámina, que las dibuja nota por nota sobre la malla, y una referencia de teoría— que tienen que coincidir. Ver `plan_tonnetz2d.md`, Fase T2D-1.

Un matiz, propio de que las pentatónicas y la blues no son heptatónicas: `modesOf()` (en QUINT, `music/collections/catalog/modes.ts`) genera modos rotando una escala madre y **solo vale para escalas de 7 notas**, donde cada grado usa una letra distinta. Las pentatónicas (5 notas) y la blues (6, con la "blue note") no entran ahí sin revisar antes si su escritura por rotación sigue siendo válida letra por letra — puede que necesiten escritura a mano, como ya tienen las simétricas y Messiaen en QUINT, por la misma razón. Se decide en la Fase T2D-1, no antes.

---

## Cómo se integra al portfolio

Se desarrolla como un proyecto propio, hermano de QUINT y de Machete Modal, dentro de `APPS NUEVAS/`. Concretamente:

1. **Vive en su propia carpeta desde el minuto uno** — `TONNETZ_PLANO/src/` (o el nombre que tome el scaffold del proyecto: React + TypeScript + Vite + Tailwind, mismo stack que QUINT, por consistencia, no por dependencia técnica), separada en lógica sin React (`lattice/`, `shapes/`) y componentes con React (`components/`), mismo espíritu que la separación `music/`/`diagram/`/`components/` de QUINT, con su `CLAUDE.md`.
2. **No comparte build ni `node_modules` con QUINT.** Cada proyecto instala lo suyo. El motor de teoría se reimplementa desde `../../MOTOR_TEORIA/` (ver arriba), no se importa.
3. **Se accede desde el portal** (`APPS NUEVAS/APPS_HOME/`): un botón más, al lado de QUINT y Machete Modal. Mientras se construye, puede figurar como "Próximamente" — ver `APPS_HOME/plan.md`.
4. **No es un submodo de nada, ni vive adentro de ningún otro proyecto.** El Modo Tonnetz de QUINT (el Toro) sigue exactamente igual, sin tocarse; Plano es su propia pantalla completa, con su propio shell simple, estética propia inspirada en QUINT.

---

## Qué no le corresponde

**No hace audio.** Es una decisión cerrada de todo el proyecto (`CLAUDE.md` raíz, "Decisiones cerradas") y el usuario la confirmó para esta app.

**No trae generador de anillo, ni Desplegar, ni Polígono, ni las Funciones tonales de QUINT.** La retícula es su propia respuesta; los triángulos ya son el polígono. Esos controles son del anillo circular de QUINT y no tienen equivalente directo acá.

**No reemplaza al Toro.** El Modo Tonnetz circular, con sus dos giros, la ventana giratoria y los arpegios numerados, sigue viviendo adentro de QUINT, sin tocarse.

**No hereda gratis lo transversal de QUINT** (Tonalidad, Notación, Sostenidos/Bemoles): al ser proyecto aparte, Plano necesita sus propios controles chicos para eso, reimplementando la lógica desde `MOTOR_TEORIA/` pero sin compartir ningún estado con QUINT. Es la contrapartida de haber elegido "proyecto propio" en vez de "vivir adentro de QUINT", y se acepta a cambio de cero riesgo de romper nada existente.

**Queda afuera de este plan, anotado para después:** los ejes de Bartók, los *Coltrane changes* sobre la malla, las cuatríadas de séptima como tetraedros del dual (Cannas & Andreatta describen la construcción), el *Chicken-wire torus* dibujado como grafo de acordes, y la exportación del plano como lámina imprimible tamaño póster.

---

## Riesgos anotados

| # | Riesgo | Mitigación |
|---|---|---|
| 1 | **La forma canónica sale mal** y las figuras se desparraman. | Fase bloqueante T2D-1, en tabla, contrastada figura por figura contra la lámina antes de dibujar nada. |
| 2 | **Rendimiento del plano infinito.** Un zoom lejano puede pedir miles de nodos y aristas. | Culling por rectángulo visible desde la primera fase; una sola `<path>` por familia de aristas; tope de nodos visibles que fuerza el zoom mínimo. |
| 3 | **Escritura enarmónica confusa** lejos del origen. | Convencional por defecto; Literal como interruptor explícito. Ver arriba. |
| 4 | **Colisión de nombres con el modo existente.** Dos conceptos de "Tonnetz" en el portfolio (el Toro adentro de QUINT, el Plano como proyecto propio). | Sufijo `2d` en los archivos nuevos y en los dos documentos; en la UI, "Tonnetz" (dentro de QUINT) vs. "Plano" (botón propio del portal) — nombres claramente distintos, no una variante del mismo. |
| 5 | **Las 8 escalas nuevas + `sus2` viven en dos lugares** (`CIRCULOS/src/music/` y el snapshot `MOTOR_TEORIA/`) **y se pueden desincronizar.** | Verificación contra dos fuentes (regla 9) antes de escribir nada, una sola vez, en QUINT; re-sincronizar `MOTOR_TEORIA/data/*.json` en el mismo paso, no después. `sus2` en su propio archivo en QUINT, no en `CHORDS`. |
| 6 | **La reimplementación de Plano se desvía silenciosamente de `MOTOR_TEORIA/`** con el tiempo (dos codebases, mismo motor). | Los casos de control de la Sección 14 de `motor-teoria-musical.md` sirven de prueba de regresión para la reimplementación de Plano, igual que para QUINT. |

Los riesgos de calibración de zoom/pan compartida y de exportación cuadrada compartida que tenían las versiones anteriores de este documento ("submodo dentro de QUINT") **ya no aplican**: al ser un proyecto totalmente aparte, con su propio hook de gestos y su propia función de export desde el primer commit, no hay ningún archivo de QUINT que proteger.

---

## Fuentes

Sobre el Tonnetz y las transformaciones:

- Sonia Cannas y Moreno Andreatta, **"A Generalized Dual of the Tonnetz for Seventh Chords"**, *Proceedings of Bridges 2018*, pp. 301–308 ([HAL: hal-02021946](https://hal.science/hal-02021946v1)). Copia local en `TONNETZ_PLANO/referencias/Cannas_Andreatta_Bridges2018.pdf` (copiada acá el 30/08/2026 desde `CIRCULOS/newmodes/tonnetz/`, al independizar el proyecto — Plano ya no depende de la carpeta de QUINT para su propio material de consulta). Es la fuente que QUINT ya usó para verificar el origen del Tonnetz, la definición de las tríadas como triángulos y las fórmulas de P, L y R — y ahora también la fuente propia de Plano.
- Euler, *Tentamen novae theoriae musicae* (1739) — origen de la retícula.
- Hugo Riemann (fines del s. XIX) — quien la desarrolla.
- [Tonnetz — Wikipedia](https://en.wikipedia.org/wiki/Tonnetz) y [Neo-Riemannian Triadic Progressions — Open Music Theory](https://viva.pressbooks.pub/openmusictheory/chapter/neo-riemannian-triadic-progressions/) — contraste de la convención de ejes del plano y de P/L/R.

Sobre la lámina:

- **TONNETZ**, goodmoodgroup, 2020 — la imagen que trajo el usuario. **Todavía no está guardada** — falta subirla a `TONNETZ_PLANO/referencias/tonnetz_goodmoodgroup.png` antes de poder cerrar la Fase T2D-0/T2D-1 de `plan_tonnetz2d.md`. De ella salen, medidas y no supuestas: la orientación de los tres ejes, el corrimiento de media celda entre filas, la asignación mayúscula/minúscula a Mayor/menor, la celda unidad de 12 nodos, y el catálogo de 15 acordes y 12 escalas a verificar.
- **Antes de publicar nada** conviene revisar los términos de uso de la lámina. Para el desarrollo interno esto no cambia nada —la retícula de Euler es de dominio público y los rótulos salen del motor, no del póster—, pero conviene tenerlo resuelto antes de que la app salga a la web.

---

## Documentos relacionados

- `plan_tonnetz2d.md` (esta misma carpeta) — el paso a paso de esta app.
- `../../MOTOR_TEORIA/motor-teoria-musical.md` — el motor de teoría que Plano reimplementa. **Prerrequisito de lectura** para cualquier fase que toque teoría.
- `../APPS_HOME/` — el portal desde donde se accede a Plano, a QUINT y a las demás apps.
- `../CIRCULOS/docs/claude_tonnetz.md` y `../CIRCULOS/docs/plan_tonnetz.md` — el Modo Tonnetz circular (el Toro) de QUINT, terminado el 28/08/2026. **Leerlos primero**: acá se da por sabido el modelo de celdas, las tríadas como triángulos, y el criterio de verificación contra imagen.
- `../JAZZ_MACHETE_MODAL/` (o donde termine viviendo su plan) — el precedente de arquitectura: otra app del portal, mismo patrón de proyecto independiente que reusa el motor exportado.
- `../CIRCULOS/CLAUDE.md` — las reglas de trabajo de QUINT (fases, criterio de éxito ~80%, verificación de teoría contra fuente), que este plan sigue sin excepciones aunque ya no viva en ese repo.
