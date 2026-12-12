> **⚫ CERRADO el 01/10/2026 — no usar para trabajar.** Diseño pesado (FastAPI, YOLO, PaddleOCR, music21) que no se construyó; lo reemplazó el importador. Se conserva por el formato de salida.
> El único documento vivo para lo que sigue es `../../plan_proximospasos.md`.

# PLAN TÉCNICO DE IMPLEMENTACIÓN: EXTRACTOR LOCAL DE ARMONÍA Y ESTRUCTURA DE PARTITURAS

Extractor local automatizado de alto rendimiento para procesar colecciones completas de partituras manuscritas (Real Books / Lead Sheets en PDF). Identifica metadatos, delimitación de compases, cifrados armónicos, barras de repetición, casillas de primera y segunda vez, tonalidades y grados analíticos, generando un archivo JSON estructurado por cada libro procesado sin intervenir en la notación melódica.

---

## 1. Arquitectura General del Sistema

El sistema opera completamente *offline* en la máquina del usuario mediante un pipeline modular de cuatro capas:

```
[ Capa 1: Presentación Local ]
  └── Interfaz Web nativa (HTML5 / Tailwind CSS / Vanilla JS)
        │ WebSocket / SSE (Server-Sent Events)
        ▼
[ Capa 2: Orquestador y Servidor ]
  └── Servidor local FastAPI (Python 3.10+)
  └── Worker pool con multiprocessing para paralelización de páginas
        │
        ▼
[ Capa 3: Pipeline de Visión y Procesamiento ]
  ├── PyMuPDF (Ingestión ultrarrápida a memoria, 200 DPI)
  ├── OpenCV (Perfiles de proyección morfológica: pentagramas y compases)
  ├── YOLOv8 / YOLOv11 Nano (Detección de casillas, repeticiones y cajas de acordes)
  ├── PaddleOCR / TrOCR (Transcripción de texto de acordes y metadatos)
  └── Music21 (Normalización armónica, detección modal/tonal y grados funcionales)
        │
        ▼
[ Capa 4: Persistencia y Exportación ]
  └── Serialización JSON jerárquica guardada directamente en la carpeta de origen
```

---

## 2. Árbol del Proyecto

```text
extractor_partituras/
├── main.py                     # Punto de entrada (lanza FastAPI y abre navegador)
├── requirements.txt            # Dependencias Python
├── plan_extractor.md           # Hoja de ruta para el agente (Claude Code)
├── config.py                   # Parámetros (DPI, umbrales de detección, hilos)
├── web/
│   ├── index.html              # Interfaz de usuario minimalista
│   └── app.js                  # Lógica de conexión SSE y control de progreso
├── core/
│   ├── __init__.py
│   ├── pdf_loader.py           # Ingestión con PyMuPDF (PDF -> RAM Pixmaps)
│   ├── geometry.py             # OpenCV: eliminación de pentagramas y corte de compases
│   ├── visual_detector.py      # Inferencia YOLO (repeticiones, casillas, cajas)
│   ├── ocr_engine.py           # Transcripción y sanitización de fuentes jazz
│   ├── music_theory.py         # Análisis de tonalidad y grados con music21
│   └── spatial_matcher.py      # Asignación espacial (acorde -> compás y tiempo)
└── models/
    └── best_jazz_symbols.pt    # Pesos entrenados del modelo YOLO Nano
```

---

## 3. Especificación del Archivo de Salida (`.json`)

Por cada libro PDF procesado se genera en su misma carpeta un archivo con el nombre `<nombre_libro>_armonia.json`:

```json
{
  "archivo_origen": "The_Real_Book_Vol_1.pdf",
  "fecha_extraccion": "2026-03-30T10:00:00Z",
  "total_paginas_analizadas": 480,
  "canciones": [
    {
      "pagina": 423,
      "titulo": "THERE IS NO GREATER LOVE",
      "autores": "Symes/Jones",
      "tonalidad": "Bb Major",
      "armadura_alteraciones": -1,
      "total_compases": 32,
      "forma": "AABA",
      "compases": [
        {
          "numero_compas": 1,
          "sistema": 1,
          "coordenadas_px": [120, 230, 410, 380],
          "casilla": null,
          "repeticion_inicio": true,
          "repeticion_fin": false,
          "acordes": [
            {
              "cifrado_original": "Bbmaj7",
              "cifrado_normalizado": "Bbmaj7",
              "tiempo_en_compas": 1,
              "grado": "Imaj7",
              "bbox": [135, 180, 240, 220]
            }
          ]
        },
        {
          "numero_compas": 2,
          "sistema": 1,
          "coordenadas_px": [411, 230, 680, 380],
          "casilla": null,
          "repeticion_inicio": false,
          "repeticion_fin": false,
          "acordes": [
            {
              "cifrado_original": "Eb7",
              "cifrado_normalizado": "Eb7",
              "tiempo_en_compas": 1,
              "grado": "IV7",
              "bbox": [430, 180, 510, 220]
            }
          ]
        },
        {
          "numero_compas": 6,
          "sistema": 2,
          "coordenadas_px": [390, 385, 660, 530],
          "casilla": null,
          "repeticion_inicio": false,
          "repeticion_fin": false,
          "acordes": [
            {
              "cifrado_original": "%",
              "cifrado_normalizado": "REPEAT_PREV_MEASURE",
              "tiempo_en_compas": 1,
              "grado": "hereda_compas_anterior",
              "bbox": [510, 420, 545, 455]
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 4. Fases de Desarrollo Paso a Paso

### Fase 1: Servidor Local y UI Nativa Minimalista
* **Objetivo:** Disponer de una página local accesible desde el navegador con un formulario para ingresar la ruta de la carpeta y visualizar el avance del procesamiento.
* **Componentes:**
  * Servidor FastAPI que monte una carpeta de archivos estáticos.
  * Endpoint `POST /api/scan`: recibe la ruta del directorio, valida que existan archivos PDF y lanza la tarea asíncrona.
  * Endpoint `GET /api/progress`: canal de comunicación SSE (*Server-Sent Events*) para emitir logs en vivo y porcentaje de avance.
  * Apertura automática del navegador al iniciar `main.py` mediante la librería nativa `webbrowser`.

### Fase 2: Ingestión Ultrarrápida y Búsqueda en Lote
* **Objetivo:** Abrir cientos de páginas sin agotar la memoria RAM ni colapsar el disco.
* **Componentes:**
  * Uso de `fitz` (`PyMuPDF`) para leer documentos y renderizar cada página directamente a un array binario NumPy (RGB o escala de grises) a 200 DPI:
    ```python
    pix = page.get_pixmap(dpi=200)
    img = np.frombuffer(pix.samples, dtype=np.uint8).reshape(pix.h, pix.w, pix.n)
    ```
  * Filtro heurístico rápido: descartar páginas que no contengan pentagramas (páginas de índice, portadas o prólogos) analizando la varianza de densidades horizontales.

### Fase 3: Detección Geométrica de Compases (OpenCV)
* **Objetivo:** Obtener la grilla matricial de compases en menos de 30 ms por página.
* **Componentes:**
  * **Umbralizado:** Binarización inversa de Otsu (`cv2.threshold`).
  * **Aislamiento de Pentagramas:** Perfil de proyección horizontal. Las zonas con 5 picos periódicos delgados indican un sistema. Guardar las coordenadas $Y_{min}$ e $Y_{max}$ de cada sistema.
  * **Barras de Compás:** Operación morfológica con un kernel vertical:
    ```python
    kernel_v = cv2.getStructuringElement(cv2.MORPH_RECT, (1, altura_pentagrama // 2))
    vertical_lines = cv2.morphologyEx(binary, cv2.MORPH_OPEN, kernel_v)
    ```
  * Intersecar las líneas verticales encontradas con la altura de cada pentagrama para aislar las barras de compás y armar rectángulos ordenados de izquierda a derecha y de arriba a abajo.

### Fase 4: Reconocimiento Visual y OCR de Cifrados
* **Objetivo:** Ubicar y leer todos los elementos no geométricos (acordes, casillas, repeticiones).
* **Componentes:**
  * **YOLOv8 Nano:** Modelo ligero entrenado en las siguientes clases:
    1. `chord_label` (caja que contiene el nombre del acorde).
    2. `repeat_start` (barra con dos puntos a la derecha: `||:`).
    3. `repeat_end` (barra con dos puntos a la izquierda: `:||`).
    4. `volta_1` (casilla de primera vez).
    5. `volta_2` (casilla de segunda vez).
    6. `percent_repeat` (símbolo `%` de repetición de compás).
  * **PaddleOCR / Regex Parser:**
    * Recorte del área de metadatos (margen superior sobre el primer sistema) para extraer el título de la canción y el autor.
    * Recorte de cada caja `chord_label`.
    * Sanitizador de fuentes manuscritas (reemplazo automático de errores clásicos de lectura jazz):
      * `Bh` o `8b` $\rightarrow$ `Bb`
      * `-` $\rightarrow$ `m` (ej. `C-7` $\rightarrow$ `Cm7`)
      * `^` o `maj` $\rightarrow$ `maj`
      * `o` o `0` $\rightarrow$ `dim`
      * `ø` o `o/` $\rightarrow$ `m7b5`

### Fase 5: Mapeo Espacial y Teoría Musical Funcional
* **Objetivo:** Fusionar la posición geométrica con la lógica musical.
* **Componentes:**
  * **Anclaje Espacial:** 
    * Si el centro horizontal $X_{acorde}$ cae entre $X_{inicio}$ y $(X_{inicio} + X_{fin}) / 2$, se asigna al **Tiempo 1**.
    * Si cae en la segunda mitad del compás, se asigna al **Tiempo 3** (asumiendo compás de 4/4).
  * **Herencia `%`:** Si un compás contiene la etiqueta `percent_repeat`, copia los acordes del compás inmediatamente anterior.
  * **Análisis con Music21:**
    * Detección de tonalidad mediante el cruce de la armadura inicial y la cadencia final (o acorde inicial).
    * Cálculo de grados armónicos con `music21.roman.romanNumeralFromChord(chord.Chord(notas), key.Key(tonalidad))`.

### Fase 6: Optimización de Rendimiento y Procesamiento por Lotes
* **Objetivo:** Alcanzar tiempos de procesamiento inferiores a 1 segundo por página.
* **Componentes:**
  * Arquitectura productor-consumidor usando `concurrent.futures.ProcessPoolExecutor`.
  * Mientras el hilo de PyMuPDF carga y binariza las páginas $N+1$ a $N+4$, los núcleos de la CPU/GPU ejecutan la inferencia sobre las páginas previas.
  * Al concluir el archivo, se guarda el resultado como JSON y se liberan punteros de memoria.

---

## 5. Instrucciones de Prompting para Claude Code

Para construir este software de forma iterativa y sin fallos, proporciona a **Claude Code** los siguientes bloques de instrucciones en orden:

### Prompt 1: Configuración de Dependencias y Servidor Base
> *"Lee plan_extractor.md. Inicializa el proyecto creando el archivo requirements.txt con: fastapi, uvicorn, pymupdf, opencv-python, ultralytics, paddleocr y music21. Luego, crea main.py y la carpeta web/ con index.html y app.js. Configura un servidor FastAPI que sirva la interfaz web local, abra automáticamente el navegador en localhost:8000 y tenga un endpoint POST /api/scan que reciba una ruta local y valide los PDFs que contiene."*

### Prompt 2: Detección Geométrica de Compases (OpenCV)
> *"Desarrolla core/geometry.py según la Fase 3 de plan_extractor.md. Crea una función `detect_measures(image_np)` que tome una imagen de partitura en formato NumPy, encuentre los sistemas mediante perfiles de proyección horizontal, extraiga las barras verticales de compás con operaciones morfológicas y retorne una lista ordenada de cajas delimitadoras con los compases detectados."*

### Prompt 3: Integración de YOLO y Transcripción de Acordes
> *"Implementa core/visual_detector.py y core/ocr_engine.py según la Fase 4 de plan_extractor.md. Configura la carga del modelo ultralytics YOLO para detectar acordes, repeticiones y casillas. Conecta PaddleOCR con un filtro regex que sanitice la tipografía manuscrita de jazz (convirtiendo guiones en acordes menores, corrigiendo bemoles y símbolos de disminución)."*

### Prompt 4: Fusión Espacial, Music21 y Generación del JSON Final
> *"Implementa core/music_theory.py, core/spatial_matcher.py y conecta todo el pipeline en core/batch_processor.py. Asigna cada acorde a su compás y tiempo correspondiente según coordenadas espaciales. Calcula la tonalidad y los grados con music21 y exporta el archivo JSON final en la misma carpeta donde reside el PDF analizado."*