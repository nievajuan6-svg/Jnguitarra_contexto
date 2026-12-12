---
tipo: plan
area: direccion
estado: vigente
actualizado: 2026-11-08
---
# Plan: el cerebro de contenido (qué falta construir para que este flujo ande)

**Pedido de Juan (2026-11-08):** grabo algo (vivo, clase 1 a 1, módulo nuevo) → se lo paso a Claude → Claude **lee mis métricas, cómo armo y vendo los cursos, cómo hablo y mi motor de teoría** → me da **sugerencias que van mejorando** (qué hacer con ese material, para qué sirve, qué paquete rinde) → iteramos → me entrega **la batería de contenido ya armada, todo JSON editable en el Editor IA** → exporto lo que me parezca, paso por DaVinci y publico yo. Todo se trabaja con **todo el repositorio junto** y se ve en **Obsidian**.

Puerta de entrada: [CEREBRO](../TRABAJO/APRENDER/COMO_APRENDE.md) · Comandos: `.claude/commands/contenido.md` y `aprender.md` · Catálogo y criterios: [MARKETING/CONTENIDO/FORMATOS](../TRABAJO/APRENDER/FORMATOS.md) · [MARKETING/CONTENIDO/CRITERIOS](../TRABAJO/APRENDER/CRITERIOS.md).

## 1. Qué es y qué NO es (para no esperar de más)
- **Es:** una capa de **orden y procedimiento** sobre lo que ya existe (métricas, voz, cursos, motor, Editor IA). Un comando de entrada que lee todo en orden, un catálogo de formatos, criterios que citan la prueba, un paquete por material y un ciclo que aprende de los resultados.
- **No es:** una IA que aprende sola. Claude **no recuerda entre sesiones**: lo que «sabe» es lo que queda **escrito**. Mejora solo si se completa el ciclo: publicar con código de pieza → pasar los datos → confirmar tarjetas.
- **No es** reescribir el repositorio: es sumar un índice, cabeceras y comandos, y marcar lo viejo como histórico (nada se borra).

## 2. Lo que ya existe y se aprovecha (no se tira nada)
| Pieza del cerebro | Ya existe | Dónde |
|---|---|---|
| Memoria de lo aprendido | Plantilla de tarjetas (probando/confirmado/descartado), 2 tarjetas «probando» | [METRICAS/APRENDIZAJES](../TRABAJO/APRENDER/APRENDIZAJES.md) |
| Diseño del ciclo | Plan del «sistema que aprende» (5 piezas, fases) | [METRICAS/SISTEMA_QUE_APRENDE](../TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md) |
| Resultados por pieza | Fichas de campaña con tabla de piezas; link con «Pieza» en la web (`utm_content`) | [METRICAS/campanas/LEEME](../METRICAS/campanas/LEEME.md) |
| Entrada de datos | Conexión con Meta (lectura) + importador de CSV | `METRICAS/scripts/` · [METRICAS/CONEXION_META_2026-11-08](../METRICAS/CONEXION_META_2026-11-08.md) |
| Cómo habla Juan | Avatar, voz y estilo, temas y dudas, análisis | `MARKETING/EDITOR_IA/guion/voz/` |
| Cursos y venta | Diseño de cursos, plan de Armonía, lanzamiento, escalera | [PRODUCTO/CLAUDE](../PRODUCTO/CLAUDE.md) · [METRICAS/campanas/LANZAMIENTO_ARMONIA](../METRICAS/campanas/LANZAMIENTO_ARMONIA.md) |
| Teoría exacta | Motor (`data/`), CANON, biblioteca (Obsidian) | [MOTOR/CLAUDE](../MOTOR/CLAUDE.md) |
| Armar el video editable | Generador de proyectos + Editor IA + flujos de reels/YouTube/comunidad | [MARKETING/EDITOR_IA/docs/FLUJO_VIDEO_NUEVO](../MARKETING/EDITOR_IA/docs/FLUJO_VIDEO_NUEVO.md) |

## 3. Qué se construyó hoy (v0, 2026-11-08)
- [x] [CEREBRO](../TRABAJO/APRENDER/COMO_APRENDE.md): índice y orden de lectura (también página de inicio de Obsidian).
- [x] `/contenido`: procedimiento completo (entender → leer contexto → proponer en una tabla → iterar → armar → cerrar).
- [x] `/aprender`: resultados → fichas de campaña → tarjetas propuestas.
- [x] [MARKETING/CONTENIDO/CLAUDE](../MARKETING/CONTENIDO/CLAUDE.md), [MARKETING/CONTENIDO/FORMATOS](../TRABAJO/APRENDER/FORMATOS.md), [MARKETING/CONTENIDO/CRITERIOS](../TRABAJO/APRENDER/CRITERIOS.md), [MARKETING/CONTENIDO/_plantilla_paquete](../MARKETING/CONTENIDO/_plantilla_paquete.md).
- [x] Config de Obsidian para la bóveda de toda la empresa (`.obsidian/app.json`, con exclusiones).
- [x] Enlaces desde `CLAUDE.md` (mapa), `MARKETING/CLAUDE.md` y `memory.md`.
- **Sin probar de punta a punta todavía.** Primera prueba real: el próximo material (ej. Módulo 2 de Armonía).

## 4. Lo que falta (brechas), con prioridad
Prioridad: **A** = sin esto el flujo no cierra · **B** = lo hace mucho mejor · **C** = más adelante.

| # | Brecha | Qué hay que hacer | Prio | Depende de |
|---|---|---|---|---|
| G1 | **Probar `/contenido` con un material real** | Correrlo con el próximo video, anotar qué faltó y ajustar el comando | A | un video nuevo |
| G2 | **Código por pieza como hábito** | Cada pieza con `<campaña>-<formato>-<NN>` en el archivo y la ficha; al publicar, Juan anota **fecha, hora y primeras palabras de la descripción** para unir el post con su código | A | costumbre de Juan |
| G2b | **Link por reel (`utm_content`)** | Hoy no se puede poner link por reel; cuando se pueda, se suma al código de pieza (la web ya guarda campaña + pieza). Mientras tanto las visitas se miden **por campaña**, no por pieza | B | Juan / Meta |
| G3 | **Pasar los datos después de publicar** | Juan exporta el CSV de Business Suite / baja el «Informe para Claude» y corre `/aprender` (semanal) | A | Juan; permiso de insights de Meta (hoy solo CSV a mano) |
| G4 | **Primeras tarjetas confirmadas** | Con resultados reales, Juan confirma las primeras; recién ahí las propuestas se apoyan en datos firmes | A | G2 + G3 |
| G5 | **Carrusel entregado armado** | Definir el formato de un carrusel como JSON, que el editor de IMÁGENES lo abra desde archivo (hoy guarda en el navegador), plantilla de carrusel y `generar_carrusel.py` con el mismo patrón que el de video | B | editor de IMÁGENES |
| G6 | **Ejercicio de armonía en texto, exacto** | Generador que arme el ejercicio con los datos del motor (`MOTOR/data/`) y lo deje como `.md` listo para aprobar (y, a futuro, como pieza gráfica) | B | motor |
| G7 | **Desafío y mini-curso por mail como texto** | Plantilla de secuencia (día por día / mail por mail) en la voz de Juan, para aprobar. **El envío lo carga Juan** (no se toca el mail ni la web) | B | campaña `reto` |
| G8 | **Banco de ganchos con resultados** | Una tabla de ganchos usados y sus resultados (alimentada por `/aprender`) para proponer variantes de lo que funcionó | B | G3/G4 |
| G9 | **Voz con cada clase nueva** | Correr `analizar_voz.py` sobre cada transcripción y actualizar `voz/` | B | script existente |
| G10 | **Biblioteca piloto (Módulo 1 de Armonía)** | 15–20 fichas de conceptos con fuente: sirve para ejercicios coherentes y para el grafo en Obsidian | B | fase 3 de [METRICAS/SISTEMA_QUE_APRENDE](../TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md) |
| G11 | **Cabeceras y notas por pieza (Obsidian)** | `tipo/area/estado/actualizado` en las notas clave; una nota por pieza con su resultado; tablas con «Bases» si la versión de Obsidian las tiene (**a confirmar**) | B | G2 |
| G12 | **Ordenar los `.md`** | Ver §6 | B | — |
| G13 | **Informe semanal en 5 líneas** | Que `/aprender` termine siempre con: qué funcionó, qué no, qué probar, qué grabar, qué falta medir | B | G3 |
| G14 | **Respaldo del conjunto** | Hoy solo `EDITOR_IA` y `MOTOR` tienen git; el resto no tiene historial. Decidir cómo respaldar (ver §7) | B | decisión de Juan |
| G15 | **Transcripciones con casa oficial** | Mover a `TRABAJO/TRANSCRIPCIONES/` cuando se adapten las herramientas de video | C | herramientas de video |
| G16 | **App de escritorio de métricas** | Pensada, sin código ([METRICAS/CONEXION_META_2026-11-08](../METRICAS/CONEXION_META_2026-11-08.md)) | C | — |
| G17 | **Resumen semanal automático** | Tarea programada, recién cuando el ciclo semanal ande varias semanas | C | G3 |
| G18 | **Animaciones de imágenes en DaVinci** | Confirmar si DaVinci toma los fotogramas clave de los PNG exportados (Juan prueba con un reel) | A para video | Juan |

## 5. Fases (cada una cuando la anterior anda)
| Fase | Qué se hace | «Listo» cuando… |
|---|---|---|
| **0 — hecha** | Archivos y comandos v0 (§3) | existen y están enlazados |
| **1 — Primera prueba** | `/contenido` con el próximo material; ajustar el comando y los criterios con lo que falle | Juan aprueba una tabla y se arma un paquete de punta a punta |
| **2 — Ciclo corto** | Publicar con código de pieza; pasar el CSV; `/aprender`; primeras tarjetas | hay ≥ 1 semana de resultados cargados y tarjetas «probando» con prueba |
| **3 — Piezas nuevas** | G5 carrusel, G6 ejercicio exacto, G7 desafío/mail | cada formato sale armado o como texto verificado |
| **4 — Se afina** | G8 banco de ganchos, G9 voz por clase, tarjetas confirmadas → «Señales aprendidas» | las propuestas citan tarjetas **confirmadas** |
| **5 — Orden y Obsidian** | G10, G11, G12, G14 | la bóveda se navega sola y lo viejo está marcado |
| **6 — Automatizar** | G13, G17 | el informe semanal sale sin pedirlo |

## 6. Cómo ordenar los `.md` (propuesta; no se mueve nada sin avisarte)
1. **Un solo mapa:** [CLAUDE](../CLAUDE.md) (carpetas) + [CEREBRO](../TRABAJO/APRENDER/COMO_APRENDE.md) (cómo se trabaja). Cada área mantiene su `CLAUDE.md`.
2. **Cabecera en cada nota importante:** `tipo` (ficha-de-area, plan, guía, criterios, paquete, bitácora), `area`, `estado` (`vigente` / `histórico` / `borrador`), `actualizado`. Empezar por: `METRICAS/*`, `guion/voz/*`, `docs/FLUJO_*`, fichas de área.
3. **Marcar lo viejo como histórico** (planes superados, paquetes de DaVinci viejos, `PLAN_REMOTION`, etc.) en vez de borrarlo; así Claude y vos saben qué **no** leer.
4. **Partir `/video`:** hoy mezcla cortes de cursos, paquetes de DaVinci viejos y el flujo nuevo (14 KB). Dejar `/video` solo para cortes/transcripción y mover la estrategia a `/contenido`.
5. **Achicar `MARKETING/EDITOR_IA/CLAUDE.md`** (muy largo): dejar el mapa y mover los detalles al `LEEME`/`CLAUDE.md` de cada carpeta.
6. **Un archivo, un lugar:** si algo está repetido, queda en un sitio y los demás lo **enlazan**.
7. **Bitácora y estado:** `ESTADO.md` (qué está abierto, próximo paso) + `BITACORA.md` (historia, lo nuevo arriba) en cada proyecto, como ahora.

## 7. Decisiones abiertas (para Juan)
1. **Bóveda de Obsidian:** una sola en la carpeta de la empresa (como venís trabajando). ¿Confirmado? (Se asumió que sí.)
2. **Respaldo del conjunto:** ¿repo de git para todo el cerebro (solo `.md` y planes, sin videos ni imágenes), o seguir con repos separados?
3. **Máximo de piezas por material:** ¿cuántas se proponen como tope (ej. 5 reels)? ¿Te gusta el paquete tipo completo o prefieres empezar con menos?
4. **Formato del código de pieza:** se propone `<campaña>-<formato>-<NN>` (ej. `armonia-reel-m2-01`); coincide con lo ya usado (`reel-m1-01`). ¿Lo dejamos así?
5. **Mails y desafío:** ¿dónde los cargás hoy (web, Resend, a mano)? Claude entrega **texto**; la carga y el envío son tuyos.
6. **Clases 1 a 1:** confirmar que sirven **solo como fuente de patrones** (sin nombres ni datos), como dice la regla.

## 8. Riesgos y cuidados
- **Datos de alumnos:** `SOPORTE/` y `ADMIN/` quedan **fuera** de Obsidian y de lo que Claude lee para proponer contenido.
- **Falsa precisión:** con pocas personas no se confirma nada; las propuestas dicen «sin datos» cuando corresponde.
- **El ciclo se corta** si no se publica con código de pieza o no se pasan los datos: es el punto más frágil (G2, G3).
- **Cosas sin confirmar:** animaciones de imágenes en DaVinci (G18), permiso de insights de Meta, filtros de exclusión de Obsidian, función «Bases».
- **Publicar** siempre lo hace Juan; Claude no programa ni responde en redes.

## 9. Cómo se mide si funciona (para revisar en 4–6 semanas)
- ¿Cuánto tarda pasar de «tengo el video» a «tengo el paquete editable»?
- ¿Cuántas propuestas Juan aprueba tal cual vs. cambia? (si cambia mucho, ajustar `CRITERIOS.md`).
- ¿Cuántas piezas publicadas tienen código y resultados cargados?
- ¿Cuántas tarjetas pasaron a «confirmado»? ¿Las propuestas citan datos o solo reglas?
