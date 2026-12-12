---
name: auditar-repo
description: Audita el repo (archivos largos, código muerto, CSS sin uso, proyectos sin ficha de documentación y coautoría de Claude) y deja un reporte priorizado SIN tocar nada. Usar cuando Juan pida "auditá el repo", "revisá código muerto", "archivos muy largos", "limpieza", o cada tanto para mantener el orden.
---

# /auditar-repo

Auditoría en **dos fases separadas** (principio 8 de `CLAUDE.md`): primero se mide y se reporta; recién después, y solo con el OK de Juan, se arregla **de a un tema por vez**.

## Fase 1 — Medir (solo lectura; no se edita, no se borra, no se commitea)

Ejecutar todo desde `JNGUITARRA_V2/`. Excluir siempre `node_modules`, `.next`, `.git`, `out`, `dist`, `docs/archivo` y los bundles compilados (`public/apps/quint/assets/*.js`).

1. **Coautoría de Claude (siempre primero).** Juan pidió que NUNCA quede.
   - Archivos: buscar `Co-Authored-By`, `Generated with .*Claude`, `noreply@anthropic.com`, `Claude-Session`, `claude.com/claude-code`. Cada hallazgo se clasifica: *accidental* (se borra en la fase 2) o *cita legítima* (por ejemplo la bitácora del 03/09/2026 que cuenta la limpieza de trailers: se lista y se deja).
   - Commits sin publicar: `git log origin/main..HEAD --format='%h %s%n%b'` y buscar los mismos textos.
   - Historia ya publicada: **solo avisar** cuántos commits la tienen. Reescribir historial y hacer push forzado lo decide Juan (el 03/09/2026 Vercel bloqueó deploys por esto; `docs/archivo/bitacora-2026-09.md`).
2. **Archivos largos.** Contar líneas de `.ts/.tsx/.js/.css` con git (`git ls-files`). Umbral de la casa: ~200 líneas. Separar en: código propio / tests / CSS / **portados** (`public/herramientas/*`, `src/herramientas/*/marcado.ts`: no se parten) / bundles. Reportar los de >500 y los 300–500 que mezclen responsabilidades. Los de 200–300 no se parten salvo que mezclen cosas.
3. **Código muerto.** `npx knip` (o `depcheck` para dependencias). Revisar **a mano** cada hallazgo antes de listarlo: Next.js carga por convención `page.tsx`, `layout.tsx`, `route.ts`, `middleware.ts`, `loading.tsx`, `error.tsx`, `not-found.tsx` y los scripts de `package.json`; los archivos de `public/` los referencia el marcado por `id`/ruta. Nunca marcar como muerto algo que solo se usa por string.
   Falsos positivos ya conocidos de `knip` en este repo (no listarlos): todo `public/herramientas/**` y `public/apps/quint/**` (los carga el marcado por ruta), `docs/comunidad/prototipo/**` (prototipo navegable), `scripts/*.mjs` (se corren a mano, están citados en `docs/`) y `eslint-config-next` (lo usa `eslint.config.mjs` por nombre de string). Confirmar cada candidato real con `git grep` del nombre del archivo y de su ruta antes de reportarlo.
4. **CSS sin uso.** Clases definidas en `src/estilos/` que ningún `.tsx`/`.ts`/`.html` referencia. Reportar por archivo CSS; no borrar sin mirar (hay clases armadas por template string).
5. **Fichas de documentación.** Toda carpeta de proyecto en `TECNOLOGIA/` (`APPS/*`, `ARCHIVO/*`) debe tener `CLAUDE.md` con: qué es / dónde vive y qué se publica / qué NO tocar / cómo probar. Toda app de `APPS/` debe figurar en `APPS/CLAUDE.md`. Todo archivo o carpeta dividido en una fase 2 anterior debe figurar en el mapa (`docs/arquitectura.md` o la ficha de su zona). Verificar también que lo que dice `docs/arquitectura.md` siga siendo cierto en los puntos que se tocaron (rutas, estado de funciones).
6. **Peso de lo que se descarga** (opcional, si Juan lo pide): `npm run build` y mirar el tamaño de las rutas.

### Reporte
Escribirlo en el chat (o en `docs/auditorias/AAAA-MM-DD.md` si Juan lo pide), agrupado por **riesgo**:
- 🟢 seguro (comentarios, código sin referencias confirmadas, coautoría accidental en archivos)
- 🟡 revisar (hallazgos de `knip` con duda, CSS posiblemente sin uso)
- 🔴 zona delicada (pagos, mail, login, cohortes: `docs/reglas/areas-criticas.md`) — nunca se arregla sin visto bueno explícito

Cada ítem lleva: archivo, qué se encontró, por qué se cree que está muerto/largo, y qué se propone.

## Fase 2 — Arreglar (solo lo que Juan apruebe, de a un tema)

Reglas para no romper nada:
1. Rama aparte desde `main`, **sin push** (el push lo hace Juan). `npm run typecheck`, `npm test` y `npm run lint` en verde **antes** de tocar; si ya fallaban, se anota como línea base.
2. **Mover, no reescribir.** Dividir un archivo = cortar bloques tal cual a archivos nuevos, sin cambiar lógica, nombres ni JSX. Refactor y arreglos de bugs van en pasos distintos.
3. El archivo original queda como índice que **re-exporta lo mismo**, para que ningún `import` del resto del repo cambie.
4. De a un archivo por vez, de menor a mayor riesgo. Áreas críticas (cohortes, pagos, mail, login) al final y con OK explícito; comparar contra el tag `v-estable-pagos-mail-login-2026-09-14`.
5. Tras cada paso: `typecheck` + `test` + `lint` (y `test:e2e` si se tocó cohortes/login). Si algo falla, se revierte ESE paso solo.
6. Un commit por tema, **sin trailers de Claude** (ni `Co-Authored-By` ni `Generated with`). Entrada de `docs/bitacora.md` por tema (skill `/bitacora`).
7. No se tocan: portados, bundles, archivos de alumnos/cohortes/grabaciones, `_basura_revisar`.
8. Borrar código muerto solo si `knip` + búsqueda de texto (`Grep` del nombre) coinciden en que no se usa, y de a poco.
9. Al terminar, volver a correr la fase 1: tiene que dar coautoría sin hallazgos accidentales y todas las fichas al día.

## Qué NO hacer
- No instalar `knip`/`depcheck` como dependencia del proyecto sin avisar: se corren con `npx`.
- No crear archivos de reporte dentro de `src/`.
- No inventar el contenido de una ficha: lo que no se pueda confirmar se marca «a confirmar con Juan».
