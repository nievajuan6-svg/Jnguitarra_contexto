---
estado: vigente
actualizado: 2026-12-14
---
# Informe del Desafío de nivel v2

Arma **un solo archivo HTML** con lo que mostró la gente, para que Juan decida qué grabar primero. Sin librerías, sin internet, pesa unos 60 KB. Se abre con doble clic, en celular o en la PC.

## Cómo se usa
1. Juntar los registros: el desafío los guarda en el navegador (`localStorage`, clave `dn2-sesiones`) y se bajan con `exportarJSON()` de `src/registro.js`. También sirven las tres tablas de Supabase exportadas como `{sesiones, eventos, resultados}`.
2. Correr (desde la carpeta `desafio-nivel-v2`):
   `node informe/informe.mjs archivo.json --salida informe.html`
   El primer argumento puede ser un archivo o una **carpeta** con varios `.json` (se juntan y las sesiones repetidas cuentan una sola vez). Un archivo roto se avisa y se salta.
3. Abrir `informe.html`.

Para ver cómo queda sin datos propios: `informe/informe-ejemplo.html` (datos **simulados**, con el cartel arriba). Se vuelve a armar con
`node informe/simulado/generar.mjs` y después `node informe/informe.mjs informe/simulado/sesiones-simuladas.json --salida informe/informe-ejemplo.html`.

## Qué trae (en este orden)
1. Titular: cuántos empezaron, cuántos terminaron, cuánto tardan, y **Qué hacer primero** (lo arma una regla: pocos datos → fuga de gente → hueco de contenido).
2. Dónde se va la gente (embudo, histograma de abandono y abandono por tema).
3. Cómo están, tema por tema (inicial / en camino / sólido) y qué se mide peor.
4. Lo que creen, lo que muestran y lo que quieren.
5. Qué les falta a los que quieren cada cosa (objetivo por tema).
6. La traba que dicen contra lo que muestran.
7. Ítems que no sirven.
8. Por dónde entra la gente.
9. **Qué contenido crear primero**: hueco, cuántas personas, qué hay hoy, y la escalera tutorial → desafío → curso.

## Reglas (DISENO §7)
- Menos de **30 casos** en un cuadro: dice «pocos datos».
- Hueco: **40 % o más** en inicial, con 30 casos. «No le sale»: 35 % o más. Un paso del embudo que pierde 10 puntos más que el anterior se marca. Ítem a revisar: más de 90 % o menos de 10 % de acierto, o 30 % de «no sé».
- Las secciones 2 a 8 usan solo sesiones terminadas de 3 a 40 minutos, con tiempo de respuesta normal (mediana de 800 ms o más) y sin respuestas siempre iguales (la misma regla que la vista `desafio_valido` del SQL). La sección 1 usa a todos.
- Si hay sesiones con `simulado: true`, sale el cartel **DATOS SIMULADOS**.

## Supuestos míos (cambiarlos es editar `informe.mjs`, arriba)
- Qué traba se parece a qué tema (`TRABA_DIMS`): cambiar de acorde → Acordes; ritmos y rasgueos → Pulso, Ritmo folclórico y Lectura rítmica; ver el diapasón → Mástil; rearmonizar → Armonía; improvisar → Armonía y Oído; leer cifrados → Acordes; cantar y tocar → Pulso; teoría que no llevo a la guitarra → Acordes y Armonía.
- Qué hay hoy para cada tema (`CONTENIDO`): sale de DISENO §5 y de la lista de tutoriales de `ideas/tests-sueltos/PLAN.md`. Los tutoriales de esa lista **todavía hay que grabarlos**: el informe los muestra como «en la lista para grabar», no como existentes. Si cambia lo que existe, se actualiza ahí.
- Orden de «Qué contenido crear primero»: personas en inicial × (1 + interés) × 1,5 si no hay nada hoy (1,25 si solo hay tutoriales por grabar). Primero los candidatos (40 % o más).

## Archivos
`informe.mjs` (todo el análisis y el HTML) · `simulado/generar.mjs` (sesiones inventadas, con semillas) · `informe.test.js` · `informe-ejemplo.html` · `capturas/` (a 390 y 1280 px; no van a git).
Pruebas: `node --test informe/informe.test.js src/registro.test.js datos/sql.test.js`.
