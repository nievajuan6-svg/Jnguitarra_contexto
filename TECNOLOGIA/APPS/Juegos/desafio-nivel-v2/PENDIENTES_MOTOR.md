---
estado: vigente (lista de lo que el banco necesita del motor y todavía no está o no está confirmado)
actualizado: 2026-12-14
---
# PENDIENTES DEL MOTOR (Desafío de nivel v2)

Cada agente suma sus líneas debajo de su encabezado. Nada se borra de lo de otros.

## Banco D1, D2, D3, D7
- **`cadencias-borrador.json` todavía no existe.** `src/banco/d7.js` usa una tabla TEMPORAL (`CADENCIAS_TEMPORAL`, las 4 cadencias del prototipo: auténtica, plagal, rota, semicadencia, con sus grados). Apenas exista el archivo del motor, `cadenciasDe(datos)` lo lee solo, si trae `{cadencias:[{id, nombre, ejemplos (o ejs o grados): [[grados 0..6 o romanos]], porque}]}` con al menos 4 cadencias. Si la forma es otra, adaptar `cadenciasDe`. Después, borrar la tabla temporal.
- **Acentos de agrupación 6/8 y 3/4** (`ritmos-folcloricos-borrador.json` → `grilla.compases[...].acentos`: 3/4 = celdas 0, 4, 8; 6/8 = celdas 0, 6). Los deduje de `celdasPorPulso` de `bombo.js` (3/4: pulso cada 4 celdas; 6/8: dos grupos de 3 corcheas). Juan tiene que confirmarlo; lo usa D2 nivel 4.
- **Chaya:** en `bombo.js` el tempo por defecto (105) está por debajo del mínimo (110). Se copió tal cual y quedó un `aviso` en el JSON. Juan decide cuál vale.
- **Cueca = zamba** (misma célula, más rápida): así está en `bombo.js`. El banco no usa la cueca para distinguir géneros por eso.
- **Rasgueo de guitarra:** no hay patrones escritos (DECISIONES #1); D2 usa solo el bombo. Si Juan escribe el rasgueo de chacarera y zamba, se suma a `ritmos-folcloricos-borrador.json` y D2 nivel 3 puede tocar el rasgueo en vez del parche.
- **Campo armónico y acordes:** no hay tabla nueva. Se derivan de la escala jónica de `scale-catalog.json` y de `Teoria` (`transponerNota`, `notasDeAcorde`, `gradoDe`).
- **Figuras rítmicas:** `figuras-ritmicas-borrador.json` es el `FIG` / `FIG_NIVEL` del prototipo, con las duraciones en doceavos de negra. Los textos de los niveles del ejercicio (bpm, enunciados) viven en el banco: son del ejercicio, no de la teoría.
- **Criterios de aprobación del pulso** (45 / 45 + 4 % / 50 / 55 ms) están en `CFG_NIVEL` de `d1.js`: son decisión pedagógica pendiente de calibrar con datos de alumnos que lo hicieron (DISENO §9 punto 3).

## Banco D4, D5, D6 (mástil, acordes y cifrado, armonía funcional)
- **`cadencias-borrador.json` y `herrera-borrador.json` ya existen** (`MOTOR/datos/importados/`, `estado: borrador`, para revisión de Juan). `cadencias`: los ejemplos van en **romanos** (`[["ii","V","I"],…]`) para que `d7.js` y `d6.js` lean lo mismo; el resto son recetas por grados (1 a 7): funciones, préstamos modales (qué grados del modo paralelo), dominante secundaria, sustituto tritonal, ii V i menor, disminuido de paso. Los acordes concretos se derivan de `teoria.js` y de `scale-catalog.json`; no se guardan.
- **Herrera i:18 corregido:** el extractor trae «Caj7(9)» (falta la «M»; el libro dice «CMaj7(b9)» en la misma página). En `herrera-borrador.json` quedó «Cmaj7(9)» con la nota en `correcciones_a_la_fuente`. **Verificar contra el PDF original** y corregir el `.afirmaciones.json` del extractor.
- **Herrera: afirmaciones que no se pasaron a ítems** (mandan las reglas de Juan del motor): la 5 (`C4`: Herrera = suspensión, el motor = Cadd4), la 25 (`D-(11)` con séptima implícita: el motor dice que C11 no lleva séptima) y la 4 (`omit`, mide vocabulario del libro). Las demás, en `preguntas`.
- **Dim7 en fórmulas:** no se muestra la fórmula «1 b3 b5 bb7» en ningún texto (para no mostrar «bb»): las preguntas por fórmula de cuatríadas dejan afuera el dim7. Si Juan quiere ese ítem, decidir cómo se escribe la séptima disminuida (¿«bb7» o «6»?).
- **`Teoria` no escribe las notas por letra:** `notasDeAcorde(Cdim)` da C Eb F# (no Gb) y el dim7 da A en vez de Bbb. `d4.js`/`d5.js` tienen su `deletrear` (letra por paso + sin Cb/Fb/E#/B# ni dobles). Conviene que `Teoria.notasDeAcorde` lo haga y borrar la copia (paso de letra de cada intervalo: `PASO_DE_SEMI`).
- **Mapa de notación del armador** (`CALIDADES` en `d5.js`: código del armador → calidad del motor, 16 entradas) y `qDeSimbolo` (símbolo de `chord-formulas.json` → calidad interna, vía `normalizarCifrado`; «aum» se pasa a «aug»). Si el motor suma un catálogo código → calidad, leer de ahí.
- **Nombres de escalas sin tilde** en `scale-catalog.json` («Dorico», «Eolio»): `d6.js` los acentúa al mostrar (`acentos`). Pasar los nombres con tilde al motor.
- **`Mastil.AFINACION` no trae octava:** `d4.js` deriva las alturas absolutas anclando la cuerda 6 en Mi2 = 40 (MIDI) para validar drop 2 (orden de las alturas). Si se agrega la octava al motor, leerla de ahí.
- **Tonalidades:** `triadas-juego.json` trae Cb y Gb en lugar de Si y Fa♯ mayor; D6 usa 10 de las 12 (excluye Cb y Gb por notas como Fb). Faltan Do♯/Si/Fa♯ si se quiere vocabulario con sostenidos.
- **Dim7 simétrico en el armador:** nunca es objetivo de un ítem de armar (4 raíces dan las mismas notas y adivinar pasaría de 1/40). Aparece como opción ofrecida y como ítem de ELEGIR. Lo mismo el aumentado, que solo se ofrece.
- **Pendiente de Juan:** el nombre de los acordes disminuidos a la vista es «dim» (Bdim, Bdim7) y el aumentado «+» (C+); `teoria.js` los da como «°» y «+». Confirmar.
