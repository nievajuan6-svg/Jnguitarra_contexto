### 2026-12-10: YouTube «Chacarera trunca», batería completa de contenido
- **Hecho:** subtítulos (246) y animaciones editables en Remotion; 52 `.mov` transparentes + `SOLO-ANIMACIONES.fcpxml`; `YOUTUBE_chacarera-trunca.txt`; portadas, flyers y 2 carruseles en Imágenes; 3 shorts en un proyecto (`SHORTS CHACARERA TRUNCA`, en los minutos 0, 6 y 12); en Guion, 3 reels del video (Pensador A, B, C) y 3 nuevos de Instagram.
- **Aprendido:** meter animaciones en el `.fcpxml` que exporta DaVinci rompe el audio; se entrega solo lo nuevo. Gráficos solo para lo que se enseña y quietos mientras toca. Los reels se eligen mirando las métricas.
- **Queda:** probar los dos archivos en DaVinci, publicar, confirmar acordes. Se retoma en `docs/FLUJO_YOUTUBE_COMPLETO.md`.

### 2026-11-21: calendario 23–29/11 y vivo 3 rearmados con las 3 categorías («Stories que venden»)
- Decisión de Juan: todos los reels son ALCANCE (sin CTA ni palabra clave); historias solo para invitar a los vivos gratis (`/vivo`); videos de venta aparte. Skill `contenido` y `TRABAJO/APRENDER/CRITERIOS.md` actualizados (hipótesis «probando»: reels de palabra clave repetidos bajaron las vistas).
- `publicar/_datos/reels.json` y `tareas.json` con la semana nueva; `VIVO 3 REELS` sin los 3 clips con CTA (marcadores `[ALCANCE]`) y `VIVO 3 LARGOS` con marcadores `[RECONOCIMIENTO]`. Los 10 reels ya subidos pasaron a `EXPORT/REELS/SUBIDOS/`.
- **Queda:** el panel Publicar no mira `SUBIDOS` (vista previa y reintento de esos 3 reels rotos; esperar OK de Juan); reel del 21/11 (Marco 05) para que Juan revise y suba (ver que no tenga CTA quemado). Aprendido: el vivo 3 ya estaba transcripto (ficha del 20/11); corte de la demo del flyer = 2:58–4:19.

### 2026-11-20: componente «Guardar en Instagram»
- Pedido de Juan: uno para guardar en Instagram, delicado y bonito (la campanita le parece fea). Nuevo `guardar_ig` en `editor/js/bloques.js` (categoría Video): cápsula fina de vidrio oscuro translúcido con borde finito y sombra difusa, marcador de trazo delgado y Montserrat semibold, sin mano. Tres fotogramas: **antes** (marcador de contorno, «Guardalo»), **toque** (anillos suaves) y **después** (marcador naranja con una estrellita y dos puntos, borde naranja, «Guardado»). Texto y tamaño editables. En el editor de video está en el panel Componentes → **Acciones → Guardar en Instagram**, y «Armar los 3 fotogramas» (Inspector) arma los 3 clips seguidos (cortes secos, sin fundido). La variante «Guardar» del componente de acciones (campanita, mano) sigue como estaba.
- Pruebas: batería del editor de imágenes 626 comprobaciones, 0 fallas (9 nuevas); la del editor de video 293 con las mismas 17 fallas de antes (la prueba nueva de los 3 fotogramas pasa). Mirado en captura. **No probado: cómo lo importa DaVinci ni sobre un video real.**

### 2026-11-20: título de UN solo clip, un texto = sus propios parámetros, visor con cuadrícula e imán, valores que se recuerdan
- Pedido de Juan (pocos parámetros, todo predefinido). **Línea de tiempo:** el título es UN componente aunque tenga 2 o 3 textos (antes un clip por texto). Cada texto lleva en `comp.comp.lineas[i]` `lado` (de dónde viene), `vel` (s), `ret` (espera), `tam` y `x`,`y` (% del cuadro). **Inspector (solo «Componente»):** Estilo, Tamaño (barra), Horizontal y Vertical del título entero (barras, = `tf.px/py`, lo mismo que se arrastra en el visor) y, por cada texto: Texto, Viene de, Velocidad, Tamaño, Horizontal y Vertical. En los demás componentes el Tamaño es una barra y el lugar también. **Visor:** dibuja cada texto entrando a su tiempo; arrastrar mueve el componente ENTERO; **cuadrícula** (botón ▦: fina/media/gruesa) e **Imán** como IMÁGENES (pega a la cuadrícula, al centro y a los bordes y alinea con otros componentes; línea celeste). **Exportar a DaVinci:** `Me.expandirTitulos` arma una copia con un clip por texto y sus fotogramas clave (el proyecto del editor no cambia).
- **Migración:** al abrir un proyecto con las cajas del título separadas se UNEN solas (`Me.unirTitulos`, un paso de deshacer, respaldo `proyecto.antes-de-unir-titulos.json` junto al proyecto). El lugar `comp.pos` pasa a la posición del clip. `generar_proyecto.py` ya arma un clip por título.
- **Valores que se ajustan con el uso:** lo que Juan cambia (estilo, tamaño, lugar por formato y movimiento de cada texto del título) se guarda en `edicion/_datos/entorno.json` → `misc.prefComp` y es lo que traen los próximos componentes de ese tipo (insertados en el editor y reels nuevos del generador, que lee ese archivo). Los componentes ya puestos en un proyecto no cambian.
- Pruebas: 292 comprobaciones; las 6 nuevas pasan. 17 fallas: las 15 de siempre + 2 de divisores de paneles que dependen de la disposición guardada de Juan (cambió durante la sesión; fallan igual sin la cabecera nueva del visor). **Sin probar con el mouse real** (arrastre, imán, barras) **ni el envío del `.fcpxml` a DaVinci** con los clips por texto.

### 2026-11-20: Inspector del editor de video simple (sin Archivo ni zoom)
- Pedido de Juan: «ARCHIVO» tenía demasiado detalle, el tiempo se hace en la línea de tiempo, el zoom corría texto y gráfico para un lado, y los parámetros tenían que ser simples como en IMÁGENES. Hecho en `edicion/js/inspector.js` y `medios.js`: **se sacó la solapa Archivo** (y los campos Inicio/Duración del subtítulo); un **componente** tiene solo «Componente» (textos, Estilo, Tamaño y **Horizontal / Vertical** en % del cuadro, como IMÁGENES; mueve texto y gráfico juntos, las cajas de un título comparten la posición) y «Animación» (presets); sin Video (zoom, rotación, opacidad, rombos) ni «Dibujar»; un **clip de video** tiene Zoom y Posición X/Y sin rombos; **se sacó el zoom suave de cámara** del Inspector. Los proyectos conservan sus datos. Batería: 285 comprobaciones, mismas 15 fallas de antes (2 pruebas del zoom suave pasaron a verificar que ya no está). **Queda a decidir con Juan:** esconder el panel Parámetros (fotogramas clave) y la solapa Animación.

### 2026-11-20: panel Componentes limpio (sin frases)
- Pedido de Juan: sin textos explicativos. El panel Componentes ahora es solo la galería (nombres de categoría y miniaturas, se arrastran a la línea de tiempo; doble clic también agrega). Los **estilos del título** aparecen arriba **solo cuando hay un título elegido** en la línea de tiempo (ya no siguen al cabezal); un clic cambia. Se sacó el botón «＋» y las frases de ayuda; «⇄» solo aparece con un componente elegido. `edicion/js/medios.js`. Batería: 284 comprobaciones, mismas 15 fallas de antes.

### 2026-11-20: estilos de título con vista previa en el panel Componentes (un clic cambia el título)
- Pedido de Juan: el selector del Inspector era incómodo. Ahora, arriba del panel **Componentes** (izquierda), la sección «Título del reel o video» muestra los 5 estilos **dibujados con el texto de su título**; un clic cambia el título (las cajas del grupo juntas, mismo texto, lugar y animación). El título activo es el elegido en la línea de tiempo o el que está en el cabezal: al mover el cabezal a otro reel, el panel pasa a mostrar el de ese reel. Un título viejo (etiqueta + caja) se convierte a cajas con su texto. Código: `edicion/js/medios.js` (`clipsDelTitulo`, `cambiarEstiloTitulo`, `pintarTitulos`), `edicion/css/edicion.css`. El selector del Inspector sigue.
- Pruebas: 3 nuevas en `pruebas2.js` (pasan); la batería queda en 284 comprobaciones con las mismas 15 fallas de antes (pantallas y paneles, sin relación). Mirado en captura del editor real con `VIVO 3 REELS`. **Sin probar el clic con el mouse real.**

### 2026-11-20: el menú de exportar dice «a DaVinci»
- Pedido de Juan (para no olvidar qué hace): en `edicion/` los comandos pasan a **«Exportar a DaVinci en .MOV…»** (Ctrl+E) y **«Exportar a DaVinci en PNG…»**; el diálogo y su botón dicen lo mismo. Solo cambió el nombre (`comandos.js`, `app.js`); la función es la misma. Guías al día (`docs/FLUJO_VIDEO_NUEVO.md`, `edicion/LEEME.md`).

### 2026-11-20: Mástil más simple y ágil (etiquetas automáticas, tamaños por formato, Avanzado, flechas)
- Hecho en `mastil/` (detalle en su `CLAUDE.md`): modo Automático/Manual de etiquetas con reconocimiento del acorde por el motor, tamaño por formato con botones, casilla Avanzado y flechas. Batería del Mástil: 264 comprobaciones, 0 fallas. **Batería del editor de video (`edicion/`): 281 comprobaciones, 15 fallas** (la ficha decía 1 conocida; son de pantallas y paneles, no se pudo comparar con el estado anterior): a revisar. Planes escritos: biblioteca de Ted Greene (MOTOR) y detector de acordes (APPS/detectordededos).

### 2026-11-20: quitado todo el zoom suave de los videos (pedido de Juan)
- Sacados los keyframes de zoom de los clips de `VIVO 3 REELS`, `VIVO 2 REELS`, `VIVO 2 LARGOS` y `ARMONIA M1 REELS` (no se regeneró nada: cada proyecto conserva lo que Juan hizo; los clips siguen partidos en pasos, sin efecto). `zoom_suave` en 0 en los planes `vivo-03`, `vivo-2` y `armonia-m1`. Respaldos de los proyectos en la carpeta temporal de la sesión. El panel «Zoom suave (cámara)» del Inspector sigue (es manual). **Falta que Juan reabra los proyectos sin guardar el abierto.**

### 2026-11-20: título de los reels con «Estilo» (5 opciones) y el de antes como predeterminado
- Pedido de Juan: no podía cambiar el título de los reels ni quería el redondo con esa tipografía; quería el de antes y varias opciones con la misma estética. `titulo_cajas` (editor/js/bloques.js) ahora tiene el campo **Estilo**: Clásico (el de antes: Segoe UI, cajas casi rectas, naranja + oscura), Clásico centrado, Clásico escalonado, Cajas oscuras con barra naranja y Redondo (el de siempre, Montserrat). Se cambia en Inspector > Componente sin tocar el texto y vale para las 3 líneas (`estilo` en `COMPARTIDOS` de `edicion/js/medios.js`).
- Los proyectos nuevos de `generar_proyecto.py` salen en `clasico` (`estilo` en la pieza o el proyecto lo cambia); los ya armados (sin `estilo`) siguen en Redondo hasta que Juan lo cambie. Batería del editor: 609 comprobaciones, 0 fallas (nueva prueba por estilo). Mirados en captura los 5 estilos. **Sin probar en el editor de video (`edicion/`) ni con teclado real.**

### 2026-11-20: vivo 3 (Mano derecha) armado: 3 reels con CTA VIVO + comunidad
- Juan aprobó 3 reels (el «y» del tiempo 2, «tacata», contar en 3 y en 2) para invitar al **vivo 4 gratis: SHELL VOICINGS, jueves 26/11 a las 11:00 (Argentina)**. Juan crea el evento y lo sube a la web (activa `/vivo`).
- Armado: `CRUDOS/VIVO 3 REELS/proyecto.json` y `CRUDOS/VIVO 3 LARGOS/proyecto.json` (comunidad sin el prototipo del flyer, 2:58–4:19); plan `video/planes/vivo-03-editor.json`; paquete `MARKETING/CONTENIDO/vivo-3/PLAN.md`; campaña `METRICAS/campanas/vivo.md` (clave tentativa). Sin PNG. Nada publicado.
- **Falta (Juan):** revisar reels y descripciones en el editor, crear la automatización VIVO en Meta con su link, confirmar hashtags y clave `vivo`, publicar escalonado con OK.

### 2026-11-19 (noche): historias del libro exportadas; qué hacer en la próxima tirada
- Juan sacó la historia 4: quedaron **5 historias** en `EXPORT/HISTORIAS VENTA LIBRO/` (las sube él desde el celular con stickers; hoy va con el link de compra en sticker).
- **A ANOTAR PARA LA PRÓXIMA TIRADA (semana que viene):** (1) grabar **4–5 ganchos de prueba** (esta vez se grabó uno solo; Juan cree que puede hacerlo mejor); (2) incluir **«ESCRIBÍ LIBRO»** en el cierre — él responde con el link (revierte la decisión del 18/11 de «sin palabra clave»; el CTA del video de hoy es solo el sticker de enlace); (3) hacer otra secuencia con **las mismas animaciones y el mismo flujo** (Remotion + `transcribir_linea.py` / `retimar_subtitulos.py`).

### 2026-11-19 (tarde): render para DaVinci y LUTs de prueba
- Renderizado en `EXPORT/DAVINCI/VENTA LIBRO COMPLETO/remotion/`: `01_subtitulos.mov`, `02_frases.mov` (ProRes 4444 con alfa, 309,97 s), `H5_comunidad_y_apps.mov` (alfa) y mp4 de H2 hojas 1 y 2, H3 nube 1 y 2, H6 hojas y tapa. Scripts: `REMOTION_STUDIO/herramientas/render_venta_libro.sh` y `render_subtitulos.sh`. Las primeras capas de subtítulos salieron de 308,2 s (duración fija mal puesta) y se re-renderizaron. Falta que Juan importe todo a DaVinci y diga qué ajustar.
- 5 LUT `.cube` de prueba en `MARKETING/DAVINCI/LUT_JNGuitarra/` (`generar_luts.py` los regenera; comparación en `pruebas/comparacion.png`): cinematográfico, cálido, vivaz, natural sutil, madera dorada. El crudo ya es cálido (pared crema): los cálidos lo empujan a amarillo.

### 2026-11-19 (tarde): palabras que faltaban en los subtítulos (por orden de Juan)
- Comparado el audio (Whisper) con el texto: Juan confirmó «tocar acá abajo **y** que quieren». Se agregaron las palabras que sí se oyen (prob. ≥ 0,89): «acá abajo **y** que» (1:22), «vos **a** mano alzada» (1:38), «**Por** otro lado» (3:53), «**que** lo leas» (4:50). Dudosas y NO tocadas (decide Juan): «tener acceso [a formas] de encarar» (4:18), «te cuent**e**/o» (2:26), «que vos lo/los completes» (4:47).
- Nueva `herramientas/retimar_subtitulos.py` (reubica los subtítulos en el audio sin tocar el texto; vuelve a correrse tras cambiar `libro.json`).

### 2026-11-19 (tarde): subtítulos retimados contra el audio real, frases sobre animaciones, Montserrat
- **Juan aclaró** que «Entender la guitarra arreglando canciones» al arrancar la historia 6 SÍ está en su audio y que no se corta nada ni se cambia el texto. Causa: el `.srt` que yo había armado tenía los tiempos corridos (hasta 1,7 s, por ej. en las historias 3, 4 y 5).
- **Hecho:** `herramientas/transcribir_linea.py` (faster-whisper sobre el audio de la línea de tiempo unida, con tiempo por palabra) → 571 de 579 palabras de los subtítulos reconocidas; cada subtítulo se reubica donde se dice (texto idéntico; ninguna palabra cortada). Cues que empezaban antes del video o terminaban después se ajustan al comienzo/final de su historia. Original guardado en `src/subtitulos/libro_srt_davinci_original.json`. Faltas: «Paraná», «También».
- `SubtitulosLibro`: (1) frases grandes sobre una animación pasan a subtítulo normal; «toda esa nube» espera a que termine la nube; (2) subtítulos de <0,5 s se unen con el siguiente (hasta 4 palabras, dos renglones); (3) tipografía **Montserrat** de la marca (`public/fuentes/`), prop `fuente` (`calibri` disponible; MARCA.md dice Calibri para subtítulos de apoyo).

### 2026-11-19 (tarde): historia 5 sin frase final; historia 6 con hojas para completar a lápiz
- Historia 5: se quitó «Tus arreglos, con ayuda de la tecnología»; las tres apps se reparten todo el bloque (Diagramas 0,9–5,2 s · Hojas 4,9–8,9 · QUINT 8,6–12,6) y QUINT queda hasta el final.
- Historia 6: nuevo bloque `HojasHistoria6` (misma animación que la historia 2) con hojas en blanco del libro **p009, p026, p031 y p078** (renderizadas del PDF V2 a `public/libro/`), de 283,7 a 293,2 s; antes y después se ve a Juan hasta la tapa (5:04). Las hojas de la historia 2 y la tapa ahora usan `zonaSegura`. Se evitó p010 (nombra una canción).

### 2026-11-19 (tarde): historia 5 con pantallas REALES
- Juan: «los dibujos son demasiado abstractos, ¿por qué no copiás el código de visualización de la web?». `PlataformaHistoria5` ahora usa **capturas reales** en `REMOTION_STUDIO/public/pantallas/` (fuera de git): la comunidad = prototipo `JNGUITARRA_V2/docs/comunidad/prototipo` (**datos de ejemplo**; copia en el scratchpad sin el mensaje de spam y sin la barra de arriba; el repo de la web no se tocó) y tres apps del servidor local de APPS (:4200): Diagramas de mástil (con su diagrama 16 cargado por `#d=j…`), Hojas de arreglos (**lienzo vacío**) y QUINT. Recuadro naranja sobre la respuesta de Juan; chips con el nombre de cada app; cierre en texto grande. La comunidad **real** de la web pide login: no se capturó.
- Verificado con imágenes fijas con las zonas seguras marcadas; movimiento sin ver.

### 2026-11-19 (tarde): tapa desde 5:04 e historia 5 dentro de `LineaVentaLibro`
- `TapaHistoria6` ahora entra a los **304,0 s (5:04)** y dura hasta el final (5,97 s); la hoja se achica (`zonaSegura`) para quedar entre y=250 e y=1540. El link lo pone Juan a mano en Instagram. `LineaVentaLibro` ahora muestra también la historia 5 (`PlataformaHistoria5`) y la tapa. Verificado con imágenes fijas; falta verlo en movimiento en el Studio.

### 2026-11-19 (tarde): zonas seguras de historias (Instagram y Facebook)
- Regla usada (1080×1920): **arriba ≈ 250 px y abajo ≈ 380 px quedan tapados** por el nombre de la cuenta, la barra de progreso y «Enviar mensaje»; lados 65 px. Son medidas habituales de las dos apps (cambian con las versiones: confirmar en una prueba real subiendo una historia).
- Nube: escala 0,72 → 0,64, empieza en y=225 y termina en ≈1436 (textos de la nube reescalados con ella); subtítulos normales en y=1440, 72 px (antes 1540: pisaban la nube y entraban en la zona de abajo). `PlataformaHistoria5`: títulos desde y=270 y cartel/cierre a 400 px del borde de abajo. Verificado con imágenes fijas con las franjas marcadas.

### 2026-11-19 (tarde): nube 2:46 — la causa real: ids de máscara repetidos en el Studio
- **Juan tenía razón:** la animación estaba bien; lo roto era el color (nube oscura, sin diapasón ni notas). **Causa (reproducida en el Studio con Chrome):** el Studio monta la nube dos veces y los `<mask id="soloContornonueva">` salían duplicados → el navegador usaba la máscara de otra copia y la nube salía rellena de tinta. **Arreglo:** `useId()` en `Nube` (ids únicos; 0 duplicados). Visto en el Studio a 2:55: papel, nube clara, diapasón y botones bien.
- **Revertido** `NubeHistoria3Parte2` a la versión original (reinicia + 11 gráficos de 0,62 s + disipación, 10 s). Se mantiene el papel horneado (`public/fondo/papel.jpg`, idéntico) y el video unido de `LineaVentaLibro`. Lección: probar en el Studio real, no solo con imágenes fijas.

### 2026-11-19 (tarde): nube parte 2 (2:46) — calzada con lo que dice Juan y papel horneado
- **Qué estaba mal en 2:46:** (1) los gráficos iban a ritmo fijo y **no coincidían con la voz** (se veían octavas mientras decía «una nota sola»); (2) el papel con grano (`feTurbulence`) se recalculaba en cada cuadro: pesadísimo sin placa de video.
- **Arreglo:** `NubeHistoria3Parte2` ahora sigue el `.srt`: nube vacía en «una nota sola» y «todo el diapasón» → gráfico 10 (2 notas) en «dos notas» → 14 (3 notas) en «tres notas» → 15, 16 y la nube se va en «liberando toda esa nube» (10,5 s). El papel se hornea una vez en `public/fondo/papel.jpg` (composición `PapelFondo`). Verificado con imágenes fijas en `LineaVentaLibro` (4974 + 12/100/165/222/288 cuadros); **movimiento en el Studio sin ver**.

### 2026-11-19 (tarde): Studio con `LineaVentaLibro` trabado — video unido en un solo archivo
- **Síntoma de Juan:** al dar play se rompe el reproductor, se superponen los audios, la imagen se va y las animaciones parecen corridas. **Causa:** 55 `OffthreadVideo` (uno por corte) en el Studio, sin placa de video. **Arreglo:** `REMOTION_STUDIO/herramientas/previa_linea.py` une los cortes en `public/fondo/linea-venta-libro.mp4` (540×960, 309,97 s exactos, un cuadro clave por segundo) y la composición lo reproduce con `Html5Video` (nativo). La copia del crudo pasó a `entradas/`. **No verificado en el Studio.** Si las animaciones siguen entrecortadas: renderizar una previa liviana (a pedido de Juan).

### 2026-11-19 (tarde): video del libro — subtítulos aprobados, historia 5, tapa y nube parte 2
- **Juan aprobó todo.** `SubtitulosLibro`: blanco con **borde negro** en todo (sin tinta oscura), sin movimiento (solo transparencia), sin solapes, sin naranja ni subrayado; las **10 frases del método** salen enteras, grandes al centro (`destacadas`: sin «aplicaciones» ni «completes a lápiz»).
- **Historia 4:** sin Remotion (solo Juan; la «hoja de 10 min» se descartó). **Historia 5:** nueva `PlataformaHistoria5` (`src/libro/`): bloque A 0,6–14,6 s «La comunidad» (hilo de consultas/respuestas + «Solo para quienes tienen el libro»), bloque B 15,4–28,2 s «Las aplicaciones del libro» (Diagramas de mástil, Hojas de arreglos, QUINT) + «Tus arreglos, con ayuda de la tecnología». Dibujos abstractos, no capturas reales. **Historia 6:** `TapaHistoria6` = tapa p001 desde 21,0 s hasta el final; el link lo pone Juan a mano en Instagram (sin precio).
- **Nube parte 2:** 6 gráficos (06, 09, 10, 13, 14, 16) a 1,3 s en vez de 11 a 0,62 s, más la disipación (1,7 s).
- Verificado solo con `tsc --noEmit`; **no se abrió el Studio ni se renderizó**. Falta que Juan lo mire en el Studio.

### 2026-11-19: video del libro — animaciones calzadas con la voz, previsualización con los cortes de DaVinci y subtítulos (en revisión)
- **Aclaración de Juan:** no son huecos, son **6 historias** separadas (51, 57, 32, 22, 30 y 27 s). Las animaciones tapan su imagen (queda solo la voz) y duran poco: hojas y nube con **él hablando antes, en el medio y después**.
- **Historia 2 (libro):** bloque 1 = 3 hojas (p029, p062, p043; 18,3–27,3 s); él solo hasta 41,6 s; bloque 2 = 4 hojas (p050, p084, p099, p101; 41,6–57,27 s). `HojasLibro` ahora acepta `cambios` y `duracion`; entrada 0,4 s, giro 0,5 s.
- **Historia 3 (nube):** parte 1 C-G-E-A-D 2,4–12,4 s (hasta «casillero 5»), él, parte 2 19,5–29,5 s (desde «una nota sola» hasta «tapa todo el diapasón»), él. **ROTO (Juan, 2:46): la parte 2 va a 0,62 s por gráfico y el manchón (15 cuadros), los puntos y el texto no terminan de dibujarse (se ve fantasma). Arreglo pendiente: menos gráficos en la parte 2 o animar más rápido.** Además los subtítulos blancos casi no se leen sobre el papel de las animaciones.
- **`LineaVentaLibro`** (Studio): reproduce los 55 cortes del `.fcpxml` de Juan con una copia liviana del crudo (`public/fondo/previa-venta-libro.mp4`, 540×960, hecha con ffmpeg; el hardlink al crudo de 1 GB se borró: el render copiaba 1 GB) y encima hojas, nube y subtítulos (capas apagables). Script `REMOTION_STUDIO/herramientas/fcpxml_a_json.py`. Verificado con imágenes fijas; **no se vio el movimiento ni se oyó en el Studio**.
- **Subtítulos (`SubtitulosLibro`):** Juan pidió 1-2 palabras por vez, más grandes y más lentos (hecho: 80 px, 258 grupos). Luego: no le gusta el movimiento (saltan), que no se solapen, **sin naranja**, y resaltar = frase grande al centro. **Hecha la tabla de propuesta (sistema + 10 frases): espera su OK antes de tocar el código.**
- **Quedó:** arreglar nube parte 2; Juan aprueba la tabla de subtítulos; definir historias 4 (¿hoja 10 min por día o la saca?), 5 (comunidad/plataforma, ¿graba pantalla con OBS?) y 6 (tapa + link). Sin renders hasta que Juan lo pida. **Juan reinicia la PC: Remotion le puso lenta la PC y se le rompió el gráfico del monitor.**

### 2026-11-18 (noche): video del libro — del crudo a la línea de tiempo de DaVinci
- Juan grabó `CRUDOS/VIDEO VENTA LIBRO.mp4` (13:12). Transcripción + ficha en `reels/trabajo/video-venta-libro/`. La ficha proponía borrar 3:40–10:15 por «tomas repetidas»: era falso aviso (se ignoró).
- Primer armado (5 historias, 2:31) cortó demasiado → Juan: «no cortes de más, solo repetido, equivocado y silencios». Rehecho en su **orden de grabación**: `CRUDOS/VENTA LIBRO COMPLETO/proyecto.json` (7 historias, 5:03, cortes por silencios >0,9 s, tramo de guitarra 0:23–0:45 incluido, marcadores de Remotion). Plan: `video/planes/venta-libro-completo.json` (el de 5 historias quedó en `venta-libro-editor.json`).
- `generar_proyecto.py`: nueva opción `"exacto": true` en la pieza (respeta los cortes tal cual, sin pegarlos a las palabras).
- Juan editó en DaVinci y sobreescribió `EXPORT/DAVINCI/VENTA LIBRO COMPLETO/…fcpxml` (55 cortes, 5 gaps de 13–22 s, +19,6 dB). Se generó `…_DAVINCI.srt` con 204 subtítulos sobre SU línea de tiempo (3 palabras, CAGED, «completes»). Diferencias: sacó repetidos/equivocados y el bloque «tres canciones arregladas» (9:47–10:02) y el inicio de «Quédate que te cuente».
- Estética pedida: sobria, animaciones lentas, academia de música tipo Berklee. Subtítulos animados con Remotion: al final de todo. Método: sin renders hasta que Juan lo pida; al final importa a DaVinci y renderiza.
- **Quedó:** Juan dice qué clip va en cada gap; exportar/ajustar clips nube 1-2 y hojas (Remotion); tapa + link; toma nueva (vivos, cursos gratis, link de compra); subtítulos animados.

### 2026-11-18: Editor de IMÁGENES: selección de gráficos, cuadrícula con imán, líneas de alineación y botoncitos
- **Problema de Juan** (carrusel «Improvisar» con 3 acordes del Mástil): no podía seleccionar el del medio. **Causa:** cada componente registraba como zona tocable toda su fila (ancho entero) y los tres se pisaban. **Arreglo:** la caja tocable es lo que se dibuja (`cont` en `imagen`), gana la más chica y Alt+clic alterna entre los que se pisan.
- **Nuevo:** cuadrícula de 3 niveles + botón imán (arriba), el imán alinea con otros elementos y con el centro/bordes de la pieza y traza líneas celestes (idea de Juan, estilo Canva). Alineación, Ancho y Posición pasan a botoncitos con dibujo; «Mover» sin barras.
- Pruebas del editor: 599 comprobaciones, 0 fallas (14 nuevas). Lo que no se puede probar sin mouse real (arrastre con imán a mano) lo mira Juan.

### 2026-11-18 (tarde): IMÁGENES, Calendario, libro en Remotion y guion en 5 historias
- **IMÁGENES:** `agregarSinMover` (editor.js): al agregar, pegar o duplicar un componente los que ya estaban **no se mueven** (se guarda la diferencia en su `pos` del formato); el nuevo va debajo del último. **Ctrl+C / Ctrl+V** copian un componente a otra lámina **en el mismo lugar**; **Ctrl+Mayús+V** reemplaza el elegido en su lugar (+ botones Copiar/Pegar/Reemplazar). 3 pruebas nuevas (batería: 0 fallas).
- **Calendario/Instagram:** el reel «Porcentajes de música» falló 2 veces en «subir el video» (`ProcessingFailedError`). Ahora `publicar_api.py` hace 3 intentos (índice del MP4 al principio → copia recomprimida ~10 MB → video de la Página por `video_url`), los errores dicen el paso y, si fallan todos, traen el diagnóstico (estado del contenedor y cuota). Salió publicado (12:55); no se sabe con cuál intento. «Nueva publicación» rehecha al estilo Meta Ads (1 foto = foto, 2-10 = carrusel, error si las proporciones difieren; sin selector de carpetas). 55 pruebas Python OK. Stickers interactivos de historias: **no se pueden por API** (solo a mano en Instagram).
- **EDITOR_IA** abre como ventana propia maximizada (`servidor.py --ventana`, `INICIAR_EDITOR.bat`).
- **Libro:** composición `HojasLibro` en REMOTION_STUDIO (tapa + hojas con muchos gráficos: p1, p50, p29, p43, p62, p72, p99; texto abajo; 15 s). Guion rehecho como **5 historias** (estructura de META IA) con las decisiones de Juan: link directo a la compra, sin precio, sin palabra clave, sin canción ni tonalidad.
- **Quedó:** Juan importa el guion y graba placas 1 y 5; exportar clips 1-2 (nube, solo hay prueba) y 3 (hojas). Se retoma en `guion/venta-libro/LEEME.md` y `../REMOTION_STUDIO/CLAUDE.md`.

### 2026-11-18: Calendario publica foto, carrusel e historia (además de reels)
- **Prueba real:** historia de imagen en Instagram con el flyer VIVO (1080×1350: salió con bordes; para historias se exporta «Historia / reel 9:16»). Token ya tenía `instagram_content_publish` y `pages_manage_posts`. Truco: Instagram pide link público, se lo da la propia Meta al subir la foto a la Página sin publicar.
- **Construido:** `publicar_api.py` (`crear`, `publicacion/borrar`, `imagenes`, `imagen`, publicadores de imagen para IG y FB), pantalla «Nueva publicación» + avisos de proporción, 9 pruebas nuevas (52 en total, OK) y pruebas de pantalla OK. Detalle y qué falta probar en real: `publicar/CLAUDE.md`.

### 2026-11-17: tablero servido por el servidor local y plantilla de flyer del vivo
- **Hecho:** `servidor.py` sirve `/mapa` y guarda `TABLERO.md` solo (`/api/tablero`); `INICIAR_EDITOR.bat` abre el tablero; plantilla «Flyer: sesión en vivo» en `editor/js/plantillas.js`; `_enlace` acepta el código del Meet. El Calendario **no** sube imágenes ni historias (solo reels): se hacen a mano y se marcan publicadas. Probado con curl y Chrome sin ventana; **sin probar el arrastre con mouse real**. Reiniciar el servidor.

### 2026-11-08 (noche): Módulo 2 de Armonía v2 y plantilla de clase v2

### 2026-11-13 (noche): PUBLICAR también sube a la Página de Facebook
- **Pedido de Juan:** el reel sube solo a Instagram; que SUBIR publique siempre en los dos (Instagram y la Página de Facebook, no la cuenta personal). Para los reels de mañana en adelante; el de hoy (chacarera-reel-04) quedó solo en Instagram.
- **Hecho:** `publicar_reel_facebook` en `publicar_api.py` (Reels de Páginas, tres fases); `subir()` publica en las dos redes y el reintento solo en la que falte; campos `fb_*` en `reels.json`; dos íconos por red en la ficha; SUBIDO verde solo si salió en las dos. 16 pruebas de Python sin internet y pruebas de la pantalla OK. **No se probó una subida real a Facebook.**

### 2026-11-13: PUBLICAR, el calendario de subida de reels
- **Pedido de Juan:** calendario simple, minimalista y sin textos explicativos, para ver los días de subida, revisar cada reel con su plantilla de publicación y subirlo con un botón (SUBIR celeste → SUBIDO ✓ verde). Sale de la ficha «Publicar» de `EDITOR_IA.html`.
- **Hecho:** `publicar/` (pantalla, `publicar_api.py`, 14 pruebas de Python, pruebas del navegador con `?prueba=todo`); enganche mínimo en `edicion/servidor.py` (rutas `/api/publicar/...`). Mes con arrastre para cambiar de día, ficha con video + texto + hashtags con guardado automático, SUBIR con confirmación, aviso rojo RENOVAR TOKEN, historial de cambios en `_datos/reels.json` para que Claude lo lea.
- **Contenido cargado:** 12 reels (CHACARERA 04–07 y REGALO 01–08). Los de REGALO son clases individuales: se transcribieron los 12 con Whisper (`reels/trabajo/reels-2026-11-13/reel-NN`) y se armaron las descripciones con la plantilla de `reels/DESCRIPCIONES.md`, sin nombres de alumnos. Se alternan CHACARERA y REGALO, uno por día desde el 13/11.
- **Verificado:** pruebas de Python y del navegador (jsdom) OK; el servidor entrega el panel, los datos y el video con Range. **No se probó una subida real a Instagram**: la hace Juan con SUBIR.
- **Causa del problema de los verticales (a comprobar):** se subían como «Publicación» y no como «Reel» en el planificador de Meta (Juan lo confirmó). Marco 02 (2:02) se sacó.

- `guion/guion.html`: plantilla «Clase de armonía» rehecha (11 etapas, 6:00; tipos Retomá/Jugá/Chequeo; checklist de producción); **Juan: la estructura le gusta**. `guion/armonia-m2/`: generador, 6 guiones importables, `GUION_M2.md`, `verificar_mastil.py` (38/38) y `PLAN_M2.md` v2.
- **La v1 del M2 se descartó** (repetía el atajo MI–SI y tono/semitono del M1; «pasar el acorde por la cuadrícula» era incorrecto; no se había leído el libro de Juan ni Herrera ni el programa LEMPA). v2 con las clases pedidas por Juan: CAGED y sus formas de uso · tríadas en cuerdas agudas · atajos de grados y relativa · unísonos/equísonos/octavas/todos los DO · Oración del remanso en varios lugares · hito. Lenguaje alineado con Herrera (intervalos cap. IX, modo mayor XIII, funciones XVII) y LEMPA.
- Regla nueva en `guion/CLAUDE.md`: leer y citar las fuentes antes de entregar un guion. Corrección de Juan: una misma nota suena hasta en 5 lugares (el MI agudo, hasta el casillero 19).
- Sin commit todavía (junto con el arreglo del primer paso PNG en `edicion/exportar_proyecto.py`). Falta de Juan: tonalidad/acordes de la canción, confirmar la 2.2 y sus definiciones de unísono/equísono/triángulo.

### EXPORTAR EN PNG: el primer paso salía vacío en DaVinci (2026-11-08)
- **Síntoma (Juan):** al importar los PNG de Armonía M1 en DaVinci, muchos gráficos empezaban con el diagrama vacío.
- **Causa:** `t_ver_paso` sacaba el PNG a `inicio del clip + 0,52 s`. En 8 de los 39 gráficos (G26, G27, G28, G34–G37, G39) el primer paso empieza entre 0,3 y 1,2 s después del comienzo del clip, así que el cuadro se sacaba antes de formarse (solo la grilla). Además, con pasos que se suceden rápido, un paso podía salir a mitad de su transición.
- **Arreglo:** `paso_formado()` en `edicion/exportar_proyecto.py`: cada PNG es el paso **aislado** (sin los siguientes) en el instante en que ya está entero, medido desde `p['t']`; nunca después del fundido de salida. Comprobado a ojo con G34 (antes: grilla vacía; ahora: acorde de Do completo).
- **Pruebas:** `edicion/tests/test_paso_formado.py` (5 casos) y exportación real `?prueba=acordes` OK. Mi prueba anterior de PNG dejaba archivos en la carpeta de pruebas de exportación: ahora usa `edicion/_datos/prueba_png`.
- **Para Juan:** volver a exportar en PNG los módulos que ya exportó (se redibujan solos); los próximos salen bien.

### EDITOR IA: COMPONENTES EN JSON SIN PNG, REEL VERTICAL, MARCA DE AGUA (2026-11-08, 5.ª parte)
- **Regla de Juan (la más importante):** nada de PNG hasta que él toque Exportar. Los componentes (títulos, CTA, marca de agua, ejercicios, pastillas) son **JSON dentro del clip**; el editor los dibuja **en memoria** (`EIA.medios.imgComp`) y los PNG se generan **al exportar** (`prepararExport`: copia del proyecto con rutas, un PNG por componente distinto). Se borraron los PNG de subtítulos (337 + 703, un canal V5 que nadie pidió) y los de componentes de `VIVO 2 REELS`, `VIVO 2 LARGOS` y `ARMONIA M1 REELS`; los subtítulos son **solo el canal ST1** (editable). `generar_proyecto.py` ya no usa `subtitulos_animados`.
- **Marca de agua** (`marca_agua` en `editor/js/bloques.js`: texto, pastilla, con líneas, naranja) reemplaza a la marquesina en los reels; los proyectos se convirtieron.
- **Panel Componentes:** catálogo completo del editor de imágenes (se pide al iframe con `{eia:'catalogo'}`) + estilos de fábrica (`Me.FABRICA`), «＋» agregar y «⇄» reemplazar el elegido (mismo lugar, tiempo y movimientos). El Inspector toma los campos de cada tipo del catálogo. Al tocar un componente, el Inspector abre en «Componente». Vista previa de cada componente en el panel; nombres de marcadores solo al pasar el mouse.
- **Reel vertical:** un botón en el Visor (más el tilde en Área de trabajo): la imagen ocupa toda la altura a la derecha, en Videos y en Gráficos. Se sacó la botonera repetida del Visor. Zoom de cámara con etiqueta «▲/▼ zoom» en la línea de tiempo y `Video > Quitar el zoom`. Animación más lenta/rápida y en bloque; Supr con un rombo elegido borra solo el rombo.
- **`ARMONIA 01` (el curso M1 de Juan):** sus 30 PNG sueltos (9 títulos, 10 ejercicios, 11 pastillas) se rehicieron como componentes editables, en el mismo lugar (`titulo_video`, `info`, `pastilla`). Respaldos del proyecto antes de cada cambio (carpeta temporal de la sesión).
- **Pruebas:** editor de video OK salvo la falla vieja (enlace de Armonía a `05_EDITOR_IA`); editor de imágenes OK. Flujo para un video nuevo: `docs/FLUJO_VIDEO_NUEVO.md`. **Ojo:** las capturas con `&area=` guardan el área en `edicion/_datos/entorno.json` (preferencias de Juan).

### REELS DE MUESTRA DEL MÓDULO 1 DE ARMONÍA + FLUJO NUEVO PARA CURSOS (2026-11-08, 4.ª parte)
- **Decisión de Juan:** del curso Armonía Aplicada 100 **no se sacan videos de YouTube**; se arman **todos los reels posibles, solo como muestra del curso**, para vender la membresía. Hace falta un **flujo nuevo** (repetible módulo por módulo): `docs/FLUJO_REELS_DE_CURSO.md` (9 pasos) y comando **`/reels-curso`** (`.claude/commands/reels-curso.md`).
- **Fuente:** `ARMONIA APLICADA 100 (2).mp4` (1080p, 47 min) + el **módulo 1 ya montado** (`CRUDOS/ARMONIA 01/proyecto.json`, 29 min, las mejores tomas). **14 reels** de 40 a 97 s (plan `video/planes/armonia-m1-editor.json`; las ideas calzan con las 16 del plan de campaña §7.1): La mano aprende patrones · Una sola nota cambia el color · El atajo MI y SI · Mayor y menor en un casillero · Contá la tercera · Dos dibujitos · El acorde disminuido · Tu canción con tríadas · La práctica de las 3 M · Un patrón que se repite (octavas) · La barrera del Si · Dibujalo a mano · Cambiá el tono de tu canción · Pensá en grados.
- **`generar_proyecto.py` ahora:** `modulo` + `ventanas_modulo` (tiempos del módulo montado, ajustados solos a borde de frase; respeta los cortes del montaje, **incluye lo que se toca sin hablar**: un primer intento recortaba a donde hay palabras y se comía las partes de guitarra), `fusiones` de palabras partidas por Whisper, **lista «Para revisar»** de frases con palabras dudosas en `propuesta-*.md`, `cta`/`marquesina` fijados una vez por proyecto y **`encuadre: "auto"`** (zoom y centro de cada reel según dónde están la cara y las manos, con los datos de `analizar_video.py`; el zoom «respirando» acompaña al centro).
- **Visión:** análisis de todo el módulo (cara y manos, 3 cuadros por segundo) → `reels/trabajo/armonia-aplicada-100-2/vision.json`.
- **Descripciones de Instagram** para los 14 (para aprobar) en `reels/trabajo/armonia-aplicada-100-2/descripciones-m1.md`; piezas `reel-m1-01…14` registradas en `METRICAS/campanas/armonia.md`.
- Pendiente: pantalla dividida con recortes de manos (necesita un «recorte» de clip en el editor; anotado en `docs/PLAN_REELS_CON_VISION.md`), y confirmar en DaVinci los fotogramas clave nuevos (px del encuadre incluidos).

### REELS MÁS VISTOSOS + HERRAMIENTAS DE VISIÓN (2026-11-08, 3.ª parte)
- **Pedido de Juan:** estilo más animado y vistoso, «grande», como lo que hacía en CapCut; **sus dos colores de siempre** (el naranja y la caja oscura; el celeste solo más adelante); letra de los títulos un poco distinta; instalar las herramientas de visión; aplicar todo a los reels del vivo 2 **sin material de prueba**; la pantalla dividida con manos queda anotada, no se hace ahora.
- **Componentes nuevos** (editor de IMÁGENES, categoría Video; zona nueva `centro` en `formatos.js` para reel vertical y 16:9, el centro exacto del cuadro): **`titulo_cajas`** (hasta 3 líneas, una caja por línea —naranja, oscura, naranja—, escalonadas, Montserrat Black blanca con contorno negro; `solo` dibuja una línea en su lugar para que cada caja sea un clip con su entrada) y **`subtitulo_video`** (frase grande sin caja, una palabra en naranja). Montserrat Black reemplaza a Segoe UI en estos títulos.
- **Reels del vivo 2 rehechos** (`generar_proyecto.py`, plan `vivo-2-editor.json`): título en cajas (cada caja entra por su lado —izquierda, derecha— con rebote y con 0,2 s de diferencia), **334 subtítulos grandes animados** (un clip por frase en la pista V5, con «pop» de entrada por fotogramas clave y una palabra en naranja elegida sola) ligados a su subtítulo de la lista (ST1, ahora oculto): editar el texto en la lista cambia el grande (`EIA.medios.sincronizarSub`). CTA REGALO y marquesina como antes. **Los dos proyectos quedaron ya dibujados y guardados** (358 PNG en `CRUDOS/VIVO 2 REELS/graficos/`, 29 MB) con `?prueba=captura&abrir=…&guardar=1` (solo para proyectos recién generados y sin abrir).
- **Visión instalada** en `C:\Users\dell\tools\vision\` (Python 3.12 con `uv`; MediaPipe 1.2.2, OpenCV 5, NumPy; modelos de cara y manos descargados) y **`video/herramientas/analizar_video.py`** (cara, manos izquierda/derecha, golpes de la mano derecha, lugar libre, recortes 16:9 sugeridos, aviso de resolución). Verificado con 30 s del «Curso de Rasgueo»: cara 71 %, mano izquierda 83 %, derecha 20 %. Plan y límites en `docs/PLAN_REELS_CON_VISION.md`; **la pantalla dividida y el recorte que sigue la mano quedan anotados** (Juan avisa cuándo).
- **Política de resolución (Juan):** vivos, clases 1 a 1, cohortes → baja resolución, sin pantalla dividida; contenido específico de YouTube y reels especiales → HD/4K, Juan avisa cuáles; Claude puede sugerirlos si el analizador lo recomienda.
- Pruebas: editor de video 300 (1 falla vieja de la mudanza), editor de imágenes 577/0, Mástil 239/0. El exportador a DaVinci lee el proyecto completo (359 imágenes, 752 animaciones, XML válido). **No probado:** cómo importa DaVinci los «pop» y los rebotes (a confirmar) ni la reproducción.

### EDITOR DE VIDEO: componentes editables desde el Inspector y flechas de marcadores (2026-11-08)
- **Nuevo flujo de reels/largos (pedido de Juan):** Claude transcribe, propone en tabla y arma **el proyecto del Editor IA** (no el paquete de DaVinci); Juan ajusta ahí (texto, posición, animación), exporta PNG y sigue en DaVinci. Los reels van **verticales** (1080×1920), todos en un solo proyecto separados por marcadores con el título de cada reel; el vivo completo y una versión de YouTube (5–10 min) van en otro proyecto 16:9 con marcadores `COMUNIDAD VIVO 2` y `_YOUTUBE <título>`. Falta actualizar `video/CLAUDE.md` y `.claude/commands/video.md` (siguen diciendo «paquete para DaVinci») después de validar con el vivo 2.
- **Componentes editables:** el clip `img` guarda `comp` (plantilla + textos). Inspector > pestaña **Componente** con los textos; al escribir se vuelve a dibujar el PNG; posición y animación por las pestañas Video y Animación. Copiar/pegar/cortar conservan los textos. Un clip con `comp` sin PNG (armado por Claude) se dibuja al abrir el proyecto. Archivos: `edicion/js/medios.js` (`dibujarComp`, `aplicarComp`, `dibujarPendientes`), `edicion/js/inspector.js` (`panelComp`, `CAMPOS_COMP`), `edicion/exportar_proyecto.py` (ignora imágenes sin ruta).
- **Marcadores:** flechas «anterior / siguiente» en la fila del botón de marcador de la línea de tiempo y en el panel Marcadores; comandos `marcaAnt`/`marcaSig` (Mayús+↑ / Mayús+↓, **a confirmar contra el DaVinci de Juan**); `M.marcaVecina` en `modelo.js`; íconos nuevos en `util.js`. Los marcadores ya tenían nombre editable.
- Pruebas: editor de video `?prueba=todo` → 283 comprobaciones, 1 falla conocida **anterior** a estos cambios (el `.fcpxml` real del v2 apunta a `05_EDITOR_IA`, de antes de la mudanza); las 21 nuevas pasan. Editor de imágenes 535/0 y Mástil 239/0. **No probado:** reproducción real, audio y arrastre con mouse (el Chrome sin ventana no los hace); lo mira Juan.
- **Generador de proyectos** `video/herramientas/generar_proyecto.py` + plan `video/planes/vivo-2-editor.json`: arma `CRUDOS/VIVO 2 REELS/proyecto.json` (6 reels verticales, 1080×1920, subtítulos de 3 palabras corregidos, título/CTA/marquesina como componentes editables, zoom suave «respirando», un marcador por reel con su título) y `CRUDOS/VIVO 2 LARGOS/proyecto.json` (16:9: `COMUNIDAD VIVO 2` de ~24 min + `_YOUTUBE: …` de ~10:40 con 6 capítulos y sus marcadores). Verificado: ids únicos, video/audio enlazados, 0 solapes, exportan a `.fcpxml` + `.srt`, XML válido. Se probó el dibujo de los componentes abriendo el proyecto en el editor sin ventana (`?prueba=captura&abrir=…`, PNG en `edicion/_datos/captura/`) y con **maquetas** (fotograma real + componentes): el CTA y el título se movieron al negro de arriba para no tapar el pizarrón. **Los títulos que van en pantalla son versiones cortas** de los aprobados (la caja del título no hace salto de línea); el título aprobado completo está en el marcador.
- **Marcadores B/N:** el generador los crea con duración (`blanco_y_negro` en el plan); `exportar_proyecto.py` los escribe como marcador de rango (`duration`). Juan aplica el blanco y negro en DaVinci. Tres frases propuestas, él decide.
- **Zoom suave de cámara** (`M.zoomSuave` / `M.quitarZoom`, Inspector > Video): acercar, alejar o «Respirar» (alterna y empalma varios clips). Son fotogramas clave de zoom del clip; el exportador ya los escribe en el `.fcpxml` (**a confirmar en el DaVinci de Juan**).
- **Componente nuevo `accion_video`** (editor de IMÁGENES, categoría Video), **rehecho a pedido de Juan (2026-11-08, 2.ª vuelta): sin frases, solo ÍCONO CHICO con una MANO que toca** (poco invasivo), en 3 fotogramas: «invita» (la mano llega), «toque» (toca y salen dos ondas) y «listo» (el botón queda activado en naranja; la campanita «suena»). 7 íconos propios dibujados en canvas (like con doble toque, like, seguir, guardar, compartir, suscribirse con campanita, próximo video), en el naranja de la marca. `forma: 'pastilla'` conserva la versión con texto (antes/después). En el Inspector > Componente, el botón **«Armar los 3 fotogramas»** crea 3 clips seguidos (0,45 + 0,35 + 1,5 s) con un `grupo` común: cambiar ícono o tamaño en uno lo cambia en los tres (`COMPARTIDOS` en `medios.js`). El generador acepta `acciones` en una pieza (`{variante, desde, tam, pos}`) y las pone ya armadas: el plan del vivo 2 lleva dos «Suscribirse» en el YouTube (fin del capítulo 2 y cerca del cierre). Pruebas: editor de imágenes 551/0, editor de video 298 (1 falla vieja).
- Pruebas finales: editor de video 295 (1 falla vieja de la mudanza), editor de imágenes 549/0, Mástil 239/0.
- Pendiente: transiciones de marca para reels; plantilla de YouTube con más piezas (lower third, cartel de capítulo); ajuste de imagen (brillo/contraste) — se resuelve en DaVinci; confirmar en DaVinci los fotogramas clave de zoom, los marcadores de rango y el atajo Mayús+↑/↓.

### MUDANZA: EDITOR_IA pasa a MARKETING/EDITOR_IA y la empresa se ordena por áreas (2026-11-08)
- La empresa se reordenó en áreas: `MOTOR/` (el centro: motor teórico + biblioteca de Obsidian + CANON + fuentes), `PRODUCTO/`, `MARKETING/` (acá: EDITOR_IA, DaVinci, flyers), `TECNOLOGIA/` (web y apps), `METRICAS/`, `SOPORTE/`, `DIRECCION/`, `ADMIN/`. Detalle: `../../DIRECCION/MUDANZA_2026-11-08.md` (desde la ubicación nueva).
- Esta carpeta se mueve entera con `TERMINAR_MUDANZA.bat` (raíz): por dentro no cambia nada y los `.bat` usan rutas relativas. Se actualizaron las rutas viejas en docs, comentarios de scripts y el respaldo del Mástil (`mastil/js/app.js`, `rutaBase`).
- Pendiente al abrir la próxima sesión: correr las pruebas del editor de video, el Mástil y el editor de imágenes desde la ubicación nueva.

### VENTA DEL LIBRO: mapa, historia, ganchos, cierres y tomas (2026-11-07)
- Juan quiere vender «Entender la Guitarra · Arreglando canciones» (25 USD / 20.000 ARS, Tiendup) con un video cinematográfico vertical para historias y reels, filmado por él con calma. Se leyó todo el PDF (107 págs., texto con `pdftotext` y páginas con `pymupdf`).
- En `guion/venta-libro/`: `MAPA_DEL_LIBRO.md`, `PLAN_VIDEO_LIBRO.md` (historia en 5 momentos, 10 ganchos, 6 cierres, ~70 tomas con código para nombrar archivos `LIB_<código>_<toma>.mp4`, piezas derivadas y etapas de prueba hasta fin de año), `guion_venta_libro.json` (para Importar copia en GUION) y `paginas/` (28 páginas vistosas en PNG, fuera de git).
- Pendiente de Juan: elegir canción del antes/después, palabra clave del CTA, nombre de la carpeta en CRUDOS, ganchos y cierres a probar.

### EDITOR DE VIDEO: modo GRÁFICOS, export por paso, Supr/Ctrl+C/V por nivel y ver al estirar (2026-11-07, 2.ª parte)
- **Modo «Gráficos»** (antes «Acordes»): ficha de arriba y área de trabajo; lo guardado con el nombre viejo se pasa solo. Ids internos (`acordes`) sin cambiar.
- **Export a DaVinci POR PASO** (`tramos_pasos` en `exportar_proyecto.py`): un `.mov` ProRes 4444 con transparencia por paso, de punta a punta (`graficoNN_pasoMM.mov`), nunca mezclando pasos. Tarda más y pesa más que antes (8 s de gráfico ≈ 65 MB). El export quita de `graficos/` las piezas de exports anteriores que ya no van (solo `acorde…`/`grafico…`).
- **Candado:** el export se niega si algo apunta a la copia liviana (`edicion/_datos/cache/`). La copia vive solo en memoria del reproductor; `proyecto.json` guarda siempre el original. **La copia 240p queda en `edicion/_datos/cache/*.mp4`: Juan la borra a mano al terminar** (si se borra, se rehace sola).
- **Ctrl+E** exporta todo igual desde Videos o desde Gráficos (con el foco en el Mástil también).
- **Modo Gráficos muestra subtítulos y componentes** como al reproducir normal (el Mástil pinta lo mismo que el visor: componentes debajo de los gráficos, subtítulos encima); el ojito del canal los apaga (`V.componer`, `cvVid`/`cvSubs`).
- **Nivel de lo elegido:** franja de arriba de la caja = GRÁFICO entero; franja de pasos = ese PASO. **Supr** borra el paso (sin pregunta, Ctrl+Z lo vuelve) o el gráfico (con pregunta). **Ctrl+C / Ctrl+V** con un paso: lo pega en la línea roja, después del paso que esté ahí; en un lugar sin gráfico crea un gráfico nuevo con ese paso (sin pisar al siguiente). Con el gráfico entero, copian el clip como siempre. Mismo portapapeles en el clic derecho y los botones del panel.
- **Clic derecho sobre un paso:** Agregar paso antes / después (parte el paso en dos mitades), Copiar, Pegar aquí, Borrar.
- **Botón «Ver el cuadro al estirar un paso»** (junto al imán, apagado por defecto, se recuerda): al arrastrar el inicio o el final de un paso, el cabezal y el visor siguen el borde.
- **Archivo > «Exportar en PNG…» y «Exportar en .MOV…» (Ctrl+E):** los dos arman todo el paquete para DaVinci; cambia solo cómo salen los pasos. **PNG** = una imagen por paso (el paso ya formado) y el `.fcpxml` pone los pasos de cada gráfico en una fila propia (`<spine lane>`) con un **Cross Dissolve** entre paso y paso (empieza donde empieza el paso y dura su transición de la app); entrada y salida del gráfico como opacidad. Rápido y liviano; sirve para pasos que se funden (movimientos, zoom o luz no: para eso, .MOV). **Confirmado por Juan en DaVinci (2026-11-07):** cada gráfico entra como un bloque (clip compuesto) y con clic derecho > «Decompose in Place» quedan los PNG de cada paso con sus fundidos, perfectos.
- **Cortes sin negro ni titileo:** el proyecto de Juan tenía 60 huecos invisibles (0,03–0,07 ms) entre cortes, del redondeo al importar de DaVinci: la línea roja parada ahí mostraba negro y al reproducir cada corte se pausaba y volvía a arrancar. `R.baseEn` ahora trata un hueco de menos de medio cuadro como costura (igual que el export). Además el visor (y el Mástil) dejan el último cuadro bueno mientras el video salta entre cortes. `proyecto.json` no se tocó.
- Pruebas: editor 264 OK, export real 12 OK (por paso en .MOV y en PNG), Mástil 239 OK.

### EDITOR DE VIDEO: reproducción firme, copia liviana 240p, GRÁFICO/PASO y clic derecho (2026-11-07)
- **El reloj es el video** (`reproductor.js`): reproduciendo, el cabezal sale de `video.currentTime`; si el video tarda en arrancar o saltar, el cabezal lo espera (antes corría un reloj aparte y se corregía saltando, de ahí el audio atrasado y los tirones). Ya no se salta el video cuando ya está en el cuadro pedido (Espacio arranca en el acto).
- **El Mástil del modo Acordes ya no tiene un segundo reproductor:** dibuja el MISMO `<video>` del editor que suena (`cvVid`, `bucleExt` en `mastil/js/app.js`, solo con `?integrado=1`) y toma el tiempo cuadro a cuadro; antes era otro video que se toleraba hasta 0,6 s corrido del audio. Mientras suena, el Mástil se entera de que se reproduce (animación real, sin cuadraditos).
- **Copia liviana para previsualizar** (`/api/proxy`, `servidor.py`): 240p, un cuadro clave cada 0,4 s, en `_datos/cache`. Se hace sola la primera vez (el video de 47 min tarda unos minutos); mientras, se usa el original. La exportación usa siempre el original.
- **Cuadraditos de agrandar** solo si el gráfico se ve en el cabezal; justo en el final de un gráfico ya no se ve (empieza el siguiente).
- **Elegir un gráfico o un paso** lleva el cabezal a donde el paso ya se ve entero (terminada su transición) y redondeando hacia adelante: antes caía un cuadro antes y se veía el paso anterior. Elegir un gráfico en la línea de tiempo también lo elige en el Mástil.
- **Lenguaje único:** GRÁFICO = la caja con todos sus pasos; PASO = cada uno de adentro (línea de tiempo, aviso de borrar, panel izquierdo «Gráficos», Inspector, exportar). Los gráficos se muestran «Gráfico N» salvo que tengan nombre propio.
- **Panel izquierdo:** lista de todos los pasos del gráfico elegido («Paso 2 · Do», con sus tiempos; clic = ir al paso).
- **Clic derecho:** sobre un paso, Copiar / Pegar aquí / Borrar el paso; se sacó el menú «Abrir … aquí» de los paneles (quedan los de canal, clip y pestaña). En el Mástil integrado, elegir el nombre/subnombre/casillero/notas ya no abre el menú «Selección».
- Inspector: los números se refrescan 4 veces por segundo al reproducir; el visor de Edición no se dibuja cuando está escondido.
- Pruebas: editor de video 246 OK, Mástil 239 OK. Falta que Juan lo pruebe con el video real (el Chrome de pruebas no decodifica H.264 ni tiene audio).

### EDITOR DE VIDEO: arrastres en vivo, ojito en subtítulos y un solo estilo de botón (2026-11-06)
- **Arrastres en vivo:** mover, estirar/recortar (también ripple), bordes de pasos, transiciones y puntos de luz se ven mientras se arrastra, exactamente como quedan al soltar: `M.simular(fn)` corre la operación real sobre una copia de los clips (sin historial, sin guardar, sin avisar) y `prevista()` en `linea.js` la dibuja; lo que se mueve deja su contorno punteado donde estaba.
- **Ojito en los canales de subtítulos** (cabecera y clic derecho): apagado, el visor no los muestra y no salen en el `.srt` (editor y paquete para DaVinci), igual que los canales de video ocultos. El proyecto de Juan tiene 1404 subtítulos visibles en el visor de Edición; en el modo Acordes el video del centro es el del Mástil, que no dibuja subtítulos (consultado con Juan).
- **Un solo estilo de botón** (el de «Ripple»): principal y activo = fondo cálido oscuro, borde y texto naranja (`--act-*`); botón común igual en el editor y en el Mástil integrado (fondo, borde, esquinas de 3 px, letra normal). Se sacaron el naranja relleno de «+ GRÁFICO / + Mástil / + Acorde / + Paso», «Diagrama» y los diálogos, el borde azul de los ojitos de la piel de cebolla y los colores sueltos.
- Pasada completa: editor de video 243 OK, exportación de acorde OK, Mástil 239 OK, editor de imágenes 535 OK, sin errores de consola en las 4 áreas.

### EDITOR DE VIDEO: cabezal al inicio de lo que elijo, panel «Selección» y cuadraditos con la tecla 2 (2026-11-06)
- **Botón «cabezal al inicio de lo que elijo»** (barra de la línea de tiempo, junto al imán; también en el menú Línea de tiempo; prendido por defecto y se recuerda): un clic (sin arrastrar) sobre un clip, un acorde o un paso de un acorde lleva el cabezal y el video a su inicio. Arrastrar no mueve el cabezal; con Ctrl/Mayús (elegir varios) tampoco. Idea de «Link Timeline and Edit Selection» de Pro Tools.
- **Panel «Selección (n)» del Mástil:** mostraba `[object HTMLDivElement],…` al elegir un botón o texto: `el()` aplanaba un solo nivel de listas. Ahora aplana todos (`flat(Infinity)`).
- **Cuadraditos de agrandar:** ya no salen con Alt (molestaban); salen con la **herramienta 2** (mover: el centro mueve, un cuadradito agranda) o con «⤢ Agrandar». Se sacó el reenvío de Alt del editor.
- Pasada completa: editor de video 229 OK, exportación de acorde OK, Mástil 239 OK, editor de imágenes 535 OK, sin errores de consola.

### EDITOR DE VIDEO: un solo sistema de medidas y orden más profesional (2026-11-06)
- **Medidas únicas** (`edicion.css`, variables `--btn` 26 px, `--btn-mini` 21 px, `--barra` 26 px, `--titulo` 10,5 px): todo el texto a 13 px (el del menú de arriba), sin tamaños sueltos en `em`; todos los botones 26 px (los de pista 21 px); pestañas, cabeceras y barras 26 px; títulos de sección chicos, grises y en mayúsculas; espacios internos más ajustados. Timecodes a 15 px. El Mástil dentro del editor usa las mismas medidas (`.integrado` en `mastil.css`; el Mástil suelto no cambia). La barra de páginas de abajo pasó de 52 a 36 px con el ícono al lado del nombre. Subtítulos: tiempos en una sola línea.
- **Paneles por defecto (Edición):** izquierda 280, derecha 310, Parámetros 150 px.
- **Orden (tomado del manual de DaVinci Resolve):** menús Archivo · Edición · Recortar · Línea de tiempo · Video · Marcar · Ver · Reproducir · Área de trabajo · Ayuda. Panel Agregar acordes: los botones de crear arriba y la lista abajo. Canales nuevos con el primer número libre (antes podía repetir «Gráficos 2»; los dos que ya tiene el proyecto de Juan no se renombraron).
- Pasada completa: editor de video 222 OK, exportación de acorde 9 OK, Mástil 238 OK, editor de imágenes 535 OK, sin errores de consola.

### EDITOR DE VIDEO: los menús de arriba se pliegan al tocar su nombre otra vez (2026-11-06)
- Tocar «Archivo» (o cualquier menú) con su menú abierto ahora lo pliega. Antes el menú se cerraba solo por «toque afuera» y el mismo clic lo volvía a abrir (`comandos.js`: se anota en `pointerdown` de captura qué menú estaba abierto).
- Arreglado de paso: después de elegir una opción, pasar el mouse por la barra volvía a desplegar menús, y hacían falta dos toques para abrir otro (`hayAbierto()`).
- La prueba de piel de cebolla ya no depende de las preferencias guardadas (deja ojos, modo y opacidades en un estado conocido).
- Pasada completa: editor de video 217 OK (también partiendo de preferencias guardadas «raras»), Mástil 238 OK, editor de imágenes 535 OK, sin errores de consola en Edición y Acordes.

### EDITOR DE VIDEO: pausa/Stop no paraban el video y el gráfico se veía fuera de su tiempo (2026-11-06)
- **Pausa y Stop:** en el modo Acordes el video que se ve es el del Mástil; el editor solo le avisaba cuando cambiaba el tiempo, y al pausar el tiempo no cambia, así que seguía corriendo. Ahora play/pausa/stop le avisan en el acto (`EIA.on('play')` en `acordes.js`). Stop detiene aunque el editor ya figure en pausa. La barra espaciadora ya no «aprieta» además el botón que quedó enfocado (keyup con `preventDefault`), que hacía play + pausa = no se paraba.
- **Gráfico fuera de su tiempo:** dentro del editor el Mástil mostraba el gráfico elegido siempre que estaba en pausa. Ahora se ve y se edita solo con el cabezal dentro de su tiempo (`enTiempo` en `mastil/js/app.js`), como en el video final. Elegir un paso con el cabezal afuera lleva el cabezal a ese paso.
- Pasada completa: editor de video 210 OK, exportación real de acorde (`?prueba=acordes`) 9 OK, Mástil 238 OK, editor de imágenes 535 OK, sin errores de consola en las áreas Edición / Acordes / Subtítulos / Revisión ni en `EDITOR_IA.html`.

### EDITOR DE VIDEO / MÁSTIL: el nombre de la plantilla aparece en el panel derecho (2026-11-06)
- Las plantillas «Acorde abierto» (Do) y «Acorde con cejilla» (Fa) guardaban el nombre como texto `t1`/«abajo»; el campo **Nombre** del panel «Nombre y notas» busca `nom`/«nombre». Ahora las plantillas usan `nom`/`nombre` (tam 58), y los acordes ya hechos con la versión vieja pasan su nombre al campo al elegirlos. Las otras 6 plantillas no traen nombre ni notas por cuerda (no los tienen definidos).

### EDITOR DE VIDEO: selector de entrada/salida en la regla, imán más fuerte y miniaturas (2026-11-06)
- **Regla:** la entrada y la salida (teclas I / O) se ven como una barra azul arriba de la regla con su **duración** (m:ss:ff) y dos **asas** que se arrastran; se **imantan** a los bordes de los clips, marcadores y cabezal. Sirve para saber cuánto dura un reel.
- **Imán:** el alcance subió de 9 a 14 px (≈ 4 mm antes y después del borde) y ahora también atrapa el **cabezal** al arrastrarlo por la regla (antes solo imantaba clips al moverlos/recortarlos). Con N apagado no imanta nada.
- **Miniaturas de plantillas** (panel Agregar acordes): se dibujan siempre en blanco sobre la tarjeta oscura, sin heredar las preferencias del Mástil (tinta negra, fondo blanco, sombra, escala) que las dejaban invisibles; un fallo ya no queda recordado.

### EDITOR DE VIDEO: Play y Stop en la línea de tiempo (2026-11-06)
- Dos botones al comienzo de la barra de la línea de tiempo (junto al timecode): **Play** (▶, queda resaltado mientras reproduce) y **Stop** (■, detiene y deja el cabezal donde está). Comandos `reproducir` / `detener` (sin atajo; la barra espaciadora sigue alternando).

### EDITOR DE VIDEO: el video no se pausaba con la barra (2026-11-06)
- Causa: con el foco en el Mástil (centro, modo Acordes) la barra espaciadora arrancaba el reproductor propio del Mástil, aparte del editor. Ahora dentro del editor manda `{eia:'reproducir'}` y el editor hace play/pausa (un solo reloj).
- Lo renderizado/exportado no lleva la piel de cebolla (vive solo en `pintar()` del Mástil en pantalla); prueba nueva lo verifica.

### EDITOR DE VIDEO: piel de cebolla (2026-11-06)
- Panel «Piel de cebolla» (`edicion/js/cebolla.js`), zona `cebolla` abajo a la derecha (angosta, ~200 px, divisor propio), a la manera del docker de Krita: **3 columnas** (−1 paso anterior · 0 elegido · +1 siguiente), cada una con ojo y opacidad vertical; anterior (rojo) y siguiente (verde) con color. **No dibuja acordes**: manda la configuración al Mástil (`{eia:'cebolla'}`, `pielCebolla()` en `mastil/js/app.js`), que superpone el acorde de antes y el de después (el paso vecino del mismo gráfico o, en el primero/último paso, el gráfico vecino) en el visor grande del centro. La opacidad del elegido (columna 0) se mezcla aparte porque el motor de dibujo fija la suya. Viene en el área Acordes; en otras, por Área de trabajo > Paneles.
- Selector **Pasos | Gráficos** arriba de las columnas (`cfg.modo`, por defecto Pasos): antes/después = pasos del mismo gráfico, o el gráfico vecino en el tiempo.
- Al elegir un gráfico, el paso elegido ya no salta al paso que cae bajo el cabezal (`S.fijoPaso`).


### EDITOR DE VIDEO: guardar con Ctrl+G (2026-11-06)
- **Ctrl+G** guarda al instante y sobrescribe `proyecto.json` (el guardado automático sigue). Ctrl+S también guarda. Pruebas: 176 OK.

### EDITOR DE VIDEO: categorías de canal, Visor fijo y paneles desde Área de trabajo (2026-11-06)
- **Categorías de canal** (`pista.cat`: video · audio · sub · componentes · graficos; se deduce sola en proyectos viejos): cada canal admite solo su tipo de clip (`M.catClip`, `M.admite`). Los acordes solo en canales de Gráficos; imágenes/componentes solo en Componentes (soltar en otro canal avisa y no agrega); arrastrar un clip solo mueve entre canales de su categoría; pegar respeta la categoría. «Agregar canal de…» (video, audio, subtítulos, componentes, gráficos) en el menú Línea de tiempo y en el clic derecho del canal. `+ GRÁFICO` crea un canal de gráficos.
- **Visor fijo** (`fijo:true`): no se mueve, no se cierra, no se flota y no aparece en ningún menú.
- **Área de trabajo > Paneles**: submenú con la lista de paneles y tildes (agregar en su lugar por defecto / quitar; el menú queda abierto). `Ver` solo tiene los atajos. Cada panel conserva su hamburguesa (≡), también el Mástil aunque no muestre pestaña. Pruebas: 174 OK.

### EDITOR DE VIDEO: panel Agregar acordes más compacto (2026-11-06)
- + Mástil y + Acorde naranjas; sin los textos explicativos (canal de destino y nota de pasos; el canal elegido se ve marcado en la línea de tiempo). Pasos: **+ Paso** y tres botones con símbolo (copiar, pegar, borrar). Plantillas como miniatura del gráfico dibujado de verdad (`MastilDib`), 2 por fila; las propias con ✕ al pasar el mouse. Pruebas: 161 OK.

### EDITOR DE VIDEO: elegir canal (2026-11-06)
- Un clic en el nombre de un canal (o en uno de sus clips) lo elige: se marca en celeste y el panel Agregar acordes dice «Los acordes van a: <canal>». + Mástil, + Acorde y las plantillas se agregan a ese canal (`est.pistaSel`, `M.elegirPista`). Pruebas: 161 OK.

### EDITOR DE VIDEO: canal de gráficos a pedido (2026-11-06)
- Ya no se crea un canal «Acordes» por defecto. En el panel Agregar acordes, el título «Gráficos» se cambió por el botón **+ GRÁFICO**, que crea un canal nuevo («Gráficos 1», 2…) arriba de la línea de tiempo. Los acordes van al canal elegido (el último creado o usado, o el del clip elegido); si no hay ninguno, se crea uno la primera vez que se agrega un acorde. Pruebas: 159 OK.

### EDITOR DE VIDEO: menú del clic derecho en el nombre del canal (2026-11-06)
- Antes ofrecía abrir paneles (Visor). Ahora: Ver/Ocultar canal (o Silenciar/Solo en audio), Bloquear, Agregar acorde en el cabezal y Agregar el video elegido en Medios (canales de video salvo V1), Agregar canal de video/audio, **Duplicar canal** (`M.duplicarPista`), Cambiar el nombre, Eliminar canal (con pregunta; los canales base no). Pruebas: 155 OK.

### EDITOR DE VIDEO: modo Acordes más limpio (2026-11-06)
- Cuadraditos para agrandar el gráfico con el mouse: botón «⤢ Agrandar» en las herramientas, o mantener **Alt** (también si el foco está fuera del Mástil). Escala 0,4–1,8 como el deslizador «Tamaño».
- Se quitó la barra de arriba del Mástil integrado (nombre, formato, zonas seguras) y el texto/pestaña «Acordes»: el formato (16:9, 9:16, 1:1) y las zonas seguras están en el menú nuevo **Video** del editor (`EIA.acordes.setFormato/setZonas`).
- Borrar un acorde (Supr en la línea de tiempo o en el Mástil, o la ✕ del panel) **pregunta antes**.
- Pruebas: 152 OK.

### EDITOR DE VIDEO: pasos dentro de la línea de tiempo de abajo (2026-11-06)
- El Mástil integrado ya no tiene línea de tiempo propia, lista de pasos, transporte, Gráficos, Plantillas ni Láminas (las láminas quedan solo en Videos > Componentes). La pista «Acordes» del editor tiene dos capas: **diagrama** (franja de arriba, se mueve y recorta como cualquier clip) y **pasos** (cajas por paso con transición en diagonal y puntos de luz; tocar elige, arrastrar el borde mueve el paso, la punta de la diagonal cambia la transición).
- Panel Agregar acordes suma «Pasos»: + Paso aquí, Copiar, Pegar, Borrar (mensaje `{eia:'accion'}`); el Mástil avisa el paso elegido (`{eia:'seleccion'}`). No está reordenar pasos arrastrando (antes sí).
- Pruebas: 143 OK.

### EDITOR DE VIDEO: modo Acordes con la imagen en el centro (2026-11-06)
- El Visor ya no está a la derecha en el modo Acordes: la imagen (video del montaje + gráfico, con las herramientas para dibujar encima) está en el centro, el panel Agregar acordes a la izquierda y la edición del acorde (valores, botones, animación) a la derecha. El Mástil integrado recibe `vid:{src,st}` en el mensaje `tiempo`.
- Los números 1, 2, 3… (herramientas del Mástil) se reenvían al Mástil aunque el foco esté en la línea de tiempo (`{eia:'tecla'}`).

### EDITOR DE VIDEO: modo Acordes como pantalla propia y azul de la marca (2026-11-06)
- Cuarta ficha **ACORDES** en la barra de abajo (mismo editor, otro modo: el área «Acordes» acomoda Agregar acordes · Mástil · Visor · línea de tiempo). Agregar o elegir un acorde pasa solo a ese modo.
- Panel nuevo **Agregar acordes** (forma de agregar del Mástil de siempre: gráficos, + Mástil/+ Acorde/Duplicar, plantillas y plantillas propias). El Mástil integrado ya no repite esa lista.
- Estética de todo el editor pasada al azul noche del Mástil (`#0B0F19`…, acento `#3DB5FF`, naranja de marca). Pruebas: editor de video 137, Mástil y editor de imágenes OK.

### EDITOR DE VIDEO: divisores, barra de pantallas abajo y panel Guion fuera (2026-11-06)
- Divisores de paneles arreglados (la medida se pisaba en cada `aplicar()`; el de arriba usaba mal la base). Pruebas de arrastre nuevas: 133 OK.
- `EDITOR_IA.html`: fichas GUION · VIDEOS · IMAGENES en una barra inferior como las páginas de DaVinci.
- Se quitó el panel «Guion» del editor de video (no aportaba).

### VIDEO: curso Armonía Aplicada 100 % (módulo 1) y flujo de gráficos livianos (2026-11-05)
- `ARMONIA APLICADA 100 (2).mp4` (47:18) dividido en **9 clases** (plan `video/planes/armonia-aplicada-100-2.json`, paquete `EXPORT/DAVINCI/armonia-aplicada-100-modulo-1/`: `.fcpxml`, 9 `.srt`, `LEEME.txt` con los marcadores). Títulos y ejercicios aprobados por Juan; lámina `curso-armonia-aplicada` (`video/componentes/`).
- **Problema:** el primer intento renderizó 5,8 GB de gráficos (pastillas ProRes de toda la clase) en ~1 h. Se canceló y se borró. **Flujo nuevo liviano** (`video/CLAUDE.md` § Gráficos livianos): pastilla = un PNG (`"estatico"`), títulos/ejercicios = marcadores del `.fcpxml` para la plantilla de DaVinci de Juan (`"plantilla": true`); paquete de ~250 KB. Cambios en `graficos.py` y `exportar_fcpxml.py` (marcas, imagen fija). Pendiente: Juan confirma que DaVinci importa el PNG fijo y arma su plantilla.
- Error corregido: `set` aplicaba el texto del ejercicio a la pastilla y el título de la clase al cuadro de ejercicio; ahora un `set` por tipo.

### EDITOR: fondos generados en Medios y botón «Agregar carpeta» (2026-11-05)
- Los 7 fondos de Gemini quedaron en la pestaña **Medios** (tema «Fondos»; `editor/fotos/fondo-*.jpg` + `catalogo.json`; `fotos-base.js` pasó a ~14,6 MB con 54 fotos). Nuevo `fondos/ingresar.py --a-medios`. Pestaña Medios: botón **«＋ Agregar carpeta…»** (hasta 80 imágenes, se achican a 1920 px; de la carpeta solo se guardan con el proyecto las que se usan). `construir.py`: campo `tema` por foto. Editor: `editor.html?prueba=todo` → 525 comprobaciones, 0 fallas.

### FONDOS: sistema de prompts para Gemini + ingreso y recorte (2026-11-05)
- Nueva carpeta `fondos/`: `recetas.json` (estética de marca, temas cursos/venta/intro con variantes, formatos, espacio libre para el título), `prompt.py` (arma el prompt y lo copia) e `ingresar.py` (recorta a 16:9, 9:16, 1:1 y 4:5, avisa si recorta o amplía mucho, registra en `registro.json`). Probado con una imagen sintética. Primera prueba real: un fondo de cursos con Gemini (a mano). Cloudflare Workers AI (FLUX schnell) queda como segundo camino, a pedido de Juan, con token solo en su `.env`.

### PLAN: videos de venta, intros y presentaciones con Remotion (2026-11-05)
- Nuevo `docs/PLAN_VIDEOS_VENTA_E_INTROS.md`: **propuesta sin construir** (escenas en `.json`, láminas/mástil/componentes reutilizados, hojas del libro animadas, clip de Juan tocando, voz en off con guion y ajuste por Whisper, automatizaciones de DaVinci por `.fcpxml`, ficha nueva «ESCENAS»). Fases 0 a 6; la Fase 0 es una prueba de humo de Remotion (nunca se renderizó). Espera las decisiones de Juan (§12).

### MÁSTIL: capa de luz (estrellas) y láminas del editor · panel más cómodo (2026-11-05)
- **Capa de luz** (`g.luz`, en `dibujo.js › pintarLuz`): luz blanca suave (sin forma de estrella) que se enciende en un botón en su momento y se difumina; **cometa** entre puntos opcional (apagado, general o por punto). Barra **Sombra** (0–100) en lugar de la casilla: sombra difusa de la silueta de todo el diagrama (no solo de las líneas). La luz es **opcional** y vive en su propia capa: selector Diagrama | Luz arriba, línea de tiempo «Luz» gemela con una pastilla por punto; en Diagrama no aparece nada de luz. Herramienta ✦ (tecla I), fila «✦ Luz» en la línea de tiempo (arrastrar = mover en el tiempo), sección «Luz» en el inspector. Sale en la capa .mov y en los cuadros.
- **Láminas del editor** en el mástil (`mastil/js/lamina.js` lee la Biblioteca): un trabajo con **varias láminas** (carrusel), cada una con sus gráficos; panel «Láminas» con pestañas Láminas / Biblioteca como en Imágenes; **Exportar todas (ZIP)** = un PNG por lámina. Falta (pendiente): contador «02 / 05» y flecha DESLIZA de cada lámina (se dibujan como si fuera la única).
- Barra del mástil: atajos por número (1–9, 0, Mayús+1–3, el botón lo muestra), cursor de lápiz al agregar, color en desplegable y barra «Grosor líneas» (1–2,2) y barra «Opacidad» (100 = sólido por defecto; antes el tablero iba al 80–90 %).
- Sector «Botones» del panel derecho rehecho como **pestañas solapadas** (I · 1 · Do · C · T) con teclado de símbolos (I–VII, 1…13, Do…Si, C…B), ♯/♭ para todos, ✕ y «auto»; la etiqueta la pone Juan a mano. La T trae 4 formas de tónica. Se sacaron Forma, Contenido, Tamaño y la casilla de la T.
- Acordes del mástil: **nombre + subnombre** arriba, **notas por cuerda** debajo y **casillero** (número libre a la izquierda de la primera fila; traído de Hoja de arreglos, como textos del paso); cursor de la goma rehecho (gomita con un + en la punta).
- Se sacó la herramienta Texto; el casillero se habilita con una casilla del panel y se escribe sobre el dibujo (cuadradito punteado a la izquierda de la primera fila en acordes verticales, solo con «Seleccionar»; el número queda apartado del primer botón).
- Botones «+ Mástil» (horizontal, 12 trastes) y «+ Acorde» (vertical): cada uno abre su gráfico y su línea de tiempo, y nacen siempre así. Se sacó el selector «Lugar» con flechas. (Se había perdido el botón del mástil horizontal al cambiarlo por «+ Gráfico».)
- Comodidad: secciones del panel izquierdo y derecho del mástil plegables (recuerdan su estado; «Plantillas» empieza cerrada); en el editor, el ícono de guardar en la Biblioteca ahora dice «A la Biblioteca».
- Pruebas: `mastil.html?prueba=todo` → 236 comprobaciones, 0 fallas; `editor.html?prueba=todo` sigue en 520/0. Sin probar: video real, arrastre con mouse real, .mov en DaVinci.

### ANIMADOR DE MÁSTIL: ficha nueva «Mástil» (2026-11-03)
- Carpeta `mastil/` (ficha en `EDITOR_IA.html`): diapasón (3–24 trastes, horizontal arriba/abajo, anclas y mover a mano) y acorde (vertical/horizontal/libre) sobre un video de referencia, con pasos, entradas (fundido, zoom, de a uno) y movimiento **«aparece/desaparece» o «viaja»** (en línea recta, opcional). Herramientas tipo Diagramas de mástil (nota, círculo, cuadrado, cruz, T naranja, cejilla, línea, banda, flecha libre, texto, goma), **estela de luz blanca ajustable**, zonas seguras, Ctrl+Z/Y, copiar/pegar, **preferencias que persisten**, 8 plantillas por defecto + plantillas propias, línea de tiempo.
- Salida: `.mastil.json` + `mastil/render_capa.py` (arrastrar sobre `RENDER_CAPA.bat`) → `.mov` ProRes 4444 con alfa en `EXPORT/DAVINCI/capas-mastil/` (probado: 8 s vertical en ~47 s). Dibujo puro en `mastil/js/dibujo.js` (lo reusarán Remotion y los carruseles).
- Pruebas: `mastil/mastil.html?prueba=todo` → 96 comprobaciones, 0 fallas (incluye mouse simulado); `editor.html?prueba=todo` sigue en 520/0.
- Sin probar: el video real y la reproducción con audio (el Chrome sin ventana no trae H.264), el arrastre con mouse real, DaVinci con la capa. **Siguiente tramo (Remotion con `extras`): `docs/PROMPT_REMOTION_MASTIL.md`, para una sesión nueva.** Plan: `docs/PLAN_ANIMADOR_MASTIL.md` (reemplaza la Fase 7 de `PLAN_REMOTION.md`).

### 7 reels de Rasgueo de Chacarera: paquete DaVinci (2026-11-02)
- Plan `video/planes/curso-rasgueo-reels.json` (paquete aparte, secuencia 1080x1080) -> `EXPORT/DAVINCI/curso-rasgueo-de-chacarera-reels/` (fcpxml + 21 clips de gráficos sueltos (título, marquesina y CTA por reel, de la lámina `reel-1-1-palabra`), CTA CHACARERA + "Te envío un curso gratis", subtitulos-reels.srt). Descripciones con hashtags en `reels/trabajo/curso-rasgueo-de-chacarera-gratis/descripciones.md`. Sin renders de video.
- Reglas nuevas: el título de una lámina guardada nunca es el que va; hashtags por defecto (#chacarera #guitarra #clasesdeguitarra); reels = paquete DaVinci. Herramientas: `graficos.py` acepta `paquete`, `secuencia` y `anim_tipo` (tiempos por componente).
- Sin probar: importar en DaVinci (el crudo 16:9 en timeline 1:1) y los subtítulos .srt.

### Curso Rasgueo de Chacarera: paquete DaVinci rehecho (2026-11-02)
- Clase 4 sin la explicación de la estructura (6:58 a 6:18); lista del video 1 con "Rasgueo" resaltado; `cortar.py` ya no falla al imprimir la flecha en Windows.
- Todo queda en orden cronológico: Juan mueve el repaso de acordes al final del video 1 y suma gráficos de acordes en DaVinci.

### Una línea de tiempo por video crudo (2026-11-02)
- Documentación al día (CLAUDE.md raíz, `/video`, `video/CLAUDE.md`, guía de Juan, memoria). Juan prueba el flujo desde cero en otra sesión. Pendiente: reels en bloque (formato 1:1/vertical por reel en la misma línea de tiempo).
- `graficos.py --davinci` ahora deja `EXPORT/DAVINCI/<video>/<video>.fcpxml` con todas las clases separadas por 5 s vacíos (marcador CLASE: en cada una), gráficos en `graficos/` con caché. Silencios finos + `repeticiones.py` (saca solo reinicios claros). Pendiente: Juan prueba importar.

# Bitácora de 05_GRABACIONES

Registro por sesión: **qué se hizo, qué se decidió, en qué estado quedó todo y qué falta**. Se agrega una entrada al final de cada sesión (la más nueva arriba).
Para retomar: leer `LEEME.md` (Juan) o `CLAUDE.md` (Claude) y la última entrada de este archivo.

---

## 2026-11-02 (tarde) · Carpetas simplificadas: CRUDOS y EXPORT

### Qué se hizo
- Pedido de Juan: menos subcarpetas, un proyecto a la vez. `videos/` y `contenido/` desaparecen.
- **`CRUDOS/`**: solo grabaciones de OBS (`vivo 1.mp4`, `EGC 06.mp4`, `BIENVENIDOS A LA ESCUELA DIGITAL.mp4`). **`EXPORT/REELS/`**: los 8 reels y los 2 TXT. **`EXPORT/LARGOS/`**: cursos, YouTube y vivos terminados (vacía).
- Rutas actualizadas en `reels/scripts/` (`render_reel.py`, `textos.py`, `transcribir.py`), `.gitignore` y las guías vigentes. `GUIA_CURSOS.md` simplificada: sin carpeta de contenido ni tabla de IDs obligatoria (Juan ordena sus guiones y carga los IDs en la web).
- Las entradas de abajo conservan los nombres viejos: `videos/crudos` → `CRUDOS`, `videos/reels` → `EXPORT/REELS`.

### Flujo de video (camino B: scripts primero, Claude solo para criterio)
- Juan ya grabó el curso: `CRUDOS/CURSO Rasgueo de Chacarera Gratis.mp4` (31 min, 720p). **Se regrabó varias veces**: hay reinicios (pausas de 11 a 66 s), tomas repetidas y tramos tocando con ritmo de fondo. **Regla de Juan: la última toma de cada grupo es la buena y la más completa.**
- Nuevo: comando **`/video`** (`.claude/commands/video.md`), `reels/scripts/preparar.py` (ficha de texto: pausas, tomas repetidas, sonido sin habla y propuesta de tomas a descartar), `video/herramientas/procesar_curso.py` (+ `PROCESAR_CURSO.bat`) y `cortar.py` (plan JSON a clases, con cortes ajustados a la pausa más cercana), `video/CRITERIOS.md`, `video/CLAUDE.md`, el panel **Videos** (`video/video.html`, ficha nueva) y la guía `docs/COMO_HACER_UN_CURSO.md`.
- Probado con el curso real: transcripción (31 min), ficha (55 bloques, 28 pausas largas, 22 tramos con sonido sin habla), `cortar.py --ver`, y exportación de 2 tramos (35 s) con el volumen de -32 a -14,6 LUFS. **No se generó ninguna clase completa ni se probó `/video` en una sesión nueva.**
- Límites: la detección automática de repeticiones es débil (encontró 1 grupo; hay más), así que la completa Claude leyendo la ficha. Con ritmo de fondo el silencio no se detecta. El panel solo recibe el nombre del video arrastrado.
- Pendiente: catálogo de gráficos con nombre (mirar reels reales: `09`, `10`) y spec del marcador y del editor de animaciones del mástil (plan en `C:/Users/dell/.claude/plans/modular-growing-castle.md`).

### Flujo final validado por Juan (DaVinci)
- Juan importó el **`.fcpxml`** en su DaVinci y funcionó ("hermoso", "este es el flujo que me gusta"): cortes sueltos sobre el crudo, gráficos ya puestos, marcadores. **Entregable estándar de un curso = paquete DaVinci; solo se renderizan los gráficos.** El `.edl` entró pero en rojo (sin ruta del crudo) y la primera versión falló en silencio por tildes en los marcadores.
- Pendiente: CTA con palabras (REGALO · CHACARERA · MAGIA · ZAMBA) como componente; subtítulos como plantilla; borrar o conservar los MP4 ya renderizados de `EXPORT/LARGOS` (~2 GB, decide Juan).

### Paquete para DaVinci y curso en 5 videos
- Juan prefiere **terminar en DaVinci**: nuevo `graficos.py --davinci` deja por clase una carpeta con `.edl` (cortes como clips sueltos), un `.mov` con transparencia por gráfico (ProRes 4444) y `LEEME.txt` con los momentos. Los gráficos ahora van en el **plan** (`graficos` por clase). Probado el armado de la clase 1 (EDL + 2 clips 1280×720, `yuva444p12le`); **la importación en DaVinci no está probada**.
- La invitación final pasó a ser un **5.º video** (0:53); la clase 4 quedó en 7:14. Plan: `video/planes/curso-rasgueo-de-chacarera-gratis.json` (5 clases con ventanas, quitar y gráficos).

### Primera tanda del curso: lo que encontró Juan y cómo se corrigió
- Revisó la clase 1 y marcó (minutos de la clase exportada): 0:18 palabra mal dicha ("primerresddro") que quedó; 1:33 ruido del micrófono; 2:51, 2:57 y 3:21 voz cortada antes de terminar la frase; 2:57 repetición ("Así que voy a contar. Voy a contar tres…": va la segunda); acordes que se cortan rápido. Pidió poder ajustar con prompts y terminar algunas en DaVinci.
- **Causas (mías):** `cortar.py` "imantaba" cada corte a pausas de 0,4 s que están dentro de la frase (cortaba antes de la última palabra); margen de cola 0,45 s y umbral −38 dB comían la cola de los acordes; la ficha marcó 🎸 al ruido del micrófono; un resto de 0,6 s de la palabra mal dicha quedó antes del arranque falso; la repetición dentro de un bloque no se detecta.
- **Arreglos:** cortador nuevo (planes por `ventana` + `quitar`, cola 1,4 s / entrada 0,4 s, umbral −50 dB, sin imantarse; `--solo N`), `donde.py` (minuto de la clase → minuto original + palabras), `exportar_edl.py` (una EDL por clase para DaVinci; importación **sin probar**), correcciones puntuales del plan y reexportación de las 4 clases. Duraciones nuevas: 5:00 · 4:38 · 5:15 · 8:06 (la 4 pasa del tope; pendiente decisión de Juan).
- Pendiente de Juan: confirmar las decisiones de la tabla (cierres numerados, despedida, recorte de la clase 4) y mirar las clases nuevas.

### Motor de animación en Imágenes y biblioteca de componentes (pedido de Juan)
- **Qué pidió:** animar los componentes del editor (de qué lado entran, tamaño), la barra negra de subtítulos libre por defecto en 1:1, y un flujo simple: **armar un componente una vez, guardarlo y reutilizarlo**, en vez de copiar IDs.
- **Hecho (520 comprobaciones, 0 fallas):** panel **Animación** en todos los componentes (entra, sale, empieza, dura, se va, tamaño %); reproductor ▶ ■ y barra de tiempo; duración total en Proyecto; exportar cuadros transparentes (ZIP); formatos **Reel 1:1 con barras**, **Reel vertical 9:16** y **Video 16:9** con zonas (subtítulos reservados y guía que aparece sola); componentes **Título de video** (etiqueta naranja + caja oscura) y **Marquesina** (franja que se desliza sobre el texto fijo, como en `09`); plantillas "Capa para reel 1:1 / vertical / video 16:9".
- **Biblioteca:** sector **Componentes** (botón **Guardar componente** dentro de cada componente; el ID es el nombre) junto a **Láminas** (se mantiene, sirve de plantilla completa: "REELS de ACORDES"). Se sacó lo de ID y "+datos" de las láminas.
- **Videos:** se quitó el checklist de pasos. Ahora tiene video, tipo (Curso, YouTube, Reel 1:1, Reel vertical), descripción con tus palabras y la Biblioteca para **tildar** componentes y láminas; el pedido se arma solo ("Usá los componentes: titulo, marquesina") con los datos incluidos.
- **Claude:** `/video` guarda los datos en `video/componentes/<id>.json`, decide los textos del video (en la tabla de aprobación) y corre `componer.py <video> <id> --set … --desde S` por componente. Probado de punta a punta con un tramo real de `09`: título con texto nuevo + marquesina. Medidas reales: `video/MEDIDAS_REELS.md`.
- **Pendiente:** Texto superior / CTA con las palabras (REGALO, CHACARERA, MAGIA, ZAMBA), subtítulos como plantilla, y que `render_reel.py` use estos componentes. Probar con Juan en pantalla real (arrastrar, reproducir, guardar).

### Pantalla raíz y armador de guiones
- **`EDITOR_IA.html`** (raíz): barra con fichas, una herramienta por ficha (hoy **GUION** e **IMÁGENES** = `editor/editor.html`). Cada una se carga al abrirla y queda viva. Para sumar fichas (Videos, Gráficos…): una línea en `HERRAMIENTAS`. Pensada para un acceso directo en el escritorio.
- **`guion/guion.html`**: guiones rápidos con plantillas. Tres columnas como el editor de imágenes: secciones + checklist | sección abierta (título, duración, texto) | **guion completo** siempre a la vista. Plantillas **reel, YouTube, curso y en blanco**, y las propias con "Guardar este guion como plantilla". Se agregan, quitan (con Deshacer) y reordenan secciones; copiar el guion; exportar/importar copia `.json`. Cargado con **La Flor Azul · Clase 1** (borrador de ejemplo; tonalidad y acordes los define Juan).
- Primera versión (7 bloques fijos, retención, tablero de producción, flujo) **descartada por Juan: "muchas cosas, voy a estar más tiempo en la app que grabando"**. Concepto: **ahorrarle tiempo**. El flujo OBS → CRUDOS → edición → EXPORT/LARGOS → Bunny → web y la lista de lo que falta quedaron en `docs/FLUJO_CURSOS.md`.
- **Segunda ronda (pedido de Juan):** botón visible **Guardar plantilla**; la columna "Guion completo" pasó a ser una **hoja de lectura blanca en Calibri grande** (la misma que sale en el **PDF**, vía imprimir → Guardar como PDF; verificado: A4, Calibri embebido); botones **Secciones** y **Texto** que pliegan los paneles para ver solo el guion.
- Pendiente: que Juan pruebe escribiendo y exportando un PDF real (el teclado real y el diálogo de impresión no se pueden probar sin ventana).

### Decisiones de Juan
- "BIENVENIDOS A LA ESCUELA DIGITAL" ya está hecho y subido: no hay nada que hacer.
- **Estilo B del editor: revisado, queda como está.**
- Videos **e imágenes** no van a git.
- Se suman al trabajo: `APPS/GENERADOR_CONTENIDO` y `APPS/DIAGRAMAS_MASTIL` (trabajo grande; alcance por definir).
- Va a grabar **cursos cortos gratis**: un proyecto a la vez, sin armar estructura por adelantado. Nombres y cantidad de clases: por definir.

---
## 2026-11-02 · Reordenamiento: la carpeta pasa a ser EDITOR_IA (repo de respaldo)

> **Las entradas de abajo usan los nombres viejos.** Equivalencias: `05_GRABACIONES` → `EDITOR_IA` (raíz) · `EDITOR_IA/` (editor) → `editor/` · `FLUJO_REELS/` → `reels/` · `video-templates/` → `remotion/` · `LARGOS/` y `OBS/` → `videos/crudos/` · `REELS/` → `videos/reels/` · `EDITOR_IA/marketing/` → `marca/miniaturas-viejas/` · `PLAN_*.md` → `docs/`.

### Qué se hizo
- Estructura mínima: `docs/ editor/ reels/ remotion/ marca/ contenido/ videos/` (ver `CLAUDE.md`). Juan no tenía proyectos abiertos en DaVinci, así que se movió también lo que DaVinci enlazaba.
- Videos movidos sin tocarlos (11 mp4 con los mismos tamaños de antes). `videos/` queda fuera de git.
- Rutas de `reels/scripts/*.py` y de `editor/herramientas/importar-fotos.py` actualizadas; documentos revisados con las rutas nuevas.
- Repo `https://github.com/nievajuan6-svg/EDITOR_IA` (privado): respaldo **sin fotos, videos ni audio** (ver `.gitignore`). Se quitó el `.git` anidado de `remotion/` (un solo commit de plantilla; copia en el scratchpad de la sesión).
- Nueva `docs/GUIA_CURSOS.md`: cursos en **Bunny Stream**, carga masiva de IDs en orden (investigado en `04_CODIGO/jnguitarra`).

### Decisiones de Juan
- La carpeta raíz se llama **EDITOR_IA** y es el nombre de todo el proyecto.
- Repo liviano: solo aplicaciones y configuraciones; los videos y fotos quedan en redes e internet.
- Los cursos van en Bunny.

### Pendiente
- [ ] Renombrar la carpeta `05_GRABACIONES` → `EDITOR_IA` (cerrar Claude Code, renombrar y abrirlo en la carpeta nueva), actualizar el `CLAUDE.md` del escritorio y copiar la memoria de Claude a la ruta nueva.
- [ ] `GUIA_YOUTUBE` y `GUIA_VIVOS` (no se crearon: solo si Juan las pide).
- [ ] Rehacer los proyectos de DaVinci apuntando a `videos/`.
- [ ] Lo anterior de la lista de pendientes de abajo sigue vigente (Estilo B, descripciones, Fase 0 de Remotion).

---
## 2026-11-01 · Reels del vivo 1, subtítulos, descripciones y Remotion

### Qué se hizo
1. **Sistema de reels (`FLUJO_REELS`)**: guía paso a paso, campañas, scripts y plantillas. Transcripción local con `faster-whisper` (gratis), render con ffmpeg, estilo en `scripts/estilo.json`.
2. **6 reels del vivo 1** (`vivo 1.mp4`, 24:49) generados en `REELS/` (1080×1080, subtítulos grandes de 2–3 palabras, título animado, CTA, marquesina `JNGuitarra.com`):

| # | Reel | Tramo del vivo | Dura | CTA |
|---|---|---|---|---|
| 1 | Los 3 acordes más importantes | 07:22 a 07:53 | 31 s | REGALO |
| 2 | Improvisar un Blues | 12:49 a 13:49 | 60 s | REGALO |
| 3 | Los cimientos de todo | 05:00 a 05:34 | 35 s | REGALO |
| 4 | Encuentra la séptima | 19:32 a 20:25 | 53 s | REGALO |
| 5 | ¿Te sabés realmente las posiciones fundamentales (sin signos en el nombre de archivo) | 08:17 a 08:57 | 40 s | MAGIA |
| 6 | La escala es un mapa | 16:10 a 17:17 | 67 s | REGALO |

3. **Subtítulos para reels ya editados por Juan** (`09` y `10`): se generaron con `subtitular_reel.py` sin tocar la imagen (en los últimos ~4 s no hay subtítulos porque abajo está la marquesina). Los `11` al `15` **no se pudieron subtitular: su audio estaba en silencio absoluto**.
4. **Descripciones de Instagram**: plantilla de Juan en 7 partes, **sin hashtags** (los personaliza él), con 4 ideas por reel. Propuestas para los 8 reels. Detalle en `FLUJO_REELS/DESCRIPCIONES.md`.
5. **TXT con los textos**: se actualiza solo al exportar (`REELS/TEXTOS vivo 1.txt`) y se puede sacar uno de toda la carpeta (`REELS/TEXTOS todos los reels.txt`, con `python -I scripts\textos.py --todos`).
6. **Remotion** (`video-templates/`): proyecto creado (Remotion 4.0.539, plantilla blank), 12 skills oficiales instaladas, **Chrome para renders descargado** (120 MB). Guías, hoja de ruta, integración con las apps y **plan paso a paso por sesiones A–E** (`PLAN_VIDEOS_DE_PRUEBA_REMOTION.md`). **No se renderizó ninguna prueba todavía.**
7. **Memoria de Claude** actualizada con la paleta, las preferencias de reels, el proyecto Remotion y las reglas de aprobación.
8. **Marca personal y carruseles** (al final de la sesión): se revisó una referencia de otro profesor (`REFE FLYER o CARROUSEL.jpeg`), el repositorio y las piezas de Juan; se escribió `MARCA.md`, se definió el proceso de **2 carruseles y 2 flyers por video o serie**, y se armó una propuesta con tabla de aprobación y **dos bocetos de portada** para el tema de tríadas del vivo 1 (`FLUJO_REELS/trabajo/vivo-1/carruseles-y-flyers.md` y `carruseles/`). Nada se armó en Remotion todavía.
9. **`EDITOR_IA`** (carpeta nueva, se llamaba EDITOR_CARRUSELES): editor HTML reutilizable que se abre con doble clic, con **componentes** que se agregan y reordenan, **dos estilos** (A negro y naranja; B claro con naranja, nuevo y en revisión de Juan: el B anterior, con fondo de papel, se descartó), formato **4:5**, Montserrat + Calibri, textos editables lámina por lámina, exportación a PNG y ZIP, y **fotogramas de videos** como fotos. Trae la plantilla "Tríadas y blues" (7 láminas), un borrador de "improvisar con tríadas" y un flyer para escribir encima. Se probó con Chrome sin ventana: las 14 láminas (7 × 2 estilos, cuando todavía existía el segundo) se exportaron bien y el ZIP es válido. **Lo que no se probó:** clics, selector de archivos, descargas reales ni el extractor de fotogramas (los verá Juan). Detalle en `EDITOR_IA/LEEME.md` y `CLAUDE.md`.
10. **Catálogo de fotos**: se miraron las 44 imágenes de `EDITOR_IA/marketing/01_YOUTUBE/Miniaturas`; 38 son fotos de Juan (1920×1080) y 6 miniaturas ya diseñadas. Cada foto tiene título, descripción, etiquetas, el **tema original** (el nombre que Juan le puso al archivo) y dónde queda espacio para texto. Más las 9 fotos de la web: **47 en total** (`EDITOR_IA/fotos/catalogo.json` y `CATALOGO_FOTOS.md`).
11. **Investigación de herramientas** (MCP de edición de imágenes, Canva, Figma): conclusión, **por ahora no hace falta ninguna**; ver el mensaje de la sesión y `MARCA.md`.

### Decisiones de Juan
- **Formato:** cuadrado 1:1 con barras negras y los textos en las barras (versión horizontal). Las versiones verticales son otro estilo, sin definir.
- **Subtítulos:** grandes, blancos, 2–3 palabras, en la barra de abajo, sin pegarse al borde. Fuente: Calibri.
- **Títulos y etiquetas** aprobados para los 6 reels (tabla del 2026-11-01). El "más" del título 1 se escribió con tilde.
- **CTA:** REGALO en todos los del vivo 1 salvo el 5, con MAGIA. Marquesina en todos. Nombre del mini-curso ("Encontrar Triadas por todos lados") **solo en la guía, no en los videos**.
- **Palabras clave:** REGALO (mini-curso de Armonía), CHACARERA, MAGIA (clases 1 a 1, esporádico), ZAMBA (futura).
- **Regla de aprobación:** títulos, CTA, marquesina y descripciones **siempre se muestran en tabla antes de usarse**, con sugerencias de Claude. **Nada se agrega que Juan no pidió.**
- **Sin miniaturas de reels** (las elige en Instagram) y **sin hashtags** en las descripciones.
- **Marca:** el logo es el monograma JNG (cuadrado naranja con 3 letras; sin diseñador todavía; no hay PNG de "Juan Nieva + Escuela de guitarra"); **naranja, no amarillo**; fotos principales en `JNGUITARRA_V2/public/imagenes/juan`; por cada video o serie de reels, **propuesta de 2 carruseles y flyers**.
- **Carruseles y flyers:** **segundo estilo descartado** (el de fondo claro con marco de papel: "no me gusta nada, es difícil de incorporar con mi estilo actual"); se quitó todo lo relacionado del editor y las guías. Juan pidió que el B sea **otro armado con los mismos elementos**: se creó el **B claro con naranja** (fondo blanco roto, franja naranja arriba, tarjetas blancas con sombra suave) y los componentes ahora toman sus colores del estilo. Se probó: las 14 láminas (7 × 2 estilos) se exportan y el ZIP es válido. **Falta que Juan lo revise.** Formato **4:5**, tipografía **Montserrat + Calibri aprobada**, carrusel de **tríadas y blues**, el flyer 2 como **plantilla para escribir encima** (sin "4 videos que llegan por mail"), y fotos de la web **más fotogramas de videos** como alternativa.
- **Se construye en HTML (EDITOR_IA)**, no en Remotion, porque es más fácil de mejorar y de usar día a día; el sistema se va a agrandar para miniaturas de YouTube y portadas de cursos.
- **Miniaturas viejas:** a Juan **no le gustan algunas**; confirmó que **"El machete armónico" no**. No se toman de referencia de estilo.
- **Lo que no sale en el subtítulo, no sale**: no se corrigen cosas como el "seis, ocho" del reel 2.
- **App de marcas:** Juan armará una app mínima para marcar los cambios de acorde sobre un clip y exportar un JSON; primero con reels, después con cursos más largos.
- **Remotion:** se prueba de a poco, empezando por las sesiones A y B del plan. Chrome descargado con su permiso.

### Estado al cierre
- **`LARGOS/`:** `vivo 1.mp4` (procesado), `BIENVENIDOS A LA ESCUELA DIGITAL.mp4` (234 MB, **no procesado**, apareció durante la sesión).
- **`OBS/`:** `EGC 06.mp4` (no tocado).
- **`REELS/`:** los 6 reels del vivo 1, `09.mp4`, `10.mp4` y los dos TXT. Juan movió o borró el resto durante la sesión (`SUBIDOS/`, `CON_SUBTITULOS/`, `11` al `15`, y las pruebas viejas).
  - `09.mp4` y `10.mp4` pesan igual que las copias con subtítulos que generó `subtitular_reel.py`; **probablemente Juan las dejó en lugar de los originales** (por confirmar).
- **Descripciones:** las 8 están como **PROPUESTA** (ninguna aprobada todavía).
- **Remotion:** proyecto listo; ninguna composición propia creada.

### Entorno instalado (en la PC de Juan)
| Qué | Dónde / versión |
|---|---|
| ffmpeg | 9.0.2 (winget) |
| Kinocut (MCP) | 1.16.5; solo se usó para info, recortes y fotogramas |
| faster-whisper (modelo `small`) | `C:\Users\dell\tools\whisper\.venv` (con `av<17` y Pillow). **El modelo `medium` no se pudo bajar por la conexión lenta** |
| Remotion + 12 skills | `05_GRABACIONES\video-templates` (Node 24, npm 11) |
| Chrome headless para Remotion | `video-templates\node_modules\.remotion\...` (si se borra `node_modules`, `npx remotion browser ensure`) |
No hay GPU NVIDIA: nada que necesite GPU.

### Pendientes de Juan
- [ ] **Aprobar o corregir las descripciones** (8 propuestas) y decir si los videos están en YouTube (parte 2 y 5 de la plantilla) o si hay serie.
- [ ] Confirmar el título y la etiqueta del reel `10` ("En Contexto" / "Ejercicio"), leídos de una captura.
- [ ] Decidir sobre `BIENVENIDOS A LA ESCUELA DIGITAL.mp4`: ¿reels de ese video?
- [ ] Decisiones de Remotion (al final de `video-templates/HOJA_DE_RUTA.md`): tipografía (¿igual que la web?), logo y sellos, respaldo en GitHub, sonido, LUT, dónde vive la app de marcas, qué pruebas primero.
- [ ] Confirmar si `09` y `10` en `REELS` son las versiones con subtítulos.
- [ ] Si quiere los reels `11` a `15` subtitulados: reexportarlos con sonido o decir qué texto poner.

### Próximos pasos (Claude)
1. **Remotion, Sesión A del plan:** P1 (título, CTA y marquesina) y P3 (campo armónico de Do mayor). Primero checklist de arranque (Studio, fuentes, tema).
2. Más reels del vivo (por ejemplo del otro video) con el flujo de `FLUJO_REELS`, siempre con tabla de aprobación.
3. Más adelante: app de marcas (Sesión E), animaciones desde las apps (`INTEGRACION_APPS.md`).

### Lecciones aprendidas (resumen; detalle en `FLUJO_REELS/GUIA_REELS.md` §7)
- **ffmpeg 9:** el filtro desde archivo es `-/filter_complex`.
- `faster-whisper` necesita `av<17`; Whisper `medium` no es viable acá.
- `python -I` no agrega la carpeta del script: hay que agregarla a mano en los scripts que importan módulos vecinos.
- Medir el volumen de un reel antes de subtitularlo (`volumedetect`).
- Juan reorganiza `REELS`: listar siempre antes de procesar.
- Kinocut `video_add_texts` no posiciona con exactitud: para eso se usa ffmpeg directo.
- Las skills de Remotion marcan que **no se renderiza salvo pedido explícito** y que la transcripción oficial requiere GPU.

### Cómo retomar
- **Reels:** "Procesá `<video>.mp4` de LARGOS. Campaña `<X>`. `<N>` reels." → `FLUJO_REELS/GUIA_REELS.md`.
- **Subtitular reels de `REELS`:** "Agregale subtítulos a los reels `<números>`."
- **Textos de la carpeta:** "Sacame el TXT con las descripciones de todos los reels."
- **Remotion:** "Retomamos Remotion. Leé `05_GRABACIONES/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md` y empezamos por la Sesión A."

### Índice de documentos de esta sesión
| Archivo | Para qué |
|---|---|
| `LEEME.md` | Guía para Juan: mapa y cómo pedir cosas |
| `CLAUDE.md` | Ficha de la carpeta para Claude |
| `FLUJO_REELS/GUIA_REELS.md` | Receta de reels paso a paso |
| `FLUJO_REELS/CAMPANAS.md` | Palabras clave, CTA y qué buscar |
| `FLUJO_REELS/DESCRIPCIONES.md` | Descripciones de Instagram: plantilla, ideas, reglas |
| `FLUJO_REELS/trabajo/vivo-1/` | Análisis, planes, transcripciones y descripciones del vivo 1 |
| `FLUJO_REELS/trabajo/reels-existentes/` | Datos de los reels que Juan ya había editado |
| `PLAN_VIDEOS_DE_PRUEBA_REMOTION.md` | Plan paso a paso, sesiones A–E |
| `video-templates/GUIA_REMOTION.md` | Qué se puede hacer con Remotion, reglas, estructura |
| `video-templates/HOJA_DE_RUTA.md` | Fases, catálogo de plantillas, decisiones pendientes |
| `video-templates/INTEGRACION_APPS.md` | Flujo entre apps y video; app de marcas |

## 2026-11-01 (cierre) — EDITOR_IA: "Canva propio"
- **Componentes**: nuevo "Imagen o gráfico" (para diagramas exportados de las apps; entera o llenando) y "Cuadro de información"; todos (menos Foto y Espacio) tienen **ancho** y **posición** (izq/centro/der); botón **duplicar** componente; "Agregar componente" ahora arriba del panel.
- **Esta lámina**: ubicación del contenido (arriba/centro/abajo) y **foto de fondo** (entera abajo o a pantalla completa con velo).
- **Categorías**: láminas por tipo, "Con foto entera y texto arriba" (7), láminas armadas de cada carrusel; proyectos: Carruseles, Portadas y miniaturas, Flyers, Vacío. Formatos por uso: Instagram, YouTube, Web y cursos (portada de curso 16:9, libro vertical, imagen para compartir 1200×630).
- **Mi biblioteca** (láminas propias, guardadas en el navegador; exportar/importar JSON).
- Pruebas headless: hoja de las plantillas nuevas y exportación ZIP OK.
- **Idea nueva de Juan (pendiente de decidir)**: modo animación tipo Remotion para llevar a DaVinci, con sus plantillas.
- **Interfaz rediseñada (2026-11-01)**: compacta, plana, esquinas casi rectas. Barra superior (proyecto → formato → estilo | Plantillas ▾, Abrir, Guardar, Exportar ▾); izquierda: láminas con su barra de herramientas (agregar ▾, subir, bajar, duplicar, guardar en biblioteca, borrar); derecha: pestañas Contenido / Lámina / Medios / Proyecto. Componentes en acordeón (uno abierto a la vez) y menú "＋ Componente" por categorías (Texto, Datos, Imagen, Acción, Diseño). Todos los menús son desplegables agrupados por categoría con buscador. "Mi biblioteca" vive dentro del menú de agregar lámina.
- **PNG con fondo transparente**: el componente Imagen lo respeta (sin recuadro por defecto; el recuadro es opcional). Se suben desde Medios → "Agregar fotos o gráficos de mi PC".
- Prueba nueva: `editor.html?prueba=menus` (abre cada menú y comprueba el resultado, `RESULTADO: OK`).
- **Ajuste automático** (`render.js › apilar`): si el contenido no entra, achica de a poco letras, alto de tarjetas/fotos, ancho de compases/CTA y separaciones (100 % → 52 %). Se puede apagar por lámina (pestaña Lámina). El aviso rojo solo sale si ni así entra. La barra de estado dice "ajustado automáticamente al N %".
- **Tocar un componente en la imagen** abre su editor a la derecha (pestaña Contenido), deja el cursor en el primer texto y marca el componente con un recuadro naranja punteado (solo en pantalla, no en el PNG).
- Idea pendiente: modo animación **híbrido** (reels, cursos y DaVinci), no solo DaVinci.
- **Mejorador de imagen** (`util.js › U.FILTROS / filtroCss`): 3 filtros genéricos — Mejorar (automático, mide luz y contraste de cada foto), Cálido naranja y Cine oscuro (con viñeta). Están en los componentes Foto e Imagen y en la foto de fondo de la lámina (pestaña Lámina). Usa `ctx.filter` (Chrome/Edge). Prueba: `?prueba=hoja&filtro=mejorar|calido|cine`.
- **Pie configurable** (pestaña Proyecto → "Pie de la pieza"): usuario, web o ambos (usuario izquierda / web derecha, sin contador) y en la última lámina o en todas. Campo nuevo "Página web" (por defecto jnguitarra.com). Código: `temas.js › pieComun`.
- **Pie editable por lámina** (pestaña Lámina → "Pie de esta lámina"): contador, usuario, web y DESLIZA se activan o quitan en cada lámina y se acomodan solos (1 a 4 ítems, se achican si no entran); "Igual en todas" y "Volver a automático". Al escribir la web por primera vez se activa sola en todas las láminas (antes no aparecía porque el pie solo mostraba el usuario). Código: `temas.js › itemsPie / pieComun`.
- **Mover componentes y sombra** (2026-11-01): cada componente se arrastra en la imagen (o con "Mover ↔ ↕" en su panel; "Volver a su lugar"). Sombra difusa detrás de textos (automática si hay foto de fondo; sin / suave / media / fuerte; usa el color base del estilo). Código: `render.js › escrim, apilar`.
- **Investigación de funciones**: ver `EDITOR_IA/IDEAS_FUNCIONES.md` (14 ideas priorizadas; recomendadas 1-3: convertir a otro formato, guías de zona segura, revisión antes de exportar).
- **Cambios 2026-11-01 (tarde)**: (1) **Zonas seguras** = botón rojo en la barra superior (Reels, Shorts, Historia, perfil 3:4, duración de YouTube); solo en pantalla. Historia/reel ahora respeta arriba 250 / abajo 380 / derecha 130. (2) **Convertir a otro formato**: cambiar el formato reacomoda solo; la posición de cada componente y el encuadre de la foto de fondo se guardan **por formato**; "Ver en todos los formatos" (barra de abajo) y el ZIP puede incluir otros formatos (carpeta por formato). (3) **Tope mínimo de texto** en vez de aviso: título ≥ 60 px, texto/lista/cuadro ≥ 34 px (en 1080 de ancho); se quitó el cartel rojo. Textos de ejemplo acortados (≤ 9 palabras por tarjeta). (4) **Foto de fondo**: sombreado desde arriba / abajo / izquierda / derecha / pareja / ninguno + intensidad + alcance + color; tocar la foto abre su panel (Lámina) y se puede arrastrar para encuadrar.
- **Foto de fondo desde Medios** (2026-11-01): se quitó el selector de foto de la pestaña Lámina. En Medios hay "Usar la foto como: Fondo de la lámina | Foto del componente" (automático según lo que esté abierto); la foto en uso se marca con borde naranja. La pestaña Lámina solo tiene los ajustes (sombreado, encuadre, filtro, quitar).
- **Cabecera móvil**: el logo JNG + nombre se arrastra en la imagen (o con "Posición de la cabecera" en Proyecto); vale para todas las láminas y cada formato recuerda su posición. Tocarla lleva a su texto en Proyecto.
- **Fondo de lámina "a pesar de todo"**: la causa de que "no andara" era que la foto del componente (o el recuadro de foto de las plantillas de portada) tapaba el fondo. Ahora, al usar una foto como fondo, esa foto de componente se oculta sola (nuevo **ojo** en cada componente para ocultar/mostrar sin borrar; al quitar el fondo vuelve a aparecer) y el modo se elige según el tamaño: apaisado (miniatura, portada, compartir) = cubre con sombra a la izquierda; vertical = entera abajo.
- **AJUSTAR / RELLENAR** (2026-11-01): en el componente Foto, en Imagen o gráfico y en la foto de fondo. AJUSTAR = la imagen se ve completa y el recuadro toma su forma (horizontal o vertical); RELLENAR = llena el recuadro y se puede recortar/zoom. Zoom de Imagen y de fondo "ajustar" baja hasta 0,3.
- **Biblioteca** (2026-11-01): modo propio en la columna izquierda (pestañas Láminas | Biblioteca). Cada lámina guardada recuerda su **tamaño, estilo, textos del pie y una miniatura tal como se veía**; se filtra por tamaño y nombre, se renombra (doble clic), se borra, se **agrega** al proyecto (reacomodada al tamaño actual) o se **abre** como proyecto nuevo con su tamaño y estilo originales. Las fotos subidas desde la PC viajan con la lámina. Exportar/importar en JSON. Las guardadas antes (sin tamaño) se muestran igual y figuran como "tamaño no guardado".
- **Fix DESLIZA** (2026-11-01): desde el pie configurable, con "en todas las láminas" el DESLIZA → no aparecía nunca. Ahora aparece en todas las láminas menos la última (se puede apagar por lámina en Lámina → Pie de esta lámina). Con contador + usuario + web + DESLIZA el pie se reparte solo.

## 2026-11-01 (cierre) — Diagnóstico completo de EDITOR_IA
- **Batería de pruebas** `editor.html?prueba=todo` (`js/pruebas.js`, se carga solo con `?prueba=`/`?dev=1`): 439 comprobaciones (plantillas × 7 tamaños × 2 estilos, componentes, menús, pie, fondo, medios, ajustar, posiciones, guardar/abrir, biblioteca, interfaz). Resultado: **0 fallas**. Las pruebas viejas (`hoja`, `exportar`, `menus`) también viven ahí; el código de pruebas salió de `editor.js`.
- **Errores encontrados y corregidos:** (1) ids de la biblioteca repetidos si se guardaban dos láminas en el mismo milisegundo (al borrar una se borraban ambas); (2) la lista dibujaba la letra 2 px más chica de lo que medía; (3) "Muy chico" del título se agrandaba por el tope mínimo; (4) el pie por defecto dependía de que el proyecto trajera la opción (proyectos viejos); (5) archivos o proyectos viejos sin tamaño/pie/láminas ahora se completan (`normalizarProyecto`) y un archivo que no es proyecto se rechaza; (6) foto con posición vacía no se dibujaba; (7) estado interno del dibujo quedaba colgado si fallaba un render; (8) compases y botón CTA ahora achican más rápido en tamaños chicos (menos contenido cortado).
- **Panel izquierdo**: ancho fijo (no se mueve al pasar a la Biblioteca), pestañas y barra de herramientas fijas, solo la lista se desplaza, mismas 2 columnas en las dos vistas y transición suave.
- **Plantilla "Foto completa y texto encima"**: la foto cubre toda la lámina y el texto va encima abajo, con sombra desde abajo (se cambia en Lámina). Se quitó la lámina duplicada "Foto a pantalla completa".
- Avisos que quedan (no son fallas): contenido que no entra ni con el ajuste en tamaños muy chicos (imagen para compartir 1200×630 con muchos componentes); hay que sacar algo o moverlo.

- **Deshacer / rehacer** (2026-11-01): Ctrl+Z, Ctrl+Y (y Ctrl+Mayús+Z), hasta 100 pasos; cubre todo el proyecto (no la Biblioteca ni las fotos subidas). Batería de pruebas: **453 comprobaciones, 0 fallas** (luego 461).
- **Documentación actualizada por completo** (2026-11-01): `EDITOR_IA/LEEME.md` (guía nueva para Juan, con mapa de pantalla), `EDITOR_IA/CLAUDE.md` (arquitectura, modelo de datos, reglas, pruebas), `IDEAS_FUNCIONES.md` (estado de cada idea), `LEEME.md`, `CLAUDE.md`, `MARCA.md` de 05_GRABACIONES y el mapa del escritorio.
- **Mejorar (automático) por defecto** (2026-11-01, pedido de Juan): fotos, imágenes/gráficos y fotos de fondo nuevas lo traen; los proyectos anteriores se pasan una vez. La medición ignora lo transparente. Pruebas: **461 comprobaciones, 0 fallas**.
- **Estilo B rehecho** (2026-11-01, pedido de Juan: "no es lo mismo más claro, quiero otros componentes"): ahora es el estilo **plano** — fondo claro con puntitos y círculo naranja con contorno negro, cajas rectas con borde negro grueso y sombra dura, marcador naranja detrás de lo resaltado, números en cuadrados, tarjetas con banda negra, compases en celdas rectas, CTA con sombra dura, foto con bloque naranja desplazado, cabecera con el nombre en caja negra, pie con regla negra. Mismas funciones y datos que el A. Pruebas: 461 comprobaciones, 0 fallas.
- **Estilo B rehecho otra vez** (2026-11-01): a Juan no le gustó el "plano" (mucho naranja, bordes, "nube blanca" del velo claro). Ahora es **minimal**: fondo oscuro liso, sin bordes, tarjetas/cajas translúcidas, letras más finas, cabecera y pie discretos, naranja solo en lo resaltado, el botón CTA (píldora suave) y detalles chicos; el velo de la foto de fondo es siempre oscuro (en B más suave). Pruebas: 461 comprobaciones, 0 fallas.

## 2026-11-01 (cierre) — Plan de animaciones con Remotion (sin código)
- Se armó y **Juan aprobó** `PLAN_REMOTION.md`: animaciones con los **mismos componentes y la misma forma de editar del EDITOR_IA** (motor compartido: Remotion dibuja con el mismo código del editor, con un parámetro de animación por componente y modo sin fondo; a confirmar con una prueba en la Fase 0). Panel propio **sin video de fondo** (el montaje es en DaVinci), Biblioteca de **favoritos y más usados**, tamaños 16:9 / 1:1 / 9:16 / 4:5, DaVinci gratuito (capas ProRes 4444 con transparencia + 2–3 plantillas Fusion).
- **De entrada:** componentes nuevos **Diagrama de acorde** y **Diapasón de 12/24 trastes** con puntos que se mueven (fijos en carruseles, animados en video). Sincronizar con lo que toca queda como estudio posterior.
- **Regla de Juan:** todo componente nuevo del EDITOR_IA queda disponible para animar (`PLAN_REMOTION.md` §4b y `EDITOR_IA/CLAUDE.md`).
- Respuestas de Juan: empezar por clases y cursos; uso encima del video + pantalla completa + sincronizado; DaVinci las dos cosas; panel tipo editor; 4 a 10 piezas por semana; 4 tamaños; DaVinci gratuito.
- Preguntas abiertas para la próxima sesión: `PLAN_REMOTION.md` §12 (diagrama y diapasón, biblioteca compartida o separada, carpeta de salida, logo y QR, sonido, respaldo, LUT).
- Próxima sesión: **Fase 0** (Studio, título transparente probado en DaVinci, prueba del motor compartido).
- **Cambio de orden (2026-11-01, pedido de Juan):** lo del **mástil va al final** (Fase 7): componentes Diagrama de acorde y Diapasón de 12/24 trastes, animación y una **segunda app propia "Editor de animaciones del mástil"** (más compleja; pondrá los puntos en el diapasón, armará pasos y tiempos y exportará la capa para DaVinci; no es `DIAGRAMAS_MASTIL`, que no se toca). Antes van los textos y el panel. Nuevo orden en `PLAN_REMOTION.md` §9.
- **Modo "Sobre un video ya editado"** (2026-11-01, idea de Juan; anotado en `PLAN_REMOTION.md` §7b): editar primero con **Kinocut**, exportar en calidad alta y después armar las animaciones a mano en el panel con ese video de fondo (opción "Ver sobre mi video"); exportar **solo la capa** (rápido, para componer en DaVinci) o **el video final** (conviene para reels y videos cortos; en clases largas tarda por CPU). Corrige la decisión anterior de "vista previa sin video": ahora es opcional. Se construye en la Fase 2.

## 2026-11-04 · Miguel Escobedo 04 → 4 reels verticales (armonia)
Plan `video/planes/miguel-escobedo-04.json` (4 reels, secuencia 1080x1920, video ajustado al ancho). Paquete: `EXPORT/DAVINCI/miguel-escobedo-04-reels/` (.fcpxml + graficos + subtitulos .srt). Lamina `reel-vertical-generico` + CTA REGALO al final. Descartados por Juan: "guitarrero vs guitarrista" y "acorde para terminar un tema".

## 2026-11-04 · Marco 04 → 6 reels verticales con la cara de Marco (REGALO)
Plan `video/planes/marco-04.json`; paquete `EXPORT/DAVINCI/marco-04-reels/` (.fcpxml + graficos + subtitulos + `cara/`: clips del video MARCO EXPERIMENT 04 recortados, canal aparte, desfase 0,2 s; herramienta nueva `video/herramientas/cara.py`). Marquesinas >40 s van partidas en 2 (el Chrome sin ventana se cuelga con ~2000 cuadros). Textos aprobados: `EXPORT/REELS/TEXTOS Marco 04.txt`, hashtags REGALO `#armonia #guitarra #clasesdeguitarra`.


## 2026-11-05 · Guardar carruseles enteros
Biblioteca del editor: botón «Carrusel entero» guarda todas las láminas (con gráficos y fondos) como una pieza; agregar/abrir las trae completas. Pruebas: RESULTADO OK.

### EDITOR / VIDEO: exportar UN componente y componentes reutilizables (2026-11-06)
- **Editor (Imágenes):** plantilla «En blanco» = lámina realmente vacía. En el panel de cada componente, botón **Exportar** (junto a «Guardar componente») y, en el menú Exportar, «Componente seleccionado…»: diálogo con nombre, duración, **¿reutilizable o de un proyecto?** (nombre del proyecto), **Descargar PNG** (transparente, recortado) y **Copiar pedido para Claude** (JSON del componente, como el Mástil). El componente se exporta solo pero en el mismo lugar que en la lámina (`compSolo`). Casilla **Reutilizable** al guardar: la Biblioteca los muestra primero y la ficha Videos le indica a Claude que los renderice solos.
- **Video:** nuevo `video/herramientas/exportar_componente.py` (un comando): PNG si es fijo, `.mov` ProRes 4444 si se mueve; reutilizable → `EXPORT/DAVINCI/_reutilizables` + `video/componentes/INDICE.md`; proyecto → `EXPORT/DAVINCI/<proyecto>/graficos/`. Reconoce lo ya renderizado (`YA_EXISTE`) y lo parecido (`PARECIDO`, pregunta a Juan). Probado de punta a punta en una carpeta temporal (.mov con alfa, PNG fijo, proyecto, parecido). `editor.html?prueba=todo` → 541 comprobaciones, 0 fallas. Pendiente: que Juan lo pruebe con un componente real y diga si el menú Exportar conserva la lista de tamaños.

### GUION: voz y avatar de Juan + plan del EDITOR_IA v2 (2026-11-06)
- **Plan nuevo:** `docs/PLAN_EDITOR_IA_V2.md` (3 pantallas: GUION · VIDEOS editor propio con línea de tiempo y Mástil · IMÁGENES sin animación; exportación única para DaVinci; servidor local; el curso de Armonía M1 como caso de prueba). Decisiones de Juan en §10. Sin construir.
- **`guion/voz/` (nuevo):** `FUENTES.md` (dónde están las transcripciones y cuáles sirven: solo Juan = subtítulos finales del M1 y curso gratis de chacarera, 5 820 palabras; las clases en vivo con alumnos quedan fuera porque Whisper no separa voces), `VOZ_Y_ESTILO.md` (v0, con respaldo [datos]/[guía]/[confirmar]), `AVATAR.md` (reglas y moldes para landing, FAQ, descripciones; sale de sus transcripciones, de su «Guía de oratoria Alumbrar» y del CANON), `analizar_voz.py` (cuenta marcadores y frases; 0 tokens), `ULTIMO_ANALISIS.md`, `PROYECTO_FUTURO.md`. Hallazgos: «vamos a» es su verbo central (15 cada 1000 palabras); la web mezcla voseo y tuteo (pendiente que Juan elija); Whisper normaliza a tuteo.

### GUION: voz de Juan con 345 clases en vivo + temas y dudas (2026-11-06)
- Juan dejó `guion/notas gemini/` (401 `.docx` de Meet: EGC y clases individuales). **Traen quién habla**, así que `guion/voz/extraer_voz_juan.py` saca solo la voz de Juan (**2,36 M de palabras**), las dudas de los alumnos y los resúmenes por clase, sin nombres ni correos, a `guion/voz/corpus/` (todo **fuera de git**: `.gitignore`). Se corrigió un error de la primera pasada (turnos pegados en un párrafo).
- `analizar_voz.py` (ahora con `--solo-tipo` y `--muestra`) y `analizar_temas.py` (22 temas, dudas por tema y por tipo). Informes en `guion/voz/`: `VOZ_Y_ESTILO.md` v1 (2b: en vivo), `TEMAS_Y_DUDAS.md`, `AVATAR.md` v1. **Voseo decidido por Juan.** Hallazgos: «¿no?» es su tic más fuerte (10-12 cada 1000 palabras); 1 de cada 4 oraciones es pregunta; ejes: armonía aplicada a canciones + método de práctica; las dudas más repetidas son distinguir conceptos parecidos (disminuido/semidisminuido, relativa/paralela, sus/add), sostenidos vs bemoles, inversiones/octavas, visualizar en el mástil y el ritmo de la chacarera. El generador viejo (`APPS/GENERADOR_CONTENIDO`, `notes.json` con 161 notas) usó parte de este material: queda anotado en `voz/PROYECTO_FUTURO.md`.

### SESIÓN 2026-11-06: resumen y plan actualizado
- Resumen para retomar: `docs/RESUMEN_SESION_2026-11-06.md`. `docs/PLAN_EDITOR_IA_V2.md` actualizado (§12: lo que mostró el `.fcpxml` v2 de DaVinci, decisiones finales, meta «terminar el curso con el flujo completo», orden de etapas). `PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` con las novedades a tener en cuenta al reordenar.

### PLAN EDITOR v2: entorno estilo DaVinci (2026-11-06, tarde)
- `docs/PLAN_EDITOR_IA_V2.md` §13: decisiones de Juan (editor completo de una pasada, sin prueba previa con DaVinci; entorno acoplable, estirable y con memoria; botones de 32 px; atajos de DaVinci: B cuchilla, Ctrl+B cortar, J K L, I O X, etc.; referencia `CRUDOS/referenciadavinci.png`), arquitectura (servidor local, línea de tiempo en canvas, proyecto en `CRUDOS/<curso>/proyecto.json`) y orden B0–B9. Sin código todavía.

### EDITOR DE VIDEO propio construido (2026-11-06, noche): `edicion/`
- **B0-B9 del plan (`docs/PLAN_EDITOR_IA_V2.md` §13):** servidor local (`servidor.py`, `INICIAR_EDITOR.bat`), entorno de paneles acoplables con memoria, importación del `.fcpxml` v2 de DaVinci y de los subtítulos, línea de tiempo con miniaturas y onda, visor y reproductor (J K L, dB), todas las herramientas de edición con atajos de DaVinci (B, Ctrl+B…), Inspector y Parámetros con fotogramas clave y presets de animación, panel Acordes (el Mástil dentro, `?integrado=1`), Subtítulos, Marcadores, Medios y Componentes (`editor.html?servicio=1`), exportación única (`exportar_proyecto.py`: `.fcpxml`, acordes en `.mov` cortos + PNG, `.srt`).
- **IMÁGENES:** sin animación de componentes ni reproductor, un solo Exportar (lámina PNG o componente PNG, sin lista de tamaños). `EDITOR_IA.html` queda con 3 fichas (Guion · Videos · Imágenes).
- **Proyecto real:** `CRUDOS/ARMONIA 01/proyecto.json` importado del v2 (194 cortes, 29:13:10, 29 gráficos, 1.404 subtítulos). Pruebas: editor de video 128 OK, Imágenes 535 OK, Mástil OK, exportación de acordes OK (1 prueba real: 8 s de acorde = 3 `.mov` + 2 PNG, ~14 MB).
- **Bug real que encontró la prueba:** fotogramas clave más allá del final de un clip acortado en DaVinci se aplastaban al exportar; ahora se recortan (`kf_corte`).
- **Datos:** el servidor es otro «sitio» para el navegador: `migrar_datos.html` pasa los datos del modo archivo (guiones, Biblioteca).

