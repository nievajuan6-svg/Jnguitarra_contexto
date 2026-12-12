> **⚫ CERRADO el 13/10/2026 — no usar para trabajar.** Plan de orden del repo: las etapas 1 a 5 se ejecutaron (el detalle y las rutas nuevas están en `../RENOMBRES.md`; lo que quedó pendiente, en `../PROXIMOS_PASOS.md`). Las tablas «Hoy» de este documento muestran las rutas **anteriores** al orden; se conserva como historia y como explicación de por qué se ordenó así.

# Plan de orden del repo APPS

Versión 0.3 · 13/10/2026 · Etapas 1 a 5 **ejecutadas** (ver §0). QUINT no se tocó.
Convención: **[Verificado]** = lo comprobé en los archivos. **[Propuesta]** = criterio mío. **[Pendiente]** = decide Juan.

---

## 0. Ejecución (13/10/2026)
| Etapa | Estado | Commit (ver el panel) |
|---|---|---|
| 0 Red de seguridad | Hecha: marca `antes-del-orden` | — |
| 1 Inventario y `ESTADO.md` | Hecha: `INVENTARIO.md` se genera desde `catalogo.json`; `ESTADO.md` en cada módulo (**QUINT no**: se dejó como estaba) | «Etapa 1…» |
| 2 `ideas/` y documentos de la raíz | Hecha | «Etapa 2…» |
| 3 `MOTOR_TEORIA/datos/` | Hecha | «Etapa 3…» |
| 4 `MOTOR_TEORIA/herramientas/` y planes | Hecha | «Etapa 4…» |
| 5 Mapas (`README.md`, `CLAUDE.md` de acá y de la carpeta madre) | Hecha | «Etapa 5…» |

**Desvíos respecto del plan:** (a) `lector-partituras/` quedó con `editor/` (el revisor), `exportar.mjs` y `nucleo/`, sin subcarpetas `lector/` y `exportador/` (menos rutas que cambiar); (b) los planes y lo superado de `MOTOR_TEORIA` se movieron a `docs/planes/` y `docs/archivo/`; (c) no se hizo ninguna renombre de apps ni de `_comun/`, `MOTOR_TEORIA/` y `GENERADOR_CONTENIDO/`.
**Comprobaciones usadas en cada etapa:** `node estandares/verificar-repo.mjs --comparar foto.json` (38 enlaces del panel, 31 direcciones de apps, 1.410 temas: idénticos), `node publicar-en-web.mjs` (vista previa: siempre los mismos 4 archivos de Machete pendientes, nada nuevo), los 157 tests del importador (mismo resultado que antes: 2 fallos previos por un PDF que no está en esta compu) y el lector, el revisor y el exportador funcionando en su nuevo lugar.
**Queda:** `ESTADO.md` de QUINT (cuando se pueda tocar), `triage-idea` sobre `ideas/`, `QUINT/build-publicado/` (decisión), y las mejoras de §7.

---

## 1. Decisiones de Juan (13/10/2026) y qué se hizo
| Decisión | Qué implica | Hecho |
|---|---|---|
| Todo en un solo repo; la idea es una **super app integrada** que se arma de a poco, primero personal y después compartida | Monorepo; las apps son módulos; `_comun/` es el núcleo. Ver `docs/decisiones/ADR-001-super-app-en-un-solo-repo.md` | ADR escrito |
| **No se renombran las apps** (QUINT no se puede) | Las carpetas `QUINT/ MACHETE_MODAL/ BOMBO/ DIAGRAMAS_MASTIL/ HOJAS_ARREGLOS/` y `_comun/` **quedan con su nombre**. Se descarta la antigua etapa «renombrar apps» | — |
| Agregar `estandares/` y `.claude/skills/` | Checklist, definición de terminado, plantillas y 7 skills de revisión (las corre el LLM) | Creados |
| Eliminar duplicados ya | Se borró `docs/plan_profesionalismo.md` (idéntico al de la raíz, que es donde el propio plan dice que vive) | Hecho |
| El checklist lo corre el LLM; varias apps ya están en Beta; seguridad liviana; autor citado y solo los acordes del autor | Perfiles pública / interna; derechos anotados en el checklist y en `ADR-002` | Escrito |
| Commit antes de empezar | Red de seguridad | Hecho (ver el panel) |

**Duplicados que quedan y por qué no los borré** [Verificado]:
- `QUINT/build-publicado/` y `QUINT/build-web/` comparten 5 archivos idénticos (imágenes, CSS, íconos). Su ficha dice que `build-publicado` es el respaldo del build **anterior**; como el código fuente de QUINT se perdió y los builds son lo único que existe, **no lo borro sin tu confirmación**. Los JS de ambos son distintos.
- `GENERADOR_CONTENIDO/panel-guitarra/data/backups/state-…json` es idéntico a `state.json`: es un respaldo por diseño.
- `MOTOR_TEORIA/plan_extractor.md` y `MOTOR_TEORIA/docs/cerrados/plan_extractor.md` tienen el mismo nombre pero **contenido distinto** (no son duplicados): el segundo es el plan del importador viejo.

---

## 2. Diagnóstico [Verificado]
1. **La raíz mezcla** apps, herramientas del día a día, documentos guía, ideas sueltas y datos.
2. **`MOTOR_TEORIA/` es cinco cosas en una:** la teoría escrita (`motor-teoria-musical.md`, `data/`), el importador OCR (`extractor/`), el sistema nuevo de partituras (`extractor_claude/` + `herramientas/json-a-svg/`), datos (`repertorio/`, `importados/`, `librosimport/`, `indice_pdfs.*`, `insumos-notebooklm/`) y planes sueltos.
3. **Nombres inconsistentes en lo que no es app:** `TONNETZ PLANO` y `METRONOMO CIRCULAR` (con espacio), `TESTS`, `_ideas` con subcarpetas en mayúsculas y con espacios.
4. **Lo que ya está bien y se conserva:** una carpeta por app con `CLAUDE.md` y `app.json`; `servidor-apps.mjs` descubre las apps buscando `app.json` (sin lista fija); el panel (`index.html` + `catalogo.json`) y la bitácora; `.gitignore` de lo regenerable.

---

## 3. Reglas de orden [Propuesta]
1. Una carpeta, una responsabilidad.
2. **No se renombra lo que otras cosas nombran** (apps, `_comun`, `MOTOR_TEORIA`, `GENERADOR_CONTENIDO`): se ordena **adentro** y alrededor.
3. Nombres nuevos: minúsculas con guiones, sin espacios ni tildes, en español; sin prefijo `_` salvo `_archivo`.
4. Fechas `AAAA-MM-DD`. Nada de «copia/final2»: para eso está Git.
5. Todo lo que es código lleva `CLAUDE.md` y `ESTADO.md` (plantilla en `estandares/plantillas/`).
6. Un documento, un lugar. Sin duplicados.
7. Lo que no se puede regenerar se versiona.

---

## 4. Estructura propuesta [Propuesta]
```
APPS/
├── README.md  CLAUDE.md  plan_profesionalismo.md  INVENTARIO.md(*)   ← documentos guía
├── index.html  catalogo.json  servidor-apps.mjs  INICIAR_APPS.bat    ← el panel y el servidor (uso diario; se quedan en la raíz)
├── publicar-en-web.mjs  PUBLICAR_EN_WEB.md  _publicacion/  _notas/   ← publicación y notas (se quedan)
├── .claude/skills/            ← 7 skills de revisión (NUEVO)
├── estandares/                ← checklist, definición de terminado, plantillas (NUEVO)
│
├── QUINT/  MACHETE_MODAL/  BOMBO/  DIAGRAMAS_MASTIL/  HOJAS_ARREGLOS/   ← apps: SIN CAMBIOS
├── _comun/                    ← núcleo compartido: SIN CAMBIOS
├── GENERADOR_CONTENIDO/       ← panel de contenido: SIN CAMBIOS
│
├── MOTOR_TEORIA/              ← mismo nombre; se ordena por dentro:
│   ├── motor-teoria-musical.md  data/  CLAUDE.md                     ← la teoría (queda)
│   ├── herramientas/
│   │   ├── importador-ocr/     ← antes extractor/
│   │   └── lector-partituras/  ← antes extractor_claude/ + herramientas/json-a-svg/ (lector, revisor, exportador, núcleo)
│   ├── datos/                  ← repertorio/ importados/ libros/(fuera de git) insumos-notebooklm/ indice-pdfs/
│   └── docs/                   ← planes/ contrato/ cerrados/ archivo/ (+ los plan_*.md sueltos y INSTRUCCIONES_…)
│
├── ideas/                     ← antes _ideas/ TESTS/ «TONNETZ PLANO»/ «METRONOMO CIRCULAR»/ (nombres sin espacios)
└── docs/                      ← decisiones/ (ADR) · revisiones/ (informes de las skills) · diseno/ · planes del repo · aprender_oficio.md · plan_orden.md
```
(*) `INVENTARIO.md` se genera a partir de `catalogo.json`, para no mantener dos listas.

### 4.1 Qué se mueve (y qué hay que actualizar)
| Hoy | Propuesta | Hay que actualizar |
|---|---|---|
| `PROXIMOS_PASOS.md`, `paleta_colores_jnguitarra.md` | `docs/` y `docs/diseno/` | enlace en `catalogo.json` |
| `_ideas/*`, `TESTS/`, `TONNETZ PLANO/`, `METRONOMO CIRCULAR/` | `ideas/…` en minúsculas | rutas en `catalogo.json` |
| `MOTOR_TEORIA/extractor/` | `MOTOR_TEORIA/herramientas/importador-ocr/` | `iniciar.bat` (ruta del `.venv`), `ajustes.json`, `nucleo/repertorio.py`; **recrear `.venv`** |
| `MOTOR_TEORIA/extractor_claude/` + `herramientas/json-a-svg/` | `MOTOR_TEORIA/herramientas/lector-partituras/` | los `.bat`, `extraer.py` y `exportar.mjs` (rutas), `servidor-apps.mjs` no (usa `datos/`), tutorial |
| `MOTOR_TEORIA/repertorio/ importados/ librosimport/ insumos-notebooklm/ indice_pdfs.*` | `MOTOR_TEORIA/datos/…` | `servidor-apps.mjs` (`TEMAS_JSON`, `TEMAS_V2_JSON`), `exportar.mjs` (`--destino`), importador, `.gitignore` |
| `MOTOR_TEORIA/plan_*.md`, `INSTRUCCIONES_…`, `autumn_leaves_realbook_p36.json` (esquema v0.1 viejo) | `docs/planes/` y `docs/archivo/` | referencias en `CLAUDE.md` |

---

## 5. Cómo se hace sin romper nada
**Red de seguridad:** commit + marca `antes-del-orden`. **Foto de comparación:** antes y después de cada etapa se piden al servidor todas las direcciones del catálogo y se comparan; el propio panel ayuda (cero «sin catalogar» y todos los enlaces abren).

| # | Etapa | Toca código | Verificación | Reversa |
|---|---|---|---|---|
| 0 | Commit y marca | no | el panel muestra los commits | — |
| 1 | `INVENTARIO.md` (desde el catálogo) y `ESTADO.md` por módulo | no | los `.md` abren | `git revert` |
| 2 | `ideas/` y documentos de la raíz → `docs/` | rutas en `catalogo.json` | todos los enlaces del panel abren | `git revert` |
| 3 | `MOTOR_TEORIA/datos/` | rutas del servidor, exportador e importador | Machete lista los 1.410 temas; `exportar_a_machete.bat` en simulación | `git revert` |
| 4 | `MOTOR_TEORIA/herramientas/` (importador y lector) | `.bat`, rutas, recrear `.venv` | `extraer_libro.bat` con `--solo-svg`, revisor y exportador abren | `git revert` |
| 5 | Actualizar `README.md`, `CLAUDE.md` (esta carpeta y la madre), tutorial | no | las fichas se leen de punta a punta | `git revert` |

Cada etapa = un commit propio. Etapa por etapa, con tu aprobación.

---

## 6. Lo que viene de `plan_profesionalismo.md`
- **Fase 0 (inventario y triage):** el catálogo hace de inventario; falta correr `triage-idea` sobre las carpetas de `ideas/`.
- **Fase 1 (fundamentos):** hecho `estandares/`, `.claude/skills/`, ADR; falta `ESTADO.md` por módulo (etapa 1 de arriba).
- **Piloto:** Juan declara varias apps en Beta; en lugar de un piloto, se corren las revisiones aplicables por módulo, empezando por `revisar-datos-y-privacidad` sobre el lector/revisor (es lo que más trabajo humano acumula).
- **Checklist:** lo corre el LLM con las skills y deja informes en `docs/revisiones/`.

## 7. Mejoras al sistema de partituras (por prioridad)
1. Pruebas automáticas del núcleo (`node --test`): normalizar cifrados, secciones, posiciones, exportación.
2. **Un solo dibujo** (el revisor y Machete hoy lo tienen escrito dos veces) con una prueba que compare ambos.
3. Validar el esquema al guardar y al exportar.
4. Medir al lector con `_original` vs corregido; anotar la versión del prompt.
5. Revisor más robusto (dos pestañas abiertas no deben pisarse: ya nos pasó una vez en las pruebas).
6. Integración continua mínima.

## 8. Pendiente de Juan
1. Etapa por etapa: ¿empezamos por la 1 después del commit?
2. `QUINT/build-publicado/`: ¿se conserva (respaldo del build anterior) o se archiva?
3. `librosimport/`: ¿va a `TRABAJO/LIBROS/` fuera de Git, con respaldo aparte?
