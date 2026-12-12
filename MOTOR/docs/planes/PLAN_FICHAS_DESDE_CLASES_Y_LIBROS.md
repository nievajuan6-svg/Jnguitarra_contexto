---
tipo: plan
area: motor
proyecto: Fichas por idea desde las notas de Gemini y los libros
estado: idea acordada con Juan (2026-11-08), SIN construir; para empezar en otra sesión
actualizado: 2026-11-08
---
# Plan: pasar de «sesiones por alumno» a fichas por idea

## Para qué
Hoy, en Obsidian, las clases de Gemini aparecen como cientos de archivos «Sesión individual alumno-NNN» con fecha. Juan no quiere archivos que digan *alumno tal, fecha tal*. Quiere **conocimiento ordenado por idea**, que él y Claude puedan **filtrar, visualizar y elegir** (para armar clases, cursos, guiones, tareas, libros y el avatar), sin nombres de alumnos. Lo mismo para los libros: dividirlos en **fichas más específicas y dirigidas**.

## Decisiones de Juan (2026-11-08)
1. **Las sesiones se esconden** (fuera de Obsidian, como `ADMIN/` y `SOPORTE/`) y quedan como **fuente de consulta esporadica**.
2. **No quiere muchas fichas sueltas**: quiere algo que pueda **ordenar, visualizar y elegir** (mapas por tema, filtros), no un listado interminable.
3. **Tipos de ficha:** los que él nombró + **todos los que aparezcan como frecuentes o útiles** en las notas (cada nota de Gemini trae cosas distintas: hay que armar las frecuentes y las que puedan servir; no necesariamente todas).
4. **Una ficha por idea / concepto / temática**, **filtrable**.
5. Ahora **solo el documento** (este); nada de piloto todavía.

## Lo que hay hoy (punto de partida real)
- `MOTOR/datos/importados/notas-gemini/`: `sesiones/` (**401** notas, ya anonimizadas, con `alumno-NNN`, `numero_clase`, `tematicas`, resumen y «Próximos pasos»), `por-tematica/` (20), `preguntas/` (16), `tareas/` (19), `canciones-mencionadas.md`, `indice-sesiones.md`, `_privado/` (4, el cruce con los nombres: **nunca abrirlo ni mostrarlo**).
- `TRABAJO/TRANSCRIPCIONES/GEMINI_HISTORICO/`: **335** transcripciones completas (17 MB), las del texto de la charla.
- `MOTOR/datos/importados/libros-md/`: **23** libros convertidos (Herrera, Bellora, el libro de Juan, el programa LEMPA, cancioneros…), con marcas `<!-- p.N -->`.
- `MOTOR/biblioteca/` (la bóveda): carpetas `conceptos`, `clases`, `dudas`, `metodo`, `canciones`, `notas-y-acordes`, `plantillas`. Sin fichas todavía.
- Lo ya hecho agrupa **por tema**, pero la unidad sigue siendo la sesión. Este plan cambia la unidad a la idea.

## La idea en una frase
**Dos capas.** (1) *Material crudo escondido*: sesiones, transcripciones y libros completos. (2) *Fichas visibles*: una por idea, de un **tipo**, con **tema**, **nivel** y **evidencia** («aparece en N sesiones»), enlazadas a un **concepto central** y organizadas con **mapas** por tema.

## Caso de uso guía (Juan, 2026-11-08): «armemos el guion de un curso de rearmonización»
Juan dice eso y Claude responde con un **expediente del tema**, armado leyendo las fichas (no el crudo), con:
1. **Lista de conceptos** que aparecen en libros y clases (ej. dominantes secundarios, sustitutos tritonales, intercambio modal, subdominante menor, cadenas de dominantes, reducción…), cada uno con **dónde está** (libro + página; «aparece en N clases») y **nivel**.
2. **Orden sugerido** apoyado en las fuentes (Herrera, el programa LEMPA U.3, tu libro, Armonía en Capas) y en lo que tus alumnos ya trajeron.
3. **Consultas típicas, errores, ejercicios e ideas de tarea** ya existentes para cada concepto, y las analogías tuyas que sirven.
4. **Lagunas:** lo que ninguna fuente cubre (hay que escribirlo o buscarlo).
5. **Recomendaciones** de por dónde empezar, qué dejar afuera y cuántas clases salen.
Hoy hay material de sobra (medido el 2026-11-08): **~155 de las 401 sesiones** mencionan o están etiquetadas con rearmonización (techo: incluye la etiqueta automática), una temática propia en `por-tematica/rearmonizacion.md` y 8 libros que la tocan, sobre todo Herrera Vol. II (~64 menciones), Berklee, Armonía en Capas y tu libro.

**Dos formas de usarlo — las dos tienen que funcionar:**
- **Claude** pide el expediente de un tema (rápido, sin buscar a mano).
- **Juan, humano, en Obsidian:** entra al mapa del tema, mira el grafo y elige. **Para eso un título malo mata todo**: si dice algo genérico, no se puede navegar.

### Reglas de títulos (para que un humano pueda elegir sin abrir la ficha)
- El título **dice la idea concreta y se entiende solo**: «Sustituto tritonal: reemplazar el V7 por el bII7», no «Dominantes 2» ni «Clase de armonía».
- **Una idea por ficha;** si el título necesita «y», probablemente son dos fichas.
- El tipo va en el prefijo o en la propiedad, no en lugar del título: «Ejercicio · Cadena de dominantes en Do, cuatro vueltas».
- **Nunca** nombres de alumnos, fechas ni números de sesión en un título.
- Cada mapa de tema empieza con **una línea que dice para qué sirve** cada ficha (la «descripción corta»), así se elige leyendo el mapa y no abriendo fichas.
- Un título genérico se considera **error de la ficha** y se corrige antes de pedirle la aprobación a Juan.

## Los tipos de ficha
**Los de Juan:** Concepto · Ejercicio · Recomendación · Discusión · Material sugerido · Framework de aprendizaje · Metodología · Consulta típica · Hoja de ruta del alumno · Hoja de ruta del docente.
**Propuestos (a confirmar cuáles quedan, según lo que aparezca):** Idea de tarea (sale de «Próximos pasos»; se generaliza y se cuenta cuántas veces se dio) · Error o confusión frecuente (se puede fusionar con «Consulta típica») · Analogía o frase de Juan («mapa oscuro», «cuota de melancolía»…) · Repertorio (qué canción sirve para enseñar qué).
*Regla:* un tipo nace solo si aparece **seguido** (umbral a definir, p. ej. ≥ 5 sesiones); lo suelto queda en el crudo.

## Cómo es una ficha (propuesta)
Archivo `.md` con propiedades (para que Obsidian filtre) y poco texto:
```
---
tipo: ejercicio            # concepto | ejercicio | recomendacion | ...
tema: [mastil, caged]      # de una lista cerrada
concepto: "[[CAGED]]"     # el concepto central al que cuelga
nivel: inicial | intermedio | avanzado
frecuencia: 14             # en cuántas sesiones aparece (sin decir cuáles)
fuentes: [clases, libro-juan p.8, herrera p.22]   # tipo de fuente, nunca un alumno
estado: borrador | aprobado
---
```
Cuerpo: la idea en palabras de Juan (o parafraseada si viene de un libro), el *cómo*, y enlaces a las fichas hermanas. **Sin nombres, sin fechas, sin datos de alumnos.**

## El corazón: el concepto como centro
Cada **ficha de concepto** (ej. «Relativa mayor y menor») reúne:
- cómo lo dice **Herrera**, **Bellora**, **tu libro** y **tus clases**;
- las **consultas típicas** y los **errores** de los alumnos;
- los **ejercicios** y las **ideas de tarea** que usás;
- los **materiales sugeridos** y las **analogías**.
Los demás tipos cuelgan de ahí con enlaces. Con eso, armar un guion (como el M2) es **elegir un concepto y leer una sola ficha** en vez de buscar en cinco lugares.

## Visualizar, filtrar y elegir (que no sean «muchas fichas»)
- **Mapas por tema** (MOC): una página por tema (mástil, grados, tríadas, ritmo…) que lista sus conceptos y los marca por frecuencia y nivel.
- **Vistas filtrables** (consultas de Obsidian/Dataview o tablas generadas): «ejercicios de nivel inicial sobre mástil», «consultas típicas más frecuentes», «tareas más dadas».
- **Hojas de ruta:** una página para el alumno y otra para el docente que ordenan los conceptos en secuencia.
- **Grafo de Obsidian** coloreado por tipo y tema.

## Hojas de ruta (cómo salen)
Las notas ya traen `alumno-NNN` y `numero_clase`: con eso se ve **qué se enseña primero y qué después** en muchos alumnos, y qué tareas siguen a qué clase. La **ruta del alumno** = secuencia de conceptos y logros; la **ruta del docente** = cómo conducir una primera clase, cuándo pasar de tema, qué tarea dar. El cruce con nombres (`_privado/`) **no se usa nunca** para esto.

## Los libros
Mismo filtro: en vez de «un libro = un archivo», **una ficha por idea** con su **página** (`<!-- p.N -->`) y **en palabras propias** (derechos de autor: sin copiar largo). Cada ficha de libro **cuelga del mismo concepto central** que las de clase. Prioridad: **Herrera, Armonía en Capas, el libro de Juan, LEMPA**, y los de folklore (armonía y folklore son los cursos de hoy).

## Pasos propuestos (para la próxima sesión; cada uno se aprueba antes del siguiente)
1. **Medir** el material (palabras por sesión y por libro) y fijar el costo en tokens antes de lanzar nada.
2. **Definir** la lista cerrada de **temas** y de **tipos** (partiendo de `por-tematica/`, `preguntas/`, `tareas/` ya hechos) y el umbral de frecuencia.
3. **Esconder las sesiones:** moverlas a una carpeta excluida de Obsidian y **renombrarlas con códigos opacos** (sin fecha ni `alumno-` en el nombre). Esto rompe rutas: avisar antes y actualizar `indice-sesiones.md`.
4. **Extraer «átomos»**: una pasada por las 401 notas (y después las transcripciones donde valga) que saque, por cada una, ideas con tipo, tema, nivel y frase. Salen borradores en `datos/importados/`.
5. **Agrupar** átomos repetidos en fichas (con su frecuencia) y **proponer** la lista a Juan en tabla; él aprueba/descarta.
6. **Escribir las fichas aprobadas** en `MOTOR/biblioteca/` y los **mapas por tema**.
7. **Repetir con los libros**, ficha por idea, colgadas de los mismos conceptos.
8. **Hojas de ruta** y vistas filtrables.
9. (Opcional) Un tema piloto primero para ajustar el formato antes de correr todo: sugerido «mástil y CAGED» (el más frecuente y el que usa el M2).

## Reglas que se mantienen
- **Sin nombres de alumnos ni datos personales** en ninguna ficha ni en nombres de archivo; `_privado/` no se abre.
- **Las máquinas proponen, Juan aprueba:** `estado: borrador` hasta su OK; solo lo aprobado alimenta el CANON y el motor.
- **Libros de terceros:** palabras propias + página; nada de copiar largo.
- **La teoría que se calcula sale del motor (`data/`)**, no de las fichas.
- Nada se agrega que Juan no pidió: se pregunta.

## Preguntas abiertas para esa sesión
- Umbral para que un tipo o una idea merezca ficha (¿cuántas sesiones?).
- ¿Se funden «Consulta típica» y «Error frecuente»?
- Lista final de temas (¿la de `por-tematica/` alcanza?).
- ¿Dataview (plugin de Obsidian) está instalado o se generan las vistas como tablas fijas?
- Qué se hace con las 335 transcripciones largas: ¿segunda pasada solo en los temas fuertes?

## Cómo se relaciona con otros planes
- Alimenta los guiones: `MARKETING/EDITOR_IA/guion/` (el M2 se armó leyendo estas mismas fuentes a mano; con las fichas ese paso se acorta) y el cerebro de contenido (`/contenido`).
- Continúa: `TECNOLOGIA/APPS/ideas/planilla-audicion-y-extractor-machete/IDEA.md` (piloto de biblioteca) y `MOTOR/biblioteca/LEEME.md`.
