# APPS/ — índice de las apps, herramientas e ideas

> **Sesión nueva (persona o LLM): leé primero `docs/CONTEXTO_PARA_SESIONES.md` y después `docs/LEEME.md` (índice de toda la documentación).** Estado y siguiente paso: `docs/PROXIMOS_PASOS.md`. **QUINT no se toca por ahora.**

Cada app vive en su carpeta, con su `CLAUDE.md`, su `ESTADO.md` y su `app.json`; las herramientas comparten el motor `_comun/`. Antes de tocar una, leé su propio `CLAUDE.md`.

| Carpeta | Qué es | Estado | Dónde se publica | Ficha |
|---|---|---|---|---|
| `QUINT/` | **QUINT**, la app del círculo de quintas | Publicada | `JNGUITARRA_V2/public/apps/quint/` (iframe en `/apps/quint`, pide sesión) | `CLAUDE.md` + `LEEME.md` |
| `MOTOR_TEORIA/` | **Documentación** (prosa + JSON) del motor de teoría de Quint, para reimplementarlo en otras apps; incluye `datos/` (repertorio, importados, índice de PDFs) y `herramientas/` (`lector-partituras/` con revisor y exportador, `importador-ocr/`) | Referencia (si discrepa, gana el código de Quint) | No se publica | `CLAUDE.md` |
| `ideas/tonnetz-plano/` | App «Plano» (Tonnetz en el plano infinito) | Solo documentación, sin código | No | `CLAUDE.md` |
| `GENERADOR_CONTENIDO/` | Panel local de organización y contenido (`panel-guitarra`) | Uso local en la PC de Juan | No (corre en `localhost:3210`) | `CLAUDE.md` |
| `ANALISIS_OFERTA/` | Análisis **local** de lo que dicen y hacen los alumnos (notas de clase sin nombres, respuestas de ingreso, métricas de la web y de las redes) para decidir los próximos cursos | Uso local, en marcha (30/10/2026) | No (sus datos están en el `.gitignore` a propósito: nunca se suben) | `CLAUDE.md` |
| `ideas/tests-sueltos/` | 2 páginas HTML sueltas (test de nivel, estadísticas) | A confirmar con Juan | A confirmar | `CLAUDE.md` |
| `Juegos/triadfall/` | **triadfall_**, juego de 3 en línea con tríadas (células-burbuja que suenan). La teoría sale de `MOTOR_TEORIA/data/triadas-juego.json` | Prototipo (MVP en construcción) | No (interno, `localhost:4200/Juegos/triadfall/`) | `CLAUDE.md` + `PLAN.md` |
| `BUBBLETRONOME/` | **bubbletronome**: metrónomo de burbujas-célula, hasta 5 cometas con compás y sonido propios | Beta (por publicar) | `/herramientas/bubbletronome` (con sesión) | `CLAUDE.md` + `ESTADO.md` |
| `BUBBLETUNER/` | **bubbletuner**: afinador de guitarra con tubo, burbuja y clavijero (micrófono) | Beta (por publicar) | `/herramientas/bubbletuner` (con sesión) | `CLAUDE.md` + `ESTADO.md` |
| `TABLATURA/` | **TABLATURA**, editor de tablatura para guitarra (estética de las apps de Juan, todo en español; exporta PNG, PNG transparente negro/blanco y SVG; a corto plazo, integración con Remotion) | Prototipo (18/11/2026) | No | `CLAUDE.md` + `ESTADO.md` |
| `ideas/` (resto: `avatar-profe`, `esquemas-web-2`, `musinoticias`, `video-ia`, `comunidad-prototipo`) | Bocetos de 1–2 archivos | Ideas, no son proyectos | No | `CLAUDE.md` |
| `BOMBO/`, `DIAGRAMAS_MASTIL/`, `HOJAS_ARREGLOS/`, `MACHETE_MODAL/` | Las herramientas de la web, **una carpeta por app** con todo adentro | Publicadas (se editan acá). **Machete Modal tiene cambios sin publicar** (rehecho el 22/11/2026: tres modos Canciones · Progresiones · Editor de cifrado, y los temas con estructura v2: `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`) | `node publicar-en-web.mjs <APP>` | `CLAUDE.md` de cada una |
| `_comun/` | Motor compartido de las herramientas (teoría, mástil, escalas, ayuda guiada) y base visual de la web | Publicado | Ídem (avisa: lo usan todas) | `_comun/CLAUDE.md` |

## APPS.bat — la pantalla para usar todas las apps (2026-11-18)
**Doble clic en `APPS.bat`** (o su acceso directo en el escritorio: clic derecho > Enviar a > Escritorio): abre **una ventana propia** con todas las apps juntas, **sin internet**, parecida a EDITOR_IA: **fichas abajo, solo íconos** (el nombre aparece al pasar el mouse; `Ctrl+1…7` cambia de ficha) y **cada app queda viva** al cambiar de ficha. Fichas: Diagramas de mástil · Hojas de arreglos · **Tablatura** · QUINT · bubbletronome · Machete Modal · Metrónomo de bombo legüero. Para sumar una ficha: una línea en `HERRAMIENTAS` de `lanzador.html`.
- Qué hace el `.bat`: (1) arma TABLATURA si falta o si cambió su código (`TABLATURA/app/dist/`, no va a git); (2) arranca `servidor-apps.mjs` (puerto 4200) en una ventana minimizada, o reutiliza el que ya esté abierto; (3) abre `http://localhost:4200/lanzador.html` como ventana de aplicación (Chrome o Edge).
- **Cambios para la web:** no hay ficha ni pantalla para eso (es cosa de Claude, no de Juan). Cada cambio que se haga en una app se anota en **`CAMBIOS_PARA_LA_WEB.md`**, con las reglas de ese archivo, para llevarlo a la web con `publicar-en-web.mjs` sin problemas.
- Lo que se ajuste en una app se hace **acá, en su carpeta** (regla de siempre); la pantalla APPS solo las muestra.

## El índice y el servidor local
`index.html` es el selector de apps (con notas), servido por `servidor-apps.mjs` en `http://localhost:4200` (`INICIAR_APPS.bat`). **No abre con doble clic**: las apps son módulos y piden servidor. Las notas van a `_notas/notas.json`. Para sumar una app o una idea: una entrada en `catalogo.json` y su carpeta con `CLAUDE.md` y `ESTADO.md`. `README.md` describe todo el repo.

## Publicar en la web (leer antes de tocar `JNGUITARRA_V2`)
**Antes de llevar algo: leer `CAMBIOS_PARA_LA_WEB.md`** (la lista de lo cambiado y las reglas para anotarlo).
**Las apps se editan solo acá.** Para llevar un cambio a la web: `node publicar-en-web.mjs <APP>` (vista previa, no escribe) y luego `--aplicar --verificar`. **Nunca copiar archivos a mano a `JNGUITARRA_V2`** ni editar ahí las apps: aparece un conflicto. Guía completa y recetas: `PUBLICAR_EN_WEB.md`. Cada app tiene un `app.json` que mapea sus archivos a la web.

## Respaldo
`APPS/` es un repo git con remoto `https://github.com/nievajuan6-svg/APPS_BACKUP.git` (privado, rama `main`). No se suben `node_modules/`, `.venv/` ni `.next/` (ver `.gitignore`).

## Regla de oro para Quint
**No editar `JNGUITARRA_V2/public/apps/quint/assets/*.js` a mano**: es el build que sirve la web. El código fuente TypeScript original se perdió; hoy se trabaja sobre `QUINT/recuperado/` y se publica con un script. Detalle y pasos en `QUINT/CLAUDE.md`.

**Nota de nombres:** la carpeta `QUINT/` se llamó `CIRCULOS/` hasta el 12/10/2026 (y «APP_CIRCULOS» en los primeros documentos). Los textos históricos de `MOTOR_TEORIA/` y `ideas/tonnetz-plano/` que dicen `CIRCULOS` se refieren a QUINT; se dejaron como estaban.

## Al agregar una app nueva
Crear su carpeta con un `CLAUDE.md` de ficha (qué es / dónde vive y qué se publica / qué NO tocar / cómo probar) y un `ESTADO.md` (plantilla en `estandares/plantillas/`), sumar una fila acá y una entrada en `catalogo.json`; después `node estandares/generar-inventario.mjs` y actualizar `docs/LEEME.md`.

## El panel (`index.html`) es la bitácora del repo
Se abre con `INICIAR_APPS.bat` en `http://localhost:4200` y se actualiza solo (cada 15 s y al volver a la pestaña). Qué es automático y qué no:
- **Automático:** la actividad (cada commit con las carpetas que tocó), cuántos archivos de cada carpeta están **sin guardar en git**, el «último cambio» de cada fila, las apps nuevas con `app.json` (aparecen como «sin catalogar») y las carpetas del repo que falten en el catálogo.
- **A mano, una vez por cosa nueva:** una entrada en `catalogo.json` (nombre, tipo, estado, enlaces). Es un JSON, no hay que tocar el HTML.
- **A mano, cuando haga falta:** entradas de la pestaña Bitácora (decisiones, cosas que git no cuenta); se guardan en `_notas/bitacora.json`.
- **Regla de trabajo:** al terminar una tanda de cambios, hacer el commit (con un mensaje que explique qué y para qué): eso es lo que llena la bitácora. Lo que no se commitea solo aparece como «N sin commit».

## Mapa del repo y cómo se mantiene (13/10/2026)
- **`INVENTARIO.md`**: todo lo que hay y su estado (se genera desde `catalogo.json`: `node estandares/generar-inventario.mjs`). **`ESTADO.md`** en cada módulo: etapa, perfil, próximo paso (plantilla en `estandares/plantillas/`; QUINT todavía no tiene: no se toca por ahora).
- **`docs/RENOMBRES.md`**: de dónde a dónde se movió cada cosa. **`docs/LEEME.md`**: el índice de la documentación; **`docs/cerrados/plan_orden.md`**: el plan de orden (ejecutado). **`docs/decisiones/`**: ADR. **`docs/revisiones/`**: informes de las skills.
- **Antes y después de mover carpetas:** `node estandares/verificar-repo.mjs --guardar foto.json` y luego `--comparar foto.json` (enlaces del panel, páginas y archivos de las apps, temas: tienen que dar idénticos), más `node publicar-en-web.mjs` (vista previa: no tiene que aparecer nada nuevo).
- Las apps, `_comun/`, `MOTOR_TEORIA/` y `GENERADOR_CONTENIDO/` **conservan su nombre**; QUINT no se toca.
