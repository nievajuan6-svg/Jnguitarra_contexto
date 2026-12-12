# Flujo para un video nuevo: de la grabación al Editor IA (2026-11-08)

**Lo que dice Juan:** «Tengo un video largo listo, para reels»; Claude lo mira, propone qué sirve para qué, se itera, y todo queda **armado en el Editor IA** para que Juan cambie textos, edite componentes, agregue gráficos y **recién ahí exporte** los PNG para DaVinci. **No hace falta tocar código**: Claude solo escribe un plan (un JSON) y corre el generador.

```
video en CRUDOS ──► Claude transcribe y lee ──► TABLA de propuestas ──► Juan ajusta/aprueba ──► Claude genera
                                                (qué sirve para qué)                              proyecto.json
                                                                                                       │
DaVinci (animaciones, sonido, color) ◄── EXPORTAR (acá se dibujan los PNG) ◄── Juan edita en Editor IA ◄┘
```

## 1. Claude: mirar y proponer (sin tocar el video)
1. `ls CRUDOS` y elegir el video. Transcribir y armar la ficha (`/video`, paso 1: segundo plano, `reels/scripts/transcribir.py` + `preparar.py`). **Nunca abrir el video**: se trabaja con la ficha de texto.
2. Leer la ficha y proponer **en UNA tabla** (Juan la ajusta): por cada idea, **para qué sirve**:
   - **Reel** (30–90 s, un gancho de curiosidad, una idea).
   - **YouTube** (video largo con capítulos) · **Comunidad** (vivo completo) · **Reto**, regalo, clase de muestra u **otra cosa** (decirlo y por qué).
   - Título corto (≤ 3 líneas cortas, cajas de color), título completo (marcador), CTA y descripción: **todo para aprobar**.
3. Iterar con Juan hasta que quede aprobada. **No generar nada antes del OK.**

## 2. Claude: armar el proyecto (todo JSON, ningún PNG)
- Escribir `video/planes/<slug>-editor.json` (formato en `.claude/commands/video.md`) y correr `python -I video\herramientas\generar_proyecto.py video\planes\<slug>-editor.json`. Salida: `CRUDOS/<carpeta>/proyecto.json` (un proyecto con todos los reels separados por marcadores; otro con la versión larga: `COMUNIDAD <vivo>` y `_YOUTUBE`). **No pisa un proyecto existente** (es de Juan) salvo `--forzar`.
- **Qué lleva el proyecto:** cortes y zoom suave del video; **subtítulos solo en el canal ST1 (texto editable)**; componentes **como JSON** dentro de cada clip (título en cajas, CTA, **marca de agua** `JNGuitarra.com`, acciones de video). **Claude no renderiza ni guarda imágenes.** No usar `subtitulos_animados`.
- **Validar antes de avisar:** abrir `edicion.html?prueba=captura&abrir=CRUDOS/<carpeta>/proyecto.json&t=<seg>` en el Chrome sin ventana y mirar un fotograma (los componentes se dibujan solo en memoria; no guarda nada). Ojo: las capturas con `&area=` guardan el área en `edicion/_datos/entorno.json`; no usarlas con el servidor real sin restaurar.
- Cerrar con 3 líneas en `BITACORA.md` y `ESTADO.md` al día.

## 3. Juan: editar en el Editor IA (`INICIAR_EDITOR.bat`)
- **Archivo > Abrir** el proyecto. Los componentes se ven al instante (se dibujan en memoria desde su JSON).
- Tocar un componente en la línea de tiempo: **el Inspector (panel derecho) abre directo en «Componente»** con sus textos; tamaño y animación en las pestañas Video y Animación (más lenta / más rápida, en bloque si elegís varios).
- **Panel Componentes (izquierda):** todos los componentes del editor de imágenes, más los de fábrica (marcas de agua, títulos). **«＋» agrega** uno nuevo en el cabezal y **«⇄» reemplaza** el elegido en el mismo lugar.
- Subtítulos: panel Subtítulos (texto plano editable). Zoom de cámara: Inspector > Video > Zoom suave (y Video > «Quitar el zoom»). Gráficos de acordes: pantalla **Gráficos** (solo acordes); el resto (títulos, componentes) va en **Videos**.
- Botón de la pantalla vertical en el Visor: imagen de reel grande a la derecha.

## 4. Juan: exportar (recién acá se dibujan los PNG)
- **Archivo > Exportar a DaVinci en PNG / en .MOV**: el editor dibuja un PNG por cada componente distinto, arma el `.fcpxml` y los gráficos en `…/paquete_davinci/`. En DaVinci: Archivo > Importar > Línea de tiempo > `.fcpxml`; subtítulos aparte (`.srt`). Las animaciones viajan como fotogramas clave del PNG (lo que no se pudo confirmar en DaVinci está en `edicion/CLAUDE.md`).

## Reglas
- **Ningún PNG antes de Exportar.** Si aparecen PNG de componentes en `CRUDOS/<carpeta>/graficos/`, es un error.
- Todo texto para publicar (títulos, CTA, descripciones) en tabla y con OK de Juan; nada sale a redes sin su OK.
- No agregar cosas que Juan no pidió; si algo parece útil, se pregunta.
- Un componente nuevo sale en una línea de `Me.FABRICA` (`edicion/js/medios.js`) o, si es un diseño nuevo, en `editor/js/bloques.js` (aparece solo en el catálogo).
