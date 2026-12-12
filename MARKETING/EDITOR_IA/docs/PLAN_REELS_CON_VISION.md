# Reels con visión: pantalla dividida, manos y recortes que siguen (anotado 2026-11-08)

Pedido de Juan, tomando como referencia unos reels de guitarra de otro creador (imágenes en `refes/jenslarsen*.png`): títulos grandes en cajas de color, **acordes simples arriba**, **pantalla dividida** (gráfico o partitura arriba, primer plano de la mano izquierda en el medio y de la derecha abajo) y animaciones cuando toca. Todo **con la estética de Juan** (sus dos colores: el naranja `#FF7A1A` y la caja oscura; el celeste solo más adelante y para cierto tipo de videos). **No es para esta sesión: queda armado y anotado**; Juan avisa cuándo probar con un reel específico.

## Qué ya está hecho (2026-11-08)
- **Títulos en cajas, subtítulos grandes animados y acciones de video con mano** (editor de IMÁGENES y proyecto de reels): ya se usan en los 6 reels del vivo 2. Ver `BITACORA.md`.
- **Herramientas de visión instaladas** en un entorno aparte (no toca el de Whisper): `C:\Users\dell\tools\vision\` (Python 3.12 + MediaPipe + OpenCV + NumPy; modelos de cara y manos en `models\`). Corre todo en la PC, sin internet.
- **`video/herramientas/analizar_video.py`**: mira el video cuadro a cuadro (8 por segundo), reconoce **cara y manos (izquierda / derecha)**, mide el movimiento de la mano derecha (candidatos a rasgueo) y deja un JSON con **sugerencias**: lugar libre para el título, recortes de 16:9 para cada mano, y si la resolución alcanza. Uso:
  `C:\Users\dell\tools\vision\.venv\Scripts\python.exe video\herramientas\analizar_video.py "CRUDOS\X.mp4" --ini 300 --fin 360`
  Verificado con 30 s del «Curso de Rasgueo» (1280×720): cara 71 %, mano izquierda 83 %, mano derecha 20 % (el rasgueo sale movido: en 4K mejora), en 7 segundos.

## Cuándo aplica (política de resolución, dicha por Juan)
- **Vivos, clases 1 a 1, cohortes y otras grabaciones de pantalla** → siempre en **baja resolución** (640×360 o 1280×720). Ahí **no** se hace pantalla dividida con manos (quedaría blando; muchas ni muestran manos). Se usa el layout de charla/pizarrón: títulos en cajas, subtítulos grandes, zoom suave, CTA.
- **Contenido específico para YouTube y reels especiales** → Juan **graba en HD/4K** (su cámara lo permite) y **avisa** cuáles son reels específicos. Ahí sí: análisis automático y layout dividido.
- Si Juan no avisa, Claude puede **sugerir** por su cuenta: correr el analizador sobre el crudo y proponer «dividido» solo si hay ≥ 60 % de cuadros con las dos manos y resolución ≥ 1280.

## Qué falta construir (cuando Juan avise)
1. **Layout `dividido` en `generar_proyecto.py`**: tres paneles apilados de 1080×~608 en el reel vertical (arriba: acorde o partitura —el Mástil/tarjeta de acordes con la estética de Juan—, en el medio: recorte de la mano izquierda, abajo: recorte de la derecha) con finas barras separadoras. Cada panel es el mismo clip de video con otro recorte (zoom y posición del Inspector); los recortes salen de `recorte_sugerido_*` del analizador.
2. **Recorte que sigue la mano**: los fotogramas clave de posición/zoom se calculan con las posiciones por cuadro del JSON (suavizadas) y se escriben en el clip. Es el «animar cuando muevo la mano».
3. **Cambio automático hablando ↔ tocando**: la ficha ya marca con 🎸 los tramos de guitarra sin voz; ahí entra el layout dividido, y cuando habla vuelve la cara grande con título y subtítulos.
4. **Tarjeta de acordes arriba** con la estética propia (Mástil como gráfico `acorde` del editor, a un tamaño de tarjeta, que cambia de acorde con el audio).
5. **Pulso o resaltado con cada golpe** de la mano derecha (`golpes_mano_derecha_s` del analizador): opcional y experimental.

## Límites honestos
- Cara y manos: confiable a campo abierto; la **mano derecha movida** (rasgueo) y las manos **tapadas por el mango o cruzadas** fallan más.
- **Dedos sueltos / trastes**: aproximado (el mástil tapa los dedos). No se puede saber qué acorde se toca.
- Un recorte de un 16:9 de 720p se agranda ~1,7×: queda algo blando. El otro creador usa 3 cámaras; con una sola cámara en 4K se logra algo parecido.
- Un 9:16 recortado entero de un video 16:9 de 720p queda muy blando: por eso la división en paneles, no un recorte vertical grande.

## Material que SÍ sirve hoy: Armonía Aplicada 100, módulo 1 (medido el 2026-11-08)
- `CRUDOS/ARMONIA APLICADA 100 (2).mp4` está en **1920×1080** (≈9,6 Mb/s): una cámara de frente, con tu cara y las **dos manos siempre a la vista** (tramo de prueba de 60 s: cara 100 %, mano izquierda 93 %, mano derecha 99,6 %, ambas 92,5 %, 8 golpes de la derecha detectados). Es justo el tipo de plano del otro creador.
- Es el candidato natural para la **pantalla dividida** (gráfico arriba, mano izquierda en el medio, mano derecha abajo), los recortes que siguen la mano y los reels de armonía con estilo vistoso. Ya tiene transcripción y ficha en `reels/trabajo/armonia-aplicada-100-2/`.
- Cuando Juan avise qué momentos del módulo 1 quiere en reels: correr `analizar_video.py` sobre el tramo, confirmar que se ven las manos y armar la pieza.
