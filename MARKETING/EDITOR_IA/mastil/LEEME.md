# Animador de mástil — guía rápida para Juan

**Se abre:** `EDITOR_IA.html` → ficha **Mástil** (o doble clic en `mastil/mastil.html`).

## El flujo, de punta a punta
1. Grabás y hacés todo lo de siempre (`/video` → DaVinci), dejando el hueco para el gráfico.
2. Con el montaje cerrado, exportás de DaVinci un video liviano de referencia (cualquier calidad).
3. **Mástil → «Video…»** y elegís ese archivo. (El formato se detecta solo: vertical, 1:1 o 16:9.)
4. Elegís una **plantilla** a la izquierda (o «+ Diapasón» / «+ Acorde») y la ajustás.
5. Con el video **pausado** en el momento justo, «**+ Paso aquí**» y cambiás lo que haga falta. Play para verlo sobre el video.
6. Botón **EXPORTAR** (arriba a la derecha): no guarda nada ni pide carpetas, **te copia un pedido** con todo adentro.
7. Abrís una terminal nueva con `ABRIR_CLAUDE.bat`, **pegás el pedido** (Ctrl+V) y esperás: Claude corre un solo comando que lee el proyecto del portapapeles, hace el render (si el video es largo, separa en una capa por momento) y deja el `.mov` transparente en `EXPORT/DAVINCI/capas-mastil/` (el nombre dice desde qué minuto ponerlo).
8. Lo ponés en DaVinci arriba del video, en ese minuto, y exportás.
(«Cuadros (ZIP)» y «PNG del paso» son respaldos. `RENDER_CAPA.bat` sigue existiendo: arrastrando un `.mastil.json` encima hace el render sin Claude.)

## Herramientas (barra de arriba, y atajos)
`V` seleccionar y mover botones · `M` mover el gráfico · `N` nota · `O` círculo · `U` cuadrado · `X` cuerda muda · `T` tónica (T naranja) · `J` cejilla (dos clics) · `L` línea entre dos botones · `B` banda con los botones seleccionados · `F` flecha libre (arrastrá) · `A` texto · `E` goma.
- **Clic en una casilla** pone un botón. Otro clic con otra herramienta lo **cambia** (a cuadrado, a T…). El mismo clic con la misma herramienta lo **saca**.
- **Seleccionar** (`V`): clic o rectángulo; `Shift` suma; `Supr` borra; **Ctrl+C / Ctrl+V** copia y pega; **Ctrl+Z / Ctrl+Y** deshacen y rehacen; Espacio = play.
- Los **colores** de arriba cambian el color de los botones nuevos y de los seleccionados.

## Pasos y viaje
- Cada **paso** es una foto del gráfico. «+ Paso aquí» copia el anterior en el momento actual.
- Por paso elegís: **Entrada** (fundido, zoom, de a uno) y **Movimiento**: **Aparece / desaparece** (lo normal) o **Viaja**.
- Con **Viaja**, arrastrá un botón a su nueva casilla: viaja en línea recta desde donde estaba. El trazo se puede mostrar u ocultar. Un botón puede marcarse «No viaja» (aparece y desaparece).
- En la **línea de tiempo** de abajo: cada gráfico es una fila. Arriba una franja (arrastrarla mueve todo el gráfico) y debajo **cajas celestes, una por paso**: no se solapan ni se salen del gráfico. Los **bordes** entre cajas son el momento del cambio: tocá o arrastrá uno y el **video salta a ese momento exacto**. La parte oscura al inicio de cada caja es la transición; su borde se arrastra para cambiar cuánto dura. Clic en una caja = elegir ese paso (y ver ese punto del video).

## Tipografía
Botón **Aa Imprenta / ✎ A mano** en la barra de arriba: cambia la letra de todo el proyecto (números, grados, notas y textos) entre Montserrat y la letra a mano de Diagramas de mástil (Caveat). Queda elegida para la próxima vez.

## Que persista
Lo que dejás elegido (forma de botones, líneas, estela, tamaño, lugar, fondo, entradas…) **queda para la próxima vez**. Tus plantillas: «Guardar» abajo a la izquierda.

## Zonas seguras
La casilla «Zonas seguras» de arriba muestra la zona de la app, los subtítulos y el hueco del video. Solo se ven en pantalla; nunca salen en la capa.

## Poner gráficos de guitarra sobre láminas (flyer, carrusel, portada…)
1. En **Imágenes** armás cada lámina con tu estética y tocás **A la Biblioteca**.
2. En **Mástil**, panel izquierdo **Láminas**, hay dos pestañas como en Imágenes: **Biblioteca** (las guardadas) y **Láminas** (las de este trabajo). Con **＋** en la Biblioteca agregás una lámina al trabajo; si no aparece, «Actualizar».
3. Tocá una miniatura de la pestaña Láminas para editarla: agregá diapasones y acordes como siempre. Cada lámina tiene sus propios gráficos. Con ↑ ↓ las ordenás y con ✕ la sacás del trabajo (sigue en la Biblioteca).
4. **Exportar todas (ZIP)** baja un PNG por lámina, en orden, con sus gráficos. **PNG de la lámina** (arriba) baja solo la que estás editando.
Sobre láminas no hay tiempo: se esconden la reproducción y la línea de tiempo. «Plantillas» es un desplegable (empieza cerrado); los títulos de sección con ▸/▾ se pliegan y lo recuerdan.

## Luz (opcional): estela suave que se difumina
La luz es una capa aparte y **opcional**: si el video lleva un acorde o un diagrama estático, no la tocás y no aparece nada.
1. Arriba a la izquierda, el selector **Diagrama | Luz**. Elegí **Luz** (al lado dice cuántas luces tiene el gráfico).
2. Poné el video en el momento en que querés que se encienda el primer botón y, con ✦ (tecla 1 en esa capa), tocá esa casilla. Seguí con el siguiente momento y el siguiente botón. Nada se pone solo.
3. Abajo aparece la línea de tiempo **Luz**, gemela a la del diagrama: una pastilla por luz (lo que dura el difuminado). Arrastrá una para moverla en el tiempo; con ⌖ elegís una (tecla 2) y con ⌫ (tecla 3) o Suprimir la borrás.
4. A la derecha, solo la sección **Luz**: cuánto dura, tamaño e intensidad.
5. **Cometa (opcional, apagado):** con la casilla «Cometa: la luz viaja de un punto al siguiente» la luz va de un botón al otro dejando una estela. Si elegís una luz, «Este punto» te deja poner o sacar el cometa solo en esa.
6. Para volver al diagrama, **Diagrama** en el selector. Sale en la capa .mov igual que lo demás.

## Barra de herramientas: números, lápiz y color
- Cada herramienta tiene su **número** (se ve en el botón): 1 «Seleccionar y mover», 2 «Mover el gráfico», 3 nota, 4 círculo… hasta 9; el 0 es la décima y **Mayús+1** (flecha) y **Mayús+2** (goma) son las dos últimas. No hay herramienta de texto.
- Al agregar, el cursor es un **lápiz**; al mover el gráfico, la cruz de flechas; la goma tiene su cursor.
- **Color ▾** es un desplegable: muestra el color actual y al tocarlo se abre la paleta (se cierra solo).

## Botones: pestañas y teclado
En el panel de la derecha, **Botones** son pestañas solapadas como las de una carpeta: **I** (grados romanos), **1** (números), **Do** (notas), **C** (cifrado) y **T** (la tónica). La etiqueta de cada botón la ponés vos:
1. Elegí una pestaña: debajo aparece su teclado (I a VII · 1 2 3 4 5 6 7 8 9 11 13 · Do Re Mi Fa Sol La Si · C D E F G A B).
2. Con **♯** o **♭** prendido, los símbolos se alteran (Do#, Sib, #4, bIII, b9; el 1 no se altera).
3. Tocá un símbolo: se lo pone al botón que tengas elegido. Si no hay ninguno elegido, queda para el próximo botón que pongas (con el lápiz).
4. **✕** le saca la etiqueta al botón elegido. **auto** (apagado/encendido) pone etiquetas solas según la tónica a los que no tengan una puesta a mano.
5. La pestaña **T** muestra 4 formas para la tónica (círculo naranja, cuadrado, rombo, aro); por defecto, el círculo naranja que ponés con la tecla 7.

## + Mástil y + Acorde
Hay dos tipos de animación:
- **+ Mástil**: un mástil horizontal de 12 trastes, con su propia línea de tiempo.
- **+ Acorde**: un acorde vertical, con su propia línea de tiempo.
Los dos nacen siempre así. Dentro de cada gráfico, el cambio de un acorde al siguiente (o de una escala a otra) se hace con pasos («+ Paso aquí»), en la misma línea de tiempo. Para ubicar el gráfico no hay flechas: lo movés vos con la herramienta 2.

## Nombre, subnombre, notas y número de casillero (como en Hoja de arreglos)
En el panel de la derecha, **Nombre y notas**: **Subnombre** (chico, va arriba del nombre), **Nombre** del acorde y seis campos de **nota** (hasta 4 letras: T, b2, 3…) que van debajo de cada cuerda, de la 6 a la 1 de izquierda a derecha. Cada paso tiene los suyos, y al cambiar de paso se funden. También se editan con doble clic sobre el dibujo. El **casillero** se habilita con la casilla **Casillero** del panel de la derecha (viene apagada, así no molesta). Habilitado, en un acorde vertical aparece un cuadradito punteado a la izquierda de la primera fila: con la herramienta **1** (Seleccionar) tocalo y escribí lo que quieras (5, 12, V…; Enter para guardar). Con el lápiz no se abre solo. También podés escribirlo en el campo **Número** del panel. Es libre: no depende de «Desde traste».

## Opacidad del diagrama
A la derecha, **Opacidad** (20 a 100): por defecto 100 = casilleros, cuerdas y números totalmente sólidos. Bajala si querés que el diagrama se mezcle más con el video.

## Grosor de las líneas
A la derecha, **Grosor líneas** (1 a 2,2): engrosa casilleros y cuerdas del diagrama. Una pizca alcanza para darle más presencia.

## Sombra del diagrama
En el panel de la derecha, la barra **Sombra** (0 a 100): una sombra grande y difusa alrededor de TODO el diagrama (casilleros, cuerdas, botones y números). Subila si el video es claro donde lo ponés; 0 = sin sombra. A más valor, más oscura y más ancha.
