# Guía para actualizar el motor teórico (contrato con las apps)

> **Estado: 🟡 borrador para llevar al repo del motor — 01/10/2026.**
> Se escribió desde `JNGUITARRA_V2` (la app que consume el motor). Está pensada para leerse **sin** tener la app
> abierta: todo lo que la app hace hoy con la teoría está descripto acá con ejemplos reales (ejecutados el 01/10/2026
> con el código de la app), y todo lo que el motor debe entregar está especificado como contrato.
>
> **Se lee junto con** `loquenececitanlasherramientas.md` (mismo origen): ese documento es el **inventario y los
> requerimientos** (qué usa cada herramienta, qué falta, anexos con las 60 calidades, 20 familias y 24 escalas);
> éste es el **contrato** (comportamiento actual, esquemas, entrega, decisiones). Donde este texto cita un chequeo
> (`C1`…`C26`) o una sección (`§4.4`), se refiere a ese documento; además, el §6 repite los chequeos en una línea cada uno.
>
> **Lo que NO está acá, a propósito:** el orden de trabajo del motor (lo define la sesión que lo mejora) y el
> inventario de lo que el motor ya tiene (§9, lo completa esa misma sesión).

## Convención de marcas

| Marca | Significa |
|---|---|
| **[V]** | Verificado: lo leí en el código o lo ejecuté; hay salida real citada. |
| **[S]** | Supuesto o **propuesta mía**. No es regla. El motor puede cambiarla si encuentra algo mejor. |
| **[D]** | **Decisión de Juan** pendiente (tabla del §7, con una columna para su respuesta). |
| **[JUAN]** | Decisión ya tomada por Juan. Es regla. |

---

## 1. Reglas que el motor tiene que respetar

Vienen de `REGLAS_MOTOR.md` (las 10 reglas de la app) y de las decisiones de Juan. Resumidas:

1. **[JUAN] Sin dependencia en caliente.** Ninguna app llama al motor al ejecutarse. El motor **entrega archivos**; una skill por app los importa y regenera el código de esa app.
2. **[JUAN] Formato elegido:** **un JSON por catálogo** + una **skill que regenera el código** + **tests de guardia** que fallan si la copia de la app no coincide con el motor.
3. **[JUAN] El cifrado real es la fuente de verdad** (el acorde tal como está escrito en la hoja). Grados, escalas, colores y nombres se **derivan** de él; nunca al revés.
4. **[JUAN] Sin dobles alteraciones** al escribir notas (enarmonía simple): ni `Bbb` ni `F##`. Cuando una transposición las habría generado, se **avisa** qué acorde cambió.
5. **[JUAN] Nada de teoría de memoria:** cada dato apunta a su fuente (`fuente_id`). Lo que no se sabe queda `revision` o `null`; **nunca se inventa** (C26).
6. **[JUAN] Los temas nuevos vienen de PDF o imagen** (extractor del motor). El formato tiene que conservar lo que hoy se pierde: repeticiones, casillas, coda/segno, `%`, renglones, tiempo del acorde en el compás.
7. **[JUAN] El motor va a crecer** («muchas más funciones que iré mejorando»): el formato tiene que permitir **agregar** capacidades sin romper las existentes (§5.4).
8. Toda entrada nueva que tenga origen humano o de libro lleva su `origen`. Todo cambio del motor corre el **golden set** antes de entregarse.
9. **[S]** Lógica y datos separados: los JSON son **datos**; el código que los usa (parser, transposición, dibujo) vive en cada app y se prueba con el golden set.

**Lo que el motor NO debe hacer** (queda en cada app): interfaz, colores de pantalla, zoom, exportar a PNG, imprimir, el reparto **al azar** de «escalas sugeridas» (la principal pesa el doble y hay 1 de cada 3 veces una segunda; es decisión de producto), y cualquier persistencia de usuarios.

---

## 2. Qué hace la app hoy con la teoría (especificación por ejemplos)

Esto es lo que las apps esperan **hoy** y que el motor, al entregar datos nuevos, **no puede romper** salvo decisión explícita. Todos los ejemplos son **[V]**: salida real de las funciones.

### 2.1 Modelo de datos que manejan las funciones

- **Cifrado iReal** por acorde, en texto: `Bb^7/D`. Partes: raíz (`A`–`G` + `b`/`#`), calidad (sufijo: `^7`, `-7`, `h7`, `o7`, `7b9`, `7alt`, `sus`, `69`…), bajo opcional tras `/`. Especiales: `N.C.`.
- Un **compás** es un texto con acordes separados por espacios: `"D-7 G7"`. Un tema es una lista de compases.
- Un **tono** (nota) es `[A-G]` + `b` o `#` (una sola alteración, **nunca** dos).
- Una **tonalidad** es un tono; el sufijo `-` la hace menor: `C-`, `Bb`, `F#`.
- Una **escala** se describe por grados `[pasos de letra, semitonos]` (ver §2.6).

### 2.2 `parsearAcorde(texto)` → `{texto, estado, nc, raiz, calidad, bajo}`

| Entrada | Salida (resumen) |
|---|---|
| `Bb^7/D` | `estado:'ok'`, `raiz:'Bb'`, `calidad:'^7'`, `bajo:'D'` |
| `N.C.` | `estado:'ok'`, `nc:true`, sin raíz |
| `Cxyz` | `estado:'revision'`, `raiz:'C'`, `calidad:'xyz'` (la calidad **no** está en la tabla) |

- `estado:'ok'` solo si la **calidad** figura en la tabla de calidades (hoy 60, Anexo A). Todo lo demás → `'revision'`.
- Un acorde en `revision` **nunca** se traduce ni se transpone ni recibe escalas: se muestra tal cual, en rojo.

### 2.3 Nombres: `nombreAcorde` / `partesAcorde` / `enSolfeo`

| Entrada | Salida |
|---|---|
| `Eb^7` | `Ebmaj7` |
| `F-6` | `Fm6` |
| `Bb^7/D` en solfeo | `Sibmaj7/Re` (raíz y bajo cambian; la calidad **no**) |
| `G7b9` con ASCII | raíz `G`, calidad `7b9` (con símbolos sería `7♭9`) |

- Las fuentes manuscritas **no traen `♭ ♯`**: por eso existe la variante `ascii` (`b`, `#`). El motor tiene que entregar **ambas** escrituras de cada calidad (§3, `calidades.json`).
- Solfeo: Do Re Mi Fa Sol La Si + alteración (`Bb` → `Sib`).

### 2.4 Grados: `gradoDe(acorde, tonalidad)` → romano o `null`

| Acorde | Tonalidad | Salida | Nota |
|---|---|---|---|
| `D-7` | `C` | `ii7` | minúscula si la calidad es menor |
| `F/A` | `C` | `IV/3` | el bajo sale como **cifra de inversión** (intervalo del bajo sobre la raíz del acorde) |
| `Db7` | `C` | `bII7` | |
| `Eb^7` | `C-` | `bIIImaj7` | **[V] rareza:** en menor el grado se cuenta desde la tónica con la grafía «de mayor» (`bIII`). Ver decisión **D11** |
| `N.C.` | `C` | `null` | |

- El grado se **deriva**; no se guarda en los temas (salvo que el motor decida guardarlo además como dato de control).

### 2.5 Transposición: `transponerCompases(compases, origen, destino)` → `{compases, cambios}`

| Entrada | Salida |
|---|---|
| `["Ab7","Bb-7"]`, `C` → `F#` | `["D7","E-7"]`, `cambios: []` |
| `["D-7 G7","C^7"]`, `C` → `Gb` | `["G#-7 C#7","F#^7"]`, `cambios: []` |
| `["Bb^7"]`, `Bb` → `Bb` | sin cambio (conserva la grafía original) |

- Conserva la **calidad** intacta y solo cambia raíz y bajo.
- La grafía se elige por la **tonalidad de destino**: `preferenciaDe` devuelve `'b'`, `'#'` o `'n'` (neutra).
  Ejemplos **[V]**: `C→n`, `G→#`, `F→b`, `Bb→b`, `F#→#`, `A-→n`, `E-→#`, **`Eb-→#`**, `C#-→#`.
- **[V] Dos rarezas que hay que decidir (D12):**
  - `Gb` **escribe** como `F#` (`["D-7 G7"]` C→Gb da `G#-7 C#7`): las tonalidades de 6 alteraciones se tratan como sostenidos.
  - `Eb-` se trata como `D#-` (la menor rara como `Reb-` se evita, y aquí cae del lado sostenidos).
- Los 12 destinos que ofrece la app: mayores `C Db D Eb E F F# G Ab A Bb B`; menores `C C# D Eb E F F# G G# A Bb B`.
- `cambios` lista `{de, a}` cuando la grafía «por letra» habría llevado **doble alteración** y se usó la enarmonía simple. Si origen o destino no se entienden, **lanza error** (no adivina).

### 2.6 Escalas: `notasDeEscala(escala, raiz, preferencia)`

- La escala guarda `grados: [[pasos, semitonos], …]`. `pasos` = cuántas **letras** se avanza desde la raíz (la 3.ª de una escala de 7 notas tiene `pasos=2`); `semitonos` = distancia real.
- Se escribe **por letra** (la 3.ª de Bb es D). Si eso da doble alteración → enarmonía simple con la preferencia de la tonalidad.
- Ejemplos **[V]**: Jónico sobre `Gb` con `b` → `Gb Ab Bb Cb Db Eb F`; sobre `F#` con `#` → `F# G# A# B C# D# E#`.
- **[S] Límite actual:** la app calcula la letra con `pasos % 7`; sirve para 7 notas. Escalas de 5, 6, 8 o 12 notas (pentatónicas, bebop, cromática) se resuelven hoy por arreglos locales. **El motor tiene que entregar el `pasos` de cada nota explícito** (y no dejar que la app lo adivine). Ver D14.
- **Raíz desplazada:** una sugerencia puede empezar en otra nota que la raíz del acorde (`desde`, en semitonos): «Menor melódica +1» sobre C empieza en Db. Los **grados se cuentan desde la raíz del acorde**, no desde la de la escala (para estudiar qué función cumple cada nota sobre el acorde).

### 2.7 Notas de un acorde: `tonosDeCalidad(calidad)` → semitonos sobre la raíz

| Calidad | Tonos | Calidad | Tonos |
|---|---|---|---|
| `^7` | 0 4 7 11 | `7b9` | 0 1 4 7 10 |
| `-7` | 0 3 7 10 | `13` | 0 2 4 7 9 10 |
| `-^7` | 0 3 7 11 | `7alt` | 0 1 3 4 6 8 10 |
| `h7` | 0 3 6 10 | `69` | 0 2 4 7 9 |
| `o7` | 0 3 6 9 | `sus` | 0 5 7 |

- Hoy se **deduce leyendo el sufijo** (carácter por carácter). El motor debe entregar la lista **explícita** por calidad (`tonos`) para que la app deje de interpretar texto.
- **[V] Convenciones ya tomadas:** `13` lleva 9.ª natural (0 2 4 7 9 10) salvo que la alteración la reemplace (`13b9`, `13#9`); `7alt` = 0 1 3 4 6 8 10; `sus` = sin 3.ª, con 4.ª.

### 2.8 Acorde → escala: `escalasDelAcorde(acorde, tonalidad)` → `{familia, principal, alternativas}` o `null`

Mecanismo: calidad → **familia** (`FAMILIA_DE`, 60 → 20) → lista de escalas de la familia (la primera es la principal). Después, **reglas de función** cambian la principal según el grado del acorde en la tonalidad. **[V]** Resultados reales:

| Acorde | En | Familia | Principal | Alternativas |
|---|---|---|---|---|
| `C^7` | `C` | mayor | Jónico | Lidio, Bebop mayor, Pentatónica mayor, Menor melódica +9 |
| `F^7` | `C` | mayor | **Lidio** | Bebop mayor, Pentatónica mayor, Menor melódica +9 |
| `G7` | `C` | dom | Mixolidio | Lidio dominante, Superlocrio (alterada), Bebop dominante, Mixolidio b6, Frigio dominante |
| `Db7` | `C` | dom | **Lidio dominante** | Superlocrio (alterada), Bebop dominante, Mixolidio b6, Frigio dominante |
| `D-7` | `C` | menor | Dórico | Eólico, Frigio, Pentatónica menor, Blues |
| `E-7` | `C` | menor | **Eólico** | Dórico, Frigio, Pentatónica menor, Blues |
| `A-7` | `C` | menor | **Eólico** | Dórico, Frigio, Pentatónica menor, Blues |
| `N.C.` | `C` | — | `null` | — |

Reglas de función vigentes (**[V]**, `escalas.js`), que el motor debe pasar a **datos**:

1. **Mayor en la tónica** (grado 0) → Jónico (el resto de los mayores: Lidio primero).
2. **Dominante sobre ♭II, ♭III, ♭VI, ♭VII** (grados 1, 3, 8, 10) → la principal deja de ser Mixolidio (**Lidio ♭7**, dominante sustituto).
3. **Menor sobre iii y vi** (grados 4 y 9) → Eólico primero, Dórico segundo.
- Nota: las tres reglas son las de la app vieja (**origen: ella**, no una fuente académica). El motor tiene que **ponerles fuente y justificación** (§4.4 del otro documento). Hay además **familias que propuse yo** y están marcadas «propuesta» en el código (mayor con ♯11, `7b9`, `7b13`, `7b9b13`, sus con ♭9/♭13, `h9`, `-b6`, `^7#5`, `sus`): **a revisar con fuente**.

### 2.9 Color del grado: `colorDeGrado(acorde)`

| Acorde | Color |
|---|---|
| `G7`, familias dom / sus / aumentado | **rojo** |
| `D-7`, `Bh7`, `Co7` (menor / semidisminuido / disminuido) | **azul** |
| `C^7` y el resto | verde |
| `Cxyz` (en revisión) | verde |

- **[S]** Esta clasificación es **suposición mía** (no viene de una fuente). **D3:** ¿se hace por tipo de acorde (como hoy) o por **función armónica** (T/S/D)?

### 2.10 Temas: `compasesDe(cifrado, secciones)` y el dato que hay

- Formato **v1** (tabla `temas`): `cifrado` = lista de compases (texto), `secciones` = una letra por compás, más título, compositor, estilo, tonalidad, compás (`4/4`…), tempo, `formato_version = 1`.
- **[V]** Corpus: 1.410 temas, 40.488 compases; compás 4/4 (1.301), 3/4 (99), 6/4 (6), 5/4 (3), 6/8 (1); 25 tonalidades; 18 estilos; 55.893 acordes con **0** en revisión.
- **[V]** Lo que el v1 **no tiene** y la hoja necesita: repeticiones, casillas, renglones, barras, coda/segno, duración de cada acorde. Los temas v1 están **desplegados** («There Is No Greater Love»: 28 compases vs 32 del manuscrito; secciones 12/8/8 en vez de 8×4).
- **Reparto de acordes dentro del compás:** la app los reparte **en partes iguales** y avisa los casos dudosos (4/4 con 3 acordes: 628 compases; 6/4 o 5/4 con 2). El motor debe entregar el dato real (`tiempo`, `duracion`).

### 2.11 Lo que usan Diagramas de mástil y Bombo (sin ejemplos ejecutados)

**[V]** por lectura de código, **sin** salida ejecutada:

- **Diagramas de mástil:** 46 escalas (el motor 50), 26 acordes (= motor), afinaciones guitarra estándar / Drop D / DADGAD, bajo 4/5 y ukulele (`midi` por cuerda), patrones por cuerda, formas CAGED de tríada, neo-riemannianas P/L/R (el modo Tonnetz está deshabilitado), nombre de un acorde a partir de sus notas.
- **Bombo:** 5 géneros (vidala, chacarera, zamba, cueca, chaya), cada uno con compás, patrón de 12 celdas y BPM mínimo / máximo / por defecto.

---

## 3. Contrato de salida: los archivos que el motor entrega

### 3.1 Reglas de formato de **todos** los archivos

| Regla | Valor |
|---|---|
| Codificación | UTF-8 **sin BOM**, fin de línea `LF` |
| Estilo JSON | sangría de 2 espacios, **claves en orden fijo** (las que define este contrato, en el orden de cada tabla), sin comas finales |
| `id` | minúsculas, sin tildes, `snake_case`, **estable para siempre** (un nombre visible puede cambiar, un id no). Una nota con alteración usa `b`/`s` no `#` dentro de ids: `do_s`, `si_b` **[S]** |
| Nombres | dos capas: `id` (máquina) y `nombres` `{es, ascii, alias[]}` |
| Fuente | todo dato de teoría lleva `fuente_id` (catálogo `fuentes.json`) y, si se verifica, `verificada: true/false/null` |
| Estado | `estado`: `ok` · `revision` · `descartado`. Nada pasa a `ok` sin fuente |
| Campos desconocidos | valor `null` explícito y `estado: "revision"`. **Prohibido rellenar con un supuesto** |
| Cada archivo | lleva `formato` (entero) y `_readme` (qué es, qué no es) |
| Reproducibilidad | ningún campo cambia entre corridas si los datos no cambian (sin fechas de generación dentro de los datos; la fecha va en el `manifest`) |

### 3.2 Esquemas por archivo

Convención: **R** = obligatorio, **O** = opcional, `T[]` = lista. Los ejemplos de campos son **[S]**.

**`manifest.json`**

| Campo | Tipo | R/O | Descripción |
|---|---|---|---|
| `motor_version` | `"MAYOR.MENOR.PARCHE"` | R | versión del conjunto (§5.2) |
| `generado_en` | fecha ISO | R | |
| `archivos` | `{ruta, formato, sha256}[]` | R | uno por archivo entregado |
| `requiere` | `{archivo: formato_minimo}` | O | dependencias entre archivos |

**`fuentes.json`:** `fuentes: {id, tipo(libro/articulo/web/app), titulo, autor, anio, paginas?, url?, canonicidad(maxima/alta/media_alta/advertencia)}[]`.

**`notas.json`:** `notas` (los 12 pitch class con sus nombres por preferencia `b`/`#`/`n`), `solfeo` (A–G → Do…Si), `glifos` (`b`/`#` ↔ `♭`/`♯`), `politicas_escritura` (`literal`, `simplify`, `simplify-when-extreme`, con la definición de cada una).

**`tonalidades.json`:** por cada una de las 24: `id`, `modo`, `pc`, `armadura` (−7…+7), `preferencia` (`b`/`#`/`n`), `nombre` por notación, `relativa`, `paralela`, `grafia_preferida` (incluye las «imposibles» y qué se escribe en su lugar: D12).

**`intervalos.json`:** 12 semitonos → `nombre`, `grado` (`b3`, `#4`…), `romano` mayúscula y minúscula, `cifra_inversion` (la que sale en `IV/3`).

**`calidades.json`** (la gramática del cifrado; sustituye a la tabla de 60 del código):

| Campo | Tipo | R/O | Ejemplo |
|---|---|---|---|
| `id` | string | R | `dom7_b9` |
| `notacion` | `{ireal, americano, latino, ascii, simbolos}` | R | `{ireal:"7b9", americano:"7b9", latino:"7b9", ascii:"7b9", simbolos:"7♭9"}` |
| `nombre_visible` | string | R | con `♭ ♯` para `simbolos`; igual con `b #` para `ascii` |
| `tonos` | `int[]` | R | `[0,1,4,7,10]` (semitonos sobre la raíz; lista **explícita**) |
| `formula` | `[pasos, semitonos][]` | R | para escribir las notas por letra |
| `menor` | bool | R | `true` si en el grado se escribe en minúscula |
| `grado_sufijo` | string | R | lo que va detrás del romano: `7♭9` |
| `familia` | string | R | id de familia de `chord-scale.json` |
| `alias_de` | id | O | si es otra escritura de una calidad existente |
| `fuente_id`, `estado` | | R | |

**`escalas.json`:**

| Campo | Tipo | R/O | Descripción |
|---|---|---|---|
| `id`, `nombres {es, ascii, alias[]}` | | R | |
| `grupo`, `caracter` | string | R | grupo del catálogo (mayor, menor, simétricas…) y carácter |
| `grados` | `[pasos, semitonos][]` | R | **`pasos` explícito** (letras a avanzar), no derivado |
| `modo_de` | `{escala, grado}` | O | de qué escala madre es modo, y qué grado |
| `alias_de` | id | O | (Messiaen 1 y 2 repiten otras escalas) |
| `contar_al_identificar` | bool | R | `false` para los alias, así no cuentan doble al identificar |
| `verificada`, `fuente_id`, `estado` | | R | las «exóticas» entran `verificada:false` (D9) |

**`chord-scale.json`:**

| Campo | Tipo | R/O | Descripción |
|---|---|---|---|
| `familias[].id` | string | R | |
| `familias[].calidades` | `id[]` | R | qué calidades cubre |
| `principal` | `{escala, etiqueta, desde, nota, fuente_id}` | R | `desde` = semitonos sobre la raíz donde **empieza** la escala |
| `alternativas` | misma forma, **ordenadas por prioridad** | R | puede ser `[]` |
| `peso` | número | O | prioridad numérica si el motor la define (hoy el azar es de la app) |
| `evitar` | `grado[]` | R | notas a evitar (ver criterio en el campo `criterio_evitar`) |
| `criterio_evitar` | string | R | p. ej. «semitono sobre una nota del acorde» + fuente |
| `tensiones` | `grado[]` | R | tensiones disponibles |
| `caracteristicas` | `grado[]` | O | notas características de la escala sobre ese acorde |
| `reglas_funcion` | `{cuando, principal}[]` | O | `cuando`: `{modo, grados_semitonos[], contexto?}` (los casos de §2.8) |
| `estado`, `fuente_id` | | R | |

**`armonia.json`:** `funciones` (por grado y modo: tónica / subdominante / dominante), `dominantes_secundarios`, `sustitutos_tritonales`, `intercambio_modal`, `cadencias` (`ii_v_i`, `backdoor`, `turnaround`, `coltrane`…) **como transformaciones reutilizables**: `{id, patron, entrada, salida}`. Resuelve D11 (grados en menor).

**`afinaciones.json`:** `{id, instrumento, nombre, cuerdas: [{pc, midi}], trastes, fuente_id}`.

**`patrones.json`:** patrones de escala por instrumento: `{id, tipo(3_por_cuerda/caged/caja_pentatonica), escala, posiciones: [{nombre, ventanas[]}]}`.

**`digitaciones.json`:** `{acorde(calidad id), afinacion, voicings: [{frets:[int|null], dedos:[int|null], cejilla?, dificultad, inversion, fuente_id}]}` (`null` = cuerda muda, `0` = al aire).

**`ritmos.json`:** compases `{id, unidad, tiempos, agrupacion, fuertes[], subdivision}` y células `{id, compas, celdas[], bpm{min,max,defecto}, fuente_id}` (primera tabla: los 5 géneros del Bombo).

**`plantillas.json`:** progresiones tipo `{id, nombre, modo, grados[], comentario, origen(corpus/libro)}`.

**`golden.json`:** `casos: {id, funcion, entrada, salida, por_que}[]` (§4).

**`temas/<libro>.json`** (temas v2):

| Campo | Tipo | R/O | Descripción |
|---|---|---|---|
| `formato_version` | `2` | R | |
| `origen` | `{tipo, archivo, pagina, extractor, fecha}` | R | |
| `titulo`, `compositores[]`, `estilo`, `tonalidad`, `modo`, `compas`, `tempo` | | R | `tempo` puede ser `null` |
| `forma` | string | O | `AABA` |
| `secciones` | `{id, desde, hasta}[]` | R | cubren todos los compases sin huecos (C18) |
| `compases[].n`, `.renglon` | int | R | renglón = líneas de la hoja original |
| `compases[].barra_inicio`, `.barra_fin` | `simple/doble/repeticion/final` | R | |
| `compases[].casilla` | `1/2/3/null` | R | |
| `compases[].repite_anterior` | bool | R | `%` como **dato** |
| `compases[].marcas[]` | `coda/segno/dc/ds/al_coda/fine` | R | puede ser `[]` |
| `compases[].acordes[]` | `{original, ireal, tiempo, duracion, confianza, parentesis?}` | R | `ireal` se normaliza con `calidades.json` |
| `estado`, `avisos[]` | | R | `ok` / `revision` |

Se guarda **como se escribió**. El **orden de ejecución** (desplegado) lo **deriva** una función del motor; no se guarda.

---

## 4. Golden set: casos semilla

Los casos de §2 son **[V]** y sirven de primera versión del `golden.json`. Cada uno: función, entrada, salida esperada y el porqué.

| id sugerido | función | entrada | salida esperada | por qué |
|---|---|---|---|---|
| `parsear_bajo` | parsearAcorde | `Bb^7/D` | raíz `Bb`, calidad `^7`, bajo `D`, `ok` | caso base |
| `parsear_nc` | parsearAcorde | `N.C.` | `nc:true` | acorde especial |
| `parsear_desconocido` | parsearAcorde | `Cxyz` | `revision` | no se adivina (C26) |
| `nombre_maj7` | nombreAcorde | `Eb^7` | `Ebmaj7` | iReal → americano |
| `nombre_solfeo` | nombreAcorde (solfeo) | `Bb^7/D` | `Sibmaj7/Re` | solo cambia raíz y bajo |
| `grado_simple` | gradoDe | `D-7` en `C` | `ii7` | minúscula por calidad menor |
| `grado_inversion` | gradoDe | `F/A` en `C` | `IV/3` | el bajo es la cifra |
| `grado_bemol` | gradoDe | `Db7` en `C` | `bII7` | |
| `grado_menor` | gradoDe | `Eb^7` en `C-` | hoy `bIIImaj7` | **depende de D11** |
| `transponer_a_fs` | transponerCompases | `["Ab7","Bb-7"]` C→F# | `["D7","E-7"]`, sin cambios | |
| `transponer_a_gb` | transponerCompases | `["D-7 G7","C^7"]` C→Gb | hoy `["G#-7 C#7","F#^7"]` | **depende de D12** |
| `pref_menor_rara` | preferenciaDe | `Eb-` | hoy `#` | **depende de D12** |
| `tonos_7b9` | tonosDeCalidad | `7b9` | `[0,1,4,7,10]` | |
| `tonos_13` | tonosDeCalidad | `13` | `[0,2,4,7,9,10]` | 9.ª natural |
| `tonos_7alt` | tonosDeCalidad | `7alt` | `[0,1,3,4,6,8,10]` | 5.ª reemplazada por alteraciones |
| `escala_tonica` | escalasDelAcorde | `C^7` en `C` | principal Jónico | regla 1 |
| `escala_subdom` | escalasDelAcorde | `F^7` en `C` | principal Lidio | |
| `escala_dom_sust` | escalasDelAcorde | `Db7` en `C` | principal Lidio dominante | regla 2 |
| `escala_iii` | escalasDelAcorde | `E-7` en `C` | principal Eólico | regla 3 |
| `notas_gb` | notasDeEscala | Jónico, raíz `Gb`, `b` | `Gb Ab Bb Cb Db Eb F` | por letra |
| `notas_fs` | notasDeEscala | Jónico, raíz `F#`, `#` | `F# G# A# B C# D# E#` | por letra, sin doble alteración |
| `color_dom` | colorDeGrado | `G7` | rojo | **depende de D3** |

**Regla:** un caso del golden solo cambia de salida si **el cambio era el propósito** del cambio del motor, y se explica en el `CHANGELOG`.

---

## 5. Protocolo de entrega

### 5.1 Qué se entrega
Una carpeta única (p. ej. `export/`), **autocontenida**: `manifest.json` + todos los archivos de §3 + `CHANGELOG.md`. Es lo único que lee la skill de la app. **[S]** nombre de la carpeta: a definir en el motor.

### 5.2 Versionado
- **`motor_version` (MAYOR.MENOR.PARCHE):** PARCHE = corrección de dato (un typo, una fuente); MENOR = se **agrega** algo (escala, calidad, archivo nuevo); MAYOR = se **cambia o quita** algo que una app puede estar usando.
- **`formato` (por archivo):** sube solo si cambia el **esquema**. Un archivo nuevo empieza en 1.
- La app guarda la última `motor_version` aplicada; si es la misma, **no hace nada** (idempotente).

### 5.3 Hash del manifest
`sha256` de los **bytes** del archivo tal como se entrega (UTF-8, LF, sin BOM, claves en orden fijo). Por eso el formato estable de §3.1 es obligatorio: dos corridas sin cambios dan el mismo hash.

### 5.4 Compatibilidad: cómo agregar sin romper
- **Se puede agregar** (MENOR): escalas, calidades, familias, campos opcionales, archivos nuevos.
- **Nunca se borra un `id`:** se marca `estado:"descartado"` con `reemplazado_por` (o `alias_de`). Las apps lo siguen entendiendo.
- **Campos nuevos** siempre **opcionales** al principio; se vuelven obligatorios solo con un `formato` nuevo.
- Una capacidad nueva entra con su ficha (`loquenececitanlasherramientas.md` §9) → archivo nuevo o campo opcional → chequeos nuevos en el golden.

### 5.5 `CHANGELOG.md` (por versión)
Qué se agregó / cambió / quitó, con `id` afectados, `fuente_id` y **qué casos del golden cambiaron y por qué**. La app lo copia a su bitácora.

### 5.6 Qué hace la app al recibirlo
1. Lee el `manifest`, si la versión ya está aplicada, sale.
2. Valida cada JSON contra el esquema y corre los chequeos de §6.
3. Muestra el **informe de diferencias** (dry-run por defecto).
4. Con confirmación, regenera sus archivos de datos y corre su golden set y sus tests de guardia; si fallan, **revierte**.
5. Anota en su bitácora la versión del motor y cada diferencia.

---

## 6. Chequeos: criterio de «listo» por archivo

Cada archivo se considera entregable cuando pasa **sus** chequeos (los IDs coinciden con los del otro documento, §5).

| ID | Qué verifica | Criterio de aceptación | Archivo |
|---|---|---|---|
| C1 | Cada escala en las **12 tónicas** | ninguna nota con triple alteración; las usadas en chord-scale, tampoco con doble | `escalas` |
| C2 | Fórmula ↔ nombre ↔ modo | los 7 modos de cada escala madre salen de rotar la fórmula y coinciden con el catálogo | `escalas` |
| C3 | Identificación | dado un conjunto de notas, se identifica la escala correcta (Fa# mayor, 7.º grado = Mi# disminuido como control) | `escalas` |
| C4 | Fuente por escala | toda escala con `fuente_id`; las «exóticas» `verificada:false` hasta revisión | `escalas` |
| C5 | Sin duplicados | misma fórmula con dos `id` sin ser alias → error | `escalas` |
| C6 | Ida y vuelta entre notaciones | iReal ↔ americano ↔ latino ↔ ASCII sobre todos los acordes del corpus: `a→b→a` igual | `calidades` |
| C7 | Fórmula ↔ tonos ↔ calidad | `tonos` explícitos coinciden con los que da la fórmula | `calidades` |
| C8 | Acorde ↔ grado ↔ acorde | en cualquier tonalidad devuelve el original (con bajo) | `armonia`, `calidades` |
| C9 | Cobertura del corpus | 100 % de los acordes de los temas importados se reconoce; lo demás `revision` e informado | `calidades`, `temas` |
| C10 | Contención | la escala **principal** de cada calidad contiene **todas** las notas del acorde | `chord-scale` |
| C11 | Alternativas | existen, no repiten la principal, cada una con `nota` y `fuente_id` | `chord-scale` |
| C12 | Cobertura | toda calidad tiene al menos una sugerencia | `chord-scale` |
| C13 | Reglas de función | donde cambian la principal, sigue cumpliéndose C10 | `chord-scale` |
| C14 | Evitar y tensiones | subconjunto de la escala, no coinciden entre sí y respetan el criterio declarado | `chord-scale` |
| C15 | Transposición | el grado de cada acorde es invariante al transponer | `tonalidades`, `armonia` |
| C16 | Sin dobles alteraciones | todo tema a las 5 tonalidades con más bemoles, sin doble alteración y con el aviso de cambios | `notas`, `tonalidades` |
| C17 | Armaduras y nombres | las 24 tonalidades con armadura, preferencia y nombre; ninguna menor «imposible» | `tonalidades` |
| C18 | Estructura de tema | `total_compases` = compases; las secciones cubren todos sin huecos | `temas` |
| C19 | Repeticiones | cada inicio con su fin; casillas consecutivas dentro de una repetición; coda y segno de a pares | `temas` |
| C20 | `%` | nunca en el compás 1 ni en el primero de una sección | `temas` |
| C21 | Acordes por compás | cantidad ≤ tiempos; `tiempo` ordenados y dentro del compás | `temas` |
| C22 | Desplegado | el orden de ejecución que deriva el motor recorre todos los compases y termina | `temas` |
| C23 | Duplicados | mismo título + compositor: se informa, no se duplica | `temas` |
| C24 | Golden compartido | `golden.json` corre en la app tras cada importación y falla si difiere | todos |
| C25 | Consistencia | todo `id` referenciado existe (escala en chord-scale, calidad en familia, fuente en escala) | todos |
| C26 | No adivinar | lo desconocido queda `revision` o `null` | todos |

*(Los chequeos nuevos que sume Juan entran a esta tabla con ID y criterio.)*

---

## 7. Decisiones abiertas

Las **respuestas de Juan** van en la última columna (vacía). Mi propuesta es **[S]**, no regla.

| # | Pregunta | Mi propuesta [S] | Respuesta de Juan |
|---|---|---|---|
| D1 | Notación **canónica** del cifrado: ¿iReal (`-`, `^`, `h`) o americano (`m`, `maj`, `m7b5`, que es lo que normaliza el extractor)? | `calidades.json` con las cuatro escrituras; la canónica es un `id`; cada app elige cómo mostrar | |
| D2 | «Diagramas de acordes»: ¿herramienta nueva o el modo Acordes de Diagramas de mástil? | Si es nueva, empezar por `digitaciones.json` + `afinaciones.json` | |
| D3 | Color de los grados: ¿por tipo de acorde (hoy) o por función armónica (T/S/D)? | Por función; vive en el motor | |
| D4 | Notas a evitar y tensiones: ¿dentro de `chord-scale.json` o en `tensiones.json`? | Dentro, por `(calidad, escala)` | |
| D5 | Temas en Supabase: ¿`estructura jsonb` en la tabla `temas` o tabla nueva `temas_v2`? | `estructura jsonb` y derivar `cifrado` / `secciones` | |
| D6 | ¿Dónde vive la skill de importación? | En cada app, con una plantilla en el motor | |
| D7 | Tiempo del acorde: el extractor asigna solo tiempo 1 o 3 en 4/4. ¿Alcanza o se quiere duración en tiempos? | Guardar `tiempo` y `duracion`; el extractor la calcula con el acorde siguiente | |
| D8 | Revisión humana de temas con `estado:revision`: ¿dónde y quién aprueba? | Dashboard del motor: aprobar / corregir / descartar | |
| D9 | Escalas «exóticas» y dominantes en menor: ¿verificar antes o después de importar? | Importarlas con `verificada:false`, marcadas | |
| D10 | ¿Qué catálogo se regenera primero en las apps? | `escalas.json` y `calidades.json` (chicos y con golden armado) | |
| **D11** | **Grados en tonalidad menor:** hoy `Eb^7` en `C-` sale `bIIImaj7` (cuenta desde la tónica con grafía «de mayor»). ¿Se mantiene (`bIII`), se pasa a la convención de la menor natural (`III`), o a la que use cada libro? | Menor natural como base (`III`, `VI`, `VII`) y las alteraciones de la armónica/melódica explícitas; el motor fija la convención y la documenta | |
| **D12** | **Tonalidades de 6 alteraciones y menores raras:** hoy `Gb` se escribe como `F#` y `Eb-` como `D#-`. ¿Es lo querido? | Decidir una tabla de **grafía preferida** por tonalidad (en `tonalidades.json`) y probar con C15/C16/C17 | |
| **D13** | **Dónde vive el peso/azar** de «escalas sugeridas»: hoy es de la app. | Queda en la app; el motor solo entrega el `peso` opcional | |
| **D14** | **Escalas que no son de 7 notas** (pentatónicas, bebop, cromática, simétricas): ¿cómo se escriben las letras? | `pasos` explícito por nota en `escalas.json` (no derivado) | |

---

## 8. Qué es decisión y qué es propuesta

- **Decisiones de Juan ([JUAN]):** §1 puntos 1–8 (sin dependencia en caliente, formato JSON por catálogo + skill + guardia, cifrado real como verdad, sin dobles alteraciones, fuentes obligatorias, temas desde PDF/imagen, motor extensible, golden), el alcance (Machete Modal, diagramas de mástil, diagramas de acordes, QUINT y las que vengan) y los **cuatro chequeos** pedidos (12 tónicas sin doble alteración; fuente por escala y por regla chord-scale; evitar y tensiones; golden set app vs motor).
- **Verificado ([V]):** todo el §2 y los números del corpus.
- **Propuesta mía ([S]):** todos los esquemas del §3.2 (campos y nombres), la convención de ids con `s`/`b`, las tres reglas de versionado del §5.2, el nombre de la carpeta de entrega, el `peso`, el tratamiento de la grafía preferida, y todas las «Mis propuestas» del §7. **El motor puede cambiarlas**; lo que debe conservar es lo que está en [JUAN].

---

## 9. Lo que el motor ya tiene

*(A completar por la sesión del motor: inventario de sus catálogos y módulos actuales, contra este contrato. Una tabla «archivo del contrato → qué existe hoy → qué falta» alcanza.)*

Lo único que sé de ese lado, por lectura del snapshot **[V]**: `scale-catalog.json` (50 escalas, 8 grupos), `chord-formulas.json` (26), `chord-shapes.json`, `intervals.json`, `progression-grammar.json` (170 tokens de grado), `top-progressions.json` (334 progresiones destiladas de 25.480 patrones de 1.410 standards); y que la fuente ejecutable es QUINT (`APPS/CIRCULOS/src/music/`). Desfasajes ya detectados: diagramas de mástil 46 vs 50 escalas; la tabla acorde → escala de Machete no está en el motor.

---

## Anexo — Dónde mirar si hay dudas

- **El inventario completo y los anexos de datos** (60 calidades, 20 familias, 24 escalas): `loquenececitanlasherramientas.md`.
- **El código que generó los ejemplos:** `public/herramientas/comun/teoria.js` (parser, grados, transposición) y `comun/escalas.js` (calidad → tonos, familias, reglas de función), en `JNGUITARRA_V2`. Son UMD: corren con `node` sin más.
