# TRIADFALL — plan ejecutable por cualquier LLM (MVP jugable)

> **Estado (2026-10-14): fases A a G ejecutadas.** Lo que falta es la opinión de Juan (devoluciones 2 a 8) y, después, los niveles. Ver `ESTADO.md`. Cambios respecto del plan original: las células son **hexágonos** de esquinas redondeadas (pedido de Juan), la respiración continua por CSS se reemplazó por un «latido» aleatorio (costaba ~20 fps), y no hay `docs/` ni `PROMPT_EXTENSO.md` aparte: este archivo hace de prompt maestro.

> **PRIMER PASO AL APROBAR (antes que nada):** crear en `APPS/Juegos/triadfall/` dos archivos hermanos:
> 1. `CLAUDE.md`: ficha que describe el juego (qué es, reglas, estética, sonido, principios §1, estructura de archivos §5, qué NO tocar, cómo probar), según el formato de las fichas del repo.
> 2. `PLAN.md`: este plan completo, copiado tal cual, para que cualquier LLM lo ejecute desde esa carpeta. (Ambos quedan en la raíz del juego; `PLAN.md` hace también de prompt maestro, no hay otro archivo aparte.)
> Recién después se sigue con la FASE A.

> Cómo leer esto: cada FASE tiene sub-fases numeradas. Cada sub-fase dice **Hacer**, **Archivos**, **Prueba** y, en las fases visuales, **Devolución** (se frena, se le muestra a Juan una captura y/o un número de fps, y se espera su respuesta antes de seguir). Un LLM que no conoce el proyecto puede ejecutarlo en orden sin preguntar nada más.

## 0. Contexto

Juego tipo "3 en línea" cuyo enlace es musical: 3 células que se tocan y forman una **tríada** desaparecen; el resto se desploma y caen nuevas. Cada célula suena al tocarla. Lo hace Juan Nieva (profesor de guitarra que aprende a programar: explicar paso a paso, español rioplatense con voseo). La música final la hará él con otro software.

- Carpeta: `C:\Users\dell\Desktop\ESCUELA DE GUITARRA\TECNOLOGIA\APPS\Juegos\triadfall\` (existe, vacía). Todos los comandos se corren desde `...\jnguitarra\APPS`.
- **Alcance: solo MVP jugable donde se trabaja la estética y la sensación.** No se diseñan niveles ni dificultades. El MVP juega con un único conjunto de reglas: Do mayor (tríadas C, F, G).
- **Meta de calidad: 80 %.** Una fase se da por buena cuando cumple ~80 % de su lista de aceptación y Juan no objeta. No pulir de más, no sobre-ingeniería: nada de frameworks, build, clases abstractas, config ni plugins. Si una función se puede escribir en 20 líneas planas, se escribe así.

## 1. Principios (se copian tal cual al `CLAUDE.md` del juego)

1. **Funcionalidad primero**, luego estética.
2. **Estética minimalista que no consuma recursos.** Sin sombras difusas ni `filter`/`backdrop-filter`; no animar `border-radius`. Animar solo `transform` y `opacity`.
3. **Suave y reconfortante en todo momento**: colores apagados y cálidos-fríos, movimientos redondeados con ease-out, nada brusco, nada que parpadee fuerte, errores sin castigo ni rojo agresivo.
4. **Móvil primero**: táctil, vertical, dinámico, animaciones lindas y ágiles (150–350 ms).
5. **Avisar apenas el gráfico se ponga lento.** Tras cada cambio visual: medir fps y decírselo a Juan. Si baja de 50 fps en el celular simulado o aparece un nivel de calidad menor, avisar en el mismo mensaje, sin que lo pregunte.
6. **La teoría musical vive en `MOTOR_TEORIA/` y es la fuente de verdad.** El juego solo la consulta; nunca define tríadas, escalas ni ortografía propias. Ante una discrepancia: avisar a Juan, no arreglar en silencio. Nunca dobles alteraciones. No inventar datos: lo dudoso se marca.
7. **Sonido suave con aire submarino/microbiótico**: gotas, burbujas, resonancias acuosas; sin ataques duros ni estridencias.
8. **El nombre es `triadfall_`**, escrito como en bubbletronome: fuente monoespaciada, se escribe solo letra por letra, cursor `_` titilando, cada tanto se borra y reescribe; con `prefers-reduced-motion` queda quieto y completo. Copiar la receta de `BUBBLETRONOME/marca.js` (`Marca.crear(el, texto, {escritura:95, borrado:45, pausa:22000})`) a `marca.js` propio.
9. No se edita nada de `ideas/`, `_comun/`, QUINT ni `JNGUITARRA_V2`. Se **copian** recetas. Sin commits (los hace Juan). Nombres de carpetas sin espacios ni tildes.

## 2. Decisiones ya tomadas

- Tablero **hexagonal con columnas verticales** (las columnas impares desplazadas media celda): 6 vecinos por célula (arriba, abajo y 4 diagonales), gravedad recta por columna. 7 columnas × 8 filas.
- Selección por **cadena de 3**: cada célula nueva debe tocar a alguna ya elegida (A–B y B–C alcanzan). Cualquier orden de clic.
- Una célula = una nota fija (pitch class). La octava depende de la fila.
- HTML/JS plano, scripts clásicos con IIFE y `window.X` (sin módulos ES ni build), igual que bubbletronome. Se sirve con `INICIAR_APPS.bat` → `http://localhost:4200/Juegos/triadfall/index.html`. Los datos de teoría se leen con `fetch` (requiere servidor; las otras apps también).
- El juego se **cataloga a mano** (el servidor no detecta apps a dos niveles); no necesita `app.json` mientras no se publique.

## 3. Qué se copia de bubbletronome (leer antes, solo lectura)

Todo en `APPS/BUBBLETRONOME/`:
- `estilos.css` ~líneas 74-82 y 224-233: célula = círculo con `::before` (gradiente radial + fondo `rgba(13,18,31,.78)` + borde 1 px). **Para triadfall se adelgaza**: sin capa de organelos salvo calidad 0 y solo puntitos mínimos.
- `universo.js`: resorte de deformación `p/pv`: `pv += (-p*900 - pv*14)*dt; p += pv*dt` (límite ±.03 en reposo, hasta ±.15 en golpes), pintado `transform: translate(x,y) scale(1+p, 1-p*.5)`, escribir al DOM solo si el valor cambió.
- `travieso.js` `chapoteo`: ola con retraso por distancia (Web Animations, `composite:'add'`).
- `rendimiento.js`: `Rendimiento.vigilar(alCambiar)`, `body[data-calidad]` 0/1/2, baja con <38 fps durante 3 s (ignora los primeros 6 s), sube con ≥57 fps durante 15 s, `?calidad=0|1|2` fuerza.
- `sonidos.js` helpers `env`, `seno`; `metronomo.js` ~líneas 318-325: cadena `master → DynamicsCompressor(threshold -10, knee 12, ratio 4, attack .002, release .1) → destination`.
- Paleta: `--bg:#0B0F19 --linea:#232a3a --acento:#FF7A1A --celeste:#06B6D4 --verde:#34D399 --texto:#F5F5F5`; fuente `ui-monospace, "Cascadia Code", ...`.
- Lección medida: animar `border-radius` costó 22 fps y sombras difusas 15 fps. No repetir.

## 4. Teoría (fuente de verdad en `MOTOR_TEORIA/`)

Hoy `MOTOR_TEORIA/` es documentación (Markdown + JSON) y el código vive en `_comun/motor/teoria.js` y `escalas.js` (regla "una sola teoría"). Resolución:

- Escribir la teoría que necesita el juego **en `MOTOR_TEORIA/` primero**: una sección corta de tríadas (calidades mayor/menor/aumentada/disminuida con sus semitonos, campo armónico de una tonalidad, ortografía sin dobles alteraciones) siguiendo `motor-teoria-musical.md` §6 y casos de control §14, más un archivo de datos `MOTOR_TEORIA/data/triadas-juego.json`. Reutilizar `chord-formulas.json` y `scale-catalog.json`; no duplicar.
- Contenido mínimo del JSON para el MVP: tonalidad `C`, notas (Do Re Mi Fa Sol La Si con su pitch class y MIDI base), tríadas permitidas `[{nombre:"C", calidad:"mayor", notas:["C","E","G"]}, {"F":["F","A","C"]}, {"G":["G","B","D"]}]`. Dejar la **estructura** preparada para más tonalidades y calidades, **sin cargarlas ni implementarlas**.
- `triadas.js` del juego es un adaptador de ~40 líneas: carga el JSON, expone `esTriada(clasesDeAltura[3])` y `notasDelNivel()`. **No contiene teoría.** Nombre en solfeo con `Teoria.enSolfeo` de `../../_comun/motor/teoria.js` si sirve; si no, leerlo del JSON.
- Anotar la decisión en `MOTOR_TEORIA/CLAUDE.md` y un ADR corto en `docs/decisiones/`.

## 5. Estructura de archivos (un archivo, una responsabilidad)

En `APPS/Juegos/triadfall/`:

| Archivo | Responsabilidad |
|---|---|
| `index.html` | Estructura mínima y orden de scripts |
| `estilos.css` | Estética (tokens arriba, célula, tablero, HUD, calidades 0/1/2, reduced-motion) |
| `hex.js` | Geometría pura: `vecinos(c,f)`, `posicion(c,f,radio)` |
| `triadas.js` | Adaptador al JSON de MOTOR_TEORIA (sin teoría propia) |
| `tablero.js` | Lógica pura sin DOM: estado, selección, resolver, gravedad, relleno, hay-jugada, barajar |
| `celulas.js` | Vista: crea/mueve células, resorte, animaciones |
| `audio.js` | Interfaz de sonido + síntesis provisional |
| `marca.js` | `triadfall_` que se escribe solo |
| `rendimiento.js` | Calidad adaptativa + aviso de lentitud |
| `juego.js` | Orquesta: entrada, bucle, HUD, pistas |
| `pruebas/logica.test.mjs` | Pruebas en Node de la lógica pura |
| `CLAUDE.md`, `ESTADO.md` | Ficha (con los principios) y estado (plantilla `estandares/plantillas/ESTADO.md`, etapa Prototipo) |
| `PLAN.md` | Este plan, autocontenido: sirve de prompt maestro para cualquier LLM |

Para que la lógica pura también corra en Node, usar el patrón UMD de `_comun/motor/teoria.js` (`module.exports` si existe, si no `window.X`).

## 6. FASES

### FASE A — Cimientos y documentación (sin gráficos)
- **A1. Ficha y plan.** Crear `CLAUDE.md` (qué es / dónde vive y qué se publica / qué NO tocar / cómo probar + los 9 principios), `ESTADO.md` y `PLAN.md` (copia de este plan). *Prueba:* `node estandares/verificar-docs.mjs` sin errores nuevos.
- **A2. Teoría en MOTOR_TEORIA.** Sección de tríadas + `data/triadas-juego.json` (ver §4) + nota en su `CLAUDE.md` + ADR. *Prueba:* JSON válido (`node -e "JSON.parse(require('fs').readFileSync(...))"`); los 3 acordes coinciden con §14 (Do-Mi-Sol, Fa-La-Do, Sol-Si-Re).
- **A3. Marcar catálogo.** Entrada en `catalogo.json` sección "Juegos": `{id:"triadfall", nombre:"triadfall", tipo:"Juego", estados:[["Prototipo","celeste"]], desc, abrir:"/Juegos/triadfall/index.html", ficha:"/Juegos/triadfall/CLAUDE.md"}`; quitar "Todavía no hay ninguno"; fila en `APPS/CLAUDE.md`; correr `node estandares/generar-inventario.mjs`; actualizar `docs/LEEME.md`.
- **Aceptación A:** las fichas existen, el panel `localhost:4200` muestra triadfall.

### FASE B — Lógica pura con pruebas (sin gráficos)
- **B1. `hex.js`.** `vecinos(c,f)` con la regla de paridad de columna (impares desplazadas media celda hacia abajo: vecinos de (c,f) para c par: (c,f±1), (c±1,f-1), (c±1,f); para c impar: (c,f±1), (c±1,f), (c±1,f+1)); `posicion`. *Prueba:* vecinos de una célula central = 6; de esquina = 2 o 3; simetría (si A es vecino de B, B lo es de A) en todo el tablero.
- **B2. `triadas.js` + `tablero.js` (estado y selección).** Tablero de 7×8 con una nota por celda sorteada con peso hacia C,E,G,F,A,B,D según el JSON. `seleccionar(celda)`: agrega si toca a una elegida, si no reinicia con esa; `deseleccionar` solo la última; al llegar a 3, `validar()` = 3 notas distintas cuyo conjunto es una tríada del JSON, en cualquier orden. *Prueba:* C-E-G, G-C-E, E-G-C válidas; C-C-E, C-E-A, tres no conectadas, inválidas.
- **B3. Resolver, gravedad, relleno.** `resolver(tres)` devuelve `{quitadas, caidas:[{de,a}], nuevas:[...]}` para que la vista anime; nunca quedan huecos. *Prueba:* tras 1000 jugadas aleatorias simuladas no hay huecos y el tablero siempre tiene 56 células.
- **B4. `hayJugada()` y `barajar()`.** Buscar si existe alguna cadena válida; si no, barajar o reemplazar. *Prueba:* sobre 1000 tableros aleatorios, tras el relleno siempre hay jugada.
- **Aceptación B:** `node Juegos/triadfall/pruebas/logica.test.mjs` pasa completo y sin DOM.

### FASE C — Esqueleto jugable y feo (funcionalidad antes que estética)
- **C1. `index.html` + `estilos.css` básicos + `celulas.js` simple.** Células como círculos planos con nombre en solfeo, posicionadas por `hex.js`, `pointerdown` para seleccionar, seleccionada = borde más claro. Sin animaciones. Tablero ajustado al ancho en vertical.
- **C2. Conectar `juego.js`.** Seleccionar, validar, quitar, caer (aunque sea instantáneo), rellenar, contador de tríadas.
- **C3. `audio.js` mínimo.** `tocarNota(pc, octava)` con un seno corto.
- **Prueba:** abrir con `browser-automation` (o Claude in Chrome) a 390×844, sin errores de consola, jugar una tríada con clics reales; verificar que el contador sube y no quedan huecos.
- **DEVOLUCIÓN 1:** mostrar a Juan una captura del tablero y decir en una línea si se entiende y se juega. Esperar su feedback antes de la fase D.
- **Aceptación C:** se puede jugar de punta a punta sin errores.

### FASE D — Estética suave (el corazón del MVP)
Cada sub-fase termina con medición de fps y una **devolución**. Si una sub-fase baja de 50 fps, avisar y recortar antes de seguir.
- **D1. La célula.** Fondo semitransparente con un solo gradiente radial suave, borde 1 px, tinte por nota (7 tonos apagados, armoniosos con la paleta), nombre claro y legible. Sin sombras difusas. *Devolución 2:* captura del tablero en reposo.
- **D2. Líquido.** Resorte `p/pv` por célula y `scale(1+p,1-p*.5)` al tocar; chapoteo suave a las vecinas; respiración casi imperceptible por `transform` (solo calidad 0). *Devolución 3:* GIF corto o 3 capturas (reposo, toque, ola) + fps.
- **D3. Selección.** Brillo suave por `opacity`/anillo fino; tocar una célula que no conecta suelta la cadena con un temblor corto. *Devolución 4:* captura con 2 células elegidas.
- **D4. Fusión y desplome.** Las 3 células se acercan a su centroide, se funden con un pop suave y sueltan 4–6 gotitas que suben; las de arriba caen con gravedad y aterrizan elásticas (aplastarse apenas y recuperar); las nuevas entran desde arriba. Duración total de una jugada ≤ ~700 ms. *Devolución 5:* GIF de una jugada completa + fps durante la animación.
- **D5. Marca.** `triadfall_` arriba, escrito como bubbletronome (§1.8). *Devolución 6:* captura con la marca mitad escrita.
- **D6. Calidad adaptativa.** `rendimiento.js`: niveles 0/1/2 (1 = sin respiración ni gotitas; 2 = sin chapoteo ni textura), `?calidad=` para forzar, y **aviso visible** en consola/HUD de depuración cuando baja. `prefers-reduced-motion` apaga todo menos lo necesario para jugar. *Prueba:* medir fps en 0/1/2 con CPU frenada 4× (como en bubbletronome: 4× slow en devtools/protocolo) y reportar la tabla a Juan.
- **Aceptación D:** a 390×844 con calidad automática se mantiene ≥ 50 fps; se siente suave y reconfortante según Juan.

### FASE E — Sonido submarino microbiótico
- **E1. `audio.js` real.** Interfaz única: `tocarNota`, `tocarAcorde`, `error`, `caida`, `fusion`, `silenciar`. Nota = seno + triángulo muy suave, ataque 15–30 ms, caída larga exponencial, leve glissando descendente tipo "blup" en el ataque, pasa-bajos cálido, y un eco corto muy tenue filtrado para dar agua. Fusión = arpegio ascendente de las 3 notas como burbujas subiendo; caída = gotas graves suaves; error = nota tenue que se apaga. Cadena `master → compresor → destination`; `AudioContext.resume()` en el primer gesto; tope de 8 voces simultáneas; volumen general bajo; botón de silencio.
- **E2. Octava por fila.** Rango acotado (~1,5 octavas) para que nada suene agudo ni estridente.
- **Prueba:** sin errores; contar voces activas ≤ 8; que el audio no frene el gráfico (medir fps con sonido).
- **DEVOLUCIÓN 7:** Juan escucha una partida de 2 minutos y responde: ¿suave? ¿submarino? ¿qué cambiaría? (el LLM no puede oír; no afirmar cómo suena).
- **Aceptación E:** Juan aprueba el carácter general; la interfaz permite reemplazar el sonido sin tocar el resto.

### FASE F — Móvil y pulido (solo lo que falte para 80 %)
- **F1.** Objetivos táctiles ≥ 40 px, `touch-action:none` en el tablero, `viewport` sin zoom, pausar audio y bucle con `visibilitychange`, sin hover.
- **F2.** Pista suave tras 10 s sin jugar (Juan: 10 s, no 8) (una cadena válida respira). Barajado animado si no hay jugada.
- **F3.** Probar en 360×640, 390×844, 412×915 y horizontal; sin scroll ni desbordes. Si Juan puede: abrir desde su teléfono por la IP local del PC.
- **DEVOLUCIÓN 8:** capturas en 3 tamaños + tabla de fps final. Juan dice qué ajustar.
- **Aceptación F:** ≥ 80 % de los criterios de §7.

### FASE G — Cierre
- Actualizar `ESTADO.md` (etapa Prototipo, próximo paso, historial), `INVENTARIO.md` (script), `docs/LEEME.md`. Correr `node estandares/verificar-docs.mjs` y `verificar-repo.mjs --guardar/--comparar`. `git status`: nada tocado fuera de `Juegos/triadfall/`, `MOTOR_TEORIA/`, `catalogo.json`, `CLAUDE.md`, `INVENTARIO.md`, `docs/`. **No commitear**: avisar a Juan que ya puede hacerlo, con el mensaje sugerido.

## 7. Criterios de aceptación del MVP (80 % = al menos 9 de 11)

1. Se puede jugar de punta a punta sin errores de consola.
2. Selección por cadena de 3 conectadas, cualquier orden, funciona.
3. Solo C-E-G, F-A-C y G-B-D desaparecen; el resto se rechaza sin castigo.
4. No quedan huecos; siempre hay jugada disponible.
5. Cada célula suena al tocarla.
6. Las células parecen células semitransparentes y se deforman como líquido.
7. Fusión, desplome y caída tienen animación suave y ágil.
8. ≥ 50 fps en 390×844 (calidad automática); se avisó de toda caída.
9. La teoría sale de `MOTOR_TEORIA/`; el juego no define teoría propia.
10. Se ve y se siente suave y reconfortante (juicio de Juan).
11. La marca `triadfall_` se escribe sola como en las otras apps.

## 8. Fuera de alcance (no hacer)
Niveles, dificultades, otras tonalidades, sostenidos/bemoles, escalas, tríadas menores/aumentadas/disminuidas, progreso guardado, estrellas, tiempo/movimientos limitados, publicación web, `app.json`. Solo dejar la estructura de datos preparada.

## 9. Reglas para el LLM que ejecute
- Leer `CLAUDE.md` del juego, `APPS/CLAUDE.md` y `docs/CONTEXTO_PARA_SESIONES.md` primero. Proponer antes de mover o borrar.
- Una sub-fase por vez; no avanzar sin cumplir su **Prueba**; en cada **Devolución** frenar y esperar a Juan.
- Reportar fps después de cada cambio visual; avisar de inmediato cualquier lentitud.
- No afirmar cómo suena ni cómo "se siente": solo reportar lo medido y pedirle la opinión a Juan.
- Comentarios en español que expliquen el porqué; sin sobre-ingeniería.

## 10. Preguntas abiertas (para después del MVP)
Meta de nivel, inversiones, mundos menores, tiempo vs. movimientos, solfeo vs. cifrado, publicación. Y: ¿actualizo la ficha desfasada de `metronomo-circular` (dice "solo una imagen" pero tiene código completo)?

## 11. Fases siguientes del nivel Fácil (30/10/2026, pedido de Juan)
Hecho: menú de modos y capas de lectura (Nombres, Grados, Oído). Lo que sigue, en este orden (decidir cada fase con Juan antes de empezar):
1. **Cascadas, nivel 1** — tonalidad y acordes al azar; combos por racha del jugador; una cascada automática solo como bonus cuando al caer se arma sola una tríada válida (suena y dice el nombre del acorde). Las cascadas automáticas no pueden quitarle al jugador el trabajo de reconocer la tríada.
2. **Cascadas, nivel 2** — células especiales cada tanto (comodín que vale cualquier nota, bomba que revienta las vecinas, a definir).
3. **Cascadas, nivel 3** — pulso suave de fondo (como bubbletronome); las jugadas «al pulso» dan más; sin cuenta regresiva ni castigo.
4. **Cascadas, nivel 4** — mezcla de todo lo anterior.
5. **Misiones** — progresiones como objetivo («armá I – IV – V – I» en orden; se iluminan las del pie en secuencia y al final suena como una canción), con datos de `MOTOR_TEORIA/data/top-progressions.json`.
6. **Melodías** — a diseñar aparte (no es un 3 en línea).
Más ideas habladas: mostrar el acorde armado en un diagrama de mástil de guitarra (estilo `DIAGRAMAS_MASTIL`), un botón de cifrado/solfeo, viaje por el círculo de quintas con estrellas. **Medio** (4 notas) y **Avanzado** (modal, cadencias) quedan para después.
