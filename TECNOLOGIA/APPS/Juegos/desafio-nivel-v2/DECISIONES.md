---
estado: vigente
actualizado: 2026-12-14
---
# DECISIONES — correcciones al diseño (mandan sobre `DISENO.md`)

Juan pidió que no se le pida aprobar nada: estas son las decisiones que tomó la dirección del proyecto. Cada una se puede revertir.

| # | Tema | Decisión | Por qué |
|---|---|---|---|
| 1 | Ritmo folclórico (D2) | Se arma con los patrones de **bombo confirmados por Juan el 17/07/2026** (`BOMBO/bombo.js`: vidala, chacarera, zamba, cueca, chaya), pasados al motor como borrador `ritmos-folcloricos-borrador.json`. El rasgueo de guitarra **no** entra: el material de Juan está en imágenes y no hay patrones escritos. | El diseño pedía patrones de rasgueo que no existen como dato. |
| 2 | Autopercepción | **Una sola pregunta global** («¿Cómo tocás hoy?», 4 opciones: A1 recién empiezo · A2 toco canciones con acordes · A3 entiendo por qué van donde van · A4 arreglo o toco con otros). Se guarda la opción elegida (1 a 4) para no mezclar A3 con A4. «Soy un Dios» y la autopercepción por dimensión se eliminaron. | La de cada dimensión ataba el resultado a lo declarado. |
| 3 | Largo (v3) | **10 a 12 preguntas**: 2 por dimensión (búsqueda binaria sobre los niveles 1 a 3), arranca en el nivel 2 (en el 1 con A1). Tercera pregunta (nivel 2) solo con resultado dudoso (acierto+falla o falla+acierto) y si queda lugar: 10 base sin folclore (hasta 12 con terceras), 12 con folclore y sin terceras. Sin cortes por tiempo. | Juan pidió que sea corto; la v2 llegaba a 22 y 12 minutos. |
| 4 | Dimensiones | **D1 (pulso) eliminada**: ya no hay preguntas de tocar con tiempo. Orden D4, D5, D6, D7, D3 y **D2 solo con folclore explícito** (`OBJ_FOLCLORE` o `EST_FOLCLORE`; nada más la activa). | Folclore solo para quien lo marca. |
| 5 | Guardado | Anónimo, solo inserción, tres tablas (`desafio_sesion`, `desafio_evento`, `desafio_resultado`); migración **escrita, sin ejecutar en producción**. Mientras no esté ejecutada, la app guarda en el navegador y permite exportar. Sesión válida para el informe: terminada, de 1 a 40 min, con al menos 1 pregunta; quien contesta todo «no sé» cuenta (es el principiante honesto). | Producción es de Juan. |
| 6 | Resultado honesto | Encabezado «orientación de 2 preguntas por tema, no un examen». Se compara la autopercepción con el estado más repetido (empate: el más bajo): un escalón arriba → «Sabés más de lo que pensás»; creía sólido y salió inicial → «Lo conocés, pero en el desafío no salió…»; lo demás, sin hallazgo. | Evitar decir lo que 2 preguntas no pueden sostener. |
| 7 | Oído y «Pasar» | Los ítems con sonido llevan «Pasar» si no hay audio: se reemplaza por otra pregunta del mismo nivel (1 vez por dimensión); si ya se usó, la dimensión queda sin medir. | Diseño §9 punto 5. |
| 8 | Oferta y sesión individual | La tarjeta ofrece lo pago que sale del punto más flojo; lo gratis va en «Por dónde seguir»; quien está arriba va a «Agendar sesión individual» por WhatsApp. Los links apuntan a lo que existe (`/regalo`, `/cursos/ritmosfolk`, `/membresia`, `/armonia`, `/vivo`). | Es de Juan; los pasos son sugerencias. |
| 9 | Mail | Opcional, al final, **separado** del `sid`; sin formulario propio: se usa el camino existente (`/registro`). | Mantener anonimato. |
| 10 | Informe para Juan | `informe/informe.mjs` lee los registros exportados (JSON) y arma `informe.html`; con un conjunto simulado marcado como SIMULADO. | Es lo que Juan pidió. |
| 11 | Teoría | Todo sale del motor (borradores `ritmos-folcloricos`, `cadencias`, `figuras-ritmicas`, `herrera`); lo que no se pueda derivar va a `PENDIENTES_MOTOR.md`. | Regla «un solo motor». |

La v2 (hasta 22 ítems, 7 dimensiones con pulso, autopercepción por dimensión, simulación de ajustes A1 a A7) queda en el historial de git.

## 2026-12-15 (noche) · Revisión con los apuntes de Juan (lo que debí leer desde el principio)
**Fuentes leídas:** `TRABAJO/APRENDER/VOZ_DEL_ALUMNO.md` (problemas, obstáculos y objetivos de 401 sesiones), `BANCO_DE_PREGUNTAS.md` (83 preguntas de alumnos), `MARKETING/EDITOR_IA/guion/voz/AVATAR.md` (cómo habla Juan), `APRENDIZAJES.md`, y `MOTOR/datos/importados/notas-gemini/por-tematica/cadencias.md` + `preguntas/cadencias.md` (cómo define Juan conclusiva y suspensiva en clase). **No leídas:** las transcripciones crudas de las clases.
- **Trabas = lo que dicen los alumnos** (VOZ_DEL_ALUMNO §1 y §3): ritmo y rasgueo (167 sesiones), cantar y tocar a la vez (182), cambiar de acorde con fluidez (110), teoría que no se vuelve práctica (179), memorizar posiciones (76), no saber por dónde seguir («exceso de información sin plan», BANCO #82), poco tiempo (31), vergüenza (28). Se ocultan las que repetían un objetivo: mástil, rearmonizar, improvisar, cifrado. `Componer` y `Cantar y tocar` vuelven a mostrarse aunque ninguna dimensión las mida: sirven para saber qué contenido falta.
- **Objetivos:** `OBJ_FOLCLORE` oculto (ya es un estilo). **Autopercepción** en palabras de Juan: «Uso tríadas y grados en el mástil» / «Arreglo, rearmonizo o improviso».
- **Conclusiva / suspensiva** (clases 2026-05-07, 2026-08-05, 2026-08-12): se define por tener un dominante; conclusiva = resuelve en la tónica; suspensiva = queda esperando (semicadencia en el V, V–IV, II–V–III). En las clases el VI también es conclusivo y en la prueba del 15/12 «no es ni una ni otra»: **el VI no aparece como opción** (habría dos respuestas). La pregunta suspensiva usa progresiones enteras de `oido.frases` del motor, porque con solo el último acorde no alcanzan cuatro opciones sin repetir clase.
- **Camino por respuestas** (`necesidades.js › caminoDe`): objetivos y estilos reparten puntos (3·2·1) entre las dimensiones que hacen falta; las trabas suman 1; se miden las 4 con más puntos, la más importante primero; D2 solo con folclore. Sin señal: las 5 de siempre. **Ritmo del usuario** (`nucleo.js`): cada dimensión arranca según cómo le fue en las anteriores (40 % lo que dijo de sí, 60 % lo que mostró) y si en dos dimensiones seguidas no acierta ninguna, termina ahí.
- **Pendiente de Juan:** revisar los caminos (tabla `CAMINO_OBJ` / `CAMINO_EST`: qué dimensiones pesan para cada objetivo y estilo) y si quiere preguntas de intercambio modal, notas guía o shell voicing (preguntas #20, #31, #76-78 del banco), que aparecen mucho y hoy no se miden.

## 2026-12-15 (tarde) · Escalones finos y temas puntuales
- **Mástil nivel 3 estaba mal para el básico** (Juan: «tónica de la cuerda 2, acorde de cuatro notas, es imposible»). Ahora el nivel 3 de D4 tiene dos escalones: **5** = dos notas en cualquier lugar, nota en un lugar alto (cuerdas 6 y 5, trastes 8 a 15) y «¿qué acorde forman estos puntos?» con un bajo y una tríada; **6** = acorde de cuatro notas con tónica indicada («tomando como tónica…»), sin decir que es drop 2.
- **Escalón fino 1..6** (dos por nivel, `nucleo.js › escalon`): sale de lo que dijo en «¿Cómo tocás hoy?» (se guarda la opción 1..4) y de la última respuesta de esa dimensión. Se pasa al banco (`generar(..., escalon)`), D4 y D6 eligen el tipo de pregunta con él, y queda guardado en cada ítem (`e`). **No son los módulos de los cursos**: son escalones de lo que la persona demuestra, para ver dónde se junta la gente.
- **Informe, sección 9 «Temas puntuales»**: por cada tipo de pregunta del banco, cuánta gente lo vio, cuántos no lo resuelven, cuántos dicen «no sé» y si hoy hay algo en la plataforma (`hay` / tutorial en la lista / `nada`). Arriba va la lista de los que no tienen nada y los falla ≥ 40 %. La cobertura de cada tema está en `TEMAS` (informe.mjs): **hay que revisarla cuando se grabe algo nuevo**.
- `eventos` en Supabase todavía no tiene columna para `e`: el escalón viaja en el JSON de la sesión, no en la tabla (se puede deducir del id del ítem).

## 2026-12-15 (noche) · «¿Qué acorde forman estos puntos?» rehecha con Drop 2 y Drop 3
- **Qué estaba mal (Juan):** decía «tomando como tónica la nota de la cuerda 3» y las cinco opciones empezaban por la misma nota (Eb…): se resolvía por deducción. Además usaba calidades raras (dim7, mMaj7, aumentados).
- **Fuentes leídas:** libro de Juan (`DOC_EGC-LIBRO-EDITADO-V2.pdf`, págs. 73-75: Drop 2, Drop 3 y Drop 2 & 4, en todas sus inversiones) y `MOTOR/datos/importados/voicings-borrador.json` (clase VIVO 04). Las inversiones coinciden: Drop 2 = 5137, 7351, 1573, 3715; Drop 3 = 3157, 5371, 7513, 1735 (grave→agudo). Sin leer todavía: las transcripciones crudas de las clases.
- **Ahora:** solo Drop 2 (4 cuerdas seguidas) y Drop 3 (el bajo salta una cuerda) de maj7, 7, m7 y m7b5, en sus cuatro inversiones; la pregunta es solo «¿Qué acorde forman estos puntos?», sin dar tónica ni decir el tipo. Las opciones tienen raíces distintas (siempre una con el bajo tomado como tónica, la trampa de siempre, y una con la misma raíz y otra calidad). Los grados salen de la tabla del motor; el borrador de voicings viaja embebido (solo drop_2 y drop_3).
- **Pendiente de Juan (ya figuraba en el borrador):** cómo se nombran las inversiones del Drop 2 y si la tabla entra a `MOTOR/data/` como `voicings.json`. Drop 2 & 4 no se usa (no está calculado en el motor).

## 2026-12-15 (noche) · Enunciados que dicen de qué hablan
- Juan: «cuando se refiere a CADENCIAS hay que decirlo, cuando se refiere a TONALIDAD hay que decirlo… "En Fa mayor…" no se entiende a la primera» y «¿Cuál suena? hay que especificar… como un examen de opción múltiple de una escuela profesional de guitarra».
- **Orientación (no regla fija):** nombrar el tema antes del dato. Armonía funcional: «En la tonalidad de Fa mayor, …»; «…es una cadencia conclusiva|suspensiva»; «está en la tonalidad de X. ¿Cómo queda en la tonalidad de Y?». Oído: «Escuchá los acordes en la tonalidad de Do mayor. De las progresiones de esta lista, ¿cuál es la que suena?», «Escuchá esta cadencia en la tonalidad de Do mayor. ¿Cómo termina: conclusiva o suspensiva?», «Escuchá el acorde. ¿Es mayor o menor?». Acordes con barra: «En el acorde Gm/D, el bajo toca…».
- Las progresiones de «¿Cuál suena?» no son todas cadencias, por eso dice «progresiones»; si Juan prefiere «cadencias» solo en las que terminan en V–I, IV–I o II–V–I, se cambia.
- Antes las preguntas de oído mostraban grados (I – IV – V) sin decir la tonalidad: ahora la dicen.

## 2026-12-15 (noche) · Dónde ponerlo y mandarlo por mail
- Revisada la web (jnguitarra.com, 15/12/2026): `/desafio` existe pero está apagada (`DESAFIO_PUBLICADO = false` → 404) y ningún menú ni página lo enlaza; el home habla de «Desafíos» de la comunidad (videos), otro concepto: cuidar el nombre.
- **Corregido acá:** dentro de la web el desafío corre en un iframe fijo y no veía el `?origen=` / `utm_*` de `/desafio?...`: todo quedaba como «web». Ahora (`registro.js › busquedaDeLaVisita`) suma la búsqueda de la página de afuera. El Redactar de mails ya pone solo `utm_source=mail&utm_medium=redactar&utm_campaign=…` a los links de jnguitarra.com, así que un botón a `/desafio` queda medido como «mail».
- Para publicar hace falta el OK de Juan: `node publicar-en-web.mjs Juegos/desafio-nivel` (desde APPS) y `DESAFIO_PUBLICADO = true` en la web.

## 2026-12-15 (noche) · Nombre público: TEST DE NIVEL
- Juan: el nombre es «TEST DE NIVEL» / «HACÉ EL TEST DE NIVEL» (no «Descubrí tu nivel»; «Desafíos» ya es de la comunidad). Cambiado lo que ve la persona (marca de arriba, título de la pestaña, «Repetir el test», mensaje de WhatsApp) y el informe. **No se tocaron** los códigos de medición (`data-analitica="desafio_…"`, tablas `desafio_*`, ruta `desafio-nivel`): cambiarlos rompe la continuidad de las métricas; se renombra solo lo visible.


## 15/12/2026 · El test dentro de la web (ruta /test-de-nivel)
- **Conexión con la web** (`src/anfitrion.js`): con `?anfitrion=1` el test le pide a la página de afuera su configuración (dirección y llave PÚBLICAS de Supabase, WhatsApp y, si la persona tiene cuenta, su sesión) y avisa tres hechos para Google Analytics (`test_inicio`, `test_fin`, `oferta_clic`). También le entrega el resultado en la forma que lee el panel de la persona. Abierto solo, no cambia nada.
- **La portada aparece enseguida**; la configuración llega mientras la persona la lee y «VOY» la espera hasta 1,5 s si hiciera falta. El aviso «listo» se repite cada 0,3 s hasta que la página de afuera contesta (si no, la primera visita perdía la configuración: lo mostró la prueba en la web real).
- **Puertas de entrada**: los links de la web usan `utm_source=instagram&utm_medium=bio|reel…`; el test los traduce (bio_ig, reel, otro). El nombre de campaña acepta guiones (los mails de la web lo arman como «2026-12-15-asunto»); la migración 0139 también.
- **Peso**: el armado quita los comentarios de línea entera: 372 KB (antes 419).
- **app.json** para `publicar-en-web.mjs`: publica en `public/juegos/test-de-nivel/`; la página es `/test-de-nivel`.

- **Migración = 0139** (no 0140): la última de la web es la 0138; el número 0140 era del borrador. El SQL vive solo en `JNGUITARRA_V2/supabase/migrations/`; `datos/sql.test.js` lo lee de ahí (variable WEB_REPO).
