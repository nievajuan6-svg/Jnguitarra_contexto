# Plan: "Machete Modal" — de dashboard de análisis a herramienta de estudio

> **Estado: 🟡 abierto — F0 cerrada el 30/09/2026 (migración `0045` ejecutada, 1.410 temas
> sembrados, API probada en localhost con y sin sesión). F1 hecha en código el 1/10/2026,
> visto y aprobado por Juan. F2 hecha en código el 1/10/2026 (falta ejecutar la migración
> `0046` y su 👁 checkeo visual); siguiente: F2b (mástil de escalas).**
> F0 probada con Vitest (26 tests de teoría contra el corpus completo, 450 en la suite),
> `typecheck` y `lint`; ver `docs/bitacora.md` (30/09/2026). Plan reescrito el 30/09/2026. Reemplaza al
> plan del 29/09/2026 (que arreglaba el HTML de 2 MB). Cambió la premisa: la app se
> **reconstruye con la arquitectura de Diagramas de mástil** (molde `<Herramienta>`,
> `marcado.ts` + un `.js` vanilla en `public/herramientas/`), con los temas en **Supabase**
> y la teoría en un módulo compartido.
>
> **Convención:** **[V]** = verificado (leí el código, corrí Node o probé en un navegador).
> **[S]** = supuesto o inferencia mía. Cada fase, al cerrarse, actualiza esta caja con qué
> se probó y cómo.

## 0. Decisiones de Juan (30/09/2026)

| # | Decisión | Consecuencia |
|---|---|---|
| 1 | **Sin React.** Se usa la arquitectura de `diagramas-mastil`: `marcado.ts` + `public/herramientas/<id>.js`, con ayuda guiada y botón de comentarios | React queda para QUINT y, a largo plazo, para un repo aparte con las apps (fuera de este plan) |
| 2 | **Los temas viven en Supabase.** Otras apps podrán leerlos | tabla + API + RLS (fase F0) |
| 3 | **El formato final de los temas lo define el motor de teoría** (app aparte de Juan, separada de la web por ahora) | la tabla nace con `formato_version`; la regla para cuando se trabaje en el motor está en `src/herramientas/REGLAS_MOTOR.md` |
| 4 | **La importación masiva la hace el motor**, no la web | skill aparte: `docs/plan_skillteoria.md` |
| 5 | **Diseño = el de las otras herramientas:** modos arriba, panel izquierdo transversal, panel derecho de exportar, panel inferior con lo propio de cada modo, **SVG central** de previsualización | ver §4 |
| 6 | **El entregable es texto por ahora, agregar luego de implementar todo el plan una ultima fase de export png, y pdf** (TXT/Markdown). Sin ChordPro, PDF ni diagramas de guitarra por ahora. Público: **músicos en general** (no solo guitarra) | la guía no asume instrumento |
| 7 | **Procedencia del dataset:** se documenta, la decisión es de Juan después | ver §9 |
| 8 | **Enharmónicos:** nunca dobles alteraciones. `Bbbm7` se escribe `Am7`, con una nota en el archivo | política de F0 |
| 10 | **El modo Resumen queda fuera** (1/10/2026): esa tabla es del motor de teoría; se va a exportar al motor más adelante, sin fecha. Por ahora el modo no existe en la interfaz (el código viejo sigue en la app publicada hasta F6) | modos = Estudiar · Progresiones · Tonalidades · Escalas por acorde. **Pendiente anotado también en §9** |
| 11 | **Escalas en el mástil, enlazadas con el generador de Diagramas de mástil** (solo escalas; los acordes de guitarra siguen fuera) | nueva fase **F2b**; se usa en Estudiar, en Escalas por acorde y en Exportar (§6) |
| 12 | **El machete se ve como una partitura de estudio, no como Markdown** (1/10/2026): fondo claro tipo papel, líneas de compás bien ordenadas, cifrado grande. Juan pasa una imagen o descripción de referencia antes de F1.3 | el SVG central se diseña contra esa referencia |
| 13 | **Mástil de escalas (guitarra):** 15 trastes y 6 cuerdas, escala completa, con el selector de etiquetas de Diagramas de mástil (grados / números / Do o C) y la opción de resaltar la **tónica del acorde** (no solo la de la escala) | detalle en F2b |
| 14 | **Reproductor en *Estudiar*:** botón Play con metrónomo; una línea de tiempo recorre el machete y la escala del acorde en curso aparece sola. Tempo y compás salen del tema. **Como la fuente no trae ritmo, los acordes de un compás se reparten en partes iguales** (se avisa) | nueva fase **F2c** |
| 15 | **Exportar una lista de escalas con sus dibujos** (todas las del tema, una por hoja o varias hojas/archivos) | en F3; PDF con la impresión del navegador (sin librerías) |
| 16 | **Referencia visual: `public/SVGMACHETE.png`** («There Is No Greater Love», manuscrito de Juan, 1/10/2026). El SVG central imita esa hoja: título manuscrito, autor arriba a la derecha, compás en la clave, **4 compases por renglón**, sin pentagrama, barras de compás gruesas (dobles al inicio y en los cambios de sección), acorde arriba a la izquierda del compás (dos acordes: uno a cada lado), signo de repetición `%` cuando el compás repite al anterior | ver §4b |
| 17 | **Escalas sobre el cifrado:** hasta **2 nombres de escala por acorde**, cada uno en **rojo, azul o verde**; debajo del acorde, una fila de **grados** también en 3 colores. Los pone el usuario compás por compás (con una sugerencia inicial) | ver §4b |
| 18 | **Pasar el mouse por el nombre de una escala muestra la escala** (mástil de F2b). En *Play* se actualizan solas, y si el acorde tiene dos escalas se ven las dos | F2b + F2c |
| 19 | **Metrónomo con parámetros:** velocidad y volumen, con lugar para sumar más (Juan los define después) | F2c |
| 20 | **Selector de tipografía: todo manuscrito o todo imprenta** (nunca mezclado) — título, acordes, escalas y grados cambian juntos. Vale también para el PNG/PDF exportado | en el panel izquierdo; ver §4b |
| 21 | **Datos: manda la base** (1/10/2026). La imagen de referencia es solo del aspecto del SVG, no de la armonía; no se corrige «There Is No Greater Love» por ahora | los hallazgos de §4b quedan como nota para el motor |
| 22 | **Botón «Escalas sugeridas»:** cada clic reparte escalas al azar **entre las que sirven para ese acorde** (la principal y las alternativas de la teoría), no escalas cualquiera. Juan va a ajustar la teoría pronto | F2b; la teoría de acorde→escala queda aislada en `teoria.js` para poder cambiarla |
| 23 | **Fuente manuscrita: Caveat**, la que Diagramas de mástil y Hojas de arreglos *nombran* pero **nunca cargan** [V] (sin `@font-face` ni `next/font`: sin Caveat instalada cae a Segoe Script o Bradley Hand). Se carga de verdad con `next/font` solo en esta página; arreglar las otras dos herramientas es un paso aparte | F1 |
| 24 | **Progresiones = editor de hoja propia** (1/10/2026, idea de Juan): el SVG se ve como el visor del tema (compases, barras, acordes, escalas), pero se edita: cambiar un acorde, agregar o borrar compases, **máximo 2 acordes por compás**, varios renglones hasta una hoja **A4** completa (y más de una hoja si hace falta), con escalas por compás como en Estudiar. Reemplaza lo que era el modo «Progresiones» de la app vieja (estadística de patrones) | nueva fase **F4** (§6); depende de F2b (escalas) y de los serializadores de F3. **Decidido (1/10):** el editor **arranca con una plantilla de un tema** (ej. *Autumn Leaves*) con escalas sugeridas, grados por acorde y visualización de escalas ya activados, para mostrar la app; lleva un selector de tonalidad y, como primer ejemplo, un ii-V-I con sus escalas. De la estadística de patrones: cada progresión encontrada se podrá **agregar al editor** o **verse dentro de un tema** (idea de Juan, forma por definir). **Sin decidir:** si se conservan los modos *Tonalidades* y *Escalas por acorde* (ver conversación del 1/10: lo que hacían lo cubren Estudiar y Progresiones) y si las hojas se guardan en la cuenta |
| 25 | **Solo dos modos, con estos nombres** (1/10/2026): **Estudio** (antes «Estudiar») y **II V I** (antes «Progresiones»; es el editor de la decisión 24). Se ocultan *Tonalidades* y *Escalas por acorde*: lo que hacían lo cubren los filtros del buscador (tonalidad, estilo, autor: F2.6) y las escalas que aparecen al tocar un acorde (F2b, F4). Si hace falta, un glosario de escalas se agrega después | el rail tiene 2 fichas; la estadística de patrones de la app vieja pasa a ser una función del modo II V I |
| 26 | **Compases por renglón: «Auto» por defecto** (1/10/2026, pedido de Juan: que el selector se pueda apagar y el tema vuelva a su estado original, con renglones de 4, 5 o 6 compases «por las barras de repetición»). **La base no trae el armado original** (ni saltos de renglón, ni barras de repetición, ni casillas de 1.ª/2.ª vez: solo cifrado y sección por compás, y cada tema viene «desplegado») [V]. Lo más parecido que se puede hacer: **Auto = por secciones**: cada sección empieza renglón; lo ordinario va de a 4 y lo que no cuadra se reparte parejo en renglones de hasta 6 (10 → 5+5, 9 → 5+4, 14 → 5+5+4); los renglones de más de 4 compases tienen los compases más angostos. 4 / 6 / 8 fijan la cantidad | las **barras de repetición y las casillas quedan para el importador del motor** (§8, punto 7): la hoja las dibujará cuando el dato exista. No se adivinan: 170 de 1.410 temas tienen un bloque de 4 u 8 compases repetido literal, pero eso no distingue una repetición real de una coincidencia |
| 27 | **Jerarquía visual y color** (1/10/2026): en cada compás, de arriba abajo, el **cifrado** (original, o transpuesto si el usuario lo pide) › el **grado** › los **nombres de escala**, cada nivel un escalón más chico. **Todo en negro por defecto**; un botón «Colores» pinta los grados y los nombres de escala, nunca el cifrado. Los botones de escalas, de Exportar y de la vista previa son **negros, lisos y planos, sin borde** (activo = texto subrayado y en negrita), y las marcas del mástil son **todas negras** (la raíz del acorde lleva un aro extra, el inicio de la escala un aro punteado). *(El estado activo de los botones se corrigió en la decisión 34: es naranja.)* | hecho |
| 28 | **Exportar = solo PNG (fondo blanco) e Imprimir / PDF, con botón «Previsualizar».** **Sin TXT, sin Markdown y sin JSON para reimportar.** La lista de escalas con sus mástiles va opcional (casilla) en la impresión y la vista previa, y hay «Escalas en PNG». El modelo de texto de la guía (plan §5) se descartó | hecho; el código de `guia.js` se borró |
| 29 | **El machete queda fijo a todo el ancho** (zoom 100 %) y no se achica al agregarle funciones: si es más alto, el visor scrollea. Acercar, alejar y «Ajustar a pantalla» son siempre **elección del usuario**, nunca automáticos | hecho |
| 30 | **El reproductor con metrónomo (F2c) queda para después del primer MVP sin sonido**; el teclado para elegir acordes también. Antes de eso: terminar y probar lo de ahora, y que quede bonito | pospuesto |
| 31 | **Geometría del compás, según el manuscrito** (1/10/2026, Juan): el **acorde va ARRIBA del compás**, el **grado justo debajo** (un poco más chico) y los **nombres de escala ADENTRO del compás**, entre las barras (hasta dos). La altura del renglón es siempre la misma (162 u.), con o sin grados y escalas: la hoja no cambia al activarlos | hecho (`dibujo.js`, `hoja.js`) |
| 32 | **Todo en una pantalla, sin scrollear** (1/10/2026, Juan): **izquierda** = tema, filtros y los **datos del tema**; **centro** = el machete; **derecha** = la **escala elegida** (chips + mástiles, uno debajo del otro) y **Exportar** compacto; **abajo** = **una sola línea de botones** (escalas sugeridas, borrar, grados, colores, ver escalas, rótulo del mástil, T). Se sacó el panel de abajo alto y su manija de alto | hecho |
| 33 | **Reorganización de la pantalla, 2.ª vuelta** (1/10/2026, Juan): (a) el **filtro de tonalidades se va** («no tiene sentido»): la tonalidad es el **selector del tema abierto** (llevarlo a otra tonalidad); (b) los **datos del tema suben a la fila de arriba, al lado de los modos**, y a continuación **Ayuda (iluminada, como en Diagramas de mástil), pantalla completa y Comentarios**; (c) **se quita el botón de favorito**; (d) **se quita la lista fija de temas**: solo hay un **autocompletado** del buscador, que va detectando el tema a medida que se escriben letras (mouse o flechas + Enter + Esc; primero los que empiezan con lo escrito). Sin lista y sin favorito, **Favoritos y Recientes se descartaron** (F2.2): se borraron el módulo del navegador, las rutas `/api/temas/mios` y `/api/temas/[id]/mio`, `datos/temasUsuario.ts` y la migración `0046` (que nunca se había ejecutado). Se mantiene el filtro de **estilo** | hecho |
| 34 | **Botones y paneles, 3.ª vuelta** (1/10/2026, Juan): (a) **seleccionado = naranja** (como en las demás herramientas); sin seleccionar, **negro liso y plano sin borde** — corrige la decisión 27, que había dejado el activo subrayado; (b) **«Colores» va en el encabezado del panel de la derecha** (es solo para las escalas); (c) **«Borrar escalas» se quita**; (d) **«Ver escalas» apagado oculta las escalas** (machete, panel y exportar; se guardan y reaparecen al prender) **y achica el panel de la derecha** (queda angosto, solo con Exportar) para que el machete gane el lugar; «Escalas sugeridas» lo enciende si estaba apagado; (e) **los dos paneles laterales se ensanchan arrastrando su borde** (manija más ancha para agarrarla; la de la derecha es nueva y recuerda su ancho) | hecho |
| 35 | **Los datos del tema van DENTRO del dibujo** (1/10/2026, Juan): se quita la franja de datos de arriba de la pantalla. En el SVG, el **estilo** va debajo del nombre del autor (arriba a la derecha) y el **tempo** («♩ = 120») debajo de la tonalidad (arriba a la izquierda); el compás ya está a la izquierda del primer renglón. **Ya no se muestran en ningún lado** la cantidad de compases, la forma (ABA…) ni los avisos de grafía y de acordes sin reconocer (estos últimos siguen marcados en rojo en el dibujo). Por eso se borró `derivarForma` de `teoria.js` (sin uso) | hecho |
| 36 | **Las funciones de escalas se despliegan a la derecha de «Ver escalas», en la barra de abajo** (1/10/2026, Juan): separadas del resto por una **línea fina**, aparecen (1) el **rótulo de las notas del mástil, con los símbolos visuales `I · 1 · Do · C`** (antes decía «Grados / Números / Do / C»), (2) la **T** de la tónica, (3) **dos menús desplegables** con las escalas que sirven para el acorde elegido (ranura 1 = rojo, ranura 2 = azul con «Colores») y (4) el botón **Colores**. **Con «Ver escalas» apagado (negro) nada de eso se ve.** Las fichas de escalas y «Colores» salen del panel de la derecha, que queda solo con el mástil y Exportar. «Escalas sugeridas» y «Grados por acorde» se quedan a la izquierda de «Ver escalas», siempre visibles | hecho |
| 37 | **«Notación» de la izquierda = solo C / Do** (1/10/2026, Juan): ya no cambia entre cifrado y grados (eso lo hace «Grados por acorde»); solo elige si los **nombres de los acordes** se escriben en americano (`Bb`) o en solfeo (`Sib`). Sigue la elección también la tonalidad del dibujo, las opciones del selector «Tonalidad del tema» y los títulos de los mástiles. **El modo II V I es lo próximo** | hecho |
| 9 | **Cada fase termina con un checkeo de código** (sin código muerto) y, cuando hay algo visual, con un checkeo visual de Juan | subpaso final fijo |

## 1. El pedido y de dónde salió

**El pedido:** elegir una canción y tener un machete para estudiarla, con una interfaz mucho
más simple y un archivo de texto bien hecho.

La app de hoy es `public/apps/machete-modal/index.html` (2.050.495 bytes [V]), servida por
la reescritura `/apps/machete-modal/embed` (`next.config.ts:177`) y embebida en un iframe
por `src/ui/AppEmbed.tsx`. Es un dashboard de 6 pestañas que abre en "Progresiones", donde
el tema se busca dos veces (Temas y Exportar) y de ahí no se vuelve. [V]

**Dataset actual** (medido con Node sobre el `const D` del HTML) [V]:

| Dato | Valor |
|---|---|
| Temas | 1.410 · 24 tonalidades · 18 estilos · 17 categorías · 40.488 compases |
| `nb === b.length` / `sc.length === b.length` | 1.410 / 1.410 — número de compás y sección derivables para todos |
| Formas colapsadas | ABA 539 · A 223 · AB 214 · ABAC 145 · ABC 115 (son standards) |
| Compases con 2+ acordes | 14.383 (35,5 %) — **la fuente no tiene ritmo**: la guía no finge ser un lead sheet |
| Acordes fuera de la gramática de grados | 6.837 compases (16,9 %) · 454 de 1.058 acordes distintos |
| Tonalidades | 55 % en bemoles (F 256 · C 237 · Eb 214 · Bb 172 · G 120 · Ab 78) |

## 2. Los bugs de la app actual (se resuelven en el diseño nuevo, no con parches)

La app publicada se **reemplaza** (F6), no se parcha. Los bugs sirven como casos de test
de la teoría nueva y como criterio de que el reemplazo no los hereda.

- **B1 — Imprimir no sirve. [V] (probado 30/09/2026 en Chromium headless con emulación de
  impresión, tema de 41 compases; no se imprimió en papel).**
  El `@media print` son 4 líneas (`index.html:150`). Confirmado: el texto queda en `#e6e3da`
  (claro), el navegador no imprime el fondo oscuro; la barra de pestañas se superpone al
  encabezado; el área mide ~11.900 px y sale en 8 hojas; no hay `break-inside:avoid`.
  Los defectos de márgenes y de acordes partidos entre hojas siguen siendo **[S]**.
- **B2 — El machete transportado no es el tema. [V]** `songChartHTML()`/`songTxt()`
  reconstruyen el acorde **desde el grado**, no desde el cifrado real. La gramática tiene 11
  sufijos; el corpus, además, `9, 11, 13, b9, #9, #11, b13, #5, sus4, 6/9, alt, omit`.
  Ejemplos: `D9`→`D7`, `C7b9`→`C7alt`, `F-6`→`Fm6`, `Eb^7`→`Ebmaj7`. Afecta 6.837 compases.
  **Arreglo de diseño:** el cifrado real es la fuente de verdad y se transpone por
  semitonos; los grados se derivan solo para mostrar.
- **B3 — Dobles alteraciones. [V]** `spell()` produce `Bbbm7`, `Ebbm7`, `BbbmMaj7` (4.948
  casos al pasar a las 5 bemoles más usadas). **Política (decisión 8):** enarmonía simple
  (`Bbbm7` → `Am7`) y una nota en el archivo cuando hubo cambio de grafía.
- **B4 — `splitDeg` con ramas idénticas. [V]** (`index.html:515`): un grado desconocido
  sale de `chordName()` como token crudo, y `minorFam()` degrada `7alt` a `m7`. **Diseño
  nuevo:** un acorde no reconocido se marca `REVISION` y nunca se imprime como si estuviera
  bien.
- **B5 — Chart.js fuera de la CSP. [V]** `cdnjs` no está en `script-src`; hoy no rompe
  porque la CSP es `Report-Only`. **Diseño nuevo:** sin dependencias de terceros en el
  cliente; los gráficos van en SVG propio.

Además [V]: cero persistencia (`localStorage` no aparece), y `renderExport()` resetea la
tonalidad al elegir otro tema.

## 3. Arquitectura

Molde de `diagramas-mastil` [V]: la página es una cáscara en `src/app/`, el HTML vive en
`src/herramientas/<id>/marcado.ts`, la lógica en `public/herramientas/<id>.js` (vanilla),
la ayuda en `ayuda.ts`, el botón de comentarios sale solo (`machete-modal` ya está en
`AppHerramienta`).

| Pieza | Dónde | Notas |
|---|---|---|
| Página | `src/app/apps/machete-modal/page.tsx` monta `<Herramienta id="machete-modal" …/>` | la URL y la protección de `rutas.ts` no cambian |
| Marcado (5 zonas) | `src/herramientas/machete-modal/marcado.ts` | ids estables, `data-ayuda` en cada panel |
| Ayuda guiada | `src/herramientas/machete-modal/ayuda.ts` + test | patrón de `ayuda-guiada.md` |
| Lógica de la app | `public/herramientas/machete-modal.js` | vanilla, IIFE |
| **Teoría compartida** | `public/herramientas/comun/teoria.js` | **módulo puro, sin DOM**, con los tests de Vitest importándolo directo; lo consumirán las demás herramientas |
| Acceso a datos | `src/datos/temas.ts` + `src/app/api/temas/` | el cliente vanilla no habla con Supabase: pide a la API, con la sesión |
| Tablas | `supabase/migrations/0045_temas.sql` | se ejecutan a mano y se anotan en `registro_migraciones` |

**Por qué `teoria.js` es un archivo plano y no TS:** el script de una herramienta es un
IIFE en `public/` que toca el DOM y no se puede importar; `diagramas-mastil` lo resolvió
en `motor.test.ts` extrayendo bloques del `.js` por texto. Para la teoría nueva se evita
ese truco: un módulo puro que Vitest importa tal cual. Cuando el motor de Juan lo genere,
sobrescribe ese archivo (regla en `src/herramientas/REGLAS_MOTOR.md`).

## 4. La interfaz (referencia: Diagramas de mástil)

```
┌──────────────────────────────────────────────────────────────┐
│ Machete Modal   [Estudiar] [Progresiones] [Tonalidades] …    │ modos
├─────────────┬────────────────────────────────┬───────────────┤
│ IZQUIERDO   │                                │ DERECHO       │
│ (transversal│        SVG CENTRAL             │ Exportar      │
│  a los      │   el machete: compases         │ TXT · MD      │
│  modos)     │   numerados, forma, cifrado    │ Imprimir · PNG│
│ tema,       │                                │               │
│ tonalidad,  │                                │               │
│ notación,   │                                │               │
├─────────────┴────────────────────────────────┴───────────────┤
│ PANEL INFERIOR: controles propios del modo activo            │
└──────────────────────────────────────────────────────────────┘
```

- **Modos (decisión 25):** *Estudio* (por defecto) · *II V I*. *Resumen*, *Tonalidades* y
  *Escalas por acorde* no existen en la interfaz. "Temas" deja de ser una pestaña: es el
  buscador del panel izquierdo.
- **Panel izquierdo:** buscador de tema, tonalidad y transposición, notación
  (cifrado/grados).
- **SVG central:** es a la vez la vista previa, la fuente de la impresión y del PNG (se
  rasteriza el SVG; se elimina `html2canvas`).
- Colores, clases y componentes: los de `diagramas-mastil`; no se inventa un tema nuevo.
- **Copy:** toda etiqueta nueva la escribe Juan. Lo que este plan propone son nombres de
  sección (`Forma`, `Escalas por acorde`, `Plan de práctica`), a confirmar.

## 4b. El machete, según la referencia de Juan (`public/SVGMACHETE.png`)

Lo que se ve en la imagen [V]: 8 renglones × 4 compases = 32 compases, forma AABA de 8+8+8+8.
Título manuscrito tachado/subrayado, autor «Symes/Jones» arriba a la derecha, clave con `4/4`.
Barras de compás gruesas tipo marcador; doble barra al inicio del tema, al final del primer
A (c. 8) y al inicio del segundo A (c. 9). Acorde arriba del compás; `%` en el compás repetido;
dos acordes en un compás (`A-7♭5  D7`) uno a cada lado; `(F7)` entre paréntesis al final.
En rojo, sobre los 4 primeros compases: `JÓNICO / LIDIO AUM` (2 nombres), `MIXOLIDIO`,
`MIXO ♭6`, `ALT`.

**Diferencias con el dataset** (`There Is No Greater Love`, `Bb`, 4/4, 120) [V] — no se corrigen
solas; queda anotado para el motor (§8) y para que Juan decida cuál es la versión buena:
1. El dataset tiene **28 compases**; la imagen, **32**. Falta el primer medio A del segundo A
   (`Bbmaj7 Eb7 Ab7 G7`): el dataset pasa de `C7 C7 C-7 F7` a `C7 | C-7 F7 | Bb6 | Bb6`.
2. Por eso las secciones del dataset son **12/8/8** (`A×12 B×8 A×8`) y no 8/8/8/8.
3. C. 7-8: dataset `C-7 | F7`; imagen `F7 | %`. Último compás: dataset `C-7 F7`; imagen `(F7)`.
4. Autor: dataset «Jones Isham»; imagen «Symes/Jones».
5. Lo que **coincide**: los 4 acordes del primer renglón (con `Ab7#11`), la sección B completa
   (`Ah7 D7b9 | G-6` ×3, `C7 | F7`), `Bb6`, y la segunda mitad de A.
6. La fuente **no trae** `%`, dobles barras, repeticiones ni compás con paréntesis: hay que
   derivar `%` (compás igual al anterior) y dobles barras (cambio de sección) al dibujar.

**Zonas de cada compás (de arriba abajo):** acorde(s) · hasta 2 nombres de escala (rojo / azul /
verde) · fila de grados (3 colores). Sin pentagrama. Con *Play* el cursor recorre los compases y
la escala del acorde en curso se ilumina; pasar el mouse por un nombre abre el mástil de esa escala.

**Pantalla:** panel inferior con alto ajustable (la manija de Diagramas de mástil), panel derecho
de Exportar **plegable** (mismo mecanismo `panelDerechoToggle`) y ancho del panel izquierdo
ajustable. Esos tres mecanismos viven hoy dentro de `diagramas-mastil.js`: se extraen a
`comun/` en vez de copiarlos.

**Tipografía (decisión 20):** un selector cambia todo el machete entre manuscrito e imprenta. La CSP permite fuentes solo de `'self'` y `data:`: `next/font` sirve Caveat desde el propio dominio (decisión 23) y al exportar PNG se incrusta.

## 5. El modelo de la guía

Una función pura produce el modelo y dos serializadores lo escriben; TXT y Markdown salen
del mismo objeto, no pueden divergir.

```
construirGuia(tema, opciones) -> Guia
```

Secciones, en orden: (1) **Encabezado** (título, compositor, tonalidad, "transportado de
X", compás, estilo, ♩=) · (2) **Forma** — `ABA · A = compases 1-8 · B = 9-16 · A = 17-24` ·
(3) **Cifrado por sección**, líneas de 4 compases con número de compás y grado debajo; los
compases con 2 acordes se muestran tal cual y se aclara **una vez** que el ritmo no está en
la fuente · (4) **Resumen armónico** · (5) **Escalas por acorde** · (6) **Tensiones /
notas a evitar / targets** — placeholder honesto hasta que el motor los tenga · (7) **Plan
de práctica** generado (compases más cargados, checklist por capas).

## 6. Fases

**Regla de cierre de toda fase:** `npm run typecheck && npm run lint && npm test`, entrada
en `docs/bitacora.md`, y el **último subpaso es siempre el checkeo intensivo de código**
(ver §7). Donde dice 👁 hay algo visual para que Juan revise.

### F0 — Cimientos: teoría, datos y API (sin interfaz)
- 0.1 `teoria.js`: parser del cifrado real, transposición por semitonos, política de
  enharmónicos (decisión 8), derivación de forma y numeración de compases.
- 0.2 Golden set de Vitest: los 1.058 acordes del corpus y los 160 tokens de grado
  devuelven lo mismo que hoy salvo lo corregido a propósito (B2-B4, cada caso con su test);
  transposición a las 5 bemoles sin dobles alteraciones.
- 0.3 Migración `0045_temas.sql`: tabla `temas` con `formato_version`, `estado`
  (`ok`/`revision`), `origen`, cifrado real por compás, sección por compás; índices de
  búsqueda; **RLS** (lectura para usuarios con sesión; escritura solo `service_role`).
- 0.4 Siembra única de los 1.410 temas actuales (`scripts/sembrar-temas.mjs`, dry-run
  primero). No es el importador: ese es el skill de `plan_skillteoria.md`.
- 0.5 `src/datos/temas.ts` + `src/app/api/temas/` (lista liviana con búsqueda; detalle por
  id), con tests.
- 0.6 **Checkeo intensivo de código.**

### F1 — Esqueleto visual 👁
- 1.1 Página con `<Herramienta>` y `marcado.ts` con las 5 zonas; CSS reutilizado.
- 1.2 Buscador en el panel izquierdo (contra la API) y carga de un tema.
- 1.3 SVG central con el machete: compases numerados, forma, cifrado real.
- 1.4 Ayuda guiada (`ayuda.ts` + test) y botón de comentarios.
- 1.5 👁 **Checkeo visual de Juan** en el navegador (escritorio y celular).
- 1.6 **Checkeo intensivo de código.**

### F2 — Modo Estudiar completo 👁
- 2.1 Transposición y notación cifrado/grados conservadas al cambiar de tema
  (arregla el reset de `renderExport`).
- 2.2 ~~Favoritos y recientes~~ **Descartado por Juan el 1/10/2026 (decisión 33).**
- 2.3 Panel inferior del modo Estudiar.
- 2.6 **Filtros del buscador** (tonalidad, estilo; el autor ya se busca escribiendo): reemplazan al modo *Tonalidades* (decisión 25). **Hecho el 1/10/2026**, probado en el navegador con datos reales.
- 2.4 👁 Checkeo visual de Juan.
- 2.5 **Checkeo intensivo de código.**

### F2b — Escalas en el mástil 👁 (decisión 11)
- 2b.1 **Catálogo de escalas a `teoria.js`:** hoy `CATALOGO_ESCALAS` vive dentro del IIFE de `diagramas-mastil.js` (2.607 líneas, atado al DOM) y no se puede importar. Se mueve a la teoría compartida, con golden set. Migrar `diagramas-mastil` para que lo lea de ahí es un paso aparte (regla 1 de `REGLAS_MOTOR.md`).
- 2b.2 **Acorde → escala:** función pura sobre el cifrado REAL (la de la app vieja, `scalesFor`, parte del grado y pierde información: se reescribe con el mismo contenido).
- 2b.3 **Dibujo del mástil:** módulo `comun/mastil.js` que recibe un `<svg>` y las notas a marcar (tónica, grados, colores) y dibuja el diapasón. Sin estado global. Es chico: no se copia el render de 2.600 líneas.
- 2b.4 En *Estudiar*: el mástil de la escala del acorde elegido, junto al machete. En *Escalas por acorde*: principal + alternativas. En *Exportar*: el mástil entra en TXT/MD (como texto) y en PNG/impresión (como SVG).
- 2b.3b Mástil según decisión 13: 15 trastes × 6 cuerdas, escala completa, selector de etiquetas y tónica del acorde resaltada.
- 2b.4b **Hecho el 1/10/2026 (falta el 👁 de Juan):** `comun/escalas.js` (catálogo de 24 escalas en uso + tabla acorde → escala + notas), `comun/mastil.js` (15 trastes × 6 cuerdas, etiquetas Grados / Números / Do / C, T de la tónica del acorde), `machete-modal/escalas-ui.js` (hasta 2 escalas por acorde con color rojo/azul/verde, «Escalas sugeridas» al azar, panel con los mástiles, mástil flotante al pasar el mouse por el nombre) y la hoja con grados y nombres de escala bajo cada acorde. Decisión 22: la teoría acorde → escala es DATOS en `escalas.js` (`SUGERENCIAS`/`FAMILIAS`/`FAMILIA_DE`), lista para que Juan la ajuste.
- 2b.5 👁 Checkeo visual de Juan · 2b.6 **Checkeo intensivo de código.** (hecho; ver bitácora del 1/10/2026)

### F2c — Reproductor con metrónomo 👁 (decisión 14) — **pospuesta después del MVP sin sonido (decisión 30)**
- 2c.1 **Línea de tiempo** (función pura, con tests): de tema + tempo + compás → lista de acordes con su beat de inicio y duración. Reparto en partes iguales; los casos que no dividen parejo (4/4 con 3 acordes: 628 compases; 6/4 o 5/4 con 2) se reparten con una regla fija y **se avisan**.
- 2c.2 **Metrónomo con Web Audio** (reloj del audio, no `setTimeout`, para que no se corra): clic con acento en el primer tiempo, tempo editable, cuenta previa de un compás.
- 2c.3 Play / pausa / volver al inicio; el cursor recorre el machete y la escala del acorde en curso se actualiza sola.
- 2c.4 Clic en un compás para arrancar desde ahí, y repetir un tramo (loop).
- 2c.5 👁 Checkeo visual y **de oído** de Juan · 2c.6 **Checkeo intensivo de código.**

### F3 — Exportar 👁
- 3.1 ~~Serializadores TXT y Markdown~~ **Descartado por Juan (decisión 28).**
- 3.2 Panel derecho: «Previsualizar», «Machete en PNG», «Escalas en PNG», «Imprimir / PDF» y la casilla de la lista de escalas. **Hecho el 1/10/2026.**
- 3.3 Imprimir con CSS de impresión real sobre el SVG (fondo blanco, texto oscuro,
  márgenes, `break-inside:avoid`); **verificar imprimiendo**, no deduciendo.
- 3.4 PNG rasterizando el SVG (sin `html2canvas`).
- 3.4b **Lista de escalas del tema con sus mástiles** (decisión 15), una escala por cuadro, en varias hojas al imprimir / guardar como PDF.
- 3.5 👁 Checkeo visual de Juan: descargar y **imprimir de verdad**.
- 3.6 **Checkeo intensivo de código.**

### F4 — Modos de análisis 👁
- 4.0 **Progresiones (editor, decisión 24):** modelo editable (`progresion` = lista de compases con 1-2 acordes y sus escalas), validación de cada acorde con `parsearAcorde` (un acorde que no se reconoce no entra), edición sobre la hoja (clic en un compás: cambiar, agregar, borrar, mover), paginación A4 (filas por hoja según el alto; más de una hoja), deshacer/rehacer, guardado por cuenta (tabla nueva, RLS) y exportar con F3. Reutiliza `hoja.js` y `dibujo.js`.
- 4.1 *(Anulado por la decisión 25: Tonalidades y Escalas por acorde no se portan.)* Antes: portados al molde, con la
  teoría de `teoria.js` (no copias de las funciones viejas).
- 4.2 Gráficos en SVG propio (sin Chart.js).
- 4.3 Tablas con delegación de eventos.
- 4.4 👁 Checkeo visual de Juan.
- 4.5 **Checkeo intensivo de código.**

### F5 — Bloque pedagógico (espera al motor)
- 5.1 Placeholder honesto de tensiones/notas a evitar/targets (ya desde F3).
- 5.2 Cuando el motor entregue esos catálogos con fuente: conectarlos.
- 5.3 Las entradas para el motor (§8) quedan escritas para su M3/M4.
- 5.4 **Checkeo intensivo de código.**

### F6 — Reemplazo y limpieza
- 6.1 Retirar `public/apps/machete-modal/index.html`, la reescritura `/embed` de
  `next.config.ts` y el uso de `AppEmbed` en esta página.
- 6.2 Corregir las referencias rotas (§10).
- 6.3 Actualizar `docs/arquitectura.md` y `docs/bitacora.md`.
- 6.4 **Checkeo intensivo global de código**: nada muerto en todo lo agregado por el plan.

**Orden: F0 → F1 → F2 → F3 → F4 → F6; F5 corre cuando el motor esté.** La app vieja sigue
publicada, con su impresión rota, hasta F6 (**no se parcha**, decisión asumida; si Juan
prefiere el parche de 4 líneas de CSS mientras tanto, se hace aparte).

## 7. El checkeo intensivo de código (último subpaso de cada fase)

Lo hace Claude al cerrar la fase, por escrito, y se anota en la bitácora:
1. **Código muerto:** funciones, exports, ids del marcado, clases de CSS, claves de `ayuda.ts`
   y columnas de la tabla que ya nadie usa. Se busca cada nombre nuevo y se confirma al
   menos un uso real.
2. **Duplicación:** ninguna lógica de teoría fuera de `teoria.js`; nada copiado de
   `diagramas-mastil` que ya exista en `comun/`.
3. **Archivos:** tope ~200 líneas por archivo con una responsabilidad; las excepciones se
   justifican.
4. **Errores:** ningún error tragado en silencio; ningún detalle interno llega al usuario.
5. **Seguridad:** el id del usuario sale de la sesión; ninguna clave en el cliente; RLS
   probada con un usuario sin permiso.
6. **Comentarios:** explican el porqué, en español.
7. **Suite completa** en verde y **cada decisión y cada hallazgo** en la bitácora.

## 8. Entradas para el motor de teoría (`MOTOR/plan_motor.md`)

1. La gramática de grados tiene 11 sufijos y el cifrado real necesita 11 familias más
   (`9, 11, 13, b9, #9, #11, b13, #5, sus4, 6/9, alt`): 454 acordes distintos / 6.837
   compases. [V] M3 ya lo pide.
2. `7alt` sobre acorde menor necesita entrada propia. [V]
3. `plan_motor.md` dice 170 tokens; el HTML publicado usa 160. [V]
4. Available Tensions / Avoid Notes / Targets por acorde = M4. **No está en el motor.**
5. **El dataset pierde compases repetidos** (caso `There Is No Greater Love`: 28 en vez de 32, secciones 12/8/8 en vez de 8×4; ver §4b). Probable causa: la fuente guarda una sección repetida una sola vez. El importador del motor tiene que expandir repeticiones y conservar `%`, dobles barras y finales.
7. **El formato v2 de los temas tiene que traer el armado de la hoja** (decisión 26): saltos de renglón (cuántos compases por renglón), barras de repetición (`‖:` `:‖`), casillas de 1.ª y 2.ª vez, coda y segno, y los compases con paréntesis como `(F7)`. Hoy la fuente guarda el tema desplegado y eso se perdió; sin ese dato la hoja solo puede armar renglones por secciones. `hoja.js` ya separa «qué compases» de «cómo se reparten en renglones», así que sumar el dato es agregar un camino en `repartir()` y tipos de barra nuevos.
8. **El formato de los temas lo define el motor** (decisión 3). Lo que la app espera hoy
   está en §1; lo que hace falta decidir está en `REGLAS_MOTOR.md`.

## 9. Riesgos y decisiones abiertas

- **Procedencia del dataset (decisión 7).** Sin fecha límite, pero conviene resolverla antes
  de F1: la tabla `temas` tiene columna `origen` justamente para eso.
- **Formato de temas sin definir.** F0 siembra con el formato actual y `formato_version=1`;
  el motor puede subirlo sin romper la tabla.
- **Escala:** con 5.000 temas más (~8,5 MB en el formato viejo) el diseño no cambia: la
  lista pide solo columnas livianas y el detalle se carga al abrir el tema. [S]
- **La app vieja publicada** conserva B1 hasta F6.
- **Favoritos y recientes:** descartados por Juan el 1/10/2026 (decisión 33).
- **Modos y panel izquierdo (§4):** confirmados por Juan el 1/10/2026.
- **Pendiente (decisión 10): exportar la tabla «Resumen» al motor de teoría.** Sin fecha; cuando se haga, va a `MOTOR/plan_motor.md`.
- **El mástil es de guitarra.** El público es «músicos en general» (decisión 6): piano u otros instrumentos no están en este plan.

## 10. Correcciones de documentación

1. `docs/bitacora.md:1090` dice que se creó `docs/plan_motor.md`; ese archivo no está en el
   repo: el real es `../MOTOR/plan_motor.md`. [V]
2. `next.config.ts:173` y `docs/arquitectura.md:18` citan `APPS/MACHETE_MODAL/plan.md` y
   `CLAUDE.md`; esa carpeta no existe en el disco. [V] Deben apuntar a este documento.

## 11. Lo que se comparó (fuente citada)

- **iReal Pro:** practice panel con aumento de tempo, loop de compases, chord scales.
  <https://www.irealpro.com/learn/practice-scales> ·
  <https://www.irealpro.com/news/advanced-practicing-techniques>
- **ChordPro** (no se implementa, decisión 6):
  <https://www.chordpro.org/chordpro/chordpro-directives>
- **Available Tensions:**
  <https://www.thejazzpianosite.com/jazz-piano-lessons/jazz-chords/available-tensions>
- **Estudio de un standard por capas:**
  <https://www.jazzguitarlessons.net/blog/jazz-guitar-7-steps-to-learn-jazz-standards>
