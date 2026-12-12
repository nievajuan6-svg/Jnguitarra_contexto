# Sistema que aprende — plan (escrito el 2026-11-07, sin construir)

**Pedido de Juan:** un sistema que, con sus transcripciones, libros, documentos, motor teórico y métricas, aprenda cómo habla y qué funciona, para ajustar los guiones, armar los cursos y mejorar solo con el tiempo. **Hoy solo se dejan las bases:** se va armando de a poco, con el trabajo de siempre.

**Lo que hay que saber:** Claude no aprende solo entre sesiones. Lo que «aprende» es **lo que queda escrito** en archivos fijos que se leen antes de trabajar. Por eso el sistema es una serie de archivos con reglas claras de cuándo se leen y cuándo se escriben.

## El ciclo
```
Transcripción → Biblioteca (conceptos) + Voz (cómo habla Juan)
      ↓
Guion (lee: voz + biblioteca + APRENDIZAJES)
      ↓
Pieza grabada (reel, clase, historia) con UN código
      ↓
Publicada con su link (campaña + pieza = ese código)
      ↓
Métricas: Meta (alcance, guardados) + web (visitas, cuentas, cursos, compras)
      ↓
Revisión semanal → APRENDIZAJES.md (con la prueba) → vuelve al guion
```

## Las 5 piezas
| Pieza | Qué es | Dónde vive | Estado |
|---|---|---|---|
| 1. **Código por pieza** | El mismo nombre en guion, archivo de video, link (`utm_content`) y resultados. Es lo más importante: sin él no se sabe qué guion trajo a quién | Links para redes (campo «Pieza»), fichas de `campanas/` | La web ya lo guarda (07/11); falta la costumbre |
| 2. **Voz** | Cómo habla y enseña Juan: frases, analogías, ritmo | `MARKETING/EDITOR_IA/guion/voz/` (`AVATAR.md`, `VOZ_Y_ESTILO.md`, `analizar_voz.py`, `PROYECTO_FUTURO.md`) | Existe; falta correrlo con cada clase nueva |
| 3. **Biblioteca** | Una ficha Markdown por concepto, con su fuente (libro p. X, clase y minuto, CANON). No se copian libros enteros: se extraen conceptos | Por definir (propuesta: `MARKETING/EDITOR_IA/biblioteca/`) | Por armar; piloto con el módulo 1 de Armonía |
| 4. **Resultados por pieza** | Pieza → alcance → visitas → mails → cuentas → cursos → compras | Tablas de cada ficha en `campanas/`; «Informe para Claude» (web); Meta cuando esté la clave | La parte de la web ya sale en el informe |
| 5. **Aprendizajes** | Tarjetas con la prueba y un estado: probando, confirmado o descartado | `METRICAS/APRENDIZAJES.md` | **Creado vacío (base)** |

**Obsidian como visualizador de la biblioteca (decisión de Juan, 2026-11-08):** la biblioteca es una carpeta de Markdown que Obsidian abre como «bóveda».
- Fichas con propiedades (categoría, nivel, canciones, fuente) y enlaces `[[...]]`: la vista de grafo muestra las relaciones entre temas, y Canvas sirve para diseñar cursos.
- Tipos de ficha: conceptos, notas, intervalos y acordes (**generadas con el motor de teoría**: exactas y conectadas), canciones, clases, el método de Juan y dudas de alumnos (sin nombres).
- Son archivos `.md` comunes: los mismos leen Claude, los MCP locales y Mini-Juan.
- De ahí salen evaluaciones, juegos, apps y cursos.
- Para Juan es también lo que lo **diferencia**: un universo propio de material y herramientas que sale de su forma de enseñar.
- Piloto: módulo 1 de Armonía, 15–20 fichas + las notas y acordes que aparecen.

**Teoría:** el canon vivo de Juan (`MOTOR/canon/`, ver `LEEME.md`) es su forma de enseñar actualizada, **no una verdad estricta**. Lo que se puede calcular (notas de un acorde, intervalos, grados) lo calcula el motor de teoría (`MOTOR`), nunca una IA de memoria.

## Reglas de aprendizaje (aprobadas por Juan el 2026-11-16; mandan sobre las del 07/11)
| # | Regla |
|---|---|
| 1 | **Fuente de datos = API de Meta.** Cada pieza se identifica por su ID (Instagram o Facebook) más la etiqueta de Juan (ej. «Piedra y camino»). No se unen filas por fecha y descripción; el CSV de Business Suite solo completa lo que la API no da. |
| 2 | **Cada pieza se juzga por la métrica de SU función** en el plan de 90 días (`MARKETING/docs/Membresia-90-Dias.pdf`): lunes guardados y seguidores nuevos · miércoles guardados y respuestas · jueves comentarios y compartidos · viernes clics, mensajes e ingresos · domingo respuestas en historias y guardados. No se comparan vistas entre funciones distintas. |
| 3 | **Tres niveles de evidencia:** *pista* (1 o 2 piezas) · *probando* (mismo patrón en 3 o más piezas de semanas distintas) · *confirmado* (solo lo confirma Juan) · *descartado* (no se borra). |
| 4 | **Alcance no es venta.** Cada tarjeta dice qué mide: alcance, interacción, lead (mail o usuario) o venta. Una pieza con alcance y sin ventas no se declara ganadora. |
| 5 | **Los datos anteriores a la reconexión (13/11/2026) solo sirven para buscar pistas.** Se prueban con piezas nuevas antes de confirmar. |
| 6 | **Ritual semanal (domingo a la noche, el tablero del plan de 90 días):** sincronizar con Instagram → descargar métricas → informe de 5 líneas → tarjetas propuestas → recién entonces armar la semana. Sin datos al día no se planifica. |
| 7 | **Cierre de sesión:** Claude actualiza siempre `ESTADO.md`, la bitácora y `memory.md`. |
| 8 | **Transcripciones sin nombres de alumnos** antes de entrar al repo. Lo que Claude aprende queda «propuesta» hasta que Juan confirma. |
| 9 | **Instagram y Facebook siempre juntos:** toda medición, informe o análisis incluye la **tabla comparativa de las dos redes** (misma pieza, mismas métricas, lado a lado), aunque Juan hable solo de una. Cuidado: Facebook cuenta «reproducciones de 3 s y de 1 min» e Instagram «vistas»; no son la misma métrica, se rotula cada una. |

## Reglas anteriores (base del 07/11; donde choquen con las de arriba, mandan las de arriba)
1. **Antes de escribir un guion, un reel o un texto de venta:** leer `METRICAS/APRENDIZAJES.md`, solo las tarjetas **confirmadas**, además de la voz.
2. **Cada pieza nueva** lleva su código y su link con pieza, y se anota en la ficha de su campaña.
3. **Cada vez que Juan pasa un informe o métricas:** actualizar los resultados de las piezas y proponer tarjetas nuevas o cambios de estado. Juan decide qué pasa a «confirmado».
4. **Cada clase transcrita:** cuando exista la biblioteca, sacar sus conceptos a fichas; mientras tanto, anotar en `APRENDIZAJES.md` (sección «Ideas de contenido») las dudas o temas que aparecen.
5. **Cuidados:**
   - Contar personas, no porcentajes: con 3 personas no se confirma nada.
   - Cambiar una cosa por vez.
   - Todo con su fuente.
   - Nunca datos de alumnos, solo patrones y preguntas.
   - Nada se publica sin el OK de Juan.
   - Lo que deja de funcionar se marca «descartado» y no se borra.

## Fases (cada una cuando la anterior ya anda)
1. **Con el lanzamiento de Armonía:** código por pieza + `APRENDIZAJES.md` + revisión semanal (Juan baja el informe y lo pasa).
2. **Clave de Meta:** las métricas de Instagram se bajan desde acá (`PLAN.md` → «Actualización 2026-11-07»).
3. **Biblioteca, piloto:** fichas del módulo 1 de Armonía + unas 10 preguntas de opción múltiple comprobadas con el motor de teoría, cargadas como cuestionario de la web (`/c/<nombre>`).
4. **Voz con cada clase:** correr `analizar_voz.py` en cada transcripción nueva.
5. **Resumen semanal automático** (tarea programada), recién cuando la fase 1 lleve varias semanas andando.

## Ideas por área (para más adelante; ★ = rinde mucho con lo que ya existe)
**Contenido**
- ★ Un video → 20 piezas con código (reels, carruseles, historias, post largo, mail, pregunta para la comunidad).
- ★ Banco de ganchos con sus resultados: variantes de los que funcionaron, no inventos.
- Calendario sugerido según lo que funciona y lo que falta probar.
- Avisar qué pieza vieja conviene regrabar.
- Descripciones y hashtags según lo que trajo gente.

**Cursos**
- ★ Al terminar un curso, ver qué conceptos cubrió, cuáles quedaron flojos y qué pregunta la gente sin respuesta (el próximo curso).
- ★ Material de cada clase (PDF, resumen, ejercicios, tarea) desde la transcripción y las fichas, en la voz de Juan.
- ★ «Dónde paran» de Métricas cruzado con la transcripción: en qué minuto y con qué explicación se va la gente.
- Exámenes y juegos desde la biblioteca, con respuestas comprobadas por el motor.
- Rutas nuevas ordenando todas las clases por concepto y nivel.

**Ventas y web**
- ★ Código también en landings y mails, para comparar qué texto hace tocar «Sumarme».
- Mails automáticos escritos con los argumentos que funcionan.
- Preguntas frecuentes reales (comentarios, comunidad, dudas de clase, sin nombres).
- Con el tiempo, cuántos pasan de prueba a pago según la oferta.

**Comunidad y alumnos**
- Borradores de respuesta a dudas, en la voz de Juan y con la clase donde está explicado (él aprueba).
- Para quien se enfría, la ficha o el video exacto que lo destraba.
- Ideas de vivos con las dudas de la semana.

**Para Juan**
- ★ Informe semanal en 5 líneas: qué funcionó, qué no, qué probar, qué grabar.
- Su forma de enseñar documentada (completa el CANON con lo que funciona).
- Un asistente que sabe todo lo suyo: «¿dónde expliqué los Drop 2?» → clase, minuto y ficha.
