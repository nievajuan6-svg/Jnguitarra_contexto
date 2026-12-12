# Proyecto a futuro: ordenar la empresa (reescrito 2026-11-06)

> **Estado (2026-11-08): la mudanza por áreas se hizo** (MOTOR, PRODUCTO, MARKETING, TECNOLOGIA, METRICAS, SOPORTE, DIRECCION, ADMIN). Qué se movió adónde y lo pendiente: `MUDANZA_2026-11-08.md`. Este documento conserva el plan original con las rutas de antes (por eso nombra `01_NEGOCIO`, `05_EDITOR_IA`, etc.).
Reemplaza la versión del 2026-11-04. **Es solo un plan: no se movió ni borró nada. Se empieza cuando Juan termine el curso que está editando y dé el OK de la Fase 0.**

## Contexto
Juan quiere una empresa de infoproductos funcional y escalable. Hoy cumple todos los roles y la IA asume funciones de a poco; él elige, diseña y orquesta. Está editando un curso: **no se mueve ni se borra nada hasta que lo termine**. Esta sesión solo escribe el documento. Se ejecutará más adelante, fase por fase, con su OK.

Ya decidido: `04_CODIGO/otros/*` → `C:\Users\dell\Desktop\JUAN\PROYECTOS IA` (existe, vacía); lo pesado y terminado → Drive/disco externo. DaVinci: no condiciona el diseño, pero se respeta que hoy está en uso (los videos se tocan al final y con respaldo).

## Entregable de esta sesión (único)
Reemplazar `PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` por este plan (versión final, en español simple). Nada más: ningún movimiento, borrado ni edición de otros archivos. (Las correcciones de referencias muertas del `CLAUDE.md` raíz — `_basura_revisar`, CSV, `_archivo/JNGUITARRA_V1` — quedan anotadas en el documento para Fase 6.)

## Principio rector: carpetas pensadas para herramientas (MCP locales) — agregado el 2026-11-08
**Pedido de Juan, «importantísimo»:** el orden de carpetas tiene que basarse en el desarrollo de herramientas que él pueda usar con Claude, como **servidores MCP locales en su PC**, para trabajar más automatizado. Juan controla todo lo posible y quiere **entender qué pasa en cada momento**.

Qué cambia en el diseño de las carpetas:
- **Cada área es también una herramienta.** Cada área (`METRICAS`, `PRODUCTO`, `MARKETING`, `DIRECCION`…) tiene, además de sus archivos, un lugar fijo para sus herramientas (`<AREA>/herramientas/` o `mcp/`) y una lista de qué preguntas responde (en su `CLAUDE.md`).
- **Datos con forma fija.** Los archivos que una herramienta lee (fichas de campaña, aprendizajes, biblioteca de conceptos, informes) tienen nombre, lugar y formato estables. Si se mueven o cambian de forma, la herramienta se rompe. Por eso se definen antes de construirla.
- **Separar lo que se lee de lo que se edita.** Datos (lo que consultan las herramientas) por un lado; borradores y trabajo en curso por otro.
- **Un registro de herramientas.** Un índice (`DIRECCION/HERRAMIENTAS.md` o similar) con cada MCP, qué hace, qué lee, qué puede cambiar (al principio, nada: solo lectura) y cómo se prueba. Así Juan ve todo lo que Claude puede hacer.
- **Rutas en un solo lugar** (`config.json`, §4): las herramientas no llevan rutas escritas a mano.
- **Primer MCP sugerido** (detalle en `IDEAS_A_FUTURO.md`): métricas + aprendizajes + campañas, solo lectura.

Esto se aplica a las fases 4 y 6 (§7) y al árbol de CLAUDE.md (§3): cada `CLAUDE.md` de área suma la sección «Herramientas de esta área».

## El motor teórico como centro + Obsidian para verlo (agregado el 2026-11-08)
**Pedido de Juan:** que el motor teórico sea **poderoso, con todas sus notas**. Puede ser una sección central de la empresa, o incluso todo el repositorio: «es de donde saldría todo», y los videos lo van alimentando. Juan se está bajando **Obsidian** y va a aprender a usarlo. Todo tiene que quedar ordenado **para Claude y para Obsidian a la vez**.

**Qué es el «motor teórico» en este plan (dos partes que trabajan juntas):**
1. **El motor que calcula:** `04_CODIGO/jnguitarra/APPS/MOTOR_TEORIA` (notas, intervalos, acordes, grados). Da las respuestas exactas; nunca se calcula teoría «de memoria».
2. **La biblioteca que explica:** fichas Markdown con la forma de enseñar de Juan, una por concepto, canción, clase, regla del método y duda frecuente. Cada ficha dice su fuente (libro, clase y minuto, CANON). El CANON sigue siendo la fuente de verdad. Detalle: `07_METRICAS/SISTEMA_QUE_APRENDE.md`.

**De ahí sale todo:** guiones, cursos, evaluaciones y tests, juegos y apps, gráficos del Mástil (plantillas), Mini-Juan, los MCP locales y el contenido. **Lo alimentan:** cada video editado (transcripción → fichas nuevas), los libros, las dudas de los alumnos (sin nombres) y las métricas (qué funcionó).

**Cómo se ordena para que sirva a Claude y a Obsidian:**
- **Archivos `.md` comunes** con propiedades arriba (categoría, nivel, canciones, fuente) y enlaces `[[...]]` entre fichas. Obsidian dibuja las relaciones (vista de grafo); Claude y los MCP leen los mismos archivos.
- **Una carpeta = una bóveda de Obsidian.** Propuesta: empezar con una bóveda **solo de la biblioteca**, liviana y sin videos. Abrir todo `ESCUELA DE GUITARRA` como bóveda es posible, pero hay que excluir videos, `node_modules` y lo pesado (en Obsidian: Configuración → Archivos y enlaces → Archivos excluidos).
- **Lo que se genera, separado de lo que escribe Juan.** Las fichas de notas, intervalos y acordes las genera el motor (se pueden rehacer); las de conceptos y método las aprueba Juan.
- **Imágenes enlazadas, no copiadas** (por ejemplo, las páginas del libro en `05_EDITOR_IA/guion/venta-libro/paginas/`).
- **Lugar en la estructura nueva:** el motor y la biblioteca son el núcleo de `PRODUCTO/` (o un área propia, `MOTOR/`), con su `CLAUDE.md` y sus herramientas (MCP). A decidir al reestructurar.

**Primer paso (piloto):** módulo 1 de Armonía.
- 15–20 fichas de conceptos, canciones y clases.
- Las notas y acordes que aparecen, generados con el motor.
- Juan lo abre en Obsidian y mira el grafo.

**Para aprender Obsidian, lo mínimo** (se explica paso a paso cuando arranque el piloto):
1. «Abrir carpeta como bóveda».
2. Escribir `[[` para enlazar otra ficha.
3. La vista de grafo.
4. Las propiedades de una ficha.
5. Canvas para ordenar un curso a mano.

## 0. Qué dicen las fuentes del mercado de infoproductos (búsqueda del 2026-11-06)
Fuentes: Kajabi (guías oficiales de embudo y analytics), Thinkific (soporte y blog oficial), Kit/ConvertKit (materiales propios), Hormozi (*$100M Leads*, vía resúmenes), Justin Welsh (vía resúmenes), marco AARRR (Dave McClure), guías de UTM/Meta CAPI. **Aviso honesto:** casi todo es blog de proveedores o resúmenes de terceros; los porcentajes (ej. «2–5 % conversión de página de ventas») son orientativos y sin fuente primaria → **medir los propios, no copiar números**. Búsqueda en inglés/EE.UU.; no cubre mercado hispano.

| Lección | Quién | Qué implica para Juan |
|---|---|---|
| El **activo central es la lista de mails** (audiencia propia, no la red social) | Thinkific, Kit | Todo reel/flyer debe llevar a un opt-in; la lista es la prioridad #1 de medición |
| **Imán gratuito → opt-in → 4–6 mails de nutrición → página de venta**; para un curso barato, página de venta directa | Kajabi | Curso gratis de chacarera ya es el imán; falta la secuencia de mails y la ruta clara hacia el pago |
| **Validar antes de producir** (preventa/lista de espera, comprador claro, precio, evidencia real de compra) | Thinkific | Antes de grabar un curso nuevo: página de espera + medir interés |
| **Cuatro vías de captación**: contactos cálidos, fríos, contenido, pauta; **elegir una y hacerla bien**; el contenido orgánico *nutre*, no capta solo | Hormozi | Contenido = canal principal; sumar *cálidos* (ex alumnos de EGC 1–4, comunidad) que es lo más barato y rápido; pauta recién con datos |
| **Un pilar → 3 temas → 5+ piezas por tema**, ritmo semanal fijo; reaprovechar un video en 30 piezas | Welsh, Hormozi | Es lo que ya hace EDITOR_IA (crudo → reels/flyers): formalizarlo en un calendario semanal |
| **Medir por etapas** (Adquisición, Activación, Retención, Ingreso, Referidos); adaptar a compras únicas | AARRR | Embudo de `07_METRICAS` ya va en esa línea |
| **UTM en minúsculas, taxonomía escrita, `{objetivo}-{audiencia}-{fecha}`**; UTM para web (GA4) + Pixel/CAPI para Meta | guías UTM/Meta | Nombres de campaña únicos en reel, link, web y métricas |
| **Membresía: lo crítico son los primeros 30–90 días** (bienvenida con 3 pasos, «primera victoria», encuesta, pausa antes de cancelar) | guías de retención | Diseñar el onboarding de la membresía antes de venderla a escala |
| Escalera de productos: gratis → guía/curso barato → membresía/programa | Kit/Kajabi | Documentar la escalera en `PRODUCTO/` |

## Flujo propuesto (cómo me lo imagino)
**Un ciclo semanal de 5 pasos, siempre el mismo** (lo repetible es lo que escala):
1. **Lunes – Leer (15 min):** reporte de `METRICAS` (qué reel trajo clics/mails/ventas) → anotar **1 aprendizaje** en `DIRECCION/APRENDIZAJES.md`.
2. **Elegir:** 1 pilar de la semana (tema pedagógico) y su pregunta («¿qué quiero comprobar?»).
3. **Producir en lote:** grabar → `/video` → reels + flyers (todo en `MARKETING`, con nombre de campaña `objetivo-audiencia-fecha`).
4. **Publicar con OK de Juan** + link con UTM al imán/curso; el interesado entra a la secuencia de mails.
5. **Viernes – Registrar (10 min):** qué se publicó y qué se espera medir. Fin.
**Embudo único a medir:** reel/post → clic → web → opt-in (mail) → cuenta → compra → primeros 30 días (activación) → retención. Cada paso con 1 número y 1 dueño (un script en `METRICAS/scripts`).
**Prioridades en orden:** (1) lista de mails + secuencia de nutrición; (2) medición con UTM consistentes; (3) un solo canal principal (contenido) + contactos cálidos; (4) validar cada producto nuevo antes de crearlo; (5) onboarding de la membresía; (6) recién después, pauta paga y más automatización.
**Qué automatizar primero (menor riesgo, mayor retorno):** reporte semanal de métricas → mails de bienvenida/postcompra → programación de publicaciones (con OK) → respuestas a preguntas frecuentes. La IA propone, Juan decide.
**Ajuste a la estructura:** `MARKETING` suma `email/` (secuencias e imanes) cuando se cree la primera; `PRODUCTO` suma `escalera.md` (gratis → pago → membresía, con precios) ; `DIRECCION` suma `CALENDARIO_SEMANAL.md` y `NAMING_CAMPANAS.md` (reglas de UTM). Sin carpetas nuevas hasta que haya contenido.

## 1. Estructura de la empresa (organigrama → carpetas)
Una carpeta por área **solo si hoy tiene contenido**; el resto de roles vive como sección en `DIRECCION/MAPA_EMPRESA.md` y se crea carpeta cuando haya trabajo.

| Área | Carpeta | Hoy sale de |
|---|---|---|
| Dirección y estrategia | `DIRECCION/` | modelo, precios, KPIs, `MAPA_EMPRESA.md`, `APRENDIZAJES.md`, `07_METRICAS/PLAN.md` |
| Producto (cursos, catálogo) | `PRODUCTO/` | `01_NEGOCIO/pedagogia`, `cursos-diseno`, cohortes, material de clases |
| Marketing / adquisición | `MARKETING/` | `05_EDITOR_IA` + `06_EDICION` + flyers publicados |
| Tecnología / web | `TECNOLOGIA/` | `04_CODIGO/jnguitarra` (web, apps) |
| Métricas | `METRICAS/` | `07_METRICAS` |
| Soporte / postventa | `SOPORTE/` | alumnos; luego FAQ, testimonios |
| Administración | `ADMIN/` | `01_NEGOCIO/admin` (sensible, no se abre) |
| Descartado | `ARCHIVO/` | con LEEME |

Sistema de ventas mapeado: captación → `MARKETING`; página de producto, checkout y entrega automática → `TECNOLOGIA/web`; fidelización (mails, encuestas, upsell) → `TECNOLOGIA` + `SOPORTE`; todo medido en `METRICAS`; lo aprendido en `DIRECCION/APRENDIZAJES.md` alimenta el próximo guion. `TECNOLOGIA/STACK.md` documenta el stack real (Next.js, Supabase, Mercado Pago, Resend, Bunny, Vercel, GitHub, Drive, Notion, APIs de Meta) y lo evaluado (Skool, Zapier, Gumroad).

## 2. Regla anti-subcarpetas (pedido explícito de Juan)
- **Máximo 3 niveles** bajo cada área; ideal 2. Nada de carpetas que solo contienen otra carpeta ni prefijos `00_`, `04_`.
- Se agrupa por **lo que Juan busca**, no por origen. Ejemplo: `03_CONTENIDO/recursos/04_RECURSOS/00_PIZARRONES` (5 niveles) → `PRODUCTO/pizarrones/`. Material de clases: `PRODUCTO/clases/<curso>/` (pdfs, ejercicios, partituras juntos, nombrados por tema). Biblioteca: `PRODUCTO/biblioteca/{folklore,tango,jazz,teoria}` (lo pesado de terceros sale a Drive).
- Casos concretos detectados para aplanar: `TANGO/TOMAS GONZALEZ/TANGO/Caminito` (7 niveles), `JAZZ/Real Book/Real Books/Imprimir`, `FOLKLORE/Alfonso y Zavala - Album 1/<17 canciones>`, `2da EDICION/MATERIAL EN PDF/Modulo 1/{JPGS,PDFS}`, `cursos-diseno/03_MAPA_CURSOS`, `recursos/04_RECURSOS`, `reels/trabajo/<video>` vs `video/planes` vs `EXPORT/DAVINCI/<video>` (tres árboles por video → un nombre único).
- Duplicados detectados (6 copias de PDFs de ritmo, `Nucleos...-1.xlsx`, SODAYAGUA copia, pares mkv/mp4 ~4,1 GB) se resuelven en la fase de limpieza, siempre con respaldo y OK.

## 3. Árbol de CLAUDE.md (orquestar agentes con pocos tokens)
Principio: **cada nivel dice dónde está lo siguiente en pocas líneas**, así Claude lee 1–3 archivos cortos en vez de buscar en disco.
```
~/.claude/CLAUDE.md              puntero global (≤10 líneas): "la empresa está en <ruta>, leé CLAUDE.md"
ESCUELA DE GUITARRA/CLAUDE.md    MAPA ≤60 líneas: tabla "si pedís X → ir a <ruta> → leer <ficha>", reglas globales, ciclo de ventas
  <AREA>/CLAUDE.md               ≤40 líneas: qué hay, qué se automatiza hoy, qué NO tocar, comandos
    <subproyecto>/CLAUDE.md      solo si tiene código/flujo propio (web, editor, mástil, remotion, apps)
    <carpeta>/LEEME.md           ≤10 líneas en carpetas de contenido grandes (qué es, nombres, cómo agregar)
```
- Reglas: ficha corta con **índice, no historia**; la historia va a bitácora (otra archivo, no se lee salvo que se pida). Cada ficha termina con "Siguiente ficha: …".
- `INDICE.md` generado por script (carpeta → descripción de 1 línea) para búsquedas rápidas sin recorrer disco.
- Comandos reutilizables en `.claude/commands/` por área (ya existe `/video`); a futuro `/metricas`, `/publicar` (con OK), `/reporte-semanal`.
- Skills/agentes: uno por área solo cuando haya tareas repetidas (no por adelantado).
- Bitácoras: una por área, tope ~30 KB, rotación mensual a `ARCHIVO/bitacoras/AAAA-MM.md`; `CLAUDE.md` nunca lleva historial.

## 4. Sistema de scripts reutilizables (aprender de a poco)
- Carpeta `scripts/` **dentro de cada área** donde se usa (`MARKETING/scripts`, `METRICAS/scripts`, `TECNOLOGIA/scripts`), cada script con encabezado de 3 líneas (qué hace, entradas/salidas, cómo correrlo) y registrado en el `LEEME.md` del área. Un script = una tarea.
- **Una sola configuración de rutas** (`config.json`/variable base) para que mover carpetas no rompa scripts (hoy hay 13+18+17 archivos con rutas absolutas).
- Ya existentes y reutilizables: `/video`, `exportar_fcpxml.py`, `render_anim.py`, `fondos/ingresar.py`, `reels/scripts`, `publicar-en-web.mjs`.
- Ruta de aprendizaje (cada paso explicado en simple, marcando confirmado vs a comprobar): (1) correr scripts existentes; (2) leer uno y entender entradas/salidas; (3) pedir a Claude uno chico (p. ej. «resumen semanal de métricas»); (4) encadenar; (5) programar con OK de Juan. Las APIs de Meta se integran en `METRICAS/scripts` (token solo en `.env`, nunca en chat); publicar/responder/anuncios **siempre con OK explícito**.

## 5. Madurez (de menos a más)
1. **Orden y base:** documento, respaldo, limpieza, estructura nueva, árbol de CLAUDE.md, config de rutas.
2. **Medir y repetir:** scripts Meta/web → reporte semanal → `APRENDIZAJES.md` → ideas de guion; mails postcompra.
3. **Automatizar de a poco:** IA propone guiones/piezas desde aprendizajes, programa con OK, responde FAQ, concilia ingresos; evaluar Zapier/Notion/CRM si el volumen lo pide.
4. **Escalar:** más productos y membresía, pauta, alianzas, ayuda humana (las carpetas ya reflejan los roles).

## 6. Protocolo de los videos (regla #1)
CRUDOS solo lectura; respaldo 3-2-1 de CRUDOS (11,5 GB) y EXPORT (4,5 GB) con manifiesto de tamaños/hash antes de cualquier cambio; duplicados mkv/mp4 solo se borran tras respaldo verificado y eligiendo Juan; los videos se mueven al final (junction a comprobar); limpiar solo regenerables (`_cuadros` 1,7 GB, `CacheClip` 540 MB). **Nada se toca mientras Juan edite el curso actual.**

## 7. Fases futuras (cada una con OK; ninguna ahora)
0 Respaldo + commits (05_EDITOR_IA 15+, APPS 85, V2 4) · 1 Limpieza sin riesgo (regenerables, vacías, duplicados; alumnos solo con OK) · 2 Lo terminado y pesado (~2,5 GB) a Drive/externo · 3 `otros/` a PROYECTOS IA (+ borrar node_modules ~825 MB y copia SODAYAGUA tras comparar) · 4 Reestructura por tandas aplanando niveles (web → TECNOLOGIA; negocio/cursos → PRODUCTO/DIRECCION/SOPORTE/ADMIN con reemplazo de rutas e índice de PDFs; contenido → MARKETING al final) · 5 Bitácoras y archivos vivos con tope y rotación · 6 Árbol de CLAUDE.md + scripts + config de rutas, y reemplazo del documento viejo por regla corta de 5 líneas.
Tras cada tanda: probar editor (`editor.html?prueba=todo`), mástil (`mastil.html?prueba=todo`), `/video`, `npm run typecheck && build`; Juan revisa lo visual.

## 8. Desarrollo con IA (PENDIENTE, no escrito)
El catálogo anterior se descartó: mezclaba lo que Juan ya hace (MCP, skills, hooks, mails automáticos de la web, etc.). Siguiente paso, en otra etapa: (1) **auditar lo ya hecho** en el repositorio (qué automatizaciones, skills, MCP, comandos y mails ya existen); (2) **búsqueda externa** solo de lo que falta o no se conoce, con datos puntuales y fuentes reconocidas; (3) lista priorizada de brechas. Hasta entonces esta sección queda vacía.

## Fuentes consultadas
Kajabi (help.kajabi.com, kajabi.com/blog), Thinkific (support.thinkific.com, thinkific.com/blog), Kit (kit.com), resúmenes de Hormozi *$100M Leads* (alexhormozi.wiki) y de Justin Welsh (thinkdmg.com), AARRR (baremetrics.com), retención de membresías (accessally.com, kajabi.com/blog), guías UTM/Meta CAPI. Casi todas son fuentes de proveedores o secundarias: sirven para orientar, no como cifras a copiar.

## Reglas que siguen valiendo
No leer ADMIN/`.env*`/contraseñas; no tocar alumnos, cohortes o grabaciones sin OK; no abrir videos/PDF grandes; no agregar nada no pedido; acciones en redes solo con OK; explicar todo paso a paso.

## Novedades del 2026-11-06 (a tener en cuenta al ordenar)
Detalle en `05_EDITOR_IA/docs/RESUMEN_SESION_2026-11-06.md`.
- **Nuevas carpetas:** `05_EDITOR_IA/guion/voz/` (voz, avatar, temas y dudas de Juan; versionada salvo `corpus/`) y `05_EDITOR_IA/guion/notas gemini/` (401 notas de Meet con **datos de alumnos**: ignorada por git; moverla a un lugar privado, p. ej. `SOPORTE/`, no a una carpeta que suba a GitHub).
- **`CRUDOS/ARMONIA 01/`** tiene guiones, transcripciones, subtítulos finales, `v1`/`v2` del `.fcpxml` y un `.py`: no es solo grabaciones. Al ordenar, sacarlos de `CRUDOS/` sin romper rutas. El `v2.fcpxml` trae **rutas absolutas** al mp4 y a los PNG de `EXPORT/DAVINCI/_reutilizables/`.
- **Rutas absolutas nuevas a revisar:** `exportar_componente.py`, `analizar_voz.py` (`SOLO_JUAN`), `guion/voz/FUENTES.md`, el `.fcpxml` v1 y v2.
- **El proyecto de cada video vivirá en `CRUDOS/<curso>/proyecto.json`** (decisión de Juan para el editor nuevo): tenerlo en cuenta al decidir qué contiene `CRUDOS/`.
- **El editor nuevo (VIDEOS) reemplaza a la ficha Mástil y a la ficha Videos actuales:** no reordenar `mastil/` ni `video/` hasta que se construya (ver `docs/PLAN_EDITOR_IA_V2.md`).
- **El curso de Armonía (módulo 1) es el caso de prueba:** sus archivos no se mueven hasta que Juan lo diga.
- Corregir en `CLAUDE.md` raíz las referencias muertas ya detectadas (`_basura_revisar`, CSV de contraseñas en `01_NEGOCIO`, `_archivo/JNGUITARRA_V1`).

## Novedades del 2026-11-07: medición y campañas (a tener en cuenta al ordenar)
Lo que ya existe y cubre parte de «Medir y repetir» (§5, paso 2) y de `NAMING_CAMPANAS.md` (§ Flujo propuesto):
- **Web (publicado el 07/11, commit `94f0cc1`):**
  - «Informe para Claude» con cruces: canal, puerta, campaña y pieza contra cuenta, curso, venta y compra; gente nueva; números para revisar.
  - **`utm_content`** = la pieza dentro de la campaña, con el campo «Pieza» en Marketing → Links para redes.
  - Links de la campaña `armonia` (→ `/armonia`) y del libro en historias y reels.
- **Regla «todo link medido»** (`JNGUITARRA_V2/docs/reglas/metricas.md` + prueba `linksMedidos.test.ts`): todo botón nuevo lleva `data-analitica`. Quedan 134 botones viejos (panel del alumno y comunidad) por marcar.
- **Nombres de campaña (reemplaza la idea `objetivo-audiencia-fecha`):** `utm_campaign` = la campaña (la misma clave que en Sprint → Campañas, máximo 3 activas). `utm_content` = la pieza (`reel-01`, `historia-gancho3`, `g1`, `c3`). Fuente y medio salen del generador de links.
- **Campañas de cero en preparación** (Juan, 07/11), con una ficha por campaña en `07_METRICAS/campanas/` (`LEEME.md` + `_plantilla.md`):
  - Armonía Aplicada, con palabra clave nueva.
  - Libro, con ganchos y cierres a probar; guion en `05_EDITOR_IA/guion/venta-libro/`, en pausa.
  - Chacarera → membresía.
  - Además Juan regraba el mini-curso del regalo: anotar la fecha para comparar antes y después.
- **Meta:** el orden para conectar la API (token → diagnóstico → descarga → unión con la web → informe semanal combinado) está en `07_METRICAS/PLAN.md` → «Actualización 2026-11-07».
- **Sistema que aprende (bases del 07/11, sin construir):** `07_METRICAS/SISTEMA_QUE_APRENDE.md` (ciclo, 5 piezas, reglas, fases e ideas) y `07_METRICAS/APRENDIZAJES.md` (tarjetas con su prueba, es el `DIRECCION/APRENDIZAJES.md` del §Flujo). La biblioteca de conceptos (una ficha por concepto, desde clases y libros) va a necesitar su lugar en la estructura nueva, probablemente en `PRODUCTO/`.
- **Al reestructurar:** `07_METRICAS/campanas/` pasa a `METRICAS/campanas/`. Las fichas de campaña son el puente entre `MARKETING` (guiones y piezas) y `METRICAS` (resultados) y alimentan `DIRECCION/APRENDIZAJES.md`.

