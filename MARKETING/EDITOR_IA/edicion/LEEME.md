# Editor de video — guía para Juan

## Para abrirlo
1. Doble clic en **`INICIAR_EDITOR.bat`** (carpeta EDITOR_IA). Se abre el navegador solo. Dejá la ventana negra abierta mientras trabajás; al cerrarla se apaga.
2. Entrá a la ficha **VIDEOS**. Se abre el último proyecto con el cabezal donde lo dejaste.
3. **Una sola vez:** Archivo > **Traer mis datos de antes…** para pasar tus guiones y la Biblioteca de componentes (abrí `migrar_datos.html` con doble clic primero, bajá el archivo, y después subilo desde la página del servidor). Sin esto, GUION e IMÁGENES se ven vacías por el servidor.

## Tu curso
Ya está creado el proyecto del módulo 1 en `CRUDOS/ARMONIA 01/proyecto.json`, importado de **tu v2 de DaVinci** (194 cortes, títulos, ejercicios, pastillas con sus animaciones y los 1.404 subtítulos). Compará con tu línea de tiempo de DaVinci: debería durar **29:13:10**.

## La pantalla (como DaVinci)
Medios (izq) · **Visor** (centro) · **Inspector** (der) · **Línea de tiempo** (abajo) · **Parámetros** (fotogramas clave, abajo de todo). Arrastrá las pestañas a otra zona, estirá los divisores, sacá un panel como ventana flotante (menú `≡` de cada panel). **Área de trabajo** (menú): Edición, Acordes, Subtítulos, Revisión, o guardá la tuya. Todo se recuerda solo.

## Atajos (los de fábrica de DaVinci)
| | |
|---|---|
| **B** cuchilla · **Ctrl+B** cortar en el cabezal | **A** selección · **T** recorte |
| **Espacio** reproducir · **J K L** atrás / pausa / adelante | **← →** un cuadro · **↑ ↓** corte anterior / siguiente |
| **I O** entrada / salida · **X** marcar el clip · **M** marcador | **N** imán · **Ctrl+Mayús+L** selección enlazada |
| **Supr** eliminar (deja hueco) · **Mayús+Supr** eliminar y cerrar el hueco | **Ctrl+Z** deshacer · **Ctrl+Mayús+Z** rehacer |
| **Ctrl+C / X / V / D** copiar, cortar, pegar, duplicar | **Ctrl+=  Ctrl+−  Mayús+Z** acercar, alejar, ajustar |
| **F9 / F10** insertar / sobrescribir desde Medios | **Q / W** recortar hasta el cabezal |
| **Ctrl+G** guardar al instante (se guarda solo igual) · **Ctrl+E** exportar | **Ctrl+K** ver y cambiar todos los atajos |
Si algún atajo no coincide con el tuyo, cambialo en **Ver > Atajos de teclado**.

## Modo Acordes (barra de abajo: ACORDES)
Tocás **ACORDES** en la barra de abajo (o agregás un acorde / elegís uno en el Inspector) y toda la pantalla se acomoda: **Agregar acordes** a la izquierda (gráficos, + Mástil, + Acorde, plantillas, como en el Mástil de siempre), el **Mástil** en el centro, el **Visor** a la derecha y la **línea de tiempo** abajo. **VIDEOS** vuelve a la pantalla de edición. Es el mismo proyecto: lo que hacés en uno se ve en el otro.

## Gráficos, acordes y subtítulos
- **Títulos, ejercicios, pastillas:** PNG en la pista de arriba. Elegilo y en el **Inspector** (Video) movés, achicás y animás; en **Animación** ponés *entra / sale* con un clic (fundido, desde un lado, zoom). Los rombos ◆ son fotogramas clave; se ven en **Parámetros**.
- **Componentes de IMÁGENES:** panel **Componentes** → doble clic (o arrastrar) → queda como PNG en la línea de tiempo y en la carpeta del curso.
- **Acordes:** panel **Acordes** (área «Acordes»): el Mástil de siempre, sobre esta misma línea de tiempo. «+ En el cabezal» pone un gráfico; cada uno es un clip en la pista «Acordes».
- **Subtítulos:** panel **Subtítulos**: editás el texto (clic en la fila va a ese momento). Sale un `.srt` aparte.

## Mandarlo a DaVinci
**Archivo > Exportar a DaVinci en .MOV** (Ctrl+E) o **Exportar a DaVinci en PNG**. Deja en `CRUDOS/ARMONIA 01/paquete_davinci/`: el `.fcpxml`, los acordes en `.mov` cortos (solo donde hay movimiento) y PNG, y el `.srt`. En DaVinci: *Archivo > Importar > Línea de tiempo > .fcpxml*; los subtítulos con *Importar subtítulos* en el Media Pool.

## Si algo no anda
Mirá la ventana negra del servidor. Para ver errores: F12 en el navegador. Contame qué hiciste y lo arreglamos.


## Piel de cebolla (modo Acordes)
Abajo a la derecha, junto a la línea de tiempo: tres columnas (paso anterior, elegido, siguiente), cada una con ojo y opacidad; anterior y siguiente tienen color. La vista previa se hace en el visor grande del centro.

## Novedades (2026-11-08)
- **Todo es editable y sin imágenes hasta que exportás:** títulos, CTA, marca de agua, ejercicios y pastillas son componentes (texto + estilo). Los PNG se dibujan **solo cuando tocás Exportar**.
- **Tocá un componente** en la línea de tiempo: el **panel de la derecha (Inspector)** abre directo en «Componente» con sus textos. Panel **Componentes** (izquierda): todos los componentes **con su vista previa**; **＋** agrega uno en el cabezal, **⇄** reemplaza el elegido en el mismo lugar. Los nombres de los marcadores se ven al pasar el mouse por su banderita.
- **Botón de pantalla vertical** (arriba, en el Visor): la imagen del reel grande a la derecha, ocupando toda la altura. Sirve en Videos y en Gráficos (se mantiene al cambiar de pantalla).
- **Zoom de cámara:** en la línea de tiempo se ve «▲/▼ zoom»; para sacarlo: menú **Video > Quitar el zoom de cámara…**. **Animaciones:** pestaña Animación > «Más lenta / Más rápida»; con varios elegidos se aplica a todos. **Supr** con un rombo elegido (panel Parámetros) borra solo ese rombo.
- **Subtítulos:** un solo canal (ST1), texto plano editable. Si en DaVinci querés animarlos: importás el `.srt` y probás «Convert Subtitles to Text+» (a confirmar en tu versión).
- Para un video nuevo: contale a Claude «tengo un video largo listo para reels» y seguí `docs/FLUJO_VIDEO_NUEVO.md`.
