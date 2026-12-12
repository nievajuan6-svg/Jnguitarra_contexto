# Plan: Panel de orden y generación de contenido (local, listo para web)

Versión 1 · 24/09/2026 · Autor: Juan + Claude
Estado: PLAN (nada construido todavía)

---

## 0. Qué es esto en una frase

Un panel que corre en tu PC y junta en un solo lugar cuatro cosas que hoy están separadas:

1. **Esta semana** → lista corta de tareas que se tildan y quedan guardadas.
2. **Hoja de ruta** → el artifact de conversión (fases f0–f4, tareas t01–t44, embudo, estudio JustinGuitar s1–s6) importado tal cual.
3. **Ideas de contenido** → salidas de tus notas históricas de alumnos (161 notas, 25 alumnos), con evidencia.
4. **Cola de Claude** → dejás una tarea con criterio de "terminado", Claude la ejecuta sin usar tu tiempo, y vos solo revisás.

Objetivo declarado: que sea **la última iteración de organización por un buen tiempo**.

---

## 1. Mi opinión (cómo la veo)

**Lo que está bien pensado**

- Separar el panel del kanban de alumnos es correcto. El kanban es operativo (clases, seguimiento); este es de trabajo propio. No se mezclan datos ni riesgo.
- La cola de tareas para Claude es la parte de más valor: es lo único que devuelve horas. Los PDFs del curso son un caso ideal (entrada clara, salida verificable).
- Que las ideas de contenido exijan **evidencia** (de qué notas salen) evita ideas genéricas.

**Los riesgos reales (te los digo sin suavizar)**

1. **Construir la herramienta en lugar de hacer el trabajo.** Tu propia regla 2 del roadmap ("Panel congelado") apunta al panel web admin, y este panel local no la viola. Pero el espíritu es el mismo: si el panel se vuelve el proyecto, la conversión no avanza. Por eso el plan tiene un **criterio de cierre** (sección 9) y una **fase 0 que ya produce valor** (los PDFs) antes de tocar el panel.
2. **"Todo incluido" en una sola versión.** Cinco módulos a la vez es la forma más común de que ninguno quede usable. Propongo construir en orden de valor: Semana + Cola primero, luego Hoja de ruta, y al final Ideas.
3. **La autonomía de Claude tiene límites técnicos.** No es un proceso que corre solo en tu PC las 24 h. Ver sección 6: lo que sí y no puede hacer.
4. **Las ideas salidas de notas de clases no son "verdad", son hipótesis.** Sirven si después medís qué contenido movió el embudo (alcance → interacciones → visitas → toques → emails). Por eso el módulo de ideas se conecta con el embudo del roadmap.
5. **Privacidad de alumnos.** Las notas contienen nombres y conversaciones. Todo contenido público debe salir anonimizado (regla en sección 5).

**Recomendación central:** hacer primero la Cola de Claude con la tarea de PDFs (valor inmediato, hoy), y en paralelo un panel mínimo. El panel completo se construye después, con lo que aprendas de la cola.

---

## 2. Principios de diseño

- **Un solo foco por semana.** La vista principal muestra máximo 5 tareas "esta semana" + 1 foco. Todo lo demás está guardado pero no visible.
- **Los datos son tuyos y portables.** Todo se guarda en archivos que se pueden abrir y migrar (JSON/SQLite), sin depender de un servicio.
- **Nada se retipea a mano:** la hoja de ruta se **importa parseando** el HTML `hoja-de-ruta-conversion.html` (PHASES, STUDY, FUNNEL, BRANCH, reglas de foco, decisiones abiertas). No se copian textos de memoria.
- **Compatible con tu stack futuro:** esquema de datos pensado para pasar a Supabase (Postgres + RLS) y una UI en Next.js/TypeScript/Tailwind.
- **Sin efectos sobre el kanban ni el script:** las notas históricas viven en su propio almacén. La carpeta "Backup Renombradas" no es escaneada por tu Apps Script (solo escanea "Google Meet"/"Meet Recordings"), así que no dispara el webhook.

---

## 3. Arquitectura: 3 opciones de stack

| | A. Archivo HTML + JSON local | B. Next.js local + SQLite (recomendada) | C. Notion como panel |
|---|---|---|---|
| Qué es | Un HTML único que lee/escribe un archivo JSON (vía servidor mínimo Python o File System Access API) | App Next.js corriendo en `localhost`, con SQLite y una capa de acceso a datos intercambiable | Base de datos en Notion + vistas |
| Velocidad de arranque | La más rápida | Media | Rápida |
| Subir a la web después | Hay que reescribir | **Casi directo** (misma app, cambiar adaptador a Supabase) | No aplica (ya está online) |
| Claude puede escribir tareas | Sí, editando el JSON | Sí, vía archivos en carpeta o API local | Sí, si conectás el conector |
| Riesgo | Se vuelve inmanejable al crecer | Más setup inicial | Dependencia de terceros, menos control |

Recomiendo **B**, con una condición: la primera versión usable no debe pasar de un fin de semana de trabajo. Si se pasa, se baja a **A** y se migra después. (Supuesto a confirmar: que tenés Node.js instalado en la PC; no lo verifiqué.)

**Capa de datos:** una interfaz `Store` (getTasks, saveTask, etc.) con dos implementaciones: `SqliteStore` (hoy) y `SupabaseStore` (futuro). La UI nunca habla directo con la base.

---

## 4. Módulos y pantallas

### 4.1 Esta semana (pantalla de inicio)
- Foco de la semana (1 línea).
- Hasta 5 tareas con casilla; al tildar se guarda fecha/hora.
- Botón "traer de hoja de ruta": sugiere las próximas tareas pendientes de la fase activa.
- Botón "mandar a Claude" en cada tarea: la convierte en ítem de la cola.
- Cierre de semana: lo no hecho se reprograma o se descarta (con motivo).

### 4.2 Hoja de ruta (importada)
- Fases f0–f4 con tareas t01–t44 y su estado (`done`).
- Estudio JustinGuitar s1–s6 (6 semanas, hoja copiar / adaptar / descartar).
- Embudo con los valores actuales del artifact: alcance 64000, interacciones 7800, visitas 1000, toques 55, emails sin dato; y la rama libro/inscriptos.
- Las 4 reglas de foco y las 3 decisiones abiertas, visibles en un panel lateral.
- **Importar estado guardado:** el artifact guardó su estado en su base (`roadmap/state`) o en localStorage (`ruta-conversion-v1`). Para no perder lo ya tildado necesito la URL del artifact o que exportes ese estado (ver decisiones abiertas).

### 4.3 Notas de alumnos (corpus)
- Lista de las 161 notas con: alumno, NN, fecha, ID de Drive.
- Estado de procesamiento por nota: sin procesar / extraída / excluida (vacía o ilegible).
- Búsqueda por alumno, tema, nivel.

### 4.4 Ideas de contenido
- Cada idea tiene: título, formato (reel / PDF / video largo / post), tema, **evidencia** (IDs de notas), etapa del embudo a la que apunta, estado (idea / elegida / en producción / publicada / medida).
- Ranking sugerido por: cuántos alumnos distintos lo necesitaron × cuántas clases × etapa del embudo.
- Toda idea de video incluye **tarea concreta para el alumno** (tu regla).
- Medición: al publicar, se registran alcance/interacciones/visitas y se compara contra el embudo.

### 4.5 Cola de Claude
Ver sección 6.

### 4.6 PDFs del curso
Ver sección 7.

---

## 5. Ingesta de notas históricas

**Origen (ya listo):** carpeta Drive "Backup Renombradas" (ID `1ff7a3WzatMgo-X65tMmBUOMrT2xrpsiU`), 161 copias con formato `IND | Apellido Nombre | NN - <fecha hora GMT-03:00> - <Notas de Gemini|Transcript>`. Mapeo completo en `plan_renombrado_notas.csv`. Otros 32 documentos raros quedaron excluidos (`excluidos_no_se_copian.csv`).

**Proceso en 3 pasadas (para no gastar de más):**

1. **Pasada 1, extracción liviana:** solo Resumen / Detalles / Próximos pasos de cada nota. Estimación previa mía: ~0,6 M de tokens en total (es una estimación, no un cálculo exacto).
2. **Pasada 2, agrupación:** temas recurrentes, dificultades, errores típicos, preguntas repetidas, logros; cruzados por alumno y por número de clase.
3. **Pasada 3, profundidad selectiva:** transcripciones completas **solo** de los temas elegidos (todas serían ~3,5 M de tokens, también estimación).

**Campos que se extraen por nota:** alumno, NN, fecha, temas trabajados, dificultad principal, ejercicio o recurso usado, pregunta del alumno textual (si aporta), próximo paso acordado, calidad de la nota (completa / corta / vacía / nombres mal reconocidos).

**Reglas:**
- Notas vacías o muy cortas se marcan, no se fuerzan.
- Nombres mal transcriptos por Gemini se corrigen contra el CSV de mapeo, no se adivinan.
- **Anonimización obligatoria** en todo lo que salga al público: nunca nombre de alumno ni datos identificables; en ideas se cita "alumno de nivel X, clase N" internamente y nada más.
- Si algo no se encuentra en las notas, se escribe "no encontrado", no se completa por inferencia.

---

## 6. Cola de Claude (trabajo autónomo)

### 6.1 Qué puede y qué no puede hacer (límites reales)

- **Sí:** ejecutar una tarea completa en una sesión de la nube: leer/crear archivos en tu Drive (conector), leer notas, generar PDFs, redactar guiones, armar tablas. Puede correr por **tarea programada** (sesión nueva cada vez, sin memoria de esta conversación: la tarea debe ser autosuficiente).
- **Sí, con condición:** tocar archivos de tu PC solo si la app de escritorio está abierta y en línea.
- **No:** correr en tu PC 24/7 por su cuenta, ni "acordarse" de una tarea que no esté escrita en la cola.
- **No:** aprobar por vos. Todo entregable pasa a estado "para revisar".

### 6.2 Formato de una tarea (archivo `.md` en la cola)

```
# TAREA: <título>
Prioridad: alta/media/baja
Entradas: <archivos o carpetas de Drive, IDs>
Salida esperada: <qué archivo, formato, dónde se guarda>
Criterios de terminado (checklist verificable):
- [ ] ...
Restricciones: <estilo, notación Maj7/△7, límites de páginas, etc.>
Si falta información: <hacer supuesto y anotarlo / detenerse y dejar la pregunta>
```

### 6.3 Estados
`pendiente → en curso → para revisar → aprobada / con cambios`

Claude siempre deja un archivo `resultado_<tarea>.md` con: qué hizo, qué verificó, qué supuestos tomó, qué no encontró.

### 6.4 Dónde vive la cola: 3 opciones

1. **Carpeta en Drive "Cola Claude" (recomendada):** funciona con tarea programada en la nube y con el conector de Drive. El panel la lee/escribe vía Drive for Desktop si lo tenés sincronizado (no verifiqué que lo tengas).
2. **Carpeta local de la PC:** más simple para el panel, pero Claude solo la ve con la app de escritorio abierta.
3. **Manual asistido:** el panel arma el prompt listo para pegar en una sesión; sin automatización, cero infraestructura. Sirve como plan B desde el día 1.

---

## 7. PDFs del curso (primer caso de la cola)

**Reglas fijas (tus preferencias):**
- Cortos, visuales, centrados en ejercicios.
- Notación Maj7 / △7 (nunca "+7").
- Cada PDF cierra con una tarea concreta para el alumno.
- No se usa la frase "regalo el mapa, vendo el viaje conmigo".
- Diseño: a definir (Canva vía conector u otra vía; ver decisiones abiertas).

**Flujo por PDF:** brief (tema, nivel, objetivo, N páginas) → borrador de contenido → revisión de coherencia con el Canon Pedagógico → maquetación → checklist de verificación (notación, ortografía, ejercicios ejecutables, página final con tarea) → entrega en "para revisar".

**Lote 1:** lo defino con vos (ver decisiones abiertas). No asumo cuáles ni cuántos.

---

## 8. Modelo de datos (compatible con Postgres/Supabase)

- `tasks`: id, title, description, week, status, source (manual/roadmap/idea), roadmap_ref (ej. t12), done_at, sent_to_claude (bool)
- `roadmap_phases`, `roadmap_tasks`, `study_weeks`, `funnel_snapshots` (fecha + valores), `focus_rules`, `open_decisions`
- `notes`: id, drive_id, student_key, nn, class_datetime, kind (notas/transcript), status, quality
- `note_extracts`: note_id, temas, dificultad, recurso, pregunta, proximo_paso
- `ideas`: id, title, format, topic, funnel_stage, status, score, has_student_task
- `idea_evidence`: idea_id, note_id
- `content_pieces`: idea_id, published_at, url, alcance, interacciones, visitas
- `claude_jobs`: id, task_file, status, created_at, finished_at, result_path

Para web: agregar `user_id` y políticas RLS por usuario en cada tabla; las notas de alumnos quedan solo para el rol admin.

---

## 9. Fases de construcción y criterio de cierre

| Fase | Qué se entrega | Listo cuando |
|---|---|---|
| 0 | Cola en Drive + primera tarea real de PDFs | Un PDF del lote 1 llega a "para revisar" sin que vos hayas tocado nada más que el brief |
| 1 | Panel: Esta semana + tildado persistente | Lo usás una semana completa |
| 2 | Importación de la hoja de ruta + embudo | El estado tildado en el artifact aparece igual en el panel |
| 3 | Corpus de notas + pasada 1 de extracción | 161 notas con estado; informe de temas |
| 4 | Ideas con evidencia + ranking | 10 ideas con fuentes; 3 elegidas |
| 5 | Medición contra embudo | Una pieza publicada con métricas cargadas |

**Regla de cierre:** después de la fase 5 el panel se **congela**. Cambios nuevos solo si algo falló en el uso real durante 4 semanas. Preparación web es un proyecto aparte, no parte de esta iteración.

---

## 10. Preparación para la web (más adelante, no ahora)

- Cambiar `SqliteStore` por `SupabaseStore` y agregar autenticación.
- RLS en todas las tablas; notas de alumnos solo admin.
- Colocarlo bajo ruta separada del admin actual, sin tocar el kanban.
- Revisar el webhook y el script de Apps Script solo si se decide integrar las notas al flujo web.
- Antes de exponer: revisión de qué datos de alumnos se almacenan y anonimización.

---

## 11. Decisiones abiertas (necesito tu respuesta)

1. **Lote 1 de PDFs:** ¿cuáles temas primero? (a) los que aparezcan más en tus notas (necesita pasada 1 previa), (b) los módulos del curso en el orden en que los vas a lanzar, (c) uno solo como piloto para validar el formato. 
2. **Diseño de los PDFs:** (a) Canva con el conector, (b) HTML → PDF con tu estilo, (c) documento simple sin maquetación por ahora.
3. **Estado del artifact:** ¿me pasás la URL del artifact publicado para importar lo ya tildado, o exportás el estado tú mismo, o arrancamos en cero?
4. **Canon Pedagógico:** ¿en qué archivo/carpeta está la versión actual para que las tareas lo tomen como referencia?
5. **Stack del panel:** A, B (recomendada) o C de la sección 3.
6. **Ubicación de la cola:** Drive, carpeta local o manual (sección 6.4).
7. **Alumno Prueba:** ¿se incluye o se excluye del corpus?

---

## 12. Verificación pendiente

- Confirmar en la ingesta que el total sigue siendo 161 notas / 25 alumnos.
- Confirmar contra el HTML importado la cantidad de fases y tareas (el plan asume f0–f4 y t01–t44).
- Probar la cola con una tarea trivial antes de la tarea de PDFs.

<!-- FIN DEL PLAN -->
