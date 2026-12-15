---
estado: borrador de diseño (para revisión de Juan; nada armado ni publicado)
actualizado: 2026-12-14
---
# Desafío de nivel v2: diagnóstico + necesidades

Base leída: `ideas/tests-sueltos/test-de-nivel-proto-1.html`, `PLAN.md`, `CLAUDE.md`, `MOTOR/NORMA_DEL_MOTOR.md`, `MOTOR/data/`, `MOTOR/datos/importados/estilos-folcloricos.json`, `BOMBO/bombo.js`, `TRABAJO/APRENDER/VOZ_DEL_ALUMNO.md` y `APRENDIZAJES.md`, `Juegos/desafio-nivel/` (app.json y `page.tsx`).
Supuesto: no existe `ideas/rasgueos/`; los únicos patrones de ritmo folclórico confirmados por Juan están escritos a mano en `BOMBO/bombo.js` (líneas 25 a 49, confirmados 17/7/2026).

## 1. Veredicto sobre el prototipo

| Qué | Dónde | Decisión | Por qué |
|---|---|---|---|
| Medición y contrato con `/desafio` (170 a 197), sonido (221, 545), diapasón SVG (238), partitura (518), rascar, portada y correcciones de Juan (881, 725, 897) | varias | Se usan tal cual (al diapasón se le suma «tocar casilleros») | Andan, están probados o son decisiones de Juan |
| Generadores de armonía, acordes y mástil | 267 a 673 | Se reutilizan como ítems de ELEGIR, cada uno en su dimensión | Calculan bien y cubren 4 niveles |
| Utilidades propias de teoría (`pcDe`, `mover`, `conLetra`, `deletrear`, mapa de semitonos de 400) | 203 a 208, 423 a 425 | Se reemplazan por `_comun/motor/teoria.js` | Hoy son un motor chico dentro de la app |
| Tablas escritas a mano: cadencias `CAD` (602), séptimas `SEPT` (644), préstamos de `gModalPrestado` (631), `CALID4` (426), figuras `FIG` (507 a 515), `HERRERA_Q` (475) | varias | Se pasan al motor como borrador y se leen de ahí | Rompen «un solo motor» |
| Nivel único (`nivelFinal`) | 831 | Se descarta | Junta 6 temas en una palabra y esconde perfiles desparejos (ritmo sólido con armonía inicial sale «intermedio») |
| La autoevaluación decide nivel inicial y largo del examen (`empezarExamen`) | 765 a 766 | Se descarta | «Recién empiezo» hace 3 preguntas y nunca puede salir avanzado; «Soy un Dios» arranca en nivel 4. El resultado queda atado a lo declarado, no a lo demostrado |
| Barras por tema en % | 858 | Se descarta | Con 3 a 8 preguntas hay 1 por tema: las barras muestran 0 % o 100 % por una sola respuesta |
| `CLAVE_TEMA` | 176 | Se descarta | Manda a la web Diapasón, Acordes, Escalas y Cifrado como «armonia»: el dato llega sin detalle |
| `gOido` | 291 | Se revive | Está escrito pero no figura en `GEN` (676) ni en `TEMAS` (259): Oído está muerto |
| `gCadencia` | 608 | Se corrige | Muestra los nombres de los acordes: se contesta leyendo, no escuchando |
| Tiempo agotado = «No lo sé» y baja de nivel | 811 | Se corrige | Castiga la velocidad en el mástil y la mezcla con el saber |
| Sube con 1 acierto y baja con 1 error | 805 | Se corrige | Con 4 opciones, adivinar acierta 1 de 4: un golpe de suerte sube un nivel |
| Herrera obligatorio desde nivel 3 | 774 | Se baja a ítem de Acordes y cifrado | Mide vocabulario de un libro (ej. qué es «omit»), no competencia |
| `gSeptima` en tema «Cifrado» | 493 | Pasa a Acordes | Pregunta fórmula, no cifrado |
| `gPasoDisminuido` | 668 a 669 | Se corrige | En Mi mayor, entre F♯m y G♯m arma F𝄪dim7; `corr` (668) no se usa |
| `gProg` | 468 | Se descarta | Repite `gMenorIIVI` y es el más fácil de adivinar |
| Herrera i:18 en los datos | 167 | Avisar | Dice «Caj7(9)» |
| Ritmo | 498 a 587 | Se mantiene como Lectura rítmica | Mide leer figuras, no tocar a tempo ni el ritmo folclórico, que es lo que diferencia a la escuela |

## 2. Modelo de competencias (7 dimensiones)

Entran: las 4 que más piden los alumnos (`VOZ_DEL_ALUMNO.md`: mástil 203 sesiones, ritmo y rasgueo 167, tríadas y funciones 179 y 180) más pulso, lectura rítmica y oído. Quedan afuera: improvisación y cambios de acorde (no se corrigen por cálculo sin micrófono: entran como objetivo y traba), oído melódico (caro y poco pedido; versión 3), canto con guitarra (traba).

E = ELEGIR entre opciones. P = PRODUCIR (tocar, marcar o armar). Fuente: G = generador del prototipo; N = ítem nuevo; M+ = hay que agregar al motor.

| Dimensión | Nivel 1 demuestra | Nivel 2 | Nivel 3 | Nivel 4 |
|---|---|---|---|---|
| **D1 Pulso** | Marca junto al clic, estable | Sigue el pulso cuando el clic se apaga | Marca el pulso sobre una base de chacarera sin clic | Marca negra con puntillo (6/8) mientras suena 3/4 |
| ítem | P toque (N) | P toque (N) | P toque (N, M+ ritmos) | P toque (N, M+ ritmos) |
| **D2 Ritmo folclórico y rasgueo** | Distingue de oído chacarera de zamba | Arma el patrón del bombo de chacarera en una grilla de corcheas | Toca a tempo los golpes del rasgueo de chacarera | Reconoce cuándo un compás cambia entre 6/8 y 3/4 (birritmia) |
| ítem | E 2 opciones (N, M+) | P grilla (N, M+) | P toque (N, M+) | E y P (N, M+) |
| **D3 Lectura rítmica** | Negras y silencios en cubos | Corcheas y silencios | Semicorcheas combinadas | Tresillos y sextillos |
| ítem | E `gRitmoCubos` | E `gRitmoFiguras(2)` y P «tocá lo que ves» (N) | E `gRitmoFiguras(3)` y P | E `gRitmoFiguras(4)` |
| **D4 Mástil** | Ubica notas naturales en cuerdas 6 y 5 | Marca todas las Do de cuerdas 6 y 5 hasta el traste 12 | Marca una tríada pedida en 3 cuerdas (cualquier digitación válida) | Marca un acorde drop 2 en una inversión pedida |
| ítem | P marcar (N) o E `gCascada(1)` | P marcar (N) | P marcar (N) o E `gMastil(3)` | P marcar (N) o E `gMastilDrop(4)` |
| **D5 Acordes y cifrado** | Arma C, Am con sus 3 notas | Reconoce la calidad por fórmula o diagrama | Arma cuatríadas y lee el bajo (C/E) | Lee tensiones: Bbmaj7(9), Dm7(11) |
| ítem | P armador de notas (N) / E `gNotasTriada` | E `gCalidad`, `gDiagrama` | P armador / E `gSeptima`, Herrera nivel 3 | P armador con `Teoria.parsearAcorde` / E Herrera nivel 4 |
| **D6 Armonía funcional** | Qué acordes van juntos (I IV V) | Campo armónico y función | Tonalidad de 3 acordes, cadencias, modos | Dominante secundaria, tritonal, préstamo modal, ii V i menor, disminuido de paso |
| ítem | E `gAcordesJuntos` | E `gCampo(2)`, `gFuncion`; P armador raíz + calidad | E `gTonalidadDeAcordes(3)`, `gModo(3)`, M+ cadencias | P armador / E `gDominanteSec`, `gTritonal`, `gModalPrestado`, `gMenorIIVI` |
| **D7 Oído armónico** | Mayor o menor | Marca cuándo cambia el acorde | Cadencia solo de oído (sin nombres) | Grado de un acorde dentro de una progresión |
| ítem | E `gOido` (revivido) | P toque (N) | E `gCadencia` sin texto | E (N, del campo armónico) |

**Qué hay que agregar al motor (borrador para Juan, en `MOTOR/datos/importados/`):** `ritmos-folcloricos.json` (patrones de bombo de `bombo.js` con su tempo y compás, más los golpes del rasgueo de chacarera y zamba que Juan escriba desde `rit-rasgueo-de-chacarera-movimientos-basicos.md`), `figuras-ritmicas` (lo de `FIG`), cadencias y préstamos modales. Sin eso, D1 niveles 3 y 4 y D2 entero no se arman.

**Tres ítems nuevos viables en navegador**

| Ítem | Cómo funciona | Cómo se corrige por cálculo |
|---|---|---|
| Marcar el pulso | Suena un clic (o la base de bombo del motor); la persona toca la pantalla o la barra espaciadora. Se guarda cada toque con `AudioContext.currentTime` | Se resta el retraso medio (así no importan el parlante Bluetooth ni la pantalla) y se mide la dispersión de los toques. Aprueba: dispersión ≤ 45 ms y como mucho 1 pulso perdido; en el nivel 2, además, el tempo no se corre más de 4 % sin clic |
| Grilla y toque del rasgueo | Nivel 2: grilla de 6 corcheas por compás, se encienden los golpes. Nivel 3: suena la base y se tocan los golpes | Grilla: igual a la fila del motor. Toque: cada golpe se lleva a la corchea más cercana con tolerancia de 70 ms; aprueba con 85 % de golpes y como mucho 1 de más |
| Marcar en el diapasón y armador | Se tocan casilleros del diapasón SVG; o se arma un acorde eligiendo raíz (12) y calidad (4 a 6) | Se compara el conjunto de notas con lo que calcula `teoria.js` / `mastil.js`: toda digitación válida vale. Adivinar el armador acierta 1 de 48 |

## 3. Algoritmo adaptativo

**Reglas**
1. Una escalera por dimensión. Arranca en el nivel que dice la autopercepción, recortado entre 2 y 3 («nunca lo vi» arranca en 1).
2. Sube: P acertado, o 2 E acertados seguidos en el mismo nivel (adivinar dos seguidas con 4 opciones: 1 de 16; con 2 opciones se piden 3).
3. Baja: un error o «No sé». «No sé» no muestra ningún mensaje negativo y se guarda aparte del error.
4. Corta la dimensión: 2 cambios de dirección, o 4 ítems, o 2 fallas en nivel 1, o 2 aciertos en nivel 4.
5. Tiempo de respuesta: se guarda, no cuenta para el resultado (salvo el pulso, que es tiempo). Sin cuenta regresiva.
6. Qué dimensiones: siempre D1 (2 tareas cortas), D2, D4, D5 y D6. D3 y D7 entran si la persona marcó interés, si su objetivo las toca (OBJ_OIDO lleva D7; TRB_RITMO lleva D3) y van menos de 6 minutos. Si dice «nunca lo vi» y no marcó interés: un ítem de nivel 1 y listo.
7. Tope: 22 ítems o 12 minutos. Pasados 9 minutos, cada dimensión que falte hace como mucho 2.

**Resultado por dimensión**: puntos por nivel (P acertado = 2, E acertado = 1). Nivel demostrado D = el más alto con 2 puntos o más y más aciertos que errores en ese nivel. D 0 o 1 = **inicial**; D 2 = **en camino**; D 3 o 4 = **sólido**. Si no se evaluó, «sin medir».

```
para cada dimensión d en orden(d, contexto):
  nivel = arranque(autopercepcion[d]); racha = 0; giros = 0; dir = 0
  mientras no corta(d) y no tope():
    item = banco(d, nivel, preferir P)
    r = responder(item)                  // ok | error | nose
    guardar(d, nivel, item, r, ms)
    si r == ok: racha++; si item.P o racha >= item.rachaNecesaria: mover(+1)
    si no: racha = 0; mover(-1)
  estado[d] = estadoDe(puntosPorNivel(d))
mover(s): si s != dir y dir != 0: giros++; dir = s; nivel = limitar(nivel + s, 1, 4); racha = 0
```

**Prueba por simulación** (script de Node junto a la app, 1.000 corridas por perfil). Cada perfil tiene un nivel verdadero por dimensión; acierta 90 % por debajo de su nivel y por encima adivina (25 % con 4 opciones, 2 % en P), y en algunos perfiles dice «No sé» la mitad de las veces que no sabe. Perfiles: parejo bajo, parejo alto, desparejo (ritmo 4, armonía 1), «adivinador» (todo al azar), «no sé honesto», pulso sintético con dispersión de 20, 60 y 120 ms. Pasa si: el estado coincide con el verdadero en 85 % o más; el adivinador sale «sólido» en menos de 5 % de las dimensiones; promedio ≤ 20 ítems y nadie pasa de 22.

## 4. Módulo de necesidades (va primero, ~90 segundos)

Va primero porque es corto, no tiene respuestas «mal» (calienta sin asustar) y decide qué dimensiones se miden.

| # | Texto | Opciones (código) | Qué revela |
|---|---|---|---|
| N1 | ¿Qué te gustaría poder hacer con la guitarra este año? (hasta 2) | Acompañar mi voz (OBJ_ACOMPANAR) · Tocar folclore: chacarera, zamba (OBJ_FOLCLORE) · Moverme por todo el mástil (OBJ_MASTIL) · Arreglar y rearmonizar canciones (OBJ_ARREGLAR) · Componer (OBJ_COMPONER) · Improvisar (OBJ_IMPROVISAR) · Sacar temas de oído (OBJ_OIDO) · Volver a tocar (OBJ_RETOMAR) | Qué quiere (lo que lo atrae). Opciones tomadas de la tabla 4 de `VOZ_DEL_ALUMNO.md` |
| N2 | ¿Qué te frena hoy cuando tocás? (hasta 2) | Cambiar de acorde a tiempo (TRB_CAMBIOS) · Ritmos y rasgueos (TRB_RITMO) · Ver todo el diapasón (TRB_MASTIL) · Rearmonizar (TRB_REARMONIZAR) · Improvisar (TRB_IMPROVISAR) · Leer cifrados y analizar (TRB_CIFRADO) · Cantar y tocar a la vez (TRB_CANTAR) · Sé teoría pero no la llevo a la guitarra (TRB_TEORIA_PRACTICA) | El momento de lucha. Las 6 primeras son las de Juan (`CTX.c3`) |
| N3 | ¿Con qué música te identificás? (varias) | Las de `CTX.c1`: EST_FOLCLORE, EST_ROCK, EST_JAZZ, EST_TANGO, EST_METAL, EST_TODO, EST_OTRO | Estilo para elegir ejemplos y oferta |
| N4 | ¿Cuánto hace que tocás? | Menos de 1 año (TOC_0) · 1 a 3 (TOC_1) · 3 a 10 (TOC_3) · Más de 10 (TOC_10) | Contexto; contrasta con los 36 cuestionarios (29 de 36 tocan hace más de 3 años) |
| N5 | ¿Qué pasó con lo último que empezaste a estudiar? | Lo terminé (EXP_TERMINE) · Lo dejé a la mitad (EXP_MITAD) · Lo dejé al principio (EXP_INICIO) · Lo sigo (EXP_SIGO) · Nunca seguí un método (EXP_NUNCA) | Experiencia anterior y costumbre; responde «casi nadie termina» |
| N6 | ¿Qué te impide practicar más? | Tiempo (OBS_TIEMPO) · No sé por dónde empezar (OBS_RUMBO) · Quiero abarcar todo junto (OBS_TODO) · Vergüenza de tocar (OBS_VERGUENZA) · Mi material está desordenado (OBS_DESORDEN) · Nada, practico bastante (OBS_NADA) | El miedo o la costumbre que frena la compra; tabla 3 de `VOZ_DEL_ALUMNO.md` |
| N7 (opcional) | Si querés, contame en una frase qué canción te gustaría poder tocar. No pongas tu nombre ni tu mail. | Texto, 200 caracteres | Repertorio pedido |

La pregunta «avatar» (`CTX.c2`, con «Soy un Dios») se mantiene si Juan quiere, pero ya no decide el nivel: pasa a ser la autopercepción global.

**Autopercepción por dimensión (un toque, antes de cada bloque):** «Antes de seguir: ¿cómo te llevás con …?» con 4 frases de conducta (no «bien / mal») más «No sé qué es», y una estrella «Me interesa aprender esto». Ejemplo Pulso: «Me cuesta seguir el metrónomo» · «Lo sigo, pero me apuro» · «Toco con metrónomo sin problema» · «Toco a tempo con otros y en 6/8». Ejemplo Armonía: «No sé qué es un grado» · «Conozco el campo armónico» · «Analizo canciones con grados» · «Uso dominantes secundarias y préstamos». Cada frase es un nivel A de 1 a 4.

**Brecha** (A = cree, D = demuestra, estrella = quiere):

| Tipo | Regla | Mensaje (idea; el texto es de Juan, ver §5) |
|---|---|---|
| Se subestima | D ≥ A + 1 | Sabés más de lo que pensás |
| Le falta llevarlo a la guitarra | A ≥ D + 2 | Lo conocés; todavía no sale cuando hay que hacerlo |
| Sabe y quiere profundizar | diferencia ≤ 1, estado sólido, con estrella | Tenés base: el paso siguiente es más fino |
| Coincide | diferencia ≤ 1 | Te conocés bien: este es tu punto |

Una diferencia de 1 no cuenta como brecha (es ruido de 2 a 4 ítems).

## 5. Devolución al alumno

Orden de la pantalla: (1) las dimensiones medidas con su estado en palabras (inicial / en camino / sólido), sin porcentajes ni números; (2) 2 o 3 hallazgos: lo más fuerte, la brecha más marcada y el hueco que más le importa (la dimensión más baja entre las que tienen estrella o traba); (3) un siguiente paso por hueco, con contenido que ya existe; (4) la oferta rascable de Juan; (5) «¿Te sirvió?»; (6) al final, mail opcional.

| Dimensión y estado | Siguiente paso (existe hoy) |
|---|---|
| D1 o D2 inicial / en camino | Curso Ritmos Folclóricos, clase 1 de chacarera (la que retiene) · app BOMBO · Club del Rasgueo |
| D3 | Tutoriales 5, 6 y 7 del PLAN · BUBBLETRONOME |
| D4 | Mini-curso gratis de tríadas (`/regalo`) · Triadfall · tutoriales 1 y 2 |
| D5 | Mini-curso de tríadas · tutoriales 3 y 13 |
| D6 en camino | Armonía Graficada · tutoriales 9 a 12 |
| D6 sólido | Armonía Aplicada · tutoriales 14 a 17 |
| D7 | EJERCICIOS_INTERVALOS (no hay curso: hueco de contenido) |

**Oferta:** `ofertaDe` (838) no se toca. Para darle el nivel que espera se calcula un «nivel para la oferta»: inicial si la mitad o más de lo medido está en inicial; avanzado si la mitad o más está sólido y D6 está sólido; si no, intermedio. Nota para Juan: hoy el inicial recibe Armonía Aplicada y el PLAN dice Ritmos Folclóricos; conviene que lo confirme.

**Textos para que Juan apruebe**

| Tipo | Texto propuesto | OK de Juan |
|---|---|---|
| Se subestima | «En [dimensión] te pusiste más abajo de lo que mostraste. Ya tenés esto: usalo.» | |
| Le falta llevarlo a la guitarra | «[Dimensión] lo conocés, pero en el desafío todavía no salió. Es lo más común: se arregla tocándolo con canciones.» | |
| Sabe y quiere profundizar | «[Dimensión] está sólido y querés ir más lejos. Ahí te puedo ayudar con detalle.» | |
| Coincide | «En [dimensión] te conocés bien. Este es tu punto de partida.» | |

## 6. Datos (guardado anónimo)

Navegador → Supabase directo con RLS: el rol anónimo solo puede **insertar**, nunca leer ni cambiar. Nada pasa por Vercel.

| Tabla | Columnas (tipo) |
|---|---|
| `desafio_sesion` | `id` uuid (lo genera el navegador) · `creado` timestamptz default now() · `version` text (ej. «v2.0», lista cerrada) · `origen` text (código de lista cerrada: bio_ig, reel, regalo, mail, youtube, whatsapp, web, otro) · `utm_campaign` text ≤ 40, solo `[a-z0-9_]` · `dispositivo` text (movil, pc) · `usuario_id` uuid nulo (solo con sesión iniciada: RLS exige `usuario_id = auth.uid()`) |
| `desafio_evento` | `sesion_id` uuid · `n` smallint 1 a 80 · `tipo` text (necesidad, autopercepcion, item, resultado_visto, oferta_clic, util) · `dimension` text (D1 a D7) · `item` text (código estable `D6.4.tritonal`) · `nivel` smallint 1 a 4 · `formato` text (E, P) · `respuesta` text (ok, error, nose, pasada) · `ms` int 0 a 600000 · `valor` text ≤ 40 (código elegido) |
| `desafio_resultado` | `sesion_id` uuid PK · por dimensión: `estado_d1` … `estado_d7` smallint (0 sin medir, 1, 2, 3) · `cree_d1` … smallint · `quiere_d1` … boolean · `obj` text[] · `trabas` text[] · `estilos` text[] · `toca` text · `ultimo_estudio` text · `freno` text · `brecha` text · `nivel_oferta` text · `duracion_seg` int · `libre` text ≤ 200 |

**No se guarda:** nombre, mail, IP, ubicación, ni el texto de las opciones (solo códigos). El mail opcional va por el camino de leads que ya existe, sin el `sesion_id`, salvo que Juan decida unirlos con consentimiento (§10).

**Defensas contra un navegador malicioso:** CHECK con listas cerradas para cada código y `<@` para los arreglos; largos máximos; `unique (sesion_id, n)`; disparador que rechaza eventos de una sesión de más de 2 horas o con más de 80 eventos. El análisis lee una vista `desafio_valido`: sesiones terminadas, de 3 a 40 minutos, mediana de respuesta ≥ 800 ms, y sin respuestas todas en la misma opción. Lo que pase el filtro y sea basura se nota como ruido, no rompe nada.

**Abandono:** el último `n` de cada sesión sin resultado. **Google Analytics:** solo `desafio_inicio`, `desafio_bloque` (con dimensión), `desafio_fin`, y cada botón con `data-analitica` (`desafio_empezar`, `desafio_paso_d4`, `desafio_oferta_1a1`…).

**Con cuenta:** la tabla `desafio_nivel` (migración 0130, otro repo) sigue igual; se le suma una columna `sesion_id` nula para enlazar. Si la persona hace el test sin cuenta y después entra, el resultado pendiente (lo que ya hace `page.tsx`) sube con su `sesion_id`.

## 7. Análisis para Juan

Mínimo para mirar cualquier tabla: 30 casos por celda; antes de eso se muestra «pocos datos».

| # | Pregunta | Tabla de salida | Regla de decisión |
|---|---|---|---|
| 1 | ¿Dónde se va la gente? | paso · empezaron · siguieron · % que se va | Si un paso pierde 10 puntos más que el anterior, se acorta o se cambia ese ítem |
| 2 | ¿Qué hueco tienen los que quieren X? | objetivo × dimensión: % en inicial y en camino | Hueco con 40 % o más y 30 casos: candidato a contenido |
| 3 | ¿Qué piden que no tenemos? | dimensión con estrella × contenido existente | Interés alto y sin contenido (hoy D7): se graba primero |
| 4 | ¿Creen saber más de lo que muestran? | dimensión × tipo de brecha, y por origen | Si «le falta llevarlo» pasa 35 % en una dimensión: contenido que muestre el uso con una canción |
| 5 | ¿La traba que dicen coincide con lo que muestran? | traba × estado de la dimensión | Si no coincide, el texto de venta habla de lo demostrado, no de lo declarado |
| 6 | ¿Qué ítem no sirve? | ítem · nivel · % acierto · % «No sé» · tiempo | Más de 90 % o menos de 10 % de acierto en todos los niveles: se revisa. Con 300 a 500 sesiones se recalibran los niveles |
| 7 | ¿Qué puerta trae a quién? | origen × terminó × estado mediano × clic en oferta | Se invierte en la puerta con más clics en oferta por sesión terminada |
| 8 | ¿Qué oferta se toca según el perfil? | hueco principal × oferta vista × clic | Oferta con menos de la mitad de clics que las otras, para el mismo perfil: Juan cambia texto o producto |

**De hueco frecuente a contenido** (en este orden, cada escalón solo si el anterior respondió): 1) ¿hay ficha en `MOTOR/biblioteca/`? 2) tutorial corto de la lista del PLAN (un día de grabación); 3) si el tutorial se mira, desafío de la comunidad de una semana; 4) si el desafío junta gente, módulo o curso. La pregunta 2 de la tabla elige el tema; la 8 decide la venta.

## 8. Integración con /desafios

El diagnóstico vive en `/desafio` (singular, público, ya existe `page.tsx`). Los desafíos de la comunidad (video + tarea) siguen separados: el resultado solo recomienda uno según el hueco. El código de ítem es el mismo en los dos lados, así el ejercicio puede reusar el ítem.

| Desafío sugerido | Qué reusa | Costo |
|---|---|---|
| Pulso firme con chacarera: 7 días marcando el pulso sobre la base del bombo, con la dispersión en ms como registro | ítem D1 + BOMBO | Bajo, cuando exista la tabla de ritmos en el motor |
| Todas las Re menor en 3 cuerdas: marcar las digitaciones en el diapasón, una por día | ítem D4 de marcar | Bajo |
| Birritmia: tocar 6/8 contra el bombo en 3/4 | ítem D1 nivel 4 + BOMBO | Medio: necesita el rasgueo de Juan en el motor |

## 9. Definición de terminado

1. Ninguna tabla de teoría en la app: el chequeo de `sincronizar-motor.mjs --verificar` pasa sin avisos.
2. Simulación del §3 pasa todos sus umbrales y queda guardada con su salida.
3. Ítems P probados en celular Android, iPhone y PC, con y sin auriculares Bluetooth: dispersión de una persona que sabe ≤ 45 ms.
4. Duración mediana ≤ 10 minutos con 5 alumnos conocidos; Juan está de acuerdo con el estado de cada dimensión en al menos 4 de los 5.
5. Funciona sin sonido: los ítems de audio muestran «Pasar» y no cuentan.
6. Inserción anónima probada: el rol anónimo no puede leer; un código fuera de lista se rechaza.
7. Sin frases prohibidas ni acordes con «^» o «-» en ningún texto (búsqueda automática).
8. Cada botón con `data-analitica` y anotado en el catálogo.
9. Accesibilidad y rendimiento con los skills `revisar-accesibilidad` y `revisar-rendimiento`.

**Riesgos que quedan:** niveles sin calibrar hasta tener datos; sonido sintético en oído y ritmo (no es la guitarra de Juan); muestra sesgada por la puerta de entrada (por eso se guarda el origen); el texto libre puede traer datos personales; D2 depende de que Juan escriba los patrones de rasgueo; los ítems de toque no miden la mano en la guitarra (para eso haría falta micrófono, versión 3).

## 10. Decisiones de Juan

| Decisión | Recomendada | Por qué |
|---|---|---|
| Patrones de rasgueo y bombo al motor | Sí, desde `bombo.js` y tu material de chacarera | Sin eso no hay D2 y es lo que diferencia la escuela |
| Largo | Tope 22 ítems / 12 min, mediana 10 | Más largo se abandona |
| Qué pasa con «avatar» y «Soy un Dios» | Queda como autopercepción, no decide el nivel | Hoy limita el resultado |
| Oferta del inicial | Confirmar Armonía Aplicada o Ritmos Folclóricos | El código y el PLAN dicen cosas distintas |
| Ofertas por hueco (tabla del §5) | Aprobar o cambiar | Son tuyas |
| Textos de brecha (§5) | Aprobar o reescribir | Son tuyos |
| Mail opcional unido al resultado | No unir, salvo con casilla de consentimiento | Si se une, deja de ser anónimo |
| Micrófono para escuchar la guitarra | Para la versión 3 | Permisos, ruido y iPhone |
