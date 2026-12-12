---

> **UN SOLO MOTOR:** esta herramienta no tiene motor propio. Lo musical se lee del motor madre; lo que falte se agrega ahí. Norma: `../../NORMA_DEL_MOTOR.md` (leerla antes de tocar teoría).
tipo: ficha-de-herramienta
area: motor
estado: prototipo (se puede editar)
actualizado: 2026-11-10
---
# visor-arboles — los dos árboles (Folclore y Jazz): ver y editar las fichas

## Qué hace
Lee las fichas de `biblioteca/conceptos/` y las muestra de tres maneras, con filtros. Hay dos formas de usarlo:
- **Con edición:** doble clic en `MOTOR/ABRIR_VISOR_ARBOLES.bat` (abre `http://127.0.0.1:4311`). Tocás una ficha y cambiás árbol, pilares, nivel, categoría, subcategoría, dominio, estado, «se apoya en», fuentes y tu texto. **Cada cambio se guarda solo en el archivo de la ficha** (sin botón de guardar) y deja `biblioteca/INDICE.md` al día. No cierres la ventana negra mientras lo uses.
- **Solo lectura:** abrir `MOTOR/visor-arboles.html` con doble clic (se regenera con `node construir.mjs`; no guarda nada).

## Las vistas y los filtros
- **Árbol** (la principal): de izquierda a derecha, **Folclore y Jazz → pilares → categorías → fichas**. Al abrir queda plegado a categorías; tocás una categoría o un pilar para abrirlo o cerrarlo («Plegar a categorías» / «Desplegar todo»). Una ficha de los dos árboles aparece en cada uno; se dibuja una vez por árbol, bajo su primer pilar, y los otros pilares figuran como puntitos de color.
- **Grafo** (estilo Obsidian, con fuerzas): los dos árboles a los costados y lo compartido en el medio.
- **Por pasos:** carriles por pilar y columnas según cuántos pasos de «se apoya en» hay antes. Es **una forma de organizar**, no un orden obligatorio (muchas cosas se estudian a la vez).
- Filtros: árbol, pilares, **Paso**, nivel, «solo posibles huecos» y búsqueda. Al tocar una ficha se iluminan aquello en lo que se apoya y lo que se apoya en ella.

## Modo «Libro Okazaki» (borrador, 2026-11-28)
**Modo «Libro grande» (2026-11-28, el principal para leer):** botón **Libro grande** en la barra (abre también con `visor-arboles.html#grande=qué es una negra`). **Pantalla de widgets (Juan, 28/11: «un buscador y la IA local», sin filtros ni botones de más):** un solo buscador por palabras (se quitan «qué es una», se agregan parientes: negra → figura, duración, pulso) y debajo **widgets en una sola pantalla**: Concepto (ficha + texto de su fuente), Fichas relacionadas, Diagramas de los libros ya digitalizados (Okazaki dibujados por el motor y Ted en formato Hojas), Progresiones más usadas (`data/top-progressions.json`, en Do), Temas reales (`GET /api/temas?patron=ii7-V7`, 1.410 standards), En tus libros (`GET /api/buscar`, BM25 de `buscador.mjs`) y **Estado en el motor**, que marca **FALTA / PARCIAL / ✓** lo que existe en un libro pero no está pasado a JSON (`okazaki-vs-motor.json` y el `indice` de `ted-greene/textos.json`); sin búsqueda se ve todo lo que FALTA. Arriba, en TODOS los modos, el cuadro **«Preguntale a la IA»** (`POST /api/preguntar`, NDJSON: pasajes → texto → fin; Ollama local `127.0.0.1:11434`, `qwen2.5:3b-instruct`, responde SOLO con esos pasajes y los cita). Mapa página→ficha: `fichasDeOkazaki()` y `fichasDeGreene()` en `okazaki-vista.js`. Textos: campo `es` de `okazaki-textos.json` y `ted-greene/textos.json`. Ollama vive en `D:\OLLAMA` (ver su `LEEME.md`). **Regla de Juan:** fichas repetidas por temática se unifican; si hay dos conceptos distintos van los dos dentro de la ficha, cada uno con su fuente (pendiente: ver candidatas en la bitácora).
Botones **Modo → Libro Okazaki** y **Modo → Ted Greene** (dos modos aparte, uno al lado del otro) en la barra. Okazaki: no es el árbol, es el libro de Miles Okazaki visto con el motor. Pestañas: índice del libro (una tarjeta por temática, con espacio para escribir), **diagramas y textos** (los 1.437 diagramas dibujados con `Mastil.dibujar` y el texto de cada página), **mi cuaderno** (todo lo que escribís; se guarda en `notas-de-juan.json` si abrís con `ABRIR_VISOR_ARBOLES.bat`), escalas y mástil (las 50 del motor, con `Mastil.dibujar`), círculos (anillo como QUINT), conjuntos (351), afinación, ritmo y técnica (→ TABLATURA) y hay / no hay. El modo Ted Greene muestra las progresiones por categoría (`datos/importados/ted-greene/`) en tres vistas: Hojas de arreglos, Mástil y **Comparación con el libro** (página del libro al costado + hoja digital editable; las ediciones se guardan en `ediciones-pNN.json` vía `POST /api/greene-edicion`, y la imagen se sirve con `GET /api/ted-greene-img/<pág>`). En Ted Greene, las hojas con `rejilla` (17-24) se dibujan en la rejilla del libro (mismos renglones y casilleros, vacíos como el original; `cajasDe` en `okazaki-vista.js`; `construir.mjs` pasa `rejilla`). Archivos: `okazaki-calculos.js` (cálculos puros), `ritmo.js` (lógica pura del ritmo: subdivisiones, acentos, dinámica, púa alterna, dos cuerdas; la pestaña **RITMO** y la plantilla **APP púa + metrónomo** (4 fuentes: escalas, acordes, 29 figuras rítmicas y poliritmos; arriba el polígono, abajo círculo de tiempo + partitura rítmica + tira de púa, parámetros al costado) lo usan, y TABLATURA podría leerlo), `okazaki-vista.js` (pantalla), `generar-okazaki.mjs` (escribe `datos/importados/okazaki/`). `construir.mjs` incrusta `teoria.js`, `escalas.js` y `mastil.js` de `TECNOLOGIA/APPS/_comun/motor/` más los datos del libro. Ficha de los datos: `../../datos/importados/okazaki/LEEME.md`.

## Para que Claude trabaje con el árbol (lo más importante)
`consultar.mjs` lee las fichas y arma el **expediente** de una temática: la ficha, en qué se apoya y qué se apoya en ella, si toca los cuatro pilares, el **material con rutas reales** (propiedad `material` de cada ficha, relativa a `MOTOR/`) y los huecos. Los comandos `/motor <tema>` y `/curso <tema>` lo usan: es la forma de trabajo de Claude con los ficheros, no solo un visor. Uso: `node consultar.mjs "improvisación" --arbol jazz --curso` · `node consultar.mjs --lista`. Solo lee. Si una temática no está en el árbol, lo dice y no completa de memoria.

## Qué lee y qué escribe
- Lee `biblioteca/conceptos/*.md` (las que tienen `arbol` y `pilares`).
- `construir.mjs` escribe `MOTOR/visor-arboles.html` y `biblioteca/INDICE.md`.
- `servidor.mjs` solo escribe en las fichas que ya existen y en `INDICE.md`; escucha únicamente en tu computadora (127.0.0.1), solo acepta pedidos de su propia página y rechaza lo que arme un círculo de «se apoya en». No crea ni borra fichas.
- Para probar sin tocar las fichas de verdad: variable `VISOR_FICHAS` con la ruta de una copia (el índice se escribe en la carpeta de al lado).
- Si Obsidian tiene abierta la misma ficha mientras se edita acá, uno de los dos puede pisar al otro: editar en un solo lugar a la vez.

## Las propiedades de una ficha
`arbol` (folclore, jazz o los dos) · `pilares` (teoria, audiopercepcion, tecnica, ensamble, tecnologia, filosofia; uno o varios) · `tema` (categoría) · `subtema` (subcategoría, opcional) · `nivel` · `requiere` («se apoya en»: nombres de otras fichas) · `aplica_en` (solo Filosofía) · `dominio` (por-confirmar / lo-enseño / lo-estoy-aprendiendo / previsto: lo decide Juan) · `peso` y `peso_tipo` (cuánto aparece en las notas de Gemini; no se edita acá) · `fuentes` (texto) · `material` (rutas reales de archivos; se muestran en el panel, se asignan a mano o con un script) · `estado` (borrador / aprobada). En el cuerpo, las secciones «Se apoya en», «Dónde se aplica» y «Dónde aparece (fuentes)» **se arman solas** desde las propiedades; el resto es texto libre de Juan.

## Límites (decirlos siempre)
- Las 64 fichas son un **esqueleto en borrador** armado por Claude con el programa de la LEMPA (solo Instrumento principal I), lo que Juan pegó de Berklee, los PDF de `TRABAJO/LIBROS/nuevos` y las 401 notas de Gemini. **El `dominio` está sin confirmar.**
- `peso` mide lo que se **pregunta**, no lo que se **enseña bien**. Cero = sin sesiones contadas, no necesariamente un hueco.
- Falta el programa de las otras materias de la LEMPA y uno de Berklee para guitarra.

## Reglas
- Las fichas son la fuente de verdad; el HTML y el índice se **regeneran**.
- Las máquinas proponen, Juan aprueba: una ficha nueva queda en `estado: borrador`.
- Pendientes de este tema: `../../docs/bitacora.md` (entrada del 10/11/2026) y `../../../memory.md`.

Siguiente ficha: `../../CLAUDE.md` · `../../biblioteca/LEEME.md`.
