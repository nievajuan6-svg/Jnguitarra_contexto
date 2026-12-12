---

> **UN SOLO MOTOR:** esta herramienta no tiene motor propio. Lo musical se lee del motor madre; lo que falte se agrega ahí. Norma: `../../NORMA_DEL_MOTOR.md` (leerla antes de tocar teoría).
tipo: ficha-de-herramienta
area: motor
estado: vigente
actualizado: 2026-11-08
---
# notas-gemini — Notas de Gemini (.docx) → Markdown anonimizado y categorizado

## Qué hace
Convierte las **401 notas de Gemini** de las clases (`MARKETING/EDITOR_IA/guion/notas gemini/`) en Markdown: **una nota por sesión** (resumen, próximos pasos, detalles con minuto, preguntas de alumnos detectadas, temáticas), la **transcripción completa aparte**, y páginas agregadas **por temática, preguntas, tareas y canciones**. Todo **anonimizado** (sin nombres de alumnos ni mails ni enlaces).

## Qué lee y qué escribe
- **Lee:** solo la carpeta de notas (`.docx`). **No** abre el `Escuela Juan Nieva - Registro.xlsx` (datos de alumnos).
- **Escribe (borradores):** `MOTOR/datos/importados/notas-gemini/` (`sesiones/`, `por-tematica/`, `preguntas/`, `tareas/`, `indice-sesiones.md`, `canciones-mencionadas.md`) y `TRABAJO/TRANSCRIPCIONES/GEMINI_HISTORICO/`.
- **Privado (no va a git ni a Obsidian):** `notas-gemini/_privado/` (códigos de alumno ↔ nombre real, lista de nombres ocultados, estadísticas).
- **Nunca** escribe en `MOTOR/data/` ni en `MOTOR/biblioteca/` (regla del motor: las máquinas proponen, Juan aprueba).

## Cómo se usa
`python -I convertir.py` (convierte todo, ~1 min) · `python -I convertir.py --prueba 20` (20 notas al azar, a una carpeta de prueba).

## Cómo decide
- **Temáticas:** 19 etiquetas con el vocabulario del CANON y de `TEMATICAS CENTRALES` (tríadas, funciones tonales, grados, mástil/CAGED, escalas y modos, rearmonización, machete/reduccionismo, cadencias, modo menor, ritmo y rasgueo, técnica, transposición, método y práctica, cuatríadas y tensiones, armonía cuartal, oído y canto, repertorio y folklore, arreglos, logística). Por palabras clave: **clasificación automática, a revisar**.
- **Preguntas de alumnos:** títulos «Pregunta/Consulta/Duda…» o un alumno que «plantea una duda»; se excluyen las preguntas del profe. A revisar.
- **Anonimización:** nombres sacados de los nombres de archivo, de las etiquetas de «Próximos pasos» y de los hablantes de la transcripción; palabras comunes no se tocan; los títulos de canciones que coinciden con un nombre (ej. «Alfonsina y el Mar») están protegidos. Se verifica que no queden esos nombres, mails ni enlaces. **Puede quedar algún nombre raro: por eso todo es borrador hasta que Juan revise.**

## Reglas
- Nada de datos de alumnos fuera de `_privado/`. Los códigos (`alumno-NNN`) se arman por nombre de archivo: **una misma persona puede tener más de un código** si su nombre aparece escrito distinto.
- Las sesiones individuales son **fuente de patrones y preguntas**, no de contenido con nombres.
- Cualquier salida a la biblioteca pasa antes por la aprobación de Juan.

Siguiente ficha: `../../CLAUDE.md` (motor) · `../../datos/importados/notas-gemini/LEEME.md` (qué quedó y cómo leerlo).
