# Lo aprendido de las métricas — guía para el próximo contenido y la próxima toma
estado: vigente · actualizado: 2026-12-01 · Para Claude. Se lee antes de crear contenido y antes de pedir o tomar métricas. Los números salen de `LINEA_DE_BASE_2026-12-01.md`, `datos/ga4/` y `datos/informe_m_tricas_youtube_studio_noviembre_2026.md`.

## 1. Cómo tomar métricas la próxima vez (aceitar el proceso)

| Fuente | Qué hacer | No hacer |
|---|---|---|
| **Google Analytics** | **Ya está enlazado y funciona** (cuenta de servicio con rol Lector, clave en `ga-clave.json`, `GA4_PROPERTY_ID` en `.env`). Correr `python -I scripts/ga4_descargar.py --dias 30` desde `METRICAS/`. Si falla, `--diagnostico`. | No preguntarle a Juan «¿tenés Analytics enlazado?» ni pedirle capturas. El 01/12 se dudó y estaba todo hecho; solo faltaba el script. |
| **Panel de la web** | Juan exporta «Métricas» (`datos/metricas-panel-AAAA-MM-DD.md`). Tiene nombres y mails: **no commitear**, no copiar a archivos que van a git. | No tomar como error los «error de clave» ni los clics `auth/confirm` (el login ya está resuelto). |
| **Tiendup** | Correr `VER_VENTAS_TIENDUP.bat` o `tiendup_ventas.py`. Las ventas del libro viven ahí. | El panel de la web **no ve** las ventas de Tiendup (tabla `ventas` vacía): «0 ventas» en el panel no significa 0 libros vendidos. |
| **YouTube Studio** | Juan saca capturas y se las pasa a Gemini (hay informe en `datos/`). Verificar las cifras clave en Studio: Gemini puede mezclar períodos (ej.: duración media 6:24 no cuadra con 264 h ÷ 3.924 vistas ≈ 4 min). Usar totales, no promedios sueltos. | No tomar «+65 años» ni otros datos de demografía como verdad hasta ver país y edad exacta. |
| **Meta / Instagram** | Seguir `FLUJO_MEDICION_HISTORIAS.md` y `meta_descargar.py`. | Instagram queda subcontado en GA: muchos clics entran como «directo». |

Cada toma: guardar copia fechada (`datos/ga4/historial/AAAA-MM-DD/`) y comparar contra la línea de base. Marcar cada dato **confirmado** o **a comprobar**.

### Pendientes de medición (para que la próxima toma sea mejor)
1. **Registrar `etiqueta` como dimensión personalizada en GA4** (lo hace Juan en Administrar → Definiciones personalizadas). Sin eso no se ve qué botón tocan.
2. **Marca propia por video** en el link de la descripción de YouTube (hoy todos dicen `curso-1`, no se sabe de qué video viene el clic).
3. Las visitas propias de Juan cuentan en GA y no se pueden excluir: con números chicos, restar mentalmente.
4. Sacar de YouTube Studio: **Audiencia → Geografía** y **Edad exacta** (la membresía con débito automático es solo Argentina).

## 2. Qué aprendimos (con números del 03–30/11 y últimos 30 días de GA)

| # | Hallazgo | Dato | Qué hacer con eso |
|---|---|---|---|
| 1 | YouTube depende de **un solo video** | «Cómo rasguear Chacarera»: 85,7 % de las vistas (3.362 de 3.924) y 61 de los 69 suscriptores nuevos | Repetir lo que tiene ese video (tema práctico, folklore, largo) y no depender de él |
| 2 | El canal **trae mucha gente y casi nadie pasa a la web** | 3.924 vistas contra 13 visitas web desde YouTube (8 personas) → menos del 0,5 % | Link a la web arriba de la descripción, comentario fijado y decirlo en voz alta en el video |
| 3 | YouTube trae más visitas a la web que Instagram, pero la diferencia es chica | YouTube 13 visitas / 8 personas; Instagram 7 / 7; Facebook 7 / 7 | No concluir «YouTube gana»: con estos números un cambio de 2 personas da vuelta el orden |
| 4 | Lo que más trae no son las redes | Directo 67 visitas (23 personas), mails de Redactar 18, Google 11 | El **mail a la lista** rinde más que cualquier red: cuidar la lista |
| 5 | El algoritmo empuja, la gente no busca | Exploración 49,6 % + sugeridos 33,7 %; búsqueda solo 6,7 % | Miniatura y título pesan más que el SEO |
| 6 | Audiencia **92 % nueva, 0 % habitual** | Nadie vuelve todavía | Serie/ruta con invitación a ver el siguiente (REPERTORIO), pantalla final y lista de reproducción |
| 7 | Otros videos tienen **buen CTR pero pocas impresiones** | Jangadero arreglo simple 9,7 %; Birritmia 1ra parte 8,9 %; Piedra y Camino 8,7 % (promedio del canal 4,9 %) | Candidatos a empujar; Jangadero encaja con la palabra clave y el curso gratis |
| 8 | Buena retención al inicio | 67–70 % siguen a los 30 s | El comienzo funciona; el problema es qué pasa después del video |
| 9 | Los tibios son pocos y son el punto fuerte | 16 personas (3 calientes que ya compraron el libro + 13 tibios); 55 solo dejaron mail; 89 cuentas gratis | Trabajar a esas personas con mail y campanita antes que buscar más tráfico |
| 10 | Ventas del libro ya existen | 11 pedidos en Tiendup desde agosto; 1 en los últimos 30 días | La membresía todavía no vendió: el foco sigue siendo la primera venta |

## 3. Cómo actuar en la próxima creación de contenido

1. **Todo video nuevo de YouTube** sale con: link a la web en la primera línea de la descripción **con marca propia del video**, comentario fijado, frase hablada «el curso gratis está en mi web, link en la descripción» y pantalla final al siguiente video.
2. **Palabras clave en cada pieza** (LIBRO, MEMBRESIA, JANGADERO; ver `proyecto-oferta-diciembre-libro-membresia-3m` en la memoria): una por pieza, no tres.
3. **Jangadero y el curso REPERTORIO** son el puente: YouTube → canción base gratis → libro + 3 meses.
4. **Ganchos curiosos, no de dolor** (regla del `CLAUDE.md` raíz); el público de YouTube parece de mayor edad (a comprobar): lenguaje claro, ritmo calmo.
5. Antes de proponer una pieza: mirar `datos/ga4/` y esta tabla; decir qué dato la respalda y si es **confirmado** o **a comprobar**.
6. Nada se publica sin OK de Juan; las ofertas (precios) son pruebas para ver si hacen clic, no precios probados.

## 4. Errores que no repetir (de esta sesión)
- Contar «tibios» con visitas a `/auth/confirm`: daba 19; los reales son 16.
- Decir «0 ventas del libro» mirando solo el panel: Tiendup tenía 11.
- Proponer un cartel fijo en la web: Juan ya había decidido (30/10) no usar banners fijos; se usa la campanita y Redactar con canal «Ambos».
- Regenerar `MAPA.html` mientras Juan editaba el kanban: avisar siempre antes.
