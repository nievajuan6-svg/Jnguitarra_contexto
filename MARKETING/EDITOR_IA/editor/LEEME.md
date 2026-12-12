# EDITOR IA — guía para Juan

Tu editor de piezas gráficas, hecho a medida: **siempre el mismo estilo**, con tus propios componentes. Carruseles, flyers, miniaturas de YouTube, portadas de cursos y de libro, imagen para compartir el link. Escribís los textos, elegís foto, movés lo que quieras y exportás.

**Se abre con doble clic en `ABRIR_EDITOR.bat`** (o `editor.html` en Chrome). No necesita internet ni instalar nada. Tus fotos no se suben a ningún lado.

---

## 1. Mapa de la pantalla

```
┌ JNG  Proyecto │ TAMAÑO ▾  [A][B] │ [◩ Zonas seguras ▾]        PLANTILLAS Elegir ▾  Abrir  Guardar  [Exportar ▾] ┐
├────────────┬────────────────────────────────────────┬───────────────────────────────────┤
│ LÁMINAS |  │                                        │ CONTENIDO | LÁMINA | MEDIOS | PROYECTO │
│ BIBLIOTECA │            la pieza (centro)           │  ＋ Componente ▾                    │
│ (fijo)     │       tocá o arrastrá lo que quieras   │  lista de componentes (acordeón)   │
│ miniaturas │                                        │                                    │
├────────────┴────────────────────────────────────────┴───────────────────────────────────┤
│ Lámina 1 de 7 · 1080×1350            [Ver en todos los tamaños]            ← → cambian    │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Barra de arriba
- **TAMAÑO:** las medidas de la pieza. *Instagram:* carrusel 4:5, cuadrado 1:1, historia/reel 9:16 · *YouTube:* miniatura 16:9 · *Web y cursos:* portada de curso 16:9, portada de libro, imagen para compartir el link (1200×630).
- **A / B:** los dos estilos, con las mismas funciones y las mismas láminas. **A** es oscuro: negro y naranja, tarjetas redondeadas. **B** es **minimal**: la misma familia oscura pero más suave y sin adornos: fondo liso, **sin bordes**, tarjetas y cajas translúcidas, letras más finas, cabecera y pie discretos, y **casi nada de naranja** (solo lo que resaltás y detalles chicos). Con foto de fondo usa una sombra oscura suave (sin velo blanco). Cambiás de uno a otro y todo se redibuja.
- **◩ Zonas seguras** (botón rojo): dibuja encima de la imagen lo que tapa la app (Reels, Shorts, historias, cuadrícula del perfil 3:4, reloj de YouTube). **Solo en pantalla: no sale en el PNG.** Las medidas son las que se usan comúnmente; cada app puede cambiarlas un poco.
- **PLANTILLAS ▸ Elegir:** proyectos armados, por categoría. Cargar una **reemplaza el proyecto actual** (te pregunta antes).
- **Abrir / Guardar:** guardar baja un archivo `.json` con todo (incluidas tus fotos agregadas); abrir lo carga de nuevo.
- **Exportar ▾:** *Lámina actual · PNG*, *Todas las láminas · ZIP*, y tildes para sumar **otros tamaños** (cada uno en su carpeta dentro del ZIP) e **incluir los dos estilos**.

### Columna izquierda (ancho fijo)
Dos pestañas: **Láminas** y **Biblioteca**. Las pestañas y la barra de herramientas quedan fijas; solo la lista se desplaza.
- **Láminas:** miniaturas del proyecto. Iconos: ＋ agregar lámina (menú por categoría con buscador), ↑ ↓ mover, duplicar, 🔖 guardar en la Biblioteca, ✕ borrar.
- **Biblioteca:** ver más abajo.

### Columna derecha (4 pestañas)
- **Contenido:** los componentes de la lámina, en acordeón (uno abierto a la vez).
- **Lámina:** ubicación del contenido, pie de esa lámina, ajuste automático y foto de fondo.
- **Medios:** tus 47 fotos (con buscador), subir fotos o gráficos, fotogramas de video.
- **Proyecto:** textos que se repiten en todas las láminas, posición de la cabecera y pie por defecto.

---

## 2. Componentes (＋ Componente ▾)
Agrupados por categoría: **Texto** (Titular, Texto, Etiqueta) · **Datos** (Lista, Tarjetas, Compases, Cuadro de información) · **Imagen** (Foto, Imagen o gráfico) · **Acción** (Palabra clave CTA, Pastilla de la web) · **Diseño** (Espacio).

Cada componente, en su fila, tiene: **👁 ocultar** (no se borra), ↑ ↓ ordenar, duplicar y ✕ quitar. Al abrirlo ves sus campos y además:
- **Ancho y posición** (todo el ancho, 85 %, 70 %… a izquierda, centro o derecha).
- **Mover ↔ ↕** y **Volver a su lugar**.
- **Sombra detrás del texto** (automática, sin, suave, media, fuerte) para leer sobre una foto sin tapar tu cara.

**Truco de texto:** lo que escribas entre `*asteriscos*` sale resaltado en naranja (`Los 3 acordes *más importantes*`).

### Tocar y arrastrar en la imagen
- **Tocá un componente** (o la cabecera) y se abre su editor a la derecha, con el cursor listo para escribir.
- **Arrastralo** para moverlo donde quede mejor. **Cada tamaño recuerda su propia posición**, así moverlo en la historia no desarma el carrusel.
- **Tocá la foto de fondo** y se abren sus controles; **arrastrala** para reencuadrar.

### Ajuste automático y tope mínimo
Si el contenido no entra, el editor **achica solo** lo necesario (letras, tarjetas, fotos, compases). Hay un **tope mínimo**: el título no baja de ~60 px y los textos de ~34 px (en 1080 de ancho), para que nada quede ilegible. Si ni así entra, no se achica más: sacá o movés algo. El ajuste se puede apagar por lámina (pestaña Lámina). La barra de abajo avisa "ajustado automáticamente al N %".

---

## 3. Fotos e imágenes
- **Medios → "Usar la foto como":** *Fondo de la lámina* o *Foto del componente*. Se elige solo según lo que tengas abierto; la foto en uso se marca en naranja. Tocás una miniatura y listo.
- **Fondo de la lámina:** si el tamaño es apaisado (miniatura, portada) la foto cubre todo con la sombra a la izquierda; si es vertical, va entera abajo. Al poner un fondo, la foto del componente se **oculta sola** (con el ojo la volvés a mostrar).
- **Sombreado de la foto de fondo** (pestaña Lámina): desde arriba, abajo, izquierda, derecha, pareja o sin sombreado; intensidad, alcance y color.
- **AJUSTAR / RELLENAR** (en Foto, en Imagen y en el fondo): **AJUSTAR** muestra la imagen completa y el recuadro toma su forma (horizontal o vertical); **RELLENAR** llena el recuadro y podés hacer zoom y moverla.
- **Mejorar imagen** (3 filtros): *Mejorar (automático)*, *Cálido naranja*, *Cine oscuro*. **Todas las imágenes traen puesto "Mejorar (automático)" por defecto** (fotos, fondos e imágenes o gráficos); si alguna no te gusta, elegí **Sin filtro** en su campo "Mejorar imagen" (o en la pestaña Lámina para el fondo). En los proyectos que ya tenías se activó una sola vez; después se respeta lo que elijas. Funcionan en Chrome y Edge.
- **Imagen o gráfico:** para diagramas y gráficos de tus apps. **Los PNG con fondo transparente se respetan.** Subilos en Medios → "＋ Agregar fotos o gráficos de mi PC". El recuadro detrás es opcional.
- **Fotogramas de un video:** Medios → "Elegir video…", buscás el momento y "Usar este fotograma".
- **Tus 47 fotos** ya están cargadas con título y etiquetas (catálogo: `fotos/CATALOGO_FOTOS.md`).

---

## 4. Pie y cabecera
- **Cabecera** (logo JNG + nombre): arrastrala; vale para todas las láminas. Posición y texto en la pestaña **Proyecto**.
- **Pie por lámina** (pestaña Lámina → "Pie de esta lámina"): activás o quitás **contador, usuario, web y DESLIZA →**; se acomodan solos (1 ítem a un costado, 2 uno a cada lado, 3 con uno al centro, 4 con usuario y web juntos en el medio). **Igual en todas** copia la selección; **Volver a automático** la deshace.
- Los textos (usuario, web, "DESLIZA") se escriben en **Proyecto**. Al escribir la web por primera vez se activa sola en todas las láminas. **DESLIZA → sale en todas menos en la última.**

---

## 5. Biblioteca de láminas
Guardá las láminas que te gustaron para reutilizarlas.
- **Guardar:** pestaña Biblioteca → **＋ Guardar la lámina actual** (o el icono 🔖). Recuerda **cómo la usaste**: tamaño, estilo, textos del pie y una miniatura tal cual se veía.
- **Navegar:** buscás por nombre y filtrás por tamaño.
- **Reutilizar:** **＋** la agrega a tu proyecto, después de la lámina actual (se reacomoda al tamaño actual). **Abrir** la abre como proyecto nuevo con su tamaño y estilo originales.
- **Administrar:** lápiz o doble clic en el nombre para renombrar, ✕ para quitar. **Exportar / Importar** para llevarlas a otra computadora.
- Las fotos que subiste desde tu PC viajan con la lámina.
- ⚠ Se guarda **en este navegador**: si borrás los datos del navegador, se pierde. Usá **Exportar** de vez en cuando.

---

## 6. Plantillas
| Categoría | Plantillas |
|---|---|
| **Carruseles de Instagram** | *Tríadas y blues* (7 láminas) · *Foto completa y texto encima* (5) · *Borrador: Empieza a improvisar con tríadas* (8) |
| **Flyers** | *Curso gratis* (para escribir encima) |
| **Portadas y miniaturas** | *Portada de curso* · *Miniatura de YouTube* · *Imagen para compartir el link* · *Portada de libro* |
| **Proyecto vacío** | *En blanco* |

**Láminas sueltas** (＋ en la columna izquierda): por tipo, **foto completa y texto encima** (títulos, tarjetas, lista, información, compases, cierre) y las láminas armadas de cada carrusel.

Los textos son **borradores**: cambialos como quieras. Nada se publica solo.

---

## 7. Guardar tu trabajo
- **Se guarda solo** en este navegador cada vez que cambiás algo.
- **Guardar** (arriba) baja un `.json` con todo; movelo a la carpeta `proyectos/`. Después lo abrís con **Abrir**. Los proyectos de versiones anteriores se completan solos al abrirlos.
- **Deshacer y rehacer:** **Ctrl + Z** deshace y **Ctrl + Y** (o Ctrl + Mayús + Z) rehace, hasta 100 pasos. Sirve para recuperar algo que borraste sin querer: una lámina, un componente, un texto, un cambio de tamaño o de estilo, una posición. Dentro de un campo de texto, Ctrl + Z deshace lo que estás escribiendo en ese campo. **No** deshace lo que quitás de la Biblioteca (ahí te pregunta antes), ni las fotos que subiste (esas quedan disponibles).
- **Otros atajos:** flechas ← → para pasar de lámina (fuera de los campos de texto); **Esc** cierra los menús.

---

## 8. Si algo no anda
- Corré **`ACTUALIZAR_RECURSOS.bat`** después de agregar fotos nuevas a `fotos/` o de corregir `catalogo.json`.
- Si ves "No pude guardar": el navegador se quedó sin espacio; usá **Guardar** (archivo) y **Exportar** la biblioteca.
- Los filtros de imagen necesitan Chrome o Edge.
- Claude puede revisar todo el editor con una batería automática (`editor.html?prueba=todo`, hoy 461 comprobaciones sin fallas).

## 9. Ideas pendientes
Están en **`IDEAS_FUNCIONES.md`** (investigación de marketing): revisión antes de exportar, variantes A/B de miniatura, palabra clave distinta por pieza, plantilla de testimonios y de inscripciones, exportar sin fondo, **modo animación híbrido** (reels, cursos y DaVinci), calendario de contenido. Pedile a Claude la que quieras.

## Carpetas
| Carpeta | Qué hay |
|---|---|
| `editor.html`, `css/`, `js/` | El editor |
| `datos/` | Fuentes y fotos empaquetadas (se generan solas; no editar) |
| `fotos/` | Tus fotos y `catalogo.json` (títulos y etiquetas, **podés corregirlos**) |
| `fuentes/` | Montserrat (títulos). Calibri es la de tu PC |
| `proyectos/` | Tus proyectos guardados (.json) |
| `herramientas/` | Scripts que arman los datos |
| `marketing/` | Copia de tus referencias (miniaturas y flyers). **Los PNG originales no se modifican** |
| `IDEAS_FUNCIONES.md` | Ideas para seguir creciendo |
