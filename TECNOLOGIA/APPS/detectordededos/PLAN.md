---
tipo: plan
area: apps
estado: borrador
actualizado: 2026-11-20
---
# Plan: detector de acordes (manos + audio) que sugiere los gráficos del Mástil

**Pedido de Juan (20/11/2026):** que, sin tiempo real, a partir de los fotogramas y el audio de un video, el sistema **sugiera qué acordes toca** y arme gráficos estimativos que Juan ajusta. La referencia son 3 capturas de Instagram (en esta carpeta) de otro creador que muestra el **esqueleto de las manos** (puntos rojos y líneas verdes) sobre el video. Etapa **grande**: acá queda escrito; **nada construido todavía**.

## Qué hay hoy (confirmado)
- Entorno de visión instalado en la PC: `C:\Users\dell\tools\vision` (Python 3.12 + MediaPipe + OpenCV + NumPy, modelos de cara y manos). Sin internet.
- `MARKETING/EDITOR_IA/video/herramientas/analizar_video.py` mira el video cuadro a cuadro y reconoce cara y manos (izquierda/derecha). En 1080p de Armonía: mano izquierda 93 %, derecha 99,6 % de los cuadros.
- Límites ya anotados (`MARKETING/EDITOR_IA/docs/PLAN_REELS_CON_VISION.md`): el mástil tapa los dedos, la mano derecha movida y las manos cruzadas fallan más.
- El Mástil ya **reconoce el acorde** que forman los botones y calcula los grados solo (20/11/2026). El detector escribiría pasos con ese mismo formato.

## Idea central
**Dos fuentes que se confirman entre sí**, y siempre una persona que corrige:
1. **Audio → acorde que suena.** Es la parte más confiable. (A comprobar con la voz de Juan encima de la guitarra.)
2. **Manos → forma que se ve.** Sirve para elegir entre candidatos y proponer la digitación; no para decidir sola.
3. **Biblioteca de formas** (`MOTOR/docs/PLAN_BIBLIOTECA_ACORDES_TED_GREENE.md`): comprueba que cada sugerencia sea una forma real y ordena los candidatos.

Resultado por momento: **hasta 3 candidatos** con una confianza («Am7 · C6 · Am»), nunca una sola respuesta cerrada.

## Etapas
| # | Etapa | Qué se entrega | Cómo se sabe que sirve |
|---|---|---|---|
| 0 | **Clip de prueba etiquetado** | Juan elige 1 minuto de uno de sus reels y anota los acordes que toca (unos 15–20 cambios) | Es la «verdad» contra la que se mide |
| 1 | **Solo audio** | Script que da los acordes por tiempo con 2–3 candidatos | % de aciertos en el primer candidato y entre los 3 |
| 2 | **Seguimiento de manos** | Posiciones de los dedos de la mano izquierda por cuadro (reusa `analizar_video.py`) | Se ve el esqueleto sobre el video, como en las capturas |
| 3 | **Calibración del mástil** | Juan marca una vez la cejuela y el traste 12 en un cuadro; se calcula la cuadrícula cuerda/traste | Los dedos caen en casillas razonables en los cuadros de prueba |
| 4 | **Fusión** | Audio + manos + biblioteca → candidatos ordenados | Mejora el acierto respecto de solo audio |
| 5 | **Salida para el Mástil** | JSON en el formato común «lista de acordes» que el Mástil importa como pasos | Juan abre el gráfico y solo ajusta |
| 6 | **Revisión en el Editor IA** | Los candidatos se ven y se cambian con un clic | Juan revisa más rápido que armarlos a mano |
| 7 | (opcional) **MCP** | Que Claude lo llame desde cualquier sesión | Solo si el script ya funciona y se usa seguido |

**Regla de corte:** si en la etapa 1 o 4 el acierto no ayuda a Juan, se para y se anota por qué antes de seguir.

## Decisiones tomadas y por qué
- **Primero audio, después manos:** es lo que más probabilidad tiene de funcionar y lo que menos depende de la cámara.
- **Script primero, MCP después:** un script que corre con un comando alcanza; el MCP solo agrega comodidad.
- **Entorno nuevo aparte** para las librerías de audio: no se toca el de Whisper ni el de visión que ya funcionan. (A elegir la librería de acordes en la etapa 1: a comprobar.)
- **No tiempo real:** se procesan fotogramas y audio de un video ya grabado.

## Qué NO se promete
- Decir con certeza qué acorde se toca solo mirando los dedos.
- Funcionar con cualquier video: la calidad depende de la resolución, el ángulo y el audio.

## Pendientes de Juan
- Elegir el clip de la etapa 0 y anotar sus acordes.
- Decir cuáles reels o videos quiere probar (los que ya tiene).
