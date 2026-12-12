# EDITOR_IA — estado

- **Etapa:** en uso (uso diario de Juan)
- **Última actualización:** 2026-11-21 (estrategia en 3 categorías; calendario 23–29/11 y vivo 3 rearmados, reels sin CTA; ver BITACORA)
- **Bitácora:** `BITACORA.md` (lo nuevo arriba). Resumen largo de la sesión grande: `docs/RESUMEN_SESION_2026-11-06.md`.

## Qué es
El sistema de contenido de Juan: GUION, VIDEOS (editor de video + Mástil), IMÁGENES, reels, Remotion y fondos. Cómo está hecho y sus reglas: `CLAUDE.md`.

## Lo abierto ahora
| Frente | Etapa | Dónde |
|---|---|---|
| **YouTube «Chacarera trunca» (10/12): batería completa entregada** | Subtítulos, 52 animaciones, texto de YouTube, 2 portadas, 2 flyers, 2 carruseles, 3 shorts en un solo archivo y reels en Guion. **Juan:** probar en DaVinci `SOLO-ANIMACIONES.fcpxml` y el de los shorts, renderizar, publicar y confirmar los acordes Mi, Si7 y Fa♯7 | `docs/FLUJO_YOUTUBE_COMPLETO.md` |
| **CALENDARIO (antes Publicar), fase 1 hecha 16/11/2026** | Un solo calendario con **vista semanal con horas (por defecto) y mensual**, filtros y colores por tipo (publicar celeste/verde, grabación naranja, edición violeta, membresía magenta, otros gris), tareas con tiempo estimado y real, y calendario hipotético 16–29/11 cargado. **Reiniciar `INICIAR_EDITOR.bat` para verlo.** **Fase 2 hecha (16/11): Google Calendar solo lectura** (filtros «Google · Juan» y «Google · Luisina», otro color y opacidad; falta `GOOGLE_ICAL_URL_LUISINA` en `METRICAS/.env`). **Fase 3 hecha: el calendario de la membresía vive acá** (campo «En la comunidad» + Meet + video en cada tarea; botón ⬇ Exportar → Importar en la web); `TECNOLOGIA/CALENDARIO_LOCAL` se eliminó. Falta que Juan cargue sus vivos y pruebe de punta a punta. Antes, «Publicar»: en uso: 12 reels cargados (4 CHACARERA, 8 REGALO), uno por día desde el 13/11; subidos por el panel el 04 y el 05. **Botón SINCRONIZAR (16/11)**: marca lo que ya salió por otro lado (reiniciar el servidor para usarlo) | `publicar/CLAUDE.md` |
| **Semana de reels, grabar de una tirada (16/11/2026)** | Plantilla y guion «Semana 23–29 nov» dentro de GUION (Plantillas de fábrica). **Borrador: Juan aprueba textos y CTA**; falta su ejemplo real del jueves y un testimonio para el carrusel del miércoles. Plan de la membresía: `MARKETING/docs/Membresia-90-Dias.pdf` | `guion/CLAUDE.md` |
| **MÉTRICAS (MVP, 16/11/2026)** | Pestaña nueva: 5 números, alcance, reels IG+FB, edad y recorrido semanal (barras y líneas; la web se carga a mano). **Google Analytics ya enlazado por API (16/11, visitas automáticas y orígenes).** Falta mudar `METRICAS/` dentro de EDITOR_IA. **Reiniciar `INICIAR_EDITOR.bat`** | `metricas/CLAUDE.md` |
| **Calendario: subir foto, carrusel e historia (hecho 18/11/2026)** | Botón «Nueva publicación» + SUBIR → CONFIRMAR en Instagram y Facebook, igual que los reels. **Probada de verdad solo la historia de imagen en Instagram** (con el flyer VIVO); el resto sin probar en real: ajustar sobre la marcha. Historias sin texto ni sticker de link; falta historia con video. **Reiniciar `INICIAR_EDITOR.bat`** | `publicar/CLAUDE.md` |
| Editor de video (`edicion/`) | En uso: construido el 06 y 07/11; el export a DaVinci quedó confirmado por Juan | `edicion/CLAUDE.md` |
| Módulo 2 de Armonía (6 guiones v2 + plantilla) | v2 hecha con las correcciones de Juan, espera su revisión | `guion/armonia-m2/PLAN_M2.md` |
| **Venta del libro (19/11): TERMINADO, 5 historias exportadas** | Juan sacó la historia 4. Historias en `EXPORT/HISTORIAS VENTA LIBRO/` (las sube él desde el celular con stickers); capas y animaciones para DaVinci en `EXPORT/DAVINCI/VENTA LIBRO COMPLETO/remotion/`. Subtítulos reubicados con Whisper (texto de Juan intacto), Montserrat, zonas seguras. **Próxima tirada:** 4-5 ganchos de prueba + «ESCRIBÍ LIBRO» (cambia lo del 18/11) y repetir el flujo | `../REMOTION_STUDIO/CLAUDE.md`, `BITACORA.md` |
| Videos de venta e intros → **REMOTION_STUDIO** (15/11) | `LineaVentaLibro` (Studio, video unido en un solo mp4) + `herramientas/render_venta_libro.sh` / `render_subtitulos.sh` (a pedido). Flujo reutilizable para la próxima secuencia | `../REMOTION_STUDIO/CLAUDE.md`, `docs/PLAN_VIDEOS_VENTA_E_INTROS.md` |
| Tramo del Mástil con Remotion | Prompt listo para otra sesión | `docs/PROMPT_REMOTION_MASTIL.md` |
| Voz y temas (GUION que aprende) | Espera a Juan | `guion/voz/TEMAS_Y_DUDAS.md` §5 |

## Próximo paso concreto
- **Juan (2026-11-08, noche):** abrir el editor (Ctrl+F5 si lo tenías abierto) y revisar `VIVO 2 REELS`, `VIVO 2 LARGOS`, `ARMONIA M1 REELS` y `ARMONIA 01`: todo es JSON editable (sin PNG hasta Exportar). Probar el botón de reel vertical del Visor, el panel Componentes («＋» agregar, «⇄» reemplazar) y exportar un reel para ver si DaVinci toma las animaciones de las imágenes. **Flujo para un video nuevo, sin tocar código: `docs/FLUJO_VIDEO_NUEVO.md`.**
- **Juan:** abrir el editor (`INICIAR_EDITOR.bat`) → Archivo > Abrir → **`VIVO 2 REELS`** (6 reels verticales en fila, con marcadores y flechas ◀ ▶) y **`VIVO 2 LARGOS`** (`COMUNIDAD VIVO 2` + `_YOUTUBE`). Al abrirlos, los componentes se dibujan solos (unos segundos). Ajustar textos en el Inspector > Componente, mirar el zoom suave, los marcadores amarillos «B/N» (tres frases propuestas) y exportar. Probar si el flujo es más sólido que el anterior.
- **Novedad:** los reels del vivo 2 ya tienen títulos en cajas de color que entran por los costados, (2026-11-08, tarde) **se quitó el canal V5 de subtítulos-imagen** (334 PNG que Juan no pidió y no podía editar): los subtítulos de `VIVO 2 REELS` son solo el canal ST1, editable (respaldo del proyecto anterior en la carpeta temporal de la sesión; los PNG viejos siguen en `CRUDOS/VIVO 2 REELS/graficos/subtitulo-video-*.png`, sin usar). **No volver a generar subtítulos como imágenes sin que Juan lo pida.** Visión (cara y manos) instalada: `docs/PLAN_REELS_CON_VISION.md` (la pantalla dividida está anotada para cuando Juan avise un reel específico en HD/4K).
- **Reels de muestra del módulo 1 de Armonía (14), listos para abrir:** editor → Archivo > Abrir → **`ARMONIA M1 REELS`**. Flujo nuevo y repetible (`/reels-curso`, `docs/FLUJO_REELS_DE_CURSO.md`): nada de YouTube del curso, solo reels de muestra para la membresía. Juan: ajustar, revisar la lista «Para revisar» de subtítulos (`reels/trabajo/armonia-aplicada-100-2/propuesta-armonia-m1-reels.md`), aprobar las descripciones (`descripciones-m1.md`) y el CTA. Piezas `reel-m1-01…14` en `METRICAS/campanas/armonia.md`.
- **Claude, después:** transiciones de marca para reels, plantilla de YouTube (lower third, cartel de capítulo), actualizar la transcripción de MOTOR cuando Juan categorice las temáticas.
- Pruebas hechas el 2026-11-08 desde la ubicación nueva: editor de video 295 (1 falla vieja: el `.fcpxml` real de Armonía apunta a `05_EDITOR_IA`; se arregla reenlazando en DaVinci), editor de imágenes 549/0, Mástil 239/0.

## Espera a Juan
- **Libro:** la canción del antes/después, la palabra clave del CTA, el nombre de la carpeta en `CRUDOS/` y qué ganchos y cierres probar.
- **Videos de venta:** las decisiones del §12 del plan.
- **Voz:** confirmar sus temas fuertes y las dudas.
- **Decisiones chicas:** la lista de tamaños del menú Exportar de IMÁGENES; dónde van los gráficos de guitarra en los carruseles; si se regenera el `notes.json` del generador viejo.
- **Después de la mudanza:** actualizar el acceso directo del escritorio a `EDITOR_IA.html` y volver a enlazar los medios en DaVinci.
- **Limpieza:** borrar a mano la copia liviana `edicion/_datos/cache/*.mp4` al terminar un proyecto.
