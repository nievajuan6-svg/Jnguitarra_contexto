# Plan: Extractor de cifrados (detector de armonía)

Versión 0.1 · 12/10/2026 · Borrador para ajustar.
Convención: **[Verificado]** = respaldado por fuente citada al final. **[Propuesta]** = criterio técnico mío, sin probar. **[Pendiente]** = falta un dato o una decisión tuya.

---

## 1. Objetivo

Un detector local que toma PDF o imágenes de partituras con cifrados (Real Book y similares, obras clásicas de autores argentinos, canciones) y produce un JSON con la armonía y la estructura: cifrados, compases, renglones, barras, repeticiones y encabezado. Solo detecta. El render, la edición y los usos posteriores se hacen en la web existente y en otras apps, que consumen ese JSON.

**Alcance:** solo armonía. No se detecta melodía ni notación.
**Escala esperada:** 2000 partituras o más, procesadas por etapas (libros de 20 a 100 páginas, o PDFs sueltos).
**Entorno:** 100 % local. Lenovo ThinkPad, i5, 16 GB de RAM, poco almacenamiento. **[Pendiente]** confirmar si tiene GPU dedicada.
**Uso:** personal y de la escuela, citando siempre autor y fuente. No es consejo legal; si el uso cambia (venta, distribución), conviene consultar a un profesional.

## 2. Qué existe hoy (investigación)

- **[Verificado]** Una tesis de UCF (2023) señala que solo dos trabajos previos de OMR prestaron atención a los cifrados. Aporta un dataset de cifrados impresos de cinco documentos tipo real book y una reconstrucción de la forma desde la imagen.
- **[Verificado]** Un paper de 2025 (ISMIR/arXiv) afirma que, hasta donde saben sus autores, ningún sistema OMR existente incluye cifrados. Señala que la mayoría de sus errores están en los cifrados y que una misma armonía se escribe de varias formas (maj7/Δ7; "-", "m", "mi", "min"). Trata partituras manuscritas.
- **[Verificado]** Soundslice (comercial, cerrado) detecta nombres de acordes (los asume sobre el pentagrama), barras, barras dobles, repeticiones, finales alternativos, saltos de renglón, armadura y compás. No detecta título ni compositor, texto como nombres de sección, saltos D.S./Coda, ni conserva la tipografía original. Su ayuda indica que no funciona aún con música manuscrita. Hace preguntas al usuario cuando duda. Exporta a MusicXML.
- **[Verificado]** Audiveris (código abierto, Java) combina OCR externo para textos, plantillas y redes neuronales, y trae un editor de correcciones porque sus autores consideran inalcanzable el 100 % en muchos casos. **[Pendiente]** No encontré documentado que reconozca cifrados.
- **[Verificado]** oemer y homr (código abierto) convierten fotos de partituras a MusicXML. Homr se centra en altura y ritmo. No encontré soporte de cifrados en ninguno.
- **[Verificado]** Verovio renderiza MEI a SVG en JavaScript con fuentes SMuFL intercambiables. Petaluma es una fuente SMuFL manuscrita al estilo de los copistas del Real Book de Sher. No se usa en este plan porque tu web ya tiene su render; queda como referencia.
- **No encontré** una herramienta que vaya de un escaneo de Real Book a un JSON de armonía con revisión asistida, ni la investigué dentro de iReal Pro, ChordPro, Tesseract sobre cifrados ni modelos de visión multimodales. **[Pendiente]** medirlos en la Fase 0/1.

Conclusión **[Propuesta]**: el hueco existe y el problema es más acotado que el OMR completo, porque se omite el reconocimiento de notas.

## 3. Principios de diseño [Propuesta]

1. **Solo detecta.** Salida única: JSON.
2. **Todo elemento detectado lleva su recuadro en la imagen original y un nivel de confianza.** Es lo que permite revisar rápido.
3. **La tonalidad nunca corrige lo leído.** Solo marca "revisar" los acordes improbables, porque hay compositores que no respetan las reglas.
4. **Equivalencias normalizadas, texto original conservado.** El JSON guarda la lectura cruda y la forma canónica (ver §6).
5. **La revisión agrupa símbolos parecidos.** Corregir un intruso en una grilla de 40 "b9" corrige todos de una vez.
6. **Cada corrección humana se guarda como dato de entrenamiento.**
7. **Un paso por vez, con métricas.** No se avanza de fase sin medir contra la referencia.

## 4. Arquitectura [Propuesta]

Pipeline por página, cada etapa con salida inspeccionable en disco:

1. **Entrada:** PDF a imágenes por página (una por vez, por el almacenamiento), enderezado y limpieza.
2. **Estructura:** renglones, barras de compás, barras dobles, casillas 1./2. y repeticiones; posición de cada compás.
3. **Cifrados:** localizar cada cifrado, asignarlo a su compás por posición horizontal y segmentarlo en piezas (raíz, alteración, calidad, extensiones, bajo).
4. **Reconocimiento:** leer cada pieza con un clasificador (ver §7).
5. **Encabezado:** título, autor, estilo/tempo, tonalidad, procedencia.
6. **Validación teórica no destructiva:** marcar acordes improbables, sin modificarlos.
7. **JSON de salida** con recuadros y confianza.
8. **Revisor local** (ver §9), que cierra el ciclo y alimenta el aprendizaje.

## 5. Contrato JSON [Pendiente]

Se parte del formato que ya usa tu web (entra y sale JSON) y se le agregan campos opcionales. Tu JSON admite campos extra, por lo que el detector no rompe la web.

Campos a agregar **[Propuesta]**, nombres provisorios:

- Por elemento: `bbox` (recuadro en la imagen), `conf` (confianza), `raw` (lectura cruda), `needs_review`.
- Por página: `source` (libro, archivo), `page`, `image_ref`.
- Por obra: `author_as_read` y `title_as_read` (texto leído sin asignar rol; el rol lo confirmás vos). Mercer y Kosma aparecen en tus dos imágenes de Autumn Leaves con rol distinto; el detector no debería decidirlo.
- Procedencia: referencias que citás.

**Pendiente:** pasarme un JSON real de tu web (Autumn Leaves) y los archivos que renderizan el SVG, para fijar los nombres reales.

## 6. Normalización de cifrados [Propuesta]

- Mayor séptima: se guarda como `Maj7` y se muestra `△7`/`Maj7`. Nunca `+7`.
- Equivalencias frecuentes a canonizar: m / - / mi / min; maj7 / Δ7; b5 / ø según contexto. **[Pendiente]** tu tabla exacta de equivalencias y tu gramática de salida.
- Acordes con bajo (C/E) y alteraciones (b9, #11, b13) se guardan como piezas separadas.

## 7. Cómo leer los cifrados: decisión abierta

Opciones, para decidir con datos tras la Fase 1:

1. **Geometría clásica más clasificador chico de piezas.** El alfabeto de un cifrado es reducido. Rápido, transparente, corre en CPU. Necesita datos etiquetados (Fase 0).
2. **Motor OCR estándar como línea base.** Lo más rápido de probar; no verifiqué su precisión con cifrado manuscrito.
3. **Modelo de visión local.** Más flexible; en un i5 de 16 GB y, probablemente, sin GPU dedicada, puede ser lento para cientos de páginas. Hay que medir.

**Propuesta:** medir 2 y 3 sobre las páginas de referencia; la opción 1 es el destino final y las otras, línea base y respaldo.

## 8. Fases

**Fase 0. Referencia (manual).** Cargar a mano 3 páginas en tu web y exportar el JSON como respuesta correcta. Candidatas: una limpia, Autumn Leaves del Real Book (ya trae casillas y repeticiones) y una mal escaneada. Las dos imágenes de Autumn Leaves que pasaste no son un par para comparar: están en tonalidades y formas distintas (la del Real Book lleva un sostenido en la armadura; la otra está en Sol menor).

**Fase 1. Estructura.** Imágenes, renglones, barras y compases, con recuadro y confianza. Se mide acierto de compases.

**Fase 2. Cifrados.** Localizar, asignar a compás, leer por piezas. Casillas y repeticiones entran acá porque Autumn Leaves las necesita. **[Pendiente]** si prefieres moverlas a la Fase 4.

**Fase 3. Revisor local.** Grilla de recortes parecidos, comparación recorte contra lectura, confirmar y exportar. Guarda correcciones como datos de aprendizaje.

**Fase 4. Símbolos adicionales y lotes grandes.** Fine, D.C./D.S./Coda, N.C., secciones, estilo/tempo y las marcas pequeñas del Real Book cuyo significado no pude determinar.

**MVP:** 1 a 3 partituras en un mismo PDF funcionando excelente; luego un libro de 10 hojas.

## 9. Revisor [Propuesta]

- Página local independiente en el navegador (reutilizable luego dentro de tu web, ya que el contrato es el JSON).
- Primero lo de baja confianza; recortes agrupados por similitud; recorte original al lado de la lectura; confirmar o corregir por grupo.
- Cuando se corrige un grupo, se reentrena o ajusta el clasificador con esas etiquetas.

## 10. Métricas de éxito

**[Pendiente]** umbrales. Se fijan después de medir la línea base en las Fases 1–2:
- Acierto de compases y de cifrados completos contra la referencia manual.
- Tiempo de revisión por página (el factor decisivo que mencionaste).
- Tasa de elementos marcados "revisar" frente a errores reales.

Cuentas orientativas **[Propuesta]**: a 2 minutos de revisión por partitura, 2000 partituras son unas 67 horas; a 10 minutos, unas 330.

## 11. Cuidados del equipo [Propuesta]

- Procesar una página por vez; guardar recortes chicos en lugar de imágenes completas; conservar los PDF originales aparte.
- Registrar libro, página y autor en cada resultado.

## 12. Pendientes de tu lado

1. JSON de ejemplo de tu web y archivos de render.
2. GPU: ¿hay una dedicada o solo gráficos integrados? (Administrador de tareas, pestaña Rendimiento).
3. Tabla de equivalencias de cifrados y tu gramática.
4. Si casillas y repeticiones van en la Fase 2 o en la 4.
5. Las 3 páginas de referencia y su transcripción manual.
6. Composición del lote: cuántos escaneos manuscritos, cuántos impresos limpios, cuántos de autores argentinos, y si traen pentagrama con barras o letra con cifrados sin compases (cambia el método de la Fase 1).
7. Tiempo de revisión tolerable por partitura.
8. Significado de las marcas pequeñas sobre el final de los renglones del Real Book.

## 13. Fuentes

- Janmohamed, N. A. (2023). *Musical Form Reconstruction in Printed and Handwritten Lead Sheets via Optical Recognition of Chord Symbols*. UCF. https://stars.library.ucf.edu/honorstheses/1462/
- Martinez-Sevilla et al. (2025). *Optical Music Recognition of Jazz Lead Sheets*. https://arxiv.org/html/2509.05329v1
- Soundslice, notaciones soportadas en PDF: https://www.soundslice.com/help/en/creating/pdf-import/294/supported-notations/
- Soundslice, importación de PDF y fotos: https://www.soundslice.com/help/en/creating/pdf-import/
- Audiveris: https://www.linuxlinks.com/audiveris-optical-music-recognition/ y https://github.com/Audiveris/audiveris
- homr: https://github.com/liebharc/homr · oemer: https://pypi.org/project/oemer/
- Verovio: https://music-encoding.org/tools/verovio
- Fuentes SMuFL (Petaluma): https://www.smufl.org/fonts/
