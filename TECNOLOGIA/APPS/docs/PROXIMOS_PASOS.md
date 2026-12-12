# Estado y próximos pasos del repo APPS

Documento **vivo**: se actualiza al cerrar cada tanda de trabajo. Última actualización: **22/11/2026** (Triadfall: ver abajo). Para el contexto completo de una sesión nueva: `CONTEXTO_PARA_SESIONES.md`. Para encontrar cualquier documento: `LEEME.md`.

> **22/11/2026 · Triadfall pausado:** 5 modos nuevos en Fácil (armar, SCALES, progresiones, Misiones, Cascadas), con tiempo, puntaje y guardado sin Vercel. Commit `1a8338a`. Pendiente antes de la web: migración `0119`, probar con cuenta real y en celular, escuchar los sonidos. Se retoma cuando Juan diga → `Juegos/triadfall/ESTADO.md`.

## 1. Qué es este repo
El **taller y el respaldo** de las apps de Juan Nieva (jnguitarra.com): acá se editan, se prueban sin conexión y se llevan a la web con un script. La web (`JNGUITARRA_V2`) es **otro repo** con su propio deploy: este no la toca salvo con `publicar-en-web.mjs`. La visión de Juan es **una super app integrada**, armada de a poco (primero para uso personal; si resulta buena, se comparte). Decisión: `decisiones/ADR-001-super-app-en-un-solo-repo.md`.

## 2. Cómo abrir cada cosa
Todo anda sin internet. Parado en `APPS/` (más detalle y explicación de la terminal desde cero: `MOTOR_TEORIA/herramientas/lector-partituras/TUTORIAL_PASO_A_PASO.md`, Anexo A).

| Quiero… | Doble clic | Terminal | Puerto |
|---|---|---|---|
| El panel (índice, apps, bitácora) y Machete Modal, QUINT, bombo… | `INICIAR_APPS.bat` | `node servidor-apps.mjs` | 4200 |
| Leer páginas de un libro con Claude | `MOTOR_TEORIA/herramientas/lector-partituras/extraer_libro.bat` | ver el tutorial | — |
| Revisar y corregir lo leído (editor de SVG) | `…/lector-partituras/iniciar_revisor.bat` | `node MOTOR_TEORIA/herramientas/lector-partituras/editor/servidor.mjs` | 4300 |
| Pasar lo revisado a Machete Modal | `…/lector-partituras/exportar_a_machete.bat` | `node …/lector-partituras/exportar.mjs [--escribir]` | — |
| El importador OCR (el viejo) | `MOTOR_TEORIA/herramientas/importador-ocr/iniciar.bat` | — | 8765 |
| El panel de contenido de la escuela | `GENERADOR_CONTENIDO/panel-guitarra/INICIAR.bat` | `npm start` ahí | 3210 |
| Ver qué cambiaría al publicar en la web | — | `node publicar-en-web.mjs [APP]` (solo vista previa) | — |

Entorno de Python (solo importador y lector): `MOTOR_TEORIA/.venv` (no se sube a Git). Si se clona el repo en otra compu: `cd MOTOR_TEORIA`, `python -m venv .venv`, `.venv\Scripts\pip install pymupdf` (lector) y `-r herramientas\importador-ocr\requirements.txt` (importador).

## 3. Comprobaciones (antes y después de tocar carpetas o documentos)
- `node estandares/verificar-repo.mjs --guardar foto.json` y luego `--comparar foto.json`: enlaces del panel, páginas y archivos de las apps, temas. Tienen que dar idénticos.
- `node estandares/verificar-docs.mjs`: que todas las rutas escritas en los documentos vivos existan.
- `node publicar-en-web.mjs`: la vista previa no tiene que mostrar nada nuevo salvo lo que se quiere publicar.
- `node estandares/generar-inventario.mjs`: regenera `INVENTARIO.md` desde `catalogo.json`.

## 4. Estado por sistema
| Sistema | Estado | Dónde |
|---|---|---|
| Apps publicadas (QUINT, Machete Modal, bombo, diagramas, hojas) | Beta (declarado por Juan). **QUINT: no se toca por ahora** | cada carpeta; `INVENTARIO.md` |
| Machete Modal con temas de estructura (ritornelos, casillas, `%`, posición de acordes) | Hecho **acá**; **sin publicar a la web** (4 archivos pendientes en la vista previa del publicador). Sin estructura, la hoja sale idéntica (comprobado en los 1.410 temas) | `MACHETE_MODAL/`, `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md` |
| Lector de partituras con Claude + revisor + exportador | Prototipo funcionando. Probado con 9 páginas del libro de folclore (de 225); **nada revisado todavía** | `MOTOR_TEORIA/herramientas/lector-partituras/` |
| Los 1.410 temas de jazz | Sin tocar; plan escrito | `MOTOR_TEORIA/docs/planes/plan_1410.md` |
| Importador OCR | Prototipo en uso local; el lector con Claude lo reemplaza para partituras | `MOTOR_TEORIA/herramientas/importador-ocr/` |
| Panel (`index.html`) + bitácora | Funcionando; se alimenta de git y de `catalogo.json` | raíz |
| Estándares y revisiones | Checklist, definición de terminado, plantillas y 7 skills creadas; **ninguna revisión corrida todavía** | `estandares/`, `.claude/skills/` |
| Supabase | **No se tocó.** Cambio aditivo pensado (formato_version 2), sin decidir ni aplicar | `plan_1410.md`, `formato_tema_v2.md` |

## 5. Próximos pasos (en orden recomendado)
1. **Guardar todo en Git** y subir al respaldo (`git push`): lo hace Juan a mano. El panel muestra en «Bitácora → Sin guardar en git» lo pendiente.
2. **Leer y revisar el libro de folclore** (prioridad de Juan): `extraer_libro.bat` por tandas (por ejemplo 41–60), revisar en el revisor, aprobar y revisar; exportar y verlo en Machete Modal. Antes de leer el libro entero, mirar 10 páginas variadas y decidir si el nivel de error sirve.
3. **Pruebas automáticas del núcleo** del lector (`node --test`): normalizar cifrados, secciones, posiciones, exportación. Hoy lo nuevo solo se probó a mano.
4. **Un solo dibujo**: el revisor (`nucleo/svg-core.mjs`) y Machete (`hoja.js` + `dibujo.js`) dibujan por separado; unificar con una prueba que compare ambos.
5. **Validar el esquema** al guardar en el revisor y al exportar; medir al lector con `_original` vs corregido.
6. **Correr las revisiones** del repo (las skills de `.claude/skills/`): primero `revisar-datos-y-privacidad` sobre el lector/revisor; `triage-idea` sobre `ideas/`.
7. **Publicar a la web** los cambios de Machete cuando haya temas v2 aprobados (`publicar-en-web.mjs MACHETE_MODAL`, vista previa primero; el cambio de la web y de la base lo decide Juan).
8. **Los 1.410 de jazz** con el mismo sistema (`plan_1410.md`), empezando por una prueba de 50 temas.
9. **Base de temas en Supabase** y la columna `estructura`: preparar el SQL y mostrárselo a Juan **antes** de aplicar nada.

## 6. Decisiones y pendientes de Juan
- `QUINT/build-publicado/` (respaldo del build anterior; sus imágenes están duplicadas en `build-web/`): ¿se conserva o se archiva? Se dejó como estaba.
- `ESTADO.md` de QUINT: falta; no se creó para no tocar esa carpeta.
- `TRABAJO/LIBROS/` (el PDF de 27 MB, fuera de Git): ¿respaldo aparte?
- Los 3 libros de FOLKLORE del importador viejo necesitan decidir tonalidad (`MOTOR_TEORIA/docs/planes/plan_proximospasos.md`).
- Los tests del importador: 2 fallan desde antes porque apuntan a un PDF que no está en esta compu (`herramientas/importador-ocr/tests/test_servidor.py`, constante `PDF`).

## 7. Reglas para no romper la web
- **Las apps se editan SOLO acá.** Nunca a mano en `JNGUITARRA_V2`.
- **Llevar algo a la web es siempre un paso aparte**, con `node publicar-en-web.mjs <APP>` (vista previa) → `--aplicar --verificar`. Hace respaldo, se frena ante un conflicto, solo escribe en 7 lugares de la web y **jamás** toca pagos, mails, login, permisos ni la base de datos. Detalle: `../PUBLICAR_EN_WEB.md`.
- El servidor local **no sabe dónde está la web**: solo lee las carpetas de acá.
- Después de publicar: `npm run build` y probar en la web, anotar en la bitácora de la web y recién ahí commit y push (el deploy arranca con el push). La web tiene su tag de retorno `v-estable-pagos-mail-login-2026-09-14`.
- Para experimentar sin miedo: copiar la app a una carpeta nueva y trabajar ahí.
