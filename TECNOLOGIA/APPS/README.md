# APPS · JNGuitarra

Las aplicaciones, ideas de aplicaciones, juegos y tests de **Juan Nieva** ([jnguitarra.com](https://jnguitarra.com)), todo pensado para guitarristas.
Este repo es el **respaldo y el taller** de esas apps: acá se prueban y se hacen experimentos antes de llevarlos a la web.

> Repo privado. Lo que está publicado en la web vive en el repo `JNGUITARRA_V2`; esto es su fuente de trabajo y su copia de seguridad.

## Cómo usarlo

Hace falta [Node.js](https://nodejs.org) (versión 22 o más nueva). Nada más: no hay que instalar dependencias.

1. Doble clic en **`INICIAR_APPS.bat`** (o `node servidor-apps.mjs`).
2. Se abre **http://localhost:4200**: un índice con todas las apps, ideas y tests, para abrirlas, probarlas y **tomar notas**.

Todo funciona **sin conexión**, igual que en la web. Las notas se guardan en `_notas/notas.json` (queda en el repo).

## Qué hay

### Apps (publicadas en la web)
| App | Qué es |
|---|---|
| **QUINT** (`QUINT/`) | El círculo de quintas convertido en un motor de anillos: armonía, escalas, acordes, armonía negativa, modulador y Tonnetz. |
| **Machete Modal** | Elegís un standard (1.410 temas) y lo estudiás con su machete: cifrado, compases, escalas por acorde y exportación a PNG/PDF. |
| **Metrónomo de bombo legüero** | Chacarera, zamba, vidala, cueca y chaya: elegís el ritmo, ajustás el tempo y armás tu patrón. |
| **Diagramas de mástil** | Diagramas de acordes, escalas y posiciones sobre el mástil, para descargar o imprimir. |
| **Hojas de arreglos** | Hojas de arreglo completas, acorde por acorde. |

Las cuatro últimas viven también en la web; cada una tiene **su carpeta** acá (`BOMBO/`, `DIAGRAMAS_MASTIL/`, `HOJAS_ARREGLOS/`, `MACHETE_MODAL/`) y funciona sin conexión.

### Juegos
Todavía no hay ninguno. Cuando exista el primero, va a tener su carpeta y su tarjeta en el índice.

### Tests
- `ideas/tests-sueltos/test-de-nivel.html` — «¿Qué camino seguir?», para ubicar a cada persona en el camino de la escuela.
- `ideas/tests-sueltos/porque la mayoria se traba.html` — estadísticas del aprendizaje de guitarra.

### Ideas y proyectos por arrancar
- **Plano** (`ideas/tonnetz-plano/`) — el Tonnetz de Euler en un plano infinito. Hay plan completo, sin código.
- **Boceto de la comunidad, avatar profe de guitarra, esquemas de la web, musinoticias, video + IA** (`ideas/`).
- **bubbletronome** (`BUBBLETRONOME/`) y **bubbletuner** (`BUBBLETUNER/`) — metrónomo de burbujas y afinador de guitarra; son apps (Beta, por publicar en la web).
- **triadfall** (`Juegos/triadfall/`) — juego de tríadas con menú y círculo de quintas.

### Motor y herramientas de trabajo
- **Motor de teoría** (`MOTOR_TEORIA/`) — la teoría musical de QUINT (notas, intervalos, escalas, acordes) explicada en prosa y JSON, para reimplementarla en apps nuevas. Adentro: `datos/` (los 1.410 temas y lo importado) y `herramientas/` (el **lector de partituras con Claude**, con su revisor y exportador a Machete Modal, y el importador OCR).
- **Panel de contenido** (`GENERADOR_CONTENIDO/`) — organizador local de tareas y contenido de la escuela.

## Estructura

```
APPS/
├── index.html · servidor-apps.mjs · INICIAR_APPS.bat    el índice y el servidor local (sin conexión)
├── QUINT/ BOMBO/ DIAGRAMAS_MASTIL/ HOJAS_ARREGLOS/ MACHETE_MODAL/    una carpeta por app (con su app.json)
├── _comun/                motor compartido de las herramientas + base visual de la web
├── publicar-en-web.mjs    lleva una app a la web, con vista previa y respaldo  → PUBLICAR_EN_WEB.md
├── MOTOR_TEORIA/          teoría musical (data/) · datos/ (repertorio, importados) · herramientas/ (lector-partituras, importador-ocr)
├── GENERADOR_CONTENIDO/   panel local de contenido
├── ideas/                 bocetos, tests sueltos, Tonnetz plano, metrónomo circular
├── catalogo.json          la lista que alimenta el panel (índice y bitácora); de ahí sale INVENTARIO.md
├── estandares/            checklist profesional, definición de terminado, plantillas y verificar-repo.mjs
├── .claude/skills/        las 7 skills de revisión
├── docs/                  planes, decisiones (ADR), informes de revisión, RENOMBRES.md
└── _notas/                las notas del índice y las entradas a mano de la bitácora
```

**Las apps se editan acá. La web recibe los cambios solo cuando vos lo decidís**, con `publicar-en-web.mjs`. Guía: [`PUBLICAR_EN_WEB.md`](PUBLICAR_EN_WEB.md).

## Trabajar con QUINT

QUINT se edita en `QUINT/recuperado/index.formateado.js`; el servidor local lo carga directo, así que **editás y recargás**. Para llevar un cambio a la web, ver `QUINT/CLAUDE.md`.
El código fuente TypeScript original de QUINT se perdió: hoy el repo de la web solo sirve el build, y este repo guarda la versión editable.

## Llevar una app a la web

Nunca se copia a mano. Se usa el script, que muestra qué va a pasar antes de tocar nada, hace respaldo y se frena ante cualquier conflicto:

```
node publicar-en-web.mjs BOMBO              # vista previa
node publicar-en-web.mjs BOMBO --aplicar --verificar
```

Todo el detalle (conflictos, cómo deshacer, qué nunca se toca) está en [`PUBLICAR_EN_WEB.md`](PUBLICAR_EN_WEB.md).

## Documentación

Empezá por [`docs/LEEME.md`](docs/LEEME.md) (el índice de todo) y [`docs/CONTEXTO_PARA_SESIONES.md`](docs/CONTEXTO_PARA_SESIONES.md) (el contexto para una sesión nueva, de una persona o de un LLM). Estado y próximos pasos: [`docs/PROXIMOS_PASOS.md`](docs/PROXIMOS_PASOS.md).

## Notas

- Cada carpeta de app tiene su `CLAUDE.md` con la ficha: qué es, dónde se publica, qué no tocar y cómo probarla.
- `node_modules/`, `.venv/` y `.next/` no se suben: se regeneran.
