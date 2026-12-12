> **⚫ CERRADO el 01/10/2026 — no usar para trabajar.** Importador construido y verificado el 30/09/2026 (Pasos 0-12). Se conserva como registro de mediciones y decisiones; sus pendientes pasaron a plan_proximospasos.md.
> El único documento vivo para lo que sigue es `../../plan_proximospasos.md`.

# Plan de construcción: el importador (HTML + servidor local)

> **Estado: 🟢 construido y verificado el 30/09/2026 (Pasos 0 a 12).** Ver «Estado de construcción» al final:
> qué se midió, qué decisiones se tomaron sin consultar y qué límites quedan. El código está en `extractor/`
> (guía de uso: `extractor/LEEME.md`).
> Reemplaza en la práctica al diseño pesado de `plan_extractor.md` (FastAPI, YOLO, PaddleOCR, music21), que queda
> como referencia del formato de salida. El viejo script de Ollama + `llava` se archivó en
> `extractor/_archivo/pipeline_ollama_viejo/`.

## 1. Qué se construye

Una página HTML servida por un servidor local chico (Python, solo librería estándar), que:

1. recibe una **carpeta o un libro** (sin importar si hay 1 o 300 PDFs);
2. **clasifica** cada PDF, y cada página, sin intervención;
3. lo procesa con el **motor de lectura** que corresponda (o el que elijas) en segundo plano;
4. valida cada acorde contra el motor de teoría y manda lo dudoso a una cola de **Revisar**;
5. deja JSON ordenado en `importados/`.

Pestañas: **Catálogo · Buscador · Preguntar (IA) · Importar partituras · Importar textos · Elementos sueltos · Revisar**.

Agregado el 30/09/2026 (pedido de Juan):
- **Buscador**: encontrar cualquier cosa del motor y de lo importado desde una sola caja (ver Paso 11, fase final).
- **Preguntar (IA)**: hacerle preguntas al motor en lenguaje natural, con OpenRouter, respondiendo solo con lo que hay en el motor y citando de dónde sale (ver Paso 12, fase final).

## 2. Lo que se midió antes de diseñar (30/09/2026)

| Carpeta | Hallazgo | Consecuencia |
|---|---|---|
| `FOLKLORE/Alfonso y Zavala` (~70 PDFs) | Digitales (exportados de un editor de partituras). Texto real con posición, pentagramas y barlines como vectores. El PDF "completo" de cada tema trae los acordes; los de "1°/2°/3° Guitarra" son solo la melodía. | Se leen sin OCR: rápido y exacto. Los archivos de parte sin cifrado se clasifican como "sin acordes". |
| `FOLKLORE/Folcloreishon.pdf` (225 págs) | Escaneo limpio, sin texto. Cifrados claros (`A-7`, `E7`), `%`, casillas `1.2.`/`3.`, repeticiones. | OCR clásico sobre la franja de cifrados. |
| `FOLKLORE/CajitaMusica.pdf`, `La_Guitarra…`, `Tajan` | Libros de prosa. En Cajita el texto interno está roto. | Importador de textos teóricos (con OCR para Cajita). |
| `JAZZ` (42 PDFs, 404 MB) | Casi todo **escaneo sin texto**: Real Book (512 págs, dos copias), vol. 2 y 3, Monk, Bill Evans, Pat Metheny, 557 Standards, Berklee, Goodrick. Pocos digitales (`Blue in green guitar`, `Pat en C`, Ted Greene). Varios con texto roto. | Para jazz el OCR es el camino principal, no el opcional. Hace falta detección de duplicados. |

Ollama con `qwen2.5-vl` se probó y es demasiado lento en esta máquina: queda solo como motor opcional.

## 3. Reglas de diseño

- **Los PDFs fuente no se tocan ni se copian al repo.** Se leen desde donde estén. Solo se guardan los datos extraídos.
- **Un motor de lectura = un archivo** en `extractor/motores/`. El servidor los descubre solo. Sumar uno no toca el HTML.
- **Todos los motores devuelven el mismo formato** de página (ver §5), para poder compararlos.
- **Nada entra a `data/` sin pasar por Revisar** (regla de fuentes de `plan_motor.md` §2).
- **Sin inventar:** lo que no se lee con confianza queda `revision` o `null`.
- **Cola reanudable:** si se corta la luz o se cierra la ventana, retoma en la página donde quedó; volver a correr lo ya hecho no duplica nada.
- **Los textos importados son datos de trabajo, no el libro:** solo acordes, estructura y citas cortas, nunca el texto completo de un libro (derechos de autor, como ya dice `import_notebooklm.md`).

## 4. Estructura de archivos

```
extractor/
  servidor.py            arranque: sirve el HTML y la API local
  iniciar.bat            doble clic: activa .venv, arranca y abre el navegador
  requirements.txt
  web/index.html         las 5 pestañas (HTML + JS, sin build)
  nucleo/
    clasificar.py        tipo de PDF y de página, duplicados por huella
    acordes.py           parser/validador de cifrado contra el motor
    cola.py              trabajos en segundo plano, progreso, reanudar
    salida.py            escritura de importados/
    buscador.py          índice y búsqueda sobre el motor y lo importado
    ia.py                intermediario con OpenRouter (respuestas con fuentes)
  motores/
    texto_pdf.py         partitura digital (texto + vectores)
    rapidocr.py          escaneos
    ollama_vision.py     opcional, lento
    (más motores después)
  benchmark/             páginas de prueba con respuesta verificada a mano
  _archivo/              restos viejos
importados/              salida (ver §6)
```

## 5. Contrato de un motor

```python
META = {"id": "texto_pdf", "nombre": "Texto del PDF", "sirve_para": ["partitura_digital"], "velocidad": "rapido"}

def procesar_pagina(pdf_path, numero_pagina, contexto) -> dict:
    # devuelve:
    {"pagina": 12, "motor": "texto_pdf", "segundos": 0.04,
     "temas": [{"titulo": "...", "compas": "6/8", "tonalidad": "E",
                "compases": [{"n": 1, "sistema": 1,
                              "acordes": [{"texto": "B7", "confianza": 1.0}],
                              "casilla": None, "repeticion_inicio": False,
                              "repeticion_fin": False, "repite_anterior": False,
                              "marcas": []}]}],
     "avisos": []}
```

Es una versión recortada del formato "temas v2" de `docs/contrato/GUIA_MOTOR.md` §3.2. Cuando ese contrato se cierre (decisiones D1, D7), se amplía sin romper este.

## 6. Salida

```
importados/
  <carpeta>/
    _resumen.json          libros, tipo, motor, duplicados, errores, fecha
    <libro>/
      libro.json           metadatos + índice de temas
      temas/<tema>.json
      _revisar/            recortes de imagen de lo dudoso
```

## 7. Pasos de construcción

Cada paso termina con una **verificación concreta** y una **pausa para que Juan la vea** antes de seguir.

### Paso 0 — Preparación del entorno
- Comprobar que `rapidocr`, `onnxruntime`, `opencv-python-headless` y `numpy` se instalan en el `.venv` (Python 3.14). Si no, crear un entorno aparte con Python 3.12 y actualizar `iniciar.bat`.
- Crear `requirements.txt` y las carpetas de §4 (las de `importados/` ya existen).
- **Verificación:** un script imprime la versión de cada paquete y abre un PDF de cada tipo.

### Paso 1 — Servidor, HTML esqueleto y clasificador
- `servidor.py` (librería estándar) con: servir el HTML, `elegir carpeta` (diálogo de Windows; si falla, campo para pegar la ruta), `analizar carpeta`.
- `clasificar.py`: por PDF y por página → `partitura_digital`, `partitura_escaneada`, `texto_teorico`, `texto_ilegible`, `sin_acordes`; huella para duplicados.
- HTML con la tabla de archivos, tipo, páginas y motor sugerido. Las otras pestañas quedan vacías.
- **Verificación:** analizar `FOLKLORE` y `JAZZ`; la tabla coincide con lo medido en §2 (Folcloreishon = escaneo, Alfonso y Zavala = digital, Cajita = texto ilegible, las dos copias del Real Book = duplicado).

### Paso 2 — Validador de acordes
- `acordes.py`: separa raíz, calidad y bajo de un cifrado y lo valida contra las calidades del motor.
- Usa una tabla provisoria de las 60 calidades del Anexo A de `loquenececitanlasherramientas.md`, marcada **provisoria** hasta cerrar D1.
- **Verificación:** los acordes del corpus de jazz (`top-progressions.json`) y de los PDFs digitales se reconocen al 100 %; `Cxyz` queda en `revision`.

### Paso 3 — Motor de partitura digital (`texto_pdf`)
- Acordes desde el texto del PDF; pentagramas desde grupos de 5 líneas horizontales; **barlines = verticales que van del borde superior al inferior de un pentagrama** (comprobado en `El chañar.pdf`); números de compás, casillas `1.`/`2.`, `D.C.`/`D.S.`.
- Asigna cada acorde a su compás por posición horizontal.
- **Verificación:** `El chañar.pdf` contra respuesta armada a mano; 5 temas más de Alfonso y Zavala, revisados a ojo.

### Paso 4 — Cola de trabajos y salida
- `cola.py` + `salida.py`: procesar una carpeta en segundo plano, barra de progreso, pausar/reanudar, escribir `importados/` según §6.
- **Verificación:** procesar `Alfonso y Zavala - Album 1` completo; cortar el proceso a la mitad y retomar sin duplicar; el resumen cuenta los archivos "sin acordes".

### Paso 5 — Motor de escaneos y comparación de motores
- `rapidocr.py`: detectar la franja de cifrados de cada sistema, leer, agrupar por compás (las barras se detectan con OpenCV).
- Botón **Comparar motores** en el HTML: corre las mismas páginas con varios motores y muestra segundos, compases detectados y **% de acordes reconocidos por el validador**.
- `benchmark/`: 6 a 8 páginas con la respuesta verificada a mano (una de Folcloreishon, dos del Real Book, una de Berklee para el texto).
- **Verificación:** la comparación corre sobre el benchmark y se mide la precisión real. **Decisión con datos:** si el Real Book manuscrito no se lee bien, se ajusta o se prueba otro motor antes de seguir.

### Paso 6 — Pestaña Revisar
- Cola única con el recorte de imagen al lado del acorde dudoso; corregir, aceptar o descartar con un clic.
- **Verificación:** corregir 5 acordes y ver el JSON actualizado.

### Paso 7 — Importador de textos teóricos
- Libros de teoría a texto con página, detectando fórmulas y tablas simples. Salida con `libro`, `pagina`, cita corta y `nivel_de_certeza`, como en `import_notebooklm.md` §2.
- **Verificación:** `La_Guitarra_en_el_Folclore.pdf` (texto) y un capítulo de Berklee (escaneo).

### Paso 8 — Importador de elementos sueltos
- Imágenes de tablas o gráficos, y CSV: se guardan como borrador con la imagen original al lado, en la cola de Revisar.
- **Verificación:** importar `notas_guitarra.webp` y una tabla en imagen.

### Paso 9 — Pestaña Catálogo
- Lista visual de todo el motor: escalas por grupo, acordes, intervalos, progresiones, fuentes, estado de verificación. Lee los `data/*.json` (es la fase "M-Dashboard" de `plan_motor.md`).
- **Verificación:** los conteos coinciden con los JSON (50 escalas, 26 acordes).

### Paso 10 — Cierre del importador
- `iniciar.bat` probado desde cero, retirar el pipeline viejo a `_archivo/`, actualizar `CLAUDE.md` y `bitacora.md`.

## Fase final (después de cerrar el importador, Pasos 0 a 10)

Decisión de Juan (30/09/2026): el Buscador y la IA se construyen **al final de todo**, cuando el importador ya funcione y haya datos importados sobre los que buscar y preguntar.

### Paso 11 — Buscador
- `nucleo/buscador.py`: al arrancar, el servidor arma un índice en memoria de tres fuentes: (a) `data/*.json` (escalas, acordes, intervalos, progresiones), (b) los `.md` del motor, cortados por sección, (c) `importados/` (temas, textos teóricos).
- Búsqueda sin tildes ni mayúsculas, con filtros por tipo (escala, acorde, documento, tema, libro) y resultados que enlazan a su origen.
- Búsquedas específicas de música, que un buscador de texto no hace: **por progresión** («¿en qué temas importados aparece ii-V-I?», comparando por grado y no por nota) y **por acorde o escala** («qué escalas contienen estas notas»).
- Gratis, sin internet y sin librerías pesadas.
- **Verificación:** buscar «dórico», «m7b5», «Bb7» y «ii-V-I»; los resultados coinciden con los JSON y con los temas importados hasta ese momento.

### Paso 12 — Preguntar (IA con OpenRouter)
- `nucleo/ia.py`: el servidor hace de intermediario. **La clave de OpenRouter vive solo en el servidor** (variable de entorno o un archivo local fuera de cualquier repo); nunca llega al navegador.
- **Cómo responde (RAG):** la pregunta pasa primero por el Buscador del Paso 10; se mandan al modelo solo los fragmentos encontrados, con la consigna de responder **únicamente** con ese material, citar archivo y sección, y decir «no está en el motor» cuando no esté. Es la regla de fuentes de `plan_motor.md` §2 aplicada a la IA.
- **Modelo elegible desde el HTML**, igual que los motores de lectura: lista de modelos de OpenRouter (con los gratuitos marcados) y costo estimado por pregunta.
- La respuesta muestra las **fuentes usadas** con enlace, y un aviso cuando se respondió con poco material.
- **Verificación:** 10 preguntas con respuesta conocida (casos del golden set de `motor-teoria-musical.md` §14, por ejemplo «¿cuál es el VII grado de Fa# mayor?» → Mi# disminuido). Se mide cuántas responde bien y si alguna inventa algo que no está en las fuentes.


## 8. Riesgos

| Riesgo | Mitigación |
|---|---|
| Paquetes de OCR sin versión para Python 3.14 | Paso 0 lo comprueba; plan B: entorno con Python 3.12 |
| El Real Book manuscrito se lee mal con OCR común | Se mide en el Paso 5 antes de procesar libros enteros; Revisar y Ollama como respaldo |
| Velocidad en una notebook sin placa potente | Cola en segundo plano; digitales primero, escaneos de noche; se mide en el Paso 5 |
| Libros duplicados o con errores de formato | Huella por archivo; errores por página sin frenar el libro |
| Detección de compases falla en páginas complejas | El Paso 5 marca esas páginas como `revision` en vez de adivinar |
| La IA inventa teoría que no está en el motor | Solo responde con los fragmentos recuperados, cita fuentes y admite «no está»; se mide en el Paso 12 |
| Se envían fragmentos a un servicio externo | Por defecto solo viajan fragmentos de los documentos propios del motor; los textos importados de libros de terceros quedan **excluidos** salvo que Juan los active |
| La clave de OpenRouter se filtra | Solo en el servidor, fuera de los repos, nunca en el HTML; conviene ponerle un tope de gasto en la cuenta |
| Los modelos gratuitos cambian o tienen límites | El modelo se elige en pantalla; los nombres y los límites vigentes se verifican en OpenRouter al construir el Paso 12 |

## 9. Pendientes para Juan

1. ¿Las respuestas del benchmark las armo yo mirando las páginas, o preferís armarlas vos?
2. ¿Orden de los pasos 7 y 8 (textos y elementos sueltos) después de 5 y 6, o antes?
3. Decisiones D1 (notación del cifrado) y D7 (tiempo del acorde) de `GUIA_MOTOR.md` §7: no bloquean el Paso 1, pero sí el formato final.

---

## Estado de construcción (30/09/2026)

Juan pidió construir todo lo posible sin supervisión y sin preguntas. Se construyó el plan completo; los pasos
quedaron así (la verificación de cada uno está en `extractor/tests/` y `extractor/benchmark/`).

| Paso | Estado | Verificación |
|---|---|---|
| 0 Entorno | ✅ | Todo instala en Python 3.14 (PyMuPDF, OpenCV, onnxruntime, RapidOCR); no hizo falta el plan B con Python 3.12 |
| 1 Servidor, HTML y clasificador | ✅ | Analiza FOLKLORE (73 archivos) y JAZZ (54) en unos segundos; detecta el duplicado del Real Book |
| 2 Validador de acordes | ✅ | Tabla provisoria de 60 calidades + reparaciones de OCR; 12 tests |
| 3 Motor «Texto del PDF» | ✅ | El chañar p. 1: **15/15 compases y 14/14 acordes** |
| 4 Cola y salida | ✅ | Pausa, reanudar, cancelar; retoma por página; escritura atómica con reintentos (Windows) |
| 5 Motor OCR y comparación de motores | ✅ | Folcloreishon p. 41: **23/23 compases y 23/23 acordes**, ~3 s por página |
| 5b Corpus iReal y modo Automático | ✅ | «Come Sunday» (Real Book manuscrito): **de 0 a 24 compases y 34 acordes** reconocidos por título. En una muestra de 41 páginas del Real Book, **61 %** se reconoce en el corpus; 26 páginas seguidas se procesan en 55 s |
| 6 Revisar | ✅ | Corregir, aceptar, descartar y deshacer; las decisiones se reaplican (`tests/test_revision.py`) |
| 7 Textos teóricos | ✅ | Extrae fórmulas de escalas, progresiones y títulos como candidatos con página y cita corta |
| 8 Elementos sueltos | ✅ | Copia imágenes y CSV como borrador con ficha |
| 9 Catálogo | ✅ | 50 escalas, 26 acordes, intervalos y corpus; los conteos coinciden con `data/` |
| 10 Cierre | ✅ | `iniciar.bat`, `requirements.txt`, pipeline viejo archivado, `.gitignore` |
| 11 Buscador | ✅ | Texto, por progresión (en cualquier tonalidad) y por notas |
| 12 Preguntar (IA) | ✅ construido · ⚠ sin probar con clave real | La lista de modelos de OpenRouter se consulta en vivo; falta la clave de Juan para correr el golden de 12 preguntas |

Totales: 61 tests automáticos (`python -m unittest discover -s tests`), interfaz verificada en un navegador
headless sin errores de consola, y una importación completa del libro Folcloreishon (225 páginas) como prueba de resistencia.

### Lo que se encontró midiendo (y cambió el diseño)

- **El OCR común lee muy bien las partituras tipografiadas** (Finale y similares) y **no lee el Real Book manuscrito**:
  en «Come Sunday» (Real Book, p. 101) confunde los cifrados a mano (`F7`→`FA`) y la detección de pentagramas dibujados
  a mano es irregular. Es el límite de cualquier OCR gratuito. **Lo que sí lee bien es el título** (99 % de confianza en
  esa página), así que se agregó el motor «Corpus iReal por título» y el modo «Automático»: con el título se trae la armonía
  del corpus de 1.410 standards que ya está en el repo. La armonía de «Come Sunday» del corpus coincide con la escrita a mano.
- **Las confusiones del OCR son sistemáticas y reparables:** `B`→`8`, `D`→`0`, `-`→`_`, `△` (maj7) y `7b9`→`769`. Con
  esas reparaciones la gran mayoría de los acordes de Folcloreishon quedan correctos sin intervención; los que se
  reparan con confianza alta quedan marcados `corregido` pero no van a Revisar.
- **Las barras de compás no alcanzan solas:** las plicas de las notas parecen barras. Se resolvió pidiendo que la
  barra termine exactamente en los bordes del pentagrama y que no esté pegada a una cabeza de nota; y con los rótulos
  de compás impresos se detecta cuando falta una barra y se infiere (marcada como `barra_inferida`).
- **Los libros mezclados no se pueden clasificar con certeza solo con pentagramas** (Berklee tiene tantos como el Real
  Book): el sistema avisa «tipo dudoso» y la tabla deja cambiarlo con un clic.
- **Importar una carpeta entera de una vez funciona:** FOLKLORE completa (73 archivos, tres tipos mezclados) se importó
  por la API en 9 minutos: 18 partituras digitales sin ningún acorde dudoso, 103 temas de Folcloreishon (2.656 acordes,
  90 por revisar), Cajita de Música Argentina leída por OCR (98 págs., 69 candidatos de progresiones reales de canciones)
  y la imagen suelta copiada como borrador. Los 51 PDFs de «solo melodía» se omiten solos.
- **Problemas de Windows que solo aparecieron al usarlo de verdad:** (1) `SO_REUSEADDR` dejaba que una segunda copia del
  servidor se enganchara al mismo puerto y se repartieran las conexiones (en las pruebas se acumularon 7 procesos);
  ahora el segundo falla y usa otro puerto. (2) Con el OCR usando toda la CPU, la cola de conexiones de 5 se desbordaba
  al abrir la página: se agrandó y el OCR deja un núcleo libre. (3) Un JSON abierto por otro proceso rompía el guardado:
  escritura atómica con reintentos.
- **Bug destapado por el libro completo:** coordenadas `float32` de numpy no se podían guardar como JSON, y un JSON
  abierto por otro proceso rompía el guardado en Windows. Ambos corregidos.

### Decisiones tomadas sin consultar (revisables)

1. Una sola cola de importación a la vez (el OCR ya usa toda la CPU).
2. Los PDFs originales nunca se copian; `importados/` guarda solo lo extraído.
3. El texto completo de libros de teoría queda en `_texto_privado/` (copia local, fuera de git y fuera de la IA por
   defecto); los candidatos llevan solo una cita corta de hasta 200 caracteres.
4. Notación del cifrado en la salida: se guarda **lo que se leyó** (`original`) y su forma iReal normalizada (`ireal`)
   más la americana (`americano`). Es la respuesta provisoria a D1; no bloquea nada.
5. Cada acorde lleva `posicion` dentro del compás (0 a 1) en vez de un tiempo entero, porque la fuente no dice el tiempo
   (respuesta provisoria a D7).
6. Las escalas del grupo «Exóticas y bebop» se muestran en el Catálogo como «pendiente de fuente».
7. El motor por defecto para escaneos de partituras es «Automático» (OCR, y corpus por título si el OCR no alcanza).
8. La IA no consulta al modelo si el buscador no encuentra material relevante: responde «No está en el motor».
9. Los acordes con confianza de OCR ≥ 60 % (tal cual o con una corrección sistemática como 8→B o 0→D) no van a Revisar; un tema con menos del 60 % de compases con acorde se marca «pocos acordes» aunque lo leído esté bien.

### Pendiente

- **Real Book manuscrito:** queda resuelto para los temas que están en el corpus (~61 % en la muestra). Para el resto
  (~4 de cada 10 páginas) quedan: (a) un modelo de visión más potente vía OpenRouter solo para esas páginas (hay que
  decidir si se aceptan las implicancias de privacidad de mandar imágenes de libros a un tercero), (b) transcribirlas a mano
  desde la pestaña Revisar, o (c) ampliar el corpus. Además, los acordes del corpus son los de la versión de iReal Pro, no
  necesariamente los de la hoja impresa.
- **Probar la pestaña Preguntar con una clave real** y correr las 12 preguntas conocidas (`benchmark/preguntas.json`).
- **Decisiones D1 a D14** de `docs/contrato/GUIA_MOTOR.md`: siguen abiertas; el importador no las necesita para funcionar.
- **Tiempo del acorde** (D7) y **compás/tonalidad** de cada tema: hoy no se leen de la imagen (el compás se toma del
  texto cuando está).
- **Tablas de texto** en libros de teoría: solo se detectan fórmulas y progresiones de una línea.
