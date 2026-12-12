# Bitácora del motor de teoría musical


Registro de ideas de mejora, decisiones de nombres/grafía y pendientes de
verificación académica para `APPS/MOTOR_TEORIA/`. No es un changelog de qué se
implementó (eso lo documenta cada `CLAUDE.md`/plan de cada proyecto) — es el lugar
donde se anota **lo que todavía no se hizo pero no hay que olvidar**, con fecha y
motivo, para retomarlo en una sesión dedicada.

Creada el 17/09/2026 a partir de `JNGUITARRA_V2/docs/plan_motor.md` (Sección 8,
pregunta 6).

## Cómo usarla

- Una entrada por idea/pendiente, con fecha, de dónde salió y qué falta decidir o
  verificar.
- No se borra una entrada al "resolverla del todo" mientras la teoría no esté
  verificada contra fuente — se marca como resuelta y se deja el rastro.
- Las decisiones de grafía/nombre de escalas y acordes (Sección 8, pregunta 6 de
  `plan_motor.md`) se registran acá, no en el plan.

## 11/12/2026 — Rasgueos de chacarera y zamba como datos (BORRADOR, falta revisión de Juan)
`datos/importados/rasgueos-borrador.json`: las 8 capas de cada uno, leídas mirando los PDF de `TRABAJO/MATERIAL/ritmo/`, con el patrón de bombo de `APPS/BOMBO`. Los títulos de cada capa los escribió Claude. Lo usa `APPS/ideas/rasgueos` vía `node MOTOR/herramientas/generar-rasgueos/generar-rasgueos.mjs`. Quedan sin cargar: movimientos básicos (6/8) y birritmia.
A prueba (pedido de Juan): zamba capas 5 a 8 con `"brazo": "semicorcheas"` (el brazo sube y baja en semicorcheas y toca solo lo escrito). Para volver atrás: quitar esa marca y regenerar.
Después (mismo día): cada ritmo lleva `nivel` (hoy 1) y `nombre` = estilo, para la lista Estilo · Nivel; y `acordes_para_elegir` (12 raíces × 8 tipos: mayor, menor, 7, m7, maj7, 6, m7(b5), dim7) para elegir acordes en el cifrado de la app. **Espera revisión de Juan:** esa lista de tipos, las posiciones de los acordes y los patrones.
`datos/importados/digitaciones-abiertas-borrador.json` pasó de 3 acordes a tener acordes abiertos y formas con cejilla (posiciones propuestas por Claude, **a revisión de Juan**). El generador comprueba por cálculo que no suene ninguna nota ajena; si un acorde con tensiones no tiene forma, se dibuja sin las tensiones.

## 28/11/2026 — Cierre: Libro grande, IA local y respaldo (traspaso completo en `CEREBRO_LIBRO_GRANDE_ESTADO.md`)
Hecho: modo Libro grande (widgets), buscador BM25 local, `/api/preguntar` con Ollama (`D:\OLLAMA`, qwen2.5:3b-instruct + bge-m3 ya bajados), Okazaki traducido dentro del visor, 10 fichas nuevas, biblioteca de acordes del libro de Juan renderizada. Pendiente clave: verificar que el chat devuelva texto (la prueba tardó 42 s sin texto capturado), completar y verificar la copia a D (robocopy lanzado), pasar la biblioteca de acordes a JSON, unificar fichas repetidas (con OK de Juan).

## 23/11/2026 — Regla de paréntesis en el cifrado de acordes (decidida; falta aplicarla al motor)

**Cómo salió:** el libro de folklore trae `C` con `713` en superíndice. El motor no tiene la calidad `713` (su forma es `13`). Juan pidió escribirlo `C7(13)` y definir cuándo van paréntesis. Búsqueda web: es **convención, no regla universal** (Maricopa, Dobrian); Berklee y los apuntes en español/portugués ponen las tensiones entre paréntesis (`C7(#11)`, `D7(b9)`, `C7M(9,#11,13)`); Puget Sound: sirve para ver que la alteración es de la tensión y no de la raíz. No se pudo confirmar qué hacen el Real Book ni Ted Pease.

**Regla de Juan (esto manda): las TENSIONES por encima de la 7ª (9, 11, 13 y sus alteraciones) van entre paréntesis; lo que está dentro de las notas hasta la 7ª no.**

| Caso | Se escribe | Paréntesis |
|---|---|---|
| Tensión natural sobre la 7ª | `C7(13)`, `C7(9)`, `C7(11)` | Sí |
| Tensión alterada | `C7(b9)`, `C7(#9)`, `C7(#11)`, `C7(b13)` | Sí |
| Alteración de la 5ª | `C7b5`, `C7#5` | No |
| Varias tensiones | `C7(b9,#11)` (una pareja, con coma); con `#5`: `C7#5(#9)` | Sí |
| `13` o `9` impreso SIN el 7 | se respeta tal cual (`C13`: el 7 está implícito) | No |
| `sus`, `add`, `6`, `69` | sin cambio | No |

**Hecho (solo lo que sale de los libros):** `MOTOR/herramientas/lector-partituras/nucleo/svg-core.mjs` → `normalizarCifrado` reconoce `7(13)`, `713`, `7(9)`, `A-7(9)`, `∅`; `calidadVisible` dibuja la calidad con la regla.
**PENDIENTE (sin hacer, a decidir con Juan):** llevarla al motor: `_comun/motor/teoria.js` (hoy `13`, `7b13`, `7b9`… sin paréntesis), los 1.410 temas de jazz y Machete Modal, que dibuja con el nombre del motor y por eso **no** mostrará los paréntesis de los temas de folklore hasta entonces. Motor impoluto: cambio con revisión de Juan y casos de control §14 nuevos.

## 23/11/2026 — Tabla de estilos en el motor (género madre → estilo → variante) y campo armónico generado (borrador)
Regla de Juan: no se arman tablas a mano en una herramienta; se revisa si el motor tiene una y, si no, se crea en el motor. El lector tenía tablas propias (estilos, variantes, catálogo de temas, campo armónico); se pasaron al motor:
- `datos/importados/estilos-folcloricos.json` (**borrador para revisión**): géneros madre Folklore argentino / Jazz / Brazil / sin asignar; estilos con región, forma (clave de `formas-folcloricas-cajita.json`) y ficha de la biblioteca; variantes; catálogo de temas de Rossi; estilos propios («Aire del litoral»). Fuentes: Cajita, Folcloreishon, Juan y el campo `e` del repertorio de jazz (`temas-v1.json`, 18 etiquetas). *Malambo* y *taquirari* quedan en la tabla (Juan, 23/11/2026: son estilos del folklore argentino y deben estar aunque no haya temas; faltan región y forma).
- El campo armónico mayor y menor se **calcula** desde `data/scale-catalog.json` (Jónico, Eólico y menor armónica) apilando terceras (§6): ya no hay tabla escrita a mano.
- Pendiente: completar Brazil (choro, baião…), decidir si Medium/Up Tempo/Even 8ths son estilo o tempo, y reconocer Jazz y Brazil en títulos y subtítulos.

## 23/11/2026 — Formas de la música folclórica (de Cajita) y probabilidades (borrador para revisión)
Juan pidió leer todos los cuadros y textos teóricos de Cajita de Música Argentina, sacar los promedios de las canciones, comprobar que coinciden y llevar la regla al motor. Hecho como **borrador** (el motor es impoluto: nada pasa a `data/` sin el revisión de Juan):
- `datos/importados/formas-folcloricas-cajita.json`: forma, compases de INTRO y de cada período por especie (zamba, chacarera simple y doble, trunca, cueca cuyana y norteña, bailecito, gato, escondido, huella, triunfo), secuencias armónicas de las introducciones, birritmia y los géneros sin forma fija. Fuente citada con páginas.
- `datos/importados/formas-folcloricas-probabilidades.json`: lo que se observa en 128 temas leídos (Folcloreishon y La guitarra en el folclore): probabilidad de cada largo de intro y de sección, cierre de la intro y repetición del 1.er período.
- `herramientas/lector-partituras/verificar-formas.mjs`: compara cada tema con las reglas (secciones por barras).
Resultado: la teoría coincide con lo observado (gato 5/5, chacarera doble 7/8, simple 6/7, zamba 21/36 + 6 con intro admitida). Lo que parecía raro (chacarera con intro de 6, secciones de 4 o 6) lo explica la fuente: la INTRO vuelve entre las A como interludio. Pendiente: patrones rítmicos (gráfico), rasgueo y revisión de Juan para pasar a `data/`.

## 23/11/2026 — Estilo según cada libro (propuesta, sin hacer)

**Lo que dijo Juan:** en el folclore, un título que empieza con CHACARERA tiene estilo Chacarera; en *El libro de Folclore* (Folcloreishon) los subtítulos impresos SON el estilo. Cada libro hay que revisarlo.
**Hoy:** el lector solo copia lo impreso (`subtitle` y `style` solo si hay texto aparte) y Juan completa `style` a mano en el revisor. Resultado en las 9 páginas leídas: subtítulo impreso en 6 temas (Huayno, Candombe lento, Chacarera, Zamba, Zamba, Chacarera Trunca) y los de título «Chacarera…» sin subtítulo.
**Propuesta:** un **perfil por libro** (`lector-partituras/perfiles/<libro>.json`) que el CÓDIGO aplica después de leer (no el modelo): (1) `subtitulo_es_estilo`: el subtítulo pasa a `style` y deja de ser subtítulo; (2) `estilo_por_titulo`: si no hay estilo y el título empieza con una palabra de la lista (Chacarera, Zamba, Gato, Cueca, Carnavalito, Milonga, Huayno, Vidala, Candombe…), se propone ese estilo. Lo deducido queda marcado para que Juan lo confirme en el revisor (como la tonalidad). Cada libro nuevo trae su perfil, con lo que hay que revisar en él.
**Decidido por Juan (23/11/2026):** el estilo se **sugiere** por el título (y por el subtítulo impreso) y él lo aprueba; «Chacarera simple» y «Chacarera doble» son estilos y «Trunca» la variante. **Hecho:** `nucleo/sugerir-estilo.mjs` + botones en el revisor. El perfil por libro como archivo queda para cuando un libro lo necesite.

## 10/11/2026 — Los dos árboles (Folclore y Jazz), las fichas, el visor y lo que queda

**Lo que decidió Juan (esto manda; lo escrito antes puede cambiar):**
- **Dos árboles:** **Folclore** (orientado al programa de la LEMPA: música argentina) y **Jazz** (orientado a Berklee). Tango queda **aparte por ahora** (más adelante, quizá otro árbol).
- **Cuatro pilares transversales, que se estudian a la vez** (no son pasos ni van en orden): **Teoría** (se entiende con la cabeza), **Audiopercepción** (se entrena con el oído), **Técnica** (se ejecuta con el cuerpo; incluye la improvisación) y **Ensamble** (se conecta con otros; incluye el **Repertorio**: canciones, partituras, letras y cifrados). **Tecnología** queda **reservada** (no la va a abarcar por ahora). **Filosofía** (su forma de enseñar) atraviesa todo y no es un pilar.
- **Los géneros** (chacarera, zamba, gato, vidala, huayno) **son estilos**: van en Ensamble › Repertorio, no en Teoría. La **composición** es transversal a toda la música (la guitarra la usa como herramienta).
- **Una ficha puede estar en varios pilares y en los dos árboles.** Así, al pedir «un curso de improvisación en el jazz», debe aparecer todo lo relacionado con criterio (lo que «se apoya en» y lo que se usa en ella).
- **Los «pasos»** (cuántos pasos de «se apoya en» hay antes) no son un orden obligatorio: quedan como **una forma de organizar** (filtro «Paso» y vista «Por pasos»).
- **El CANON no manda:** es viejo, estático y **hay que rehacerlo** con lo nuevo. **PERFILES PEDAGÓGICOS** son de Juan y también cambian. Las frases y la forma de hablar de Juan (transcripciones y notas de Gemini) se usan para actualizar el canon.
- «No voy a enseñar algo que no sé»: cada ficha lleva su **dominio** (por confirmar / lo enseño / lo estoy aprendiendo / previsto), que confirma Juan.

**Lo que se hizo:**
1. **Cancioneros a texto** (`herramientas/pdf-a-markdown/convertir_lote.py` ahora cubre `cancioneros`): 30 de 130 PDF convertidos (5 cancioneros de tango enteros, Grela, tres trabajos de jazz, partituras sueltas casi vacías); 75 con texto ilegible y 25 escaneados esperan OCR. `INVENTARIO.md` al día.
2. **Lectura de `datos/nuevos`** (5 PDF de Berklee Online: handbooks de teoría/armonía/ear training y de producción, y 3 planes de ejemplo de composición y producción; **ninguno es de guitarra**). Solo se leyeron; todavía no están convertidos a texto.
3. **64 fichas esqueleto** en `biblioteca/conceptos/` (`estado: borrador`), con árbol, pilares, categoría y subcategoría, «se apoya en», dominio, peso en las sesiones (notas de Gemini) y fuentes (LEMPA, Berklee, tu material). El «peso» mide lo que se **pregunta**, no lo que se enseña bien. Las fichas son la **fuente de verdad**.
4. **`biblioteca/INDICE.md`** (se genera solo) y **`visor-arboles.html`**: tres vistas (**Árbol** de izquierda a derecha: Folclore/Jazz → pilares → categorías → fichas, plegable; **Grafo** con fuerzas; **Por pasos**), filtros (árbol, pilar, paso, nivel, «solo posibles huecos», búsqueda).
5. **Edición con guardado automático** (`ABRIR_VISOR_ARBOLES.bat`, servidor local en `127.0.0.1:4311`): cada cambio se guarda solo en la ficha y deja el índice al día; no deja armar círculos de «se apoya en». Sin el `.bat`, el visor es solo lectura. Detalle: `herramientas/visor-arboles/CLAUDE.md`.

6. **El árbol como forma de trabajo de Claude** (pedido de Juan: no tiene que quedarse en un visor): `herramientas/visor-arboles/consultar.mjs` arma el **expediente** de una temática (ficha, en qué se apoya y qué se apoya en ella, cobertura de los cuatro pilares, material con rutas reales, huecos) y la **propuesta de curso** (`--curso`). Cada ficha tiene ahora `material:` con rutas reales (53 de 64 fichas, 91 archivos; los PDF de Berklee de `datos/nuevos` figuran sin pasar a texto). El comando `/motor` parte del árbol (no de búsquedas sueltas) y hay un comando nuevo `/curso <temática>`. Se corrigieron las reglas que decían «el CANON manda» (`CLAUDE.md` de la raíz, `MOTOR/CLAUDE.md`, `biblioteca/LEEME.md`, `/motor`). No se movió ninguna carpeta: el árbol es el índice que las ordena.

7. **Canon vivo (primera versión, 10/11/2026).** `canon/` se ordenó en `vivo/` (lo que Claude lee), `fuentes/` y `archivo/` (el CANON de junio: **ya no manda**). Se escribió `vivo/COMPARACION_2026-11-10.md` (tus 335 transcripciones: ~1,9 millones de palabras tuyas; Bellora, Herrera, LEMPA, tu libro V2 y OPI) con lo que se confirma, los matices y 10 propuestas (`REGISTRO_DE_CAMBIOS.md`, P1-P10). Hallazgos: **PAT = Práctica, Autoconocimiento y Teoría y viene de OPI 2.0 (Franco Pisso)**, tu referencia (el Briefing de junio y Gemini escribieron «Trabajo»); «espiral» es de Bellora y no lo decís; el «20/80» no está en Bellora; las funciones y los grados (no las tríadas) son hoy lo más central. Archivos: `vivo/FILOSOFIA`, `NOTACION_Y_NOMBRES`, `SISTEMAS_PROPIOS`, `HERRAMIENTAS_DE_GUION`, `MOLDE_DE_MATERIAL_DE_CURSO`, `PERFILES_DE_ALUMNOS` (sin nombre de alumno), `REGISTRO_DE_CAMBIOS`. Las guías y las planillas se convirtieron a Markdown; la planilla de núcleos (tiene nombres de alumnos) quedó solo en `.xlsx` para Juan y su versión `.md` no los trae. «Investigación» y «Plan de contenido» (estrategia de negocio) se movieron a `DIRECCION/estrategia_junio_2026/`.
8. **Curso OPI 2.0 como fuente de referencia** (`canon/fuentes/OPI_2.0_REFERENCIA.md`): 9 manuales de Franco Pisso (© 2026: se resume, no se copia). Se extrajo el **molde del material** (portada con promesa, barra del valor PAT, «antes de arrancar», pregunta que dispara, caso con referencia, ejercicio, comunidad, fundamento) y los **conceptos para guiones** (estructura, posición serial, pico-final, historias, el «porque», pausa, canvas de oratoria…), que quedaron en `vivo/HERRAMIENTAS_DE_GUION.md` y `vivo/MOLDE_DE_MATERIAL_DE_CURSO.md`. Se leyeron títulos y fragmentos, no las ~400 páginas.
9. **`/aprenderdemi`** ahora alimenta el canon vivo (propone en `REGISTRO_DE_CAMBIOS.md` y en las notas; nunca pisa lo confirmado) y hay un alias `/aprendedemi`. Se actualizaron las referencias al canon viejo (`AVATAR`, `CRITERIOS`, `CAMPANAS`, `FUENTES` de voz, `/motor`, `/contenido`, `CEREBRO`, `INDICE`, `MAPA.html`).
10. **Cierre del canon (10/11/2026).** Juan confirmó las propuestas **P1 a P10**, con dos ajustes: el **III pasa a «tónica»** (más simple) y el 20/80 se toma como suyo con la forma «**10 % dibujar, 10 % entender, 80 % tocar**». Quedó aplicado en `vivo/FILOSOFIA.md`, `vivo/NOTACION_Y_NOMBRES.md`, `vivo/SISTEMAS_PROPIOS.md` y `vivo/MOLDE_DE_MATERIAL_DE_CURSO.md`; el detalle, en `vivo/REGISTRO_DE_CAMBIOS.md`. **Regla nueva:** ante un choque entre el canon y lo que Juan pide hoy, **se le pregunta a Juan de la sesión** (no manda ninguna versión). Se pasaron a Markdown las **18 transcripciones de los videos nuevos** (`datos/transcripciones/videos-2026-11/`, fuera de git hasta que Juan las revise) y se actualizaron `NOTAS_DE_APRENDIZAJE_DE_SESIONES.md` y este pendiente.

**Lo que queda pendiente (por prioridad sugerida):**
- **(hecho 10/11) Canon vivo confirmado:** las **P1 a P10** están confirmadas o ajustadas en `canon/vivo/REGISTRO_DE_CAMBIOS.md`, con su historial. **Queda:** actualizar `PERFILES_DE_ALUMNOS` (lo hace Juan); leer la **«Triple D»** de OPI (el manual la deja en blanco y falta el video de la Unidad 2, clase 6); probar el Canvas de video; decidir si la escasez entra en los guiones.
- **(hecho 10/11/2026) Rehacer el CANON** como «canon vivo»: el viejo quedó en `canon/archivo/` y **ya no manda**; la regla «la fuente de verdad es el CANON» se cambió en `CLAUDE.md` de la raíz, `MOTOR/CLAUDE.md`, `biblioteca/LEEME.md` y `/motor`. Poblado con las transcripciones, las 401 notas de Gemini, LEMPA, Berklee, tu libro y OPI 2.0.
- **ALTA — Revisar el esqueleto en el visor:** mover, sacar o sumar fichas; confirmar el **dominio** de cada una; escribir los textos («Qué es», frases de Juan). Definir con sus palabras **P.A.T**, **M.M.M**, «tocar antes de explicar», «capas» y «satisfacción inmediata» (las fichas de Filosofía solo tienen el nombre).
- **MEDIA — Programas que faltan:** los de las otras materias de la LEMPA (Armonía, Audioperceptiva, Ensambles; solo tenemos Instrumento principal I) y un plan de guitarra de Berklee (buscar en la web oficial con OK de Juan; no descargar sin pedirlo).
- **MEDIA — Audiopercepción** es el pilar más flojo (poco material y casi sin libros convertidos); **Ensamble/Tecnología** también. Revisar si «huayno» (0 menciones) es un tema a cubrir.
- **MEDIA — Armar cursos desde el árbol:** pedir «curso de improvisación en el jazz» y que salga lo relacionado, ordenado por «se apoya en», con los huecos marcados (el esqueleto ya guarda las relaciones; falta la consulta).
- **BAJA — Texto:** OCR de ~100 cancioneros, 35 libros y 34 materiales de clase; pasar a texto los 5 PDF de `datos/nuevos`; revisar 7 notas de Gemini; confirmar el número de libros (las notas decían 23; hay 18 de libros más 35 de material).
- **BAJA — Obsidian:** abrir `MOTOR/biblioteca` como bóveda propia (no la carpeta grande); decidir si los textos de `libros-md` se enlazan con un acceso directo (junction) dentro de la bóveda; filtros de exclusión (README, CLAUDE, PLAN_).
- **BAJA — Tango** como árbol aparte; **Tecnología** (grabación, notación, IA) cuando Juan decida.

## 29/09/2026 — Catálogo ampliado desde "Diagramas de mástil"

Sumadas al motor 6 escalas (grupo "Exoticas y bebop") y 10 acordes (el power chord se descartó); renombrados los
modos de Messiaen 1 y 2 con el nombre de la escala repetida entre paréntesis. Detalle y
fuentes en `motor-teoria-musical.md` §5 ("Sumadas el 29/09/2026"). Queda pendiente la
verificación de fuente del resto de las "Exóticas". **Diagramas de mástil solo toma el Bebop**: las 4 exóticas (Húngara menor/mayor, Enigmática, Kumoi) están en el motor pero fuera de la herramienta hasta que Juan las revise.

## Pendientes

### 17/09/2026 — Sesión de revisión de teoría (aparte, futura)

Origen: `JNGUITARRA_V2/docs/plan_motor.md`, respuestas de Juan a la Sección 8. El
plan de fases M1-M9 ordena la estructura del motor y su sincronización con las apps
de `JNGUITARRA_V2`; deja pendiente para una sesión propia y posterior:

- **Verificación académica de las escalas exóticas** (Húngara mayor, Húngara menor,
  Española heptatónica, Flamenca, Enigmática): confirmar fórmula exacta y fuente
  citada de cada una antes de darlas por definitivas — hoy entran al catálogo bajo
  la categoría "Exóticas" a partir de lo que pidió `TONNETZ_PLANO`, sin la revisión
  de fuente todavía.
- **Superposición de escalas entre tradiciones**: Juan señaló que matemáticamente
  hay escalas que son la misma fórmula de intervalos pero reciben nombres distintos
  según la región/tradición (folclore vs. jazz, por ejemplo). Falta un repaso
  específico para detectar estos casos en el catálogo ampliado y decidir cómo
  documentarlos (¿alias del mismo `id`, o entradas separadas con nota cruzada?).
- **Dominantes secundarios y sustitutos en tonalidad menor**: se decidió extenderlos
  (hoy documentados como "fuera de alcance"), pero falta la fuente académica
  puntual que confirme el tratamiento correcto en menor (natural/armónica/melódica).
- **Reorganización del motor en categorías**: pasar de listas planas (escalas,
  acordes, armonía) a una estructura por categorías con contexto (armonía,
  conceptos teóricos, etc.) — decidido en principio, falta diseñar la taxonomía
  concreta.

### 18/09/2026 — Framework de niveles del alumno (nueva pieza del motor)

Origen: conversación de diseño con Juan sobre cómo aprovechar los libros cargados en
NotebookLM (además de teoría pura) para su app en desarrollo de diagnóstico de nivel
de alumnos (inicial/intermedio/avanzado). Se abrió `MOTOR_TEORIA/docs/planes/plan_niveles.md`
para documentarlo — **queda explícito que este framework es parte del motor, no de
ninguna app puntual**, la app de diagnóstico lo va a consumir igual que Machete Modal
o Plano consumen el resto del motor.

Decisiones cerradas en esta sesión (detalle completo en `plan_niveles.md` Sección 1):

- 3 niveles fijos (inicial/intermedio/avanzado), sin subniveles.
- Varios ejes evaluables por separado (armonía, ritmo, oído — técnica de mano
  abierta todavía), en vez de un nivel único global.
- Cada concepto puede tener dos escalones: "puede tocarlo" vs. "puede entenderlo/
  analizarlo", documentados como filas separadas.
- Nueva pieza de motor: **score de complejidad de canción** (reglas propias, ver
  plan_niveles.md Sección 3) — usa el caso "Juju" (Wayne Shorter, avanzado por
  acordes sueltos + modulación) vs. "Autumn Leaves" (más simple) como control.
- Nueva pieza de motor: **comparador de fórmulas acorde↔escala** con clasificación
  inside/outside y tolerancia configurable (ver plan_niveles.md Sección 4) —
  4 preguntas de diseño sin resolver todavía, no bloquean el resto del plan.
- Banco de preguntas multiple-choice: se genera programáticamente desde las tablas
  del motor (no pidiendo cada pregunta a NotebookLM); NotebookLM se reserva para
  pedir errores típicos de alumnos como fuente de distractores.
- El método pedagógico propio de Juan (4+ meses de notas en Gemini) va aparte,
  marcado como "criterio propio, sin verificación de libro" — **todavía no se
  importó**, queda pendiente.

**Contenido ya verificado e incorporado**: se corrió el Prompt 13 de
`import_notebooklm.md` (escucha por capas) y dio tres métodos citados con página y
cita textual — M. C. Aguilar (*Aprender a Escuchar Música*), Pedro Bellora (*Armonía
en Capas*, Tomos 1-2) y Pedro Rossi/F. Tajan (folclore birrítmico). Se volcó completo
en `plan_niveles.md` Sección 8 y se marcó el Prompt 13 como `🟢 verificado` en la
tabla de estado de `import_notebooklm.md`. La pirámide de capas de Bellora (raíz →
3ra → tríada → cuatríada → tensiones/modo) quedó anotada como candidata directa para
mapear los cortes inicial/intermedio/avanzado del eje "Oído" — sin decidir todavía
dónde cae cada corte.

**Pendientes** (lista completa en `plan_niveles.md` Sección 10): pesos del score de
complejidad, reglas exactas del comparador acorde↔escala, completar los escalones
intermedios de las tablas de competencias (hoy solo están los ejemplos que dio Juan),
decidir el corte de niveles dentro de la pirámide de Bellora, importar el método
propio de Juan, y diseñar el esquema final del banco de preguntas.

### 17/09/2026 — Revisión de nombres de escalas/acordes (Machete Modal)

Origen: `plan_motor.md`, Sección 8, pregunta 6. Machete Modal se adapta al motor
(no al revés): cada escala pasa a tener un `id` técnico (sin tilde, `snake_case`) +
`nombres[]` para mostrar (display con tilde + alias). Falta revisar **uno por uno**
los nombres actuales de Machete Modal contra la grafía canónica que defina el
motor, antes de tocar el copy de la app. Sin decisiones tomadas todavía — esta
entrada se completa a medida que se revisa cada nombre.

## 30/09/2026 — Importador construido (`herramientas/importador-ocr/`)

Se construyó el importador de libros completo (plan en `cerrados/plan_importador.md`, guía de uso en `herramientas/importador-ocr/LEEME.md`):
servidor local + página con Catálogo, Buscador, Preguntar (IA con OpenRouter), importación de partituras, de textos
teóricos y de elementos sueltos, y cola de Revisar. Mediciones: 100 % de acierto en partituras digitales (texto del PDF)
y en escaneos limpios tipografiados (OCR local RapidOCR, ~1-3 s por página); **el Real Book manuscrito no se lee**
(ver «Pendiente» del plan). Todo lo importado queda en `datos/importados/` como borrador.

Pendientes que quedan anotados acá para no perderlos:
- Decidir qué hacer con el **Real Book manuscrito** (cruzar por título con el corpus de 1.410 temas, modelo de visión
  potente vía OpenRouter, o transcripción manual desde Revisar).
- **Probar «Preguntar (IA)» con una clave real** y correr `herramientas/importador-ocr/benchmark/preguntas.json`.
- Revisar con el libro en la mano los **candidatos de teoría** que salgan de los libros (fórmulas, progresiones) antes
  de pasar nada a `data/`: siguen la regla de fuentes (libro, página y cita) y son solo borradores.
- El validador de acordes usa una tabla **provisoria** de 60 calidades (`herramientas/importador-ocr/nucleo/acordes.py`); se reemplaza
  por `calidades.json` cuando se cierre la decisión D1 de `contrato/GUIA_MOTOR.md`.

## 09/10/2026 — Nombrar un conjunto de notas ya escrito (regla de Juan, bug de QUINT)

Origen: en QUINT (modo Acorde) Do + Mi + Sol# decía «Do b13». Revisión previa de este motor: la regla «el grado lo
decide la letra» ya estaba (§3-§4, §6); **no estaban** la lectura dentro de la octava, el límite 9/11/13 sobre la octava,
la jerarquía de lecturas ni el nombre por escritura (§8 solo identificaba por sonido: Do-Mi-Lab saldría «aumentada»).
Se escribió todo en `motor-teoria-musical.md` (§4 regla de octava, §8 subsección nueva, §14.14 casos de control) y se
sumaron símbolos a `data/chord-shapes.json`. La implementación de referencia es `CIRCULOS/recuperado/nombreAcorde.mjs`.

Pendientes que quedan anotados:
- `JNGUITARRA_V2/public/herramientas/diagramas-mastil.js` (≈ líneas 317-351) tiene **su propio nombrador por sonido** que
  escribe «b13» con quinta justa y «#5» por semitonos. Alinearlo con la regla nueva cuando se toque esa herramienta.
- `identifyChord` (§8, por sonido) sigue sin ordenar sus lecturas; el criterio de jerarquía vive solo en el nombrador nuevo.
- Sin fuente académica citada: es la convención de Juan (clase) y la práctica común de cifrado; si se quiere elevar a
  «fuente», citarla en §15.

## 2026-11-08 (cierre de sesión)
- **Fichas por idea** desde las notas de Gemini y los libros: plan acordado con Juan, sin construir → `planes/PLAN_FICHAS_DESDE_CLASES_Y_LIBROS.md` (incluye el caso guía «curso de rearmonización» y las reglas de títulos).
- **CANON desactualizado** (última revisión junio 2026): dice que el M2 es *Alfonsina y el Mar*, su estructura de clase difiere de la plantilla de 11 etapas, no nombra LEMPA/Cajita/Aguilar ni los términos de hoy (dibujito, barrera del Si, equísonos…), `INSTRUCCIONES_CLAUDE.md` apunta a Drive, y hay `.odt`/`.xlsx` sin pasar a Markdown. Falta revisarlo con Juan (tabla «qué dice / qué pasó / qué propongo»).

## 2026-11-10 — Posibilidades de las descargas de GitHub

Se amplió `herramientas/github/posibilidades.md` para comparar la especificación y los datos del MOTOR con el código que hoy comparten las apps. Hallazgos selectivos: la transposición del código común elige grafía por clase de altura aunque la especificación define intervalos con letra; el catálogo ejecutable de `escalas.js` carga 24 entradas, su comentario dice 43 y `MOTOR/data/scale-catalog.json` declara 50; no vi API común para identificar acordes desde notas, analizar grados entrantes/resolverlos, ni exponer varias transformaciones que sí están documentadas. También se anotó lo que ya funciona (lectura/revisión de cifrados, grados derivados, transposición, sugerencias de escala, dibujo del mástil) y lo que está expresamente fuera de alcance. No se tocó código ni `data/`; falta comprobar las funciones propias de cada app y las diferencias completas entre catálogos. La revisión de terceros sigue siendo selectiva y no ejecutada.

## 2026-11-23 · Un solo motor: menor con b5 y tensión entre paréntesis (BORRADOR a revisar)
- `teoria.js` (motor, código): se agregaron `-b5` (m♭5 = 1 b3 b5), `-b57` y `-b5b7` (= semidisminuido) a `CALIDADES`, y la regla de **tensión entre paréntesis** al final (`B7(11)`, `C-b5(6)`, `Bh7(b13)`, `C7(b9,#11)`; tensiones 6, 9, 11, 13 con b/#): vale si el acorde sin ella está en la tabla; queda en `tension`, y `partesAcorde`, `partesGrado` y la transposición la conservan.
- Probado: 55.929 acordes de `temas-v1.json` → 0 diferencias contra el `teoria.js` anterior. Las pruebas de `_comun/tests` y `MACHETE_MODAL/tests` no corren (rutas viejas, ver `NORMA_DEL_MOTOR.md` §5).
- Origen: el lector de partituras había resuelto esto con una regla propia; Juan pidió UN motor: se movió acá y el lector solo pregunta al motor. Espera revisión de Juan (`data/` no cambió).
- Norma escrita: `MOTOR/NORMA_DEL_MOTOR.md`.

## 2026-11-23 (más tarde) · teoria.js se genera; la notación del lector pasa al motor
- Nueva tabla del motor: `datos/importados/notacion-cifrados.json` (63 calidades con su fuente y estado; grafías; equivalencias; tensión). Generador: `herramientas/generar-teoria/generar-teoria.mjs` (`--verificar` para guardia). `teoria.js` queda con un bloque `GENERADO`.
- `teoria.js` suma `normalizarCifrado`, `calidadVisible` (opcional) y `familiaDe`, que antes vivían en el lector. Comparado contra el lector viejo: 0 diferencias en 1.203 cifrados distintos; 55.929 acordes del corpus de jazz: 0 diferencias.
- Pruebas: se arreglaron las rutas de `_comun/tests` y `MACHETE_MODAL/tests` (apuntaban a `public/herramientas/…`) y el corpus se lee de `MOTOR/datos/repertorio/temas-v1.json`: 172 pruebas pasan. Nueva guardia: `_comun/tests/notacion.test.ts`.
- Todo lo agregado hoy espera el revisión de Juan (filas `borrador`).

## 2026-11-23 (noche) · Los acordes pasan de lista a ECUACIONES de grados (BORRADOR a revisar)
- Pedido de Juan: «los acordes no tienen que ser algo estático, deberían ser un resultado según ecuaciones de las 12 notas» (ejemplo: `Bm7b5(#11)(b13)`).
- `notacion-cifrados.json`: la lista de 63 calidades pasa a `ejemplos_verificados` (oráculo) y aparecen `ecuaciones` (prefijos, números, alteraciones, tensiones, en GRADOS) y `reglas_de_grados` (equivalencia de octava 9=2/11=4/13=6; no existen 8/10/12/14; 2/4/6 sin séptima ≠ 9/11/13).
- `teoria.js` interpreta las ecuaciones: `parsearAcorde` acepta cualquier combinación válida; nombre y grado se COMPONEN; `notasDeAcorde` calcula las notas. Verificado: las 26 fórmulas revisadas de `data/chord-formulas.json` se reproducen por ecuación; los 63 ejemplos dan el mismo nombre y grado; los 1.058 acordes distintos del corpus de jazz dan exactamente lo mismo que antes. Pruebas: 180 pasan.
- Pendiente de Juan: revisión; ortografía de las notas (D# vs Eb según la tonalidad, `motor-teoria-musical.md` §8) para `notasDeAcorde`.

## 2026-11-23 (noche) · Las apps leen del motor: escalas.js, catálogos de Diagramas, sincronizar-motor
- `_comun/motor/escalas.js`: `tonosDeCalidad` = `Teoria.notasDeCalidad` (ecuación); `FAMILIA_DE` pasó a `familiaDeEscala` derivada de la estructura (reproduce las 60 de antes; oráculo en `notacion-cifrados.json`); `CATALOGO` generado desde `data/scale-catalog.json` por nombre (igual al anterior).
- `DIAGRAMAS_MASTIL/diagramas-mastil.js`: `CATALOGO_ESCALAS` y `CATALOGO_ACORDES` generados desde `data/` (comprobado: idénticos a los de antes; se mantienen la exclusión de las 4 escalas exóticas del 29/09 y los alias de Messiaen 1 y 2).
- Cambios de comportamiento visibles en Machete (acordes del corpus): `o` y `^` solos pasan a ser tríadas (antes salían como o7 y maj7), `2` pasa a sus2 (sin tercera) y el 13 con tercera mayor omite el 11. Dudas para Juan en `datos/importados/reglas-propuestas.json`.
- Acordes de Herrera sumados: `C+Maj7` (prefijo `+^`) y `C dis 7`. Queda `C4` (cuartal) como pregunta.
- Nuevo: `herramientas/sincronizar-motor.mjs` (regenera, prueba, detecta motores hijos) enganchado a `publicar-en-web.mjs`; `herramientas/generar-teoria/generar-catalogos.mjs`. Pruebas de `DIAGRAMAS_MASTIL` y `HOJAS_ARREGLOS` arregladas (rutas viejas): 285 pasan.
- Plan del extractor de reglas: `docs/planes/PLAN_EXTRACTOR_DE_REGLAS.md`.

## 2026-11-23 (noche) · Extractor de reglas, add/sus, nombres de escalas, REVISIÓN
- `herramientas/extractor-reglas/` (extraer, comparar, cola, aplicar): piloto con Herrera Vol. II pp. 5-13: 31 afirmaciones por US$ 0,008. Ver `docs/planes/PLAN_EXTRACTOR_DE_REGLAS.md`.
- Reglas de Juan: `C4` = `Cadd4` (tríada + cuarta, con la tercera; mismas notas), `C2` = `Cadd2`; `Csus2` y `Csus4` reemplazan la tercera. `sus` y `sus2` no se combinan con 4 / 2.
- Del piloto: la raya larga `D–`, `omit3`/`omit5` y lo escrito después del bajo (`D-/C omit 5`) entran al motor. Herrera dice que «C4» es una suspensión: choca con la decisión de Juan (pregunta en la cola).
- Nombres de escalas por estructura (`datos/importados/escalas-nombres.json`): la misma escala con distintos nombres se muestra con ambos (`nombreConAlias` en `escalas.js`).
- El estado viejo del lector que usaba esa palabra se migró a «aprobada»; en todo el proyecto y la memoria se dice REVISIÓN.

## 2026-11-23 (noche) · Dos reglas de Juan: manda lo que dice él, y siempre se suma
- **Cuando algo choca manda lo que dice Juan** (su tabla revisada en `data/`); la otra postura queda en la ficha con su cita. Aplicado: el **13 lleva el 11** (`13 = 1 3 5 b7 9 11 13`, tabla revisada); el 11 es una nota a evitar en la práctica, y las pruebas escala-acorde lo tienen en cuenta. Herrera dice que `C4` es una suspensión: manda Juan (`C4` = `Cadd4`).
- **Siempre se suma, nunca una o la otra:** toda afirmación aprobada genera su ficha teórica (borrador, con cita) Y, cuando se puede, su ecuación/regla. `aplicar.mjs --todo` lo hace: 31 fichas en `biblioteca/conceptos/_propuestas/` desde Herrera Vol. II pp. 5-13; 10 con respaldo en el motor, 1 choque resuelto a favor de Juan, 1 pendiente (`Caj7(9)`: error de OCR de `CMaj7(9)`).

## 2026-11-23 (noche) · Un número agrega solo esa nota (Juan)
- `C13` no lleva 9 ni 11, solo si se escribe `C(9,11,13)`: C9 = 1 3 5 b7 9, C11 = 1 3 5 b7 11, C13 = 1 3 5 b7 13, para todos los acordes. Supuesto: la base conserva la séptima (como `C7`); si debe ir sin séptima se cambia `sin7` en `ecuaciones.numeros`.
- `data/chord-formulas.json`: filas `11` y `13` ajustadas a la regla (palabra de Juan). Reemplaza la nota anterior sobre «13 lleva el 11».
- Juan: no todo se explica matemáticamente de entrada; las ecuaciones se ajustan hasta que quedan bien. Cada ajuste deja su prueba en `notacion.test.ts`.

## 2026-11-23 (noche) · Un número es la tríada con esa nota, sin séptima (Juan) — reemplaza la nota anterior de «número agrega solo esa nota»
- `C9` = 1 3 5 9, `C11` = 1 3 5 11, `C13` = 1 3 5 13; con séptima `C7(9)`; `Cmaj7(13)` = 1 3 5 7 13. Vale para todos los acordes. «Aquí no importa lo que diga Herrera.» `data/chord-formulas.json`: filas 9, 11, 13, m9 y maj9 ajustadas (palabra de Juan).
- **Corpus de jazz convertido** (`datos/repertorio/temas-v1.json`: 1.857 de 55.929 cifrados reescritos con `Teoria.deIReal`, p. ej. `D9` → `D7(9)`, `C^` → `C^7`): el sonido no cambia en los 1.057 acordes distintos; ahora hay 1.029 distintos. La grafía del lector pasa `C713` → `C7(13)`. `escalas.js`: el `h7(9)` va a la familia `semi9`.
- **Falta resembrar la base de la web** (Supabase `temas` se sembró con la notación iReal): ver `CAMBIOS_PARA_LA_WEB.md`. Corregido de paso: el bajo con sostenido (`D7/F#`) se leía mal tras el cambio de «omit después del bajo».

## 2026-11-26 · Shell voicings (VIVO 04) y clase individual 02: fichas en borrador
- **Entró como BORRADOR (espera la revisión de Juan):** 10 fichas nuevas (`biblioteca/conceptos/`: Shell voicings, Drop 3 y combinaciones de drops, Acordes relativos, Economía de movimiento, Aproximación cromática, Acordes ambiguos y clústeres, Turn around y regiones armónicas, ii–V hacia menor, Gráficos de acordes de Juan; `biblioteca/metodo/`: Práctica diaria y objetivos), 2 fichas de clase (`biblioteca/clases/`) y la propuesta `biblioteca/conceptos/_propuestas/2026-11-26_juan-vivo04-shell-voicings-y-clase-individual-02.md` para las fichas existentes.
- **Hueco del motor cerrado como borrador (norma §2.3):** `datos/importados/voicings-borrador.json` (Drop 2, Drop 3, shell sobre Drop 2, en grados). No está en `data/`; no hay generador ni app que lo lea todavía, por eso no hay fila en `CAMBIOS_PARA_LA_WEB.md`.
- **Verificado por cálculo con `data/`:** `MARKETING/EDITOR_IA/guion/vivo-04-shell-voicings/verificar_vivo04.py` (30 comprobaciones, todo OK).
- **Preguntas para Juan:** cómo se nombran las inversiones del Drop 2; si la tabla de voicings entra a `data/`; si «clúster», «aproximación cromática» y «turn around» necesitan entradas en el motor; «triada cuartal T47» sin verificar.

## 2026-11-28 · Libro de Miles Okazaki (Fundamentals of Guitar): 167 páginas categorizadas y primeras tablas en borrador
- **Entró como BORRADOR (espera la revisión de Juan):** `datos/importados/okazaki/` — páginas categorizadas por el índice del libro, 351 clases de conjunto (1…12 notas), 62 fragmentos diatónicos, temperamentos (págs. 15), regiones de la pentatónica para las 12 raíces, las 4 heptatónicas de la pág. 44 leídas del escaneo (coinciden 100 % con `scale-catalog.json`) y la lista «hay / no hay» frente al motor. Generado con `herramientas/visor-arboles/generar-okazaki.mjs` (mismo código que el visor: `okazaki-calculos.js`).
- **Verificado contra el libro:** 6/19/43/66/80 clases de 2…6 notas (el libro dice «351 conjuntos» y «80 héxadas»), 62 fragmentos (6+15+20+15+6), 16 formas simétricas, las 19 tríadas = las 19 páginas (0,a,b).
- **Hueco del motor (norma §2.3):** el motor reconoce 4 de las 19 tríadas y 8 de las 43 tétradas; no tiene temperamentos, serie armónica, afinaciones alternativas, regiones del mástil, conjuntos de 5+ notas, ni ritmo/técnica de púa. La lista completa está en `okazaki-vs-motor.json` (también en el visor, modo «Libro Okazaki → Hay / no hay»).
- **Hallazgo:** `_comun/motor/escalas.js` (Machete) trae 24 escalas a propósito; el catálogo completo (50) está en `data/` y lo usa Diagramas de mástil.
- **Errores del libro NO copiados:** pág. 15 (0,67742→0,66742; 8,481"→8,231"; 8,5"→8,25") y pág. 23 (región 1: «4» por «5»).
- **Preguntas para Juan:** ¿las tablas de conjuntos y temperamentos entran a `data/`? ¿el motor guarda la REGLA de las regiones o la TABLA? ¿la Parte II (ritmo y púa, 46 págs.) va al formato nuevo para TABLATURA (hay que sumarle la dirección de púa)? No se tocó ninguna app ni `data/`.

## 2026-11-28 (tarde) · Okazaki: diagramas de mástil y textos de todo el libro, al motor en borrador
- **Entró como BORRADOR (espera la revisión de Juan):** `datos/importados/okazaki/okazaki-diagramas.json` (1.437 diagramas, 53 páginas) y `okazaki-textos.json` (título y texto explicativo de 161 páginas, OCR, unido a su bloque). Generados con la herramienta nueva `herramientas/diagramas-de-libros/` (extrae de un PDF escaneado; sirve para otros libros).
- **Verificado por cálculo:** cada diagrama se compara con el conjunto de su título, su bloque y los nombres del motor (`chord-shapes.json`): 1.294 de 1.437 coinciden; 18 para revisar; 1 corregido a mano mirando la imagen.
- **Dibujo:** con `Mastil.dibujar` (motor de Diagramas de mástil). Para eso `_comun/motor/mastil.js` recibe `marcas` opcionales (casillas exactas); fila en `CAMBIOS_PARA_LA_WEB.md`, sin publicar, 12 pruebas.
- **Límites:** no se leen los grafos y mandalas (págs. 86-93 y 110-113), ni pentagramas ni tablatura (Parte II); los diagramas son movibles (sin traste absoluto); el OCR trae errores.
- **Preguntas para Juan:** cómo se tratan los grafos; si `hojas` (el formato de Hojas de arreglos) se genera tal cual o con otro mapeo de colores; qué pasa a `data/`.

## 2026-11-28 (noche) · RITMO: sistema de subdivisiones, acentos, dinámica y púa (borrador)
- **Pedido de Juan:** los ejercicios rítmicos de púa (pág. 125) son ejemplos de ritmo (pentagrama de dos líneas = dos cuerdas); desde la pág. 128 hay que armar un apartado RITMO con subdivisiones y acentos; la sección ritmo y técnica «hay que mejorarla muchísimo».
- **Entró como BORRADOR:** `herramientas/visor-arboles/ritmo.js` (lógica pura) y `datos/importados/okazaki/okazaki-ritmo.json` (generado). En el visor, pestaña **RITMO**: subdivisión 1-8, acento en cada subpulso o todas las rotaciones, dinámica ppp-fff (el acento sube un nivel), púa alterna, ejemplo con dos cuerdas y rudimentos estándar, vista previa, sonido (Web Audio) y el ejercicio como datos.
- **Se calcula, no se copia:** no se transcribieron ejercicios del libro (es un libro con derechos de autor). Los rudimentos son los de percusión estándar.
- **Huecos del motor/TABLATURA:** dirección de púa, acento y dinámica por nota, adornos (flam, drag, ruff). Ver tabla en la pestaña.
- **Preguntas para Juan:** qué más tiene que guardar el formato (silencios, ligaduras, acentos por compás), si los adornos entran, y si TABLATURA debe leer `ritmo.js` o el JSON.

## 2026-11-28 (noche) · Clave: las escalas del motor como ritmo de 12 puntos; plantilla de la app «Púa + metrónomo»
- **Pedido de Juan:** una app que ayude a trabajar con la púa y el metrónomo, mostrando el polígono de la escala sobre el círculo y abajo el patrón rítmico (pág. 130), con una biblioteca de ritmos junto con las escalas posibles y filtros; solo visual, sin sonido.
- **Entró como BORRADOR:** `datos/importados/okazaki/okazaki-claves.json` (21 ciclos, 106 ritmos, generados desde `data/scale-catalog.json`) y la plantilla en el visor (pestaña «APP púa + metrónomo»), con filtros por cantidad de golpes, familia, sin golpes seguidos, simétricos y los de la pág. 130; púa alterna que sigue moviéndose, agrupar de a 3/4/2/6 y una luz que recorre el ciclo (sin sonido).
- **Verificado:** la clave diatónica sale 2-2-1-2-2-2-1 y la pentatónica 2-3-2-2-3 (y rotaciones), como la pág. 130; 5 modos de la pentatónica y 7 de la diatónica; los nombres de modo salen del motor.
- **Falta:** págs. 131 (primes: el ciclo en subdivisiones 2, 3, 5 y 7) y 132 (korvai); decidir si el ciclo entra a `data/`, y qué app lo lee.

## 2026-11-28 (noche, 2) · App «Púa + metrónomo»: acordes, figuras rítmicas y poliritmos; ritmo como círculo y partitura
- **Pedido de Juan:** a partir de la pág. 146 hay ideas rítmicas (círculos de tiempo); en la app, arriba el círculo con el polígono, abajo el patrón rítmico y al costado los parámetros; el polígono puede ser un acorde o una escala (modos); abajo el ritmo como otro círculo y en partitura rítmica.
- **Entró como BORRADOR:** `okazaki-figuras-ritmicas.json` (las 29 figuras, calculadas: salen 3/8/18 por cantidad de eventos, igual que la pág. 148) y la plantilla rehecha con 4 fuentes (escalas, **acordes** del catálogo del motor con sus inversiones, figuras, poliritmos de dos capas). Abajo: círculo de tiempo, **partitura rítmica** (compás = largo del ciclo; notas con puntillo y ligadura, barras por pulso) y tira de púa.
- **Pendiente:** págs. 156-161 (mosaico rítmico, crecimiento infinito, laberinto), korvai (132) y primes (131); en la partitura, sin silencios entre golpes (cada golpe dura hasta el siguiente) ni más de una voz de púa en los poliritmos.

## 2026-11-28 (noche, 3) · Ted Greene: hoja 16 de «Modern Chord Progressions» al motor, categorizada por su título (borrador)
- **Pedido de Juan:** probar si las progresiones de acordes de Ted Greene entran al motor, con la misma visualización; ficha nueva para el libro; categorizar según el título de la hoja; todos los gráficos (X, números de traste, líneas) anotados en los diagramas digitales; Hojas de arreglos está basada en este libro.
- **Entró como BORRADOR:** `datos/importados/ted-greene/` (ficha `LEEME.md`, `lectura-p16.json`, `progresiones-p16.json`, `hoja-p16.json`). Herramientas: `extraer_acordes.py` e `integrar_greene.py`. En el visor: pestaña «Ted Greene (progresiones)».
- **Verificado por cálculo:** los 70 diagramas se encuentran; 50 dan exactamente las notas de su símbolo; 10 omiten alguna nota; 9 a revisar; 1 sin símbolo. Los 69 grados de la categoría «I iii IV V (I)» coinciden con el motor. `hoja-p16.json` pasa `normalizar` de Hojas de arreglos.
- **Motor:** `Mastil.dibujar` acepta `mudas` (X); fila en `CAMBIOS_PARA_LA_WEB.md`, 13 pruebas, sin publicar.
- **Falta:** círculo alrededor de un punto (⊙), líneas y flechas que cruzan diagramas, anotaciones manuscritas, los 9 «revisar», el resto de las 106 páginas y el libro Chord Chemistry.
- **Preguntas para Juan:** ¿las categorías son solo por título o también por tipo de acorde?; ¿los acordes de una hoja pasan a `data/` como lista (grado + forma)?; ¿le leo las 105 páginas restantes con este método?

- **Corrección de Juan (misma noche):** en Ted Greene las **X son notas posibles** (no cuerdas muteadas) y el **círculo sin pintar es una nota de melodía** posible; a veces no coincide con el acorde. Se renombró `mudas` → `posibles` (motor y datos), la verificación mira solo los puntos llenos, y falta detectar los círculos sin pintar.

## 2026-11-28 (noche, 4) · Ted Greene: vista «Comparación» con la página del libro y hoja digital editable
- **Pedido de Juan:** un botón «comparación» dentro del visor del libro, a lo Hojas de arreglos: ver al costado la hoja del libro para comparar, y poder editar los puntos y todo igual que en Hojas de arreglos, para mejorar el gráfico con sus criterios.
- **Hecho (borrador):** vista «Comparación con el libro (editable)»: página del libro (imagen) + hoja digital con la geometría de Hojas; marcadores punto / X (posible) / círculo (melodía) / borrar; nombre, grado, traste y símbolo del motor editables; verificación con el motor en vivo; restaurar; descargar `.json` de Hojas. Servidor: `GET /api/ted-greene-img/<n>` y `POST /api/greene-edicion` (mismo cuidado de origen que las notas).
- **Datos:** ediciones en `datos/importados/ted-greene/ediciones-pNN.json` (no se toca lo detectado); imagen en `img/` (fuera de git).
- **Pendiente:** detectar círculos sin pintar y líneas; usar los criterios de Juan para corregir las otras 105 páginas; volcar las ediciones a `progresiones-pNN.json` cuando él termine.

- **Ajuste pedido por Juan (misma noche):** en Comparación, cada clic en una casilla recorre punto → X → círculo → nada (sin elegir marcador); zoom propio en el panel del libro y en el de la hoja (botones y Ctrl + rueda, se recuerda); guardado automático sin botón. Juan ya tiene 9 diagramas editados en `ediciones-p16.json`.

- **Cuerdas al aire (pedido de Juan):** la hoja digital de Comparación tiene la fila de arriba de cada diagrama (como Hojas de arreglos, `open`): ciclo nada → ○ → ✕ → nada; las ○ cuentan como notas del acorde al verificar con el motor.

## 2026-11-28 (noche, 5) · Ted Greene: qué se aprendió de las correcciones de Juan a la hoja 16
- Juan corrigió 42 de 70 diagramas (79 casillas). Medido: la detección tomaba la X por punto lleno (26×), inventaba X (12×) y no veía los círculos sin pintar (14×).
- **Clasificador de casillas** entrenado con esas correcciones (`aprender_de_correcciones.py`, `aprendizaje-p16.json`, `modelo-casillas.npz`): exactitud 93,7 % → 97,4 % (leave-one-diagram-out); X 4/33 → 28/33; círculos 0/14 → 13/14. Propone 3 cambios en los 28 diagramas no editados; no los aplica.
- **Reglas de lectura propuestas (sin aplicar, a confirmar):** «7»/«9» sobre I y IV = maj7/maj9; «11» de Greene = 7(9,11) (choca con la regla de Juan del motor: decide él); bajo de acorde con barra cuenta; «m7+» pregunta abierta.
- **Falta:** aplicar el clasificador a las otras 105 páginas cuando Juan lo apruebe; incorporar las reglas aprobadas.

## 2026-11-28 (noche, 6) · Ted Greene: el motor lee el acorde que forman los puntos y lo compara con el nombre
- **Pedido de Juan:** si al ajustar el gráfico hay una inconsistencia con el nombre, el motor debe poder detectar qué acorde es; que eso entre en la tabla de comparaciones junto con el traste inicial y su revisión manual. Juan ve bien los nombres.
- **Hecho:** tabla de comparación en la vista Comparación (libro · símbolo del motor · puntos con traste · lectura del motor · ¿coincide? · revisado). Reusa el nombrador del motor (QUINT `nombreAcorde.mjs`), embebido en el visor al construir; no se escribió un identificador nuevo. Un acorde de 2 notas que pertenecen al acorde cuenta como compatible.
- **Pendiente:** `D(ma3#9)` (progresión 10, primer acorde, traste 2): el motor lee los puntos como D5 / D(no3) y el libro parece decir «D(no 3rd)»; Juan confirma el nombre.

- **Dato de Juan (misma noche):** un «9 con cruz» es un acorde con la 7.ª y la 9.ª; en los diagramas la X suele ser la extensión que nombra el acorde. Verificación del visor: puntos llenos + X = acorde cuenta como coincidencia (`ok_x`); 5 acordes de la hoja 16 pasan a exactos, 0 se rompen. Hoy: 45 exactos, 5 exactos al sumar las X, 12 compatibles, 7 sin coincidir, 1 sin símbolo.

## 2026-11-28 (noche, 7) · Sin «^» ni «-» en los símbolos de acordes (regla de Juan)
- **Pedido de Juan:** el `^` (maj7) no hay que usarlo: es un símbolo de un libro que no se usa mucho y no sabe por qué está en el motor; el acorde de 13·3 debe escribirse `Bbmaj7(9)`.
- **Hecho (solo lo de Ted Greene):** `lectura-p16.json`, `progresiones-p16.json`, `hoja-p16.json` y el visor escriben y muestran `maj7`, `m7`, etc. El visor acepta lo que Juan escribe (`Bbmaj7(9)`, `Em7`) y lo normaliza con el motor; las ediciones ya guardadas con `^`/`-` se convierten al abrir. «Lo que el motor lee» también sale sin `^`, `-`, `Δ` ni `ø`. 13·3 con `Bbmaj7(9)` ✓ al sumar la X (la 9.ª).
- **Sin tocar (decisión pendiente de Juan):** por dentro el motor guarda `^` y `-` (`teoria.js`, el corpus de jazz `temas-v1.json` con ~8.040 `^`, `escalas.js`, Machete Modal, TABLATURA y sus pruebas). Quitarlo del motor es un cambio grande; el motor ya muestra `maj7`/`m7` al usuario con `nombreAcorde`.

## 2026-11-28 (noche, 8) · Juan confirma las 4 reglas de lectura de Ted Greene; pendiente: unificar las reglas de cifrados
- **Confirmadas y aplicadas** en la verificación del visor: `maj7` sobre I/IV, `11` = 7(9,11), el bajo de un acorde con barra cuenta, `m7+` = menor con b13. Hoja 16: 48 coinciden directo, 5 al sumar las X, 15 compatibles, 2 sin cerrar (`D(ma3#9)`, `C7/6`). Detalle en `datos/importados/ted-greene/reglas-de-lectura.json`.
- **El normalizador del motor** rompe `7(9,11)` (lo vuelve `7911`); el visor prueba también el texto tal cual. Anotado para la unificación.
- **PENDIENTE (Juan):** unificar las reglas de cifrados. Dijo: el `^` no se usa; el `-` está bien porque puede ser A-7 o Am7 según convenga; armar una regla más precisa y revisarla después. Anotado en `memory.md`.

## 2026-11-28 (noche, 9) · Ted Greene: transcripción de las págs. 2-15 y ficha del libro
- **Pedido de Juan:** transcribir el texto de la hoja 2 a la 15 con sus diagramas (explican cómo se leen y cómo se estudia el libro) y hacer la ficha de Ted Greene en el motor; luego se revisa al pasar todo el libro.
- **Hecho (borrador):** `datos/importados/ted-greene/texto/p02.md … p15.md` (OCR corregido mirando cada imagen; figuras descritas; fuera de git), `diagramas-p06-15.json` (conteo de diagramas detectados) y `FICHA_TED_GREENE.md`.
- **Hallazgo:** en el libro una **raya cruzada sobre un número** (7, 9, 13) significa **mayor**, y «/9» es add9: la regla «7/9 sobre I y IV = maj7/maj9» era esa notación. El «G11» del grado V es «G9sus». Cuadrado □, X sobre punto, ligaduras, digitaciones y double stop faltan en nuestro formato.
- **Falta:** págs. PDF 18-106.

## 2026-11-28 (noche, 10) · Okazaki: traducción completa y propuesta de fichas
- **Pedido de Juan:** traducir todo el texto en inglés del libro, organizarlo en fichas para el árbol y categorizar con el criterio del motor.
- **Hecho:** `datos/importados/okazaki/traduccion/` (167 págs. en 5 archivos, fuera de git) y `biblioteca/conceptos/_propuestas/okazaki-fundamentals-of-guitar.md` (qué suma a 19 fichas existentes + 9 fichas nuevas propuestas, material que va a datos o a apps, y 4 decisiones de Juan). Nada se copió a las fichas ni a `data/`.
- **Límite:** el texto sale del OCR guardado (`okazaki-textos.json`); las frases dañadas del escaneo quedaron marcadas «(…)», sin inventar. No leí las imágenes de las 167 págs.

## 2026-11-28 (noche, 11) · «Libro grande» en el visor, búsqueda en los libros y Ollama
- **Pedido de Juan:** lo que él lee va dentro del visor (regla anotada en `CLAUDE.md` raíz 14b y `MOTOR/CLAUDE.md`); fichas con el texto textual de la fuente; buscar «qué es una negra» y ver todo lo relacionado; un cerebro propio con Ollama.
- **Hecho:** traducción de Okazaki (167 págs.) como campo `es` en `okazaki-textos.json`; textos de Ted en `ted-greene/textos.json`; 9 fichas nuevas en `biblioteca/conceptos/` (borrador); modo **Libro grande** en `okazaki-vista.js`/`plantilla.html`; `buscador.mjs` (3.056 pasajes, BM25 con parientes) y rutas `/api/buscar` y `/api/preguntar` en `servidor.mjs`. Borré los `.md` sueltos (traducción, propuesta, `texto/`).
- **Probado:** `#grande=qué es una negra` (con servidor) trae a Herrera, la teoría de compases y los apuntes de ritmo; `#grande=Tríadas` abre la ficha con el texto de Okazaki. **Sin probar:** el chat con Ollama (los modelos `qwen2.5:3b-instruct` y `bge-m3` seguían bajando, ~0,6 MB/s).
- **Pendiente:** unificar fichas repetidas (candidatas: Lectura de cifrado y partitura + Letras cifrados y partituras; Tocar con otros músicos + Contribuciones con músicos amigos + Dos guitarras rítmica y líder; Modo menor + Melódica menor y sus modos; Improvisación + Improvisación sobre cambios ii–V–I); traducir al español las págs. 2-15 de Ted; pasar `FICHA_TED_GREENE.md` y `DIRECCION/PLAN_RESPALDO_Y_DISCO_EXTERNO.md` al visor (son archivos para que Juan lea); copiar a las fichas el texto de fuente de las 73 fichas viejas (hoy solo las de Okazaki y Ted lo tienen).

## 2026-11-28 (noche, 12) · Libro grande: widgets, FALTA y el libro de Juan con sus figuras
- **Pedido de Juan:** buscar «progresión» o «drop 3» y ver el concepto, ejemplos y diagramas de los libros ya digitalizados; lo que existe en un libro y no está en JSON se muestra como FALTA; que el libro en JSON arme las fichas solo.
- **Falla encontrada:** «drop 3» mostraba a Ted Greene (relleno) y no a su libro. Causa: (1) el buscador no traía las figuras, (2) no priorizaba el libro de Juan, (3) el visor rellenaba con Ted cuando no tenía diagramas, (4) `palabras()` descartaba el «3». Corregido.
- **Hallazgo:** las figuras del libro de Juan (`_figuras/`) llegaban solo hasta la pág. 92 y muchas son plantillas vacías de ejercicios; la **biblioteca de acordes (págs. 99-102: Drop 2, Drop 3, Drop 2 y 4 en todas sus inversiones y especies)** no estaba extraída. Renderizadas del PDF V2 a `p099-1.png`…`p102-1.png` y referenciadas en el `.md` del libro. Cada página del libro es ahora un pasaje del buscador (`pagina`, `kb`).
- **FALTA (visible en el visor):** diagramas de la biblioteca de acordes de Juan como datos (hoy son imagen; cada etiqueta tipo `T735` ya dice el voicing: sería JSON limpio), tabla de voicings en `data/` (solo `voicings-borrador.json`), 14 temas de Okazaki, 8 bloques de Ted.

## 2026-11-29 · Ted Greene: capítulos IV y V pasados (PDF 17-24)
- **Hecho (borrador):** `lectura-pNN.json`, `progresiones-pNN.json` y `hoja-pNN.json` de las hojas 17 a 24 de *Modern Chord Progressions*; imágenes en `img/` (fuera de git). `integrar_greene.py` ahora admite renglones con cualquier cantidad de acordes (`desde`, `ns`, grado por acorde, `categoria` por entrada) y diagramas no encontrados (`sin_diagrama`).
- **Verificado:** 0 grados que no coinciden con el motor en 351 acordes; casi todo cierra exacto o con las reglas confirmadas. Para revisar (`revisar`): hoja 17 = 10, 18 = 3, 19 = 1, 20 = 10, 21 = 1, 22 = 5, 23 = 12, 24 = 8. En 20 hay pasos intermedios de transferencia que no son acordes.
- **Falla conocida:** el detector pierde casi todas las X y los círculos sin pintar, y a veces un diagrama (hoja 17: A/9; 20: tres; 21 en adelante, ninguno). Juan corrige en el visor y de ahí se reentrena.
- **Lectura a mano dudosa:** trastes de 22-a, 23, 24 (números chicos); «Dbq» leído como Db9; «F#m7+(b9)».
- **Regla de Juan (rejilla):** respetar los renglones del libro y la cantidad de casilleros por renglón, y dejar los diagramas vacíos como en el original. Hecho: `rejilla_de()` en `integrar_greene.py` (ajusta la rejilla de cada página y falla si dos diagramas caen en el mismo casillero o se rompe el orden), `fila`/`col` por acorde, `hoja-pNN.json` con `COLS` = columnas del libro y el visor (`cajasDe`, `hojaSvg`) dibujando los vacíos. Verificado en el visor real: hojas 17 y 18. Pendiente: pasar la hoja 16 a rejilla (hoy 5 por renglón) sin romper sus ediciones (la clave `id|orden` no cambia).
- **Pendiente de Juan:** revisar las hojas 17-24 en Modo → Ted Greene → Comparación; marcar las X y los diagramas que faltan. Después: reentrenar el detector y seguir con el capítulo VI.


## 2026-12-10 · Digitaciones de acordes (borrador, a revisar por Juan)
- El motor no tenía posiciones de acordes en el mástil. Se creó `datos/importados/digitaciones-abiertas-borrador.json` con Mi, Si7 y Fa♯7 (notas comprobadas por cálculo) para los gráficos del video «Chacarera trunca».
- Falta: que Juan confirme que son las posiciones que toca; recién ahí pasa a `data/`.
