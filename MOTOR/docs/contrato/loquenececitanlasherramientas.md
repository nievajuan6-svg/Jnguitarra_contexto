# Lo que necesitan las herramientas del motor de teoría

> **Estado: 🟡 borrador para revisión de Juan — 01/10/2026.** Documento de requerimientos: qué datos de teoría
> usan hoy las herramientas, qué les falta y en qué formato se quiere que el motor los entregue para importarlos con
> una skill. Nace de las respuestas de Juan del 01/10/2026 (alcance, formato, origen de los temas, chequeos).
>
> **Compañero:** `GUIA_MOTOR.md` (contrato: comportamiento actual con ejemplos ejecutados, esquemas por archivo, protocolo de entrega, decisiones D1–D14). Se llevan los dos al repo del motor.
>
> **Convención.** **[V]** = verificado en el repo hoy (leí el código o corrí Node). **[S]** = supuesto o propuesta mía,
> a confirmar. **[D]** = decisión de Juan pendiente. Nada de lo marcado [S] o [D] es una regla todavía.
>
> **Sobre este archivo.** Es una foto, y **va a crecer**: Juan va a sumar funciones. La §9 explica cómo pedir una
> capacidad nueva sin rehacer el documento.

---

## 0. Resumen en una pantalla

1. **Hoy ninguna herramienta toma nada del motor en forma automática.** [V] Cada una tiene su propia copia, hecha a mano,
   de lo que necesita (§2). No hay script, ni skill, ni test que avise si se desincronizan.
2. **Ya se desincronizaron.** [V] `diagramas-mastil.js` tiene 46 escalas y el motor 50; Machete Modal usa 24 escalas y una tabla
   acorde → escala que **no existe en el motor** (§3).
3. **El motor es documentación + JSON** (`MOTOR/`), y la fuente ejecutable de verdad es **QUINT**
   (`APPS/CIRCULOS/src/music/`). Las apps **no lo llaman en caliente**: cada app reimplementa lo suyo y, cuando el motor
   cambia, una **skill de importación** por app regenera su copia (plan del motor, §6).
4. **Formato elegido por Juan:** **un JSON por catálogo** + una **skill que regenera el código** de la app + **tests de
   guardia** que fallan si algo no coincide (§6 y §7).
5. **Los temas nuevos vienen de PDF o imagen** (extractor local del motor, `plan_extractor.txt`), así que el formato de temas
   tiene que conservar lo que hoy se perdió: **barras de repetición, casillas de 1.ª y 2.ª vez, coda/segno, `%`, saltos de
   renglón y el tiempo del compás en que cae cada acorde** (§4.1 y §6.3).
6. **Lo que más falta**, en orden de impacto para las herramientas: (a) temas con estructura de hoja; (b) gramática del cifrado
   con ids y tres notaciones; (c) chord-scale con justificación y fuente; (d) notas a evitar y tensiones; (e) escalas con
   ids canónicos y verificación en 12 tónicas; (f) política de grafía; (g) grados con función armónica; (h) afinaciones,
   patrones y digitaciones; (i) ritmo y reparto de acordes por tiempos; (j) golden set compartido (§4 y §5).

---

## 1. El marco: cómo se conecta todo

```
 QUINT  (APPS/CIRCULOS/src/music/)          ← fuente de verdad EJECUTABLE
    │  snapshot manual (lo nuevo entra primero a QUINT, recién después al motor)
    ▼
 MOTOR_TEORIA  (MOTOR/)          ← documentación + data/*.json (+ golden set)
    │  ← NotebookLM / libros (borradores en datos/insumos-notebooklm/, con revisión humana)
    │  ← extractor de PDF/imagen (temas nuevos)
    ▼
 SKILL DE IMPORTACIÓN (una por app)          ← lee data/*.json, valida, muestra diferencias, regenera
    ▼
 APP  (hoy JNGUITARRA_V2)                    ← teoria-datos.js, escalas…, diagramas-mastil.js, tabla `temas`
    ▼
 TESTS DE GUARDIA + GOLDEN SET               ← fallan si la copia de la app no coincide con el motor
```

Reglas que ya existen y este documento respeta:

- **Sin dependencia en caliente** (`plan_motor.md` §6.1): ninguna app llama al motor al ejecutarse.
- **Lo nuevo entra primero a QUINT, después al snapshot, nunca al revés ni en un solo lugar** (`MOTOR_TEORIA/CLAUDE.md`).
- **Regla de fuentes:** nada de teoría de memoria; cada pieza nueva apunta a su fuente (`plan_motor.md` §2 y Capa 6).
- **Reglas del motor para la web** (`JNGUITARRA_V2/src/herramientas/REGLAS_MOTOR.md`, 10 reglas): una sola teoría compartida;
  el cifrado real es la fuente de verdad y lo demás se deriva; el formato de temas lo define el motor y se versiona; sin dato
  → `REVISION`; nunca dobles alteraciones; toda fuente anota su `origen`; todo cambio del motor corre el golden set.

---

## 2. Qué usa cada herramienta HOY

### 2.1 Machete Modal (JNGUITARRA_V2)

| # | Dato de teoría | Dónde vive hoy | Cuánto | De dónde salió | ¿Está en el motor? |
|---|---|---|---|---|---|
| 1 | **Gramática del cifrado**: sufijos iReal → nombre visible → sufijo del grado | `comun/teoria.js` · `CALIDADES` | 60 calidades (las 60 que tiene el corpus) | escrita a mano contra los 1.410 temas | **No.** El motor tiene 26 fórmulas de acorde y una gramática de grados de 170 tokens, pero no esta tabla |
| 2 | **Notas de cada calidad** (qué semitonos lleva `7b9`, `-^7`, `h7`…) | `comun/escalas.js` · `tonosDeCalidad` (lee el sufijo) | cubre las 60 | a mano | No (el motor define acordes por fórmula, no por sufijo iReal) |
| 3 | **Grados**: 12 semitonos → romano (`bII`, `#IV`…), cifras de inversión (`/3`) | `teoria.js` · `GRADOS`, `INTERVALOS` | 12 + 12 | a mano | Parcial (`romanToDegree` en `progression-grammar.json`) |
| 4 | **Grafía por tonalidad**: nombres con bemoles / sostenidos / neutros; armadura de cada mayor; nombres de menores | `teoria.js` · `NOMBRES`, `QUINTAS`, `NOMBRES_MENOR` | 12 × 3 | a mano | Parcial (políticas `literal` / `simplify` del motor) |
| 5 | **Solfeo** (Do Re Mi Fa Sol La Si con alteraciones) | `teoria.js` · `SOLFEO` | 7 | a mano | Sí, como nombre latino del motor [S: confirmar tabla] |
| 6 | **Política «nunca dobles alteraciones»**: enarmonía simple al transponer | `teoria.js` · `transponerCompases` | 1 regla | decisión 8 del plan | El motor tiene `simplify-when-extreme`; la app implementa su propia versión |
| 7 | **Catálogo de escalas** `[pasos de letra, semitonos]` por grado | `escalas.js` · `CATALOGO` | **24 escalas** (de las 46 de diagramas) | copiadas de `diagramas-mastil.js` | Sí (`scale-catalog.json`, 50), pero **copiadas a mano** |
| 8 | **Tabla acorde → escala** (chord-scale): principal + alternativas + desde + nota | `escalas.js` · `FAMILIAS`, `FAMILIA_DE` y 29 sugerencias | **20 familias**, 60 calidades mapeadas, 29 entradas | contenido de `scalesFor()` de la app vieja + **familias «propuesta» mías** marcadas en el archivo | **No** (Capa 3 del motor, pendiente: M4) |
| 9 | **Reglas de función** que cambian la principal | `escalas.js` · `escalasDelAcorde` | 3 reglas: mayor en la tónica → Jónico; dominante sobre ♭II ♭III ♭VI ♭VII → Lidio ♭7; menor sobre iii y vi → Eólico | app vieja | No |
| 10 | **Color del grado por tipo de acorde** (dominantes rojo, menores y disminuidos azul, resto verde) | `escalas.js` · `colorDeGrado` | 3 colores | **supuesto mío** [S] | No (¿o es función armónica T/S/D? ver §4.7) |
| 11 | **Mástil**: afinación estándar, 15 trastes, marcas, rótulos `I · 1 · Do · C` | `comun/mastil.js` | 1 afinación | de Diagramas de mástil | Parcial (afinaciones: no) |
| 12 | **Temas** (título, compositor, estilo, tonalidad, compás, tempo, cifrado real por compás, sección por compás) | tabla `temas` de Supabase, `formato_version = 1` | **1.410 temas**, 40.488 compases, 25 tonalidades, 18 estilos; compás 4/4 (1.301), 3/4 (99), 6/4 (6), 5/4 (3), 6/8 (1) | dataset iReal Pro «Jazz 1410» | Sí como **corpus** (`top-progressions.json`), pero **los temas en sí no** |
| 13 | **Reparto de acordes dentro del compás** | `hoja.js` (en partes iguales) | — | la fuente no trae ritmo | No (Capa 5, pendiente) |
| 14 | **Armado de renglones** (`Auto` por secciones: 4/5/6 compases; fijo 4/6/8) | `hoja.js` | — | regla de la hoja | **Falta el dato**: los temas v1 no guardan cómo se escribieron (§4.1) |

Lo que **no** es teoría del motor y se queda en la app: el reparto al azar de «Escalas sugeridas» (la principal pesa el doble,
una de cada tres veces lleva una segunda), los colores de la interfaz, el zoom, el PNG y la impresión.

### 2.2 Diagramas de mástil (JNGUITARRA_V2)

| # | Dato | Dónde vive hoy | Cuánto | ¿En el motor? |
|---|---|---|---|---|
| 1 | Catálogo de escalas | `diagramas-mastil.js` · `CATALOGO_ESCALAS` | **46** (motor: 50; faltan Húngara mayor, Húngara menor, Enigmática, Kumoi) [V] | Sí, desactualizada |
| 2 | Catálogo de acordes (fórmulas con extensiones `pasos ≥ 7`) | `CATALOGO_ACORDES` | **26** (= motor: 26) [V] | Sí, al día |
| 3 | Instrumentos y afinaciones (guitarra estándar, Drop D, DADGAD; bajo 4, bajo 5, ukulele; `midi` de cada cuerda) | `AFINACION_ESTANDAR` y tablas de instrumentos | 3 afinaciones de guitarra + 3 instrumentos | **No** |
| 4 | Nombres de nota (sostenidos) y preferencia de alteración | `NOMBRES_NOTAS`, `preferirSostenidos` | 12 | Parcial |
| 5 | Numerales romanos y árabes de un grado, calidad de la tríada por grado de una escala | `numeralRomano`, `numeralArabigo`, `alteracionVsMayor`, `calidadesDeEscala` | reglas | Sí (campo armónico) |
| 6 | **Nombre de un acorde a partir de sus notas** (analizador) y **qué escalas/acordes contienen las notas marcadas** | `simboloAcorde`, `calcularPosibles` | reglas | Parcial (`identifyChord`, `chord-shapes.json`) |
| 7 | **Posiciones y patrones** (notas por cuerda, ventanas de posición) | `sectorPorCuerda`, `sectorVertical`, `calcularSectores` | patrones 2/3/4 notas por cuerda | **No** |
| 8 | **Formas CAGED de tríada** | `FORMAS_CAGED`, `generarFormaCaged` | 5 familias | **No** (`chord-shapes.json` identifica acordes por forma; no da digitaciones) |
| 9 | Transformaciones neo-riemannianas (P/L/R) y Tonnetz | `transformacionPLR` y modo Tonnetz (deshabilitado) | 3 transformaciones | Sí (Capa 2 del motor) |

Origen declarado en el propio archivo: *«reimplementado desde MOTOR»*, copiado cuando el snapshot tenía 40 escalas y
13 acordes; después se sumaron a mano pentatónicas, blues, cromática, bebop y los acordes extendidos.

### 2.3 Diagramas de acordes  **[D: confirmar qué es]**

[S] Hoy no existe una herramienta aparte con ese nombre: lo más cercano es el **modo Acordes de Diagramas de mástil** (genera
acordes y arpegios por fórmula y formas CAGED de tríada). Una herramienta de diagramas de acordes necesitaría del motor:

- **Voicings / digitaciones**: por acorde y por afinación, qué cuerdas suenan, en qué traste, con qué dedo, si lleva cejilla,
  cuáles son mudas y cuáles al aire.
- **Nombre y familia** del acorde (las mismas 60 calidades que el cifrado), inversiones y bajo.
- **Posición sobre el mástil** (rango de trastes) y **dificultad** (pedagógica; ver `plan_niveles.md`).
- **Acordes de una tonalidad o de una progresión** (campo armónico, dominantes secundarios).

Nada de esto está hoy en el motor: `chord-shapes.json` sirve para **identificar** un acorde a partir de una forma, no para
dibujarlo. Formato propuesto en §6.2 (`digitaciones.json`).

### 2.4 QUINT (APPS/CIRCULOS)

QUINT **es la fuente**, no un consumidor: su `src/music/` tiene `notes/`, `intervals/`, `collections/` (escalas —40 en el catálogo,
más pentatónicas y blues sumadas el 14/09—, tríadas, 16 acordes de cuatro notas, tonalidades, identificación y símbolo de
acorde), `generator/` (anillo generativo), `harmony/` (campo armónico, grados, dominantes secundarios —solo mayor—,
sustitutos tritonales, armonía negativa, 24 ejes) y `progressions/`. En V2 se sirve como app estática (`public/apps/quint`).

Lo que QUINT necesitaría del motor en adelante:
- Las **escalas y acordes nuevos** (por la regla, entran primero a su código). [S] **Verificar** si las 6 escalas sumadas el
  29/09 (Bebop mayor y dominante, Húngara mayor y menor, Enigmática, Kumoi) ya están en `src/music/`.
- Si quiere mostrar teoría aplicada: la **tabla chord-scale**, las **notas a evitar** y los **dominantes secundarios en menor**.
- La **verificación** de 14 tablas ya se mudó a `MOTOR_TEORIA/herramientas/verificacion-quint/`.

### 2.5 Otras herramientas, presentes y futuras

| Herramienta | Qué usa / necesitaría del motor |
|---|---|
| **Bombo legüero** (V2, hoy) | **Ritmo**: 5 géneros (vidala, chacarera, zamba, cueca, chaya), cada uno con compás, patrón de 12 celdas y BPM mínimo/máximo/por defecto. Hoy es una tabla propia dentro de `bombo.js`. Es el caso de verificación previsto para la **Capa 5 (ritmo)** |
| **Hojas de arreglos** (V2, hoy) | No usa catálogos: la tonalidad y el resto de los datos son texto libre. Futuro [S]: autocompletar tonalidad y acordes con el mismo parser |
| **TONNETZ_PLANO (Plano)** | Notas, intervalos, escalas, acordes, identificación y campo armónico (reimplementa desde el motor). [S] No lo revisé en esta sesión: hay que comprobar qué escalas y acordes nuevos del motor le faltan |
| **App de diagnóstico de nivel** (`plan_niveles.md`) | Tablas de competencias por eje, **score de complejidad de una canción**, **comparador acorde ↔ escala (inside/outside)**, banco de preguntas. Consume el motor; no es dueña de él |
| **Editor II V I** (próximo en Machete Modal) | Plantillas del corpus (`top-progressions.json`), buscador de progresiones, dominantes secundarios y sustitutos, escalas por acorde, un selector de tonalidad |
| **Reproductor con metrónomo** (pospuesto) | **Tiempo en el que cae cada acorde**, tempo, compás, casillas y repeticiones para saber el orden real de los compases |
| **Importador de temas** (skill) | Esquema de temas v2, validación y el informe de dry-run (§6.3 y §7) |

---

## 3. Desfasajes verificados hoy (01/10/2026)

| Desfasaje | Dónde | Por qué importa |
|---|---|---|
| Diagramas de mástil tiene **46** escalas y el motor **50**; faltan Húngara mayor, Húngara menor, Enigmática y Kumoi | `diagramas-mastil.js` ↔ `scale-catalog.json` | dos fuentes distintas para lo mismo |
| Machete Modal usa **24** escalas, copiadas a mano de Diagramas | `escalas.js` | al corregir una en un lado, el otro queda igual |
| La tabla **acorde → escala** de Machete (20 familias, 29 sugerencias) **no existe en el motor** | `escalas.js` ↔ Capa 3 pendiente | es teoría nueva que Juan va a ajustar: necesita casa única |
| El motor documenta **170** tokens de grado y la app vieja usaba **160** | `plan_motor.md` ↔ app vieja | se anotó en `plan_machetemodal.md` §8 |
| Los temas v1 están **desplegados**: sin repeticiones, casillas ni renglones (en «There Is No Greater Love» faltan 4 compases y las secciones salen 12/8/8 en vez de 8×4) | tabla `temas` | hoy no se puede dibujar la hoja como fue escrita |
| Diagramas de mástil ↔ motor: **26 acordes** en ambos (al día) | — | ejemplo de cómo debería estar todo |
| **Notación del cifrado**: la app usa iReal (`-`, `^`, `h`, `o`); el extractor del motor normaliza a americano (`-`→`m`, `^`→`maj`, `ø`→`m7b5`) | `plan_extractor.txt` Fase 4 ↔ `teoria.js` | hay que fijar cuál es la canónica y tener la conversión (§8, D1) |

---

## 4. Lo que falta, bloque por bloque

Cada bloque dice **qué herramienta lo necesita**, **qué hay hoy**, **qué falta** y **en qué JSON iría** (esquema en §6).

### 4.1 Temas con estructura de hoja  ⭐ lo más urgente

- **Lo necesitan:** Machete Modal (hoja, exportar), editor II V I, reproductor, app de niveles (score de complejidad).
- **Hoy:** cifrado real por compás + sección por compás, desplegado. [V]
- **Falta** (todo lo que se ve en un lead sheet y hoy se perdió):
  1. **Repeticiones:** `‖:` y `:‖` por compás (`repeticion_inicio`, `repeticion_fin`).
  2. **Casillas de 1.ª y 2.ª vez** (y 3.ª…): `casilla: 1 | 2 | null` y qué compases abarca cada una.
  3. **Símbolos de salto:** coda, segno, *D.C.*, *D.S.*, *al coda*, *fine*.
  4. **`%` de repetición de compás** (y `%%`) **como dato**, no derivado.
  5. **Saltos de renglón:** en qué compás empieza cada renglón, para que la hoja se vea como el original (4, 5 o 6 por renglón).
  6. **Barras dobles y final**, y el **tipo de barra de cada límite** (simple, doble, repetición, final).
  7. **Tiempo del compás en que cae cada acorde** (`tiempo_en_compas`; el extractor ya lo calcula en 4/4 como tiempo 1 o 3) y, mejor, la **duración** en tiempos.
  8. **Acordes entre paréntesis** (`(F7)`), **acordes alternativos** sobre la cifra principal, `N.C.`.
  9. **Cambios de compás y de tonalidad a mitad de tema.**
  10. **Forma** declarada (`AABA`) y **secciones** con sus límites.
  11. **Orden de ejecución** (el «desplegado»): **derivado por una función del motor**, no guardado, para que el tema se guarde *como se escribió* y se pueda derivar cómo se toca.
  12. **Procedencia:** archivo, página, versión del extractor, **confianza** por acorde y por barra, y un `estado` (`ok` / `revision`).
- **Formato:** `temas/<libro>.json` (§6.3), partiendo del JSON del extractor.

### 4.2 Gramática del cifrado de acordes

- **Lo necesitan:** Machete Modal, Diagramas (analizador), QUINT, Plano, app de niveles.
- **Hoy:** 60 calidades iReal en `teoria.js`; 26 fórmulas en el motor; gramática de grados de 170 tokens.
- **Falta:** una tabla **única** de calidades con, por cada una:
  - `id` canónico (sin tildes, `snake_case`: `dom7_b9`, `maj7_sharp11`…),
  - **tres escrituras**: iReal (`7b9`, `^7`, `h7`), americana (`7b9`, `maj7`, `m7b5`) y latina, **más una versión ASCII** (las fuentes manuscritas no traen `♭ ♯`) y otra con símbolos,
  - **fórmula** `[pasos, semitonos]` **y** lista de **tonos** (hoy `tonosDeCalidad` los deduce del texto),
  - **familia** (para chord-scale y para el color),
  - `menor: true/false` (qué se escribe en minúscula en el grado) y sufijo de grado,
  - reglas de **bajo** (`/3`), **paréntesis**, `omit`, `add`, `alt`.
- **Además:** las calidades que aparezcan en libros nuevos y hoy no se reconocen (hoy → `estado: revision`).
- **Formato:** `calidades.json`. **Anexo A** lista las 60 actuales.

### 4.3 Catálogo de escalas

- **Lo necesitan:** Machete, Diagramas, QUINT, Plano.
- **Hoy:** motor 50 (8 grupos); Diagramas 46; Machete 24.
- **Falta:**
  - `id` **canónico** por escala y `nombres[]` (técnico sin tilde, visible con tilde, alias) — ya decidido en `plan_motor.md` Capa 1; reemplaza los nombres sueltos («Jonico (mayor)», «Jónico», etc.).
  - **Modos de cada escala madre** con su nombre y `desde` (el «Menor melódica +1» de Machete es el modo 7).
  - Marca de **alias** (Messiaen 1 y 2 repiten otras escalas y no se cuentan dos veces al identificar).
  - **Fuente** y **estado de verificación** por escala (las «Exóticas» están sin verificar).
  - **Grupo/categoría** y **carácter** (mayor, menor, dominante, simétrica…) para filtrar en la interfaz.
- **Formato:** `escalas.json` (§6.2).

### 4.4 Chord-scale (qué escala va con qué acorde)  ⭐ teoría nueva que Juan va a ajustar

- **Lo necesitan:** Machete Modal (hoy), Diagramas (analizador), QUINT, app de niveles (comparador inside/outside).
- **Hoy:** tabla de 20 familias con 29 sugerencias dentro de `escalas.js`; no está en el motor.
- **Falta:**
  - La tabla **en el motor**, por **calidad de acorde** (no por familia abstracta): principal + alternativas, cada una con
    `escala` (id), `etiqueta` visible, `desde` (semitonos sobre la raíz donde *empieza* la escala), **nota/justificación** y **fuente**.
  - **Prioridad** o peso de cada alternativa (hoy la elección al azar da doble peso a la principal; es decisión de producto).
  - **Reglas de función** como datos: en qué grado de la tonalidad cambia la principal (hoy: tónica, dominante sustituto,
    iii/vi), **en mayor y en menor**, dominantes secundarios, sustitutos tritonales, acordes de paso.
  - **Reglas para tonalidad menor** (natural, armónica y melódica): hoy el motor las marca como fuera de alcance.
  - Las **familias «propuesta»** de hoy (mayor con ♯11, `7b9`, `7b13`, `7b9b13`, sus con ♭9/♭13, `h9`, `-b6`, `^7#5`, `sus`) **necesitan revisión y fuente**.
- **Formato:** `chord-scale.json` (§6.2). **Anexo B** lista las 20 familias actuales.

### 4.5 Notas a evitar, tensiones disponibles y notas del acorde

- **Lo necesitan:** Machete (plan §5 punto 6, hoy un «placeholder honesto»), Diagramas, app de niveles.
- **Hoy:** no existe. [V]
- **Falta**, por cada `(calidad, escala)`:
  - **notas del acorde** (tríada, séptima, guías: 3.ª y 7.ª),
  - **notas a evitar** (*avoid notes*) con el criterio usado (p. ej. semitono sobre una nota del acorde) **y su fuente**,
  - **tensiones disponibles** (9, 11, 13 con sus alteraciones) y cuáles son **características** de la escala,
  - **notas de paso** cromáticas (escalas bebop).
- **Formato:** dentro de `chord-scale.json` (campos `evitar`, `tensiones`, `caracteristicas`) o `tensiones.json` [D].

### 4.6 Grafía y enarmonía

- **Lo necesitan:** todas las que escriben notas.
- **Hoy:** cada app tiene su regla; Machete: por letra, enarmonía simple si sale doble alteración.
- **Falta (como datos):**
  - **Política de escritura** por contexto (`literal`, `simplify`, `simplify-when-extreme`) y cuál usa cada herramienta.
  - **Tabla de tonalidades**: para cada una de las 12 mayores y 12 menores, `armadura` (−7…+7), `preferencia` (bemoles / sostenidos / neutra), **nombre preferido** (p. ej. se evita `Reb menor`, se usa `Do# menor`), relativa, paralela, nombre en las tres notaciones.
  - **Glifos:** cuándo se escribe `b`/`#` y cuándo `♭`/`♯` (la letra manuscrita no trae los símbolos).
  - **Tónicas con doble alteración en 12 tónicas** por escala (chequeo C1, §5).
- **Formato:** `tonalidades.json` y `notas.json`.

### 4.7 Grados y función armónica

- **Lo necesitan:** Machete (fila de grados, colores), editor II V I, app de niveles, Plano.
- **Hoy:** el grado se **deriva** del cifrado real (romano en mayúscula/minúscula según calidad, bajo como cifra de inversión); el color por tipo de acorde es **supuesto mío**.
- **Falta:**
  - **Función armónica** por acorde en su tonalidad: tónica / subdominante / dominante, **dominantes secundarios** (`V7/V`), **sustitutos tritonales** (`subV7`), **intercambio modal**, acordes de paso (disminuidos), **en mayor y en menor**.
  - **Criterio de color:** si el color de los grados debe ser por **tipo de acorde** (hoy) o por **función** — [D].
  - **Cadencias nombradas** (ii-V-I, backdoor, turnaround, Coltrane changes, disminuido de paso…) como **transformaciones reutilizables** (Capa 4 del plan).
- **Formato:** `armonia.json` (función, secundarios, sustitutos, cadencias).

### 4.8 Instrumentos, posiciones y digitaciones

- **Lo necesitan:** Diagramas de mástil, diagramas de acordes, Machete (mástil de escalas), app de niveles.
- **Hoy:** afinaciones y patrones dentro de `diagramas-mastil.js`; CAGED de tríada.
- **Falta:**
  - **Afinaciones** como dato (nombre, cuerdas al aire en pitch class y en MIDI, instrumento): guitarra estándar, Drop D, DADGAD, open G/D…, bajo 4/5/6, ukulele, charango, cuatro, etc. [S]
  - **Patrones de escala**: *3 notas por cuerda* (7 posiciones), *CAGED*, pentatónicas en 5 cajas, **ventanas por posición** con su nombre.
  - **Digitaciones de acordes** (voicings) por acorde y afinación: `[traste por cuerda | null | 0]`, dedos, cejilla, dificultad (§2.3).
  - **Rango** de cada instrumento (trastes disponibles, nota más grave/aguda).
- **Formato:** `afinaciones.json`, `patrones.json`, `digitaciones.json`.

### 4.9 Ritmo y métrica (Capa 5, independiente del tono)

- **Lo necesitan:** reproductor, Machete (reparto de acordes por tiempos), Bombo, editor II V I.
- **Hoy:** el reparto en Machete es **en partes iguales** y avisa de los casos dudosos (4/4 con 3 acordes: 628 compases; 6/4 o 5/4 con 2).
- **Falta:**
  - **Compases** (2/4, 3/4, 4/4, 5/4, 6/4, 6/8, 12/8…) con sus **tiempos fuertes**, agrupación y **subdivisión**.
  - **Regla de reparto de acordes** por compás (qué tiempos ocupa cada acorde cuando la fuente no lo dice) — **dato del motor**, no de la hoja.
  - **Figuras y células rítmicas** (los 5 géneros folklóricos del Bombo como primera tabla): compás, patrón por celda, rango de BPM, BPM por defecto.
  - **Tempo**: por estilo (`Medium Swing`, `Ballad`…) un rango orientativo [S].
- **Formato:** `ritmos.json` y `compases.json`.

### 4.10 Corpus empírico

- **Lo necesitan:** editor II V I (plantillas y buscador), app de niveles.
- **Hoy:** `top-progressions.json` (334 progresiones de 25.480 patrones, de 1.410 standards), frecuencia de tonalidades, grados y familias. El modo «Progresiones» viejo de Machete se descartó; su función vive como idea para el editor.
- **Falta:** el corpus **en el formato de temas v2** (con estructura) y **consultable** (¿dónde aparece este patrón?), y **plantillas** de progresiones típicas (ii-V-I mayor y menor, turnarounds, rhythm changes, blues de 12).
- **Formato:** `progresiones.json` y `plantillas.json` [S].

### 4.11 Fuentes y canonicidad (Capa 6)

- **Hoy:** la regla existe; el catálogo de fuentes es prosa.
- **Falta:** un `fuentes.json` con un `id` por fuente (libro, artículo, autor, página, URL, nivel de canonicidad: máxima / alta / media-alta / advertencia) y que **cada dato de los demás archivos apunte a un `fuente_id`**.

### 4.12 Niveles y pedagogía

- **Hoy:** `plan_niveles.md` define competencias por eje, score de complejidad y banco de preguntas (abierto el 18/09).
- **Falta para las herramientas:** que la **complejidad de un tema** (acordes alterados, modulaciones, cambios de compás) y la **dificultad de una digitación o de una escala** sean **datos calculables** por el motor, para que las herramientas puedan filtrar por nivel.
- **Formato:** `niveles.json` [S], a definir cuando esa app arranque.

### 4.13 Cosas chicas que también faltan

- **Nombres visibles** con tilde y **ASCII** de cada escala/acorde en un solo lugar (hoy hay tres grafías: «Jonico», «Jónico», «Jónico (mayor)»).
- **Textos pedagógicos** cortos de cada escala y de cada sugerencia (hoy son el campo `nota`), con su fuente.
- **Versión del motor** y de cada archivo, y un `CHANGELOG` que diga qué cambió (las apps lo copian a su bitácora).

---

## 5. Chequeos de teoría que el motor tiene que pasar (y entregar)

Cada chequeo tiene un **criterio de aceptación**. Los marcados ✅ **ya existen como tests en V2** y hay que conservarlos.

### A. Nivel escala
| ID | Qué verifica | Criterio |
|---|---|---|
| C1 | **Cada escala en las 12 tónicas** se escribe por letra | ninguna nota sale con **triple** alteración; las usadas en chord-scale, tampoco con **doble** (enarmonía simple). ✅ parcial: V2 prueba «nunca dobles» con las 24 escalas de Machete sobre 12 raíces |
| C2 | **Fórmula ↔ nombre ↔ modo** | los 7 modos de cada escala madre (mayor, menor armónica/melódica, mayor armónica) salen de rotar la fórmula y coinciden con el catálogo; los simétricos no se cuentan dos veces |
| C3 | **Identificación** | dado un conjunto de notas, el motor lo identifica como la escala correcta (Fa# mayor, 7.º grado = Mi# dism. como caso de control) |
| C4 | **Fuente por escala** | toda escala tiene `fuente_id`; las «Exóticas» marcan `verificada: false` hasta la sesión de revisión |
| C5 | **Sin duplicados** | misma fórmula con dos `id` distintos sin ser alias → error |

### B. Nivel acorde y cifrado
| ID | Qué verifica | Criterio |
|---|---|---|
| C6 | **Ida y vuelta entre notaciones** | iReal ↔ americano ↔ latino ↔ ASCII, sobre todos los acordes distintos del corpus (hoy 60 calidades): `a → b → a` devuelve lo mismo |
| C7 | **Fórmula ↔ tonos ↔ calidad** | los tonos de cada calidad coinciden con los que se deducen del sufijo (hoy `tonosDeCalidad`) ✅ |
| C8 | **Acorde ↔ grado ↔ acorde** | en cualquier tonalidad, acorde → grado → acorde devuelve el original (incluido el bajo) ✅ parcial |
| C9 | **Cobertura del corpus** | el 100 % de los acordes de los temas importados se reconoce; lo que no, `estado: revision` y se informa ✅ (hoy 0 en revisión sobre 55.893) |

### C. Nivel chord-scale
| ID | Qué verifica | Criterio |
|---|---|---|
| C10 | **Contención** | la escala **principal** de cada calidad contiene **todas** las notas del acorde ✅ (hoy sobre los 55.893 acordes) |
| C11 | **Alternativas** | existen en el catálogo, no repiten a la principal y cada una tiene `nota` y `fuente` ✅ parcial |
| C12 | **Cobertura** | toda calidad del catálogo de cifrado tiene al menos una sugerencia ✅ |
| C13 | **Reglas de función** | en los grados donde la regla cambia la principal (tónica, dominante sustituto, iii, vi…), sigue cumpliéndose C10 |
| C14 | **Notas a evitar y tensiones** | las notas a evitar y las tensiones de cada `(calidad, escala)` son **subconjunto de la escala**, no coinciden entre sí y respetan el criterio declarado |

### D. Transposición y grafía
| ID | Qué verifica | Criterio |
|---|---|---|
| C15 | **Transposición** | el grado de cada acorde es invariante al transponer ✅ |
| C16 | **Sin dobles alteraciones** | todo tema a las 5 tonalidades con más bemoles, sin doble alteración y con el aviso de los cambios ✅ |
| C17 | **Armaduras y nombres de tonalidad** | las 24 tonalidades tienen armadura, preferencia y nombre; ninguna elige una menor «imposible» (Reb menor) |

### E. Nivel tema (los temas v2 que entran por la skill)
| ID | Qué verifica | Criterio |
|---|---|---|
| C18 | **Estructura** | `total_compases` = cantidad de compases; las secciones cubren todos y sin huecos |
| C19 | **Repeticiones** | cada `repeticion_inicio` tiene su `repeticion_fin`; las casillas son consecutivas (1 antes de 2) y caen dentro de una repetición; coda y segno vienen de a pares |
| C20 | **`%`** | nunca en el compás 1 ni en el primer compás de una sección; hereda los acordes del anterior |
| C21 | **Acordes por compás** | cantidad ≤ tiempos del compás; `tiempo_en_compas` ordenados y dentro del compás |
| C22 | **Desplegado** | el orden de ejecución que deriva el motor recorre todos los compases y termina |
| C23 | **Duplicados** | mismo título + compositor → se informa, no se duplica |

### F. Nivel golden set
| ID | Qué verifica | Criterio |
|---|---|---|
| C24 | **Golden compartido** | un `golden.json` de casos de control (entrada → salida esperada) que **corre la app** después de cada importación y falla si difiere; cada diferencia se explica (un cambio se acepta solo si era el propósito) |
| C25 | **Consistencia entre archivos** | todo `id` referenciado (escala en chord-scale, calidad en familia, fuente en escala) existe |
| C26 | **No adivinar** | lo que el motor no sabe queda como `revision` o `null`, nunca inventado |

*(Juan va a sumar más chequeos: cada uno entra a esta tabla con ID, criterio y si ya tiene test.)*

---

## 6. Formato de importación

### 6.1 Principios

- **Un JSON por catálogo** en `MOTOR/data/`, **UTF-8**, con `_readme` propio (como hoy) y un **`manifest.json`** que lista los archivos, su versión y su hash.
- **`id` canónico** en todo: minúsculas, sin tildes, `snake_case`, estable para siempre (un nombre visible puede cambiar; un id no).
- **Dos capas de nombre:** `id` (máquina) y `nombres` (`es` con tilde, `ascii`, `alias[]`).
- **Cada dato con `fuente_id`** y, si corresponde, `verificada` (true / false / null).
- **Versionado:** `motor_version` (global) y `formato` (del esquema); un cambio de formato sube `formato`.
- **Sin lógica en los JSON:** son datos. La lógica (parser, transposición) se queda en el código de cada app y se prueba con el golden set.
- **Orden estable** y sin campos que cambien en cada corrida (las diferencias tienen que ser legibles en git).

### 6.2 Los archivos

```
MOTOR/data/
  manifest.json          versión del motor, formato, hashes
  fuentes.json           catálogo de fuentes (Capa 6)
  notas.json             nombres de nota, armaduras, solfeo, glifos, políticas de escritura
  tonalidades.json       24 tonalidades: armadura, preferencia, nombres, relativa
  intervalos.json        (ya existe: intervals.json)
  calidades.json         gramática del cifrado: 3 notaciones + ASCII, fórmula, tonos, familia
  escalas.json           (ya existe, se amplía: scale-catalog.json) con id, nombres, modos, fuente
  chord-scale.json       acorde → escala, reglas de función, notas a evitar, tensiones
  armonia.json           función armónica, secundarios, sustitutos, cadencias
  afinaciones.json       instrumentos y afinaciones
  patrones.json          3 notas por cuerda, CAGED, cajas pentatónicas
  digitaciones.json      voicings por acorde y afinación
  ritmos.json            compases y células (Bombo y futuros)
  plantillas.json        progresiones tipo (II V I, turnaround, blues…)
  golden.json            casos de control
  temas/<libro>.json     temas v2 (una salida por libro procesado)
```

**Ejemplos de esquema** (los campos de ejemplo son **[S] propuesta**, a confirmar):

`calidades.json`
```json
{ "formato": 1, "calidades": [
  { "id": "dom7_b9",
    "notacion": { "ireal": "7b9", "americano": "7b9", "latino": "7b9", "ascii": "7b9", "simbolos": "7♭9" },
    "formula": [[0,0],[2,4],[4,7],[6,10],[8,13]],
    "tonos": [0,1,4,7,10],
    "familia": "dom_b9",
    "menor": false,
    "grado_sufijo": "7♭9",
    "fuente_id": "…" } ] }
```

`escalas.json`
```json
{ "formato": 1, "escalas": [
  { "id": "mixolidio",
    "nombres": { "es": "Mixolidio", "ascii": "Mixolidio", "alias": ["Dominante natural"] },
    "grupo": "escala_mayor", "modo_de": { "escala": "jonico", "grado": 5 },
    "grados": [[0,0],[1,2],[2,4],[3,5],[4,7],[5,9],[6,10]],
    "alias_de": null, "contar_al_identificar": true,
    "verificada": true, "fuente_id": "…" } ] }
```

`chord-scale.json`
```json
{ "formato": 1, "familias": [
  { "id": "dom_b9", "calidades": ["7b9","13b9","7b9b5"],
    "principal": { "escala": "disminuida_st", "etiqueta": "Disminuida ST", "desde": 0, "nota": "…", "fuente_id": "…" },
    "alternativas": [ { "escala": "frigio_dominante", "etiqueta": "Frigio dominante", "desde": 0, "nota": "…", "fuente_id": "…" } ],
    "evitar": ["…"], "tensiones": ["b9","#9","#11","b13"],
    "reglas_funcion": [ { "cuando": { "grado_semitonos": [1,3,8,10], "modo": "mayor" },
                          "principal": { "escala": "lidio_dominante", "etiqueta": "Lidio ♭7" } } ] } ] }
```

`tonalidades.json`
```json
{ "formato": 1, "tonalidades": [
  { "id": "Bb", "modo": "mayor", "pc": 10, "armadura": -2, "preferencia": "bemoles",
    "nombre": { "americano": "Bb mayor", "latino": "Sib mayor" }, "relativa": "G-" } ] }
```

`golden.json`
```json
{ "formato": 1, "casos": [
  { "id": "transponer_ab7_c_a_gb", "funcion": "transponerCompases",
    "entrada": { "compases": ["Ab7"], "de": "C", "a": "Gb" },
    "salida": { "compases": ["D7"], "cambios": [{ "de": "Ebb", "a": "D" }] },
    "por_que": "Ebb sería doble alteración: se usa la enarmonía simple" } ] }
```

### 6.3 Temas v2 (desde PDF o imagen)

**Punto de partida:** el JSON que ya define el extractor (`plan_extractor.txt` §3): por libro, canciones con `compases[]`, cada uno con
`numero_compas`, `sistema`, `casilla`, `repeticion_inicio`, `repeticion_fin` y `acordes[]` con `cifrado_original`,
`cifrado_normalizado`, `tiempo_en_compas`, `grado` y `bbox`. **Se propone** ampliarlo con lo que hoy falta (§4.1) y sacar lo que es solo de
depuración (`coordenadas_px`, `bbox`) del archivo que importa la skill:

```json
{
  "formato_version": 2,
  "origen": { "tipo": "pdf", "archivo": "The_Real_Book_Vol_1.pdf", "pagina": 423, "extractor": "1.0", "fecha": "2026-…" },
  "titulo": "There Is No Greater Love",
  "compositores": ["Symes", "Jones"],
  "estilo": "Medium Swing",
  "tonalidad": "Bb", "modo": "mayor", "compas": "4/4", "tempo": 120,
  "forma": "AABA",
  "secciones": [ { "id": "A", "desde": 1, "hasta": 8 }, { "id": "A", "desde": 9, "hasta": 16 },
                 { "id": "B", "desde": 17, "hasta": 24 }, { "id": "A", "desde": 25, "hasta": 32 } ],
  "compases": [
    { "n": 1, "renglon": 1,
      "barra_inicio": "doble", "barra_fin": "simple",
      "casilla": null, "repite_anterior": false, "marcas": [],
      "acordes": [ { "original": "Bbmaj7", "ireal": "Bb^7", "tiempo": 1, "duracion": 4, "confianza": 0.97 } ] }
  ],
  "estado": "ok",
  "avisos": []
}
```

- **Se guarda como se escribió** (con repeticiones y casillas). El **desplegado** se deriva con una función del motor.
- **Cifrado canónico [D1]:** para que la skill lo guarde, el motor entrega el acorde en **su notación canónica** y su conversión (`ireal`), usando `calidades.json`; la app no adivina.
- **Cómo entra a Supabase** [S]: la tabla `temas` hoy tiene `cifrado text[]` y `secciones text[]`. Para v2 se propone **una migración** que suma `estructura jsonb` (todo lo anterior) y deja `cifrado`/`secciones` **derivadas** para que la hoja v1 siga funcionando hasta migrar `hoja.js`; `formato_version` pasa a 2. Escritura solo con `service_role`, fuera del navegador.
- **Reglas de aceptación:** los chequeos C18 a C23 (§5). Lo que no pasa → `estado: revision` con `avisos` (nunca se guarda como correcto).

---

## 7. La skill de importación

Una skill **por app** (esta: `JNGUITARRA_V2`), que vive en la app, lee `MOTOR/data/` y **no depende del motor en ejecución**.

**Dos modos**

1. **`importar catálogos`** — regenera la teoría de la app.
2. **`importar temas`** — valida y carga temas v2 a Supabase.

**Pasos de cada corrida**

1. **Leer** `manifest.json`; si la `motor_version` ya está aplicada, avisar y salir (idempotente).
2. **Validar** cada JSON contra su esquema (`zod` / JSON Schema) y los **chequeos de §5** que aplican al archivo.
3. **Comparar** con lo que tiene la app y mostrar un **informe de diferencias** (qué se agrega, cambia y saca, con su `fuente_id`).
4. **Dry-run por defecto**: no escribe nada; muestra el informe y las advertencias (importable / rechazado / `revision`).
5. **Aplicar** solo con confirmación: regenerar los archivos o escribir en lotes (los temas, por lotes idempotentes de ~200).
6. **Correr el golden set** y los tests de guardia de la app; si fallan, **revertir** y mostrar el porqué.
7. **Dejar rastro:** entrada en `docs/bitacora.md` con la versión del motor, los archivos tocados y cada diferencia.

**Qué regenera en esta app** [S]

| Archivo del motor | Destino en JNGUITARRA_V2 |
|---|---|
| `notas.json`, `tonalidades.json`, `intervalos.json` | `comun/teoria-datos.js` (nuevo, **generado**) |
| `calidades.json` | `comun/teoria-datos.js` (`CALIDADES`) |
| `escalas.json` | `comun/escalas-datos.js` (nuevo, **generado**) y el catálogo de `diagramas-mastil.js` |
| `chord-scale.json` | `comun/escalas-datos.js` (`FAMILIAS`, `FAMILIA_DE`, sugerencias) |
| `afinaciones.json`, `patrones.json`, `digitaciones.json` | `diagramas-mastil.js` (bloques marcados) |
| `ritmos.json` | `bombo.js` (presets) |
| `golden.json` | tests de Vitest **generados** (`src/herramientas/**/golden.generado.test.ts`) |
| `temas/*.json` | tabla `temas` (vía script con `service_role`) |

**Recomendación** [S]: separar en cada módulo la **lógica** (se edita a mano: parser, transposición, dibujo) de los **datos**
(se regeneran: `*-datos.js`). Hoy `teoria.js` y `escalas.js` mezclan ambos, y la regla 2 de `REGLAS_MOTOR.md` dice «se genera, no se edita a mano»; con la
separación, **regenerar nunca pisa lógica** y el test de guardia compara **el hash del archivo de datos** con el del JSON.

**Seguridad:** la clave `service_role` **nunca** va al repo ni al cliente; la skill la lee de una variable de entorno. La escritura masiva solo corre fuera del navegador.

---

## 8. Decisiones abiertas y preguntas para Juan

| # | Pregunta | Mi recomendación |
|---|---|---|
| **D1** | **Notación canónica del cifrado** que entrega el motor: ¿iReal (`-`, `^`, `h`) como hoy en la app, o americano (`m`, `maj`, `m7b5`) como normaliza el extractor? | Que `calidades.json` tenga **las cuatro escrituras** y la canónica sea **un `id`**; cada app elige cómo la muestra. Así no hay que decidir entre notaciones |
| **D2** | **«Diagramas de acordes»**: ¿herramienta nueva aparte o el modo Acordes de Diagramas de mástil? | Si es nueva, arrancarla por `digitaciones.json` + `afinaciones.json` |
| **D3** | **Color de los grados**: ¿por tipo de acorde (hoy) o por función armónica (T/S/D)? | Por **función**: es teoría y vive en el motor |
| **D4** | **Notas a evitar y tensiones**: ¿dentro de `chord-scale.json` o en `tensiones.json` aparte? | Dentro de `chord-scale.json`, por `(calidad, escala)` |
| **D5** | **Temas en Supabase**: ¿migración con `estructura jsonb` (propuesta) o tabla nueva `temas_v2`? | `estructura jsonb` + derivar `cifrado`/`secciones` |
| **D6** | **Dónde vive la skill**: dentro de `JNGUITARRA_V2` (propuesta del motor) o en una carpeta común `APPS/` | En la app, con una **plantilla** en `MOTOR_TEORIA` (fase M9) |
| **D7** | **Tiempo del acorde**: el extractor solo asigna tiempo 1 o 3 en 4/4. ¿Alcanza, o se quiere duración en tiempos (p. ej. un acorde que dura 3)? | Guardar **`tiempo` y `duracion`**; el extractor la calcula con el acorde siguiente |
| **D8** | **Revisión humana de los temas**: ¿quién aprueba un tema con `estado: revision` y dónde (dashboard HTML del motor, Obsidian)? | Dashboard del motor, con aprobar / corregir / descartar |
| **D9** | **Verificación de las «Exóticas»** y de los dominantes en menor: ¿se hace antes de importar o después (sesión de revisión aparte, `plan_motor.md` §10)? | Importarlas con `verificada: false` y mostrarlas marcadas |
| **D10** | **Qué herramientas de las tres aplicaciones** (Machete, Diagramas, QUINT) **se regeneran primero**, y cuál es el primer lote de prueba | Primero `escalas.json` y `calidades.json` (los más pequeños y con golden ya armado) |

---

## 9. Cómo pedir una capacidad nueva (este documento va a crecer)

Juan va a sumar funciones. Para que cada una quede especificada igual, copiar esta ficha al final de este archivo:

```
### N. <nombre de la capacidad>
- Herramienta(s) que la necesitan:
- Qué hace el usuario con ella (una frase):
- Qué dato necesita del motor (campos y ejemplo):
- Archivo JSON donde iría (o nuevo):
- Fuente / cómo se verifica:
- Chequeos nuevos (ID, criterio):
- ¿Cambia un formato existente? (sube `formato`)
- Prioridad:
```

**Registro de capacidades abiertas hoy**

| # | Capacidad | Herramienta | Estado |
|---|---|---|---|
| 1 | Temas v2 con estructura de hoja (§4.1) | Machete, reproductor, niveles | ⭐ pedido |
| 2 | Chord-scale con justificación y fuente (§4.4) | Machete, Diagramas, QUINT | ⭐ en ajuste de Juan |
| 3 | Notas a evitar y tensiones (§4.5) | Machete, niveles | pedido |
| 4 | Gramática de cifrado con 3 notaciones (§4.2) | todas | pedido |
| 5 | Función armónica y dominantes en menor (§4.7) | editor II V I, QUINT | pedido |
| 6 | Afinaciones, patrones y digitaciones (§4.8) | Diagramas, acordes | pedido |
| 7 | Ritmo y reparto por tiempos (§4.9) | reproductor, Bombo | pedido |
| 8 | Plantillas y buscador de progresiones (§4.10) | editor II V I | pedido |
| 9 | Golden set compartido y tests de guardia (§5) | todas | pedido |
| 10 | *(las que Juan vaya sumando)* | | |

---

## Anexo A. Las 60 calidades del cifrado que hoy reconoce la app

Generado del código (`comun/teoria.js`, 01/10/2026). «Familia» es la del chord-scale (`comun/escalas.js`).

| # | Sufijo iReal | Nombre visible | Sufijo en el grado | Familia |
|---|---|---|---|---|
| 1 | `(vacío)` | `(vacío)` | `(vacío)` | mayor |
| 2 | `7` | `7` | `7` | dom |
| 3 | `6` | `6` | `6` | mayor |
| 4 | `^7` | `maj7` | `maj7` | mayor |
| 5 | `^` | `maj` | `(vacío)` | mayor |
| 6 | `-` | `m` | `(vacío)` | menor |
| 7 | `-7` | `m7` | `7` | menor |
| 8 | `-6` | `m6` | `6` | menor6 |
| 9 | `-^7` | `mMaj7` | `maj7` | menor6 |
| 10 | `h7` | `m7♭5` | `ø7` | semi |
| 11 | `h` | `m7♭5` | `ø` | semi |
| 12 | `o7` | `°7` | `°7` | dim |
| 13 | `o` | `°` | `°` | dim |
| 14 | `o^7` | `°maj7` | `°maj7` | dim |
| 15 | `+` | `+` | `+` | aumentado |
| 16 | `sus` | `sus` | `sus` | susTriada |
| 17 | `2` | `2` | `2` | mayor |
| 18 | `add9` | `add9` | `add9` | mayor |
| 19 | `69` | `6/9` | `6/9` | mayor |
| 20 | `-69` | `m6/9` | `6/9` | menor6 |
| 21 | `7sus` | `7sus` | `7sus` | sus7 |
| 22 | `9sus` | `9sus` | `9sus` | sus7 |
| 23 | `13sus` | `13sus` | `13sus` | sus7 |
| 24 | `7b9sus` | `7♭9sus` | `7♭9sus` | susB9 |
| 25 | `7b13sus` | `7♭13sus` | `7♭13sus` | susB13 |
| 26 | `7susadd3` | `7sus(add3)` | `7sus(add3)` | sus7 |
| 27 | `9` | `9` | `9` | dom |
| 28 | `13` | `13` | `13` | dom |
| 29 | `^9` | `maj9` | `maj9` | mayor |
| 30 | `^13` | `maj13` | `maj13` | mayor |
| 31 | `-9` | `m9` | `9` | menor |
| 32 | `-11` | `m11` | `11` | menor |
| 33 | `h9` | `m9♭5` | `ø9` | semi9 |
| 34 | `-b6` | `m♭6` | `♭6` | menorB6 |
| 35 | `-#5` | `m♯5` | `♯5` | menorB6 |
| 36 | `-7b5` | `m7♭5` | `ø7` | semi |
| 37 | `7b9` | `7♭9` | `7♭9` | domB9 |
| 38 | `7#9` | `7♯9` | `7♯9` | domB9 |
| 39 | `7#11` | `7♯11` | `7♯11` | dom11 |
| 40 | `7b13` | `7♭13` | `7♭13` | domB13 |
| 41 | `7#5` | `7♯5` | `7♯5` | aumentado |
| 42 | `7b5` | `7♭5` | `7♭5` | dom11 |
| 43 | `7alt` | `7alt` | `7alt` | domAlt |
| 44 | `7#9#5` | `7♯9♯5` | `7♯9♯5` | domAlt |
| 45 | `7b9#5` | `7♭9♯5` | `7♭9♯5` | domAlt |
| 46 | `7b9b5` | `7♭9♭5` | `7♭9♭5` | domB9 |
| 47 | `7b9b13` | `7♭9♭13` | `7♭9♭13` | domB9B13 |
| 48 | `7b9#11` | `7♭9♯11` | `7♭9♯11` | domB9 |
| 49 | `7#9b5` | `7♯9♭5` | `7♯9♭5` | domB9 |
| 50 | `7#9#11` | `7♯9♯11` | `7♯9♯11` | domB9 |
| 51 | `7b9#9` | `7♭9♯9` | `7♭9♯9` | domB9 |
| 52 | `13b9` | `13♭9` | `13♭9` | domB9 |
| 53 | `13#11` | `13♯11` | `13♯11` | dom11 |
| 54 | `13#9` | `13♯9` | `13♯9` | domB9 |
| 55 | `9#11` | `9♯11` | `9♯11` | dom11 |
| 56 | `9#5` | `9♯5` | `9♯5` | aumentado |
| 57 | `9b5` | `9♭5` | `9♭5` | dom11 |
| 58 | `^7#11` | `maj7♯11` | `maj7♯11` | mayor11 |
| 59 | `^7#5` | `maj7♯5` | `maj7♯5` | mayorAum |
| 60 | `^9#11` | `maj9♯11` | `maj9♯11` | mayor11 |

## Anexo B. Las 20 familias de chord-scale de hoy

Generado del código (`comun/escalas.js`). La primera escala de cada lista es la **principal** cuando el acorde está en un grado «neutro»; las marcadas `(+n)` empiezan `n` semitonos sobre la raíz del acorde.

| Familia | Calidades | Escalas (principal, alternativas) |
|---|---|---|
| mayor | `2` `6` `69` `(vacío)` `^` `^7` `^9` `^13` `add9` | Lidio, Bebop mayor, Pentatónica mayor, Menor melódica de la 6.ª (+9) |
| dom | `7` `9` `13` | Mixolidio, Lidio ♭7, Alterada, Bebop dominante, Mixolidio ♭13, Frigio dominante |
| mayor11 | `^7#11` `^9#11` | Lidio, Menor melódica de la 6.ª (+9) |
| susTriada | `sus` | Jónico, Mixolidio |
| mayorAum | `^7#5` | Lidio aumentado, Lidio, Jónico ♯5 |
| dom11 | `7#11` `9#11` `13#11` `7b5` `9b5` | Lidio ♭7, Mixolidio, Bebop dominante |
| domB9 | `7b9` `13b9` `7b9b5` `7b9#11` `7b9#9` `7#9` `13#9` `7#9#11` `7#9b5` | Disminuida ST, Frigio dominante, Alterada |
| domAlt | `7alt` `7#9#5` `7b9#5` | Alterada, Disminuida ST, Tonos enteros, Menor melódica +1 (+1) |
| domB13 | `7b13` | Mixolidio ♭13, Frigio dominante, Alterada |
| domB9B13 | `7b9b13` | Frigio dominante, Alterada |
| aumentado | `+` `7#5` `9#5` | Tonos enteros, Alterada, Lidio aumentado |
| sus7 | `7sus` `9sus` `13sus` `7susadd3` | Mixolidio, Pentatónica menor +7 (+7), Dórico +7 (+7) |
| susB9 | `7b9sus` | Frigio |
| susB13 | `7b13sus` | Mixolidio ♭13, Frigio |
| menor | `-` `-7` `-9` `-11` | Dórico, Eólico, Frigio, Pentatónica menor, Blues |
| menorB6 | `-b6` `-#5` | Eólico, Frigio |
| menor6 | `-6` `-69` `-^7` | Menor melódica, Dórico, Menor armónica |
| semi | `h7` `h` `-7b5` | Locrio, Locrio ♯2 |
| semi9 | `h9` | Locrio ♯2, Locrio |
| dim | `o7` `o` `o^7` | Disminuida TS, Menor armónica +1 (+1) |

## Anexo C. Las 24 escalas que usa Machete Modal

Generado del código (`comun/escalas.js` · `CATALOGO`). Formato `[pasos de letra, semitonos]`.

| # | Nombre en el catálogo | Grados |
|---|---|---|
| 1 | Jonico (mayor) | `[[0,0],[1,2],[2,4],[3,5],[4,7],[5,9],[6,11]]` |
| 2 | Dorico | `[[0,0],[1,2],[2,3],[3,5],[4,7],[5,9],[6,10]]` |
| 3 | Frigio | `[[0,0],[1,1],[2,3],[3,5],[4,7],[5,8],[6,10]]` |
| 4 | Lidio | `[[0,0],[1,2],[2,4],[3,6],[4,7],[5,9],[6,11]]` |
| 5 | Mixolidio | `[[0,0],[1,2],[2,4],[3,5],[4,7],[5,9],[6,10]]` |
| 6 | Eolio (menor natural) | `[[0,0],[1,2],[2,3],[3,5],[4,7],[5,8],[6,10]]` |
| 7 | Locrio | `[[0,0],[1,1],[2,3],[3,5],[4,6],[5,8],[6,10]]` |
| 8 | Menor armonica | `[[0,0],[1,2],[2,3],[3,5],[4,7],[5,8],[6,11]]` |
| 9 | Jonico #5 | `[[0,0],[1,2],[2,4],[3,5],[4,8],[5,9],[6,11]]` |
| 10 | Frigio dominante | `[[0,0],[1,1],[2,4],[3,5],[4,7],[5,8],[6,10]]` |
| 11 | Menor melodica | `[[0,0],[1,2],[2,3],[3,5],[4,7],[5,9],[6,11]]` |
| 12 | Lidio aumentado | `[[0,0],[1,2],[2,4],[3,6],[4,8],[5,9],[6,11]]` |
| 13 | Lidio dominante | `[[0,0],[1,2],[2,4],[3,6],[4,7],[5,9],[6,10]]` |
| 14 | Mixolidio b6 | `[[0,0],[1,2],[2,4],[3,5],[4,7],[5,8],[6,10]]` |
| 15 | Locrio 2 | `[[0,0],[1,2],[2,3],[3,5],[4,6],[5,8],[6,10]]` |
| 16 | Superlocrio (alterada) | `[[0,0],[1,1],[2,3],[3,4],[4,6],[5,8],[6,10]]` |
| 17 | Por tonos | `[[0,0],[1,2],[2,4],[3,6],[4,8],[5,10]]` |
| 18 | Disminuida (tono - semitono) | `[[0,0],[1,2],[2,3],[3,5],[4,6],[5,8],[5,9],[6,11]]` |
| 19 | Disminuida (semitono - tono) | `[[0,0],[1,1],[2,3],[2,4],[3,6],[4,7],[5,9],[6,10]]` |
| 20 | Pentatonica mayor | `[[0,0],[1,2],[2,4],[4,7],[5,9]]` |
| 21 | Pentatonica menor | `[[0,0],[2,3],[3,5],[4,7],[6,10]]` |
| 22 | Blues | `[[0,0],[2,3],[3,5],[4,6],[4,7],[6,10]]` |
| 23 | Bebop mayor | `[[0,0],[1,2],[2,4],[3,5],[4,7],[5,8],[5,9],[6,11]]` |
| 24 | Bebop dominante | `[[0,0],[1,2],[2,4],[3,5],[4,7],[5,9],[6,10],[6,11]]` |

## Anexo D. Fuentes de esta información

- `MOTOR/plan_motor.md` (capas, decisiones del 17/09, skill por app, fases M1-M9) y `CLAUDE.md` del motor.
- `MOTOR/plan_extractor.txt` (extractor de PDF: esquema de salida, barras de repetición, casillas).
- `MOTOR/data/*.json` (catálogos actuales y sus `_readme`).
- `APPS/CIRCULOS/src/music/CLAUDE.md` (teoría ejecutable de QUINT).
- `JNGUITARRA_V2/docs/plan_machetemodal.md` (decisiones 1-37, §4b y §8), `_comun/web-referencia/plan_skillteoria.md` y `src/herramientas/REGLAS_MOTOR.md`.
- El código de `public/herramientas/` (`comun/teoria.js`, `comun/escalas.js`, `comun/mastil.js`, `diagramas-mastil.js`, `bombo.js`, `hojas-de-arreglos.js`) y los tests de `src/herramientas/machete-modal/`.
