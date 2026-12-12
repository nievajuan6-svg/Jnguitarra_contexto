---
tipo: plan
area: direccion
estado: propuesta
actualizado: 2026-11-16
---
# Plan de orden y flujo de trabajo — PROPUESTA FINAL (16/11/2026, versión 4)

**Lo que pidió Juan:** «Ya hay mucho armado y me gusta; ahora hay que **optimizar, simplificar y ordenar**. Quiero que Claude lea bien todos los archivos y documentos; algo **efectivo y hermoso** de trabajar todos los días.» Sin tocar código hasta que Juan diga «dale». Se hace por bloques, uno por sesión (§7).

## 0. Decisiones de Juan (16/11)
| Tema | Decisión |
|---|---|
| Nombre | La capa y carpeta principal se llama **TRABAJO** |
| Árbol de carpetas | Le gusta: «es más parecido a como trabajo hoy» |
| APRENDER | Sí, dentro de TRABAJO. Con **skills automáticos** para que todo suceda sin preguntar cada cosa. Skills o MCP propios **cuando una tarea es repetitiva o clave de un flujo** |
| Acceso | Ya tiene «ESCUELA DE GUITARRA» en el escritorio; alcanza |
| Su libro | **En todos lados**, también en el repo |
| Zip de 563 MB | Ya lo borró (está en Drive) |
| `05_EDITOR_IA` y `06_EDICION` | Las creó Gemini |
| `MAPA.html` | **Se queda**: es su guía. Hay que actualizarla |
| Reels | **2 o 3 por video largo, no 10** (10 iguales bajaron las vistas). Grabación específica para reels, en paralelo |
| Vivos | Comunidad siempre; **YouTube solo si es gratis**. Flujo flexible; el día lo pone Juan |
| YouTube | Mínimo **1 por mes** |
| Gemini | Biblioteca histórica; ahora, transcripciones propias |

---

## 1. Principios (lo que guía todo el orden)
1. **Dos puertas.**
   - **Juan entra por `MAPA.html`**: su guía linda, la de todos los días.
   - **Claude entra por `CLAUDE.md`**: el mapa corto.
   - Las dos dicen lo mismo porque salen de la misma fuente (§5).
2. **Una sola lista de pendientes:** `memory.md`.
3. **Un archivo, un lugar.** Lo viejo va a `_ARCHIVO/` y Claude no lo lee salvo pedido.
4. **Máximo 2 eslabones** para lo que Juan usa en clase.
5. **Lo que se repite se vuelve skill** (y, si necesita datos vivos de una app, MCP propio).
6. **Flujos flexibles:** se escriben como guía, no como ley, y se ajustan con lo aprendido.

---

## 2. Carpetas definitivas
```
ESCUELA DE GUITARRA/            (acceso en el escritorio: ya está)
├ MAPA.html        ← tu guía de todos los días (actualizada, §5)
├ CLAUDE.md        ← el mapa de Claude (≤ 60 líneas)
├ memory.md        ← la ÚNICA lista de pendientes
│
├ TRABAJO/
│ ├ PIZARRONES/         los 10 pizarrones (hoy a 4 eslabones)
│ ├ MI_LIBRO/           tu libro: PDF, editable, imágenes (va al repo y a Drive)
│ ├ LIBROS/             libros de otros autores, juntos (hoy en libros/ y nuevos/)
│ ├ CANCIONEROS/        folklore · jazz · tango
│ ├ MATERIAL/           canciones · ejercicios · teóricos · ritmo · diagramas · imágenes
│ ├ TRANSCRIPCIONES/    CLASES · VIVOS · 1A1 · GEMINI_HISTORICO
│ └ APRENDER/           el cerebro (§3)
│
├ MARKETING/       EDITOR_IA (la app madre, no se mueve) · REMOTION_STUDIO · DAVINCI · flyers · fotos
├ PRODUCTO/        cursos · oferta · regalo · PDFs gratis · talleres
├ TECNOLOGIA/      JNGUITARRA_V2 (la web) · APPS
├ MOTOR/           motor teórico + biblioteca (.md/.json/.py), sin PDF
├ METRICAS/        se vacía de a poco: datos → EDITOR_IA/metricas; aprendizajes → TRABAJO/APRENDER
├ DIRECCION/       solo el plan de la empresa y las ideas a futuro
├ SOPORTE/  ADMIN/ (no se tocan)
└ _ARCHIVO/        lo viejo, junto: TECNOLOGIA/ARCHIVO y BACKUP, planes superados, prueba vieja de Meta…
```

**Qué se va y adónde:**
| Hoy | Va a |
|---|---|
| `05_EDITOR_IA/` (vacía) | Se borra |
| `06_EDICION/DAVINCI/` (88 MB, galería de DaVinci) | `MARKETING/DAVINCI/`. *Antes, comprobar en DaVinci que ningún proyecto apunte ahí* |
| `CEREBRO.md`, `INDICE.md`, `PROYECTOS.md` | Se funden en `CLAUDE.md`, `memory.md` y `MAPA.html` |
| `MARKETING/CONTENIDO/` (criterios, formatos) | `TRABAJO/APRENDER/` |
| `METRICAS/APRENDIZAJES.md`, `SISTEMA_QUE_APRENDE.md` | `TRABAJO/APRENDER/` |
| `guion/voz/` (voz, temas y dudas) | Lo confirmado pasa a `APRENDER/APRENDIZAJES.md`; los programas de análisis quedan en EDITOR_IA |
| Documentos de la prueba vieja de Meta, `MARKETING/publicadorgithub/`, `TABLERO_RESPALDO/` | `_ARCHIVO/` (*Juan confirma*) |

**Comprobado:** solo 3 programas del motor leen las rutas de libros y material (`convertir_lote.py`, `inventario.py`, `_ocr_pendiente.json`). Se ajustan en el mismo bloque.

---

## 3. APRENDER y los skills automáticos

### 3.1 La carpeta
| Archivo | Qué es |
|---|---|
| `COMO_APRENDE.md` | Una página: fuentes (métricas y transcripciones), qué se saca de cada una, el ritual del lunes |
| `APRENDIZAJES.md` | **Lo confirmado por Juan**, en tarjetas: reels, YouTube, comunidad, temas fuertes, dudas de alumnos, voz. **Lo único que Claude lee antes de un guion** |
| `PROPUESTAS.md` | Lo que Claude cree haber aprendido, esperando el OK de Juan |
| `CRITERIOS.md` | Formatos y criterios de contenido (hoy en `MARKETING/CONTENIDO/`) |
| `SEMANAS/AAAA-MM-DD.md` | Informe del lunes: números + transcripciones de la semana + 3 propuestas |

### 3.2 Skills automáticos (reemplazan a los 14 comandos de hoy)
Un **skill** es una receta guardada que Claude usa **solo** cuando el pedido coincide, sin que Juan tenga que escribir el comando. Hoy hay 14 comandos, varios repetidos (`aprender`, `aprenderdemi`, `aprendedemi`) y 7 «de área» (`/marketing`, `/motor`…) que el mapa nuevo vuelve innecesarios. `/video` y `/reels-curso` solo existen si Claude se abre en EDITOR_IA.

**Propuesta: 7 skills, todos en la raíz:**
| Skill | Se activa cuando… | Qué hace |
|---|---|---|
| `semana` | Es lunes o Juan dice «¿cómo fue la semana?» | Lee Métricas (Meta, Google Analytics, comunidad, YouTube) y las transcripciones nuevas → `SEMANAS/` → 3 propuestas en `PROPUESTAS.md` |
| `aprender` | Juan confirma o descarta propuestas, o trae un CSV | Pasa lo confirmado a `APRENDIZAJES.md` (une `aprender` + `aprenderdemi` + `aprendedemi`) |
| `contenido` | Juan trae material nuevo (vivo, clase, grabación) | Propone destinos (comunidad / YouTube si es gratis / 2-3 reels) con el porqué, leyendo `APRENDIZAJES.md` |
| `video` | Hay que editar (curso, reels, YouTube) | El flujo de `/video` de hoy, disponible desde la raíz |
| `vivo` | Juan carga un vivo | Tarea en el Calendario «En la comunidad» + link → recordatorio de Exportar/Importar (o «Sincronizar» cuando exista) |
| `clase` | Hay una transcripción de un 1 a 1 | Resumen + tarea para el alumno (borrador) + dudas sin nombres → `PROPUESTAS.md` |
| `cerrar` | Al final de cada sesión (con hook) | Actualiza `memory.md`, `ESTADO`, bitácora y `MAPA.html` |

**Hooks (corren solos):**
- **Al abrir Claude:** muestra los pendientes ALTA y si hay transcripciones o datos nuevos sin leer.
- **Al cerrar:** dispara `cerrar`.

**MCP propio (más adelante, solo si hace falta):** uno chico de la escuela que dé a Claude los datos vivos del Calendario y de Métricas (tareas de la semana, números) sin abrir archivos. **Criterio:** se hace cuando un skill necesite esos datos seguido.

**Regla para crear más:** si una tarea se repite 3 veces o es clave de un flujo, Claude **propone** el skill en una línea y Juan dice sí o no (REGLA DE ORO).

---

## 4. Cómo se asegura que Claude lea bien todo
1. **`CLAUDE.md` raíz corto:** qué hay en cada carpeta, qué leer según el pedido y qué no leer (`_ARCHIVO/`, `SOPORTE/`, `ADMIN/`).
2. **Un `CLAUDE.md` por carpeta**, corto (mapa + reglas). Los 6 de más de 15 KB se achican; el detalle va a `docs/` con enlace.
3. **Cabecera en cada documento importante:** `estado: vigente / histórico / borrador`, `actualizado:`. Claude descarta lo viejo sin abrirlo.
4. **Un chequeo automático** (programa chico) que avisa:
   - rutas rotas;
   - documentos «vigentes» sin tocar hace más de 30 días;
   - pendientes repetidos en dos lugares.
5. **Al cerrar la sesión**, el skill `cerrar` mantiene todo al día (memory, ESTADO, bitácora, MAPA).

---

## 5. MAPA.html: tu guía, efectiva y linda
**Hoy:** 10 KB con comandos, áreas, «dónde está lo que más se busca», reglas, cómo hablamos y tips. Está desactualizado (comandos viejos, rutas viejas).

**Propuesta, una sola página con:**
1. **Hoy / esta semana:** los pendientes ALTA (salen de `memory.md`).
2. **TRABAJO:** botones grandes que abren PIZARRONES, MI_LIBRO, LIBROS, CANCIONEROS, MATERIAL, TRANSCRIPCIONES y APRENDER.
3. **Apps:** abrir EDITOR_IA, la web (admin, comunidad), Remotion.
4. **Mi semana:** la semana tipo flexible (atención, contenido, aprender).
5. **Lo que aprendimos:** las últimas 5 tarjetas confirmadas de `APRENDIZAJES.md`.
6. **Qué le puedo pedir a Claude:** los 7 skills, en una línea cada uno.
7. Reglas y «cómo hablamos», resumidas.

Con la marca (colores de la escuela), modo oscuro y claro, y lindo en el celular.

**Para que nunca se desactualice:** el skill `cerrar` la regenera al final de cada sesión desde `memory.md`, `APRENDIZAJES.md` y la lista de skills.

*Pregunta abierta:* ¿la querés también como **primera ficha («Inicio») de EDITOR_IA**, o separada?

---

### 5b. MI PANEL — versión definitiva (Juan, 16/11): **kanban de 2 columnas, nada más**
**Lo que pidió Juan:** «menos cosas», «solo arrastrar y poner, eliminar y listo». Es **«como mi jefe»: mi panel de atención semanal**. **Por semana, no por día** (hay días largos y cortos, y días más productivos).

| Pendiente | Hecho |
|---|---|
| tarjetas de la semana | lo que ya se hizo |

- **Solo tres acciones:** agregar una tarjeta (escribir y Enter), arrastrarla entre columnas y eliminarla.
- **Por semana:** el lunes, lo que quedó en «Pendiente» sigue ahí (se ve lo que va quedando) y «Hecho» se vacía o se archiva solo.
- **Sin** foco escrito aparte, botones, aprendizajes, colores por frente, fechas ni conexión con el Calendario. Si algo hace falta, se suma después, preguntando.
- **Claude puede cargar tarjetas** cuando arman la semana juntos y, al cerrar una sesión, pasar a «Hecho» lo terminado.
- Guarda sus datos en un archivo chico propio (no en las tareas del Calendario, para que siga simple).
- Vive como **primera ficha de EDITOR_IA («Mi panel»)**. `MAPA.html` queda como guía de referencia (se actualiza aparte).
- **Ritmo:** ir viendo cómo va «la onda» con las semanas reales (por ejemplo, el 17/11 Juan tiene varios alumnos) y ajustar sin apuro.

*(Lo que sigue de 5b es la idea anterior, más cargada: queda como referencia, NO es lo que se construye.)*

### 5b-viejo. Idea anterior: MAPA → «MI PANEL», un kanban como app de trabajo
Juan lo imagina **como el «Tablero» que se sacó de la web el 13/11** (lo usaba como «mi panel»).

**Base que ya existe:**
- La copia del front está en `MARKETING/TABLERO_RESPALDO/` (kanban, «Hoy», sprint, ideas). No funciona tal cual, pero sirve de modelo visual.
- El Calendario de EDITOR_IA ya guarda tareas con tipo, fecha, estado y tiempos (`publicar/_datos/tareas.json`).

**Propuesta (la versión más chica):**
- **Mi Panel = otra vista de las MISMAS tareas del Calendario**, en columnas. Una tarea es la misma en el Calendario y en el kanban, sin listas repetidas:
  | Esta semana | Haciendo | Hecho |
  |---|---|---|
- Arriba, el **foco de la semana**: 3 objetivos como máximo.
- A un costado, **botones directos** a TRABAJO (PIZARRONES, MI_LIBRO, LIBROS…).
- Abajo, las últimas tarjetas de **«Lo que aprendimos»**.
- Las tarjetas tienen el color de cada frente (Atención, Contenido, Aprender) y se pasan de columna arrastrándolas.
- Vive como **primera ficha de EDITOR_IA («Mi panel»)**, porque el servidor ya está y guarda las tareas. `MAPA.html` queda como guía de referencia, o se funde ahí (*decide Juan*).
- **Claude lee y escribe esas mismas tareas:** cuando se arma la semana, las carga como tarjetas; al cerrar la sesión, las mueve.

---

## 5c. Claude en la raíz, pero liviano (para no perder el foco)
1. **`CLAUDE.md` de la raíz ≤ 40 líneas:**
   - el foco de la semana, que solo apunta a Mi Panel;
   - el mapa de carpetas (8 líneas);
   - las 5 reglas que importan (REGLA DE ORO, no leer claves, nada se publica sin OK, textos en tabla, `_ARCHIVO` no se lee);
   - la lista de skills.
   Todo lo demás vive en el `CLAUDE.md` de cada carpeta, que Claude carga **solo cuando trabaja ahí**.
2. **Al abrir Claude**, un aviso de 3 a 5 líneas con las tarjetas «Pendiente» de Mi panel. No las 40 líneas de `memory.md`.
3. **Los skills no pesan:** Claude solo carga su receta cuando la usa.
4. **Se borran los 7 comandos de área** (`/marketing`, `/motor`…) y los repetidos.
5. **Guardián del foco:** si Juan pide algo que no está en el foco de la semana, Claude responde en una línea: «Esto no está en el foco, ¿lo anoto en Más adelante o lo hacemos igual?». Juan decide.
6. **La memoria automática de Claude** (hoy 19 notas) se recorta a lo esencial.

---

## 6. Los flujos de TRABAJO (guía flexible)
- **Atención · membresía:**
  - El vivo (Juan elige el día) va al Calendario → Exportar/Importar → aparece en Vivos.
  - Destino de cada vivo: comunidad siempre; YouTube si es gratis; 2-3 reels si hay momentos que valen.
  - Responder la comunidad en bloques.
  - Una vez por semana: activos, altas y bajas.
- **Atención · 1 a 1:**
  - Antes: ficha del alumno + material directo de `TRABAJO/`.
  - Después: nuestra transcripción → skill `clase` → resumen y tarea para el alumno.
  - Las dudas van a `APRENDER/`.
- **Contenido:**
  - Grabación para reels en paralelo + 2-3 recortes cuidados.
  - YouTube, mínimo 1 por mes.
  - Libro con Remotion.
  - Todo en el Calendario, con link medido.
- **Aprender:** el lunes, skill `semana` → Juan confirma → `APRENDIZAJES.md` → próximo guion.

---

## 7. Orden de las sesiones
| # | Sesión | Qué | Listo cuando… | Prioridad |
|---|---|---|---|---|
| 1 | **Vivos a la comunidad** (17/11) | Cargar los vivos, Exportar → Importar → Vivos, prueba real | Los 70 ven los vivos | ALTA |
| 2 | **Orden de carpetas** | §2 completo + 3 programas ajustados + commit con tu libro (lo hace Juan) | Pizarrones a 2 eslabones, raíz limpia | ALTA |
| 3 | **APRENDER + skills** | §3: carpeta, 7 skills, hooks; achicar `CLAUDE.md` (§4) | Un lunes de prueba sale solo con `semana` | ALTA |
| 4 | **Mi panel** (kanban de 2 columnas, §5b) + actualizar `MAPA.html` | Agregar, arrastrar, eliminar; semanal | Lo usás una semana real | ALTA |
| 5 | **Cobrar sin riesgo** (antes del 27/11) | Hosting, respaldo de la base, débito automático, compra del libro de punta a punta | Cada producto se compró en una prueba | ALTA |
| 6 | **Membresía + contenido de la semana 23–29** | Contenido nuevo para los 70, grabación para reels, YouTube del mes | La semana está cargada y aprobada | ALTA |
| 7 | **Medir por pieza** | Link medido por reel y YouTube, «Actualizar» Meta, informe del lunes | Se ve qué pieza trajo gente | ALTA |
| 8 | 1 a 1 y transcripciones | Flujo con Juan, skill `clase`, sacar nombres | — | MEDIA |
| 9 | MAGIA, mudar METRICAS, MCP propio, Luisina | — | — | MEDIA / BAJA |
| — | Taller (MOTOR, APPS, Armonía) | En pausa | — | — |

*La sesión 5 tiene fecha (antes del viernes 27/11):* si no entra en el orden, se adelanta.

---

## 8. Sugerencias (las decide Juan)
1. **Mi panel como primera ficha de EDITOR_IA** (decidido: kanban de 2 columnas, semanal).
2. **Abrir Claude siempre en la raíz** (con los skills ahí, `/video` deja de «desaparecer»).
3. **El chequeo automático (§4.4) una vez por semana**, dentro del skill `semana`.
4. **Respaldo de tu libro:** repo privado + Drive + un disco externo, con una copia por versión (V1, V2…).
5. **Commit al terminar cada sesión de orden**, así si algo se rompe se vuelve atrás.
