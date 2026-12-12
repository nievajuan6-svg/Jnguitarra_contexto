# Aprender el oficio con lo que ya hicimos

Guía para ordenarte y trabajar como se trabaja en equipos profesionales, **usando como ejemplos los archivos reales de este repo**. Complementa a `plan_profesionalismo.md` (el marco: etapas, revisiones, estándares) con la parte práctica: *cómo se piensa y se hace* cada cosa. Versión 0.1 · 13/10/2026.

> Cómo usarla: no hace falta leerla de corrido. Elegí **una lección por semana**, hacé su ejercicio (15 a 30 minutos) y seguí. Cada lección dice **dónde mirarlo en el repo**.

---

## Las 12 lecciones

### 1. Separar el «cerebro» de la pantalla
**La idea:** la lógica (reglas, cálculos) va en archivos que no saben nada de pantallas ni de archivos del disco. La pantalla y los botones son una capa fina que los llama. Así lo mismo se usa en el navegador, en el servidor y en la terminal, y se puede probar sin abrir nada.
**Dónde verlo:** `MOTOR_TEORIA/herramientas/lector-partituras/nucleo/svg-core.mjs` es el cerebro (dibuja un SVG a partir de datos). Lo usan tres capas finas distintas: `json-a-svg.mjs` (terminal), `editor/servidor.mjs` (guardado) y `editor/editor.js` (navegador). En Machete, `hoja.js` es cerebro puro («módulo PURO: no toca el DOM», dice su primera línea) y `dibujo.js` es la capa que pinta.
**Ejercicio:** abrí `hoja.js` y buscá una línea que mencione `document` o `window`. No hay. Esa es la señal de que es puro.

### 2. El contrato se escribe antes que el código
**La idea:** cuando dos partes tienen que entenderse (el revisor y Machete), primero se escribe **qué datos se pasan**. Después cada parte se programa por su lado.
**Dónde verlo:** `docs/contrato/formato_tema_v2.md`. Dice qué campos tiene un tema, cuáles son opcionales y qué significa cada uno. El revisor lo produce, `exportar.mjs` lo traduce y `hoja.js` lo lee: nadie tuvo que adivinar.
**Ejercicio:** elegí una cosa que quieras agregar (por ejemplo, «letra de la canción»). Antes de programar, escribí en 5 líneas qué campo sería, de qué tipo y si es obligatorio.

### 3. Simular antes de escribir
**La idea:** toda acción que cambia datos importantes tiene una versión de «mostrame qué haría» que no toca nada.
**Dónde verlo:** `exportar.mjs` sin `--escribir` solo muestra qué entraría. `publicar-en-web.mjs` hace lo mismo («vista previa» y después `--aplicar`).
**Ejercicio:** corré `exportar_a_machete.bat` y respondé **N**. Fijate que no se creó ningún archivo.

### 4. Antes de cambiar algo que anda, medir que no se rompa
**La idea:** cuando cambiás código que ya funciona, primero guardás cómo se comporta y después comparás. Se llama **prueba de regresión**.
**Dónde verlo:** al ampliar `hoja.js`, comparé su salida contra la versión anterior (`git show HEAD:…`) con los 1.410 temas y 4 modos de renglones: 5.640 comparaciones, 0 diferencias. Esa cifra es lo que permite decir «no se rompió nada» sin cruzar los dedos.
**Ejercicio:** pedile a Claude que repita esa comparación después de tu próximo cambio en `hoja.js`.

### 5. Nunca pisar el original
**La idea:** lo que produjo la máquina se guarda aparte de lo que corregiste vos. Así se puede medir cuánto se equivocó y se puede volver atrás.
**Dónde verlo:** `salida/<libro>/json/_original/` (lo que leyó Claude) vs `json/` (corregido). Los estados `pendiente → en revisión → aprobada → revisada` (en `_revision.estado`) dicen en qué etapa está cada cosa.
**Ejercicio:** corregí un acorde en el revisor y mirá los dos archivos `p041.json`: el original y el tuyo.

### 6. No inventar: marcar la duda
**La idea:** un sistema profesional prefiere decir «no sé» a mentir con seguridad. Lo que falta queda **vacío y visible**, no completado con una suposición.
**Dónde verlo:** los campos en rojo del revisor (estilo, tonalidad), el `?` que deja Claude donde duda, el acorde rojo que `teoria.js` no reconoce, el botón «Aprobar» que se niega si queda algo sin resolver. Está escrito como regla en `MOTOR_TEORIA/herramientas/lector-partituras/CLAUDE.md`.
**Ejercicio:** buscá en el revisor una página con `?` y fijate qué escribió Claude en la duda: es información, no ruido.

### 7. Cambios aditivos: agrandar sin romper
**La idea:** para sumar algo nuevo, se agregan campos opcionales y se mantiene lo viejo funcionando. Se versiona (`formato_version`) para saber qué es qué.
**Dónde verlo:** los temas de folclore se suman a los de jazz **sin tocar la tabla ni el formato del jazz**; Machete lee `tema.estructura` solo si existe. `plan_profesionalismo.md` §3 aplica el mismo principio al repo entero («propuesta aditiva»).
**Ejercicio:** en `hoja.js` buscá `est ?` o `if (est)`: cada una es un camino nuevo que no toca el viejo.

### 8. Commits chicos, con mensaje que explica el porqué
**La idea:** Git es la máquina del tiempo. Un commit = una idea terminada. El mensaje responde «qué hice y para qué», no «cambios».
**Dónde verlo:** `git log --oneline` en `APPS`. Los mensajes existentes («Una carpeta por app, motor compartido y publicar-en-web.mjs…») son un buen modelo.
**Hábito:** antes de empezar algo grande, un commit + una marca (`git tag antes-de-lo-que-sea`). Después de cada paso que anda, otro commit. Si algo sale mal, volvés a la marca.
**Ejercicio:** al terminar la próxima sesión, pedile a Claude «hacé el commit de lo de hoy» y leé el mensaje que propone: ¿se entiende sin ver el código?

### 9. Probar de punta a punta con datos de prueba
**La idea:** no alcanza con que cada pieza ande sola: hay que recorrer **todo el camino** con un ejemplo, como lo haría un usuario real.
**Dónde verlo:** probamos PDF → lector → revisor → aprobar → exportar → Machete con dos temas de prueba armados **fuera del repo**, para no ensuciar tus datos. El tutorial (`TUTORIAL_PASO_A_PASO.md`) es ese mismo camino escrito.
**Ejercicio:** seguí el tutorial entero con 3 páginas y anotá dónde te trabaste: esas son las mejoras que faltan.

### 10. Decidir por escrito (ADR)
**La idea:** cada decisión importante se anota en una hoja corta: contexto, opciones, qué elegiste y qué implica. Dentro de seis meses no vas a acordarte por qué elegiste Haiku, y no querés volver a discutirlo con vos mismo.
**Dónde verlo:** plantilla en `plan_profesionalismo.md` §9.2. Decisiones que ya tomaste y siguen sin escribirse: Haiku como lector; solo revisados a Machete; el cifrado real es la fuente de verdad y el `%` es solo notación; folclore y jazz mezclados en el buscador.
**Ejercicio:** escribí **una** en `docs/decisiones/ADR-001-modelo-lector.md` con la plantilla (10 minutos).

### 11. Una carpeta, una responsabilidad; un nombre dice qué hace
**La idea:** el orden es una forma de documentación. Si una carpeta necesita una «y» para describirse, son dos. Los nombres predicen el contenido.
**Dónde verlo:** `docs/cerrados/plan_orden.md` §2 (diagnóstico) y §3 (reglas) explican qué estaba desordenado y por qué, con la regla de nombres; `docs/RENOMBRES.md` dice qué se movió.
**Ejercicio:** abrí `MOTOR_TEORIA/` y contá cuántas cosas distintas hay adentro. Ese número es el desorden.

### 12. Trabajar con Claude como con un colega: pedir propuesta, verificación y evidencia
**La idea:** las mejores instrucciones a Claude no son «hacé X», sino «proponé cómo harías X, mostrame antes de aplicar, y demostrame que anda». Esto es lo que hiciste con el orden del repo y con Supabase, y es lo correcto.
**Fórmulas que funcionan:**
- «Proponeme un plan **antes** de tocar nada.»
- «Hacelo **solo con las páginas de prueba**.»
- «Mostrame qué cambiaría **sin aplicarlo**.»
- «¿Cómo comprobaste que funciona? Mostrame la evidencia.»
- «Dejá por escrito lo que no hagamos ahora.»
**Cuidado:** pedile que distinga **verificado** de **propuesta** (ya lo hace en los planes) y desconfiá de cualquier «ya está» sin una prueba al lado.

---

## Rutina de 15 minutos (una vez por semana)
1. `git status` — ¿qué cambió y no guardé? Si hay cosas, commit.
2. ¿Hay algo en la raíz de `APPS` que no debería estar? (la raíz tiene los documentos guía, el panel, las 5 apps y las carpetas de módulos; ver `docs/LEEME.md`).
3. ¿Hay un documento duplicado o desactualizado? Uno se borra, el otro se corrige.
4. ¿Cada carpeta que usé tiene su `CLAUDE.md` y `ESTADO.md` al día? (el «próximo paso concreto» escrito).
5. ¿Cuál es **la** próxima cosa? Escribirla en `ESTADO.md` de la app activa. Una sola.
6. `node estandares/verificar-docs.mjs` y `node estandares/verificar-repo.mjs --comparar foto.json`: ¿las rutas de los documentos existen y el panel y las apps siguen igual?
7. `git push` al respaldo.

## Mini-glosario de oficio
| Palabra | Significa |
|---|---|
| **Regresión** | Algo que andaba y dejó de andar por un cambio. Las pruebas de regresión la detectan. |
| **Contrato** | Acuerdo escrito sobre qué datos se pasan dos partes. |
| **Aditivo** | Que agrega sin quitar ni cambiar lo que había. |
| **Puro** | Código que solo calcula: mismos datos de entrada, mismo resultado, sin tocar pantalla ni archivos. |
| **Fuente de verdad** | El dato original del que se derivan los demás (acá: el cifrado real; los grados se calculan a partir de él). |
| **ADR** | Registro corto de una decisión. |
| **Idempotente** | Que se puede repetir sin efectos duplicados (cargar el mismo paquete dos veces no duplica temas). |
| **CI** | Integración continua: un robot corre las pruebas cada vez que subís cambios. |

## Qué leer después
- `plan_profesionalismo.md`: etapas de una app, checklist de seguridad/accesibilidad/rendimiento, skills de revisión.
- `docs/LEEME.md`: el índice de toda la documentación; `docs/CONTEXTO_PARA_SESIONES.md`: el contexto que lee una sesión nueva.
- `docs/cerrados/plan_orden.md`: cómo y por qué se ordenó el repo.
- `MOTOR_TEORIA/herramientas/lector-partituras/TUTORIAL_PASO_A_PASO.md`: el recorrido completo del sistema de partituras.
