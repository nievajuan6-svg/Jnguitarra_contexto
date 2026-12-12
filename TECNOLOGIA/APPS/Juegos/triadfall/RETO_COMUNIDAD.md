---
estado: borrador
actualizado: 2026-11-22
---

# Reto para la comunidad con Triadfall — idea (prioridad baja, tarea de Juan)

**Qué falta:** que Juan juegue cada modo 2 o 3 veces y pase sus puntajes (para calibrar las medallas: Oro ≈ 80 % de su mejor) y que elija si el reto es **individual con medallas** o **colectivo**. Con eso, Claude prepara el texto en su voz, **en tabla, para que lo apruebe** antes de publicar nada.

## Cuánto se puede sumar en cada modo (calculado de las reglas del juego, 22/11/2026)
| Modo | Cómo puntúa | Máximo teórico | Meta realista 🔶 |
|---|---|---|---|
| Cascadas | 100 por nota (30 notas en 5 rondas) + 10 por segundo que sobra | 3.000 perfecto (30/30); hasta 4.600 con todo el tiempo sobrante | 3.000 a 3.700 |
| Desafío | 100 por acorde; con 3 seguidas sin ayuda, 200 cada uno (×2); 10 rondas de 20 s | ≈ 11.800 (60 acordes sin ayuda) | 4.000 casual · 8.000 muy bueno |
| SCALES | 100 por nota + tiempo (6 escalas) | 5.700 | 4.500 a 5.100 |
| Armar | 100 por nota + tiempo (7 acordes) | 2.940 | 2.200 a 2.600 |
| Progresiones | 100 por acorde + tiempo (6 rondas) | 1.900 a 2.700 según el nivel | 1.500 a 2.200 |
| Misión 1 (blues) | 100 por pieza + tiempo (4 etapas) | 1.700 | 1.100 a 1.400 |
| Acordes (3 en línea) | 100 por tríada, sin tiempo, **acumula** | mínimo **42.000** para llenar las 12 tonalidades (12 × 35 tríadas) | el reto largo |

## Retos propuestos 🔶
1. **Reto semanal del Desafío:** Bronce 2.000 · Plata 4.000 · Oro 7.000.
2. **«Diapasón perfecto»:** 30/30 en Cascadas en una sola partida.
3. **«Vuelta al círculo» (el del mes):** completar las 12 tonalidades del 3 en línea (42.000 puntos acumulados).
4. **«Puntaje total»:** sumar 10.000 entre todos los modos (se ve en «Mis puntajes»).
5. **Colectivo:** «entre todos juntemos 1.000.000 de puntos» (lo suma Juan con la vista `uso_triadfall`).

## Cómo medirlo sin gastar Vercel
- Cada persona manda una **captura de «Mis puntajes»** (total y puntaje de cada juego).
- Juan mira el ranking cuando quiera en el panel de Supabase: `select email, partidas_total, triadas_armadas, puntaje_total, ultima_vez from public.uso_triadfall order by partidas_total desc, triadas_armadas desc;` (la vista sale de la migración 0120).
- **Aviso:** los puntajes se calculan en el navegador y se podrían falsear; para retos de diversión no importa. Si hubiera premio real, pedir un video corto del juego. Un ranking público en la web pediría apodo público y validar los puntajes (no está).
