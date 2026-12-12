# Extractor PDF ampliado (local) + Avatar IA online y privado dentro de `motor_teorico`

> Versión 3 — 2026-10-02.
> Documento de instrucciones para desarrollo (pensado para pasárselo a Claude Code o a quien implemente).
> **Principio rector: uso personal. El extractor y el chequeo visual corren en la PC de Juan (los PDFs no salen de ahí). El avatar vive online, en el stack de Juan (Supabase + Vercel), accesible solo con su cuenta.**
> Notación obligatoria en TODO el proyecto: séptima mayor = `Maj7` / `△7`. Nunca `+7` como sinónimo de Maj7.

Cambios de la versión 3: Juan eligió que el avatar sea **online y privado** en su stack, para no depender del disco y la CPU de su PC. Se reescribieron las secciones 1, 2, 3 (decisiones D3–D10), 4, 12.5, 13, 14, 15, 17 y 18. La extracción de PDFs (secciones 5–12.4) no cambia. Esta versión **rompe la regla anterior de "sin servicios externos"**: ahora hay servicios de terceros (base de datos, hosting y un proveedor de modelo). Las consecuencias están en 13.11.

Historial: v2.1 incorporó el hardware real de la PC; v2 pasó el avatar a Ollama local e introdujo el perfil por PDF y el chequeo visual como parte central.

---

## 0. Cómo usar este documento

1. Leer completo antes de escribir código.
2. Ejecutar la **Fase 0** (inspección del repo existente) y **no asumir** nada sobre la estructura actual de `motor_teorico`: lo único que se sabe es que usa tablas y YAML, que alimenta 3 apps hechas en lenguajes distintos, y que Juan ya está armando un sistema de chequeo visual propio.
3. Las **decisiones abiertas** (sección 3) las toma Juan. Si no responde, usar el valor *por defecto*, anotarlo en `docs/DECISIONES.md` y seguir.
4. Regla anti-invención (extractor y avatar): si un dato no está en el PDF o en el motor, el sistema devuelve `null` + motivo. Nunca completa, "corrige" ni infiere en silencio.
5. Todo lo extraído entra con `estado_revision: "pendiente"`. Nada pasa al motor sin aprobación humana (sección 12).
6. Juan está aprendiendo a armar esta app online (Supabase + Vercel + un modelo por API): cada paso del avatar se explica y trae un ejercicio concreto (sección 14).

---

## 1. Objetivo

Ampliar el extractor de PDF (hoy lee cifrados armónicos) con cuatro módulos, alimentar `motor_teorico`, y publicar un avatar propio **online pero privado** (solo accesible con la cuenta de Juan) que responda **solo** con lo que hay en el motor.

División de responsabilidades:
- **En la PC de Juan:** PDFs, extracción, perfiles, chequeo visual, aprobación y subida de los datos aprobados.
- **Online:** los datos aprobados (en Supabase) y la app del avatar (en Vercel), que llama a un modelo por API desde el servidor.

| Módulo | Qué extrae | Salida |
|---|---|---|
| A. Cifrados armónicos | Progresiones / acordes sobre letra o por compases | `cifrado` |
| B. Tablaturas | Tabs ASCII (texto) y tabs gráficas (vectoriales o imagen) | `tablatura` |
| C. Textos y títulos teóricos | Conceptos musicales individuales (título + explicación) | `concepto` |
| D. Detector de diagramas de acordes | Diagramas de mástil: cuerdas, trastes, puntos, cejillas | `diagrama_acorde` |
| E. Avatar | Chat IA web, privado, que responde con el material aprobado | app online |

---

## 2. Estado de verificación (qué está comprobado y qué no)

**Verificado en documentación pública (ver sección 18):**
- PyMuPDF tiene `Page.get_drawings()` (gráficos vectoriales como lista de diccionarios), `Page.get_text("words")` (palabras con coordenadas), `Page.cluster_drawings()`, `Page.get_textpage_ocr()` y `get_pixmap(dpi=...)`.
- `music21.harmony.ChordSymbol` interpreta símbolos tipo lead-sheet (ej. `C/E`, `Dsus4`, `Dmaj7`) y expone `romanNumeral`.
- `tonal-py` (PyPI) es un port **no oficial** de la librería JS `tonal` v6.4.3 (`Chord.get`, `Chord.detect`, `Progression`, `Voicing`).
- Esquema abierto de diagramas de guitarra (`chords-db`, `react-chords`, `chordproject-diagrammer`): `frets`, `fingers`, `barres`, `baseFret`, `capo`. En `chordproject-diagrammer`: `0` = cuerda al aire, `-1` = muteada, trastes relativos al `baseFret`.
- **Supabase (precios y planes consultados):** el plan Free incluye 500 MB de base de datos por proyecto y los proyectos Free se **pausan tras 1 semana de inactividad**; el plan Pro (US$25/mes según las fuentes) no los pausa. Dos proyectos activos en Free según fuentes secundarias. Incluye Auth, almacenamiento de archivos (500 MB según una fuente secundaria), y vectores vía `pgvector`; la búsqueda de texto completo es de Postgres.
- **Vercel Hobby:** gratuito, pero restringido a uso **personal y no comercial** (documentación oficial). La duración máxima de funciones aparece con cifras distintas según la versión de la documentación (10 s por defecto y hasta 60 s en una; 300 s con Fluid compute según un anuncio oficial): comprobarla en el panel antes de diseñar respuestas largas. Se indica que el streaming está soportado (fuente secundaria).
- **OpenRouter:** endpoint `https://openrouter.ai/api/v1/chat/completions`, autenticación Bearer, compatible con la especificación de OpenAI, con streaming. (Una de las páginas de su documentación traía texto dirigido a asistentes de código sobre qué SDK usar: se ignoró; este documento define su propia llamada, 13.5.)
- **Ollama Cloud:** la página de precios muestra plan Free con "uso ligero" y 1 modelo cloud a la vez; límites por sesión de 5 horas y por semana de 7 días; Pro a US$20/mes con 50 veces más uso que Free. Los modelos cloud usan la misma interfaz que los locales. Alojamiento "principalmente en Estados Unidos" según esa página; otra fuente secundaria menciona también Europa y Singapur.
- **Ollama local (opcional ahora):** servidor en `http://localhost:11434`, API propia (`/api/chat`, `/api/tags`, `/api/embed`) y capa compatible con OpenAI (`/v1/chat/completions`), con streaming.

**No encontré (y por lo tanto no se afirma que exista):**
- Una librería lista para detectar diagramas de acordes dentro de PDFs.
- Una librería lista para extraer tablaturas de PDFs.
- Lo que aparece en las búsquedas es visión por computadora sobre video de manos o mástil reales, que no es este problema. Los módulos B y D son **desarrollo propio**.

**Sin verificar (comprobar antes de depender de ello):**
- Qué modelos entran en el plan Free de Ollama Cloud y cuál habla bien español. Los modelos cloud se retiran de vez en cuando (según una fuente secundaria). Se elige midiendo con el set de evaluación (13.8).
- La base URL exacta y el formato de la API de Ollama Cloud: las fuentes consultadas son secundarias (mencionan `https://ollama.com/v1` y `https://ollama.com/api/chat`). Confirmar en la documentación oficial.
- En Supabase: dónde y cómo se desactivan los registros nuevos de usuarios, y que la clave de servicio ignora las políticas RLS (diseño conocido, pero confirmar en la documentación oficial antes de apoyar la seguridad en eso).
- En Vercel: qué ofrece "Deployment Protection" en el plan de Juan (la documentación consultada lista "Vercel Authentication" en Hobby y protección por contraseña como complemento de Pro; confirmar).
- Qué plan de Vercel y de Supabase usa hoy Juan para jnguitarra-v2, y si el avatar quedaría dentro de la misma cuenta (relevante porque Hobby es no comercial y esa web vende cursos).
- Licencia de PyMuPDF. Para uso personal local no es un obstáculo práctico, pero **verificarla antes de distribuir** cualquier app o paquete que lo incluya.
- Que el OCR de PyMuPDF requiere Tesseract en Windows (solo importa si hay PDFs escaneados).
- Qué modelo de embeddings anda mejor en español, si más adelante se usa búsqueda vectorial (fuentes secundarias sugieren `bge-m3` frente a `nomic-embed-text` v1.5; medir con preguntas propias).

### 2.1 PC de referencia (dato de Juan, captura de Windows)

| Componente | Valor |
|---|---|
| Procesador | Intel Core i5-1145G7 (11.ª gen), 2,60 GHz |
| RAM | 16 GB (15,7 GB usables) |
| Gráficos | Intel Iris Xe integrada (128 MB dedicados en la captura; memoria compartida) |
| Almacenamiento | 238 GB, **227 GB usados → ~11 GB libres** |
| Sistema | Windows, 64 bits |

Con el avatar online, esta PC solo ejecuta el extractor y el chequeo visual, que no necesitan GPU ni modelos grandes. Lo que sí hay que cuidar:
1. **Disco:** los recortes PNG de revisión y la salida cruda (`herramientas/importador-ocr/out/`) crecen con cada PDF. Con ~11 GB libres conviene procesar por tandas, mover lo aprobado a una unidad externa o a la nube, y borrar lo rechazado.
2. Ollama local ya no es necesario para el avatar. Puede seguir sirviendo para experimentos (visión local o embeddings chicos al sincronizar), con las limitaciones de disco, RAM y falta de GPU dedicada ya relevadas: un reporte de usuario encontró una Iris Xe aproximadamente tan rápida como la CPU con un modelo de 3B, y la documentación oficial indica que Ollama usa Vulkan para GPU en Windows (`OLLAMA_VULKAN`); un reporte de usuario muestra que descarta las integradas por defecto. Nada de esto se midió en esta PC.

---

## 3. Decisiones abiertas (Juan elige; hay valor por defecto)

### D1. Lenguaje del extractor
- **A (por defecto): Python.** Mejor ecosistema para PDF, OCR, visión y `music21`.
- B: Node/TypeScript (encaja con `jnguitarra-v2`, pero menos herramientas para PDF/visión).
- C: Python para extraer + exportar YAML/JSON que consumen las apps en cualquier lenguaje.

### D2. Detección de diagramas de acordes (módulo D)
- **A (por defecto): vectorial primero** (`get_drawings`) y raster como fallback. Más exacto cuando el PDF se generó desde software.
- B: solo raster (OpenCV). Para PDFs escaneados; más frágil.
- C: modelo de visión como segunda opinión. Local (Ollama en `localhost`: los recortes no salen de la PC, pero en esta PC probablemente sea muy lento, no medido) o por API (más rápido, pero los recortes de libros viajan a un tercero). Más lento y no determinista; solo desempate, jamás fuente única. Dejarlo para el final.
- D: híbrido A+B, con C solo para casos de baja confianza.

### D3. Recuperación de información para el avatar (online)
- **A (por defecto en MVP): búsqueda de texto completo de Postgres** (Supabase) con configuración en español. No necesita servicio de embeddings en tiempo real. Probar que la configuración `spanish` esté disponible en el proyecto (13.3).
- B: vectores con `pgvector`. Requiere un modelo de embeddings **en línea** para cada pregunta (los embeddings de los documentos pueden generarse en la PC al sincronizar, pero deben ser del **mismo modelo** que se use para las preguntas).
- C: híbrido texto completo + vectores (cuando A se quede corto).
- D: sin recuperación: pasar todo el material en el prompt. Solo viable con una base muy chica (unos pocos registros).

### D4. Interfaz del avatar
- **A (por defecto): app Next.js nueva y separada de jnguitarra-v2**, con login propio. Aísla un proyecto personal de uno comercial.
- B: una ruta dentro del panel admin de jnguitarra-v2. Reutiliza login y estilo, pero mezcla permisos y planes (Hobby es no comercial).
- C: página única mínima (HTML + una ruta de API).
- D: PWA instalable en el celular (Juan ya está aprendiendo PWAs); se puede hacer después de A.

### D5. Acceso del avatar a los datos exactos del motor (acordes, notas, grados)
- **A (por defecto): tablas precalculadas.** El motor, en la PC, genera notas por acorde, grados por tonalidad, etc., y se suben a Supabase; el enrutador de la app las consulta. No hay que portar el motor a JavaScript. Limitación: solo cubre lo que se precalculó.
- B: calcular en la app con `tonal` (la librería original es de npm; ver sección 2 sobre su port a Python). Cubre más casos, pero puede **divergir de las reglas y la notación propias de Juan** (p. ej. `Maj7`).
- C: solo recuperación de texto (RAG puro). Más simple, menos exacto en teoría "dura".
- D: *tool calling* del modelo (depende de que el modelo elegido lo soporte; verificar).

### D6. Voz y rostro del avatar
- **A (por defecto): solo texto en esta etapa.**
- B: voz con herramientas gratuitas, evaluar después.
- C: avatar visual animado. Fuera del alcance de la prueba inicial.

### D7. Perfil por PDF (sección 5)
- A: perfil completo (declarás todo, el detector no adivina).
- **B (por defecto): perfil con `auto` por defecto** (declarás lo que sabés, el resto se detecta y se valida).
- C: todo automático sin perfil (detector decide por votación sobre el documento).

### D8. Proveedor del modelo (se llama siempre desde el servidor, nunca desde el navegador)
- **A (por defecto, tentativo): Ollama Cloud.** Plan Free con "uso ligero" y 1 modelo a la vez; Pro a US$20/mes. Misma interfaz que Ollama local, así que lo que Juan aprenda de Ollama le sirve. Riesgo: límites por sesión/semana y modelos que se retiran.
- B: OpenRouter. Endpoint compatible con OpenAI, verificado. Precios y modelos gratuitos a verificar al elegir.
- C: servidor propio con Ollama (un VPS). Costo mensual y mantenimiento; sin GPU sería lento; no medido.
- D: otro proveedor de API compatible.
Regla de diseño: el código usa una **URL base + modelo + clave** en variables de entorno, con el formato `chat/completions`. Cambiar de proveedor = cambiar variables, no código.

### D9. Dónde viven los datos online
- **A (por defecto): proyecto de Supabase separado** del de la escuela (ahí están alumnos y pagos). Free permite 2 proyectos según las fuentes; confirmar cuántos tiene Juan.
- B: mismo proyecto, esquema aparte. Menos separación; más riesgo de mezclar permisos.
- C: sin base de datos: archivos JSON/YAML en un repo privado y búsqueda en memoria. Solo para una base muy chica.

### D10. Dónde corre el extractor
- **A (por defecto): en la PC de Juan.** Los PDFs (libros) no se suben.
- B: en un servidor propio. Sube libros enteros a un tercero y agrega mantenimiento.
- C: en funciones serverless. No recomendado: los límites de tiempo y memoria no se ajustan a PDFs grandes, y también sube los libros.

---

## 4. Arquitectura propuesta

Ubicación sugerida (ajustar tras la Fase 0):

```
motor_teorico/                      # en la PC de Juan
├─ ... (lo que ya existe: tablas, YAML)
├─ herramientas/importador-ocr/
│  ├─ pyproject.toml                # o requirements.txt
│  ├─ src/extractor/
│  │  ├─ pipeline.py                # orquesta: PDF + perfil -> páginas -> módulos -> JSON
│  │  ├─ pdf_io.py                  # apertura, hash, clasificación de página
│  │  ├─ perfil.py                  # lectura/validación del perfil por PDF (sección 5)
│  │  ├─ common/                    # esquema, confianza, normalización de notación
│  │  ├─ mod_cifrados/
│  │  ├─ mod_tablaturas/
│  │  ├─ mod_conceptos/
│  │  └─ mod_diagramas/
│  ├─ perfiles/                     # un YAML por PDF (sección 5)
│  ├─ tests/fixtures/               # páginas reales + etiquetas manuales
│  └─ out/                          # salida cruda, NO versionar
│     └─ <hash>/<modulo>/<pagina>.json  + recortes/*.png
├─ revision/                        # cola de aprobación (sección 12)
├─ sync/                            # SOLO en la PC
│  ├─ exportar_aprobados.py         # arma lotes desde el YAML aprobado
│  ├─ subir_supabase.py             # sube a Supabase con la clave de servicio
│  └─ .env.example                  # sin claves reales
└─ docs/DECISIONES.md

avatar-web/                         # repo privado aparte, se despliega en Vercel
├─ app/login/
├─ app/avatar/page.tsx
├─ app/api/chat/route.ts
├─ lib/{supabase,retrieval,router,llm}.ts
├─ prompts/system_es.md
├─ eval/preguntas.yaml
└─ .env.example                     # sin claves reales
```

Flujo:

```
PDF + perfil (PC) -> hash + clasificación de páginas
                  -> módulos A/B/C/D (confianza + motivos de revisión)
                  -> JSON crudo + recorte + superposición
                  -> chequeo visual (aprobar / rechazar / corregir)
                  -> YAML aprobado en motor_teorico
                  -> sync -> Supabase (RLS: solo tu cuenta)
                  -> app Next.js en Vercel -> login
                  -> /api/chat: sesión -> enrutador (datos exactos) + recuperación -> proveedor del modelo
                  -> respuesta con fuente
```

### 4.0 Dónde vive cada secreto

| Secreto | Dónde vive | Dónde NO |
|---|---|---|
| Clave de servicio de Supabase | Solo en la PC (`sync/.env`) | Nunca en Vercel, ni en el repo, ni en el navegador |
| Clave pública (anon) de Supabase + URL | Puede ir en la app; la protección la dan el login y las políticas RLS | — |
| Clave del proveedor del modelo | Variables de entorno **del servidor** en Vercel | Nunca en variables `NEXT_PUBLIC_*` ni en el navegador |
| Claves en general | `.env` ignorado por git; `.env.example` sin valores | Nunca en el repo, capturas ni logs |

### 4.1 Sobre común (todos los módulos)

```json
{
  "id": "uuid",
  "tipo": "cifrado | tablatura | concepto | diagrama_acorde",
  "fuente": {
    "archivo": "nombre.pdf",
    "sha256": "…",
    "pagina": 12,
    "bbox": [x0, y0, x1, y1]
  },
  "extraccion": {
    "metodo": "texto | vectorial | raster | ocr | llm_local_apoyo",
    "version_extractor": "0.1.0",
    "perfil_aplicado": "perfiles/libro_x.yaml#paginas[0]",
    "confianza": 0.0
  },
  "motivos_revision": ["codigo_motivo"],
  "advertencias": ["texto libre"],
  "revision_visual": {
    "recorte": "out/<hash>/diagramas/p12_e03.png",
    "superposicion": "out/<hash>/diagramas/p12_e03.overlay.json"
  },
  "estado_revision": "pendiente | aprobado | rechazado | corregido",
  "datos": { }
}
```

Reglas:
- `fuente` es obligatorio. El avatar cita siempre libro y página.
- `confianza` ∈ [0,1], calculada por reglas (no por un modelo). Documentar la fórmula de cada módulo.
- Al corregir, conservar `datos_originales` junto a `datos`.

---

## 5. Perfil por PDF (le ahorra trabajo al detector)

Antes de procesar un PDF, Juan declara cómo está armado. El detector deja de adivinar lo que Juan ya sabe y solo detecta lo declarado `auto`. Un libro puede mezclar formatos, por eso el perfil va **por rango de páginas**.

### 5.1 Qué se detecta solo y qué no
- **Se puede detectar por geometría:** orientación de la rejilla (vertical/horizontal) y cantidad de cuerdas (conteo de líneas equiespaciadas). Es confiable cuando la rejilla es nítida; falla si la cantidad de trastes se parece a la de cuerdas o si el dibujo está deformado. Es lógica propia a validar con las fixtures.
- **No se puede deducir por geometría:** de qué lado está la cuerda grave. Solo se puede **inferir** probando ambos sentidos y viendo cuál hace coincidir el diagrama con el nombre impreso del acorde (si el PDF trae nombres). Es una inferencia con confianza propia, no una certeza.
- Conclusión de diseño: **declararlo en el perfil siempre que se sepa**, y dejar la inferencia como respaldo y como control.

### 5.2 Formato del perfil (YAML)

```yaml
archivo: libro_x.pdf
version_perfil: 1
paginas:
  - rango: 1-40
    diagramas:
      orientacion: vertical          # vertical | horizontal | auto
      cuerda_grave: izquierda        # izquierda | derecha | arriba | abajo | auto
      cuerdas: 6                     # número | auto
      afinacion: estandar            # estandar | [lista de notas] | auto
      traste_base: auto              # auto | 1 | etiqueta cerca de la rejilla
      muestra_nombres: true          # el diagrama trae el nombre del acorde
      marcadores_x_o: true           # trae x / o sobre la rejilla
      dedos: false                   # trae números de dedo
    cifrado: latino                  # latino | americano | mixto | auto
    tablaturas: ascii                # ascii | vectorial | raster | ninguna | auto
    contenido_principal: [conceptos, diagramas]
  - rango: 41-60
    diagramas:
      orientacion: horizontal
      cuerda_grave: abajo
    cifrado: americano
    tablaturas: vectorial
ignorar_paginas: [1, 2, 61]          # portada, índice, publicidad
zurdo: false
notas: "texto libre para vos"
```

Reglas:
1. Todo campo ausente equivale a `auto`.
2. Un campo declarado **gana** sobre la detección, **excepto** que el control de validación lo contradiga (5.3).
3. Si se procesa un PDF sin perfil, el sistema genera uno con todo en `auto` y lo guarda para que Juan lo corrija; no sigue en silencio sin ese archivo.
4. El perfil usado queda registrado en cada elemento (`perfil_aplicado`).

### 5.3 Control de coherencia (el perfil se valida contra la teoría)
Si el perfil dice "cuerda grave a la izquierda" pero, en el conjunto de diagramas con nombre de una muestra (ej. las primeras 20), una mayoría clara coincide con la teoría **solo al invertir el sentido**, el sistema:
1. No aplica el cambio por su cuenta.
2. Emite una advertencia de documento: "el perfil declarado no coincide con X de Y diagramas; ¿se invirtió el sentido?".
3. Marca para revisión los diagramas afectados.
Umbral inicial propuesto para la advertencia: más de la mitad de la muestra; ajustar con las fixtures.

### 5.4 Opción de interfaz para escribir el perfil (Juan elige)
- **A (por defecto):** editar el YAML a mano en VS Code (con plantilla generada).
- B: formulario HTML local que genera el YAML.
- C: dentro del sistema de chequeo visual que Juan ya está armando (un panel "perfil" al abrir un PDF).
- D: asistente por consola que pregunta pantalla por pantalla.

---

## 6. Fase 0: inspección (obligatoria)

1. Listar la estructura de `motor_teorico` (carpetas, tablas, YAML) y el extractor actual de cifrados.
2. Extraer el **esquema real** de los YAML existentes (acorde, escala, grado).
3. Ver cómo se escribe `Maj7` y qué variantes aparecen.
4. Documentar en `docs/FASE0.md`: qué se reutiliza, qué se renombra, qué choca con el sobre común.
5. Revisar con Juan el **sistema de chequeo visual que ya está armando** y definir el contrato de datos que le va a consumir el extractor (sección 12.2).
6. Registrar el espacio libre en disco antes de empezar (la PC ya está relevada en 2.1): los recortes PNG de revisión y la salida cruda del extractor van a ocupar lugar.
7. Fixtures: las prepara Juan a mano cuando las necesite; **no bloquean** la Fase 0. Hasta entonces las pruebas usan las páginas que Juan indique; no inventar fixtures.

Criterio de aceptación: `FASE0.md` revisado por Juan.

---

## 7. Núcleo del extractor (`pdf_io.py`)

### 7.1 Clasificación de páginas
Para cada página guardar:
- `tiene_texto`: cantidad de palabras (`get_text("words")`).
- `tiene_vectores`: cantidad de dibujos (`get_drawings()`); si hay decenas de miles, marcar y degradar a raster.
- `tiene_imagenes`: imágenes incrustadas.
- `tipo_sugerido`: `texto_nativo | escaneada | mixta`.

Si `escaneada`: OCR (`get_textpage_ocr`, requiere Tesseract) y `metodo: "ocr"`. El OCR sobre símbolos musicales (`△`, `♭`, `ø`, `°`) falla seguido: toda salida OCR de cifrados queda forzada a revisión.

### 7.2 Utilidades mínimas
```python
import pymupdf  # PyMuPDF

doc = pymupdf.open(ruta_pdf)
page = doc[n]

palabras = page.get_text("words")     # (x0, y0, x1, y1, "texto", bloque, linea, palabra)
bloques  = page.get_text("dict")      # incluye fuente, tamaño y flags por span
dibujos  = page.get_drawings()        # lista de dicts con items vectoriales
pix      = page.get_pixmap(dpi=200)   # imagen de la página
```
Inspeccionar la estructura real de `get_drawings()` con `pprint` sobre una página de prueba y documentarla; no asumir claves de memoria. Para recortes, confirmar en la documentación de PyMuPDF el parámetro de región de `get_pixmap`.

---

## 8. Módulo A: cifrados armónicos

### 8.1 Detección
1. Agrupar palabras por línea (`y` con tolerancia).
2. Una línea es **línea de cifrado** si ≥ 60 % de sus tokens son acordes válidos (umbral inicial, ajustable con fixtures). Esto evita falsos positivos con español: `La`, `Si`, `Mi`, `Do`, `Re`, `Sol` son también palabras comunes. Un token suelto como `La` en un párrafo **no** es un acorde.
3. Soportar cifrado americano (`C D E F G A B`) y latino (`Do Re Mi Fa Sol La Si`). Guardar `sistema_origen` y convertir a una **forma canónica interna** (la que use el motor, definida en Fase 0). El perfil (5.2) puede declararlo.
4. Separar tipos de contenido:
   - Acordes sobre letra (línea de acordes arriba, letra abajo).
   - Progresiones por compases (`| Am | F | C | G |`), con repeticiones `||: :||` y finales `1.` `2.`.
   - Grados (`I IV V`, `ii–V–I`): `tipo_notacion: "grados"`; **no** se convierten en acordes sin una tonalidad declarada.

### 8.2 Normalización de símbolos

| Entrada | Canónico | Nota |
|---|---|---|
| `maj7`, `M7`, `Ma7`, `Δ`, `Δ7`, `△`, `△7` | `Maj7` | Convención fija de Juan |
| `m7`, `min7`, `-7` | `m7` | |
| `ø`, `ø7`, `m7b5` | `m7b5` | |
| `°`, `dim` | `dim` | Distinguir `dim` de `dim7` por el símbolo |
| `sus4`, `sus2`, `add9`, `6`, `9`, `13` | igual | |
| `♭`, `b` bemol; `♯`, `#` sostenido | | `b` es bemol solo en posición de alteración |
| `+7` | **ambiguo** | **No convertir.** `advertencias: ["+7 ambiguo"]` y a revisión |

Reglas críticas:
- **No pasar a minúsculas** antes de interpretar: `M` (mayor) y `m` (menor) son distintos.
- Guardar `simbolo_original` y `simbolo` (normalizado).
- Bajos (`C/E`) con campo `bajo` separado.
- Si el parser no entiende un acorde: `parseado: false`; no se descarta ni se adivina.

### 8.3 Parseo y validación
- `music21.harmony.ChordSymbol` para interpretar. Atención: su sintaxis de bemoles puede diferir de la del PDF (en su documentación aparecen formas como `B-/D`); crear un traductor de entrada y **testearlo** con casos de bemoles.
- Contraste opcional con `tonal`/`tonal-py` (`Chord.get`). Si los dos parsers discrepan: `advertencias` + revisión.
- Las notas del acorde calculadas son dato derivado (`derivado: true`), distinto de lo leído.

### 8.4 Alineación con la letra (fase posterior)
Guardar `x0` del acorde y vincularlo al carácter de la línea inferior con `x` coincidente (`indice_caracter`, o `null` si no se puede).

### 8.5 Esquema `datos` (cifrado)
```json
{
  "tonalidad_declarada": "Am | null",
  "tonalidad_inferida": null,
  "sistema_origen": "latino",
  "compases": [
    {"n": 1, "acordes": [
      {"simbolo_original": "La-7", "simbolo": "Am7", "raiz": "A", "calidad": "m7",
       "bajo": null, "parseado": true, "grado": null}
    ]}
  ],
  "letra": [{"linea": "texto", "acordes_alineados": [{"simbolo": "Am7", "indice_caracter": 0}]}]
}
```
- `grado` solo se calcula con `tonalidad_declarada`. Si se infiere, va en `tonalidad_inferida` con advertencia y nunca se mezcla con la declarada.

### 8.6 Aceptación
- Sobre las fixtures: precisión y recall de acordes por separado; objetivo inicial propuesto ≥ 95 % de precisión (mejor no extraer que extraer mal), con el recall real a la vista.
- Cero falsos positivos en párrafos de texto en español.

---

## 9. Módulo B: tablaturas

Tres variantes; el perfil (`tablaturas:`) puede declararlas. Si dice `auto`, detectar primero.

### 9.1 Variante 1: tab ASCII
```
e|---0---3---|
B|---1---0---|
G|---0---0---|
D|---2---0---|
A|---3---2---|
E|-----------|
```
1. Buscar **bloques de 4, 5, 6 o 7 líneas consecutivas** que empiecen con etiqueta de cuerda opcional (`e B G D A E`, o notas) + `|` o `:` y luego caracteres de tab (`-`, dígitos, `h p b r / \ ~ x ( ) |`).
2. Armar una **rejilla por columna de carácter**. Columna con dígito = evento. Dígitos contiguos en una misma cuerda forman un traste de varios dígitos (`10`, `12`).
3. Mismo evento = misma columna (acorde); columnas distintas = secuencia.
4. Técnicas (`h`, `p`, `b`, `/`, `\`, `~`, `x`) como `articulacion` ligada a la nota; símbolo desconocido → `articulacion: "desconocida:<caracter>"`.
5. Afinación: etiquetas distintas de EADGBE → `afinacion_declarada`; sin etiquetas, estándar con `afinacion_asumida: true`.

Regex de arranque (punto de partida; ajustar con fixtures):
```python
import re
LINEA_TAB = re.compile(r"^\s*([A-Ga-g][#b]?)?\s*[|:]?[-\dhpbrx/\\~()<>^.|\s]{6,}$")
```

### 9.2 Variante 2: tab gráfica vectorial
1. `get_drawings()` → segmentos horizontales largos, agrupados de a 6 con separación vertical regular (tolerancia a definir con fixtures). Cada grupo = un sistema de tab.
2. `get_text("words")` → dígitos cuyo centro vertical cae sobre una línea; cuerda = línea más cercana; orden temporal = `x`.
3. Barras de compás = segmentos verticales que cruzan las 6 líneas.
4. Eventos simultáneos = dígitos con `x` dentro de una tolerancia.
5. **Si los dígitos no son texto** (están convertidos a contornos), esta vía no puede leerlos: pasar a la variante 3 con `metodo: "raster"`.

### 9.3 Variante 3: tab raster
Fuera del MVP. Camino propuesto: rasterizar a 200–300 dpi, detectar líneas con OpenCV, reconocer dígitos sueltos. Requiere set de pruebas propio y confianza baja por defecto; todo a revisión. No se promete precisión.

### 9.4 Esquema `datos` (tablatura)
```json
{
  "afinacion": ["E2","A2","D3","G3","B3","E4"],
  "afinacion_asumida": true,
  "cuerdas": 6,
  "compases": [
    {"n": 1, "eventos": [
      {"posicion": 0, "notas": [
        {"cuerda": 5, "traste": 0, "articulacion": null},
        {"cuerda": 4, "traste": 1, "articulacion": null}
      ]}
    ]}
  ],
  "ritmo": null
}
```
- La numeración de `cuerda` es la que ya define el motor.
- `ritmo: null`: el ASCII no trae duración fiable; no inventar figuras.
- Trastes absolutos y alturas se derivan (`derivado: true`).

### 9.5 Validación cruzada
Con afinación + trastes calcular las notas reales (MIDI = nota al aire + traste). Si la tab trae un acorde nombrado, comparar clases de altura; si discrepan, `advertencias`.

### 9.6 Aceptación
Coincidencia exacta de (cuerda, traste, columna) con la etiqueta manual, reportada por variante.

---

## 10. Módulo C: textos y títulos teóricos → conceptos individuales

### 10.1 Detección de títulos
Con `get_text("dict")` (tamaño y flags por span):
1. Distribución de tamaños de fuente por documento; el cuerpo es la moda.
2. Candidatos a título: tamaño > cuerpo y/o negrita, línea corta, sin punto final, a menudo con espacio extra arriba.
3. Niveles (`h1`, `h2`, `h3`) por rangos de tamaño **del propio documento**.
4. Contrastar con la tabla de contenidos/marcadores (`doc.get_toc()`) si existe, como verificación, no como única fuente.

### 10.2 Armado del concepto
Concepto = título + texto hasta el próximo título del mismo o mayor nivel.
- Respetar el orden de lectura y manejar columnas (ordenar por bloque/columna antes que por `y`).
- Descartar encabezados y pies repetidos.
- Separar `definicion`, `explicacion`, `ejemplos`, `ejercicios` **solo si el libro los marca**; si no, todo va en `texto` y el resto queda `null`.
- Cifrados, tabs y diagramas dentro del concepto se **enlazan por id** (`referencias`), no se duplican.

### 10.3 Esquema `datos` (concepto)
```json
{
  "titulo": "…",
  "nivel": 2,
  "ruta_titulos": ["Capítulo", "Sección", "…"],
  "texto": "…",
  "definicion": null,
  "ejemplos": [],
  "referencias": ["id-de-cifrado-o-diagrama"],
  "etiquetas": [],
  "relaciones": []
}
```
- `etiquetas` y `relaciones` no se generan automáticamente en el MVP. Si más adelante las propone el modelo local, van con `origen: "propuesto_ia"` y requieren aprobación.

### 10.4 Derechos de autor
Como el uso es personal y local, el riesgo práctico es bajo. Si en algún momento el contenido se publica o se distribuye en las apps, conviene guardar fragmentos acotados con referencia (autor, obra, página) y conceptos reformulados propios, y consultar a alguien con conocimiento legal. Esto no es asesoramiento legal.

### 10.5 Aceptación
- ≥ 90 % de los títulos de las fixtures con su nivel correcto (propuesto).
- Ningún concepto sin `fuente.pagina`.

---

## 11. Módulo D: detector de diagramas de acordes

### 11.1 Qué es un diagrama
Rejilla con N cuerdas y M trastes (típicamente 6 y 4–5), puntos (dedos), `x` (muteada), `o` (al aire), cejilla, número de traste inicial (ej. `5fr`), a veces números de dedo y nombre del acorde. Puede estar vertical u horizontal, con la cuerda grave a cualquier lado: **eso lo resuelve el perfil (sección 5)**.

### 11.2 Ruta A (por defecto): vectorial
1. `get_drawings()` → líneas largas en dos direcciones; agrupar con tolerancia: N líneas equiespaciadas en una dirección + M en la perpendicular = una rejilla. `cluster_drawings()` puede ayudar a encontrar regiones candidatas.
2. **Orientación y orden de cuerdas** según el perfil. Con `auto`: orientación por geometría; sentido por inferencia (5.1) con confianza propia.
3. Puntos: círculos/curvas rellenas dentro de la rejilla → centro `(cx, cy)`; cuerda = línea más cercana en el eje de cuerdas; traste relativo = intervalo entre líneas que contiene al centro.
4. `x` / `o` junto a la rejilla (texto o trazos) → asignar a la cuerda por posición.
5. Cejilla: rectángulo/trazo grueso/arco que cubre varias cuerdas en un mismo traste → `cejillas`.
6. Traste base: texto tipo `3fr`, `3` o `III` junto a la rejilla; si no hay, `1` con `traste_base_asumido: true`.
7. Nombre del acorde: texto más cercano en el borde de la rejilla → `nombre_en_pdf` (sin interpretar todavía).
8. Dedos: dígitos 1–4 dentro o debajo de los puntos (opcional).

### 11.3 Ruta B (fallback): raster
Recortar la región, rasterizar (200–300 dpi) y aplicar visión clásica (binarizar, líneas por Hough, círculos por contornos/Hough circular). Para PDFs escaneados o gráficos convertidos a imagen. Confianza baja por defecto. (No hay método estándar documentado para diagramas impresos; la literatura encontrada es sobre video de mástiles reales. Desarrollo propio, validado con fixtures.)

### 11.4 Ruta C (opcional): modelo de visión local como segunda opinión
Enviar el recorte a un modelo de visión (local con **Ollama**, o por API: ver D2-C) y pedirle JSON con el mismo esquema. La documentación oficial de Ollama incluye un ejemplo de visión por `/v1/chat/completions`; qué modelo usar y su precisión **hay que medirlos** con las fixtures. Si discrepa de las rutas A/B: `advertencias` + revisión. Nunca como fuente única.

### 11.5 Esquema `datos` (diagrama_acorde)
Compatible con el formato abierto de `react-chords`/`chordproject-diagrammer`:
```json
{
  "nombre_en_pdf": "Am",
  "cuerdas": [-1, 0, 2, 2, 1, 0],
  "dedos": [0, 0, 2, 3, 1, 0],
  "traste_base": 1,
  "traste_base_asumido": false,
  "cejillas": [],
  "capo": false,
  "n_cuerdas": 6,
  "afinacion": ["E","A","D","G","B","E"],
  "orden_aplicado": {"orientacion": "vertical", "cuerda_grave": "izquierda", "origen": "perfil"},
  "nombre_calculado": "Am",
  "coincide_con_nombre": true
}
```
- `cuerdas`: de la más grave a la más aguda (como en los ejemplos verificados de `react-chords` y `chordproject-diagrammer`); `-1` muteada, `0` al aire, número = traste **relativo al `traste_base`**. La conversión al orden que use el motor se resuelve en el motor.
- `orden_aplicado.origen`: `perfil` | `inferido` | `geometria`, para saber de dónde salió.

### 11.6 Validación teórica
1. Convertir a clases de altura: nota al aire (estándar E2 A2 D3 G3 B3 E4 = MIDI 40, 45, 50, 55, 59, 64) + traste absoluto (`traste_base - 1 + traste_relativo`; **testear con ejemplos conocidos**, sobre todo con `traste_base > 1`) → módulo 12.
2. Calcular las clases de altura del nombre con `music21`/`tonal`.
3. Un voicing puede omitir notas (la quinta, p. ej.), así que la regla no es igualdad: las clases del diagrama deben ser **subconjunto** del acorde nombrado y contener raíz o bajo coherente. Si no: `coincide_con_nombre: false`, advertencia y revisión. **Nunca corregir el diagrama para que coincida con el nombre.**
4. Contraste opcional con `chords-db` como referencia de pruebas (revisar su licencia antes de incorporar datos).

### 11.7 Aceptación
- Sobre las fixtures: exactitud por cuerda y exactitud del diagrama completo, por separado para vectorial y raster, y por separado "con perfil" vs "auto".
- Propuesto: ≥ 98 % de exactitud completa en diagramas vectoriales limpios con perfil declarado. Si no se alcanza, informar el número real.

---

## 12. Chequeo visual (parte central del diseño)

Como todo lo extraído puede tener errores sutiles (un `Maj7` leído como `7`, un traste corrido), el paso al motor es **solo con aprobación visual**. Juan ya está armando su sistema de chequeo; este documento define lo que el extractor le entrega, sin imponer la herramienta.

### 12.1 Qué se muestra
Para cada elemento: el **recorte del PDF** (imagen) con una **superposición de lo que el detector entendió**:
- Diagramas: puntos detectados, `x`/`o`, número de cuerda y de traste, cejilla, nombre leído, traste base, y el nombre calculado con ✓/✗ de coherencia.
- Cifrados: cada acorde con su caja, símbolo original → normalizado, y acordes `parseado: false` resaltados.
- Tabs: rejilla de cuerdas y cada dígito con su (cuerda, traste) asignado.
- Conceptos: título detectado, nivel y límites del texto.
Lo que hay que poder comparar a ojo: imagen original **al lado** del resultado interpretado.

### 12.2 Contrato de datos que emite el extractor
Por elemento (ver sobre común 4.1):
- `revision_visual.recorte`: PNG del recorte (200 dpi como base).
- `revision_visual.superposicion`: JSON con formas en **coordenadas del recorte** (cajas, puntos, etiquetas de texto, color por tipo de problema).
- `motivos_revision`: lista de códigos normalizados, por ejemplo: `baja_confianza`, `no_coincide_nombre`, `perfil_contradice_validacion`, `ocr`, `simbolo_ambiguo_+7`, `acorde_no_parseado`, `traste_base_asumido`, `afinacion_asumida`, `dos_parsers_discrepan`, `rejilla_incompleta`.
- Orden de la cola: de **menor a mayor confianza**, agrupado por motivo, para revisar primero lo más dudoso.

### 12.3 Acciones de revisión
Aprobar, rechazar, **corregir** (editar el dato con los controles del propio chequeo y guardar `datos_originales`), y "aplicar a todos los parecidos" para errores sistemáticos (ej. cuerda grave invertida en todo un rango de páginas). Si el error es sistemático, lo correcto es **corregir el perfil (sección 5) y reprocesar**, no corregir uno por uno.

### 12.4 Opciones de herramienta (Juan elige; ya está construyendo la suya)
- **A (por defecto):** el sistema propio que ya está armando, consumiendo el contrato 12.2.
- B: página HTML local autogenerada por el extractor (imagen + superposición + botones), sin servidor.
- C: archivos YAML/JSON en `revision/` editados a mano, con script que valida y mueve aprobados.
- D: vault de Obsidian con una nota por elemento (imagen incrustada + YAML), útil si ya lo usa para organizar.
- E: auto-aprobar por umbral **solo** lo ≥ umbral de confianza **y** con validación teórica OK; recién cuando las métricas de las fixtures lo justifiquen.

### 12.5 Paso al motor y a Supabase
Los aprobados se exportan al YAML con el **esquema del motor** (definido en Fase 0). Después, el script de `sync/`:
1. Genera los **fragmentos** de texto para el avatar a partir de los registros aprobados (concepto → fragmentos acotados con su fuente; cifrado/diagrama/tab → descripción textual breve + referencia al registro).
2. Genera las **tablas precalculadas** para datos exactos (D5-A).
3. Sube todo a Supabase con la clave de servicio, que vive **solo en la PC**.
4. Es idempotente: re-sincronizar no duplica; un registro rechazado o corregido después se actualiza o se borra online.
Por defecto **no se suben los recortes de imagen** (ocupan espacio y el plan Free de Supabase da poco). Cada registro conserva `fuente` (archivo, página); el recorte aprobado queda en la PC.

---

## 13. Avatar personal, online y privado (Supabase + Vercel)

### 13.1 Alcance del MVP
- Uso **personal**, un solo usuario (Juan). Texto únicamente (D6-A).
- Base chica: **20–50 registros aprobados** (algunos conceptos, 5–10 diagramas, 3–5 cifrados). Suficiente para probar el circuito completo y ver sus fallas.
- El esqueleto online (login, base, ruta de chat, modelo) se puede armar **antes** de que el extractor entregue datos, cargando a mano 5 fragmentos de material propio de Juan (ver sección 14). No inventar contenido: usar texto real de su material.

### 13.2 "Privado de verdad": capas obligatorias
Que nadie conozca la URL no es seguridad. El avatar es privado solo si se cumplen **todas** estas capas:
1. **Registro cerrado:** existe un único usuario (Juan) y los registros nuevos están desactivados (confirmar en el panel de Supabase dónde está esa opción; ver sección 2).
2. **RLS activado en todas las tablas** con una política que permite leer únicamente a la cuenta de Juan. Una tabla sin RLS queda expuesta a quien tenga la clave pública.
3. **Rutas de API que verifican la sesión en el servidor** y devuelven 401 sin sesión. La página no muestra contenido sin login.
4. **Claves separadas** según la tabla de 4.0. La clave de servicio nunca sale de la PC.
5. **Sin indexación:** `noindex` y ningún enlace público (es una capa extra, no una seguridad por sí misma).
6. **Capa opcional de plataforma:** la protección de despliegues de Vercel (ver sección 2: confirmar qué incluye el plan de Juan).
7. **Topes de gasto y de uso:** límite de gasto en el proveedor del modelo y un límite simple de consultas por hora en la ruta de chat.
8. **Mínimo de datos:** subir solo registros aprobados y fragmentos acotados; decidir antes de subir qué libros entran (13.11).

### 13.3 Esquema de datos (ilustrativo; ajustar al esquema del motor de la Fase 0)
Probar en el editor SQL de Supabase; no es un esquema final.

```sql
create table registros (
  id uuid primary key,
  tipo text not null,           -- cifrado | tablatura | concepto | diagrama_acorde
  fuente jsonb not null,        -- archivo, pagina
  datos jsonb not null,
  creado timestamptz default now()
);

create table fragmentos (
  id uuid primary key default gen_random_uuid(),
  registro_id uuid references registros(id) on delete cascade,
  texto text not null,
  fuente_texto text not null,   -- ej. "Libro X, p. 42"
  tsv tsvector generated always as (to_tsvector('spanish', texto)) stored
);
create index fragmentos_tsv_idx on fragmentos using gin (tsv);

alter table registros enable row level security;
alter table fragmentos enable row level security;

-- reemplazar por el UUID real de tu usuario
create policy solo_dueno_registros on registros
  for select using (auth.uid() = '00000000-0000-0000-0000-000000000000'::uuid);
create policy solo_dueno_fragmentos on fragmentos
  for select using (auth.uid() = '00000000-0000-0000-0000-000000000000'::uuid);
```

Consulta de recuperación (D3-A):
```sql
select id, texto, fuente_texto
from fragmentos
where tsv @@ websearch_to_tsquery('spanish', $1)
order by ts_rank(tsv, websearch_to_tsquery('spanish', $1)) desc
limit 4;
```
Las tablas precalculadas de D5-A (acordes → notas, tonalidad → grados) siguen la misma lógica de RLS. Los datos se escriben desde la PC con la clave de servicio.

### 13.4 Ruta de chat (esquema)
```ts
// app/api/chat/route.ts — esquema, adaptar al proyecto real
export async function POST(req: Request) {
  // 1) verificar sesión en el servidor; sin sesión -> 401
  // 2) leer la pregunta; limitar longitud; aplicar límite de consultas por hora
  // 3) enrutador: si es teoría exacta (notas de un acorde, grados), consultar las tablas precalculadas
  // 4) recuperación: fragmentos relevantes (consulta de 13.3) con su fuente
  // 5) armar mensajes (13.7) y llamar al proveedor
  const r = await fetch(`${process.env.LLM_BASE_URL}/chat/completions`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.LLM_API_KEY}`,
    },
    body: JSON.stringify({ model: process.env.LLM_MODEL, messages, stream: true }),
  });
  // 6) devolver el stream al navegador; registrar uso sin guardar claves
}
```
- `LLM_BASE_URL`, `LLM_MODEL` y `LLM_API_KEY` son variables del servidor. Para OpenRouter la base verificada es `https://openrouter.ai/api/v1`. Para Ollama Cloud, confirmar la base en la documentación oficial (las fuentes consultadas mencionan `https://ollama.com/v1`).
- Verificar en el panel de Vercel la duración máxima de funciones (ver sección 2) y manejar timeouts y errores del proveedor sin romper la interfaz.

### 13.5 Elección del modelo (D8)
1. Elegir el proveedor (D8). Si es Ollama Cloud, mirar en su catálogo qué modelos están disponibles en el plan Free y cuáles indican soporte multilingüe. **No se fijó ningún modelo en este documento** porque no se verificó su calidad en español.
2. Elegir 2–3 modelos candidatos de distinto tamaño.
3. Correr el mismo set de preguntas (13.8) a cada uno y comparar: fidelidad al material, uso de la fuente, español, tiempo de respuesta y consumo del plan.
4. Registrar el resultado y la fecha en `docs/DECISIONES.md`. Los modelos y límites cambian: repetir la comparación si algo deja de funcionar.

### 13.6 Prompt de sistema (reglas obligatorias)
Redactar y ajustar con Juan. Contenido base:
1. Rol: asistente de guitarra del material de Juan; español rioplatense; tono cercano y claro.
2. **Responder solo con el contexto recuperado y los resultados del motor.** Si no alcanza: decir "no tengo eso en mi material". Prohibido completar con conocimiento propio sin marcarlo como tal.
3. Citar siempre la fuente (libro/página o id del registro).
4. Usar `Maj7`/`△7`; nunca `+7`.
5. Fuera del material (temas no musicales, datos de alumnos, pagos): rechazar.
6. (Opcional, decisión de Juan) Estructura pedagógica según su Canon: observación → concepto mínimo → aplicación → **ejercicio concreto**.
7. Mantener el prompt corto y probar cada regla con una pregunta en el set de evaluación.

### 13.7 Cómo se arma cada turno
```
system  = prompt de sistema
context = [resultados deterministas de las tablas] + [top-k fragmentos recuperados con fuente]
user    = pregunta
```
- `k` inicial 4; ajustar con el set de evaluación y según la ventana de contexto del modelo elegido.
- Historial: últimos N turnos, no todo. Guardar la conversación en la base solo si Juan lo decide (con RLS).

### 13.8 Evaluación (`avatar-web/eval/preguntas.yaml`)
~30 preguntas con respuesta y fuente esperadas, en cuatro grupos:
1. Respondibles con el material (fidelidad y cita).
2. **No respondibles** con el material (debe decir que no lo tiene).
3. Teoría exacta (notas de acordes, grados) contra las tablas del motor.
4. Trampas de notación (`+7`, `M7` vs `m7`).
Métricas: % que cita fuente correcta, % de "no sé" correctos en el grupo 2, errores de notación, tiempo de respuesta. Las respuestas esperadas las etiqueta Juan; no las genera el modelo evaluado.

### 13.9 Aceptación del MVP
- **Seguridad:** sin sesión, o con otra cuenta, ni la página ni la API ni las consultas a la base devuelven contenido (prueba manual y automática).
- 0 respuestas con datos inventados en el grupo 2 (si falla, ajustar prompt/recuperación antes de agregar contenido).
- Cada respuesta del grupo 1 incluye una fuente verificable.
- Se puede usar desde el celular y desde la PC con el mismo login.

### 13.10 Costos y límites
- **Supabase Free:** 500 MB de base; el proyecto se **pausa tras 1 semana sin uso** (según las fuentes); en una app personal de uso irregular, eso significa reactivarlo a mano o pasar a Pro (US$25/mes según las fuentes consultadas).
- **Vercel Hobby:** gratis para uso personal y no comercial; si el avatar queda en una cuenta que ya tiene proyectos comerciales, revisar el plan (sección 2).
- **Modelo:** Ollama Cloud Free con límites por sesión de 5 horas y semanales; OpenRouter según el modelo elegido. Registrar uso y poner topes.
- Todos estos planes y límites cambian: confirmar en las páginas oficiales al momento de contratar.

### 13.11 Privacidad: qué sale de la PC
- Los **registros aprobados y los fragmentos** se guardan en los servidores de Supabase (elegir región al crear el proyecto).
- En cada consulta, los **fragmentos recuperados y la pregunta** viajan al proveedor del modelo. Ollama afirma, en su política, que no guarda ni usa para entrenar los prompts de sus modelos cloud (fuentes secundarias; leer la política oficial antes de decidir). Con otro proveedor, leer la suya.
- Esto es distinto del plan anterior ("nada sale de la PC"). Si algún libro o contenido de alumnos no debe salir, **no se sincroniza**.
- **Derechos de autor:** subir fragmentos de libros a servidores de terceros es más exposición que tenerlos locales. Subir fragmentos acotados con su referencia (autor, obra, página) y conceptos reformulados propios; si el contenido se va a compartir o distribuir, consultar a alguien con conocimiento legal. Esto no es asesoramiento legal.

---

## 14. Armar el avatar online haciendo (ejercicios guiados)

Cada ejercicio es corto y deja algo funcionando. Hacerlos en orden; no avanzar si el anterior no anda. Los ejercicios 1 a 7 se pueden hacer **antes** de tener datos del extractor, con 5 fragmentos reales de material propio de Juan.

1. **Probar el modelo sin tu material.** Elegí el proveedor (D8) y hacé una pregunta de teoría que conozcas bien, desde la terminal o la herramienta que indique su documentación. Anotá si responde bien en español y cuánto tarda. *Entregable: una nota con aciertos, errores y tiempo.*
2. **Crear el proyecto de Supabase (D9-A) y cargar 5 fragmentos.** Crear las tablas de 13.3 en el editor SQL y cargar 5 fragmentos de tu material con su fuente. Probar la consulta de recuperación con 5 preguntas. *Entregable: 5 búsquedas con resultado.*
3. **Activar RLS y probarla.** Con RLS activado y la política de tu usuario, hacer una consulta sin sesión: debe devolver vacío. *Entregable: nota de la prueba (con y sin sesión).*
4. **Cerrar el login.** Crear tu usuario, desactivar los registros nuevos y comprobar que otro correo no puede entrar. *Entregable: nota de la prueba.*
5. **Ruta de chat mínima y despliegue.** Crear la app Next.js (D4-A) con login y `/api/chat` que llame al modelo sin recuperación. Desplegar en Vercel y probar desde el celular. *Entregable: URL privada que responde solo logueado.*
6. **Recuperación + regla "solo con el contexto".** Agregar la recuperación (13.3) y el prompt (13.6). Preguntar algo que **no** está en tus 5 fragmentos: debe decir que no lo tiene. *Entregable: nota de si lo cumplió y con qué redacción del prompt.*
7. **Datos exactos.** Resolver "¿qué notas tiene X?" con tablas precalculadas (D5-A) y no con el modelo. *Entregable: 5 acordes resueltos sin que el modelo calcule nada.*
8. **Sincronizar desde el motor.** Armar `sync/` para subir los registros aprobados con la clave de servicio, que queda solo en la PC. *Entregable: un registro aprobado en el motor que aparece online y se puede preguntar.*
9. **Evaluación completa.** Armar `preguntas.yaml` (13.8) y correr los 2–3 modelos candidatos. *Entregable: tabla comparativa y decisión registrada en `DECISIONES.md`.*

---

## 15. Orden de trabajo recomendado

El avatar no necesita esperar al módulo B ni al D. El esqueleto online se puede armar en paralelo con el extractor.

| Fase | Contenido | Resultado visible |
|---|---|---|
| 0 | Inspección del motor y contrato del chequeo visual | `FASE0.md` |
| 1 | Núcleo + sobre común + **perfil por PDF** + Módulo A (reutilizando el extractor actual) | JSON de cifrados validados |
| 2 | Módulo C mínimo + conexión con el chequeo visual (12) | Registros aprobados |
| 3a | **Ejercicios 1–7** del avatar con 5 fragmentos propios (en paralelo con las fases 1–2) | URL privada que responde con fuente |
| 3b | Ejercicios 8–9: sync desde el motor + evaluación | Avatar MVP con datos reales |
| 4 | Módulo D vectorial + validación teórica + superposición | Diagramas aprobados |
| 5 | Módulo B (ASCII primero, luego vectorial) | Tabs aprobadas |
| 6 | Vectores (D3-B/C), PWA (D4-D), alineación con letra, raster, voz | — |

---

## 16. Pruebas

- `pytest` con fixtures reales + etiquetas manuales; métricas por módulo.
- Tests unitarios obligatorios: normalización de notación (incluyendo `+7` ambiguo y `M` vs `m`), conversión de diagrama a clases de altura (con y sin `traste_base > 1`), orden y numeración de cuerdas según perfil, falsos positivos de `La/Si/Mi/Do/Re/Sol` en texto español, lectura y validación del perfil (campos ausentes = `auto`; contradicción detectada).
- Regresión: al cambiar la versión del extractor, comparar métricas con la anterior.
- Seguridad del avatar (sección 13.2): pruebas automáticas de que sin sesión, o con otra cuenta, la API y las consultas a la base no devuelven nada.

---

## 17. Riesgos y límites conocidos

- PDFs escaneados o con símbolos convertidos a imagen: los módulos A/B/D pierden precisión; se declara y se revisa a mano.
- Cifrados con símbolos propios del autor: quedan `parseado: false`.
- Tabs ASCII mal alineadas (fuentes proporcionales, copiadas de la web): la rejilla por columnas puede romperse.
- El ritmo no se extrae de tabs ASCII.
- Un perfil mal declarado produce errores **sistemáticos**: por eso la validación 5.3 y la corrección por reprocesado.
- **Seguridad del avatar:** el avatar es privado solo si todas las capas de 13.2 están bien. El error típico es una tabla sin RLS o una clave de servicio filtrada. Las pruebas de 13.9 son obligatorias.
- **Fuga de claves:** una clave en el repo, en el navegador o en una variable `NEXT_PUBLIC_*` equivale a no tener secreto.
- **Dependencia de planes gratuitos:** Supabase Free pausa el proyecto tras 1 semana sin uso; Ollama Cloud Free tiene límites por sesión y semanales y puede retirar modelos; Vercel Hobby es solo uso personal y no comercial.
- **Modelos:** la calidad en español de los modelos gratuitos no está verificada. Un modelo que inventa se detecta con el grupo 2 del set de evaluación (13.8).
- **Datos de terceros:** libros subidos a servidores de terceros (13.11).
- Disco de la PC casi lleno (~11 GB libres): puede impedir guardar recortes de revisión y salida del extractor.
- Licencias a revisar si algo se distribuye: PyMuPDF, `chords-db`, libros fuente.

---

## 18. Fuentes consultadas (2026-10-02)

- Supabase, precios y planes (Free, Pro, pausa por inactividad, 500 MB): https://supabase.com/pricing
- Supabase Free: límites resumidos (fuente secundaria): https://makerkit.dev/blog/md/saas/supabase-pricing
- Vercel, plan Hobby (uso personal y no comercial; límites): https://vercel.com/docs/plans/hobby
- Vercel, límites de funciones con Fluid compute (anuncio oficial): https://vercel.com/changelog/higher-defaults-and-limits-for-vercel-functions-running-fluid-compute
- Ollama Cloud, precios y preguntas frecuentes (copia consultada; confirmar en ollama.com): https://registry.ollama.ai/cloud
- Ollama Cloud, resúmenes secundarios (base URL, modelos, límites): https://www.serverman.co.uk/?p=4198 , https://github.com/RedBeret/awesome-ollama-models
- OpenRouter, Quickstart: https://openrouter.ai/docs/quickstart
- Hugging Face Spaces (considerado y no elegido; la documentación consultada se contradice sobre si el cómputo es gratis): https://huggingface.co/docs/hub/en/spaces-overview
- Ollama local, compatibilidad con la API de OpenAI: https://docs.ollama.com/openai
- Ollama, selección de GPU y soporte Vulkan (documentación oficial): https://docs.ollama.com/gpu
- Ollama con iGPU en Windows (guía de usuario, fuente secundaria): https://administrator.de/tutorial/ollama-amd-radeon-890m-gpu-beschleunigung-ryzen-ai-678152.html
- Reporte de usuario: Iris Xe vs CPU con un modelo de 3B (foro, fuente secundaria): https://forum.level1techs.com/t/trying-to-get-ollama-to-work-with-intel-arc/225847
- PyMuPDF, dibujos y gráficos vectoriales (`get_drawings`): https://pymupdf.readthedocs.io/en/latest/recipes-drawing-and-graphics.html
- PyMuPDF4LLM, API (uso de `words`, `graphics`): https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/api.html
- Artifex, vectores con PyMuPDF: https://artifex.com/blog/extracting-and-creating-vector-graphics-in-a-pdf-using-python-pymupdf
- music21, módulo `harmony` (`ChordSymbol`): https://www.music21.org/music21docs/moduleReference/moduleHarmony.html
- tonal-py (port no oficial de tonal v6.4.3): https://pypi.org/project/tonal-py/
- chords-db (esquema de diagramas): https://github.com/janjs/chords-db
- react-chords (`frets`/`fingers`/`barres`): https://github.com/tombatossals/react-chords
- chordproject-diagrammer (convención `0` / `-1` / `baseFret`): https://www.npmjs.com/package/chordproject-diagrammer
