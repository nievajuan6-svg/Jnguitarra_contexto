---
name: flujo-editor-ia-proyecto
description: "Flujo vigente de videos (desde 2026-11-08): Claude arma el PROYECTO del Editor IA (plantillas editables, estilo vistoso); Juan ajusta, exporta PNG y sigue en DaVinci. Estilo visual, colores, resolución y herramientas de visión"
metadata:
  node_type: memory
  type: project
  originSessionId: e1d90c36-9bd7-44f5-898c-a72ab5799f5f
  modified: 2026-11-08T14:41:34.192Z
---

**Flujo (decidido por Juan el 2026-11-08):** transcribir → Claude propone en UNA tabla → con OK, `video/herramientas/generar_proyecto.py` arma `CRUDOS/<carpeta>/proyecto.json` para el Editor IA (`MARKETING/EDITOR_IA/edicion`) y lo deja **ya dibujado y guardado** → Juan ajusta textos, posición y animación en el Inspector, exporta PNG y renderiza en DaVinci. Claude NO renderiza ni exporta. El paquete DaVinci viejo (`graficos.py --davinci`) solo si lo pide. Reels **verticales** (1080×1920), todos los de un video en un proyecto con marcadores con el título; vivo completo + YouTube en otro proyecto 16:9 (`COMUNIDAD <vivo>` y `_YOUTUBE: <título>`). Detalle: `MARKETING/EDITOR_IA/.claude/commands/video.md` («FLUJO VIGENTE»).

**Why:** con PNG fijos no podía corregir «cositas raras» de los reels; quiere editar texto, posición y animación hasta el último momento antes de DaVinci. Prefiere que se haga todo de una vez, **sin material de prueba** («es doble trabajo»).

**How to apply (estilo):**
- **Colores: solo sus dos de siempre**, el naranja `#FF7A1A` y la caja oscura `#23202A`; el celeste solo más adelante y para cierto tipo de videos. Letra de títulos: **Montserrat Black**, blanca con contorno negro. Voseo siempre. CTA por ahora **REGALO**.
- **Más vistoso, animado y grande (como CapCut):** títulos en cajas de color que entran por los costados, subtítulos grandes con «pop» y una palabra en naranja, zoom suave «respirando». Reels de vivos/pizarrón: título en el negro de arriba, nunca sobre el pizarrón. Comunidad: más estático y simple.
- **Íconos con mano que toca** (poco invasivos, 3 fotogramas), sin frases tipo «Seguime para más». Marcadores con duración para lo que va en blanco y negro (lo resuelve en DaVinci).
- **Resolución:** vivos, clases 1 a 1, cohortes → siempre baja (sin pantalla dividida con manos). Contenido específico de YouTube y reels especiales → HD/4K; **Juan avisa cuáles**, y Claude puede sugerirlos con `analizar_video.py`. Pantalla dividida con gráfico arriba y recortes de manos: **anotada, no construida** (`docs/PLAN_REELS_CON_VISION.md`).
- **Visión instalada** en `C:\Users\dell\tools\vision\` (MediaPipe, OpenCV; Python 3.12 del `uv`). El Python del sistema (3.14) no sirve para eso.
- Validar siempre con maqueta (fotograma real + componentes) antes de avisar, y correr las 3 baterías (`edicion` ?prueba=todo, `editor`, `mastil`); la única falla conocida del editor de video es el `.fcpxml` viejo de Armonía (apunta a `05_EDITOR_IA`).
- Las transcripciones alimentan MOTOR (`MOTOR/datos/transcripciones/` es su casa futura); Juan categoriza las temáticas más adelante.
- Pendiente de confirmar en su DaVinci: fotogramas clave (zoom, «pop», rebote), marcadores de rango, atajo Mayús+↑/↓. Ver [[proyecto-07-metricas]].

- **Excepción a la baja resolución (2026-11-08):** el módulo 1 de Armonía Aplicada está en 1080p con cara y ambas manos a la vista (visión: 93-100 %). Es el material para el layout dividido y los reels con manos; ver `docs/PLAN_REELS_CON_VISION.md`.

- **Reels de curso (2026-11-08):** del curso Armonía Aplicada 100 **no se sacan videos de YouTube**, solo **reels de muestra** (todos los posibles, una idea cada uno) para vender la membresía. Flujo repetible por módulo: `docs/FLUJO_REELS_DE_CURSO.md` y comando `/reels-curso`. Módulo 1 = 14 reels en `CRUDOS/ARMONIA M1 REELS`. Fuente = el módulo ya montado (mejores tomas) + crudo HD; el generador respeta los cortes (incluye lo que toca sin hablar) y encuadra con visión.
