# PLAN_ANIMADOR_MASTIL — modo nuevo del EDITOR_IA para animar diapasón y acordes sobre el video

> **Estado (2026-11-03, noche): etapas 1 a 4 CONSTRUIDAS y probadas con el Chrome sin ventana (96 comprobaciones en verde; capa `.mov` verificada de punta a punta). El formato real del JSON está en `mastil/CLAUDE.md` (manda sobre el §9 de abajo: el viaje se marca con el mismo `id` de botón + `mov:'viaja'` y `sinViaje`, no con una lista `viajes`). Falta que Juan lo use y ajuste. La etapa 5 (Remotion + `extras`) queda para otra sesión: `docs/PROMPT_REMOTION_MASTIL.md`. Decisiones nuevas: la estela de luz blanca suave y ajustable, y las preferencias que persisten.**
> Texto original del plan (v2, ajustada con lo que pidió Juan el 2026-11-03): **No se escribió código al armarla.** Juan aprobó reemplazar la Fase 7 de `PLAN_REMOTION.md`: el mástil pasa a ser la primera prioridad (el resto de las fases no cambia). Vive en `MARKETING/EDITOR_IA/mastil/` para no tocar `APPS/`.

## 1. Qué es
Una ficha nueva en `EDITOR_IA.html`, **ANIMADOR DE MÁSTIL**. Se carga un video de referencia, se arman gráficos de mástil encima con el mouse (como en Diagramas de mástil), se ve la animación con play y se exporta un **JSON** + una **capa transparente** para DaVinci. Remotion se suma después para los extras vistosos.

## 2. Flujo
1. Grabar en vertical dejando el hueco (medidas en `video/MEDIDAS_REELS.md`).
2. `/video` → paquete `.fcpxml` → DaVinci: montaje, títulos y hueco marcado.
3. Con el montaje cerrado, exportar de DaVinci un **proxy liviano** (los tiempos del JSON dependen de ese montaje).
4. **ANIMADOR DE MÁSTIL:** elegir el proxy (selector de archivos, no se sube a ningún lado), armar gráficos y pasos con el video pausado, ver la animación con play.
5. Exportar JSON + capa (ProRes 4444 transparente por `renderanim` + ffmpeg).
6. (Después) Remotion lee el mismo JSON y suma extras.
7. Juan pone la capa en DaVinci, revisa y exporta.

**Para el prototipo** se usa cualquier reel ya exportado en `EXPORT/REELS/` (ya tienen su montaje terminado, así se ve el flujo final). Candidatos: `Los 3 acordes más importantes.mp4` (7 MB), `La escala es un mapa.mp4` (23 MB) y `05 - Los tres acordes de la flor azul.mp4`. Después Juan graba un reel nuevo pensado para esto.

## 3. Decisiones de Juan
| Tema | Decisión |
|---|---|
| Orden | Reemplaza la Fase 7; el mástil va primero |
| Ubicación | `MARKETING/EDITOR_IA/mastil/`, sin tocar las apps |
| Render del MVP | Cuadros del editor + ffmpeg; Remotion después, con el mismo JSON y el mismo dibujo |
| Cargar acordes | A mano, con el mouse |
| Movimiento entre pasos | **Dos funciones, a elección en cada gráfico (y en cada transición): «aparece y desaparece» (por defecto) o «viaja».** Viajar es opcional: no todo gráfico lo necesita. Si viaja, Juan dibuja el recorrido con una línea recta (ver §6b). «Entran de a uno» sigue disponible como forma de aparecer |
| Líneas | **Solo rectas**, con estética elegible. Flechas libres sueltas (no atadas a botones) que Remotion decide cómo animar |
| Rellenos rápidos | No por ahora: todo a mano |
| Carruseles | Más adelante |
| Proyecto | Un video = lista de gráficos en el tiempo |
| Instrumento | **Solo guitarra, afinación estándar. Sin modo zurdo, sin otras afinaciones.** |
| Meta | MVP **completo y bonito de entrada**, utilizable ya; mejoras después |

## 4. Qué se trae de Diagramas de mástil (revisado)
Funciones que Juan ya usa y se **conservan en la forma de trabajar**:
- Herramientas de la paleta: **nota, círculo, cuadrado, cruz, tónica T (naranja), cuerda muda, cejilla (barra naranja en dos clics), goma** y colores (rojo, gris, violeta, azul, verde).
- Clic sobre un punto = cambia el botón (nota → forma → T…) y vuelve a clic para sacarlo.
- Etiquetas: romano (I), Do, C, números (1). Casilla para marcar tónicas con T.
- Cantidad de trastes con − / +, orientación H/V, cejilla del mástil sí/no, números de traste, marcas del mástil (puntos de 3·5·7·9·12).
- Deshacer/rehacer, zoom, PNG transparente con líneas negras o blancas.
- Las líneas que ya existen: la cejilla y las líneas del Tonnetz entre botones (triángulo, camino punteado).

**Qué NO se trae:** zurdo, otras afinaciones, instrumentos distintos, capo, sonido, título, modos Tonnetz/Grilla/Analizador, compartir por link.
**Cómo se reutiliza:** se copia la geometría y los colores a un módulo propio. `diagramas-mastil.js` (174 funciones atadas al DOM) **no se importa y la app no se toca**.

### Mejoras propuestas sobre lo que hace hoy (para animar)
1. **Modelo de datos sin DOM:** cada botón es `{cuerda, traste, forma, color, etiqueta, rol}`. Es lo que hace posible animar, copiar/pegar y guardar. Hoy Diagramas lo guarda mezclado con el dibujo.
2. **Cada botón con identidad estable:** permite que un botón viaje de un paso al siguiente **cuando Juan lo elige**; por defecto los botones aparecen y desaparecen.
3. **Líneas como objetos (solo rectas):** entre dos o más botones, o flechas libres sueltas, con estilo propio (ver §6), que también se animan (se trazan, aparecen).
4. **Mouse más cómodo:** arrastrar para mover botones, selección múltiple (rectángulo), copiar/pegar botones, líneas rápidas "de este botón a este".
5. **Zonas seguras y anclas:** ver §5.
6. **Texto como objeto:** se mueve y se anima igual que el resto.

## 5. Lo imprescindible (pedido de Juan)
- **Ctrl+Z / Ctrl+Y** en todo (hasta 100 pasos, como el editor).
- **Copiar y pegar:** botones, gráficos y pasos (para ahorrar tiempo de edición).
- **Mover a mano** el gráfico completo arrastrándolo, y **anclas** por defecto (arriba, abajo, centro, izquierda, derecha, y esquinas) con un clic. También posición libre X/Y.
- **Zonas seguras del video** visibles como guía (se apagan y no salen nunca en la exportación). Se toman de las medidas reales de `formatos.js › zonas` (`reel_11`, `reel_vertical`, `video_169`) y de `MEDIDAS_REELS.md`.
- **Plantillas por defecto** (propuestas por Claude, §7) que Juan edita y **guarda como propias** (Biblioteca de plantillas, igual que la de componentes del editor).
- **Edición con mouse** estilo Diagramas: herramienta elegida + clic, sin diálogos.

## 6. Los dos modos de gráfico y sus opciones
**DIAPASÓN:** trastes elegibles de 3 a 24. Desde ~7 casilleros, horizontal, arriba o abajo del video. Cuerda grave abajo.
**ACORDE:** hasta ~7 casilleros, vertical, horizontal o libre.

**Comunes**
- Botón: forma (círculo, cuadrado, redondeado, cruz), color, contenido (nada, número/dedo, grado, nota Do/C), tamaño. **T de tónica naranja `#FF7A1A`.**
- Números de traste (opcional), marcas del mástil (opcional), cejilla.
- Texto libre arriba o abajo (p. ej. el nombre del acorde). **Sin título.**
- Fondo **transparente o blanco**; tinta negra o blanca según el fondo.
- **Líneas (solo rectas):** entre dos o más botones; sólida, punteada o con guiones; grosor, color y opacidad; extremos redondos, con flecha o sin ella; **banda** (cápsula redondeada) que envuelve un grupo de botones, p. ej. un grupo de cuerdas conjuntas; la línea puede "trazarse" al aparecer. Se editan a mano con el mouse y se ven prolijas.
- **Flechas libres (modo LIBRE):** se ponen en cualquier lugar del gráfico, sin atarse a un botón (de una casilla a otra, desde afuera hacia un botón, señalando algo). Se arrastran de punta a punta y se les elige la estética. El JSON solo guarda dónde están y cuándo; **Remotion decide después cómo animarlas** (entrar, trazarse, pulsar).
- `extras: []` reservado para decoraciones de Remotion (brillos, trazos). Vacío en el MVP.

### 6b. Flujo propuesto del «viaje» (a probar en la etapa 2; se ajusta con Juan)
Pensado para que sea fácil de editar con el mouse:
1. Cada **paso** es una foto del gráfico. Entre dos pasos hay una **transición** con un interruptor: **Aparece/desaparece** (por defecto) o **Viaja**.
2. Con **Viaja** activado, se ven a la vez el paso anterior (botones tenues) y el siguiente.
3. Herramienta **Viaje**: clic en un botón de origen y clic en su casilla destino. Se crea una **línea recta** entre los dos: ese es el recorrido. Se repite por cada botón que viaje (T, 3, 5…).
4. Los botones que **no** tienen recorrido simplemente desaparecen o aparecen. Así se pueden mezclar: la T viaja y los otros se desvanecen.
5. Cada recorrido es una línea editable como las demás: estética, y un interruptor **«mostrar el trazo»** (se ve la línea mientras el botón viaja, o solo viaja el botón).
6. El botón tiene un tiempo de viaje (duración) y se puede copiar/pegar la transición de un paso a otro para ahorrar tiempo.

## 7. Plantillas por defecto (para probar; Juan las ajusta y guarda)
1. **Acorde abierto** · vertical, 5 casilleros, T naranja, nombre abajo.
2. **Acorde con cejilla** · vertical, cejilla naranja, dedos dentro de los botones.
3. **Tríada con líneas** · botones T·3·5 unidos por líneas formando el triángulo.
4. **Escala estática** · diapasón de 12 trastes, todas las notas en negro, T naranja, números de traste.
5. **Escala por grupos de cuerdas conjuntas** · bandas horizontales (cápsulas) que envuelven cada grupo de 3 cuerdas.
6. **Visualización por tríadas** · tres posiciones de una tríada con colores distintos y líneas entre sus botones.
7. **Tríada que sube por el mástil** · pasos con la T·3·5 deslizándose a la siguiente posición (para probar la animación).
8. **Diapasón limpio** · 12 trastes vacío, para armar desde cero.

## 8. Arquitectura
- **Un módulo de dibujo puro** (canvas, sin DOM ni relojes, como los componentes de `editor/js/bloques.js`): `dibujarMastil(ctx, estado, opciones)`. Lo usan el visor, el editor de IMÁGENES (carruseles) y Remotion. Es la regla "todo se usa para todo".
- Teoría solo de `MOTOR_TEORIA/data` y `APPS/_comun/motor` (copia de solo lectura); `mastil.js` aporta cuentas puras.
- **Carpeta:** `MARKETING/EDITOR_IA/mastil/` (`mastil.html`, `js/`, `datos/`, `CLAUDE.md`) y una línea en `HERRAMIENTAS` de `EDITOR_IA.html`.
- **Visor:** video de fondo + capa dibujada, play/pausa, barra de tiempo, captura de paso con el video pausado, lista de gráficos y pasos, zonas seguras. Interfaz compacta, plana y poco redondeada, como el editor.
- Pruebas automáticas propias (`mastil.html?prueba=todo`) con el Chrome sin ventana, como el editor.

## 9. Formato del JSON (versión 1, borrador)
```json
{
  "version": 1,
  "video": "Los 3 acordes mas importantes.mp4",
  "formato": [1080, 1920],
  "graficos": [
    {
      "id": "g1", "tipo": "diapason",
      "desde": 3.2, "hasta": 14.0,
      "pos": { "ancla": "abajo", "x": 0, "y": 0 },
      "trastes": 12, "orientacion": "h", "numerosTraste": true, "marcasMastil": false,
      "fondo": "transparente",
      "boton": { "forma": "circulo", "contenido": "grado" },
      "texto": [ { "donde": "abajo", "valor": "" } ],
      "pasos": [
        { "t": 3.2, "entrada": "fundido",
          "botones": [ { "id": "b1", "cuerda": 3, "traste": 5, "rol": "T", "forma": "circulo" } ],
          "lineas": [ { "id": "l1", "de": "b1", "a": "b2", "trazo": "solido", "ancho": 4, "color": "#FF7A1A" } ],
          "flechas": [ { "id": "f1", "x1": 100, "y1": 40, "x2": 220, "y2": 120, "trazo": "solido", "ancho": 4, "color": "#FF7A1A" } ] },
        { "t": 6.0, "mov": "viaja",
          "botones": [ { "id": "b1", "cuerda": 3, "traste": 7, "rol": "T" } ],
          "viajes": [ { "boton": "b1", "mostrarTrazo": true, "dur": 0.6 } ] }
      ],
      "extras": []
    }
  ]
}
```
`mov` (por transición): `aparece` (por defecto) | `viaja`. `entrada` de un paso: `fundido` | `zoom` | `uno_a_uno`. Un `viaje` lleva la línea recta de origen a destino. Todas las líneas son rectas; `flechas` son libres y las anima Remotion. Tiempos en segundos del proxy. Las notas no se guardan: se calculan.

## 10. Etapas (cada una con aprobación de Juan)
1. **Dibujo y edición con mouse, sin video:** módulo de dibujo, paleta de herramientas, líneas, texto, trastes, fondo, Ctrl+Z, copiar/pegar, mover, anclas, plantillas. *Aceptación:* armar y guardar las 8 plantillas y exportar PNG.
2. **Pasos y animación:** «aparece/desaparece» y «viaja» con recorrido en línea recta (§6b), flechas libres, líneas que se trazan, reproductor. Es la etapa donde se prueba y ajusta el flujo del viaje con Juan.
3. **Video de fondo y zonas seguras:** reel de `EXPORT/REELS/`, play sincronizado, captura de pasos, varios gráficos por reel, guardar/abrir JSON.
4. **Capa transparente:** `renderanim` + ffmpeg a ProRes 4444; probar en DaVinci con un reel de `EXPORT/`.
5. **Remotion:** lee el JSON y suma `extras`.
6. **Más adelante:** el mismo dibujo como componente fijo en carruseles.

## 11. Reglas aplicables
No tocar `APPS/` ni `DIAGRAMAS_MASTIL` · el editor y sus pruebas (`editor.html?prueba=todo`) no se rompen · primero vista previa, render solo a pedido · textos aprobados por Juan · nada que Juan no pidió · sin sonido.

## 12. Fuera del MVP (por decisión de Juan, 2026-11-03)
Rellenos rápidos con los generadores de Diagramas (todo a mano por ahora), líneas curvas o en codo, carruseles, otras afinaciones/instrumentos, zurdo.
