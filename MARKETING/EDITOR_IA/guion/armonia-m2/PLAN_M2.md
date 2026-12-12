---
tipo: plan
area: marketing
proyecto: Armonía Aplicada 100 % · Módulo 2
estado: v2 (rehecha el 2026-11-08 con las correcciones de Juan; espera su revisión)
actualizado: 2026-11-08
---
# Módulo 2 · El mapa de la guitarra — plan v2

**La primera versión se descartó** (Juan, 2026-11-08): repetía el atajo MI–SI y el tono/semitono (ya dichos en el M1), «pasar el acorde por toda la cuadrícula» no es como funciona la guitarra, y no se había leído el libro de Juan ni se había mirado la teoría de Herrera ni el programa de la LEMPA. Esta versión se armó **después de leer** las fuentes de abajo.

Archivos de esta carpeta: [GUION_M2](GUION_M2.md) (los 6 guiones para leer) · `GUIONES_M2_importar.json` (en GUION: *Guiones ▾ → Importar copia*) · `generar_m2.py` (la fuente de los textos) · `verificar_mastil.py` (**38 de 38 comprobaciones OK** de los datos del mástil).

## 0. Lo que se leyó antes de escribir (regla nueva del sistema)
| Fuente | Qué se tomó |
|---|---|
| **M1 grabado** (`CRUDOS/ARMONIA 01/RESUMEN_clase-1…4.md` y `TRANSCRIPCION_*`, los 14 reels en `reels/trabajo/armonia-aplicada-100-2/descripciones-m1.md`, los 7 guiones `GUIONES_M1_importar.json`) | Qué **ya se dijo** (§1) para no repetirlo |
| **Libro de Juan** *Entender la Guitarra* (`MOTOR/datos/importados/libros-md/entender-la-guitarra-…-v2.md`) | Pág. 6 (la nota como patrón diagonal), 8 (CAGED como **mapa**: «te dice dónde está la Tónica, la 3ra y la 5ta dentro de esa zona»; octavas y unísonos), 9 («Dibujamos la nota en todo el diapasón»), 14–15 (equísonos), «Otra forma de practicar – Estática» (tónicas en sectores, grupos de 3 cuerdas), pág. 27–28 (tónica → tríada completa → quitar una nota), pág. 29 (4 grupos de cuerdas; las inversiones quedan para después) |
| **Programa LEMPA, Guitarra 1.º año 2025** (`lib-programa-de-guitarra-1-lempa-2025.md`) | Unidad 1: «Traslados, mano izquierda. **Dominio del diapasón**». Unidad 3: armonía diatónica y funciones tonales; «**posiciones de tríadas diatónicas**»; improvisar sobre **I–IV–V**; **transporte** a tonalidades vecinas y lejanas. Vocabulario: traslado, tesitura, tríadas diatónicas, cifrado |
| **Herrera, Teoría musical y armonía moderna, Vol. 1** (`lib-enric-herrera-…-vol-1-text.md`) | **Orden del libro:** intervalos (cap. IX) → modo mayor (XIII: notas diatónicas, tríada = dos terceras superpuestas, «fundamental / tercera del acorde / quinta del acorde», especies por grado) → funciones tonales (XVII: tónica, subdominante, dominante). Páginas citadas = las del PDF convertido |
| **Armonía en Capas 2** (§1.3–1.5) | Dividir dos veces; práctica mecánica y creativa |
| **Las 4 clases privadas** (resúmenes) | El método real de Juan: «tónicas → tríadas», la práctica «andá y vení» en 3 cuerdas, «las valientes» (cuerdas 2-3-4 y 1-2-3), relativas, grados |

## 1. Qué ya se dijo en el M1 (no se repite; en el M2 solo se «retoma»)
Atajo MI–SI (reel 3) · tono y semitono (clase 1) · tríada = tónica, 3ª y 5ª, contar con los dedos (1.3) · los 4 dibujitos con la tónica en la 6ª, 5ª, 4ª y 3ª cuerda (1.2) · mayor/menor: la 3ª un casillero atrás (1.4) · **barrera del Si** (1.5) · octava = mismo dibujito dos casilleros arriba (reel 10) · cambiar el tono moviendo el dibujito (reel 13) · pensar en grados I–vi–IV (reel 14) · cuerdas al aire (1.6) · CAGED como idea («la guitarra es una cuadrícula», clase 1) y las 3 M.

## 2. Las 6 clases (resumen; el detalle está en [GUION_M2](GUION_M2.md))
Canción conductora de todo el módulo: **Oración del remanso** — la propuso Juan; **tonalidad y acordes los define él** (no están en el repositorio). Los casilleros de los guiones son el **ejemplo en Do** y se trasladan.

| Clase | Idea única | Lenguaje formal (de dónde) |
|---|---|---|
| **2.1 CAGED: las formas de usarlo** | CAGED es un **mapa de zonas**: cada forma muestra dónde están T-3-5 en esa zona; y **los dibujitos del M1 son un pedazo de cada forma** (6ª↔Sol, 5ª↔Do, 4ª↔Mi, 3ª↔La: verificado) | Libro, pág. 8 · LEMPA U.1 «traslados» |
| **2.2 Las cuerdas valientes** | Tríadas en posición fundamental en las cuerdas **1-2-3 y 2-3-4** (solo dos dibujitos, los dos corridos por la barrera del Si) | Herrera 13.4 · LEMPA U.3 «posiciones de tríadas diatónicas» |
| **2.3 Los grados en el mástil** | Atajos de distancia: **+2, +4, +5, +7** en una cuerda; IV = mismo casillero y V = +2 en la cuerda siguiente (+1 y +3 pasando de la 3ª a la 2ª); **relativa menor = 3 casilleros atrás**; el semitono «del medio» entre el III–IV y el VII–I | Herrera IX (2M = 1 tono, 3M = 2, 4J = 2½, 5J = 3½, 6M = 4½; «un intervalo y su inversión suman nueve») |
| **2.4 Unísonos, equísonos y triángulo de octavas** | Todos los **DO** (6 en los primeros 12 casilleros), octava saltando cuerdas (+2 / +3), equísonos (el MI agudo suena en **5 lugares** hasta el casillero 19) | Libro, pág. 8, 9, 14 · Herrera (octava justa) |
| **2.5 Oración del remanso en varios lugares** | Descomponer la canción: tónicas → tónica + una nota → tríada completa, en 2 o 3 zonas (CAGED + dibujito), **sin inversiones** | Libro (Estática, pág. 28) · LEMPA U.3 |
| **2.6 HITO** | La canción en 3 zonas pensando en grados; puente al M3 (Herrera p. 42: una nota de la melodía puede ser raíz, 3ª o 5ª de tres acordes) | Herrera 16 |

**Plantilla de clase (Juan: «está bien pensada para retención»): se mantiene** — 11 etapas: Retomá · Gancho · Victoria rápida · Mirá y escuchá · Concepto mínimo · Tocá con vos · Jugá · Momento wow · Chequeo · Tu tarea · Próxima clase.

## 3. Vocabulario unificado (para que los guiones hablen igual que las fuentes)
Se dice en la voz de Juan y se **nombra el término formal una vez**: tónica = fundamental · «dibujito» = tríada en posición fundamental · casillero = traste · grado · diatónico · tonalidad · relativa menor · unísono / equísono / octava · traslado · funciones tonales: Tónica, Subdominante, Dominante (solo se nombran; se desarrollan en el M3).

## 4. Datos del mástil verificados (`verificar_mastil.py`, 38/38)
- **Una cuerda:** II +2, III +4, IV +5, V +7; VI = 3 atrás; VII = 1 atrás (DO en la 6ª-8: RE 10, MI 12, FA 13, SOL 15; LA 5).
- **Cuerda vecina:** 6→5, 5→4, 4→3: IV mismo casillero, V +2. **3→2:** IV +1, V +3.
- **Tríada en posición fundamental, casilleros respecto de la tónica:** tónica en la 3ª: mayor 0,0,−2 · menor 0,−1,−2 · tónica en la 4ª: mayor 0,−1,−2 · menor 0,−2,−2 (en Do: 5-5-3, 5-4-3, 10-9-8, 10-8-8). Conviene **compararlas con tus hojas** del cuadernito.
- **DO hasta el casillero 12:** 6ª-8, 5ª-3, 4ª-10, 3ª-5, 2ª-1, 1ª-8. **Octava saltando una cuerda:** +2 (6→4, 5→3), +3 (4→2, 3→1).
- **Equísonos:** hasta el casillero 12, 3 lugares como máximo; hasta el 19, 5 (MI agudo: 1ª-0, 2ª-5, 3ª-9, 4ª-14, 5ª-19). *(Lo corrigió Juan: mi primera cuenta solo miraba 12 casilleros.)*
- **Los dibujitos del M1 dentro de las formas CAGED de Do:** 6ª en la forma de Sol, 5ª en la de Do, 4ª en la de Mi (casillero 8), 3ª en la de La (casillero 3).

## 5. Cómo producir con menos tiempo
Gráficos del Mástil listos antes de grabar (la lista por clase está en GUION_M2) · hojas imprimibles (diapasón vacío, cuerdas 1-2-3 y 2-3-4, una cuerda para los grados) · vocabulario del módulo para la transcripción · decir la toma en voz alta («2.3, toma 2… toma buena») · máximo dos tomas por etapa · anotar cuánto tarda grabar y editar cada clase (no hay medición del M1) · **a construir con OK de Juan:** generador de curso (guion → proyecto del Editor IA).

## 6. A confirmar con Juan
1. **Canción:** Oración del remanso, ¿tonalidad y acordes? (con eso completo los grados de la 2.5 y del hito).
2. **Clase 2.2:** en el M1 ya hiciste los 4 dibujitos (tónica en 6ª, 5ª, 4ª y 3ª). Entendí «tríadas en las primeras cuerdas» como **usar las cuerdas 1-2-3 y 2-3-4 como zona de trabajo** (las «valientes» de tu clase 4). ¿Es eso o querías otra cosa?
3. **Definiciones propias:** unísono, equísono y «triángulo de las octavas»: los guiones piden «definilas con tus palabras» (en el libro el triángulo es un gráfico y no lo describí).
4. **Plan del curso:** `PLAN_CURSO_ARMONIA.md` §4 todavía lista el M2 viejo (MI–SI, tono y semitono); está en `CRUDOS/` (solo lectura), no lo toqué. ¿Lo actualizamos después?
5. ¿Tope de 6 min por clase (8 el hito)? ¿Armamos el generador de curso?

## 7. Lo que no está resuelto
- Cuánto tiempo se ahorra es una hipótesis (no hay medición del M1).
- Las páginas citadas son las de los archivos convertidos; verificar antes de citar en público.
- Retención por «Retomá/Chequeo»: principio general de aprendizaje, sin probar aún con tus alumnos.
