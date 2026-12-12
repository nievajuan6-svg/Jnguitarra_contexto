# MOTOR/ — el centro de la empresa: teoría que calcula + biblioteca que explica (desde el 2026-11-08)

**UN SOLO MOTOR (Juan, 2026-11-23): antes de tocar teoría leé `MOTOR/NORMA_DEL_MOTOR.md`.** Nada de «motores hijos»: todo se lee del motor madre y lo que falta se agrega ahí.

**El «cerebro» de Juan (visor Libro grande + IA local Ollama + libros en JSON): leé `docs/CEREBRO_LIBRO_GRANDE_ESTADO.md`** (qué quiere, reglas, qué está hecho, pendientes). Regla: lo que Juan lee va dentro del visor, nunca `.md` sueltos.

**Pedido de Juan:** un solo lugar para todo lo del motor teórico: «de ahí sale todo», y sus videos, libros y alumnos lo van alimentando. Antes era `TECNOLOGIA/APPS/MOTOR_TEORIA` (ver la sección vieja más abajo). Repo git propio (con la historia que traía de APPS). Plan: `../DIRECCION/PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` → «El motor teórico como centro».

## Qué hay (un archivo, un lugar)
| Carpeta | Qué es | Regla |
|---|---|---|
| `motor-teoria-musical.md` + `data/` | **La teoría que CALCULA:** notas, intervalos, 50 escalas, 26 acordes, armonía, progresiones, casos de control (§14). Las apps y juegos leen `data/*.json` | **Impoluto:** nada entra sin fuente anotada y doble revisión de Juan («revisado») |
| `biblioteca/` | **La bóveda de Obsidian que EXPLICA**, en la voz de Juan: conceptos, canciones, clases, método, dudas, notas y acordes | Fichas `.md` con propiedades y enlaces `[[...]]`. Las de notas y acordes las genera el motor; las demás las aprueba Juan. Ver `biblioteca/LEEME.md` |
| `canon/` | **El canon vivo de Juan** (cómo enseña; **no es una verdad estricta**, cambia y muta): `vivo/` (lo que Claude lee: filosofía, notación, sistemas, herramientas de guion, molde de curso, perfiles, notas de sesiones, registro de cambios, comparación), `fuentes/` (guías, núcleos, temáticas y la referencia del curso OPI 2.0) y `archivo/` (el CANON estático de junio: ya no manda). Entrada: `canon/LEEME.md`. Se actualiza con `/aprenderdemi` | Lo confirmado lo decide Juan; lo propuesto se usa avisando |
| `datos/` | **Las fuentes** (materia prima) y lo que producen los extractores | Ver abajo |
| `herramientas/` | **Los extractores y herramientas de trabajo:** `lector-partituras/` (= el **extractor de cifrados**: PDF → acordes por compás → revisor → repertorio), `importador-ocr/`, `generadordeacordes/`, `verificacion-quint/`, **`notas-gemini/`** (notas de Gemini → Markdown anonimizado y categorizado) y **`pdf-a-markdown/`** (PDF → Markdown, un archivo por PDF; OCR local para escaneados) | Cada una con su `CLAUDE.md`. Proponen; Juan aprueba |
| `docs/` | Planes (`planes/`), contrato de datos (`contrato/`), bitácora, decisiones | — |

**`datos/` por dentro:**
- **Las fuentes pesadas ya no viven acá:** se mudaron a `../TRABAJO/` (17/11/2026): `LIBROS/` (incluye `nuevos/`), `CANCIONEROS/` (folklore, jazz, tango; lo que lee el extractor de cifrados), `MATERIAL/` (material de clases: teoricos, canciones, ritmo, ejercicios, guias, diagramas, partituras-sibelius, documentos, imagenes; `_revisar/` = imágenes de WhatsApp sin clasificar), `PIZARRONES/`, `TRANSCRIPCIONES/` (`CLASES/`, `GEMINI_HISTORICO/`). Ninguna va a git. Los programas de `herramientas/pdf-a-markdown/` y `notas-gemini/` ya leen de ahí.
- `repertorio/`: temas ya revisados (jazz `temas-v1.json`, folklore `temas-folklore-v2.json`).
- `importados/` e `insumos-notebooklm/`: **borradores** que esperan revisión. `indice-pdfs/`: índice de los PDF.

**Lo que NO vive acá (y por qué):**
- El libro de Juan como producto: `TRABAJO/MI_LIBRO/` (se vende; el PDF **no se toca**). **Pero su contenido es fuente del motor** (decisión de Juan, 2026-11-08): se convierte a Markdown en `datos/importados/libros-md/` (V2 vigente por OCR + V1 anterior) y alimenta la biblioteca como parte de su canon pedagógico.
- Las transcripciones del flujo de video: siguen en `../MARKETING/EDITOR_IA` (`reels/trabajo/`, `CRUDOS/<curso>/`), porque las herramientas de video las usan ahí. **A futuro:** su casa oficial pasa a ser `TRABAJO/TRANSCRIPCIONES/<curso>/` cuando se adapten esas herramientas.
- El código JavaScript que ejecuta la teoría en las apps y la web: `../TECNOLOGIA/APPS/_comun/motor/` (lo publican las apps).

## El flujo
```
FUENTES (datos/) ─► EXTRACTORES (herramientas/) ─► BORRADORES (datos/importados, insumos) ─► JUAN REVISA ─┬─► data/ (exacto)
                                                                                                         └─► biblioteca/ (explica)
SALIDAS: apps y juegos · cursos y guiones · tests y evaluaciones · gráficos del Mástil · Mini-Juan · MCP · web
RETROALIMENTACIÓN: clases nuevas (transcripciones), dudas de alumnos (sin nombres), métricas → vuelven a FUENTES
```
**A futuro:** `herramientas/conceptos/` (extractor de conceptos de armonía: transcripción o libro → fichas propuestas con su cita) y `herramientas/generadores/` (fichas de notas y acordes, preguntas de test). Mismo patrón que el lector de cifrados: la máquina propone, Juan aprueba.

## Cómo se trabaja una temática (regla de Juan, 10/11/2026)
Cuando Juan pide algo de una temática musical, **se parte del árbol de fichas** (`biblioteca/conceptos/`: dos árboles, Folclore/LEMPA y Jazz/Berklee, con los pilares Teoría, Audiopercepción, Técnica y Ensamble que se estudian a la vez), no de una búsqueda suelta por las carpetas. La herramienta `herramientas/visor-arboles/consultar.mjs` arma el **expediente** (la ficha, en qué se apoya y qué se apoya en ella, pilares sin cubrir, material con rutas reales, huecos); los comandos `/motor <tema>` y `/curso <tema>` la usan. Las fichas están en borrador y el «dominio» de cada una lo confirma Juan.

## Reglas de esta área
- **Lo que Juan lee vive DENTRO del visor, no en archivos sueltos (Juan, 2026-11-28).** Nada de `.md` ni propuestas «para que Juan lea»: se muestra en `visor-arboles.html`, ordenado y cómodo. Los `.md` son solo para Claude. **Las fichas del visor:** al buscar un concepto (p. ej. «Tríadas») aparece su familia: primero la ficha del concepto con el **texto textual de la fuente** (citado y copiado en la app, no un link), después las fichas relacionadas (como notas de Obsidian) y todo ordenado por temática. Los libros (Okazaki, Ted Greene…) se incorporan al visor como un «libro grande» con índice y filtros; sus textos y traducciones viven en los datos del libro (`okazaki-textos.json`, `ted-greene/textos.json`), no en archivos aparte.
Son las que ya rigen y están escritas en esta ficha y en `biblioteca/LEEME.md`, juntas acá:
- **`data/` y `motor-teoria-musical.md` son impolutos:** nada entra sin la fuente anotada y el revisión de Juan (doble revisión). Lo que no pasó ese control queda en borrador (`datos/importados/`, `datos/insumos-notebooklm/`) o en `docs/bitacora.md`.
- **Las máquinas proponen, Juan aprueba:** los extractores y generadores escriben borradores, nunca directo en `data/` ni en `biblioteca/`.
- **Biblioteca:** las fichas de `notas-y-acordes/` las genera el motor y no se escriben a mano. Las demás las aprueba Juan. En `dudas/` no van nombres de alumnos.
- Si una app necesita algo que el motor no tiene, lo pide acá: no lo inventa en su código.
- **Repo (2026-11-15):** los originales pesados (PDF, `.sib`, `.xml`, imágenes, videos) no van a git; **sí van** las conversiones a `.md`/`.json`/`.py` (`datos/importados/libros-md/`, cancioneros en `.md`, `biblioteca/`, `canon/` con sus originales chicos). No van las transcripciones de clases ni `notas-gemini/`.
- **Regla de Juan (15/11/2026, «sí o sí»): toda fuente que use el motor tiene que terminar en formato `.md`, `.json` o `.py`** (texto que se puede leer y alimentar). Todo lo que hoy esté en PDF, partitura (`.sib`/`.xml`), imagen u otro formato se pasa de a poco y se anota qué falta: cancioneros (`TRABAJO/CANCIONEROS/`, hoy 30 de 130 PDF a texto), `TRABAJO/LIBROS/`, `TRABAJO/LIBROS/nuevos/` y `TRABAJO/MATERIAL/`. Cada conversión queda como borrador hasta que Juan la aprueba, y el original sigue en su lugar (no se borra).

## Proyectos y dónde retomarlos
- **Motor teórico:** `ESTADO.md` (del 13/10, hay que ponerlo al día) y `docs/bitacora.md` (ideas, decisiones y dudas de teoría).
- **Lector de partituras:** `herramientas/lector-partituras/ESTADO.md`.
- **Los 1.410 temas de jazz:** `docs/planes/plan_1410.md`.
- **Biblioteca:** `biblioteca/LEEME.md` (sigue el piloto: módulo 1 de Armonía).
- **Fichas por idea desde las clases de Gemini y los libros** (esconder las sesiones, fichas por concepto/tipo/tema con mapas y filtros): `docs/planes/PLAN_FICHAS_DESDE_CLASES_Y_LIBROS.md` (acordado con Juan el 2026-11-08, sin construir).
- Resumen de la empresa: `../memory.md`.

## Herramientas de esta área
Ver `../HERRAMIENTAS.md` (sección MOTOR). Python con el `.venv` de esta carpeta (trae pymupdf).

## Cómo probar
- Teoría: casos de control de `motor-teoria-musical.md` §14.
- Apps que leen `data/`: `../TECNOLOGIA/APPS` (Triadfall: `node Juegos/triadfall/pruebas/logica.test.mjs`; servidor de apps: `node servidor-apps.mjs` → http://localhost:4200).

Siguiente ficha: `biblioteca/LEEME.md` (cómo se usa la bóveda) · `docs/planes/` (planes vivos).

---

# (Sección anterior) MOTOR_TEORIA/ — motor de teoría musical exportado

## Qué es

El **sistema de teoría musical** para desarrollar juegos, apps y todo lo que Juan arme. Hoy es un artefacto de **documentación y datos**, no de código de ninguna app. Es el motor de teoría musical de QUINT (`CIRCULOS/src/music/`, hoy la carpeta `QUINT/`; el TypeScript original se perdió) explicado en prosa y pseudocódigo, más las tablas puras en JSON, para que otra persona (o una IA) pueda reimplementarlo en cualquier lenguaje o proyecto sin leer el TypeScript original.

Nace del pedido del usuario del 30/08/2026: reunir toda la teoría musical de QUINT en un solo lugar legible, para arrancar otras apps de música. Vivió primero adentro del repo de `CIRCULOS/` (`motor-teoria/`); se sacó de ahí y se subió a `APPS NUEVAS/MOTOR_TEORIA/` el mismo día, junto con `TONNETZ_PLANO/`, al confirmarse la arquitectura real del portfolio: cada app es un proyecto independiente, y este motor es el punto de referencia común entre todas — no solo un export de un solo repo.

## Quién lo usa

- **`CIRCULOS/` (QUINT)** — la fuente de verdad ejecutable. Este documento es una fotografía de su `src/music/`, no al revés: si hay una discrepancia, gana el código de QUINT.
- **`TONNETZ_PLANO/` (Plano)** — reimplementa desde acá las piezas que necesita (notas, intervalos, escalas, acordes, identificación de acordes, campo armónico). Ver `TONNETZ_PLANO/claude_tonnetz2d.md`, "Cómo se monta sobre el motor exportado".
- **`JAZZ_MACHETE_MODAL/` (Machete Modal)**, y cualquier app futura del portfolio que necesite teoría musical — mismo patrón: leer este documento y sus JSON, reimplementar lo que haga falta en el lenguaje/framework de esa app.

## Qué contiene

- **`motor-teoria-musical.md`** — el documento principal: modelo de notas, intervalos, escalas, acordes, armonía diatónica, dominantes secundarios/sustitutos, identificación de acordes, el anillo generativo, armonía negativa, la rueda del Modulador, el Tonnetz con transformaciones neo-riemannianas, progresiones funcionales, y un set de casos de control verificados (Sección 14 — el "golden set" contra el que probar cualquier reimplementación).
- **`data/*.json`** — las tablas puras, para copiar/pegar sin transcribir a mano: `intervals.json`, `scale-catalog.json`, `chord-formulas.json`, `chord-shapes.json`, `progression-grammar.json`, `top-progressions.json`. Cada uno trae su propio `_readme` explicando el formato.
- **`plan_motor.md`** — plan unificado de fases del motor (M1-M9).
- **`plan_niveles.md`** — plan del framework de niveles del alumno (inicial/
  intermedio/avanzado): tablas de competencias por eje, score de complejidad de
  canción, comparador acorde↔escala (inside/outside), banco de preguntas y el
  método pedagógico propio de Juan. Abierto el 18/09/2026. **Igual que el resto del
  motor, no pertenece a ninguna app puntual** — la app de diagnóstico de nivel que
  está en desarrollo lo va a consumir, pero no es dueña de esto.
- **`import_notebooklm.md`** — manual y prompts listos para pedirle tablas citadas a
  NotebookLM (los libros de teoría/pedagogía que Juan tiene cargados como fuente) y
  hacerlas entrar al motor sin romper la regla de fuentes.
- **`datos/insumos-notebooklm/`** — carpeta de borradores: las respuestas de NotebookLM ya
  corridas (Markdown tal como las exportó), antes de la revisión humana que decide
  qué entra al motor. No es una carpeta de datos oficiales.
- **`herramientas/verificacion-quint/`** — la pantalla «Verificación» de QUINT (14 tablas para comprobar la teoría contra las referencias), exportada el 29/09/2026 desde `CIRCULOS/src/debug/` a pedido de Juan: esa tabla vive solo acá, ya no en QUINT. **Es código React de otra app** guardado para la app del motor teórico en armado (depende de `CIRCULOS/src/music` y `diagram`; ver su `README.md`), no parte del motor documentado — la única excepción a «solo Markdown y JSON» de abajo.
- **`data/triadas-juego.json`** (14/10/2026) — las tríadas que usa el juego `Juegos/triadfall/`. Por pedido de Juan, **este motor es la fuente de verdad de la teoría del juego**: el juego solo lee este archivo (con `fetch`) y nunca define tríadas, escalas ni ortografía propias. Los niveles futuros (sostenidos como alternativa, tonalidades menores, escalas, aumentadas) se agregan **acá**, no en el código del juego. Hoy trae las **12 tonalidades mayores del círculo de quintas** (nivel fácil; Do♭, Sol♭ y Re♭ con bemoles), **generadas** con `Juegos/triadfall/pruebas/generar-tonalidades.mjs` aplicando §3 y §6 y verificadas contra una lista de libro escrita a mano; **borrador pendiente de revisión de Juan**. Ver `../docs/decisiones/`.
- **`data/estructuras-por-grados.json`** (04/12/2026, **definitivo por decisión de Juan**: no lo revisa, si algo está mal lo detecta usándolo) — todas las estructuras de 2 a 7 notas por grados de una escala de 7 notas (clusters de la clase de Juan: T357, T47…): 120 grupos y 13.692 órdenes (permutaciones) con sus inversiones. Generado con `herramientas/generadores/generar_estructuras.py`; las apps lo leen con `fetch` (cómo usarlo: campo `comoUsar` del archivo).
- **`bitacora.md`** — registro de ideas de mejora, decisiones de nombres/grafía y pendientes de verificación académica del motor (no un changelog de lo ya implementado). Creado el 17/09/2026 a partir de `JNGUITARRA_V2/docs/plan_motor.md`.

## Estructura de carpetas (reordenada el 13/10/2026; antes → ahora en `../docs/RENOMBRES.md`)

La carpeta conserva su nombre. Por dentro hay tres familias:

- **La teoría (raíz y `data/`)** — `CLAUDE.md`, `ESTADO.md`, `motor-teoria-musical.md` y `data/` (los JSON del motor: hoy 50 escalas y 26 acordes).
- **`docs/`** — `planes/` (`plan_motor.md`, `plan_niveles.md`, `plan_1410.md`), `contrato/` (`GUIA_MOTOR.md`, `loquenececitanlasherramientas.md`, `formato_tema_v2.md`), `cerrados/` (solo consulta: `plan_importador.md`, `plan_extractor.md`, `pendientesultimasesion.md`), `bitacora.md`, `import_notebooklm.md`. Los planes vivos son `docs/planes/plan_proximospasos.md` (**el del importador**) y `docs/planes/plan_extractorclaude.md` (el del lector con Claude); `plan_extractor_motor_propio.md` es el enfoque anterior del lector. `docs/archivo/` guarda lo superado (`INSTRUCCIONES_extractor_y_avatar_motor_teorico.md`, el esquema v0.1 de Autumn Leaves).
- **`datos/`** — materia prima y resultados: `repertorio/` (los 1.410 temas de jazz, `temas-v1.json`, y `temas-folklore-v2.json` cuando se exporta), `importados/` (salida del importador: borradores), `insumos-notebooklm/` (borradores de NotebookLM), `libros/` (PDF de trabajo, **fuera de Git**), `indice-pdfs/`.
- **`herramientas/`** — código de trabajo con su propio `CLAUDE.md`:
  - `importador-ocr/` — el importador (desde el 30/09/2026): servidor local en Python y página HTML con siete pestañas. Se abre con `iniciar.bat`; guía en su `LEEME.md`. Código propio, no parte del motor documentado. `_archivo/` guarda el script viejo de Ollama y restos.
  - `lector-partituras/` — PDF de partituras → JSON de armonía leído por Claude → SVG editable; incluye el revisor (`editor/`), el exportador (`exportar.mjs`) y `nucleo/` (el conversor JSON→SVG). Guía en `TUTORIAL_PASO_A_PASO.md`.
  - `verificacion-quint/` — código React de QUINT guardado para la app del motor teórico en armado; `notas_guitarra.webp`.

Las referencias entre documentos viejos siguen nombrando las rutas anteriores; `../docs/RENOMBRES.md` las traduce.

## Qué NO le corresponde

- **Sí lo pueden usar directamente** los juegos, apps y proyectos de Juan (decisión del 14/10/2026, ver `../docs/decisiones/ADR-003-teoria-de-triadfall-en-motor-teoria.md`): leen sus datos (`data/*.json`) o reimplementan su lógica; lo que no hacen es definir teoría propia aparte. La regla anterior («no lo importa ningún módulo») quedó sin efecto.
- **El motor en sí (`motor-teoria-musical.md` y `data/`) hoy es Markdown y JSON estático.** El código que hay en la carpeta (`herramientas/importador-ocr/`, `herramientas/verificacion-quint/`) es herramienta de trabajo aparte, no motor.
- **El motor es impoluto: no se modifica así nomás.** Nada entra a `data/` ni al documento principal sin estar **revisado**: fuente anotada (autor citado), verificado contra los casos de control de §14 y revisado dos veces por una persona (misma exigencia que la regla de fuentes de `docs/planes/plan_motor.md` §2). Lo que no pasó ese control queda en borrador (`datos/importados/`, `datos/insumos-notebooklm/`) o en `docs/bitacora.md`. Una app que necesita algo que el motor no tiene lo pide acá; no lo inventa en su código.
- **Nada de lo importado entra al motor sin revisión.** El importador produce borradores (`datos/importados/`); pasarlos a `data/` sigue la regla de fuentes de `docs/planes/plan_motor.md` §2.
- **No documenta el diagrama ni la UI de ninguna app.** Es teoría pura — lo que en QUINT vive en `music/`, no lo que vive en `diagram/` o `components/`.

## Cómo se mantiene

Es un **snapshot manual**, no generado automáticamente (consistente con "nunca sobreingenierizar", regla del `CLAUDE.md` de QUINT). Los JSON de `data/` se generaron con un script puntual que importó `CIRCULOS/src/music/` directamente (Node 24, ejecución nativa de TS) para no transcribir a mano — el script no quedó guardado en ningún repo, fue un paso de una sola vez, igual que `scripts/progresiones-a-json.mjs` de QUINT.

**Ahora que varios proyectos dependen de este snapshot**, mantenerlo al día importa más que antes: si `CIRCULOS/src/music/` cambia de forma que afecte alguna fórmula, tabla o caso de control documentado acá, quien lo note actualiza este documento a mano — contrastando contra el código de QUINT y contra `CIRCULOS/tests/music.test.ts` — y avisa (o revisa) si alguna app que ya reimplementó algo desde acá (hoy, potencialmente `TONNETZ_PLANO/`) necesita re-sincronizarse. No hay ningún mecanismo automático que los mantenga sincronizados solos.

**Caso concreto ya anotado** (ver `TONNETZ_PLANO/plan_tonnetz2d.md`, Fase T2D-1): cuando Plano necesite un acorde o una escala que QUINT todavía no tiene (por ejemplo, `sus2` o las escalas pentatónicas/blues/húngaras que pide su lámina de referencia), la fórmula se verifica una sola vez, se suma primero a `CIRCULOS/src/music/`, y recién después se re-sincroniza acá — nunca al revés, y nunca en un solo lugar.

Snapshot de referencia original: commit `1a709bb` de `CIRCULOS/` ("Fase 10 (Modos) + revision general"), 30/08/2026.

**Actualización 14/09/2026** (pedido de Juan, vía `JNGUITARRA_V2/docs/plan_diagramasmastil2.md`):
se resincronizó `data/` contra el código real de `CIRCULOS/` y se corrigieron dos
desfasajes encontrados al comparar.
1. `scale-catalog.json` no tenía pentatónica mayor, pentatónica menor, blues ni
   cromática — tampoco las tenía `CIRCULOS/src/music/`. Se sumaron primero al código de
   QUINT (`src/music/collections/catalog/pentatonicBlues.ts`, verificadas sin triple
   alteración en las 12 tónicas, `npm test` en verde), y recién después al snapshot: 40 →
   44 escalas.
2. `chord-formulas.json` tenía 13 acordes; `motor-teoria-musical.md` §5 y
   `CIRCULOS/src/music/collections/fourNoteChords.ts` ya documentaban/tenían 16 (faltaban
   `mMaj7`, `m7b5`, `maj7#5` solo en este JSON). Se corrigió el snapshot para que coincida
   con el código real — acá no hizo falta tocar QUINT, ya los tenía.

**Pendiente de re-sincronizar**: `JNGUITARRA_V2/public/herramientas/diagramas-mastil.js`
(`CATALOGO_ESCALAS`/`CATALOGO_ACORDES`) copió este snapshot cuando tenía 40 escalas y 13
acordes — sigue con esos números hasta que se ejecute la fase correspondiente de
`plan_diagramasmastil2.md` (Fase 4 o una fase nueva) que copie las 4 escalas y los 3
acordes agregados hoy.

**Actualización 09/10/2026** (regla de Juan, bug de QUINT «Do Mi Sol# decía Do b13»): se escribió en `motor-teoria-musical.md` la regla de **nombrar un conjunto de notas ya escrito** (§8, por letra, dentro de la octava; 9/11/13 solo sobre la octava; jerarquía de lecturas) y los casos de control §14.14. Como el código fuente de QUINT se perdió (hoy solo existe `CIRCULOS/recuperado/`), la implementación de referencia es `CIRCULOS/recuperado/nombreAcorde.mjs`. Pendiente de alinear: el nombrador de `diagramas-mastil.js` (ver `docs/bitacora.md`).
