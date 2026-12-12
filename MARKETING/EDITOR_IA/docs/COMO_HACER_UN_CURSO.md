# Cómo hacer un curso: paso a paso

Para Juan. Sin código, sin terminal. Lo que vos hacés está en **negrita**; lo que hace Claude, en cursiva.

## Antes de empezar (una sola vez)
- Tené a mano **EDITOR_IA** (el acceso directo del escritorio, abre `EDITOR_IA.html` en Chrome).
- Claude Code se abre **en la carpeta `MARKETING/EDITOR_IA`**, como siempre.

## Paso 1 · Grabar
1. **Grabá con OBS.** Si te equivocás, repetí la frase y seguí: la última toma de cada parte es la que queda.
2. *(Opcional)* Si querés ayudar a Claude: decí "corte" en voz alta antes de repetir una toma.

## Paso 2 · Guardar el video en CRUDOS
3. **Poné el video en la carpeta `CRUDOS`** (dentro de `MARKETING/EDITOR_IA`).
4. Nombre sin espacios y con la fecha primero, por ejemplo `2026-11-02_flor-azul.mp4`. (Si ya está con otro nombre, no pasa nada: usá ese.)

## Paso 3 · Armar el pedido en el panel
5. **Abrí EDITOR_IA** y tocá la ficha **VIDEOS** (arriba).
6. **Arrastrá el video** al recuadro punteado, o escribí su nombre.
7. **Elegí "Curso".**
8. En "Indicaciones" **escribí en tus palabras** qué querés. Por ejemplo: `son 4 clases, ajustalas` o `dividilo según mis métricas`.
9. **Tocá "Copiar pedido".**

## Paso 4 · Pegárselo a Claude
10. **Abrí Claude con doble clic en `ABRIR_CLAUDE.bat`** (así ya está en la carpeta correcta y no gasta nada buscándola). Pegá con **Ctrl+V** y tocá **Enter**.
11. *Claude transcribe el video, marca los reinicios y las tomas repetidas, y prepara una ficha de texto.* Esto **tarda un rato** (una grabación de 30 minutos lleva más de 20 minutos) y la compu va a andar lenta. Podés dejarla trabajando.

## Paso 5 · Revisar la tabla
12. *Claude te muestra una tabla: cada clase con su inicio, fin, duración y por qué la cortó.*
13. **Leela.** Si algo no te gusta, **escribile en español**: "la clase 2 es muy larga", "pasá esto a la clase 3", "no cortes ese tramo, ahí estoy tocando".
14. Cuando esté bien, **escribí "ok, aprobado".** Hasta que no lo digas, Claude no genera nada.

## Paso 6 · Que Claude te deje todo listo para DaVinci
15. *Claude arma UNA carpeta por video crudo en `EXPORT\DAVINCI\<video>\` con una sola línea de tiempo (las clases separadas por un espacio vacío)* (unos 5 minutos en total, **sin renderizar los videos**). Te avisa cuando termina.

## Paso 7 · Importar en DaVinci y ajustar
16. En DaVinci: **File → Import → Timeline → Import AAF, EDL, XML…** y elegí el archivo **`.fcpxml`** de esa carpeta. No hace falta importar nada antes: trae tu video original enlazado, los cortes como clips sueltos, un marcador amarillo en cada unión y **los gráficos ya puestos** en la pista de arriba.
17. **Ajustá lo que haga falta:** estirá un corte (aparece lo que estaba más allá, porque cada clip apunta al crudo completo), borrá repeticiones, mové gráficos. Los marcadores te dicen qué se sacó en cada unión.
18. **Exportá desde DaVinci** (pestaña Deliver). Es el único render.
- **Cambiar el texto de un gráfico:** pedíselo a Claude ("en la clase 2 el título es…"). Rehace solo ese clip en segundos y lo reemplazás.
- **Si preferís los videos ya cortados** (sin DaVinci), pedíselos: se renderizan aparte y tardan.
- **Si algo sale en rojo** (sin video): usá el `.fcpxml`, no el `.edl`; o clic derecho en los clips → *Relink Selected Clips…* y elegí la carpeta `CRUDOS`. Si movés el crudo de lugar, hay que volver a enlazarlo.
- **Ajustes de corte por prompt** (antes de importar): "en la clase 1, minuto 2:51 se corta la voz" → Claude lo corrige en el plan y rehace el paquete (los gráficos que no cambiaron se reusan).

## Paso 8 · Subirlas
18. **Subí las clases a Bunny, en orden** (la 1 primero, la 2 después…). El orden importa.
19. **Copiá el ID de cada una**, en ese mismo orden.
20. **En tu web:** admin → el curso → carga masiva de Bunny → pegá los IDs, uno por línea.
21. **Mirá una clase desde el celular.**

En el panel **Videos** podés ir tildando cada paso: te marca cuál sigue.

## Si ya tenés cada clase cortada
Arrastrá los videos al archivo **`PROCESAR_CURSO.bat`**: les deja el volumen parejo y los guarda en `EXPORT\LARGOS`.

## Si te trabás
Abrí Claude y escribí `/video` solo. Te va a preguntar qué querés hacer.
