# EJERCICIOS_INTERVALOS/ — ejercicios de intervalos sobre todo el mástil

## Qué es
Una página sola (`index.html`, sin build; estética de la marca con look de videojuego, `tokens.css` de `_comun/base-web`) que arma **UN ejercicio completo del mástil por vez** (pedido de Juan, 2026-11-30). Todo se elige con **símbolos que se entienden de un vistazo**; lo que queda en 🎲 lo sortea el botón grande **ARMAR EJERCICIO**. Orden del panel:
- **Escala** (las 50 del motor; los modos dicen de qué escala vienen: MENOR MELODICA – Lidio aumentado).
- **SECTOR** (antes «tramo del mástil»): un dibujo grande del mástil con **dos flechitas** para los casilleros (mínimo 3, máximo 24) y **una línea vertical a la izquierda** para las cuerdas seguidas. **El sector es el ejercicio** (ya no hay «cuerdas por pasada»). La cuerda al aire (0) va **por fuera**, a la izquierda de la cejilla; el casillero 1 es el primero del mástil.
- **Tónica:** una **rueda** de eslabones (el del medio brilla, los de al lado se desvanecen); flechas, clic, rueda del mouse y arrastre.
- **Intervalo:** puntos unidos por un **salto** con flecha (una tercera deja un punto en el medio); se toca o se arrastra; sin números. En las escalas de menos de 7 notas se limita al máximo posible.
- **Recorrido:** notas por cuerda (todas, 1, 2, 3, 4+); **Figura** en tres familias — Movimiento (sube, baja, sube y baja, zigzag), Dirección en el mástil (por cuerda, por casillero, diagonales ↗ ↘, serpiente) y Formas (cuadrado, triángulo, rombo, espiral, cruz) —; **Suena**: una tras otra, de a dos juntas o **acorde** (la cadena de intervalos T 3 5 7 9… toda a la vez, una nota por cuerda). «Más condiciones»: Matemáticas (abanico, de 2 en 2, de 3 en 3) y «al revés».
- **Ritmo (Okazaki):** valor de cada nota (negra, negra con puntillo, corchea, tresillo, semicorchea, quintillo, seisillo, septillo, fusa o **CICLOS**: las 29 figuras de Okazaki dibujadas como ruedas que se arman y giran), **compás** (2/4 a 12/8: número sobre número con los pulsos que se prenden de a uno; flechas, rueda del mouse y 🎲) y acento. Compás y acento solo se ven si hay ritmo; los valores que no entran justos en el compás se apagan.
- **Línea de arriba (una sola):** ▶ PLAY, escala + tonalidad + intervalo, velocidad, vista (mástil / tab) y anterior / siguiente / pantalla completa.
- **Mástil solo con puntos** (todos iguales, tónica en naranja; Juan descartó flechas, colores y números) y **tablatura clara** con «TAB» en vertical y el compás como número sobre número (como en `TABLATURA/`), plicas, barras, tresillos, puntillos y la púa (⊓ abajo, V arriba) cuando hay ritmo; de 1 a 4 compases por renglón con espacio fijo. Medida fija: nada se mueve entre ejercicios. Un ejercicio largo se parte en **partes de hasta 96 pasos** (flechas ◀ ▶ para ir por partes).
- **▶ PLAY:** suena con la **cuerda de guitarra de Triadfall** (Karplus-Strong, copiada de `Juegos/triadfall/audio.js`); velocidad ajustable; las notas se iluminan en el mástil y en la tablatura.
- **⛶ Pantalla completa para practicar:** una línea con PLAY, tonalidad, escala, intervalo, compás, partes, velocidad, botón **Mástil** para ocultar el diagrama y salir (Esc); la tablatura ocupa el resto. **PLAY empieza con una cuenta regresiva** (un compás de clics, un número por pulso) y un marcador naranja sigue la nota. Espacio = play/parar.
- Juan sacó las tarjetas «La matemática de esta escala», «Cómo se calcula» y «Condiciones de este ejercicio»: no volver a ponerlas hasta que las pida.

## Dónde vive y qué se publica
- Solo en la PC de Juan (`http://localhost:4200/EJERCICIOS_INTERVALOS/index.html` con `INICIAR_APPS.bat`, o doble clic al archivo: no usa módulos). **No se publica en la web** (no tiene `app.json`).
- Los datos salen del motor y están **generados** con `node generar-datos.mjs`: `familias.js` ← `MOTOR/data/scale-catalog.json` (las 50 escalas; no usa `_comun/motor/escalas.js`, que trae solo 24 y está desactualizado: avisado a Juan, no se tocó) y `ritmos.js` ← `MOTOR/datos/importados/okazaki` (subdivisiones y 29 figuras; **borrador pendiente de revisión de Juan**).
- Lo único calculado acá: ubicar notas de la escala en el mástil (afinación estándar), recorrerlas según la figura y acomodarlas en el compás.

## Qué NO tocar
- No editar `familias.js` ni `ritmos.js` a mano (se regeneran).
- No agregar tablas de escalas ni de ritmos acá: si falta algo, va al motor (`MOTOR/NORMA_DEL_MOTOR.md`).
- La medida del SVG es fija a propósito (1180 de ancho; mástil 1180×250; tablatura en caja de 360 px con scroll).

## Pendiente / ideas (propuestas de Claude, no hechas)
Poliritmos, dinámicas (ppp a fff) de Okazaki, afinaciones alternativas e «imposibles», camino mínimo de la mano, «recorrer cuerda por cuerda» como interruptor opcional, exportar el ejercicio como imagen/SVG o al Editor IA / TABLATURA, ficha en `APPS.bat`, aviso en pantalla cuando una combinación no da ejercicio.

## Cómo probar
Abrir `index.html` y apretar «ARMAR EJERCICIO». Cálculo probado (51.000 pasos al azar con las 50 escalas, 17 figuras, los 3 modos y sectores distintos): sin errores, ninguna nota fuera del sector, ningún acorde ni pareja «juntas» con dos notas en la misma cuerda. La interfaz se miró en Chrome sin ventana y con eventos simulados; **el sonido no se escuchó y el dibujo no se probó con el mouse real ni en el celular**.
