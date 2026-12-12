# Video «La nube del diapasón» — plantilla reutilizable (idea de Juan, 2026-11-15)

**Estado: diseño y guion en borrador. Nada construido ni aprobado.** Textos en tabla para que Juan apruebe antes de armar.

## Idea (de Juan)
Una nube cubre un diapasón. A medida que se aprende, el diapasón se va viendo. En un punto la nube **se queda quieta** con los acordes básicos de siempre: **ahí entra el producto** (primero el libro; después la membresía o su forma de enseñar). Después la animación sigue, se agregan notas de a una y la nube se disipa. Voz en off de Juan y apariciones suyas en cámara con la guitarra. Método: **una nota repartida en todo el diapasón con octavas**, y de a poco más notas.

## Decisiones (2026-11-15)
- Estilo: **papel y acuarela como el libro** (diapasón dibujado, nube de acuarela, flechas naranjas).
- Primera versión: **60–90 s vertical 9:16** (el mismo JSON saldrá en 16:9 después).
- Nota del acto 2: **Do (C)**. Puntos del diapasón **desde `MOTOR/data`**, no escritos a mano.
- Voz: **primero el guion (en tabla, aprobado por Juan), después graba**; Whisper da los tiempos y la animación se ajusta a su voz.
- Cierre sin palabra clave: **link** (sticker en historias, «link en el perfil» en reels, botón en anuncios) con **etiqueta propia por video** para medir.

## Estructura (cada acto es una escena del JSON; solo cambia el acto 4 y el cierre)
| # | Acto | Qué se ve | Cambia por video |
|---|---|---|---|
| 1 | Niebla | Diapasón cubierto por la nube | — |
| 2 | Una nota, todo el mástil | Do iluminado en todas sus octavas; la nube se abre ahí | nota |
| 3 | De a poco | Se suman notas, la nube retrocede un poco | notas |
| 4 | **Se queda quieta** | Nube detenida, acordes de siempre visibles; **entra el producto** | **producto (libro / membresía / método)** |
| 5 | Sigue | Más notas, la nube se disipa hasta ver todo | cantidad |
| 6 | Cierre | Producto, precio o link | link y etiqueta |

## Pendiente
Aprobar el guion (tabla en la conversación) · grabar voz y tomas en cámara · motor: puntos de Do por octavas · diseñar la nube (acuarela con bordes que se disipan) · campos editables en el Studio (esquema zod) · confirmar que el Studio guarda los cambios.
