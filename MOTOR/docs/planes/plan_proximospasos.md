# Plan de próximos pasos — diagnóstico y orden de trabajo

> **Actualización 12/10/2026:** `APPS/` ya es un repo git con respaldo en GitHub (**Paso 1 hecho**) y el importador lee su repertorio de `MOTOR_TEORIA/datos/repertorio/temas-v1.json` antes que del repo de la web (**Paso 3 hecho**). Guía general del repo: `../../../docs/PROXIMOS_PASOS.md`.

> **Este es el único documento vivo para lo que sigue.** Los demás planes de trabajo (`plan_importador.md`,
> `plan_extractor.md`, `pendientesultimasesion.md`) se cerraron el 01/10/2026 y están en `docs/cerrados/`, solo de
> consulta; sus pendientes están absorbidos acá. Los documentos de referencia (`docs/planes/plan_motor.md`,
> `plan_niveles.md`, `docs/contrato/*`, `docs/bitacora.md`, `docs/import_notebooklm.md`) siguen vigentes pero no son
> dónde se trabaja. Las rutas de la §1.3-B que dicen «corregir» se corrigen en el Paso A.
>
> Escrito el 01/10/2026 tras leer todos los `.md` de `MOTOR_TEORIA/` (excluyendo `.venv/`) y revisar el código de
> `herramientas/importador-ocr/`. Es un plan: no se tocó ningún otro archivo.

## 1. Diagnóstico

### 1.1 Estado medido hoy

| Ítem | Resultado |
|---|---|
| Tests (`herramientas/importador-ocr/tests`, `unittest discover`) | **157 OK** en 4,5 s |
| JS (`web/*.js`) | `node --check` limpio en todos |
| Código Python del extractor | ~4.700 líneas en `nucleo/` + `servidor.py`; el mayor es `salida.py` (564), `cola.py` (529), `servidor.py` (513) |
| Repertorio de 1.410 temas | `JNGUITARRA_V2/scripts/datos/temas-v1.json` existe y se lee |
| `datos/importados/` | 3 libros de FOLKLORE + 1 elemento; el resto de carpetas (`Alfonsina_y_el_mar`, `Emily`, `CajitaMusica_pdf`, `Folcloreishon`, `Las_40_-_Acompañamiento`) están **vacías** |

### 1.2 Lo bueno

- El importador funciona de punta a punta y está bien probado (157 tests, los 5 motores disponibles).
- Se respeta la regla de fuentes: lo dudoso va a Revisar, lo importado es borrador, nada entra a `data/` sin revisión.
- La documentación es abundante y con fechas; las decisiones tomadas sin consultar quedaron anotadas como revisables.

### 1.3 Problemas encontrados

**A. La línea de trabajo abierta no está terminada: la «base plana de temas».**
`pendientesultimasesion.md` describe un cambio de fondo (de «catálogo de libros con temas adentro» a «lista plana
de temas, una sola versión verdadera»). Hoy **no existe `nucleo/base.py`**, ni la comparación, ni las etiquetas
nuevas de Revisar. Es el trabajo principal pendiente y tiene dos puntos delicados:
1. Comparar en **grados funcionales**, no en cifrados, y con longitudes distintas (26 compases vs 24/32, repeticiones
   `%`, casillas). Sin esta decisión no se puede escribir código.
2. Los 3 libros de FOLKLORE tienen `tonalidad: None`; sin tonalidad no hay grados, y sin grados no se pueden comparar.

**B. Documentación desfasada tras la reorganización de carpetas del 30/09.**
- `plan_importador.md` dice «61 tests» (hay 157), y todavía nombra el «Corpus iReal» y «1.410 de iReal».
- `import_notebooklm.md`, `plan_motor.md` y `plan_niveles.md` citan rutas viejas (`MOTOR/bitacora.md`,
  `MOTOR_TEORIA/docs/planes/plan_niveles.md`, `APPS NUEVAS/...`) que ya no existen tras mover todo a `docs/`.
- `CLAUDE.md` cuenta que el motor «se subió a `APPS NUEVAS/MOTOR_TEORIA/`»; hoy es `MOTOR/`.
- `pendientesultimasesion.md` dice que el repertorio se busca en el JSON **y** en el HTML embebido; en
  `repertorio.py` `CANDIDATOS` tiene **solo el JSON** (el HTML no está como respaldo). O se corrige el doc o se agrega el respaldo.
- `bitacora.md` mantiene en «Pendientes» ítems que el importador ya resolvió o reencuadró (corpus por título).
- `plan_extractor.md` (FastAPI/YOLO/PaddleOCR/music21) es el diseño que **no** se construyó; sigue ahí sin una marca clara de «superado».

**C. Dependencia frágil entre proyectos.**
El repertorio vive en `JNGUITARRA_V2/`, otro proyecto. `CLAUDE.md` raíz dice que los proyectos son independientes, y el
propio código lo admite («cuando pase a ser de este proyecto —que es lo que toca—»). Si `JNGUITARRA_V2` se mueve o se
limpia, el motor `repertorio` deja de funcionar y la base arranca vacía.

**D. 34 menciones de «iReal» en `.md` y `data/*.json`** sin decidir si se limpian, más la clave `ireal` persistida en
cada acorde de `datos/importados/` y en el código (`salida.py`, `ensamblar.py`, `tonalidad.py`, `cola.py`, `buscador.py`,
`documento.js`, `tema.js`). Se decidió dejar la clave a propósito; falta decidir lo de los docs/JSON y, a futuro, si
la clave se migra junto con la base nueva (momento ideal, porque ya se reescriben los temas).

**E. Higiene del repo.**
- Carpetas vacías en `datos/importados/` y `data/imported_songs/` (¿restos de pruebas?).
- `herramientas/importador-ocr/_archivo/` guarda `temp_CajitaMusica_p0.png`, `temp_CajitaMusica_p41.png` y `Importscore/`: restos sin dueño.
- No es un repositorio git (`Is a git repository: false` en este directorio): no hay historial ni respaldo de lo
  construido en dos sesiones. Es el riesgo operativo más barato de cerrar.
- `herramientas/importador-ocr/tests/` mezcla tests reales (`test_*.py`) con scripts manuales (`probar_*.py`, `muestra_realbook.py`,
  `cliente_importar.py`); `test_ollama_motor.py` abre un socket a `127.0.0.1:11434` y deja un `ResourceWarning`.

**F. Archivos grandes en el extractor.**
`salida.py`, `cola.py`, `servidor.py` y `documento.js` (681 líneas) son los de mayor tamaño. No hay urgencia ni
motivo para refactorizar ahora (regla: «nunca sobreingenierizar»), pero `salida.py` va a crecer con la base nueva;
conviene que `base.py` sea un módulo aparte y no se agregue ahí.

**G. Pendientes de contenido del motor (no del importador), todos sin avanzar desde septiembre.**
- Los 13 prompts de `import_notebooklm.md`: solo el 13 está verificado; **1 a 12 siguen ⬜**.
- `plan_niveles.md` §10: pesos del score de complejidad, reglas del comparador acorde↔escala, escalones intermedios,
  corte de niveles en la pirámide de Bellora, método propio de Juan sin importar.
- Verificación académica de escalas exóticas (Húngara, Enigmática, Kumoi, Flamenca…), alias entre tradiciones y
  dominantes secundarios en menor.
- Decisiones D1 a D14 de `GUIA_MOTOR.md` abiertas; el importador usa una tabla **provisoria** de 60 calidades.
- `JNGUITARRA_V2/.../diagramas-mastil.js` sigue con 40 escalas / 13 acordes; el motor tiene 50 / 26.
- Preguntar (IA) **sin probar con clave real**; el benchmark de 12 preguntas no se corrió.
- `datos/insumos-notebooklm/recomendaciones-notebooklm.md` propone 7 tablas sin fuente: son sugerencia de diseño, no datos.
  (`escalas-repetidas.md`, `Escalas-exoticas-yotras.md`, `Cadencias-y-rearmonizacion.md` son borradores también.)

## 2. Definición del MVP

**El MVP es lo lógico que sigue: la base única de temas.** Hoy el importador lee libros pero deja catálogos sueltos
por libro; lo que lo convierte en producto es que cada tema exista **una sola vez**, con su armonía verificada.

> **MVP = importo un libro → cada tema se busca en la base → entra, se confirma o me pregunta → la base queda
> sin duplicados y la puedo consultar.**

**Criterio de «listo» (los 6 se cumplen o no hay MVP):**
1. La base existe (`nucleo/base.py`) y arranca sola con los 1.410 del repertorio + lo importado.
2. Importar un libro (probar con los 3 de FOLKLORE) mete cada tema en la base sin crear duplicados.
3. Los temas con acordes idénticos se confirman solos; los distintos o dudosos aparecen en Revisar con su etiqueta.
4. En Revisar se decide (dejar / tomar el nuevo / editar) y el tema **se actualiza**, no se crea otro.
5. El Buscador encuentra los temas de la base (por título y por progresión).
6. Todo con tests en verde, documentado en `LEEME.md`, y con respaldo en git.

**Entra en el MVP:** Pasos A a E de abajo.

**Queda fuera a propósito (post-MVP):** probar «Preguntar (IA)» con clave, Real Book manuscrito fuera del repertorio,
prompts 1-12 de NotebookLM, framework de niveles, verificación de escalas exóticas, re-sincronizar `JNGUITARRA_V2`,
refactor de archivos grandes, limpieza de «iReal» en `data/*.json`. Ninguno bloquea el criterio de «listo».

### Camino al MVP

| Paso | Qué | Tamaño | Bloquea a |
|---|---|---|---|
| A | Git + repertorio dentro del repo + docs mínimas al día (§3, Pasos 1-3) | chico | todo (es el respaldo) |
| B | Decidir la comparación de temas en papel (§3, Paso 4.1) y cerrar D1 (nombre de la clave del cifrado) | chico, **requiere a Juan** | C, D |
| C | `base.py` + tonalidad de los 3 libros de FOLKLORE + comparación en grados (§3, Paso 4.2-4.3) | grande | D |
| D | Detección de dudosos + pantalla de decisión en Revisar + migración de FOLKLORE (§3, Paso 4.4-4.6) | mediano | E |
| E | Tests, `LEEME.md`, buscador sobre la base, prueba de punta a punta con un libro nuevo (§3, Paso 4.7) | mediano | — |

**Ruta crítica:** B → C → D → E. A se puede hacer en paralelo a B. Lo único que no puedo decidir solo es B
(cómo se comparan temas de distinta longitud): lo dejo propuesto en el Paso 4.1 para que Juan lo apruebe o ajuste.

**Prueba de aceptación del MVP:** importar de nuevo `Un_Placer` y ver que no se duplica ningún tema; importar un
libro nuevo con al menos un tema ya presente en la base y ver que aparece como «Armonía distinta» o se confirma solo.

## 3. Plan completo de próximos pasos

Orden pensado para: primero asegurar lo que ya hay, después cerrar la línea abierta, por último contenido.
Los Pasos 1 a 4 son el MVP (§2); del 5 en adelante es post-MVP.
Cada paso termina con los 157+ tests en verde.

### Paso 1 — Respaldo y orden (media hora)
1. Inicializar git en `MOTOR_TEORIA/` (con el `.gitignore` existente más `.venv/`, `datos/importados/*/_texto_privado/`, `__pycache__/`) y hacer el primer commit.
2. Mover a una carpeta `herramientas/importador-ocr/_archivo/` o borrar con visto bueno de Juan: los dos `temp_*.png`, y decidir sobre `Importscore/`.
3. Borrar las carpetas vacías de `datos/importados/` y `data/imported_songs/` (o dejarlas documentadas si el importador las espera — verificar antes con una importación de prueba).
4. Separar `herramientas/importador-ocr/tests/` en `tests/` (los `test_*.py`) y `tests/manuales/` (los `probar_*`/scripts), y que `test_ollama_motor.py` cierre el socket o se salte si no hay Ollama.

### Paso 2 — Corregir la documentación desfasada (1 hora)
1. `CLAUDE.md`: ruta real, mencionar `plan_proximospasos.md` y `pendientesultimasesion.md` como entradas vivas.
2. Rutas de `bitacora.md`, `plan_niveles.md`, `import_notebooklm.md`, `plan_motor.md` a `docs/...`.
3. `plan_importador.md`: 157 tests, «repertorio» en vez de «corpus iReal», marcar el Paso 5b con el nombre nuevo.
4. `plan_extractor.md`: encabezado «⚪ superado por `plan_importador.md`; se conserva por el formato de salida».
5. Decidir sobre las 34 menciones de iReal: **recomendación — limpiar los `.md` de docs (texto), no tocar `data/*.json`** salvo que el mismo JSON se regenere; la clave `ireal` se migra en el Paso 4.
6. Corregir la contradicción del repertorio (agregar el HTML embebido como segundo candidato, que es lo que el documento ya afirma).
7. Cuando exista la base (Paso 4), pasar `pendientesultimasesion.md` a `docs/` como histórico y que su contenido vivo quede en `plan_importador.md`.

### Paso 3 — Independizar el repertorio de `JNGUITARRA_V2` (1 hora)
Copiar `temas-v1.json` (1 MB) dentro de `MOTOR_TEORIA/data/` con su `_readme` (origen, fecha, cantidad, claves `i t c e k m ts nb bpm b d sc f`), y dejarlo primero en `CANDIDATOS`; el de `JNGUITARRA_V2` queda como respaldo. Esto contradice la decisión «no se copia nada» de la sesión anterior **solo en el sentido de duplicar**: conviene confirmar con Juan, pero el código ya anticipa que «toca» que sea de este proyecto. Es la única fuente de las 1.410 canciones (el CSV original se borró), así que tener una copia en el repo del motor es también un respaldo.

### Paso 4 — La base plana de temas (el trabajo grande; en este orden)
1. **Decidir la comparación (papel, sin código).** Escribir en `plan_importador.md` una sección «Comparación de temas»: grados funcionales por compás; alineación cuando difiere la longitud (propuesta: comparar secuencias de grados con alineación por programación dinámica —tipo diff— y reportar «N compases distintos» más «longitud distinta: 26 vs 32»); qué hacer con `%`, casillas y repeticiones (expandirlas a la forma tocada antes de comparar, y si no se puede expandir, marcar «no alineable» y mandarlo a Revisar sin adivinar).
2. **Tonalidad de los 3 libros de FOLKLORE:** medir primero por qué `tonalidad.py` no detecta nada (¿modo menor/zamba, pocos acordes, cifrado `m`/`-`?). Si el detector falla en lo folclórico, ajustar el detector y sumar test con esos casos; si no, que Revisar pida la tonalidad.
3. **`nucleo/base.py`:** leer/escribir/buscar por título normalizado; los 1.410 como fuente al vuelo; los temas importados escritos como un archivo por tema. Un tema = una versión + lista de libros de origen. Aprovechar para renombrar la clave `ireal` → `cifrado` con un migrador de una sola vez para `datos/importados/` (con copia en `_viejo/`).
4. **Detección de dudosos:** las 4 etiquetas (Posible duplicado, Varios candidatos, Falta revisar título, Título repetido) más «Armonía distinta». Reutilizar la similitud de título que ya tiene `repertorio.py`.
5. **Pantalla de decisión** en Revisar: dejar la base / tomar el nuevo / editar. Actualiza el tema, no crea otro.
6. **Migrar los 3 libros de FOLKLORE** a la base, dejando los archivos viejos en `_viejo/` y conservando los recortes de `_revisar/` aparte.
7. **Tests** de cada pieza (título normalizado, alineación con longitudes distintas, migración idempotente) y `LEEME.md` del extractor.

### Paso 5 — Cerrar lo que quedó «construido pero no medido» (cuando Juan tenga la clave)
- Cargar la clave de OpenRouter y correr `benchmark/preguntas.json` (12 preguntas); anotar cuántas responde bien y si alguna inventa. Resultado a `plan_importador.md`.
- Decidir qué se hace con el 39 % del Real Book manuscrito que no está en el repertorio: (a) modelo de visión vía OpenRouter solo en esas páginas (implica enviar imágenes de libros a un tercero: decisión de privacidad de Juan), (b) transcripción manual por Revisar, (c) ampliar el repertorio.

### Paso 6 — Contenido del motor (sesiones dedicadas, con Juan y NotebookLM)
Orden sugerido, por valor y por dependencias:
1. Prompts 8 → 11 de `import_notebooklm.md` (funciones tonales, tensiones/avoid notes, interpolación, préstamos): alimentan directamente la app de niveles y el comparador acorde↔escala.
2. Verificación de escalas exóticas y alias entre tradiciones (Prompts 1-2); dominantes secundarios en menor (Prompt 3). Cuando cada una quede verificada, anotar en `bitacora.md` y sacar el cartel «pendiente de fuente» del Catálogo.
3. `plan_niveles.md` §10: arrancar por los **escalones intermedios** de las tablas y los **pesos del score**, probando con «Juju» vs «Autumn Leaves» como control; luego el banco de preguntas generado desde las tablas.
4. Decisiones D1 (notación del cifrado) y D7 (tiempo del acorde) de `GUIA_MOTOR.md`: **D1 se cierra antes o junto con el Paso 4**, porque la clave del cifrado de la base depende de ella; reemplazar la tabla provisoria por `calidades.json`.
5. Re-sincronizar `diagramas-mastil.js` de `JNGUITARRA_V2` (40→50 escalas, 13→26 acordes) o dejar claro en la bitácora que no se hace todavía.

## 4. Qué haría primero

Pasos **1, 2 y 3** (respaldo en git, docs al día, repertorio dentro del repo): son baratos, no cambian comportamiento y
reducen el riesgo de perder trabajo. Después el **Paso 4.1 (papel)**: la decisión de cómo comparar temas de distinta
longitud es lo que bloquea todo lo demás de la base, y conviene que Juan la vea antes de escribir código.
Así se recorre la ruta crítica del MVP (§2): A → B → C → D → E.

## 5. Reglas que se mantienen

Nada de sobreingenierizar · los PDFs fuente no se tocan ni se copian · nada entra a `data/` sin revisión y fuente
citada · lo dudoso se marca, no se adivina · tests antes de decir que funciona.
