---
estado: vigente
actualizado: 2026-11-23
---

# Lo aprendido leyendo libros de cifrado (lector de partituras)

Se actualiza al cerrar cada tirada. **Antes de leer un libro nuevo, repasar «Qué revisar en cada libro».** Primera tirada: *El libro de Folclore* (Folcloreishon), 9 temas.

## Cómo le fue a Haiku (9 temas, 295 compases; revisados por Juan)
| Qué | Resultado |
|---|---|
| Título, autores, compás | 0 correcciones |
| Acordes | 7 compases corregidos (2,4 %): 5 son **el mismo error** (`Bbb6` en vez de `Bb6`, el bemol impreso como «b» chica); 2 son notación (`E∅`, `C713`), no lecturas mal hechas |
| Estructura (ritornelos, casillas, barras) | 3 correcciones: 2 `%` (uno no lo vio, otro lo marcó dudoso) y 1 barra doble que era simple |
| Dudas que marcó | 16: 9 eran errores reales, 7 falsas alarmas (ver «El `%`») |
| Estilo y tonalidad | El modelo no los escribe (regla): Juan completó los 9 a mano. La tonalidad sugerida por los acordes coincidió con la de Juan en los 8 temas medidos |
| Secciones (A, B…) | Siguen siendo propuestas (letra nueva tras barra doble); nadie las confirmó |

## Los tres libros de folklore (23/11/2026)
| Libro | Qué trae | Cómo se lee |
|---|---|---|
| Folcloreishon (225 págs) | Cancionero con cifrados, 1 tema por página | Entero |
| Cajita de Música Argentina (98) | Manual en texto; desde la p. 53 fragmentos de arreglos (flauta, piano, guitarra) y patrones de acompañamiento | Págs. 53-98; son fragmentos, no temas completos |
| La guitarra en el folclore (P. Rossi, 31) | Taller de ritmo (págs. 1-11) y **partituras con cifrado desde la p. 12** (tipografía vectorial: el texto del PDF sale ilegible, hay que leerlas como imagen) | Págs. 12-31. Su «repertorio sugerido» (p. 10) clasifica ~60 temas por estilo (**Chacarera simple / doble, y cuáles son Trunca**) y quedó como `nucleo/catalogo-estilos.mjs`: el revisor lo usa primero para sugerir el estilo |

Lección: **mirar las páginas, no solo el texto convertido**: «La guitarra en el folclore» parecía un libro sin partituras porque el texto de las partituras no se convierte.

## Haiku contra Sonnet (prueba del 23/11/2026, 3 páginas dudosas de Folcloreishon)
| | Haiku (alias `haiku`) | Sonnet 5.5 |
|---|---|---|
| Costo por página (medido por `claude -p`) | ~0,005 USD | ~0,05 USD (10 veces más) |
| Tiempo | 30-50 s | 17-24 s |
| `B` impresa | La lee como **8** (`8-7`, `G/8`, `8-△`) | `B-7`, `G/B` bien |
| `C#` contra `C` | Perdió el # (p. 133, compases 13 y 21) | Bien |
| Apellido «Leguizamón» | «Lequizamón» | Bien |
| Dudas marcadas | 19 en las 3 páginas | 7, todas honestas (formato o signo mal impreso) |

Lote completo del 23/11 (Haiku): 3 libros, 178 temas, 0,79 USD en total; 74 páginas con dudas o acordes sin reconocer. Re-leer esas 74 con Sonnet costaría ~3,70 USD. **Regla agregada al prompt:** «la B nunca es un 8; mirá si la raíz lleva # o b». Otros errores de Haiku en este libro: `Bbb6` por `Bb6` y una `/` suelta leída como acorde (el modelo dijo que era un separador de ritmo; Juan lo revisa a ojo: no darlo por cierto).

## Dudas más repetidas del lote (23/11/2026, 3 libros, 178 temas)
Después de pasar `8` → `B` en 16 acordes (p. 133, 199, 201, 207) y quitar 37 dudas que eran solo eso (registro en el scratchpad de la sesión), quedan 118 dudas en 67 temas:
| # | Duda | Dudas / temas | Dónde |
|---|---|---|---|
| 1 | Barra final, doble o simple: no distingue fina de gruesa | 40 / 33 | Los 3 libros |
| 2 | Extensión mal leída (`b13` o `h13`, `9`, `11`, `#11`, `b9`) | 15 / 10 | Folcloreishon |
| 3 | Compás sin cifrado (rasgueo, arpegio, tresillo) | 9 / 5 | Cajita (ejercicios, no temas) |
| 4 | Letra chica: bemol o sostenido de la raíz | 9 / 6 | Folcloreishon |
| 5 | Ritornelo o casilla poco claros | 7 / 4 | Folcloreishon |
| 6 | Signo `%` | 5 / 3 | Folcloreishon |
Acordes sin reconocer más repetidos: la `/` suelta (5 veces, 2 temas; qué es, lo decide Juan a ojo), `C79#11` (4), `E-a7` y `E7/omit3` (3 cada uno, Cajita), `B79sus`/`A79sus`/`D79sus` (4 en total).
Pendientes de decidir con Juan: qué hacer con la `/` (hoy se lee como acorde), y una regla para la barra de fin de renglón (la última del tema es `final`; las de fin de renglón, ¿simples salvo doble fina?).

## Formas de la música folclórica según Cajita, contra los temas leídos (23/11/2026)
Teoría: `MOTOR/datos/importados/formas-folcloricas-cajita.json` (leída de Cajita de Música Argentina, cuadros incluidos; **borrador hasta que Juan lo revise**). Verificación repetible: `node verificar-formas.mjs [--tabla] [--escribir]` (cada tema se parte en secciones por sus barras; casillas dentro de su sección; la anacrusa no cuenta). Probabilidades calculadas: `MOTOR/datos/importados/formas-folcloricas-probabilidades.json`.
**La teoría confirma lo que dijo Juan y explica lo que parecía raro:**
- **Zamba:** INTRO 8 (también 9 y 10; hasta 16 admitidas) · A 12 · A 12 · B 12. En los temas: intro de 8 en 75 %, cierra con doble barra en 94 %, 1.er período con repetición en 97 %, períodos de 12 en 61 de 72.
- **Chacarera:** INTRO **de 6 u 8** · A 8 (simple) o 12 (doble); la INTRO **vuelve entre las A como interludio** (INTRO A INTRO A INTRO A). Por eso aparecían secciones de 6 y de 4: no son errores. En los temas: intro de 6 en 16 de 34, de 8 en 16.
- **Chacarera trunca:** descansa en el 3.er tiempo en los compases de resolución (cada 2 compases, alternando 6/8 y 3/4). Ejemplo de la fuente: intro de «La vieja».
- **Gato norteño:** intro 8 o 9; coincide en 5 de 5. **Bailecito:** intro 8 + 2 de coda (= 10): 4 de 5 temas con intro de 10.
- **Cueca cuyana:** intro 12, A 16 (repite la pregunta), A 12, B 12; **cueca norteña:** intro 8 + 2, A/A/B de 12.
**Coincidencia con la fuente:** gato 5/5, chacarera doble 7/8, chacarera simple 6/7, chacarera sin definir 14/19, zamba 21/36 (+6 con intro admitida), bailecito 2/5, cueca 2/7. Los que no coinciden suelen ser **secciones pegadas** (20 = 8 + 12, 19 = 7 + 12) o **una sección de 11 o 13 (falta o sobra un compás)**: son candidatos a mirar a ojo. Tabla completa: `node verificar-formas.mjs --tabla`.
**Regla aplicada (Juan, 23/11/2026): si las secciones de un tema coinciden con su forma, las barras dobles que leyó el modelo quedan confirmadas por los números** (una barra mal puesta rompería los 8, 12 o 6); se quitaron las dudas de barra de esos temas (9 dudas en 8 temas). Además, **la última barra de cada tema pasó a «final»** (36 temas). Las dudas de barra que siguen: 9 en temas sin estilo (no hay con qué compararlos), 9 en temas cuya estructura no coincide, 6 en fragmentos de Cajita y 7 en otros estilos o en dudas que mezclan otra cosa (la `/`, G o G7). Cuanto antes se aprueben los estilos, más temas se pueden verificar así.
**Falta cargar de Cajita:** el cuadro gráfico de patrones rítmicos básicos, el rasgueo (págs. 46-50) y las formas de carnavalito/huayno y rasguido doble (la fuente no da compases). Pasarlo a `data/` del motor requiere el revisión de Juan.

## Extensiones y el motor (23/11/2026, a raíz de una pregunta de Juan: «si la hoja dice b13, ¿por qué sería una mala lectura?»)
Las extensiones (9, 11, 13, b13, #11) **existen y están bien leídas**. Las dudas del modelo sobre ellas son sobre el **superíndice chico** (¿`C79` es `7(9)` o `7(b9)`?, ¿`b13` o `h13`?): las resuelve Juan a ojo. Lo que fallaba era la **notación**: el sistema no reconocía formas equivalentes. Se arregló en el normalizador (el 7 va implícito en 9 y 13: `C7(9#11)` = `C9#11`, `B79sus` = `B9sus`; `D-ø` = `Dø`; `G-6/9` = `G-69`; `B♭△6/9` = `B♭69`; `E-7♮11` = `E-11`): **acordes sin reconocer 26 → 13**.
**Lo que le falta al motor (`teoria.js`, impoluto: lo decide Juan):** `711` = `7(11)` (válido; el motor no lo tiene), `A#°b13` y `C#b9b5` (sin el 7 impreso). **`h11` NO es notación válida («no existe en música», Juan): `Bø11` queda en rojo para revisarlo a ojo; no se agrega al motor.** La `/` suelta: no suponer que es ritmo; la revisa Juan a ojo.
**Cajita se excluyó (23/11/2026):** sus 46 páginas no son temas enteros (19 fragmentos, 16 de rasgueos y un arreglo de «Agitando pañuelos» partido en 15 páginas, que ya está en Folcloreishon). Quedaron en `salida/_excluidos/` (con un LEEME); el revisor, el exportador y `verificar-formas.mjs` no los ven. Se vuelven a ver moviendo la carpeta a `salida/`.
**Estilo (regla de Juan):** si el título empieza con ZAMBA, CHACARERA… es ese estilo; el subtítulo impreso a veces es el estilo; «Aire de zamba/cueca/bailecito» = estilo + variante «Aire de …». Ya sugiere también Huella, Chaya, Chamarrita, Triunfo y Rasguido doble; y en el subtítulo, Canción, Kaluyo, Guarania y Chotis. Quedan 5 temas sin estilo (el título no empieza con el estilo): los decide Juan.

## Subtítulo y título dicen el estilo (revisión del 23/11/2026, 128 temas)
De 95 temas con subtítulo, **en 94 el subtítulo es el estilo** (y a veces trae la variante o simple/doble: «Chacarera Doble Trunca», «Cueca Cuyana», «Zamba salteña», «Vidala Chayera»). El título también lo dice en muchos («Zamba de…», «Chacarera de…», «Huella Mora»). Cruce: subtítulo y título coinciden en 3, **no hay conflictos**; solo el subtítulo en 58, solo el título en 22, solo el catálogo de Rossi en 7, ninguno en 5.
Prioridad de la sugerencia: 1) subtítulo impreso, 2) catálogo de Rossi (resuelve simple o doble), 3) título. Al aceptar un estilo que **explica por completo el subtítulo**, el subtítulo se mueve al estilo y no queda repetido (botón «⇒ sin subtítulo»). Se mantienen como subtítulo los que dicen otra cosa: «Canción trad. Cubana», «Huayno / Vidala», tiempos como «lento».
**Reglas confirmadas por Juan (23/11/2026):** el estilo puede estar **en cualquier parte del título** («Mensaje de chacarera», «Mi abuela bailó la zamba»; solo con las palabras que no significan otra cosa: no vale «gato», «huella», «triunfo», «vals»…), y **«Aire de litoral» es un estilo propio → «Aire del litoral»** (no una variante). «Aire de zamba/cueca/bailecito» sí es estilo + variante.
**Principio de Juan (23/11/2026): «se sugiere si es dudoso, si es seguro se pone».** Seguro = una sola opción desde el subtítulo, el título o el catálogo de Rossi; se completa solo al abrir el tema (el subtítulo que era el estilo pasa al estilo). Dudoso = dos opciones o texto de más; queda con botones.
Pendiente de decidir con Juan: «Aire de chacarera trunca» (dos variantes; se permite una), los tiempos («Chamamé lento», «Candombe lento») y los 7 temas ya aprobados con el subtítulo repetido (5, 9, 11, 13, 15, 17, 121).

## La tonalidad con la armadura, y las tablas en el motor (23/11/2026)
- **Armadura + acordes:** la armadura leída (bemoles o sostenidos) da dos candidatas (la mayor y su relativa menor); los acordes eligen. Comparada con los acordes, la armadura coincidió en 127 de 128 temas. Resultado: **119 tonalidades seguras (se ponen solas) y 9 dudosas (se marcan y se revisan)**; las 12 elegidas por Juan coinciden. Dudosas: *Candombe para Gardel* y *Zamba del Chaguanco* (la armadura choca con los acordes: posible armadura mal leída) y 7 con dos candidatas sin elegir (*Cartas de amor que se queman*, *Corazonando*, *Doña Ubenza*, *Guanuqueando*, *La Sacha Pera*, *Las Golondrinas*, *Zamba de mancha y papel*).
- **Regla de las tablas (Juan):** no se arman tablas a mano en el código de una herramienta. Se revisa si el motor tiene una; si no, se crea en el motor con su fuente y se lee de ahí. Hecho el 23/11: campo armónico generado desde `scale-catalog.json`; tabla de estilos en `datos/importados/estilos-folcloricos.json`. Antes, el sugeridor tenía tablas propias (campo armónico, estilos, variantes, catálogo): se sacaron.
- **Tres niveles en los estilos: género madre → estilo → variante.** Géneros madre: Folklore argentino (29 estilos, 14 variantes, 60 temas de catálogo), Jazz (12 etiquetas del repertorio: Medium Swing, Ballad, Waltz…), Brazil (Bossa Nova y Samba, del repertorio; «Brazil tiene Bossa nova y otros»: faltan completar) y «sin asignar» (Latin, Latin-Swing, Afro, Calypso). **La tabla es del género, no de los temas leídos: un estilo está aunque no tenga ningún tema** (Juan: *malambo* y *taquirari* están, 29 estilos del folklore). Jazz y Brazil todavía no tienen palabras para reconocerlos en un título; se ajusta después con Juan.

## Los que ya cumplen todas las reglas (23/11/2026)
Con las reglas nuevas, **30 de los 114 temas sin aprobar cumplen todo** (24 de Folcloreishon y 6 de La guitarra): estilo cierto, tonalidad segura, estructura que coincide con la forma, sin dudas ni acordes sin reconocer. **Se pasaron directamente a «aprobadas»** (Juan: sin filtro nuevo), marcadas `por: 'reglas'`. Los otros 84 no: 45 con dudas del lector, 29 con un estilo sin forma cargada en el motor (candombe, huayno, canción…), 22 con la estructura que no coincide, 14 con estilo de dos opciones, 9 con tonalidad dudosa, 7 con acordes sin reconocer.
Un error propio que se corrigió: `secciones()` devuelve objetos (`{n, cierre, abre}`), no números; `comparar-revision.mjs` los trataba como números y la parte «¿acertó la verificación de estructura?» daba todo «no coincide».

## Paréntesis, compases vacíos y aprobar (23/11/2026)
- **Tensión entre paréntesis al final** (`B7(11)`, `Bm7b5(11)`, `A#º(b13)`, `C7(b9,#11)`): el MOTOR la reconoce (`teoria.js`, campo `tension`; borrador a revisar). El lector solo prueba dos grafías contra el motor (`parsearAcordeLector`): no tiene teoría propia. Se exporta como viene, `B7(11)`.
- **Los acordes son ecuaciones (Juan, 2026-11-23):** el lector no necesita que le agreguen cada acorde: el motor calcula las notas desde los grados (`notasDeAcorde`). Si un acorde del libro queda en rojo, es que algún grado o símbolo no existe (8, 10, 12, 14, `h11`…) o se leyó mal.
- **Menor con b5 (`mb5`, `-b5`) con todas las alteraciones (Juan, 2026-11-23):** tríada disminuida (1 b3 b5), con b7 = semidisminuido, más tensiones 6, 9, 11, 13 con b/#. Está en el MOTOR (`-b5`, `-b57`, `-b5b7` + regla de tensión), no en el lector.
- **El exportador también toma el compás vacío como `%`.** Antes 7 temas aprobados no se podían exportar por eso.
- **Un acorde entre paréntesis es un acorde sugerido de la canción: está bien reconocido** (`(D)`, `(E-7)`, `(C/G)`). Se toma como el acorde de adentro y se dibuja con sus paréntesis. No hay que hacer nada con ellos. (Antes el sistema los marcaba «sin reconocer» y no dejaba aprobar la página.) La exportación a Machete todavía los lleva como acorde común, sin el paréntesis: pendiente.
- **Un compás vacío lleva el símbolo de repetición `%` por defecto** (65 compases en 16 temas), siempre que haya un compás anterior que repetir; un primer compás vacío sigue marcado.
- **El botón Aprobar sigue habilitado solo cuando no queda nada pendiente** (Juan, 23/11/2026: no lo quiero siempre disponible). Lo que bloqueaba eran los paréntesis y los vacíos, y eso se resolvió con las reglas.

## Reglas que decidió Juan (valen para todos los libros)
1. **Tonalidad:** se sugiere por los acordes (porcentaje de acordes dentro del campo de cada una de las 24 tonalidades, sin mirar la armadura). Con **100 %** de una sola tonalidad (sin empate, sin acordes sin reconocer) se pone por defecto; con menos, se sugiere con un clic.
2. **El `%`** va en la línea de acordes y funciona como un acorde: solo dice «repetí el anterior». Es `simile: true`; que no esté centrado no es una duda.
3. **Birritmia** (`6/8` con `3/4` superpuesto): se carga tal cual, campo `time_signature_alt`; se dibuja `6/8 (3/4)`. Es muy común en los libros de folclore argentino.
4. **Paréntesis en el cifrado:** las tensiones por encima de la 7ª (9, 11, 13 y sus alteraciones) van entre paréntesis: `C7(13)`, `C7(b9,#11)`. La alteración de la 5ª no (`C7#5`). Un `13` impreso sin 7 se respeta. Tabla completa en `../../docs/bitacora.md` (23/11/2026). Hoy vale solo para lo que sale de los libros; **llevarla al motor está pendiente**.
5. **Estilo madre + UNA variante** (sin tiempo): `Chacarera`, `Zamba`, `Chamamé`… son el estilo madre; lo demás es la variante.
   - Chacarera: **«Chacarera simple» y «Chacarera doble» son estilos**; «Trunca» es la variante (por ahora la única definida). Si es trunca se detalla; si no, no se pone nada.
   - Zamba: Carpera, Tucumana, Santiagueña… (a veces no se sabe).
   - Chamamé: Canción o Maceta. «Aire de zamba» cuando no es una zamba bailable.
   - Un título que empieza con «Chacarera…» tiene estilo Chacarera. En Folcloreishon el subtítulo impreso ES el estilo.
6. **Una sola ficha de aprobación:** «aprobada». No hay «revisada» (se sacó el 23/11/2026). El exportador pasa las aprobadas.

## Qué revisar en cada libro (lista para empezar uno nuevo)
- ¿El subtítulo impreso es el estilo, la variante o es otra cosa (letra, tempo, nota)?
- ¿Los títulos empiezan con el estilo («Chacarera de…», «Zamba de…»)?
- ¿Trae birritmia (dos compases superpuestos)? ¿Dónde está impresa?
- ¿Cómo imprime el bemol de la raíz (`Bb`, `B♭`, «b» chica)? ¿Y las tensiones (`713`, `7(13)`, `7^13`)?
- ¿Usa `%` en la línea de acordes? ¿Alguno comparte compás con un acorde? (hoy no está soportado: avisar)
- ¿Cómo marca casillas y ritornelos? ¿Trae anacrusa sin acordes?
- ¿Hay páginas de letra o índice? (el lector las deja como «sin partitura»)
- Corregir una página con el prompt ya ajustado y medir contra `_original` antes de lanzar el libro entero.

## Qué falta
- **Estilo sugerido (hecho el 23/11/2026):** el revisor sugiere el estilo por el subtítulo impreso o por el título (`nucleo/sugerir-estilo.mjs`); Juan lo aprueba con un clic, no se aplica solo. De una chacarera no se sabe si es simple o doble: ofrece las dos. Si el libro trae otras costumbres, ampliar ese módulo o crear un perfil por libro.
- Un compás con un acorde **y** un `%` en el mismo compás: no soportado.
- Reglas de paréntesis en `teoria.js`, los 1.410 temas y Machete (motor impoluto: lo revisa Juan).
- Machete ya dibuja los palitos de las barras de repetición, la birritmia y la variante; todo está anotado en `TECNOLOGIA/APPS/CAMBIOS_PARA_LA_WEB.md` como pendiente de publicar.

## Cosas del revisor que enseñaron algo
- **El revisor guarda lo que tiene en memoria.** Si un archivo `pNNN.json` se edita desde afuera con el revisor abierto, el próximo autoguardado lo pisa (pasó con `time_signature_alt` el 23/11). Cerrar el revisor antes de tocar un JSON a mano, y recargarlo (Ctrl+F5) después de cambiar su código.
- **El desplegable en blanco** (Tonalidad, a veces): el campo que falta tenía fondo semitransparente rojo y la lista del `select` lo heredaba; quedaba blanca con letra clara. Arreglado con fondo sólido (`editor.css`).
- **El SVG del lector tiene que coincidir con Machete** (acorde dentro del compás, grado arriba, casilla en medio): se igualó la geometría el 23/11/2026 y cualquier cambio de `MACHETE_MODAL/modulos/hoja.js` o `dibujo.js` se refleja también en `nucleo/svg-core.mjs`.
- **Probar sobre una copia:** el revisor admite otro puerto (`PUERTO_REVISOR=4390`) y otra carpeta si se copia `editor/`, `nucleo/` y `salida/` con el mismo árbol; así no se toca el trabajo de Juan.
