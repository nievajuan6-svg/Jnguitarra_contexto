---
estado: vigente
actualizado: 2026-11-22
---

# Reglas para armar los juegos (estilo triadfall)

**Para qué sirve:** que los niveles **MEDIO** y **DIFÍCIL** (y cualquier juego nuevo con este estilo) se armen **sin empezar de cero**. Es el resumen de todo lo que Juan decidió armando el nivel Fácil. **Claude: leé esto y el `CLAUDE.md` del juego antes de armar un modo nuevo.**

Cómo leerlo: ✅ = lo dijo o lo aprobó Juan (con fecha) · 🔶 = propuesta de Claude, **hay que confirmarla con Juan en una tabla antes de construir** · ⬜ = falta decidir.

---

## 1. Cómo está organizado

- **Menú:** niveles **Fácil · Medio · Avanzado (Difícil)** → panal de **modos** de ese nivel → (el modo Acordes pasa por el **círculo de quintas** con las 12 tonalidades) → el juego. Hoy solo existe Fácil; Medio y Avanzado dicen «pronto». ✅
- **Los modos del Fácil** (cada uno tiene su versión Medio/Difícil por hacer):

| Modo | Qué es | Dónde está el código |
|---|---|---|
| **Acordes** | 3 en línea con tríadas, sin tiempo, para estudiar (12 tonalidades, 7 niveles cada una) | `juego.js` (`crearPartida`), `tablero.js`, `celulas.js` |
| **Armar (T 3 5)** | notas sueltas: armar el acorde con sus grados en línea | `seleccion.js` |
| **SCALES** | las 12 notas sueltas: armar la escala mayor / menor natural | `seleccion.js` |
| **Progresiones** | cadencias (V–I, II–V–I…) con los acordes sueltos, en orden | `seleccion.js` |
| **Misiones** | arrastrar piezas al cifrado de un blues de 12 compases | `seleccion.js` |
| **Cascadas** | el diapasón: cae una nota y hay que decir cuál es | `seleccion.js` |
| **Desafío** (centro del círculo de quintas) | el 3 en línea por **tiempo**, rondas de un acorde, más picante | `juego.js` (`crearDesafio`) |

- **Archivos comunes:** `triadas.js` (adaptador a la teoría del motor) · `tablero.js` (lógica del 3 en línea, probada en Node) · `celulas.js` (dibujo y animaciones) · `audio.js` (**todo** el sonido) · `progreso.js` (qué se guarda) · `menu.js` · `estilos.css` · `pruebas/`.

## 2. Reglas de oro técnicas ✅

1. **PC primero, web liviana:** el juego no gasta CPU de Vercel. El guardado va **del navegador a Supabase directo** (con RLS), las métricas **del navegador a Google**; nunca acciones ni API de Vercel (21/11).
2. **El juego nunca ve el mail ni guarda datos personales.** Solo números (puntajes, niveles) y nombres de modo; la página que lo contiene sabe quién es la persona.
3. **La teoría sale del motor** (`MOTOR/data/` → copia en `datos/`), **nunca de memoria**. Lo que se calcula (notas del diapasón, escalas, campo armónico) se **calcula**, no se escribe a mano. Nunca dobles alteraciones. Lo dudoso se marca, no se inventa.
4. **Rendimiento:** animar solo `transform` y `opacity`; sin filtros ni sombras difusas; **medir los cuadros por segundo** y avisar si baja de 50 en un celular simulado. Animaciones de 150 a 350 ms.
5. **Estética sobria tipo Berklee:** colores apagados, movimientos lentos y profesionales, tipografía monoespaciada, hexágonos de esquinas apenas redondeadas. Textos en **español, voseo** (`tocá`, `arrastrá`, `armá`).
6. **Hacer solo lo pedido.** Si conviene sumar algo, avisar en una línea y preguntar antes. Los títulos, textos y decisiones de diseño se muestran **en una tabla para que Juan apruebe**.
7. **Cada modo nuevo se muestra antes de tocar el juego** cuando Juan lo pide (muestra en HTML).

## 3. La pantalla de un juego ✅

- **ATRÁS** siempre arriba a la izquierda. **Música ON/OFF y Sonido ON/OFF** arriba a la derecha (dentro del 3 en línea y del Desafío, en la barra) (22/11).
- **Encabezado:** `> modo · dónde estás` (p. ej. `scales · escala 3`), el título grande, debajo el **tiempo**, y abajo la instrucción en voseo. Sin textos de más (Juan sacó los de abajo de Cascadas).
- **El tiempo:** número **solo con los segundos** (sin «00:»), **grande**, de color **gris claro → naranja → rojo** a medida que se acaba. Va **debajo del título** (en Cascadas, en la columna libre de la derecha). **Nunca tapa piezas** (22/11).
- **Cuenta regresiva = un compás de la música** (4/4): el **3, 2, 1** son los tiempos 1, 2 y 3 (**tambor grande con reverb**) y el **VAMOS** es el tiempo 4 con **4 semicorcheas con swing** (la corchea del jazz, en semicorchea); el ritmo entra justo en el 1 siguiente. Se agenda en el reloj del audio (no con temporizadores de la página) (22/11).
- **Fin de ronda:** «+puntos» en verde un momento y sigue la ronda. **Fin del juego:** puntaje, «¡nuevo mejor puntaje!» o el mejor, y los hexágonos «otra vez» / «menú».
- **Responsive:** celular primero (320 a 412 px), ventanas bajas y PC. Sin scroll, nada fuera de la ventana, nada que se pise. En PC, los hexágonos de respuesta pueden crecer, pero **lo que ya está aprobado en tamaño no se toca** (el punto que cae en el diapasón estaba bien).

## 4. Sonido y música ✅

- **Todo el sonido pasa por `audio.js`:** así se puede reemplazar sin tocar el juego (por ejemplo, con sonidos grabados del Triton: ver `../ideas/estudio-ritmos-triton/`).
- **Dos interruptores independientes**, que se recuerdan en el navegador: **Música** (el ritmo y la cuenta) y **Sonido** (lo de los hexágonos). Con la música OFF la cuenta es solo visual.
- **La música:** la misma en **todos** los juegos (no en los menús). Chill / smooth jazz, **4/4 a 88 BPM**, con groove y swing, **solo ritmo** (sin armonías ni melodía); **más aguda pero NO estridente**; cada 6 a 10 compases, 1 o 2 compases de **respiro con solo shaker y hi-hat electrónico**. Arranca al entrar a un juego (o en el VAMOS, si el juego tiene cuenta) y se apaga al salir.
- **Los sonidos de los hexágonos:** suaves, con aire de agua (seno, ataque lento, reverb oscura). El **error** es un «blup» de gota con un golpecito de percusión, sutil y siempre un poco distinto.
- **Cascadas:** la nota **cae en silencio**; al **acertar** suena una **cuerda de guitarra eléctrica opaca y cálida** (Karplus-Strong, afinada exacta); al **fallar** suena el error.
- **Criterio:** Claude **mide** (volumen, picos, brillo por encima de 4,5 kHz, afinación) pero **no puede escuchar**: el carácter lo decide Juan de oído. Se proponen 2 o 3 variantes y él elige.

## 5. Puntaje, rondas y dificultad ✅

- **Puntaje:** 100 por acierto; en los modos por tiempo, **+10 por cada segundo que sobra** si se completa la ronda. La **ayuda resta 15** y corta la racha; **3 aciertos seguidos sin ayuda = bonus ×2** mientras no use la ayuda (Desafío, 22/11).
- **Rondas por tiempo:** una ronda = un objetivo (un acorde, una escala, una etapa) con su cuenta, su tiempo y su resultado.
- **La dificultad sube de a una cosa por vez** (nunca todo junto): p. ej. una alteración nueva por vez (Fa♯ y Si♭, después Do♯, después Mi♭; **máximo 2 sostenidos y 2 bemoles** en el Fácil). La primera ronda de una tonalidad nueva usa **un acorde que lleve la alteración nueva**.
- **Señuelos:** notas o piezas que **no** son de la tonalidad/solución, para confundir (de 1 a 4, más cuanto más avanzado).
- **Sin repetir:** el mismo **lugar** del diapasón no se repite en una ronda; la misma nota no sale dos veces seguidas; una cadena se puede empezar donde se quiera (**no bloquear** notas ajenas: trababa la jugada, 22/11).
- **Guardado:** `estado.modos.<id> = { mejor, partidas, … }` (solo el mejor puntaje y cuántas partidas). Un modo nuevo exige tocar **tres lugares de la web**: `progresoTriadfall.ts` (+ su test), `eventosTriadfall.ts` (métricas) y `vistasWidgets.tsx` (el panel), y anotarlo en `APPS/CAMBIOS_PARA_LA_WEB.md`.
- **Métricas:** `juego_modo { modo }` al entrar y `juego_tanda { modo, puntos }` al terminar.

## 6. Cómo se arman MEDIO y DIFÍCIL

**Principio:** mismas pantallas, mismo motor, mismas reglas de las secciones 2 a 5. **Cambia el contenido** (lo que se arma) y las **perillas** (tiempo, señuelos, ayuda). Cada modo del Fácil tiene su versión.

### Lo confirmado
- **Fácil = solo tríadas** (mayores, menores, disminuida) en las 12 tonalidades mayores. **Las cuatríadas con séptima son el nivel intermedio** (Juan, 21/11). ✅
- Medio y Difícil **no están definidos todavía**: se arman con una tabla que Juan aprueba. ⬜

### Perillas que se pueden subir (propuestas 🔶, a confirmar con Juan)

| Perilla | Fácil (hoy) | Medio 🔶 | Difícil 🔶 |
|---|---|---|---|
| Tipo de acorde | tríadas | + cuatríadas con 7.ª (confirmado como intermedio) | + extensiones e inversiones ⬜ |
| Tonalidades | 12 mayores | + menores (natural, armónica, melódica) | + modos ⬜ |
| Alteraciones a la vez | máximo 2 | hasta 4 | hasta 7 |
| Tiempo por ronda | 20 s | menos | menos todavía |
| Señuelos | 1 a 4 | más | más, y más parecidos |
| Ayuda | resta 15 | resta más | sin ayuda ⬜ |
| Piezas por acorde | 3 | 4 (con la 7.ª) | 4 o más |

### Ideas por modo (🔶)
- **Armar:** acordes de 4 notas (T 3 5 7). · **SCALES:** menor armónica y melódica, después modos. · **Progresiones:** con séptima (IIm7–V7–Imaj7), más largas. · **Misiones:** otras progresiones (I–VI–II–V) y otras tonalidades. · **Cascadas:** más cuerdas y trastes, más notas por ronda. · **Desafío:** más tonalidades y más rondas.

### Pasos para construir un modo nuevo
1. **Tabla de diseño para que Juan apruebe** (qué se arma, tiempos, puntajes, ayuda, qué suena).
2. Leer la teoría del motor (`MOTOR/data/`); si falta algo, **avisar, no inventar**.
3. Armarlo reutilizando `seleccion.js` / `crearDesafio` (encabezado, tiempo, cuenta, rondas, puntaje, ATRÁS, audio ON/OFF ya vienen resueltos).
4. Sumarlo al **menú** (`menu.js`) y a `abrirSeleccion` (`juego.js`).
5. **Guardado y métricas** (sección 5) y su fila en `CAMBIOS_PARA_LA_WEB.md`.
6. **Pruebas** (sección 7). 7. Ficha en el `CLAUDE.md` del juego y en `ESTADO.md`.

## 7. Pruebas obligatorias antes de entregar

1. **Lógica pura en Node:** `node Juegos/triadfall/pruebas/logica.test.mjs` (desde `APPS/`).
2. **Navegador real con clics** (servidor: `INICIAR_APPS.bat`, http://localhost:4200). Probar de punta a punta: cuenta, jugadas, acierto, error, fin, «otra vez».
3. **Audio medido:** volumen y picos (una nota del juego pica ≈ 0,07), brillo por encima de 4,5 kHz, afinación de las cuerdas, que **música OFF** y **sonido OFF** apaguen lo que corresponde, y que la música arranque donde corresponde.
4. **Revisión visual en muchos tamaños:** `pruebas/visual_matriz.mjs` recorre todas las pantallas en 320×568, 360×640, 375×667, 390×844, 412×915, 360×420 (ventana baja), 500×700, 768×1024, 640×360 (apaisado) y 1024×700, y marca desbordes, scroll y cosas que se pisan. **Después mirar las capturas.**
5. **Salir y entrar a otro juego** varias veces: no tiene que quedar nada corriendo del anterior (relojes, tambores, música).
6. **Cuadros por segundo** con la CPU frenada en las animaciones fuertes (cambio de todo el mapa, caídas).

### Trampas que ya nos pasaron (no repetir)
- **Relojes que siguen corriendo** al salir de un modo: dos modos comparten `#sel-ton`, y el reloj viejo escribía su número en el modo nuevo. **Al salir, detener todo** (`nube.parar()`, intervalos, tambores agendados).
- **Bloquear notas ajenas** al tocar trababa la jugada. El error suena solo al completar 3 que no forman el acorde.
- **Capturas durante la caída:** esperar a que las piezas aterricen antes de sacar la foto de prueba.
- **Música casi inaudible:** los graves de 46–118 Hz no se oyen en parlantes chicos; el cuerpo del bombo tiene que tener un «toc» más agudo, y se mide el nivel real.
- **Lo agudo no es estridente:** subir el registro del cuerpo, no el brillo (platillos en banda, compresor, pasa-bajos).
- **El navegador de pruebas ejecuta en un mundo aislado:** para ver el estado del juego hay que inyectar un `<script>` y leer el resultado del DOM.

## 8. Publicar

Los juegos se **editan solo en `APPS/`**. Cada cambio se anota en `APPS/CAMBIOS_PARA_LA_WEB.md`. Para llevarlo: `node publicar-en-web.mjs Juegos/triadfall` (vista previa) y después `--aplicar --verificar`. **Commit y push solo cuando Juan lo pide.** Antes de subir: migraciones corridas, probar con una cuenta real y en un celular real, **escuchar** los sonidos.

## 9. Preferencias de Juan, en una mirada

Explicar todo simple y paso a paso · hacer exactamente lo pedido · simple y fiel a sus referencias · sobrio, nada estridente ni histriónico · lo que él aprobó no se toca · nada se publica sin su OK · él decide de oído (audio) y de ojo (diseño) · los puntajes, los tiempos y los textos se ajustan jugando.
