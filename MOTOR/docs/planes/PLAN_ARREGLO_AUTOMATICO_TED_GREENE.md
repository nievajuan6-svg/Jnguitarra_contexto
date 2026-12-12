---
tipo: plan
area: motor
estado: revisión de viabilidad con decisiones de Juan (no se construyó nada) · 2026-11-28
actualizado: 2026-11-28
---
# Arreglo automático: de un cifrado de Machete Modal a una hoja de arreglos «a lo Ted Greene»

**Idea de Juan:** Hojas de arreglos toma el cifrado de una canción de Machete Modal (pocas canciones al principio); el sistema detecta sus progresiones, elige las de la biblioteca de Ted Greene con un criterio (que el usuario puede elegir) y entrega un arreglo ya armado, con voicings realistas.
**Veredicto: es viable en teoría y en buena parte con lo que ya existe.** Lo difícil no es el cálculo: es tener la biblioteca bien catalogada y decidir los criterios de elección.

## 1. Qué se lee hoy en la hoja 16 (hecho, con el motor)
Por cada progresión (14) y cada acorde (70): nombre y símbolo, traste inicial, puntos, X (notas posibles), cuerdas al aire, grado en la tonalidad (I, iii, IV, V), notas, **bajo y nota aguda de cada acorde en grados**, cuerda del bajo, zona del mástil. No se lee: círculos sin pintar (melodía), líneas y flechas, anotaciones manuscritas, digitaciones.

## 2. El criterio de la hoja 16 — **parcial** (Juan: «puede ser ese perfectamente», pero cada hoja puede traer el suyo)
**Decisión de Juan:** bajo y aguda es *un* criterio de *esta* hoja; el de Ted Greene puede variar de hoja en hoja y los criterios humanos no son fijos: hay matiz sonoro y comodidad de la mano. Por eso se trabaja **en bloques, catalogando bien cada hoja**, y se investiga al pasar al menos 1 capítulo. Pueden aparecer criterios de melodía, de respetar ciertas cuerdas, de movimientos en bloque (armónicos o melódicos) que hoy no vemos. En el catálogo, cada hoja lleva el campo **«criterio de la hoja»** con lo que se observó y su estado (hipótesis / confirmado por Juan).
Todas las progresiones son la misma fórmula (**I iii IV V I**) y se organizan por **bajo y línea aguda**:
- **Bajo `1 3 4 5 1`** (sube por grados): progresiones 1, 2, 2a, 5, 8, 9, 11. **Bajo `1 7 6 5 1`** (baja): 3 y 4. Otros bajos (5 3 4 5 1, 3 3 4 5 1, 1 7 1 5 1, 1 1 1 5 1, 5 3 1 3 1): 6, 7, 10, 12, 13.
- **La misma línea aguda en tonalidades y zonas distintas:** `5 5 5 1 3` en las progresiones 1 (Do, trastes 8-3) y 9 (Fa, trastes 6-5); `1 7 6 6 5` en 2 (Do) y 11 (Solb); `3 5 3 2 3` en 3 (Do) y 12 (Fa#). Es decir: **un mismo diseño (bajo + melodía) resuelto en distintos lugares del mástil**.
- Las tonalidades van saltando (Do, Do, Do, Do, Si, Si, Mib, Do, Lab, Fa, Re, Solb, Fa#, Fa) para recorrer todo el mástil.
Lo dicho en la introducción apoya esto: las progresiones cortas son **bloques** que luego se combinan; «toda progresión es una colección de melodías a la vez».

## 3. Qué hace falta para que funcione (la cadena)
| Paso | Qué hace | Ya existe | Falta |
|---|---|---|---|
| 1. Analizar la canción | grado romano de cada acorde en su tonalidad, compases, secciones | **sí** (`Teoria.gradoDe`, `compasesDe`, Machete) | detectar cambios de tonalidad dentro del tema (modulaciones, dominantes secundarios) |
| 2. Segmentar en fórmulas | recorrer la canción y reconocer fragmentos como I iii IV V I, I vi ii V, IV V I… | **a medias**: Quint y Machete Modal ya tienen fórmulas armadas de los **1410 temas de jazz** | revisar esas fórmulas y hacer que coincidan con las del libro **comparando solo los números de grado, sin 7 y sin alteraciones** (con eso alcanza para armar; más específico si se quisiera) |
| 3. Biblioteca de progresiones | cada hoja leída y catalogada (§4) | hoja 16 | 90 hojas más |
| 4. Transportar | llevar una progresión a la tonalidad de la canción moviendo todo el bloque por el mástil | el motor transpone notas | **reglas de mover formas**: trastes ≥ 1, límite arriba (~17), formas con cuerdas al aire no se mueven, qué hacer si no entra |
| 5. Elegir | entre las candidatas, la que mejor encaja con un criterio | no | los criterios (§5) |
| 6. Unir fragmentos | que el final de un bloque conecte con el inicio del siguiente | no | distancia de manos entre acordes consecutivos (conducción de voces) |
| 7. Rellenar huecos | acordes sin progresión en el libro | parcial | diccionario de **formas sueltas** (calidad + nota del bajo + juego de cuerdas), sacado de todas las hojas, y un buscador de la forma más cercana |
| 8. Entregar | hoja de arreglos con nombres, grados, trastes, barras de compás, partes A/B/C, líneas de voz | **sí**: el formato de Hojas ya lo admite (`name`, `baseFret`, `dots`, `open`, `barraIzq`, `parte`, `connections`) | generar el `.json` |

## 4. Cómo catalogar cada hoja y cada progresión (lo que hay que guardar)
**Por hoja:** título (la fórmula), capítulo, página, fuente. **Por progresión:** `id`, fórmula en grados, tonalidad original y **la transposición como bloque** (los acordes y sus formas relativas, no solo trastes absolutos), cada acorde con: símbolo, grados, forma (cuerda/casillero relativos a una referencia), notas llenas / X / círculos, **bajo y aguda en grados**, cuerda del bajo, **zona** y ancho en trastes, **digitación de ambas manos**, ligaduras y notas de melodía (x, □), si se puede mover (sin cuerdas al aire), y etiquetas: tipo de bajo (sube, baja, pedal), tipo de aguda (pedal, sube, baja), densidad (3, 4, 5 notas), dificultad (ancho, saltos, double stop), estilo (barroco con tríadas y suspensiones, moderno con extensiones).

## 5. Criterios de elección que podría elegir el usuario — **solo ideas**
Se dejan anotados como punto de partida y **quedan sujetos a terminar de pasar el libro**: al leer más capítulos pueden aparecer criterios mejores. Ideas hoy: zona del mástil · línea del bajo (por grados, pedal, cromático) · línea aguda (pedal, sube, baja) · densidad (tríadas, séptimas, extensiones) · suavidad entre acordes (comodidad de la mano) · dificultad · estilo (barroco / moderno) · coincidencia con la melodía · variedad.

## 6. Alcance
Es **experimentación**: sin riesgos que frenen. Si el sistema para usuarios no sale bien, Juan puede usarlo para **escribir un libro de arreglos** con estas herramientas, basándose en parámetros de los libros de Ted Greene y otros. Las progresiones son universales; el libro las ordena para investigar. Los créditos y avisos de derechos los pone Juan al publicar. Dependencias técnicas: unificar las reglas de cifrados (`memory.md`) para que la biblioteca y Machete hablen igual, y el relleno con formas sueltas cuando una canción salga del tomo 1.

## 7. Orden sugerido
1. **Pasar 1 o 2 capítulos del libro** (empezando por el V, págs. PDF 18 a 25) catalogando por bloques, y anotar el criterio de cada hoja.
2. Ver con qué nos encontramos y **ajustar el modelo de catálogo** (§4) y los criterios (§5).
3. **Revisar las fórmulas de los 1410 temas** (Quint y Machete) y cruzarlas con las del libro, solo por números.
4. Transportar una progresión a otra tonalidad y comprobarla en el visor.
5. Generar un `.json` de Hojas de arreglos para una canción y que Juan lo corrija.
**Las 3 canciones de prueba no se eligen todavía:** se eligen después de pasar 1 o 2 capítulos.
