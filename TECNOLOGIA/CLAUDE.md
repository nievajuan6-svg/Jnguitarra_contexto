# TECNOLOGIA/ — la web y las apps (2026-11-08)

## Qué hay
| Carpeta | Qué es | Ficha |
|---|---|---|
| `JNGUITARRA_V2/` | **La web completa y la plataforma de cursos** (Next.js 15, Supabase, Mercado Pago, Resend, Vercel). Se publica sola al subir a `main` | `JNGUITARRA_V2/CLAUDE.md`, `AGENTS.md`, `docs/reglas/` |
| `APPS/` | Mini-apps y juegos de teoría (QUINT, Machete Modal, Bombo, Diagramas de mástil, Triadfall, Bubbletronome…), con su servidor local (`servidor-apps.mjs`, puerto 4200) y `publicar-en-web.mjs`. El código JS común de teoría: `APPS/_comun/motor/` | `APPS/CLAUDE.md` |
| *(el archivo de la web y los respaldos viejos se mudaron a `../_ARCHIVO/`; solo consulta)* | — |
| `BACKUP/`, `IMAGES/` | Respaldos e imágenes de la web | — |
| `paleta_colores_jnguitarra.md`, `PALETAJNGUITARRA.png` | La paleta de la marca | — |

El motor teórico (teoría y datos que leen las apps) se mudó a `../MOTOR/` el 2026-11-08; las apps lo leen desde ahí (`../../MOTOR/data/`). `CLAUDE_jnguitarra_viejo.md` es la nota anterior de esta carpeta.

## Reglas de esta área (y qué NO tocar)
- Pagos, mails y login de la web: solo con pedido explícito y siguiendo `JNGUITARRA_V2/docs/reglas/areas-criticas.md`.
- Las apps ya publicadas en la web no se modifican para otros fines: se reutilizan copiando.
- Las apps se editan **solo en `APPS/`** y se llevan a la web con `APPS/publicar-en-web.mjs`. Nunca se copian a mano a `JNGUITARRA_V2` (`APPS/CLAUDE.md`). QUINT no se toca por ahora.
- Las reglas propias de la web están en `JNGUITARRA_V2/docs/reglas/` (empezar por su `LEEME.md`).
- **PC primero, web liviana (Juan, 13/11/2026):** todo proyecto nuevo prioriza el flujo de trabajo en la PC y no gasta CPU de Vercel salvo que sea imprescindible. Regla completa: `JNGUITARRA_V2/docs/reglas/servidores.md` §0. Plan: `JNGUITARRA_V2/docs/plan_web_liviana.md`.

## Proyectos y dónde retomarlos
- **Web:** lo abierto en `JNGUITARRA_V2/docs/pendientes.md` (+ `docs/plan_proxima_sesion.md`); la historia en `JNGUITARRA_V2/docs/bitacora.md` (comando `/bitacora`).
- **Apps:** `APPS/docs/PROXIMOS_PASOS.md` y el `ESTADO.md` de cada app.
- Resumen de la empresa: `../memory.md`.

## Cómo probar
- Web: `cd JNGUITARRA_V2 && npm run typecheck && npx vitest run`.
- Apps: `cd APPS && node servidor-apps.mjs` (http://localhost:4200); Triadfall: `node Juegos/triadfall/pruebas/logica.test.mjs`.

## Herramientas de esta área
Ver `../HERRAMIENTAS.md` (web: «Informe para Claude», Links para redes; apps: servidor local, publicador).

Siguiente ficha: `JNGUITARRA_V2/CLAUDE.md` · `APPS/CLAUDE.md`.
