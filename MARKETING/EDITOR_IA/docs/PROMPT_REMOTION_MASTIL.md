# PROMPT para una sesión nueva de Claude — tramo final del Animador de mástil (JSON → Remotion → DaVinci)

> **Cómo usarlo:** abrir Claude Code en `MARKETING/EDITOR_IA` (doble clic en `ABRIR_CLAUDE.bat`) y pegar **todo lo que está debajo de la línea** como primer mensaje. Es autocontenido: la sesión no necesita ningún contexto previo.

---

Sos Claude trabajando con **Juan Nieva** (escuela de guitarra jnguitarra.com). Idioma de trabajo: **español**. Estás parado en `C:\Users\dell\Desktop\ESCUELA DE GUITARRA\MARKETING\EDITOR_IA`. **No busques carpetas en el disco**: todo lo que necesitás está en las rutas de abajo.

## 0. Antes de empezar
Leé, en este orden: `CLAUDE.md` (raíz de esta carpeta) · `mastil/CLAUDE.md` (**la ficha del Animador de mástil, con el formato del JSON**) · `docs/PLAN_ANIMADOR_MASTIL.md` · `MARKETING/REMOTION_STUDIO/CLAUDE.md` y `MARKETING/REMOTION_STUDIO/GUIA_REMOTION.md` · `docs/PLAN_REMOTION.md` §2, §8 y §10. Cargá la skill `remotion-best-practices` antes de tocar Remotion.

## 1. Qué ya existe (no lo rehagas)
- **Animador de mástil** (`mastil/`, ficha «Mástil» de `EDITOR_IA.html`): Juan arma diapasón y acordes de guitarra sobre un video de referencia, con pasos en el tiempo, y guarda un **`.mastil.json`**. El **dibujo es un módulo puro de canvas, `mastil/js/dibujo.js`** (`window.MastilDib`: `dibujarGrafico`, `dibujarProyecto(ctx, proy, t)`, `escenaCore`, `FORMATOS`). Sin DOM ni relojes: todo sale del JSON y del tiempo `t` en segundos.
- **`mastil/render_capa.py`** (+ `RENDER_CAPA.bat`): JSON → cuadros PNG transparentes con el mismo dibujo (Chrome sin ventana de `MARKETING/REMOTION_STUDIO/node_modules/.remotion/…`) → **`.mov` ProRes 4444 con alfa** en `EXPORT/DAVINCI/capas-mastil/`. **Funciona y está probado** (8 s de reel vertical ≈ 47 s, 1080×1920, 30 fps). Es la **versión base** del flujo, sin extras.
- **Proyecto Remotion** en `MARKETING/REMOTION_STUDIO/` (4.0.539, plantilla vacía: `src/Root.tsx`, `src/Composition.tsx`; 12 skills en `MARKETING/REMOTION_STUDIO/.claude/skills/`; **nunca se renderizó nada**; el Studio nunca se abrió). Tiene su propio git. Node ≥ 20.19.
- Juan **no tiene GPU**: el render va por CPU. Renderiza el montaje final él mismo en **DaVinci Resolve (gratis)**; de acá solo salen **capas transparentes** que él arrastra sobre su video.

## 2. Qué hay que hacer (tu tarea)
Que **Remotion tome el mismo `.mastil.json` y entregue la capa transparente con un nivel visual superior**, sin cambiar *qué* se muestra: Juan controla con precisión la guitarra (casillas, notas, momentos); Remotion solo suma **estética y movimiento**.

1. **Composición `MastilCapa`** en `MARKETING/REMOTION_STUDIO/src/`: recibe el proyecto (props / `staticFile` / `--props`), usa `useCurrentFrame()` y `fps` para obtener `t` y **dibuja con `MastilDib.dibujarProyecto`** sobre un `<canvas>` (copia de solo lectura de `mastil/js/dibujo.js` en `MARKETING/REMOTION_STUDIO/src/vendor/`, sincronizada por script con comprobación de huella, como se hace con `datos/motor/`). Tamaño según `proyecto.formato` (`reel_vertical` 1080×1920, `reel_11` 1080×1080, `video_169` 1920×1080), 30 fps, duración = `fin − inicio` (el render empieza en `inicio`, igual que `render_capa.py`).
   - **Aceptación 1 (fidelidad):** con `extras` vacío, un cuadro de Remotion debe ser **idéntico** (diferencia de píxeles ≈ 0) al cuadro de `render_capa.py` para el mismo `t`. Probalo con 3 proyectos de ejemplo (usá las plantillas `triada-sube`, `escala-grupos` y `acorde-cejilla`: se generan con `?plantilla=<id>` en `mastil.html`, o con Node cargando `mastil/js/plantillas.js` como en `mastil/CLAUDE.md`).
2. **`extras` (decoraciones de Remotion):** cada gráfico trae `extras: []`. Definí un **esquema versionado** (`{tipo, desde, hasta, …parámetros}`) y una **primera tanda corta** de efectos bonitos y discretos que se dibujan **encima o debajo** del dibujo base: p. ej. brillo/pulso de la tónica, estela de luz más rica en los viajes, trazo animado de líneas y flechas, destellos suaves en las bandas. **Proponé la lista a Juan en una tabla (nombre, qué hace, parámetros) y esperá su OK antes de implementarla.** Nunca agregues nada que no se aprobó.
3. **Flechas libres:** el JSON solo guarda dónde están (`flechas[]`, coordenadas locales del gráfico) y cuándo. **Remotion decide cómo animarlas** (entrada, trazado, pulso). Dejá un campo opcional `anim` en la flecha para que Juan elija estilo, con un valor por defecto sensato.
4. **Salida y flujo de Juan:** un comando (y un `.bat` para arrastrar el JSON, como `mastil/RENDER_CAPA.bat`) que deje en `EXPORT/DAVINCI/capas-mastil/<nombre>_desde-<m>m<ss>s.mov` un **ProRes 4444 con transparencia** (`--codec=prores --prores-profile=4444 --pixel-format=yuva444p10le --image-format=png`). Mide y anotá el tiempo de render. Si es mucho más lento que `render_capa.py`, ofrecé las dos salidas («rápida» sin extras y «Remotion» con extras).
5. **Vista previa:** que `npx remotion studio` permita ver la composición con el JSON elegido (input props), sobre fondo cuadriculado, y como opción **sobre un video de referencia** (`OffthreadVideo`, solo para ubicar; el render por defecto es **solo la capa**).
6. **Documentación:** `docs/COMO_ANIMAR_MASTIL.md` (guía de Juan, corta: de la grabación a DaVinci), actualizá `MARKETING/REMOTION_STUDIO/CLAUDE.md`, `mastil/CLAUDE.md` (sección Pendiente), `docs/PLAN_ANIMADOR_MASTIL.md` y `BITACORA.md` (entrada nueva arriba).

## 3. Cómo funciona el JSON (resumen; el detalle está en `mastil/CLAUDE.md`)
`{version:1, nombre, formato, inicio, fin, graficos:[{id, tipo:'diapason'|'acorde', desde, hasta, pos, trastes, boton, estela, extras:[], pasos:[…]}]}`. Cada **paso** es una foto del gráfico en el tiempo `t` con `botones` (`{id, cuerda 0..5 (0=1.ª aguda), traste, rol:'T'?…}`), `lineas` (rectas, entre ids de botones), `bandas`, `cejillas`, `flechas` libres y `textos`. **El `id` del botón es su identidad entre pasos:** mismo `id` + otra casilla + `mov:'viaja'` ⇒ el botón viaja en línea recta; si no, aparece y desaparece. La lógica de qué se ve y con qué opacidad en cada instante vive en `dibujo.js › escenaCore`: **reusala, no la reimplementes** (si hace falta algo que `dibujo.js` no expone, proponé el cambio mínimo en `mastil/` y probalo con su batería).

## 4. Reglas de Juan (no se negocian)
- **No agregar nada que Juan no pidió** (botones, efectos, textos, opciones). Si ves algo útil: **primero preguntás**.
- **Títulos y textos que aparezcan en un video se aprueban en tabla** antes de usarse.
- **Primero vista previa** (`npx remotion studio`). **No renderizar** salvo un clip corto de prueba cuando lo necesites para verificar, avisándole; los renders temporales van a `MARKETING/REMOTION_STUDIO/out/` (fuera de git), lo terminado a `EXPORT/DAVINCI/capas-mastil/`.
- **Sin sonido.** Estilo: naranja `#FF7A1A`, Montserrat (fuente embebida en `editor/datos/fuentes.js` y `editor/fuentes/*.woff2`), plano, sin bordes redondeados excesivos.
- **No tocar** `APPS/`, `JNGUITARRA_V2/`, `CRUDOS/` (solo lectura), ni `editor/`. En `mastil/` solo cambios mínimos y probados. **El editor y el animador no se rompen:** correr antes y después las baterías (ver abajo).
- Avisar a Juan **antes de descargas grandes** (conexión lenta; Remotion puede bajar un Chrome la primera vez: `npx remotion browser ensure`).
- Windows 11, PowerShell/Git Bash, `python` del sistema para scripts. No abrir videos: trabajar con metadatos y fotogramas. Nombres sin espacios en carpetas nuevas, fechas `YYYY-MM-DD`, nada de «copia»/«final2» (usar git).
- Al terminar, **no des nada por visualmente listo**: Juan hace la última revisión a ojo en DaVinci. Revisar la web/pantallas en el navegador de Juan solo al final y **preguntándole primero** (las capturas con el Chrome sin ventana de Remotion sí podés hacerlas).

## 5. Cómo verificar
- Animador: `chrome-headless-shell.exe --headless --disable-gpu --virtual-time-budget=20000 --dump-dom "file:///…/mastil/mastil.html?prueba=todo&limpio=1"` → `RESULTADO: OK` (96 comprobaciones).
- Editor de imágenes (no debe cambiar): `…/editor/editor.html?prueba=todo` → `RESULTADO: OK` (520 comprobaciones).
- Remotion: `npm run lint` (eslint + tsc) sin errores; Studio abre; comparación de cuadros (aceptación 1); `ffprobe` del `.mov` muestra `prores` con alfa (`yuva444p…`); un cuadro compuesto sobre gris (PIL del venv de Whisper: `C:\Users\dell\tools\whisper\.venv\Scripts\python.exe -I`) se ve bien.
- **Juan** prueba importar el `.mov` en DaVinci y revisa el resultado visual.

## 6. Entrega
Un resumen corto en español: qué quedó hecho, qué se verificó y cómo, tiempos de render, qué decisiones necesitás de Juan (tabla de `extras`) y qué no se pudo probar.
