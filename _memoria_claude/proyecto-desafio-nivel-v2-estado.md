---
name: proyecto-desafio-nivel-v2-estado
description: "Estado del Desafío de nivel v2 al 15/12/2026: dónde está el código, qué se hizo, qué falta revisar con Juan"
metadata:
  node_type: memory
  type: project
  originSessionId: 34b81049-72d5-4c63-aa8b-271cc1b270a1
  modified: 2026-12-15T14:35:32.915Z
---

Desafío de nivel v2 (evaluación + descubrimiento de necesidades de JNGUITARRA). Código en el worktree `C:\Users\dell\worktrees\desafio-v2`, rama `desafio-v2`, app en `TECNOLOGIA/APPS/Juegos/desafio-nivel-v2/`; último commit ba7c2f9 (15/12/2026). **Nada publicado ni pusheado**; el SQL `datos/0140_desafio_anonimo.sql` no está ejecutado. Historial de decisiones: `DECISIONES.md` de esa carpeta.

**Estado:** 196 pruebas pasan; `index.html` 419,7 KB (tope 420); 4 personas de prueba (`node pruebas/recorrido.mjs lucia martin diego sofia`) terminan sin errores. Camino por respuestas (4 dimensiones según objetivos, estilos y trabas), 6 escalones finos por dimensión, informe con sección 9 de temas puntuales sin cobertura. Juan dijo «ahí me gusta más».

**Falta (con Juan):** revisar la tabla de caminos (`CAMINO_OBJ`/`CAMINO_EST` en `necesidades.js`) y la cobertura de cada tema (`TEMAS` en `informe/informe.mjs`); decidir qué hacer con el VI (conclusivo en clases); más escalones en las dimensiones que aún no los usan (ritmo, lectura, acordes, oído); preguntas de notas guía, shell voicing e intercambio modal; leer las transcripciones crudas; sonido y celular sin probar; columna del escalón en Supabase.

**Why:** Juan va a usar el informe para decidir qué cursos y contenidos grabar. **How to apply:** al retomar, ver [[feedback-leer-apuntes-de-alumnos-antes-de-disenar]] y [[feedback-desafio-listas-pocas-palabras]]; trabajar en el worktree, no en el árbol principal.

**Conexión con la web (revisada 15/12/2026):** la web (repo aparte, `TECNOLOGIA/JNGUITARRA_V2`) tiene `/desafio` apagada (`DESAFIO_PUBLICADO = false` → 404, ningún menú la enlaza) y su `PuenteDesafioNivel` + panel Métricas → EdTech hablan con el test VIEJO (tabla `0130`). El v2 guarda aparte (`0140`, sin ejecutar) y no habla con ese puente: faltan (1) ejecutar `0140`, (2) pasarle a la página `DN_CONFIG` y, para quien tiene cuenta, el `accessToken`, (3) un puente nuevo y una vista de métricas en la web. Ya resuelto del lado del test: el `?origen=`/`utm_*` de `/desafio?...` llega al iframe (commit 3334dd0). El Redactar de mails pone solo `utm_source=mail` a los links de jnguitarra.com. Juan decide cuándo publicar y ejecutar SQL.

**Decisiones de Juan (15/12/2026, noche):** el nombre público es **TEST DE NIVEL** / **«HACÉ EL TEST DE NIVEL»** (no «Descubrí tu nivel»; «Desafíos» ya se usa en la comunidad para videos). Todo texto de mail tiene que poder editarlo él en su panel (Marketing). Lugares: menú de arriba dentro de **Herramientas ▾** (no suelto en la barra), tarjeta en `/apps`, cierre de `/regalo`, home, mails, y sugerido desde el panel de la persona. Pidió explicación antes de tocar código; nada de la web se cambió todavía.

**Armado en la web (15/12/2026, noche, sin publicar):** worktree web `C:\Users\dell\worktrees\web-test-nivel`, rama `test-de-nivel` (commit 4ab7bb1, junction de node_modules al repo principal). Ruta `/test-de-nivel` (`/desafio` redirige con la query), puente que le da al test la config pública + sesión, menú Herramientas ▾ (primero) y tarjeta en `/apps` (portada hecha con la foto), aviso en `/regalo`, recuadro del panel renombrado, botón «El test de nivel» en Marketing, 6 links medidos, Métricas → EdTech con tabla «¿Lo usan?» (sesiones por puerta de entrada, terminaron, con/sin cuenta), migración `0139_desafio_anonimo.sql` (única copia, en las migraciones de la web) a la web (NO ejecutada). Se publica con `node publicar-en-web.mjs Juegos/desafio-nivel-v2 --aplicar` (id del app.json: `test-de-nivel`) + `DESAFIO_PUBLICADO = true` + correr 0139; los tres pasos son de Juan. Probado en navegador real con una web local y un Supabase de mentira: la config llega, se guardan sesión/eventos/resultado sin cuenta, el resultado queda pendiente para el panel. Sin probar: con sesión real, mail real, celular. Aprendido: el iframe puede avisar «listo» antes de que la web cargue (se repite cada 0,3 s).
