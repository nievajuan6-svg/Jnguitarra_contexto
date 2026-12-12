> **Actualización 17/11/2026 (plan de orden y flujo):** `PROYECTOS.md`, `INDICE.md` y `CEREBRO.md` se fundieron en `CLAUDE.md` (mapa liviano) y `memory.md` (única lista de pendientes); los originales están en `_ARCHIVO/`. Donde esta guía dice «fila de PROYECTOS» o «INDICE», leer `memory.md` / `CLAUDE.md`. Lo aprendido vive en `TRABAJO/APRENDER/` y el cierre lo hace el skill `cerrar`.

# Reglas del cerebro de la empresa (creado el 2026-11-08)

Pedido de Juan: «un cerebro eficiente de todo esto… que Claude siempre sepa dónde buscar cada cosa, con reglas claras para cada proyecto». **Se va ajustando por partes.**
Este archivo dice **cómo está armado el cerebro** y **cómo se mantiene**. Lo leen Claude, Juan y cualquier herramienta.

## 1. Los 4 pisos (se lee de arriba hacia abajo y se para cuando alcanza)
| Piso | Archivo | Para qué | Cambia… |
|---|---|---|---|
| 1. Empresa | `CLAUDE.md` (raíz) | Mapa de áreas + **reglas que valen para todas** | Poco |
| | [memory.md](../memory.md) | **Tablero:** una línea por proyecto abierto y dónde retomarlo | Al cerrar cada sesión |
| | [HERRAMIENTAS.md](../HERRAMIENTAS.md) · [CLAUDE.md](../CLAUDE.md) | Herramientas (qué leen y qué cambian) · una línea por carpeta | Al sumar algo |
| 2. Área | `<AREA>/CLAUDE.md` | Qué hay, **reglas de esta área**, qué NO tocar, cómo probar, proyectos del área | Poco |
| 3. Proyecto | `CLAUDE.md` del proyecto | Cómo está hecho y sus reglas técnicas | Poco |
| | `ESTADO.md` | **Dónde estamos hoy y cuál es el próximo paso** (corto) | Cada sesión |
| | Bitácora | Qué se hizo, con fecha (lo nuevo arriba, nunca se borra) | Cada sesión |
| 4. Detalle | `docs/`, planes, guías | El detalle largo; se enlaza, no se copia | Cuando haga falta |

**Para encontrar algo, Claude no recorre el disco:** raíz → área → proyecto. Si algo no figura en ninguna ficha, se agrega la línea que falta.

## 2. Qué va en cada archivo (y qué no)
- **`CLAUDE.md` = cómo se trabaja.** Estructura, reglas, cómo probar. No lleva novedades del día ni listas de pendientes.
- **`ESTADO.md` = foto de hoy.** Etapa, qué está abierto, próximo paso concreto, qué espera a Juan. Corto: si crece, el detalle va a un plan y se enlaza.
- **Bitácora = historia.** Una entrada por tema y por sesión, con fecha `AAAA-MM-DD`: qué cambió, en qué archivos y el porqué. Lo resuelto se borra del `ESTADO.md`; la historia queda en la bitácora.
- **`memory.md` = índice de lo abierto.** Una línea por proyecto. Nada de detalle.
- **Un dato, un lugar.** Si otro archivo lo necesita, lo enlaza.

## 3. Dónde vive cada regla
- **Raíz (`CLAUDE.md`):** las reglas que valen para todas las áreas (seguridad, claves, redes con OK, no agregar nada sin preguntar, explicar todo a Juan, la teoría sale del CANON y del motor).
- **Área (`<AREA>/CLAUDE.md`, sección «Reglas de esta área»):** cada área tiene **reglas propias** (pedido de Juan: «cada carpeta o área necesita reglas distintas»).
- **Proyecto:** las reglas técnicas de ese proyecto (pruebas, cómo se publica…).
- **Si dos reglas chocan,** gana la más específica (proyecto > área > raíz). **Excepción:** las de seguridad de la raíz siempre ganan (claves, `ADMIN/`, datos de alumnos, acciones en redes).
- Cada regla se escribe **una sola vez**. Si se repite, la copia se cambia por un enlace.
- **Las reglas nuevas las aprueba Juan.** Claude puede proponerlas en una tabla, pero no las escribe sin su OK.

## 4. Ritual de cada sesión
**Al empezar** (Juan dice: «retomamos <proyecto>»):
1. Claude busca la fila en `memory.md`.
2. Lee el `ESTADO.md` del proyecto y la entrada más nueva de su bitácora.
3. Lee el `CLAUDE.md` del área y el del proyecto si va a tocar algo.
4. Le cuenta a Juan en 3 líneas dónde quedó y qué sigue, y recién ahí trabaja.

**Al terminar** (Juan dice: «cerrá la sesión»; si Juan se olvida, Claude se lo ofrece):
1. **Bitácora:** una entrada nueva arriba de todo.
2. **`ESTADO.md`:** se actualiza el próximo paso y se borra lo resuelto.
3. **`memory.md`:** se actualiza la fila (estado en una línea y fecha).
4. **Commit:** si el proyecto tiene git y Juan lo pide (antes se mira `git status`).
5. Si apareció una herramienta nueva, se anota en `HERRAMIENTAS.md`. Si apareció una carpeta nueva, en `CLAUDE.md`.

## 5. Proyecto nuevo
1. Se crea la carpeta en su área (máximo 3 niveles, sin espacios, nombre estable).
2. Se crean su `CLAUDE.md` y su `ESTADO.md` (plantillas abajo).
3. Se agrega una fila en `memory.md` y una línea en el `CLAUDE.md` del área.

### Plantilla de `ESTADO.md`
```markdown
# <Proyecto>

- **Etapa:** idea · plan · prototipo · beta · en uso · cerrado
- **Última actualización:** AAAA-MM-DD
- **Bitácora:** <ruta>

## Qué es (2 líneas)
## Lo abierto ahora
## Próximo paso concreto
## Espera a Juan (decisiones o tareas suyas)
```

### Plantilla de entrada de bitácora
```markdown
### <TEMA>: <resumen de una línea> (AAAA-MM-DD)
- Qué cambió y en qué archivos.
- Por qué (si no es obvio).
- Pruebas: qué se corrió y cómo salió.
- Pendiente: lo que quedó (también va al ESTADO.md).
```

### Secciones del `CLAUDE.md` de un área o proyecto
`Qué hay` · `Reglas de esta área` (y qué NO tocar) · `Cómo probar` · `Herramientas` · `Proyectos y dónde retomarlos` · `Siguiente ficha`.

## 6. Lo que ya existe con otro nombre (no se renombra, para no romper rutas ni comandos)
| Proyecto | Su «ESTADO» | Su bitácora |
|---|---|---|
| Web `JNGUITARRA_V2` | `docs/pendientes.md` (+ `docs/plan_proxima_sesion.md`) | `docs/bitacora.md` (comando `/bitacora`; lo viejo, por mes, en `_ARCHIVO/TECNOLOGIA_ARCHIVO/`) |
| `APPS` | `docs/PROXIMOS_PASOS.md` + un `ESTADO.md` por app | El panel (`_notas/bitacora.json`) + los commits |
| `MOTOR` | `ESTADO.md` | `docs/bitacora.md` (es de **ideas, decisiones y dudas de teoría**, no de cambios) |
| `EDITOR_IA` | `ESTADO.md` | `BITACORA.md` |
| `METRICAS` | `ESTADO.md` (+ `PLAN.md`) | `APRENDIZAJES.md` guarda lo aprendido de las campañas |

## 7. Obsidian
- En los archivos centrales (`memory.md`, este archivo) los enlaces son **links de Markdown relativos** (`[texto](ruta.md)`). Así Claude los lee como rutas y Obsidian los muestra como líneas del gráfico.
- Las fichas de la biblioteca (`MOTOR/biblioteca`) usan `[[...]]` (ver su `LEEME.md`).
- Para ver solo el cerebro de proyectos: abrir `memory.md` → **gráfico local**.

## 8. Lo que viene (por partes, cada una con OK de Juan)
1. ✅ Parte 1 (2026-11-08): este archivo, `memory.md`, `ESTADO.md` de EDITOR_IA y METRICAS, sección de reglas y proyectos en cada área.
2. Reglas propias nuevas de cada área: Juan aprueba las propuestas (tabla del 2026-11-08: utm en cada publicación en MARKETING, `/bitacora` al cerrar en la web, transcripciones a `TRABAJO/TRANSCRIPCIONES/`).
   - **Pendiente de Juan (2026-11-08):** dónde va el `ESTADO.md` único del piloto Armonía Aplicada. Recomendado: `PRODUCTO/armonia-aplicada/ESTADO.md`; la otra opción es `DIRECCION/`. Al cerrar el piloto se anota ahí qué funcionó del flujo, y eso queda como la receta de los próximos cursos.
2b. **Cerebro de contenido (propuesta 2026-11-08, a aprobar):** `TRABAJO/APRENDER/COMO_APRENDE.md` + comandos `/contenido` y `/aprender` + `MARKETING/CONTENIDO/`. Reglas **nuevas** que propone (Juan las confirma): código de pieza `<campaña>-<formato>-<NN>`; `SOPORTE/` y `ADMIN/` fuera de Obsidian. Plan: `PLAN_CEREBRO_DE_CONTENIDO.md`.
3. Poner al día los `ESTADO.md` viejos (`MOTOR`, `APPS/docs/PROXIMOS_PASOS.md` y los de cada app, del 13/10).
4. Un script que revise que todas las rutas de las fichas existan y que cada proyecto de `memory.md` tenga su `ESTADO.md` (como `APPS/estandares/verificar-docs.mjs`).
