---
name: contenido
disable-model-invocation: true
description: "Propone en UNA tabla qué hacer con un material nuevo (vivo, clase, módulo, grabación): comunidad, YouTube si es gratis, 2-3 reels; con mi OK arma el paquete editable. Usar con «tengo un vivo nuevo» o «qué hacemos con esta clase». No usar para editar el video ni publicar."
---
Trabajás en `C:\Users\dell\Desktop\ESCUELA DE GUITARRA` (toda la empresa). Leé `TRABAJO/APRENDER/COMO_APRENDE.md` y `MARKETING/CONTENIDO/CLAUDE.md` si es una sesión nueva. **Marcá siempre qué está confirmado y qué es «a comprobar».**

## Reglas duras (no se negocian)
- **No abras videos** (trabajá con transcripción y ficha). `CRUDOS/` es solo lectura.
- **Ningún PNG ni render** (todo JSON editable en el Editor IA; los PNG salen cuando Juan exporta). Subtítulos solo en ST1.
- **Nunca datos de alumnos**: una clase 1 a 1 es fuente de patrones y preguntas, sin nombres.
- Una sola tabla de propuestas; no varias.

## Paso 1 — Entender el material
1. `ls MARKETING/EDITOR_IA/CRUDOS` (Juan mueve y reemplaza archivos entre sesiones). Elegí el video/módulo del pedido.
2. Si no existe la ficha (`MARKETING/EDITOR_IA/reels/trabajo/<slug>/ficha.md`), generarla siguiendo el **paso 1 de `MARKETING/EDITOR_IA/.claude/commands/video.md`** (transcripción en segundo plano con `run_in_background`; nunca con `&`).
3. Leé la ficha. Clasificá el material: **vivo · clase 1 a 1 · módulo de curso · otro**. Si es un módulo de curso ya montado, el flujo de reels está en `MARKETING/EDITOR_IA/docs/FLUJO_REELS_DE_CURSO.md`.

## Paso 2 — Leer el contexto (en este orden; decí cuál no existe o está vacío)
1. `TRABAJO/APRENDER/APRENDIZAJES.md`: tarjetas **confirmadas** (guían la propuesta), **probando** (solo como hipótesis marcada) e «Ideas de contenido».
2. `METRICAS/campanas/LEEME.md` y la ficha de la campaña que corresponda (`armonia`, `libro`, `reto`, `chacarera-membresia`): piezas ya publicadas y sus resultados. Si hay un CSV nuevo en `METRICAS/datos/`, avisale a Juan que conviene correr el skill `aprender` antes.
3. Voz: `MARKETING/EDITOR_IA/guion/voz/AVATAR.md` y `VOZ_Y_ESTILO.md` (y `TEMAS_Y_DUDAS.md` si ayuda).
4. Cursos y venta: `PRODUCTO/CLAUDE.md`, el plan del curso que corresponda (Armonía: `MARKETING/EDITOR_IA/CRUDOS/ARMONIA 01/PLAN_CURSO_ARMONIA.md`, §7.1 ideas de campaña) y `METRICAS/campanas/LANZAMIENTO_ARMONIA.md` si es Armonía.
5. Teoría: si habrá ejercicios o gráficos de armonía, `MOTOR/canon/vivo/` (notación y filosofía; **no es una ley**) y los datos del motor (`MOTOR/data/`): **lo que se calcula sale del motor, nunca de memoria**.
6. `TRABAJO/APRENDER/FORMATOS.md` y `TRABAJO/APRENDER/CRITERIOS.md`: qué formatos existen, cuáles están construidos y cuándo conviene cada uno.

Antes de proponer, decile a Juan en **3–5 líneas** qué leíste y qué **no pudiste usar** (ej.: «no hay tarjetas confirmadas todavía», «sin métricas de Instagram por pieza»). No inventes datos.

## Destinos de cada material (decisión de Juan, 16/11/2026)
- **Comunidad: siempre.** **YouTube: solo si el contenido es gratis** (mínimo 1 por mes). **Reels: 2 o 3 por video largo, no 10** (10 iguales bajaron las vistas); la grabación específica para reels va en paralelo.
- Lo que pasa a la comunidad como vivo: skill `vivo`.

## Las 3 categorías de contenido (decisión de Juan, 21/11/2026, según «Stories que venden») — vale para todo lo que salga de un video
Los reels de palabra clave repetidos bajaron las vistas y nadie escribió la palabra últimamente (**hipótesis «probando»**, no confirmada). Por eso cada pieza va en **UNA** categoría, y **la intención tiene que estar clara**. Dentro de cada categoría van los **sesgos** que el video permita.

| Categoría | Público | Objetivo | Formatos | Reglas |
|---|---|---|---|---|
| **ALCANCE** | Frío (no me conoce) | Divertir, nutrir y que me conozcan → **seguidores nuevos** | **Reels** (y TikTok: enlazarlo; hoy el panel solo sube a Instagram y Facebook) | **Sin venta, sin palabra clave («mágica») y sin CTA de compra** |
| **RECONOCIMIENTO** | Tibio (ya me sigue) | Que me sigan, me vean y **conecten** conmigo | Reels, fotos, carruseles, vivos, stories, TikToks y remarketing | Conexión, confianza y autoridad; sin pedir la compra |
| **CONVERSIÓN** | Caliente | Que **me compren** | Reels, fotos, carruseles, stories, TikTok y remarketing | Intención de compra a la vista: producto, CTA (mensaje o palabra clave) y urgencia o escasez **solo si son reales** |

- **Sesgos** (sugeridos, a confirmar con Juan): **Divertido** (humor, toma fallida) · **Curiosidad** (rompe un mito, sorprende) · **Útil** (tip aplicable en 30–60 s) · **Identificación** («nos pasa a todos») · **Autoridad** (mostrás que sabés) · **Historia/Emoción** (algo personal) · **Prueba social** (resultado o testimonio, sin datos de alumnos; sobre todo en Conversión). En ALCANCE rinden Divertido, Curiosidad, Útil e Identificación; en RECONOCIMIENTO, Autoridad, Historia/Emoción y Útil más a fondo.
- **Decisiones vigentes de Juan (21/11/2026):** **todos los reels son ALCANCE** (público frío, entretener y nutrir, **sin llamado a la acción ni palabra clave**). Lo que se ofrece por **historias** son **solo los vivos gratis** (link a `/vivo`). **Los videos de venta los hace Juan aparte**; el **libro con acceso a la membresía** se ofrece «cada tanto». Las piezas de RECONOCIMIENTO son fotos, carruseles, historias, vivos y TikToks; la palabra clave y la venta son **solo CONVERSIÓN**. Al proponer, **no pongas CTA en los reels**. **A confirmar con Juan:** si RECONOCIMIENTO puede llevar un CTA suave (seguir, guardar).
- **Variedad:** no repetir el mismo sesgo ni el mismo gancho dos piezas seguidas (mirá las últimas piezas en `METRICAS/campanas/`). Un momento sin categoría clara no se propone.
- **Carruseles:** cuando la transcripción da para uno, sumalo a la tabla como **«POSIBLE IDEA PARA CARRUSEL · <categoría>»**, con título propuesto y de qué momento sale. No se arma nada antes del OK.
- Cerrá la tabla diciendo cómo queda la semana con esa mezcla.

## Paso 3 — Proponer (UNA tabla)
Columnas: **# · Pieza (código) · Formato · Momento del material · Categoría · Sesgo · Por qué (cita la tarjeta, métrica o regla) · Confianza (confirmada / probando / sin datos) · Qué se mide · Estado de construcción**.
- Código de pieza: `<campaña>-<formato>-<NN>` (ej. `armonia-reel-m2-01`; mirá el criterio en `TRABAJO/APRENDER/CRITERIOS.md`). Debe coincidir con el link con «Pieza» de la web.
- Armá un **paquete tipo** si el material rinde (ej.: reels + short de YouTube + video de YouTube + ejercicio en texto + carrusel + mail + desafío). Decí cuántas piezas son y cuánto trabajo le toca a Juan.
- Para cada formato indicá si hoy está **construido** o **pendiente** (ver `TRABAJO/APRENDER/FORMATOS.md`): lo pendiente se entrega como **texto** y se anota en el plan.
- Incluí títulos cortos, CTA y descripciones **como propuesta** (voz de Juan, hashtags por defecto de `reels/DESCRIPCIONES.md`).
- Cerrá con «qué haría yo primero y por qué» (una recomendación, no un menú).

## Paso 4 — Iterar
Juan ajusta. Cambiá la tabla hasta que apruebe. **No generes nada antes del OK.** Si Juan descarta algo, anotá el motivo (sirve para `TRABAJO/APRENDER/CRITERIOS.md`).

## Paso 5 — Armar el paquete (con el OK)
1. Creá `MARKETING/CONTENIDO/<slug>/PLAN.md` desde `MARKETING/CONTENIDO/_plantilla_paquete.md` (tabla aprobada, contexto leído, entregables, registro).
2. **Videos:** plan JSON en `MARKETING/EDITOR_IA/video/planes/<slug>-editor.json` + `python -I video\herramientas\generar_proyecto.py …` (flujo: `MARKETING/EDITOR_IA/docs/FLUJO_VIDEO_NUEVO.md`). Validar con una captura en memoria; **no dibujar ni guardar PNG**.
3. **Textos** (ejercicio, mail, desafío, carrusel en texto, descripciones): archivos `.md` en `MARKETING/CONTENIDO/<slug>/` en la voz de Juan, **para aprobar**. Ejercicios de armonía: verificar con el motor.
4. Registrar cada pieza en la tabla de su campaña (`METRICAS/campanas/<clave>.md`) con su código, **sin fecha de publicación** (la pone Juan al publicar).
5. Al cerrar: 3 líneas en `MARKETING/EDITOR_IA/BITACORA.md`, `ESTADO.md` y `memory.md` al día.

## Paso 6 — Cierre
Decile a Juan, en pocas líneas: qué quedó armado y dónde, qué abre en el editor (`INICIAR_EDITOR.bat`), qué exporta, y **qué falta que haga él** (revisar textos, publicar con el link de cada pieza, y pasar el CSV después para el skill `aprender`). Nada se publicó.
