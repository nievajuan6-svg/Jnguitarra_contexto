---
tipo: propuesta
area: marketing
estado: borrador (propuesta para que Juan ajuste y apruebe)
actualizado: 2026-11-24
---
# Propuesta completa: tríadas, inversiones y arpegios (de Marco 03 y Luis 01)

**Qué es:** todo lo que sale de las dos clases ya transcriptas, en un solo lugar: 12 ideas de reels, 2 videos de YouTube para intermedios, el curso, y lo que alimenta al motor. Las frases son de Juan (ortografía limpiada). Las clases de alumnos **no se publican**: solo se toman ideas para que Juan grabe desde cero.
**Cargar los guiones en el Editor IA:** GUION → Guiones ▾ → Importar copia → `GUIONES_TRIADAS_importar.json` (11 guiones: curso de 8 clases, 2 de YouTube y 1 de reels). El texto se edita en `generar_triadas.py` y se vuelve a correr.
**Supuestos:** el nombre del curso («TRÍADAS POR TODO EL MÁSTIL») es de trabajo; los CTA y títulos son sugerencias a aprobar; los ejemplos y canciones los pone Juan.

## 1. Las 12 ideas de reels (tabla)

Puntaje = cuántos de 6 rasgos de los 5 reels medidos cumple la idea (A abre con problema o pregunta · B una sola idea · C frase o analogía propia · D se practica mirando · E tema = problema recurrente del alumno · F ≤ 90 s). **Es un orden de prueba, no una predicción** (ver §2).

| # | Reel | Fuente | Ficha del motor | Problema del alumno | Punt. |
|---|---|---|---|---|---|
| 1 | Qué es una inversión, en 30 s | Marco 03 · 01:36 | Tríadas | #3 teoría práctica | 6 |
| 3 | Encontrá la tercera y la quinta con el machete | Marco 03 · 08:25 | Intervalos y grados | #1 mástil | 6 |
| 2 | Las 3 posiciones en las últimas 3 cuerdas | Marco 03 · 10:42 | Tríadas / Mástil y CAGED | #1 mástil | 5 |
| 10 | Siempre a la nota más cercana | Luis 01 · 21:34 | Notas guía y arpegios sobre acordes | #5 fluidez | 5 |
| 6 | Un blues con tríadas en Sol | Marco 03 · 22:02 | Cadencias / Tríadas | #5 cambios y fluidez | 4 |
| 7 | El Sol que ya conocés tiene tríadas adentro | Marco 03 · 33:26 | Tríadas | #3 teoría práctica | 4 |
| 9 | Enlazá dos arpegios: ejercicios 1 y 2 | Luis 01 · 04:26 | Digitación de escalas y arpegios | #5 fluidez | 4 |
| 12 | Armá tu propio machete (hoja de diagrama) | Marco 03 · 26:11 | Mástil y CAGED | #6 memorizar posiciones | 4 |
| 4 | La ensaladita | Marco 03 · 06:25 | Método | obstáculo: abarcar todo | 3 |
| 8 | Dos tríadas hacen un acorde de cuatro notas | Marco 03 · 34:09 | Cuatríadas y tensiones | #3 teoría práctica | 3 |
| 11 | Con poco hacés mucho | Luis 01 · 28:45 | Método / Satisfacción inmediata | #5 fluidez | 3 |
| 5 | La dominada | Marco 03 · 07:10 | Método | obstáculo: abarcar todo | 2 |

### Títulos y CTA para aprobar (Juan elige; nada se usa sin tu OK)
| Para | Título sugerido | CTA sugerido |
|---|---|---|
| #1 | «Inversión en 30 segundos» | «Escribí REGALO y te mando el curso gratis de tríadas» (el que ya usás en el reel 02) |
| #3 | «Encontrá la tercera sin memorizar» | Seguinos / guardá el reel |
| #12 | «Armá tu propio machete» | Plantilla en blanco de regalo (a definir con vos) |
| Resto | A definir cuando elijas cuáles grabar | — |

## 2. ¿Se puede medir de antemano cuáles tienen más probabilidad de ser virales?

**Saber con certeza, no.** Nadie puede: el algoritmo y el momento pesan más que el guion. **Ordenarlos por probabilidad, sí, con un límite:**
- Lo que sí se puede hacer es compararlos con los rasgos de los 5 reels que ya mediste (A-F de arriba). Es lo que hace el puntaje de la tabla.
- Es **una pista, no una medición**: salió de 5 piezas, no tengo sus cifras en mi carpeta y los 5 están elegidos por haber funcionado (no veo los que fallaron con esos mismos rasgos).
- «Viral» no es «vende». Según tu tarjeta confirmada, las palabras clave traen usuarios y mails, no ventas.
- **Cómo confirmarlo:** grabar 3 reels del mismo patrón en semanas distintas y medirlos con Instagram y Facebook juntos. Con 3 o más pasa a «probando» en `APRENDIZAJES.md`; recién ahí lo confirmás vos.
- **Para afinar el puntaje:** pasame las cifras de los 5 (alcance, guardados, comentarios, cuentas nuevas) y ajusto qué rasgo pesa más.

## 2b. Lo que hay que decir distinto o revisar (verificado contra el motor)
- **Corrección del 2026-11-24 (Juan):** la **tercera** da mayor o menor; el **disminuido es un acorde menor con quinta disminuida**; la **tríada (T35) es cómo se arma el acorde**, no una forma ni depende de las cuerdas. Por eso «el séptimo grado también es un acorde menor» (Marco 03, 10:02) es correcto en tu enseñanza. Quedó en el canon: `MOTOR/canon/vivo/NOTACION_Y_NOMBRES.md`.
- **Mi error anterior, retirado:** dije que el Do «no tiene forma» en las cuerdas 6-5-4 en el sector 3–7. Era un límite de mi cálculo (buscaba un solo dibujo dentro de una ventana de casilleros), no teoría. El Do está en las cuerdas 6-5-4 (por ejemplo 8/7/5 y 3/3/2). Los números de casilleros del script son **ejemplos de dónde se toca**, no «la forma» de la tríada.
- **Para revisar en los guiones del curso:** varias frases dicen «forma» o «dibujo» (p. ej. 1.1 «Una sola forma en las últimas tres cuerdas», 1.2 «con el mismo dibujo»). Hay que hablar de «la tríada (T35)» y de «dónde la tocás».
- Verificado (rotación de inversiones, fórmulas T-3-5, Do + Mi menor = Do-Mi-Sol-Si, 6 pulsos por acorde, arpegios): `verificar_triadas.py`, TODO OK.

## 3. Dos videos largos de YouTube para intermedios

| Video | Duración (guion) | Eje | Fuente |
|---|---|---|---|
| **1. Tríadas e inversiones en las últimas 3 cuerdas (con un blues en Sol)** | ≈ 17:50 | Rotación, machete, 3 posiciones, 4 especies, blues, «a la más cercana», spoiler de 4 notas | Marco 03 |
| **2. Enlazá arpegios con metrónomo: 4 ejercicios** | ≈ 13:50 | Octavas, dos mayores, dos menores, modo libre | Luis 01 |

Orden recomendado: grabar el 1 primero; el 2 solo si el 1 funciona (es más específico).

## 4. El curso (basado en Armonía Aplicada: plantilla de 11 etapas, 6:00 por clase, tocar antes de explicar)

Retención aplicada: una sola idea por clase, gancho en 15 s, victoria antes del minuto y medio, pregunta abierta al cierre, tarea con la guitarra en la mano, hito por módulo. Curso **nuevo e independiente** del de Armonía (puede repetir un tema desde otro enfoque).

| Módulo | Clases | Logro del módulo |
|---|---|---|
| M1 · Las últimas tres cuerdas | 1.1 Tónica, tercera y quinta · 1.2 Menor, disminuida y aumentada | Armar las cuatro tríadas moviendo una nota |
| M2 · Inversiones | 2.1 Cada nota pasa a la siguiente · 2.2 El machete te las encuentra | Armar las tres inversiones y hallarlas sin dibujo |
| M3 · Enlaces con un blues en Sol | 3.1 Tu primer blues con tríadas · 3.2 Por sectores y a la más cercana | Tocar el blues en tres sectores |
| M4 · De tríada a arpegio | 4.1 Octavas y dos arpegios mayores · 4.2 Menores y modo libre | Enlazar arpegios en negras con metrónomo |

**Qué falta decidir con Juan:** nombre del curso, canción conductora (hoy el vehículo es tu blues en Sol), vocabulario permitido en 1.1, cómo se integra con el curso gratis «Encontrar tríadas por todos lados».

## 5. Qué entra al motor
Borradores para las fichas Tríadas, Mástil y CAGED, Digitación de escalas y arpegios y Notas guía, con minuto y video de origen: `MOTOR/biblioteca/conceptos/_propuestas/2026-11-24_juan-triadas-inversiones-arpegios.md`. Quedan como **propuesta**; Juan aprueba.

## 6. Qué se leyó (regla del 2026-11-08)
Leí completas las transcripciones de Luis 01 y de Marco 03 (casi toda), las 5 de `reels/trabajo/exitosos/`, `VOZ_DEL_ALUMNO.md`, `BANCO_DE_PREGUNTAS.md` (primera parte), `SISTEMA_QUE_APRENDE.md`, `APRENDIZAJES.md`, `PLAN_CURSO_ARMONIA.md` (primeras secciones), `GUION_clase-1.1.md`, la plantilla de 11 etapas y la ficha `Tríadas.md`. **No leí:** el libro de Juan, Herrera ni la LEMPA para estas clases, ni el M1 y M2 grabados de Armonía (puede haber superposición de temas, que Juan permite), ni los últimos 20 minutos de Marco 03 palabra por palabra.
