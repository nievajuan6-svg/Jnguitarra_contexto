# Comunidad, fases 2 a 5: especificación de pantallas (para más adelante)

> **Estado: 🗄️ ARCHIVADO PARA MÁS ADELANTE (09/10/2026).** Nada de esto está implementado. Se escribió a pedido de Juan
> para que el plan de la comunidad **no dependa del prototipo**: las reglas, tablas y tests ya estaban en `docs/comunidad/`,
> pero el detalle de cada pantalla de las fases 2 a 5 solo existía en el código del prototipo (`docs/comunidad/prototipo/`).
> Esto es la transcripción de ese comportamiento. Cuando se retome una fase: leer `ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md` §4, después esto.

**Cómo se usa junto al resto:**
- Qué se decidió y en qué orden: `ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md`.
- Reglas (sanciones, antispam, avisos, "Ver como", borrado de videos): `docs/comunidad/acceso-y-permisos.md` §5–§9.
- Tablas: `docs/comunidad/modelo-de-datos.md` (migraciones 0049 a 0051).
- Tests y criterios de aceptación: `docs/comunidad/pruebas.md`.
- Este documento: **qué se ve en cada pantalla, qué botones hay y qué hace cada uno.**

Lo que en el prototipo era "de mentira" está marcado como **(solo prototipo)** y no se construye.

---

## 0. Marco común del panel de administración (Fases 2–5)

`/comunidad/admin/panel` (solo Juan, `notFound()` para el resto). Una sola pantalla con pestañas, en este orden:
**Espacios · Actividades · Moderación · Antispam · Analytics · Respuestas rápidas.** Espacios ya existe (Fase 1).
- Las pestañas Moderación y Antispam muestran el **número de pendientes** entre paréntesis («Moderación (2)») cuando hay algo esperando decisión.
- Cambiar de pestaña cierra cualquier confirmación abierta y borra la nota temporal.
- Acciones destructivas (bloquear, eliminar actividad, borrar videos): **confirmación en dos pasos** (el botón cambia a «¿Seguro?» y se aprieta de nuevo).
- Cada acción de moderación o de actividades deja una fila en el **registro** (`acceso-y-permisos.md` §5).

---

## 1. Fase 2 — Hoy (`/comunidad/admin/hoy`)

Todo lo que espera una acción de Juan, en una sola pantalla. **Es la única forma de enterarse** (sin mails). El total se muestra como contador en el menú (grupo "Administración").

Secciones, en este orden. Cada una muestra su título con la cantidad («Reportes sin revisar (3)») y, si está vacía, un texto:

| Sección | Cuenta como pendiente | Qué muestra | Acciones | Texto si está vacía |
|---|---|---|---|---|
| Bloqueos preventivos (antispam) | Eventos de antispam sin resolver | Autor + chips de categoría, canal, regla que se activó, el texto como cita | **Liberar** · **Eliminar y silenciar 24 h** · **Bloquear** (dos pasos) | Nada retenido por el antispam. |
| Sanciones con el plazo cumplido | Silencios con plazo vencido que Juan no revisó | Nombre · plazo · motivo | **Levantar** (quita la sanción, avisa a la persona) · **Mantener** (marca revisada, sigue sancionada) | Ninguna sanción para revisar. |
| Reportes sin revisar | Reportes no resueltos | Igual que la tarjeta de reporte de Moderación (§2) | Igual que en Moderación | No hay reportes. |
| Preguntas sin respuesta | Mensaje de otra persona, con `?`, en un canal de charla (no `presentate`, no cohortes archivadas, no el grupo admin), sin eliminar y **sin ningún mensaje de un admin después** en ese canal | «Autor en Espacio › #canal: texto» | **Responder** (lleva al canal) | No hay preguntas esperando. |
| Entregas sin devolución (Fase 4) | Entregas con video y sin devolución | «Alumno · semana N» | **Dar devolución** (lleva al canal de entregas) | No hay entregas pendientes. |
| Personas nuevas para saludar | Mensajes en `#presentate` sin un mensaje de admin después | «Nombre se presentó: texto» | **Saludar** (lleva a `#presentate`) | Nadie nuevo por saludar. |
| Cohortes finalizadas sin archivar | Cohortes en estado `finalizada` | Nombre de la cohorte | **Archivar** (lleva a Panel › Espacios) | No hay cohortes por archivar. |
| Videos con borrado programado (Fase 4, informativa) | No suma al total | «N videos de entregas. Se borran el FECHA» (o «30 días después de terminar la cohorte») | — | — |

El contador total suma todas las secciones **menos** la última (es informativa).

## 2. Fase 2 — Pestaña Moderación

Cuatro tarjetas:
1. **Motivo que se registra:** un desplegable con los motivos (Spam o promoción, Falta de respeto, Contenido inapropiado, Otro). Lo elegido se usa en las sanciones que se apliquen desde esta pestaña. *(El botón «Simular que pasó el plazo» es solo prototipo.)*
2. **Reportes pendientes (N):** una tarjeta por reporte: autor + chips de categoría, canal, texto. Botones: **Eliminar mensaje** (borra, registra, avisa al autor; marca resuelto), **Silenciar autor 24 h** (con el motivo elegido; marca resuelto), **Descartar** (solo marca resuelto). Vacío: «No hay reportes sin revisar.»
3. **Usuarios:** filtro por categoría (Todas, Gratis, Ruta, Cohorte, Suscriptor, Libro). Una fila por persona: nombre + chips de categoría · estado («Activo», «Bloqueado», «Pausa preventiva», «Silenciado · 24 horas (plazo cumplido)») · cantidad de advertencias. Botones: **Advertir** · **Silenciar 24 h** · **Silenciar 7 días** · **Bloquear** (dos pasos) · **Levantar sanción** (solo si tiene una). En la web la lista se pagina y se busca por nombre (el prototipo tenía pocos usuarios).
4. **Registro de moderación:** lista, lo más nuevo arriba: «Acción · usuario» y el motivo. Vacío: «Todavía no hay acciones.»

**Avisos que recibe la persona** (campanita, tipo `moderacion`, todos llevan al canal de reglas):
- Advertencia: «Recibiste una advertencia: {motivo}. Repasá las reglas.»
- Silencio: «Quedaste silenciado {24 horas|7 días}: {motivo}. Podés seguir leyendo; Juan lo revisa cuando termine el plazo.»
- Sanción levantada: «Se levantó tu sanción. Ya podés participar de nuevo.»
- Mensaje eliminado: «Se eliminó un mensaje tuyo por incumplir las reglas.»
- (El bloqueo no manda aviso en el prototipo; **a decidir con Juan** si se agrega.)

**Reportar (alumno):** en cada mensaje ajeno, acción «Reportar». Crea el reporte (canal, autor, texto) y aparece en Hoy y en esta pestaña.

**Vaciar un canal** (desde Espacios): marca todos sus mensajes como eliminados y registra «Chat vaciado · #canal».

## 3. Fase 2 — Pestaña Antispam

Solo frena y avisa; decide Juan. Tres reglas, cada una con su casilla de encendido:

| Regla | Detección | Qué pasa | Aviso al autor |
|---|---|---|---|
| **Enlaces de cuentas gratis** | Texto con `http(s)://`, `www.` o `palabra.(com|net|org|ar)` y la cuenta es **solo** gratis | El mensaje queda **retenido** (lo ven solo su autor, como «En revisión», y Juan, como «Retenido: motivo»). La cuenta **no** se pausa | «Tu mensaje con enlace quedó en revisión. Juan lo va a mirar.» |
| **Muchos mensajes seguidos** | `N` mensajes en 30 s; `N` se elige con un número de 3 a 10 (por defecto 5; fuera de rango se ajusta al límite) | Mensaje retenido **y cuenta en pausa preventiva** | «Pausamos tu cuenta por enviar muchos mensajes seguidos. Juan lo va a revisar.» |
| **El mismo mensaje repetido** | Los últimos 3 mensajes de la persona con el mismo texto | Igual que el anterior | Igual que el anterior |

- Orden de evaluación: enlaces → ráfaga → repetido (gana la primera que se activa).
- Cada caso crea un evento de antispam y una fila de registro «Bloqueo preventivo (antispam)».
- **Liberar:** devuelve el mensaje, quita la pausa preventiva (si era la causa), registra «Antispam: liberado» y avisa: «Juan revisó tu mensaje y está todo bien. Ya podés participar.»
- **Eliminar y silenciar 24 h / Bloquear:** borra el mensaje, aplica la sanción con motivo «Spam o promoción».
- Texto de la tarjeta: «El sistema solo frena y te avisa en "Hoy". Vos decidís si liberar, silenciar o bloquear.» *(La tarjeta «Cómo probarlo» es solo prototipo.)*

## 4. Fase 3 — Actividades

### Lo que ve el alumno
- **Tipos:** Examen (`quiz`), Juego o app (`app`), Video (`video`).
- **Canal de tareas de la cohorte:** arriba, tarjeta «Objetivo de la semana» (texto que carga Juan); abajo, las actividades asignadas a esa cohorte que estén **publicadas**.
- **Biblioteca:** las actividades publicadas marcadas «Biblioteca» (las ve todo miembro).
- **Historial:** las actividades que la persona ya hizo, si siguen publicadas (una despublicada o eliminada desaparece del historial). Vacío: «Todavía no hiciste ninguna actividad. Probá una en la biblioteca.»
- **Tarjeta:** etiqueta del tipo, título, «Hecha N veces · mejor X/Y» si ya la hizo, y botón **Empezar** / **Rehacer** / **Cerrar**.
- **Examen:** cada pregunta con sus opciones como botones; al tocar una, se bloquea esa pregunta, se marca la correcta en verde y la elegida en rojo si falló, y aparece la explicación. Al responder la última se guarda el intento (aciertos / total). **En la web la corrección es del servidor** y la respuesta correcta no llega al navegador antes de contestar (`pruebas.md`).
- **Juego o app:** se abre en un `<iframe sandbox="allow-scripts">` de una **lista de apps permitidas**; la app avisa el resultado con `postMessage({ app, puntaje, total })` y se guarda el intento solo si el mensaje viene de ese iframe y de esa app.
- **Video:** reproductor (Bunny o YouTube) y botón **Marcar como visto** (intento 1/1).

### Pestaña Actividades (Juan)
- **Nueva actividad:** título + tipo + **Crear** (o Enter). Nace en **borrador** y en Biblioteca, y abre el editor.
- **Lista:** una tarjeta por actividad: tipo, «Publicada»/«Borrador», título, dónde aparece («Biblioteca · Tareas de Cohorte X» o «No aparece en ningún lado») y cantidad de intentos. Botones: **Editar** · **Duplicar** (copia en borrador con «(copia)» en el título) · **Publicar**/**Despublicar** (registra) · **Eliminar** (dos pasos; la saca de todas las asignaciones; registra).
- Desde cada tarjeta del alumno, Juan tiene un atajo **Editar**.

### Editor
- Se edita una **copia**: nada cambia hasta **Guardar cambios**; **Descartar** no deja rastro.
- Campos: título, estado (**Borrador (no lo ven los alumnos)** / **Publicada**), «Dónde aparece»: casilla **Biblioteca (la ven todos los miembros)** y una casilla **Tareas de {cohorte}** por cada cohorte no archivada.
- **Examen:** preguntas con flechas para ordenar y **Eliminar pregunta** (si hay más de una); enunciado; 2 a 6 opciones, cada una con un círculo para marcar la correcta y ✕ para quitarla (si hay más de 2); **+ Opción**; explicación que ve el alumno al responder; **+ Agregar pregunta**.
- **Juego o app:** desplegable de apps permitidas. Texto: «Los juegos se eligen de una lista de apps permitidas. Para cambiar el juego en sí se edita su propio código.»
- **Video:** «Enlace o ID del video (Bunny o YouTube)».
- **Validación al guardar** (se muestran todas juntas en «Revisá antes de guardar:»): falta el título · falta el enlace del video · por pregunta: falta el enunciado, necesita al menos 2 opciones con texto, marcá una opción correcta que tenga texto.
- Al guardar: se quitan las opciones vacías reubicando cuál era la correcta, se recorta el título, se actualizan las asignaciones, se registra («Actividad creada»/«Actividad editada») y se muestra: «"Título" guardada (publicada)» o «(borrador: los alumnos todavía no la ven)».

## 5. Fase 4 — Entregas, clases en vivo y material (canales de cohorte)

### Entregas (canal `entregas` de la cohorte)
- **Alumno, para subir** (si puede escribir y la cohorte no terminó): casilla obligatoria «Mi video se borrará 30 días después de terminada la cohorte» y el botón de subir deshabilitado hasta tildarla.
- **Tarjeta de entrega:** video (o «Video de X borrado · queda la devolución»), etiqueta «Se borra el FECHA» / «Se borra 30 días después de terminar la cohorte» / «Conservado con permiso», y la devolución («Juan: …») o «Esperando devolución».
- **Acciones del alumno sobre su video:** **Descargar mi video** (enlace firmado y temporal) · **Borrar mi video** (dos pasos).
- **Acciones de Juan:** **Borrar ahora** (dos pasos) · casilla **Conservar (el alumno dio permiso aparte)** (excluye ese video del borrado) · formulario de devolución: desplegable con las **respuestas rápidas** + **Enviar devolución**, que guarda el texto y avisa al alumno (tipo `devolucion`): «Juan te dio una devolución en tu entrega de la semana N».
- **Barra de Juan:** **Borrar todos los videos de la cohorte** (dos pasos; respeta «Conservar»; registra «Videos borrados · Borrado manual»).
- **Cuando la cohorte termina:** cartel «La cohorte terminó. Los videos se borran el FECHA. Siete días antes cada alumno recibe un aviso en su panel con el botón para descargar el suyo.» Aviso tipo `borrado` al terminar: «Tu cohorte terminó: tus videos se borran el FECHA. Descargá el tuyo antes de esa fecha.» El día del borrado lo hace el **cron diario existente**: borra los no conservados, deja las devoluciones, registra «Borrado automático» y avisa: «Se borraron tus videos de la cohorte. Te quedó la devolución escrita.» *(Los botones «Simular fin de cohorte» y «Simular día del borrado» son solo prototipo.)*

### Clases en vivo y Material (canales de cohorte)
- **Se leen** de lo que Juan ya carga en el panel de cohorte (`cohorte_sesiones`, `cohorte_materiales`); no se cargan dos veces. Texto arriba: «Datos tomados del panel de la cohorte.»
- Clase: etiqueta «Próxima»/«Pasada», título, fecha y botón **Entrar a Meet** (próxima) o **Ver grabación** (pasada). Botón **Abrir en mi panel**.
- Material: etiqueta «material», título, **Abrir**.
- Ojo con la regla del `CLAUDE.md`: **sin links a plataformas externas en el panel**; revisar con Juan cómo se muestra el botón de Meet antes de construir.

## 6. Fase 5 — Analytics y respuestas rápidas

### Pestaña Analytics
- **Selector de ámbito:** Toda la comunidad, cada ruta con comunidad, cada cohorte.
- **Cuatro cifras:** Miembros · Activos en 7 días · Activos en 30 días · Mensajes esta semana.
- **Mensajes por semana:** gráfico de barras de **una sola serie, un solo color**, eje con 0 / mitad / tope, valor encima de cada barra, tooltip al pasar el mouse por toda la franja; botón **Ver tabla** / **Ver gráfico** (tabla Semana / Mensajes). Reusar `GraficoBarras.tsx`.
- **Actividades más hechas:** barras horizontales (etiqueta, barra, valor en color de texto: el color solo marca la barra).
- **Entregas de la cohorte:** A tiempo / Tarde / Sin entregar (barras horizontales).
- **Moderación:** Reportes sin revisar / Mensajes eliminados / Silencios / Bloqueos (contados del registro).
- Datos reales: tablas de la comunidad y `eventos_uso`. Cifras: `AdminStatCard.tsx`.

### Pestaña Respuestas rápidas
- Textos que Juan usa en el chat y al dar devoluciones.
- Cada una se edita en su lugar: mientras hay cambios se lee **«Sin guardar»** y se habilita **Guardar**; **Enter** guarda, **Escape** vuelve al texto guardado. Errores: «No puede quedar vacía», «Ya existe otra igual». Al guardar: «Guardado».
- Flechas para ordenar; **Eliminar** (dos pasos).
- Alta: campo «Texto de la respuesta rápida nueva» + **Agregar** (o Enter); no se agregan vacías ni repetidas.
- En el chat, Juan tiene las respuestas rápidas a mano en el compositor.

---

## 7. Qué se pierde si se borra el prototipo (y qué no)

Con este documento, las reglas de `docs/comunidad/` y los tests de `pruebas.md`, **el comportamiento queda descrito por completo**. Lo único que el texto no reemplaza es la **referencia visual** (cómo se ve cada pantalla). El prototipo está en git: si se borra, se recupera con
`git checkout <commit> -- docs/comunidad/prototipo/` desde cualquier commit anterior al borrado.
