# Plan del motor de teoría musical — documento único

> **Este documento reemplaza a `plan_motor_1.md`, `plan_motor_2.md` e
> `import_notebooklm.md`** (unificados el 17/09/2026 a pedido de Juan). Junta el
> diagnóstico y las decisiones ya cerradas del plan 1, la arquitectura en capas y el
> flujo de ingesta del plan 2, y el manual de NotebookLM como anexo — sin perder
> nada de los tres.
>
> **Estado: 🟢 decisiones de contenido cerradas (17/09/2026) + alcance ampliado a
> todo el portfolio (17/09/2026, esta sesión).** Se puede empezar a ejecutar desde
> la Fase M1.

## 1. Qué es esto y por qué existe

`MOTOR/` es la **base de datos y de lógica central de teoría musical**
para todas las apps del portfolio, presentes y futuras: QUINT (`CIRCULOS/`),
Machete Modal, Plano (`TONNETZ_PLANO/`), Chord_Analisis, Chord_Gen, y cualquier app
nueva que se sume. No es código de ninguna app puntual — es el punto de referencia
común, para no reimplementar teoría suelta ni copiar catálogos a mano cada vez que
nace un proyecto.

Nació el 30/08/2026 como snapshot manual de `CIRCULOS/src/music/` (QUINT). El
17/09/2026 se detectó que, en paralelo, el repo `JNGUITARRA_V2` ya estaba
consumiendo teoría de forma divergente (`diagramas-mastil.js` sincronizado, pero
`machete-modal/index.html` con copy viejo y catálogo desactualizado) — ver Sección
9. Esta sesión (17/09/2026) amplía el alcance: el motor deja de pensarse como algo
"de un solo repo" y pasa a diseñarse **desde el vamos como fuente para todo el
portfolio**, dejando preparado el mecanismo para que cualquier app (empezando por
`JNGUITARRA_V2`) se conecte con una skill de importación propia.

## 2. Principios que no se negocian

Vienen del motor actual y siguen intactos:

1. **Nota = letra + alteración, nunca pitch class** (Fa# ≠ Solb; el VII de Fa# mayor
   es Mi# disminuido, no Fa). Todo el motor gira alrededor de esto.
2. **Generativo, no tablas fijas**: modos por rotación, tríadas diatónicas por
   apilamiento, 12 tónicas por quintas. Solo se escriben a mano las tablas que no se
   pueden derivar (simétricas, Messiaen, pentatónicas/blues).
3. **El motor no corrige al usuario** (12 nodos por 3ª mayor = 12 nodos, sin
   quejarse).
4. **Notación conmutable**: americano/latino/grados romanos y arábigos no se
   mezclan.
5. **Toda fórmula (grado + alteración) se resuelve con transposición**, nunca por
   semitonos sueltos.
6. **Regla de fuentes**: no se agrega teoría nueva de memoria — cada pieza nueva se
   verifica contra fuente académica citada antes de implementarse. Vale para
   humanos y para IA. Ver Sección 6 (ingesta) y Sección 8 (fuentes).

## 3. Qué es y qué NO es el motor (el punto que definió esta sesión)

**Es:**
- Una **fuente confiable de actualización**: datos verificados + la lógica de cómo
  se calculan (transponer, armar acordes, derivar modos, etc.), documentada de
  forma que cualquier app, en cualquier lenguaje, pueda traducirla a su propio
  código.
- Algo **exportable**: el motor se diseña para que se pueda tomar como punto de
  partida de una app nueva sin tener que leer `CIRCULOS/src/music/` (el TypeScript
  original). Eso ya era el propósito original del snapshot (ver
  `MOTOR/CLAUDE.md`) y ahora se refuerza con una guía explícita de
  "cómo unirte al motor" (Sección 6.3).

**NO es:**
- **No es un servidor ni un CLI que las apps invocan en vivo** (opción descartada
  en una versión anterior de este plan). *Actualización 14/10/2026 (decisión de
  Juan):* el motor es el sistema de teoría musical para todos los juegos y apps que
  arme, y **las apps pueden usarlo directamente** (leer sus datos o reimplementar su
  lógica); lo que no hacen es definir teoría propia aparte. Sigue siendo
  **impoluto**: nada entra sin estar revisado (ver `CLAUDE.md` de esta carpeta).
- **No es el único motor posible, por decreto.** No se fuerza que sea "SOLAMENTE"
  la fuente de las apps — es la fuente **recomendada y confiable**, con una guía
  clara de cómo sumarse. Una app puede, en teoría, no usarlo; pero si lo usa, lo
  usa siguiendo el flujo de esta Sección 6, no copiando a mano.
- **No reescribe la lógica de cada app.** Cada app conserva su propia
  implementación de cálculo, adaptada a su funcionalidad concreta (una cosa es lo
  que necesita QUINT para dibujar un anillo, otra lo que necesita Machete Modal
  para tildar un acorde). Lo que el motor da es la **lógica madre** de la que cada
  adaptación parte, y un mecanismo para actualizar esa adaptación cuando la lógica
  madre cambia — no una función compartida que todas ejecutan igual.

## 4. Arquitectura en capas

Organización por capas (cada capa es una sección del documento principal y, en el
futuro, una unidad reconocible de datos). No es una reescritura: es el motor actual
+ ampliaciones, con el mismo modelo de datos de base en la Capa 0.

### Capa 0 — Base (ya existe, no se toca)

Notas, enarmonía, `respell`, intervalos, `transpose`, `buildScale`, anillo
generativo, políticas de escritura (`literal` / `simplify` / `simplify-when-extreme`).

### Capa 1 — Catálogos (ampliar)

- **Escalas**: a las 44 actuales sumar las que otras apps del portfolio ya piden.
  Cada escala pasa a tener `id` canónico (sin tilde, `snake_case`) + `nombres[]`
  (técnico sin tilde + display con tilde + alias). Esto reemplaza el `ALIAS_ESCALA`
  suelto de Machete Modal y cualquier duplicación de grafía.
  **Decidido (17/09/2026):**
  - **Bebop mayor, Bebop dominante** entran al catálogo oficial como escalas
    propias (con entrada e `id` propios, no solo como nota al pie de otra escala) —
    ya usadas en Machete Modal.
  - **Húngara mayor, Húngara menor, Española heptatónica, Flamenca, Enigmática**
    entran también, agrupadas bajo una categoría nueva **"Exóticas"** (auditadas por
    `TONNETZ_PLANO` como faltantes del motor). La verificación académica de detalle
    por fuente queda para la sesión de revisión de teoría aparte (Sección 10).
- **Acordes**: sumar quintíadas y tensiones que ya aparecen en specs del portfolio
  y en el cifrado de Machete: `sus2`, `add9`, `6/9`, `9`, `11`, `13`, y tensiones
  alteradas (`b9`, `#9`, `#11`, `b13`). El modelo ya soporta más de 4 notas
  (`ScaleFormula`), solo falta formalizarlas con cifrado iReal.

### Capa 2 — Armonía (se conserva, se completa)

Grados y campo armónico, dominantes secundarios y sustitutos tritonales (hoy solo
en tonalidad mayor), armonía negativa + sistema de 24 ejes, P/L/R
neo-riemannianas, Rueda del Modulador, Tonnetz. **Decidido (17/09/2026):** sí se
extienden los dominantes secundarios/sustitutos a tonalidad menor (hoy documentado
como "fuera de alcance"). Esta capa además se reorganiza por categorías más claras
(armonía, conceptos teóricos, etc.) en vez de la lista plana actual. Ambas cosas —
fuente académica de los dominantes en menor y la reorganización por categorías —
se resuelven en la sesión de revisión de teoría aparte (Sección 10), no en las
fases M1-M9.

### Capa 3 — Relación sonido ↔ teoría (nueva, importada de Machete Modal)

- **Chord-scale**: para cada tipo de acorde, la escala principal + alternativas con
  justificación ("m7b5 → Locrio", "7alt → Alterada / Disminuida s–t / Tonos enteros
  / Menor melódica +1", "7sus → Mixolidio sin nota a evitar").
- **Avoid notes**: reglas de qué notas evitar por acorde/escala.
- Hoy este conocimiento vive solo en `machete-modal/index.html` (funciones
  `scalesFor()` y justificaciones). El motor lo documenta como capa propia y esa
  app pasa a consumirlo de la fuente única.
- **Cifrado iReal** (`^ - ø h + alt`, tensiones b9 #9 #11 b13) como una notación
  más, junto al americano y el latino.

### Capa 4 — Progresiones y rearmonización

- Gramática de grados estilo iReal Pro (ya existe: 170 tokens).
- Corpus empírico de jazz (ya existe: 1410 standards, `top-progressions.json`).
- **Nueva**: reglas de rearmonización guiada y las cadencias documentadas en el
  corpus (ii-V-I, turnaround, backdoor, sustitución tritonal, disminuido de paso)
  como transformaciones reutilizables, no como prosa suelta.

### Capa 5 — Ritmo y métrica (dimensión nueva, separada y desacoplada)

El motor actual es solo tonalidad (notas, no tiempo). **Decidido (17/09/2026): sí
entra**, pero como **capa independiente** (tiempo ≠ tono, nunca mezclada con las
capas de tono) — su propia sección de datos y de documento, reusable por futuras
apps sin tocar nada de escalas/acordes/armonía. Referencia de partida: la
herramienta rítmica ya existente en el portfolio (compases 2/4, 3/4, 4/4, 6/8,
figuras y células folklóricas: chacarera, zamba, vidala, cueca, chaya).

### Capa 6 — Fuentes (la regla de fuentes hecha estructura)

Índice de canonicidad por sección (máxima/alta/media-alta/advertencia) más el
**catálogo de fuentes verificadas** como dato: cada pieza nueva apunta a su fuente
(p. ej. P/L/R → Cannas & Andreatta, *Bridges 2018*; armonía negativa →
Levy/Coleman/Collier).

## 5. Preparación a futuro: formato importable

**Decidido (17/09/2026):** por ahora el motor sigue siendo documentación + JSON
(prosa/pseudocódigo en `motor-teoria-musical.md`, tablas puras en `data/*.json`).
No se arma todavía una librería ni un formato importable formal — pero este plan
**deja el terreno preparado** para eso:

- Los catálogos (Capa 1) se estructuran con `id` canónico + `nombres[]` +
  fórmula, de forma que sean directamente consumibles como datos tipados el día
  que se decida armar un paquete/esquema importable (probablemente basado en JSON,
  a confirmar cuando llegue el momento).
- La **lógica madre** (Capa 0-4: cómo se calcula, no solo qué tabla usar) se
  documenta en prosa + pseudocódigo verificable, tomando como implementación de
  referencia real el código de `CIRCULOS/src/music/` (QUINT) — que ya es la fuente
  ejecutable de verdad según `MOTOR/CLAUDE.md`. Cada sección de lógica
  indica de qué archivo/función de QUINT sale, para que portarla a otro lenguaje
  sea seguir esa referencia, no reinventar el algoritmo de memoria.
- Esta decisión es intencionalmente mínima por ahora: **no se construye el formato
  importable en esta ronda de fases** (M1-M9). Queda anotada como línea de trabajo
  futura en la bitácora (Sección 9).

## 6. Cómo las apps se conectan al motor

### 6.1 Principio: sin dependencia en caliente

Ninguna app llama al motor en tiempo de ejecución. Cada app tiene su propio código
de cálculo, adaptado a lo que esa app necesita — el motor no expone funciones que
las apps "recurran cada vez que se usan". Lo que sí provee el motor es un mecanismo
para que, cuando la lógica o los catálogos centrales cambian, cada app pueda
**actualizar su copia adaptada con un comando**, en vez de portar el cambio a mano
desde cero.

### 6.2 El mecanismo: skill de importación por app

Cada app que decide conectarse al motor arma su propia **skill de importación**
(vive en esa app, no acá): un comando simple que:

1. Lee los catálogos/lógica actualizados de `MOTOR/` (directamente, ya
   que ambos viven en el mismo repositorio bajo `APPS/`).
2. Regenera o actualiza las partes del código de esa app que dependen del motor
   (catálogos, fórmulas, reglas), respetando el lenguaje y la arquitectura propios
   de esa app.
3. Deja un rastro (test de guardia / entrada de bitácora) de que la sincronización
   se hizo, para que no vuelva a pasar lo que le pasó a Machete Modal (quedarse
   desactualizado sin que nadie lo note).

**Primera implementación concreta: `JNGUITARRA_V2`.** Es el caso de uso real que
ya existe hoy (con `diagramas-mastil.js` y `machete-modal/index.html`
desincronizados) y sirve de plantilla para las apps del portfolio que se sumen
después. El resto del portfolio (QUINT, Plano, Chord_Gen, etc.) se conecta con el
mismo patrón cuando le toque, cada una a su ritmo — no es una migración forzada de
todas a la vez.

### 6.3 Guía de arranque (para cualquier app nueva)

El motor incluye, como parte de su documentación, una guía paso a paso de "cómo
unir tu app al motor": qué archivos leer primero (`CLAUDE.md`,
`motor-teoria-musical.md`, `data/*.json`), qué adaptar y qué no, y cómo armar la
skill de importación propia. Esta guía es la Fase M9 de este plan (Sección 11) y
generaliza lo que hoy sería específico de `JNGUITARRA_V2`.

## 7. Cómo se actualiza el motor: ingesta desde NotebookLM

El flujo completo — qué pedirle a NotebookLM, en qué formato de tabla, cómo pasa
de "respuesta de la IA" a "dato verificado en el motor", y los 7 prompts listos
para usar — vive en **`MOTOR/import_notebooklm.md`**, como manual
aparte (no se duplica acá para no tener dos copias del mismo texto que se
desincronicen). Este plan solo fija cómo encaja esa ingesta en el resto del
proceso:

1. Se corre el flujo de `import_notebooklm.md` → tabla Markdown revisada en
   `MOTOR/datos/insumos-notebooklm/`.
2. Lo que queda verificado (sin filas "inferidas" sin resolver, sin
   contradicciones abiertas) pasa a `data/*.json` o a `motor-teoria-musical.md`,
   citando la fuente en la Capa 6 (Sección 4).
3. Queda anotado en `MOTOR/bitacora.md` qué entró y qué quedó
   pendiente — es la misma bitácora que registra la sesión de revisión de teoría
   aparte (Sección 10).
4. Este es el único camino de entrada de teoría nueva al motor: nunca se agrega
   una escala, acorde o regla directo a un JSON sin haber pasado por este proceso
   de verificación (Sección 2, punto 6).

## 8. Revisión humana de los datos

### 8.1 Dashboard HTML (decidido: sí, estático, dentro del repo)

Un archivo `.html` en `MOTOR/` (sin servidor, sin build — se abre con
doble clic) que lee los `data/*.json` del motor y los muestra en tablas
navegables/filtrables: escalas por categoría, acordes por tipo, estado
(verificado/borrador), fuente citada. Sirve para chequear de forma visual y humana
antes de aprobar un dato nuevo — el mismo rol que cumpliría revisar el JSON a
mano, pero legible. Se regenera o se actualiza cuando cambian los datos (no
requiere estar corriendo un servidor de fondo). Esto es la Fase M-Dashboard
(Sección 11).

### 8.2 Visualizador Obsidian (decidido: sí, en paralelo al dashboard)

Además del dashboard (para revisar datos crudos), se mantiene la idea de un vault
de Obsidian sobre `MOTOR/` para explorar **relaciones** entre escalas,
modos y acordes en forma de grafo — algo que una tabla no muestra bien. Pasos:

1. Confirmar que el frontmatter YAML de cada ficha es reconocido por Obsidian como
   propiedades.
2. Activar el Graph View y revisar qué relaciones aparecen a partir de campos como
   `relaciones.escalas_relacionadas` y `relaciones.acordes_derivados` — si no
   generan `[[wikilinks]]` reales entre notas, ese es el ajuste pendiente más
   importante (Obsidian conecta notas por enlaces, no por texto plano en YAML).
3. Crear una o dos vistas con Bases para consultas frecuentes (ej. "todas las
   escalas con estado verificado", "todos los acordes derivados de un modo dado").
4. Si el grafo muestra huecos o faltan campos para representar una relación que
   interesa ver, se ajusta el esquema de datos, no se parchea solo en Obsidian
   (para no desalinear la fuente de datos real).

Nota: esto es exploración personal para Juan, no un requisito de ninguna app — el
vault lee la misma carpeta de datos, no la duplica.

## 9. Estado de la sincronización (a la fecha de redacción)

Ya hecho (no es tarea de este plan):

- 14/09/2026: se sumaron al motor y a `diagramas-mastil.js` las Pentatónica
  mayor/menor, Blues y Cromática (44 escalas) y `mMaj7`, `m7b5`, `maj7#5`
  (16 acordes), primero en `CIRCULOS/src/music/` (código real) y recién después en
  el snapshot. Ver nota de actualización en `MOTOR/CLAUDE.md`.

Pendiente que este plan resuelve:

- `machete-modal` desincronizado (copy viejo "40 escalas", le falta Cromática, le
  sobran 2 Bebop, otra grafía).
- Teoría de Machete (chord-scale, avoid notes, cifrado iReal, Bebop) no existe
  todavía en el motor central.

## 10. Sesión de revisión de teoría aparte (pendiente, futura)

Fuera del alcance de las fases M1-M9 de este plan. Se anota en
`MOTOR/bitacora.md` y se resuelve en una sesión dedicada:

- Verificación académica de fuente puntual para cada escala "Exótica" (Húngara
  mayor/menor, Española heptatónica, Flamenca, Enigmática).
- Superposición de escalas entre tradiciones (misma fórmula, nombre distinto según
  región/tradición) — decidir si quedan como alias del mismo `id` o entradas
  separadas con nota cruzada.
- Fuente académica puntual para dominantes secundarios/sustitutos en tonalidad
  menor (natural/armónica/melódica).
- Diseño concreto de la taxonomía por categorías (armonía, conceptos teóricos,
  etc.) que reemplaza las listas planas actuales.
- Revisión uno por uno de los nombres de escalas/acordes de Machete Modal contra
  la grafía canónica que defina el motor, antes de tocar su copy.

## 11. Fases

Cada fase termina con verificación (golden set / tests del proyecto
correspondiente) y una entrada en `MOTOR/bitacora.md`. Nada se
considera hecho sin su verificación.

| Fase | Qué | Verificación |
|---|---|---|
| **M0** | Este documento único (reemplaza plan_motor_1/2 + import_notebooklm). | validado contra el código real y las decisiones de esta sesión |
| **M1** | Nueva estructura de catálogo: `id` canónico + `nombres[]` + alias en `scale-catalog.json` y demás catálogos. | script de test cruza ids contra los catálogos existentes |
| **M2** | Ampliar escalas: Bebop ×2, Húngara ×2, Española, Flamenca, Enigmática — cada una verificada contra fuente antes de entrar (Sección 2, punto 6). | 51+ escalas; verificación en las 12 tónicas sin triple alteración; golden set nuevo |
| **M3** | Ampliar acordes: `sus2`, `add9`, `6/9`, quintíadas y tensiones alteradas, con cifrado americano/latino/iReal. | construir/identificar cada uno; casos de control nuevos |
| **M4** | Capa 3: chord-scale + avoid notes documentados a partir del código de Machete, con fuente. | Machete consume los JSON y produce el mismo resultado que hoy |
| **M5** | Capa 4: rearmonización guiada y cadencias como transformaciones reutilizables. | casos de control sobre standards del corpus |
| **M6** | Capa 5: ritmo/métrica. | el bombo existente como caso de verificación |
| **M-Dashboard** | Dashboard HTML estático en `MOTOR/` que lee `data/*.json` y muestra catálogos/fuentes/estado de forma navegable. | se abre sin servidor y refleja el contenido real de los JSON |
| **M-Obsidian** | Vault de Obsidian sobre `MOTOR/` con Graph View y vistas Bases para relaciones. | el grafo conecta escalas/acordes/modos relacionados sin huecos evidentes |
| **M7** | Skill de importación para `JNGUITARRA_V2` (primer caso concreto, Sección 6.2): lee `MOTOR/data/*.json` y regenera los catálogos dentro de `diagramas-mastil.js` y `machete-modal/index.html`. Incluye test de guardia que falla si un catálogo generado no coincide con el JSON central. | los literales regenerados reproducen el golden set; `diagramas-mastil` y `machete-modal` quedan idénticos → divergencia imposible |
| **M8** | Reescribir `motor-teoria-musical.md` a la estructura de capas de este plan, con golden set ampliado y catálogo de fuentes. | el documento se genera a la par de los datos, sin contradicciones |
| **M9** | Guía de arranque genérica "cómo unir tu app al motor" (Sección 6.3): qué leer primero, qué adaptar, cómo armar tu propia skill de importación tomando `M7` como plantilla. Vive en `MOTOR/` (no en una app puntual). | seguir la guía paso a paso para una app nueva (o simulada) reproduce el golden set sin leer el motor completo de punta a punta |

Orden sugerido: **M1 → M2 → M3 → M4 → M-Dashboard → M7 → M9 → M8**, antes de tocar
nada de Machete a mano. M5, M6 y M-Obsidian son independientes y pueden ir en
paralelo o después. La verificación académica profunda (Sección 10) es una sesión
aparte, fuera del alcance de M1-M9.

## 12. Riesgo y alcance

- **Riesgo principal**: agregar teoría de memoria. Mitigación obligatoria: cada
  escala/acorde nuevo entra con su fuente citada (Sección 2, punto 6; Sección 7),
  verificada en las 12 tónicas, y con caso de control.
- **Riesgo de adopción**: que las apps futuras sigan copiando teoría a mano a pesar
  de la guía. Mitigación: la guía de arranque (M9) queda referenciada desde el
  `CLAUDE.md` de `APPS/` y de `MOTOR/`, y `JNGUITARRA_V2` (M7) sirve de
  ejemplo concreto y funcionando, no solo de teoría.
- **Nombres**: unificar grafías toca el copy de la UI de Machete Modal y los
  `<option>` de diagramas de mástil. No cambia el contenido técnico (pares
  `[pasos, semitonos]`), solo cómo se muestran y buscan los nombres.
- **QUINT no se toca por este plan**: sigue siendo el código fuente ejecutable del
  motor; este plan solo amplía el snapshot documental. Si una escala/acorde nuevo
  nace acá, el flujo correcto (regla de `MOTOR/CLAUDE.md`) es sumarlo
  primero a `CIRCULOS/src/music/`, luego al snapshot, luego a las apps.
- **Sin dependencia en caliente**: ninguna app importa ni invoca el motor en
  tiempo de ejecución (Sección 3, Sección 6.1) — esto no es negociable, para no
  crear acoplamiento entre proyectos que deben poder funcionar de forma
  independiente.
- **Fuera de alcance**: digitación de instrumento, audio/notación en pentagrama,
  patrones Coltrane, polichords, flechas de cadencia, y (por ahora) un formato o
  librería importable formal — solo se prepara el terreno (Sección 5).
- **Fuera de alcance (deferido a sesión aparte)**: verificación académica de
  detalle de las escalas exóticas y de los dominantes secundarios en menor, y la
  reorganización del motor en categorías (Sección 10).
