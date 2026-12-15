# bitacora.md — registro de cambios

**Qué es esto:** el registro vigente de cambios relevantes para el código futuro.
Las entradas se agregan arriba, con fecha, qué cambió y el porqué cuando no sea
obvio. El detalle largo de una decisión se documenta en el archivo correspondiente
y se referencia desde acá.

**Cómo se agrega una entrada:** insertar la entrada más nueva justo después de
esta introducción y de la línea separadora.

**Dónde está lo viejo:** hasta el 15/10/2026 → `ARCHIVO/JNGUITARRA_V2/docs/archivo/bitacora-2026-10.md`; septiembre → `ARCHIVO/JNGUITARRA_V2/docs/archivo/bitacora-2026-09.md`.
**Lo que queda por hacer:** `docs/pendientes.md`.

**Política de archivo:** al cerrar cada quincena, mover las entradas a
`ARCHIVO/JNGUITARRA_V2/docs/archivo/bitacora-AAAA-MM.md`. `ARCHIVO/JNGUITARRA_V2/docs/archivo/` conserva la historia y no se
lee en el trabajo diario salvo para investigar una decisión anterior.

## 15/12/2026 — La landing de cada cohorte se arma desde COHORTES (migración 0140) + vitrina `/cursos/cohortes`

Pedido de Juan («que se modifique la landing con los nuevos datos desde COHORTES»; cambió el nombre, la portada y el video de la cohorte y la landing seguía igual: los textos vivían en `contenido/ritmosfolk-landing.ts` y la cohorte estaba en `cerrada`). **Qué cambió:** (1) `0140_cohorte_landing.sql`: diez columnas de texto opcionales `landing_*` en `cohortes` (etiqueta, título con `**acento**`, subtítulo, duración, video de Bunny, qué se ve, para quién, qué incluye, FAQ, testimonios) — la corre Juan a mano. (2) `/admin/cohortes/[id]` → Ajustes: tarjeta «Landing de la cohorte» (`PanelLanding`, `datos/cohortesLanding.ts`, solo admin); se sacó de «Datos» el desplegable de la escalera de valor (sigue en Configuración → Productos; `escalera_items` intacta) y los rótulos dicen «Cantidad de clases» y qué hace «Estado». (3) `/cursos/ritmosfolk` y su `/inscripcion` leen esos textos (`proximoGrupo(producto, { conLanding: true })` → `datos/landingPublica.ts`, consulta aparte y tolerante: sin la migración o ante cualquier falla, la landing queda como siempre). Con landing cargada la página muestra SOLO lo cargado (no el texto del curso de 8 semanas); la portada va en lugar del bombo; el video se firma por número de cohorte (`enlaceVideoCohorte`, el id sale de la base, nunca del navegador). (4) `/cursos/cohortes`: vitrina con portada, título, fecha y sello Abierta/Cerrada; entrada «Cohortes» en el menú de Cursos (se sacaron «Curso rasgueo en vivo» y «Curso EGC en vivo»).
**Zona crítica:** `PaginaInscripcion`, `PagoInscripcion`, Mercado Pago, `obtenerCohorteAbierta` y las inscripciones NO se tocaron; solo cambia el texto de arriba de `/cursos/ritmosfolk/inscripcion`. Sigue pendiente: cuotas por cohorte (el pago ofrece 1 o 2 cuotas según `RITMOSFOLK_CUOTAS_CANTIDAD`, fijo en código) y la landing por número `/cursos/cohortes/[id]`.

Ampliación del mismo día (misma migración 0140, aún sin correr): (1) **Cómo se cobra**: en «Landing de la cohorte» se elige «En la web: Mercado Pago y PayPal» o «Tiendup (link externo)»; con link, el botón de la landing lleva ahí y no se muestran cuotas ni la nota de Mercado Pago (`landing_boton_url`, `landing_boton_texto`; el link pasa por `normalizarEnlaceWeb`). (2) **Grupos de 1 día, 2 días o largos**: «Generar sesiones» en «Clases» elige «Una por semana» o «Días seguidos» (`fechasDeSesiones(..., pasoDias)`). (3) **Acceso a las clases grabadas por cohorte**: `cohortes.acceso_dias` (vacío = sin límite, como siempre); `puedeVerCohorte` y la descarga (`descargaClase`) lo hacen cumplir en el servidor (`accesoCumplido`, tolerante a falta de migración). Zona de pagos/inscripciones sin tocar. Pendiente: que una venta de Tiendup cree la inscripción sola (hoy `webhooks/tiendup-sale` solo crea la tarea para invitar a mano).

**Tiendup → acceso automático (zona crítica: cuentas, inscripciones y mails; pedido explícito de Juan).** `webhooks/tiendup-sale` ahora, además de la tarea y la venta, llama a `datos/ventaTiendupCohorte.ts` (`inscribirCompradorTiendup`): busca la cohorte por el NOMBRE del producto de Tiendup, solo entre las que tienen link de compra cargado (0140) y no están finalizadas (`dominio/cohortes/ventaTiendup.ts`, sin coincidencia única no inscribe a nadie y queda la tarea); crea la cuenta con `otorgarAccesoPorEmail`, inscribe confirmada (nota «Compra en Tiendup»), manda `enviarMailConfirmacion` y, si la cuenta ya estaba activa, `enviarAccesoCurso` (con cuenta nueva sale al completar los datos, como en Mercado Pago). Idempotente (un aviso repetido no duplica ni reenvía) y nunca lanza. No se tocó el cobro de Mercado Pago ni su webhook. **Limpieza de código (pedido de Juan):** se borraron ~120 funciones, constantes y tipos exportados que nadie usaba (ni en producción ni, salvo los que solo ejercitaban los tests, en pruebas) y las pruebas que solo los ejercitaban; también los imports que quedaron sin uso. No se tocó `datos/mercadopago.ts` (`firmaValida` solo la usan los tests: se deja hasta revisarla aparte).

**Una página de venta por cohorte (`/cursos/cohortes/[id]`, pedido de Juan: «una web nueva cada vez, bonita y compacta, con el formato de las anteriores»).** Mismo molde y estilos que `/cursos/ritmosfolk`, armada solo con lo cargado en «Landing de la cohorte» (lo vacío no se dibuja). El botón sale de `botonDeCohorte` (`dominio/cohortes/vitrina.ts`, con tests): solo vende si la cohorte está «Abierta» y tiene lugar; con link de Tiendup va ahí; un curso con pago en la web (EGC/Ritmos) va a su pantalla de pago de siempre; si no, lista de espera. La vitrina `/cursos/cohortes` lleva a esa página si la cohorte tiene landing cargada o no es de un curso con landing a mano; EGC y Ritmos viejos siguen a la suya. Se sacó el desplegable «Curso» (`SelectorCurso`, borrado) del panel y de «Nueva cohorte»: las cohortes nuevas nacen con `producto = 'cohorte'` y no pisan la «próxima fecha» de EGC ni de Ritmos. Cobro de Mercado Pago y `PaginaInscripcion` sin tocar. Pendiente: pasar la cohorte 5 a `producto = 'cohorte'` en la base (la herramienta de consulta es de solo lectura) y migrar los datos de EGC/Ritmos a la página nueva.

## 15/12/2026 — Test de nivel publicado en `/test-de-nivel` (antes «Desafío de nivel»)

Pedido de Juan. Página pública `/test-de-nivel` (`/desafio` redirige con la query); el test va en `public/juegos/test-de-nivel/` (publicado desde `APPS/Juegos/desafio-nivel-v2`) y `DESAFIO_PUBLICADO = true`. `PuenteDesafioNivel` le da al test la configuración pública de Supabase y la sesión (si la hay) y mide a Google Analytics; el test guarda su uso con o sin cuenta en `desafio_sesion/_evento/_resultado` (migración `0139_desafio_anonimo`, corrida). Aparece en el menú Herramientas, en `/apps`, en `/regalo` y en el panel; Marketing → Mis botones tiene «El test de nivel» y hay 6 links medidos. Métricas → EdTech → «Test de nivel» suma la tabla «¿Lo usan?» (`datos/edtech/usoTest.ts`). Sin fila en la tabla `apps`: no hay nada que proteger.

## 08/12/2026 — Planes de 3 meses y 1 año: quedan como compradores del libro (zona de pagos, sin publicar)

Pedido de Juan: que reciban las actualizaciones del libro. `pedidosConfirmar.ts` marca `compro_libro` al confirmar un plan con libro (no en modo prueba); no cambia cobro, acceso ni mail. Los 2 miembros anteriores se marcan a mano con SQL. Efecto: también cuentan como compradores del libro en la comunidad y en Métricas.

## 08/12/2026 — Marketing → Mails: botón «Enviar» en cada mail (sin publicar)

Pedido de Juan: enviar desde ahí y ver a quiénes. «Enviar» abre la pantalla Enviar con el texto, la lista abierta y la confirmación de siempre. Tibios = la lista que ya estaba armada (MAPA_V2, 01/12), guardada en `admin_preferencias.tibios_lista` (`datos/tibios.ts`; 2 = quienes ya recibieron el primero). Se sacó el grupo WhatsApp de la lista. Un mail con variables de automático no se puede mandar a mano. Sin probar en pantalla.

## 08/12/2026 — Recorrido antes de crear la cuenta y de pagar (sin publicar)

Pedido de Juan: saber por dónde entró y qué botón tocó quien compra. El navegador lo anota (`Recorrido.tsx`, sin llamadas) y viaja solo con el registro y el pago; tabla `recorridos` (migración 0126, falta correrla). Se ve en Personas → «Ver su recorrido» y en el aviso de venta. Se anota sin depender del aviso de cookies: revisar el texto de privacidad. Sin probar en pantalla.

## 08/12/2026 — Personas: filtro y etiqueta MIEMBRO; la cuenta de quien pagó ya no dice «Cuenta gratuita»

Primera venta de la membresía. La membresía no cambia el `role`: el cartel ahora mira la suscripción activa (`categoriaDe`). En Personas: número «MIEMBROS» arriba, filtro primero en «Tiene» y fila resaltada. Sin probar en pantalla.

## 05/12/2026 — Mi panel: respuestas guardadas en el navegador (menos consultas a Vercel)

Pedido de Juan: que entrar al panel, recargar o volver desde otra pantalla no le pregunte a Vercel cada vez.
- **`useAccionConCache`** (`componentesmapa/tipos/`): igual que `useAccion` pero guarda la última respuesta en `sessionStorage` (muere al cerrar la pestaña; la clave lleva el id del usuario, así que otra cuenta nunca lee lo de la anterior). Se usa en las cajas de `ProgresoWidgets`: progreso 5 min, práctica 5, acceso 2 (por si recién compró), muro 10, orden guardado del panel 30 (se reescribe al instante cuando la persona lo cambia). Triadfall ya iba directo a Supabase.
- `LandingCurso` borra lo guardado al completar una clase (`borrarCachePanel`) para que el avance se vea al volver.
- Pasado el plazo, o al cerrar la pestaña, vuelve a preguntar. Sin tocar seguridad ni la base. Sin medir el ahorro real. Prueba: `useAccionConCache.test.ts` (clave por usuario, borrado). Regenerado `mapa-web.generado.json` (la prueba del mapa estaba roja).

## 05/12/2026 — Calendario de la comunidad: agregar, corregir y sacar fechas desde la web (ÁREA: calendario, admin)

Pedido de Juan: armar el evento en la PC, bajar el archivo e importarlo era incómodo y, si fallaba la PC, se perdían los vivos de la web.
- **Botón «+ Fecha»** (solo admin, en `/comunidad/calendario`, `GestionFechas`): tarjeta que se despliega debajo del botón, con el estilo de la ficha de EDITOR_IA (fondo oscuro, etiquetas arriba, botón grande, tacho con «¿SEGURO?»). Campos: título, día, hora (opcional), categoría Gratis/Membresía (dos botones), link de Meet y link del video (YouTube o ID de Bunny, que se guarda como `bunny:<id>`). Sin lista de fechas: para corregir o borrar se toca el día y en su ventana, «Editar» (`VentanaEvento` → evento `editar-fecha`).
- **Un color por categoría** (`COLOR_POR_ACCESO`: verde gratis, ámbar membresía, los de las etiquetas del calendario): manda sobre el color que traía cada fecha de la PC (que era el del tipo de tarea) y sobre el violeta que usaban las nuevas.
- **Franja de Mi panel:** un miembro ve el próximo vivo de cualquier categoría, el resto el gratis (`proximoVivoDelPanel`, `leerVivoDelPanel`); «Avisarme de los vivos» solo en los gratis. Antes mostraba solo los gratis.
- **Mismo almacenamiento de siempre** (archivo `publico.json` del bucket `calendario`, sin migración ni tabla nueva): `dominio/calendario/fechasEditables.ts` (puro, con prueba) arma el archivo nuevo y lo revisa con `validarArchivoComunidad`; `modificarArchivoComunidad` (`datos/calendarioComunidad.ts`) parte de lo último guardado, NO de la copia de 5 minutos. Acciones `guardarFechaComunidad` / `borrarFechaComunidad` detrás de `exigirAdmin()`.
- Una fecha nueva dura 60 min; al corregir se conservan duración y color. Consumo: igual que el «Importar» o menos (un dato chico en vez de un archivo); la lectura del calendario sigue guardada 5 minutos.
- **«Importar» eliminado (pedido de Juan, mismo día):** se sacaron el botón, `ImportarCalendario.tsx` y la acción `importarCalendarioComunidad` (reemplazaba todo el calendario y habría pisado lo cargado en la web). El calendario se maneja solo desde «+ Fecha».
- **Pruebas:** `fechasEditables.test.ts` (8), typecheck limpio. Sin probar en pantalla ni contra el bucket real. 3 rojas de analítica ajenas.

## 05/12/2026 — Mi panel: franja del próximo vivo + «Avisarme de los vivos» (ÁREA CRÍTICA: contactos)

Pedido de Juan: el link del vivo se manda solo a quien lo pidió (no a todos: gasta el cupo de 90 mails) y hacía falta un camino simple para sumar gente a esa lista. Los recordatorios automáticos del vivo se descartan (no se construyen).
- **Franja arriba de Mi panel** (`FranjaVivo`): título y día/hora del próximo vivo gratis, botón «Agregar a mi calendario» (link sin sala) y botón «Avisarme de los vivos». Sin vivo cargado no dibuja nada. Sin textos explicativos (pedido de Juan).
- **`acciones/vivoPanel.ts` → `anotarmeAlVivo`:** el mail sale de la sesión; `registrarContacto` (fuente `vivo`, suscripción lista de espera, igual que `/vivo`) + `anotarInteres('vivo')`. Queda en «Interesados · Vivo gratis». No manda ningún mail. `tieneInteres` (`interesesContacto.ts`) se consulta SOLO al tocar el botón (evita repetir el alta); al entrar al panel no se consulta nada: el «✓ Anotado» se recuerda en el navegador (localStorage). La copia guardada del calendario pasó de 5 min a 24 h (se renueva al instante al guardar una fecha, `revalidateTag`).
- **Medición:** `panel_vivo_agendar`, `panel_vivo_avisarme`.
- **Pruebas:** typecheck limpio. Sin probar en pantalla ni con una cuenta real. 3 pruebas de analítica rojas que no son de este cambio (etiquetas `home_*` y una de origen).

## 04/12/2026 — Mini-curso /regalo: el final lleva a la membresía (reutiliza «Lo próximo»)

Pedido de Juan: el último video y el cierre de las 72 h llevaban al curso EGC (apagado). **Sin migración.**
- `leerOfertaMembresiaParaRegalo()` (`datos/mapa/siguientePaso.ts`) resuelve el destino fijo `membresia` con las reglas de siempre (solo prendida, tres precios; `null` si no se ofrece).
- Al terminar el **último video** sale sobre el reproductor el mismo cartel de La Flor Azul (`CartelSiguiente`, etiquetas `regalo_membresia_visto|ir|seguir`). El pie «Conocé el curso EGC» pasa a «Conocé la membresía» (`regalo_paso_N_ver_membresia`); sin oferta queda el de EGC.
- **Cierre de 72 h:** se mantiene «Crear mi cuenta gratis» y el botón EGC se reemplaza por el cartel (`regalo_cierre_ver_membresia`).
- Etiquetas humanas sumadas. tsc y eslint limpios; los 4 tests de analítica que ya fallaban siguen igual. **Sin probar en pantalla.**

## 04/12/2026 — Marketing → «Mails»: una sola pantalla y un solo interruptor por grupo (ÁREA CRÍTICA: mail)

Pedido de Juan: había dos pantallas (Automatizaciones y Mails) y dos llaves por mail (la automatización y la casilla «Borrador»); «que quede solo MAILS, solo encendida y apagada, y dentro editar cada uno». **Sin migración ni tablas nuevas.**
- **`PanelMails.tsx` (nuevo)** reemplaza a `ListaAutomatizaciones.tsx` y `AdminPlantillas.tsx` (borrados): una lista de grupos, cada uno con Encendida / Apagada; tocar el nombre despliega sus mails y tocar un mail abre el editor. Los grupos que se mandan a mano (tibios, libro, base, WhatsApp) dicen «A mano» y no tienen interruptor. Las descripciones largas se reemplazaron por una línea.
- **Reglas (`dominio/marketing/panelMails.ts`, puro, con prueba):** encendido = llave prendida (si el grupo la tiene) **y** todos sus mails publicados; un grupo con un mail en borrador figura apagado, que es lo que pasa de verdad. Pago confirmado y vivo gratis no tienen llave: su interruptor es publicar / volver a borrador.
- **Servidor (`cambiarEncendido`, reemplaza a `cambiarAutomatizacion`):** encender publica los mails del grupo con las mismas reglas de «Publicar» (mensaje y asunto no vacíos, sin «[BORRADOR»): si uno falla no se enciende nada y se dice cuál; después prende la llave. Apagar apaga la llave (sus mails esperan en la cola) o, en pago/vivo, los vuelve a borrador. Lo de abajo no cambia: un borrador nunca sale y una automatización apagada deja sus mails esperando.
- **Editor (`EditorPlantilla`):** sin la casilla «Borrador»; conserva el valor del mail y lo cambia solo el interruptor. «Guardado.» sin mensajes de borrador.
- **Navegación:** `automatizaciones` ya no es sección (alias de `mails`; los links viejos siguen andando) y `mails` es la pantalla de entrada de Marketing.
- **Pruebas:** `panelMails.test.ts` (nuevo) y `secciones.test.ts` actualizado; 301/301 en `src/dominio/marketing`, `tsc` y `eslint` limpios. **Sin probar en pantalla** (hace falta sesión de admin) ni contra la base real.
- **Ojo:** los grupos `carrito` y `lanzamiento` (cohortes) arrancan con la llave «prendida de fábrica» pero con mails en borrador; figuran apagados y encenderlos exige que el texto de ejemplo ya no esté.

## 04/12/2026 — Cola de Redactar: lo que no entra en el cupo del día sale al siguiente (ÁREA CRÍTICA: mail)

Pedido de Juan: «un sistema de cola de mails». Gastó el cupo de Resend (90 por día) y sus ofertas manuales no salieron; los que no entraban caían como «fallido» y había que reintentarlos a mano. **Sin tabla ni migración nuevas:** la cola ya existía (`envios_mail` + `envios_mail_destinatarios`, 0069).
- **`datos/envioMailBase.ts` (nuevo, `server-only`):** se mudó acá, tal cual, el motor de una tanda (`contar`, `actualizarEnvio`, `mandarTanda`) que estaba en `envioMail.ts` (`'use server'`: todo lo que exporta se puede llamar desde el navegador, y el cron necesita llamarlo sin sesión de admin). `continuarEnvio` queda como barrera de admin + `mandarTanda(id)`.
- **Cupo:** `mandarTanda` pide como máximo lo que entra en el cupo de hoy (`mailsAceptadosHoy`); lo que no entra queda **pendiente**, no «fallido». Sin poder contar, no frena (igual que `resend.ts`). El tope por mail de `enviarLoteMarketing` sigue como segunda barrera.
- **Cron `/api/cron/envios` (13:00 UTC = 10:00 Argentina):** nuevo paso `enviarColaRedactar`, ANTES de los automáticos (`enviarPendientes`): retoma los envíos en estado `enviando`, del más viejo al más nuevo, dejando `RESERVA_AUTOMATICOS = 20` mails del cupo para bienvenidas y avisos. Nunca lanza. Una oferta de Juan pasa adelante de las invitaciones de rutina.
- **Desde Redactar no cambia nada** (reserva 0): sin cupo, la pantalla da 3 vueltas sin avance y para; los pendientes figuran en el Historial (Reanudar) y salen solos a las 10:00.
- **Pruebas:** `envioMail.test.ts` (+2: cupo parcial → pendiente sin fallidos y sin repetir a nadie; cron con reserva). 12/12 en verde, `tsc` limpio. Sin probar: contra Resend y la base reales. Las 4 pruebas rojas de analítica (`mapaWeb`, `etiquetas`, `origen`, `recorridosEmitidos`) ya fallaban y no tocan mails.

## 03/12/2026 — Recordatorio de pago de la MEMBRESÍA, a las 72 h (ÁREA CRÍTICA: mail)

Pedido de Juan: el «Recordatorio de pago» (`carrito_24h` / `carrito_72h`) solo existe para cohortes; la membresía no tenía ninguno. Se arma uno aparte, de un solo paso (72 h). Los de cohorte no se tocan.
- **Migración `0124_mail_recordatorio_pago_membresia.sql`** (la corre Juan): grupo `membresia_pago` + plantilla `membresia_pago_72h` en **borrador** (texto de ejemplo). Sumada a `MIGRACIONES_CONOCIDAS`, a su test y a `verificar_migraciones.sql`.
- **Automatización nueva `membresia_pago`** (`dominio/marketing/automatizaciones.ts`), **apagada de fábrica**: Juan reescribe y publica el texto y prende el interruptor en Marketing → Automatizaciones.
- **Quién lo recibe** (`candidatosPagoMembresia`, puro y probado): pedidos de la membresía (`pedidos.producto_tipo = suscripcion`; los tres planes crean uno) en estado `pendiente`, con entre 72 h y 7 días, sin «Modo prueba». No le toca a quien después pagó, a quien ya tiene la membresía vigente ni a un admin. Una persona con varios intentos recibe uno solo (el más nuevo), y **una sola vez en total** (clave única `membresia_pago:<contacto>`). Se manda al mail con que empezó el pago, tenga o no cuenta. La baja se respeta.
- **Motor:** `recordatorioDePagoMembresia` (`datos/motorAutomatizaciones.ts`), aislada como las otras (si falla, no tumba al resto); `TIPO_POR_GRUPO` mapea el grupo a la regla de `carrito` (sale salvo baja o «solo personal»). El botón lleva a `/membresia` con utm propio (`membresia-pago-72h`). Variables del desplegable: `nombre`, `link_membresia`, `link_preferencias`.
- **Pruebas:** `motorAutomatizaciones.test.ts` (ventana de 72 h a 7 días, pagó después, ya miembro, varios intentos). Sin probar: contra la base real y con un pedido abandonado de verdad. 4 pruebas rojas ya fallaban antes.

## 03/12/2026 — «Vivo gratis» como origen propio de un contacto (ÁREA CRÍTICA: contactos y mails)

Pedido de Juan: quien se anota en `/vivo` figuraba como «Lista de espera» y se mezclaba con la espera de los cursos. Se elige separar el origen (opción A).
- **Migración `0123_origen_vivo.sql`** (la corre Juan, **ANTES de subir el código**: sin ella, anotarse en `/vivo` falla al guardar): `contactos.fuente` y `contactos_altas.motivo` admiten `vivo`; reclasifica a los ya anotados (origen `lista_espera` + interés `vivo` creado a menos de 2 min del contacto; quien ya esperaba un curso no se toca) y su alta de Métricas. Sumada a `MIGRACIONES_CONOCIDAS`, a su test y a `verificar_migraciones.sql`.
- **Código:** `suscribirse` guarda `fuente = 'vivo'` si `tipo = lista_espera` y `producto = vivo`; `FUENTES_CONTACTO` + etiqueta «Vivo gratis» (se ve en Personas → Origen y se filtra con «Origen: Vivo gratis»); `anotarAlta` acepta `vivo`; la lista `espera` (`listas.ts`) y `miembrosListaEspera` (panel del Embudo, Resumen) ya no cuentan a quien tiene origen `vivo` salvo que Juan lo haya anotado a mano en una cohorte; `solas` lo incluye; `ExclusionesMarketing` y `actividadPersona` con su texto. «Interesados · Vivo gratis» (`espera_vivo`) sigue igual (sale del interés).
- **Pruebas:** `listas.test.ts` (origen propio, lista de espera sin vivo, vivo + cohorte a mano sí espera). Sin probar: la migración contra la base real y anotarse de verdad en `/vivo`. 4 pruebas rojas ya fallaban antes.

## 03/12/2026 — Vivo gratis: mail automático al anotarse y botón «Agendar» directo a Google Calendar (ÁREA CRÍTICA: mail)

Pedido de Juan: que al dejar el mail en `/vivo` salga solo el mail correspondiente, que la pantalla de éxito diga «revisá tu casilla» y traiga el botón para agendar, y que las variables del mail muestren el próximo vivo real.
- **Envío:** `suscribirse` (`acciones/contactos.ts`) llama a `mandarMailDelVivo` cuando `tipo = lista_espera` y `producto = vivo`: programa en `envios_programados` y manda con `enviarPendientes` (mismo camino que el mini-curso; nunca rompe la pantalla de éxito). Qué plantilla: `plantillaDelVivo` (`dominio/marketing/plantillas.ts`): falta más de 1 h → `vivo_1`; 1 h o menos y hay Meet → `vivo_2`; ya empezó → `vivo_3`; sin vivo cargado no sale ninguno. Clave única `vivo:<contacto>:<fecha del vivo>:<plantilla>` (no repite el mismo mail).
- **Consentimiento:** el formulario deja al contacto en «solo cohortes», que bloquea el tipo `novedades`. `TIPO_POR_GRUPO` mapea el grupo `vivo` a la regla de `lanzamiento` (sale siempre salvo baja o «solo personal»). La baja se respeta.
- **Borrador:** `vivo_1/2/3` siguen en borrador hasta que Juan los publique en Marketing → Mails; mientras tanto no sale ninguno (queda en la cola, vence a los 7 días).
- **Variables reales:** `variablesDelVivo` (`link_agendar` = Google Calendar con título, día, hora y sala; `link_sala` solo en `vivo_2`). Se guardan en `datos` del envío y `enviarPendientes` las lee. «Mandarme una prueba» (plantillas y Redactar) usa el próximo vivo gratis real; la vista previa en pantalla sigue con ejemplo.
- **Privacidad:** `/vivo` no recibe la sala (`proximoVivoGratis` intacto; la sala sale solo por `proximoVivoGratisParaMail`, solo para mails). El botón de `/vivo` se arma sin sala.
- **Variables del vivo en «Enviar» (03/12/2026, pedido de Juan):** `VARIABLES_MAIL_LIBRE` suma `vivo_titulo`, `vivo_cuando`, `link_agendar` y `link_sala`, y `mandarA` (`marketingBase.ts`) las completa con el próximo vivo gratis; si el mail las usa y no hay vivo cargado, NO se manda (error claro) para que no salgan en blanco. Textos de ayuda y prueba actualizados.
- **Pantalla de éxito de `/vivo`:** «Revisá tu casilla de mail y agendá el vivo» + botón «Agregar a mi calendario» (`data-analitica="vivo_agendar"`); sin vivo cargado, avisa que se le escribe cuando haya fecha.
- **Pruebas:** `plantillas.test.ts` (variables, link con hora de Argentina, qué plantilla toca). Sin probar: el envío real contra Resend y la base. Las 4 pruebas rojas de la suite (mapa de la web, etiquetas, origen) ya fallaban antes.

## 02/12/2026 — Mail de pago confirmado editable y borradores de la oferta a tibios (zona de mails)

Pedido de Juan: poder redactar él el mail de compra (con el libro) y tener listos los mails de la oferta de diciembre. **Sin commit ni push; sin migración corrida; typecheck y pruebas NO corridos** (la carpeta no tiene `node_modules`).
- **Migración `0122_mails_pago_y_tibios.sql`** (la corre Juan): grupos nuevos `pago` y `tibios` en `plantillas_mail` y 5 plantillas en BORRADOR: `pago_libro` (3 meses y 1 año, con botón del libro), `pago_comun` (mensual), `tibios_1a` (cuenta anterior al 11/11), `tibios_1b` (cuenta nueva), `tibios_2` (seguimiento). Sumada a `MIGRACIONES_CONOCIDAS`, a su test y a `verificar_migraciones.sql`.
- **`enviarMailCompra` (`datos/resend.ts`):** lee `pago_libro` o `pago_comun`; **solo si están publicadas** arma el mail con ese texto (`armarMail` + `formatoAHtml`, hasta 3 botones). En borrador, sin fila o con un error de lectura sale el mail de siempre: una compra nunca se queda sin mail. Sigue siendo tipo `sistema` (no se corta por el tope diario ni por la baja: es un comprobante). El botón del libro sale solo si hay `link_libro_personal`.
- **Variables nuevas** (`dominio/marketing/plantillas.ts`): `producto_comprado`, `aviso_vence`, `aviso_inicio`, `vence_el`, `monto_pagado`, `link_acceso`; con valores de ejemplo para la vista previa.
- **Mails de tibios:** quedan en Marketing → Mails (grupo «Tibios · oferta de diciembre»), en borrador. **No hay envío automático escalonado todavía:** falta decidir con Juan cómo se detecta a un tibio (las visitas ya se miden en Google, no en la base) y cómo se cancela el seguimiento al comprar.

## 27/11/2026 — Una sola puerta a la membresía, año fundador, compra anticipada y libro incluido (zona de cobros)

Pedido de Juan: sacar las puertas Club del Rasgueo y Armonía, ordenar la escalera de precios y lanzar la oferta de diciembre. Sin commit ni push todavía; **sin probar con un pago real** (la compra de prueba de `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md` sigue pendiente).
- **Una sola puerta:** `/club-del-rasgueo` y `/armonia` redirigen a `/membresia` (307, conservan los `utm`; `next.config.ts`) y se borraron sus páginas. `rutaMembresia()` devuelve siempre `/membresia`; las claves viejas (`club-rasgueo`, `membresia-club`, `membresia-armonia`) siguen válidas en la base y llevan ahí. El Recorrido del panel ofrece una sola tarjeta «Membresía» (clave nueva `membresia`) y muestra las enlazadas con las claves viejas como «Membresía».
- **Año fundador (cobros, monto):** campos nuevos `anioFundadorArs` y `anioFundadorHasta` en la configuración de la membresía. `precioDePlazo(config, plazo, ahora)` es la ÚNICA función que decide el precio de 3 meses y 1 año: la usan la web y `leerProductoVendible` (lo que se cobra), así nunca se cobra distinto de lo que se muestra. Pasada la fecha el precio vuelve solo; un precio fundador igual o mayor al normal se ignora. El dólar no baja. No se confunde con `precioFundadorArs`, que sigue siendo el primer mes del mensual.
- **Compra anticipada (cobros, acceso):** `activarSuscripcion(..., desde)` y `venceElAcceso()`. Quien paga 3 meses o 1 año teniendo acceso por el período abierto (estado `gracia`) cuenta lo pagado desde el corte; el resto, desde hoy. Si no se puede leer la membresía, cuenta desde hoy. El mensual con débito automático NO cambia (cobra desde el día de la suscripción).
- **Libro incluido en 3 meses y 1 año:** `confirmarPedidoAprobado` arma el link personal (`/libro/<código>`, el sistema de siempre) y lo manda en el mismo mail de la compra (`enviarMailCompra`, `libroLink` y `empiezaEl` opcionales). **Nunca tumba la confirmación:** si no hay versión cargada o algo falla, el acceso se da igual y la nota del webhook dice «EL LIBRO NO SE ENTREGÓ — mandárselo a mano». No pasa por Tiendup. La persona no se marca «compró el libro».
- **Panel** (`ConfigMembresia.tsx`): reordenado en Fechas y Precios, con textos cortos y los nombres de las tarjetas de la web.
- **Home:** sin bombo; sección de la membresía con la info de la landing; `/sobre-juan` con el texto completo de «Quién enseña».
- **Precios a la vista (27/11/2026, pedido de Juan):** la home suma `PlanesHome` con 4 tarjetas —cuenta gratis (a `/registro`), mensual, 3 meses y 1 año (a `/membresia#precios`, sin botones de pago: la home es estática) — con etiquetas `home_plan_*`; no se dibuja con la membresía apagada. En la landing, las tarjetas de 3 meses y 1 año llevan «Incluye el libro (vale $20.000)», la lista «Todos los accesos incluyen» nombra el libro y hay dos preguntas nuevas (cómo llega el libro; si pagar antes del 31/12 hace perder días).
- **Ajustes del mismo día (27/11/2026, pedido de Juan):** (1) la tarjeta «Cuenta gratis» también en `/membresia` (solo si la persona no tiene cuenta; `analiticaGratis`, etiqueta `membresia_plan_gratis`); (2) los testimonios en video del EGC reemplazan la sección vacía de testimonios de la landing; (3) en 3 meses y 1 año, el **valor tachado** (meses al precio mensual + libro, `valorConLibro`) sin palabras, y se sacó el «ahorrás %» cuando ese valor se ve; (4) se sacó el bloque «Pago desde el exterior: escribime…» de todas las landings (lo explica la pantalla de pago): ya no se emite `exterior_whatsapp` y se limpió de `ventaRutas.ts` y del recorrido de rutas (sus clics viejos siguen con nombre legible); (5) **Paddle sale de las listas de pendientes** (`memory.md`, `TABLERO.md`, `pendientes.md` y los planes; la historia queda en esta bitácora); (6) título de la landing: «MEMBRESÍA».
- **Textos de la home y la landing de la membresía: decisiones de Juan incorporadas al código (27/11/2026).** Salen de sus ediciones (`-juan2`) ordenadas en `-juan3`. Decidió: (1) «libro», no «cuaderno»; (2) todo en «nosotros» («te leemos y te respondemos», «nos consultás», «mensajes nuestros»); (3) «sección gratuita» (tarjeta, tabla y textos; «cuenta gratuita» y «cursos gratuitos»); (4) «sesiones en vivo», sin «ocasionales», «esporádicas» ni «especiales» (la tabla quedó con una sola fila: gratuita «Las gratuitas», membresía «Todas»); (5) las fechas de los vivos «según convenga y entre todos, con votaciones simples» (sin prometer día fijo); (6) el título de la home que se repite, queda; (7) mayúsculas solo al principio en las celdas de la tabla; (8) puntos medios « · » y no guiones « - ». Archivos: `contenido/landing-ruta.ts` (textos compartidos por la home, la landing y las rutas), `contenido/membresia.ts` (hero, tabla y `MEMBRESIA_LIBRO`), `contenido/cursos.json` (texto del libro en la home), `PlanesAcceso`, `PlanesHome`, `LibroMembresia`, `CarruselLibro`, `HerramientasHome`, `MembresiaHome`. La tarjeta «Sección gratuita» ahora lleva su lista de cuatro líneas y la bajada vacía de los planes no se dibuja. Test nuevo `decisionesDeJuan.test.ts` para que no se pierdan. **No se tocó** `/libros` (sigue diciendo «cuaderno» en su propio texto) ni el texto de «Quién enseña» (es la biografía de Juan, en primera persona).
- **Guardado de los prototipos arreglado (27/11/2026):** Juan editó textos y GUARDAR no escribió ni bajó nada (sus copias `-juan` quedaron idénticas). Yo había probado solo el modo editar, no GUARDAR. Lógica probada ahora con un selector de archivo simulado (guarda, avisa, limpia el borrador) y se sumó: borrador automático recuperable, diagnóstico de si el navegador guarda directo, cartel verde/rojo con el motivo y descarga manual de respaldo; regla actualizada en `REGLA_PROTOTIPOS_EDITABLES.md`. Causa real no reproducida: probable navegador o visor sin guardado directo.
- **Prototipos editables (27/11/2026):** `docs/prototipos/landing-membresia.html` y `home-index.html` (con sus copias `-juan`, que son las que edita Juan), generados con los componentes reales y el modo EDITAR de siempre. Revisados en Chrome: editar, aviso de salida con cambios y estilos.
- **«El libro» en la landing (27/11/2026, pedido de Juan):** sección nueva `LibroMembresia` (antes de los planes) con la tapa y el título, los tres capítulos y las seis páginas reales del cuaderno en un carrusel de a una (`CarruselLibro`, cliente: flechas a los costados, deslizar con el dedo o con las flechas del teclado y puntitos; la primera versión era una tira horizontal y Juan pidió un carrusel de verdad), todo de `contenido/libro.ts` y `cursos.json`. **Sin botones, sin etiqueta de precio y sin textos de venta** (Juan los sacó el mismo día: que viene en 3 meses y 1 año lo dicen las tarjetas de los planes). Etiquetas `membresia_libro_anterior`, `_siguiente`, `_punto` y `_ver_pagina`.
- **Pruebas:** las cinco de la regla de zona crítica (106 en 5 archivos), typecheck limpio y 22 casos en `pedidosConfirmar.test.ts` (7 nuevos). Quedan 3 fallas: `etiquetas.test.ts` y `recorridosEmitidos.test.ts` (los Recorridos leen etiquetas de las tarjetas que se sacaron: se ajustan desde el panel) y `origen.test.ts` (ya fallaba antes).
- **Pide segunda lectura humana** (regla de la zona de cobros: cambia el cálculo de montos): `precioDePlazo`, `venceElAcceso` y la rama de `pedidosConfirmar.ts`.

## 22/11/2026 — Triadfall: Desafío, música, «Mis puntajes» y quién usa más el juego (sin Vercel)

Pedido de Juan: llevar todos los cambios del juego a la web, que la partida persista por usuario y saber qué usuario lo usó más, sin pasar por Vercel.
- **Juego publicado** con `APPS/publicar-en-web.mjs Juegos/triadfall` (17 archivos en `public/juegos/triadfall/`, copias idénticas a APPS): modo Desafío (centro del círculo de quintas), música rítmica con ON/OFF de música y de sonido, Cascadas de 5 rondas con cuerda de guitarra, pantalla «Mis puntajes» (`puntajes.js`).
- **Migración `0120_triadfall_desafio_y_uso.sql` — corrida por Juan en el SQL Editor de Supabase (22/11/2026); confirmó que todo anda:** (1) la validación del estado (`progreso_juegos_estado_valido`) ahora acepta el modo `desafio`; **sin esto la base rechazaría el guardado completo de quien juegue el Desafío**; (2) la vista cerrada `public.uso_triadfall` (mail, partidas por modo, total de partidas, tríadas armadas, puntaje total y última vez; solo `service_role`, ni `anon` ni `authenticated`). Se lee desde el panel de Supabase: `select email, partidas_total, triadas_armadas, puntaje_total, ultima_vez from public.uso_triadfall order by partidas_total desc, triadas_armadas desc;`. No guarda nada extra y no ejecuta nada en Vercel.
- **Código:** `desafio` en `progresoTriadfall.ts` (+ test), `eventosTriadfall.ts` (métricas) y `vistasWidgets.tsx` (panel); la 0120 en `estado.ts` y `estado.test.ts`; fila en `verificar_migraciones.sql`.
- **Pruebas:** typecheck limpio, `npm run build` ok y todos los tests menos `analitica/origen.test.ts` (ya fallaba antes: no es de esto). `--verificar` del publicador no se pudo usar por esa prueba vieja.

## 21/11/2026 — Triadfall: puntajes de todos los modos en el panel, guardado y métricas SIN gastar CPU de Vercel

Pedido de Juan: que el usuario guarde su avance, que figure en su panel y que ni el guardado ni las métricas del juego gasten CPU de Vercel (`docs/reglas/servidores.md` §0).
- **Antes:** el progreso pasaba por acciones de servidor (`acciones/progresoJuegos.ts`): una ejecución en Vercel por cada guardado y por cada apertura del panel. **Ahora:** el navegador le habla a Supabase directo (`datos/supabase/navegador.ts`, `datos/juegos/progresoNavegador.ts`) con la llave pública y la sesión de la persona; la acción vieja se borró.
- **Seguridad (sin servidor en el medio):** `supabase/migrations/0119_progreso_juegos_directo.sql` — RLS: cada persona solo toca su fila (`user_id = auth.uid()`; `anon` nada) y la FORMA del estado se valida en la base (`progreso_juegos_estado_valido`: versión 2, claves conocidas, modos con campos enteros dentro de tope, máx. 24 tonalidades, tope de tamaño). **Hay que correr la 0119 en Supabase ANTES de publicar este código**; sin ella el juego sigue con su guardado local y no falla. Sumada a `estado.ts`, a su test y a `verificar_migraciones.sql`.
- **Métricas:** el juego le avisa a la página (`postMessage`, tipo `metrica`) y `PuenteProgresoJuego` las manda a **Google Analytics desde el navegador** (`enviarEventoGoogle`; con consentimiento y solo en producción); nunca `/api/medir`. Solo pasan `juego_modo {modo}` y `juego_tanda {modo, puntos, rondas?, nivel?}` (`dominio/juegos/eventosTriadfall.ts`, lista cerrada, números acotados, sin datos personales). **En Google registrar `modo`, `puntos`, `rondas` y `nivel` como dimensiones/métricas personalizadas** para verlos en los informes.
- **Panel:** el widget Triadfall (vistas «barras» y compacta) suma, por modo, el mejor puntaje, el nivel y las partidas (`resumenModos` en `vistasWidgets.tsx`). `sanearProgresoTriadfall` acepta ahora el campo `modos` (acordes: puntos; armar, SCALES, progresiones y misiones: mejor/partidas, más `rondas` y `nivel`); un guardado viejo sin `modos` sigue valiendo.
- **Modo Cascadas (22/11/2026):** el juego suma el modo del diapasón; la web acepta y muestra `modos.cascadas {mejor, partidas}` (sanitizador, widget, lista de eventos de Google `juego_modo/juego_tanda` con `modo:'cascadas'` y la migración 0119, que ya incluye el campo).
- **Test que lo cuida:** `dominio/juegos/progresoSinVercel.test.ts` falla si vuelve una acción de servidor, una ruta `/api/` o `/api/medir` en ese camino.
- **Juego publicado en `public/juegos/triadfall/`** con `publicar-en-web.mjs --aplicar` (sin `--verificar`: la verificación completa se cae por `analitica/origen.test.ts`, que ya fallaba antes y no tiene que ver). Typecheck y el resto de la suite pasan. **Sin commit ni push; no se corrió `npm run build`.**

## 21/11/2026 — La franja de la home muestra números reales: usuarios y videos (se actualizan solos)

Pedido de Juan: «20 años enseñando», «8 semanas de curso en vivo» y «herramientas gratis» no describían lo que hay hoy; que diga la cantidad de usuarios y la de videos de toda la web, y que se actualice cada vez que sube un vivo, un curso o un link de YouTube.
- **Cambio:** `datos/totalesHome.ts` (nuevo, `totalesDeLaEscuela`, `unstable_cache`, etiquetas `catalogo` y `sobre-juan`, respaldo de 5 min) y `app/(marketing)/page.tsx` (la franja usa esos dos números; si la base falla o da cero, no se dibuja). **Usuarios** = cuentas registradas menos las tuyas (las mismas que excluye Métricas). **Videos** = clases publicadas con video (Bunny) de rutas y Centro + videos de YouTube del Centro + los de «Sobre Juan» + pasos del regalo con video + vivos grabados del calendario.
- **Se actualiza solo:** al instante con un curso, una clase o un video del Centro/Sobre Juan (invalidan las etiquetas); en hasta 5 minutos con un vivo importado, un paso del regalo o una cuenta nueva. Una consulta de conteo cada tanto, nada por visita (web liviana).
- **No tocado:** el botón «Unirme», las franjas de las landings de EGC, Ritmos Folclóricos y rutas (ahí «8 semanas» es el dato real de la cohorte), la descripción para buscadores (`layout.tsx` y metadatos de la home dicen «+20 años» y «curso en vivo»: pendiente de decidir). `typecheck` y lint en verde; `vitest run`: pasan 2111, las 2 que fallan ya fallaban. **Sin ver en el navegador ni probado con datos de producción** (los conteos se contrastaron a mano contra la base: 75 clases con video, 10 + 14 videos de YouTube, 4 del regalo).

## 21/11/2026 — Se sacan las referencias a Lemon Squeezy (cerró; no se usa)

Pedido de Juan. Lemon Squeezy dejó de aceptar tiendas nuevas el 16/11/2026 y deja de cobrar el 31/03/2027; nunca se integró (el plan quedó «nada construido»).
- **Qué cambió:** migración `0118_reembolsos_sin_lemon.sql` (en la política de reembolsos de la tabla `paginas`, «Mercado Pago o Lemon Squeezy» pasa a «Mercado Pago u otro medio de pago», sin nombrar ninguna pasarela; es la única página legal que lo nombraba, consultado en producción; la corre Juan); comentarios de `ui/Footer.tsx` y `datos/mapa/paginasPublicas.ts`; texto de prueba de `PaginaLegal.test.ts`; migración vieja `0088` (comentario y el texto que inserta); documentos vivos (`pendientes.md`, `PLAN_MEMBRESIA.md`, `plan_landing_unica.md`, `plan_proxima_sesion.md`, la guía de estrategia). Los tres documentos propios de Lemon (`plan_leemon.md`, `auditoria_lemon_2026-10-26.md`, `lemonsqueezy-integracion-jnguitarra.md`) pasaron a `_ARCHIVO/TECNOLOGIA_ARCHIVO/JNGUITARRA_V2/docs/archivo/` (sirven de base para el plan de Paddle).
- **Queda:** las entradas viejas de esta bitácora, que son historia y no se reescriben.
- **No tocado:** pagos, mail, login. `0118` anotada en `MIGRACIONES_CONOCIDAS` y en `verificar_migraciones.sql`.

## 21/11/2026 — Textos de las landings pensados para el alta en Paddle (la membresía = plataforma; los vivos, un extra ocasional)

Pedido de Juan: adelantarse a la revisión de Paddle (el proveedor anterior de cobros internacionales cierra el 31/03/2027). Paddle no es buena opción si lo principal que se vende son servicios humanos; los vivos de la membresía son secundarios y ocasionales, y las cohortes (EGC, Ritmos Folclóricos) se pagan aparte, siempre sin Paddle.
- **Cambio (solo textos, sin tocar componentes de pagos):** la membresía se presenta primero como plataforma (cursos y rutas, apps y juegos, comunidad, materiales) y los vivos pasan al final como «sesiones en vivo ocasionales», sin «semanales» ni «todas las semanas» ni «clases en vivo». Archivos: `contenido/landing-ruta.ts` (cómo funciona, tarjetas reordenadas, lista de «Todos los accesos incluyen», tabla, tira de números), `contenido/membresia.ts` (descripción del club, insignia, título y bajada del club, bloqueo de vivos), `componentesmapa/home/MembresiaHome.tsx`, `contenido/catalogo-home.ts` y `contenido/club-rasgueo-landing.ts` (lista de interés del Club).
- **Cohortes aparte, explícito:** `componentesmapa/cohorte/PreciosCohorte.tsx` suma, debajo del botón, «Las cohortes en vivo se pagan aparte de la membresía y del libro: Mercado Pago desde Argentina o PayPal (por WhatsApp) desde el exterior». Vale para EGC y Ritmos Folclóricos.
- **No tocado:** la tarjeta «Pago desde el exterior» (sigue PayPal por WhatsApp hasta que Paddle apruebe), los textos legales (viven en la tabla `paginas`; se revisan en Configuración → Legales), pagos, mail, login.
- **Pruebas:** `typecheck` en verde; `vitest run`: 2111 pasan y fallan 2 que ya fallaban antes (`mapaWeb`: falta `npm run mapa`; `origen`: fuente `comunidad`). **Sin ver en el navegador.**

## 21/11/2026 — Mails genéricos del vivo gratis, en BORRADOR (ÁREA CRÍTICA: mail)

Pedido de Juan: tres mails que se reutilicen en TODOS los vivos gratis (no uno por fecha) y que él reescribe: «Agendá» (apenas se anota en `/vivo`, con día, hora y botón para agendar, **sin** el link de la sala), «Hoy es» (el día del vivo y para quien se anota una hora antes o menos, con el link) y «Llegaste tarde» (quien se anota cuando el vivo ya empezó: queda en la lista y se le avisa del próximo; su botón lleva a `/vivo`, el texto del botón lo arma Juan).
- **Cambio:** migración `0117_mails_vivo.sql` (grupo `vivo` en `plantillas_mail` + `vivo_1`, `vivo_2`, `vivo_3` en borrador; la corre Juan); variables nuevas `vivo_titulo`, `vivo_cuando`, `link_agendar`, `link_sala` (`dominio/marketing/plantillas.ts`, con su ayuda en `contenido/ayudaMails.ts` y su ejemplo); grupo «Vivo gratis» en `AdminPlantillas.tsx`; `0117` en `MIGRACIONES_CONOCIDAS` y en `verificar_migraciones.sql`.
- **NO hace que salga ningún mail.** Falta el envío automático (a decidir con Juan): al anotarse en `/vivo`, un mail inmediato (o «Hoy es» si falta una hora o menos, o «Llegaste tarde» si ya empezó), y el recordatorio «Hoy es» la mañana del vivo a toda la lista «Interesados · Vivo gratis». Hoy esa lista no dispara ninguna automatización (`INTERES_VIVO` solo se usa en `/vivo` y en las listas): el link se manda a mano desde Redactar.
- **No tocado:** `resend.ts`, el motor de automatizaciones, `/vivo`, pagos, login.

## 20/11/2026 — «Anotarme» en el calendario de la comunidad (vivos gratis)

Pedido de Juan: que los vivos gratuitos tengan en el calendario un botón «Anotarme» que lleve a `/vivo` (ahí la persona deja el mail y acepta que se le avise: el recordatorio sale solo con ese consentimiento) junto al «Ir a la clase» de siempre.
- **Cambio:** `puedeAnotarse` / `fechaPasada` / `RUTA_ANOTARSE` en `dominio/calendario/comunidad.ts`; botón en `VentanaEvento.tsx` solo si el vivo es **gratis** y no terminó. Medido: `data-analitica="calendario_anotarme"` (con su texto en `etiquetasHumanas.ts`) y fila nueva en `LINKS_MEDIDOS` (`origen.ts`, `utm_source=comunidad`, `utm_medium=calendario`, `utm_campaign=vivo`). Test nuevo en `comunidad.test.ts`.
- **Mes y semana:** los dos abren la misma ventana (`VentanaEvento`, la arma `calendario/page.tsx` con `?dia=`), así que la tarjeta con los botones es una sola.
- **Prueba de ficha (20/11/2026):** `componentesmapa/comunidad/calendario/fichaEvento.test.ts` renderiza la página entera en MES y en SEMANA con un vivo gratis y comprueba que la ficha es idéntica (con «Anotarme» a `/vivo` y «Ir a la clase»; el de membresía no trae «Anotarme»). Juan vio una ficha distinta en SEMANA: con el código actual no se reproduce, queda pendiente una captura suya.
- **No tocado:** pagos, mail, login, `/vivo`. Sin consulta nueva. `typecheck` en verde; en `vitest run src/dominio` fallan 2 pruebas que **no son de este cambio** (`mapaWeb`: falta `npm run mapa` por `/auth/confirm`; `origen`: la fuente `comunidad` no está en `POR_NOMBRE`, ya fallaba con la fila de anuncios de la comunidad). **Sin probar en el navegador.**

## 20/11/2026 — Etiqueta «Vivo gratis» / «Membresía» en el calendario de la comunidad

Pedido de Juan: que él y la gente vean qué fecha es gratis y cuál es de la membresía. El dato `acceso` ya venía en el archivo del calendario; solo faltaba mostrarlo.
- **Cambio:** `EventoComunidad.acceso` (opcional; las clases de cohorte no lo llevan) + `NOMBRE_ACCESO` en `dominio/calendario/comunidad.ts`; `eventosDelArchivo` lo pasa; nuevo `EtiquetaAcceso.tsx`, usado en mes, semana (grilla, sin hora y lista del celular) y en la ventanita del día. Test nuevo en `archivoComunidad.test.ts`.
- **No tocado:** pagos, mail, login, la página `/vivo`, la lógica de qué se ve o se oculta. Sin consulta nueva ni gasto de servidor. `typecheck` y tests de `dominio/calendario` en verde; **sin probar en el navegador**.

## 19/11/2026 — «Olvidé mi contraseña» ya no cae en el cuestionario de ingreso (ÁREA CRÍTICA: login)

Pedido de Juan. Un alumno invitado en septiembre que nunca completó el cuestionario pidió recuperar la contraseña y el link lo mandaba a `/inscripcion/completar` (cuestionario + contraseña): no entendió qué hacer, no guardó nada y quedó sin poder entrar desde otro dispositivo (los logs de Supabase mostraron `/recover` y `/verify` pero ningún cambio de contraseña).
- **Cambio** (`src/app/auth/confirm/route.ts`): con `type=recovery`, solo va a `/inscripcion/completar` si hay una inscripción de cohorte confirmada sin teléfono ni experiencia (para no perder el mail «Acceso a tu curso»); en cualquier otro caso va a `/restablecer`. `invite` sigue igual. Usa `clienteAdmin` solo para esa consulta de lectura.
- **No tocado:** webhook de Mercado Pago, `restablecerPassword`, `completarInscripcion`.
- **Por probar:** pedir «olvidé mi contraseña» con una cuenta sin cuestionario y sin cohorte → debe ir a `/restablecer` y terminar en el panel; y un comprador nuevo de cohorte → debe seguir yendo al cuestionario. Un comprador de ruta/membresía sin cohorte ahora elige solo la contraseña y el cuestionario le llega después por `/onboarding` (camino no probado).

## 17/11/2026 — /vivo, tope diario de mails y UTM de Meta
- **/vivo** (página reutilizable, lista `espera_vivo`, Meet solo por mail), widget «Próximos eventos» del panel, Métricas y Personas de vuelta en el menú: ver entradas del día en el historial de git.
- **Tope de 90 mails por día** (pedido de Juan; el plan gratis de Resend deja 100): `dominio/marketing/limiteDiario.ts` (+ test), `datos/registroMailsBase.ts` (`mailsAceptadosHoy`, cuenta desde las 00:00 UTC) y `datos/resend.ts`. Los de tipo `sistema` (pago, acceso, recordatorios) no se cortan; el lote de marketing manda solo lo que entra y el resto queda «fallido» (Redactar: «Reintentar fallidos»; la cola del embudo lo reintenta sola). Si el conteo falla, no frena nada. tsc y eslint OK; **no probado contra Resend real**.
- **Falla conocida:** `origen.test.ts` (fila «Comunidad · anuncio → vivo» con `source: comunidad` que el clasificador no reconoce); a decidir con Juan.
- **Anotado, sin construir:** cola de mails por prioridad (MEDIA), grupo «terminó un curso gratis», aviso automático a los anotados de /vivo. Falta commit/push de Juan.

## 16/11/2026 — El menú «Alumnos 1 a 1» del panel había desaparecido: restaurado
- **Qué pasó:** el commit `db3edd2` («calendario comu», 13/11) sacó del menú del panel (`adminLinks.tsx`) las entradas **Calendario** (intencional: el calendario pasó a la PC) y también **Alumnos 1 a 1**, **Personas** y **Métricas** (no estaba en lo pedido). Las **pantallas siguen existiendo** (`/admin/individuales`, `/admin/personas`, `/admin/metricas`); solo faltaban los links del menú (`ORDEN_MENU` todavía los nombraba).
- **Ahora:** se restauró **solo «Alumnos 1 a 1»** (pedido de Juan, indispensable). **Personas y Métricas siguen fuera del menú**: se avisó a Juan para que decida.
- **Pruebas:** `npm run mapa` (regeneró `contenido/mapa-web.generado.json`, que la prueba `mapaWeb.test.ts` exige), typecheck sin errores, 2095 pruebas bien. No toca pagos, mail ni login. Falta el push de Juan.

## 13/11/2026 — Medición propia y «Informe para Claude» apagados (Google Analytics ya mide)

Pedido de Juan, después de confirmar que Google Analytics recibe las visitas en tiempo real: apagar la medición propia para que Vercel no trabaje en medir. Plan: `docs/plan_web_liviana.md` etapa 2.

- **Interruptores:** `dominio/analitica/medicionPropia.ts` (`MEDICION_PROPIA_ACTIVA` e `INFORME_PARA_CLAUDE_ACTIVO`, ambos `false`). Para volver atrás: ponerlos en `true`, volver a montar `<Rastreador />` y publicar.
- **Qué dejó de pasar:** `app/layout.tsx` ya no monta `Rastreador` ni Vercel Analytics; `enviarUso` no manda nada; `/api/medir` responde 204 sin leer el cuerpo ni tocar la base (por si queda abierta una pestaña con el código viejo); `obtenerInformeGeneral` lanza «desactivado por ahora»; en `/admin/metricas` se sacó el botón «Informe para Claude» y se explica que la medición se mira en Google Analytics.
- **No se borró nada:** quedan los datos de `eventos_uso`, el código de `Rastreador`, los widgets, el informe y `/api/medir`. La tabla simplemente deja de crecer.
- **Lo que queda sin datos nuevos (verificado por búsqueda en el código):** los widgets de Métricas EdTech, «Quiénes se quedaron en cada clase», la actividad de cada persona (`actividadPersona.ts`), las tarjetas de bienvenida con clics (`widgetsBienvenida.ts`) y las puertas de membresía (`widgetsPuertasMembresia.ts`) leen `eventos_uso`. Siguen mostrando lo guardado hasta hoy. **No se verificó** si alguna automatización de mails depende de esos eventos; están sin configurar por decisión de Juan.
- **Se sigue marcando el navegador de Juan:** `AdminShell` guarda la marca «sin medir» al abrir el admin, y Google Analytics la respeta. Ya no la pone el servidor para las cuentas de prueba (antes lo hacía `/api/medir`): abrir el admin una vez en cada navegador propio.
- **Verificado:** `tsc --noEmit` sin errores, ESLint sin avisos, 2163 pruebas en verde (se agregó `medicionApagada.test.ts`: apagada, no se manda ni se guarda nada).
- **Sin publicar:** falta el commit y el push de Juan.

## 13/11/2026 — Regla «PC primero, web liviana» y fin de las páginas de subruta

Pedido de Juan: que la web quede liviana, que Vercel no consuma CPU salvo que sea imprescindible y que todo proyecto nuevo priorice el trabajo en la PC. Plan por etapas: `docs/plan_web_liviana.md`.

- **Regla nueva:** `docs/reglas/servidores.md` §0 (texto completo), con una línea que la enlaza en `CLAUDE.md` raíz, `TECNOLOGIA/CLAUDE.md`, el `CLAUDE.md` de la web (principio 9) y `docs/reglas/LEEME.md`.
- **Subrutas:** se borraron `/subruta/[id]` y `/comprar/subruta/[id]`. Ya estaban retiradas (09/11) y solo consultaban la base en cada visita para redirigir. Ahora `next.config.ts` redirige fijo a `/mapa`, sin gastar nada. Se sacaron del `sitemap.ts` (ya no consulta las subrutas). Se regeneró `src/contenido/mapa-web.generado.json`. **No se tocaron** la tabla `subrutas`, el panel de edición ni los clics viejos en la base.
- **Verificado:** `tsc --noEmit` sin errores, 2160 pruebas en verde y `npm run build` completo.
- **Sin publicar:** falta el commit y el push de Juan.

## 13/11/2026 — Google Analytics 4 en las páginas públicas (primera etapa)

Pedido de Juan: sacar la medición de Vercel (`/api/medir`) y pasarla a Google Analytics, que recibe los datos directo desde el navegador del visitante. Primera etapa: solo páginas públicas, lo más simple y liviano posible; después, cuentas con sesión (decisión aparte). Guía y pasos de Juan: `docs/guia_google_analytics.md`; contexto: `docs/plan_bajar_cpu_vercel.md`.

- **Nuevo:** `componentesmapa/analitica/GoogleAnalytics.tsx` (montado en `app/layout.tsx`) y sus reglas puras en `dominio/analitica/googleAnalytics.ts` (con test). Carga `gtag.js` solo con consentimiento (misma cookie `jn_cookies` y mismo aviso del Pixel de Meta), solo con `NEXT_PUBLIC_GA_ID` cargado, en producción y en un navegador que no esté marcado como del admin. Las vistas se mandan a mano (`send_page_view: false`) y solo con la ruta y los `utm_*`. Eventos: `page_view`, `generate_lead` (clic a WhatsApp) y `begin_checkout` (formulario de pago).
- **No se mide** `/admin`, `/dashboard`, `/comunidad`, `/mi-cuenta`, `/onboarding`, `/api`, `/auth` ni las direcciones con código o clave (`/regalo/minicurso/…`, `/libro/…`, `/restablecer`, `/entrar-sin-clave`). Al pasar a una ruta así, `ga-disable-<ID>` frena todo envío. Sí se miden `/registro`, `/login` e `/inscripcion` (solo la ruta), porque ahí está el embudo.
- **Cambios en otros archivos:** el aviso de cookies (`ui/BannerCookies.tsx`) ahora aparece también si hay ID de Google, no solo de Meta; el CSP de `next.config.ts` permite los dominios de Google (sigue en modo «solo avisa»); `.env.example` documenta `NEXT_PUBLIC_GA_ID`.
- **No se tocó:** `/api/medir`, `Rastreador`, `enviarUso`, Vercel Analytics ni el Pixel de Meta. Siguen como estaban hasta que Juan decida apagarlos, y por eso mientras tanto los eventos se cuentan dos veces (Google y la base propia). El texto del aviso de cookies y la página de Privacidad no se modificaron (los escribe Juan).
- **Pendiente de Juan:** (1) en Google Analytics, desactivar «Cambios de página basados en eventos del historial del navegador» (Medición mejorada del flujo Web), o cada página contaría doble; (2) cargar `NEXT_PUBLIC_GA_ID=G-6R0318B569` en Vercel → Production y publicar; (3) probar en «Tiempo real»; (4) revisar el texto de cookies y de Privacidad para que mencionen Google Analytics.
- **Verificado:** `tsc --noEmit` sin errores, ESLint de los archivos nuevos sin avisos, 2160 pruebas en verde y `npm run build` completo (un primer intento falló al bajar la tipografía de Google, error de red; el segundo y el tercero compilaron). **No verificado:** que Google reciba los datos (hay que mirar «Tiempo real» ya publicado) ni cómo se ve el aviso en el navegador.
- **Sin publicar:** los cambios están solo en la copia local; el commit y el push los hace Juan.

## 11/11/2026 — Retiro permanente de las pantallas antiguas de Configuración

Pedido de Juan: quitar «Métricas anteriores» y «Editor de contenido anterior» de «Guardado para después» y evitar que vuelvan a cargarse, sin tocar las funciones vigentes.

- Se quitaron sus secciones del menú, sus componentes antiguos y las importaciones que los cargaban. Las pantallas viejas (`AdminMetricas.tsx` y `AdminContenido.tsx`) se eliminaron.
- El editor vigente de Contenido web sigue en `/admin/contenido` (`EditorMapa`); `/admin/metricas` conserva la pantalla actual pausada y el botón «Informe para Claude». No se borraron datos de métricas ni de cursos.
- Los enlaces viejos de `/admin/metricas?seccion=…` vuelven a la pantalla actual; el enlace antiguo `/admin/analytics` también redirige allí. El acceso a Recorridos se conserva.
- Se regeneró `src/contenido/mapa-web.generado.json` para reflejar las rutas actuales.
- **Verificado:** 2150 pruebas, `npm run typecheck`, `npm run lint` (sin errores; 15 advertencias existentes) y `npm run build`.
- **Pendiente:** estos cambios todavía no se publicaron; están solo en la copia local.

## 11/11/2026 — Middleware limitado a rutas privadas y pantallas de acceso

Pedido de Juan para reducir el trabajo del Middleware de Vercel sin quitar la protección de las cuentas. `src/middleware.ts` ahora lo ejecuta solo en las rutas protegidas y en login, registro y recuperación de acceso; las páginas públicas y las API, incluida `/api/medir`, quedan fuera. La comprobación de sesión y las protecciones dentro de la plataforma no se eliminaron. La lista se contrasta en el test con `RUTAS_PROTEGIDAS`, para detectar si una ruta privada nueva no se agregó al Middleware.

- **Verificado:** `npm run typecheck`, test dirigido del matcher (2 pruebas), compilación de producción y las pruebas E2E de acceso a rutas privadas (9 redirecciones), además de login y rutas públicas pertinentes.
- **E2E completo:** 12 pasaron, 3 se omitieron y 2 fallaron en comprobaciones ajenas a este cambio: `/mapa` termina en `/#mapa` aunque el test espera `/mapa`; en `/ruta?id=2` el texto «Ritmo» que espera el test no apareció.
- **Lint:** sin errores; mostró 15 advertencias existentes en otros archivos.
- **Publicado:** Juan subió este ajuste a `main` en el commit `b1e9e52` (11/11/2026).

## 10/11/2026 — Video de Armonía Aplicada apuntaba a la biblioteca Bunny predeterminada

Juan informó que las clases del curso `49` (`/curso?id=49`, antes llamado «Armonía 01») daban error 404 en el reproductor, también al entrar como admin. Confirmó que el video estaba en Bunny y que la biblioteca era la misma que usa Armonía Graficada.

- **Causa confirmada por la prueba:** la referencia que funcionaba incluía biblioteca y video (`bunny:765485/<id>`); la que fallaba tenía solo el ID (`bunny:<id>`). Según `src/dominio/mapa/bunny.ts`, una referencia sin biblioteca usa `BUNNY_LIBRARY_ID`, que puede apuntar a otra biblioteca.
- **Resolución comprobada por Juan:** guardó la referencia del video con el identificador de biblioteca explícito (`bunny:765485/<id>`) y confirmó que el reproductor funcionó. No se modificó código ni configuración de Vercel.
- **Para próximas clases de esa biblioteca:** cargar cada video con `bunny:765485/<id>` o pegar el enlace de Bunny que incluya ese número de biblioteca. Una biblioteca nueva requiere además su propia clave de firma en Vercel (`BUNNY_TOKEN_KEY_<biblioteca>`); cambiar solo el número no configura esa clave.

## 10/11/2026 — Muro completo y «IR AL CURSO» directo al video en Mi panel

Pedido de Juan. Sin cambios en pagos, mail ni login. Probado con `typecheck`, `lint` y `vitest` (2142 tests); **sin mirar en el navegador** (lo hace Juan).

- **Anuncios completos** (`componentesmapa/dashboard/MuroAnuncios.tsx`): se sacó `line-clamp-6`; el texto del mensaje se lee entero, conserva los saltos de línea y los adjuntos.
- **«IR AL CURSO» en Cursos gratis** (`datos/mapa/publico.ts`, `componentesmapa/dashboard/types.ts`, `vistasWidgets.tsx`): `obtenerProgreso` ahora devuelve `siguiente_leccion_id` por curso (la primera clase publicada sin completar; si terminó, la primera para repasar). El botón de la tarjeta y la fila/el anillo de las otras vistas llevan a `/curso?id=<curso>&leccion=<clase>`, directo al reproductor. La lógica pura está en `dominio/mapa/siguienteLeccion.ts` y tiene tests.
- **Sin listas fijas:** el panel se arma en cada pedido con los cursos publicados del Centro, los cursos de rutas de acceso libre y las rutas con acceso. Un curso, una clase o una ruta nueva que cumpla eso aparece solo; una ruta sin acceso sigue estando en el mapa (`/#mapa`), no en «Mis rutas».
- **Otros accesos:** `ComenzarGratisButton` y los cursos gratis de `MisComprasPanel` también abren la clase que toca. Mapa de la web regenerado con `npm run mapa`.

## 10/11/2026 — Tarjetas del Centro sin título y «MAPA DE CURSOS» en Mi panel

Pedido de Juan. Sin cambios en pagos, mail ni login. Probado con `typecheck`, `lint` y `vitest` (2137 tests); **sin mirar en el navegador** (lo hace Juan).

- **Tarjetas de cursos gratis** (`componentesmapa/centro/TarjetasCursos.tsx`, `estilos/centro.css`): se sacaron el título y la descripción que tapaban la portada. Quedan la pastilla de nivel arriba, la cantidad de clases + duración abajo a la izquierda y el botón «VER CURSO» abajo a la derecha. El link conserva el nombre del curso en `aria-label` para lectores de pantalla.
- **Widget «Mis rutas»** (`componentesmapa/dashboard/ProgresoWidgets.tsx`, `vistasWidgets.tsx`): se agregó el botón «MAPA DE CURSOS» arriba de la lista, siempre visible, que lleva a `/#mapa` y se mide como `progreso_mapa_cursos`. Si no hay rutas, se ve el botón y el aviso «Todavía no tenés rutas.»; si hay, el botón y el progreso como antes.
- **Rutas de acceso libre:** antes se excluían del widget y por eso una persona con dos rutas veía una sola si una era gratis. Ahora se muestran en «Mis rutas»; el avance general las sigue excluyendo para no contar dos veces las mismas clases (esas clases ya están en «Cursos gratis»).
- **Métricas:** frase humana para `progreso_mapa_cursos` en `etiquetasHumanas.ts` y su test. Mapa de la web regenerado con `npm run mapa`.

## 10/11/2026 — «Cuenta gratis» en el Recorrido: seguir viendo los cursos gratis con una cuenta

Pedido de Juan. Sin cambios en pagos, mail ni login. Probado con `typecheck`, `lint` y `vitest` (2137 tests); **sin mirar en el navegador** (lo hace Juan).

- **Nueva tarjeta «Cuenta gratis»** (`dominio/mapa/siguientePaso.ts`, `datos/mapa/siguientePasoAdmin.ts`): se enlaza desde un curso gratis del Centro o un video del Centro; al terminar, el cartel de «Lo próximo» invita a crear una cuenta gratis. Se guarda como `cohorte:cuenta-gratis` (clave válida de la 0087), así no hace falta migración.
- **El cartel** (`datos/mapa/siguientePaso.ts`, `contenido/cuentaGratis.ts`): título «Crear cuenta gratis», rótulo «Cuenta gratis», detalle «Seguí viendo gratis, sin pagar.» y botón a `/registro`. A quien ya tiene sesión no se le muestra: en cursos lo resuelve el servidor; en los videos de `/centro`, `VideosCentro` consulta la sesión después de hidratar.
- **Vista previa del panel** (`PanelRecorrido.tsx`): muestra el mismo título, detalle y botón, y avisa que solo la ve quien no tiene cuenta.
- **Tests:** dominio (nombre, rótulo, link, ida y vuelta) y datos (con y sin sesión).

## 10/11/2026 — Fijar anuncios, acceso a rutas hasta el corte, reproductor sin error falso y «Unirme a la membresía» en el menú

Pedido de Juan. **Zona crítica tocada con pedido explícito:** el ACCESO al contenido (`dominio/membresia/membresia.ts`: el período abierto pasa a dar rutas). Sin cambios en pagos, mail ni login. Probado con `typecheck` y `vitest` (2133 tests); **sin mirar en el navegador** (lo hace Juan en otra sesión).

- **Aviso escrito en código, fuera.** Se borró el aviso «Tu membresía» del panel (`avisoPanel.ts`, `AvisoMembresiaPanel.tsx`, `obtenerAvisoMembresia`, tests y el recorrido «aviso Tu membresía» de Métricas). Los avisos los escribe Juan en la comunidad. El mail «Se acerca la fecha de corte» sigue siendo una automatización de Marketing **apagada de fábrica** (`automatizaciones.ts`); no se tocó.
- **FIJAR** (`acciones/comunidad.ts → fijarMensaje`, `datos/comunidadMensajes.ts → fijarTextoMensaje`, menú «⋯» de `MensajeItem.tsx`): solo Juan, solo canales de anuncios, sin migración (la columna `fijado` ya existía). En la comunidad se corre como cualquier mensaje y lleva la etiqueta «Fijado»; en el panel (`MuroAnuncios.tsx`, `datos/comunidadMuro.ts`) queda arriba, **sin «Visto»** y aunque figure como visto, hasta que Juan lo desfije.
- **Acceso hasta el corte:** `calcularMembresia` → el estado `gracia` (cuentas anteriores antes de la fecha) pasa a `rutas: true`; llegada la fecha, `gratis`. **Sin fecha cargada no queda nada abierto** (antes: vivos y comunidad abiertos para siempre). El campo del panel pasa a «Acceso a la membresía para todos hasta». Siguen los campos «Días de prueba» y «Cuentas nuevas desde» (Juan no pidió sacarlos).
- **«No se pudo conectar con el servidor» al completar una clase:** `marcarCompletada` ahora DEVUELVE `{ ok, error }` en vez de lanzar (Next.js borra el mensaje de los errores que salen del servidor); además respeta `acceso_libre` como la pantalla del curso, y ya no ignora un fallo al guardar en `lesson_progress`. En `LandingCurso.tsx` «Completar clase» no aparece sin acceso (`curso.compra`).
- **«Siguiente ›»** solo si la clase que viene está abierta (sin sesión o sin acceso no aparece). En la última clase de un módulo de una ruta es **«Siguiente módulo ›»** (`siguiente_modulo` lo calcula el servidor, `grupoCurso.ts → siguienteModuloDe`, solo módulos publicados). Al completar la última clase aparece `CartelFinModulo.tsx` («Terminaste el módulo → ir a …», o «Terminaste la ruta» + «Volver a la ruta»); ya no salta solo. «Lo próximo» de los cursos gratis no se tocó.
- **Métricas:** etiquetas nuevas `…_anterior`, `…_siguiente`, `…_siguiente_modulo`, `…_fin_modulo_visto|ir|quedarme`, `…_fin_ruta_visto|volver|quedarme` y frases en `etiquetasHumanas.ts` (también para `completar_clase` y `elegir_clase_N`). El botón Fijar va `data-sin-medir`.
- **Menú «Miembros»:** «Unirme a la membresía» (destacado, → `/membresia`, etiqueta `nav_unirme_a_la_membresia`) para quien no es miembro, con la membresía prendida (`SesionNav.puedeUnirse`). Mapa de la web regenerado (`npm run mapa`).

**Pendiente (Juan):** probar en el navegador; informe para Claude (¿trae las clases completadas por persona?); Recorrido de rutas (anotado en `memory.md`).

## 09/11/2026 — Mapa de cursos rediseñado, apertura de la landing de ruta, menú Cursos y membresía simplificada

Pedido de Juan. **Zona crítica tocada con pedido explícito:** el cálculo del monto de la primera cuota de la membresía (`montoDeSuscripcion` / `montoDeSuscripcionPara`, antes «precio de fundador»). No se tocaron `mercadopago.ts`, `suscripcionesMp.ts`, los webhooks, el login ni el envío de mails.

- **Mapa `/mapa`** (`MapaCursos.tsx`, `NodoMapa.tsx`, `mapa-cursos.css`): sin lienzo con zoom; títulos grandes, filtros que SACAN lo que no coincide, fondo `public/imagenes/fondos/fondo-principal.webp`, cada ruta con sus módulos numerados en el orden en que se cargaron. Tocar un nodo lleva DIRECTO a su landing (se probó un panel intermedio y Juan lo descartó). Se borraron `LienzoNodos`, `FichaNodoMapa` y `lienzoNodos.ts`; `ACCIONES_MAPA` ya no tiene zoom ni ficha.
- **Orden de los módulos:** `obtenerMapaSinSesion` (`publico.ts`) ordena los cursos por `orden`, así el mapa y la landing de la ruta muestran el mismo orden.
- **Landing de ruta:** la apertura queda con la portada y, debajo, «Ver precio» y «Ver la primera clase» (`BotonClasesRuta.tsx`; con acceso a la ruta pasa a «Ver clases», consultado en el navegador con `tieneAccesoARuta`, que sin sesión responde `false`). Sin título, subtítulo ni «Ver el camino». El camino pasa a la misma estética del mapa y se titula «Contenido del curso». Medición: `hero_primera_clase` y `hero_ver_clases` reemplazan a `hero_ver_camino`.
- **Menú Cursos** (`nav.json`): «Mapa de cursos» primero y destacado; el mini-curso por mail ya no tiene botón propio.
- **Membresía simplificada** (`dominio/membresia/membresia.ts`, `ConfigMembresia.tsx`): se sacaron las cuentas fundadoras, el lanzamiento y la prueba para cuentas existentes. Panel con el interruptor y cuatro campos: días de prueba, «vivos y comunidad abiertos para todos hasta», oferta del primer mes y «la oferta vale hasta» (`ofertaHasta`, nuevo). El estado `fundador` pasó a `gracia`. La oferta vale para quien se suscribe por primera vez mientras esté vigente (`precioDeOferta`), sin importar la antigüedad de la cuenta. Lo guardado con el modelo anterior se ignora; el precio sigue en `precioFundadorArs` y los mails conservan sus claves. Detalle en `docs/PLAN_MEMBRESIA.md`.
- **Textos del prototipo de Juan (fuente de verdad: `docs/prototipos/landing-ruta-unificada-juan.html`):** las landings de la comunidad (`/membresia`, `/club-del-rasgueo`, `/armonia`) se rehicieron con el orden y los textos del prototipo (apertura por puerta, camino con todas las rutas, tira de números, cómo funciona + panel, lo que incluye, comunidad, precio, tabla, preguntas, cierre), reutilizando los componentes de la landing de ruta; los textos compartidos viven en `contenido/landing-ruta.ts` y `contenido/membresia.ts`. La landing de ruta usa la misma tira. Se corrigieron mayúsculas y puntuación de la tabla y las preguntas.
- **Mapa:** los cursos en vivo muestran «Empieza <fecha>» en azul, tomada del próximo grupo de la cohorte, o «Próximamente» si no hay fecha.
- **Home = portada, bombo y mapa (pedido de Juan):** la home pierde el catálogo de tarjetas, el sector de la membresía y las ofertas del EGC y Ritmos; queda hero, tira, herramientas con el bombo, **el mapa de cursos** (`MapaHome.tsx`, el mismo que tenía `/mapa`), el libro, quién enseña y el cierre. `/mapa` redirige a `/#mapa` y el menú Cursos → «Mapa de cursos» lleva ahí. Se sacaron del recorrido de la home los botones `egc_home_seccion` y `ritmosfolk_home_seccion`.
- **Textos:** «Unite» en vez de «Sumate» en la membresía; el bombo del Club dice «Mi asistente bombo legüero»; «Quién enseña» suma el párrafo de las tres MMM (es el mismo bloque en toda la web).
- **Ícono de Armonía Aplicada:** es un dato de la base; queda `supabase/icono_armonia_aplicada.sql` para copiarlo de Armonía Graficada (sin correr).
- **Aviso «Tu membresía» en Mi panel:** anuncio fijo arriba del widget «Anuncios» (`AvisoMembresiaPanel.tsx`, regla en `dominio/membresia/avisoPanel.ts`, acción `obtenerAvisoMembresia` en `acciones/miPanel.ts`). Lo ve quien no es miembro y dice los días que le quedan de prueba, hasta cuándo siguen abiertos los vivos y la comunidad, o que la prueba terminó, con el botón al pago. Se mide: `progreso_membresia_visto_<situación>` y `progreso_unirme_membresia_<situación>` (recorrido «Aviso Tu membresía en Mi panel»). El botón de la landing para quien no tiene sesión dice «Probar N días gratis». No se tocó el registro ni el cobro.
- **Arreglo: «Ver la primera clase» daba 404.** `CursoView.tsx` mandaba a todo visitante sin cuenta a `/cursos/<slug>`, que solo existe para cursos gratis del Centro; el curso de una ruta daba 404. Ahora solo los cursos del Centro van a su landing; el de una ruta se queda en el reproductor (primera clase abierta, el resto con candado). Si una clase abierta no tiene video, el cartel dice «Esta clase todavía no tiene su video» y no «bloqueadas» (`AvisosRuta.tsx`).
- **Botón «Visto» en los anuncios de Mi panel (migración `0114_anuncios_vistos.sql`, SIN CORRER):** cada anuncio del widget «Anuncios» lleva «Visto»; lo saca del panel de esa persona (no de la comunidad) y no vuelve desde otro aparato (tabla `panel_anuncios_vistos`, una fila por persona y anuncio; `datos/panelAnunciosVistos.ts`, acciones `marcarAnuncioVisto` y `obtenerMuro` en `acciones/miPanel.ts`). El aviso fijo «Tu membresía» no lo lleva. Sin la migración el panel sigue igual y el botón oculta el anuncio solo hasta recargar. Medición: `progreso_anuncio_visto`.
- **El «ojo» de la comunidad (0102 y 0109) arreglado:** (1) en **Vivos** una clase cuenta como vista cuando la persona le da **play** (`ReproductorVivo.tsx`, usa el aviso del reproductor de Bunny), no al abrir la página: antes la más nueva se contaba sola; (2) en un **canal**, abrirlo cuenta todo lo que muestra (los últimos 50 mensajes) **cada vez** que entra, aunque ya lo hubiera leído antes (`registrarVistas` ya no se limita a lo posterior a la última lectura). Siguen sin contarse las cuentas admin y las de Configuración → Cuentas sin medir (por diseño). No se corrió nada en la base: necesita las migraciones 0102 y 0109 ya corridas.
- **«Lo próximo» (Recorridos) en la última clase abierta sin cuenta:** antes la oferta que Juan enlaza a un curso solo aparecía al terminar el curso entero; en un curso gratis con pocas clases abiertas, quien terminaba la última abierta veía solo «Crear cuenta gratis». Ahora, sin cuenta, al terminar esa última clase va primero la oferta y, con «Seguir con otra cosa», el botón de crear la cuenta; sin oferta cargada queda como antes. La decisión es pura y probada: `dominio/mapa/finDeClase.ts`; el cambio en `LandingCurso.tsx`. Con cuenta y acceso no cambia nada. Mismas etiquetas de medición del cartel (`visto`, `ir`, `seguir`).
- **Sin prueba gratis (decisión de Juan, 09/11/2026):** `diasPrueba = 0` pasa a significar «sin prueba» (antes cualquier valor fuera de 1–90 volvía a 7, y el panel no dejaba poner 0); el valor por defecto de una configuración nueva es 0. Con 0: el botón de la landing para quien no tiene sesión dice «CREAR MI CUENTA Y UNIRME», se esconden la pregunta «¿Cómo funciona la prueba?», la frase de la prueba en «¿Es para mi nivel?» y el dato «N días de acceso sin cargo» de la tira; el aviso de Mi panel para quien no es miembro dice «Tu cuenta gratis» (ya no «Tu prueba terminó»); «Lo próximo» de la membresía muestra solo el precio. Los usuarios actuales siguen con el período abierto (vivos y comunidad) hasta la fecha de corte. **Queda pendiente que Juan ponga 0 en el panel** (Contenido web → Mapa de cursos → Membresía → «Días de prueba»), porque el valor guardado sigue siendo el de antes.
- **Probado:** `npm run typecheck`, `npm run lint` (sin errores), `npx vitest run` (2109 tests en verde) y `npm run mapa`. Mapa, landing de ruta y menú se vieron en el navegador local; el panel de la membresía y el cobro NO se probaron (exigen sesión de admin y Mercado Pago real).
- **Pendiente de Juan:** revisar el panel, prender la membresía y hacer una compra propia; correr `supabase/mirar_subrutas.sql` y `retirar_subrutas.sql`; cargar portadas y textos de las rutas.

## 09/11/2026 — Landing única de rutas, sin subrutas, sin candado por nivel, primera clase gratis, menú «Miembros» e inicio con la membresía

Pedido de Juan: implementar `docs/plan_landing_unica.md` (decisiones y tareas ahí). **Zona crítica tocada con pedido explícito:** `datos/mapa/curso.ts` (la barrera del video del reproductor) y el acceso manual desde el admin. No se tocaron pagos (`mercadopago.ts`, webhooks), mails ni login.

- **Subrutas retiradas del sitio.** `leerSubrutas` (`datos/mapa/subrutas.ts`) devuelve siempre vacío: todo el código trata a las rutas «como siempre, sin subrutas» (sus cursos son sus **módulos**, la ruta se compra entera). `/subruta/[id]` y `/comprar/subruta/[id]` redirigen a la ruta (o a `/mapa`); `iniciarCompra` ya no acepta `subruta` (los pedidos viejos se siguen confirmando por el webhook). Se borraron `LandingSubruta`, `PreciosRutaVenta`/`PreciosSubrutaVenta`, `SeleccionVenta`, `MapaRutaVenta`, `TarjetaPrecioVenta`, `SubrutaBloques` y las pantallas del admin de subrutas (`PanelSubruta`, `DatosSubruta`, `SeccionesSubruta`, `CrearSubrutaDeLaRuta`, `AccesoSubrutas`). **La base no se tocó:** las tablas siguen hasta que Juan corra `supabase/retirar_subrutas.sql` (antes `supabase/mirar_subrutas.sql`). Borrar una subruta no arrastra cursos, clases, videos ni progreso (la clave foránea cae solo en `subruta_cursos`).
- **Reproductor (`datos/mapa/curso.ts`, `LandingCurso.tsx`).** (1) **Sin candado por nivel:** quien tiene acceso a la ruta ve todo; el nivel es solo etiqueta; `marcarCompletada` ya no exige nivel ni guarda `route_unlocks`. (2) **La primera clase de cada ruta se ve gratis y sin cuenta** (`primeraClaseDeLaRuta`, `dominio/mapa/clasesAbiertas.ts`: primera clase publicada del primer módulo publicado; sin marca, una ruta nueva ya nace así). La marca `lessons.abierta` queda solo para cursos gratis del Centro. De esa clase abierta se ve el video y la descripción; el material solo con acceso. (3) **Detrás de un candado** se ofrece **Unirme** (landing `/membresia`, si la membresía está encendida y con precio) o **Comprar la Ruta única** (`/comprar/ruta/N`) y «Ver toda la ruta» (`BotonesCompra.tsx`). El muro también se muestra a una cuenta sin acceso.
- **Landing de ruta rehecha** (`LandingRuta.tsx`, `SeccionesRuta.tsx`, `CaminoRuta.tsx`, `FaqRuta.tsx`, `IconosVenta.tsx`, `estilos/landingruta.css`, textos de fábrica en `contenido/landing-ruta.ts`): portada grande 16:9, camino fijo de módulos con sus clases, cómo funciona + maqueta del panel, lo que hay adentro, comunidad, planes (**Ruta única** y **Membresía**, con tabla), pago desde el exterior por WhatsApp, preguntas, Sobre Juan y cierre. Íconos propios, sin emojis. Los interruptores del editor de la landing siguen valiendo; el eyebrow, título, subtítulo y botón se siguen editando en Contenido web.
- **Mapa `/mapa`:** los nodos de nivel 2 son ahora los **módulos** (siempre visibles, con sus clases y el link a la landing de la ruta); desaparecen `subruta` y `seccion` como tipos. Tests nuevos (0, 1 y 5 módulos, ruta sin portada, «siguiente paso» viejo a una subruta descartado).
- **Admin:** «Sección» → «Módulo» en el árbol y los paneles del mapa de cursos; la caja de portada solo en la ruta (y en cursos del Centro); **acceso manual a la Membresía** en el desplegable de la ficha de la persona, con **30 días, 1 año o sin vencimiento** (`DuracionManual`, `activarSuscripcion`), sin Mercado Pago (el repaso diario solo toca `suscripciones_mp`).
- **Medición:** acciones nuevas de la landing de ruta en `ACCIONES_RUTA` (`hero_ver_precio`, `hero_ver_camino`, `barra_comprar`, `plan_unirme`, `plan_comprar_ruta`, `cierre_comprar`, `exterior_whatsapp`, `faq_abrir`; en la landing de una ruta la RUTA se compra y «Unirme» es solo la membresía) y del candado (`candado_unirme`, `candado_comprar_ruta`, `candado_volver`), con su frase en `etiquetasHumanas.ts` y el recorrido «rutas» de Métricas actualizado (sin la rama de subrutas). Home: `home_hero_unirme`, `home_final_unirme`, `home_barra_unirme`, `home_membresia_*`, `home_tarjeta_*`. Menú: `nav_abrir_miembros` y `nav_calendario|vivos|comunidad`. Puertas: `membresia_exterior_whatsapp`, `membresia_club_bombo`, `membresia_armonia_machete`.
- **Menú:** «Comunidad» → **«Miembros»** (`nav.json`, `fuente: miembros`): sin sesión lleva a la landing de la membresía; con sesión abre un desplegable con Calendario, Vivos y Comunidad (`Header.tsx`, `conMiembros`).
- **Inicio:** «Cuenta gratis» → «Unirme» a la membresía en el hero, el cierre y la barra fija; tarjetas nuevas **Club del Rasgueo** y **Armonía en Comunidad** (más la de la membresía general) en el catálogo; sector nuevo `MembresiaHome` con las tres puertas; se quitó la sección «Comunidad · Con cuenta gratis».
- **Puertas de la membresía:** `LandingMembresia` suma el extra de atractivo (`ExtraPuerta`): el **bombo legüero** en el Club y el **Machete Modal** en Armonía; «Unirme» en los textos; pago desde el exterior por WhatsApp.
- **Probado:** `npm run typecheck`, `npx vitest run` (2136 tests, todos en verde) y `npm run mapa` (el mapa generado de la web se regeneró). **No se revisó en el navegador** (se hace solo con OK de Juan).
- **Pendiente de Juan:** correr `supabase/mirar_subrutas.sql` y luego `supabase/retirar_subrutas.sql`; cargar la portada y los textos clave de cada ruta; precio en dólares (si quiere mostrar «resto del mundo»); revisar la política de reembolsos (la migración 0088 nombra «rutas y subrutas»); mirar todo en el navegador; subir el curso nuevo.

## 09/11/2026 — Portadas siempre 16:9 (admin y home) + prototipo de landing unificada

- **Qué cambió:** `PortadaUploader` (rutas, cursos, subrutas y cohortes del admin) ya no recibe `alto`: la caja es siempre 16:9 (`aspect-video`, máx. `max-w-sm`) y muestra la imagen entera (`bg-contain`), sin recortarla. En la home, `.hm-t-img` pasa de 4:3 a 16:9; la tarjeta del libro conserva 4:3 (su portada es vertical).
- **Por qué:** pedido de Juan: un solo tamaño en todos lados (el 16:9 del Editor IA, portada de curso 1600×900) y priorizar lo funcional sobre lo estético. Las cajas con alto fijo recortaban la imagen.
- **Probado:** `npm run typecheck` y `npx vitest run` en verde. No se revisó en el navegador (se hace solo con OK de Juan).
- **No se tocó:** la landing de rutas, el marco del video de venta (ya era 16:9), el hero de la cohorte, pagos, mails ni login. No se agregó aviso al subir una imagen que no es 16:9 (no se pidió).
- **Prototipo (no está en la web):** `docs/prototipos/landing-ruta-unificada.html`, una landing única de ruta (portada grande 16:9, cómo funciona, qué incluye, comunidad, camino de la ruta, membresía o solo la ruta, preguntas). Todos los textos son borrador de ejemplo. Pendiente de Juan: días de prueba, precios y qué pasa con las subrutas ya vendidas.















## Membresía: días de prueba editables y prueba para las cuentas existentes (07/11/2026)

Pedido de Juan: prueba de 7 días, «que yo los pueda modificar», y que las cuentas que ya existían también puedan probar el curso. Sin tocar el cobro de Mercado Pago.
- `ConfigMembresia` (se guarda en `admin_preferencias`, sin migración) suma `diasPrueba` (cuentas nuevas), `pruebaExistentesDesde` y `diasPruebaExistentes`. Por defecto 7 días (`DIAS_PRUEBA_MEMBRESIA`); un valor fuera de 1–90 vale 7.
- `calcularMembresia`: una cuenta fundadora, dentro de la prueba que Juan abre desde una fecha, queda `prueba` con rutas y comunidad, y **sigue siendo fundadora** (conserva el precio de fundador). Antes y después, las reglas de fundadora de siempre.
- Panel: Contenido web → Mapa de cursos → Membresía, tres campos nuevos. La oferta («Probala N días») y el mail «Tu prueba termina pronto» usan el número del panel; el mail también mira a las cuentas existentes durante su prueba.
- **Pendiente de Juan:** los textos de venta de `contenido/membresia.ts` todavía dicen «15 días» (7 lugares). Son su copy: se cambian cuando él confirme el número final.
- Tests nuevos en `membresia.test.ts`.

## Informe para Claude: cruces, campañas, gente nueva, números raros y listas completas (07/11/2026)

Pedido de Juan: un informe «completísimo» para decidir, sin gastar más CPU de Vercel. Cambios (sin tocar pagos, mails ni login):
- `dominio/analitica/informeCruces.ts` (puro, nuevo): avance por canal y por puerta (personas, cuenta, empezaron, terminaron, vieron venta, compraron); gente nueva del período con la explicación de los «sin dato»; campañas (`utm_campaign` · fuente · medio) con visitas del período y lo que hizo la gente que trajo cada una; «Números para revisar» (un paso de un camino o de «Dónde paran» con más gente que el anterior).
- `PersonaEdtech.campana` (opcional): la campaña de su primera visita con etiqueta (`edtechArmado.ts`).
- `calcularRanking(ctx, w, sinTope)`: el informe trae **todas** las páginas y **todos** los botones medidos (la pantalla sigue cortando en 10/12).
- Tablas compartidas en `informeTablas.ts`. Pruebas: `informeCruces.test.ts`.
- Costo: se calcula solo al tocar el botón del informe; los cruces usan lo que ya se leía y las listas completas son las mismas dos consultas que cuentan en la base.
- **Regla nueva «todo link medido»** (`docs/reglas/metricas.md`): ~75 botones y links públicos marcados con `data-analitica` (menú de arriba y de celular, pie, ingreso/registro/recuperar, panel del alumno, avisos, Centro, reproductor de cursos, testimonios, preferencias, errores) y 6 con `data-sin-medir`. `marcaDeTexto()` arma la etiqueta de los que salen de una lista; prefijos nuevos con nombre en `LUGAR_DEL_PREFIJO`. `linksMedidos.test.ts` impide sumar botones sin marca; quedan 134 viejos en su lista `PENDIENTES` (sobre todo panel del alumno y comunidad), a marcar en la próxima tanda.
- **`utm_content` (la pieza dentro de la campaña):** se toma en la primera página (`ui/origenVisita.ts`), pasa por `registrarEvento.ts` y queda en `eventos_uso.detalle.contenido` de la `sesion_inicio` (sin migración: no se guarda en `contactos`). Marketing → Links para redes suma el campo «Pieza» que lo agrega a los links; el informe muestra la columna «Pieza» en Campañas. Links nuevos en `LINKS_MEDIDOS`: campaña `armonia` (→ `/armonia`, curso Armonía Aplicada) y libro en historias y reels.

## Dos mails automáticos de la membresía, en borrador (04/11/2026)

- **Pedido de Juan:** armar los mails de miembro **en borrador**, para revisarlos y activarlos él.
- **«Tu prueba termina pronto»** (`prueba_1`) y **«Se acerca la fecha de corte (socios fundadores)»** (`fundador_1`): dos automatizaciones nuevas (Marketing → Automatizaciones), **apagadas** de fábrica, con su mail **en borrador** y un texto propuesto con botón «Quiero la membresía». No sale nada hasta que Juan revise el texto, **publique** el mail (Marketing → Mails) y **prenda** cada automatización. Además solo salen con la **membresía encendida** en el panel.
- **Quién entra** (`dominio/marketing/motorAutomatizaciones.ts → debeAvisarPrueba / debeAvisarCorte`, con la MISMA regla que decide el acceso, `calcularMembresia`): el aviso de la prueba, a quien está EN prueba y le quedan 3 días o menos; el aviso de corte, al socio fundador cuando faltan 7 días o menos para la fecha de corte. Nunca a quien ya pagó, a un admin ni a quien se dio de baja. Un mail por persona (clave única `prueba:<id>` / `fundador:<id>`), así correr el motor dos veces no repite nada. Sin fecha de corte cargada, el de fundadores no sale.
- **Variables nuevas** para escribir esos mails: `{{dias_restantes}}`, `{{fecha_corte}}`, `{{precio_membresia}}`, `{{precio_fundador}}`, `{{link_membresia}}` (con su explicación en la ayuda de Mails). El precio sale de donde Juan lo carga: si cambia, el mail cambia solo.
- **Migración 0113** (agrega los dos grupos y siembra las dos plantillas en borrador; aditiva e idempotente). **Tests:** 2132 (eran 2127). Tipos y lint sin errores.
- **Sin hacer:** la **bienvenida a la membresía** editable (al pagar sale hoy el mail de compra genérico de siempre; hacerla editable es un cambio aparte en el flujo de cobro).

## Métricas: «Qué puerta vende más la membresía», solo ventas con recorrido (04/11/2026)

- **Pedido de Juan:** un widget de Métricas que diga qué puerta (Club del Rasgueo, Armonía o directo) convierte más, midiendo **solo las ventas con recorrido**.
- **Cómo mide** (`dominio/analitica/puertasMembresia.ts`, `datos/widgetsPuertasMembresia.ts`): una **alta** es el primer cobro de una suscripción (`ventas.pago_ref = sus:<id>:1`; las renovaciones no cuentan). Se le cuenta a la puerta del **último clic en «Sumarme»** (`membresia_pagar_<puerta>`, `eventos_uso`) que esa persona hizo **antes de pagar**, hasta 30 días atrás. Una venta **sin ese recorrido** (a mano, sin clic registrado) no se le cuenta a ninguna puerta: se dice aparte en la nota del widget, sin inventarle una. Muestra siempre las tres puertas y, al lado de cada una, cuántas personas tocaron «Sumarme» (el otro lado de la conversión): «Club del Rasgueo — 3 de 12 que tocaron «Sumarme»».
- **En el panel:** Métricas → agregar widget → grupo **Ventas** → «Qué puerta vende más la membresía» (7 o 30 días). Las pantallas ya personalizadas no lo reciben solas. Sin las cuentas propias, nombres en palabras, lee en la base con las funciones de siempre (sin `limit` silencioso) y un error no se vuelve cero.
- **Tests:** `puertasMembresia.test.ts` (atribución, ventana, clic posterior al pago, otra persona, sin recorrido) y el caso 10 de `supabase/pruebas_metricas.sql` (solo el primer cobro dentro del período cuenta). Total 2127 tests; tipos y lint sin errores. **Pendiente de Juan:** correr `pruebas_metricas.sql` (tiene que terminar en «PRUEBAS OK: los 10 casos…»).
- **Qué NO mide:** las compras de «Modo prueba» (no son ventas reales) ni las ventas que no pasaron por una landing con clic registrado.

## Tres landings clon y el muro de anuncios en Mi panel (04/11/2026)

- **Tres landings clon (pedido de Juan):** `/membresia`, `/club-del-rasgueo` y `/armonia` son **la misma página** (`componentesmapa/membresia/LandingMembresia.tsx`) con SU puerta fija (`directo`, `club`, `armonia`): solo cambian el eyebrow, la bajada y la etiqueta de cada botón, para que Métricas diga cuál convierte más. **Las tres llevan a la misma pasarela de pago (`/comprar/suscripcion`) y ninguna lleva a otra** (se comprobó que ninguna tiene un link a otra landing). Se quitó el `?p=`: la puerta ya la decide la URL. `/club-del-rasgueo` con la membresía **apagada** sigue siendo la landing de interés de siempre (el formulario de mails); **encendida**, es el clon. `/armonia` apagada no existe para el público (va al mapa).
- **«Lo próximo»:** cada invitación lleva a SU landing (`rutaMembresia`: club → `/club-del-rasgueo`, armonía → `/armonia`, directo → `/membresia`). Los cursos que apuntaban al Club siguen apuntando a la misma URL, que ahora es el clon.
- **Muro de anuncios en Mi panel:** widget nuevo `muro` («Anuncios») en `dominio/panel/widgets.ts`, **primero de la lista y visible para todos**, también para quien ya tenía su panel guardado (propiedad nueva `paraTodos` de `sanearPanel`; si la persona lo oculta, queda oculto). Muestra los últimos 6 anuncios de los canales de tipo `anuncio` de la comunidad **que ESA persona puede leer** (`datos/comunidadMuro.ts`, la misma regla de `dominio/comunidad/permisos.ts`: un anuncio de la sección de miembros o de una cohorte ajena no le llega a quien no corresponde). Se dibuja como el muro de una red social en el celular (`componentesmapa/dashboard/MuroAnuncios.tsx`): una columna de tarjetas con avatar, nombre con insignia PROFE, «hace cuánto · dónde», texto, lo que Juan sumó (imágenes, botones, archivos; reusa `AdjuntosMensaje` y `Avatar`) y «Ver en la comunidad». Se agrega a lo que ya había (no reemplaza nada) y su dato se pide aparte (`acciones/miPanel.ts → obtenerMuro`, nunca lanza). Clics medidos con las etiquetas de siempre del panel (`progreso_abrir_muro`, `progreso_ver_todo_muro`), que Métricas lee como «Anuncios».
- **Ruteo de `/dashboard`:** sin cambios, ya era lo pedido: una cohorte → su cohorte; varias → el índice; ninguna → Mi panel.
- **Tests:** 2116 (eran 2092): muro (permisos por persona, orden, tope, fallos), vista del muro (renderizada a texto, incluido que un anuncio con HTML no se inyecta), widgets y las rutas de las landings. Tipos y lint sin errores.

## La landing de la membresía, el botón «Comunidad» y «Lo próximo» (04/11/2026)

- **Landing `/membresia` rehecha** con el esqueleto de la del EGC (`componentesmapa/membresia/SeccionesMembresia.tsx`, `VideoMembresia.tsx`, `estilos/membresia.css`, textos BORRADOR en `contenido/membresia.ts`): hero, video, testimonios, números, problema con foto, qué incluye, cómo funciona, cuenta gratis contra membresía, sobre Juan, precio, preguntas, cierre y barra fija. El video y los testimonios **no se dibujan hasta que Juan los cargue** (no se inventó ninguno). Titulares en «Sumate a la comunidad»; «membresía» queda como la palabra del pago. El aviso de «apagada» del admin va debajo del hero (arriba lo tapaba el header fijo).
- **Botón «Comunidad» del menú** (`ui/Header.tsx → conComunidad`, `datos/supabase/sesionNav.ts`, regla `destinoComunidad` con tests): con la membresía prendida lleva a la landing a quien no la tiene y a la comunidad a quien sí (pago, prueba, fundador o admin); apagada, a la comunidad de siempre. La cuenta gratis sin prueba entra a su sección gratis desde la landing («Seguir en la comunidad gratis»).
- **«Lo próximo» al terminar un curso lleva a la membresía cuando está encendida:** los cursos que apuntaban al Club del Rasgueo la toman solos (`claveEfectivaDeDestino`, puerta Club), sin reconfigurar cada curso; apagada, el Club sigue como siempre. En **Contenido web → Recorrido** hay dos tarjetas nuevas para elegirla a mano: «Membresía · por el Club del Rasgueo» y «Membresía · por Armonía» (claves `membresia-club` / `membresia-armonia`, destino tipo `cohorte`, **sin migración**). A quien ya paga no se le ofrece; a la prueba, los fundadores y las cuentas gratis sí. La invitación de membresía suma el precio (de `precios_venta`) y lo que incluye.
- **Una sola estética para todas las invitaciones** (pedido de Juan): el cartel ahora **ocupa toda la sección del reproductor** (`estilos/siguiente-paso.css`, tamaños con `cqw` para que se vea igual en el reproductor, en un celular y en la vista previa), con rótulo, título grande, botón y «Seguir». `VistaCartelSiguiente` es la misma vista en el cartel de verdad y en la vista previa del editor de Recorrido.
- **«Mi progreso» → «Mi panel»** (menú del alumno, aviso del editor de la bienvenida y frases de Métricas). La ruta `/dashboard/progreso` y las etiquetas históricas `progreso_*` no cambian, para no cortar el historial.
- **Tests:** 2092 (eran 2069). Tipos y lint sin errores.
- **Sin hacer todavía:** el muro dentro de «Mi panel» (necesita un prototipo antes), que todos aterricen en Mi panel (hoy quien tiene cohorte va derecho a su cohorte: sacar esa regla sin la tarjeta de cohorte en el panel los dejaría sin su acceso principal), el widget «qué puerta convierte más», los mails de miembro y el aviso a la base (el texto es de Juan), y el ajuste de la landing del Club.

## Membresía con débito automático de Mercado Pago + orden de los sistemas de venta (04/11/2026)

- **Pedido de Juan:** la membresía se cobra con **débito automático de Mercado Pago** (lo cobra Mercado Pago, cada mes, el mismo día, como cualquier suscripción), «desde ahora, sí o sí»; y ordenar los cinco sistemas (rutas, subrutas, membresía, libro, cohortes). Reemplaza la decisión anterior de usar el pago único de 30 días como MVP.
- **🔒 Zona de pagos — cómo funciona:** `acciones/compras.ts` ya no manda la membresía por Checkout Pro: `datos/suscripcionesMp.ts → iniciarSuscripcionMp` abre una suscripción sin plan asociado (`POST /preapproval`, `pending`, en ARS, mensual) y redirige al link de Mercado Pago donde la persona autoriza el débito. **Nosotros no cobramos ni contamos nada**: ante cada aviso (`subscription_preapproval`, `subscription_authorized_payment`, o el pago con referencia `suscripcion-<pedido>`) y en un repaso diario (`/api/cron/suscripciones`, 12:00 UTC) **se re-consulta la suscripción a la API** y `reconciliarSuscripcion` deja el acceso como ella dice. El acceso lo sigue decidiendo `subscriptions.expires_at` (`datos/mapa/acceso.ts`, sin cambios): `próximo cobro + 3 días de gracia`.
- **Reglas de oro:** el acceso sale de un cobro aprobado **comprobado** (`summarized.charged_quantity ≥ 1`); si Mercado Pago no informa los cobros no se da acceso y la nota lo dice. Un aviso repetido, perdido o fuera de orden da el mismo resultado (se mira el estado real, no se cuentan avisos). Lo que va **una sola vez** por cobro (venta `sus:<id>:<n>`, mail de bienvenida, pedido confirmado, tarjeta) se reserva con un compare-and-set sobre `suscripciones_mp.cobros`. Cancelar cancela **en Mercado Pago** (si no pudo, la web lo dice: nunca «cancelada» a quien se le va a seguir cobrando) y **conserva lo ya pagado** hasta el próximo cobro. El socio fundador abre la suscripción con el precio de fundador y, después del primer cobro, pasa al precio común (`PUT /preapproval`). Modo prueba: da acceso pero no anota venta real.
- **Archivos:** reglas puras `dominio/membresia/suscripcionMp.ts` (incl. `leerSuscripcionMp`, el único lugar que conoce los campos de Mercado Pago); llamadas en `datos/mercadopago.ts` (`crearSuscripcion`, `consultarSuscripcion`, `consultarCobroDeSuscripcion`, `actualizarMontoSuscripcion`, `cancelarSuscripcionMp`); migración **0112** (`suscripciones_mp`); rama nueva en `webhooks/mercadopago/route.ts` (la de cohortes y pedidos no se tocó); `cancelarSuscripcion` en `datos/mapa/publico.ts`.
- **⚠️ Lo que NO se pudo comprobar sin una cuenta de Mercado Pago** (el tutorial `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md` tiene el checklist): que la respuesta de crear la suscripción trae `init_point`; que existe `summarized.charged_quantity`; a qué corresponde el `data.id` de cada aviso (se maneja de las dos formas); la grafía del estado cancelado (se aceptan las dos). Si algo difiere, se corrige en un solo lugar y nunca se regala acceso. **No abrir la venta («Modo real») antes de hacer la compra de prueba.**
- **Tests:** 2069 (eran 1996). Nuevos: `suscripcionMp.test.ts` (reglas y lectura), `suscripcionesMp.test.ts` (reconciliador, cancelación, alta; Supabase y Mercado Pago simulados), `acciones/compras.test.ts` (`iniciarCompra`, antes sin tests: validaciones, modo prueba, rutas, membresía y precio de fundador), 7 casos del webhook. Tipos y lint del proyecto, limpios.
- **Orden de los sistemas** (`docs/sistemas-de-venta.md`, el mapa que faltaba): textos falsos («las 6 rutas», «1 año» en la membresía, «perdés el acceso de inmediato»); «Suscripción» → «Membresía» en lo que ve la gente (código y base conservan `suscripcion`); `suscripcionVigente` (la regla estaba escrita a mano en 4 lugares); **compras de «Modo prueba» ya no se anotan como ventas reales** (la 0086 lo prometía y `modo_prueba` solo se escribía); se sacó el viejo editor «Precio de suscripción (USD / 30 días)» de Configuración (no cambiaba nada de lo cobrado: un segundo precio de adorno). Cada cosa pendiente de la auditoría está listada en ese documento.
- **Pendiente de Juan:** correr las migraciones **0111 y 0112**; en Mercado Pago, tildar «Planes y suscripciones» en Webhooks (tutorial paso 3); cargar el precio; hacer la compra de prueba y revisar el checklist; mirar el segundo cobro cuando llegue (`suscripciones_mp.cobros` pasa a 2).

## Membresía, primer tramo: reglas, acceso, cobro de fundadores y panel (04/11/2026)

- **Pedido de Juan:** una membresía mensual única (Club del Rasgueo y Armonía como puertas de entrada), con 15 días de prueba para cuentas nuevas, «socios fundadores» para las cuentas que ya existen y bloqueo de vivos y sección de miembros desde una fecha de corte. Plan completo y decisiones: `docs/PLAN_MEMBRESIA.md` (el bloque «Ajuste del modelo» manda). **Apagada de fábrica: la web se comporta como antes** hasta que Juan la prenda en Contenido web → Mapa de cursos → Membresía.
- **Reglas puras (`dominio/membresia/membresia.ts`, 23 tests):** `calcularMembresia` (admin > pago > apagada > prueba > fundadora > bloqueada), `leerConfigMembresia`, `montoDeSuscripcion` (el descuento de fundador vale solo el primer mes y solo si es menor al precio: nunca se cobra de más) y las puertas (`puertaDeMembresia`, `rutaMembresia`). Dos permisos distintos: `comunidad` (vivos y sección de miembros) y `rutas` (las de pago; los fundadores NO las reciben antes del corte).
- **Datos:** `datos/membresiaBase.ts` (lee la configuración de `admin_preferencias`, clave `membresia`, sin tabla nueva; **nunca lanza**: ante un fallo se comporta como apagada), `membresiaAdmin.ts` (guardar, exige admin), `membresiaOferta.ts` (precio de `precios_venta`, el único lugar donde Juan lo carga).
- **Acceso a rutas:** `datos/mapa/acceso.ts` y `datos/mapa/publico.ts` tratan la prueba «como si fuera suscripción» (`tieneAccesoPorMembresia`), sin figurar como «suscripción activa». Apagada, es exactamente lo de antes y no suma consultas.
- **Comunidad:** tipo de espacio nuevo `miembros` (migración **0111**: amplía el `check` de `comunidad_espacios.tipo`); `PerfilComunidad` suma `premium` y `accesoRutas`; `permisos.ts` lo decide (únicos puntos de decisión) con casos nuevos en `permisos.test.ts`. Con la membresía apagada el espacio `miembros` queda abierto: prepararlo oculto.
- **Vivos:** `/comunidad/vivos` muestra «Los vivos son para miembros» sin leer ni firmar ningún video; el calendario de la comunidad no manda el link de la sala ni la grabación a quien no es miembro (`leerCalendarioComunidad(…, esMiembro)`).
- **🔒 Zona de pagos (`acciones/compras.ts`, `componentesmapa/compra/PaginaCompra.tsx`):** el socio fundador paga el precio de fundador el primer mes (`montoDeSuscripcionPara`). El pedido guarda ESE monto y `pedidosConfirmar` compara el pago contra el pedido, así lo cobrado y lo exigido no difieren; la página de pago muestra el mismo monto. Cualquier duda (base caída, error) cobra el precio común. La página de pago de la membresía decía «Acceso por 1 año» (falso: son 30 días): ahora tiene sus beneficios (`BENEFICIOS_MEMBRESIA`); el producto se llama «Membresía». **No se tocó** `mercadopago.ts`, el webhook ni `activarSuscripcion` (el pago único de 30 días que ya funcionaba): el débito automático queda para la etapa 2.
- **Página `/membresia`** (borrador, copy de Juan en `contenido/membresia.ts`): una por puerta (`?p=club|armonia`); apagada va al mapa (el admin la ve para prepararla).
- **Cableado a Métricas:** botones `membresia_registro_{club|armonia|directo}`, `membresia_pagar_{…}` (decisión de compra, en `ETIQUETAS_CRITICAS`: así se ve qué puerta convierte más), `membresia_vivos_conocer`, `membresia_ir_comunidad`; nombres en palabras en `etiquetasHumanas.ts`; lugares «Página de la membresía» y «Pago de la membresía»; caso 9 en `supabase/pruebas_metricas.sql`.
- **Pendiente de Juan:** correr la 0111; cargar el precio; elegir fechas y precio de fundador; **revisar** que renovar antes de vencer reinicia los 30 días (decisión vieja de `constantes.ts`, no acumula): si quiere que acumule, es un cambio aparte en `activarSuscripcion`. **Lo que falta construir** está en `docs/PLAN_MEMBRESIA.md` (tarjeta vistosa de fin de curso, mails de miembro, Mi panel y muro, widget «qué puerta convierte más», landing del Club).

## Landing «Club del Rasgueo»: prueba de interés para una suscripción (02/11/2026)

- **Pedido de Juan:** una landing parecida a Ritmos Folclóricos (con el bombo legüero) que solo junte mails para ver si hay interesados en una suscripción: comunidad, Vivos semanales (sin decir cuántos) y lo que lleva una suscripción. Si se anotan muchos, se arma y se abre paga; si no, a esa lista se le ofrece Ritmos Folclóricos. Todavía no se vende nada.
- **Qué hay:** `/club-del-rasgueo` (`app/(marketing)/club-del-rasgueo`, `componentesmapa/cohorte/club/SeccionesClub.tsx`, textos en `contenido/club-rasgueo-landing.ts` — **borrador**, el copy es de Juan). El formulario es la lista de espera de siempre (`FormularioContacto`, con `leyenda` propia). Clics: `club_hero_anotarme`, `club_anotarme` (crítica en `etiquetas.ts`). No está en el sitemap ni se linkea desde el sitio.
- **Marca de interés (migración 0110, `contactos_intereses`):** cada persona queda marcada `club-rasgueo` (`acciones/contactos.ts` → `datos/interesesContacto.ts`, nunca lanza) y en Marketing aparece la lista **«Interesados · Club del Rasgueo»** (`espera_club`, se escribe como mail personal, igual que las otras esperas). Quien se anota también figura en «Lista de espera (todos los cursos)», porque el contacto nace como `lista_espera`.
- **Cableado a Métricas (pedido de Juan):** producto `club` (tipo gratis, `/club-del-rasgueo`; el id es el prefijo de sus clics) en `PRODUCTOS_INICIALES` y sembrado por la 0110 → pestaña en Métricas → por producto, con su propio camino (`pasosDeProducto`: visita → bombo → botón de arriba → botón del formulario → **se anotaron**). «Se anotaron» es el clic `club_anotado`, que se mide recién cuando el mail se guardó (`FormularioContacto.analiticaExito`); `club_anotarme` es solo el toque del botón. Nombre del lugar en el ranking de páginas, prefijo legible «el Club del Rasgueo», puerta de la pestaña = lista `espera_club`, 9 links para redes con la campaña `club-rasgueo` (Marketing → Links para redes, filtro «Club del Rasgueo»), y `club` suma a `PREFIJOS_ARMADOS` (el test de cableado de etiquetas lo cubre).
- **Bombo:** el marcado verbatim medía `ritmosfolk_leguero_*`, así que los toques del bombo en el Club se habrían sumado a Ritmos. `LegueroDemo` ahora recibe `prefijoAnalitica` (por defecto `ritmosfolk`, el Club pasa `club`) y lo reemplaza al dibujar, sin tocar `marcado-demo.ts`.
- **Recorrido → Club (pedido de Juan: que el curso gratis nuevo mande a la landing):** el Club es un destino más de «Lo próximo». Se guarda como destino tipo `cohorte` con clave `club-rasgueo` (la 0087 solo exige `[a-z0-9-]{2,40}`, **sin migración**); `dominio/mapa/siguientePaso.ts` suma `esClaveDeCohorte`, `nombreDeClave`, `rotuloDeOferta` y su link `/club-del-rasgueo`; el editor (`siguientePasoAdmin.ts`) ofrece la tarjeta «Club del Rasgueo» (final del recorrido, no paga). Para que funcione hay que enlazarlo en Contenido web → Recorrido: curso gratis → Club. **Sin cuenta** el cartel aparece al terminar la última clase solo si TODAS las clases están abiertas (`LandingCurso.alTerminar`); con una cerrada, la persona se topa con el muro y no llega. Se mide como cualquier «Lo próximo»: `curso-N_siguiente_paso_visto` / `_ir`.
- **Pendiente de Juan:** correr la 0110 en el SQL Editor (crea la marca de interesados y el producto `club`). Sin ella la landing anda y el mail se guarda, pero la lista «Interesados · Club del Rasgueo» y la pestaña de Métricas quedan sin datos de esa parte.

## Regalo: «Reabrir» dice el motivo real, sale a cualquiera, y el widget de Métricas va por video (02/11/2026)

- **Pedido de Juan:** «Reabrir el mini-curso» respondía siempre «quedó en espera: tienen que estar publicados el Mail 1 y los 4 videos» aunque todo estuviera publicado; quería reenviar desde el widget de Métricas, ver el regalo por video y distinguir a quienes quedaron en el sistema viejo (5 mails).
- **Reabrir (`datos/regaloReapertura.ts`):** el texto era el mismo para cualquier causa (borrador, video sin publicar, envío cancelado, fallo de Resend). Ahora devuelve `estado` (`enviado|esperando|cancelado|fallo`) + `motivo` concreto (p. ej. «Falta publicar el video 3»). El envío lleva `datos.manual = true`: `envios.ts` lo manda aunque la persona no tenga «acepta» o la automatización Mini-curso esté apagada (la baja se respeta siempre; mail en borrador y videos sin publicar siguen frenando). Anula un Mail 1 pendiente anterior de esa persona para que no salgan dos.
- **Widget Regalo (Métricas):** columnas Mail + Videos 1–4 (verde = dio play, medido por el navegador donde dejó su mail: si miró desde otro, queda gris), etiqueta **SISTEMA VIEJO** (tiene envíos de los mails 2–4) y botón «Reabrir» por fila. La tabla del Embudo sigue por mails.
- **Estados:** `pasosDeEnvios` ahora prioriza el envío que salió cuando hay varios de la misma plantilla (antes una reapertura enviada podía seguir apareciendo «cancelado/esperando»). En el sistema nuevo, «Completó» = recibió el mail 1 y el cierre (antes quedaba «En curso» para siempre porque los mails 2–4 ya no se programan).
- **Ya no se cuentan 5 mails (pedido de Juan):** el curso son el Mail 1 (bienvenida con los videos) y el de cierre; la oferta tiene su lucecita pero no cuenta. Vale para «Completó/En curso/Esperando» y para el filtro de Marketing → Envíos (`seguimiento.ts`).
- **Widget por video:** dos grupos de lucecitas — Mails (bienvenida · cierre · oferta; rojo = cancelado) y Videos 1–4 (verde = dio play; **rojo = le llegó el mail, pasaron las 72 h y no dio play**; gris = todavía no). El plazo se cuenta como `accesoMinicurso`: 72 h desde la alta o desde la última reapertura enviada (`venceAcceso`).
- **Vinculación del navegador:** al abrir el link personal del mail, `ReproductorMinicurso` llama a `acciones/minicurso.ts` y une ese navegador con la ficha (`contacto_visitantes`). Sin esto solo se contaban los plays hechos desde el navegador donde dejó su mail. No es retroactivo: los plays anteriores desde otro navegador no se pueden recuperar.

## Los precios en pesos de las landings salen de la cohorte, no del código (02/11/2026)

- **Pedido de Juan:** al bajar Ritmos Folclóricos de $150.000 a $50.000 en el panel (cohorte → Gestionar), la landing seguía diciendo $150.000 y Ajustes avisaba «la página anuncia X y acá hay Y». Todo lo que muestre un precio debe leer el que él carga ahí. Vale para Ritmos y EGC.
- **Qué cambió:** `/cursos/ritmosfolk` y `/cursos/egc` leen `cohortes.precio_ars` (el mismo que cobra Mercado Pago) vía `proximoGrupo().precioArs` + `dominio/cohortes/preciosArs.ts`; la cuota es el precio / cuotas. Se quitaron `EGC_PRECIO_ARS`, `EGC_CUOTA_ARS`, `RITMOSFOLK_PRECIO_ARS`, `RITMOSFOLK_CUOTA_ARS`. La página de inscripción ya leía de la cohorte.
- **Se eliminó** `contenido/precios-cursos.ts` (y su test) y el aviso de Ajustes: ya no puede haber dos precios. También la compuerta de `datos/productos.ts` que esperaba a que el precio coincidiera para reparar un producto mal nombrado.
- **Sin cohorte abierta** la landing no dibuja la fila de pesos (antes mostraba un precio fijo posiblemente viejo).
- **Pagos:** no se tocó `mercadopago.ts` ni el webhook; el monto cobrado sigue saliendo de la cohorte.

## El ojo de Vivos: cuántas personas vieron cada clase grabada de la comunidad (31/10/2026)

- **Pedido de Juan:** que todo en la comunidad tenga el ojito. Los mensajes de TODOS los canales (anuncios, Desafíos con video, etc.) ya lo tenían desde la 0102; faltaba **Vivos**. Solo lo ve el admin.
- **Cómo cuenta:** una fila por (clase, persona) en `comunidad_vivos_vistas` (migración **0109**, aditiva): «ver» es abrir la clase en Vivos (`AnotarVistaVivo` → `acciones/vivos.ts` → `datos/vivosVistas.ts`). El id de la persona sale de la sesión; solo se anota si la clase está de verdad en Vivos; no cuenta a las cuentas de Juan ni las «sin medir». El número sale de `comunidad_vistas_por_vivo` y se dibuja bajo el título y en cada fila de la lista.
- **Sin la 0109** Vivos anda igual, sin ojo. Sumada a `MIGRACIONES_CONOCIDAS` y a `verificar_migraciones.sql`.
- **Pendiente de Juan:** correr la 0109 en el SQL Editor. Mira solo lo que pasa desde que la corre y se despliega: no hay vistas anteriores.

## Descarga de las clases grabadas hasta un mes después de terminada la cohorte, con cuenta regresiva (31/10/2026)

- **Pedido de Juan:** que los alumnos de una cohorte puedan bajar sus videos hasta **un mes después de terminada**; al terminar, un contador en la sección de la cohorte les avisa que después se eliminan. Juan borra los videos de Bunny **a mano**: el sitio no borra nada.
- **El reloj** (`dominio/cohortes/plazoDescarga.ts`, puro, con tests): la cohorte termina al pasar el día de su última clase cargada (si no hay clases, se estima con inicio + semanas); el plazo son 30 días desde ahí, hora de Argentina. Se calcula al leer, sin migración ni cron.
- **El contador:** `CuentaRegresivaClases` en `CohortePanel` (días que quedan y fecha límite, con link a las clases). Pasado el plazo, una nota dice que ya no están disponibles. No dibuja nada si la cohorte está en curso o no hay clases de Bunny. En «Clases grabadas» hay un aviso con el mismo plazo y el botón «Descargar clase ↓» (`data-analitica` por clase).
- **La entrega** (`datos/descargaClase.ts` + ruta `/dashboard/clases-descarga/[id]`, `server-only`): sesión, inscripción confirmada en ESA cohorte (el id sale de la sesión) y plazo abierto; recién ahí redirige al MP4 del CDN (`datos/bunnyDescarga.ts`, 720p). Un admin baja siempre. Fuera de plazo o ajeno: vuelve al panel sin explicar.
- **Configuración que necesita Juan (no hay descarga sin esto):** en la biblioteca de cohortes de Bunny prender **MP4 Fallback** (solo vale para videos subidos DESPUÉS de prenderlo); en Vercel cargar `BUNNY_CDN_<biblioteca>` (host del pull zone, ej. `vz-xxxx.b-cdn.net`) y nada más: el link se firma con la misma clave del reproductor (`BUNNY_TOKEN_KEY_<biblioteca>`, Bunny muestra una sola Token Authentication Key); `BUNNY_CDN_KEY_<biblioteca>` es opcional por si el CDN tuviera otra. Sin el host el botón no aparece.
- **Durante la cohorte también (pedido de Juan, mismo día):** las clases se bajan mientras la cohorte está en curso y hasta 30 días después de la última clase; solo el contador y el aviso aparecen al terminar. Vencido el plazo, no se baja.
- **Clases 1 a 1 (pedido de Juan, mismo día):** el alumno 1 a 1 baja sus clases **sin plazo** (`entregarClaseIndividual`, ruta `/dashboard/clases-individual-descarga/[id]`: sesión + que la clase sea del alumno de esa cuenta). Juan mirando desde la ficha no ve el botón.
- **Un link por clase:** cada fila de la lista lleva su link «Descargar clase ↓» (cohortes y 1 a 1). Los dos botones de debajo del video («Descargar clase» y «Alternativa») se sacaron el 31/10/2026 porque Juan probó que el de la lista anda.
- **Cómo se entrega el MP4 (prueba, mismo día):** Bunny no deja poner Edge Rules al CDN de una biblioteca de Stream (no hay pull zone editable), así que no puede forzar `Content-Disposition` y el navegador abría el video. Hay DOS modos (`datos/descargaRespuesta.ts`): **A** `proxy` (por defecto) el servidor trae el MP4 y lo entrega como descarga con nombre propio (gasta ancho de banda de Vercel; Hobby: función de hasta 60 s, un archivo grande o una conexión lenta puede cortarse) y **B** `?modo=directo` (link «Alternativa» en la pantalla) redirige al MP4 de Bunny. Juan prueba cuál anda mejor; el otro se saca.
- **Verificado:** `typecheck` y 1.958 tests; mapa regenerado. **No se probó contra Bunny real ni en el navegador.** Dos dudas abiertas: la firma del CDN sigue la fórmula básica de Bunny y no se pudo contrastar; y el navegador puede **reproducir** el MP4 en vez de bajarlo (se arregla con una Edge Rule de Bunny que ponga `Content-Disposition: attachment`).

## Bienvenida de las cuentas nuevas en el panel, con su widget de Métricas (31/10/2026)

- **Pedido de Juan:** un mensaje de bienvenida dentro del panel (no un mail) para quien se registra, que él pueda editar con el tiempo; con video corto, una sola vez, y todo medido: cuántos tocaron «Entendido», cuántos tocaron cada botón nuevo y qué hacen las cuentas nuevas la primera vez que entran. Prototipo aprobado en `docs/prototipos/prototipo-bienvenida-panel.html` (video 16:9 a la izquierda, texto y tres botones en otra caja; botones **CURSOS GRATIS · COMUNIDAD · HERRAMIENTAS** sin subtítulo, porque todavía no se vende nada).
- **Cómo funciona:** arriba de «Mi progreso» (`BienvenidaTarjeta`) aparece la tarjeta hasta que la persona toca «Entendido»: entonces desaparece, el mensaje pasa a «Mensajes» y no vuelve. **Solo para las cuentas creadas después de prenderla** (`bienvenida_desde`; volver a prenderla corre la fecha) y nunca para admins. Hasta «Entendido» el mensaje NO figura en «Mensajes» (`bienvenidaLectura.ts`) y no hay burbuja (la fila nace con `visto_en`).
- **Datos (migración 0108, aditiva; la corre Juan en el SQL Editor):** la bienvenida es UNA fila de `mensajes_panel` (`es_bienvenida`, índice único) con `bienvenida_activa`, `bienvenida_desde` y `video`; en `mensajes_panel_destinatarios`, `tarjeta_vista_en` y `entendido_en`. Sin la migración todo sigue igual y las pantallas avisan cuál falta. Sumada a `MIGRACIONES_CONOCIDAS` y a `verificar_migraciones.sql`.
- **Edición:** Marketing → **Bienvenida** (`EditorBienvenida`, `datos/bienvenidaAdmin.ts`): título, texto, video de Bunny (pasa por `normalizarVideo`, tiene que ser de Bunny) e interruptor. Los tres botones son fijos (`dominio/bienvenida/bienvenida.ts`). La bienvenida no aparece en el Historial de «Mensajes al panel».
- **Métricas:** widget `bienvenida_nuevas` («Cuentas nuevas: qué hacen al entrar», grupo Gente nueva, también en el tablero «Gente que sigue» de fábrica): en **personas**, de las cuentas que vieron la tarjeta en el período: vieron · dieron play · llegaron al final · tocaron algún botón · cada botón · «Entendido» · otro botón del menú del panel. Vieron y «Entendido» salen de la base; los clics, de `eventos_uso` por `user_id`, contando solo lo posterior a haber visto la tarjeta. Sin las cuentas de Juan. Etiquetas: `bienvenida_paso_*`, `bienvenida_entendido`, `bienvenida_video_play/fin/avance_N`; en palabras en `etiquetasHumanas.ts`. Caso 8 en `supabase/pruebas_metricas.sql`.
- **Vista previa (pedido de Juan, mismo día):** botón «Vista previa» en Marketing → Bienvenida: dibuja la MISMA tarjeta (`BienvenidaTarjeta` con `vistaPrevia`) con lo escrito en el formulario, sin guardar. Botones apagados, no lee ni anota nada ni mide; el video se firma con `enlaceVideoDePrueba` (solo admin).
- **Pendiente de Juan:** correr la 0108, cargar el video en Marketing → Bienvenida, prenderla, y probar con una cuenta nueva (la de un alumno; un admin no la ve). Correr `pruebas_metricas.sql` (ahora 8 casos). La maqueta de `/dashboard/bienvenida-prototipo` se borró: el prototipo vive en `docs/prototipos/`.
- **Verificado:** `typecheck` y los 1.946 tests; el mapa de la web regenerado. **No se vio en el navegador** (regla de Juan: lo visual lo mira él).

## Bombo legüero de la landing de Ritmos y del Home: no se podía parar ni se movían los palitos (30/10/2026)

- **Pedido de Juan:** el bombo no se animaba, «Tocar» no se podía parar y el botón tenía que pasar a «Parar».
- **Causa (probada con un navegador real):** al tocar «Tocar», la frase de arriba cambia y React volvía a dibujar el componente; como el bombo se inserta como HTML crudo, **reemplazaba el botón y los palitos por copias nuevas** mientras `bombo.js` seguía manejando las viejas (ya fuera de la pantalla). Por eso el botón no cambiaba, el segundo clic no hacía nada y los palitos no se movían (la animación corría sobre elementos invisibles).
- **Arreglo:** `ui/LegueroDemo.tsx` dibuja el bombo UNA sola vez (`MarcadoBombo`, con `memo` y un objeto fijo), así nada de afuera lo reemplaza. Además el botón dice **«Parar»** en lugar de «Detener» (`APPS/BOMBO/bombo.js`, publicado a `public/herramientas/bombo.js` con `publicar-en-web.mjs`; `useBomboSonando` lee «Parar»).
- **Verificado en Chrome (landing de Ritmos y Home):** «Tocar» → «Parar», los palitos reciben la animación en cada golpe, se corta con el botón y con la barra espaciadora (cero golpes después de parar), vuelve a arrancar, la frase de arriba cambia y la barra fija de la landing muestra «Parar bombo». Sin errores en consola.
- **Para Juan:** en `APPS` quedaron sin commit los cambios de `BOMBO/` (los míos de «Parar» y los que ya tenías).

## Export de las respuestas del cuestionario de ingreso (30/10/2026)

- **Pedido de Juan:** ver todas juntas las respuestas de ingreso (nivel, experiencia, «qué quiere aprender») para decidir los próximos cursos. Antes no se podían exportar juntas.
- **Dónde:** Marketing → Ajustes → Cuestionarios, arriba: «Copiar (para Claude)», «⬇ .md» y «⬇ .csv». Anónimo: cada persona es un número (P001…), sin mails, teléfonos ni nombres; el texto libre sale tal cual. Solo cuentas con cuenta y sin las de Juan. `dominio/analitica/respuestasIngreso.ts` (con pruebas), `acciones/respuestasIngreso.ts`, `marketing/ExportarRespuestasIngreso.tsx`. Sin migración.
- **Aparte, fuera de este repo:** carpeta local `APPS/ANALISIS_OFERTA/` (con su `.gitignore` que impide subir `entradas/` y `salidas/`), con un resumen sin nombres de las 161 notas de clase de Gemini (`salidas/notas_pedagogicas.md`). Ver su `CLAUDE.md`.

## Aviso en la campanita al cargar el video de una clase en Vivos (30/10/2026)

- **Pedido de Juan:** cargó un video en Vivos y no avisó nada. Cargar el ID de Bunny en una clase del Calendario no generaba ningún aviso (solo publicar la fecha, cambiarla, un video del Centro o un mensaje de Juan lo hacían).
- **Ahora:** al guardar el video de una clase que **ya estaba publicada en la comunidad** y todavía no tenía video, la campanita de todas las cuentas dice «Clase nueva en Vivos: <título>» con el botón «Ver la clase» a `/comunidad/vivos` (`datos/calendario/avisoClaseGrabada.ts`, enganchado en `editarEvento`). No repite si ya hubo un aviso igual; no sale para clases 1 a 1; nunca frena el guardado. Cambiar un video por otro no vuelve a avisar. Sin migración. Es un aviso de campanita, no una ventana emergente.
- **Para tener en cuenta:** si la fecha todavía no se publicó en la comunidad, la clase no figura en Vivos y no avisa; si se publica después con el video ya cargado, el aviso es el de «Nueva fecha», no el de Vivos.

## Métricas: quiénes se quedaron, Lo próximo en el camino, informe para Claude y tres automatizaciones más (30/10/2026)

- **Dónde paran** (Métricas → EdTech): cada clase muestra su **duración** (de Bunny) y hay una lista nueva **«Quiénes se quedaron en cada clase»** (personas cuya última clase hecha es esa y no terminaron el curso), con «Escribirles a todos» y «Escribirle» a cada una (lleva a Marketing → Enviar con la persona elegida; no manda nada solo). Ahora solo cuenta las clases **publicadas**, y «terminó el curso» también (una clase en borrador no la ve nadie). Cambios en `edtechParan.ts`, `edtechArmado.ts`, `lecturas.ts`, `VistaParan.tsx`, `MenuEscribir.tsx`.
- **Camino de un curso gratis:** ya existía (Métricas → Por producto → «Curso gratis: …», con visita, play, candado y «Crear cuenta»); se le sumaron los pasos de **«Lo próximo»** (los vieron y tocaron la oferta) en `cursosGratis.ts`.
- **Informe para Claude** (solo Métricas): botones «Informe para Claude» (copia) y «⬇ .md» arriba, junto al período. Arma un Markdown con el contexto del negocio, cómo leer las cifras, las personas por estado/puerta/canal, dónde paran en cada curso, todos los widgets del período (visitas, mails, cuentas, canales, cursos, botones, apps, mails automáticos que salieron, ventas, camino de cada producto), las automatizaciones y lo que se le pide a Claude. **Sin mails, teléfonos ni nombres de personas.** `dominio/analitica/informeGeneral.ts` (con pruebas), `acciones/informeMetricas.ts`, `BotonInformeGeneral.tsx`.
- **Migración 0107** y tres automatizaciones más, apagadas de fábrica y con sus mails en borrador: **Bienvenida a la cuenta** (cuentas creadas en los últimos 3 días), **Llegó a un candado** (cuenta que tocó una clase bloqueada de una ruta o subruta en los últimos 3 días y no compró; una vez por producto) y **Después de comprar** (compra de ruta o subruta en los últimos 3 días; la cohorte tiene su propio flujo y el aviso de pago confirmado sale siempre aparte). Las mira `datos/motorAutomatizaciones.ts` en el cron. «Llegó a un candado» y «Después de comprar» se cancelan si al mandar la persona ya compró.
- **Pendiente de Juan:** correr `0107_automatizaciones_cuenta_candado_compra.sql` (requiere la 0106) y verificarla; escribir y publicar esos 3 mails antes de prender cada una.

## Motor de automatizaciones: interruptor, tres mails nuevos y duración desde Bunny (30/10/2026)

- **Pedido de Juan:** que los mails automáticos se puedan prender y apagar, y automatizar el seguimiento de quien hace un curso gratis y de quien no tiene cuenta. Plan en `docs/plan_mails_automaticos.md` §11.
- ⚠️ **Área crítica de mail.** Cambios en `datos/envios.ts`: (1) lo que está en la cola de una automatización apagada espera, igual que un borrador; (2) «Después de terminar» e «Invitaciones» vuelven a mirar, al mandar, si la persona ya compró o ya tiene cuenta (cancelan si es así); (3) tres variables nuevas llegan desde los datos del envío. El resto del envío (consentimiento, baja, vencimiento a los 7 días, lotes) no cambió, y las tres automatizaciones que ya existían siguen **prendidas** sin tocar nada.
- **Migración 0106** (`automatizaciones_estado` + 6 plantillas nuevas en borrador + los grupos `retomar`, `terminar`, `invitaciones`). Sin ella nada se rompe: las nuevas no existen y prender/apagar avisa qué falta. Juan tiene que correrla en el SQL Editor y verificarla con `supabase/verificar_migraciones.sql`.
- **Motor** (`datos/motorAutomatizaciones.ts`, desde el cron `/api/cron/envios`, antes de mandar): retomar a los 7 días sin avanzar (ventana de 7 a 21), 2 mails al terminar un curso gratis (al terminar y a los 7 días), invitaciones cada 15 días a quien no tiene cuenta (rotación comunidad / curso / oferta, pausa de 60 días tras 3, tope de 150 por corrida). Claves únicas: detectar a la misma persona otra vez no duplica. Solo programa mails de plantillas publicadas y de automatizaciones prendidas. Nunca lanza.
- **Pantallas:** Marketing → Automatizaciones con el interruptor, cuántos mails hay en cola y cuántos salieron en 30 días; los 3 grupos nuevos en Mails; widget de Métricas «Mails automáticos que salieron» (sin reordenar Métricas).
- **Bunny:** `datos/bunnyDuracion.ts` lee la duración con la API de Bunny; `editarLeccion` la completa sola y el editor de clases tiene «Leer duraciones de Bunny» y muestra la duración total del curso. Requiere `BUNNY_API_KEY` en Vercel; ahora figura en el Estado del sistema.
- **Tests:** reglas del motor, interruptor y duración (`motorAutomatizaciones`, `automatizaciones`, `duracion`). 1913 tests y tipos pasan.
- **Pendiente de Juan:** correr la 0106; escribir y publicar los 6 mails nuevos; probar cada automatización con «Enviar prueba» y recién después prenderla; cargar `BUNNY_API_KEY` si no está.

## Revisión del cableado de Métricas y del celular (30/10/2026)

- **Cableado:** se revisó de punta a punta que lo que Métricas lee lo escribe algún botón o página (la prueba cruzada `etiquetas.test.ts` pasa con los recorridos nuevos de Mi progreso), que los widgets del catálogo tienen su cálculo, que los links internos a Marketing apuntan al menú nuevo (`?seccion=enviar|mails|ajustes`) y que el mapa de la web está al día. No se encontró nada roto; 1889 tests y tipos pasan.
- **Celular:** las pantallas de Métricas ya estaban pensadas para el celular (pestañas que bajan de línea, tablas con desplazamiento propio, widgets a todo el ancho, botones para mover en vez de arrastrar). Mejora: los botones del modo (EdTech / Por pregunta / Por producto), del período, de las vistas, de los gráficos y de cada widget pasan a **44 px de alto en pantallas táctiles** (`pointer-coarse:`), sin cambiar nada en computadora.
- **Prueba nueva:** los clics de Mi progreso se leen en lenguaje humano (`etiquetasHumanas.test.ts`).
- **Pendiente de Juan:** mirar Métricas en su celular real (la sesión de admin no se puede abrir desde acá).

## Marketing ordenado alrededor de los mails automáticos, fase 1 (30/10/2026)

- **Pedido de Juan:** que los mails automáticos sean el centro de Marketing, con un panel más simple. Plan y decisiones en `docs/plan_mails_automaticos.md`.
- **Qué cambió:** el menú de Marketing pasó de 7 secciones a 5: **Automatizaciones** (entrada), **Mails**, **Enviar** (antes «Redactar»), **Historial** y **Ajustes** (Botones, Cuestionarios, Variables, Links para redes y el mail para las pruebas, que se mudó desde Variables). Los links viejos (`?seccion=redactar`, `automaticos`, `botones`…) siguen llegando a su lugar (`dominio/marketing/secciones.ts`); los links internos y los textos que nombraban «Redactar» o «Mails automáticos» se actualizaron. Pantalla nueva `ListaAutomatizaciones`: las tres automatizaciones que ya existían, prendidas o apagadas según si sus mails están publicados.
- **Qué NO cambió:** cómo, cuándo y a quién salen los mails (cola, cron, plantillas, consentimiento, borradores). Área crítica de mail sin tocar. Sin migración. Los mails de la comunidad siguen blancos y el resto oscuros (regla de Juan).
- **Sigue (no construido):** el motor de automatizaciones con interruptor propio, los disparadores por comportamiento, los widgets de mails en Métricas (sin reordenarla) y la duración desde Bunny.

## Mi progreso: avance corregido y medición (30/10/2026)

- **Diagnóstico y arreglos:** (1) el avance de «Mis rutas» contaba clases y cursos en borrador, que el alumno no puede ver, así que nunca llegaba a 100%: ahora cuenta solo lo publicado (`dominio/panel/avance.ts`, con tests, usado por `obtenerProgreso`); (2) una ruta de acceso libre se contaba dos veces en «Mi avance general» (como ruta y dentro de «Cursos gratis»): ahora no aparece en «Mis rutas»; (3) las letras de los días de la racha usan hora de Argentina, igual que la racha.
- **Quitado:** `cursos_centro` de `Progreso` (se calculaba y nadie lo leía) e imports sin uso de `datos/mapa/publico.ts`.
- **Medición:** los widgets emiten clics `progreso_personalizar`, `progreso_vista_<widget>_<vista>`, `progreso_abrir_<widget>` y `progreso_ver_todo_<widget>`. Métricas → Recorridos tiene «/dashboard/progreso · Mi progreso» y Usuarios suma «Entraron a Mi progreso». Los clics se leen en lenguaje humano (`etiquetasHumanas.ts`). Sin migración.

## Sin popups ni carteles fijos, y Mensajes del panel rehecho (30/10/2026)

- **Pedido de Juan:** nada de ventanas que tapen el panel ni carteles fijos; un aviso es un aviso, sin categorías; el mensaje que escribe a un alumno tiene que verse en el menú, en la campanita y ordenado en Mensajes.
- **Se quitó:** el modal «Tenés mensajes nuevos» (`AvisoMensajesModal`), el popup «importante» y el cartel fijo «destacado» (`AvisosEmergentes`, y `obtenerAvisosEmergentes`/`emergentesPendientes`), el selector de nivel del compositor de anuncios, el espacio «Destacado» de la campanita, la columna «Cerraron» de las métricas de avisos y el «Nivel X desbloqueado» (`ModalNivel` y el campo `desbloqueo` de `marcarCompletada`; el desbloqueo real de niveles en `route_unlocks` sigue igual). Al terminar un curso de ruta ahora pasa a la clase o curso que sigue.
- **Se sumó:** (1) al publicar en el panel, cada destinatario recibe un aviso en la campanita «Juan te envió un mensaje» con el asunto, que lleva a Mensajes (`datos/mensajesPanelAviso.ts`; es un aviso común, sin migración; reintentar un envío no lo repite); (2) el número naranja de Mensajes en el menú ya no depende del popup: se carga al entrar al panel y se apaga al entrar a Mensajes (`useMensajesNuevos`); (3) la pantalla Mensajes es una sola lista: fichas Todos / De Juan / Tus consultas, botón «Nueva consulta» arriba, tarjetas plegables, la bienvenida (se reconoce por el asunto) abierta mientras es nueva, 5 mensajes a la vista y el resto en «Historial» sin borrar nada (`dominio/mensajes/lista.ts`, con tests).
- **Sin migración.** Las columnas `nivel` y `cerrado_en` quedan en la base sin usarse; si Juan quiere borrarlas, es una migración aparte.
- **Para revisar a ojo (Juan):** mandar un mensaje de prueba al panel de una cuenta y mirar menú, campanita y Mensajes. Quedó sin tocar el pequeño aviso de «mensajes nuevos en otro canal» que aparece dentro de la comunidad (`ComunidadShell`); si también molesta, se saca.

## Fotos de los alumnos en la comunidad, canal por canal (29/10/2026)

- **Pedido de Juan:** los alumnos quieren mandar una foto de su mano o de un ejercicio y no podían. Ahora se elige en Comunidad → Administrar, en cada canal: «Fotos de los alumnos» (al lado de Videos). Apagada por defecto.
- **Cómo funciona:** el alumno ve «Agregar foto» en la caja de escribir (`FotosAlumno.tsx`): hasta **3 fotos** por mensaje, JPG/PNG/WEBP, **5 MB** cada una, **20 subidas por hora**. El servidor lo verifica todo (`subirFotoComunidad` en `acciones/comunidadAdjuntos.ts`; `enviarMensaje`): permiso de escribir, que el canal las admita, que solo sean fotos (nunca botones ni archivos, que siguen siendo de Juan) y que la dirección sea de nuestro bucket `materiales` (`fotosDeAlumno`, `dominio/comunidad/adjuntos.ts`, con tests). Cada alumno borra las suyas y Juan cualquiera (eliminar el mensaje).
- **Migración 0105** (`comunidad_canales.imagenes`, por defecto `false`). Sin ella nada se rompe: ningún canal admite fotos.
- **Pendiente de Juan:** correr la 0105 y prender «Fotos de los alumnos» en los canales que quiera.

## Avisos de la comunidad sin popup, con link a la comunidad, y una sola campanita (29/10/2026)

- **Sin popup:** el aviso automático de lo que Juan publica en la comunidad (`datos/comunidadAvisoAutomatico.ts`) pasó de «importante» (popup) a «normal»: solo campanita. Era invasivo («una pantalla de golpe»). El popup queda para lo que Juan marca a mano en el recuadro de avisos.
- **El link lleva a la comunidad:** un aviso que viene de la comunidad (tiene canal) lleva al canal y al mensaje, no al botón que Juan puso en el mensaje (`ItemAviso.tsx`, `destinoDe`); la acción dice «Ver en la comunidad» y tocarlo cuenta como clic del aviso. El texto del aviso automático ya no toma el botón del mensaje (`dominio/comunidad/avisoAutomatico.ts`, con tests).
- **Una sola campanita:** la de la comunidad (`CampanaAvisos`) se borró; la del header (`CampanaAnuncios`) ya no se esconde en `/comunidad` y muestra lo mismo. Al abrir un canal se avisa el cambio (`ChatCanal.tsx` → `avisarCambioDeAvisos`) para que su número baje al instante. El layout de la comunidad dejó de pedir los avisos que ya no usa.
- **Sin migración.**

## Tablero con un solo control, muestra baja y Métricas más simples (29/10/2026)

- **Tarjetas del Tablero:** se sacaron las flechas ↑ ↓ y el selector de estado (`TarjetaHoy.tsx`, `TableroHoy.tsx`): estado y orden se resuelven arrastrando. Quedan campaña, «＋ Sprint» y «◷ Posponer». Se borró `moverEnColumna` (`dominio/admin/ordenTarjetas.ts`) y sus tests, que solo usaban las flechas. En el celular ya no se puede cambiar el estado de una tarjeta (a pedido de Juan).
- **Muestra baja:** `MINIMO_MUESTRA = 30` y `muestraBaja` (`dominio/analitica/edtech.ts`); la marca celeste «muestra baja» (`MuestraBaja` en `piezas.tsx`) sale junto a «Llegaron» en Pasos entre escalones, en cada producto de la Escalera de valor y en el título de cada curso de Dónde paran. Es solo un aviso: no cambia ninguna cuenta y el «tramo más flojo» sigue pidiendo 6 personas.
- **Métricas más simples, sin borrar nada:** EdTech muestra a la vista Personas · Dónde paran · Escalera de valor; Etapas y Pasos entre escalones quedan en «Más vistas» (`VISTAS_EDTECH.principal`). El tablero de fábrica de «¿De dónde vienen?» pierde las dos curvas que repetían los números de arriba (quien ya lo personalizó no cambia; «Restaurar» vuelve a la versión nueva). El ⓘ de cada widget suma «Para qué sirve» (`dominio/analitica/paraQueSirve.ts`, un texto fijo por widget, borrador para que Juan ajuste). Guía de lectura: `docs/como_leer_metricas.md`.
- **Sin migración.**

## Marketing: la lista de espera ya se puede escribir, y «Elegir a quién» ordenado en fichas (29/10/2026)

- **El bloqueo:** al elegir una lista de espera en Redactar (o con «Escribirles» desde la cohorte), la gente salía como «no lo recibe» porque quien se anota ahí elige «solo avisos de cohortes» y todo lo elegido por grupo se mandaba como campaña de novedades (`consentimiento.ts`). Ahora a quienes se eligen por una **lista de espera, una cohorte o los alumnos 1 a 1** se les escribe como mail tuyo (`personal`, 1 a 1; `seEscribeComoPersonal` en `filtroPersonas.ts`, aplicado en `destinatariosDePara`). La baja se respeta siempre; las demás listas siguen siendo campañas.
- **Fichas en «Elegir a quién»** (`MenuPara.tsx`): Listas de espera · Cohortes · Alumnos 1 a 1 · Rutas · Regalo y libro · Otros · Personas, cada una con una nota de a quién le llega y cómo, y con un numerito de lo elegido. Listas nuevas: «Lista de espera · Curso EGC» y «Alumnos 1 a 1» (los de `alumnos_individuales` con mail y activos). **Cohortes puntuales:** cada cohorte es un botón de tres estados (incluir / excluir); el filtro suma `incluirCohortes`.
- **No hay migración.** Tests nuevos en `para.test.ts` (lista de espera con «solo avisos de cohortes», baja, cohorte puntual, exclusión de cohorte, alumnos 1 a 1, campaña normal).
- **Límites:** «Rutas» sigue siendo «alguna ruta vigente» y «suscripción»: la base de personas no guarda cuál ruta tiene cada una, así que elegir una ruta puntual no se puede todavía.

## EdTech: «hace NaN semanas» en la tabla de personas (29/10/2026)

- **Qué pasaba:** en Métricas → EdTech → Personas, algunas filas decían «hace NaN semanas». La última actividad de la persona (`ultimaHoras`) salía como NaN cuando la hora que mandaba la base (`edtech_actividad_diaria.ultimo`) no se podía leer o faltaba, y `haceCuanto` no lo contemplaba.
- **Arreglo:** si esa hora es ilegible o vacía, la última vez sale del día de esa actividad (`edtechArmado.ts`); `ultimaHoras` nunca es NaN (`null` = sin actividad) y `haceCuanto` ante cualquier valor que no sea número dice «sin actividad». Con tests de las dos cosas.
- **Sin migración.** Si después de esto alguna fila sigue rara, anotar cuál (nombre) para mirar sus eventos en la base.

## Métricas: nombres en palabras y un período para todo (29/10/2026)

- **Nombres humanos (pedido de Juan: «VIDEO 1 de TAL CURSO»):** los rankings ya no dicen `curso 12 play 1` ni «Video 1» a secas. `etiquetaDeBoton` (`dominio/analitica/etiquetasHumanas.ts`) arma la frase («Dio play a la clase 1 del curso «Rasgueo de chacarera»», «Dio play al video 2 del mini-curso «título»», «Tocó «Comprar» la ruta completa (la ruta «Armonía»)») y `datos/nombresDeIds.ts` trae los nombres (cursos, videos del Centro, cohortes, canales, rutas, subrutas, títulos de los 4 videos del regalo). Un id que ya no existe se dice («Un curso que ya no existe (#12)»). Cubre: Botones más tocados, Videos del regalo, Cursos más abiertos, Videos del Centro más elegidos, Dónde paran (EdTech, videos del regalo con su título), el recorrido de una persona (ahora también con rutas y subrutas) y los Favoritos de las métricas de antes. **Páginas más vistas** separa la página de cada curso gratis («Curso gratis: X (página)») en vez de juntarlas en «Cursos» (`lugaresConCursos`, los patrones viajan a la base como los de siempre).
- **Período para todo:** a la derecha de EdTech · Por pregunta · Por producto, «Período: Cada uno · 7 días · 30 días» (se acuerda en el navegador). Con 7 o 30 días elegido, manda sobre TODOS los widgets que tienen período (`Lienzo` → `conRango`; el selector propio del widget se apaga y el período elegido no se guarda en su configuración). «Cada uno» deja todo como estaba. Los widgets de lista (mensajes, comentarios de apps, respuestas de un cuestionario) ahora también respetan el período; «Se enfriaron» y las listas de personas son de estado y no lo tienen.
- **EdTech con período:** con 7 o 30 días solo se ven las personas con actividad en esos días (`ultimaHoras`) y «Dónde paran» cuenta lo que pasó en ese período (visitas y clases completadas); el cartel dice «N de M». Las compras y el recorrido de cada persona no cambian.
- **Pendiente de Juan:** nada (no hay migración).

## Preguntas frecuentes (/faqs) y precio en dólares de la cohorte, solo en el panel (29/10/2026)

- **`/faqs`:** página nueva (`app/faqs/page.tsx`), que vive en la tabla `paginas` (slug `faqs`) y se edita en Configuración → Web → «Legales y preguntas frecuentes», junto a los textos legales. Cada pregunta es un bloque: primera línea = pregunta, resto = respuesta (`dominio/paginas/faqs.ts`, con test). La migración `0104_faqs.sql` deja un borrador con lo que la web ya dice (no pisa nada si Juan ya la editó). Arregla el 404 del enlace «Preguntas frecuentes» de Ajustes de cuenta.
- **Dólares de la cohorte, una sola fuente:** el precio en dólares de cada cohorte vive en `cohortes.precio_usd` (migración `0103`, que además lo completa con los valores de hoy: EGC 240 y Ritmos 160) y se edita en `/admin/cohortes/[id]` («Precio (USD)», al lado del de pesos) y al crear una cohorte. La landing (`PreciosCohorte`), la inscripción (`PaginaInscripcion`/`PagoInscripcion`) y los mensajes de WhatsApp lo leen de ahí (`datos/proximoGrupo.ts`, `dominio/cohortes/preciosUsd.ts`). **Se borraron del código** `EGC_PRECIO_USD`, `EGC_CUOTA_USD`, `RITMOSFOLK_PRECIO_USD` y `RITMOSFOLK_CUOTA_USD`: ya no hay un precio «de siempre» escondido en un archivo. Una cohorte sin precio en dólares no muestra dólares y el exterior solo ve «Escribirme por WhatsApp».
- **No cambia ningún flujo de pago:** Mercado Pago sigue cobrando `precio_ars`; el exterior sigue siendo a mano por WhatsApp/PayPal. Los pesos de las landings siguen en `contenido/*-precios.ts` (no se tocaron).
- **Tolerancia:** sin la 0103 la lectura devuelve «sin precio» y crear/editar una cohorte no se cae (se avisa que falta la migración).
- **Pendiente de Juan:** correr las migraciones 0103 y 0104 en el SQL Editor y leer el borrador de `/faqs`.

## Páginas legales en el servidor (plan Lemon, Fase 1) (29/10/2026)

- **Qué cambió:** `/legal/{privacidad,terminos,reembolsos,aviso-legal,cookies}` leen su texto en el servidor (`datos/mapa/paginasPublicas.ts`, caché con la etiqueta `legales`) y lo traen en el HTML inicial; antes `PaginaLegal` era de cliente y sin JavaScript se veía «Cargando…». Cada página tiene su título y descripción propios (`generateMetadata`) y una página inexistente responde 404.
- **Edición:** `editarPagina` invalida la etiqueta `legales`, así que lo que Juan guarda en Configuración → Legales se ve al instante. Se quitó `obtenerPagina` (acción de servidor sin uso).
- **Prueba:** `componentesmapa/PaginaLegal.test.ts` renderiza la página a HTML y comprueba que el texto está y que no dice «Cargando».
- **No toca pagos, mail ni login.** El resto de la Fase 1 (preguntas frecuentes, «en desarrollo», precios en USD, texto con Lemon) espera decisiones de Juan y la respuesta de Lemon.

## Avisos automáticos: actividad de Juan en la comunidad y novedades de /centro (29/10/2026)

- **Actividad de Juan = campanita + popup, sin selectores:** cada mensaje o video NUEVO de Juan en un canal (no sus respuestas: esas ya le avisan a la persona) crea solo un aviso `importante` para quien puede leer ese canal (`datos/comunidadAvisoAutomatico.ts`, texto en `dominio/comunidad/avisoAutomatico.ts`): canal general o de ruta → todas las cuentas; cohorte → inscriptas y sumadas a mano; libro → solo sumadas a mano; espacio oculto o archivado → nadie; nunca admin. Si Juan arma el aviso a mano con el recuadro de siempre, manda ese y no se duplica. El renglón «mensajes de Juan» de la campanita se oculta cuando ya hay aviso del canal (`anunciosVisibles`).
- **Cambio de regla:** los anuncios ya no son «solo campanita»: llevan popup como todo lo demás (pedido de Juan). Cuando haya más flujo se afina y se le da al alumno la opción de apagarlos.
- **Avisos de /centro, automáticos y con métricas:** «NUEVO VIDEO DE YOUTUBE DISPONIBLE» + título del video (al dar de alta un video; se quitó la casilla del editor) y «NUEVO CURSO GRATIS DISPONIBLE» + nombre del curso (al publicar un curso de Centro «disponible»; no repite, `datos/avisosCentro.ts`). Solo campanita; el botón lleva al video o a la landing del curso. Son avisos de la bandeja: se miden como todos (vistos, leídos, clics, cerrados) en `/comunidad/admin/metricas`, con el título del video o curso al lado.


## Reproductores, YouTube dentro de la web y el «ojo» de la comunidad (29/10/2026)

- **Video sobre el cartel de la comunidad (celular / Instagram):** `.curso-video` (pegajoso bajo el header en celular vertical) se desplazaba sobre lo de abajo. En la landing (`landing-curso.css`) y en `/centro` (`centro.css`) el video queda fijo en su caja y lo de abajo se pinta encima. La invitación a la comunidad (`CtaComunidad`) pasó a ser un sector aparte bajo el marco del video (`LandingCurso.tsx`, `.lc-principal`).
- **`/centro`:** al abrir un video la página se alineaba al centro con el escenario a medio abrir y quedaba corrida de más (el header tapaba las cajas). Ahora `scrollIntoView({ block: 'start' })` + `scroll-margin-top`.
- **YouTube dentro de la web:** el botón del menú Explorar (`nav.json`), el del pie y el de Sobre Juan llevan a `/centro#videos` (la sección tiene `id="videos"`). Solo «Mi canal de YouTube ›» de esa sección abre el canal.
- **El ojo (migración 0102):** tabla `comunidad_mensaje_vistas` (una fila por mensaje y persona) + función `comunidad_vistas_por_mensaje`. Se anota al marcar el canal como leído (`datos/comunidadVistas.ts`), sin contar a las cuentas de Juan (`cuentasExcluidas`) ni al autor. El número solo llega a quien es admin (`MensajeVista.vistas`). Sin la migración, el chat sigue igual y no hay ojo.
- **Pendiente de Juan:** correr la migración 0102 en el SQL Editor.



Pedido de Juan, sobre `ARCHIVO/JNGUITARRA_V2/docs/plan_centro.md` y la muestra aprobada `ARCHIVO/JNGUITARRA_V2/docs/refes/centro-tarjetas/index.html`: la flor de nodos no se entendía para quien llega de YouTube o Instagram.

- **`/centro`** (`app/centro/page.tsx`): ahora se lee en el servidor y llega armada (antes se pedía desde el navegador). Título «Cursos gratis», una **tarjeta grande por curso** (portada del editor, o un dibujo de color si no tiene; nivel, descripción corta si Juan la escribió, «N clases · min»), la **franja del mini-curso por mail** (link a `/regalo`) y los **videos de YouTube**. Cada tarjeta lleva a la landing del curso (`/cursos/<nombre>-<id>`). Un curso `proximamente` o `bloqueada` se ve atenuado y sin link.
- **Videos** (`componentesmapa/centro/VideosCentro.tsx`): filtros por nivel que salen de lo cargado en el editor (solo los niveles con videos, con su cantidad; con un solo nivel no hay filtros), un escenario grande donde se ve el video elegido y una grilla de miniaturas (la miniatura sale del id de YouTube: `miniaturaYoutube`). El reproductor se monta al tocar. Escape cierra.
- **Datos**: `datos/mapa/centroPublico.ts` (caché con la etiqueta `catalogo`; los alta/edición/orden/baja de videos de Centro ahora la invalidan, `videosCentro.ts`). El mapa público trae `descripcion` y `duracion_min` de cada curso (`publico.ts`).
- **Se sacó de `/centro`**: la flor y la lista numerada, el hero con foto, el aviso del curso EGC, las preguntas frecuentes (`FAQ_CENTRO`) y «Volver al mapa». Se borran `CentroView.tsx` y `VideoTutoriales.tsx`. `/mapa` no cambia.
- **CSP** (`next.config.ts`): `img-src` suma `https://i.ytimg.com` (miniaturas) y `frame-src` suma `https://www.youtube-nocookie.com` (el reproductor ya usaba ese dominio).
- **Medición**: tarjetas `centro_tarjeta_<id>`, videos `centro_video_<id>`, mini-curso `regalo_aviso_centro`, canal `centro_youtube`. El camino de Centro en Métricas pasa a: visita → tarjeta de curso → curso abierto → video → mini-curso. La landing `/cursos/<nombre>-<id>` ahora cuenta como `curso_abierto` (`dominio/analitica/eventos.ts`), así las visitas de YouTube entran al ranking.
- **Queda para después**: «Más vistos» y «Para empezar» (con 3 cursos no aportan; hace falta definir umbral), un solo nombre para el mini-curso (copy de Juan; hoy aparece como «Mini-curso por mail», «Encontrá tríadas por todos lados» y «Mini-curso de tríadas»), y registros por fuente (unir el alta con la visita).
- Tests nuevos: `videosCentro` y `eventoDeRuta` (1211 pasan). **Sin ver en navegador.**

## Calendario de la comunidad: ventanita por día y sección «Vivos» con las clases grabadas (28/10/2026)

- **Pedido de Juan:** su primera clase abierta (Meet, grabada con OBS). En el calendario de la comunidad, al tocar un día el link ya no aparece abajo: se abre una **ventanita** (la misma `Ventana` del «Agendar» del admin). El botón **nunca nombra la plataforma** (puede ser Zoom o YouTube): **«Ir a la clase»** antes de subir la grabación, **«Ver clase»** después (lleva a Vivos) y **ningún botón** si la clase pasó sin grabación — el mismo flujo que las cohortes (`meet_url` + `grabacion_url`).
- **Un solo dato nuevo:** `calendario_eventos.video_url` (**migración 0101**, `bunny:<id>`). Se carga en la ficha del evento del Calendario del admin (`DetalleBloque`, campo «Clase grabada (ID del video de Bunny)», junto al del link); `editarEvento` lo valida con `normalizarVideo`/`esVideoBunny` (solo Bunny; vacío = quitarlo). Sin pestaña nueva en Contenido ni campo de vínculo.
- **Qué ve la comunidad:** `EventoComunidad.tieneClase` (solo el hecho; el ID no sale del servidor) y `botonDeClase()` en `dominio/calendario/comunidad.ts` (con test). Si una fecha tiene el link en vivo y el de una lección, el botón usa el link en vivo.
- **Vivos** (`/comunidad/vivos`, link «🎥 Vivos» debajo de Calendario): reproductor + lista, **solo ver** (sin comentarios, descargas ni material). Se arma sola con las fechas publicadas que tienen ID (`datos/calendario/lecturaVivos.ts`); `?v=<id>` elige cuál, sin él la más nueva. La página es de servidor y **firma el enlace en el servidor** (`urlDeReproduccion`, 6 h): no hay server action ni componente cliente nuevo. Lo ven todas las cuentas con acceso a la comunidad; el aviso de cada video nuevo lo da Juan en Anuncios.
- **Retirado:** `DetalleDia.tsx` (el bloque de abajo). No toca pagos, mail ni login.
- **Pendiente de Juan:** correr la migración 0101 en el SQL Editor. Sin ella nada se rompe: no hay clases grabadas y guardar un ID avisa que falta la migración.
- **Pruebas:** typecheck y suite en verde (incluye `botonDeClase`); `mapa-web.generado.json` regenerado. Sin revisar en el navegador (se pregunta a Juan al final).

## Tablero del panel admin: sin «Próxima clase» ni «Próxima acción útil», y el sprint debajo del kanban (28/10/2026)

- **Pedido de Juan:** quitar la línea **«Próxima clase»** («eso ya lo sé de sobremanera»), quitar la tarjeta **«Próxima acción útil»** (ya lo tiene en el tablero de 3 columnas) y mover **lo del sprint debajo del kanban**. Preguntó de dónde salen las «Sugerencias según lo que pasa en la web» (se explicó: `dominio/sprint/sugerencias.ts` con las señales de `datos/sprint/senales.ts`; la tarjeta **se dejó**).
- **Qué cambió** (`/admin`, modo Tareas), con el pedido siguiente de Juan («el tablero siempre arriba de todo, el resto abajo o al costado»): **arriba, el tablero de tres columnas**; a su **derecha**, el panel **«Sugerencias según lo que pasa en la web»**, que **se pliega** (queda una solapa vertical con la cantidad; se recuerda en este navegador) y en pantallas angostas baja debajo del tablero; **debajo**, la franja del sprint, las **campañas** de color (que siguen filtrando el tablero), el aviso de «más de 5 tareas», Resultados y la Reserva de ideas.
- **Arrastrar una sugerencia al tablero:** cada sugerencia es arrastrable; se suelta en una columna (o sobre otra tarjeta, para que quede antes de ella) y se crea ahí la tarjeta (`TableroHoy.traerSugerencia`). `esquemaMision` suma `estado` (por defecto «Falta revisión»), `sumarMision` devuelve el id de la tarjeta y `aceptarSugerencia(s, estado)` la crea en esa columna. **Cambio de comportamiento:** aceptar una sugerencia (por arrastre o con el botón) ahora **también la saca de las sugerencias de la semana** (antes quedaba en la lista aunque ya fuera una tarjeta y se podía aceptar dos veces). En el celular no hay arrastre: siguen «Aceptar» y «Descartar».
- **Qué hacía «Próxima acción útil» que el tablero no:** elegía UNA sola tarjeta (primero las «En revisión», después las de «Falta revisión») y dejaba filtrar por tipo de trabajo (Crear · Lanzar · Analizar). El tablero muestra todas y cada tarjeta lleva su etiqueta de tipo, pero **no tiene un filtro por tipo**.
- **Código muerto retirado:** `ProximaAccion` (`AccionYSugerencias.tsx` pasó a `Sugerencias.tsx`), `proximaAccion()` de `dominio/sprint/misiones.ts` y sus tests, `obtenerPantallaHoy` de `datos/pantallasAdmin.ts` (solo la usaba la línea de la próxima clase; `obtenerResumenHoy` sigue en uso por `adminTarjetas.ts`). La alerta «falta el link de Meet» del tablero no depende de esto.
- **Pruebas:** `sugerencias.test.ts` (panel abierto/plegado, arrastrable, y la columna donde nace una tarjeta), typecheck, lint y suite en verde. Sin revisar en el navegador: el panel pide sesión de admin.

## Home y mapa de cursos nuevos: catálogo por colores, nodos con íconos, herramientas, Ritmos y EGC (28/10/2026)

- **Pedido de Juan:** la home y `/mapa` «no me gustan»: la home tenía que mostrar con colores lo gratis, lo de pago, los niveles, los cursos, el libro y las apps; el mapa, más chico, más lindo y más fácil de navegar. Se armó un prototipo, Juan lo aprobó («me encanta») y se implementó. Regla de Juan para todo: **cada botón y cada cosa nueva va cableada a Métricas**.
- **Home** (`app/(marketing)/page.tsx`): el hero queda con **un solo botón** («Cuenta gratis»; el de Ritmos tapaba la guitarra). Después, la franja, y: **«Todo lo que hay en la escuela»** (`CatalogoHome`, catálogo con el **color del tipo** —gratis, en vivo, ruta, libro, comunidad—, los puntos de nivel y los filtros **Precio** y **Nivel** con su cuenta; se arma con lo fijo y con lo cargado en el editor de contenido: **cursos gratis del Centro y rutas aparecen solos**, `datos/mapa/vitrinaDeLaHome.ts` + `contenido/catalogo-home.ts`) → **herramientas** con el **bombo para probar ahí mismo** (`HerramientasHome`, la demo de `/ritmosfolk`) → **Ritmos Folclóricos** (sección nueva, arriba de EGC) → **curso EGC** → **el libro** (**sin precio**: «Ver el libro» lleva a `/libros`) → **comunidad** → Sobre Juan → cierre. La barra fija «Empezar gratis» no se tocó. Reemplaza a `AprendeGuitarra` y `rutasDeLaHome`.
- **`/mapa`** (`componentesmapa/mapaCursos/`): el gráfico de tarjetas grandes pasó a **nodos redondos** (64 px) con el **ícono de la ruta** (los del editor de contenido; sin ícono, el sol del Centro: **sin emojis**, regla del 26/10), título y nivel. Filas de arriba hacia abajo: *Empezás gratis · Rutas · Dentro de la ruta · Cursos en vivo*. **Filtros Ver y Nivel que apagan sin mover nada**; las listas que se abrían y las secciones ya no están. **Entra entero en la pantalla**: `elegirPorRenglon` prueba cuántos nodos por renglón se ven más grandes dentro de la caja (compu y celular). **Celular: un dedo mueve y dos acercan/alejan** (`useGestosLienzo`, opción nueva `unDedo`). **Animaciones**: los nodos suben escalonados, las líneas se dibujan y las del «siguiente paso» llevan un puntito de luz; con «reducir movimiento» no hay ninguna. **Al tocar un nodo se abre una ficha** (`FichaNodoMapa`: ícono, tipo, nivel, acceso, la bajada que escribió Juan —sin texto no hay párrafo, no se inventa—, lo que viene antes / de qué forma parte / qué incluye, y el botón a su página) y se enciende su camino. Lógica pura y con tests en `dominio/mapa/lienzoNodos.ts` y `vistaMapa.ts` (reemplazan a `lienzoTarjetas.ts`).
- **Bombo** (fuente en `APPS/BOMBO`, publicado con `publicar-en-web.mjs BOMBO`): en la demo (home y `/ritmosfolk`) **se detiene con un clic y con la barra espaciadora** mientras suena (con el foco en el propio botón no vuelve a arrancar); «Detener» se ve oscuro para que se note. Si no suena, el espacio sigue bajando la página.
- **Métricas:** todo con `data-analitica`. Nuevas: `home_precio_*`, `home_catalogo_*`, `home_curso_gratis_<id>`, `home_herramienta_<id>`, `home_herramientas_ver`, `ritmosfolk_home_seccion`, `egc_home_seccion`, `home_comunidad_sumarme`, `home_hero_cuenta_gratis`, `home_final_cuenta_gratis`; en el mapa, `mapa_filtro_tipo_*` (nuevo) y `mapa_ficha_cerrar`, y se conservan `mapa_tarjeta_<tipo>_<id>`, `mapa_detalle_abrir_*`, `mapa_filtro_nivel_*` y los de zoom para no perder la historia. **Etiquetas retiradas** (el botón ya no existe): `ritmosfolk_home_hero` (reemplazada en `ETIQUETAS_CRITICAS` por `ritmosfolk_home_seccion`) y `libro_comprar_home_ars/usd` (salen de «Tocaron Comprar» del libro; los clics viejos quedan guardados). El paso «Hicieron clic en un botón» del recorrido de la home suma los botones nuevos. `recorridosEmitidos.test.ts` acepta también etiquetas armadas como propiedad de un objeto. `npm run mapa` regenerado.
- **Pruebas:** `lienzoNodos.test.ts` y `vistaMapa.test.ts` nuevos; typecheck, lint (0 errores) y suite en verde (1812). **Sin revisar en el navegador**: Juan lo mira primero (regla del 19/10).
- **Revisión visual con Juan (28/10/2026, capturas en compu y celular) y ajustes:** (1) **Home:** las tarjetas salían todas naranjas (un error de orden en el CSS: la tarjeta pisaba el color del tipo) y no usaban las **portadas** de los cursos y las rutas cargadas en el editor: ahora usan `portada_url`; sin portada llevan un fondo suave del color del tipo con el ícono dentro de un anillo punteado, y sin texto cargado dicen lo que tienen («3 cursos», «13 clases»), sin inventar copy. Las fotos de Juan de Ritmos y EGC son verticales (720×1279 y 900×1599) y ocupaban toda la columna: ahora van en 3:2. El banner de la comunidad se ve entero. En celular, tarjetas de a dos. (2) **`/mapa`:** una sola pantalla: título en una línea (la bajada de Juan al lado, solo en compu) y el mapa llena el resto del alto, sin bajar con la barra; **sin «Ver el mapa»** (etiqueta `mapa_hero_ver_mapa` retirada de `ACCIONES_MAPA` y del recorrido) **ni «Sobre Juan»** (`sobre_juan` retirada); el dibujo **crece hasta 1,5×** y **separa los nodos** para usar el ancho (`mejorDisposicion`), con el título de cada nodo a dos renglones fijos para que los niveles queden alineados. Los bloques opcionales de la plantilla (video, qué incluye, etc.) van debajo del mapa, solo si Juan los prendió.
- **Celular (28/10/2026, pedido de Juan):** las secciones nuevas de la home quedaban pegadas al borde (mi `.hm-seccion` anulaba el margen lateral de `.seccion`) y con el texto a la izquierda. Ahora llevan margen y, en pantallas de hasta 800 px, **todo el texto va centrado** (hero, catálogo, herramientas, Ritmos, EGC, libro, comunidad y «Quién enseña»; las tarjetas del catálogo siguen alineadas a la izquierda por dentro). En compu no cambió. La home va envuelta en `.hm-home` para que ese centrado no toque otras páginas.
- **Mini-curso en la home:** su portada es ahora `paso-01.webp` del abanico de `/regalo` (video + PDF reales), no la portada del curso de tríadas.
- **Pendiente de Juan:** el copy de las secciones nuevas (Ritmos, EGC, comunidad, bajada del catálogo y las frases de las fichas de los cursos en vivo) es un **borrador** (`contenido/cursos-en-vivo.ts`, `page.tsx`); y confirmar si los cursos gratis deben tener un ícono propio (hoy usan el del Centro).

## Regalo: vista previa simple, 403 del reproductor, textos del flujo y links por red (17/11/2026)

- **Pedido de Juan:** revisar el flujo de `/regalo`; falta el link para cada red, el de YouTube y el de cada curso gratis; el marco de vista previa dentro del panel «sobra» (alcanza con abrir la página); y los videos daban un 403 siendo admin.
- **Vista previa:** se quitó el marco (iframe) de Contenido → Regalo. Quedan dos links: **«Ver en otra pestaña»** (la página real, como admin) y «Ver y probar los mails».
- **403 de los videos:** la página del mini-curso va con `referrer: no-referrer` (para no filtrar el código personal) y el reproductor de Bunny quedaba sin Referer; si la biblioteca limita los dominios, Bunny rechaza con 403. Ahora el iframe del video manda solo el **origen** (`referrerPolicy="origin"`, sin el código). Causa probable, no comprobada contra la configuración de Bunny: si siguiera, revisar los dominios permitidos de la biblioteca (jnguitarra.com y www).
- **Textos del flujo (borrador, el copy es de Juan):** `/regalo` y su aviso de éxito seguían diciendo «cuatro mails, uno por día» y «mañana llega el segundo»; la casilla de consentimiento decía «4 mails». Se corrigieron a lo que pasa hoy: un mail con el link a los 4 videos, 72 horas. Toca el texto de consentimiento del formulario del mail: revisar con Juan.
- **Links por red:** en Contenido → Regalo, el desplegable «Links del regalo para cada red» (Instagram: bio, automatización, historias, publicaciones, reels; Facebook; YouTube; WhatsApp; Mail). Marketing → Links para redes suma **cada curso gratis del Centro** (`datos/mapa/cursosGratisLinks.ts`, salen de los cursos publicados con clase abierta; campaña `curso-<id>`, la misma del producto de Métricas). `LinksParaRedes` acepta `soloDestino`.
- **Pruebas:** `origen.test.ts` (links de un curso gratis); typecheck, lint y suite en verde (1811).

## Calendario: mostrar u ocultar toda una cohorte en el calendario de la comunidad (17/11/2026)

- **Pedido de Juan:** poder elegir, con una tilde y desde el calendario del panel admin, si una cohorte entera figura o no en el calendario de la comunidad.
- **Qué pasaba:** las clases de las cohortes salían siempre en la comunidad (a quienes son de esa cohorte), sin forma de apagarlas.
- **Qué se hizo:** al abrir **cualquier clase de una cohorte** en el calendario del panel aparece la sección **👥 Comunidad** con la tilde **«Mostrar toda la cohorte … en el calendario de la comunidad»**: vale para **todas** sus clases. Por defecto figuran todas. Ocultarla no avisa a nadie y no toca la cohorte ni su panel; solo cambia lo que se ve en el calendario de la comunidad, **también para Juan** (así ve lo mismo que la gente). En la grilla, las clases de cohorte que figuran llevan la marca 👥, igual que los bloques agregados a mano.
- **Sin migración:** se guarda en los ajustes del calendario (`calendario_ajustes`, clave `cohortes_ocultas_comunidad`, una lista de ids de cohorte). `lecturaComunidad.ts` descarta esas cohortes; `lectura.ts` (admin) marca `enComunidad`.
- **Pruebas:** `comunidad.test.ts` (leer ids válidos sin repetir; ocultar y mostrar sin tocar la lista original); typecheck, lint y suite en verde.

## Mini-curso: «Reabrir el mini-curso» a una persona (17/11/2026)

- **Pedido de Juan:** a una persona se le había cancelado el envío de los últimos 2 videos del regalo y quería mandarle el mini-curso nuevo a mano para que lo pueda ver.
- **El obstáculo:** el acceso dura 72 horas **desde que la persona dejó su mail** y el «Pedí tu link» público **no reinicia el plazo**. Para alguien que se anotó hace días, cualquier link personal (por Redactar o como sea) lleva al cierre, no a los videos. No había forma de reabrirlo.
- **Qué se hizo:** en **Personas → la ficha de la persona** (panel lateral), el botón **«Reabrir el mini-curso»** (con confirmación). Le manda de nuevo el **Mail 1** (con su link personal a la página única) y **su plazo de 72 horas corre de nuevo desde que ese mail sale** (`datos/regaloReapertura.ts`; `accesoMinicurso` lo respeta, y también los videos, que usan el mismo acceso). Solo a esa persona; no toca a nadie más ni su fecha de alta (las métricas no cambian).
- **Sin migración:** la reapertura queda como un envío más del Mail 1 con la clave `minicurso_reapertura:<contacto>:<momento>`; el plazo cuenta desde su `enviado_en`, así que si el mail espera (borrador o videos sin publicar), el reloj no corre. Quien se dio de baja de los mails no recibe nada.
- **Requisitos para que el mail salga:** Mail 1 publicado (Marketing → Mails automáticos) y los 4 videos publicados (Contenido → Regalo). Si falta algo, queda **en espera** y sale solo cuando se publique; la pantalla lo dice.
- **Pruebas:** `regaloMinicurso.test.ts` suma 3 casos (reapertura vigente, reapertura vencida, sin reapertura); typecheck, lint y suite en verde. **Falta probar con sesión** con una casilla propia.

## Calendario de la comunidad rehecho como calendario + «Comunidad» a elección en el calendario de Juan (17/11/2026)

- **Pedido de Juan:** el calendario de la comunidad «es un espanto»: tiene que verse como un calendario, con **vista semanal y mensual**, minimalista, **en una caja con bordes suaves**. Y en su calendario personal del panel faltaba una función para agregar a la comunidad lo que quiere («si yo quiero no figura, o sí; figura lo que yo quiero»).
- **Calendario de la comunidad** (`/comunidad/calendario`): una caja redondeada con el título («noviembre 2026» o «16 – 22 de noviembre 2026»), `‹ Hoy ›` y el selector **Semana | Mes**. **Mes:** grilla de lunes a domingo con las fechas como pastillas suaves (hora y título, con el color de su categoría; en el celular, puntitos de color). **Semana:** en la compu, grilla de horas con los bloques en su lugar y los «todo el día» arriba; en el celular, una lista por día. Tocar un día o un bloque abre **debajo** el detalle de ese día (hora, «A confirmar» o «Confirmada», botones de lección y Meet, con su etiqueta de Métricas). La vista, la fecha y el día viajan en la URL (se puede enlazar y el «atrás» funciona); no necesita JavaScript. Solo se pasa a la comunidad el **color** de cada categoría, nunca su nombre. Se sacó la lista por día anterior y sus ayudas.
- **«Comunidad» en el calendario de Juan** (aclaración: la función ya existía como sección al final del detalle, pero estaba escondida; ahora es evidente y más completa):
  - En el **detalle de un bloque**, la sección **👥 Comunidad** pasó **arriba** y dice «Figura / No figura en la comunidad». **Agregar a la comunidad** lo muestra; **Confirmar fecha** y **Sacar de la comunidad** lo cambian o lo ocultan.
  - Al **crear** un bloque en «Agendar» (otra actividad), hay una casilla **«Mostrar en la comunidad»**.
  - En la grilla semanal y en el mes, los bloques que figuran en la comunidad llevan una marca **👥** delante del título.
  - Los **avisos son opciones**: «Avisar en la campanita» (con popup) y «Avisar también por mail». Antes agregar a la comunidad avisaba siempre; ahora, sin ninguna casilla, la fecha solo aparece en el calendario de la comunidad.
- **Pruebas:** `vistaComunidad.test.ts` (semanas y meses incluso con febrero bisiesto y cambio de año, rangos a traer, anterior/siguiente, título, grilla de horas y posición de los bloques, rutas); typecheck, lint y suite en verde. **Falta que Juan lo mire** (regla: la revisión visual se hace solo con su ok).

## Mini-curso: vista previa del reproductor en Contenido → Regalo y mail de prueba con link real (17/11/2026)

- **Pedido de Juan:** revisar Contenido web → Regalo y poder previsualizar todo: los mails por un lado y el reproductor en Contenido web.
- **Vista previa del reproductor** (`VistaPreviaMinicurso.tsx`): en Contenido → Regalo, el botón **«Ver el reproductor»** abre dentro del editor la **página real** del mini-curso (`/regalo/minicurso/<código>`, en un marco, con la sesión de admin): el reproductor único con los 4 videos, sus niveles y sus PDFs, como lo ve la gente, pero sin el plazo de 72 horas y con los videos sin publicar a la vista. Muestra lo guardado (hay «Recargar» y «Abrir en otra pestaña»); el marco se carga recién al abrirlo. Al lado, el atajo **«Ver y probar los mails»** lleva a Marketing → Mails automáticos, donde cada mail tiene su vista previa y «Mandarme una prueba».
- **Arreglo importante en el mail de prueba:** «Mandarme una prueba» de los mails del mini-curso llevaba un link de ejemplo (`…/minicurso/codigo-de-ejemplo`) que daba «no encontrado», así que no se podía comprobar el recorrido completo. Ahora lleva el **link real** (el del paso 1), con **tu código personal** si tenés ficha de contacto (así se ve el contador de las 72 horas) (`variablesDePruebaMinicurso`, `regaloEnvios.ts`).
- **Arreglo en el acceso:** un admin con un link ya vencido (por ejemplo, el del mail de prueba) veía el cierre en vez del reproductor, contra lo que dice el diseño («el admin entra siempre»). Ahora el admin entra igual; el público sigue viendo el cierre pasadas las 72 horas (`accesoMinicurso`).
- **Textos corregidos** en el editor del paso: «Página del mini-curso» (antes «Link para el mail») y «lo que cargues se ve debajo del video» (antes «el primero va en el mail»).
- **Pruebas:** `regaloMinicurso.test.ts` (5 casos del acceso: vigente, vencido, admin con link vencido, sin código/admin, código mal formado y baja); typecheck, lint y suite en verde.

## Mini-curso: el panel de Mails automáticos y Contenido → Regalo muestran lo que realmente se manda (17/11/2026)

- **Qué pasaba (omisión mía):** al pasar el mini-curso de 4 mails a 2 (con los 4 videos en una sola página) cambié el envío y la página pública, pero **no el panel**: «Mails automáticos» seguía listando los 6 mails con la descripción vieja («Son 5 mails… los 4 primeros llevan su video») y Contenido → Regalo seguía hablando de «una página por paso». Juan lo vio y pensó que no se había hecho.
- **Qué cambió (solo el panel; no se tocó el envío ni los textos de los mails):** Marketing → Mails automáticos muestra solo los mails que se mandan: **Mail 1 · Bienvenida (el link a los 4 videos)**, **Mail 2 · Cierre (a los 3 días)** y **Oferta (se programa aparte)**. Los `minicurso_2`, `_3` y `_4` **ya no figuran** (`MAILS_MINICURSO_RETIRADOS`); sus filas siguen en la base porque el seguimiento por persona lee lo que ya salió. La descripción del grupo y el texto de Contenido → Regalo se reescribieron para el modelo nuevo («Ver página» muestra cómo ve la gente el reproductor único).
- **Para editar y previsualizar:** cada mail se abre desde Marketing → Mails automáticos (texto, botones, «Vista previa» y «Mandarme una prueba»); los 4 videos y sus PDFs, en Contenido → Regalo; la página, con «Ver página».
- **Pruebas:** `regalo.test.ts` (qué mails figuran y cómo se llaman); typecheck, lint y suite en verde.

## Centro: los videos van del más nuevo al más antiguo (17/11/2026)

- **Pedido de Juan:** los videos de YouTube de `/centro` se ven bien, pero los nuevos tienen que ir arriba, de más nuevos a más antiguos.
- **Qué pasaba:** un video nuevo se agregaba **al final** de su caja (Básico, Intermedio, Avanzado) y el orden se manejaba a mano con las flechas ↑ ↓ del editor.
- **Qué cambió:** el orden es siempre el de alta, del último al primero (`masNuevosPrimero` en `dominio/mapa/videosCentro.ts`, por `id` descendente), tanto en «Todos» como en cada filtro por nivel y en el editor (Contenido web → Centro). Un video que se mueve de caja conserva su lugar en el tiempo. También ordena así la lista de destinos de «Lo próximo» (`siguientePasoAdmin.ts`).
- **Se sacó** lo que ya no tiene sentido: las flechas ↑ ↓ del editor, la acción `moverVideoCentro` y el cálculo del «último lugar» al crear o cambiar de caja. La columna `centro_videos.orden` **queda en la base sin uso** (sin migración; se puede borrar más adelante). Los videos que ya estaban se ordenan por su fecha de alta: la acomodación manual que hubieran tenido se pierde.
- **Pruebas:** `masNuevosPrimero` y el orden por caja en `videosCentro.test.ts`; typecheck, lint y suite en verde.

## Centro: aviso en la campanita al agregar un video de YouTube (17/11/2026)

- **Pedido de Juan:** que al agregar un video en la sección YouTube del Centro avise a todos en la campanita.
- **Qué hace:** en el editor de «VIDEO TUTORIALES» (Contenido web → Centro), el formulario de alta tiene la casilla **«Avisar a todas las cuentas en la campanita»**, **prendida de entrada** (se destilda para agregar un video sin avisar). Al guardar, sale un aviso «Nuevo video en el Centro: <título>» con el subtítulo (o la caja: Básico, Intermedio, Avanzado) y un botón «Ver el video» que lleva a `/centro`. Nivel **normal** (solo campanita, sin popup ni cartel), a todas las cuentas, con el mismo `publicarAviso` de siempre (que además mide quién lo vio y tocó el botón en Comunidad → Administrar → Métricas).
- **Reglas:** solo al **crear** (editar, mover o borrar un video no avisa); el video se guarda primero y, si el aviso falla, se dice («El video se guardó, pero el aviso no se pudo mandar») sin deshacer nada; al terminar, el mensaje dice a cuántas cuentas llegó. El Centro es público: quien no tiene cuenta no tiene campanita y lo ve igual al entrar. Sin migración nueva (usa la 0071 de avisos, ya corrida).
- **Pruebas:** `avisoDeVideoCentro` en `videosCentro.test.ts`; typecheck, lint y suite en verde. **Falta probar con sesión:** agregar un video con la casilla prendida y mirar la campanita de una cuenta de alumno.

## Comunidad: se pueden corregir las fotos, el botón y los archivos de un mensaje (17/11/2026)

- **Pedido de Juan:** armó un mensaje con una imagen y un botón, lo envió, el botón no salió y no había forma de agregarlo después: editar solo cambiaba el texto.
- **Qué pasaba:** (1) el botón se arma escribiendo su texto y su link y **hay que tocar «Agregar botón»**; si se enviaba sin tocarlo, el mensaje salía sin botón y sin ningún aviso. (2) `editarMensaje` solo guardaba el texto.
- **Qué cambió:** en **Editar** (menú ⋯ del mensaje, solo Juan y solo en canales con «Fotos y botones» prendido) ahora aparece el mismo constructor de adjuntos de la caja de escribir: se puede **sumar, cambiar o quitar** la imagen, el botón y los archivos, además del texto. `editarMensaje` acepta `adjuntos`: si vienen, **reemplazan** a los del mensaje; si no vienen, no se tocan; solo Juan y solo donde el canal los admite (lo verifica el servidor, el navegador no decide). Un alumno sigue editando solo el texto de lo suyo y nadie edita el mensaje de otro.
- **Botón sin agregar:** si hay un botón escrito (texto o link) al que no se le tocó «Agregar botón», el constructor lo avisa en amarillo y **Enviar / Guardar se frenan** con un mensaje que lo explica, en la caja de escribir y al editar. Ya no se pierde en silencio.
- **Límites que quedan:** el aviso de la campanita y el mail ya enviados **no se corrigen** al editar el mensaje (la campanita y el popup se armaron al publicar; el mail sale de lo que tenga el mensaje en el momento de «Enviar por mail», así que si se corrige antes de mandarlo, sale corregido). Se mantiene el máximo de 10 adjuntos y 1 botón.
- **Pruebas:** `comunidadEditar.test.ts` (8 casos: sumar el botón olvidado, quitar, no tocar sin adjuntos, alumno, canal sin adjuntos, mensaje ajeno, link peligroso, dos botones); typecheck, lint y suite en verde. **Falta probar con sesión:** editar un mensaje propio de un canal con adjuntos y sumarle un botón.

## Tablero: Tareas y Sprint unificados en un solo panel (17/11/2026)

- **Pedido de Juan:** las dos tablas (Tareas y Sprint) hacían casi lo mismo y trabajar con las dos era tedioso; además un sprint cargado no se podía editar ni eliminar y el cierre obligaba a completar un cuestionario. Decisión: **las misiones del sprint son las tarjetas de Tareas**, y el sprint y las campañas son una capa encima. Ideas queda como está.
- **Migración `0100_tablero_unificado.sql`:** `admin_tarjetas` suma `sprint_id`, `campana_id`, `modo`, `area`, `origen` e `idea_id`, y **copia las misiones existentes** a tarjetas (pendiente y bloqueada → Falta revisión, en curso → En revisión, hecha → Resuelto; clave `mision:<id>`, idempotente). `sprint_misiones` **no se borra** (queda de respaldo, sin uso). Sin la migración el tablero sigue andando y el panel del sprint avisa qué falta. `plan_leemon.md` pasa a la `0101` y la suscripción a la `0102`.
- **Un solo tablero** (`/admin`, modo Tareas): arriba la franja del **sprint** (editar, eliminar, cerrar, «Solo las del sprint»), las **campañas** (que ahora se pueden editar y filtran el tablero), la **próxima acción** y las **sugerencias**; después las 3 columnas de siempre (Falta revisión, En revisión, Resuelto) y abajo los **resultados** (widgets) y la **reserva de ideas**. Cada tarjeta puede llevar campaña, tipo (crear, lanzar, analizar) y estar o no en el sprint (＋/− Sprint). `?modo=sprint` (un link viejo) abre Tareas. Se eliminaron `PantallaSprint` y `ColumnasMisiones`.
- **Lo que se arregló del flujo del sprint:** un sprint se **edita** (título, inicio, duración) y se **elimina** (sus tarjetas quedan como tareas sueltas, no se borran); el **cierre es opcional**: se cierra con todo en blanco y solo se guarda el cuestionario si se escribió algo o se eligió una decisión (la decisión se puede destildar). Al empezar un sprint ya no se mezclan todas las tareas sueltas: solo se traen, si se pide, las que quedaron sin resolver del sprint anterior.
- **Calendario:** la bandeja ofrece las tarjetas del sprint (y las que tienen fecha) en vez de leer la tabla vieja; las ya agendadas como `mision:<id>` no se vuelven a ofrecer. El 🎯 de las fichas (💡🎯📅) ahora crea una tarjeta («Sumar al tablero como tarea»); en las tarjetas del propio tablero se sacó porque una tarjeta ya es una tarea.
- **Pruebas:** `sprint.test.ts` y `modosTablero.test.ts` actualizados (próxima acción con los estados de Tareas, cierre opcional); typecheck y suite en verde. **Falta probar con sesión:** correr la `0100`, ver que las misiones aparecieron como tarjetas, crear/editar/eliminar un sprint, cerrar uno sin completar el cuestionario, filtrar por campaña y por «Solo las del sprint».

## Suscripción: precios y diseño escritos en `plan_leemon.md` (17/11/2026)

- **Decisión de Juan:** **$ 15.000 por mes** en Argentina (Mercado Pago) y **USD 20 por mes** en el exterior (Lemon). **No se construyó nada de pagos** (Fase 5 del plan del embudo gratis): solo documentación.
- **Qué se escribió:** §11 de `docs/plan_leemon.md` con el estado real del código (hoy es un pago único de 30 días que no se renueva), qué incluye, las dos vías de cobro, el modelo de datos (migración `0101_suscripciones.sql`, sin escribir), las reglas de acceso (alta, renovación, cobro rechazado, baja), el interruptor y el CTA, la medición con los widgets existentes, las pruebas, el orden de trabajo y las decisiones abiertas de Juan. Lo no confirmado contra la documentación de Mercado Pago y de Lemon quedó marcado «a verificar».
- **Cambios de numeración:** la migración de Lemon pasa de `0095` a `0100` (del `0095` al `0099` ya se usaron en la comunidad, el mini-curso y el calendario); la suscripción queda en `0101`. Se corrigieron las referencias en `plan_leemon.md`. La fila «Suscripción» de la tabla de alcance (§2) ahora lleva los precios.

## Calendario de la comunidad: fechas que Juan publica (17/11/2026)

- **Pedido de Juan (Fase 4):** «un espacio en la comunidad del lado izquierdo, básico, para ver eventos de mi plataforma». Es un ítem **📅 Calendario** fijo arriba del menú de la comunidad (`/comunidad/calendario`): una lista por día, de a un mes, con flechas. Solo lectura.
- **Qué se ve:** las fechas que Juan **publica** y las clases de **la cohorte de cada persona** (salen de Cohortes, no se copian; Juan ve todas). Cada fecha muestra su hora, si está «A confirmar» o «Confirmada» y, si Juan los cargó, los botones «Abrir la lección» y «Entrar al Meet» (etiqueta de Métricas `calendario_abrir_link`, con su caso 7 en `pruebas_metricas.sql`). Las notas, los alumnos y las clases 1 a 1 **nunca** llegan acá: es una consulta aparte (`datos/calendario/lecturaComunidad.ts`) que las excluye por la propia consulta.
- **Migración `0099_calendario_comunidad.sql`:** `calendario_eventos.publicado_en`, `confirmado_en`, `link_leccion`, `aviso_id`. Sin ella el Calendario de Juan sigue igual y la comunidad no muestra fechas. `plan_leemon.md` pasa a la `0100`.
- **Juan, en el detalle de un bloque:** sección «Comunidad» con **Publicar** (más un link de lección opcional), **Confirmar fecha** y **Sacar de la comunidad**. Al publicar sale un aviso en la **campanita de todas las cuentas con popup** (una sola vez por persona) y, **solo si Juan lo tilda**, también por mail por el mismo envío por tandas de Redactar. Si después cambia el día o la hora de una fecha publicada (editar o arrastrar), sale un aviso «Cambió la fecha» (solo campanita). No se puede publicar una clase 1 a 1.
- **No incluido (no se pidió o queda para otra vuelta):** el **recordatorio automático por mail el día anterior** a las 10:00 (el cron no tiene sesión de admin y el envío por tandas la exige; hoy el mail sale solo al publicar), la visibilidad por cohorte de una fecha publicada a mano (hoy una fecha publicada la ven todas las cuentas), la vista de grilla mensual y publicar las **aperturas de cohortes**. Cancelar una fecha publicada no avisa (se puede «Sacar»).
- **Pruebas:** `comunidad.test.ts` (estados, agrupar por día, textos de aviso, cambio de fecha, meses); typecheck, lint y suite en verde. **Falta probar con sesión:** publicar una fecha, verla desde una cuenta de alumno (y desde una de cohorte), el popup, el mail a una casilla propia y el aviso de cambio de fecha.

## Comunidad: Desafíos con video de hasta 30 s (17/11/2026)

- **Pedido de Juan (Fase 3):** los alumnos suben un video de desafío, le llega a su campanita, lo ve en el panel de la comunidad, comenta y puede contestar con otro video de 30 s. **Sin moderación previa**: se publica directo.
- **Cómo es:** un Desafío es un canal de charla común con el interruptor **«Videos»** prendido en Administrar → Espacios (con su duración máxima, 30 s por defecto). No se activó ningún tipo de canal nuevo. El alumno sube desde la caja de escribir («Subir un video de hasta 30 s») y Juan, además, desde el menú ⋯ de cualquier mensaje: **«Responder con video»**. Quien no es admin acepta (casilla obligatoria) que su video se vea en la comunidad: se guarda con su fecha.
- **Migración `0098_comunidad_desafios.sql`:** `comunidad_canales.videos` y `video_max_segundos`; `comunidad_mensajes.video`, `video_segundos` y `video_consentimiento_en`; tabla `comunidad_video_subidas` (qué video autorizó el servidor y a nombre de quién; RLS sin policies). Sin ella todo sigue igual. `plan_leemon.md` pasa a la `0099`.
- **Bunny (biblioteca aparte):** `datos/bunnyDesafios.ts` es el único archivo que habla con la API (crear, firmar la subida TUS, leer la duración, borrar). Variables nuevas, solo en Vercel: `BUNNY_LIBRARY_DESAFIOS`, `BUNNY_API_KEY_DESAFIOS` y `BUNNY_TOKEN_KEY_<id de la biblioteca>`. Firma TUS y endpoints verificados contra la documentación de Bunny. El archivo viaja **directo del navegador a Bunny** (`subirATus.ts`, sin librería) porque Vercel corta cuerpos grandes.
- **Seguridad:** la duración la lee el servidor de Bunny (no el navegador) y, si pasa del tope, **borra el video**; un video solo se publica si lo autorizó el servidor para esa persona y ese canal, una vez, dentro de las 6 horas; límite de 6 subidas por hora (Juan sin límite); el enlace del reproductor se firma al leer los mensajes, nunca se guarda. Eliminar un mensaje con video **borra el video de Bunny**.
- **Campanita de Juan:** no se tocó: ya muestra toda la actividad de la comunidad (`avisosAdminComunidad.ts`), así que un video de un alumno le llega solo.
- **No incluido (no se pidió):** borrado automático a los 30 días y descarga previa (el plan original los mencionaba). Hoy el video se borra al eliminar el mensaje. Los videos subidos y nunca publicados quedan huérfanos en Bunny; no hay limpieza automática todavía.
- **Pruebas:** `video.test.ts` (tope de duración, tipos de archivo, estados de Bunny); typecheck y suite en verde. **Sin probar contra Bunny real**: falta crear la biblioteca y cargar las variables; después probar la subida de un video corto y uno de más de 30 s, la reproducción y el borrado.

## Comunidad: «Se puede comentar» por canal y «Sin ver» en los avisos (17/11/2026)

- **Pedido de Juan (Fase 3 del plan del embudo gratis):** poder dejar un canal como cartelera y saber cuántos no vieron un aviso.
- **Migración `0097_comunidad_comentarios.sql`:** `comunidad_canales.comentarios` (por defecto `true`: todo sigue igual). Registrada en `MIGRACIONES_CONOCIDAS` y `verificar_migraciones.sql`. Sin la migración todos los canales admiten comentarios. `plan_leemon.md` pasa a la `0098`.
- **Regla (servidor, `dominio/comunidad/permisos.ts`):** con `comentarios = false` los miembros leen y **no** escriben (tampoco responden ni editan); Juan sí. Interruptor «Se puede comentar» en Administrar → Espacios, junto a «Fotos y botones» y «Enviar por mail». Test nuevo en `permisos.test.ts`.
- **Avisos vistos:** el dato ya estaba medido y se mostraba en Comunidad → Administrar → Métricas («Vieron», «Leyeron», «Botón», «Cerraron»). Solo se sumó la columna **«Sin ver»** (llegó a − vieron). Sin migración ni cambios en Métricas generales.
- **Desafíos con video (Fase 3, punto 2):** **no empezado**. Necesita decisiones de Juan (moderación mínima, biblioteca de Bunny aparte) — ver `docs/pendientes.md`.

## Mensajes de Juan al panel del alumno, desde Marketing → Redactar (17/11/2026)

- **Pedido de Juan:** poder escribirle a los alumnos dentro de la web (hoy Mensajes es solo alumno → Juan). En Redactar se elige **Mail · Panel · Ambos**, el mensaje puede llevar un **cuestionario** y el alumno puede **responder**. Decisiones de Juan: vive en su sección Mensajes (no en la campanita), puede contestar a la respuesta y la baja de mails **no** corta el panel.
- **Migración `0096_mensajes_panel.sql`** (la corre Juan en el SQL Editor): `mensajes_panel`, `mensajes_panel_destinatarios` (visto · leído · respondido, único por persona), `mensajes_panel_respuestas` (hilo) y la columna `cuestionario_respuestas.mensaje_panel_id`. RLS activa sin policies: todo por el servidor, siempre filtrando por la sesión. Sin la migración Redactar sigue mandando solo mail y el selector lo avisa. Registrada en `MIGRACIONES_CONOCIDAS` y `verificar_migraciones.sql`. `plan_leemon.md` pasa a la `0100` (ver Calendario 17/11).
- **Redactar:** `SelectorCanal` (debajo del «Para») y el conteo por canal («N reciben el mail, M en el panel, K solo por mail»). El panel le llega a quien tiene cuenta (sin admins) aunque esté de baja. «Ambos» liga el mensaje al envío de mail (`envio_id`, índice único): reintentar no duplica. El mail por tandas (`iniciarEnvio`/`avanzarEnvio`) **no se tocó**; con cuestionario, el mail suma un botón `/c/<slug>?t={{token}}` en el primer botón libre (`cuestionarioEnMail.ts`).
- **Alumno (`/dashboard/mensajes`):** sección «Mensajes de Juan» arriba de «Escribile a Juan» (no aparece sin mensajes): se abre para leer (queda leído), botón opcional, cuestionario embebido (una sola vez, queda «Respondido»), hilo y caja para responder (5 por minuto). La burbuja del menú y el aviso suman los mensajes nuevos de Juan (`mensajesAlumno.ts`); las `{{variables}}` del texto se resuelven con el nombre del alumno. `respuestasCrudasDe` pasó a `dominio/cuestionarios.ts` para compartirlo.
- **Admin:** Marketing → Historial → «Mensajes al panel»: cuántos reciben, vieron, abrieron y respondieron; al abrir uno se ve quién respondió (texto y cuestionario) y se le contesta ahí; al contestar, el mensaje vuelve a figurar como nuevo para esa persona. No se tocó ningún panel de Métricas.
- **Pruebas:** `mensajesPanel.test.ts` (canales, limpieza, a quién llega, conteos); typecheck y 1.751 tests en verde. **Pendiente de probar con sesión:** Panel solo, Ambos y mail con cuestionario contra una cuenta de prueba y una casilla propia (el mail es área crítica: comparar contra `v-estable-pagos-mail-login-2026-09-14`). «Mandarme una prueba» sigue mandando solo el mail.

## Mini-curso del regalo: de 4 mails a 2, con reproductor único y 72 horas (17/11/2026)

- **Pedido de Juan:** los 4 mails eran mucha fricción (sus métricas: casi nadie abría el 4.º). Se modifica el mini-curso que ya existe, sin armar nada de cero: **un mail** con la página de los 4 videos y, a los 3 días, **un mail de cierre** con cuestionario e invitación a la comunidad. El acceso dura **72 horas desde que la persona deja su mail**.
- **Qué cambió:** `/regalo/minicurso/[slug]` ahora muestra un reproductor único con la lista de los 4 videos (nivel por video, PDF de cada uno y contador). Entra quien trae el código personal del mail (`?t=<contactos.token>`); pasadas las 72 h ve el cierre (crear cuenta gratis); sin código, un formulario para que le reenvíen el link (una vez por día, sin reiniciar el plazo). El admin entra siempre. La decisión es del servidor (`datos/regaloMinicurso.ts`) y el enlace firmado de Bunny (`regaloEnlace.ts`) se niega fuera de plazo.
- **Mails:** `PASOS_MINICURSO` queda en 2 (`minicurso_1` al instante y `minicurso_5` como cierre a los 3 días). `minicurso_1` espera a que los 4 videos estén publicados y lleva el link personal. El texto de las plantillas **no se tocó** (lo escribe Juan). Los links viejos de cada paso siguen sirviendo de «puerta».
- **Migración `0095_minicurso_unico.sql`** (la corre Juan en el SQL Editor antes de publicar): columna `regalo_pasos.nivel`, cierre a 3 días (solo si seguía en el valor de fábrica) y cancela los envíos pendientes de `minicurso_2`, `_3`, `_4` y `_6`. **Aviso:** `docs/plan_leemon.md` reservaba el número 0095 para Lemon; esa migración pasa a ser la siguiente libre.
- **Métricas:** no se tocó ningún panel ni el seguimiento por persona (siguen leyendo la secuencia de 6 mails mediante `PASOS_MINICURSO_HISTORICOS`). Las etiquetas viejas (`regalo_play_N`, `regalo_N_*`, `regalo_paso_N_ver_egc`) se conservan; las nuevas (`regalo_video_N`, `regalo_cierre_visto`, `regalo_cierre_crear_cuenta`, `regalo_cierre_ver_egc`, `regalo_pedir_link`) tienen nombre legible en `etiquetasHumanas.ts` y un caso 5 en `supabase/pruebas_metricas.sql`.
- **Área crítica (mails):** comparar contra el punto de retorno `v-estable-pagos-mail-login-2026-09-14`. Prueba pendiente: mail real a una casilla propia (alta, link desde otro dispositivo, contador, vencimiento, cierre, mail del día 3).

## Lemon Squeezy: auditoría y plan completo de cobros internacionales (26/10/2026)

- **Pedido de Juan:** auditar el código contra la checklist de Lemon Squeezy para ver si aceptan la plataforma, dejar planificado el cobro internacional y cerrar el flujo de Tiendup. Después pidió **solo el plan, escrito completo para otra sesión**.
- **Qué se hizo:** auditoría (código, migraciones de textos legales, páginas de producción sin sesión, chequeo mecánico de enlaces internos) en `docs/auditoria_lemon_2026-10-26.md`, y reescritura de `docs/plan_leemon.md` con el plan por fases (0 a 6), el diseño técnico (migración `0095`, checkout por API, webhook con firma HMAC, idempotencia, reembolsos, mail del libro), las pruebas, el checklist de salida y la lista de decisiones de Juan. Los datos de Lemon se validaron contra `docs.lemonsqueezy.com` (lo no confirmado queda marcado «a verificar»).
- **Hallazgos principales:** las páginas legales se cargan en el navegador y sin JavaScript se ve «Cargando…»; Privacidad y Términos no nombran a Lemon; no existe la integración; `/faqs` da 404; «escuela digital en desarrollo» en Sobre Juan; precios en USD en tres fuentes; y, según Lemon, los **servicios (cursos en vivo) no se aprueban**, por lo que la primera etapa es libro + rutas/subrutas pregrabadas.
- **No se tocó código ni la base.** Solo documentos (`plan_leemon`, `auditoria_lemon_2026-10-26`, `pendientes`). Sin commit. Área crítica (pagos/mail/acceso): cuando se construya, comparar contra el punto de retorno `v-estable-pagos-mail-login-2026-09-14`.

## Orden del repo: lo cerrado se mueve a ARCHIVO (26/10/2026)

- **Pedido de Juan:** mover a `04_CODIGO/jnguitarra/ARCHIVO` todo lo que no se usa (documentos cerrados, prototipos, referencias, carpetas), limpiar el repo, agrupar lo pendiente en `docs/pendientes.md` y dar por borrado lo terminado.
- **Cómo:** se movió, no se borró. Cada archivo conserva su ruta relativa bajo `ARCHIVO/JNGUITARRA_V2/` (p. ej. `ARCHIVO/JNGUITARRA_V2/docs/plan_pdf.md` → `ARCHIVO/JNGUITARRA_V2/docs/plan_pdf.md`). El índice, con el motivo de cada cosa, es `ARCHIVO/LEEME.md`.
- **Se movió:** carpetas `ARCHIVO/JNGUITARRA_V2/docs/archivo/` (44 archivos, ya archivados antes), `ARCHIVO/JNGUITARRA_V2/docs/prototipos/`, `ARCHIVO/JNGUITARRA_V2/docs/refes/`, `ARCHIVO/JNGUITARRA_V2/docs/admin/prototipo/`, `ARCHIVO/JNGUITARRA_V2/docs/TUTORIALES/`, `ARCHIVO/JNGUITARRA_V2/docs/apps-script/`; planes y guías ya implementados (`plan_rutas_subrutas`, `plan_edtech`, `plan_obra_edtech`, `plan_pdf`, `plan_centro`, `plan_folk`, `plan_campana`, `plan_escalon_armonia`, `plan_biblioteca_recursos_gratuitos`, las dos `guia-*`, `tablerosprintparacalendario`, `reordenamiento-web-jnguitarra`, `framework_metodol_gico…`); auditorías (`auditoria_mails`, `auditoria_metricas_2026-10-23`, las dos móviles del 15/10); `ARCHIVO/JNGUITARRA_V2/docs/comunidad/cierre-de-skool.md`; y de la raíz `LEEME.md` (solo apuntaba a `README.md`), `backup-2026-09-08.sql` (vacío) y `ARCHIVO/JNGUITARRA_V2/scripts/asignar-iconos-rutas.mjs` (las rutas ya no usan íconos).
- **Segunda pasada (Juan):** `plan_mejora` (backlog viejo, dado por cerrado sin migrar sus casillas), `paneladmincambios`, `plan_camino`, `plan_comunidad` y `plan_machetemodal` también se archivaron; lo pendiente de ellos quedó en `pendientes.md` (camino completo, Fases 2 a 5 de Comunidad, Machete Modal F2 y F2b, decisiones del panel). README, AGENTS y CLAUDE dejaron de citarlos como activos.
- **Se quedó en el repo (se usa):** `arquitectura`, `bitacora`, `pendientes`, `onboarding`, `reglas/`, `bandeja_avisos`, `cuentas-y-accesos`, `plan_leemon`, `docs/comunidad/` (especificación de las Fases 2 a 5; su `LEEME.md` se actualizó: la Fase 1 está abierta desde el 07/10), `docs/mas-adelante/` (ahora también con `plan panel usuario entrega mision.md` y su captura, que eran ideas sin empezar). `docs/community_members.csv` (datos de personas, ignorado por git) no se tocó.
- **Referencias:** 326 menciones (comentarios de código, migraciones, documentos vivos) que citaban `docs/…` de lo movido ahora dicen `ARCHIVO/JNGUITARRA_V2/docs/…`. Solo texto de comentarios: no cambió código. README, AGENTS y CLAUDE explican dónde va lo archivado.
- **`docs/pendientes.md`:** reescrito. Se borró lo terminado (plan EdTech tildado, decisiones resueltas, aviso de «sin push»), se actualizó lo de hoy (migraciones 0091 a 0094, pruebas en celular, niveles, borrado de rutas, Personas, reproductor/PDF/dudas) y se sumó lo que quedaba pendiente en los documentos archivados (mails 2.ª y 3.ª tanda, auditorías móviles, ideas sin empezar).
- **Sin tocar:** `.opencode/` (herramienta, 61 MB, no versionada), `test-results/` (ignorada), `public/` y todo el código de la web.
- Verificado: `npm run mapa`, typecheck, lint (0 errores), `npm test` (1741) y `npm run build`. No toca pagos, mail ni login.

## Sobre Juan con videos de YouTube + chequeo de métricas y ofertas (26/10/2026)

- **Pedido de Juan:** una sección en la página Sobre Juan con videos de YouTube (él solo o con su banda), «igual que en el Centro, sin categorías, solo título y link».
- **Migración nueva `0094_sobre_juan_videos.sql`** (sin correr al subir): tabla `sobre_juan_videos` (título, id de YouTube, orden), RLS sin policies. Sumada a `MIGRACIONES_CONOCIDAS`, su test y `verificar_migraciones.sql`. Sin la migración, `/sobre-juan` sigue igual y la sección no se dibuja.
- **Editor:** Contenido web → pestaña «Sobre Juan» (`editor/EditorVideosSobreJuan.tsx`, datos en `datos/mapa/videosSobreJuan.ts`): título + link, subir/bajar, guardar, eliminar con confirmación. El link se valida con `youtubeId` y solo se guarda el id. Cada cambio invalida la etiqueta `sobre-juan` y la página.
- **Público:** `componentesmapa/sobrejuan/VideosSobreJuan.tsx` con los mismos estilos `ce-` del Centro (grilla de miniaturas y escenario con reproductor). Lectura cacheada y tolerante en `videosSobreJuanPublico.ts`. El título de la sección es «Videos» (igual que el Centro): el copy lo define Juan.
- **Métricas:** cada miniatura `sobre_juan_video_<id>`, «Cerrar» `sobre_juan_video_cerrar`, y los botones que no se medían de Sobre Juan (`sobre_juan_instagram`, `_youtube`, `_whatsapp`) y de la home (`home_hero_cuenta_gratis`, `home_final_cuenta_gratis`, `home_libro_ver_mas`). `botonesMedidos.test.ts` ahora también cubre la página Sobre Juan, su carpeta y la home. Frases humanas en `etiquetasHumanas.ts`. El menú de arriba no se mide a propósito (el Rastreador solo cuenta lo marcado con `data-analitica`).
- **Auditoría de las ofertas de «Lo próximo»** (Contenido web → Recorrido, `siguiente_paso`): sin referencias a `/cursos` ni a categorías; las ofertas se resuelven por `/ruta`, `/subruta`, landing del curso, cohorte o `/centro?video=`; un curso sin acceso no muestra oferta (`siguiente_paso` nulo); borrar una ruta limpia sus ofertas. Tests del recorrido y de la medición en verde.
- Verificado: typecheck, lint, `npm test` (1741), `npm run mapa` y `npm run build`. No toca pagos, mail ni login.

## Mapa en celular: un dedo recorre, dos dedos acercan (26/10/2026)

- **Gestos** (`lienzo/useGestosLienzo.ts`, `mapaCursos/LienzoTarjetas.tsx`): con el encuadre completo, un dedo baja la página (como antes: el mapa no se queda con el scroll); dos dedos acercan. Ya acercado, un dedo arrastra el mapa (`touch-action: none` solo en ese estado) y «Centrar» devuelve el encuadre y el scroll de página. Probado con eventos táctiles sintéticos: pellizco hasta 2,5×, arrastre de un dedo, Centrar.
- **Niveles en celular** (`estilos/mapa-cursos.css`): la fila Todos/Inicial/Intermedio/Avanzado ocupa el ancho sin barra de desplazamiento ni corte.
- Revisado a 375 px: home, mapa, EGC, Ritmos, ruta, subruta, Sobre Juan y un curso, sin desborde horizontal (el carrusel de Ritmos se desliza a propósito). No toca pagos, mail ni login.

## Web sólida de rutas y subrutas: niveles, retiro de /cursos, landings unificadas, mapa a pantalla completa (26/10/2026)

Plan aprobado por Juan (`C:\Users\dell\.claude\plans\ya-mire-el-editor-recursive-elephant.md`) con las guías `ARCHIVO/JNGUITARRA_V2/docs/guia-mejora-mapa-cursos.md` y `ARCHIVO/JNGUITARRA_V2/docs/guia-navegacion-cliente-armonia.md`. **Sin commit ni push: Juan revisa primero en localhost.** Migraciones nuevas **0091, 0092 y 0093** (sin correr).

- **Niveles**: un solo sistema Inicial · Intermedio · Avanzado. El valor interno sigue siendo `basico` (solo cambió la etiqueta, `NIVEL_LABEL`) para no migrar datos. El nivel se elige a mano por sección (`courses.nivel`, 0041, selector en Datos de la sección); sin elegir se calcula por posición como siempre (`nivelDelCurso`, `dominio/mapa/niveles.ts`). **El nivel elegido manda también el candado por nivel** (`progreso.ts`, `grupoCurso.ts`, `curso.ts`) y las landings. La ruta, la subruta y cada curso en vivo llevan SU nivel (una sola pastilla, no un rango de sus secciones) en la tabla nueva `niveles_venta` (0093): se elige en los Datos de la ruta o de la subruta (Contenido web) y, para los cursos en vivo, en Configuración → Productos; sin elegir no se muestra nivel.
- **Retiros**: `/cursos` redirige a `/mapa`; se borraron el catálogo, las categorías (UI, datos y tipos) y la migración **0091** borra `categorias` y `courses.categoria_id` (correr DESPUÉS de publicar). El «Editor anterior» pasó a Configuración → Guardado para después. Sin el botón de acceso libre ni el «Precio USD» viejo en Datos de la ruta.
- **Borrado**: «Borrar definitivamente» una ruta (`datos/mapa/borradoDefinitivo.ts`): primero muestra qué se perdería y de quién; se niega si hay alumnos reales. `eliminarRuta` ahora también mira `lesson_progress`, y los bloqueos al eliminar muestran su motivo.
- 🔒 **Acceso** (área crítica): `supabase/auditoria_acceso_alumnos.sql` (solo lectura) y migración **0092** que da acceso a 100 años a las cuentas reales con progreso en una ruta (sin admins ni cuentas sin medir). Sin cambios en la lógica de acceso. El reproductor de un curso de ruta sin acceso ya no responde 403: muestra las clases con candado y un botón «Comprar» (`curso.compra`); **la URL del video nunca se arma sin acceso** (`estaDesbloqueado` es falso si `sinAcceso`). Sin probar con una cuenta sin compra.
- **Landings** de ruta y subruta con la tarjeta de precio de EGC y Ritmos (`TarjetaPrecioVenta`), un solo botón de compra, secciones de la subruta en tarjetas con borde naranja y «Ver curso», botón «Ver landing» en el editor. «Sobre Juan» único (`contenido/sobre-juan.ts`, texto y foto de EGC) en home, mapa, rutas, subrutas, Ritmos y EGC.
- **Personas de una ruta o subruta** (pestaña «Personas» del editor, `datos/mapa/personasDeRuta.ts`): quién la usa, desde/hasta cuándo, progreso (clases vistas) y última clase; sumar a alguien por mail (si no tiene cuenta se la crea y se le manda la invitación; 1 año o sin vencimiento) y quitarle el acceso (vence ahora, queda en el historial). Sin ícono en las rutas (solo el del Centro). Cada ruta publicada sale sola como cajita «Ruta» en «Aprende guitarra» de la home (`rutasDeLaHome.ts`).
- **Video en la apertura**: las landings de ruta, subruta y mapa muestran el video a la derecha del título apenas se carga el ID de Bunny (o el enlace de YouTube) en el editor; sin video, la portada (`AperturaVenta`). Las aperturas de EGC y Ritmos tienen su propio contenido a la derecha y no se tocaron.
- **Mapa `/mapa`**: a pantalla completa (con unos 2 cm de margen lateral), filtro de nivel a la izquierda y detalle chico a la derecha. Arriba tres tarjetas (Cursos gratis, Rutas, Cursos en vivo); de «Rutas» salen las rutas y sus subrutas; tocar una ruta deja solo esa completa, tocar una subruta deja solo esa (`dominio/mapa/vistaMapa.ts`). Las tarjetas muestran título, nivel y la pastilla de la home; viajan a su lugar con las líneas siguiéndolas (animación cuadro a cuadro). Sin buscador, sin contador, sin «Empezar gratis» ni líneas de «siguiente paso» entre cursos.
- **Otros**: pie con el arrepentimiento como enlace legal y todos sus enlaces medidos; barra flotante «Empezar gratis» en el index; sitemap con rutas, subrutas y cursos gratis publicados; sin emojis en la web pública y el panel del alumno (test `sinEmojis.test.ts`); test que falla si un botón de las pantallas de venta o del pie no se mide (`botonesMedidos.test.ts`).
- Verificado: typecheck, tests y lint sin errores nuevos; mapa visto en escritorio. **Sin ver en celular real.**

## Política de reembolsos y textos legales para la revisión de un procesador de pagos (25/10/2026)

Pedido de Juan (`docs/plan_leemon.md`: Lemon Squeezy). Migración **0088** (sin pisar ediciones de Juan): página nueva `reembolsos` (`/legal/reembolsos`, borrador: 14 días en cursos pregrabados, sin devolución del libro descargado salvo error, cohortes hasta el inicio, devolución por el mismo medio en 10 días hábiles, contracargos, abuso, derechos del consumidor AR/UE) y párrafos nuevos en Términos (edad mínima 18, condiciones de acceso por producto, clases en vivo, propiedad intelectual; la frase vaga de «Reintegros» apunta a la política). Enlace en el pie, en «Información legal» del alumno y en el sitemap; aviso «Al pagar aceptás los Términos y la Política de reembolsos» en la página de pago. `/reglas` se reescribió (decía «pago simulado», «6 rutas» y una suscripción que no se vende). El relleno «Objetivo pendiente de completar» de una ruta nueva ya no sale como descripción en la página de pago (`dominio/ventas/textos.ts`). Pendiente de Juan: ver la lista de decisiones en la respuesta de la sesión (email visible, botón de arrepentimiento, /planes, /apps y /suscripcion con «Próximamente», domicilio del Aviso legal).

## Rutas con subrutas, cobro por Mercado Pago, landings, mapa de tarjetas y «lo próximo» (25/10/2026)

Plan en `ARCHIVO/JNGUITARRA_V2/docs/plan_rutas_subrutas.md` (aprobado por Juan con los tres prototipos de `ARCHIVO/JNGUITARRA_V2/docs/prototipos/`). **Sin push: Juan revisa primero en localhost.** Migraciones **0085** (subrutas, `subruta_enrollments`, `precios_venta`, `landings_venta`), **0086** (`pedidos`) y **0087** (`siguiente_paso`): solo tablas nuevas, corridas por Juan.

- **Acceso** (`dominio/mapa/subrutas.ts`, `datos/mapa/acceso.ts`): entra a un curso quien tiene suscripción, la ruta o la subruta que lo contiene. El candado por nivel corre dentro de la subruta (`grupoDelCurso`); una ruta sin subrutas queda idéntica. Acceso de **1 año** (`DIAS_COMPRA_RUTA` 90 → 365, solo compras nuevas) y asignación a mano desde Personas. «Mis rutas», historial, Métricas «con acceso», comunidad, reporte de compras y la baja de una ruta cuentan las subrutas.
- 🔒 **Cobro** (área crítica): `/comprar/subruta|ruta/[id]` y `/comprar/suscripcion` reutilizan `PagoInscripcion` (aditivo, el EGC no cambia). `iniciarCompra` lee el precio de `precios_venta` en el momento; el webhook tiene una rama aparte por `external_reference` `pedido-<id>` (`pedidosConfirmar.ts`, con idempotencia, chequeo de monto y mail propio) y la de cohortes no se tocó. Interruptor **Modo prueba / Real** (`ventasAbiertas.ts`, de fábrica cerrado: solo el admin paga). Tests: `pedidosConfirmar.test.ts`, caso de pedidos en `route.test.ts`, `crearPreferencia` en `mercadopago.test.ts`. Comparar contra `v-estable-pagos-mail-login-2026-09-14` antes de abrir la venta. Pendiente de decidir: Meta (Conversions API) para estas compras.
- **Landings** `/ruta/[id]` y `/subruta/[id]` (bloques editables, «ruta completa o subruta» iluminado, mapa de la ruta); `/ruta?id=N` redirige. **Mapa público** `/mapa` de tarjetas con filtros y pellizco de dos dedos (`LienzoFlujo` opt-in); borrado el mapa de círculos y su código.
- **«Lo próximo»**: cartel al terminar un curso gratis o un video del Centro y editor «Recorrido» en Contenido web (`siguiente_paso`). Los videos del Centro usan ahora la API de YouTube.
- **Editor nuevo** de Contenido web (`editor2/`) como pestaña «Mapa de cursos»; el anterior queda como «Editor anterior» hasta que Juan lo apruebe. «Abrir sin cuenta hasta la clase N» en el Centro.
- **Medición**: etiquetas en `dominio/analitica/ventaRutas.ts`, fuentes `clicProducto` y `clicSiguientePaso`, recorridos `rutas`, `mapa` y «Lo próximo», frases humanas y tests que fallan si un botón pierde su etiqueta.
- Verificado: typecheck, 1733 tests y lint sin errores. **No se vio en el navegador.**

## Campanita del admin: avisos con quién, qué y «visto» por aviso (25/10/2026)

Pedido de Juan: que la campanita le diga quién le escribió, quién se anotó o pagó, quién terminó un curso, las cuentas nuevas del día y las clases de hoy, y que cada aviso quede «visto». Hasta hoy la campanita del header era la de los alumnos y a Juan le quedaba vacía (`crearAviso` descarta a los admins); lo suyo eran solo los números del menú lateral, que **no cambian**. Los avisos **no se guardan**: `datos/avisosAdminFuentes.ts` los arma al vuelo desde las tablas de siempre (cada fuente tolerante: si una falla, solo falta esa clase) y `datos/avisosAdmin.ts` los ordena y les pone el visto. Reglas puras y con test en `dominio/admin/avisosAdmin.ts`. **Migración 0084** (`avisos_admin_estado`: clave del aviso + `visto_en`/`leido_en`); sin ella todo figura sin ver y no se guarda nada. Un aviso que recibe un hecho nuevo (otra cuenta el mismo día) vuelve a quedar sin ver. Ventana: 7 días, tope 30.

Qué avisa: mensajes sin leer (contacto, preguntas de clase sin responder, feedback de herramientas); cuentas nuevas por día en hora de Argentina (sin admins ni las que crea Juan a mano); inscripción pagada, pago rechazado y pago sin confirmar tras 2 h (hasta 3 días), más ventas de rutas/suscripción/libro; mail dejado en la lista de espera; **curso de la plataforma terminado** (todas las clases marcadas); clases 1 a 1 y sesiones de cohorte de hoy. **Decisiones de Juan:** no avisa login fallido, alumnos que dejan de entrar ni gente que termina una cohorte. La comunidad sigue como estaba (canales con novedades). La campanita de la comunidad no muestra los avisos nuevos, solo la del header. **Lee** `cohorte_inscripciones`/`ventas` pero no toca pagos, mail ni login. `acciones/avisos.ts` (`obtenerCampanaCuenta`, `marcarMisAvisosVistos`, `abrirAvisoAdmin`), `CajonAvisos.tsx` + `ItemAvisoAdmin.tsx`. Falta que Juan corra la 0084.

**Actividad de la comunidad (mismo día, pedido de Juan; si algún aviso molesta se saca):** `datos/avisosAdminComunidad.ts` + `avisosDeComunidad` (puro, con test). Avisa: «X escribió en #canal» (un aviso por canal, «Ana, Luis y 2 más escribieron…»), «X respondió a tu mensaje», «X le contestó a Y», mensajes retenidos y mensajes eliminados. Los mensajes de admins no cuentan. Para Juan, esto reemplaza al renglón «mensajes nuevos en #canal» de la campanita (el de anuncios sigue); la burbuja «Comunidad» del menú no cambia. La campanita de dentro de la comunidad también los muestra (`obtenerResumen`). Límites: nada marca hoy un mensaje como `retenido` (antispam = Fase 2), y un eliminado queda sin texto y sin fecha ni autor de borrado, así que su aviso lleva la fecha del mensaje original.

**Espacio «Destacado» en la campanita de todos (25/10/2026, pedido de Juan):** los avisos que Juan publica como `destacado` o `importante` quedan anclados arriba del cajón (máx. 2, 14 días, aunque la persona cierre el cartel o el popup), con tarjeta propia de acento naranja; el resto de la bandeja sigue abajo, los últimos 5. `avisosDestacados` en `dominio/comunidad/bandeja.ts` (con test), `CajonAvisos.tsx`, `ItemAviso.tsx` (`destacado`), estilos `aviso-tarjeta-destacado` en `global.css`. No toca el mail ni cómo se publica un aviso. **Para Juan:** una pregunta de clase sin responder pasa a «espera respuesta hace N días» a los 2 días y reaparece sin ver (`avisoDePregunta`). Quedaron **descartados por Juan**: descuento sin atender, pago sin formulario completo, clase sin grabación, cohorte con pocos inscriptos y mail rebotado.

## INFORME con la ficha de Personas y botón VER FICHA (24/10/2026)

Pedido de Juan: el INFORME de una persona (Métricas → EdTech) debe decir **si llenó el formulario de entrada** y qué contestó (hace cuánto toca, nivel que se considera, qué quiere aprender), y llevar **todo lo que muestra su ficha en Personas**; y un botón **VER FICHA** en esa ventana para abrir la misma ficha lateral. `datos/fichaPersona.ts` (`obtenerFichaPersona(email)`, con `exigirAdmin`) reusa `obtenerPersonas()` y `obtenerContactoPersona()`; se pide al abrir la ventana, junto con la línea de tiempo. `dominio/analitica/informeFicha.ts` (puro, con test) arma las secciones nuevas del informe: «Formulario de entrada» (dice claro si no lo completó o si todavía no tiene cuenta), «Su ficha en Personas» (alta, cómo llegó, rol y acceso, mail confirmado, último ingreso, mails, cohortes, compras, descuento) y «Seguir en contacto y cuestionarios». Si la ficha no se puede leer, el informe sale igual, sin esas secciones. `ModalPersona.tsx` abre `PanelPersona` encima (Esc cierra primero la ficha). No toca pagos, mail ni login; no se envía ningún mail.

## Calendario: auditoría completa, series, todo el día, búsqueda y estados (24/10/2026)

Auditoría pedida por Juan (código, pedidos y búsqueda web) y las mejoras que él eligió. **Arreglos:** (1) el «Clase n.º» de una clase 1 a 1 es un **desplegable** que solo ofrece los números que el alumno todavía no tiene (Juan empezó la agenda con alumnos que ya venían por la clase 3); el servidor también rechaza repetir un número (`numerosDe` / `sinRepetirNumero` en `escritura.ts`, también al cargar un paquete y al cambiar el número de una clase ya cargada); (2) **Borrar se puede deshacer** con Ctrl+Z: `borrarEvento` devuelve las filas borradas y `restaurarEventos` las vuelve a poner (si otro bloque ocupó el horario, no pone nada); (3) **«Ya no sigue»** en el aviso «Renovar el paquete» (se guarda en `calendario_ajustes.renovaciones_descartadas` como `alumno:último número`; si el alumno carga otra clase el aviso puede volver); (4) la semana **abre bajada a la hora de ahora**; (5) tests del guardado con una base falsa en memoria (`escritura.test.ts`). **Brechas contra lo acordado:** **repetir** un bloque (todos los días, lunes a viernes o una vez por semana, hasta una fecha; `repeticion.ts`, `repetirEvento`; las fechas ocupadas se saltean); **editar fecha, hora y duración** desde el detalle; **«solo este» / «este y los siguientes»** para cambiar el horario o borrar una serie (todo se valida antes de guardar, así una serie no queda a medias); la grilla muestra **las 24 h** (antes 6 a 23 y una clase fuera de ese rango quedaba escondida). **Estilo Google:** **duplicar** un bloque, **búsqueda** (tecla `/` o menú ⋯, sin barra fija; busca sin distinguir tildes un año atrás y adelante), **eventos de todo el día** (se guardan de 00:00 a 24:00 sin migración y viajan al `.ics` como `DATE`) y **atajos de teclado** (T, ← →, J K, W, M, N, `/`, Supr en el detalle). **Estados de clase 1 a 1:** «Se canceló» (tachada, deja la hora libre, conserva el número; viaja al `.ics` como `CANCELADA · …`) y «Faltó el alumno»: **migración 0083** (una columna `estado`); se lee aparte (`leerEstados`) para que, sin la migración, el resto del Calendario siga andando. **Queda pendiente** (a pedido de Juan, para redactarlos él): mails de recordatorio e invitación a las clases, en `docs/pendientes.md`. No toca pagos ni login; no se envía ningún mail.

## Calendario: clic en un hueco para agendar (24/10/2026)

Pedido de Juan, como en Google Calendar: un clic en un hueco vacío de la semana abre la ficha «Agendar» con ese día y esa hora (imán de 15 min). `GrillaSemana.tsx` recibe `onCrearEn`; solo cuenta si el clic nació en el hueco, porque soltar un bloque arrastrado dentro de la misma columna también dispara un `click` sobre ella. La regla de no pisarse sigue en la ficha y en el servidor. La ficha se despliega pegada al hueco (a la derecha, o a la izquierda si no entra; `Flotante` en `FichaAgendar.tsx`), sin fondo oscuro, y el horario elegido queda marcado en la grilla con un bloque naranja que sigue los cambios de fecha, hora y duración (`marca`). Hacer clic en otro hueco la mueve ahí. El botón Agendar de la barra sigue abriendo la ventana centrada. Solo en la vista Semana (en Mes ya está el botón Agendar). No toca pagos, mail ni login.

## Ficha de persona en lenguaje humano + botón INFORME (24/10/2026)

Pedido de Juan sobre la ficha de una persona (Métricas → EdTech): «Hizo clic en curso 1», «Abrió un curso (curso 3)» o «Visitó reproductor de curso» no decían nada. `dominio/analitica/etiquetasHumanas.ts` traduce las etiquetas técnicas a frases con el nombre real del curso, del video del Centro, de la cohorte y del canal; `datos/actividadPersona.ts` busca esos nombres (cursos, `centro_videos`, `cohortes`, `comunidad_canales`) solo para los ids que aparecen en los eventos. «Visitó reproductor de curso» se ocultó cuando va seguido de «Abrió el curso «X»» (decía lo mismo sin nombre). Las llegadas desde una campaña muestran su nombre. Los clics en links de mails (`mails_clics`, 0069) ahora figuran: «Abrió un link del mail «asunto» → destino». Los clics sin frase propia dicen dónde fueron («Tocó «hero inscribirme» en Ritmos Folclóricos») en vez de repetir la etiqueta.

**Canal de la comunidad:** el clic guardaba `comunidad_canal` sin el canal, y la visita normaliza `/comunidad/12` a `/comunidad/:id`, así que no había forma de saberlo. Desde hoy `MenuComunidad` emite `comunidad_canal_<id>`; `recorridos.ts` lee por prefijo (`empieza`) y los clics viejos siguen contando. Los clics anteriores a hoy dicen «entró a un canal (de antes no queda cuál)».

**INFORME:** botón en el pie de la ficha (`BotonInforme.tsx`, `dominio/analitica/informePersona.ts`): copia al portapapeles un Markdown (datos, estado, camino, clases y toda la línea de tiempo por día, con hora de Argentina) o lo baja como `.md`. La línea de tiempo pasó de 120 a 300 pasos. No toca pagos, mail ni login. Pruebas: `etiquetasHumanas.test.ts`.

## Cierre del plan de obra EdTech: documentación y pruebas de protección

Fase 8 (cierre) del plan de obra EdTech: documentación y pruebas finales. `docs/arquitectura.md` suma las carpetas nuevas; `CLAUDE.md` anota que Métricas abre en EdTech, el Tablero con modos, el Calendario y la ficha única; `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md` lleva un bloque «ESTADO» con las migraciones a correr (0077 a 0082, en orden), los cambios respecto del diseño original y lo que necesita a Juan; `docs/pendientes.md` queda al día. Pruebas: `rutas.test.ts` (el panel nuevo pide sesión y el `.ics` usa su token) y dos pruebas E2E nuevas (`/admin/calendario` y `/admin/metricas` redirigen sin sesión; un token inventado da 404). Verificación final: typecheck, lint, 1442 pruebas y build en verde. El E2E de Playwright no se corrió acá (necesita un servidor levantado con las variables reales).

## Calendario editable sin solapamientos, con bandeja y enlace para Google

Fase 7 del plan de obra EdTech: el **Calendario** (`/admin/calendario`, entrada propia del menú). Migración nueva **0082** (`calendario_categorias`, `calendario_eventos`, `calendario_bandeja`, `calendario_enlace`, `calendario_ajustes`; la corre Juan a mano). Sin ella la pantalla avisa cuál falta y la ficha 📅 no se ofrece.

- **Dominio (7.2).** `dominio/calendario/`: `solapamiento` (intervalos semiabiertos: pegados sí, un minuto de pisada no), `planSerie` (4 clases del 1 a 1 en el mismo día y horario; si una semana está ocupada la clase corre a la siguiente y la numeración no deja huecos), `libres`, `durMax`, títulos (`IND | Marcela Díaz | 02`, `EGC | QUINTA ED | 03`), estados de producción y el generador de `.ics`. Todo probado.
- **Servidor (7.3).** `datos/calendario/escritura.ts` es la fuente de verdad de «los bloques no se pisan»: vuelve a comprobar contra la base (bloques y clases de cohorte con hora) y rechaza lo que se pisa. Crear, mover, estirar, editar, borrar, devolver a la bandeja, cargar un paquete 1 a 1 o las clases de una cohorte, categorías y ajustes. Todo detrás de `exigirAdmin()` y validado con `zod`.
- **Pantalla (7.4).** Semana y Mes, bloques que se arrastran con imán de 15 min, manija para estirar, huecos libres que se iluminan, bloque fantasma, autoscroll, deshacer (Ctrl+Z), bandeja con ideas, misiones del Sprint, tarjetas del Tablero y notas (se arrastra al calendario y viceversa), categorías con color, estado de producción de cuatro puntitos, línea `SPRINT - TÍTULO`, ficha «Agendar» de tamaño fijo (clase 1 a 1 · clase de cohorte · otra actividad) y «No agendar» como categoría. Un bloque que no entra vuelve a su lugar sin ningún aviso.
- **Cohortes y alumnos (7.5/7.6).** Las clases de cohorte no se copian: salen de Cohortes (`cohorte_sesiones` + el horario de la cohorte) y mover una de día cambia su fecha allá. Meet a un clic: uno solo para todas las cohortes y, en las 1 a 1, uno por alumno que se repite en todas sus clases. La asistencia de una clase pasada es automática (clic en «Entrar a la clase», grabaciones abiertas).
- **Google (7.7).** `/api/calendario/<token>.ics`: solo lectura, token largo guardado con hash y revocable, horas en UTC (que Google muestra en la hora de quien mira), `UID` estable y `SEQUENCE`; cada evento lleva el nombre de su categoría adelante (salvo las clases, que ya se llaman IND | … o EGC | …). Google tarda un rato en refrescar una suscripción.
- **Ficha 📅 (6.1) y cobro (4.5).** El 📅 de cualquier dato abre la misma ficha «Agendar». «Registrar cobro» de un paquete 1 a 1 ofrece agendar sus 4 clases.

## Tablero con modos y Sprint con campañas

Fase 6 del plan de obra EdTech: el **Tablero con modos** y el **Sprint con campañas**. Migración nueva **0081** (`campanas`, `sprints`, `sprint_misiones`, `sprint_sugerencias_descartadas`; la corre Juan a mano). Sin ella el Sprint avisa qué migración falta y la ficha no ofrece el 🎯.

- **Ficha única (6.1).** `IdeasContexto` pasó a `FichaContexto` + `FichaModal`: la misma ventanita arma una idea (💡), una misión del Sprint (🎯) o, cuando exista, un bloque del Calendario (📅). `BotonesFicha` reemplaza al `BotonIdea` donde estaba el 💡 (rankings, mensajes, widgets) y suma los otros dos solo si lo que guardan existe. Las tarjetas del Tablero ganan 🎯 y 📅.
- **Tablero con modos (6.3).** `/admin?modo=tareas|ideas|sprint`: Tareas es el tablero de siempre, Ideas es la pantalla «Ideas de contenido» (mudada; `/admin/ideas` redirige y sale del menú) y Sprint es nuevo.
- **Sprint (6.4).** Un solo panel: campañas por color (hasta 3 activas, validado en servidor y con un trigger de respaldo), próxima acción útil (Crear · Lanzar · Analizar), misiones por estado (pendientes · en curso · bloqueadas · hechas; solo las hechas se eliminan, con confirmación), resultados (widgets de Métricas), reserva de ideas con «Convertir en misión» y cierre de siete preguntas con decisión. Sprints de 7, 14 o 21 días, uno activo a la vez.
- **Sugerencias (6.5).** `dominio/sprint/sugerencias.ts` (puro y probado): máximo 3 a la vez, cada una con el dato que la disparó, aceptar o descartar (la descartada no vuelve esa semana). Sin ninguna señal de plazo ni alarma, por decisión de Juan.

## Métricas abre en EdTech: personas, escalera de valor y cobro a mano

Fases 2 a 5 del plan de obra EdTech (`ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`): Métricas pasa a abrirse en **EdTech**, que mira personas y no porcentajes. Migraciones nuevas (las corre Juan a mano, en este orden después de la 0076/0077): **0078** (función `edtech_actividad_diaria`), **0079** (cobros a mano en `ventas`), **0080** (tabla `escalera_items`). Sin ellas la pantalla avisa cuál falta y sigue (las que no existen quedan vacías).

- **Personas (3.1 a 3.3).** `dominio/analitica/edtech.ts` (etapas, semáforo, órdenes, pasos entre escalones), `edtechArmado.ts` (arma cada persona desde las filas crudas: une cuenta y mail, descarta lo de Juan —cuentas, mails y navegadores— en la primera línea) y `datos/edtech/lecturas.ts` + `personas.ts` (lee con `leerTodo`/`enTramos`, tope de 500 personas con aviso). Prueba contra la base en `pruebas_metricas.sql` (caso 4).
- **Cobro a mano (4.1 a 4.4).** `dominio/ventas/cobroManual.ts` (reglas y `zod`), `datos/ventasManual.ts` 🔒 (no usa `registrarVenta` ni toca Mercado Pago; detecta cobros repetidos; enlaza por mail) y `acciones/edtech.ts`. «Últimos cobros» junta lo automático y lo cargado a mano, cada cosa marcada; Métricas → Ventas muestra «cargado a mano» aparte.
- **Escalera de valor (2.1 a 2.4).** Tabla aparte `escalera_items` (como la 0075/0077, para no tocar consultas de `productos` y `courses`; cambia respecto del plan, que pedía columnas). `dominio/analitica/escalera.ts` (niveles, salud sin rojo, temáticas que aparecen solas). Sección «Escalera de valor» (`editor/SeccionEscalera.tsx`) en Configuración → Productos, en cada curso gratis del Centro, en el regalo, el libro y los datos de la cohorte.
- **Pantalla (5.1 a 5.7).** `PantallaMetricas` suma el modo EdTech, primero y por defecto (`modoMetricasDeUrl`); los links viejos con `?modo=pregunta|producto` siguen igual. Vistas: Personas · Etapas · Escalera de valor · Dónde paran · Pasos entre escalones. «Escribirle» lleva a Marketing → Redactar con la persona elegida y el mensaje vacío, o a WhatsApp. Gráficos nuevos reutilizables (`widgets/graficos/`: pasos, área, anillo) y selector de gráfico ampliado en los widgets (área, anillo, escalera, barras en rankings y embudos). Pruebas renderizadas en `metricas/edtech/vistas.test.ts` (Vitest ahora compila JSX).

## Métricas: «Quién se anotó al mini-curso» sin las pruebas de Juan

Paso 0.8 del plan de obra EdTech (M-14), decisión de Juan del 23/10/2026: el widget «Quién se anotó al mini-curso» (`regalo_personas`, `datos/widgetsPersonas.ts`) ya no muestra los mails de sus cuentas ni de sus pruebas (`sinExcluidos` con `ctx.ex.emails`, la misma regla de los demás widgets). Se esconden siempre, sin botón de «mostrar mis pruebas». La tabla de Embudo → Regalo no cambia. Los clics de las 22 etiquetas sin uso quedan medidos como están.

## Medición: cuentas creadas por el admin (0077), rutas medidas y regla de métricas

Pasos 0.4, 1.5, 1.6 y 1.8 del plan de obra EdTech, tras las decisiones de Juan del 23/10/2026 (la migración la corre él).

- **0.4 — Cuentas creadas por el admin (migración 0077, pendiente de correr).** Tabla aparte `cuentas_creadas_por_admin` (como la 0075: si no se corrió, la web sigue igual). `otorgarAccesoPorEmail` ahora informa `creada` (aditivo; el webhook de Mercado Pago no cambia de comportamiento) y `invitarUsuario` anota la cuenta recién creada. «Cuentas nuevas» (`metricasPanel.ts` y `metricasFuentes.ts`) descuenta esos ids. Vale solo desde que se corra la 0077. Área crítica (acceso): cambio mínimo y aditivo.
- **1.5 — Grabaciones del 1 a 1.** No hace falta migración: `individual_clases_vistas` ya existe (0056) y guarda qué clase vio cada alumno; con el paso 1.4 también se mide play y avance (`individual_clase-<n>_…`).
- **1.6 — Rutas.** `LandingCurso` mide también los cursos de ruta con el prefijo `ruta-<id>_curso-<id>_` (el Centro sigue con `curso-<id>_`).
- **1.8 — `docs/reglas/metricas.md`:** etiqueta en el catálogo + excluir cuentas propias + caso en `pruebas_metricas.sql`.

## Medición: avance de los videos de Bunny (25/50/75 %)

Paso 1.4 del plan de obra EdTech (hallazgo A-5): hasta dónde ven los videos de Bunny. Por decisión de Juan, YouTube queda con play y final como estaba; solo Bunny suma avance.

- `dominio/analitica/avanceVideo.ts` (+test): `hitosCruzados` anota los hitos 25/50/75 % solo si se cruzaron mirando de corrido (salto máximo de 10 s entre avisos); arrastrar la barra no cuenta.
- `componentesmapa/curso/useEventosBunny.ts`: el protocolo player.js (play, timeupdate, ended) en un hook, compartido por `PlayerBunny` y `VideoPasoRegalo`. Cada aviso, una vez por montaje.
- `PlayerBunny` usa el hook y suma `onAvance`. Etiquetas: `etiquetaAvance(base, hito)` = `<base>_avance_<hito>`. Clases de cohorte `cohorte-<id>_clase-<n>`, 1 a 1 `individual_clase-<n>`, extra `cohorte-<id>_extra-<id>`, Centro `<p>_<posicion>`, mini-curso `regalo_<orden>` (más `_play_real` y `_fin`, porque `regalo_play_N` es el clic en la portada). Cada una con sufijo `_play` y `_avance_25/50/75`.
- `etiquetas.test.ts`: falla si alguno de los tres lugares deja de emitir el avance.
- El admin que mira la ficha de un alumno no mide.

## 23/10/2026 — Se mide el clic en «Entrar a la clase» (asistencia en vivo de las cohortes)

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 1.3 (hallazgo A-5, el cable que más falta para EdTech). **Sin migración.**

- **Qué:** los dos botones «Entrar a la clase» del panel del alumno (`CohortePanel.tsx`: la «Próxima clase» destacada y la fila del cronograma) ahora dejan un clic medido con la etiqueta `cohorte-<id>_clase-<n>_entrar`. El `user_id` viaja desde la sesión, así que cada clic queda ligado a la persona. Es la señal de **asistencia en vivo**: dice que entró a la reunión desde su panel, **no** que se quedó. Junto con `cohorte_clases_vistas` (grabaciones abiertas) permite saber si vino en vivo, la vio grabada o no la vio, sin cargar nada a mano.
- **Cómo:** `dominio/analitica/etiquetas.ts` (`etiquetaEntrarClase` y su lector `leerEntrarClase`, con tests; EdTech y el calendario las usan para saber de qué clase se trata). Los botones solo suman `data-analitica`: no cambia ni su aspecto ni su destino.
- **Condición para que funcione:** los mails y calendarios que se mandan a los alumnos tienen que llevar al panel y no al link crudo de Meet. Se revisó: los eventos que descarga el panel (`.ics`, botón 📅) ya dicen «entrá a tu panel para ver el link»; no hay ningún otro lugar de la web que muestre el Meet a un alumno.
- **Pendiente del 1 a 1:** hoy no existe un horario ni un botón de Meet para las clases 1 a 1 (no hay dato). Se cablea en el paso 7.6, cuando el calendario sea la fuente de esas clases.
- **Pruebas:** 3 nuevas (formato, lectura inversa y que los dos botones la emiten; si se quita uno, la prueba falla). Typecheck y todos los tests en verde. **Sin probar en producción (Juan):** entrar con una cuenta de alumno de prueba que NO esté en «Cuentas sin medir», tocar «Entrar a la clase» y buscar `cohorte-<id>_clase-<n>_entrar` en `eventos_uso`.

## 23/10/2026 — Medición por /api/medir: sobrevive al cambio de página, descarta bots y limita el ritmo

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, pasos 1.1 y 1.2 (hallazgos A-3 y A-4 de la auditoría). **Sin migración.** Toca el emisor global de medición (`Rastreador` en el layout raíz): publicar con el mismo cuidado que un cambio de pagos/login, aunque no sea área crítica.

- **Qué:** el navegador ya no usa la Server Action `registrarUso`: manda cada evento a **`POST /api/medir`** con `fetch(..., { keepalive: true })`. Un clic que cambia de página en la misma pestaña ya no corta el pedido. La ruta, antes de tocar la base: (1) acepta solo pedidos del propio sitio (cabecera `Origin`), (2) ignora a los buscadores y herramientas de prueba por agente de usuario (**el agente no se guarda**), (3) limita a 300 pedidos por minuto por conexión (memoria de la instancia; no escribe en la base), (4) rechaza cuerpos de más de 4 KB. El navegador tampoco envía si `navigator.webdriver` o si el agente parece un programa.
- **Se conserva todo lo anterior:** misma validación (`tipo`, ruta normalizada, origen reducido a canal, usuario siempre desde la sesión, `visitante_id` solo si es UUID) y la marca del navegador del paso 0.2 (la respuesta trae `sinMedir`).
- **Se elimina** `acciones/analitica.ts`: un punto público menos. (Una pestaña abierta con la versión vieja que mande un evento durante el despliegue falla en silencio una vez; no rompe nada.)
- **Archivos:** `app/api/medir/route.ts`, `datos/analitica/registrarEvento.ts` y `limiteMedicion.ts`, `dominio/analitica/bots.ts` y `limitador.ts` (puros, con tests), `componentesmapa/analitica/enviarUso.ts` y `marca.ts` (la marca se separó de `Rastreador.tsx` para evitar importaciones circulares), `Rastreador.tsx`, `medirClic.ts`, `AdminShell.tsx`.
- **Pruebas:** 12 de la ruta (válido, origen de la visita, usuario de la sesión, cuenta que no se mide, tipo inválido, etiqueta larga, bot, otro sitio, JSON roto, cuerpo enorme, límite por minuto y por conexión), 20 de bots, 6 del limitador. Typecheck, lint, todos los tests y `npm run build` en verde.
- **Sin probar en producción (lo hace Juan):** abrir una **ventana privada**, entrar a jnguitarra.com sin sesión, tocar «Quiero el mini-curso» y mirar que aparezca el clic: `select etiqueta, count(*) from public.eventos_uso where tipo = 'clic' and creado_en >= now() - interval '30 minutes' group by etiqueta;`. No se puede automatizar con Playwright porque un navegador automatizado se descarta a propósito.

## 23/10/2026 — Prueba cruzada de etiquetas: si se renombra un botón, falla en vez de dejar un número en cero

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 0.6 (hallazgo A-7 de la auditoría). **Sin migración y sin tocar ningún botón.**

- **Qué:** una prueba que cruza las dos puntas de cada número de Métricas. Lee el código de la web y falla si (a) una etiqueta de clic que lee un recorrido (los de Métricas → Recorridos y el «Camino hasta la compra» de cada producto) ya no la escribe ningún botón, (b) una de las **decisiones de compra** (`ETIQUETAS_CRITICAS`: inscribirme, pagar, WhatsApp de venta, lista de espera, play del regalo, libro…) dejó de emitirse, o (c) un prefijo que lee un recorrido (`regalo_aviso_`, `centro_video_`…) no tiene quién lo arme.
- **Por qué:** renombrar un `data-analitica` dejaba el número en cero sin ningún error. Hoy las 27 etiquetas leídas tienen su emisor (se verificó antes de escribir la prueba y la prueba lo confirma).
- **Cómo:** `dominio/analitica/etiquetas.ts` (lista de críticas y la regla `etiquetaEmitida`: etiqueta entera entre comillas, o con prefijo armado `${prefijo}_youtube`, o familia con número `regalo_pdf_${n}`) y `etiquetas.test.ts` (11 pruebas, incluido que una etiqueta renombrada falla). **Límite:** comprueba que la etiqueta existe escrita en el código, no que el botón se vea ni que el valor que se le pasa a una plantilla sea el correcto.
- **Regla nueva:** todo botón nuevo de decisión de compra se suma a `ETIQUETAS_CRITICAS`.
- **Pruebas:** typecheck y tests en verde.

## 23/10/2026 — Ventas y «Se enfriaron» leen todo, sin topes silenciosos

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 0.5 (hallazgos M-5 y M-6 de la auditoría). **Sin migración.**

- **Qué:** tres lecturas cortaban en silencio. (1) El widget **Ventas** leía solo las primeras 1.000 ventas del período; (2) la fuente `ventas` de los recorridos, igual; (3) **Se enfriaron** miraba solo los primeros 300 navegadores y 1.000 eventos. Ahora las dos primeras leen todas las páginas (`leerTodo`) y la tercera todos los navegadores en tramos y por páginas (`enTramos` + `leerTodo`). Con el volumen de hoy no cambia ningún número; evita que cambie sin avisar cuando crezca.
- **Cómo:** `datos/widgetsEspeciales.ts`, `datos/metricasFuentes.ts`; el descarte de cuentas propias usa la regla común de `dominio/analitica/exclusion.ts`.
- **Pruebas:** `datos/metricasBase.test.ts` (nuevo): `leerTodo` junta 3 páginas, termina en la primera incompleta, un error nunca es un cero y la falta de la 0060 se dice con todas las letras; `enTramos` parte y junta. Typecheck y 185 pruebas en verde.

## 23/10/2026 — «Respuestas a cuestionarios» ya no cuenta a las cuentas de Juan

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 0.3 (hallazgo M-1 de la auditoría). **Sin migración.**

- **Qué:** el widget «Respuestas a cuestionarios» (serie `respuestas_cuest`) contaba todas las filas con `count(*)` y no descartaba las respuestas de las cuentas de Juan, a diferencia del widget «Respuestas de un cuestionario». Ahora lee los mails (por páginas, sin el tope de 1.000 filas) y descarta los excluidos.
- **Cómo:** `dominio/analitica/exclusion.ts` (`esEmailExcluido`, `sinExcluidos`, con tests; una sola regla para todos los widgets que filtran por mail) y `widgetsSeries.ts` (`respuestasDeCuestionarios`). El aviso «falta la migración 0061» se conserva.
- **Efecto hoy:** ninguno medible (la consulta 10 de la auditoría dio 0 respuestas de cuentas admin); queda para que no se cuele cuando haya pruebas.
- **Pruebas:** typecheck y tests de analítica en verde.

## 23/10/2026 — El navegador se marca al entrar con cualquier cuenta que no se mide

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 0.2 (hallazgo A-1). **Sin migración.**

- **Qué:** hoy solo el panel admin marcaba el navegador (`jn_no_medir`). Ahora `registrarUso` le responde al navegador `true` cuando la cuenta que está navegando es una que Métricas no cuenta (cualquier admin o los mails de Configuración → Cuentas sin medir, incluso las de prueba que no son admin) y el navegador se marca y deja de enviar. Así un celular o una computadora donde se entró alguna vez con una de esas cuentas deja de contar aunque después se navegue sin sesión.
- **Cómo:** `dominio/analitica/cuentaSinMedir.ts` (la regla, con tests; es la misma que usa Métricas al leer), `datos/analitica/sinMedir.ts` (lectura con `clienteAdmin()`, recuerda 60 s por cuenta, devuelve solo un `boolean`; si la lectura falla devuelve `false`), `acciones/analitica.ts` (`registrarUso` devuelve `boolean`), `Rastreador.tsx` y `medirClic.ts` (`alResponderUso`), `AdminShell.tsx` (usa la misma función para marcar).
- **Importante:** el evento de esa cuenta igual se guarda y se descarta al leer (así la exclusión sigue siendo retroactiva); la marca solo evita ruido nuevo. La barrera definitiva sigue siendo el filtro de lectura (0.1).
- **Pruebas:** typecheck y tests de analítica en verde. **Sin probar a mano**: entrar con una cuenta de prueba de la lista y ver que `localStorage.jn_no_medir` queda en `1`.

## 23/10/2026 — Métricas descarta también los navegadores de tus cuentas (migración 0076)

Plan `ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`, paso 0.1 (hallazgo A-1 de `ARCHIVO/JNGUITARRA_V2/docs/auditoria_metricas_2026-10-23.md`). **Migración 0076 sin correr**: hasta que se corra, Métricas sigue como antes (el código no cambia).

- **Qué:** las tres funciones de Métricas que reciben `p_excluir` (`metricas_eventos`, `metricas_sesiones_con_todas`, `metricas_origen`) descartan, además de las sesiones donde aparece una cuenta excluida, todo evento cuyo `visitante_id` (id de navegador) haya aparecido alguna vez con una cuenta excluida. Cierra la fuga de las visitas anónimas desde el celular u otra computadora. Es retroactivo. Las firmas no cambian: el código de la web sigue igual.
- **Por qué:** la marca `jn_no_medir` solo se pone en los navegadores donde se abrió el panel y la regla por sesión no alcanza a una visita sin sesión iniciada.
- **Archivos:** `supabase/migrations/0076_excluir_navegadores.sql` (nueva función `navegadores_excluidos`), `supabase/pruebas_metricas.sql` (3 casos contra la base, se revierten solos), `supabase/auditoria_medicion.sql` y `auditoria_medicion_resumen.sql` (la misma auditoría en una sola consulta), `dominio/sistema/estado.ts` y su test, `supabase/verificar_migraciones.sql`.
- **Pruebas:** typecheck y tests en verde. **El SQL no se ejecutó desde acá**: Juan debe correr la 0076 y después `pruebas_metricas.sql` (tiene que decir «PRUEBAS OK»).

## 22/10/2026 — PDF en los reproductores, reproductor de rutas con la estética de Centro y «Ver clases» de alumnos 1 a 1

Pedidos de Juan. **Nada publicado ni migrado**: la migración 0075 queda para correr a mano en el SQL Editor (hasta entonces no hay PDF y todo lo demás sigue igual: la tabla es aparte y las lecturas son tolerantes). No toca pagos, mails ni login.

- **PDF descargable** (`supabase/migrations/0075_curso_pdfs.sql`, plan en `ARCHIVO/JNGUITARRA_V2/docs/plan_pdf.md`): bucket privado `materiales-cursos` (solo PDF, 20 MB) y tabla `curso_pdfs` (un PDF por curso y uno por clase; `lesson_id` nulo = el del curso). Tabla aparte y no columnas en `courses`/`lessons` a propósito: esas consultas piden columnas fijas y una columna inexistente dejaría la web sin cursos (mismo cuidado que `lessons.abierta`). **No** se reutilizó `lesson_resources`: viaja en las consultas públicas y su tipo `archivo` apuntaba al bucket público `materiales`.
- **Editor** (`editor/EditorPdf.tsx`, en `TarjetaCurso.tsx` y `FilaLeccion.tsx`): subir, reemplazar, renombrar y quitar. El nombre que ve el alumno es obligatorio. El PDF se sube directo al bucket con permiso de un solo uso (`datos/mapa/cursoPdfsAdmin.ts`); la ruta la genera el servidor. El link de Drive del curso se conserva como opción aparte. Borrar una clase, un curso o una ruta borra también los archivos del bucket.
- **Descarga** (`/curso/pdf/[id]`, `datos/mapa/cursoPdfEntrega.ts`): sin sesión → registro; con sesión, el PDF solo se entrega si `obtenerCursoDetalle` lo trae para esa persona, o sea **la misma regla del reproductor** (Centro: cualquier cuenta; ruta: compra o suscripción vigente, nivel desbloqueado, ruta disponible; borradores solo admin). Decisión distinta al plan escrito: el plan decía «solo compra vigente, no suscripción», pero la suscripción ya da acceso a los videos de la ruta y dos criterios distintos se desfasarían. Link firmado de 60 s. Sin PDF no hay botón; sin cuenta el botón lleva al registro.
- **Reproductor de rutas**: `CursoView.tsx` dejó su pantalla propia y dibuja todo con `LandingCurso.tsx` (la de Centro). Se conserva lo propio de las rutas en `curso/AvisosRuta.tsx` (cartel «te faltan N clases», aviso de nivel desbloqueado), el progreso del curso y de la ruta en la tarjeta del curso, y el paso al curso siguiente. Sin la tarjeta del metrónomo y sin medición (los cursos de ruta no se miden). Quedó sin uso el bloque del reproductor viejo de `plataforma.css` (`curso-layout`, `curso-playlist*`): se deja para una limpieza aparte.
- **Alumnos 1 a 1 → «Ver clases»** (`/admin/individuales/[id]/clases`): botón naranja en la ficha. Reutiliza `ClasesGrabadas` en modo «solo mirar» (no marca clases como vistas ni toca el progreso del alumno). Los videos se firman en `obtenerClasesIndividualesDeAlumno`, que exige admin.
- **Pruebas**: `storageCursos.test.ts` (rutas del bucket); `estado.test.ts` y `mapa-web.generado.json` al día con la 0075. Typecheck, lint y 1216 tests en verde. **Sin probar a mano**: subida real, descarga real y la pantalla de rutas (falta correr la 0075 y que Juan los mire).

## 22/10/2026 — Reparación del prototipo de calendario

- **Vista semanal**: la grilla abre en la jornada de 07:00 y conserva la posición al filtrar, crear, mover, estirar o cambiar el zoom; antes cada repintado volvía a las 00:00 y dejaba los eventos fuera del área visible. En pantallas angostas la semana tiene desplazamiento vertical propio y vuelve a mostrar el nombre y la hora de cada bloque.
- **Arrastre**: las previsualizaciones de la bandeja ya no quedan pegadas en otras columnas y el resaltado completo de la zona se mantiene para las tarjetas; la duración sugerida de cada tarea (2, 3 o 4 h) se usa al reservar y en el formulario.
- **Accesibilidad**: en la vista de mes, Enter o Espacio sobre un evento abre solo el detalle, sin disparar además el alta de una actividad nueva.

## 22/10/2026 — Indicador preciso al mover eventos

- Al arrastrar un evento en la semana, la vista previa ahora marca solo la franja exacta que ocuparía, con horario y duración. El imán determina la posición y los solapamientos se muestran como destino inválido; el resaltado completo de la zona se mantiene para las tarjetas de la bandeja.

## 22/10/2026 — Grilla semanal más despejada

- La grilla del calendario ahora dibuja líneas y etiquetas solo en horas completas, sin marcas visuales en los :30. El imán de 15/30/60 minutos sigue controlando la precisión al crear, mover y estirar eventos; la ayuda aclara la diferencia entre lectura visual y ajuste.

## 22/10/2026 — Bandeja de trabajo y bloques largos en el calendario

- **Bandeja mixta** (`ARCHIVO/JNGUITARRA_V2/docs/prototipos/calendario-trabajo-prototipo.html`): «Ideas para priorizar» pasa a llamarse **Bandeja de trabajo**. La simulación combina ideas de contenido, tareas sugeridas desde Métricas/Marketing/Cursos y una anotación manual; cada tarjeta marca su origen y si sería automática o manual. «Anotar tarea» representa el punto de entrada común desde cualquier pantalla de la web, sin conexión real.
- **Planificación**: al llevar una tarjeta o crear un evento se propone un bloque de enfoque de 2 horas (las tarjetas pueden sugerir más); el formulario ofrece todo el tiempo libre disponible hasta 4 horas, sin cruces ni salida de la jornada. Si el horario tocado no admite el bloque sugerido, se propone la duración libre mayor para ese horario.
- **Deshacer**: botón visible y `Ctrl+Z` revierten la última tarea agregada, evento creado, movimiento o cambio de duración; el historial es local a la pestaña. Se probó también la restauración de una tarjeta al deshacer su planificación.
- **Límites**: son datos de muestra; la bandeja no recibe tareas reales de Métricas, Marketing ni otras pantallas, y nada se guarda en la web.

## 22/10/2026 — Prototipo de calendario editorial y clases

- **Grilla horaria semanal**: se agrega el eje de horas visible a la izquierda y el imán configurable de 15, 30 o 60 minutos. Los eventos se ubican por hora y duración, se pueden estirar desde el borde inferior y ajustan su tamaño al intervalo elegido; el formulario permite crear bloques de esos intervalos, incluidos los de 15 minutos.
- **Corrección del alta**: se inicializan las categorías al abrir el prototipo para que el formulario asigne el tipo seleccionado y los eventos nuevos aparezcan en la semana. Sin esta inicialización, el guardado se confirmaba pero la tarjeta quedaba invisible.
- **Archivo nuevo** (`ARCHIVO/JNGUITARRA_V2/docs/prototipos/calendario-trabajo-prototipo.html`): maqueta local para organizar contenido de redes y YouTube, grabaciones de cursos, campañas y clases 1 a 1. Incluye vistas de mes, semana y agenda; tocar un día abre la reserva de un bloque de 15 minutos a 4 horas y permite elegir YouTube, Reel/redes, curso, alumno, cohorte, técnico, campaña u otro. La validación mantiene los bloques dentro de las franjas horarias de muestra y evita solapamientos.
- **Ideas y calendario**: las ideas quedan como una lista filtrable permanente al costado, ordenadas con ganadoras primero, con texto, origen y destino según el panel actual. Se puede arrastrar una idea a una fecha y confirmar la actividad. Los eventos del calendario se arrastran entre días y se estiran desde el borde inferior para ajustar su duración; se conservan los topes de 4 h, las franjas y la validación de cruces.
- **Vista semanal prioritaria**: pasa a ser la vista inicial y usa el ancho de pantalla; en escritorio se reserva la columna lateral solo para las ideas. Cada día muestra dos franjas de trabajo (mañana 09–13 y tarde 14–17, horarios de muestra), con ocupación visible y selección del horario al tocar la franja, sin un botón adicional. Al crear una actividad o soltar una idea/evento en una franja, el calendario conserva la vista semanal y asigna un horario válido dentro de ella; en pantallas angostas se puede desplazar horizontalmente.
- **Categorías y colores**: YouTube, Reels, clases individuales, Web, Cohortes, Cursos/grabaciones, Campañas y Otros tienen colores suaves iniciales. El panel «Categorías y colores» permite cambiar nombres/colores y agregar categorías; filtros, formulario, leyenda y tarjetas se actualizan juntos. La edición es local a la pestaña y se pierde al cerrarla.
- **Priorización**: muestra ejemplos de señales (pedidos de alumnos, rendimiento a revisar y fechas de campaña), identificadas como muestra; no inventa métricas ni afirma que esos pedidos estén registrados. Complementa el Tablero y `ARCHIVO/JNGUITARRA_V2/docs/plan_campana.md`, no los reemplaza.
- **Límites**: todas las ideas/eventos son de muestra y los cambios viven solo en la pestaña abierta. No lee ni actualiza Ideas de contenido, no toca `src/` ni la web desplegada, no usa datos personales ni se conecta a Google Calendar. El sitio ya ofrece a alumnos enlaces/descarga de calendario para clases de cohorte; eso no es sincronización de la agenda administrativa. OAuth y sincronización quedan para decidir aparte.

## 21/10/2026 — Prototipo del recorrido del alumno (embudo interactivo)

- **Archivo nuevo** (`ARCHIVO/JNGUITARRA_V2/docs/prototipos/panel-recorrido-prototipo.html`): segunda maqueta del panel, esta vez centrada en el recorrido y no en el dashboard de KPIs. Es el punto intermedio entre `ARCHIVO/JNGUITARRA_V2/docs/prototipos/panel-edtech-prototipo.html` y la referencia `ARCHIVO/JNGUITARRA_V2/docs/refes/dashboard_anal_tico_edtech.html` (que se usó solo como referencia visual: no se modificó).
- **Qué muestra**: (1) "Tu día" con la cola de trabajo y el calendario de sesiones; (2) el embudo de 9 etapas, clicable, donde cada etapa dice de qué evento real sale su número y si hoy se mide, se mide a medias o no se mide; (3) la línea de tiempo del recorrido con escala comprimida (minutos → días); (4) dónde se pierde la gente, etapa por etapa; (5) qué usan de verdad, con filtro por tipo de acceso; (6) la curva de retorno; (7) qué cursos hay que regrabar, con la retención clase por clase y veredicto; (8) las dos cohortes de pago y las entradas de plata por producto; (9) los seis eventos que faltan para que el panel pueda existir de verdad.
- **Realidad del repo, no inventada**: rutas, precios (EGC $200.000 ARS / $240 USD, Ritmos Folclóricos $150.000 ARS / $160 USD), nombres de herramientas y apps, canales de comunidad y eventos ya existentes (`vista_pagina`, `curso_abierto`, `herramienta_usada`, `app_usada`) salen del código. Las cifras son de ejemplo y están rotuladas como tales.
- **Técnico**: HTML + CSS + JS vanilla en un archivo, gráficos en SVG a mano, sin librerías ni CDN: se abre con doble clic y funciona sin internet. No se tocó la web, ni `src/`, ni la base de datos.
- **Corrección al prototipo anterior**: en `ARCHIVO/JNGUITARRA_V2/docs/prototipos/panel-edtech-prototipo.html` las etiquetas de texto de los SVG se creaban sin padre y nunca se dibujaban. Corregido en ambos archivos (el texto ahora se anexa al SVG activo) y se reordenaron rótulos que se superponían en embudo, TTFV, recorrido, abandono, entregas y NPS.

## 21/10/2026 — Prototipo visual del panel EdTech (desde cero)

- **Archivo nuevo** (`ARCHIVO/JNGUITARRA_V2/docs/prototipos/panel-edtech-prototipo.html`): maqueta estática y visual del panel de métricas EdTech, hecha desde cero a partir de `ARCHIVO/JNGUITARRA_V2/docs/framework_metodol_gico_de_m_tricas_edtech.md`. No usa ni consulta las maquetas de `ARCHIVO/JNGUITARRA_V2/docs/refes/` y no se apoya en datos reales: todos los valores son ficticios y están rotulados como tales.
- **Contenido**: embudo de aprendizaje, medidor de TTFV, línea de tiempo del recorrido, mapa de calor de retención por cohorte, abandono por lección, anillos de finalización por curso, composición del engagement, entregas, alumnos activos, curvas de retención gratis vs de pago, radar comparativo, NPS, recurrencia, canales de origen y burbujas CAC vs LTV, más el cuadro de mando con las 5 decisiones tácticas del framework.
- **Técnico**: HTML + CSS + JS vanilla en un único archivo, con los gráficos dibujados en SVG a mano (sin librerías, sin CDN, sin conexión): se abre con doble clic y funciona sin internet. No se tocó la web, ni `src/`, ni la base de datos.
- **Para qué sirve**: discutir qué señales existen hoy en la plataforma y cuáles habría que instrumentar, antes de decidir si vale la pena construir el panel de verdad.

## 21/10/2026 — Prototipo nuevo de inteligencia de negocio EdTech

- **HTML desde cero** (`ARCHIVO/JNGUITARRA_V2/docs/refes/dashboard_inteligencia_negocio_edtech.html`), a partir de `docs/edtech_dashboard.md` y la auditoría del código, sin basarse en las maquetas HTML de `ARCHIVO/JNGUITARRA_V2/docs/refes/`: vista de negocio centrada en web, contenidos, recorridos y segmentos agregados. Los filtros de período/producto y las lecturas de contenido son interactivos; todos los números están marcados como demostrativos.
- **Auditoría reflejada en la maqueta**: propone reutilizar eventos, recorridos, altas y pagos existentes; diferencia sesiones de personas y deja como parciales la atribución y el progreso. No se agrega una tabla de eventos ni se ejecuta una migración; una migración aditiva solo se evaluaría si la instrumentación aprobada requiere datos que no existen.

## 21/10/2026 — Prototipo externo del recorrido EdTech

Pedido de Juan: revisar `ARCHIVO/JNGUITARRA_V2/docs/refes/dashboard_metodol_gico_edtech.html` y `docs/plan_recorrido.md` para pensar una tercera vista de Métricas, integral y centrada en el recorrido del estudiante.

- **Prototipo** (`ARCHIVO/JNGUITARRA_V2/docs/refes/dashboard_metodol_gico_edtech.html`): reemplaza cifras y diagnósticos que podían confundirse con medidas reales por una muestra explícitamente ficticia; distingue señales medidas, parciales y pendientes. Incluye selector de curso y período ilustrativo, filtros del resumen agregado y propuesta de integración.
- **Framework EdTech** (`ARCHIVO/JNGUITARRA_V2/docs/framework_metodol_gico_de_m_tricas_edtech.md`): se suman TTFV, finalización/abandono, entregas, impacto, recurrencia/NPS y CAC/LTV como ideas a evaluar, con sus datos previos necesarios. Los umbrales y pesos de ese documento no se adoptan. Se aclara que hay clases completadas en funciones de progreso, pero falta auditar cobertura y cálculo por curso para Métricas.
- **Integración futura**: tercer modo de `/admin/metricas`, reutilizando las medidas existentes y evaluando consolidar el visor de Recorridos que hoy se abre desde Configuración. No se modificaron la web ni la base. Antes de implementar datos de aprendizaje habrá que definir atribución, relación entre etapas y progreso, como señala `docs/plan_recorrido.md`.
- **Privacidad y límites**: se retiraron los nombres y correos de alumnos de la maqueta previa. El HTML es local, no conectado y no identifica personas; las cantidades de ejemplo no son resultados ni tasas de conversión.
- **Reorientación visual** (`ARCHIVO/JNGUITARRA_V2/docs/refes/dashboard_anal_tico_edtech.html`): a pedido de Juan, el prototipo adopta el formato de tablero analítico de esa referencia (KPI, embudo, barras por curso, estado agregado y matriz de lectura). El detalle de salud queda agregado por curso, sin filas individuales. Dispositivos, TTFV, finalización y puntajes no disponibles aparecen como pendientes/parciales; no hay acciones de envío ni dependencias externas.

## 21/10/2026 — EGC: hero antes del video y botón fijo de inscripción

- **Orden y título del video** (`src/app/(marketing)/cursos/egc/page.tsx`): el hero pasa antes del video y el título queda con el formato de Ritmos Folclóricos: «Mirá cómo vamos a trabajar en 8 semanas (3 min)».
- **Inscripción** (`src/ui/BarraFijaInscripcion.tsx`): barra compartida con Ritmos Folclóricos; en EGC aparece al salir del CTA del hero, lleva a `/cursos/egc/inscripcion` y se oculta al llegar a precios. Reemplaza la antigua barra móvil fija de WhatsApp; los accesos a WhatsApp del hero y el cierre se mantienen.
- **Estilos y seguimiento** (`src/estilos/egc.css`, `src/estilos/ritmosfolk.css`, `src/estilos/cookies.css`, `src/estilos/globo-mensaje.css`, `src/dominio/analitica/recorridos.ts`): se unifica la barra, se actualizan sus eventos y se reubican el aviso de cookies y el botón flotante para que no la tapen.

## 21/10/2026 — Ritmos Folclóricos: video de presentación en Bunny, reubicado debajo del héroe y sin botón "Ver precio"

Pedido de Juan: poner el video justo debajo de la apertura, antes de «Lo que vas a tocar», con portada propia, encabezado/bajada nuevos y quitar el botón «Ver precio» del héroe.

- **Video** (`src/contenido/video-landing.ts`, `src/app/(marketing)/cursos/ritmosfolk/page.tsx`): ID `a68b2dfb-e2ec-4ef4-b3a0-985bf69a8530` en `VIDEO_LANDING_RITMOSFOLK` (misma biblioteca que el EGC). Se mueve debajo de `<AperturaRitmosFolk>` y se pasa a `curso="ritmosfolk"`. Se usa la portada `public/imagenes/portadas/curso-rasgueo-chacarera-landing.webp` (agregada a `MEDIDAS` con `npm run medidas`).
- **Copy** (`src/contenido/ritmosfolk-landing.ts`): nuevo `RITMOSFOLK_VIDEO` con título «Mirá cómo vamos a trabajar en 8 semanas (4 min)» y la bajada solicitada.
- **Hero** (`src/componentesmapa/cohorte/ritmosfolk/SeccionesRitmosFolk.tsx`): se saca el enlace «Ver precio»; queda solo el botón «Inscribirme»/acción principal.
- **Estilos** (`src/estilos/ritmosfolk.css`): `.rf-video` centrado con fondo sutil y marco más protagonista (sombra/glow). Sin ID de video, la sección no se dibuja igual que antes.
- **Build** (`src/app/(marketing)/cursos/ritmosfolk/page.tsx`): la comparación del ID constante con `''` fallaba porque TypeScript conoce el literal no vacío; se usa `Boolean(...)` para mantener la condición sin esa comparación imposible.

---

## 2026-12-12 — Canciones: «Dónde más está» · Bubbletronome actualizado · Chacarera del Pensador en Machete Modal
- **Canciones sin videos propios (arreglo):** la grilla de la comunidad solo mostraba canciones con al menos un video, así que una con solo «Dónde más está» no aparecía. Ahora se ve con un video o un lugar (`tarjetaVisible` suma `cantidadLugares`); la tarjeta sin videos dice «Dónde está». Selector de lugares (rutas, módulos, clases, vivos, otras canciones, YouTube, video nuevo) en `ListaLugaresCancion`. Cursos de la comunidad: solo rutas + filtro de nivel.
- **Canciones (migración 0138, SIN correr):** tabla `canciones_comunidad_lugares` (título + enlace + orden por canción). Editor: lista «Dónde más está» dentro de cada canción (`ListaLugaresCancion.tsx`, acciones en `datos/mapa/lugaresCancion.ts`); el miembro la ve debajo de los videos (`DetalleTarjeta`, medida con `comunidad_cancion_lugar`). Acepta una página de esta web (`/ruta/…`) o un link web (YouTube). Los videos de Canciones ya aceptaban Bunny o YouTube. `ConfigTarjetas.relacionExtra` lee la tabla junto con la canción.
- **Bubbletronome:** copia de la web puesta al día con `APPS/BUBBLETRONOME` (estilos, metrónomo, universo, index: reordenado del celular del 29/10). Sin push. `publicar-en-web.mjs` ahora solo se frena por errores de las apps pedidas por nombre.
- **Mapa de cursos → playlist (arreglo):** el módulo del mapa llevaba a la landing de la ruta para todos. Ahora va a `/curso?id=N&desde=mapa`; `CursoView` manda a `/ruta/<id>` solo a quien no tiene acceso (`curso.sin_acceso`, campo de solo lectura nuevo en `datos/mapa/curso.ts`; no cambia qué videos se firman).
- **Cursos en la comunidad:** `/comunidad/cursos` (el mismo `MapaCursos`, clase `mc-com` en dos zonas, prototipo `docs/prototipos/mapa-comunidad.html`), enlace «Cursos» arriba de Vivos en el menú de la comunidad y en el desplegable Miembros del Header.
- **Machete Modal:** cargada en Supabase «Chacarera del Pensador» (id 1526, formato v2 con estructura, 24 compases) con `scripts/sembrar-folklore.mjs --desde … --solo «título»` (opciones nuevas). El desafío de nivel NO se tocó.

## 07/12/2026 — Mail «Cuenta a medio camino» y botón «Enviar ahora» (área mail, sin subir ni probar en pantalla)
- Automatización nueva (migración 0125, apagada): a quien se registró solo y a los 7 días no confirmó el mail, una vez. Invitados afuera.
- «Enviar ahora» en las automatizaciones del motor: manda a quienes les toca sin cambiar el interruptor; tope 90; respeta baja y no repite.
- Falta: correr la 0125 en Supabase y probar que /recuperar active una cuenta sin confirmar.

## 2026-11-13 (noche, 3) — Calendario de la comunidad: Gratis/Membresía, «Agregar a mi calendario» y Vivos desde el archivo

- **Pedido de Juan:** sin «a confirmar/confirmada»; cada fecha del archivo lleva `acceso` (`gratis` | `membresia`, dentro del archivo: **sin migración nueva**). Todos ven todas las fechas; el link de la sala solo para miembros o si la fecha es gratis. La URL de la grabación nunca llega al navegador.
- **Ventanita:** título, hora y botones con ícono propio: «Ir a la clase», «Ver clase» (→ `/comunidad/vivos`) y «Agregar a mi calendario» (Google Calendar, se arma en el navegador: `dominio/calendario/agendar.ts`).
- **Vivos** (solo miembros/admin): arriba el último video, debajo la lista; reproductor de Drive/YouTube/Bunny (`dominio/calendario/incrustar.ts`). Se sacó el ojo y el registro de vistas (`acciones/vivos.ts`, `datos/vivosVistas.ts`; la tabla `comunidad_vivos_vistas` queda). `leccionesTotal` cuenta los vivos del archivo.
- **PC:** «Sincronizar» pasó a «Exportar»; casilla «En la comunidad» + Gratis/Membresía; los valores viejos ('publicado'/'confirmado') se leen como Membresía.
- Verificado: tsc, eslint, 2095 pruebas, build; PC: 6 de reglas, 4 de servidor, pantalla jsdom. No probado: Drive embebido real, Importar con Supabase real.

## 2026-11-13 (noche, 2) — El calendario del admin se fue; la comunidad queda con un calendario estático + «Importar»

- **Decisión de Juan (mensaje final, reemplaza la exportación del paso anterior):** gasto cero. Todo el calendario se edita en la PC (`TECNOLOGIA/CALENDARIO_LOCAL/`); la web conserva SOLO `/comunidad/calendario`, estático, con un botón **Importar** (admin). Lo que había cargado en el calendario del admin se pierde y no importa; las cohortes y sus fechas van por otro lado.
- **Sacado:** `/admin/calendario` y sus componentes, `acciones/calendario.ts`, `datos/calendario/*` (escritura, bandeja, asistencia, publicación, enlace, lectura, exportación temporal), la ruta `.ics` (`api/calendario/[token]`), las reglas del editor (`dominio/calendario`: entradas, solapamiento, repetición, ics, títulos…), el menú «Calendario» del admin y los avisos «clases de hoy» de la campanita del admin. Con ellos, todo lo que unía el calendario con **cohortes** (agendar cohortes, mostrarlas en la comunidad, mezclarlas en el calendario).
- **Nuevo:** `dominio/calendario/archivoComunidad.ts` (valida el archivo que sube Juan y lo convierte en fechas; 7 pruebas), `datos/calendarioComunidad.ts` (lee/guarda el archivo en el bucket privado `calendario`, con caché de 5 minutos), `acciones/calendarioComunidad.ts` (Importar, solo admin) y `ImportarCalendario.tsx`. **Migración 0116** (`calendario_comunidad_archivo`): crea el bucket privado; la corre Juan en el SQL Editor.
- **Para la comunidad:** «Ver clase» abre el link de la grabación (Drive u otro) en vez de ir a Vivos; sin avisos de campanita al publicar; sin clases de cohorte mezcladas. Miembros ven Meet y grabación; quien no es miembro ve la fecha sin links (como antes).
- **No se tocó:** el panel del alumno (cohortes, clases, «agregar a mi calendario»), pagos, mails ni login. **Vivos** sigue leyendo `calendario_eventos` (clases grabadas ya cargadas): hoy no se le pueden sumar nuevas; las tablas `calendario_*` quedan en la base (SQL opcional para borrarlas en la migración 0116).
- Verificado: tsc, eslint, pruebas y compilación completa.

## 2026-11-13 (noche) — Calendario a la PC: exportación única desde la web (paso 0)  ← **reemplazado** por la entrada de arriba (la exportación ya no existe)

- **Decisión de Juan:** gasto cero. El calendario de trabajo pasa a la PC (`TECNOLOGIA/CALENDARIO_LOCAL/`, ya construido; ver su `CLAUDE.md`) y la web queda solo con el calendario de la comunidad, alimentado por «Sincronizar».
- **Hecho en la web (único cambio):** en el calendario del admin, menú «⋯» → **«Exportar a la PC…»** (`datos/calendario/exportacion.ts`, acción `exportarCalendarioParaPc`): baja `calendario-web.json` con eventos, categorías y alumnos (solo número y nombre). Solo lee; es temporal (se va con el calendario del admin).
- **Falta (con el OK de Juan, paso por paso):** que la comunidad lea el archivo sincronizado, el botón Sincronizar del admin y quitar el calendario del admin con sus enchufes. La lista de enchufes está en `CALENDARIO_LOCAL/CLAUDE.md`.
- Verificado: tsc, eslint, 2133 pruebas y compilación completa.


## 2026-11-13 — Reinicio de foco, de Meta y de la documentación (decisión de Juan)

- **Foco único: lograr vender «algo».** Todos los proyectos pendientes quedan en pausa hasta la primera venta; avanzan solo hosting, respaldos, monitor, probar el débito automático y el contenido para atraer gente. Las métricas arrancan **desde cero el 13/11/2026** (Google Analytics desde ese día); la oferta lleva congelada tiempo y el cobro recién quedó armado.
- **Regla de oro reforzada** (Juan: «arma cosas de más que después tengo que quitar»): hacer exactamente lo pedido; si algo conviene sumar o sacar, avisar y preguntar antes. Escrita en el `CLAUDE.md` raíz, en el de esta web (principio 10), en `AGENTS.md` (regla 7) y en la memoria de Claude.
- **Meta, reinicio:** lo hecho antes (conexión por API, scripts, datos, prototipo, experimento de 1 reel) fue una prueba y se descarta; ver `METRICAS/ESTADO.md`. Idea para la v2: panel en EDITOR_IA que arme el `utm_content` por pieza y publique desde la PC (a verificar permisos de la API). El borrado de los archivos viejos quedó pendiente de confirmación.
- **Hosting:** Vercel Hobby es solo uso no comercial (fair use oficial) y se cobra desde ahí → `docs/evaluacion_hosting.md` (opciones, recomendación y qué mover si se migra).
- **Respaldos y monitor:** `docs/guia_respaldos_y_monitor.md` (pasos de `pg_dump`, prueba de restauración, alternativas y UptimeRobot).
- Docs ajustadas: `memory.md`, `PROYECTOS.md`, `pendientes.md`, `plan_web_liviana.md` (en pausa), `servidores.md`, `METRICAS/*`, `HERRAMIENTAS.md`, `/aprender`.


## 2026-11-13 — Cohortes cerradas con «Avisame», clics a Google y regla «solo Google»

- **EGC sin cohorte abierta con lugar** (pedido de Juan, tabla aprobada): el botón del hero pasa a «Avisame del próximo grupo» (`#lista-espera`), la barra fija a «Avisame» y la tarjeta de precios se oculta; con cohorte abierta todo queda como antes. Ritmos ya lo hacía. Para cerrar una cohorte futura alcanza con ponerla en estado `cerrada`. Etiquetas nuevas: `egc_hero_avisame`, `egc_barra_avisame` (`accionPrincipalEgc` en `contenido/egc-antes.ts`). El FAQ aún dice «tocá Inscribirme» (texto de Juan, no se tocó).
- **Clics a Google Analytics:** todo `data-analitica` viaja como evento `clic_boton` + `etiqueta` (`GoogleAnalytics.tsx`, `etiquetaParaGoogle` en `dominio/analitica/googleAnalytics.ts`, solo con consentimiento y en páginas públicas). Sin costo de Vercel.
- **Regla de código «medición solo por Google»:** `dominio/analitica/medicionSoloGoogle.test.ts` congela los archivos que usan la tubería propia vieja y los que guardan `eventos_uso`; uno nuevo hace fallar el test. Regla en `docs/reglas/metricas.md`. Candidatos futuros a enlazar con Google anotados en `docs/pendientes.md`.
- **Panelcito de Métricas** (`/admin/metricas`, `PanelMetricas.tsx`): vuelve el Lienzo de widgets editable (arrastrar, cambiar gráfico/tamaño/período, agregar), pantalla guardada `panel`, con widgets que leen tablas propias (cuentas, mails, comunidad, ventas, mensajes) y varias formas de ver el mismo dato (número, línea, anillo, barras, ranking). Los widgets que leen visitas y clics (`WIDGETS_DE_USO` en `catalogo.ts`) no se ofrecen ni se calculan mientras la medición propia esté apagada. Datos guardados 24 h en el navegador; «Actualizar» a mano.
- **Contenido web → pestaña «Apps y herramientas» SACADA** (pedido de Juan: no cumplía función; leía Métricas). Los comentarios de las apps siguen en Mensajes y Hoy.
- **Escalera de valor APAGADA** (pedido de Juan, adelanta el paso final del plan §10 ter): interruptor `ESCALERA_ACTIVA = false` en `dominio/analitica/escalera.ts`. Las secciones «Escalera de valor» (cohortes → Ajustes, Configuración → Productos, regalo, libro, cursos) no se dibujan, EdTech no ofrece sus vistas y Sprint no la lee. No se borró nada (tabla `escalera_items`, usada por el filtro «Ruta» de Recorridos). El borrado del código queda para el final.
- **TABLERO SACADO DE LA WEB** (pedido de Juan, 13/11/2026: era solo para él, lo usó poco, gastaba Vercel; el flujo nuevo va en su PC). Se fueron: Tablero (kanban, Hoy, Sprint, Campañas, Ideas de contenido), las fichas 💡🎯📅 (de Mensajes, EdTech, editor de cursos y widgets), «Etiquetas del Tablero» de Configuración, el menú «Tablero», y el código de acciones, consultas y reglas de sprints, campañas, tarjetas e ideas. `/admin` ahora redirige a `/admin/metricas`; `/admin/kanban` e `/admin/ideas` también. El calendario dejó de leer campañas, sprints, ideas y tarjetas (menos consultas). **Copia del front para mirar (sin funciones): `MARKETING/TABLERO_RESPALDO/`.** No se respaldaron datos (decisión de Juan); **las tablas siguen en Supabase sin tocar**. No se tocó código de pagos: `adminTareas.ts` conserva solo `crearTareaDesdeVenta` (los avisos de pago siguen anotando una fila que hoy nadie ve). Perdidos a propósito: la columna «Para hoy», las sugerencias de Sprint y los atajos de agendar desde idea o misión.
- **«Para Claude (.md)»** en el panelcito (reemplaza al Informe para Claude viejo, que sigue apagado): baja los números ya cargados en pantalla como Markdown, armado en el navegador (`dominio/analitica/informePanelMd.ts`), **sin pedirle nada a Vercel** y sin datos personales (de las listas solo la cantidad).
- **«Para Claude (.md)» de Métricas, ampliado** (pedido de Juan: ese botón tiene que llevar toda la información posible; NO un botón por persona, que se sacó): además de los números del panel (ahora con el detalle de las listas: mensajes, respuestas de texto, personas del mini-curso), suma la sección **«Recorridos de las personas»** de los últimos 30 días (`datos/recorridosParaClaude.ts`, `dominio/analitica/recorridoMd.ts`): quién se anotó, creó cuenta, compró, se inscribió, respondió, abrió un link de un mail, y los mails que recibió. Una sola consulta al tocar el botón (~10 lecturas grandes acotadas al período, tope 150 personas), nada automático. **El archivo lleva nombres, mails y mensajes**: se avisa en su encabezado. No incluye lo que hizo cada persona en el sitio (eso lo mide Google Analytics en conjunto).
- **Google Analytics ampliado (pedido de Juan: «sí a todo con Google Analytics»):** (1) **videos**: el play, el avance (25/50/75 %) y el final salen de `medirClic` a Google como `video_start`/`video_progress`/`video_complete` (`googleEventos.ts`, `eventoGoogleDeEtiqueta`), sin pasar por Vercel; (2) **se mide también** el panel del alumno, las clases y la comunidad, y el mini-curso y el libro **con la dirección limpia** (`rutaParaGoogle`: `/regalo/minicurso/<código>` → `/regalo/minicurso`; `page_location` y `page_referrer` fijados para lo que Google mide solo); siguen sin medirse `/admin`, `/api`, `/auth`, `/restablecer`, `/entrar-sin-clave`; (3) **user_id**: con sesión, `IdentidadGoogle` (en `AlumnoShell`) le da a Google el UUID de la cuenta —nunca el mail—. **A comprobar tras publicar:** que en «Tiempo real» aparezcan los eventos de video y que ninguna dirección muestre un código; que Juan actualice Privacidad. Pendiente: logout no borra el `user_id` de la pestaña.
- **«Clics por mail»** sumado al mismo «Para Claude (.md)» (pedido de Juan: de los extras posibles, solo este): por cada mail de Redactar de los últimos 30 días, enviados, personas distintas que tocaron un link, clics y a dónde (`dominio/analitica/clicsMailMd.ts`); sin nombres, sin tus cuentas, no incluye los mails automáticos. Va en la misma consulta del botón (dos lecturas más, acotadas).
- **Widget «Quién se anotó al mini-curso» corregido:** decía «Completó» (= recibió los 2 mails) junto a «no vio ningún video» (columna medida con la medición propia, apagada). Con la medición apagada la columna de videos muestra «—» y se ahorran esas consultas; la etiqueta pasó a «Recibió los mails».
- Verificado: tsc, eslint (0 errores), 2127 pruebas. Mapa de la web regenerado (`npm run mapa`).


## 09/11/2026 — Oferta B: una sola membresía en tres accesos (ÁREA CRÍTICA: pagos y mails; migración 0115)

Decisión de Juan: se vende UNA membresía en tres plazos —**Mensual** $12.000 (débito automático, solo Argentina), **3 meses** $30.000 (USD 30) y **1 año** $100.000 (USD 90), estos dos de pago único—. Todas las landings (Membresía, Club del Rasgueo, Armonía y cada ruta) son puertas de entrada a lo mismo; se sacó la «Ruta única». Textos exactos del prototipo `docs/prototipos/landing-tipica-ofertas.html`.

- **Landings**: las 4 puertas y `/ruta/[id]` usan el mismo bloque de tres tarjetas (`landingventa/PlanesAcceso.tsx`) con los textos de `contenido/landing-ruta.ts`; «Todos los accesos incluyen»; tabla de dos columnas; preguntas nuevas; tira con «+N lecciones de todos los niveles» y tarjeta «Clases grabadas y sumando» (solo en la puerta general). El ahorro («ahorrás 17 %») se calcula con los precios vigentes (`dominio/membresia/precios.ts`). El número de lecciones se cuenta solo (`datos/leccionesTotal.ts`: clases publicadas de rutas y de cursos gratis + videos de YouTube del Centro; cache con la etiqueta `catalogo`). Los vivos grabados publicados del calendario también suman (cada uno cuenta como una lección).
- **Cobro** (🔒): el mensual sigue por débito automático (`iniciarSuscripcionMp`, sin cambios). 3 meses y 1 año van por Checkout Pro como un `pedido` de tipo `suscripcion` con `producto_id` = meses (3 o 12) — **sin migración**; `/comprar/suscripcion?plazo=3|12`. El webhook (`pedidosConfirmar.ts`) da `activarSuscripcion` por `trimestre` o `anio`. Los precios de estos dos salen del panel (`ConfigMembresia`: `precio3m*`, `precio12m*`) o, vacíos, de fábrica (`PRECIOS_PLAZO_POR_DEFECTO`). Solo se venden con la membresía prendida y la venta en «Real».
- **Rutas y subrutas ya no se compran**: `iniciarCompra` solo acepta la suscripción; `/comprar/ruta/[id]` redirige a `/membresia`; se sacó el botón «Comprar la Ruta única» del candado del reproductor, la pestaña «Precio y acceso» de cada ruta y la pestaña «Personas» (dar acceso a una ruta). Los pedidos y accesos de ruta ya pagados se siguen confirmando y se pueden revocar desde la ficha de la persona.
- **Cuentas nuevas sin avisos de corte**: nueva fecha `cuentasNuevasDesde` (panel; por defecto 10/11/2026). Una cuenta creada desde esa fecha es «cuenta gratis» desde el primer día: sin período abierto, sin aviso fijo de corte y sin el mail de corte. Las anteriores conservan vivos y comunidad hasta el corte.
- **Acceso a mano**: la ficha de la persona da la membresía por 1 mes, 3 meses o 1 año (ya no hay «Otorgar» una ruta).
- **Mails** (🔒): se sacan «Llegó a un candado» y «Tu prueba termina pronto»; «Después de comprar» ahora detecta la compra de la membresía (`ventas`, una sola vez por persona) y habla de la membresía; «Se acerca la fecha de corte» solo para cuentas anteriores. Migración **`0115_mails_membresia_ajuste.sql`** (borra `candado_1` y `prueba_1`, reescribe `compra_1` y `fundador_1` si siguen en borrador).
- **Métricas**: botones con puerta × plazo (`membresia_pagar_<puerta>[_3m|_1a]`, `ruta-<id>_plan_mensual|plan_tres_meses|plan_un_anio`); la atribución por puerta ignora el plazo.
- Verificado: `tsc`, `vitest` (2137), `lint` y `npm run mapa`. **Falta probar en real**: el débito automático (nunca se probó) y un pago único de 3 meses/1 año con una cuenta de prueba de Mercado Pago; y revisar las landings en el navegador.

---

## 20/10/2026 — Cursos gratuitos de Centro como imán: clases sin cuenta, landing por curso y recorrido en Métricas (migración 0074)

Pedido de Juan: usar los cursos de /centro como lead magnet desde YouTube e Instagram. Muestra aprobada: `ARCHIVO/JNGUITARRA_V2/docs/refes/landing-curso-centro/index.html`.

- **Migración 0074** (`lessons.abierta`, falso por defecto = como siempre): qué clases de un curso de Centro se ven sin cuenta. Se elige **clase por clase** en el editor de contenido (Centro → «Ver clases»): un botón «Sin cuenta» / «🔒 Con cuenta» al lado de «Publicada» y «Eliminar» (`editor/FilaLeccion.tsx`, `contenidoAdminLecciones.editarLeccion`). La regla vive en `dominio/mapa/clasesAbiertas.ts`. Una primera versión guardaba un corte por curso; la migración, si ya se había corrido, lo pasa a marcas por clase y quita esa columna. **Hay que correrla a mano en el SQL Editor antes de publicar**: sin la columna falla la lectura del contenido.
- **Seguridad (`datos/mapa/curso.ts`)**: un visitante sin sesión entra solo a un curso de Centro publicado, disponible y con al menos una clase publicada y abierta; todo lo demás sigue mandando a `/registro`. El `video_url`, la descripción y los materiales de una clase cerrada **no salen del servidor**; el link de materiales del curso solo sale sin sesión si no queda ninguna clase cerrada. Marcar vista/completada y las preguntas siguen exigiendo sesión.
- **Landing `/cursos/<nombre>-<id>`** (`app/(marketing)/cursos/[slug]/page.tsx`, `componentesmapa/curso/LandingCurso.tsx`, `estilos/landing-curso.css`): una sola plantilla para todos los cursos de Centro; reproductor, lista con candados, botón «Crear cuenta gratis» (al registro existente), material del curso y la tarjeta del metrónomo de bombo (la misma de /apps, ahora en `ui/TarjetaApp.tsx`). Si el curso se renombra el link viejo redirige al nuevo conservando los UTM. Un visitante sin cuenta que abre `/curso?id=N` pasa a la landing.
- **Login**: `destinoSeguro` (`acciones/auth.ts`) acepta volver a `/curso` y `/cursos/…` (antes caía en el panel). **El registro sigue sin devolver a la clase** (pide confirmar el mail); queda pendiente.
- **Medición**: `componentesmapa/analitica/medirClic.ts` deja clics desde código; los reproductores avisan el play (`onPlay`). Etiquetas `curso-<id>_play_<n>`, `_fin_<n>`, `_muro`, `_crear_cuenta`, `_crear_cuenta_pie`, `_material`, `_metronomo`, `_ingresar`. Cada curso con clases abiertas aparece solo como pestaña en Métricas → por producto (`curso-<id>`, derivado, no se guarda en `productos`): visitas, camino (visita → play 1 → terminó 1 → otra clase → candado → «Crear cuenta»), canales (YouTube, Instagram, Facebook…) y botones. Archivos: `dominio/analitica/cursosGratis.ts`, `datos/cursosGratisProductos.ts`, `datos/productosMetricas.ts`.
- **Límite conocido**: «se registraron» no figura en el camino porque el alta de cuenta no queda unida a la visita que la trajo (haría falta guardar el id de navegador en el registro: área crítica).
- Tests nuevos: `clasesAbiertas`, `slugCurso`, `cursosGratis` (1207 pasan). **Sin ver en navegador.**

## 19/10/2026 — Cierre de la sesión: ideas, reglas nuevas y orden de los documentos

- **Siguiente desarrollo: medir el camino completo** (de que llega a que compra, y dónde se pierde la gente). Idea escrita en `ARCHIVO/JNGUITARRA_V2/docs/plan_camino.md`; se desarrolla en la próxima sesión.
- **Idea fundamental, anotada para después: usar la campanita para contar las novedades de la web** (cursos nuevos, material, cambios). Se le ocurrió a Juan y no la quiso desarrollar hasta tener un sistema de avisos sólido; ahora que existe la bandeja (`docs/bandeja_avisos.md`) es el momento. Sin diseñar todavía.
- **Reglas de trabajo nuevas** (en el `CLAUDE.md` raíz): nunca agregar nada que Juan no pidió (preguntar antes); mirar la web en el navegador solo **al final de la sesión y preguntándole primero** (gasta tokens y Juan ya lo revisa a ojo).
- **Documentos:** `docs/auditoria_avisos.md` pasó a `ARCHIVO/JNGUITARRA_V2/docs/archivo/` (superada por la bandeja de avisos). `docs/pendientes.md` se reescribió: las migraciones 0065 a 0073 ya las corrió Juan.

## 19/10/2026 — «Mi progreso» con widgets y «Mis compras» que ofrece según lo que tiene cada uno (migración 0073)

Pedido de Juan, sobre el prototipo `ARCHIVO/JNGUITARRA_V2/docs/refes/mi-progreso-prototipo.html`:

- **«Mi panel» se va del menú.** `/dashboard/cuenta` redirige a «Mi progreso», y quien entra sin cohorte cae ahí (`/dashboard`, `/dashboard/clases`, `/mi-cuenta`). `CuentaDashboard` queda solo para la cuenta del admin (`/mi-cuenta`).
- **«Mi progreso»** (`ProgresoWidgets.tsx`, `vistasWidgets.tsx`): título «Panel de <nombre>», widgets con varias vistas (avance general, rutas, cursos gratis, juegos, seguir donde quedé, racha). «Personalizar» cambia la vista, sube, baja, oculta y vuelve a sumar. El orden de cada persona se guarda en su cuenta (`panel_preferencias`, `acciones/miPanel.ts`, validado por `dominio/panel/widgets.ts`). Los widgets de los usuarios **no** se editan desde el admin.
- **Juegos**: solo Triadfall guarda avance por cuenta (`progreso_juegos`, migración 0058); se muestra por tonalidad. Bubbletronome y Bubbletuner no son juegos (son herramientas): no aparecen.
- **Racha**: sale de `lesson_progress.completed_at`, por día de Argentina (`dominio/panel/practica.ts`).
- **«Mis compras»** (`MisComprasPanel.tsx`, `acciones/misCompras.ts`): «Lo que ya tenés» (cohortes, libro por mail confirmado, alumno 1 a 1) solo aparece si hay algo; «Para vos» y «Cursos disponibles» con las cajitas de «Aprende guitarra» (`contenido/ofertas-panel.ts`, mismos textos que el inicio) según lo que tiene (`dominio/compras/ofertas.ts`: con el libro ve primero las clases 1 a 1; lo que ya tiene no se ofrece); cursos gratis más chicos. Suscripción e historial de pagos solo si hay datos. Botones: a la página de cada curso; clases 1 a 1 y «pedir mi link» del libro, a WhatsApp con el mensaje escrito.
- Estilos: `estilos/mi-progreso.css` (todo cuelga de `.mp`). Se borran `DashboardPage`, `MisCohortesCompradas` y `CursosCentroProgresoList` (sin uso).
- Tests: `panel.test.ts`, `ofertas.test.ts` (1192 pasan). **Sin ver en navegador.**

## 19/10/2026 — Cajón de avisos a la derecha (como Facebook), campanita junto a «Panel», y sin pie de la web en la comunidad

Pedido de Juan: que el desplegable de avisos sea «el alma de la web y la comunidad», hermoso, completo y sin texto que se salga.

- **Campanita** en el header después del nombre y antes de «Panel». Al tocarla (la del header y la de la comunidad) se abre el **cajón de avisos** a la derecha (`CajonAvisos.tsx`, en el `body` con portal, ×/afuera/Escape cierran, sin barra de desplazamiento visible).
- **Tarjetas** (`ItemAviso.tsx`): avatar con inicial (Juan en naranja con la etiqueta «Profe»), quién dio el aviso, título, texto cortado con «…» (nada se sale), cuándo, punto si no se leyó. Una **respuesta** dice «X te respondió en #canal» con el botón **Responder**, que abre el canal parado en ese mensaje (`#m-<id>`, destella). Se guardan `mensaje_id` y `actores` (ya estaban en la base).
- **«En tus espacios»**: lo que se movió en la cohorte, el curso o los anuncios de la persona; ahora también en la campanita del header (antes solo anuncios).
- **Sin pie de la web en `/comunidad`** (`OcultarEnAdmin`).
- Se quitó «Marcar todo como leído» y el panelcito viejo. `PanelCampana.tsx` borrado.

## 19/10/2026 — Los avisos de la campanita no vencen ni se borran

Pedido de Juan (como Facebook): los avisos quedan; con los nuevos van bajando. Se quitó el vencimiento de 14 días (las lecturas ya no filtran por `vence_en`; los nuevos se guardan sin vencimiento). La campanita muestra los últimos 5; el historial completo está en `/avisos`. El renglón «Anuncio nuevo en #canal» se oculta si ya hay un aviso de Juan de ese canal (desaparecía al abrir el canal y parecía que el aviso se borraba). El pie de la campanita ahora dice **«Ver todos los anuncios»** (lleva al canal de anuncios de la comunidad) y, aparte, «Mis avisos».

## 19/10/2026 — Comunidad: los mensajes se envían con el botón, no con Enter; la caja crece con el texto

Pedido de Juan, para todos los usuarios: Enter hace un salto de línea (antes enviaba) y el mensaje se manda con «Enviar»; la caja de escribir crece con el texto para verlo completo (tope: la mitad de la pantalla). Lo mismo al responder o editar un mensaje (`EditorInline`, que ya crecía).

## 19/10/2026 — Anuncios a la campanita sin tildar nada; «Enviar por mail» en cada mensaje (migración 0072)

Pedido de Juan: el desplegable «Avisar también fuera de la comunidad» era incómodo; quiere un botón simple «Enviar por mail» y que lo que se publica en anuncios vaya solo a las campanitas.

- **Canal de anuncios → campanita automática** (`enviarMensaje`): todo lo que Juan publica en un canal de tipo anuncio llega a la campanita de todas las cuentas (nivel normal, título tomado del texto). En la caja solo elige el nivel (normal / cartel / popup). Se quitó el desplegable con mail y audiencia del Compositor (el backend del mail de rescate sigue, sin pantalla por ahora).
- **«Enviar por mail» por mensaje** (área crítica: mail): `enviarMensajePorMail` (`acciones/comunidad.ts`) manda un mensaje propio de Juan, con su botón, fotos y archivos, a las cuentas que reciben correos (motor de tandas; respeta bajas y preferencias). Anota `mail_enviado_en` y deja reenviar. Componente `EnviarPorMail.tsx`.
- **Se elige por canal desde el admin**: Administrar → Espacios → casilla «Enviar por mail» (`comunidad_canales.mail`). Migración `0072_canal_mail.sql`; sin ella el botón no aparece y el chat anda igual.
- **Ajuste el mismo día**: «Enviar por mail» quedó en los **tres puntitos** de cada mensaje de Juan (se manda a todas las cuentas que reciben correos); en los canales de **anuncios** está siempre, sin migración ni casilla. La caja de escribir solo elige el nivel de la campanita.
- Tests: `comunidadAviso.test.ts` (1177 pasan).

## 19/10/2026 — Bandeja de avisos estilo Facebook: campanita, popups, historial, rescate por mail y métricas (`docs/bandeja_avisos.md`)

Pedido de Juan: olvidar las reglas anteriores y rehacer los avisos como Facebook —una bandeja por persona, popups para «cositas nuevas», campanita general—, con las mediciones en una sección de métricas de la comunidad.

- **Migración `0071_bandeja_avisos.sql`** (reemplaza a la 0070, que se borra y queda anotada como absorbida): `avisos_campanas` (cada aviso de Juan), `avisos_preferencias`, y columnas nuevas en `comunidad_avisos` (`visto_en`, `leido_en`, `clic_en`, `cerrado_en`, `nivel`, título y botón, `campana_id`, `grupo`/`cantidad`/`actores`). Sin la migración, todo cae al comportamiento anterior.
- **Bandeja única**: respuestas, devoluciones, moderación y avisos de Juan viven en `comunidad_avisos`. Estados **visto / leído / cerrado**: el número rojo cuenta lo que no viste y baja a cero al abrir la campanita; cada aviso sigue resaltado hasta tocarlo. Las respuestas al mismo mensaje se **agrupan** («Ana y 2 más te respondieron…»).
- **Niveles** al publicar: normal (campanita), destacado (cartel fijo arriba), importante (popup una vez). **Audiencia**: todas las cuentas, cohortes, suscripción/ruta o gratis.
- **Mail** (área crítica): ahora a la audiencia (motor de tandas existente) o **de rescate** a las 24 h solo a quien no vio el aviso — lo manda el cron diario `/api/cron/envios` (`enviarRescates`), solo a quien puede recibir novedades, tomándolo antes de mandar para no duplicar.
- **Página `/avisos`** (historial + «marcar todo como leído» + preferencia «respuestas y devoluciones»), protegida en `RUTAS_PROTEGIDAS`.
- **`/comunidad/admin/metricas`**: cuentas, quién escribió (7/30 días, alguna vez), mensajes, canales más activos y, por cada aviso, cuántos lo vieron, leyeron, tocaron el botón, cerraron el popup y qué pasó con el rescate.
- Se borran `avisosEmergentesBase.ts`, `acciones/avisosEmergentes.ts`, `AvisoEmergente.tsx` e `ItemAvisoEmergente.tsx` (sin uso real: nadie entraba al panel). Tests: `bandeja.test.ts`, `campana.test.ts`, `comunidadAviso.test.ts` (1171 pasan).
- **Sin ver funcionando en navegador.** Pendiente: correr la 0071 y probar con dos cuentas (`docs/pendientes.md` A7).

## 19/10/2026 — Auditoría de campanitas y popups (`ARCHIVO/JNGUITARRA_V2/docs/archivo/auditoria_avisos.md`) y campanitas unificadas

Pedido de Juan: ya había popups configurados, ¿se revisó lo que existía?; la campanita de las cuentas (la suya también) tiene que avisar también lo que pasa en los avisos de la comunidad; explicar qué hacen las campanitas y los popups y corregir.

- **Inventario** (en la auditoría): campanita del header (solo anuncios, hasta hoy), campanita de la comunidad, burbuja del menú del panel, popup «Tenés mensajes nuevos» (respuestas a consultas de «Mi cuenta»), carteles de la comunidad y el aviso emergente nuevo. Reconocimiento: el aviso emergente se armó sin explicar antes lo que ya existía.
- **Campanita del header** (`ui/CampanaAnuncios.tsx`): ahora muestra los **avisos de Juan**, los **avisos guardados** (te respondieron, devoluciones, moderación) y los **anuncios**; marca los guardados como leídos al cerrar el panel. Acción nueva `obtenerCampanaCuenta` (reemplaza a `obtenerAnunciosNuevos`).
- **Campanita de la comunidad** (`CampanaAvisos.tsx`) suma los avisos de Juan. **Una sola cuenta** del número para las dos y la burbuja del menú (`totalCampana`, `dominio/comunidad/novedades.ts`), sin contar dos veces el anuncio de un canal que ya figura como «anuncio nuevo».
- **El aviso de Juan sobrevive al popup:** queda en las campanitas 14 días (tenue una vez visto) con su botón (`ItemAvisoEmergente.tsx`); popup y campanitas se actualizan entre sí al instante (evento `jn:avisos`). Sin cambios de base: el canal del aviso sale de su mensaje (migración 0070 ya existente).
- Tests: `campana.test.ts`. **Pendiente:** probar con sesión; decisión de Juan sobre mostrar el popup fuera del panel; poder retirar un aviso antes de los 14 días.

---

## 19/10/2026 — Comunidad: avisar también fuera de ella (popup en los paneles y mail a todos), como en Skool

Pedido de Juan (sube un curso nuevo al Centro): al publicar un aviso con su botón en la comunidad, poder (1) mostrarlo como **popup en el panel de todas las cuentas** y (2) **enviarlo por mail a todos**, con el mismo botón, sin filtros. **Cambia una decisión anterior:** el 06/10/2026 la comunidad se definió «sin mails» (`ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md`); Juan lo pide ahora a propósito. Sigue sin haber mails automáticos: solo salen si Juan tilda la opción en ese mensaje.

- **Compositor de la comunidad** (`Compositor.tsx`, solo Juan, canales con adjuntos): recuadro plegado «Avisar también fuera de la comunidad» con dos casillas —**aviso emergente** y **mail a todos**— y el título del aviso (título del popup y asunto del mail; se sugiere a partir del texto). Al tildar el mail se calcula a cuántas personas le llega, y antes de publicar se **pide confirmar** con ese número (nunca sale de un Enter por descuido).
- **Servidor** (`acciones/comunidad.ts → enviarMensaje`, `dominio/comunidad/avisoPublicado.ts`): el campo `aviso` solo lo acepta un admin y exige título **antes** de publicar nada. Publica el mensaje; después crea el popup y/o prepara el mail. Si alguno de los dos falla, **el mensaje ya quedó publicado** y se devuelve una advertencia con el motivo.
- **El mail** reutiliza el envío de Redactar por tandas (migración 0069): diseño «Simple», asunto = título, fotos primero, el texto, los archivos como links y **el botón de la comunidad como botón del mail** (los links del sitio se completan con `https://jnguitarra.com`); «a todos» son **todas las cuentas** (decisión de Juan: el aviso es para quienes pueden entrar a la comunidad, no para quien solo dejó su mail): los grupos gratis, ruta, suscripción y cohorte, sin más filtros (`PARA_CUENTAS`); el envío respeta las bajas y a quien eligió no recibir novedades. Se manda de a 100 con avance en pantalla; si se corta, se sigue desde Marketing → Historial → Reanudar. Queda en «Mails que mandaste», con sus clics.
- **El popup** (migración nueva **`0070_avisos_emergentes.sql`**: `avisos_emergentes` y `avisos_emergentes_vistos`): `AvisoEmergente.tsx`, montado en el panel del alumno (`AlumnoShell`) y en la comunidad (`ComunidadShell`). Aparece **una vez por cuenta**: al cerrarlo (Cerrar, ×, o su botón) se anota en la base y no vuelve, desde ningún dispositivo. Dura 14 días. Una sola consulta al entrar, sin polling; si ya hay otro aviso abierto («Tenés mensajes nuevos») espera. Sin la 0070 no se ve nada y la comunidad anda igual (el aviso de que falta aparece al publicar).
- `publicarMensaje` ahora devuelve el id del mensaje; `ResultadoAccion` puede traer `envio` y `advertencia`.
- Tests: contenido del popup y del mail (botón, fotos, archivos, link relativo→absoluto), «a todos», vigencia, y las reglas de `enviarMensaje` (solo Juan, sin título no se publica, popup y mail llevan el botón, solo lo pedido, fallos no deshacen el mensaje).
- **Falta (Juan):** correr `0070`; **probar con sesión**: publicar un aviso con botón en `#anuncios` con las dos casillas (con una cuenta de prueba, ver el popup una sola vez y el mail); y confirmar el cálculo de «a quiénes» (todas las cuentas que no se dieron de baja ni eligieron no recibir novedades).

---

## 19/10/2026 — Mails, 2.ª tanda: envío por tandas con reintento, mails guardados para duplicar, clics por link

Pedido de Juan: hacer la segunda tanda de `ARCHIVO/JNGUITARRA_V2/docs/auditoria_mails.md` (no la campaña). **Área crítica: mails.**

- **Migración nueva `0069_envios_mail.sql`:** `envios_mail` (cada mail de Redactar con su contenido, el «Para» y sus contadores), `envios_mail_destinatarios` (a quién le toca y cómo le fue) y `mails_clics`; más `mails_eventos.envio_id`. Sumada a `MIGRACIONES_CONOCIDAS` y al verificador.
- **Envío por tandas** (`datos/envioMail.ts`, reglas en `dominio/marketing/envioMail.ts`): `iniciarEnvio` guarda el mail y la lista (quien no puede recibirlo queda «omitido») sin mandar nada; `continuarEnvio` manda UNA tanda de 100 (un lote de Resend) y anota el resultado de cada persona; la pantalla repite hasta terminar mostrando el avance (`avanzarEnvio`). Cada persona se «toma» antes de mandarla con una escritura que solo alcanza a las que siguen pendientes (dos pedidos a la vez no la mandan dos veces); si la ejecución se cae, esa tanda vuelve a pendiente, y un «procesando» de hace más de 10 minutos también. Antes todo corría en una sola ejecución y con una lista grande podía cortarse sin saber a quién le llegó.
- **Reintento:** «Reintentar los N fallidos» (los que Resend no aceptó) y «Reanudar» (un envío que se cortó), desde Historial. Además, un lote de Resend que falla con 5xx/429 se reintenta una vez antes de darse por perdido.
- **Sin la 0069 nada se rompe:** `iniciarEnvio` detecta que no existen las tablas y manda como antes, en una sola tanda (`enviarMailPara`).
- **Duplicar** (`FormularioEnvio.tsx`, `MailsEnviados.tsx`): cada mail enviado guarda su contenido SIN la marca utm. En Redactar, «Empezar desde un mail anterior…» y, en Historial, «Duplicar» lo cargan como base de uno nuevo. **No copian el «Para»**: nunca se reenvía a los mismos sin querer.
- **Clics y rebotes por mail:** cada mail sale con la etiqueta de Resend `envio=<id>`; el webhook (`/api/webhooks/resend`) ahora también anota `email.clicked` en `mails_clics` y atribuye rebotes y quejas a su envío. Historial → «Mails que mandaste»: salieron / fallidos / omitidos / rebotes / clics (y personas) por mail, y al abrirlo los links más tocados (sin la marca utm, para que dos clics al mismo botón se sumen) y a quiénes no les salió. Las aperturas no se miden (poco confiables).
- Tests: `envioMail.test.ts` (dominio y motor con una base falsa en memoria: tandas, nadie sale dos veces, error a mitad de camino, fallidos, personal vs novedades, colgados, sin migración), webhook con clics y atribución.
- **Falta (Juan):** correr `0069`; en Resend → Domains, activar el **seguimiento de clics** del dominio; y en el webhook agregar el evento **`email.clicked`**. Sin eso todo funciona menos los clics. Probar con sesión: un envío a pocas personas (progreso, Historial, Duplicar) y, si se puede, uno de más de 100 para ver las tandas.

---

## 19/10/2026 — Mails: imágenes y diseño «Simple», preheader, borrador, links con marca; Marketing simplificado

Pedido de Juan (a partir de `ARCHIVO/JNGUITARRA_V2/docs/auditoria_mails.md`): editor con imágenes, que Redactar sea lo más ajustado, y simplificar Marketing («Libro» y «Envíos» sobran: se hace desde Redactar; Historial al final). **Área crítica: mails.**

- **Imágenes y formato** (`formatoMail.ts`): `# Título`, `## Subtítulo`, `---` (línea) e imágenes `![descripción|ancho](https://…)` **centradas**, con texto alternativo, solo `https` y con el ancho acotado a la columna (80 px mínimo). Un texto sin nada de esto se convierte igual que antes (test). Botones **Título / Imagen / Línea** en el editor (`CampoMensaje.tsx`): «Imagen» sube la foto (`datos/mailImagenes.ts` → bucket público `portadas`, carpeta `mails`, tope 2 MB, aviso si pesa más de 300 KB), pide la descripción y la inserta donde estaba el cursor. También sirve en el editor de Mails automáticos.
- **Dos diseños** (`htmlMail.ts`): **Marca** (el de siempre, fondo oscuro, 480 px, sin cambios para los mails que ya salen) y **Simple** (fondo blanco, 600 px, sin logo ni asunto repetido, firma «— Juan», links y botones legibles sobre blanco), a elegir en Redactar. **Preheader** (texto junto al asunto en la bandeja), oculto y primero en el HTML en los dos diseños.
- **Remitente con nombre** (`dominio/marketing/remitente.ts`): los mails de marketing salen como «Juan de JNGUITARRA <…>» y no como una dirección sola. Un lote de Resend que falla con 5xx/429 se **reintenta una vez** (antes se perdía).
- **Borrador automático** (`FormularioEnvio.tsx`): lo escrito en Redactar se guarda solo en el navegador (`localStorage`) y se recupera al volver; «Empezar de cero» y se limpia al enviar.
- **Links con marca de origen** (`dominio/marketing/marcaLinks.ts`, en `limpiarContenido`): los links a jnguitarra.com (en el texto y en los botones) reciben `utm_source=mail&utm_medium=redactar&utm_campaign=<fecha-asunto>`, así Métricas cuenta la visita en el canal «Mail». Se puede desactivar. Trabaja sobre el texto y no con `URL` para no romper las `{{variables}}`; no toca links de otros sitios ni los que ya traen `utm_source`. La prueba y el envío real llevan los mismos links.
- **Marketing simplificado** (`AdminMarketing.tsx`, `dominio/marketing/secciones.ts`): barra = Redactar · Mails automáticos · Botones · Cuestionarios · Variables · Links para redes · Historial. **Se borraron** las secciones Libro, Envíos y la vieja Listas (`EnvioLibro`, `marketingLibro`, `EnviosMarketing`, `FiltrosEnvios`, `TablaEnvios`, `ListasMarketing`, `marketingEnvios`, `marketingListas`, `enviosLista`). El libro ahora es un mail de Redactar a la lista «Compraron el libro» con `{{link_libro_personal}}` (el mail automático «libro» sigue en Mails automáticos). Los links viejos `?seccion=envios&lista=…` aterrizan en Redactar con esa lista ya elegida en el «Para».
- **Lo único valioso de Envíos pasó a Redactar:** «**No mandar a quienes ya recibieron…**» (Más exclusiones): elige uno de tus mails ya enviados (por asunto, `mails_enviados`) y esas personas quedan afuera; vale para contar, listar y enviar. El semáforo del mini-curso sigue en el widget de Métricas y en el Embudo.
- Tests: formato (títulos, línea, imagen, tamaños, escape), `htmlMail` (simple, preheader), `marcaLinks`, `remitente`, `secciones` y la exclusión.
- **Pendiente de probar con sesión:** subir una imagen y verla centrada en la vista previa y en un mail real (Gmail y, si se puede, Outlook); elegir «Simple» y mandarse una prueba; recargar la página con un mail a medio escribir; ver en Métricas la visita con `utm_source=mail`; el filtro «ya recibieron». **DMARC duplicado** del dominio: ver `ARCHIVO/JNGUITARRA_V2/docs/auditoria_mails.md` §1.1 (lo arregla Juan en el DNS).

---

## 19/10/2026 — Webhook de Resend: los rebotes y las quejas de spam dan de baja solos

Pedido de Juan (era un pendiente del embudo). Seguir mandando a una dirección que no existe, o a quien marcó un mail como spam, daña la reputación del dominio y manda los mails a la carpeta de spam. **Área crítica: mails.**

- **`/api/webhooks/resend`** (`route.ts`, `datos/resendWebhook.ts`, `dominio/marketing/eventosResend.ts`): Resend firma cada aviso con Svix; la ruta verifica la firma (HMAC-SHA256 sobre `<svix-id>.<svix-timestamp>.<cuerpo exacto>`, tolerancia de 5 min, comparación de tiempo constante) con `RESEND_WEBHOOK_SECRET`. **Falla cerrada:** sin la variable responde 503, con una firma mala 401; nunca se da de baja a nadie por un pedido sin firmar. Sin dependencia nueva (la verificación Svix se hace a mano con `node:crypto`).
- **Qué cuenta:** `email.bounced` con rebote **permanente** y `email.complained`. El rebote temporal (casilla llena…) y todo lo demás (enviado, entregado, abierto, demorado) se ignora con 200 para que Resend no reintente. Un rebote sin tipo no da de baja a nadie por una duda.
- **Qué hace:** `darDeBajaPorEmail` (`contactosBase.ts`) pone al contacto en `baja` y cancela lo que tenía en cola, igual que la baja de un clic. Cada aviso queda en `mails_eventos` (migración nueva **`0068_mails_eventos.sql`**, `evento_id` único = idempotencia ante reintentos de Resend) y aparece en la ficha de la persona (actividad). Si la tabla no existe todavía, se da de baja igual y queda en el log.
- **Qué falta configurar (Juan):** en Resend → Webhooks → Add Endpoint: URL `https://jnguitarra.com/api/webhooks/resend`, eventos `email.bounced` y `email.complained`; copiar el **Signing Secret** (`whsec_…`) a Vercel como `RESEND_WEBHOOK_SECRET` y redeployar. Documentado en `.env.example`.
- Tests: firma (buena, cuerpo alterado, clave distinta, aviso viejo/futuro, varias firmas), interpretación del aviso y la ruta (503/401/200/500).

---

## 19/10/2026 — Mini-curso: 6.º mail (la oferta), con su lucecita; y un «Para» de Redactar más práctico

Pedido de Juan: un 6.º mail para quienes se anotaron al PDF gratis (la oferta), editable, que se mande a todos los que ya recibieron el mini-curso, que quede anotado en el widget «Quién se anotó al mini-curso» con una lucecita más, y poder filtrar «a quienes les llegaron todos los mails» sin una lista gigante de casillas. **Área crítica: mails** (el cron de envíos).

- **El mail 6 es una plantilla más de la secuencia** (`minicurso_6`, migración **`0067_minicurso_oferta.sql`**: en borrador, a los 7 días, editable en Marketing → Mails automáticos como los otros cinco). Los que se anoten de ahora en adelante lo reciben solos (`PASOS_MINICURSO` ahora tiene 6; `PLANTILLA_OFERTA`). Todo el seguimiento (semáforo, filtros «Mail N», widget de Métricas, Envíos) se extiende solo: la 6.ª lucecita **amarilla = programado, verde = enviado**.
- **«Completó» sigue siendo haber recibido los 5 del curso** (`MAILS_DEL_CURSO` en `seguimiento.ts`): la oferta pendiente no le quita lo de «completó» a nadie, y «Ya recibieron los 5 mails» / «Les falta algún mail» miran esos 5. La oferta se filtra con «Mail 6».
- **Para quienes ya estaban anotados** (`dominio/marketing/oferta.ts` + `datos/ofertaMinicurso.ts` + botón en el editor del mail 6, `ProgramarOferta.tsx`): programa el mail 6 UNA vez por persona (clave única). Quien ya terminó el curso lo recibe en el próximo envío; quien lo está cursando, en el día que le toca por su alta (nunca antes de terminar); bajas, ya enviados y ya programados no entran; un mail 6 cancelado por «vencido» se reactiva. **Exige el mail publicado** (sin borrador): programado en borrador, a los 7 días el cron lo cancelaría por vencido. Lo manda el cron diario de siempre (respeta consentimiento y bajas).
- **Redactar → «Para»** (`MenuPara.tsx` rehecho, `dominio/marketing/atajosPara.ts`): en vez de dos tablas de casillas, **atajos de un toque** («Terminaron el mini-curso, sin la oferta», «Terminaron el mini-curso», «Todos los del regalo», «Lista de espera de Ritmos»…) y **cada grupo es un botón de tres estados** (apagado → incluir en verde → excluir en rojo). Las exclusiones finas quedan plegadas. Listas nuevas: `regalo_completo` (recibieron el mail 5) y `regalo_oferta` (recibieron el 6), calculadas desde `envios_programados`. En «Personas» ya no se dibujan miles de filas: las primeras 40 y el buscador.
- Tests nuevos: `oferta.test.ts`, `atajosPara.test.ts`, el mail 6 en `seguimiento.test.ts` y las listas nuevas en `listas.test.ts`.
- **Probar con sesión:** abrir el mail 6, escribirlo, publicarlo, «Programarlo para N personas»; ver la 6.ª lucecita amarilla en Marketing → Envíos; en Redactar, el atajo «Terminaron el mini-curso, sin la oferta» (el contador «Llega a N» debe coincidir). Después del próximo envío (10:00) la lucecita pasa a verde.

---

## 19/10/2026 — Marketing → Links para redes: filtros por red y por destino, y links nuevos

Pedido de Juan: «ya son unos cuantos links; quiero filtrar por Facebook, YouTube, Instagram, WhatsApp y agregar los que falten».

- **Filtros** (`LinksParaRedes.tsx`): una fila «Red» (Instagram, Facebook, YouTube, WhatsApp, Mail) y otra «A dónde lleva» (Regalo, Curso EGC, Ritmos Folclóricos, Libro, Inicio). Se combinan, cada botón dice cuántos links deja ver con el otro filtro puesto, y los botones salen solos de `LINKS_MEDIDOS` (una fila nueva suma su botón).
- **Links nuevos** (`dominio/analitica/origen.ts`): **Mail** (los que se mandan a mano desde Redactar: regalo, EGC, Ritmos, libro, con `utm_source=mail`, que Métricas ya clasifica como canal «Mail») y **libro** en Instagram (bio y publicaciones), Facebook, YouTube y WhatsApp.
- Tests: ningún link repetido, todos con nombre de destino legible, y el filtro por red/destino.

---

## 19/10/2026 — Material extra: videos reutilizables en todas las cohortes de un curso, que Juan habilita clase a clase

Pedido de Juan: en vez de un panel con videos por clase, «un apartado de material extra: voy agregando videos a medida que doy el material; los alumnos tocan un botón y ven una lista de videos, como ver clase; al terminar Ritmos reutilizo los videos en todas las cohortes y los voy habilitando a medida que pasan las clases». Los videos de rasgueo (chacarera, zamba) siguen gratis en el Centro: esto es el complemento del curso en vivo.

- **Migración nueva `0066_material_extra.sql`** (3 tablas con RLS y sin policies): `material_extra` (la biblioteca del curso, por `producto`), `cohorte_material_extra` (qué tiene habilitado cada cohorte y desde cuándo) y `material_extra_vistos` (qué vio cada alumno). Sumada a `MIGRACIONES_CONOCIDAS` y a `verificar_migraciones.sql`.
- **Admin** (`/admin/cohortes/[id]` → Contenido → «Material extra», `PanelMaterialExtra.tsx` + `datos/materialExtraAdmin.ts`): agregar/editar video (título, descripción, ID de Bunny como en las grabaciones), subir/bajar, interruptor «Habilitado» por cohorte, «Habilitar todos» y borrar (de TODAS las cohortes, con confirmación). Un video nuevo se puede habilitar al crearlo. La biblioteca es del `producto` de la cohorte: una cohorte de otro curso no ve ni puede habilitar estos videos.
- **Alumno** (`/dashboard/cohortes/[id]/extra`, `MaterialExtra.tsx` + `datos/materialExtra.ts`): lista con reproductor al lado, «Marcar como visto», «Siguiente →», igual que «Clases grabadas». En el panel de la cohorte aparece la tarjeta «Material extra» solo si hay al menos un video habilitado (`MiCohorte.materialExtra`).
- **Seguridad:** el link de Bunny se firma en el servidor y solo si la persona tiene la cohorte confirmada (o es admin) Y el video está habilitado para esa cohorte; la referencia `bunny:` guardada no viaja al navegador. La regla de acceso salió de `cohortesClases.ts` a `datos/accesoCohorte.ts` (sin cambios de lógica) para no copiarla; el reproductor, a `ReproductorGrabacion.tsx` (lo usan Clases grabadas y Material extra).
- **Sin la migración no se rompe nada:** el admin ve el aviso «falta correr la 0066», el alumno no ve la tarjeta y el panel de la cohorte carga igual.
- Área no crítica (no toca pagos, mails ni login), pero sí acceso a contenido pago: probar con una cuenta de alumno inscripta y con una NO inscripta (tiene que dar 403), y con un video habilitado en una cohorte y oculto en otra.

---

## 19/10/2026 — Botones: hasta 3 en los mails (desplegable de «Mis botones» + armar uno ahora) y 1 por mensaje en la comunidad

Pedido de Juan: en todos los lugares donde se agregan botones, un desplegable con los botones creados en Marketing → Botones y, aparte, poder armar uno en el momento (nombre + link); máximo 3 en todos lados, salvo la comunidad (uno por mensaje).

- **`BotonesMail.tsx` (rehecho):** cada botón es una fila (nombre + link, editable, «Quitar»). Se suman con el desplegable «Elegir de mis botones…» o con «+ Armar uno ahora»; al llegar al tope avisa. Lo usan **Redactar** (`FormularioEnvio`) y **Mails automáticos** (`EditorPlantilla`, que pasa `maximo` según las migraciones que haya).
- **Tercer botón de punta a punta** (área crítica: mail): `PlantillaMail`/`armarMail`/`htmlMailMarketing` (los botones 2 y 3 son de contorno), `marketingBase`/`marketingPara`/`marketingLibro`, `envios.ts` (cron) y `plantillasMail.ts`. **Migración nueva `0065_tercer_boton.sql`** (`boton3_texto`/`boton3_url` en `plantillas_mail`; sumada a `MIGRACIONES_CONOCIDAS` y a `verificar_migraciones.sql`).
- **Sin migración no se rompe nada:** las lecturas de `plantillas_mail` pasaron de listar columnas (con un segundo intento «sin botón 2» si fallaba) a `select('*')`. Antes, una columna faltante hacía que el cron leyera las plantillas SIN botones; ahora trae las que existan y las demás quedan vacías. Redactar anda igual; Mails automáticos ofrece el tercer botón recién cuando se corre la 0065.
- **Comunidad** (`ConstructorAdjuntos.tsx`): «+ Botón» abre el desplegable de «Mis botones» (solo los que sirven fuera de un mail: WhatsApp, páginas, cuestionarios, otros links) y, debajo, «armá uno ahora». **Un solo botón por mensaje**: lo exige el servidor (`esquemaAdjuntos`, `MAX_BOTONES_MENSAJE`) y la pantalla oculta el control cuando ya hay uno.
- Pendiente de probar con sesión: Redactar (elegir 3, quitar el del medio, vista previa y «Mandarme una prueba»), un mail automático con la 0065 corrida y sin correr, y un mensaje de comunidad con botón elegido y armado.

---

## 19/10/2026 — Panel: Métricas en «últimos 7 / 30 días», menú simplificado y auditoría de los números

Pedido de Juan: «ahora se renovó la semana y está todo en cero»; sacar Semana (eran widgets de Métricas repetidos); Hoy → Tablero; menú en dos categorías; que los números sean veraces.

- **Por qué se había armado por semanas (explicación para Juan):** los widgets «número» miraban la semana calendario en curso (lunes a domingo) para compararla con la anterior «a esta altura». Servía a mitad de semana, pero cada lunes volvía a cero. Los rankings tenían «Esta semana» y «30 días»; las series, «8 / 12 semanas».
- **Períodos nuevos** (`catalogo.ts`, `datosWidget.ts`): `7d` y `30d` son **ventanas móviles que terminan hoy** (hora de Argentina); `8s` y `12s` siguen siendo semanas calendario para los gráficos de tendencia. `sem` desaparece: lo ya guardado se lee como `7d` (`limpiarWidgets`), y un número guardado a «8/12 semanas» pasa a 7 días al leer (`actualizarRangos`, solo en la lectura: no pisa lo que se guarda).
  - Series con ventana móvil: 7 días = un punto por día; 30 días = 15 tramos de 2 días (30 consultas por widget serían demasiadas). El **número es el de toda la ventana, medido aparte** (no la suma de los tramos: quien aparece dos días es una persona) y se compara con la ventana anterior del mismo largo, **cortada a la misma hora**. La meta semanal solo se muestra en 7 días y en semanas.
  - Los rótulos («vs. los 7 días anteriores», «Día 12/10»…) salen de `textosDeSerie`. Tests nuevos en `datosWidget.test.ts` y `catalogo.test.ts`.
- **Tableros de fábrica:** números y rankings a 7 días, gráficos a 30; Métricas → «¿De dónde vienen?» arranca con los tres números de siempre (mails nuevos, cuentas nuevas, visitas) a 7 días. Las pantallas que Juan ya personalizó **no reciben solas** los widgets de fábrica nuevos (hay «Restaurar»).
- **Semana eliminada:** `PantallaSemana`, las vistas `semana:*` de fábrica y `obtenerVistasSemana` se borraron; `/admin/semana` redirige a `/admin/metricas`. Las vistas que Juan hubiera guardado quedan en `admin_preferencias.tableros` sin uso.
- **Menú** (`adminLinks.tsx`): **ADMIN** = Tablero · Ideas de contenido · Marketing · Métricas; **WEB** = Personas · Alumnos 1 a 1 · Cohortes · Comunidad · Contenido · Mensajes. «Escuela» pasó a «Web» y «Crecer» se disolvió. «Hoy» se llama **Tablero** (menú, título, Configuración → «Etiquetas del Tablero»).
- **Auditoría de números** (lo encontrado en el código; no se pudo cotejar contra la base real desde acá):
  1. **Ventas y «Pagaron» del camino del EGC sumaban los pagos de TODAS las cohortes** (Ritmos incluida) en cada curso con cohorte. Ahora filtran por `cohortes.producto` (0063). Los ingresos por pagos de Mercado Pago siguen siendo «pagos × precio actual de la cohorte» (aproximado: falta guardar el monto real, ver `pendientes.md`).
  2. `medir('pagos')` ignoraba el error al leer las cohortes y devolvía 0: ahora lanza (regla «un error nunca es un cero»).
  3. `Mails nuevos por puerta` paginaba por `creado_en` (no único): con más de 1.000 altas podía saltear o repetir filas. Ahora pagina por `id`.
  4. Definiciones aclaradas: «Uso de apps» suma apps + herramientas (una visita que usó ambas cuenta dos veces); «Terminaron el mini-curso» exige los 4 videos dentro del mismo período.
- **Se actualizan solos:** ya lo hacían (`Lienzo.tsx`: al abrir, cada 5 min con la pestaña visible y con «Actualizar»); no se tocó.
- Área no crítica (ni pagos, ni mail, ni login): solo lectura de datos. Probar con sesión: Métricas en las 4 pestañas por pregunta y las de producto.

---

## 18/10/2026 — Cierre de sesión: documentos al día, archivo y `docs/pendientes.md`

Pedido de Juan al cerrar: actualizar los documentos, archivar los cerrados y dejar lo pendiente en un documento para la próxima sesión.

- **Nuevo `docs/pendientes.md`**: lo que quedó por hacer, ordenado: **A** abrir Ritmos Folclóricos (corregir el precio de la cohorte antes que nada), **B** probar con sesión
  lo que no se pudo ver, **C** decisiones de Juan, **D** contenido de Juan, **E** deuda técnica, **F** backlog con su propio documento. Se lee primero en la próxima sesión
  (`CLAUDE.md` lo dice).
- **Archivados** (`ARCHIVO/JNGUITARRA_V2/docs/archivo/`): `auditoria_metricas`, `auditoria_metricasop`, `plan_metricasclaude`, `PLAN_REDISENO_PANEL_ADMIN`, `IDEAS_VISUALIZACION_METRICAS`,
  `plan_embudo`, `pruebas_embudo`. Pasaron a `docs/mas-adelante/`: `sistema_microentregas_cohortes_revisar`, `plan_skillteoria`. Cada uno lleva un cartel con el motivo.
  Se reescribieron todas las rutas que los citaban (69 archivos: comentarios del código y otros `.md`; en cuatro migraciones ya corridas solo cambió un comentario).
- **Bitácora:** las entradas del 1 al 15/10 pasaron a `ARCHIVO/JNGUITARRA_V2/docs/archivo/bitacora-2026-10.md` (política de archivo por quincena); quedan las del 16 al 18/10.
- **Al día:** `docs/arquitectura.md` (migraciones 0055–0059 y 0061–0064 que faltaban y lo hecho estos días), `CLAUDE.md` (migraciones hasta la 0064, regla de la hora de Argentina,
  `pendientes.md`), cartel de estado en `ARCHIVO/JNGUITARRA_V2/docs/paneladmincambios.md` (el panel ya está hecho; se conserva por las decisiones de Juan que citan los comentarios del código) y un
  puntero en `ARCHIVO/JNGUITARRA_V2/docs/plan_mejora.md`.
- **No se archivó a propósito:** las dos auditorías móviles (la de OpenCode figura «abierta» y no se sabe qué hallazgos siguen), `reordenamiento-web-jnguitarra.md` (parte
  hecha) y `plan_machetemodal.md` (abierto): están en `docs/pendientes.md` §E y §F para revisarlos.

---

## 18/10/2026 — Métricas: los días y las semanas se cuentan en hora de Argentina (los widgets «Esta semana» mostraban 1 en vez de ~19)

Juan: «Mails nuevos por puerta» decía Regalo = 1, y el panel viejo de Configuración → Embudo y regalo decía 19 anotados en 7 días (y
«Quién se anotó (23)» en total).

- **Causa:** `lunesDe`, `rangoDe('30d')`, las etiquetas «dd/mm» (`dominio/analitica/datosWidget.ts`) y `rangoDelPeriodo` /
  `rangoPersonalizado` (`eventos.ts`) usaban la hora del aparato que calcula. El servidor de Vercel está en UTC (3 h adelantado):
  el domingo 18/10 a las 22:30 de Argentina ya era «lunes 19/10 01:30» para el servidor, y todos los widgets «Esta semana» (y la
  última barra de las series, rotulada «19/10») arrancaban una semana nueva con la gente de la última hora. Los paneles viejos
  («7 días») se calculan en el navegador, con la hora de Juan, por eso daban otra cosa. Pasaba SIEMPRE entre el domingo 21:00 y las
  24:00 y, en menor medida, todos los días de 21:00 a 24:00.
- **Arreglo:** `dominio/analitica/horaArgentina.ts` (UTC−3 fijo, Argentina no tiene horario de verano): inicio de día, lunes de la
  semana, «dd/mm» y día `AAAA-MM-DD`, todo en hora de Argentina, lo calcule el navegador, el servidor o un test. Los tests de fechas
  pasaron a instantes con `-03:00` explícito (antes dependían de la zona de la computadora) y se corren también con `TZ=UTC` y
  `TZ=Asia/Tokyo`; hay uno con el caso exacto (domingo 22:30 → sigue la misma semana).
- **Las 23 personas no eran un error:** «Quién se anotó (23)» es la lista COMPLETA del regalo (todas las épocas); «19 se anotaron» y
  «Mails nuevos por puerta» son del período. Con el arreglo, «Esta semana» (lunes 12 al domingo 18) vuelve a coincidir con los 7 días.
- Sin cambios en cómo se guardan los datos: solo cambia en qué ventana se cuentan.
- Queda por mirar: otros cálculos de «día» fuera de Métricas que usen la hora del servidor (no se revisaron).

---

## 18/10/2026 — Hoy solo con tarjetas, tarjetas ordenables y eliminables, y Ritmos Folclóricos que no abría (**hay que correr `0064`**)

Pedido de Juan: (1) Hoy solo con las tarjetas (fuera «Esta semana» y «Tareas»); (2) poder eliminar las tarjetas resueltas, con
confirmación; (3) ordenarlas dentro de la columna; (4) revisar que la cohorte de Ritmos, ya «Abierta» y con el producto «A la
venta», habilite landing, cobro y métricas.

**Hoy y tarjetas**
- `AdminHoy.tsx`: quedan la línea «Próxima clase» y el tablero. Salieron la tarjeta «Esta semana» y las «Tareas» (se borró
  `AdminTareas.tsx`; `obtenerPantallaHoy` ya solo trae el resumen). Las tareas viejas siguen en `/admin/kanban` y en la base.
- **Eliminar** (`adminTarjetas.borrarTarjeta`): solo aparece en las tarjetas RESUELTAS y pide confirmación. El servidor lo exige
  (una tarjeta sin resolver da error). Una creada a mano se borra de verdad; una AUTOMÁTICA no: se la saca del tablero marcándola
  vieja (`actualizado_en` en el año 2000, que el tablero ya esconde), porque si se borrara la fila su clave quedaría libre y
  la sincronización la volvería a crear. Se sacó el «Borrar» de las manuales sin resolver.
- **Ordenar** (`dominio/admin/ordenTarjetas.ts`, 17 tests): se arrastra una tarjeta sobre otra (queda antes) o al hueco de una columna
  (queda al final), o con ↑ ↓ (en el celular). El orden es una lista de ids en `admin_preferencias.ordenTarjetas`: sin migración.
  Las tarjetas nuevas (que no están en la lista) van arriba. `TarjetaHoy.tsx` salió de `TableroHoy.tsx`.

**Ritmos Folclóricos: tres problemas, mirados en el panel real (solo lectura)**
1. **El producto quedó con otro id.** El formulario de Configuración → Productos arma el id desde el nombre: «Ritmos Folclóricos» →
   `ritmos-folcloricos`; todo el código espera `ritmosfolk`. La cohorte quedó con `producto = ritmos-folcloricos` y la landing
   (que busca la cohorte abierta de `ritmosfolk`) seguía diciendo «Pronto abrimos…» y la página de pago «La inscripción no está abierta».
2. **La página de venta del producto quedó `/ritmosfolk`** (la real es `/cursos/ritmosfolk`): Métricas mira esa página (visitas, camino).
3. **El precio de la cohorte quedó en 15000** (la landing anuncia $150.000): Mercado Pago cobra el de la cohorte. **No se tocó:
   lo corrige Juan en Cohortes → Ritmos Folclóricos → Ajustes. Conviene hacerlo ANTES de que la landing se abra.**
- **Arreglo en el código:** `cursoDeProducto` / `canonizarProducto` (`dominio/cohortes/cursos.ts`, `dominio/productos.ts`): un producto
  cohorte de un curso con pago queda siempre con el id y la página reales, vengan como vengan del formulario. `obtenerProductos`
  REPARA los que ya quedaron mal (pasa sus cohortes al id correcto y quita el duplicado, con registro de acción; idempotente) la
  próxima vez que se abra una pantalla con productos; `guardarProducto` hace lo mismo al editar.
- **La reparación automática espera al precio:** pasar las cohortes al id correcto ABRE la venta en la landing, y Mercado Pago cobra
  `cohortes.precio_ars`. Por eso `repararProductosDeCursos` no repara mientras una cohorte abierta del producto tenga un precio
  distinto del anunciado (`avisoDePrecio`): apenas Juan corrige el precio, la próxima pantalla del panel con productos repara sola.
- **Migración `0064_producto_ritmosfolk.sql`:** la misma reparación en SQL, para no esperar al deploy. Idempotente; no toca el precio
  (corregirlo ANTES de correrla: al correrla la landing vende).
  Registrada en `MIGRACIONES_CONOCIDAS` (el panel la va a mostrar como pendiente hasta que se corra).
- **Aviso de precio** en Ajustes de la cohorte (`contenido/precios-cursos.ts`, 3 tests): si el precio no es el que anuncia la
  página de venta del curso, lo dice en amarillo.
- **Sitemap:** se suma `/cursos/ritmosfolk` (estaba fuera a propósito hasta anunciarlo).
- Lo demás que depende de Ritmos se revisó en el código y está bien una vez que el id es `ritmosfolk`: landing y botón principal,
  página de pago, webhook de Mercado Pago, mails, lista de espera por cohorte, tarjeta de la home y los clics `ritmosfolk_*` de Métricas.
- **Pendiente conocido:** las tarjetas de «Venta nueva» etiquetan cualquier venta de cohorte como EGC (no existe la etiqueta de Ritmos).
- Verificado: typecheck, lint (sin errores), build, 1050 tests; la tarjeta dibujada en cada estado. **Las pantallas de Hoy no se vieron
  funcionando** (arrastrar y confirmar pide sesión): probar en el panel.

---

## 18/10/2026 — Métricas con listas de mails y el semáforo del mini-curso; Marketing → Envíos

Pedido de Juan: (1) el panel «quién se anotó» del regalo (con las lucecitas de los 5 mails) tal cual como widget en Métricas →
Por producto → Regalo; (2) listas de mails según de dónde vienen («puertas de entrada») en los lugares de Métricas que
corresponden; (3) en Marketing, el detalle: a quién le llegaron los 5 mails y a quién le falta, y saber si ya le mandó una
promoción. Sin migración: todo sale de tablas que ya existen.

- **Dos widgets nuevos** en el catálogo (`catalogo.ts`, grupo «Gente nueva», forma `especial`, sin período):
  `regalo_personas` (la tabla del Embudo, con resumen por estado) y `personas_puerta` (los mails de una puerta, con un selector
  adentro del widget; `WidgetConfig.puerta`). Cálculo en `datos/widgetsPersonas.ts`; se dibujan en `widgets/CuerpoPersonas.tsx`.
  Muestran las 100 más nuevas; el link lleva a Marketing → Envíos con esa lista.
- **De fábrica** (`tablerosIniciales.ts`): Regalo trae `regalo_personas`; EGC, Ritmos Folclóricos y Libro traen su lista
  (espera de cada curso / compraron el libro); «¿De dónde vienen?» trae «se anotaron solas». **Si ya personalizaste y guardaste
  una pantalla, la tuya manda y no se agregan solos: se suman con «Agregar widget» (grupo «Gente nueva»).**
- **Una sola definición de «puerta»:** son las listas de Marketing (`dominio/marketing/listas.ts`). Nueva lista **«Se anotaron
  solas en la web»** (`solas`): origen se registró solo, regalo, lista de espera, descuento, globito o cuenta; no incluye compras,
  invitadas ni importadas.
- **Semáforo compartido:** el cálculo de los 5 mails salió del panel del Embudo a `dominio/regalo/seguimiento.ts` (con tests) y
  `datos/regaloPersonas.ts`; lo usan el panel del Embudo (sin cambios a la vista, `TablaPersonasRegalo`), el widget y Envíos.
- **Marketing → Envíos** (sección nueva, en la barra; `?seccion=envios&lista=…`): una lista a elección con el semáforo de los 5 mails,
  los «mis mails» (lo que mandaste desde Redactar: `mails_enviados` tipo `manual` del último año, agrupado por asunto) y el estado de
  cada uno. Filtros: mini-curso (recibieron los 5 / les falta alguno / ninguno / se canceló alguno), un mail puntual (recibieron o
  les falta el N), «ya recibió / todavía NO recibió» un mail tuyo (o cualquiera / ninguno), solo quienes reciben campañas, y
  búsqueda. Copiar mails y «Escribirles a N» (los lleva a Redactar). Lógica pura y con tests en `dominio/marketing/enviosLista.ts`.
- **Consentimiento en «Escribirles» (revisar):** a una lista común va solo quien hoy recibe novedades (no baja, no «solo cohortes»,
  no «solo mails tuyos»): no se salta lo que la persona eligió. A las listas de espera, como mail tuyo a todas menos las de baja
  (misma decisión del cambio de la lista de espera, `esListaDeEspera`).
- **Corrección de mi aviso anterior:** «Marketing → Listas» no está en la barra (se sacó el 16/10; solo entra por link). El aviso
  de la cohorte ahora apunta a Envíos.
- Fix de caché de widgets (`Lienzo.firma` no incluía la puerta: cambiarla habría mostrado los datos viejos).
- `mapaWeb.test.ts`: tope de 30 s (con la suite en paralelo pasaba los 5 s por defecto y daba un falso rojo).
- Límites: Envíos muestra hasta 5.000 personas por lista; la tabla de a 100. «Mis mails» agrupa por asunto TAL COMO SALIÓ: si el
  asunto lleva el nombre de cada persona, cada uno cuenta como un mail distinto. Sin la migración 0055 no hay registro de mails.
- Verificado: typecheck, lint (sin errores), build, 1023 tests y los componentes nuevos dibujados con datos de ejemplo.
  **No se pudo ver en el panel real** (pide sesión de admin): revisar Métricas → Por producto → Regalo / EGC / Ritmos / Libro,
  Métricas → ¿De dónde vienen? y Marketing → Envíos.

---

## 18/10/2026 — Lista de espera: sin editor de mails en la cohorte; se escribe desde Marketing → Listas

Pedido de Juan: en `/admin/cohortes/[id]` → «Lista de espera» el editor de mails no sirve ahí; solo tiene que poder anotar mails.
Y en Marketing tiene que poder escribirle a esas personas.

- **Cohorte:** el panel ahora es la tabla (quién, alta, nota, estado, quitar) y el formulario para anotar mails. Se borraron
  `AvisarCupo.tsx`, `avisarCupo()` y el mail armado `dominio/cohortes/avisoCupo.ts` con su test. Sin selección ni la columna
  «Aviso de lugar». La columna `cupo_avisado_en` (0057) queda en la base sin uso (no hace falta migración).
- **Marketing → Listas:** nueva lista **«Lista de espera · Ritmos Folclóricos»** (`espera_ritmosfolk`): quienes están anotados
  en la espera de una cohorte de ese curso, vengan de la landing o anotados a mano. Para eso `datos/personas.ts` lee también
  `cohortes.producto` de `lista_espera_cohorte` (`PersonaContacto.esperaCursos`). La lista «espera» de siempre se renombró
  «Lista de espera (todos los cursos)»: dejó de ser solo del EGC (la landing de Ritmos usa el mismo formulario). El EGC no tiene
  lista propia: su espera de landing no pasa por una cohorte.
- **Decisión de consentimiento (revisar):** quien se anota en una lista de espera queda con preferencia «solo avisos de
  cohortes», y las campañas de novedades NO le llegan. Si «Escribirles» las mandara como campaña, la mayoría quedaría afuera
  (la lista «espera» de antes ya tenía ese problema). Por eso a las listas de espera (`LISTAS_DE_ESPERA`) «Escribirles» abre
  Redactar con los mails **elegidos a mano**, como el globito: salen como mail personal tuyo (`personal`), a todas menos las que
  se dieron de baja. Es lo mismo que hacía el aviso de cupo de la cohorte (migración 0057). La baja se respeta siempre.
  En la lista de un curso se sacan además las que ya tienen una inscripción confirmada en ese curso.
- Tests: la lista de espera por curso en `listas.test.ts` (5). Verificado: typecheck y 1004 tests. **No se pudo ver en
  pantalla** (el panel pide sesión de admin): revisar `/admin/cohortes/[id]` → Lista de espera y Marketing → Listas.

---

## 18/10/2026 — Restablecer contraseña: ya no deja al alumno en `/mi-cuenta` (área crítica: login)

Juan restableció la contraseña de una cuenta de prueba (alumno) y terminó en `/mi-cuenta`, una pantalla suelta y fea.

- **Qué es `/mi-cuenta`:** no es un resto olvidado. Es la cuenta del **admin**: `AlumnoShell` no lo deja entrar a
  `/dashboard`, así que necesita su propia pantalla (la misma `CuentaDashboard`, sin el menú del alumno) y su
  `/mi-cuenta/ajustes`. Se conserva.
- **Causa:** `restablecerPassword()` (`acciones/auth.ts`) terminaba en `redirect(RUTA_TRAS_LOGIN)` = `/mi-cuenta` para todos
  los roles. El 01/09/2026 `entrar()` y el middleware pasaron a `rutaDelPanel()` (admin → `/admin`, el resto → `/dashboard`),
  pero este tercer camino quedó atrás.
- **Arreglo:** `restablecerPassword()` ahora lee el rol y va a `rutaDelPanel()`. Un alumno cae en `/dashboard`, que lo manda a
  su cohorte (si tiene una) o a `/dashboard/cuenta`. Se borró `RUTA_TRAS_LOGIN` (ya no la usaba nadie).
- **Red de seguridad:** `/mi-cuenta` y `/mi-cuenta/ajustes` mandan a quien no es admin (rol real, no el de la vista previa)
  a `/dashboard/cuenta` y `/dashboard/ajustes`. Cubre los demás caminos que seguían llevando alumnos a `/mi-cuenta`: los
  `redirect('/mi-cuenta')` de las páginas de `/admin`, el link de `error.tsx` y el de `PlanesView`, y links viejos.
- **Sin cambios:** login, registro, `auth/confirm`, el middleware y la lista de rutas protegidas (`/mi-cuenta` sigue
  pidiendo sesión).
- Verificado: typecheck, 1003 tests, y que sin sesión las tres rutas siguen mandando a `/login`. **No probado con una sesión
  real** (restablecer de punta a punta pide el link del mail): probarlo con la cuenta de prueba de Juan.

---

## 18/10/2026 — «Revisá tu mail» (login y registro): el header fijo tapaba el título en celular

Las dos pantallas `recuperar/revisa-tu-mail` y `registro/revisa-tu-mail` devolvían la `.caja-acceso` suelta, sin el
envoltorio `.acceso-body` que usan todas las demás pantallas de acceso (login, registro, recuperar, restablecer). Ese
envoltorio es el que deja libre el alto del header fijo y centra la caja: sin él la caja arrancaba pegada arriba y el header
le tapaba el título y parte del mensaje.

- Las dos páginas ahora van dentro de `acceso-body`, con el logo «JN» y un link «Volver a entrar» (antes no había salida).
- `.caja-acceso--mensaje` (`acceso.css`): texto centrado y aire entre el aviso y la nota de spam.
- Medido a 390 px: el header termina en 59 px y la caja arranca en ~203 px.
- No toca login, registro ni el envío de mails (solo la pantalla que se ve después).

---

## 18/10/2026 — Cuestionarios de alta: nombre y teléfono opcionales (área crítica: flujo de cohorte)

Pedido de Juan: en `/inscripcion/completar` (después de pagar o de ser invitado) y en `/onboarding` lo único obligatorio es
el nivel y hace cuánto toca (y la contraseña en el primero: sin ella no se puede volver a entrar). Nombre y teléfono pasan
a ser opcionales.

- `telefonoOpcional()` en `dominio/cuentas/codigosPais.ts` (con test): vacío → `null`; escrito → tiene que ser válido.
- Lo opcional que llega vacío **no se manda** en el `update`: no borra el nombre que dejó al pagar ni un teléfono anterior.
- **Por qué hubo que tocar más que el formulario:** «inscripción pendiente» era `telefono is null` (en `completarInscripcion`
  y en `completar/page.tsx`), y de eso dependen mostrar el formulario y mandar el mail 2 «Acceso a tu curso». Con el teléfono
  opcional, quien completaba sin teléfono iba a volver a ver el formulario y a recibir el mail otra vez. Ahora pendiente =
  `telefono is null` **y** `experiencia is null`: la experiencia es obligatoria, y las inscripciones completadas antes del
  cuestionario (07/09/2026) tienen teléfono. El panel de inscriptos ya mostraba «—» sin teléfono.
- Verificado: typecheck y 1003 tests. Sin prueba manual del formulario con un link real (pide la sesión del mail).

## 18/10/2026 — Landing de Ritmos Folclóricos: primera pantalla, botón grande, barra fija y abanico en celular

Pedido de Juan después de una auditoría de la landing (contra guías de landings de cursos y de demos interactivas): botón de
inscribirse más grande, que el bombo sea claro y divertido, menos texto y sin frases quemadas. **Sin commit ni push.**

- **Primera pantalla nueva** (`AperturaRitmosFolk` en `SeccionesRitmosFolk.tsx`): título, fecha del grupo y botón grande
  arriba; el bombo al lado (abajo en celular). Antes el bombo iba solo y el título aparecía recién al bajar. Va sin
  `RevelarAlEntrar` (lo primero que se ve no espera una animación). El video de Bunny, cuando esté, va justo debajo.
- **Botón principal** (`accionPrincipal`): lleva directo a `/cursos/ritmosfolk/inscripcion` si la cohorte tiene lugar; si no
  hay cohorte abierta, dice «Avisame del próximo grupo» y baja a `#lista-espera` (nuevo id en `ListaEsperaCohorte`).
  Se usa arriba y en la barra. `.btn-grande` en `ritmosfolk.css`; `PreciosCohorte` suma `botonGrande` y `nota`
  (opcionales, el EGC queda igual): debajo del botón de la tarjeta va la fecha y, cuando Juan la escriba, la garantía
  (`RITMOSFOLK_GARANTIA`, vacía = no se dibuja).
- **Barra fija** (`BarraFijaRitmosFolk.tsx`): aparece cuando el botón de arriba ya no se ve y se esconde frente a los precios.
  Si el bombo suena, suma «Parar bombo» con un puntito que late con cada golpe (observa la clase `golpe` de los anillos).
  En compu es una píldora flotante. `cookies.css` sube el aviso mientras está visible.
- **Bombo**: frase arriba que cambia al sonar (`LegueroDemo`, lee el texto «Tocar/Detener» del botón, sin tocar `bombo.js`).
  En `APPS/BOMBO` (publicado con `publicar-en-web.mjs`): «Tocar» en celeste para no competir con el naranja de inscribirse,
  y las imágenes sin `loading="lazy"` (ahora están en la primera pantalla). Respaldo: `--revertir 2026-10-19_00-12-46`.
- **Abanico en celular**: el arco amontonaba las fotos; debajo de 860px es una tira deslizable con fotos apenas inclinadas.
  En compu sigue el arco.
- **Textos plantilla** (`ritmosfolk-landing.ts`, sigue siendo borrador de Juan): más cortos; lo que incluye se dice una sola
  vez (en precios); FAQ suma «¿Por qué no lo aprendo con videos de YouTube?».
- **Fotos**: el abanico lleva 5 capturas del curso gratis de chacarera (`public/imagenes/ritmosfolk/rasgueo-0N.webp`,
  560×700), sacadas de `public/imagenes/portadas/cursorasgueo0N.webp`: se borró el botón de play del reproductor (relleno
  con los colores de alrededor), se cortó la barra de controles y se recortaron en vertical. «Quién es Juan» de esta
  landing usa `juan/juan-ritmosfolk.webp` (de `juan-ritmosfolk.jpg`), con la prop nueva `foto` de `SobreJuan` (la home
  sigue con la suya). Los originales pesados (5 × ~1 MB y el jpg de 3,6 MB) se borraron de `public/` (Juan los tiene en
  otro lado).
- **Más simple** (mismo día, pedido de Juan): se sacó el cierre «¿Arrancamos?» (`CtaFinalRitmosFolk`), el link de WhatsApp de
  arriba y YouTube/Instagram de «Quién es Juan» (`SobreJuan` con `redes={false}`; la home los conserva). Las dudas se
  hablan por WhatsApp desde la página de pago, que ya lo tiene.
- Clics nuevos: `ritmosfolk_hero_inscribirme`, `ritmosfolk_barra_inscribirme`, `ritmosfolk_barra_parar_bombo`.
- Verificado: typecheck, tests de analítica, y la página en navegador headless a 390px y 1440px (bombo suena, la barra
  aparece y lo para, sin errores de consola).

## 17/10/2026 — Cierre de sesión: Ritmos Folclóricos, qué se hizo y qué QUEDA PENDIENTE

**Estado: todo está solo en la carpeta local. No hay commit ni push.** Typecheck y 999 tests pasan; `npm run build` terminó bien; la landing, el pago, el bombo, la home y el menú se miraron en navegador (escritorio y celular). Las migraciones 0061, 0062 y 0063 las corrió Juan y confirmó que anda.

**Lo hecho hoy** (el detalle está en las entradas de arriba): arreglo de «Ver clase» en el cronograma del alumno (Bunny), guardado de cohorte sin la 0063, pago por curso (`egc` / `ritmosfolk`), landing `/cursos/ritmosfolk` y su página de pago, bombo de juguete (modo demo en `APPS/BOMBO`), métricas por producto, lista de espera por cohorte, links para redes, fechas solo en las landings (home y menú sin fechas), filtro por nivel en «Aprende guitarra», fecha en cajita azul, bombo con cuenta gratis, textos y «Cómo es el curso» en abanico, «Quién es Juan» compartido.

**Pendiente — para abrir la cohorte (en este orden)**
1. **Publicar:** commit y push a `main` (todo lo de hoy junto). Después del push, mirar el deploy.
2. **Cohorte en el panel:** Curso = Ritmos Folclóricos, `precio_ars` 150000, cupo, fecha, horario y las 8 clases. Hoy está `cerrada`.
3. **Compra de prueba** con Mercado Pago en modo test (1 pago y 2 cuotas): la inscripción tiene que quedar confirmada y llegar los dos mails («Acceso a tu curso»). Recién ahí pasarla a `abierta`. Las cuotas «sin interés» las decide la cuenta de Mercado Pago, no el código.
4. **Probar el bombo en un iPhone** (con y sin modo silencio) y confirmar que el audio se corta al salir de la landing con el bombo sonando (el hook `detenerBomboDemo` está, pero no se pudo comprobar en el navegador de pruebas).

**Pendiente — contenido (de Juan)**
- Reescribir el copy borrador de la landing (`src/contenido/ritmosfolk-landing.ts`) y el de la tarjeta de la home (`src/contenido/aprende-guitarra.ts`).
- **ID del video de Bunny** de arriba de la landing: `VIDEO_LANDING_RITMOSFOLK` en `src/contenido/video-landing.ts` (misma biblioteca que EGC). Sin ID, esa sección no se dibuja y el bombo queda solo.
- **Video de YouTube del ejercicio de chacarera:** la constante `YOUTUBE_EJERCICIO_CHACARERA` existe pero **todavía no hay componente que la use** (se decidió dejarlo opcional). Hay que armarlo cuando haya video.
- **Fotos/capturas del abanico** de «Cómo es el curso»: `public/imagenes/ritmosfolk/` + `RITMOSFOLK_CAPTURAS`. Hasta entonces se ven 5 marcos vacíos.
- **Testimonios** (en video y en capturas): `TESTIMONIOS_VIDEO_RITMOSFOLK` y `TESTIMONIOS_TEXTO_RITMOSFOLK`; las secciones aparecen solas cuando haya algo.
- Foto para la imagen de compartir (hoy solo texto).

**Pendiente — al abrir / después**
- Agregar `/cursos/ritmosfolk` al sitemap cuando se anuncie (a propósito no está).
- **Métricas, revisar con datos reales:** Resumen → «Pagos» sigue contando todas las cohortes juntas (el camino del producto sí está separado); las tarjetas de «venta nueva» (`tarjetasFuentes.ts`) rotulan cualquier venta de cohorte como `egc`; el conteo de lista de espera del Resumen es general (por curso se ve en «espera de» de cada contacto).
- `PlanesSection.tsx` y `PlanesView.tsx` dicen «Las herramientas de siempre, sin cuenta» (ya no es cierto desde el 12/10; copy de Juan).
- `ARCHIVO/JNGUITARRA_V2/docs/plan_folk.md` (referencia, no se edita): la sección «1b» que se le agregó usa `ritmos` en vez de `ritmosfolk`; Juan decide si la quita o la corrige.
- Fases 2 a 6 de `plan_folk.md` (muro de videos de alumnos, subida a Bunny, objetivos, notificaciones, curaduría): **no empezadas y no se prometen en la landing**.

## 17/10/2026 — Ritmos Folclóricos: ajustes de textos, «Cómo es el curso» en abanico y «Quién es Juan» compartido

Pedidos de Juan sobre la landing `/cursos/ritmosfolk` (textos en `src/contenido/ritmosfolk-landing.ts`, siguen siendo borrador).

- **Textos:** encabezado del bombo «Aplicación fundamental del curso»; «Curso en vivo · Grupal» (sin «Desde cero»); el subtítulo del hero cambia lo que sigue a «Si ya rasgueás…»; título grande «Tocá una Chacarera y una Zamba completa, aprendé otros ritmos folclóricos argentinos» (sin el subtítulo de abajo); textos nuevos de las cajas de Piedra y camino y de Otros ritmos (vidala, cueca, chaya, tonada, chamamé, gato, escondido, loncomeo, y más); las 4 líneas de «Es para vos si…».
- **«Cómo es el curso»:** abanico de fotos o capturas como el del mini-curso gratis (`ComoFuncionaRitmosFolk.tsx`, estilos `rf-*` en `ritmosfolk.css`), las 4 capas del método como línea de pasos unidos y lo que incluye en una cajita de dos columnas. **Para ponerle fotos:** guardarlas en `public/imagenes/ritmosfolk/` (webp) y listarlas en `RITMOSFOLK_CAPTURAS`; mientras esté vacío muestra 5 marcos vacíos que guardan el lugar. Los ángulos del arco se calculan según cuántas fotos haya.
- **«Quién es Juan Nieva»:** el mismo bloque de la home, con su foto, ahora una sola pieza (`componentesmapa/home/SobreJuan.tsx`) que usan las dos páginas. Cada una mide sus clics: la home conserva `home_sobre_juan`, `home_youtube`, `home_instagram`; la landing usa `ritmosfolk_…`. El guardia `recorridosEmitidos.test.ts` ahora acepta etiquetas armadas con un prefijo.
- Se corrigió «del de la especie rítmica» por «de la especie rítmica» en la caja de Piedra y camino.

## 17/10/2026 — La fecha de las landings en una cajita azul más grande; el bombo legüero pide cuenta gratis

Pedidos de Juan.

- **Fecha en las dos landings de cohorte** (`/cursos/egc` y `/cursos/ritmosfolk`): sigue en azul, más grande (1,4 rem; 1,2 en celular) y dentro de una cajita con fondo y borde celeste, un poco más vistosa (`.proximo-grupo` en `src/estilos/egc.css`). El borde naranja que tenía el bloque pasó a ser el de la cajita. Es lo único del hero que cambia de una cohorte a otra.
- **Bombo legüero con cuenta gratis.** `/herramientas/bombo` entra en `RUTAS_PROTEGIDAS` (sin sesión manda a `/login?volverA=…`), `registro.ts` pasa a `acceso: 'gratis'` y sale del sitemap. Mismo criterio que Diagramas y Hojas (12/10/2026). **La demo de la landing de Ritmos Folclóricos sigue pública a propósito:** usa `/herramientas/bombo.js`, el audio y las imágenes (archivos estáticos que no pasan por la protección; hay tests que lo fijan en `rutas.test.ts`). Comprobado: la página redirige a `/login`, y el script y el mp3 devuelven 200.
- **Para revisar a mano:** `PlanesSection.tsx` y `PlanesView.tsx` dicen «Las herramientas de siempre, sin cuenta» (ya no es cierto desde el 12/10). Es copy de Juan: no se tocó.

## 17/10/2026 — «Aprende guitarra» con filtro por nivel (INICIAL / INTERMEDIO / AVANZADO)

Pedido de Juan: etiquetas y filtros por nivel en las cajitas de «Aprende guitarra» de la home.

- Las cajitas y su nivel viven en `src/contenido/aprende-guitarra.ts` (antes estaban escritas en `page.tsx`): Ritmos Folclóricos = inicial; Curso EGC y libro = intermedio; Cuenta gratis = los tres («Todos los niveles»); Mini-curso de tríadas = inicial e intermedio. Sumar una cajita = una entrada ahí.
- `src/componentesmapa/home/AprendeGuitarra.tsx`: botones Todos / Inicial / Intermedio / Avanzado (con cuántas cajitas tiene cada uno), cada cajita muestra sus niveles. Un clic en un nivel activo lo desactiva. Las cajitas vienen dibujadas desde el servidor; sin JavaScript se ven todas.
- Cada botón se mide: `home_nivel_todos`, `home_nivel_inicial`, `home_nivel_intermedio`, `home_nivel_avanzado`.
- «Avanzado» hoy solo muestra Cuenta gratis: es lo que hay. Cuando haya algo para ese nivel, se agrega al archivo.

## 17/10/2026 — Ritmos Folclóricos: landing, pago por curso, bombo de juguete, métricas y fechas solo en las landings (ÁREA CRÍTICA: pagos)

Pedido de Juan: abrir un segundo curso en cohorte, de entrada, en paralelo al EGC (`/cursos/ritmosfolk`, producto `ritmosfolk`; $150.000 ARS o USD 160, o 2 pagos de $75.000 / USD 80). Plan en `ARCHIVO/JNGUITARRA_V2/docs/plan_folk.md` §1b y en el plan de la sesión. **Los textos de la landing son un borrador** (`src/contenido/ritmosfolk-landing.ts`): el copy de venta es de Juan.

- **Pago por curso.** `iniciarInscripcion` lee `producto` del formulario y lo valida contra una lista corta (`src/dominio/cohortes/cursos.ts`: `egc`, `ritmosfolk`; ausente o inválido → `egc`, el comportamiento de siempre). Usa `obtenerCohorteAbierta(producto)`, así una cohorte de un curso nunca se cobra por el otro. `crearPreferencia` recibe `rutaFallo` (a dónde vuelve si falla el pago; sin él, la del EGC). **El webhook no se tocó.** La pantalla de pago se sacó de `/cursos/egc/inscripcion` a `PaginaInscripcion` sin cambiar lo que hace; la comparten las dos. Los clics del EGC conservan sus nombres (`cohorte_pago_inscribirse`, `egc_insc_*`); los de Ritmos llevan `ritmosfolk_insc_*`. Tests: `cursos.test.ts` y `crearPreferencia` en `mercadopago.test.ts`.
- **Landing `/cursos/ritmosfolk`.** Arriba de todo, el video de Bunny (ID pendiente: `VIDEO_LANDING_RITMOSFOLK`) y al lado el bombo legüero para jugar. Sin ID de video o sin testimonios, esa sección no se dibuja. Fecha, horario y cupo salen de la cohorte abierta del curso (`proximoGrupo('ritmosfolk')`). Reusa precios, video, testimonios y lista de espera del EGC, parametrizados por curso.
- **Bombo de juguete.** Modo demo en `APPS/BOMBO` (`bombo.js`, `marcado-demo.ts`, `estilos-demo.css`), publicado con `publicar-en-web.mjs`: chacarera a 135 bpm, velocidad 70–175, solo bombo, «Tocar» y velocidad; sin sonido al abrir. Probado en navegador: arranca en 135, suena, se detiene, sin errores de consola.
- **Métricas.** Todo botón y link de la landing y del pago lleva `data-analitica="ritmosfolk_…"`. El producto `ritmosfolk` tiene su camino hasta la compra (con el paso «tocaron el bombo» y SUS pagos: `{ k: 'pagos', producto }`) y el widget «Botones más tocados» ahora filtra por producto. El test guardia `recorridosEmitidos.test.ts` entiende los clics armados con `clic('…')`. **Pendiente de revisar con datos:** que `egc` no cuente pagos de Ritmos en Resumen (siguen contando todas las cohortes).
- **Lista de espera.** `suscribirse` recibe `producto`; para un curso distinto de `egc` también anota al contacto en `lista_espera_cohorte` de su cohorte (`listaEsperaCurso.ts`), la lista que Juan ya ve en `/admin/cohortes/[id]`.
- **Links para redes.** 9 links nuevos hacia `/cursos/ritmosfolk` (Instagram bio/historias/posts/reels/automatización, Facebook, YouTube, WhatsApp) en `LINKS_MEDIDOS`, visibles en Métricas → Origen y en Marketing.
- **Fechas solo en las landings.** Se sacaron de la home (botón del hero, cajita del EGC, vitrina «Curso EGC en vivo», que se eliminó entera con sus testimonios) y del menú (`Arranca 21/10`). El hero de la home ahora lleva «Ritmos folclóricos»; «Aprende guitarra» suma su tarjeta. Menú Cursos: «Curso rasgueo en vivo» primero.
- **No hecho a propósito:** sitemap (`/cursos/ritmosfolk` todavía no se anuncia a buscadores); el EGC conserva su fecha en SU landing.

## 17/10/2026 — Guardar una cohorte ya no se cae si falta la migración 0063

Pedido de Juan: no podía pasar la cohorte «Ritmos folclóricos» a `cerrada` ni cambiarle el precio («no se pudo conectar con el servidor»).

- **Causa:** `PanelDatos` siempre manda `producto` al guardar, y sin la migración 0063 la columna no existe (42703): caía el guardado entero (estado, precio, fecha). Lo mismo al crear una cohorte.
- **Arreglo:** `actualizarCohorte` y `crearCohorte` (`src/datos/cohortes.ts`) reintentan sin `producto` si falta la columna, como ya hacían las lecturas. El panel avisa «Se guardó todo menos el curso: falta correr la migración 0063». Test en `src/datos/cohortes.test.ts`.
- **Sigue pendiente (Juan):** correr 0061, 0062 y 0063 en Supabase. Mientras 0063 no exista, todas las cohortes cuentan como EGC: una cohorte `abierta` de otro curso se mostraría y cobraría como EGC.

## 17/10/2026 — «Ver clase» aparece apenas se carga el ID de Bunny

Pedido de Juan: al pegar el ID de Bunny de la clase de hoy, el botón «Ver clase» del cronograma del alumno no aparecía hasta el día siguiente.

- **Causa:** `FilaClase` (`CohortePanel.tsx`) decidía si había grabación con `sesion.grabacion_url`, que para Bunny llega siempre en `null` (la referencia no sale del servidor, `alumnoVeSesion`). En clases de hoy o futuras eso ocultaba el botón; al pasar el día se salvaba por el estado `pasada`.
- **Arreglo:** se usa `grabacion_tipo !== null` (`tieneGrabacion`). También en el cartel «Link de Meet: se carga antes de la clase», que aparecía de más. Sin cambios de datos ni de migración.

## 16/10/2026 — Cohortes por curso, fecha automática y home más corta (migración 0063)

Pedido de Juan: la fecha del curso no se escribe más a mano, y al abrir una cohorte de otro curso (Ritmo) no puede pisar la del EGC.

- **Migración `0063_cohortes_producto.sql` — CORRERLA ANTES de crear la cohorte de Ritmo.** Agrega `cohortes.producto` (default `egc`, el `id` de la tabla `productos`). Sin ella todo sigue funcionando como antes (las lecturas reintentan sin la columna), pero crear o editar una cohorte desde el panel falla.
- **«Próxima fecha» de un curso** = la cohorte `abierta` de fecha más cercana DE ESE curso (`obtenerCohorteAbierta(producto)`). Antes era la más cercana de cualquiera: con Ritmo abierta, la página de pago del EGC habría cobrado Ritmo. `datos/proximoGrupo.ts` arma los carteles; sin cohorte abierta las páginas dicen «Pronto abrimos el próximo grupo» y nunca se caen.
- **Panel → Cohortes**: selector «Curso» al crear y al editar (opciones = productos de tipo «Cohorte» de Configuración → Productos), columna «Curso» en la lista, «Duplicar» conserva el curso.
- **Fecha y cupo automáticos** en la landing del EGC (hero) y la home (botón de arriba, cajita del curso, vitrina). Salían escritos a mano en 4 lugares; el cupo decía 15 y la cohorte real tiene 17. Las dos páginas se renuevan cada 60 s.
- **Home más corta**: se fueron «Tu cuenta gratis incluye», la caja grande del regalo (la cajita nueva de «Aprende guitarra» dice lo mismo) y las 3 etapas y los precios de la vitrina del curso (viven en `/cursos/egc`).
- Pendiente a propósito: `datos/listaEspera.ts` sigue tomando la cohorte abierta más cercana de cualquier curso (solo afecta un rótulo en Métricas).

## 16/10/2026 — Página de pago del curso EGC (`/cursos/egc/inscripcion`) y una sola tarjeta de precio (ÁREA CRÍTICA: pagos)

Pedido de Juan, después de investigar cómo ordenan el pago Hotmart, Kajabi y similares (menos fricción, TiendUp fuera, exterior por WhatsApp). Diseño suyo: `ARCHIVO/JNGUITARRA_V2/docs/refes/Inscripción al Curso EGC y Pagos.png`; prototipos en `ARCHIVO/JNGUITARRA_V2/docs/refes/prototipo-precios-egc.html`.

- **Landing** (`PreciosCohorte.tsx`): UNA tarjeta con los dos precios (Argentina / Resto del mundo, con sus 2 cuotas), la lista de lo que incluye y un solo botón **INSCRIBIRME** → `/cursos/egc/inscripcion`. Se fueron TiendUp, el formulario dentro de la tarjeta y los dos botones sueltos de WhatsApp.
- **Página de pago nueva** (`app/(marketing)/cursos/egc/inscripcion`, `componentesmapa/cohorte/inscripcion/`, `estilos/inscripcion.css`): pestañas Argentina / Exterior (arranca sola según la zona horaria, `dominio/cohortes/region.ts`), 1 pago o 2 cuotas, y «¿Tenés dudas?» → WhatsApp. El precio en pesos sale de la cohorte abierta (`precio_ars`, el mismo que cobra Mercado Pago). Sin cohorte abierta, sin cupo o con la base caída muestra un aviso y WhatsApp. Sin el globito de mensajes (tapaba el botón de pagar en el celular).
- **Cambios en el cobro** (comparado contra `v-estable-pagos-mail-login-2026-09-14`; el webhook NO se tocó):
  - `iniciarInscripcion`: se pide **solo el mail**; el nombre queda `null` hasta `/inscripcion/completar` (la columna ya aceptaba `null`, los mails saludan «Hola» sin nombre y la tarjeta de venta usa el mail). Nuevo campo `cuotas` (1 o 2).
  - `crearPreferencia`: `payment_methods.installments` = 1 (un pago) o 2 (hasta 2 cuotas), según la doc de Checkout Pro. Que las 2 cuotas sean **sin interés** se activa en la cuenta de Mercado Pago (Negocio → Costos y cuotas): **hasta que Juan lo active, Mercado Pago le cobra interés al comprador**. Si el pago falla vuelve a `/cursos/egc/inscripcion`.
- **Exterior**: los dos botones abren WhatsApp con el mensaje armado desde los precios (`egc-precios.ts`); Juan pasa el pago por PayPal a mano.
- **Métricas**: «Camino hasta la compra» del EGC = landing → «INSCRIBIRME» → página de pago → tocaron pagar (Mercado Pago o WhatsApp) → pagaron. Recorrido y ficha de cada persona con las etiquetas nuevas (`egc_inscribirme`, `egc_insc_*`); el botón de Mercado Pago conserva `cohorte_pago_inscribirse`.
- Verificado: typecheck, `npm test` (982), lint, `npm run mapa`, y capturas con Playwright a 1280 y 390 px (sin desborde, pestaña Exterior desde Madrid, mensaje de WhatsApp correcto). **Falta**: un pago de prueba real con Mercado Pago antes de publicar.
- **Home** (`app/(marketing)/page.tsx`): la sección «Elegí según tu situación» pasa a **«Aprende guitarra»** y suma una cuarta cajita, el mini-curso de `/regalo` (verde, «Gratis por mail», etiqueta `regalo_aviso_home_situacion` para que cuente en el camino del regalo). Grilla de 4 en PC, 2×2 en tablet, 1 en celular. **FAQ del EGC**: «¿Puedo entrar si soy de otro país?» ahora habla de PayPal por WhatsApp (se fueron Crypto y Western Union).

## 16/10/2026 — Panel admin nuevo, Mis botones, cuestionarios, cuotas EGC y Métricas por producto con Centro y Rutas (código + migraciones 0061 y 0062)

Pedido de Juan: implementar el panel rediseñado (`ARCHIVO/JNGUITARRA_V2/docs/paneladmincambios.md`, `ARCHIVO/JNGUITARRA_V2/docs/refes/prototipo-panel-admin.html`) y los ajustes que pidió al probarlo en localhost. **Sin push todavía**: lo prueba Juan primero.

- **Migración `0061_panel_nuevo.sql`** (ya corrida): `eventos_uso.visitante_id` + `contacto_visitantes` (une el mail de cada persona con su recorrido en la web), `contactos.estado_contacto`, tablas `admin_tarjetas`, `ideas_contenido`, `cuestionarios`, `cuestionario_respuestas` y `productos`.
- **Migración `0062_productos_rutas_centro.sql` — FALTA CORRERLA**: renombra el producto `armonia` a `rutas` («Rutas», junta todas las rutas y la suscripción) y agrega `centro` (/centro). Sin ella Métricas sigue mostrando «Ruta ARMONÍA» y no aparece la pestaña Centro.
- **Panel**: Hoy como tablero de 3 columnas con etiquetas (tarjetas automáticas con clave estable), Semana e Ideas de contenido con widgets (catálogo único en `dominio/analitica/catalogo.ts`, configuración en `admin_preferencias.tableros`, refresco cada 5 min), modo claro/oscuro, Configuración por categorías con «Guardado para después».
- **Métricas**: por pregunta o por producto, todo con widgets. Pestañas sin barra de desplazamiento (bajan de línea). **Centro**: visitas, camino (visitó → abrió curso gratis → eligió video → regalo / curso EGC), cursos gratis más abiertos, videos más elegidos (se miden desde hoy: `data-analitica="centro_video_<id>"` en `VideoTutoriales.tsx`) y canales. **Rutas**: camino /mapa → /ruta → curso abierto → venta; ventas de ruta y suscripción juntas.
- **Marketing**: cuestionarios con vista previa (respuesta por `?t={{token}}`, marca el estado de contacto), «Mis botones» debajo de Variables (WhatsApp, página, cuestionario, dato o link; importa los botones que ya estaban en los mails) y Links para redes. Sin «copiar link comunidad» (ya existe en la comunidad).
- **Web pública**: cuotas del EGC (2 × $100.000 ARS / 2 × USD 120) con botón a WhatsApp «Me interesa saber sobre las cuotas del curso» (`contenido/egc-precios.ts`); menú desplegable de arriba en mayúsculas; en la comunidad el menú ⋯ de cada mensaje queda fijo arriba a la derecha.
- **No toca pagos, mail ni login**: el webhook de TiendUp ya anotaba la venta (sin ventas del libro desde que existe `ventas`, por eso «todavía sin avisos»).
- Verificado: typecheck, `npm test` (979), lint, y en Chrome con sesión de admin en localhost (Semana con datos reales, botones, cuestionarios, cuotas, menú ⋯, pestañas de Métricas).

## 23/11/2026 — Los temas pasan a la notación del motor y suman el formato v2 (folklore)
- **Migración `0121_temas_formato_v2.sql` — HAY QUE CORRERLA en el SQL Editor de Supabase** (antes de publicar la web): hace el respaldo (`temas_respaldo_2026_11_23`, con RLS y sin políticas), suma las columnas `subtitulo`, `variante`, `compas_alt`, `autores`, `armadura` y `estructura` (opcionales; los 1.410 temas de jazz no cambian) y se anota en `registro_migraciones`. Suma el control en `verificar_migraciones.sql` y en `MIGRACIONES_CONOCIDAS`.
- **Notación del motor:** un número es la tríada con esa nota, sin séptima (`C9` = 1 3 5 9; con séptima, `C7(9)`). El corpus de jazz venía de iReal (`C9` = con séptima): se convirtió con `Teoria.deIReal` sin cambiar el sonido (`scripts/datos/temas-v1.json`). Hay que actualizar los acordes de los temas ya sembrados: `node --env-file=.env.local scripts/actualizar-temas-notacion.mjs --aplicar` (idempotente; en seco no necesita la base).
- **Folklore:** `node --env-file=.env.local scripts/sembrar-folklore.mjs --aplicar` carga 115 temas aprobados en el revisor (formato 2, con estructura). `src/datos/temas.ts` lee las columnas nuevas (`COLUMNAS_DETALLE`, `TemaDetalle`).
- **Motor publicado** con `publicar-en-web.mjs _comun DIAGRAMAS_MASTIL`: `teoria.js` (ecuaciones de acordes), `escalas.js`, el catálogo de Diagramas y las pruebas (que ahora corren en APPS y en la web). **Orden de la puesta:** migración → actualizar acordes → folklore → push (la web vieja no entiende `C7(9)` y marcaría esos temas en revisión hasta el push).
- **Ajeno, sin tocar:** `src/dominio/analitica/origen.test.ts` («arma el link con utm y todos los links propios se clasifican en su red») falla solo, con o sin estos cambios; impide `--verificar` completo del publicador.

## 2026-12-09 — Nivel/tema, Tutoriales, Canciones, Desafío de nivel y paneles (plan v3)
Plan: `docs/plan_construccion_panel_test_tutoriales.md`. Hecho sin probar en pantalla ni contra la base. Migraciones **0127–0132 escritas, SIN correr** (Juan las pega en orden). Fases: 1 vocabulario · 2 nivel/tema en clases · 3 Tutoriales y Canciones con lista de videos (Contenido web + comunidad) · 4 `/desafio` + guardado directo a Supabase (test copiado a `APPS/Juegos/desafio-nivel`, sin publicar) · 5 paneles gratis/miembro + bienvenida por audiencia · 6 «Para ver» + tutoriales vistos · 7 vista «Desafío de nivel» en Métricas EdTech. Textos neutros a confirmar por Juan. Fallan 3 tests ya rotos antes (etiquetas, recorridosEmitidos, origen).

## 2026-12-09 (tarde) — Contenido web unificado, temas nuevos, Recorrido simple y ajustes del panel
Commits locales, sin push. Migraciones nuevas **0133–0137 sin correr** (temas nuevos; clasificación por clave y «publicado» por video; subrutas → módulos sin borrar; claves de videos de listas; ofertas de subruta → ruta). Contenido web con pestañas RUTAS · TUTORIALES · CANCIONES · CENTRO · REGALO · LIBRO · SOBRE JUAN · RECORRIDO y fila replegable (Rutas y módulos todavía no). Panel: sin fila de Desafíos, compacto, Entendido en la bienvenida. `/desafio` 404 hasta publicar el test. Tutoriales y Canciones en el desplegable Miembros, con candado para la cuenta gratis; Vivos muestra títulos bloqueados a la cuenta gratis. Tests en verde (se arreglaron las 3 pruebas de Métricas que fallaban). `verificar_migraciones.sql` completo; 0036, 0107 y 0113 NO se corren de nuevo. Retomar: plan §17.
