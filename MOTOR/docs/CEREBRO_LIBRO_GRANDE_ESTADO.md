---
tipo: traspaso-para-claude
estado: vigente
actualizado: 2026-11-28
---
# El «cerebro» de Juan (visor, Libro grande, IA local): qué pasó, qué quiere, qué falta

**Es un documento para Claude** (Juan no lo lee; lo que Juan lee va dentro del visor). Leelo al empezar cualquier sesión sobre el visor, los libros en JSON, Ollama o el respaldo.

## 1. Lo que Juan quiere lograr (con sus palabras, resumido)
- «Un verdadero motor, y para armarlo tengo que verlo»: buscar un concepto (progresión, drop 3, qué es una negra) y ver **en una sola pantalla de widgets**: el concepto con el **texto textual de la fuente copiado en la app** (no un link), fichas relacionadas (estilo Obsidian), diagramas ya digitalizados de sus libros, ejemplos de progresiones, canciones reales, y lo que existe en un libro pero **no está pasado a JSON, marcado FALTA**.
- **Los libros organizados como JSON** para que el sistema arme las fichas solo (no cientos de fichas a mano). Libros: el suyo («Entender la Guitarra»), Okazaki, Ted Greene; después más libros con diagramas y tablaturas, leídos con un modelo local.
- **Un solo buscador por palabras + la IA local** (Ollama, «mini NotebookLM propio»): responde solo con sus libros/fichas, con citas, en todos los modos. Nada de filtros, botones ni cajas de notas de más.
- Fichas repetidas por temática se **unifican**; si hay dos conceptos distintos, van los dos dentro de una ficha, cada uno con su fuente.
- Después: sistema de arreglos Ted Greene (Machete Modal → Hojas de arreglos), avatar de Juan en Ollama (pequeño), respaldo en disco externo.

## 2. Reglas para próximas sesiones (ya también en CLAUDE.md raíz 14b y MOTOR/CLAUDE.md)
1. **Nada de `.md` sueltos para que Juan lea.** Todo lo que lee va en `MOTOR/visor-arboles.html`. Los `.md` son para Claude.
2. Las fichas llevan **texto textual de la fuente** (con su página), nunca explicación adivinada ni solo un enlace.
3. **No sumar filtros, botones ni desplegables.** Un buscador, widgets, la caja de la IA.
4. Lo que existe en un libro y no está en JSON se muestra **FALTA** (o PARCIAL); no se oculta.
5. Priorizar **su libro** (peso x1,7 en el buscador). «Drop 3» no es Ted Greene: Ted solo aparece en progresiones.
6. Solo la IA local para datos del motor; no mandar contenido a servicios externos.
7. Antes de entregar: probar con el servidor de pruebas (`VISOR_PUERTO=4399`) y volcar el DOM con Chrome headless; decir «sin probar» si no se pudo. No commit/push sin que Juan lo pida.
8. Ids de fichas: sin `:` ni comas.
9. Respaldo: no borrar nada de la PC hasta verificar la copia en D con Juan y con su OK por grupo.

## 3. Qué hay hecho (dónde está)
- **Visor:** `herramientas/visor-arboles/` → `okazaki-vista.js` (modo Libro grande, widgets, `inicio()` con todo lo FALTA), `plantilla.html` (barra, caja «Preguntale a la IA», panel flotante, CSS `.lg-*`), `construir.mjs` (incrusta datos), `servidor.mjs` (`/api/buscar`, `/api/temas`, `/api/img`, `/api/preguntar` NDJSON), `buscador.mjs` (BM25 sobre ~3.634 pasajes: libros-md, fichas, Okazaki traducido, Ted). Abrir: `ABRIR_VISOR_ARBOLES.bat` (puerto 4311); `#grande=<búsqueda>`.
- **Datos:** `datos/importados/okazaki/okazaki-textos.json` (167 págs con traducción `es`), `datos/importados/ted-greene/textos.json` (págs 2–16, solo la 16 traducida, + `indice` de capítulos), 10 fichas nuevas en `biblioteca/conceptos/`, páginas 99–102 de la biblioteca de acordes de su libro renderizadas como imagen (`libros-md/_figuras/.../p099-1…p102-1.png`).
- **Ollama:** `D:\OLLAMA\` (programa portátil, `modelos/`, `LEEME.md`, `lector-de-libros/`, `avatar-de-juan/`, `modelfile/`). Modelos bajados: `qwen2.5:3b-instruct` (chat) y `bge-m3` (embeddings, todavía sin usar). Solo CPU (15,7 GB RAM): lento (~40 s por respuesta de prueba). No hace falta Docker.
- Planes: `docs/planes/PLAN_ARREGLO_AUTOMATICO_TED_GREENE.md`, `../DIRECCION/PLAN_RESPALDO_Y_DISCO_EXTERNO.md`.

## 4. Pendiente (en este orden sugerido)
1. **Chat de Ollama sin verificar del todo:** la prueba «qué es un drop 3» tardó 42 s pero el script de prueba no capturó texto. Revisar: ¿devuelve vacío o falló mi lectura del stream? Probar con `curl` o desde la caja del visor; si el 3B redacta flojo, probar un 7B o usar `bge-m3` para mejorar el recuerdo.
2. **Respaldo en disco D (COPIA TERMINADA 2026-11-28; lista de qué sacar de la PC y pasos en `DIRECCION/PLAN_RESPALDO_Y_DISCO_EXTERNO.md`, sección «ESTADO AL 2026-11-28»; Juan dirá «continuamos con el disco»):** la copia directa de Juan quedó colgada al 80 %. Faltaban `TRABAJO`, `_ARCHIVO` y casi toda `node_modules` de `TECNOLOGIA`. Se lanzó `robocopy /E /XO` (solo agrega) con log en `D:\OLLAMA\logs\completar-copia.log`. Falta: verificar conteos/tamaños por carpeta (sobre todo ADMIN, MI_LIBRO, SOPORTE, EXPORT, CRUDOS), ver conflicto de letra D con `D:\OLLAMA`, y recién con su OK por grupo proponer qué sacar de la PC.
3. **Biblioteca de acordes de su libro (págs. 99–102)** a JSON (Drop 2, Drop 3, Drop 2 y 4, inversiones, 6 especies, etiquetas tipo T735): es hoy solo imagen (FALTA como dato). Recomendado como primer libro organizado; esperar OK de Juan.
4. **Unificar fichas repetidas** (esperando OK): Lectura de cifrado y partitura + Letras cifrados y partituras; Tocar con otros músicos + Contribuciones con músicos amigos + Dos guitarras rítmica y líder; Modo menor + Melódica menor y sus modos; Improvisación + Improvisación sobre cambios ii–V–I.
5. Copiar texto de fuente a las 73 fichas antiguas (solo las de Okazaki/Ted lo tienen).
6. Traducir Ted págs. 2–15; mover `FICHA_TED_GREENE.md` y el plan de respaldo al visor (son para Juan).
7. Pulir visor: probar con mouse real; revisar «drop 2», «drop 2 y 4», «progresión»; ruido del widget Estado.
8. Arreglo automático Ted Greene (después de 1–2 capítulos); crear `avatar-juan` (`ollama create`); probar lector de libros con Qwen2.5-VL (no instalado); usar los wav de percusión de Guitar Rig 7 (ver memoria; chequear licencia NI).
9. Sin commitear: todo este trabajo está sin commit.

## 5. Lecciones de la sesión
- Juan corrige rápido el exceso: pidió **menos** (buscador + IA), no más controles.
- Ver el resultado real importa: casi todos los ajustes salieron de que Juan buscó algo y vio que «no tenía nada que ver».
- Windows: heredocs con escapes fallan (usar Write + script), comandos bash largos se rechazan, winget colgó (usar zip oficial con curl), Chrome headless del Remotion sirve para volcar DOM/capturas.
