# Temas que Juan más enseña y dudas que más se repiten (v0)

2026-11-06. Sale de las **notas de Gemini** de las clases en vivo con alumnos: 345 clases con transcripción (grupales de EGC y individuales, abril a octubre de 2026) y **2,36 millones de palabras de Juan**. Es un informe **sin nombres ni datos de alumnos**; el material crudo vive solo en la PC (`corpus/`, fuera de git). Se rehace con `python guion\voz\analizar_temas.py` (0 tokens).

**Cómo leerlo:** «más enseñado» no es lo mismo que «mejor manejado»; es lo que más sale en sus clases. Lo que Juan considera sus temas fuertes lo confirma él (ver el final).

## 1. De qué habla más en sus clases
Porcentaje = clases en que el tema aparece · palabras = cuánto espacio ocupa.
| Tema | Clases | Palabras |
|---|---|---|
| Canciones, arreglos y armonizar | 98 % | 377 000 |
| Grados y funciones (tónica, dominante…) | 95 % | 357 000 |
| Intervalos | 94 % | 277 000 |
| Tonalidad, campo armónico, alteraciones | 95 % | 265 000 |
| Práctica, rutina y método (ejercicio, tarea, cuaderno) | 98 % | 246 000 |
| Tríadas | 88 % | 135 000 |
| Lectura y escritura (diagramas, cifrado, tablatura) | 97 % | 124 000 |
| Notas, mástil y octavas | 89 % | 120 000 |
| Ritmo, compás y rasgueo | 88 % | 119 000 |
| Modos | 75 % | 108 000 |
| Arpegios, melodía e improvisación | 87 % | 91 000 |
| Escala mayor, tonos y semitonos | 82 % | 89 000 |
| Inversiones y Drop 2 | 76 % | 86 000 |
| Acordes abiertos, cejilla y digitación | 84 % | 64 000 |
| Folklore (chacarera, zamba, vidala) | 78 % | 58 000 |
| Mente: miedo, frustración, paciencia | 92 % | 56 000 |
| Oído, cantar y sacar temas | 94 % | 53 000 |
| Cadencias y progresiones | 70 % | 51 000 |
| CAGED («Kaget» en la transcripción) | 28 % | 6 000 |
| Reemplazos, tritono, dominantes secundarios | 44 % | 27 000 |
| Círculo de quintas | 37 % | 13 000 |

**Lectura:** el eje de sus clases es **armonía aplicada a canciones** (grados, intervalos, tonalidad, tríadas) con mucho **método de práctica**. Dos cosas llaman la atención: la **mente** (miedo, paciencia) aparece en el 92 % de las clases aunque ocupa poco espacio — es un hilo constante —, y el **oído** en el 94 %.

## 2. Qué dudas se repiten
Se encontraron **1 161 preguntas y dificultades reales** de alumnos (se descartaron «¿no?», «¿viste?», problemas de audio y conexión) y **372 dificultades anotadas por Gemini** en sus resúmenes. Los alumnos se capturan menos que Juan en la transcripción, así que los números son un piso, no el total.

**Dónde se concentran (cantidad):** Intervalos (68) · Canciones, arreglos y armonizar (63) · Digitación, cejilla y acordes abiertos (36) · Práctica y método (34) · Grados y funciones (29).
**Dónde duelen más en relación al tiempo que se les dedica:** digitación/cejilla (2,2 dudas cada 100 intervenciones de Juan), menor y relativa (1,5), folklore (1,3), intervalos (1,0). (Muestras chicas en los últimos: tomar como pista.)
**Cómo preguntan:** «¿qué es…?» (208) · «no me sale / me cuesta» (126) · «¿por qué…?» (120) · «¿cómo se hace…?» (100) · «no entiendo / me perdí» (76).

### Las dudas que más vuelven (resumidas a mano de los títulos y resúmenes de Gemini)
1. **Distinguir cosas parecidas** (es lo más repetido: unas 38 clases lo tienen como título):
   disminuido vs. semidisminuido · tonalidades relativas vs. paralelas · acordes *sus* vs. *add* · adornar vs. rearmonizar · pensamiento paralelo vs. derivación · bordones vs. primas en el rasgueo.
2. **Sostenidos o bemoles**: cuándo usar cada uno (la escala de Do mayor como «escala madre»).
3. **Inversiones, octavas y dónde está la tónica**; qué es un *drop* y cómo se pasa de la teoría a una posición cómoda.
4. **Visualizar en el mástil**: mapear cuerdas al aire vs. pisadas; transportar patrones (el «dedo amigo» = la cejilla).
5. **El ritmo de la chacarera** y los errores típicos del estilo.
6. **Tiempo y constancia**: «no tuve tiempo en la semana»; cómo fijarse objetivos chicos (autoconsignas) sin querer abarcar todo.
7. **Miedo al error** y frustración.
8. **Técnica de la mano**: púa alternada, postura, tensión, uñas.
9. **Fricción operativa (no pedagógica):** audio, conexión, pantalla y dónde está el material en la nube (más de 60 clases lo anotan). Se resuelve con un aviso fijo al inicio, no con contenido.

## 3. Para qué sirve (propuestas)
- **FAQ de la web** y descripciones de curso con las dudas reales, en su voz (ver `AVATAR.md`).
- **Reels con formato «X vs. Y»** (disminuido o semidisminuido, relativa o paralela…): es lo que más confunde.
- **Cursos de Armonía (módulos 2 a 6):** anticipar en cada clase las 2 o 3 dudas del tema; sección fija «la duda típica» en la plantilla de guion.
- **Ejercicios** pensados para destrabar visualización y digitación, que concentran dudas.
- **Mensaje fijo de logística** (audio, material en la nube) para las clases en vivo.

## 4. Límites
- La transcripción de Meet escribe mal términos propios («CAGED» sale como *Kaget*); el análisis ya lo contempla, pero hay otros.
- Los resúmenes de Gemini son sintéticos: sirven para detectar temas, no son citas.
- Los temas se detectan por palabras clave: puede mezclar sentidos («tema» como canción vs. tema de la clase).
- Clases individuales y grupales se juntaron; se pueden separar (`--solo-tipo`).

## 5. Para confirmar con Juan
1. ¿Cuáles considerás **tus temas más fuertes**? ¿Coinciden con la tabla 1?
2. ¿Las dudas de la sección 2 son las que **vos ves** en tus alumnos? ¿Falta alguna?
3. ¿Cuáles de esas dudas querés convertir primero en FAQ, reel o ejercicio?
