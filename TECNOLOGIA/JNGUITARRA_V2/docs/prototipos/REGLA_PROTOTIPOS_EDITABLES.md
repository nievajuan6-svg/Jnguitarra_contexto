# Regla: todo prototipo HTML lleva modo EDITAR

**Pedido de Juan (2026-11-09).** Cada prototipo de landing (y de otras pantallas) se arma con un sistema para que Juan edite los textos él mismo, sin pasar por Claude en cada iteración. Ahorra tiempo y tokens. Esta regla vale para todo lo nuevo de esta carpeta.

## Qué es
Un archivo `.html` que se abre con doble clic. Arriba a la derecha tiene un botón **EDITAR**. Al tocarlo, cualquier texto se puede escribir encima. Con **GUARDAR** el cambio queda escrito en el mismo archivo. Después Juan le avisa a Claude, que lo revisa.

## Qué tiene que tener cada prototipo
1. **Botón EDITAR** fijo arriba a la derecha (`#ed-ui`) y, ya adentro, un panel con: GUARDAR, «Resaltar en naranja», «Descargar copia» y «Salir de editar».
2. **Los textos que cambian por variante van en un JSON** dentro del mismo archivo (`<script type="application/json" id="datos">`). El modo editar los modifica y GUARDAR los vuelve a escribir ahí. Los textos fijos se guardan directo en el HTML.
3. **GUARDAR escribe el mismo archivo** con `showSaveFilePicker` (Chrome y Edge: Juan elige el archivo y confirma «reemplazar»). Si el navegador no lo permite, **«Descargar copia»** baja el archivo y Juan lo reemplaza a mano.
4. **El archivo guardado sale limpio:** sin marcas de edición (`contenteditable`), sin las clases de animación ya activadas, y con lo que arma el JavaScript (por ejemplo el mapa) vacío para que se regenere al abrir.
5. **Aviso al salir con cambios sin guardar** (`beforeunload`).
   **Guardado a prueba de fallas (27/11/2026, Juan perdió una tanda de ediciones):** (a) cada edición se guarda sola como **borrador** en el navegador y la página ofrece «Recuperar borrador» al volver a abrirla; (b) al tocar EDITAR se dice si este navegador puede reemplazar el archivo directo (Chrome y Edge sí; Firefox, Brave y los visores incrustados no); (c) el resultado de GUARDAR se muestra en un cartel grande, verde si guardó y rojo si no, con el motivo; (d) si no puede escribir el archivo, baja una copia y deja un enlace «tocá acá» por si el navegador bloquea la descarga. **Se prueba GUARDAR de punta a punta antes de entregar** (con un selector de archivo simulado), no solo el modo editar.
6. **Todo texto que sea parte de la landing se puede editar.** `data-ui` se usa solo para los controles del prototipo (barra de puertas, botón EDITAR, notas del final). Un botón o una barra que se vea en la página real **no** lleva `data-ui`. (Pasó con la barra fija del celular: quedó fuera y Juan no pudo cambiar «Sumarme».) Si se agrega un tipo de texto nuevo, se suma su selector a la lista `SEL` del modo editar.
7. **Dentro del modo editar** los links no navegan, los desplegables quedan abiertos y las animaciones de entrada se muestran ya terminadas.

**Dónde copiar el sistema:** el prototipo de referencia es `landing-ruta-unificada.html`. Sus tres partes están marcadas: el CSS `/* MODO EDITAR (solo del prototipo) */`, el HTML `<div id="ed-ui">` y el JavaScript `/* ================= MODO EDITAR ================= */` (incluye `serializar()`).

## Reglas de diseño (también de esta carpeta)
- **Sin emojis.** Íconos propios en un sprite SVG (el de `landing-ruta-unificada.html` se puede reusar y ampliar).
- **Forma de la marca:** botones, pastillas, tarjetas y cajas con `--radio-firma` y `--radio-firma-sm` de `src/estilos/tokens.css` (una esquina casi recta). Nada de pastillas ovaladas.
- **Animaciones** con `prefers-reduced-motion` respetado. La entrada al ver es la de `RevelarAlEntrar`.
- **Los textos son borrador.** Lo que escribe Claude son ejemplos para que Juan cambie; lo marca como tal.
- **Una sola plantilla** para variantes (por ejemplo las «puertas» de una landing). Cambia solo lo que tiene que cambiar.
- **Datos de ejemplo marcados como ejemplo** (números, nombres de módulos, precios `$ —`). Nunca se inventa algo que parezca real.
- **Cada botón o link** que pase a la web se mide con `data-analitica` (`docs/reglas/metricas.md`).

## Nombres y quién es la fuente de verdad
- `<nombre>.html` es la versión que arma Claude.
- `<nombre>-juan.html` es la copia que edita Juan. **Esa copia manda**: Claude no la pisa ni la rehace.
- Antes de modificar un prototipo que Juan ya editó, Claude parte de la copia `-juan`, nunca de su propia versión anterior.

## Qué hace Claude cuando Juan avisa que guardó
1. Compara los **textos visibles** de `<nombre>.html` contra `<nombre>-juan.html` y los datos del JSON.
2. Entrega **una sola revisión** con: ortografía, tildes y voseo; frases que prometen algo; contradicciones entre partes; y lo que falta decidir antes de pasar a código.
3. **No corrige** los textos de Juan por su cuenta: propone en tabla y espera su OK.
4. Antes de dar un prototipo por terminado lo abre en el navegador de prueba (skill `browser-automation`): sin errores de consola, sin scroll horizontal, y probando el modo editar de punta a punta.

## Cuando se pasa a la web
- Los textos finales salen de la copia `-juan`.
- Se respetan las reglas de `CLAUDE.md` de este proyecto: copy de venta lo escribe Juan, links medidos, y pagos, mails y login solo con pedido explícito.
- El prototipo se queda en esta carpeta como referencia.
