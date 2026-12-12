# Flujo: reels de muestra de un curso para vender la membresía (2026-11-08)

**Decisión de Juan (08/11/2026):** del curso Armonía Aplicada 100 **no se sacan videos de YouTube**; se arman **todos los reels posibles, solo como muestra del curso**, para llevar a la membresía. Este flujo se repite **módulo por módulo** (M1 hecho el 08/11; siguen M2 a M6).

```
Módulo ya montado en el editor  ──►  elegir momentos  ──►  visión (encuadre)  ──►  generar proyecto de reels
        (+ video crudo HD + transcripción)        (tabla)        (cara y manos)         (Editor IA)
                                                                                              │
medir y aprender  ◄──  publicar con OK  ◄──  descripciones  ◄──  Juan ajusta y exporta  ◄─────┘
```

## Pasos
1. **Fuente.** El **proyecto del módulo** (`CRUDOS/<carpeta>/proyecto.json`, ya cortado por Juan: las mejores tomas y sus subtítulos), el **video crudo** en HD y su **transcripción con tiempos por palabra** (`reels/trabajo/<slug>/transcripcion_small.json`). Los vivos y clases 1 a 1 en baja resolución **no** entran en este flujo.
2. **Elegir momentos.** Claude lee los subtítulos del módulo montado y propone **una idea por reel** (30 a 90 s, empieza en una frase, **gancho de curiosidad, no de dolor**, ideas del plan de campaña `CRUDOS/ARMONIA 01/PLAN_CURSO_ARMONIA.md` §7.1), con **título corto** (cajas de color: ≤ 3 líneas cortas) y **título completo** (marcador). Todo en **una tabla** para que Juan lo ajuste.
3. **Visión.** `video/herramientas/analizar_video.py` sobre el crudo (cara y manos, 3 cuadros por segundo) → `reels/trabajo/<slug>/vision.json`. De ahí sale el **encuadre automático** de cada reel (zoom y centro) para que la cara y las manos queden a la vista.
4. **Generar.** Plan en `video/planes/<slug>-editor.json` con `modulo`, `vision`, `ventanas_modulo` (tiempos del módulo montado, **ajustados solos a borde de frase**), `encuadre: "auto"`, `cta`, `marquesina`, correcciones y fusiones de Whisper. `python -I video\herramientas\generar_proyecto.py video\planes\<slug>-editor.json`. Respeta los cortes del módulo (incluye lo que se **toca sin hablar**). Salida: `CRUDOS/<carpeta REELS>/proyecto.json` + `reels/trabajo/<slug>/propuesta-*.md` con el texto de cada reel y **«Para revisar»** (frases con palabras que Whisper suele confundir). **No se dibuja ni se guarda ningún PNG**: los componentes quedan como JSON dentro del proyecto y los PNG salen cuando Juan exporta (`docs/FLUJO_VIDEO_NUEVO.md`).
5. **Juan ajusta en el Editor IA** (textos de los componentes, posición, animación, subtítulos en la lista, zoom, agregar o cambiar componentes), **recién ahí exporta los PNG** y renderiza en DaVinci. Pantalla dividida con manos: aún **no** construida (`docs/PLAN_REELS_CON_VISION.md`).
6. **Descripciones.** `reels/trabajo/<slug>/descripciones-<módulo>.md`: una por reel, en la voz de Juan (`guion/voz/AVATAR.md`), con hashtags a confirmar y **otros ganchos para probar**. Todo **para aprobar**.
7. **Publicar: solo con el OK de Juan, cada vez.** Un reel por vez, programados en Meta Business Suite. Cada uno lleva su **nombre de pieza** (`reel-m1-01`…) y se anota en la tabla de piezas de `METRICAS/campanas/armonia.md`.
8. **Medir y aprender.** Cada semana: exportar el CSV de Business Suite a `METRICAS/datos/` y correr `scripts/meta_importar_csv.py`. Mirar guardados, compartidos y seguimientos por reel. Lo que funcione se anota en `TRABAJO/APRENDER/APRENDIZAJES.md` como tarjeta «probando» (Juan confirma) y se repite con otro gancho.
9. **Siguiente módulo.** Volver al paso 1.

## Reglas de este flujo
- Colores: **solo el naranja y la caja oscura**. Letra de títulos: Montserrat Black con contorno. Voseo. CTA por ahora **REGALO**.
- Nada de datos personales de alumnos (las clases privadas son solo fuente de ideas).
- Un reel = una idea. Cierre con una acción pequeña o con la palabra clave.
- Títulos, CTA y descripciones, siempre **para aprobar**; nada sale a redes sin el OK explícito de Juan.
- Lo que no se pudo probar en DaVinci (zoom, «pop», rebote, marcadores de rango) se confirma con Juan antes de darlo por bueno.
