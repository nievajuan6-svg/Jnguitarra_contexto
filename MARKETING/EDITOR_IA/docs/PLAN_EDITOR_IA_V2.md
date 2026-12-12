# PLAN: EDITOR_IA v2 — tres pantallas y un editor de video propio

> **ESTADO 2026-11-06 (noche): B0 a B9 construidos** en `edicion/` (ver `edicion/CLAUDE.md`). Pantallas finales: GUION · VIDEOS · IMÁGENES (sin animación, un solo Exportar). Quedó el servidor local (`INICIAR_EDITOR.bat`). Pruebas: editor de video 128, Mástil, Imágenes 535, exportación de acordes de punta a punta. **Sin verificar (no se puede sin DaVinci ni video real en el navegador de prueba):** reproducción con audio, cómo importa DaVinci los fotogramas clave y los `.mov` generados, y los atajos marcados «?» en §13.3.

Escrito el 2026-11-06 a pedido de Juan; **actualizado esa misma tarde (ver §12: lo que mostró el `.fcpxml` de DaVinci y las decisiones finales).** **Es un plan: el editor de video todavía no se construyó. §13 (entorno estilo DaVinci, atajos, persistencia y orden de construcción definitivo B0–B9) reemplaza el orden de §7 y §12.4.** Mientras Juan edita el curso de Armonía en DaVinci, no se toca nada de lo que usa (editor de imágenes, `/video`, DaVinci, rutas).

## 1. La idea en una frase
Claude hace lo que necesita entender (transcribir, proponer cortes y títulos); **Juan decide y ajusta en su propio editor** (cortes, títulos, subtítulos, gráficos, acordes); un script local arma el archivo para DaVinci, que queda **solo para el pulido final y el render**. Cada video terminado deja datos que mejoran el siguiente guion.

## 2. Las tres pantallas
| Pantalla | Para qué | Qué trae de lo que ya existe |
|---|---|---|
| **GUION** | Armar el guion de un curso/reel/video y **aprender de los videos ya terminados**. | `guion/guion.html` (plantillas, cursos, PDF) + transcripción y ficha (`reels/scripts`). |
| **VIDEOS** | **Editor de video propio**: línea de tiempo con cortes, títulos, subtítulos, gráficos y acordes; reels vertical 9:16, cuadrado 1:1 y horizontal 16:9; plantillas de YouTube y de curso. Exporta un único paquete para DaVinci. | Componentes y plantillas de `editor/`, dibujo del Mástil (`mastil/js/dibujo.js`), generador de `.fcpxml` (`exportar_fcpxml.py`), subtítulos (`subtitulos.py`). |
| **IMÁGENES** | Carruseles, portadas, miniaturas y flyers. **Solo imágenes, sin animación.** | `editor/` actual, simplificado (ver §6). |

La ficha **Mástil** deja de ser una pantalla aparte: pasa a ser **una capa dentro de VIDEOS** (diapasón y acordes sobre la línea de tiempo). Si Juan quiere gráficos de guitarra en carruseles, se decide aparte (pregunta 4).

## 3. El flujo de punta a punta (lo que Juan hace)
1. **GUION:** con Claude arma el guion de un curso X desde una plantilla (las plantillas mejoran con cada curso).
2. Graba el video (OBS → `CRUDOS/`).
3. Le dice a Claude: «ya está en esta carpeta». Un script transcribe (0 tokens), Claude lee la ficha y **propone cortes, títulos, ejercicios y gráficos**. Ya no hay tabla de aprobación aparte ni plan escrito a mano: la propuesta **se escribe directo en el proyecto del editor**.
4. Juan abre el proyecto en **VIDEOS**: cortes ya hechos, títulos y subtítulos **editables**. Ajusta, mueve, borra, agrega.
5. Suma los **acordes** (capa Mástil) y los gráficos de los componentes/plantillas.
6. **Exportar** (un solo botón): deja en `EXPORT/DAVINCI/<proyecto>/` el `.fcpxml` único, los PNG, los `.mov` cortos de los acordes y los subtítulos `.srt`.
7. Importa el `.fcpxml` en DaVinci, ajusta sonido/color/animaciones y renderiza.
8. **Al terminar:** el video final vuelve a GUION como material para aprender.

## 4. Correcciones y puntos que ajusto a lo que Juan describió
- **«Clon de DaVinci con todas las funciones»** → no. Un clon completo es inviable y innecesario. Se hace **el subconjunto que Juan usa en la primera etapa**: cortar, borrar con cierre de hueco, ajustar bordes, mover, deshacer, reproducir; capas de gráficos y de acordes; subtítulos. Sin color, sin audio avanzado, sin efectos ni transiciones (eso queda en DaVinci).
- **«Exporto un .json y Claude arma el .fcpxml»** → mejor: **un script local arma el `.fcpxml`** (ya existe `exportar_fcpxml.py`). Así exportar cuesta **0 tokens** y no hace falta pegarle nada a Claude. Claude solo interviene donde hay que entender (propuestas, guion).
- **«GUION hace los ajustes automáticamente»** → **propone, Juan aprueba.** Con 2 o 3 cursos hay pocos datos; cambiar plantillas solo sería adivinar. Además, la versión anterior de GUION con retención, tablero y flujo «era demasiado» y Juan la descartó (`guion/CLAUDE.md`): se mantiene mínimo.
- **«Sin el proceso anterior de video»** → se va la tabla de aprobación y el plan escrito a mano. **Se queda** la transcripción y la ficha (son scripts, sin costo) porque Claude las necesita para proponer.
- **IMÁGENES sin animación** → correcto. Las animaciones de entrada/salida **se van de los componentes** y pasan a ser **presets en la línea de tiempo de VIDEOS** (fundido, desde un lado, zoom), escritos como fotogramas clave en el `.fcpxml`, que DaVinci ya sabe leer y escribir (visto en el v2 de Juan).

## 5. Lo que mejoro / sumo (propuestas, a confirmar)
1. **Servidor local mínimo** (un `INICIAR_EDITOR.bat`, como el de `APPS/`). Hoy el navegador no puede guardar archivos ni correr scripts, por eso había que copiar un pedido y pegárselo a Claude. Con el servidor, **Exportar escribe los archivos y lanza el render solo**. Además se acaban los límites de `file://` (imágenes y fuentes sin embutir). Es la mejora que más simplifica.
2. **Un archivo de proyecto por video** (`proyecto.json`): fuente, cortes, clases, títulos, subtítulos, gráficos, acordes y plantilla. Es la única fuente de verdad; todo lo demás (`.fcpxml`, `.srt`, PNG, `.mov`) se genera de ahí.
3. **Modo propuesta:** lo que sugiere Claude aparece marcado como pendiente; Juan acepta, edita o descarta.
4. **Atajos tipo DaVinci** (I/O, X para cortar, J/K/L, flechas por cuadro), para que su mano ya los conozca.
5. **Versiones automáticas** (`v1`, `v2`…) del proyecto, para volver atrás sin pensar.
6. **Biblioteca de reutilizables en PNG** (la dirección web en una pastilla, un cierre): se renderiza una vez y el editor lo reconoce. Ya existe la base (`exportar_componente.py`, `INDICE.md`).
7. **Acordes en tramos cortos:** `.mov` solo de lo que se mueve (entrada, cada cambio, salida) y PNG de lo quieto; antes de construir, **confirmar con DaVinci** cómo entran los PNG y los fotogramas clave en un `.fcpxml` nuestro (prueba de 5 minutos).
8. **Pruebas automáticas** en cada etapa (como hoy: `?prueba=todo`), para no romper lo que ya anda.

## 6. IMÁGENES simplificado (cuando VIDEOS lo reemplace)
- Se quitan del panel de componentes: **Animación**, reproductor y exportación de cuadros.
- **Un solo Exportar**: lámina actual en PNG, en el tamaño del proyecto (se quita la lista de tamaños y estilos), y **componente suelto en PNG**.
- Se mantiene: Guardar componente, **Reutilizable**, plantillas, Biblioteca, estilos A/B.
- Lo hecho el 2026-11-06 (diálogo «Exportar», `exportar_componente.py`) se **adapta**: el botón exporta PNG y registra reutilizables; el `.mov` sale del editor de VIDEOS.

## 7. Etapas (cada una se puede usar sola; se pasa a la siguiente con el OK de Juan)
| # | Etapa | Juan obtiene | Tamaño | Riesgo |
|---|---|---|---|---|
| 0 | **Prueba con DaVinci** + decisiones | Un `.fcpxml` mínimo (PNG fijo, PNG con fotogramas clave, `.mov` corto) para ver qué entra bien. | S | Bajo |
| 1 | **Núcleo + línea de tiempo (solo lectura)** | Abrir un plan o el `.fcpxml` de DaVinci y ver cortes, clases, títulos, ejercicios y gráficos en una línea de tiempo. | M | Bajo |
| 2 | **Reproducir el montaje** | Ver el video original saltando por los cortes, con audio. | M | Medio (saltos, audio) |
| 3 | **Editar cortes** | Dividir, borrar con cierre de hueco, ajustar bordes, mover, deshacer/rehacer. | L | Medio |
| 4 | **Capas de gráficos + plantillas** | Títulos, ejercicios, pastillas (PNG desde IMÁGENES) con presets de animación; plantillas de reel 9:16, 1:1, curso 16:9 y YouTube. | L | Medio |
| 5 | **Acordes (Mástil) como capa** | Poner diapasón/acordes en la línea de tiempo; exportar `.mov` cortos + PNG. | M | Medio |
| 6 | **Subtítulos editables** | Corregir texto y tiempos; salen como `.srt` (DaVinci no los trae en el `.fcpxml`). | M | Bajo |
| 7 | **Exportar único + servidor local** | Un botón: `.fcpxml` + PNG + `.mov` + `.srt` en `EXPORT/DAVINCI/<proyecto>/`. | M | Bajo |
| 8 | **IMÁGENES simplificado** y retiro de la ficha Mástil y de la ficha Videos vieja | Pantallas finales: GUION · VIDEOS · IMÁGENES. | S | Bajo |
| 9 | **GUION que aprende** | Transcribe los videos terminados, saca patrones (duración de las partes, ganchos, estructura) y **propone** mejoras de plantilla. | M | Medio (pocos datos) |

Orden sugerido: **0 → 1 → 2 → 3** (ya se puede ver y cortar el montaje), luego 4, 7 parcial, 5, 6, 8 y 9. Al terminar la 3 ya hay un editor útil; el resto lo completa.

## 8. Qué se reemplaza y qué se queda
- **Se reemplaza:** `video/video.html` (ficha Videos actual), el armado del plan a mano, la ficha Mástil como pantalla, el copiar-pegar de pedidos a Claude para renderizar.
- **Se queda (como scripts del motor):** `transcribir.py`, `preparar.py`, `exportar_fcpxml.py`, `subtitulos.py`, `render_anim.py` (para acordes), el dibujo de `editor/` y de `mastil/dibujo.js`. `/video` pasa a «proponer en el editor».
- Los `CLAUDE.md`, la bitácora y las pruebas se actualizan en cada etapa.

## 9. Riesgos y cosas a comprobar
- **Precisión de cuadro:** el video del navegador no siempre salta al cuadro exacto; en pantalla un corte puede verse con ±1 cuadro, pero el `.fcpxml` sale exacto (son números).
- **Reproducción con varios cortes** sin que se note el salto, y el **volumen** (los clips de DaVinci traen +15,6 dB de ganancia que el navegador no aplica).
- **Archivos largos** (el mp4 de 47 min): rendimiento de la línea de tiempo; probar con el real.
- **Rutas absolutas** en el `.fcpxml`: si se reordenan carpetas (plan de ordenar la empresa) hay que reenlazar o dejar un acceso en la ruta vieja.
- **Fotogramas clave y PNG en un `.fcpxml` nuestro:** se sabe que DaVinci los **escribe**; falta comprobar que los **lee** (etapa 0).
- **Marcadores y subtítulos** no viajan en el `.fcpxml` 1.8 de DaVinci: los subtítulos van en `.srt` aparte.

## 10. Decisiones de Juan (2026-11-06)
1. **Servidor local: sí**, mientras ocupe poco espacio y sea solo para esta tarea (Python, sin instalar nada pesado; un `.bat` lo inicia).
2. **El proyecto de cada video vive en `CRUDOS/<video>/`** (junto a su video), no en `EXPORT/`: `EXPORT/` es solo para lo que ya salió de DaVinci.
3. **Gráficos de guitarra también en IMÁGENES y en carruseles** («todo en todos lados»): el motor de diapasón/acordes (`mastil/js/dibujo.js`) se usa en las dos pantallas. VIDEOS es lo que tiene línea de tiempo; IMÁGENES no necesita animación de componentes.
4. **GUION que aprende: se empieza ya** con el curso de Armonía (módulo 1 terminado, 6 módulos en total). Hecho el 2026-11-06: `guion/voz/` (fuentes, voz y estilo, avatar, proyecto futuro, `analizar_voz.py`).
5. Se conservan `v1` (propuesta de Claude) y `v2` (la de Juan en DaVinci) como referencia.

## 10b. Caso de prueba: el curso Armonía Aplicada 100 % (módulo 1)
Juan va a **rehacer el flujo completo con este curso, como si empezara**, pero con la primera parte ya resuelta. Sirve para probar el editor nuevo de punta a punta, y trae su propia respuesta correcta para comparar:
- **Datos reales:** video `CRUDOS/ARMONIA APLICADA 100 (2).mp4` (47 min), transcripción y ficha (`reels/trabajo/armonia-aplicada-100-2/`), plan (`video/planes/armonia-aplicada-100-2.json`), paquete `v1` (`EXPORT/DAVINCI/armonia-aplicada-100-modulo-1/`), **`v2` exportado de DaVinci** y subtítulos finales (`CRUDOS/ARMONIA 01/`).
- **Prueba de aceptación:** abrir la propuesta `v1` en el editor, hacer los mismos ajustes que Juan hizo en DaVinci y que el `.fcpxml` exportado coincida con su `v2` (cortes, títulos, ejercicios, pastillas).
- **Regla:** esos archivos son de **solo lectura**; el editor nuevo escribe solo en archivos nuevos (su `proyecto.json`).

## 12. Actualización (2026-11-06, tarde): lo que mostró el `.fcpxml` de DaVinci y decisiones finales

### 12.1 Qué contiene el `v2` que Juan exportó de DaVinci 21.0.4 (`CRUDOS/ARMONIA 01/Armonia Aplicada 100 Modulo 1 v2.fcpxml`)
- **Formato:** FCPXML 1.8, 1080p a 30 fps, línea de tiempo de 29:13 que arranca en 01:00:00:00. Un solo video fuente (`CRUDOS/ARMONIA APLICADA 100 (2).mp4`) con ruta absoluta `file://localhost/C:/Users/dell/…`.
- **Cortes:** 194 clips en la línea principal + 8 huecos entre las 9 clases. La propuesta v1 tenía 284: Juan juntó o quitó ~90 cortes.
- **Gráficos conectados:** títulos en el carril 1 (4 s), ejercicios en el 2 (12-14 s), pastilla en el 3 (partida en 98 trozos, uno por corte). Son **PNG fijos** que DaVinci importó bien → **queda confirmado que el PNG fijo en un `.fcpxml` funciona.**
- **Animaciones de Juan:** sus entradas y salidas salieron como **fotogramas clave de posición** (`<param name="position"><keyframeAnimation>` con 4 puntos). Es el formato exacto que hay que escribir para animar sin renderizar nada. **A comprobar:** que DaVinci también los **lea** cuando vienen de un archivo nuestro (la etapa 0).
- **Lo que DaVinci NO exporta en el `.fcpxml`:** marcadores (la v1 tenía 275) ni subtítulos. Los subtítulos viajan aparte como `.srt` (*Timeline > Export > Subtitle*); ya existe `CRUDOS/ARMONIA 01/Subtítulo Armonia 01.srt` corregido por Juan.
- **Posición de un clip conectado:** su `offset` está en el tiempo del clip padre (`offset_padre + (offset_hijo − start_padre)`); el lector de la etapa 1 tiene que hacer esa cuenta.

### 12.2 Decisiones que cambian o afinan lo anterior
1. **Componentes = solo PNG** (sin animación dentro de la app). Entrada, salida y movimiento se escriben como **presets de fotogramas clave en el `.fcpxml`** (o los pone Juan en DaVinci). Nada de `.mov` para títulos, ejercicios ni pastillas.
2. **Acordes del Mástil = `.mov` cortos solo de lo que se mueve** + PNG de lo quieto. En el último proyecto real solo se movía el 19 % del tiempo (2,6 s de 13,7 s). Reglas: entrada/cambios de paso/luces/salida a `.mov`; el resto, PNG estirado; movimientos separados por menos de 1 s se juntan. Un **`.fcpxml` de solo gráficos** (sin video de referencia) coloca todo en su segundo exacto.
3. **Formato:** ProRes 4444 sigue siendo el único con transparencia confiable en DaVinci. GIF no (1 bit de transparencia, 256 colores). El ahorro real está en renderizar menos tiempo, no en cambiar de formato. A probar: ProRes más liviano y secuencia de PNG.
4. **Dónde vive el proyecto:** `CRUDOS/<curso>/proyecto.json`. **Servidor local: sí** (poco espacio, solo para esto).
5. **Gráficos de guitarra:** también en IMÁGENES y carruseles; VIDEOS es lo único con línea de tiempo.
6. **Idea de ida y vuelta (mantener):** el editor sabe **leer** el `.fcpxml` de DaVinci (para traer ediciones hechas allá) además de escribirlo.
7. **Lo hecho el 2026-11-06 en IMÁGENES** (diálogo «Exportar» por componente, casilla «Reutilizable», `exportar_componente.py` con `.mov`/PNG, `INDICE.md`) se **adapta** a PNG-solo; el esquema de reutilizables y el reconocimiento de duplicados se conservan.

### 12.3 Meta concreta: terminar el curso de Armonía (módulos) con el flujo completo
**Definición de terminado (módulo 1 como prueba):**
1. Abrir en VIDEOS la propuesta v1 (`video/planes/armonia-aplicada-100-2.json`) con el mp4 y ver la línea de tiempo.
2. Reproducir el montaje, ajustar cortes, títulos, ejercicios y subtítulos.
3. Sumar los acordes del Mástil como capa.
4. **Un solo botón Exportar** → un `.fcpxml` + PNG + `.mov` cortos + `.srt`.
5. Importar en DaVinci: **solo ajustes finales y render.** Comparar con el `v2` de Juan.
Los módulos 2 a 6 se hacen con el mismo flujo; cada uno mejora el perfil de voz (`guion/voz/`).

### 12.4 Orden de trabajo sugerido
Etapa 0 (prueba con DaVinci: PNG con fotogramas clave nuestro + `.mov` alfa corto; ~30 min, y ahí se ve qué versión y qué formato entran) → 1 → 2 → 3 → 4 → 7 parcial (exportar `.fcpxml`) → 5 → 6 → 8 → 9. Con las etapas 1 a 4 y 7 ya se puede terminar un módulo; acordes y subtítulos completan.

### 12.5 Preguntas abiertas
- ¿Mostrar en el editor los subtítulos como pista aparte o dentro del clip? (propuesta: pista aparte, `.srt`).
- ¿Un solo `.fcpxml` con todo el curso (como la v1) o uno por clase? (hoy: uno, con 8 huecos entre clases).
- Presets de animación a incluir al inicio (propuesta: fundido, entra desde izquierda/derecha/abajo, zoom; con la curva de DaVinci).

## 13. El editor de video como la página «Edición» de DaVinci (decisiones de Juan, 2026-11-06, tarde)

Juan pidió: el editor completo **de una sola vez** (sin muestras mínimas ni prueba previa con DaVinci: confía en los PNG y en las animaciones de los diagramas); entorno **personalizable y con memoria**; paneles bien categorizados y **sin mucha explicación**; botones claros, compactos y de **tamaño estándar para la PC**; paneles que **se estiran, se acomodan, se sacan y se ponen** como en DaVinci; **atajos y funciones de edición iguales a DaVinci** (B = cuchilla, Ctrl+B = cortar en el cabezal, etc.). Referencia: `CRUDOS/referenciadavinci.png`. Después de armarlo, Juan **abre el proyecto del curso y lo compara con su proyecto de DaVinci** (cortes, títulos, ejercicios, animaciones); recién ahí hace el curso completo.

### 13.1 Qué muestra la pantalla de referencia (lo que se replica)
- **Barra de menús** (Archivo, Edición, Recortar, Línea de tiempo, Clip, Marcar, Ver, Reproducir, …, Área de trabajo) y barra de página abajo.
- **Medios** (izquierda): bandejas + lista de clips (clips del video, PNG de títulos/ejercicios/pastillas) con búsqueda y vistas.
- **Visor** (centro): imagen con zoom (39 %), nombre de la línea de tiempo, **duración y timecode actual**, regla de reproducción con marcas de entrada/salida, transporte (inicio, atrás, stop, play, fin, repetir).
- **Inspector** (derecha): pestañas Video · Audio · Efectos · Transición · Imagen · Archivo; **Transformación** (zoom X/Y, posición X/Y, rotación, punto de fijación, cabeceo, guiñada, invertir), **Recorte**, **Zoom dinámico**, **Composición** (modo, opacidad); cada valor con **rombo de fotograma clave** y botón de reinicio.
- **Barra de herramientas de la línea de tiempo:** selección, recorte, recorte dinámico, **cuchilla**, inserción/sobrescritura, **imán**, **selección enlazada**, bloqueo, banderas/marcadores, zoom (acercar/alejar/ajustar), volumen.
- **Línea de tiempo:** timecode grande, regla, pistas **ST1 (subtítulos), Video 1, Audio 1** con **miniaturas** y **forma de onda**, cabezal rojo, cada pista con candado, mutear/solo, altura.
- **Parámetros** (abajo): el clip elegido con su grupo «Transformación» y los **fotogramas clave en su propia línea de tiempo**.

### 13.2 Entorno: paneles acoplables, estirables y con memoria
- **Paneles:** Medios · Visor · Inspector · Línea de tiempo · Parámetros (fotogramas clave) · Mástil/Acordes · Subtítulos · Plantillas y componentes · Marcadores · Propuestas de Claude.
- Cada panel se **estira** (divisores), **se oculta/muestra** (menú Área de trabajo y botón del panel), se **minimiza**, y **se mueve** arrastrando su pestaña a otra zona (izquierda, centro, derecha, abajo) o se **separa en una ventana** (para un segundo monitor).
- **Áreas de trabajo** predefinidas (Edición, Acordes, Subtítulos, Revisión) + **guardar la actual como…**, **restaurar** y **duplicar**. Se cambia con un clic o atajo.
- **Memoria (persistencia):** se guarda **al instante** (con un pequeño retraso) y al cerrar: posiciones y tamaños de paneles, qué está visible, área de trabajo activa, **último proyecto abierto**, posición del cabezal, zoom y alto de pistas, herramienta activa, imán/selección enlazada, columnas de las listas, atajos personalizados y tamaño de interfaz. Doble respaldo: archivo local (`entorno.json`, vía el servidor) y el navegador.
- **Estándar de interfaz:** botones de **32 px de alto** (iconos de 18 px con texto corto cuando conviene), tipografía 13 px, rejilla de 8 px, esquinas de 2 px, colores del EDITOR_IA (negro, naranja `#FF7A1A`); **tamaño de interfaz ajustable** (90-125 %). Paneles con **encabezado por categoría y sin párrafos explicativos**: la ayuda va en el cartel del botón.

### 13.3 Atajos de teclado (modelo: DaVinci Resolve, página Edición)
Mapa **editable y con memoria** (menú Ver > Atajos). Los marcados ✔ son los estándar de Resolve que Juan usa o son seguros; los marcados ? se confirman contra **su** configuración (si exporta su preset de teclado desde *DaVinci Resolve > Atajos de teclado*, se importa y queda idéntico).
| Acción | Atajo |
|---|---|
| Modo selección | A ✔ |
| Modo cuchilla (blade) | **B** ✔ |
| **Cortar en el cabezal (split)** | **Ctrl+B** ✔ |
| Modo recorte (trim) | T ✔ |
| Recorte dinámico | W ? |
| Reproducir / pausa | Barra espaciadora ✔ |
| Retroceder / pausa / avanzar (J K L, varias veces = más rápido) | J · K · L ✔ |
| Cuadro anterior / siguiente | ← · → ✔ |
| Ir al corte anterior / siguiente | ↑ · ↓ ✔ |
| Inicio / fin de la línea de tiempo | Inicio · Fin ✔ |
| Marcar entrada / salida / clip | I · O · X ✔ |
| Eliminar (deja hueco) | Supr ✔ |
| **Eliminar y cerrar hueco (ripple)** | Mayús+Supr ✔ (? Retroceso) |
| Deshacer / rehacer | Ctrl+Z · Ctrl+Mayús+Z ✔ |
| Copiar / cortar / pegar | Ctrl+C · X · V ✔ |
| Imán (snapping) | N ✔ |
| Selección enlazada | Ctrl+Mayús+L ? |
| Marcador | M ✔ |
| Acercar / alejar / ajustar línea de tiempo | Ctrl+= · Ctrl+− · Mayús+Z ✔ |
| Mover el clip 1 cuadro | , · . ✔ |
| Insertar / sobrescribir desde Medios | F9 · F10 ✔ |
| Recortar inicio / fin hasta el cabezal | Q · W ? |
| Guardar proyecto | Ctrl+S ✔ |
| Cambiar de área de trabajo | Ctrl+1 … 4 (propuesta) |

### 13.4 Funciones de edición incluidas (todas las básicas, completo)
Selección simple, múltiple (Ctrl, Mayús, rectángulo) y de rango · **cuchilla (B) y corte en el cabezal (Ctrl+B)** · eliminar y eliminar con cierre de hueco · mover y arrastrar entre pistas (sobrescribe o respeta huecos) · **recorte por los bordes** (normal, con cierre de hueco y en el punto de corte) · imán con bordes, cabezal y marcadores · selección enlazada video+audio · **copiar, pegar y duplicar** · **marcas de entrada/salida** y rango · **marcadores** con color y nota · **bloquear, ocultar, mutear y solo** por pista · **añadir/quitar pistas** · zoom y desplazamiento · **deshacer/rehacer** (200 pasos) · insertar/sobrescribir desde Medios · huecos · salto entre cortes. **Fuera de alcance por ahora** (se resuelven en DaVinci): color, mezcla de audio, transiciones, velocidad, Fusion.

### 13.5 Contenido propio de nuestro editor (lo que DaVinci no tiene)
Pistas y paneles para: **títulos, ejercicios y pastillas** como PNG (de IMÁGENES) con presets de entrada/salida escritos como fotogramas clave; **diagramas de acordes** del Mástil (panel de edición + capa, con `.mov` solo de lo que se mueve); **subtítulos editables** (texto, inicio y fin; sale `.srt`); **Propuestas de Claude** (cortes y textos pendientes de aceptar); referencia del **guion** del curso.

### 13.6 Arquitectura
- **Servidor local mínimo** (Python estándar, sin instalar nada; `INICIAR_EDITOR.bat`): sirve el video con *Range* (reproducción y saltos rápidos), guarda el proyecto y el entorno, genera **ondas y miniaturas** con ffmpeg (en caché), recibe PNG del navegador y lanza los renders y la exportación. Solo mientras se usa el editor.
- **Línea de tiempo en canvas** (rápida con cientos de clips), **motor de reproducción** con dos elementos de video para saltar entre cortes sin que se note, **visor** con las capas dibujadas encima (PNG, diagramas con el dibujo del Mástil, subtítulos).
- **Proyecto** (`CRUDOS/<curso>/proyecto.json`): fuentes, pistas, clips (con entrada/salida en la fuente), marcadores, capas con fotogramas clave, subtítulos, acordes, versiones. Importa el `.fcpxml` de DaVinci (v1/v2) y exporta uno nuevo.
- **Exportación única:** `.fcpxml` 1.8 (con PNG, fotogramas clave de posición, tamaño y opacidad como los escribe Resolve) + PNG + `.mov` cortos de acordes + `.srt`, en `EXPORT/DAVINCI/<curso>/` cuando Juan lo mande a DaVinci.
- Reutiliza: `editor/js` (componentes y plantillas), `mastil/js/dibujo.js`, `exportar_fcpxml.py`, `subtitulos.py`, `render_anim.py`, `exportar_componente.py`.

### 13.7 Orden de construcción definitivo (de corrido; cada bloque deja algo usable)
| Bloque | Qué se construye |
|---|---|
| **B0** | Servidor local, **andamiaje del entorno** (paneles acoplables, estirables, áreas de trabajo, persistencia, estándar de botones, atajos editables). |
| **B1** | Proyecto, **importar la v1 y el `.fcpxml` de DaVinci** (v2), **línea de tiempo** (pistas ST1/V/A, miniaturas, ondas, cabezal, regla, zoom). |
| **B2** | **Visor y reproducción** (J K L, saltos entre cortes, timecode, marcas), Medios. |
| **B3** | **Herramientas de edición** y todos los atajos (§13.3-13.4), deshacer/rehacer. |
| **B4** | **Capas gráficas** (PNG de IMÁGENES, componentes, láminas), Inspector (Transformación, Composición), **Parámetros** (fotogramas clave) y presets de animación. |
| **B5** | **Acordes del Mástil** como panel y capa; tramos `.mov` + PNG. |
| **B6** | **Subtítulos** editables (y `.srt`). |
| **B7** | **Exportar** (`.fcpxml` + PNG + `.mov` + `.srt`), versiones. |
| **B8** | **IMÁGENES** simplificado (sin animación, un solo exportar, gráficos de guitarra), **GUION** integrado, retiro de las fichas Mástil y Videos viejas. |
| **B9** | **Pruebas automáticas sin ventana** (las hace Claude, no Juan): importar el `v2` y comprobar cortes, capas y fotogramas clave contra el original; exportar y volver a leer. |

### 13.8 Honestidad: qué se puede, y qué es difícil
- **Se puede** todo lo anterior. Es un trabajo **grande** (varios miles de líneas); se construye por bloques y cada uno queda usable aunque se corte la sesión.
- **Precisión:** el video del navegador no siempre cae en el cuadro exacto; en pantalla puede haber ±1 cuadro, pero el `.fcpxml` sale exacto.
- **Fluidez:** un mp4 de 47 minutos suele reproducir bien en Chrome; si la PC se traba, se genera una **copia liviana de edición** (proxy) con ffmpeg.
- **Sin prueba previa con DaVinci** (decisión de Juan): los PNG sabemos que entran; los fotogramas clave y los `.mov` con transparencia se validan al importar el curso. Se escriben copiando el formato que DaVinci mismo exportó.
- **Atajos iguales a DaVinci:** los ✔ de §13.3 son los de fábrica; lo que Juan haya personalizado solo se copia exacto si exporta su preset.
- **Verificación:** Claude no ve la pantalla en vivo: usa capturas sin ventana y pruebas automáticas (B9); Juan revisa lo visual al abrir el curso.

## 11. Reglas de trabajo
- No mover ni borrar nada que Juan esté usando; trabajar en archivos nuevos y retirar lo viejo solo con su OK.
- No agregar funciones, botones ni textos que Juan no pidió: se propone y se espera su OK.
- Cada etapa: pruebas automáticas, `CLAUDE.md` y bitácora al día; Juan revisa lo visual.
- Los textos de títulos, CTA y marquesinas se aprueban antes de usarlos.
- Antes de cualquier movimiento de carpetas, respaldo y aviso (ver `DIRECCION/PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md`).
