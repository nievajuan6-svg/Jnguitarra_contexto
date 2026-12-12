# Ideas de funciones para el editor (editor/) (investigación del 2026-11-01)

Pensado para un docente de guitarra que **vende cursos online en su propia plataforma** y publica en Instagram y YouTube.
**Estado al 2026-11-01** (tras pedirlo Juan): ✔ hecho = *Convertir a otro formato* (idea 1: cambiar de tamaño reacomoda solo, posiciones por tamaño, "Ver en todos los tamaños" y ZIP en varios tamaños), *Guías de zona segura* (idea 2: botón rojo arriba) y el **tope mínimo de texto** en lugar de aviso (idea 3, Juan prefirió tope a aviso). También se hicieron **deshacer/rehacer**, Biblioteca, mover componentes, sombras y filtros de imagen, que no estaban en esta lista. **Pendiente = el resto** (ideas 4 a 14). No se agrega nada sin su OK.

## Qué dice la investigación (con cautela)
Casi todas las fuentes son blogs de empresas de herramientas; las cifras se contradicen entre sí. Sirven como **dirección**, no como números para citar.

| Tema | Lo que se repite en las fuentes | Qué significa para el editor |
|---|---|---|
| Carrusel vs reel | Los carruseles consiguen más **guardados**; los reels más **alcance** (y a veces más comentarios y compartidos). | Un mismo tema conviene hacerlo en **los dos formatos**: el reel trae gente nueva, el carrusel hace que te guarden. |
| Miniaturas de YouTube | Rostro visible, alto contraste, **pocas palabras** (regla práctica: menos de 6) y fondo que se despegue del resto del feed. YouTube tiene "Probar y comparar" para testear variantes. | Poder armar **2–3 variantes** de una miniatura rápido y no tapar la cara. |
| Material gratis para captar mails | Los recursos de aprendizaje (mini-cursos) son de los que mejor convierten (MailerLite: ~27 % en su análisis de 41.000 formularios). | Ya tenés el mini-curso REGALO: las piezas deberían empujar siempre a esa palabra clave. |
| Reutilizar un video | Un video → carrusel de ~7 láminas (desde la transcripción) + mail + reels. Máximo ~9 palabras por tarjeta. Revisar antes de publicar: subtítulos, zonas seguras, que cada pieza se entienda sola. | Convertir una pieza a otros formatos y una **lista de revisión** antes de exportar. |

## Funciones sugeridas, de mayor a menor valor para tu trabajo

### Nivel 1 — encajan directo con lo que ya hay
1. **Convertir a otro formato.** Armás un carrusel 4:5 y con un botón lo pasás a cuadrado, historia o miniatura con el mismo contenido, reacomodado solo (ya existe el ajuste automático). Ahorra rehacer todo por plataforma.
2. **Guías de zona segura.** Un interruptor que muestra qué tapa la interfaz de Instagram en historias y reels, y el reloj de duración de YouTube en la esquina de la miniatura. Evita que un texto importante quede escondido.
3. **Revisión antes de exportar.** Aviso automático: texto muy chico, demasiadas palabras en una lámina (más de ~9 por tarjeta), poco contraste, foto sin elegir, pie vacío.
4. **Variantes A/B de miniatura.** Una hoja con 2–3 versiones (otro título, otra foto, estilo A y B) para elegir y probar con "Probar y comparar" de YouTube.
5. **Exportar los textos de la pieza** en un `.txt` (como ya hacen los reels): textos de cada lámina para pegar de descripción y como texto alternativo de las imágenes.

### Nivel 2 — suman al negocio de cursos
6. **Palabra clave distinta por pieza** (REGALO-01, REGALO-02…) y una planilla simple para anotar cuál trae más gente. Es la forma barata de saber qué contenido vende.
7. **Plantilla de prueba social**: tarjeta de testimonio (tu web ya usa 1200×628). Los testimonios son contenido que convence, y solo cambia el texto.
8. **Plantilla "Inscripciones abiertas / cohorte"**: fecha, cupos, enlace. Solo texto editable que escribís vos; no se inventan precios ni fechas.
9. **Portadas de módulos y certificado de curso** con la misma estética (tamaños de tu plataforma).
10. **Banco de textos propios**: CTA, ganchos y firmas que usás seguido, para insertarlos con un clic (como Mi biblioteca, pero de frases).

### Nivel 3 — más grandes
11. **Exportar sin fondo** (solo los componentes) para ponerlos encima de un video en DaVinci.
12. **Modo animación híbrido** → **ya planificado y aprobado:** `docs/PLAN_REMOTION.md` (motor compartido con el editor, panel de animaciones, regla "todo componente del editor es animable", diagramas de acordes y diapasón de 12/24 trastes, biblioteca de favoritos y más usados).
13. **Calendario de contenido**: lista de piezas por video con estado (borrador, lista, publicada).
14. **Más estilos** (por ejemplo uno por curso) usando los mismos componentes.

## Recomendación
Empezar por **1, 2 y 3**: son lo que más tiempo ahorra a quien publica varias piezas por semana y no necesitan nada externo. Después **4** (miniaturas) y **6** (medir qué trae gente).

## Fuentes consultadas
- Leads y mini-cursos: MailerLite, "best lead magnet statistics" (https://www.mailerlite.com/blog/best-lead-magnet-statistics); LearnyBox, "Email Marketing for Course Creators" (https://learnybox.com/en/blog/email-marketing-for-course-creators)
- Carrusel vs reel: Social Insider, "Instagram Engagement Report" (https://www.socialinsider.io/social-media-benchmarks/instagram-engagement-report); Metricool, "2026 Instagram Study" (https://metricool.com/instagram-research-study/); Hootsuite, "experiment carousels vs reels" (https://blog.hootsuite.com/experiment-carousels-vs-reels/)
- Miniaturas: vidIQ, "YouTube Thumbnail Design Tips" (https://vidiq.com/blog/post/youtube-thumbnail-design-tips/); thumbnailtest.com, "7 Best Practices" (https://thumbnailtest.com/guides/best-practices-youtube-thumbnail/)
- Reutilización: Quso, "AI content system for coaches" (https://quso.ai/blog/ai-content-system-for-coaches); 310 Creative, "Content Repurposing Strategies for Educational Materials" (https://www.310creative.com/blog/content-repurposing-strategies)
