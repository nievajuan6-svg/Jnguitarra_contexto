> **⚫ CERRADO el 01/10/2026 — no usar para trabajar.** Bitácora de cierre del 01/10/2026; todo lo pendiente (base plana de temas, comparación, migración de FOLKLORE) quedó absorbido en plan_proximospasos.md (Pasos A-E del MVP).
> El único documento vivo para lo que sigue es `../../plan_proximospasos.md`.

# Pendientes — última sesión (01/10/2026)

Bitácora de cierre. Todo lo que queda para la próxima sesión, con lo decidido y lo que falta.
No hay servidor corriendo. Los tests están en verde (157).

---

## 1. Lo que se arregló en esta sesión

### Los 1410 estaban enteros — el motor miraba una ruta muerta

El motor `repertorio` buscaba solo `APPS/CIRCULOS/REFES/ireal_jazz_1410/01_canciones.csv`,
que **no existe en la máquina** (REFES/ ya no está). Como `disponible()` daba `false`, el motor
aparecía tachado y nunca se usaba. Y `buscar_titulo()` abría el archivo sin mirar, así que si se
llamaba reventaba con `FileNotFoundError` en medio de una importación.

**Dónde están los 1410 (verificado):**

| Archivo | Qué es | Estado |
|---|---|---|
| `JNGUITARRA_V2/scripts/datos/temas-v1.json` | 1410 canciones: título, compositor, estilo, tonalidad, modo, compás, total compases, BPM, acordes compás a compás (`b`), **grados funcionales** (`d`), secciones (`sc`), formas (`f`) | existe, 1 MB |
| `JNGUITARRA_V2/public/apps/machete-modal/index.html` | el mismo repertorio embebido en el HTML | existe, 2 MB |

Claves del JSON: `i t c e k m ts nb bpm b d sc f`.

Arreglado `nucleo/repertorio.py` (antes `corpus.py`): busca ambos, no se cae si falta, indexa por
título normalizado (1.405 únicas de 1.410 — 5 títulos duplicados exactos), y `disponible()` anda.

**Verificación:** 55.929 cifrados del JSON, ninguno falla al parsear con `nucleo/acordes.py`.
Títulos conectan: `Come Sunday` 1,00 · `Girl From Ipanema, The` 1,00 · `But Beautiful` desde
`BUT BEAUTIPUL VAN HUE`. Hay un test que falla si el archivo no aparece.

### Por qué los 1410 no estaban en la base

El motor ya los usó en agosto para **estadísticas**, no para canciones. De ese dataset salió
`data/top-progressions.json`:

- 334 progresiones funcionales destiladas de 25.480 patrones
- tonalidades: F 18,16% · C 16,81% · Eb 15,18% · Bb 12,20% · G 10,51% → 71% en cinco tonalidades
- grados más frecuentes: `V7` 10,19% · `ii7` 9,80% · `Imaj7` 6,95% · `I6` 4,74% · `VI7` 3,56%
- familias: `7 (dominante)` 30,33% · `m7` 26,25% · `maj7` 7,82% · `7alt` 4,99%

O sea: el motor sabe **qué se toca mucho en jazz** gracias a los 1410, pero nunca guardó las
canciones. El `REFES/ireal_jazz_1410/` con los CSV se borró; solo quedaron esas cuatro tablas.

**La base de temas es nueva.** No hay de dónde más.

### iReal: borrado del extractor

`corpus` → `repertorio` en módulos, motor, docs y pantalla. En pantalla dice «Repertorio por título
(jazz)»; la notación compacta ya no se llama iReal. `LEEME.md`, `benchmark/casos.json` y
`web/catalogo.js` actualizados.

**Dos cosas dejadas a propósito, y por qué:**

- **La clave `ireal` de cada acorde.** Es una clave persistida en todos los JSON de `importados/` y
  en las hojas SVG. Renombrarla obligaría a reescribir lo ya importado sin ganar nada. La etiqueta
  visible ya no dice iReal.
- **`AJUSTE_VIEJO = "ruta_corpus_ireal`** en `nucleo/repertorio.py`. Se sigue leyendo por si alguien
  lo tenía configurado. `ajustes.json` ya no lo contiene.

**Dos cosas que NO se tocaron** (fuera del extractor, son el snapshot documentado):
`motor-teoria-musical.md` (3 menciones), `data/progression-grammar.json` (2), `data/top-progressions.json` (1),
`docs/planes/plan_motor.md` (5), `plan_importador.md` (4), `plan_niveles.md` (1),
`docs/contrato/GUIA_MOTOR.md` (6), `loquenececitanlasherramientas.md` (12). **Decidir si se limpian.**

### `ajustes.borrar()` + limpieza de `ajustes.json`

Uno de mis scripts dejó `"ruta_corpus_ireal": "no-existe-este-archivo.json"` en `ajustes.json`. La
causa: `ajustes.guardar()` **fusiona** y no puede borrar claves. Se agregó `ajustes.borrar(*claves)`.

`ajustes.json` limpio, con las 4 claves originales intactas:
`recientes` · `modelo_ia` · `incluir_textos_privados` · `max_fragmentos`.

### Estado verificado al cierre

```
157 tests OK
5 motores descubiertos: automatico, ocr_rapido, ollama_vision, repertorio, texto_pdf
  → los 5 disponibles=True
8 archivos JS con `node --check` limpio
importados/: 3 libros de FOLKLORE (Un Placer, Santiago del Estero, Provincia de San Luis)
  + 1 elemento (PORTADA)
ningún proceso python corriendo
```

---

## 2. Lo que entendí que querés hacer (para que no haya que volver a explicarlo)

**El modelo:** la base es una lista **plana de temas**. Cada tema tiene **una sola versión — la
verdad** — y de qué libros salió. El libro no es un cajón que guarda temas: es una forma de que la
información entre. Cuando importás, el sistema lee, busca cada tema en la base, y si ya está te
muestra la diferencia y **vos decidís**. El tema cambia para siempre y no queda copia del "antes".

**Hoy no existe eso**, y es exactamente lo que hay: `importados/<carpeta>/<libro>/temas/*.json`, un
catálogo de libros con temas adentro. Por eso el cambio es de fondo.

**El flujo de una importación:**

1. Pasás el libro. Cada tema que sale se busca por título normalizado en la base.
2. Si no está, entra. Si está, se comparan los acordes compás a compás.
3. Solo pregunta cuando hay algo que decidir. Si los acordes dan exactamente igual, no molesta:
   queda confirmado y listo.

**Lo dudoso, todo en la pantalla de Revisar que ya existe**, con una etiqueta por caso:

| Etiqueta | Qué pasó | Qué pregunta |
|---|---|---|
| **Posible duplicado** | el título se parece a uno de la base pero no es igual | ¿es el mismo tema? |
| **Varios candidatos** | tres o más se parecen | cuál de estos es |
| **Falta revisar título** | no se leyó, o salió «Tema 5», «Continúa» | qué título tiene |
| **Título repetido** | el mismo título dos veces en un mismo libro | ¿mismo tema, otra parte, o dos? |
| **Armonía distinta** | los acordes difieren en N compases | dejar la base / tomar el nuevo / editar |
| falta compás o tonalidad | ya implementado | — |

Si un título no alcanza, **el sistema pregunta**. No decide solo.

---

## 3. Decisiones que tomaste

**Los 1410 se leen al vuelo del JSON. No se copia nada.** Cero trabajo de migración, cero archivos
duplicados, y si mañana aparece otra fuente (el HTML embebido, un dataset nuevo) se agrega sin
volver a copiar. La base arranca sola.

**Los 3 de FOLKLORE se migran a la base, y los archivos viejos se dejan a salvo** en
`_viejo/` — no se borra nada. Si la migración tiene un error, se recupera.

---

## 4. Lo que falta (en orden)

### 4.1 `nucleo/base.py` — la base plana

- leer/escribir/buscar temas por título normalizado
- los 1410 entran como fuente al vuelo, traducidos del formato `i/t/c/e/k/m/ts/nb/bpm/b/d/sc/f` al
  formato de la base (los 1410 ya traen `d`, los grados funcionales: por eso sirven de ancla)
- los temas importados entran por `ensamblar_libro()`
- `importados/` queda de soporte para el trabajo en curso, no como catálogo

### 4.2 Comparación compás a compás **en grados funcionales, no en cifrados**

Este es el punto delicado. Los 1410 traen los grados ya calculados; el lector de partituras **no**:
los genera de los chords que leyó. Comparar sin esto es comparar dos idiomas — `F-6` contra `D9
Ab7` no significa nada.

También hay que mirar el tamaño real antes de comparar: el `d` de los 1410 tiene **26 compases
exactos** para `9.20 Special`, mientras que un libro impreso puede tener la misma canción con 24, 32
o con repeats que **no se pueden alinear** (`%`, casillas `1.2.`/`3.`, `repite_anterior`). Hay que
decidir cómo se compara un tema con otra versión de distinta longitud y qué se hace cuando no se
puede alinear. **Esto es lo que hay que pensar primero.**

### 4.3 Detección de dudosos

Las cuatro etiquetas nuevas de la tabla de arriba, sobre lo que ya hay.

### 4.4 Pantalla de decisión

Dejar la base / tomar el nuevo / editar a mano. Y que **actualice el tema**, no que cree otro.

### 4.5 Migrar los 3 de FOLKLORE

Cada uno es **un solo tema**. Campos a traducir:

```
titulo, compositor, encabezado, paginas, compases[], cobertura, estado,
origen{archivo_origen,ruta_origen,...}, total_compases, total_acordes, acordes_dudosos
```

Cada compás: `n, sistema, acordes[{original,estado,confianza,posicion,ireal,americano}], repite_anterior,
casilla, repeticion_inicio, repeticion_fin, barra_inicio, barra_fin, marcas[], pagina`.

**Ojo:** los 3 tienen `tonalidad: None` y `tonalidad_detectada: None` — la detección no detectó la
tonalidad en ninguno. Sin tonalidad no hay grados funcionales, así que **no se van a poder comparar**
contra nada. Hay que resolver eso (detectar tonalidad de los zambas, o pedirla) antes de migrar.

Los recortes de las páginas dudosas (`_revisar/`) **no se deben borrar**: son lo que sirve para
revisar. Hay que guardarlos aparte.

### 4.6 Tests de todo lo nuevo

### 4.7 Documentación

- `LEEME.md` del extractor
- `plan_importador.md` (4 menciones de iReal, y hay que describir la base)
- decidir si se limpian las 34 menciones de iReal en los `.md` y `data/*.json` de MOTOR_TEORIA

---

## 5. Para cobrar en otra sesión

```
cd "C:\Users\dell\Desktop\ESCUELA DE GUITARRA\CLAUDE\JNGUITARRA\APPS\MOTOR_TEORIA"
.\.venv\Scripts\python.exe -m unittest discover -s extractor -p "test_*.py"
```

O desde `extractor/`:

```
..\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py"
"C:\Program Files\nodejs\node.exe" --check web\app.js
```

Arranque: doble clic en `extractor\iniciar.bat`.

**Reglas que no hay que romper** (`CLAUDE.md`): nada de sobreingenierizar · los PDFs fuente no se
tocan ni se copian · nada entra a `data/` sin revisión y fuente citada · lo dudoso se marca, no se
adivina · tests antes de decir que funciona.