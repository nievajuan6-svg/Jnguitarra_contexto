# Okazaki, «Fundamentals of Guitar» — categorización y plan de importación al motor
estado: borrador para revisión de Juan · actualizado: 2026-11-28

Fuente: `TRABAJO/LIBROS/nuevos/toaz.info-fundamentals-of-guitar-miles-okazaki.pdf` (167 páginas escaneadas, sin texto).
**Número de página:** libro = PDF − 6 (se comprobó con los títulos impresos; el desfase de 7 de la primera prueba estaba mal por una página).

## Cómo se hizo
1. 10 agentes Haiku leyeron las 167 páginas (imagen a 85 dpi) y devolvieron una ficha por página.
2. La categoría (parte, capítulo, tema del índice de la pág. 3) se asignó por los títulos impresos, no por el número.
3. Revisión visual con 6 hojas de contacto (`hojas_de_contacto/`): se corrigieron 5 etiquetas; el resto coincide.
4. Resultado: `libro_categorizado.json` (una entrada por página: parte, capítulo, tema, familia, destino, etiqueta, contenido, elementos, codificable, definición, conceptos, números, dudas).

## Qué hay (por capítulo del índice)
| Parte | Capítulo | Págs. PDF | Tema (índice) | Destino en el motor |
|---|---|---|---|---|
| I | The String | 7-19 | Harmonics · Stopped Pitches · Just Intonation vs Equal Temperament · Tuning | `temperamentos` (13 págs.) |
| I | Monads | 20-54 | Un sonido, pentatónica, diatónica, patrones, modulación, otras escalas, simetría | `escalas+mastil` (25), `patrones` (10) |
| I | Dyads | 55-64 | Todas las posiciones de 2 notas · intervalos | `conjuntos-2` (10) |
| I | Triads | 65-94 | Construcción, 19 conjuntos (0,a,b) en el mástil, conducción de voces, espacio triádico | `conjuntos-3` (30) |
| I | Tetrads and beyond | 95-114 | Tétradas de las 4 heptatónicas, dominantes, tétradas «todos los intervalos», 80 héxadas | `conjuntos-4` (17), `conjuntos-n` (3) |
| II | Rhythm | 115-161 | Púa, ritmo, ornamentos, polipulso, poliritmo, mosaico rítmico | `ritmo` (46) |
| — | Back matter | 162-167 | Glosario, fuentes | `glosario` (2), `fuentes` (1) |

Totales: **alta 123 · media 18 · baja 6 · no 20** (las «no» son portadas, plantillas en blanco y agradecimientos).
Páginas de la Parte I (la que alimenta teoría, págs. 7-114): 108, casi todas «alta».

## Orden propuesto de importación (de más a menos valor, de más a menos barato)
| Lote | Qué | Págs. | Cómo se pasa a código |
|---|---|---|---|
| 1 | Escalas: pentatónica, diatónica y modos, 4 heptatónicas, 20 modos, simétricas, cromática | 22-27, 43-54 | Intervalos en `scale-catalog.json` + regiones por la regla de 2 notas por cuerda. Ya probado (págs. 23, 25, 44) |
| 2 | Temperamentos y armónicos | 7-18 | Razones, cents y fórmulas; tabla nueva `temperamentos` (no existe en el motor) |
| 3 | Conjuntos de 2 y 3 notas (set classes) | 55-85 | Un conjunto = lista de semitonos (0,a,b); las posiciones en mástil se calculan |
| 4 | Fragmentos diatónicos y patrones de 2 y 3 notas | 28-38 | Combinatoria (62 fragmentos ya verificados; 12 patrones de 2 notas, 62 de 3 notas) |
| 5 | Tétradas, dominantes, «todos los intervalos», 80 héxadas | 95-114 | Conjuntos de 4 a 6 notas y reglas de conducción |
| 6 | Conducción de voces y espacio triádico | 86-94 | Grafos entre tríadas (mandalas, mutaciones): hay que definir el formato de grafo |
| 7 | Ritmo y técnica de púa (Parte II) | 115-161 | **Otra clase de dato** (figuras rítmicas, no alturas). Conviene decidirlo aparte |
| 8 | Glosario | 162-163 | Texto: va a fichas del árbol, no a tablas |

## Antes de importar (decisiones de Juan)
- Hoy el motor **no tiene** conjuntos de 3, 4 o más notas como tabla ni temperamentos. Según la norma, se crearían en `datos/importados/` como **borrador con su fuente (libro, página)**.
- Nombres: Okazaki usa nombres distintos a los de Juan en algunas escalas. Se anotan ambos y no se reemplaza ninguno (regla de `escalas-nombres.json`).
- Errores del libro ya detectados (págs. 15 y 23): no se copian; se anota el valor correcto con la nota del error.
- Páginas con duda de lectura de los agentes están en el campo `dudas` del JSON (ej.: PDF 24, 35).

## Archivos de esta carpeta
- (El visor de prueba se borró: ahora está en `MOTOR/visor-arboles.html`, modo «Libro Okazaki». Los datos están en `MOTOR/datos/importados/okazaki/`.)
- `libro_categorizado.json` — las 167 páginas categorizadas.
- `hojas_de_contacto/` — las 6 hojas usadas en la revisión visual.
- `p44.json`, `det.py`, `det2.py`, `an.py` — extracción automática de puntos de un mástil escaneado (pág. 44). Reutilizable para los lotes 2-5 si se quiere verificar contra el escaneo.
