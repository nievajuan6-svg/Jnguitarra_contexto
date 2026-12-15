---
estado: borrador (para implementar; lo marcado en §6 lo decide Juan)
actualizado: 2026-12-14
---
# Banco de preguntas v3 del Desafío de nivel: más corto y con sentido

Base: lo que dijo Juan el 14/12 (manda sobre todo), las decisiones del desarrollador (sin preguntas de tocar con tiempo, una sola autopercepción, 3 de necesidades, D2 solo con folclore) y la lectura del §7 de este documento. Las muestras del banco actual se sacaron corriendo los generadores con Node (400 semillas por nivel).

## 1. Diagnóstico de lo que hay

### 1.1 D6 «¿Qué acordes van juntos?» no mide armonía

| Qué pregunta hoy (`d6.js`, `eAcordesJuntos`) | Problema |
|---|---|
| «¿Qué acordes van juntos?» · opciones `C · F · G` / `Ab · F · G` / `Gb · F · Db` / `B · F · G` | No dice en qué tonalidad, ni para qué «juntos» (¿una canción?, ¿un campo?, ¿una cadencia?). Se responde por descarte de lo raro, no pensando |
| Dice medir «nivel 1 de armonía funcional» | Mide si el I, IV y V de una tonalidad natural «suenan a conocidos». No hay grado, ni función, ni canción: justo lo que Juan pone en el centro |
| Los distractores son acordes de otras tonalidades al azar | `Gb · F · Db` o `D · Eb · Db` no los escribiría nadie; la correcta se delata por ser la única «normal» |
| `eIntruso` (mismo nivel) | Escribe `A#`, `D#`, `G#` como acordes ajenos a Re, La o Mi mayor (ver 1.3) |

**Qué hace Juan en cambio** (transcripción de Armonía Aplicada, clase 2, min 44 a 46; banco de preguntas n.º 65, 67 y 71; `NOTACION_Y_NOMBRES.md`):
- Parte de una canción (Jangadero, Del cerro vengo bajando) y cuenta las letras de la escala: «el La menor, ¿qué grado es? Do re mi fa sol la: el sexto grado».
- Usa los grados para **pasar la canción de tonalidad**: «primer grado, sexto grado y cuarto grado… cuando lo paso a Re mayor tengo el sexto de Re, Si, y lo hago menor porque ya me acuerdo que el sexto grado es menor». El motivo que da: «si te dicen bajame la canción».
- Funciones: tónica (I, III, VI), subdominante (II, IV), dominante (V, VII). «El V pide volver a casa (I)» (su corrección al test viejo).
- Cadencias: conclusivas (V–I, IV–I, II–V–I) y suspensivas (V–IV, II–V–III). No usa «rota» ni «semicadencia».
- Dominantes secundarios: V7/II, «cadena de dominantes».

Conclusión: la pregunta de armonía tiene que partir de una tonalidad nombrada y una situación de guitarra (una canción, transportar, resolver), y preguntar por el grado o la función.

### 1.2 Ritmo: qué preguntas son extrañas y por qué

| Ítem | Por qué no sirve |
|---|---|
| D1 entero y D2.3 / D3.2-3 «golpes» (tocar la pantalla a tempo) | Con internet lento o Bluetooth se corre el audio; mide la pantalla, no la mano. Se borran (decidido) |
| D3 «¿Cómo se llama este ritmo?» con opciones como «semicorchea, silencio de semicorchea y dos semicorcheas + sextillo de semicorcheas» | Nadie nombra así un ritmo, Juan tampoco. Mide vocabulario y paciencia para leer frases largas (más de 15 s). Leer ritmo es **relacionar lo escrito con lo que suena** |
| D2.4 «Escuchá dónde cae el acento. ¿Cómo va el compás? Siempre igual / Va cambiando» | Es un clic con acentos, sin bombo ni guitarra; «va cambiando» no es una idea de clase. La birritmia de Juan se siente tocando la chacarera, no con un clic abstracto |
| D2.2 grilla de 24 casillas (aro + parche, 12 cada una) para zamba en semicorcheas | Demasiado larga para una pantalla; en 6/8 con 12 casillas se tarda más de 15 s |
| D2.1 zamba o chacarera con el tempo igualado a propósito | Lo correcto para no delatar, pero suena artificial: en una peña la chacarera se reconoce también por su andar |
| Sonido del bombo sintético | Juan: «espantoso». Va el grabado por él: `BOMBO/recursos/bombo-agudo.mp3` (aro) y `bombo-grave.mp3` (parche) |

### 1.3 F# donde va Gb: dónde se decide la grafía hoy y qué está mal

**Dónde se decide:**
1. `_comun/motor/teoria.js` → `transponerNota(nombre, semitonos, pref)` usa tres listas fijas por clase de altura (`NOMBRES.b`, `NOMBRES['#']`, `NOMBRES.n`). La lista `n` (Do mayor) tiene **solo F#** como nota negra con sostenido.
2. `teoria.js` → `preferenciaDe(tonalidad)` mira el número del sonido, no cómo está escrita la tónica: `Gb` → `#`, `C#` → `b`, `Eb-` (Mi♭ menor) → `#` (comprobado con Node).
3. `d5.js` → `RAICES12` = las 12 raíces del armador con la lista `n`: `C Db D Eb E F F# G Ab A Bb B`. **Nunca ofrece Gb.**
4. `d5.js` → `deletrear()` nombra notas de un acorde por letra, pero si sale Cb, Fb, E#, B# o doble alteración vuelve a la lista fija.
5. `d6.js` → `nombrePc()` nombra raíces no diatónicas por sonido con la preferencia de la tonalidad.

**Qué dice el motor madre** (`motor-teoria-musical.md` §3, §6 y §7; casos de control §14): la nota se escribe **por letra**; «el grado lo decide la letra, no el sonido: Fa# sale #IV y Solb sale bV»; en Fa♯ mayor el VII es Mi♯ «nunca Fa»; el sustituto tritonal es el V transportado una 5.ª disminuida (en Do: Reb7 = bII7); «bIII en Reb da Fb (no Mi)». `teoria.js` no cumple eso (en Fa♯ mayor `transponerNota` da `F# G# A# B C# D# F`).

**Qué hace Herrera** (Vol. II, `libros-md`, línea 580): sobre cada grado cromático de Do, «bII, Db7, SubV7/I · bIII, Eb7, SubV7/II · **bV, Gb7, SubV7/IV** · bVI, Ab7, SubV7/V · bVII, Bb7». Las tonalidades: «C mayor → **Gb mayor** (Eb menor)», «Db mayor (Bb menor)», «B mayor (G# menor)». El acorde de paso con sostenido solo cuando sube: «#IV-7(b5)». Juan, en su corrección del test viejo, nombra las notas sin contexto con los dos nombres («Fa♯/Sol♭») y escribe «Cm7(b5)».

**Errores encontrados en el banco actual (muestras con Node):**

| Ítem | Sale hoy | Debe ser (regla R3/R4) |
|---|---|---|
| D6 intruso, Sol/Re/La/Mi mayor | `A#`, `D#`, `G#` (acordes mayores) | `Bb` (bIII o bVI), `Eb` (bII) |
| D6 tritonal, Sol mayor | sustituto de D7 = `G#7` | `Ab7` (SubV7/I = bII7) |
| D6 tritonal, La / Re mayor | `A#7`, `D#7` | `Bb7`, `Eb7` |
| D6 tritonal, Fa mayor (armador) | la respuesta es Gb7 pero el botón dice `F#` | botón `Gb` |
| D6 préstamo, Mi♭ mayor (armador) | ♭III = Gb, botón `F#` | botón `Gb` |
| D5 cuatríada Bbm7b5 | notas `Si♭ · Re♭ · Mi · La♭` | `Si♭ · Re♭ · Fa♭ · La♭` (o no usar esa raíz) |
| D5 Ebm7b5 | `Mi♭ · Sol♭ · La · Re♭` | `Si♭♭` en la quinta: raíz a evitar |
| `acorde('Db','-7')`, `acorde('Ab','o')` | `Db E Ab B`, `Ab B D` | `Fa♭`, `Do♭`, `Mi♭♭`: raíces a evitar |
| D7, Fa♯ mayor | vii° sale `F` (por `transponerNota`) | `E#` (motor §14) |
| D6 tonalidades vs D7 tonalidades | D6 lee `triadas-juego.json` (tiene Gb, Cb, Db; no tiene B ni F#); D7 lee `tonalidadesDestino` (F#, B) | Una sola lista |

**Regla simple (verificable contra el motor):**
- **R1 Tonalidades del desafío:** solo las de hasta 4 alteraciones: Do, Sol, Re, La, Mi, Fa, Si♭, Mi♭, La♭ (mayores) y sus relativas La, Mi, Si, Fa♯, Do♯, Re, Sol, Do, Fa menor. Saca de juego el empate Fa♯/Sol♭ y las raíces con doble alteración, y son las tonalidades de guitarra. En el nivel 1, solo las 6 de tónica natural (Do, Sol, Re, La, Mi, Fa).
- **R2 Acordes de la tonalidad:** se leen tal cual de `MOTOR/data/triadas-juego.json` → `tonalidades[k].campoArmonico[i].notas` (ya está escrito por letra). Nunca con `transponerNota`.
- **R3 Acordes fuera de la tonalidad:** se nombran por su grado (motor §6): bII, bIII, bV, bVI, bVII = la letra de ese grado con bemol; V7/x = la 5.ª justa por letra sobre la raíz del objetivo; SubV7/x = la 2.ª menor por letra sobre el objetivo (Herrera 580); disminuido de paso que sube (#I°7, #II°7, #IV°7, #V°7) = la letra de abajo con sostenido.
- **R4 Notas de un acorde o arpegio:** por letra desde la raíz (3.ª = dos letras arriba, 5.ª = cuatro, 7.ª = seis). Si alguna nota necesita Fb, Cb, E#, B# o doble alteración, **esa raíz no se usa** en el desafío (no se «arregla» a otro nombre).
- **R5 Nota sin tonalidad** (una casilla del mástil): los dos nombres, «Fa♯/Sol♭», como en la corrección de Juan.
- **R6 Raíces del armador:** las 7 letras de la tonalidad de la pregunta más las 5 alteradas según R3; sin tonalidad (armar con notas dadas), la raíz se escribe como en el enunciado. Ninguna lista fija.

Tabla de grafías (sale del motor, `triadas-juego.json`):

| Tonalidad | I · ii · iii · IV · V · vi · vii° |
|---|---|
| Do | C · Dm · Em · F · G · Am · Bdim |
| Sol | G · Am · Bm · C · D · Em · F#dim |
| Re | D · Em · F#m · G · A · Bm · C#dim |
| La | A · Bm · C#m · D · E · F#m · G#dim |
| Mi | E · F#m · G#m · A · B · C#m · D#dim |
| Fa | F · Gm · Am · Bb · C · Dm · Edim |
| Si♭ | Bb · Cm · Dm · Eb · F · Gm · Adim |
| Mi♭ | Eb · Fm · Gm · Ab · Bb · Cm · Ddim |
| La♭ | Ab · Bbm · Cm · Db · Eb · Fm · Gdim |
| (Re♭, fuera de R1) | Db · Ebm · Fm · **Gb** · Ab · Bbm · Cdim |

## 2. Principios de una pregunta humana

1. **Situación antes que definición.** Cada pregunta abre con algo de guitarra: «la canción está en Do», «querés bajarla un tono», «escuchá cómo termina». Nunca «¿qué es X?».
2. **Una idea por pantalla.** Si hace falta leer dos datos para entender la consigna, se parte o se saca.
3. **Las palabras de Juan:** grados en números («el sexto grado»), funciones (tónica, subdominante, dominante), «pide volver a casa», «cerrada / queda abierta», «tónica, tercera, quinta». Nada de «cadencia rota», «semicadencia», «modo eólico» en el nivel 1-2.
4. **Distractores que un alumno elegiría de verdad:** el error típico (mayor en vez de menor, el grado de al lado, no transportar un acorde). Nunca acordes absurdos para la tonalidad ni opciones que sobresalen por raras.
5. **La respuesta no está en la pantalla.** Ni el nombre de la tonalidad repetido en la opción correcta, ni la fórmula al lado del nombre, ni una opción que sea «el centro» de las demás.
6. **Menos de 15 segundos.** Opciones de 1 a 5 palabras; un solo audio por pregunta (se puede repetir); nada de leer frases de figuras.
7. **Teoría del motor, grafía de §1.3.** Ningún acorde se escribe sin pasar por R1 a R6; sin «^» ni «-»; sin frases prohibidas.
8. **«No lo sé» grande y «Pasar» siempre visibles.** «No lo sé» baja de nivel sin mensaje negativo; «Pasar» (sin sonido, sin ganas) no cuenta.

## 3. El banco nuevo

Nivel 1 inicial, 2 en camino, 3 sólido. Cada fila: enunciado, qué varía, opciones, fuente y qué mide.

### D4 Mástil (para todos)

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«¿Qué nota es?»** (un punto en el mástil) | Varía: cuerda 6 o 5, trastes 0 a 12, solo notas naturales. Opciones: las 7 notas (Do a Si), como en la corrección de Juan. Fuente: `mastil.js` (`AFINACION`) + `teoria.js`. Mide: ubicar notas en las cuerdas que Juan pide aprender primero |
| 1 | **«Marcá un Sol en la cuerda 6.»** (marcar 1 casilla) | Varía nota natural y cuerda 6/5. Vale la casilla correcta (y su octava, traste +12). Mide lo mismo, al revés |
| 2 | **«Marcá todas las Do de las cuerdas 6 y 5, hasta el traste 12.»** | Se conserva `todaslasnotas`. Mide ver la nota en las dos cuerdas a la vez |
| 2 | **«¿Qué nota es?»** en cuerdas 4, 3 o 2, con alteradas | Opciones: 4 notas vecinas (la correcta ± 1 y ± 2 semitonos); las negras con los dos nombres (R5). Mide ubicarse fuera de los bajos |
| 3 | **«Marcá un Re menor en tres cuerdas seguidas.»** | Se conserva `triada` (vale cualquier digitación; corrige por notas). Raíces de R1. Mide la tríada como notas, no como dibujo |
| 3 | **«¿Qué acorde forman estos puntos?»** | Se conserva `triadapuntos`. Opciones: la correcta, la misma raíz con la otra tercera, y dos acordes que comparten 2 notas (relativo). Mide leer una tríada en el mástil |

El dibujo del mástil pasa a `_comun/motor/mastil.js` (el de Machete Modal y las apps de Juan): hoy `ui/visuales.js` dibuja uno propio.

### D5 Acordes y cifrado (para todos)

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«¿Qué notas tiene el acorde D?»** · ayuda «tónica, tercera, quinta» | Raíz natural (C D E F G A), mayor o menor. Opciones: la correcta, la misma raíz con la tercera cambiada (D → Re·Fa·La), con la quinta cambiada (Re·Fa♯·La♯) y la tríada relativa (Si·Re·Fa♯). Notas por R4. Fuente: `teoria.notasDeAcorde`. Mide la tríada T35 (regla de `NOTACION_Y_NOMBRES`) |
| 1 | **«Armá el acorde con estas notas: La · Do · Mi.»** (armador: raíz + mayor/menor) | Raíces del armador por R6. Mide pasar de notas a cifrado |
| 2 | **«¿Qué acorde es?»** (diagrama de 3 cuerdas, `eDiagrama`) | Opciones: mayor/menor de la misma raíz y dos de raíz vecina. Mide reconocer la tríada en la guitarra |
| 2 | **«Un acorde con tónica, tercera menor y quinta disminuida es…»** | 4 opciones: mayor, menor, disminuido, aumentado (de `chord-formulas.json`). Reemplaza la fórmula «1 b3 b5» por las palabras de Juan. Mide la calidad por sus intervalos |
| 3 | **«¿Qué tiene Cmaj7 que no tiene C7?»** | Varía el par (maj7/7, m7/m7(b5), 7/m7) y la raíz de R1. Opciones: «la séptima mayor», «la tercera menor», «la quinta disminuida», «la novena». Fuente: `chord-formulas.json`. Mide la cuatríada como capa sobre la tríada |
| 3 | **«En la canción aparece G/B. ¿Qué nota toca el bajo?»** | Se conserva `bajoNota` con raíces de R1 y distractores = las otras notas del acorde + la raíz. Mide leer el cifrado con bajo |

Se borran tensiones, Herrera y «¿qué grados tiene…?» con fórmulas largas (nivel 4 descartado).

### D6 Armonía funcional (para todos): secuencia con canción

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«La canción está en Do mayor y aparece La menor. ¿Qué grado es?»** | Tonalidad de tónica natural; acorde ii, iii, IV, V o vi (nunca el I). Opciones: el grado correcto y los dos de al lado + el IV o el V, en romanos. Fuente: `triadas-juego.json` (`romano`). Mide contar el grado, como Juan («do re mi fa sol la: sexto») |
| 1 | **«En Sol mayor, ¿cuál es el cuarto grado?»** | Opciones: el IV, el V, el ii y el IV con la calidad cambiada (C / D / Am / Cm). Mide el campo armónico básico |
| 2 | **«Tocás C – Am – F – G en Do mayor. Si la pasás a Re mayor, queda…»** | Varía la progresión (I–vi–IV–V, I–IV–V–I, I–vi–ii–V) y el par de tonalidades de R1. Opciones: la correcta; la misma con el vi mayor (D – B – G – A); sin transportar un acorde (D – Am – G – A); con un grado corrido (D – Bm – A – G). Fuente: `triadas-juego.json`. Mide transportar pensando en grados, el uso que Juan más repite |
| 2 | **«En Sol mayor suena D7. ¿A qué acorde pide volver?»** | Opciones: el I, el vi, el IV, el V (G / Em / C / D). Explica: «el V pide volver a casa». Fuente: `cadencias-borrador.json` → `funciones` (dominante = 5, 7). Mide la función de dominante |
| 3 | **«En La mayor: Bm7 – E7 – ¿?»** · «¿Dónde descansa?» | Tonalidades de R1, con cuatríadas del campo (§6 del motor). Opciones: el I (Amaj7), el vi (F#m7), el IV (Dmaj7), el ii (Bm7). Fuente: `cadencias.autentica` ejemplo `ii V I`. Mide la cadencia II–V–I, conclusiva para Juan |
| 3 | **«En Do mayor, antes de Dm aparece A7. ¿Qué está haciendo A7?»** | Varía el objetivo (ii, iii, IV, V, vi) y la tonalidad; el dominante por R3 (V7/x). Opciones: «es el dominante de Dm (V7/II)», «es el VI de la tonalidad», «es un acorde prestado», «es el dominante de Do». Fuente: `cadencias.dominante_secundaria`. Mide la cadena de dominantes |

Se borran: «qué acordes van juntos», intruso, modos por fórmula, tritonal, préstamo, disminuido de paso y ii–V–i menor (quedan para un desafío avanzado aparte, ya con la grafía corregida).

### D7 Oído armónico (para todos): solo escuchar y elegir, audio sintético local

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«Escuchá este acorde. ¿Cómo suena?»** · «Alegre, luminoso (mayor)» / «Triste, oscuro (menor)» | Textos de la corrección de Juan. Raíz al azar; notas de `teoria.js`. Mide la tercera de oído |
| 1 | **«Suenan tres acordes. ¿Cuál es el menor?»** · 1.º / 2.º / 3.º | Dos mayores y un menor de la misma tonalidad (I, IV, vi). Baja el azar de 1/2 a 1/3. Mide lo mismo |
| 2 | **«Escuchá cómo termina la frase. ¿Queda cerrada o queda abierta?»** | Cerrada: termina V–I o IV–I; abierta: termina en el V (I–IV–V) o V–IV. Vocabulario de Juan (conclusiva/suspensiva). Fuente: `cadencias-borrador.json`. Mide sentir el reposo |
| 2 | **«Suena la misma vuelta dos veces. ¿En qué acorde cambió?»** · 1.º a 4.º | La segunda vez un acorde pasa de mayor a menor o cambia de grado. Gancho «escuchá esto» del `AVATAR`. Mide notar el cambio |
| 3 | **«Empieza en el I. ¿Qué grado es el segundo acorde?»** · IV / V / vi | Se conserva `eGrado`, limitado a I, IV, V, vi y a 3 opciones. Mide el grado de oído |
| 3 | **«¿Dónde termina: en el I, en el vi o en el V?»** | Los tres finales de `cadencias` (auténtica, rota, semicadencia) sin sus nombres. Mide distinguir resolución, engaño y suspenso |

### D3 Lectura rítmica (para todos): ver y escuchar, sin tocar

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«Escuchá. ¿Cuál de estos sonó?»** (4 compases escritos con negras y silencios de negra) | Varía el patrón de 4 tiempos. Opciones: la correcta y tres que difieren en un solo tiempo. Fuente: `figuras-ritmicas-borrador.json` → `niveles.1`. Mide leer negra y silencio (así arranca el material «Armonía 1 · Grados mayores» de Juan) |
| 1 | **«Mirá el compás. ¿En qué tiempo no suena nada?»** · 1 / 2 / 3 / 4 | Sin audio. Mide reconocer el silencio escrito |
| 2 | **«Escuchá. ¿Cuál de estos sonó?»** con corcheas | `niveles.2`. Distractores: el mismo compás con un tiempo cambiado entre negra y dos corcheas |
| 2 | **«¿Cuántos golpes hay en este compás?»** | Compás escrito con negras, corcheas y silencios; opciones: el número correcto y ± 1, ± 2. Sin audio. Mide contar la subdivisión |
| 3 | **«Escuchá. ¿Cuál de estos sonó?»** con semicorcheas y contratiempo (silencio de corchea + corchea) | `niveles.3`. Mide la lectura que usa el rasgueo (el «y» del 2) |
| 3 | **«Escuchá. ¿Cuál de estos sonó?»** con tresillo | De `niveles.4` solo el tresillo de corcheas. Mide leer el tres contra dos |

Todas muestran figuras dibujadas (`visuales.js`, ya existe) y nunca piden leer nombres de figuras.

### D2 Ritmo folclórico (solo si marcó folclore)

Los 5 ritmos del Bombo de Juan (`BOMBO/bombo.js`, `GENEROS`, confirmados 17/07/2026): vidala 3/4 lenta, chacarera 3/4, zamba 6/8 lenta, cueca 6/8 (misma célula que la zamba, más rápida), chaya 6/8 (corrida de 4 golpes de parche). Sonido: aro = `bombo-agudo.mp3`, parche = `bombo-grave.mp3`, cada ritmo a su `bpmDefault`. Qué distingue a cada uno:

| Pregunta | Qué lo distingue | Cuáles entran |
|---|---|---|
| ¿En tres o en dos? (3/4 o 6/8) | dónde cae el parche fuerte | todos |
| ¿Qué ritmo es? (patrón) | dibujo del parche | vidala, chacarera, zamba, chaya (la cueca no: tiene el mismo dibujo que la zamba) |
| ¿Zamba o cueca? | solo el tempo | no se pregunta (no es saber de patrón) |

| Niv. | Plantilla | Detalle |
|---|---|---|
| 1 | **«Escuchá el bombo. ¿Es chacarera o zamba?»** | A su tempo natural (como en una peña). Mide reconocer los dos ritmos que enseña primero el curso (La flor azul, Piedra y camino) |
| 1 | **«Escuchá el bombo. ¿Es vidala o chacarera?»** | Los dos en 3/4; se distinguen por el aro en el «y» del 2 y el andar. Mide lo mismo con otro par |
| 2 | **«Escuchá el bombo. ¿Qué ritmo es?»** · vidala / chacarera / zamba / chaya | Uno de los 4. Mide reconocer el patrón entre todos |
| 2 | **«Escuchá. ¿Va en tres (3/4) o en dos (6/8)?»** | Cualquiera de los 5 (acá sí entra la cueca). Mide sentir el compás |
| 3 | **«Suena una chaya. ¿Cuál es su bombo?»** (4 grillas dibujadas) | Grillas de 12 casillas de chacarera, zamba, chaya y vidala; el audio es uno. Mide relacionar lo escrito con lo que suena |
| 3 | **«Marcá dónde va el parche de la chacarera.»** (grilla de 6 corcheas, el aro ya marcado, se puede escuchar lo armado) | Solo chacarera y vidala (3/4, 6 casillas). Corrige contra `grave` del motor. Mide armar el bombo |

La birritmia (nivel 4) queda afuera: se siente tocando, no eligiendo.

## 4. Recorrido corto

**Pantallas:**
1. **N1 · ¿Qué querés lograr con la guitarra?** (hasta 2): OBJ_ACOMPANAR «Acompañar mi voz» · OBJ_FOLCLORE «Tocar folclore: chacarera, zamba» · OBJ_MASTIL «Moverme por todo el mástil» · OBJ_ARREGLAR «Arreglar mis canciones» · OBJ_IMPROVISAR «Improvisar» · OBJ_OIDO «Sacar temas de oído» · OBJ_RETOMAR «Volver a tocar». (OBJ_COMPONER se conserva en el código pero no se muestra.)
2. **N2 · ¿Con qué música te identificás?** (varias): EST_FOLCLORE «Folclore» · EST_ROCK · EST_JAZZ · EST_TANGO · EST_METAL · EST_TODO «De todo un poco» · EST_OTRO.
3. **N3 · ¿Qué te frena hoy cuando tocás?** (hasta 2): TRB_CAMBIOS · TRB_RITMO · TRB_MASTIL · TRB_REARMONIZAR · TRB_IMPROVISAR · TRB_CIFRADO · TRB_TEORIA_PRACTICA (textos actuales de `necesidades.js`; TRB_CANTAR se oculta: no hay dimensión que lo mida).
4. **Autopercepción única · «¿Cómo tocás hoy?»** (de la pregunta «avatar» de Juan, sin los extremos): A1 «Recién empiezo» · A2 «Toco canciones con acordes» · A3 «Entiendo por qué los acordes van donde van» · A4 «Arreglo canciones o toco con otros».
5. **Medición.**

**Cuándo aparece folclore:** D2 entra **solo** si la persona marcó OBJ_FOLCLORE o EST_FOLCLORE. Nada más lo activa (TRB_RITMO lleva a D3, no a D2; «De todo un poco» no cuenta). Sin folclore, ningún enunciado nombra chacarera ni zamba.

**Orden:** D4 → D5 → D6 → D7 → D3 → D2 (si corresponde). Empieza por lo que se ve en la guitarra (lo que Juan pide aprender primero), sigue por acordes y armonía, el oído en el medio corta la lectura, y el folclore cierra con el bombo de Juan.

**Escalera por dimensión (simple):**
- Arranca en nivel 2 (en nivel 1 si eligió A1).
- Pregunta 1: acierta → la 2 es de nivel 3; falla o «No lo sé» → la 2 es de nivel 1.
- Resultado con 2 preguntas: acierto + acierto (2→3) = **sólido** · acierto + falla (2→3) = **en camino** · falla + acierto (2→1) = **inicial** · falla + falla = **inicial**.
- **Tercera pregunta** solo si queda lugar en el tope y hubo «acierto + falla» o «falla + acierto»: una más del nivel del medio (2) decide; acierta → en camino, falla → inicial.
- «Pasar» no cuenta: se reemplaza por otra del mismo nivel (máximo 1 por dimensión).

**Topes:** 10 preguntas sin folclore (5 dimensiones × 2) y hasta 12 (con terceras); con folclore, 12 (6 × 2), sin terceras. Con 10 a 15 segundos por pantalla y 4 pantallas de necesidades: unos 3 a 4 minutos.

**Resultado honesto:**
- Encabezado: «Esto es una orientación de 2 preguntas por tema, no un examen. Sirve para saber por dónde empezar.»
- Por dimensión: la palabra (inicial / en camino / sólido) y la frase de `textos.js` reescrita sin lo que ya no se mide (sacar «pulso», «sin clic», «tocás a tempo»).
- **Comparación con la autopercepción:** se toma el estado más repetido entre las dimensiones (empate: el más bajo). A1 ↔ inicial, A2 ↔ en camino, A3-A4 ↔ sólido. Si lo mostrado está un escalón arriba: «Sabés más de lo que pensás». Dos escalones abajo: «Lo conocés, pero en el desafío no salió: se arregla tocándolo con canciones». Si coincide: «Te conocés bien».
- El final que a Juan le encanta no se toca: solo cambia la fuente de los datos.

## 5. Mapa de cambios para quien implemente

| Archivo / ítem | Qué hacer |
|---|---|
| `src/banco/d1.js` | **Borrar** como dimensión. Conservar solo lo que usan otros (`eventosBombo`, `sinRepetir`, `clic`) moviéndolo a `util.js` o a un módulo de audio |
| `d1.test.js`, ítems tipo `golpes`, `pulso` | **Borrar** |
| `d2.js` n1 (oído chacarera/zamba) | **Reescribir**: tempo natural, dos pares (chac/zamba, vidala/chac), sonido grabado |
| `d2.js` n2 (grilla 24) | **Reescribir**: grilla de 6 corcheas solo parche, chacarera y vidala |
| `d2.js` n3 (golpes) y n4 (compás con clic) | **Borrar**. Nuevos: «¿Qué ritmo es?» (4), «¿en tres o en dos?», «¿cuál es su bombo?» (grillas) |
| `MOTOR/datos/importados/ritmos-folcloricos-borrador.json` | Debe tener vidala, chacarera, zamba, cueca y chaya **copiados de `bombo.js`**, no de memoria. En este worktree ya están los 5 y coinciden casilla por casilla con `bombo.js`; falta que el archivo llegue al árbol principal (allí no existe) y que la cueca lleve una marca «misma célula que zamba: no usar para distinguir patrón». Aviso: en `bombo.js` la chaya tiene `bpmDefault` 105 por debajo de su `bpmMin` 110 (avisar a Juan, no corregir) |
| Audio de D2 | Reemplazar el bombo sintético por `BOMBO/recursos/bombo-agudo.mp3` (aro) y `bombo-grave.mp3` (parche), con `AudioBuffer` |
| `d3.js` cubos | **Conservar** cambiando el enunciado a «Escuchá. ¿Cuál de estos sonó?» y dibujando figuras |
| `d3.js` figuras (nombres) | **Reescribir**: opciones = compases dibujados; borrar los nombres largos |
| `d3.js` golpes | **Borrar** |
| `d4.js` notadelpunto, notaencuerda, todaslasnotas, triada, triadapuntos, trastedelanota | **Conservar** (grafía R5 y R1); triadanotas, dropdos, dropdosnotas: **borrar** |
| `ui/visuales.js` `diapasonSVG` | **Reemplazar** por `_comun/motor/mastil.js` |
| `d5.js` notasTriada, armadorNotas, diagrama | **Conservar** con distractores nuevos y armador por R6 |
| `d5.js` calidadFormula, septima, bajoNota | **Reescribir** enunciados (palabras de Juan; par maj7/7) |
| `d5.js` bajoCifrado, cuatríada, tensiones, Herrera | **Borrar** del desafío corto |
| `d5.js` `RAICES12`, `RAICES_MEDIO`, `deletrear` | **Reescribir** con R1, R4 y R6 |
| `d6.js` acordesJuntos, intruso, modo, tritonal, préstamo, pasoDisminuido, menorIIVI, armadores | **Borrar** del desafío corto |
| `d6.js` campoRomano, campoGrado, funcion | **Reescribir** con contexto de canción (§3) |
| `d6.js` nuevos | transportar progresión, «¿a qué acorde pide volver?», II–V–I con cuatríadas, V7/x |
| `d6.js` `nombrePc`, `posibles`, `faciles` | **Reescribir** con R1-R3 |
| `d7.js` mayormenor, cadencia, grado | **Conservar** con 3 opciones y sin nombres de cadencias |
| `d7.js` cambio (tocar la pantalla) | **Borrar** (tipo `oido-opciones`). Nuevo: «¿en qué acorde cambió?» |
| `d7.js` lista de tonalidades | Usar la misma de R1 que D6 |
| `_comun/motor/teoria.js` | No se toca desde la app. Anotar en `CAMBIOS_PARA_LA_WEB.md` y en la bitácora del motor: `preferenciaDe` ignora cómo se escribe la tónica (Gb → #) y `transponerNota` no escribe por letra (Fa♯ mayor da F en lugar de E#, contra el §14 del motor) |
| `necesidades.js` | 3 preguntas (N1 objetivos, N2 estilos, N3 trabas) + `AUTO_UNICA`; borrar N4 a N7 y `AUTO` por dimensión; D1 fuera de `OBJ_DIMS` y `TRB_DIMS` |
| `nucleo.js` / `resultado.js` / `textos.js` | Escalera de 2 (+1), topes 10/12, regla de folclore, textos sin D1 |
| UI | «No lo sé» del mismo tamaño que las opciones y botón «Pasar» |

## 6. Lo que no pude verificar y lo que decide Juan

1. Cómo escribe Juan el semidisminuido en el desafío: su corrección dice «Cm7(b5)», el banco y el motor muestran «Cm7b5».
2. Si la autopercepción conserva «Soy un Dios» (era suya) o queda en las 4 opciones de §4.
3. Si las tonalidades de R1 alcanzan o quiere ver Re♭ y Si en el nivel 3.
4. No escuché el bombo grabado ni probé la carga de los mp3 con internet lento; no abrí `YOUTUBE.md` entero ni el libro de Juan.

## 7. Qué se leyó

Leído: reglas de la escuela, `AVATAR.md`, `DISENO.md`, `DECISIONES.md`, `necesidades.js`, `textos.js`, `d5.js`, `d6.js` y partes de `d2.js`, `d3.js`, `d7.js` (con muestras por Node); `NORMA_DEL_MOTOR.md`, motor §3, §6, §7 y §14, `teoria.js` (grafía), `triadas-juego.json`, `cadencias-borrador.json`, `ritmos-folcloricos-borrador.json`, `bombo.js`; `NOTACION_Y_NOMBRES.md`, `FILOSOFIA.md`; Herrera Vol. II por búsqueda; `VOZ_DEL_ALUMNO.md`, `TEMAS_Y_DUDAS.md`, `BANCO_DE_PREGUNTAS.md` y `YOUTUBE.md` por búsqueda; transcripciones de Armonía Aplicada y del curso de chacarera por búsqueda; landings de Ritmos Folclóricos y EGC; correcciones de Juan al test viejo. No leído: `CONTRATO.md`, `d4.js`, programa de la LEMPA, Herrera Vol. I (salvo armaduras), el resto de transcripciones y fichas.
