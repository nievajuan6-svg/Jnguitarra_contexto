---
tipo: idea
area: tecnologia
estado: idea (sin construir; a retomar en una sesión fresca)
anotada: 2026-11-08
prioridad: alta (a Juan «le voló la mente»)
---
# Idea: planilla de audición en Python + extractor de cifrados con machete modal (empezando por folklore) + biblioteca como fuente de todo

**Anotada por Juan el 2026-11-08, al cerrar una sesión larga.** Quiere retomarla **en otra sesión, con más tokens y más lucidez**. Esta nota está escrita para arrancar «fresco» sin releer la conversación.

## Las tres ideas (van juntas)
### 1. Planilla de audición en Python (inspirada en Aguilar)
- **Qué es:** un cuadro para **«dibujar» una obra mientras se escucha**. El tiempo (compases) va en horizontal y en filas se anota: **función formal** (introducción, exposición, transición, elaboración, conclusión), **temas** (A, B…), **motivos**, **sintaxis** (arcos que agrupan frases y oraciones, con la cantidad de compases), **ritmo**, **centro tonal**, **texturas**, **instrumentos** y **observaciones**. El resultado es un **mapa visual de la forma** de la obra.
- **Qué haría Python:** dibujar el **cuadro vacío** (para imprimir, SVG/PDF) y el **cuadro completo desde un archivo de datos** (ej.: Jangadero = A de 8 compases, B de 8, Do mayor, I-IV-V). Ideal para clases, carruseles y una app donde el alumno marque las secciones.
- **Para qué sirve:** enseñar a **escuchar la forma**; encaja con la estructura de clase del CANON (Escucha → Observación → Concepto mínimo → Aplicación → Ejercicio).
- **Adaptarlo a la pedagogía de Juan** (no copiar el formato de Aguilar): filas de funciones tonales, capas de ritmo, birritmia (6/8 ↔ 3/4), machete armónico.

### 2. Extractor de cifrados + machete modal, **empezando por folklore**
- **Qué es:** unir el **extractor de cifrados** (PDF de cancioneros → acordes por compás) con el **sistema del machete modal** y su **dibujo en SVG**, para que un tema de folklore salga con su machete (cifrado por compás, estructura, escalas/funciones) y se vea bien.
- **Por qué folklore:** es el eje de los cursos (armonía + folclore). La estructura de las especies (secciones de 8 compases, pregunta–respuesta–reiteración, birritmia) está en la **Cajita de música argentina** (Falú), ya convertida a Markdown.

### 3. La biblioteca como fuente de todo (escribir y crear)
- **Qué es:** la biblioteca (`MOTOR/biblioteca`, Obsidian) con **fichas bien categorizadas** (una idea por ficha; temática, categoría, nivel, **alias**, fuentes con libro+página y clase+minuto, estado) y un **mapa** por temática. Fuentes ya convertidas: libros, notas de Gemini, transcripciones y el libro de Juan.
- **Para qué:** que Claude ayude a **escribir libros nuevos, material de clases, cursos, carruseles y publicaciones**, citando fuentes; que **alimente al avatar** y a futuras apps (machete modal y otras que Juan tiene en mente).
- **Ejemplo pedido por Juan:** «información sobre **sustitutos tritonales**» → Claude la arma desde la biblioteca (hoy aparece en 48 archivos: Herrera II, Armonía en Capas, clases). Y «**10 preguntas multiple choice (3 respuestas) sobre dominantes secundarios**, basadas en la biblioteca, **con fuentes y posibles fuentes**», verificadas con el motor, para revisar en Obsidian y usar en una **app interactiva**.

## Lo que ya existe y se aprovecha
| Qué | Dónde |
|---|---|
| Aguilar «Aprender a escuchar música» en Markdown (167 páginas, hojas dobles) | `MOTOR/datos/importados/libros-md/lib-aguilar-aprender-a-escuchar-musica.md` |
| **Las planillas de Aguilar como imágenes** (21 gráficos; planillas en p019, p023, p025, p033, p042, p050, p062, p068, p069; el resto son fragmentos de partitura) | `MOTOR/datos/importados/libros-md/_figuras/lib-aguilar-aprender-a-escuchar-musica/` |
| Libros convertidos: Herrera 1 y II, Armonía en Capas 1 y 2, **Cajita de música (Falú)**, La guitarra en el folclore, **el libro de Juan (V1, V2 con 174 gráficos)** | `MOTOR/datos/importados/libros-md/` (inventario: `INVENTARIO.md`) |
| 401 notas de Gemini anonimizadas y categorizadas (temáticas, 205 preguntas, 2 403 tareas, canciones) | `MOTOR/datos/importados/notas-gemini/` |
| Extractor de cifrados (PDF de partituras → acordes por compás, revisor, exportar a machete) | `MOTOR/herramientas/lector-partituras/` |
| App Machete Modal (1.410 temas; formato v2 con `estructura`; dibujo SVG) | `TECNOLOGIA/APPS/MACHETE_MODAL/` |
| Cancioneros de folklore (PDF) | `TRABAJO/CANCIONEROS/folklore/` |
| Herramientas de conversión (PDF → Markdown, OCR local, notas de Gemini) | `MOTOR/herramientas/pdf-a-markdown/` · `MOTOR/herramientas/notas-gemini/` |
| Plantillas de ficha de la biblioteca (concepto, clase, duda, canción, nota o acorde) | `MOTOR/biblioteca/plantillas/` |

## Cómo arrancar la próxima sesión (orden sugerido)
1. Leer esta nota, `MOTOR/ESTADO.md` y `DIRECCION/PLAN_CEREBRO_DE_CONTENIDO.md` (contexto), y mirar 2–3 planillas de `_figuras/`.
2. **Decidir el piloto** (propuesta: *dominantes secundarios* + *sustitutos tritonales*): 6–8 fichas, **mapa de Obsidian de armonía con alias** y las **10 preguntas** con fuentes (verificadas con el motor). Sirve de prueba de punta a punta de la biblioteca.
3. **Planilla de audición:** diseñar el archivo de datos (filas × compases) y el dibujo SVG; primer ejemplo: **Jangadero**.
4. **Extractor + machete (folklore):** elegir 1 o 2 temas del cancionero de folklore y probar el recorrido PDF → cifrado → machete → SVG.
5. Decidir dónde viven las apps nuevas (propuesta: `APPS/PLANILLA_AUDICION/`) y la salida de las preguntas (datos + app interactiva).

## Reglas y cuidados
- **Derechos de autor:** Aguilar y los demás libros son de terceros. Las fichas van en palabras propias con **cita de página**, sin copiar pasajes largos; la planilla se **rediseña con identidad propia**, no se calca.
- **La teoría que se calcula sale del motor** (`MOTOR/data/`), nunca de memoria. Si algo choca con el CANON, se marca para que decida Juan.
- Todo lo generado queda en **borrador** hasta que Juan lo apruebe. Nada con nombres de alumnos.
- Los libros escaneados tienen errores de OCR: contrastar cada dato importante con la página.

## Qué espera a Juan
Confirmar el piloto, elegir el siguiente libro para OCR (quedan 32 libros y 28 PDF de material de clases escaneados) y leer unas notas de Gemini al azar para confirmar la anonimización.
