---
estado: vigente
actualizado: 2026-11-22
---

# Machete Modal — plan de mejoras (pedido de Juan, 22/11/2026)

**Idea de Juan:** que Machete Modal sea un **visor y editor de cifrado** con tres modos: **(1) Canciones** (elegir un tema y que lo analice), **(2) Progresiones** (elegir una cadencia, por ejemplo II V I, y una tonalidad) y **(3) Editor de cifrado** (plantilla tipo Real Book, todo a mano). Mejorar lo que hay, **sin agregar de más y sin optimizar para celular todavía**. Referencia visual y de funciones: **Diagramas de mástil**.

Marcas: ✅ ya existe · 🔶 propuesta mía a confirmar · ❓ pregunta para Juan (al final).

## 1. Lo que ya existe y sirve (revisado hoy)
- ✅ **La rejilla por compás ya está prevista:** `hoja.js` tiene `gridDeCompas` (4/4 → 4 posiciones, 3/4 → 3, 6/8 → 6) y reparte los acordes en esa rejilla (los temas «con estructura» ya traen la posición de cada acorde; los demás se reparten parejo). Lo que cambia es **dónde se dibuja el acorde** (hoy arriba del compás, `Y_ACORDE=40`).
- ✅ **Los datos ya traen los grados** (`d`, p. ej. `iv7 bVII7 bIIImaj7`), la tonalidad, el compás (`ts`), las secciones (`sc`) y los 1.410 temas. **AUTUMN LEAVES** está (24 compases, sol menor, 4/4, 120).
- ✅ **El Machete ya tiene botones de modo** arriba («Estudio» y un «II V I» apagado): son el lugar natural de los modos nuevos. Diagramas de mástil usa el mismo patrón (Libre / Escalas / Acordes / Analizador).
- ✅ **Las escalas sugeridas por acorde** ya existen (`escalas-ui.js`, `_comun/motor/escalas.js`).
- ✅ **Los arpegios ya existen en Diagramas de mástil** (`CATALOGO_ACORDES` con sus grados y la superposición «arpegio» sobre el mástil), pero **están adentro de ese archivo**: hay que **llevarlos al motor común** (`_comun/motor/`) para que las dos apps usen el mismo.
- ✅ **La lista de progresiones ya existe:** `MOTOR/data/top-progressions.json` (334 progresiones destiladas de los 1.410 standards, por categoría y con el porcentaje de canciones donde aparecen) y `progression-grammar.json` (cómo pasar grados romanos a acordes).
- ✅ **El dibujo es un SVG** que ya se adapta a la cantidad de compases (renglones automáticos): sirve para progresiones de cualquier largo.

## 2. Plan por etapas (cada una se muestra y se aprueba antes de seguir)
**Antes de cada etapa:** una **muestra** (página HTML con el dibujo nuevo, editable) para que Juan la apruebe; después se programa, se prueba y recién ahí se habla de publicar. Nada se publica sin su OK.

| # | Etapa | Qué incluye | Por qué en este orden |
|---|---|---|---|
| 0 | **Muestra de la hoja nueva** con AUTUMN LEAVES | Cómo se vería: acorde adentro del compás en su tiempo, grados arriba del acorde, franja de anotaciones arriba de los compases | Es la base de todo; si no se ve bien, lo demás se complica |
| 1 | **La hoja nueva** | Acordes dentro del compás (rejilla de 4, 3 o 6); grados arriba del acorde; franja de anotaciones (escalas) **arriba** de los compases; el acorde es lo principal | Todo lo demás dibuja sobre esto |
| 2 | **Abrir con un tema cargado** | Al entrar ya muestra AUTUMN LEAVES con grados y escalas sugeridas; después, el último que abriste | Lo primero que ve un alumno |
| 3 | **Exportar el cifrado solo** | Opciones: acordes solos, + grados, + escalas/anotaciones; PNG, PNG transparente, SVG, PDF; el mismo panel que Diagramas | Es «muy poderoso» y es chico una vez hecha la hoja |
| 4 | **Buscador más ágil** | Resultados al escribir, sin tildes ni mayúsculas, por tema, autor o estilo; flechas y Enter; lo encontrado resaltado | Mejora lo que hay |
| 5 | **Barra de modos y panel izquierdo compacto** | Modos con ícono y nombre abajo (como Diagramas): Canciones · Progresiones · Editor. Panel izquierdo con **íconos y ayuda al pasar el mouse** en vez de textos largos, agrupado sin scroll | Prepara el lugar donde entran los modos 6 y 7 |
| 6 | **Arpegios (en el modo Canciones)** | Llevar el catálogo de arpegios al motor común y mostrarlos en la franja de anotaciones **con el mismo sistema que las escalas posibles** | Los reusan Progresiones y el Editor |
| 7 | **Modo Progresiones** | Lista de progresiones (de QUINT) + selector de tonalidad → pone los acordes (II V I en C → Dm7 G7 Cmaj7); botón **Analizar**: modos de cada acorde (Dórico, Mixolidio, Jónico), arpegios y escalas alternativas; el SVG crece según los compases | Usa la hoja, los arpegios y la lista que ya existen |
| 8 | **Modo Editor de cifrado** | Plantilla Real Book (24 compases como AUTUMN LEAVES), título e intérpretes editables, acordes escritos **a mano** en cada compás; todo manual (no reconoce ni sugiere); se eligen escalas, arpegios y modos de listas para anotar y exportar; guardar y abrir archivo; deshacer/rehacer | Lo más grande: va al final |

## 3. Decisiones técnicas (mías, para que Juan las conozca)
- **Todo corre en el navegador**, sin servidor propio y **sin gastar CPU de Vercel**: las listas (progresiones, arpegios, escalas) son archivos fijos.
- **Cambia la regla de la hoja:** hoy «sin estructura la hoja tiene que quedar idéntica» a la versión anterior. Como ahora **cambiamos el dibujo a propósito**, esa prueba se reemplaza por otra: **los datos** (qué acorde cae en qué compás y en qué tiempo) tienen que seguir idénticos en los 1.410 temas; lo que cambia es solo la posición en el dibujo.
- **Los cambios de estructura que ya estaban sin publicar** (ritornelos, casillas, `%`) se publican **junto con** la hoja nueva, en una sola vez, previa vista previa del publicador.
- **No se optimiza para celular todavía** (pedido de Juan); no se agregan funciones fuera de este plan.

## 4. Preguntas para Juan (cada una con mi propuesta por defecto)
1. **Orden vertical dentro del compás.** Propongo de arriba hacia abajo: *anotaciones* (escalas, arpegios, modos) → *grados* → *acorde*. ¿Los **grados** van **adentro** del compás, encima del acorde, o **afuera**, arriba de la línea del compás?
2. **Dónde cae el acorde.** Con un solo acorde en el compás: ¿pegado a la izquierda (tiempo 1, como el Real Book) o **centrado**? Con dos acordes en 4/4, ¿en los tiempos 1 y 3?
3. **Al abrir.** ¿Siempre AUTUMN LEAVES, o AUTUMN LEAVES la primera vez y después **el último tema que abriste**?
4. **Buscador.** ¿Qué es lo que más te molesta hoy? (propongo: resultados al escribir, sin tildes, por autor/estilo, con flechas y Enter).
5. **Exportar solo el cifrado.** ¿Qué debe llevar: título, autor, tonalidad, tempo, secciones (A, B…), número de compás? ¿Con o sin grados?
6. **Progresiones.** La lista de QUINT tiene **334**. ¿Las mostramos todas con buscador y por categoría, o primero una selección corta (las 30 más usadas) y «ver todas»? En **Analizar**, ¿mostramos modos, arpegios y escalas alternativas **todo junto** o a elección?
7. **Editor.** ¿Cómo escribís los acordes: tocás un compás y escribís `Dm7 G7` (un espacio separa acordes) o cada tiempo por separado? ¿Entran **repeticiones y casillas (1. 2.)**? ¿Se puede agregar y quitar compases, y poner secciones (A, B)?
8. **Guardar en el editor.** ¿Alcanza con **descargar y abrir un archivo** (como el JSON de Diagramas) y recordar el último en el navegador, o lo querés guardado en **la cuenta**? (en la cuenta es más trabajo y toca la base).
9. **Anotaciones.** ¿Solo elegidas de las **listas** (escalas, arpegios, modos), o también **texto libre** arriba de un compás?
10. **Panel izquierdo.** ¿**Solo íconos** con ayuda al pasar el mouse, o íconos **con una palabra corta** debajo (como los botones de Diagramas)?
11. **Orden de las etapas.** ¿Te sirve el de la tabla, o querés los modos (7 y 8) antes de pulir el buscador y el panel?
