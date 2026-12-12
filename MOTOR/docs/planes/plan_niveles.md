# Plan: framework de niveles del alumno (inicial / intermedio / avanzado)

> Este documento vive en `MOTOR_TEORIA/` a propósito: **no pertenece a ninguna app
> puntual**. Es una pieza más del motor — igual que `motor-teoria-musical.md` documenta
> notas/escalas/acordes para que cualquier app los reimplemente, este plan documenta un
> framework de nivelación de alumnos para que cualquier app futura (la de diagnóstico
> de nivel que está en desarrollo, y cualquier otra que necesite saber "en qué nivel
> está este alumno" o "qué tan difícil es este recurso") lo consuma. Ninguna app es
> dueña de esto ni lo va a tener como código propio sin pasar primero por acá.

Abierto el 18/09/2026, a partir de una conversación de diseño con Juan sobre cómo usar
los libros cargados en NotebookLM (ver `import_notebooklm.md`) para armar, además de
tablas de teoría, una base de nivelación pedagógica. Es un plan de **diseño en
curso** — varias piezas están cerradas, otras siguen abiertas (marcadas como tal en
cada sección). No confundir con `plan_motor.md` (que ordena las fases de todo el
motor) — este documento es específico de la pieza "niveles", y `plan_motor.md` solo
lo referencia.

## 1. Qué se decidió ya (cerrado)

1. **3 niveles fijos**: inicial, intermedio, avanzado. Sin subniveles por ahora (no
   se busca la granularidad de un examen por grados tipo Trinity/RCM).
2. **Varios ejes, no un nivel único global.** Un alumno puede ser avanzado en ritmo y
   principiante en armonía — el framework evalúa ejes por separado (por ahora se
   identificaron: armonía, ritmo/métrica, oído/audición por capas; técnica de mano
   queda abierta, ver Sección 5). Cada app combina los ejes como necesite; el motor
   no impone una fórmula de combinación.
3. **Cada concepto/escalón se documenta suelto** (sin exigir un grafo de
   prerequisitos todavía), pero cuando se conoce un prerequisito conceptual se anota
   igual como dato — para no tener que rehacer la tabla el día que se arme el grafo.
4. **Un mismo concepto puede tener dos escalones distintos**: "puede tocarlo/
   ejecutarlo" (habilidad práctica) vs. "puede entenderlo/analizarlo" (conocimiento
   teórico). Se documentan como filas separadas, no una sola columna con las dos
   cosas mezcladas.
5. **El score de complejidad de una canción es una función nueva del motor**, con
   reglas propias (no una tabla citada de un libro) — ver Sección 3.
6. **Nuevo componente de motor: comparador de fórmulas acorde↔escala** (inside/
   outside, con tolerancia configurable) — ver Sección 4. Se conecta con el score de
   complejidad de canciones (Sección 3): un acorde con pocas escalas válidas es más
   "cerrado"/avanzado que uno con muchas opciones.
7. **El banco de preguntas se genera preferentemente desde las tablas del motor**
   (programático), no pidiéndole cada pregunta a NotebookLM una por una. NotebookLM
   se reserva para pedir **errores típicos de alumnos** como fuente de distractores,
   cuando algún libro lo documente — ver Sección 6.
8. **El método pedagógico propio de Juan** (más de 4 meses de notas registradas en
   Gemini con su propia metodología) se documenta en un apartado aparte, marcado
   explícitamente como **criterio propio, no verificado contra libro** — no se
   mezcla con las tablas que sí tienen cita. Todavía no se importó (ver Sección 7).
9. **Ya hay una fuente citada y verificable usable para el eje de oído/audición**:
   `datos/insumos-notebooklm/audicionn1.md` (resultado del Prompt 13 de
   `import_notebooklm.md`), con tres métodos de audición por capas citados de tres
   libros distintos. Se vuelca en la Sección 8.

## 2. Piezas del framework (mapa general)

| Pieza | Tipo | Vive en | Estado |
|---|---|---|---|
| Tablas de competencias por eje y nivel | Datos citados/curados | Este documento (borrador, Sección 5) → `data/*.json` cuando cierre | 🟡 borrador inicial |
| Score de complejidad de canción | Función/reglas del motor | Nuevo módulo (a definir dónde vive el código — hoy no hay código en `MOTOR_TEORIA/`, ver nota abajo) | 🟡 reglas candidatas, sin pesos finales |
| Comparador acorde↔escala (inside/outside) | Función del motor | Idem | 🟡 diseño abierto, preguntas sin responder |
| Banco de preguntas (multiple-choice) | Datos generados + curados | A definir formato de archivo | ⬜ no arrancado |
| Métodos de audición por capas | Datos citados (ya verificados) | Sección 8 de este documento | 🟢 verificado, listo para usar |
| Método pedagógico propio de Juan | Datos propios (sin cita) | Pendiente de importar | ⬜ no importado |

Nota: `MOTOR_TEORIA/` es documentación, no código (ver su `CLAUDE.md`, "Qué NO le
corresponde"). El score de complejidad y el comparador acorde↔escala son **lógica**,
no solo tablas — cuando se implementen de verdad van a vivir como código en la app
que los necesite primero (probablemente la app de diagnóstico de nivel), pero **las
reglas y la especificación se diseñan y aprueban acá primero**, igual que ya pasa con
fórmulas de acorde/escala: primero al motor (como especificación), después a código de
una app, nunca al revés.

## 3. Score de complejidad de canción

Factores candidatos, todos calculables desde datos que el motor ya expone
(`progression-grammar.json`, `top-progressions.json`, `chord-formulas.json`), sin
necesitar ninguna fuente de NotebookLM — es diseño propio del motor:

- **Modulaciones reales**: cantidad de centros tonales distintos que atraviesa el
  tema (no cuenta un dominante secundario de paso, sí un cambio de tonalidad
  sostenido).
- **Acordes fuera del campo armónico diatónico**: préstamos modales, sustitutos
  tritonales, dominantes secundarios encadenados.
- **Densidad armónica**: cambios de acorde por compás.
- **Ambigüedad chord-scale**: cuántas escalas válidas tiene cada acorde del tema
  según el comparador de la Sección 4 — un acorde con una sola escala válida es más
  "cerrado" (hay que saber exactamente cuál usar) que uno con varias opciones.
- **Acordes "sueltos" sin preparación**: acorde cuya fundamental no pertenece al
  centro tonal predominante del resto del tema, sin dominante ni ii-V que lo prepare.

Ejemplo ilustrativo dado por Juan (18/09/2026): *"Juju"* (Wayne Shorter) es avanzado
porque tiene acordes sueltos al principio cuya escala es compleja y cambia mucho de
tonalidad; *"Autumn Leaves"* es más simple por tener un centro tonal más estable y
menos ambigüedad de escala. Sirve como caso de control para probar el score cuando se
implemente (parecido al "golden set" de `motor-teoria-musical.md` Sección 14).

**Abierto**: pesos exactos de cada factor. Se sugiere armarlo como tabla editable
(factor → peso → justificación) en vez de una fórmula fija en código, para iterar sin
tocar lógica. Sin pesos definidos todavía — pendiente de una sesión donde Juan
puntúe manualmente 5-10 temas conocidos (algunos de "Autumn Leaves" a "Juju") y se
ajusten los pesos para que el score coincida con su criterio de docente.

**Nota de alcance futuro**: hoy el dataset de referencia (`CIRCULOS/REFES/
ireal_jazz_1410/`, usado también por Machete Modal) es solo de standards de jazz.
Juan va a sumar más adelante otras categorías (folclore, rock, otros géneros
argentinos) — el score debe diseñarse sin asumir que todo el repertorio es jazz
(por ejemplo, "modulación" y "ambigüedad de escala" tienen menos peso relativo en un
tema folclórico simple que en jazz; puede necesitar factores propios de género más
adelante, no es parte de esta sesión).

## 4. Comparador de fórmulas acorde↔escala (inside/outside)

Idea: dado un acorde (fórmula + tensiones explícitas del cifrado, ej. `G7#11`) y una
escala candidata (fórmula del catálogo), calcular cuántas notas de la escala
coinciden con las notas "requeridas" del acorde, y clasificar el resultado como
"inside" (coincidencia total) u "outside" con un número de notas no coincidentes,
configurable como tolerancia.

**Preguntas sin resolver todavía** (no bloquean el resto del plan, pero hay que
cerrarlas antes de implementar):

- ¿La comparación es solo contra los 7 grados de la escala candidata, o también
  contra alteraciones cromáticas de paso?
- ¿Qué notas del acorde son obligatorias (descartan la escala si faltan) vs.
  deseables pero no eliminatorias? Ejemplo ya discutido: en `G7#11`, la fundamental,
  3ra, b7 y el `#11` explícito del cifrado son obligatorias — por eso ese acorde
  encaja mejor con Mixolidia #11 (Lidia dominante) que con Mixolidia simple.
- ¿La tolerancia ("1 nota afuera todavía sirve") se mide en cantidad de notas de la
  escala de 7 que no están en la lista ideal, o en semitonos de diferencia por nota?
- ¿El nivel de tolerancia debería ser también un criterio de nivel del alumno? Idea
  propuesta (sin cerrar): inicial solo ve coincidencia perfecta (inside), intermedio
  ve inside + outside de 1 nota, avanzado ve todo el espectro de opciones con
  distintos grados de tensión/color. Esto conectaría este comparador directamente
  con las tablas de competencias de la Sección 5.

Este comparador retroalimenta el score de complejidad de canción (Sección 3: menos
escalas válidas = acorde más "cerrado") y en el futuro puede alimentar directamente
el banco de preguntas (Sección 6: generar "¿qué escala(s) le quedan a este acorde?"
con las opciones correctas e incorrectas calculadas automáticamente en vez de
escritas a mano).

## 5. Tablas de competencias por eje y nivel (borrador)

Todavía no es una tabla cerrada — es el punto de partida con los ejemplos que dio
Juan el 18/09/2026, para no perderlos, antes de expandirla con NotebookLM o con el
método propio (Sección 7). Marcada como **criterio propio de Juan, sin cita de
libro** salvo donde se indique lo contrario.

| eje | nivel | escalón (ejemplo) | capacidad | fuente |
|---|---|---|---|---|
| Armonía | Inicial | Tonalidades con pocas alteraciones (C, G, A, E, D…) | Tocar | Propio |
| Armonía | Inicial | Canciones con pocos acordes | Tocar | Propio |
| Armonía | Inicial | No puede cambiar/rearmonizar los acordes de una canción ni cambiar de tonalidad | Tocar | Propio |
| Ritmo | Inicial | Le cuesta entender la corchea subdividida en distintas combinaciones | Tocar/entender | Propio |
| Armonía | Intermedio (frontera con avanzado) | Armonía modal — tocar el modo del acorde | Tocar | Propio |
| Armonía | Intermedio (frontera con avanzado) | Recursos de chord melody | Tocar | Propio |
| Oído | (a ubicar) | Identificar tónica/centro tonal por audición | Entender | *Aguilar* — ver Sección 8 |
| Oído | (a ubicar) | Identificar cualidad de la 3ra (mayor/menor) por audición | Entender | *Bellora* — ver Sección 8 |
| Oído | (a ubicar) | Identificar tensiones (9na/11na/13na) y notas de paso bebop por audición | Entender | *Bellora* — ver Sección 8 |

**Pendiente**: definir el escalón exacto donde entran las filas de "Oído" (Bellora
plantea una pirámide de 5 capas que en sí misma ya sugiere una progresión inicial→
avanzado — revisar si se puede mapear directo, ver Sección 8) y completar los
huecos de cada eje entre inicial e intermedio, e intermedio y avanzado, que hoy solo
tienen la frontera marcada, no todos los escalones intermedios.

## 6. Banco de preguntas (multiple-choice)

Decisión: no pedirle cada pregunta a NotebookLM — no escala para "una base de datos
grande" y no siempre hay algo que citar. En su lugar:

1. **Generación programática desde las tablas del motor** una vez que existan (ej.
   de la matriz chord-scale de la Sección 4 sale automático "¿qué escala(s)
   corresponden a G7#11?" con la respuesta correcta y distractores = otras escalas
   del catálogo que el comparador clasificó como "outside" con muchas notas
   afuera).
2. **NotebookLM solo para distractores pedagógicos**: cuando un libro documente
   errores típicos de alumnos (confusiones frecuentes entre modos relativos, etc.),
   eso sí es contenido citable y vale la pena pedírselo puntualmente.
3. **Esquema de datos propuesto** (a confirmar cuando se arranque de verdad):

   | columna | qué va acá |
   |---|---|
   | `pregunta_id` | identificador único |
   | `concepto_id` | referencia a un escalón de la tabla de competencias (Sección 5) |
   | `nivel` | inicial / intermedio / avanzado |
   | `enunciado` | el texto de la pregunta |
   | `respuesta_correcta` | — |
   | `distractores` | lista de opciones incorrectas |
   | `fuente_del_distractor` | `generado` / `libro` (con cita) / `metodo_propio` |
   | `justificacion` | por qué la respuesta correcta es correcta |

⬜ No arrancado — queda para cuando la Sección 4 (comparador) y la Sección 5 (tablas
de competencias) estén más maduras, porque el banco depende de ambas.

## 7. Método pedagógico propio de Juan (pendiente de importar)

Juan tiene más de 4 meses de notas registradas en Gemini con su propia metodología
para determinar niveles de alumnos. Decisión: va en un apartado aparte de este
documento (una vez importado), marcado explícitamente como **"criterio pedagógico
propio, sin verificación contra libro"** — no se mezcla con las filas citadas de la
Sección 5 ni con las tablas de teoría "dura" del resto de `MOTOR_TEORIA/`.

⬜ Todavía no se importó nada en esta sesión — queda pendiente para una sesión
dedicada (traer las notas de Gemini, revisarlas, y volcarlas acá).

## 8. Fuente ya verificada: métodos de audición por capas

Viene de `datos/insumos-notebooklm/audicionn1.md`, resultado del **Prompt 13** de
`import_notebooklm.md` ("Escucha por capas / transcripción"), corrido el 18/09/2026.
A diferencia del resto de este documento, esto **sí tiene cita de libro, página y
texto textual** para cada fila — nivel de certeza declarado como "Alta (100%)" en
todas. Encaja directo en el eje "Oído" de la Sección 5.

Tres metodologías complementarias, cada una con su propio orden de capas:

### 8.1 — M. C. Aguilar, *Aprender a Escuchar Música* (aproximación macro → micro)

| orden | capa | qué escuchar | técnica | salida esperada |
|---|---|---|---|---|
| 1 | Sintaxis y segmentación formal | Puntos de reposo, cierres de sección, frases | Audición gestáltica no dirigida; trazar arcos/líneas | Mapeo formal (secciones A/B, cantidad de compases) |
| 2 | Métrica, pulso y acentos | Pulso, acentos, tipo de compás/subdivisión | Acompañar con movimiento corporal (palmas, pie) | Cifra de compás, pulsado/libre, subdivisión bin./tern. |
| 3 | Alturas, centro tonal y modo | Tónica, polaridad mayor/menor, intervalos | Cantar sonidos sucesivos, glissandos, dibujar dirección melódica | Confirmación de centro tonal, tipo de armonía, modulaciones |
| 4 | Textura y planos sonoros | Monodía/melodía acompañada/polifonía | Discriminar figura de fondo por registro/timbre | Clasificación de textura por sección |
| 5 | Timbres e instrumentación | Fuentes sonoras, cambios tímbricos | Audición focalizada en el color de cada fuente | Grilla instrumental por sección |

Cita de respaldo (Cap. 2, pág. 31/37, Apéndice pág. 150): *"Un buen análisis de una
obra musical comienza por una aproximación global... Las sucesivas audiciones
permitirán luego profundizar el contacto con la obra."*

### 8.2 — Pedro Bellora, *Armonía en Capas* (Tomos 1 y 2 — pirámide armónico-melódica)

| orden | capa | qué escuchar | técnica | salida esperada |
|---|---|---|---|---|
| 1 | Nota-raíz | Fundamental del acorde | Cantar la raíz sobre la base ("suena segura") | Fundamental anotada por compás/cambio de acorde |
| 2 | Nota-raíz + 3ra | 3ra mayor o menor | Cantar la 3ra, discriminar alegre/melancólica | Especie tríadica base (mayor/menor) |
| 3 | Tríadas | Agregado de la 5ta | Escuchar conducción de voces entre acordes | Tríada completa + puntos de aterrizaje melódico |
| 4 | Cuatríadas (séptima) | Maj7 / 7 / m7 / 6ta | Discernir la séptima probando su sonoridad | Cifrado de 4 notas completo |
| 5 | Modos / escala cromática | Tensiones (9/11/13), notas de paso bebop | Distinguir notas "a tierra" de "a destiempo" | Transcripción melódica + escala/modo asociado |

Esta pirámide (raíz → 3ra → tríada → cuatríada → tensiones/modo) es, en los propios
términos del libro, una progresión de menor a mayor complejidad — **candidata directa
a mapearse contra los niveles inicial/intermedio/avanzado de la Sección 5** una vez
que se decida dónde cae cada corte (pendiente, no resuelto en esta sesión).

Cita de respaldo (Tomo 1, pág. 18 / Tomo 2, pág. 69): *"De esta manera la mano deberá
considerar de mayor prioridad a la nota-raíz... porque es un lugar que suena
seguro."*

### 8.3 — Pedro Rossi (*La Guitarra en el Folclore*) y F. Tajan (*Estudio de la
Chacarera*) — capas tímbrico-métricas del folclore birrítmico

| orden | capa | qué escuchar | técnica | salida esperada |
|---|---|---|---|---|
| 1 | Birritmia y planos tímbrico-métricos | 6/8 agudo (chasquido/aro) vs. 3/4 grave (pulgar/parche) | Disociar por registro; cantar onomatopeyas (*tachicatachín*) | Esquema métrico 6/8 vs 3/4, célula onomatopéyica |
| 2 | Bordonas / bajo folclórico | Línea de bajo en 3/4, acento en 2do y 3er tiempo | Aislar cuerdas 4-5-6, dirección del pulgar | Línea de bajo cifrada + dirección motriz del rasgueo |
| 3 | Melodía principal | Melodía, anacrusas, síncopas, frases a/b | Cantar la melodía llevando el pulso o el rasgueo | Transcripción melódica/letra con estructura de frases |

Cita de respaldo (Rossi pág. 1-2 / Tajan pág. 1-3): *"Los timbres agudos... se
corresponden con el compás de 6/8. Los timbres graves... se corresponden con el
compás de 3/4."*

**Relación con la Sección 6 de `MOTOR_TEORIA/CLAUDE.md`** (ritmo/birritmia
folclórica, ya anotada como pendiente de tabla en `recomendaciones-notebooklm`): esta
sección 8.3 puede alimentar directamente esa tabla el día que se arme.

## 9. Estado del Prompt 13 en `import_notebooklm.md`

`audicionn1.md` corrido y con fuente verificable → el estado del Prompt 13 pasa de
`⬜ pendiente` a `🟢 verificado y volcado a plan_niveles.md` (se actualiza la tabla de
la Sección 0 de `import_notebooklm.md`).

## 10. Pendientes abiertos (resumen para retomar)

- Pesos del score de complejidad de canción (Sección 3) — requiere sesión de
  calibración manual con temas conocidos.
- Reglas exactas del comparador acorde↔escala (Sección 4) — 4 preguntas sin
  responder todavía.
- Completar los escalones intermedios de las tablas de competencias (Sección 5) —
  hoy solo están los ejemplos que dio Juan, no una tabla exhaustiva.
- Decidir el corte inicial/intermedio/avanzado dentro de la pirámide de Bellora
  (Sección 8.2).
- Importar el método pedagógico propio de Juan desde sus notas de Gemini
  (Sección 7) — no se hizo en esta sesión.
- Diseñar el esquema final del banco de preguntas y cuándo arranca su generación
  (Sección 6) — depende de que cierren las Secciones 4 y 5.
