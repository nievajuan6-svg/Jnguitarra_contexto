# Importador del motor de teoría

Página local (HTML) con un servidor chico en Python. Sirve para **importar libros** (partituras con cifrados, textos de teoría, imágenes y tablas) al motor, **ver todo el catálogo**, **buscar** y **hacerle preguntas** con IA. Todo corre en tu computadora; solo la pestaña «Preguntar» sale a internet (a OpenRouter), y solo si la usás.

## Cómo se usa

1. Doble clic en **`iniciar.bat`** (abre el navegador solo en `http://127.0.0.1:8765/`). Para apagarlo, cerrá esa ventana negra.
2. Andá a **Partituras**, **Textos teóricos** o **Elementos sueltos**, tocá **Elegir carpeta** (o **Elegir un archivo**) y pasale lo que quieras: 1 libro o 300, con subcarpetas.
3. El sistema **clasifica cada archivo solo**, marca los duplicados y te muestra una tabla. Podés cambiar el tipo o el motor de cada archivo, destildar lo que no quieras, y tocar **Importar**.
4. El avance se ve en el panel de abajo (con pausa, reanudar y cancelar). Si se corta, al volver a importar **retoma en la página donde quedó**.
5. Lo dudoso aparece en **Revisar**, con la imagen recortada al lado y, cuando se puede, una **propuesta de corrección** ya escrita (por ejemplo `F#0` → `F#ø`): apretás Enter para aceptarla o la corregís. Si abrís `iniciar.bat` dos veces, la segunda ventana usa el puerto siguiente (8766…) en vez de pisar la primera.
6. Los JSON quedan en **`../../datos/importados/<carpeta>/<libro>/`**.

## Las pestañas

| Pestaña | Para qué |
|---|---|
| **De a un documento** | El camino corto para un PDF suelto: un botón, y el archivo entra clasificado solo. Ver abajo. |
| **Catálogo** | Todo lo que tiene el motor: 50 escalas y 26 acordes con su círculo de notas, intervalos, repertorio de jazz. |
| **Buscador** | Una caja para todo. Entiende texto, **progresiones** (`ii-V-I`, `Dm7 G7 Cmaj7`: busca en los temas importados, en cualquier tonalidad) y **notas** (`C E G Bb`, `do mi sol`: dice qué acorde o escala las contiene). |
| **Preguntar (IA)** | Preguntas en lenguaje natural. Responde **solo** con lo que encuentra en el motor y dice «No está en el motor» si no alcanza. |
| **Partituras** | Libros con cifrados → un JSON por tema (compases, acordes, repeticiones, casillas, `%`). |
| **Textos teóricos** | Libros de teoría → candidatos (fórmulas de escalas, progresiones, títulos) con libro y página. |
| **Elementos sueltos** | Imágenes y CSV → borradores con su ficha. |
| **Revisar** | La cola de todo lo dudoso. Nada entra a `data/` sin pasar por acá y sin fuente. |

### De a un documento

Para cuando tenés **un PDF (o una imagen, un texto, un CSV) suelto** y no querés aprender la pantalla de
importación: elegís el archivo, el sistema decide si es partitura o texto, qué motor lo lee mejor y en qué
modo va, lo importa solo y te abre la cola de revisión de ese libro. Las otras pestañas sirven para
importar **carpetas enteras** y para buscar; esta es para un documento puntual.

El flujo son tres pasos, en la misma pestaña:

1. **Elegir el archivo** (o escribir la ruta). No hay que elegir carpeta ni tipo de libro.
2. **Revisar lo dudoso**, de a un compás: la **fila entera del sistema arriba** — porque es lo que hay que
   mirar para decidir — y el **compás de cerca abajo**, para leer el símbolo sin esfuerzo. En el bloque
   **«Cita del libro»** está pegada la **imagen del renglón** del que salió lo dudoso, para no tener que
   abrir el PDF aparte a ver si lo que leyó la máquina está bien. `Enter` guarda, `Esc` salta; si escribís
   otra cosa se guarda como corrección. Cada decisión queda con fecha y se puede **deshacer**. La cola trae
   de a 60; el botón «Siguientes» carga el tramo siguiente.
3. **Fichas y hoja de acordes**: título, compositor, compás, tonalidad, estilo y BPM editables. La
   tonalidad y el compás salen **propuestos** (en amarillo, con la confianza y las alternativas) y recién
   pasan a la ficha cuando los aprobás; la **hoja de acordes** se arma con lo aprobado y se descarga como
   SVG.

Los proposals de tonalidad salen del análisis de los acordes del tema (mayor, menor y las flexibles de
folklore), no de una palabra clave. Sobre los 120 temas importados: 117 proposals, 62 con margen de
confianza de 0,15 o más, y 13 avisos de sonoridad modal. Los compases se proposeen aparte, leyendo el
tiempo del PDF, y con menos confianza si el número se armó con dos glifos sueltos.

Un libro ya importado también se abre desde acá («Seguir con un libro ya importado»), así que sirve para
volver a trabajar un PDF otro día.

**PDFs repetidos**: antes de importar, el sistema busca si ese archivo ya está en `datos/importados/` y lo dice.
La comparación es por **huella** (tamaño + los primeros megas), no por ruta, así que también encuentra las
copias: el PDF que bajaste dos veces, el que dejaste en el escritorio y el que está en una carpeta de
proyectos. Si ya estaba importado, se importa igual —retoma donde quedó— pero avisado: trabajar sobre el
mismo libro dos veces desde dos rutas es justo como se duplican los temas.

**Eliminar un libro**: en la lista de importados, el botón «Eliminar» está al lado de «Abrir». Pide
confirmación y borra **sólo lo que hizo el importador** (los temas, los acordes, los recortes, los PNG).
**El PDF original no se toca**: queda donde estaba, y el `_fuente.txt` del libro dice de dónde vino, así
que si te arrepentís se vuelve a importar.

**Libros de teoría importados antes del 01/10/2026**: sus candidatos no tienen imagen de la línea, porque
esa imagen no se guardaba. Con el botón **Reensamblar** de un libro de texto se recuperan (vuelve a leer
las líneas de cada página y recorta sólo lo que falta). Con motor «Texto del PDF» es rápido; con OCR hay
que esperar, porque hay que volver a leer las páginas.

## Cómo se escriben los acordes

El motor tiene **64 calidades** y cada una tiene **una sola forma oficial**. Cuando el importador lee un
cifrado, lo guarda siempre con esa forma, aunque el libro lo haya escrito de otra manera:

| Lo que escribió el libro | Cómo queda guardado | |
|---|---|---|
| `F#-7b5`, `F#m(b5)`, `F#m-7b5`, `F#m7-5`, `F#min7b5` | `F#m7b5` | tres nombres internos para el mismo acorde |
| `Bb^7`, `Bbmaj7`, `BbΔ7` | `Bbmaj7` | la `^` es la misma mayor que `maj` |
| `F7alt` | `F7alt` | ya estaba soportado |
| `C5` | `C5` | **quintal**:fundamental y quinta, familia `q` |
| `C+`, `Caug` | `Caug` | aumentado, distinto del quintal |

En la pantalla de revisión, cuando lo que escribió el libro no es la forma oficial, el botón de guardar
avisa **«✎ El sistema lo escribe así: …»** con un botón *usar* al lado. No es un error: son dos
notaciones del mismo acorde, y lo que importa es que quede guardado de una sola manera.

Al lado hay un botón **«ver lista»** que abre los acordes del motor para esa raíz, agrupados por familia.
Esa lista sale del propio motor (`acordes.listado_para`), **no de una lista armada en el navegador**, así
que el desplegable y lo que el validador acepta no pueden contradecirse. Son 62 botones y no 64 porque las
tres claves internas `h7`, `h` y `-7b5` son el mismo `m7b5` y en pantalla tiene que aparecer una vez.

**Regla general que se está mirando en los tests**: *el nombre canónico tiene que ser siempre parseable*.
Si el motor escribe un nombre que después él mismo no sabe releer, se rompe —y pasó, con `CdimMaj7` y
`Cm9b5`, que el motor producía pero no aceptaba. Ahora se parsean y hay un test que lo verifica para las
64 calidades en varias raíces.

## El repertorio de los 1.410 standards

Para las partituras manuscritas —donde el OCR no puede leer los cifrados escritos a mano— hay un
motor que lee **solo el título** y trae la armonía del repertorio. Ese repertorio son
**1.410 standards, 40.488 compases**, y está a salvo:

```
JNGUITARRA_V2/scripts/datos/temas-v1.json
```

El motor lo lee **en su lugar, sin copiarlo**. El mismo dataset está, en otras formas, en
`JNGUITARRA_V2/public/apps/machete-modal/index.html` (embebido) y en
El HTML de `JNGUITARRA_V2/public/apps/machete-modal/index.html` tiene el mismo repertorio embebido, y también
sirve por si el JSON falta. Para apuntar a otro archivo, `ruta_repertorio` en `ajustes.json`.

> **Ojo, esto estuvo roto mucho tiempo sin avisar.** El motor buscaba solo el CSV, que no existe:
> `disponible()` devolvía `false`, el motor aparecía tachado en el catálogo, y además
> `buscar_titulo()` abría el archivo sin mirar y reventaba con `FileNotFoundError` en medio de una
> importación. Ahora busca el JSON, avisa en vez de caerse, y hay un test que falla si algún día no
> lo encuentra.

Cada tema trae, además de los acordes:

| Dato | Para qué |
|---|---|
| `grados` (`d`) | la progresión en grados funcionales, compás por compás |
| `secciones` (`sc`) | la forma: dónde empieza y termina cada sección |
| `formas` (`f`) | la fórmula de cada acorde |

Eso es lo que hace comparable una partitura con el repertorio: comparar **grado contra grado**, no
«nota contra nota». La comparación todavía no está en pantalla — el motor, por ahora, usa el repertorio
solo para traer la armonía al importar. Ver `docs/cerrados/plan_importador.md`.

### Cómo se lee un título del Real Book

`normalizar_titulo` saca acentos, paréntesis y el «The» del final, y `buscar_titulo` acepta una
similitud de **0,88**. Así que «Girl From Ipanema, The» y «THE GIRL FROM IPANEMA» son el mismo tema, y
un título con errores de OCR («BUT BEAUTIPUL VAN HUE») todavía se encuentra.

## Qué está «al día» y qué no

Cada libro importado muestra su estado abajo en la lista, al lado del nombre. No hay un solo estado
sino **dos cosas distintas**, porque se revisan en pantallas distintas:

| El chip | Qué mira | A dónde lleva |
|---|---|---|
| `revisar ficha` / `revisar N fichas` + `sin compás ni tonalidad` | fichas incompletas | las fichas de ese libro |
| `N acordes por revisar` | acordes y candidatos que quedaron sin decidir | la cola de revisión |
| `al día` | ninguna de las dos | — |

Una ficha está **para revisar** cuando le falta alguno de los tres campos sin los cuales la hoja de
acordes no se puede armar:

| Campo | Por qué es obligatorio |
|---|---|
| `titulo` | sin nombre, el tema no se puede guardar ni buscar |
| `compas` | define dónde cae cada acorde. No siempre se deduce solo de los acordes |
| `tonalidad` | sin ella no hay escala con la que comparar los acordes |

`compositor`, `estilo` y `bpm` **no** cuentan: que el libro no los traiga no es un error, es que no
están. Y lo que el sistema propone queda en amarillo hasta que alguien lo aprueba, así que una ficha
con propuesta sin aprobar no está «al día» aunque tenga los campos llenos.

En la pantalla de fichas los temas dudosos van **arriba**, con un borde amarillo y el campo que falta
marcado, para no tener que leerlos todos para saber cuál está sin completar. En cuanto se completa el
campo (a mano o con «Aprobar»), la marca se apaga sola: no hay que recargar.

> El estado se calcula en `salida.estado_de_ficha` y lo usan tanto la lista como la pantalla de
> fichas, para que no puedan contradecirse. Va en el índice del libro (`revisar`, `faltan`), así que
> la lista no abre los archivos de tema uno por uno. Los libros importados con versiones anteriores,
> que no tenían el veredicto en el índice, se calculan leyendo los temas una vez.

## Ajustes: guardar y borrar

`ajustes.guardar` **fusiona**: escribe encima de lo que ya está, sin pisar las otras claves. Por eso
`guardar` nunca puede quitar una clave — para eso está `ajustes.borrar("clave")`, que sí la saca del
archivo. Las dos escriben en un archivo temporal y lo renombran encima, con un candado, porque se
llaman desde varios hilos a la vez.

## Rutas escritas o pegadas a mano

La ruta que se escribe o se pega a mano pasa por `cola._limpiar_ruta` antes de mirar si el archivo está.
Le saca lo que se cuela al copiar y que no se ve, y que en Windows hace que `is_file()` diga que no
existe aunque el archivo esté ahí:

| Qué se cuela | Qué es | Qué hace |
|---|---|---|
| `"C:\libros\a.pdf"` | las comillas que mete «Copy as path» de Explorador | las saca |
| `C:\libros\a.pdf` (nbsp) | espacio duro, típico de lo que se pega de una web | lo vuelve espacio normal |
| `Cri\u200bsto` | espacio de ancho cero: no ocupa lugar y no se selecciona | **lo borra** (si lo cambiara por un espacio, partiría el nombre en dos) |
| `C:/libros/a.pdf` | barra `/`, que en teclado español no existe | la pasa a `\` |
| `C:\libros\a.pdf` | barra duplicada | la deja una sola |
| `%USERPROFILE%\libros`, `~\libros` | variables y atajo de carpeta | los desarrolla |
| `c:\LIBROS\A.PDF` | minúsculas y mayúsculas | busca sin distinguirlas |

Y si aun así no lo encuentra, `cola._error_de_ruta` arma el error diciendo **qué ruta llegó, cuál quedó
limpia, si la carpeta existe, qué hay adentro y qué se probó**, en vez del viejo «No existe el archivo:
<lo que escribió>», que no dejaba salida. En pantalla sale en un cartel que espera a que lo cierres,
no en un aviso que desaparece a los 6 segundos.

Dos cosas más que se corrigieron de paso:

* **Rutas largas**: por arriba de 260 caracteres las APIs de Windows cortan y el archivo aparece como
  inexistente. Se reintenta con el prefijo `\\?\`, que desactiva el límite.
* **`ajustes.json` se escribe atómico y con candado**: lo escribe el hilo de cada importación y el de
  cada petición del servidor. Con `write_text` a pelo, dos escrituras se pisaban y un `leer()` podía
  encontrar el archivo a medio escribir —que devolvía `{}` y perdía los ajustes—.

## Motores de lectura y cuándo usar cada uno

Medido el 30/09/2026 en esta computadora (notebook sin placa de video), con `benchmark/medir.py`:

| Motor | Sirve para | Velocidad | Precisión medida |
|---|---|---|---|
| **Texto del PDF** | PDFs digitales (exportados de un editor de partituras) | 0,1 s por página | **100 %** de compases y acordes (El chañar, 15 compases) |
| **OCR rápido (RapidOCR)** | Escaneos limpios de partituras tipografiadas | ~1-3 s por página | **100 %** (Folcloreishon p. 41, 23 compases); libro completo de 225 págs. en 4,6 min |
| **Repertorio por título** | Real Book manuscrito (jazz) | ~1-2 s por página | Reconoce el tema por el título y trae su armonía del repertorio: **61 %** de 41 páginas muestreadas del Real Book |
| **Automático** ★ | Escaneos de partituras en general | 1-4 s por página | Prueba el OCR y, si no lee los acordes con seguridad, recurre al repertorio por título. En el Real Book pasa de **0 a 24 compases y 34 acordes** en «Come Sunday», y en Folcloreishon mantiene el 100 % |
| **Modelo de visión (Ollama)** | Respaldo para páginas difíciles | muy lento (segundos por *compás*) | sin medir en profundidad; el motor está probado con un modelo simulado |

★ Es el que se propone por defecto para los escaneos de partituras. La pestaña Partituras tiene el botón **Comparar motores**: corre las mismas páginas con varios motores y muestra tiempo, compases y porcentaje de acordes reconocidos.

### Límites conocidos (importante)

- **Los cifrados escritos a mano no se pueden leer con OCR** (Real Book manuscrito): el OCR confunde `F7` con `FA` y `C-7` con `C4`. Por eso el motor Automático usa el **repertorio** cuando reconoce el título. Eso tiene tres consecuencias: (1) solo funciona con temas que estén en el repertorio (~6 de cada 10 páginas del Real Book en la muestra); (2) los acordes son los del repertorio y **pueden diferir de la partitura impresa** (cada tema trae el aviso y la marca `origen_datos: repertorio`); (3) las páginas que no se reconocen quedan con los acordes que el OCR alcanzó a leer, marcados para revisar, o sin acordes.
- Los temas de **más de una página** del Real Book (título «… - P.2») se tratan como continuación: la armonía completa ya vino de la primera página.
- Los cifrados dentro de **diagramas de acorde** (como en El chañar) no los lee el OCR; para eso está el motor «Texto del PDF».
- El tipo de algunos libros mezclados (teoría con muchos ejemplos musicales) puede quedar **dudoso**: el sistema lo avisa y lo podés cambiar con el selector de cada fila.
- Libros a dos columnas: el texto de los candidatos puede salir mezclado entre columnas.
- El repertorio se lee de `../../../../JNGUITARRA_V2/scripts/datos/temas-v1.json`; se puede cambiar con `ruta_repertorio` en `ajustes.json`. Si no está, el motor Automático funciona igual pero solo con OCR.

## Dónde queda cada cosa

```
datos/importados/<carpeta>/<libro>/
    libro.json          resumen e índice de temas (o textos.json si es un libro de teoría)
    temas/<tema>.json   un tema por archivo: compases, acordes, repeticiones, casillas
    _paginas.jsonl      resultado de cada página (permite reanudar; no se borra)
    _revisiones.json    decisiones tomadas en Revisar (se reaplican solas)
    _revisar/           recortes de imagen de los acordes dudosos
    _texto_privado/     copia de trabajo del texto de libros de teoría (no se versiona ni va a la IA)
datos/importados/<carpeta>/_elementos/   imágenes y tablas importadas como borrador
```

Los PDFs originales **no se tocan ni se copian**: se leen desde donde estén.

## IA (OpenRouter)

En la pestaña **Preguntar (IA)**: «Cargar modelos de OpenRouter» (los gratuitos aparecen primero), pegá tu clave y listo. La clave se guarda solo en `herramientas/importador-ocr/.env.local` (no se sube a ningún repo ni llega al navegador). Conviene ponerle un tope de gasto a la cuenta de OpenRouter. Por defecto la IA **no** recibe el texto de los libros importados (son copias de trabajo de libros de terceros); se puede habilitar en esa misma pestaña. El botón «Probar con 12 preguntas conocidas» mide cuántas responde bien y si alguna inventa.

## Para quien mantenga esto

- Tests: `..\..\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py"` (desde esta carpeta).
- Medir precisión: `..\..\.venv\Scripts\python.exe benchmark\medir.py` (casos y respuestas en `benchmark/casos.json`).
- **Agregar un motor de lectura:** soltar un archivo en `motores/` con `META`, `procesar_pagina(ctx, ruta_pdf, n)` y (opcional) `disponible()`. El servidor lo detecta solo; `motores/__init__.py` explica el contrato.
- Estructura: `nucleo/` (lógica compartida: acordes, visión, ensamblado de compases, clasificación, cola, salida, búsqueda, IA, detección de tonalidad), `motores/`, `web/` (HTML, CSS y JS sin dependencias externas), `servidor.py`.
- Diseño y pasos de construcción: `../../docs/cerrados/plan_importador.md`.
- El validador de acordes usa una tabla **provisoria** de 60 calidades (`nucleo/acordes.py`) hasta cerrar la decisión D1 de `../../docs/contrato/GUIA_MOTOR.md`.

## Si algo falla

| Síntoma | Qué hacer |
|---|---|
| El `.bat` dice que no encuentra el entorno | Falta `..\..\.venv`: crearlo con `python -m venv ..\..\.venv` e instalar `requirements.txt`. |
| «No se pudo hablar con el servidor local» | Se cerró la ventana negra: volver a abrir `iniciar.bat`. |
| El motor «Modelo de visión» no aparece | Ollama no está abierto o no hay un modelo de visión descargado. |
| Un libro se cortó a la mitad | Volver a importarlo: retoma donde quedó. |
| Un tema salió mal | Abrirlo con **Ver**, corregir en **Revisar**, o borrar su carpeta en `datos/importados/` para reimportarlo. |
| «No encontré el archivo» | El mensaje dice qué ruta llegó, si la carpeta existe y qué se probó. Casi siempre es la ruta: comillas de «Copy as path», un espacio invisible pegado, o una barra `/` del teclado español. Se corrige sola; si no, copiá la ruta desde el Explorador y pegala en el campo. |
| «Elegir un archivo» no hace nada | Suele ser un archivo con caracteres raro en el nombre (`→`, `≅`, `°`): el explorador nativo no lograba devolver la ruta y el error se perdía. Ahora avisa el motivo. También podés escribir la ruta a mano. |
