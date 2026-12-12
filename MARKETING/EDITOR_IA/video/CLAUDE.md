# video/ — flujo de edición con el mínimo de tokens

## Qué es
> **Aviso (2026-11-06):** la ficha «Videos» ahora es el editor de `../edicion/` (línea de tiempo propia, exporta un paquete único para DaVinci). `video.html` ya no está en `EDITOR_IA.html`; las herramientas de abajo (`/video`, `graficos.py`, `cortar.py`…) siguen sirviendo para armar la propuesta v1 y quedan como motor.

Herramientas y criterios para pasar un video de `CRUDOS/` a `EXPORT/`. Se usa con el comando **`/video <video> [curso|reels|youtube]`** (`../.claude/commands/video.md`). Idea: los **scripts** hacen lo mecánico (0 tokens), **Claude** solo decide (qué tomas, qué cortes, títulos) leyendo una **ficha de texto**, y Juan aprueba una tabla.

## Flujo vigente (desde 2026-11-08): proyecto del Editor IA
`CRUDOS/video.mp4` → transcribir → ficha → tabla de aprobación → **`herramientas/generar_proyecto.py <planes/<slug>-editor.json>` → `CRUDOS/<carpeta>/proyecto.json`** → Juan ajusta en el Editor IA (`../edicion/`: textos de los componentes en el Inspector > Componente, posición, animación, zoom suave, marcadores con flechas), exporta PNG y sigue en DaVinci. Detalle y reglas del plan: `../.claude/commands/video.md` («FLUJO VIGENTE»). El generador usa las plantillas de `componentes/` y la transcripción con tiempos por palabra (`../reels/trabajo/<slug>/transcripcion_small.json`); marcadores B/N con duración; no pisa un proyecto existente. **Lo de abajo (paquete DaVinci con `graficos.py`) queda solo si Juan lo pide.**

## Flujo anterior (paquete DaVinci)
`CRUDOS/video.mp4` → transcribir (`../reels/scripts/transcribir.py`) → ficha (`../reels/scripts/preparar.py`) → Claude arma la tabla → Juan aprueba → plan JSON → `herramientas/graficos.py --davinci` → `EXPORT/DAVINCI/<video>/` (un `.fcpxml` con todas las clases) → Juan ajusta y exporta en DaVinci. `cortar.py` (videos ya cortados en `EXPORT/LARGOS/`) y REELS con `../reels/` solo si se piden.

## Herramientas (`herramientas/`, solo ffmpeg, Python normal)
**Entregable por defecto de un curso = paquete para DaVinci** (`graficos.py --davinci`: UNA carpeta por video crudo en `EXPORT/DAVINCI/<video>/` con un solo `.fcpxml` —todas las clases/reels en una línea de tiempo separados por 5 s vacíos—, y LEEME; los `.mov` con transparencia van a `EXPORT/DAVINCI/_reutilizables/`, nombrados por su huella: lo igual —marquesina, palabras clave— se renderiza una sola vez para todos los reels y videos; títulos y diagramas, con texto distinto, se renderizan aparte), sin renderizar los videos. Cada clip del `.fcpxml` apunta al crudo completo, así que en DaVinci se puede estirar un corte mal hecho; cada unión lleva un marcador amarillo con lo que se sacó. Los videos ya cortados (`cortar.py`) solo si Juan los pide.
- `cortar.py <plan.json> [--ver] [--solo 1,3]`: exporta cada clase a `EXPORT/LARGOS` (volumen parejo, 1080p máx.). Saca solos los silencios largos reales, dejando **1,4 s de cola después de lo último que suena** (acorde que se apaga, última palabra) y 0,4 s antes de lo siguiente; umbral −50 dB. **No se imanta a pausas cortas** (eso cortaba la voz).
- `armar.py <video>` (o arrastrar el video de CRUDOS sobre `../ARMAR_DAVINCI.bat`): si el video ya tiene plan en `planes/`, arma el paquete DaVinci completo sin pedir nada (gráficos que no cambiaron se reusan). Sin plan, avisa que hay que usar `/video`.
- `donde.py <plan.json> <clase> <m:ss> …`: traduce un minuto de la clase exportada al original y muestra qué se dice (±4 s). Es la base de los ajustes por prompt.
- `graficos.py <plan.json> --video | --davinci [--solo 1,3]`: los gráficos de cada clase (campo `graficos` del plan). `--video` los pone sobre el video; `--davinci` deja en `EXPORT/DAVINCI/<video>/` un `.fcpxml` con todas las clases, un `.mov` con transparencia por gráfico (ProRes 4444, `prores_ks`) y `LEEME.txt` con los momentos. **Validado por Juan (2026-11-02): el `.fcpxml` importa bien; el `.edl` entra pero en rojo hasta reenlazar el crudo.**
- `subtitulos.py <plan.json> [--solo 1,3]` (lo llama solo `graficos.py --davinci`): deja en `EXPORT/DAVINCI/<video>/subtitulos/` un `.srt` por clase (tiempo de la clase) y uno único para toda la línea de tiempo del `.fcpxml`. Sale de la transcripción del crudo reubicada según los cortes; mismas reglas que los subtítulos grabados (2–3 palabras, pausa 0,5 s). **Juan los importa en DaVinci** (Media Pool > clic derecho > Importar subtítulos) y elige ahí la tipografía (Calibri Bold 100 px), el tamaño y la altura; el texto se corrige en DaVinci. Correcciones de Whisper: `"reemplazos"` en el plan. Para reels ya terminados (mp4 en `EXPORT/REELS`): `reels/scripts/srt_reel.py` (usa la transcripción del mp4 y saca su `.srt` a `EXPORT/REELS/SUBTITULOS/`).
- `exportar_edl.py <plan.json>`: solo las listas de edición.
- `procesar_curso.py` (y `../PROCESAR_CURSO.bat`): volumen parejo y exportación de un video ya cortado; sin `--sin-cortes` también saca pausas largas con los mismos márgenes.
- `componer.py` / `render_anim.py`: gráficos sobre el video (ver más abajo).

## Gráficos livianos (regla desde 2026-11-05: leer antes de armar cualquier paquete)
Un primer intento del curso Armonía Aplicada generó **5,8 GB** de gráficos (una pastilla quieta de 6 min como ProRes 4444 = 1,1 GB, y 27 clips en ~1 h). Juan: «esto no tiene que volver a pasar». Por eso:
- **Nunca guardar como video lo que se puede evitar.** ProRes 4444 guarda cada cuadro entero (~100 KB por cuadro 1080p con imagen): 30 fps ≈ 3 MB por segundo.
- **Gráfico quieto que cubre la clase (pastilla de la web):** en el plan `"estatico": true` y `"set": {}` → se renderiza **un solo cuadro**, se guarda como **PNG** (~65 KB, uno compartido por todas las clases) y el `.fcpxml` lo coloca con el largo de la clase (asset de imagen, formato `rimg`, duración 0). En DaVinci se estira. *Pendiente de confirmar por Juan: que su DaVinci importe bien el PNG fijo del `.fcpxml`.*
- **Títulos, cuadros de ejercicio, CTA y cualquier texto animado → `"plantilla": true` en el plan** (elegido por Juan, 2026-11-05): NO se renderizan. Salen como **marcadores** del `.fcpxml` (`TITULO: …`, `EJERCICIO: … (visible N s)`) en el segundo exacto, y se listan en `LEEME.txt`. Juan los resuelve con **su plantilla de DaVinci** (que está armando). El paquete entero pesa ~250 KB.
- **`"plantilla": "imagen"` (el que usa Juan desde 2026-11-05):** igual que `true` (marcadores) **más** cada título y cuadro de ejercicio como **PNG fijo** (el cuadro en que ya terminó de entrar; ~45–85 KB), puesto en el segundo exacto y por lo que dura (`hasta − ini`). Sin movimiento: la animación de entrada/salida, si la quiere, la pone en DaVinci. Con `true` solo marcadores se «veía nada» (Juan lo notó al importar): usar `"imagen"` por defecto.
- **Posiciones al renderizar un tipo solo (`solo_tipo`):** el `pos` guardado en la lámina es relativo al **apilado de la lámina completa**; un componente solo se apila distinto y puede salir fuera de cuadro (el título salió en blanco) o cortado (el ejercicio). Calibrar con `pos` propio en cada gráfico: renderizar con `pos` `x,0`, medir el recuadro de la imagen (canal alfa) y despejar `y` para que quede donde está en la lámina completa (título video_169: `-2.5,5.4`; cuadro de ejercicio: `30.5,y` con la base del cuadro en y=1012 px). **Después de armar, mirar un PNG de cada tipo sobre fondo gris** (PIL `alpha_composite`) antes de avisarle a Juan.
- **Solo si Juan pide animación ya renderizada** (sin `plantilla`): `.mov` cortos, de **la duración de su animación** (`dur` = `hasta` + `dur` de salida, no más), jamás de la clase entera. Antes de correr, decirle el peso estimado.
- **Un `set` por tipo de gráfico:** `set` se aplica a TODOS los componentes de la lámina que tengan ese campo (`titulo`, `texto`…). Con `solo_tipo`, poner solo los campos de ese tipo (titulo_video: `etiqueta`, `titulo`; info: `texto`; pastilla: nada). Si no, el cuadro de ejercicio sale con el título de la clase y la pastilla con el texto del ejercicio (pasó).
- `graficos.py` crea la carpeta del paquete solo (antes fallaba si no existía). Antes de relanzar, **cancelar la corrida vieja** (si no, se pisan) y borrar lo que dejó.

## Formato del plan (`planes/<slug>.json`, se crea al usarlo)
```json
{"video": "CURSO Rasgueo de Chacarera Gratis.mp4",
 "clases": [{"nombre": "01-el-rasgueo", "ventana": ["0:05", "7:18"], "quitar": [["1:23", "2:09"], ["4:05", "4:13"]]}]}
```
Tiempos en segundos o `m:ss`, **del video original**. `ventana` = de dónde a dónde va la clase; `quitar` = tomas o ruidos que se sacan adentro (arranques falsos, repeticiones, ruido del micrófono). Los silencios largos se sacan solos. Gráficos: `"graficos": [{"comp": ID, "formato": …, "set": {campo: valor}, "pos": "x,y", "desde": seg_de_la_clase | "desde_original": seg_del_original, "ini", "hasta", "dur"}]` (listas: `"items": "uno|*dos*|tres"`). Alternativa `"tramos": [[a, b], …]` = lista exacta de lo que se queda (no saca silencios solo). Ajustes: se edita `quitar`/`ventana` y se reexporta solo esa clase.

Lecciones de la primera tanda (2026-11-02): (1) un sonido sin palabras puede ser **ruido del micrófono**, no guitarra: la ficha lo marca 🎸 y Juan lo confirma; (2) un arranque falso puede dejar un **resto de 0,5 s** (la palabra mal dicha) pegado antes de la marca de la ficha: empezar `quitar` justo después de la última frase buena; (3) las repeticiones **dentro de un mismo bloque** ("Así que voy a contar. Voy a contar tres…") no las detecta la ficha: se ven leyendo; (4) Juan prefiere revisar la clase y mandar los minutos con problemas.

## Lecciones de la tanda de reels 3–7 (2026-11-30, de comparar el corte de Claude con el que Juan dejó en DaVinci)
- **Los cierres hablados se quedan** («dejame en comentarios qué otra canción…»). Se sacan solo si Juan lo dice con esas palabras. La regla de sacarlos del 24/11 fue un malentendido de chat y Juan la volvió a poner.
- **Mostrar siempre en una tabla qué se saca y qué se deja**, y esperar el OK antes de armar el proyecto.
- **Sin clips vacíos de ~1,8 s entre tramos** (la cola de 0,4 + 1,4 s dejaba uno por unión: Juan los borró todos). Pegar los tramos sin pedazos sin habla ni guitarra.
- **Reels más cortos:** Juan los dejó en 73–133 s; el reel 7 pasó de 152 a 89 s. Proponer una duración objetivo antes de armar.
- **Los finales de pura guitarra sin hablar** (el reel 7 perdió 19 s) y las explicaciones largas al final se proponen como «¿lo sacamos?».
- **Cortar entre palabras, con margen, no pegado:** Whisper estira palabras sueltas sobre el silencio («y» de 1,3 s) y quedan restos de muletillas («y», «que», «entonces», «vamos») al borde de cada corte.
- **Subtítulos después del ajuste de Juan:** se rehacen desde su `.fcpxml` de DaVinci (los clips de la secuencia + la transcripción de Whisper), 3 palabras por vez; se guardan junto a su `.fcpxml`, en `CRUDOS/<reel>/paquete_davinci/` (`<nombre>juan.srt`). **`EXPORT/` es solo lo terminado (lo que Juan exporta de DaVinci); el trabajo en marcha va en `CRUDOS/`. Claude no pone nada en `EXPORT/`.** Los subtítulos viejos no valen si Juan cambió los cortes.

## Reglas de subtítulos (Juan, 2026-11-30)
- **Un nombre de acorde va entero en el mismo subtítulo** («La menor», «Sol mayor», «Do séptima», «Re menor siete»): nunca «La» en uno y «menor» en el siguiente. Al armar los grupos de 3 palabras, si un corte cae en medio de un nombre de acorde, se corre el corte para que quede junto (aunque el subtítulo tenga 4 palabras).
- **Criterio general: no partir lo que se entiende junto.** Tampoco se separan: «de/en/a/con/para» de lo que sigue («de do mayor»), el artículo del sustantivo («la tonalidad»), el pronombre del verbo («te voy a», «me vuelve»), número + unidad («tres notas»), y las frases hechas. Un subtítulo no termina en preposición, artículo, pronombre ni «que/y». **Claude aplica este criterio solo, sin pedirle a Juan que apruebe tablas ni listas** (Juan, 2026-11-30: «la menor fricción laboral posible»; el subtítulo ya estaba bastante bien). Si Juan corrige algo, se suma acá.
- **No se pueden comer palabras.** En la tanda de los reels 4–7 faltaron muchos pronombres y preposiciones («te», «para», «que», «y», «en»…): se perdían en los bordes de los cortes y con las palabras que Whisper estira sobre el silencio. **En la próxima tanda, antes de entregar, revisar cada reel contra la transcripción** (que no falte ninguna palabra dentro de los clips) y avisarle a Juan cuántas se cuidaron.
- Sin tocar su texto (solo tiempos con Whisper; `feedback-no-tocar-su-texto…`) y 1 a 3 palabras por vez.

## Componentes y láminas animados (gráficos sobre el video)
Juan los arma **una vez** en EDITOR_IA > **Imágenes** (plantillas "Capa para reel 1:1 / vertical / video 16:9"): cada componente tiene **Animación** (de qué lado entra, tamaño, cuándo empieza y se va) y se guarda con **Guardar componente** (Biblioteca > Componentes; el ID es el nombre: `titulo`, `marquesina`). Una lámina completa se guarda con el marcador de la columna izquierda (por ejemplo "REELS de ACORDES"). En la ficha **Videos** tilda los que quiere para ese video y el pedido sale armado.
- El pedido trae `Usá los componentes: …` / `Usá la lámina: …` y una línea `@id {json}` por cada uno: `{"formato": "reel_11", "comp": {…}}` (componente) o `{"formato": …, "c": [componentes]}` (lámina). Se guardan en `componentes/<id>.json` (se crea al usarlos).
- `herramientas/componer.py <video> <id> --formato F --set campo=valor --desde S`: cambia el texto, arma los cuadros (`render_anim.py`, editor en Chrome sin ventana con `editor.html?renderanim=…`) y los pone sobre el video con ffmpeg. Un comando por componente.
- Formatos: `reel_11` (1:1 con barras; **la barra de abajo es de los subtítulos**), `reel_vertical` (9:16) y `video_169` (curso/YouTube).
- **`herramientas/exportar_componente.py <id>` (2026-11-06): un componente suelto, un comando.** Lo pide el botón **Exportar** del editor (Imágenes) o un componente «Reutilizable» elegido en la ficha Videos. Lee el pedido del portapapeles (`=== COMPONENTE (<id>) ===`), de `componentes/_pedidos/<id>.json` o de `componentes/<id>.json`. **Fijo** (entra sin movimiento y no se va) → PNG; **animado** → `.mov` ProRes 4444 de lo que dura su animación (avisa el peso; arriba de 300 MB pide `--forzar`). Destino: **reutilizable** → `EXPORT/DAVINCI/_reutilizables/<id>.mov|png` y se anota en `componentes/INDICE.md` (lo leen Claude y Juan; **leerlo antes de renderizar algo que parezca repetido**); **proyecto** → `EXPORT/DAVINCI/<proyecto>/graficos/<id>.mov|png` (busca la carpeta por nombre; `PROYECTO_AMBIGUO` si hay varias; la crea si no existe). Si ya existe uno **igual** responde `YA_EXISTE` (no renderiza); si hay uno **parecido** (mismo tipo y texto o mismo ID) responde `PARECIDO` (exit 3): **preguntarle a Juan si es ese**; si dice que no, `--forzar`. `--ver` = solo estimar. Correr con `python` (no `-I`: importa `render_anim`).
- `MEDIDAS_REELS.md`: medidas reales de los reels de Juan (zona de subtítulos, título, CTA, marquesina).

## Dependencias (todo corre en la PC de Juan, sin internet)
- `ffmpeg` y `ffprobe` en el PATH (winget, v9) · `python` del sistema para `video/herramientas/*.py` y `reels/scripts/preparar.py`.
- Transcribir: Python del entorno de Whisper `C:\Users\dell\tools\whisper\.venv\Scripts\python.exe -I reels\scripts\transcribir.py` (modelo `small`; tarda ~1× la duración del video en CPU: correrlo en segundo plano).
- Gráficos: Chrome sin ventana de `remotion\node_modules\.remotion\chrome-headless-shell\…`. Si falta (se borró `node_modules`): `cd remotion && npm install && npx remotion browser ensure`.
- **No usa Kinocut**: los cortes, el volumen y la composición son ffmpeg directo (más simple y repetible). Kinocut (MCP `mcp__kinocut__*` y CLI `kino`) queda disponible para otras cosas que Juan pida (recortes sueltos, miniaturas, etc.).
- El editor de gráficos se prueba con `editor/editor.html?prueba=todo` (ver `editor/CLAUDE.md`).

## Lecciones sobre DaVinci (2026-11-02)
- Los archivos de intercambio deben ser **ASCII**: con tildes en un comentario, el `.edl` no armó nada y no avisó.
- El `.edl` no trae la ruta del video: entra rojo. El **`.fcpxml`** trae la ruta (`file:///…`) y los gráficos como clips conectados: es el entregable.
- Más rápido que renderizar: el paquete de 5 clases toma ~5 min (vs ~25 min de re-codificar cortes y gráficos, y cada ajuste obligaba a re-renderizar).

## Reglas
- **El título (y la etiqueta) que trae una lámina o componente guardado NUNCA es el que va** (regla de Juan, 2026-11-02): es solo un ejemplo del momento en que se guardó. Siempre se pone el título de ESTE video, aprobado por Juan, con `set` en el plan o `--set` en `componer.py`. Lo mismo con cualquier texto de ejemplo guardado.
- **Los reels, igual que los cursos, se entregan como paquete DaVinci sin renderizar videos** (`graficos.py --davinci`; el plan lleva `"paquete"` y `"secuencia": [1080,1080]` para reels 1:1). Solo se renderiza el video si Juan lo pide.
- `CRUDOS/` es solo lectura. Nada de videos ni imágenes a git.
- La ficha pesa una fracción de la transcripción; **Claude no abre el video**.
- **La última toma de cada grupo es la buena** (regla de Juan). 🎸 (sonido sin habla) = tocando: no se corta, y con ritmo de fondo el silencio no sirve para detectar pausas.
- Criterios de curso y uso de métricas: `CRITERIOS.md`.
- No agregar funciones que Juan no pidió; preguntar primero.

## Pendiente
- Texto superior / CTA con las palabras de automatización (REGALO, CHACARERA, MAGIA, ZAMBA) como componente animable. (Subtítulos: ya salen como `.srt` para DaVinci, ver `subtitulos.py`; Juan confirmó (2026-11-03) que el `.srt` UTF-8 importa bien en DaVinci con tildes; falta confirmar el inicio de la línea de tiempo con el `.srt` único del paquete.)
- Que `render_reel.py` use estas animaciones en lugar de las imágenes fijas de título/CTA/marquesina.
- Spec del marcador (botoncitos sobre el video renderizado) y del editor de animaciones del mástil (plan aprobado de esta sesión).

- Silencios finos (plan: `"silencio": {"db":-50,"min":0.9,"cola":0.45,"entrada":0.2}`, valores por defecto) y limpieza automática de repeticiones (`repeticiones.py`; `limpiar`/`conservar` en el plan): se reporta a Juan qué se sacó solo. Muchos clips es aceptable.
