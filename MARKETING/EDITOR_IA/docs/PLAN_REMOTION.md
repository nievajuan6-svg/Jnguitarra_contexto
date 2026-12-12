# PLAN_REMOTION — animaciones con los componentes del EDITOR_IA, listas para reels, clases, cursos y YouTube

> **Actualización 2026-11-03:** la **Fase 7 (mástil) se adelantó y se construyó como el ANIMADOR DE MÁSTIL** (`mastil/`, plan en `docs/PLAN_ANIMADOR_MASTIL.md`, que reemplaza el §5 de este documento). La parte de Remotion de ese flujo (capa con `extras`) está en `docs/PROMPT_REMOTION_MASTIL.md`. Las demás fases no cambian.
> Estado: **plan APROBADO por Juan el 2026-11-01** (no se escribió código al armarlo). Es el **orden vigente**: manda sobre las fases de `MARKETING/REMOTION_STUDIO/HOJA_DE_RUTA.md` (que conserva el detalle del catálogo y de las pruebas P1–P8). Se actualiza a medida que Juan decide.
> **Lo que Juan pidió al revisar (ya incorporado):**
> 1. **Por defecto** la vista previa muestra **la animación sola** (el montaje largo lo hace él en DaVinci). **Opcional (2026-11-01):** modo **"Sobre un video ya editado"** (ver §7b): primero edita con **Kinocut**, y después arma las animaciones a mano con ese video de fondo para ubicarlas; exporta **solo la capa** o **el video final**.
> 2. El **estilo por defecto de las animaciones es el de los componentes del EDITOR_IA** (tarjetas, listas, textos, cuadros de información, compases, CTA…) y **se siguen editando igual que hoy**.
> 3. Una **biblioteca de favoritos y más usados**.
> 4. **Regla básica:** cada componente nuevo del EDITOR_IA queda **disponible para animar automáticamente** ("todo se usa para todo"). Ver §4b.
> 5. **Todo lo del mástil va AL FINAL** (decisión de Juan, 2026-11-01): diagramas de acordes, diapasón de 12/24 trastes con puntos que se mueven y una **segunda app propia, "Editor de animaciones del mástil"**, que es más trabajo y viene **después de los textos y del panel** (Fase 7).

## 1. Contexto
Juan quiere tener **listas, siempre iguales y rápidas de usar**, las animaciones y gráficos que van sobre sus videos, para usarlos con **Kinocut** y en **DaVinci Resolve (versión gratuita)**, desde un **panel parecido al EDITOR_IA** y con bases para algo más avanzado.

**Decisiones de Juan:**
| Tema | Decisión |
|---|---|
| Estilo y edición | **Los mismos componentes y la misma forma de editar del EDITOR_IA** (acordeón de componentes, campos, Estilo A/B, tipografías Montserrat + Calibri) |
| Dónde se monta sobre el video | **En DaVinci**; el panel **no** muestra el video de fondo |
| Cómo se usan | Encima del video (capa transparente), pantalla completa y, **más adelante**, sincronizado con lo que toca |
| DaVinci | Capas listas de Remotion + unas pocas plantillas simples propias de DaVinci (Fusion). **Versión gratuita** |
| Panel | **Propio, tipo EDITOR_IA**, con **Biblioteca de favoritos y más usados** |
| Qué va primero | **Textos y componentes del editor animados** (títulos, listas, tarjetas, CTA, cuadros, compases) y el **panel**. **Lo del mástil va al final** |
| Volumen | **4 a 10 piezas por semana** → lotes y reutilización |
| Tamaños | **16:9 (1920×1080), 1:1 (1080×1080), 9:16 (1080×1920), 4:5 (1080×1350)** |

**Ya existe:** proyecto Remotion 4.0.539 en `MARKETING/REMOTION_STUDIO/` (guías, 12 skills, Chrome para renders; **no se renderizó nada**, el Studio nunca se abrió); `HOJA_DE_RUTA.md`, `docs/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md`, `INTEGRACION_APPS.md`; el **EDITOR_IA** completo (componentes, estilos A/B, ajuste automático, Biblioteca, Ctrl+Z, 461 pruebas); y `reels` (ffmpeg) que **sigue produciendo reels hasta que Remotion lo iguale y Juan apruebe**.

## 2. Cómo trabaja Remotion (en simple)
- **Un video es una página web que cambia según el número de fotograma:** se dice "en el fotograma 0 el título está afuera, en el 15 entra deslizando" y Remotion lo dibuja 30 veces por segundo.
- **Plantilla = pieza con "huecos" (datos):** textos, tonalidad, colores, duración. Cambiás los datos y sale otra versión con el mismo diseño.
- **Studio** = visor con barra de tiempo. **Renderizar** = generar el archivo (un Chrome sin ventana saca cada fotograma; sin placa de video tarda más que la vista previa).
- **Transparencia:** exporta `.mov` ProRes 4444 con fondo transparente para arrastrar sobre tu clip en DaVinci.
- **Datos reales:** lee JSON (acordes y formas de `MOTOR_TEORIA`, pasos del diapasón).
- **Reparto de tareas:** EDITOR_IA = imágenes fijas · **Remotion = movimiento** · Kinocut/ffmpeg = cortar y unir · **DaVinci = montaje, ubicación de las capas y color**.

## 3. Qué se puede hacer (y qué no)
**Sí:**
1. **Animar cualquier componente del EDITOR_IA:** un título que entra deslizando, una lista que aparece de a un punto, tarjetas que se revelan una por una, un CTA con rebote, compases que se llenan, cuadros de información que se despliegan. Con el mismo aspecto que el editor.
2. **Diagramas de acordes** (cuadro vertical de 6 cuerdas con puntos, cejilla, X/O y nombre del acorde) y **diapasón de 12 o 24 trastes** con puntos que **se mueven** de una posición a otra. Estos dos son **componentes nuevos**: se usan también **fijos en los carruseles** del editor.
3. **Biblioteca** de favoritos, más usados y animaciones guardadas.
4. Marca: título con etiqueta, CTA (REGALO · CHACARERA · MAGIA · ZAMBA), marquesina `JNGuitarra.com`, subtítulos animados, intro y cierre.
5. Más adelante: campo armónico, blues de 12 compases con cursor, rasgueo, círculo de quintas, y **sincronizar con lo que tocás**.
6. **Lotes:** varias piezas de una vez y cada una en los **4 tamaños**.

**No hace / límites honestos:**
- **No edita el video en bruto**; en DaVinci **no se le cambia el texto** a un video de Remotion (se cambia en el panel y se regenera en segundos). Para tocar texto dentro de DaVinci: plantillas propias de DaVinci (Fusion), solo lo simple (Fase 8).
- **Render por CPU:** la vista previa es instantánea, el render final tarda; se mitiga con borradores y cola en lote.
- **QUINT no se importa** (build minificado, no se toca) y `DIAGRAMAS_MASTIL` está atado al DOM: del segundo se reutiliza geometría y colores, no el archivo.
- **Reconocer solo qué notas toca la guitarra desde el audio es difícil** (acordes): por eso el movimiento del diapasón empieza **armado a mano**; la sincronización se estudia después.
- **Sin sonido** (regla de Juan).

## 4. Idea central: un solo "motor de componentes" para el editor y las animaciones
Hoy los componentes viven en `editor/js` (dibujan con canvas, de forma idéntica en pantalla y al exportar). **Para que las animaciones se vean y se editen igual, no se reescriben: se comparten.**

**Cómo (a confirmar con una prueba en la Fase 0):**
- **Opción recomendada A · Remotion usa el mismo dibujo del editor.** En cada fotograma se llama al mismo `Render.pintar` pero con un parámetro nuevo de animación por componente (transparencia, desplazamiento, escala, cuánto del texto/ítems se ve) y un modo **sin fondo** (transparente). Resultado: **idéntico al editor, sin duplicar código**, y cualquier componente nuevo (diagrama, diapasón) funciona en las dos partes.
- **Opción B · Portar los componentes a React.** Permite más efectos "de página web" pero duplica el trabajo y puede divergir del editor; solo si A falla en la prueba.
- **Sincronización:** el editor sigue siendo la fuente de verdad; `MARKETING/REMOTION_STUDIO` recibe una **copia de solo lectura** del núcleo por script (misma práctica que `datos/motor/`), con una comprobación de que coincide.
- **Modelo de datos común:** una **escena animada** = una lámina del editor (lista de componentes con sus campos) **+ una capa de animación por componente** (entrada, salida, retraso, duración, estilo de movimiento). Por eso el panel de animaciones puede **reutilizar la pantalla del editor** y agregar una pestaña "Animación".
- **Cambios mínimos al editor (con sus 461 pruebas en verde):** (1) parámetro de animación por componente, (2) modo sin fondo, (3) los componentes nuevos. Nada de esto cambia lo que ya funciona.

## 4b. REGLA BÁSICA: todo componente del editor es animable (y todo se usa para todo)
**Regla de Juan (2026-11-01):** cada vez que se agrega un componente nuevo al EDITOR_IA, tiene que quedar **disponible para animar**, sin trabajo extra.

**Cómo se cumple (se construye en la Fase 1):**
1. **Animación genérica alrededor de cualquier componente.** El motor aplica las animaciones (fundir, deslizar desde cualquier lado, escalar, rebote suave, entrada y salida, retraso, duración) a **cualquier** componente registrado en `bloques.js`: por eso un componente nuevo ya es animable en cuanto existe, sin código de animación propio.
2. **Partes revelables (opcional).** Los componentes con partes (lista → ítems, tarjetas → cada tarjeta, compases → celdas, diapasón y diagrama → puntos y pasos) pueden declarar una función `partes(b)` que dice cuántas partes tienen, para mostrarlas **de a una**. Si no la declaran, se anima el componente completo.
3. **El panel no tiene lista propia de componentes:** arma sus menús leyendo el mismo registro (`window.BLOQUES`) que el editor, igual que hoy el menú "＋ Componente". Lo que aparece en el editor aparece en el panel de animaciones.
4. **La batería de pruebas lo garantiza:** `?prueba=todo` recorre **todos** los componentes registrados y los dibuja **animados** (inicio, mitad y final de la entrada y de la salida) en Estilo A y B y en los 4 tamaños. Si un componente nuevo no es compatible, la prueba falla y avisa.
5. **Regla de construcción** (para que el punto 4 se cumpla siempre): `medir` y `dibujar` son **puros** sobre el canvas; no leen el DOM, ni relojes, ni nada de afuera; todo depende de `b` (sus datos), `T` (el estilo), `R` (el espacio) y del progreso de la animación.

**Checklist al agregar un componente** (lo sigue Claude y queda en `editor/CLAUDE.md`): campos y `nuevo()` · `medir/dibujar` puros · rama del Estilo B (minimal) · categoría en el menú · piso de tamaño de texto · `partes()` si tiene partes · caso en `pruebas.js` · **verificar que aparece y se anima en el panel de animaciones**.

**"Todo se usa para todo", en los dos sentidos:** lo pensado para video (diapasón, diagrama de acorde) se usa también **fijo en carruseles**; los estilos A/B, los tamaños, la Biblioteca y los favoritos valen para láminas y animaciones por igual.

## 5. Mástil: componentes nuevos y la segunda app — **van AL FINAL (Fase 7)**
> Decisión de Juan (2026-11-01): primero textos y panel; todo lo del mástil se hace junto, al final, con un diseño pensado entre todos. Lo que sigue es lo que se va a construir entonces.

### 5a. Componentes (fijos y animables)
- **Diagrama de acorde:** vertical, 6 cuerdas × 4–5 trastes, puntos con rol (T·3·5·7) o dedo, cejilla, X/O, nombre del acorde. Datos de `MOTOR_TEORIA/data/chord-shapes.json` o cargados a mano.
- **Diapasón:** horizontal, **selector 12 o 24 trastes**, marcas de posición (3·5·7·9·12·15·17·19·21·24), cejuela, puntos con etiqueta (nota, grado o dedo). **Pasos:** una lista de posiciones; entre dos pasos los puntos **se deslizan** a su nueva ubicación (se emparejan por rol: T con T, 3 con 3, 5 con 5; los que sobran o faltan aparecen o se desvanecen).
- Colores y roles tomados de `DIAGRAMAS_MASTIL` (estudio previo de qué extraer: geometría, afinación, trastes, cejilla, roles).
- En el editor se ven **fijos** (para carruseles: "tríada de Do en 3 posiciones"); en Remotion, **animados**.

### 5b. La segunda app: "Editor de animaciones del mástil" (idea de Juan, más compleja)
- **Qué es:** una app **nueva y aparte** (no es `DIAGRAMAS_MASTIL`, que no se toca), pensada **solo para animar el diapasón**. Tipo editor: ponés los **puntos en un diapasón largo (12 o 24 trastes)**, armás los **pasos** y los **tiempos**, ves cómo se **mueven** los botones y de ahí sale la **capa transparente** para DaVinci.
- **Cómo se relaciona con lo demás:** usa el mismo componente `Diapason`/`Diagrama` del editor y el mismo estilo; guarda sus animaciones en la **Biblioteca** y se abre desde el **panel de animaciones**; los movimientos quedan como datos (JSON) listos para **sincronizar con lo que tocás** más adelante.
- **Qué se estudia antes de construirla** (estudios, sin prometer): (1) qué de `DIAGRAMAS_MASTIL` se puede **extraer** (geometría, afinación, roles de nota, colores) sin tocar la app; (2) cómo se **definen los movimientos** (puntos que se deslizan entre posiciones, emparejados por rol T·3·5); (3) cómo se **marca lo que tocás en el tiempo** (marcación manual propia, ayuda por audio, captador MIDI) para la sincronización; (4) cuánto del **flujo de la app actual** conviene reutilizar.
- **Cuándo:** Fase 7, después de los textos, el panel, los reels y los demás gráficos. Antes, solo se **anota** y se **respeta la regla** de que todo componente sea animable (§4b), así cuando llegue el momento no hay que rehacer nada.

## 6. Qué código de APPS sirve
| Fuente | Qué aporta | Cómo se reusa | Dificultad |
|---|---|---|---|
| `MOTOR_TEORIA/data/*.json` (`chord-shapes`, `triadas-juego`, `scale-catalog`, `top-progressions`) | Formas de acorde, tríadas, escalas, progresiones | `import` directo (copia de solo lectura) | Muy baja |
| `_comun/motor/teoria.js`, `escalas.js` | Teoría pura | Librería de cálculo | Baja |
| `_comun/motor/mastil.js` | Geometría y cuentas puras del mástil | Base del Diapasón y del Diagrama | Baja–media |
| `DIAGRAMAS_MASTIL/diagramas-mastil.js` (165 KB, atado al DOM) | Colores, roles, cejilla, estilo | Estudio E0: extraer geometría y colores; **no importar el archivo**; la app no se toca sin aprobación | Media–alta |
| `MOTOR_TEORIA/.../svg-core.mjs` | Compases y cifrado en SVG sin DOM | Para blues/campo armónico más adelante | Baja |
| `BOMBO/bombo.js` | Patrones de rasgueo (dentro del código) | Extraerlos como datos **con Juan** (más adelante) | Media |
| `QUINT`, `BUBBLETRONOME` | Círculo de quintas / burbujas | Rehacer con la teoría del motor (más adelante) | Alta |

## 7. El panel de animaciones (el del EDITOR_IA, con una pestaña de movimiento) — sin video
```
┌ JNG  Proyecto │ TAMAÑO ▾ [16:9 1:1 9:16 4:5] │ MODO [Encima | Pantalla completa] │ ESTILO [A][B] │ Exportar ▾ ┐
├ ESCENAS | BIBLIOTECA ┬── vista previa de la ANIMACIÓN SOLA ────────────┬ CONTENIDO | ANIMACIÓN | ESCENA ──┤
│ ★ Favoritos          │  fondo: cuadriculado de transparencia (Encima)   │ componentes (acordeón, igual    │
│ ⏱ Más usados         │  o fondo de marca (Pantalla completa)            │ que el editor) + campos         │
│ 📁 Mis animaciones   │  ▶ ⟲ barra de tiempo                              │ ANIMACIÓN: entrada, salida,     │
│ Marca · Diagramas…   │                                                  │ retraso, duración, movimiento   │
└──────────────────────┴──────────────────────────────────────────────────┴─────────────────────────────────┘
```
- **Misma forma de trabajo:** compacto, plano, menús por categoría, **Ctrl+Z**, ojo para ocultar, arrastrar componentes, Estilo A/B, ajuste automático, atajos.
- **Biblioteca con tres vistas:** **★ Favoritos** (los marcás con una estrella), **⏱ Más usados** (se arma sola contando cuántas veces usás cada plantilla o animación) y **📁 Mis animaciones** (guardadas con su tamaño, estilo y datos, como la Biblioteca del editor). Se puede exportar/importar. *(Propuesta: la misma estrella y el mismo contador se suman también a las láminas del EDITOR_IA; se decide con Juan.)*
- **Vista previa instantánea** de la animación sola; **Crear** pone la pieza en una **cola de render** (lote de 4–10 por semana, cada una en los tamaños marcados).
- **Regla de Juan integrada:** antes de renderizar, **tabla de textos para aprobar**; render **solo al apretar Crear**.
- **Se abre con doble clic en un `.bat`**; por detrás, un servidor local mínimo (Node, ya instalado) usa el renderizador de Remotion. Sin internet.
- **Salida:** `EXPORT/LARGOS/animaciones/<fecha>_<nombre>/` (propuesta; `EXPORT/` no va a git).

## 7b. Modo "Sobre un video ya editado" (idea de Juan, 2026-11-01)
**Flujo:** (1) edita con **Kinocut** (recortes, subtítulos, lo de siempre) y exporta el video terminado → (2) en el panel elige ese video y **arma las animaciones a mano encima**, con su momento y duración, viéndolas tal como van a quedar → (3) exporta como prefiera.
- **Vista previa:** el video aparece de fondo con el interruptor **"Ver sobre mi video"** (sirve para ubicar bien y no tapar lo que Kinocut ya dibujó); se puede apagar y ver la animación sola (modo por defecto).
- **Exportar, a elección:** **(a) solo la capa** transparente (ProRes 4444) para componerla en DaVinci o con Kinocut/ffmpeg (**rápido**); **(b) video final** con las animaciones ya compuestas y el **audio original** del video.
- **Cuándo conviene cada uno:** (b) para **reels y videos cortos** (30–90 s; el render tarda minutos). Para **clases y cursos largos**, (a): armar el video completo vuelve a generar todo y por CPU puede tardar mucho; la capa se compone en DaVinci en segundos.
- **A tener en cuenta:** lo que Kinocut ya dibujó (subtítulos, textos) **queda pegado al video y no se mueve**, por eso el fondo ayuda a ubicar; el video se procesa dos veces, así que **Kinocut debe exportar con calidad alta**.
- **Cómo se construye:** en Remotion, el video del paso 1 se usa como capa de fondo (`OffthreadVideo`, con su audio) debajo de las animaciones; es una opción más de la **Fase 2 (panel)**. No cambia nada de lo anterior.

## 8. Cómo se integra Kinocut y DaVinci
| Caso | Flujo |
|---|---|
| **Clase / curso / YouTube** | Se monta en DaVinci → el panel genera **capas transparentes** (diapasón, diagramas, textos) y **pantallas completas** → Juan las **arrastra y ubica en DaVinci** |
| **Reel (opción "video ya editado")** | **Kinocut primero** (edición completa, export en calidad alta) → panel de animaciones con ese video de fondo (§7b) → exporta **video final** o solo la capa → `EXPORT/REELS/` |
| **Reel** | Whisper → plan JSON (ya existe) → capa de Remotion (título, CTA, marquesina, subtítulos) → compone Kinocut/ffmpeg **o** DaVinci → `EXPORT/REELS/` |
| **Retocar** | (a) cambiar el texto en el panel y regenerar en segundos; (b) 2–3 títulos simples nativos de DaVinci (Fusion Text+) con la misma paleta y tipografía |
- **Formato:** `.mov` **ProRes 4444 con transparencia** (principal), **secuencia PNG** de respaldo. WebM con alfa no se recomienda para DaVinci. Se prueba en la Fase 0 con su DaVinci gratuito.
- Kinocut sigue para `video_info`, `video_doctor`, `video_quality_check`, recortes y composición de reels.

## 9. Fases (cada una con aprobación de Juan antes de seguir)
**Fase 0 · Verificación y prueba de concepto (1 sesión)** — (a) abrir el Studio por primera vez; (b) **render de un título de 5 s con transparencia** probado en DaVinci gratuito; (c) tiempo de render; (d) **prueba del motor compartido:** dibujar una lámina del editor dentro de Remotion y compararla con el PNG del editor (¿idéntica?), animar un componente (entrada deslizando) y exportar sin fondo. *Decide A (recomendada) o B.* *Aceptación:* transparencia correcta en DaVinci y lámina idéntica al editor.

**Fase 1 · Motor compartido y movimiento** — cambios mínimos en el editor (parámetro de animación por componente, modo sin fondo, pruebas en verde); adaptador en `MARKETING/REMOTION_STUDIO`; **kit de movimiento** (fundir, deslizar, escalar, rebote suave, revelar de a un ítem, escribir). *Aceptación:* titular, texto, lista, tarjetas, compases, información y CTA animados, iguales al editor, en los 4 tamaños y en Estilo A y B; **el panel y la batería leen todos los componentes registrados** (regla §4b).

**Fase 2 · Panel de animaciones (MVP)** — pantalla basada en la del editor + pestaña Animación, vista previa de la animación sola y, **como opción, sobre un video ya editado con Kinocut (§7b; exportar solo la capa o el video final)**, **Biblioteca (★ favoritos, ⏱ más usados, 📁 mis animaciones)**, Ctrl+Z, cola de render en lote, tabla de aprobación de textos, salida organizada. *Aceptación:* Juan arma y renderiza 5 piezas en un rato sin tocar código.

**Fase 3 · Marca y reels (paridad con ffmpeg)** — título con etiqueta, CTA, marquesina, **subtítulos animados** dirigidos por el plan JSON; comparación cuadro a cuadro con `reels`; con la aprobación de Juan, los reels pasan a usar las capas de Remotion.

**Fase 4 · Marca para YouTube y cursos** — intro/cierre de 3–5 s, número de clase, "video completo en YouTube", presentación animada (portada, temario, listas, frases destacadas), todo armado con componentes del editor.

**Fase 5 · Más gráficos didácticos** — campo armónico, blues de 12 compases con cursor, rasgueo y metrónomo visual (patrones **definidos con Juan**), círculo de quintas (rehecho con la teoría del motor).

**Fase 6 · Plantillas nativas de DaVinci** — 2–3 títulos simples en Fusion (Text+), editables al vuelo.

**Fase 7 · MÁSTIL (lo más complejo; decisión de Juan: al final)** — en este orden: (a) estudios de §5b (extraer de `DIAGRAMAS_MASTIL`, definir movimientos, marcar lo que tocás); (b) componentes **Diagrama de acorde** y **Diapasón de 12/24 trastes**, fijos en el editor y animables; (c) la **segunda app "Editor de animaciones del mástil"**; (d) **sincronizado con lo que tocás** (marcación manual propia como base; ayuda por audio y captador MIDI como estudio; seguimiento de manos por video descartado). *Aceptación:* un clip real de Juan con el diapasón moviéndose a tiempo; Juan decide el método.

**Fase 8 · Flujo entre apps** — botón "Exportar para video" desde `DIAGRAMAS_MASTIL` (**con aprobación para tocar apps**), `@remotion/player` en la web (**solo con pedido explícito**).

## 10. Reglas heredadas (no se reabren)
Primero vista previa, **no renderizar sin pedido** · textos en **tabla para aprobar** antes de usarlos · **nada que Juan no pidió** · teoría **solo** de `MOTOR_TEORIA` · **no tocar** `APPS/`, `QUINT`, `JNGUITARRA_V2`, `CRUDOS/` sin aprobación · avisar antes de descargas grandes (conexión lenta) · paleta de la marca (`#FF7A1A` y la del editor) · reels finales a `EXPORT/REELS/<título exacto>.mp4` · `reels` sigue hasta aprobar la paridad · **todo componente nuevo del editor es animable** (§4b) · **el editor no se rompe**: sus 461 pruebas (`?prueba=todo`) deben seguir en verde · interfaz: compacta, plana, poco redondeada, menús por categoría, sin avisos rojos · **la vista previa muestra la animación sola por defecto; el video de fondo es opcional (§7b)**.

## 11. Riesgos
| Riesgo | Mitigación |
|---|---|
| Que Remotion no reproduzca el dibujo del editor idéntico (fuentes, canvas) | Prueba en la Fase 0; si falla, opción B (portar a React) |
| Tocar el editor y romperlo | Cambios mínimos, detrás de parámetros opcionales; batería `?prueba=todo` antes y después |
| Render lento por CPU | Vista previa en vivo, borradores, cola en lote; el "video final" solo para piezas cortas (§7b), para largas se exporta la capa |
| Transparencia en DaVinci gratuito | Probar en la Fase 0; respaldo en secuencia PNG |
| `DIAGRAMAS_MASTIL` atado al DOM | Solo se extrae geometría y colores; no se toca la app; el mástil animado va en una **app nueva** (Fase 7) |
| La segunda app del mástil es mucho trabajo | Va al final, con estudios previos y su propia aprobación; mientras tanto todo componente respeta la regla §4b para no rehacer nada |
| `triadas-juego.json` es borrador sin chequeo de Juan | Las piezas que lo usan quedan marcadas "borrador" |
| Detección automática de notas imprecisa | Empezar manual; la detección solo propone |
| Un componente nuevo que no se pueda animar (usa DOM o relojes) | Regla de construcción §4b + la batería falla y avisa |

## 12. Preguntas para Juan (se responden después de aprobar)
**Mástil (se responden cuando lleguemos a la Fase 7, no antes):**
1. **Diagrama:** ¿4 o 5 trastes visibles? ¿mostrar **dedos**, **grados (T·3·5)** o **nombres de nota** dentro de los puntos? ¿cuerdas al aire (O) y mudas (X)?
2. **Diapasón:** ¿siempre **horizontal con cuerda grave abajo**? ¿afinación estándar solamente por ahora? ¿puntos con **nota, grado o dedo**?
3. **Movimiento:** ¿qué tipo de recorrido querés primero: tríada en distintas posiciones, escala subiendo, cambio de acorde?
**Biblioteca:**
4. **Favoritos y más usados:** ¿una **sola biblioteca compartida** con el EDITOR_IA (láminas y animaciones) o **separadas**? ¿querés también ★ y "más usados" en el editor actual?
**Resto:**
5. **Carpeta de salida:** `EXPORT/LARGOS/animaciones/` (propuesta) u otra.
6. **Logo, QR y sellos** para intros y cierres: dónde están los archivos.
7. **Sonido:** ¿clic de metrónomo en gráficos de ritmo? (hoy ninguno).
8. **Respaldo:** ¿repo privado en GitHub para `MARKETING/REMOTION_STUDIO`?
9. **LUT de DaVinci** (`MARKETING/DAVINCI/LUT_JNGuitarra`): ¿se aplica también a las capas?
*(Ya resueltas: estilo = el del EDITOR_IA con A/B; tipografía = Montserrat + Calibri del editor.)*

## 13. Cómo verificamos
- **Fase 7 (mástil):** informe de los estudios, componentes aprobados por Juan y un clip real con el diapasón animado a tiempo.
- **Fase 0:** transparencia correcta en tu DaVinci gratuito; comparación lámina-del-editor vs lámina-en-Remotion; tiempo de render anotado.
- **Cada pieza:** `npm run lint` sin errores · se ve en el Studio en los 4 tamaños y en A y B · idéntica al editor (comparación de imagen) · legible en celular · tiempo y peso anotados · Juan ✅ / ✏️ / ❌.
- **Editor:** `editor.html?prueba=todo` en verde antes y después de cada cambio; la batería incluye, para **cada componente registrado**, su dibujo animado (inicio, mitad, final) en A y B y en los 4 tamaños (regla §4b).
- **Panel:** batería automática (plantillas × tamaños × estilos, biblioteca, favoritos y contador, Ctrl+Z, cola de render) con el Chrome sin ventana.
- **Reels (Fase 4):** comparación lado a lado con el reel hecho por ffmpeg y aprobación de Juan.

## 14. Próximos pasos al aprobar
1. ✅ Hecho el 2026-11-01: este documento se guardó como `docs/PLAN_REMOTION.md` y se actualizaron `MARKETING/REMOTION_STUDIO/HOJA_DE_RUTA.md` (motor compartido con el editor, nuevo orden de fases, tamaños, panel sin video, diagramas y diapasón de entrada, biblioteca), `BITACORA.md`, `editor/IDEAS_FUNCIONES.md` (modo animación) y la memoria.
2. Próxima sesión: **Fase 0** (verificación y prueba de concepto). Las preguntas del mástil (§12, 1–3) se dejan para la Fase 7; la de la biblioteca compartida (§12, 4) conviene responderla antes de la Fase 2.
