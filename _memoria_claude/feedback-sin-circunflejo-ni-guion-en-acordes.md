---
name: feedback-sin-circunflejo-ni-guion-en-acordes
description: Los símbolos de acordes se escriben y muestran como maj7, m7 (Bbmaj7(9), Em7), nunca con ^ ni - (notación iReal); regla de Juan 28/11/2026
metadata:
  type: feedback
---

Al escribir o mostrar símbolos de acordes: **`Bbmaj7(9)`, `Em7`, `Gmaj7`**, nunca `Bb^7(9)`. El `-` de menor se acepta (`A-7` o `Am7` según convenga; regla precisa pendiente).

**Aclaración posterior de Juan (28/11):** el «-» SÍ está bien, porque puede ser A-7 o Am7 según convenga; falta una regla más precisa (pendiente: «unificar las reglas de cifrados», anotado en memory.md). Lo único descartado es el «^».

**Why:** Juan dijo que el `^` es un símbolo de un libro (iReal) que no se usa mucho y no sabe por qué está dentro del motor; quiere quitarlo.
**How to apply:** en todo lo que Juan ve (visor, tablas, datos nuevos) usar la escritura moderna; el motor la entiende con `Teoria.normalizarCifrado` y la muestra con `Teoria.nombreAcorde(p, true)`. Por dentro el motor todavía guarda `^`/`-` (corpus de jazz con ~8.040 `^`, `teoria.js`, Machete, TABLATURA): quitarlo del motor es un cambio grande que Juan todavía no autorizó. Ver [[feedback-un-solo-motor]] y [[proyecto-okazaki-motor]].
