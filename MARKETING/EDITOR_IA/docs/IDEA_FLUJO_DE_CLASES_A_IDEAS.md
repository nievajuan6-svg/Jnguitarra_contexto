# Idea a futuro: flujo "de mis clases a ideas de contenido" (anotado 2026-11-04)
Pedido de Juan: "armar un flujo como el de este curso": **transcribir mis clases, sacar datos de ellas y reutilizarlos para reels y otras piezas**. Es lo que hacía Gemini con las grabaciones de Meet; ahora se hace acá, con más control. Y, sobre todo: **un sistema de ideas para videos y demás cosas** (ver cómo armarlo es fundamental). **Hoy no se construye nada: solo está anotado.**

## Qué ya existe (verificado)
- **Transcribir:** `reels/scripts/transcribir.py` (Whisper local, modelo `small`, gratis, sin internet; ~1× la duración del video; sale texto con minutos y JSON con palabras). Se corre en segundo plano.
- **Antes con Gemini:** notas por clase de las cohortes y de los alumnos 1 a 1 guardadas en la web (tablas `cohorte_notas_meet` e `individual_notas_meet`, migraciones 0034 y 0035; solo admin). Gemini resumía; ahora hay control del texto completo.
- **Piezas que consumen ideas:** guiones (`guion/`, plantilla «Clase de armonía»), reels (`reels/`, `/video`, `reels/CAMPANAS.md`), imágenes (`editor/`), métricas (`METRICAS`, con "banco de ideas" y calendario ya pensados en su `PLAN.md`).

## Lo que se hizo a mano en la sesión del curso de armonía (el molde del flujo)
Sobre `CRUDOS/ARMONIA 01/` (4 clases privadas): **transcripción** → **resumen por clase** (qué se enseñó, tareas, preguntas, *frases y analogías reutilizables*, *puntos flojos*) → **índice por tema** → **plan del curso** + **16 ideas de reels con gancho y fuente (clase y minuto)**. Ejemplos de lo que salió: el truco «do mi sol si re fa la», «la misma canción en 10 lugares», «barrera del Si», «entre las relativas hay un disminuido». Ese resultado es el modelo de qué debería hacer el flujo solo.

## Cómo podría ser (a diseñar con Juan, de menos a más)
1. **Entrada:** grabación (OBS o Meet) → carpeta de la clase en `CRUDOS/` → transcripción automática en segundo plano (ya existe).
2. **Extracción:** de cada transcripción, un archivo corto con: temas, **momentos para reels** (minuto de inicio y fin, gancho propuesto), analogías y frases propias, preguntas frecuentes de alumnos, errores comunes, tareas dejadas, puntos a pulir al regrabar.
3. **Banco de ideas:** una lista única y buscable donde cada idea tiene: título/gancho, **fuente** (clase y minuto), pilar pedagógico (núcleos del CANON), formato (reel, carrusel, historia, guion de curso, YouTube), palabra clave de campaña (REGALO, CHACARERA…), **estado** (idea → guion → grabado → publicado) y, cuando se publica, **cómo rindió** (viene de `METRICAS`).
4. **Salidas:** de una idea sale un guion (pantalla GUION), un pedido de reel (`/video`), una pieza gráfica (`editor/`) o un tema de calendario.
5. **Aprendizaje:** las ideas que rindieron se repiten y las que no se descartan; el banco se alimenta también de preguntas de alumnos y de comentarios (solo temas, sin nombres).
Preguntas abiertas para Juan cuando se empiece: dónde le gustaría ver el banco (una pantalla más del EDITOR_IA, o dentro del visor de métricas), si quiere que se alimente solo después de cada clase y qué clases entran (cohortes, 1 a 1, vivos).

## Reglas ya acordadas que aplican
- **Clases privadas de alumnos:** nada personal (nombres, historias) en contenido público; se usa lo que Juan enseña, no lo que el alumno cuenta. Si hay una voz o una cara de un alumno en una pieza, hace falta su permiso.
- No abrir los videos: trabajar con transcripción y metadatos.
- Títulos, CTA y textos se muestran en tabla para que Juan los apruebe antes de usarlos.
- No agregar nada que Juan no pidió: se pregunta antes.

## Revisión del generador anterior: `APPS/GENERADOR_CONTENIDO` (2026-11-04)
Revisé `CLAUDE.md`, `ESTADO.md`, `plan_generadorcontenido.md` (24/09/2026), `LEEME.txt` y **solo cantidades** de `panel-guitarra/data` (no se abrió contenido de alumnos).

**Qué es:** panel local Next.js 14 en `localhost:3210` con Hoy, Ruta, Tablero, Notas, Ideas, Referencias y YouTube. Estado: "prototipo en uso local".

**Cómo se usó (cantidades de `state.json`, último guardado 2026-10-22):** 10 tareas tildadas, 2 semanas, **0 ideas marcadas, 0 datos de embudo cargados**, 0 notas vistas. O sea: Hoy se usó un poco; **Ideas y Tablero casi no**.

**Qué sirve (reutilizar):**
1. **El corpus ya extraído:** `data/notes.json` tiene **161 notas de clases 1 a 1** con los campos `resumen, temas, dificultad, recurso, pregunta, próximo paso, ideas, títulos, supuestos, evidencia, calidad`. Es la "pasada 1" del plan, ya hecha. Es una mina de ideas con evidencia de 25 alumnos. **Contiene nombres de alumnos**: no copiarlo a otros proyectos ni al chat; para un banco nuevo importar solo los campos sin `alumno`.
2. **El diseño** (§5 del plan): ideas con **evidencia**, **tarea concreta para el alumno**, **anonimización obligatoria**, extracción en **3 pasadas** (liviana → agrupar → profundidad selectiva), ranking por cuántos alumnos distintos × clases × etapa del embudo, estados idea → elegida → en producción → publicada → medida, y el modelo de datos (`ideas`, `idea_evidence`, `content_pieces`). El patrón `Store` intercambiable (`lib/store.ts`).
3. **Reglas y advertencias del propio plan:** "las ideas de clases son hipótesis hasta medirlas"; el riesgo de **construir la herramienta en lugar de hacer el trabajo** (hay que fijar un criterio de cierre).
4. `estructura-youtube.json` y las referencias (JustinGuitar): material de consulta, uso bajo.

**Qué NO sirve tal cual / se reemplaza:**
- **Tablero de embudo manual** (nunca cargado) → lo reemplaza `METRICAS` (automático).
- **Cola de Claude y PDFs** (nunca construidos) → hoy se hace trabajando en sesión, con `/video`, pedidos y guiones.
- **La fuente de datos:** las notas de Gemini son resúmenes (se pierde el detalle y hay nombres mal reconocidos). Las **transcripciones propias** dan el texto completo **con minuto**, que sirve de evidencia exacta y permite sacar el reel directamente.
- **La tecnología:** una app Next.js con Node y puerto propio es pesada frente al estilo del resto de EDITOR_IA (HTML único, doble clic). Y la pantalla de Ideas **no se usó**: lo que faltaba no eran más pantallas sino que **la idea se conecte con la producción** (guion → reel → medición). Eso es lo que agrega el flujo nuevo.

**Hallazgo útil para otro pendiente:** este panel guarda en **archivos** (`data/state.json` + copia por hora) con un servidor local (`INICIAR.bat`). Es un ejemplo de la opción "se guarda solo como archivo" del pendiente de guardado de guiones (ver `CRUDOS/ARMONIA 01/LEEME_PARA_SEGUIR.md`).

### Recomendación (a decidir con Juan)
**Híbrido, de menos a más:**
1. **Banco de ideas nuevo dentro de EDITOR_IA**, simple, con las ideas que ya están (las 16 de armonía + las de las 161 notas sin nombres) para ver si se usa antes de agrandarlo. Criterio de cierre escrito desde el día 1.
2. **Importar una vez** las ideas, títulos, preguntas y dificultades de las 161 notas (sin `alumno`) como semilla del banco.
3. **Dejar el panel anterior como está** (no tocar `data/`; es trabajo no regenerable) hasta decidir si Hoy y Ruta se siguen usando o se mudan.
4. Conectar el banco con guion, reels y `METRICAS` cuando el resto funcione.
Alternativas: (A) seguir dentro del panel Next.js sumando la fuente de transcripciones; (B) rehacer todo nuevo y archivar el panel. La recomendada evita rehacer lo que ya sirve y evita sumar peso a una app poco usada.
**Preguntas para Juan:** ¿banco dentro de EDITOR_IA y panel congelado?; ¿se importan las ideas de las 161 notas (sin nombres)?; ¿seguís usando Hoy/Ruta?; ¿querés que el banco se guarde como archivo con un servidor local, como el panel?

## Dónde seguir
Empezar por leer `CRUDOS/ARMONIA 01/PLAN_CURSO_ARMONIA.md` (§1 y §7.1) como ejemplo de resultado, y `reels/scripts/transcribir.py` para la parte técnica.
