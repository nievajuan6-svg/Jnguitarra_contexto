# Manual: usar NotebookLM para alimentar el motor de teoría musical

> Para qué sirve este documento: tenés tus libros de teoría cargados como fuentes en
> NotebookLM (Google). Esta guía explica qué le podés pedir, en qué formato pedirle
> que te lo entregue, y cómo pasa eso de "respuesta de la IA" a "dato verificado
> dentro del motor" (`MOTOR/`) sin romper la regla de fuentes del
> proyecto (Sección 6 de `motor-teoria-musical.md`): **no se agrega teoría de
> memoria, cada pieza nueva se verifica contra fuente citada antes de entrar**.
> Esto alimenta la "sesión de revisión de teoría aparte" anotada en
> `MOTOR/bitacora.md` (17/09/2026).
>
> Este manual es tuyo, de uso directo — no se fusiona con `plan_motor.md`. El plan
> unificado (`MOTOR/plan_motor.md`, Sección 7) solo referencia este
> documento como el procedimiento oficial de ingesta; si algo cambia acá, no hace
> falta tocar el plan.

## 0. Estado de avance (actualizar a mano cada vez que se corre un prompt)

| Prompt | Tema | Estado | Última corrida | Resultado |
|---|---|---|---|---|
| 1 | Escalas exóticas | ⬜ pendiente | — | — |
| 2 | Escalas "iguales, otro nombre" | ⬜ pendiente | — | — |
| 3 | Dominantes secundarios en menor | ⬜ pendiente | — | — |
| 4 | Chord-scale / avoid notes (Machete) | ⬜ pendiente | — | — |
| 5 | Cadencias y rearmonización | ⬜ pendiente | — | — |
| 6 | Ritmo/métrica folklórica | ⬜ pendiente | — | — |
| 7 | Auditoría final | (se corre por cada tabla, no una vez) | — | — |
| 8 | Funciones tonales y sustitutos diatónicos | ⬜ pendiente | — | — |
| 9 | Matriz de tensiones y notas a evitar (general) | ⬜ pendiente | — | — |
| 10 | Interpolación completa (V7 secundario + ii relativo + subV7) | ⬜ pendiente | — | — |
| 11 | Intercambio modal / préstamos armónicos | ⬜ pendiente | — | — |
| 12 | Conducción de voces y voicings de guitarra | ⬜ pendiente | — | — |
| 13 | Escucha por capas / transcripción (pedagógico) | 🟢 verificado y volcado | 18/09/2026 | `datos/insumos-notebooklm/audicionn1.md` → `plan_niveles.md` Sección 8 (3 métodos citados: Aguilar, Bellora, Rossi/Tajan) |

Los prompts 8-13 salen de `datos/insumos-notebooklm/recomendaciones-notebooklm.md` (una
respuesta de NotebookLM del 18/09/2026 que propuso 7 "tablas fundamentales" para el
motor). Esa respuesta trae ya una estructura de columnas propia, pero **no cita
libro/página/cita textual** — es una sugerencia de diseño de tablas, no una fuente
verificada. Los prompts de la Sección 4 la retoman pero le agregan las columnas de
trazabilidad (`libro`, `pagina_o_capitulo`, `cita_textual`, `nivel_de_certeza`,
`contradicciones_detectadas`) que exige la regla de fuentes del proyecto — nada de
esa respuesta entra al motor sin volver a verificarse contra los libros cargados en
NotebookLM.

Estados sugeridos: `⬜ pendiente` → `🟡 corrido, en revisión` (hay tabla pero
todavía tiene filas "inferido" o contradicciones sin resolver) → `🟢 verificado y
sumado al motor` (ya está en `data/*.json` o `motor-teoria-musical.md`, con su
entrada en `bitacora.md`).

**Excepción al destino habitual**: el Prompt 13 no alimenta `data/*.json` ni
`motor-teoria-musical.md` — es contenido pedagógico (métodos de audición, no
fórmulas de teoría), así que su resultado verificado vive en
`MOTOR_TEORIA/docs/planes/plan_niveles.md` (el plan del framework de niveles del alumno, que
tampoco pertenece a ninguna app puntual). Ver ese documento para el detalle.

## 1. Qué puede exportar NotebookLM (y qué no)

NotebookLM no tiene un botón de "exportar a JSON" ni "exportar a CSV" — no es una
base de datos, es un chat que responde **basándose solo en tus fuentes** y cita de
dónde sacó cada cosa. Lo que sí tiene:

- **Respuestas de chat con citas**: cada respuesta viene con marcadores que apuntan
  al fragmento exacto del libro fuente. Esto es lo valioso — es la prueba de que no
  está inventando.
- **Notas guardadas**: podés guardar una respuesta como "Nota" dentro del notebook,
  para no perderla.
- **Exportar una Nota a Google Docs**: desde el panel de notas hay una opción para
  mandar una nota a un documento de Google Docs (el nombre exacto del botón puede
  variar según la versión de la interfaz — buscá algo como "Exportar a Docs" o el
  ícono de Google Docs junto a la nota).
- **Desde Google Docs**: `Archivo → Descargar → Markdown (.md)` o `Texto sin
  formato (.txt)`. Ese `.md` es el que termina copiado a este repo.

**Conclusión práctica**: como no hay exportación estructurada nativa, la estrategia
es pedirle a NotebookLM que **responda directamente en formato tabla Markdown**
(con columnas fijas, ver Sección 2) — eso se copia/pega tal cual a un archivo y ya
queda con una estructura predecible, lista para convertir a JSON después a mano o
con un script chico.

**Cuidado con derechos de autor**: no subas PDFs completos de libros a este
repositorio ni pegues capítulos enteros en un archivo del proyecto. Lo que sí entra
al repo son las **citas cortas** (una o dos frases, para justificar una fórmula) que
NotebookLM ya te devuelve como respaldo — nunca el texto completo del libro.

## 2. Formato de salida: una tabla por tipo de dato

Pedile siempre la respuesta en una tabla Markdown con estas columnas — así después
se pueden pasar directo a los JSON del motor (`scale-catalog.json`,
`chord-formulas.json`, etc., que ya usan el mismo espíritu: nombre + fórmula +
fuente).

### Para escalas

| columna | qué va acá |
|---|---|
| `nombre_en_el_libro` | tal como la nombra el autor, sin traducir ni "corregir" |
| `formula_grados` | ej. `1 b2 3 4 5 b6 7` (grados desde la tónica, con alteración) |
| `libro` | título exacto de la fuente |
| `pagina_o_capitulo` | lo más preciso posible |
| `cita_textual` | una frase corta, entre comillas, que respalda el dato |
| `nivel_de_certeza` | "explícito en el libro" vs "inferido por la IA" — nunca mezclarlos sin marcar |
| `contradicciones_detectadas` | si otro libro da otra fórmula para el mismo nombre, o el mismo nombre en dos tradiciones distintas |

### Para acordes / tensiones

| columna | qué va acá |
|---|---|
| `nombre_del_acorde` | cifrado tal como aparece (ej. `m7b5`, `7alt`) |
| `formula_notas` | intervalos desde la fundamental |
| `libro` / `pagina_o_capitulo` / `cita_textual` / `nivel_de_certeza` | igual que arriba |

### Para relaciones acorde↔escala (chord-scale) y notas a evitar

| columna | qué va acá |
|---|---|
| `tipo_de_acorde` | ej. `7alt`, `m7b5`, `7sus` |
| `escala_principal` | la que el libro recomienda primero |
| `escalas_alternativas` | otras opciones que el libro menciona, con el contexto de cuándo usarlas |
| `nota_a_evitar` | si el libro la nombra |
| `justificacion` | por qué esa escala funciona ahí, en palabras del libro |
| `libro` / `pagina_o_capitulo` / `cita_textual` / `nivel_de_certeza` | igual que arriba |

### Para armonía funcional (dominantes secundarios, sustitución tritonal, cadencias)

| columna | qué va acá |
|---|---|
| `concepto` | ej. "dominante secundario del ii en tonalidad menor" |
| `formula_o_regla` | la regla tal como la da el libro |
| `contexto_mayor_menor` | a qué tonalidad aplica según el libro |
| `ejemplo_del_libro` | si trae un ejemplo concreto (ej. en Do menor, el V7/iv es...) |
| `libro` / `pagina_o_capitulo` / `cita_textual` / `nivel_de_certeza` | igual que arriba |

### Para ritmo/métrica folklórica

| columna | qué va acá |
|---|---|
| `ritmo` | ej. "chacarera", "zamba" |
| `compas` | ej. 6/8 |
| `celula_ritmica` | patrón de figuras (corcheas/negras/silencios) tal como lo describe el libro |
| `variantes` | si el libro documenta variantes regionales |
| `libro` / `pagina_o_capitulo` / `cita_textual` / `nivel_de_certeza` | igual que arriba |

## 3. Flujo de trabajo, paso a paso

1. **Confirmá que los libros relevantes al tema están cargados** como fuente en el
   notebook antes de preguntar (si NotebookLM no tiene la fuente, no puede citarla
   y va a "alucinar" o negarse — ambas cosas están bien, es la señal de que falta
   cargar ese libro).
2. **Usá uno de los prompts de la Sección 4**, tal cual o adaptado al libro
   puntual que quieras consultar primero.
3. **Guardá la respuesta como Nota** dentro de NotebookLM (por si hay que volver a
   ella) y **exportala a Google Docs → descargá como Markdown**.
4. **Pegá ese Markdown en un archivo temporal** dentro de este repo, por ejemplo
   `MOTOR/datos/insumos-notebooklm/escalas-exoticas.md` (creá la carpeta si
   no existe; es una carpeta de borradores, no de datos oficiales del motor).
5. **Revisión humana, siempre**: leé la tabla, fijate si hay filas marcadas como
   "inferido" (no "explícito") o con contradicciones — esas no entran solas, las
   resolvés vos o las dejás pendientes.
6. **Recién ahí pasa al motor**: lo que queda verificado se suma a
   `MOTOR/data/*.json` (o a `motor-teoria-musical.md` si es una regla,
   no una tabla), citando la fuente igual que ya hace el documento (ver su
   Sección 6, "Fuentes y grado de confianza").
7. **Anotá en `MOTOR/bitacora.md`** qué entró, de qué libro, y qué quedó
   pendiente (contradicciones sin resolver, escalas que ningún libro cargado
   menciona, etc.) — es el mismo archivo donde ya está anotada la sesión de revisión
   de teoría del 17/09/2026.

## 4. Prompts listos para usar

Reemplazá `[LIBRO/S]` por el título exacto si querés limitar la búsqueda a una sola
fuente, o dejalo genérico para que NotebookLM busque en todo el notebook.

### Prompt 1 — Escalas exóticas (Húngara, Española, Flamenca, Enigmática)

```
Actuás como investigador de teoría musical. Usá SOLO la información que está
efectivamente en las fuentes cargadas en este notebook — no completes con
conocimiento general tuyo ni de memoria.

Necesito toda la información disponible sobre estas escalas: Húngara mayor,
Húngara menor, Española heptatónica (escala española/flamenca), Escala flamenca
(si es distinta de la española en tus fuentes), y Escala enigmática.

Para cada una:
1. Nombre exacto tal como aparece en el libro (puede diferir del que te di).
2. Fórmula de grados desde la tónica (ej. 1 b2 3 4 5 b6 7).
3. Libro y página/capítulo donde aparece.
4. Una cita textual corta (una o dos frases) que respalde la fórmula.
5. Si el libro no la menciona, decilo explícitamente — no inventes una fórmula.
6. Si dos libros dan fórmulas distintas para el mismo nombre, marcalo como
   contradicción, no elijas una por tu cuenta.

Entregame el resultado en una tabla Markdown con las columnas:
| nombre_en_el_libro | formula_grados | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

### Prompt 2 — Detectar escalas "iguales pero con otro nombre"

```
Usá solo las fuentes cargadas. Quiero detectar escalas que tengan la MISMA fórmula
de intervalos pero reciban nombres distintos según el libro o la tradición (por
ejemplo: una escala del folclore que en otro libro de jazz aparece como un modo de
la menor melódica o armónica, con otro nombre).

Tomá como base este listado de escalas ya catalogadas: [PEGAR ACÁ la lista de
`_readme` de scale-catalog.json o los nombres de las 44 escalas actuales + las que
sumaste con el Prompt 1].

Para cada coincidencia que encuentres en tus fuentes:
1. Los dos (o más) nombres que designan la misma fórmula.
2. La fórmula compartida.
3. De qué libro sale cada nombre, con página/capítulo.
4. Si algún libro aclara que son la misma escala, citá esa aclaración.

Tabla Markdown: | formula_compartida | nombre_1 | libro_1 | nombre_2 | libro_2 | cita_que_los_vincula | nivel_de_certeza |
```

### Prompt 3 — Dominantes secundarios y sustitución tritonal en tonalidad menor

```
Usá solo las fuentes cargadas. Hoy el motor de teoría solo documenta dominantes
secundarios y sustitución tritonal en tonalidad MAYOR. Necesito extenderlo a
tonalidad menor.

Buscá en tus fuentes cómo tratan los dominantes secundarios (V7/ii, V7/iv, V7/V,
etc.) y la sustitución tritonal cuando la tonalidad de base es menor, prestando
atención a si el libro asume menor natural, armónica o melódica para calcular cada
dominante secundario (esto puede cambiar el resultado).

Para cada dominante secundario que documenten tus fuentes en menor:
1. El grado sobre el que se aplica (ej. "V7 del iv en tonalidad menor").
2. La fórmula/regla exacta que da el libro.
3. Si el libro asume menor natural, armónica o melódica — y si lo aclara o no.
4. Un ejemplo concreto si el libro lo trae (con tonalidad real, ej. La menor).
5. Libro, página/capítulo y cita textual.
6. Si dos libros dan resultados distintos para el mismo caso, marcalo como
   contradicción.

Tabla Markdown: | concepto | formula_o_regla | tipo_de_menor_asumido | ejemplo_del_libro | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

### Prompt 4 — Chord-scale y notas a evitar (verificar lo que ya usa Machete Modal)

```
Usá solo las fuentes cargadas. Tengo esta lista de relaciones acorde→escala que ya
usa una de mis apps, pero nunca se verificaron contra un libro de teoría (están
armadas de memoria/práctica, no citadas):

[PEGAR ACÁ la lista real de scalesFor() de machete-modal/index.html, tipo de
acorde + escala(s) que le asigna hoy]

Para cada una, decime:
1. ¿Tus fuentes confirman esa relación acorde→escala? Si sí, con qué libro,
   página/capítulo y cita.
2. ¿Tus fuentes agregan alternativas que no están en mi lista?
3. ¿Tus fuentes mencionan notas a evitar para ese acorde/escala? Cuáles y por qué.
4. Si tus fuentes NO confirman una relación de mi lista, decilo — no la valides
   igual.

Tabla Markdown: | tipo_de_acorde | escala_principal | escalas_alternativas | nota_a_evitar | justificacion | confirma_lo_que_ya_uso(si/no/parcial) | libro | pagina_o_capitulo | cita_textual |
```

### Prompt 5 — Cadencias y rearmonización (para el corpus de progresiones)

```
Usá solo las fuentes cargadas. Necesito documentar, con fuente citada, las
siguientes cadencias/técnicas de rearmonización que el motor va a modelar como
transformaciones reutilizables: ii-V-I, turnaround, sustitución tritonal,
acorde disminuido de paso, y cadencia backdoor (bVII7-I).

Para cada una:
1. Definición tal como la da el libro (no la definición general que yo ya sé —
   quiero la versión y el vocabulario específico de esa fuente).
2. La fórmula de grados/acordes.
3. Un ejemplo del libro, si lo trae.
4. Libro, página/capítulo, cita textual.
5. Si el libro la llama de otro nombre o la explica distinto a como la nombré yo,
   avisame.

Tabla Markdown: | concepto | formula_o_regla | contexto_mayor_menor | ejemplo_del_libro | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza |
```

### Prompt 6 — Ritmo y métrica folklórica (chacarera, zamba, vidala, cueca, chaya)

```
Usá solo las fuentes cargadas. Necesito la célula rítmica y el compás documentado
en tus fuentes para: chacarera, zamba, vidala, cueca y chaya.

Para cada ritmo:
1. Compás (ej. 6/8).
2. Célula rítmica tal como la describe el libro (patrón de figuras, acentos,
   hemiolas si las menciona).
3. Variantes regionales si el libro las documenta.
4. Libro, página/capítulo, cita textual.
5. Si el libro no cubre alguno de estos ritmos, decilo — no completes con lo que
   ya sabés de otro lado.

Tabla Markdown: | ritmo | compas | celula_ritmica | variantes | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza |
```

### Prompt 7 — Auditoría final antes de sumar al motor

Usalo sobre la tabla ya revisada por vos, antes de pasarla al JSON — es un chequeo
cruzado, no reemplaza tu revisión humana.

```
Te paso una tabla con datos de teoría musical que voy a sumar a un catálogo
oficial. Revisala fila por fila usando SOLO tus fuentes cargadas:

[PEGAR ACÁ la tabla ya armada]

Para cada fila decime: ¿la fórmula es consistente con lo que dicen tus fuentes?
¿falta alguna cita? ¿hay alguna fila marcada como "explícito" que en realidad es
una inferencia? Señalá cualquier inconsistencia, no la corrijas silenciosamente.
```

### Prompts 8-13 — Tablas sugeridas por `recomendaciones-notebooklm`

`datos/insumos-notebooklm/recomendaciones-notebooklm.md` es la respuesta de otra sesión de
NotebookLM que, mirando lo que ya modela el motor (cadencias, rearmonización,
escalas), propuso 7 "tablas fundamentales" para completarlo. Tres de esas tablas ya
están cubiertas por los prompts de arriba (la de dominantes secundarios por el
Prompt 3, la rítmica por el Prompt 6, y el chord-scale/avoid notes por el Prompt 4 —
aunque ese solo audita lo que ya usa Machete Modal, no arma la matriz completa).
Las otras cuatro tablas (funciones tonales, intercambio modal, voicings de
guitarra) y la de transcripción por capas no tienen prompt todavía — son los
Prompts 8 a 13 de acá abajo.

Igual que arriba: usá SOLO las fuentes cargadas, pedí siempre libro + página/capítulo
+ cita textual, y marcá "inferido" vs. "explícito en el libro" — la tabla de
`recomendaciones-notebooklm` es una propuesta de estructura, no una fuente citada, así
que ninguna fila de ahí entra al motor tal cual sin este paso.

#### Prompt 8 — Funciones tonales y sustitutos diatónicos

```
Actuás como investigador de teoría musical. Usá SOLO la información que está
efectivamente en las fuentes cargadas en este notebook — no completes con
conocimiento general tuyo ni de memoria.

Para cada grado del campo armónico mayor (I, ii, iii, IV, V, vi, vii°) necesito,
según tus fuentes:
1. La función tonal que le asignan (tónica, subdominante, dominante, tónica
   sustituta, etc.) — con el nombre y matiz que use el libro, no una lista genérica.
2. Qué acordes da el libro como sustitutos diatónicos de ese grado, y por qué (qué
   notas comparten, qué función mantienen).
3. La nota característica o de mayor peso funcional que señale el libro para ese
   grado (si lo hace).
4. El movimiento de resolución típico que describa el libro para ese grado.
5. Si el libro no cubre alguno de los siete grados, decilo explícitamente.
6. Si dos libros difieren en la función asignada a un grado (por ejemplo, iii como
   tónica sustituta vs. como dominante sin fundamental), marcalo como contradicción.

Tabla Markdown: | grado | funcion_tonal | acordes_sustitutos_diatonicos | nota_caracteristica | movimiento_resolucion_tipico | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

#### Prompt 9 — Matriz general de tensiones y notas a evitar

```
Usá solo las fuentes cargadas. A diferencia de una consulta anterior sobre
chord-scale (que auditaba una lista puntual de una app), acá necesito la matriz
completa: para cada tipo de acorde básico de séptima (Maj7, m7, 7 dominante,
m7b5, °7, m(maj7), maj7#5) que tratan tus fuentes:

1. Fórmula interválica desde la fundamental.
2. Tensiones disponibles (9, #11, 13, etc.) que el libro autoriza para ese acorde.
3. Notas a evitar que señale el libro, y en qué contexto no aplican (por ejemplo,
   la 11 natural evitada en Maj7 salvo que suene como Lidio).
4. La escala madre que el libro asocia a ese acorde para justificar la tensión.
5. Si el libro no trata alguno de estos cinco tipos de acorde, decilo.
6. Si dos libros dan listas distintas de tensiones/avoid notes para el mismo
   acorde, marcalo como contradicción.

Tabla Markdown: | cifrado_tipo | formula_intervalica | tensiones_disponibles | tensiones_evitar | escala_madre_asociada | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

#### Prompt 10 — Interpolación completa por grado objetivo (dominante secundario + ii relativo + sustituto tritonal)

```
Usá solo las fuentes cargadas. El motor ya documenta dominantes secundarios y
sustitución tritonal en tonalidad mayor por separado; necesito la tabla que los
conecta: para cada grado del campo armónico mayor que pueda recibir una
"intensificación" (ii, iii, IV, V, vi), buscá en tus fuentes:

1. El acorde objetivo (con un ejemplo concreto en Do mayor).
2. Su dominante secundario V7 correspondiente.
3. El ii-7 relativo de ese dominante secundario (la pareja ii-V que arma el libro,
   si la trae).
4. El sustituto tritonal (subV7) de ese dominante secundario.
5. La escala de improvisación que el libro recomienda sobre ese dominante
   secundario o su sustituto.
6. Si el libro no cubre alguno de estos cinco grados, decilo.
7. Si dos libros arman parejas ii-V distintas para el mismo dominante secundario,
   marcalo como contradicción.

Tabla Markdown: | grado_objetivo | acorde_objetivo_ejemplo | dominante_secundario_V7 | ii_relativo_asociado | subV7_sustituto_tritonal | escala_improvisacion_dominante | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

#### Prompt 11 — Intercambio modal y préstamos armónicos

```
Usá solo las fuentes cargadas. El motor no documenta todavía intercambio modal
(tomar acordes prestados del modo paralelo menor para una tonalidad mayor).
Buscá en tus fuentes qué acordes prestados documentan y, para cada uno:

1. El grado prestado (ej. IV-6, bVIMaj7, bVII7, ii-7(b5), bIIIMaj7) tal como lo
   cifra el libro.
2. De qué modo paralelo lo toma (eólico, dórico, etc.), según el libro.
3. La función armónica que le asigna (subdominante menor, tónica menor, etc.).
4. La nota característica que aporta ese préstamo (ej. el b6 o el b3).
5. Un uso cadencial frecuente que el libro documente para ese acorde prestado,
   con ejemplo si lo trae (ej. IV-6 → IMaj7 como cadencia plagal menor).
6. Si el libro no cubre alguno de estos préstamos, decilo — no completes con lo
   que ya se sabe de otra fuente.
7. Si dos libros asignan función distinta al mismo préstamo, marcalo como
   contradicción.

Tabla Markdown: | grado_prestado | modo_origen | funcion_armonica | nota_clave_modal | uso_cadencial_frecuente | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

#### Prompt 12 — Conducción de voces y voicings de guitarra

```
Usá solo las fuentes cargadas. Necesito cómo tratan tus fuentes los voicings de
guitarra en bloque (Drop 2, Drop 3, Drop 2 y 4, voicings sin fundamental/rootless) y la
conducción de voces entre acordes consecutivos.

Para cada tipo de voicing que documenten tus fuentes:
1. Nombre del voicing tal como lo llama el libro.
2. Disposición de voces desde el bajo hacia arriba (ej. fundamental-5ta-7ma-3ra).
3. Qué par de voces guía el libro como conducción principal (ej. 3ra y 7ma
   intercambiándose entre acordes consecutivos de una progresión ii-V-I).
4. En qué estilo o contexto lo recomienda el libro (jazz, acompañamiento,
   ensamble).
5. La regla de movimiento/resolución que dé el libro para conectar ese voicing
   con el del acorde siguiente.
6. Si el libro no trata alguno de estos tres tipos de voicing, decilo.
7. Si dos libros describen distinta disposición de voces para el mismo nombre de
   voicing, marcalo como contradicción.

Tabla Markdown: | tipo_voicing | disposicion_voces | guia_de_voces_principal | aplicacion_estilo | movimiento_resolucion_regla | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza | contradicciones_detectadas |
```

#### Prompt 13 — Escucha por capas / transcripción (pedagógico)

Este prompt es distinto de los anteriores: no arma una tabla de datos de teoría
para `data/*.json`, sino un método pedagógico (orden de audición) que podría
alimentar guías de aprendizaje de alguna app del portfolio más adelante. Por eso es
de prioridad más baja — no bloquea nada del motor hoy.

```
Usá solo las fuentes cargadas. Necesito el método de audición activa/transcripción
por capas que documenten tus fuentes (por ejemplo, el enfoque de M. C. Aguilar si
está entre tus fuentes, o cualquier otro método de transcripción por capas que
tengas cargado).

Para cada capa de análisis que describa el método:
1. Nombre de la capa (ej. métrica, bajo, melodía, armonía).
2. Orden de prioridad en el que se escucha (qué se identifica primero).
3. Qué elemento concreto hay que escuchar en esa capa.
4. Qué técnica perceptiva sugiere el libro para identificarlo (ej. cantar la nota
   raíz sin el acorde, discernir si la 3ra suena mayor o menor).
5. Qué salida/resultado se espera anotar de esa capa antes de pasar a la
   siguiente.
6. Si tus fuentes no documentan un método de este tipo, decilo explícitamente en
   vez de inventar una secuencia genérica de "cómo transcribir".

Tabla Markdown: | capa_analisis | orden_prioridad | elemento_a_escuchar | tecnica_perceptiva | salida_esperada | libro | pagina_o_capitulo | cita_textual | nivel_de_certeza |
```

## 5. Qué pasa después de tener las tablas

Este manual llega hasta tener la tabla Markdown revisada y guardada en
`MOTOR/datos/insumos-notebooklm/`. Convertir esa tabla en entradas reales de
`MOTOR/data/*.json` (con su `id`, `nombres[]`, fórmula en el formato
`[pasos, semitonos]` del motor, y la fuente citada en la sección correspondiente de
`motor-teoria-musical.md`) es un paso aparte, manual, siguiendo la misma regla de
siempre: primero al motor central, nunca directo a una app — y con su entrada en
`MOTOR/bitacora.md`.
