# plan_tonnetz2d.md — app "Plano", paso a paso

Cómo se construye. **Qué es y qué hace** está en `claude_tonnetz2d.md`, en esta misma carpeta — **leerlo primero**: acá se da por sabido el modelo `nota(i,j) = origen + i·5ªJ + j·3ªM`, la orientación de los ejes, el problema de la representación canónica, y por qué esto es un **proyecto independiente**, hermano de QUINT, no un submodo del Modo Tonnetz ni una carpeta adentro de su repo.

**Fecha:** 30/08/2026. **Estado:** plan escrito, sin código. Ninguna fase empezada. Revisado dos veces el mismo día: primero de "submodo del Modo Tonnetz" a "app aparte, dentro del repo de QUINT"; después, al sacar esta carpeta del repo de QUINT y subirla a `APPS NUEVAS/TONNETZ_PLANO/`, a **proyecto totalmente independiente** — ver `CLAUDE.md` de esta carpeta.

**Destinatario:** este documento está escrito para que **Claude Code, trabajando en VS Code**, lo ejecute fase por fase — sobre el proyecto `TONNETZ_PLANO/` una vez que exista (Fase T2D-0 lo crea), no sobre el repo `CIRCULOS`. Cada fase es un prompt independiente. No se pide más de una fase por prompt (regla 8 del `CLAUDE.md` de QUINT, que este plan sigue por costumbre aunque ya no viva en ese repo).

---

## Antes de escribir la primera línea

**Leer, en este orden:**

1. `claude_tonnetz2d.md` (esta misma carpeta) — el concepto de esta app y por qué es un proyecto independiente.
2. `../MOTOR_TEORIA/motor-teoria-musical.md` — el motor de teoría que este proyecto reimplementa. **Prerrequisito real**, no opcional: sin leerlo no hay con qué construir `lattice.ts` ni `shapes.ts`.
3. `../CIRCULOS/docs/claude_tonnetz.md` y `../CIRCULOS/docs/plan_tonnetz.md` — el Modo Tonnetz circular de QUINT (el Toro). Es el precedente teórico más cercano: ahí ya está verificada la retícula, las tríadas como triángulos, y la exclusión explícita de P/L/R (que acá sí se implementan). Léase por la teoría y por los problemas ya resueltos (escritura enarmónica acumulada, geometría que "está bien en el dato y mal en pantalla"), **no** como guía de integración — este proyecto no toca ningún archivo de `CIRCULOS`.
4. `../APPS_HOME/plan.md` — cómo funciona el portal desde el que se accede a esta app.

**Guardar en esta carpeta:** la lámina TONNETZ de goodmoodgroup en `referencias/tonnetz_goodmoodgroup.png`. Es el material contra el que se verifica todo lo geométrico. **Todavía no está guardada — sin ella, la Fase T2D-0 no se puede verificar y la T2D-1 no se puede cerrar.** El PDF de Cannas & Andreatta ya está copiado en `referencias/`.

**No hay `package.json` todavía.** A diferencia de la primera versión de este plan (que asumía el `package.json` de QUINT), acá el proyecto arranca de cero — la Fase T2D-0 incluye el scaffold. Referencia de stack a replicar, tomada de `CIRCULOS/package.json` el 30/08/2026: React 19.2 + TypeScript 6.0 + Vite 8.2 + Tailwind CSS 4.3, SVG nativo sin librerías de gráficos, estado local de React sin store global — mismo criterio que QUINT, por consistencia de mantenimiento futuro (una persona que sepa moverse en un proyecto sabe moverse en el otro), no porque haya una dependencia técnica real entre los dos.

---

## Decisiones ya tomadas con el usuario

| Punto | Decisión |
|---|---|
| Qué es | **Un proyecto independiente**, hermano de `CIRCULOS/` (QUINT) y de las demás apps de `APPS NUEVAS/` — no un submodo del Modo Tonnetz, ni una carpeta adentro del repo de QUINT. Revisado el 30/08/2026 dos veces: primero por acoplamiento (ninguna pieza que Plano necesita es de las que gobiernan el Toro), después por decisión de arquitectura general del usuario (cada app del portfolio es su propio proyecto). |
| Cómo se accede | Botón en el portal (`APPS NUEVAS/APPS_HOME/`), al lado de QUINT y Machete Modal. Puede empezar en estado "Próximamente". |
| Retícula | **Infinita, con paneo y zoom.** No una lámina acotada. |
| Audio | **Ninguno.** Solo visual. |
| Interacción | **Las cuatro**: hover previsualiza / clic fija; selección libre de nodos que la app nombra; figura arrastrable que transpone; recorridos y progresiones encadenadas con P/L/R. |
| Estética | Los mismos **valores** de los tokens de color de QUINT, copiados en el `index.css` propio de este proyecto; el mismo lenguaje visual de chips y botones segmentados, reimplementado liviano. Sin panel izquierdo de generador ni franja inferior de capas armónicas — Plano no tiene ese contenido. |
| Motor de teoría | **Reimplementado siguiendo `../MOTOR_TEORIA/`**, no importado de QUINT (son proyectos separados). Sumar las escalas y el acorde que faltan al catálogo (Fase T2D-1) se hace primero en QUINT (`CIRCULOS/src/music/`) y después se re-sincroniza el snapshot de `MOTOR_TEORIA/`. |
| Dónde se desarrolla | `APPS NUEVAS/TONNETZ_PLANO/`, proyecto propio con su propio `package.json`. Persistencia y exportación propias desde el primer commit. |
| Nombres de archivo | Sufijo `2d` en la lógica (`tonnetz2d`-algo), herencia de cuando había que evitar colisión con `diagram/layers/tonnetz.ts` de QUINT — ya no hace falta (proyectos separados), pero se mantiene por continuidad y porque distingue "malla del plano" de "malla del toro" en la prosa. |

## Reglas que aplican acá

Heredadas del `CLAUDE.md` raíz de QUINT — este proyecto no tiene su propio `CLAUDE.md` de reglas de trabajo, sigue las mismas por costumbre:

- **Archivos por debajo de las ~200 líneas**, una responsabilidad cada uno. Si crece, se parte en subcarpeta.
- **La lógica de la retícula no importa React**, en ningún momento — mismo principio que separa `music/`/`diagram/` de `components/` en QUINT.
- **No se avanza de fase sin haber probado la anterior en pantalla.**
- **Nada de lo que la fase no pide.** Sin abstracciones anticipadas ni carpetas vacías esperando una fase futura.
- **Cada subcarpeta nueva lleva su `CLAUDE.md`**, escrito en la misma fase que la crea.
- **La teoría musical no es una fase.** Los nodos son notas desde el primer dibujo, nunca placeholders.
- **Verificar las fórmulas contra fuente académica**, no contra la memoria del asistente. Ante duda de teoría, consultar a Juan.
- **Criterio de éxito del ~80%** por fase; los sub-pasos `(bloqueante)` se cumplen siempre.

---

## Mapa de archivos

Proyecto nuevo de punta a punta. Ningún archivo de QUINT se edita — cero enganches del lado de `CIRCULOS/`. El único punto de contacto es de **lectura**: `MOTOR_TEORIA/data/*.json` y `MOTOR_TEORIA/motor-teoria-musical.md`, que este proyecto lee para reimplementar (copiando valores/fórmulas, no importando módulos).

**Raíz del proyecto**

| Archivo/carpeta | Qué es |
|---|---|
| `package.json`, `vite.config.ts`, `tsconfig.json`, etc. | Scaffold estándar de Vite + React + TypeScript + Tailwind (Fase T2D-0). |
| `referencias/` | La lámina y el PDF académico — material de consulta, no código (ya tiene el PDF; falta la lámina). |

**Lógica sin React — `src/lattice/`** *(o el nombre que se le dé al scaffold; carpeta con su `CLAUDE.md`, sin importar React en ningún archivo)*

| Archivo | Exporta |
|---|---|
| `note.ts`, `transpose.ts`, `chordSymbol.ts`, `identifyChord.ts`, `scales.ts`, `triads.ts` (o el agrupamiento que convenga) | Reimplementación mínima del motor, siguiendo `../MOTOR_TEORIA/motor-teoria-musical.md` secciones 3, 4, 5, 6 y 8 — solo lo que Plano usa, no el motor entero de QUINT (dominantes secundarios, armonía negativa, progresiones del dataset iReal no hacen falta acá). |
| `lattice.ts` | `noteAt(origin, i, j, spelling)` → `Note`. `LatticePoint = { i, j }`. `AXES` = los tres pasos con su intervalo y su familia. `sameNote(a, b)` por clase de altura. |
| `position.ts` | `toScreen({i,j}, metrics)` → `Point`. `fromScreen(point, metrics)` → `LatticePoint` (el nodo más cercano). `LatticeMetrics = { cellWidth, rowHeight, origin }`. |
| `viewport.ts` | `visiblePoints(viewBox, metrics)` → `LatticePoint[]`, solo los que entran en el rectángulo visible, con un margen de una celda. `visibleEdges(points)` → aristas por familia. **Es el culling: nada se genera fuera de acá.** |
| `shapes.ts` | `canonicalShape(semitones: readonly number[])` → `readonly LatticePoint[]`, la representación más compacta. `ShapeCatalogEntry = { id, name, group, offsets }`. |
| `shapeCatalog.ts` | `SHAPE_CATALOG` — acordes, escalas y modos ya resueltos a offsets, derivados de `MOTOR_TEORIA/data/chord-formulas.json` y `scale-catalog.json` (más `sus2` y las 8 escalas nuevas, una vez sumadas al snapshot). No define teoría: la traduce. |
| `triangles.ts` | `trianglesIn(points)` → `Triangle2d[] = { vertices: [LatticePoint×3], root, quality, orientation }`. `triangleAt(point, orientation)`. |
| `transformations.ts` | `applyPLR(triangle, op)` → `Triangle2d`. `plrBetween(a, b)` → `'P' \| 'L' \| 'R' \| null`. |

**Con React — `src/components/`** *(carpeta con su `CLAUDE.md`; acá vive todo lo que necesita React: dibujo, estado, controles)*

| Archivo | Contiene |
|---|---|
| `PlanoShell.tsx` | El armazón de la pantalla: encabezado con el nombre de la app y un link de vuelta al portal, el `<svg>` central, y un panel lateral chico para el catálogo y los controles. Liviano — no hay panel izquierdo de generador ni franja de capas armónicas. |
| `LatticeSvg.tsx` | El `<svg>` del plano: `viewBox`, paneo, zoom propios. |
| `LatticeEdgeLayer.tsx` | Las aristas, **una `<path>` por familia**, no una línea por arista. |
| `LatticeNodeLayer.tsx` | Los nodos con su nota. |
| `TriangleLayer.tsx` | Los triángulos con su cifrado adentro. Detrás de los nodos. |
| `ShapeOverlay.tsx` | La figura previsualizada (hover) y las fijadas (clic). |
| `SelectionLayer.tsx` | Los nodos elegidos a mano y la etiqueta con el nombre que devuelve el motor. |
| `PathLayer.tsx` | El camino de la progresión entre triángulos, con el rótulo P/L/R en cada tramo. |
| `PlanoState.ts` | El estado completo de la app: familias de aristas visibles, triángulos on/off, escritura convencional/literal, sostenidos/bemoles, tonalidad activa, figuras fijadas, selección, camino. |
| `useLattice.ts` | Memoiza nodos visibles, aristas y triángulos a partir del `viewBox` actual. |
| `useShapePreview.ts` | El estado efímero del hover y la lista de figuras fijadas. |
| `useLatticeGestures.ts` | Paneo y zoom, agrupando eventos de mouse con `requestAnimationFrame` (mismo patrón que ya probó QUINT), con constantes propias de zoom mínimo/máximo — no hay ningún `diagram/layout.ts` ajeno del que heredarlas ni que proteger. |
| `ShapeCatalogControl.tsx` | El catálogo navegable: grupo → figura, con buscador. |
| `LatticeControl.tsx` | Familias de aristas, triángulos, escritura literal, camino. |
| `TonalityControl.tsx` | El control chico de tonalidad (doce tónicas + Mayor/Menor). |

**Verificación**

| Archivo | Contiene |
|---|---|
| `src/components/PlanoDebug.tsx` | Tablas propias de verificación (nodos con su nota, vecinos por nodo, triángulos con sus tres notas, catálogo de formas con sus offsets), alcanzables con un interruptor dentro de la propia app — pantalla de verificación propia, sin depender de la de QUINT. |
| `tests/lattice.test.ts` | Pruebas de la lógica pura de `src/lattice/`, con `node:test` (mismo runner sin dependencias que usa QUINT, disponible en cualquier proyecto con Node ≥ 22.18) o el runner que traiga el scaffold de Vite — decidir en la Fase T2D-0 y documentarlo. |

**Lo único que se recomienda tocar fuera de esta carpeta** (no son "enganches" de este proyecto sobre otro, son actualizaciones de QUINT que convienen hacerse en paralelo — ver Fase T2D-1):

- `CIRCULOS/src/music/collections/chords.ts` — sumar `sus2`, en su propio export, no en `CHORDS`.
- `CIRCULOS/src/music/collections/catalog/` — las 8 escalas que faltan.
- `MOTOR_TEORIA/data/chord-formulas.json` y `scale-catalog.json` — re-sincronizar el snapshot con lo de arriba.
- `APPS_HOME/AppRegistry` (o el mecanismo que defina `APPS_HOME/plan.md`) — sumar la entrada de Plano cuando pase de "Próximamente" a funcional (Fase T2D-9).

---

# LAS FASES

Diez fases. Las tres primeras no dibujan nada: son las que deciden si el modelo es correcto.

---

## Fase T2D-0 — Scaffold + el retículo, en tabla — *(bloqueante)*

Primero el proyecto existe; después, sin pantalla y sin depender de React, se decide si el modelo geométrico es correcto.

**Pasos**

1. Crear el proyecto `TONNETZ_PLANO/` con Vite + React + TypeScript + Tailwind (scaffold estándar, mismo criterio de versiones que QUINT — ver "Antes de escribir la primera línea"). Elegir y documentar el runner de tests (`node:test` nativo si el Node del entorno lo soporta bien, para no sumar una dependencia nueva sin necesidad — mismo criterio que QUINT).
2. Crear `src/lattice/` con su `CLAUDE.md`: qué contiene, qué expone, qué no le corresponde — y que no importa React.
3. La reimplementación mínima del motor (`note.ts`, `transpose.ts`, etc., ver "Mapa de archivos"), siguiendo `../MOTOR_TEORIA/motor-teoria-musical.md` secciones 3 y 4. Probarla contra los casos de control de la Sección 14 de ese documento antes de seguir — si algo no da igual, el problema está acá, no en el modelo del plano.
4. `lattice.ts`: `noteAt(origin, i, j, spelling)`. Transporta desde el origen por `i` quintas y `j` terceras Mayores. **Ojo con el precedente del toro** (`../CIRCULOS/docs/plan_tonnetz.md`, Fase T0): encadenar transposiciones acumula alteraciones. Acá el transporte se hace **una sola vez** con el intervalo compuesto en semitonos, y la escritura la resuelve la política elegida.
5. En el mismo archivo, `AXES`: las tres direcciones con su `LatticePoint` de paso, su intervalo (5ª justa, 3ª Mayor, 3ª menor — Sección 4 de `motor-teoria-musical.md`) y su `family` en `'quinta' | 'terceraMenor' | 'terceraMayor'`.
6. `position.ts`: `toScreen()` y `fromScreen()`. `x = i·W + j·(W/2)`, `y = j·H`. `fromScreen()` es la inversa redondeada — la va a usar el hover, así que tiene que ser exacta, no aproximada por búsqueda.
7. `viewport.ts`: `visiblePoints()`. Dado un rectángulo, devolver solo los nodos que caen adentro más un margen de una celda. **Sin esto no hay plano infinito posible**, así que va en la primera fase, no en la de dibujo.
8. `triangles.ts`: los dos triángulos por arista horizontal, con las dos plantillas de `claude_tonnetz2d.md`. La calidad sale de la reimplementación de `triadQuality()` (Sección 6); el nombre lo arma el componente al dibujar, no esta capa.
9. `src/components/PlanoDebug.tsx`: las tablas, con un montaje mínimo (puede vivir sola, sin el resto de la UI, hasta la Fase T2D-3).
10. `tests/lattice.test.ts`: las invariantes de abajo.

**Verificación — contra la lámina, nodo por nodo**

- [ ] Un nodo cualquiera tiene **exactamente 6 vecinos**, ni uno más.
- [ ] Horizontal = +7 semitonos; abajo-derecha = +4; arriba-derecha = +3.
- [ ] La fila que empieza en `E` da `E · B · F♯ · C♯ · G♯ · D♯ · A♯`, igual que la lámina.
- [ ] Debajo y a la derecha de `E` cae `G♯`; debajo y a la izquierda de `B`, también `G♯`.
- [ ] `(i+4, j)` y `(i, j+3)` devuelven la misma nota — la celda unidad de 12.
- [ ] El triángulo que apunta **arriba** sobre la arista `C–G` da **Cm** (C, G, D♯).
- [ ] El triángulo que apunta **abajo** sobre la misma arista da **C** (C, G, E).
- [ ] `A`, `E` y `C` forman **Am**; `A`, `E` y `C♯` forman **A**.
- [ ] `fromScreen(toScreen(p))` devuelve `p`, para 200 puntos al azar.
- [ ] `visiblePoints()` de un rectángulo de 3×3 celdas devuelve una cantidad acotada y estable.
- [ ] Los casos de control de la Sección 14 de `motor-teoria-musical.md` pasan contra la reimplementación de este proyecto.

**Éxito:** el proyecto arranca, las tablas coinciden con la lámina en toda la región medida, y los tests pasan.

---

## Fase T2D-1 — Las formas, en tabla — *(bloqueante)*

La fase más delicada del plan. Acá se decide si el catálogo de la lámina se puede reproducir, y es la única fase con un paso recomendado fuera de esta carpeta (en QUINT y en `MOTOR_TEORIA/`).

**Pasos**

1. **Completar el motor compartido con lo que falta — en QUINT primero.** Auditado: falta el acorde **sus2** (0-2-7) en `CIRCULOS/src/music/collections/chords.ts` — en su propio export, no en `CHORDS` (esa lista alimenta el desplegable "Cargar acorde" de QUINT; agregarle una entrada lo cambiaría sin que nadie lo haya pedido). Faltan en `SCALE_CATALOG` las escalas **pentatónica menor, pentatónica Mayor, blues, húngara menor, húngara Mayor, española heptatónica, flamenca y enigmática**. Las pentatónicas y la de blues no son heptatónicas ni simétricas en el sentido que ya tiene el catálogo de QUINT, así que piden decidir primero si `modesOf()` (que rota una escala madre asumiendo una letra por grado) les sirve tal cual o si necesitan escritura a mano como las simétricas — decidir con el usuario cómo se llama el grupo nuevo y qué agrupa antes de crearlo.
2. **Verificar cada fórmula contra dos fuentes**, según la regla 9: la propia lámina, que las dibuja nota por nota, y una referencia de teoría. **Si las dos no coinciden, no se implementa: se le pregunta a Juan.** No se escribe ninguna fórmula de memoria.
3. **Re-sincronizar el snapshot**: sumar `sus2` a `MOTOR_TEORIA/data/chord-formulas.json` y las 8 escalas a `scale-catalog.json`, con los mismos valores ya verificados en el paso 1 — no una segunda verificación independiente, la misma fuente para los dos lugares.
4. `shapes.ts` (en `TONNETZ_PLANO/`): `canonicalShape(semitones)`. Para cada intervalo, buscar todas las soluciones de `7i + 4j ≡ n (mod 12)` dentro de `i ∈ [−4,4]`, `j ∈ [−3,3]`, y elegir la combinación que minimiza el diámetro de la figura, con desempate estable (el que quede más compacto en `j`, después en `i`) para que la misma entrada dé siempre la misma salida.
5. `shapeCatalog.ts`: leer `MOTOR_TEORIA/data/chord-formulas.json` y `scale-catalog.json` (ya actualizados) y precalcular la forma de cada uno. **Una sola vez, en módulo**, no en cada render.
6. Agregar a `PlanoDebug.tsx` la tabla de formas: nombre, fórmula en semitonos, offsets resultantes y un dibujo ASCII de la figura.
7. Sumar a `tests/lattice.test.ts` las pruebas de las formas.

**Verificación — contra las figuras dibujadas en la lámina**

- [ ] **Acorde Mayor** = un triángulo que apunta abajo. **menor** = uno que apunta arriba.
- [ ] **Maj7** y **m7** = rombos de dos triángulos, como en la lámina.
- [ ] **Aumentado** = tres nodos en línea sobre el eje de 3ª Mayor.
- [ ] **Disminuido** = tres nodos sobre el eje de 3ª menor. **dim7** = cuatro.
- [ ] **Pentatónica Mayor** = la misma figura de la lámina, no una tira desparramada.
- [ ] Los **siete modos** dan siete figuras, y cada una es una traslación de la misma forma de la escala mayor con la tónica en otro nodo — que es lo que la lámina muestra abajo.
- [ ] `canonicalShape()` es determinista: misma entrada, misma salida, siempre.
- [ ] Ninguna figura del catálogo excede 4 columnas × 3 filas de extensión.
- [ ] Las 8 escalas nuevas aparecen en "Cargar escala" del Modo Escala de QUINT sin haber tocado nada de `components/panels/` — confirma que sumarlas a `SCALE_CATALOG` no rompió nada existente ahí.
- [ ] El snapshot de `MOTOR_TEORIA/data/*.json` sigue siendo JSON válido después de editarlo.

**Éxito:** las 15 formas de acorde y las 12 de escala de la lámina se reproducen. Si alguna no sale, **se anota cuál y por qué antes de seguir** — no se ajusta el algoritmo a mano para esa figura.

---

## Fase T2D-2 — Las transformaciones, en tabla

**Pasos**

1. `transformations.ts`: `applyPLR()` y `plrBetween()`, con las tres fórmulas de `claude_tonnetz2d.md`, verificadas contra `referencias/Cannas_Andreatta_Bridges2018.pdf` (ya copiado en esta carpeta).
2. Tabla en `PlanoDebug.tsx`: los 24 triángulos de una región y, para cada uno, sus tres vecinos por P, L y R.
3. Pruebas en `tests/lattice.test.ts`.

**Verificación**

- [ ] `P(C) = Cm`, `R(C) = Am`, `L(C) = Em`.
- [ ] Las tres son **involutivas**: aplicarlas dos veces vuelve al triángulo de partida.
- [ ] Cada una cambia **exactamente un vértice** del triángulo.
- [ ] Los dos triángulos que devuelve una operación **comparten un lado** en la malla.
- [ ] `plrBetween(a, b)` devuelve `null` cuando `a` y `b` no comparten lado.

**Éxito:** las tres operaciones son correctas y consistentes con la geometría.

---

## Fase T2D-3 — Plano en pantalla

La app existe y dibuja la trama. Nada más: sin figuras, sin selección, sin camino, sin tonalidad.

**Pasos**

1. `PlanoState.ts`: el estado completo de la app (ver "Mapa de archivos"), con sus defaults.
2. `PlanoShell.tsx`: el armazón — encabezado simple (nombre "Plano" + link de vuelta, inerte hasta que el portal exista), el `<svg>` central, un panel lateral chico.
3. `LatticeSvg.tsx`: el `<svg>` con su `viewBox` propio, paneo y zoom propios.
4. `useLattice.ts`: memoizar nodos, aristas y triángulos a partir del `viewBox` actual.
5. `LatticeEdgeLayer.tsx` y `LatticeNodeLayer.tsx`: aristas primero, nodos encima. Una `<path>` por familia.
6. `LatticeControl.tsx`: los tres switches de familias de aristas, prendidos por defecto.
7. `useLatticeGestures.ts`: paneo y zoom, con constantes propias de zoom mínimo/máximo, calibradas para un plano infinito, no para un anillo (acá no hay nada ajeno que respetar — es la ventaja de partir de cero).
8. `index.css` propio con los tokens de color copiados de QUINT (ver "Decisiones ya tomadas") — tema oscuro, acento naranja.
9. `CLAUDE.md` de `src/components/` al día.

**Punto a vigilar: el rendimiento y el zoom mínimo.** Con el zoom muy lejos, `visiblePoints()` puede devolver miles de nodos. Definir un **tope de nodos visibles** y que el zoom no pueda bajar de ahí. El precedente del toro avisa de lo contrario también: en su Fase T1 el dato estaba bien y **no se veía** porque el paso entre anillos era demasiado chico — medir el espacio real entre nodos antes de dar la fase por buena.

**Verificación**

- [ ] `npm run dev` (o el comando que defina el scaffold) levanta la app y arma la retícula sin tocar ningún control.
- [ ] Se ve la misma trama de la lámina, con la estética copiada de QUINT (tokens de color, tipografía).
- [ ] Cada familia de líneas se prende y apaga por separado, **y se nota en pantalla**.
- [ ] Se puede panear en las cuatro direcciones sin llegar a un borde.
- [ ] El zoom entra y sale sin saltos y sin caídas de fluidez perceptibles.
- [ ] `CIRCULOS/` sigue exactamente igual — no hubo ningún cambio ahí en esta fase.

**Éxito:** el plano se ve y se navega, en un proyecto que nunca tocó una línea de QUINT.

---

## Fase T2D-4 — Los triángulos y sus nombres

**Pasos**

1. `TriangleLayer.tsx`: los triángulos visibles con su cifrado en el baricentro. Detrás de los nodos.
2. Mayúscula para Mayor, minúscula para menor — la convención de la lámina, con los colores del tema copiado de QUINT, no los del póster.
3. Un switch "Acordes" en `LatticeControl.tsx` para apagarlos y dejar la trama pelada.
4. Cifrado en la notación activa (americano / latino) — interruptor propio.

**Verificación**

- [ ] Los nombres coinciden con los de la lámina en toda la región medida en la Fase T2D-0.
- [ ] Cambiar de americano a latino los reescribe todos.
- [ ] Cambiar Sostenidos / Bemoles (interruptor propio) reescribe nodos y cifrados de forma coherente entre sí.
- [ ] Con muchos triángulos visibles el texto no se amontona: por debajo de cierto zoom, los nombres se ocultan y quedan solo las figuras.

**Éxito:** la malla se lee como la lámina.

---

## Fase T2D-5 — El catálogo de figuras: hover y clic

La primera de las cuatro interacciones.

**Pasos**

1. `ShapeCatalogControl.tsx`: el catálogo navegable, agrupado (Acordes / Escalas / Modos) con buscador por nombre.
2. `useShapePreview.ts`: el estado efímero del hover y la lista de figuras fijadas.
3. `ShapeOverlay.tsx`: dibujar la figura sobre la malla — nodos iluminados, contorno de la forma, y la fundamental marcada.
4. Hover sobre un nodo → figura previsualizada con ese nodo como fundamental. Salir → se borra.
5. Clic → la figura se fija y se acumula. Clic sobre una fijada → se saca ("clic de nuevo saca el foco").
6. Un botón para limpiar todas las fijadas.

**Punto a vigilar: el hover a alta frecuencia.** El gesto de mouse tiene que agrupar sus avisos a React con `requestAnimationFrame` (ya resuelto en `useLatticeGestures.ts`), no abrir un camino nuevo que dispare un render por evento crudo del mouse.

**Verificación**

- [ ] Elegir "Mayor 7" y pasar por `C` dibuja el rombo de C, E, G, B.
- [ ] Mover el mouse por la malla mueve la figura sin parpadeo ni retraso.
- [ ] Salir de la malla la borra entera.
- [ ] Clic fija; se pueden acumular al menos cinco sin que se pisen ilegiblemente.
- [ ] Las notas iluminadas son las correctas para cada fundamental, verificado contra la reimplementación de `buildScale()` y el catálogo de acordes.
- [ ] Las figuras fijadas sobreviven al paneo y al zoom, pegadas a sus nodos.

**Éxito:** el gesto central de la app funciona y es fluido.

---

## Fase T2D-6 — Selección libre y análisis inverso

La segunda interacción. **Es la que menos código nuevo pide**, porque el motor reimplementado ya la resuelve.

**Pasos**

1. `SelectionLayer.tsx`: los nodos elegidos a mano, con un marcador distinto del de las figuras del catálogo.
2. Cliquear nodos sin figura activa los agrega a la selección; volver a cliquear los saca.
3. Llamar a la reimplementación de `identifyChordName(notes, notation)` (Sección 8 de `motor-teoria-musical.md`) y mostrar el resultado. **Mostrar todas las lecturas, no una sola** — la función devuelve `"Fam6 / Rem7♭5"` a propósito: las dos son válidas.
4. Cuando ninguna lectura calza, decirlo con todas las letras: *"no forma un acorde del catálogo"*, con las notas y los intervalos listados. **Nunca inventar un nombre.**
5. Un inspector con las notas, los intervalos desde la nota más grave elegida, y los grados si hay Tonalidad activa (`TonalityControl.tsx`).

**Verificación**

- [ ] Elegir C, E y G da **C**.
- [ ] Elegir C, E♭ y G da **Cm**.
- [ ] Elegir F, A♭, C y D da las dos lecturas: **Fam6 / Rem7♭5**.
- [ ] Elegir dos notas sueltas no inventa un acorde: dice el intervalo.
- [ ] Elegir cuatro notas sin forma reconocible lo dice, y lista los intervalos.
- [ ] Los mismos casos verificados contra la tabla de shapes de `MOTOR_TEORIA/data/chord-shapes.json`.

**Éxito:** el análisis inverso funciona y es honesto sobre lo que no sabe.

---

## Fase T2D-7 — Arrastre, camino y P/L/R

Las dos interacciones que quedan.

**Pasos**

1. **Arrastre:** una figura fijada se puede tomar y mover. Al soltar, se recalcula la fundamental desde el nodo de destino con `fromScreen()`. La forma **no se recalcula**: es la misma, trasladada. Mostrar el nombre nuevo mientras se arrastra.
2. `PathLayer.tsx`: cliquear triángulos sucesivos arma un camino y lo dibuja entre sus baricentros.
3. Para cada tramo, llamar a `plrBetween()` y rotular **P**, **L** o **R** cuando los dos triángulos comparten lado.
4. Cuando no comparten lado, dibujar el tramo igual pero sin rótulo — no toda progresión es neo-riemanniana, y decir lo contrario sería falso.
5. Marcar el **vértice que se mueve** en cada transformación: es lo que hace visible la conducción de voces.
6. Botones para deshacer el último tramo y limpiar el camino.

**Verificación**

- [ ] Arrastrar un acorde Mayor de `C` a `G` lo convierte en G Mayor, con la misma forma.
- [ ] El arrastre no deforma la figura ni pierde su fundamental.
- [ ] `C → Am → F → G` se dibuja como camino; el tramo `C → Am` se rotula **R**.
- [ ] `C → Cm` se rotula **P**; `C → Em`, **L**.
- [ ] `C → F♯m` **no** se rotula: no comparten lado.
- [ ] En cada tramo rotulado se ve cuál es la única nota que se movió.

**Éxito:** las cuatro interacciones pedidas están completas y funcionan juntas.

---

## Fase T2D-8 — Tonalidad, estilo, exportación y persistencia

Todo propio, desde el primer commit — este proyecto nunca tuvo nada "transversal" de QUINT del que depender.

**Pasos**

1. **Tonalidad:** `TonalityControl.tsx` — doce tónicas + Mayor/Menor. Con la tonalidad activa, iluminar el bloque de nodos y poner los grados romanos sobre sus triángulos diatónicos, con la reimplementación de `romanNumeralsOf()`/`diatonicChords()` (Sección 6 de `motor-teoria-musical.md`). Atenuar lo de afuera. El vii° queda fuera del bloque — eso es correcto, no un bug (mismo hecho que documenta el Modo Tonnetz de QUINT para el toro).
2. **Estilo:** los tokens de color ya viven en el `index.css` propio desde la Fase T2D-3. Si se quiere un tema Oscuro/Claro como el de QUINT, se agrega acá, con su propio mecanismo — no hay ningún `data-diagram-theme` ajeno que reusar.
3. **Escritura literal:** el interruptor de la política enarmónica de `claude_tonnetz2d.md`. Convencional por defecto.
4. **Exportación:** función propia, pensada desde el origen para una relación de aspecto libre (no cuadrada) — rasteriza el rectángulo visible tal cual se ve.
5. **Guardar / cargar:** documento propio en su propia clave de `localStorage` (superficie visible, figuras fijadas, selección, camino, tonalidad) — esquema propio, sin relación con el de QUINT.

**Verificación**

- [ ] Con Tonalidad en Do Mayor, los seis acordes diatónicos quedan iluminados con sus grados.
- [ ] Cambiar de tonalidad mueve el bloque, sin recalcular la malla.
- [ ] Los botones de exportación producen una imagen del plano tal como se ve, con su relación de aspecto real.
- [ ] Guardar el estado y volver a abrirlo restituye todo.

**Éxito:** la app se comporta como una pieza completa y prolija, sin ninguna dependencia oculta de nada externo.

---

## Fase T2D-9 — Incorporación al portal y limpieza

**Pasos**

1. Sumar la entrada de Plano al mecanismo de `APPS_HOME/` (ver `APPS_HOME/plan.md`) — pasa de "Próximamente" a botón funcional.
2. Repasar tamaños de archivo: nada por encima de ~200 líneas; lo que creció, se parte.
3. `CLAUDE.md` al día en todas las carpetas del proyecto.
4. Cerrar este documento con el registro de desvíos: qué se hizo distinto del plan y por qué. **Esa sección es la parte más útil del documento a los seis meses** — los planes de QUINT lo demuestran.
5. Confirmar que `CIRCULOS/src/music/collections/` y `MOTOR_TEORIA/data/*.json` quedaron re-sincronizados desde la Fase T2D-1 (no solo uno de los dos).
6. Lint, tests y build del proyecto propio en verde.

**Verificación**

- [ ] El portal muestra QUINT, Machete Modal (si ya existe) y Plano, las tres funcionando.
- [ ] `CIRCULOS/` (QUINT) sigue exactamente igual que antes de empezar este plan.
- [ ] Los tests de `TONNETZ_PLANO/` pasan, incluidos los nuevos.
- [ ] El build de `TONNETZ_PLANO/` compila sin errores de tipos.

---

## Matriz de controles — Plano frente al Toro

No son alternativas del mismo control — es una comparación de qué ofrece cada experiencia, porque son dos proyectos distintos que muestran la misma teoría.

| Control | Toro (Modo Tonnetz, adentro de QUINT) | Plano (proyecto propio) |
|---|---|---|
| Generador de anillo | sí (heredado de QUINT, aunque fijo a quintas en este modo) | no aplica |
| Escritura Sostenidos / Bemoles | sí, transversal de QUINT | sí, control propio |
| Escritura literal (enarmónica) | no | **sí** |
| Anillos concéntricos | fijos | no aplica |
| Familias de aristas | sí | sí |
| Triángulos con cifrado | sí | sí |
| Ventana giratoria | sí | no |
| Arpegios numerados | sí | no |
| Los dos giros | sí | no |
| Paneo y zoom sobre plano infinito | no | **sí** |
| Catálogo de figuras (hover / clic) | no | **sí** |
| Selección libre + análisis inverso | no | **sí** |
| Figura arrastrable | no | **sí** |
| Camino de progresión + P/L/R | no | **sí** |
| Tonalidad con grados | sí, transversal de QUINT | sí, control propio |
| Estilo, exportación y presets | sí, compartidos con QUINT | sí, propios |

---

## Riesgos

Los seis de `claude_tonnetz2d.md` valen tal cual. Los que más probablemente frenen una fase:

1. **La forma canónica** (Fase T2D-1). Si el algoritmo no reproduce las figuras de la lámina, la app pierde su contenido. Es bloqueante a propósito.
2. **El rendimiento del plano infinito** (Fase T2D-3). El culling y el tope de nodos visibles van desde la primera fase de dibujo, no como optimización posterior.
3. **Las 8 escalas y `sus2` viven en dos lugares** (`CIRCULOS/src/music/` y el snapshot `MOTOR_TEORIA/`) — el único punto de este plan con un paso recomendado fuera de `TONNETZ_PLANO/`. Se verifica en el mismo paso, no en dos pasadas separadas.
4. **La reimplementación del motor se desvía de `MOTOR_TEORIA/` con el tiempo.** Correr los casos de control de la Sección 14 de `motor-teoria-musical.md` en la Fase T2D-0 y de nuevo si algo del motor reimplementado cambia.

No hay ningún riesgo de romper QUINT: este proyecto no edita ningún archivo de `CIRCULOS/` — el punto 3 es una recomendación de mantenimiento paralelo, no una edición hecha desde acá.

---

## Criterio de éxito de la app

Que el usuario pueda:

1. Abrir el portal, elegir **Plano** y ver la retícula de la lámina, con una estética inspirada en la de QUINT.
2. Recorrerla con paneo y zoom sin llegar nunca a un borde.
3. Elegir cualquier acorde, escala o modo del catálogo y verlo aparecer bajo el mouse, nota por nota, sobre cualquier fundamental.
4. Arrastrar esa figura y ver que **la forma no cambia** — que es la idea entera del Tonnetz.
5. Marcar notas a mano y que la app le diga qué acorde forman, con todas las lecturas válidas.
6. Encadenar acordes y ver P, L y R sobre la malla, con la nota que se mueve marcada.
7. Exportarlo en PNG o PDF para llevarlo a una clase.
8. Volver al portal y entrar a QUINT o a Machete Modal sin que nada de Plano haya dejado rastro.

Y que QUINT no haya cambiado un solo comportamiento por culpa de este plan.

---

## Documentos relacionados

- `claude_tonnetz2d.md` (esta misma carpeta) — qué es y qué hace esta app. **Prerrequisito de lectura.**
- `../MOTOR_TEORIA/motor-teoria-musical.md` — el motor de teoría que este proyecto reimplementa.
- `../APPS_HOME/plan.md` — el portal desde donde se accede a Plano.
- `../CIRCULOS/docs/claude_tonnetz.md` y `../CIRCULOS/docs/plan_tonnetz.md` — el Modo Tonnetz circular de QUINT. El precedente teórico más cercano.
- `../CIRCULOS/CLAUDE.md` — las reglas de trabajo de QUINT, que este plan sigue por costumbre.
