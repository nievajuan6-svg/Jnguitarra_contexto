# triadfall

- **Etapa:** Beta, **publicada en la web** (22/11/2026): 8 modos jugables, música, «Mis puntajes» y uso por usuario; Juan corrió la migración 0120 y confirmó que anda
- **Perfil:** pública (con sesión en la web)
- **Última actualización:** 2026-11-22
- **Decisión de triage:** Avanzar

## Qué es
Juego de 3 en línea cuyo enlace es musical: 3 células que se tocan y forman una tríada desaparecen, el resto se desploma y caen nuevas. Cada célula suena al tocarla. Estética minimalista y suave heredada de bubbletronome, con sonido submarino microbiótico. Abre en un **menú de hexágonos** con tres niveles (fácil, medio, difícil); hoy existe el **fácil**: el **círculo de quintas** con las 12 tonalidades mayores, cada una un juego individual de 7 tríadas (rondas de 5, anillos de progreso). Medio y difícil: pendientes de definir por Juan.

## Para quién es
Alumnos de la escuela de guitarra de Juan Nieva (aprender a ver tríadas dentro de una tonalidad). Por ahora, prototipo de uso propio de Juan.

## Datos que maneja
- ¿Guarda datos personales? No. Guarda **solo números** del progreso (nivel, veces que armó cada tríada, presentaciones vistas) en `localStorage`; cuando vaya en la web, la página anfitriona lo guarda atado al mail del usuario y el juego nunca lo ve (ver `CLAUDE.md` §Guardado)
- ¿Hay pagos? No
- ¿Hay trabajo que no se puede regenerar (y dónde se respalda)? No; todo es código y está en el repo git de APPS.

## Stack
HTML, CSS y JS plano (scripts clásicos, sin módulos ni build), WebAudio por síntesis. La teoría sale de `MOTOR_TEORIA/` (datos JSON leídos con `fetch`).

## Dónde vive y qué se publica
`APPS/Juegos/triadfall/`. **Copiado a la web** (`public/juegos/triadfall/`, con `publicar-en-web.mjs --aplicar`, **sin commit ni push en el repo de la web**); irá a `/juegos/triadfall` (con sesión, iframe). Commit del juego: `1a8338a` (repo principal). Después de ese commit cambió solo `menu.js` (Misiones al centro y Cascadas a un nodo) y su ficha, y se volvió a copiar a la web. Se sirve en `http://localhost:4200/Juegos/triadfall/index.html`.

## Próximo paso concreto
Ya está en la web (commit `d6eef2a` de la web) y Juan corrió la migración `0120`. **Falta:** (1) probarlo en un **celular real** (arrastre en Misiones, hexágonos de Cascadas, rendimiento) y **escuchar** la música, el tambor, el fill y la cuerda de guitarra (Claude solo midió, no escuchó); (2) **afinar tiempos y puntajes jugando** (rondas de 20 s del Desafío, etapas de Misiones, etc.); (3) la **revisión visual** en los tamaños que quedaron sin correr completos (412×915, 500×700, 768×1024, 640×360 y 1024×700); (4) medir el botón «mis puntajes» en Analytics; (5) idea de **reto para la comunidad** → `RETO_COMUNIDAD.md` (prioridad baja). Para ver quién juega más: `select * from public.uso_triadfall order by partidas_total desc` en el panel de Supabase. **Reglas para Medio y Difícil:** `../REGLAS_DE_LOS_JUEGOS.md`.

## Novedades (2026-11-22)
Ver más abajo la fila del 2026-11-22.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
| 2026-11-22 | Cascadas aprobada, tiempo unificado, DESAFÍO y música | **Cascadas** quedó con 5 rondas (5, 5, 5, 5 y 10 notas), círculo de quintas de notas y lista de rondas. **Tiempo unificado** en todos los modos (solo segundos, grande, gris → naranja → rojo). **Desafío** (centro del círculo de quintas): 3 en línea por rondas de 20 s con un acorde por ronda, cuenta 3·2·1·VAMOS, error al instante con notas ajenas, una alteración nueva por vez (Fa♯, Si♭, Do♯, Mi♭), señuelos, ayuda que resta y bonus ×2. **Música** rítmica sutil (chill / smooth jazz) igual en todos los juegos, con respiros de shaker y hi-hat. 48 pruebas de lógica; copiado a la web solo hasta Cascadas; el desafío y la música **no se copiaron todavía** | `CLAUDE.md` |
| 2026-11-22 | Desafío, música, «Mis puntajes», web | Desafío (rondas de 20 s, alteraciones una por vez, ayuda y ×2); música rítmica 4/4 con respiros, cuenta de un compás (tambor y fill con swing) y ON/OFF de música y sonido; Cascadas con 5 rondas, cuerda de guitarra opaca, círculo de notas, cuerdas hacia el clavijero; tiempo unificado; «Mis puntajes» (muestra aprobada por Juan); arreglos (reloj que seguía al salir, barra en pantallas angostas, **un borrado accidental de `seleccion.js` reconstruido desde git**). **Publicado en la web** (commits `4d19091` y `af82b41` de APPS, `d6eef2a` de la web), migración `0120` corrida por Juan, vista `uso_triadfall`. 48 pruebas de lógica | `CLAUDE.md`; web: `JNGUITARRA_V2/docs/bitacora.md` 22/11 |
| 2026-11-22 | 5 modos nuevos, tiempo, puntaje, guardado | Fácil queda con Acordes (3 en línea, +100 por tríada) y suma **Armar, SCALES, Progresiones, Misiones (blues en Sol, 4 etapas, se arrastra) y Cascadas (diapasón cónico, 3 rondas de 15 notas)**, todos por tiempo y con puntaje. Guardado en `estado.modos`; métricas por la página a Google; **nada pasa por Vercel** (navegador → Supabase directo, migración `0119`). ATRÁS igual en todas las pantallas, textos unificados, sonido de error nuevo y acordes en el menú. 45 pruebas de lógica. Misiones pasó al centro y Cascadas a un nodo. Pausado | `CLAUDE.md`; web: `JNGUITARRA_V2/docs/bitacora.md` 21/11 |
| 2026-10-14 | Plan | `CLAUDE.md` y `PLAN.md` escritos; sin código todavía | `PLAN.md` |
| 2026-10-14 | Menú, pausa y reiniciar, nivel fácil con las 12 tonalidades | Menú de hexágonos orgánicos (fácil / medio / difícil, los dos últimos «pronto»). El fácil es el círculo de quintas (geometría de Quint: Do a las 12, sentido horario) con las 12 tonalidades mayores, cada una un juego individual con sus 7 tríadas; Do♭, Sol♭ y Re♭ con bemoles por ahora. Barra con pausa / reiniciar (con confirmación) / sonido y menú de pausa de tres hexágonos. Progreso guardado por tonalidad (v2, migra el v1). Teoría de las 12 tonalidades generada con las reglas del motor y verificada contra una lista de libro escrita a mano. 27 pruebas de lógica. CPU 4×: 51–56 fps jugando | `CLAUDE.md` §Menú y niveles |
| 2026-10-14 | Rondas de 5, anillos de progreso, guardado, presentación corta | Rondas de 5 (antes 7). Cada tríada del pie tiene un anillo que se llena al armarla; el nivel sube al llenarse la tríada nueva. Presentación de ~2,5 s (antes ~4), saltable con un toque y con versión compacta de ~1,5 s. Progreso guardado (local hoy) con enlace previsto para la web por `postMessage` (probado con una anfitriona simulada, estado saneado). 21 pruebas de lógica. CPU 4×: 52–55 fps | `CLAUDE.md` §Guardado |
| 2026-10-14 | 7 niveles, ayuda con costo, colores | Se suman las 3 menores y la disminuida (C → G → F → Am → Dm → Em → B°), cada 7 aciertos. La ayuda tiene costo progresivo: al completar una tríada explotan extra 1 a 6 células de las zonas más iguales y de abajo, y todo se reordena (nivel 1 a 7). Variación sutil de color por célula. Pie en 2 filas. 18 pruebas de lógica. Peor caso (nivel 7, CPU 4×): ~47 fps | `CLAUDE.md` §Progresión y §La ayuda tiene un costo |
| 2026-10-14 | Progresión de niveles y presentaciones | Arranca solo con C (Do, Mi, Sol); a los 10 aciertos se suma G (Si, Re) y a los 10 siguientes F (Fa, La), destruyendo 12 bloques que se reponen con las notas nuevas. Cada tríada se presenta con el juego difuminado, la célula al frente, una línea de código que se escribe sola y un vuelo suave al pie. 15 pruebas de lógica; con CPU 4×: 58–59 fps también durante las presentaciones | `CLAUDE.md` §Progresión y §Presentación |
| 2026-10-14 | Ajustes tras la devolución de Juan | Pista a los 10 s (antes 8). Sonido más suave y más submarino (casi solo seno, ataque 60 ms, pasa-bajos 1 kHz, reverb más larga y oscura, una octava más grave). Fondo sutil del mapa de cursos. Juan: «la deformación líquida está espectacular». CPU 4×: 55–57 fps | `CLAUDE.md` §Sonido y §Fondo |
| 2026-10-14 | Fases D (hexágonos), E y F | Células hexagonales redondeadas (pedido de Juan); sonido submarino (blup, reverb de agua, burbujas, gota al aterrizar, tope 8 voces, mudo) con el audio armado al cargar; pista a los 8 s; 6 tamaños de pantalla sin scroll ni desbordes. CPU 4×: 56–59 fps. Sonido sin escuchar (lo evalúa Juan) | `CLAUDE.md` |
| 2026-10-14 | Fase D (estética) | Célula translúcida, resorte líquido con ola a las vecinas, selección, temblor, fusión con gotitas, desplome elástico, marca `triadfall_` que se escribe sola, calidad adaptativa 0/1/2 con aviso. 57 fps con CPU 4× más lenta en las 3 calidades (se quitó la respiración CSS continua, que costaba ~20 fps). Falta que Juan la juegue en vivo | `CLAUDE.md` §Rendimiento |
| 2026-10-14 | Fases A, B y C | 12 pruebas de lógica pasan; esqueleto jugable probado con clics reales a 390×844 (56 células, tríada válida e inválida, 0 errores de consola). Sin animaciones, sonido mínimo | `pruebas/logica.test.mjs` |
