# BUBBLETUNER — «bubbletuner» (afinador de guitarra)

## Qué es
Prototipo minimalista de afinador con la estética de bubbletronome (`../BUBBLETRONOME/`): pantalla negra, contorno celeste del clavijero (acústica 3+3 o eléctrica en línea, a elección; solo la línea) y arriba un tubo de ensayo de lado a lado con una burbuja de agua. Centro del tubo = afinado; la burbuja se ilumina en verde. `afinador_rack_refe.png` es la referencia original (rack Korg) y ya no guía el diseño.

## Archivos
- `deteccion.js` — YIN puro (sin DOM): `detectarAltura(buf, sr) → {f, claridad, rms}` (ventana de 3072 muestras sobre lo más reciente del buffer; si ningún valle pasa el umbral usa el mínimo global). Probado con señales sintéticas (error < 0,02 cent, ≈3 ms por lectura).
- `afinador.js` — micrófono, cuerda más cercana, promedio ponderado de ~0,5 s (peso = claridad² × volumen RMS, descarta lo que se aleja >15 cents de la mediana; cambiar de cuerda exige 5 medidas seguidas; la burbuja tiene resorte lento y tope de 70 cents/s), animación de la burbuja, calibración del La 4.
- `suavizado.js` — cómo se mueve la burbuja (puro, probado con simulación de ruido): filtro One Euro (promedia mucho con el valor quieto, acompaña cuando se mueve) y escala visual no lineal con zona de imán de ±1,5 cents y exponente 1,5. Cerca del centro el temblor pasó de ~5 px a ~0,1 px.
- `clavijeros.js` — los dos contornos (acústica y eléctrica) y la posición de cada clavija. Salen de las fotos `CLAVIJERO ACUSTICA.jpg` y `CLAVIJERO ELECTRICA.jpg` (se segmentó la madera con OpenCV y se simplificó el borde); es un archivo generado: si se cambian las fotos hay que recalcularlo. Las flechitas dibujadas «a lápiz» a los costados del clavijero cambian entre ellos (se recuerda la elección); los bordes están suavizados (curvas) y la eléctrica lleva el mango recortado para que la cabeza se vea del mismo tamaño que la acústica.
- `prueba.js` — **modo prueba**, solo en localhost y **no se publica** (se abre agregando `?prueba`; `afinador.js` lo carga en el momento; no hay botón): se elige una cuerda tocando su clavija, se toca 3-4 veces, y por pulsación anota pico de volumen, % de cuadros con nota, frecuencia (mediana y ponderada por volumen), dispersión y desvío en cents contra la cuerda objetivo; admite el valor de un afinador externo. Se copia como resumen o como datos crudos (cada cuadro) para ajustar el detector con números. Se guarda en localStorage.
- `index.html`, `estilos.css` — pantalla.
- `app.json` — qué viaja a la web y a qué ruta. `web-referencia/page.tsx` — copia de la página de la web que lo envuelve (si discrepa, manda la web). `pruebas/detector.test.mjs` — `node --test pruebas/detector.test.mjs` (detector y suavizado con señales sintéticas).

## Interfaz
Minimalista: arriba, junto al nombre, solo micrófono, entrada (si hay varias) y La 4. El brillo de la burbuja es el volumen del micrófono; la letra de la nota está dentro de la silueta; debajo del tubo solo los Hz. Movimiento suave: la burbuja es un resorte amortiguado (0,5 s) y la letra solo cambia tras 12 medidas seguidas de otra cuerda (sin ping-pong). `?demo` simula (queda también en la web); `?prueba` y `?debug` solo funcionan en localhost. Lo guardado (La 4, clavijero) usa el prefijo `bubbletuner:v1:`.

## Parámetros (constantes arriba de `afinador.js`)
Tolerancia ±3 cents sostenida 250 ms; tubo ±50 cents; rango de detección 55–1000 Hz; La 4 ajustable 430–450 Hz (por defecto 440, se recuerda); micrófono sin cancelación de eco/ruido/ganancia automática (distorsionan la afinación). Referencias: afinadores comerciales declaran ±1 cent (±0,1 en modo estroboscópico), rango E0–C8 y La 4 de 436–445 Hz (Korg Pitchblack).

## Cómo probar
- Sin micrófono: abrir `index.html?demo` (doble clic sirve; una cuerda se afina sola).
- Con micrófono: necesita `localhost` o https (no `file://`). Servir con `http://localhost:4200` (`../../INICIAR_APPS.bat` ya sirve el repo) y tocar la pantalla para dar permiso.

## Dónde vive y qué se publica / qué NO tocar
Se publica en `/herramientas/bubbletuner` (con sesión) con `node publicar-en-web.mjs BUBBLETUNER` (vista previa) y después `--aplicar --verificar`, **solo cuando Juan lo decide**. No viajan `prueba.js`, las fotos ni el PNG del Korg. La web permite el micrófono solo en esa página (`AppEmbed permisos` + cabecera `Permissions-Policy` específica). **Procedencia de las fotos `CLAVIJERO *.jpg` y del rack: pendiente de confirmar por Juan.**

Pendiente: probar con guitarra real y en celular, elegir cuerda a mano, otras afinaciones (drop D, medio tono abajo), modo cromático, estabilizar el aire/ruido de fondo.
