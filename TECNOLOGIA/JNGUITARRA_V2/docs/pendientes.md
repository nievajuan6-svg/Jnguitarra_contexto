# Pendientes — para retomar en la próxima sesión

**FOCO ÚNICO (Juan, 13/11/2026): lograr vender «ALGO».** Todo lo de abajo que no sirva a eso (calendario local, kanban, chat instantáneo, cursos en la PC, escalera, Meta v2, etc.) queda **en pausa hasta la primera venta**; avanzan solo hosting, respaldos y monitor, probar el débito automático y el contenido para atraer gente. **REGLA DE ORO:** hacer exactamente lo que Juan pide; si algo conviene sumar o sacar, avisar y preguntar antes (ver `CLAUDE.md`).

**Actualizado el 13/11/2026** con el cambio de enfoque de Juan: se vende **membresía y clases 1 a 1**; las cohortes quedan en pausa. Todo está en `main` y Juan dijo que ya corrió todas las migraciones y los SQL (13/11). Lo ya hecho está en `docs/bitacora.md` (16/10 en adelante) y en `../ARCHIVO/JNGUITARRA_V2/docs/archivo/bitacora-2026-10.md` (hasta el 15/10). Cuando algo de acá se resuelva, se **borra** (la historia está en la bitácora). Un documento cerrado se mueve a `../ARCHIVO/JNGUITARRA_V2/` (con su misma ruta; índice en `ARCHIVO/LEEME.md`) y lo que le quedaba pendiente se anota acá.

**Reglas de trabajo de Juan** (están en el `CLAUDE.md` raíz): no agregar nada que no pidió, preguntar antes; revisar la web en el navegador solo al final de la sesión y preguntándole primero.

**Panel de usuario y membresía (09/12/2026, en diseño, nada construido):** plan en `docs/plan_onboarding.md` (§12 «Para retomar» tiene el orden y el prompt); prototipo `docs/prototipos/panel-cliente-juan.html`. Decisiones de Juan abiertas en §12.

Cómo leerlo: **A** es lo próximo, **B** es probar lo que Juan revisa a ojo, **C** son decisiones de Juan, **D** es contenido de Juan, **E** es deuda técnica y **F** es el backlog con su propio documento.

---

## A. Lo próximo
- [ ] **Taller de verano y cohortes con landing propia (15/12/2026, código sin commit/push):** `/cursos/cohortes/[id]`, «Landing de la cohorte», acceso por días (`acceso_dias`), «Días seguidos» en Clases y venta por Tiendup que inscribe sola (`ventaTiendupCohorte.ts`); migración 0140 ya corrida. Falta: pasar la cohorte 5 a `producto='cohorte'` y «Abierta», cargar link y días, compra de prueba en Tiendup, verla en el navegador y el push. Después: migrar EGC y Ritmos a la página nueva y revisar `firmaValida` (solo la usan los tests). Detalle en `docs/bitacora.md` (15/12/2026).
- [ ] **(ALTA, 13/11/2026) Bajar el uso de CPU de Vercel, para que no baje la web.** Es la prioridad de Juan. **Criterio de Juan (13/11/2026):** bajar la CPU en general, no por rutas puntuales: web más liviana y menos compleja, que quede lo mínimo para no romper la experiencia del usuario; si él tiene que hacer cosas a mano (como sincronizar el calendario) no importa; todo lo que se pueda tercerizar gratis (Google Analytics) se terceriza sí o sí. Juan ya redujo lo que pudo apagando las analíticas unos días y va a exportar un último «Informe para Claude» antes de pasar a Google Analytics. Lo que corre entre su PC y la del visitante no pasa por Vercel. Lista de posibilidades, con lo verificado y lo a comprobar, en `docs/plan_bajar_cpu_vercel.md`. **Plan por etapas (13/11/2026, borrador sin código): `docs/plan_web_liviana.md`.** Decisiones del 13/11: calendario con Sincronizar + calendario local (desde el 16/11/2026 dentro de EDITOR_IA → Calendario; la carpeta `CALENDARIO_LOCAL` se eliminó); kanban y «Hoy» fuera de la web; métricas mínimas cacheadas 24 h; chat instantáneo; cursos armados en la PC (al final); cohortes futuras cerradas con «AVISARME» o landing oculta (a decidir); borrar `/subruta/[id]`. Ya decidido por Juan: (1) el **calendario** se mueve a su PC con un botón **«Sincronizar»** sencillo, que envía a mano cada vez que él lo modifica; (2) las **métricas** pasan a **Google Analytics** desde el navegador del visitante, sin pasar por Vercel.
- [ ] **(ALTA) Backups de la base** (Juan, fuera del código). **Monitor de caídas: HECHO el 13/11/2026** (UptimeRobot, lo creó Juan). Pasos explicados en **`docs/guia_respaldos_y_monitor.md`** (13/11/2026): `pg_dump` manual con restauración probada, caminos alternativos (GitHub Actions automático, Supabase Pro) y UptimeRobot.
- [ ] **(ALTA, 13/11/2026) Hosting: Vercel Hobby es solo para uso NO comercial** (fair use de Vercel, [verificado oficial]) y se cobra desde ahí. Decidir entre Vercel Pro (USD 20/mes, sin migrar) u otra opción; comparación y lista de qué mover en **`docs/evaluacion_hosting.md`**. Si pasa a Pro, el tope de CPU deja de ser el peligro y el plan «web liviana» deja de ser urgente.
- [ ] **Membresía:** falta probar el **débito automático** de Mercado Pago (la compra de prueba ya se hizo con cohortes; precio y videos ya cargados). Faltan los testimonios y las fotos (Juan todavía no los tiene). Los mails de miembro en borrador los redacta y publica Juan. El mail a su lista avisando la membresía ya se mandó (13/11): tema cerrado. Plan y estado: `docs/PLAN_MEMBRESIA.md`, `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md`, `docs/sistemas-de-venta.md`.
- [ ] **(MEDIA) Mini-curso (regalo): Juan lo va a regrabar** con 4 videos más cortos y mejor hechos para atrapar audiencia, armados con el Editor IA (`MARKETING/EDITOR_IA`). Después hay que cargarlos en Contenido → Regalo y revisar los textos de los mails. Hasta entonces, no se tocan los del mini-curso actual.
- [ ] **(AL FINAL, 13/11/2026) Borrar el código de la «Escalera de valor»** (YA ESTÁ APAGADA y oculta desde el 13/11 con `ESCALERA_ACTIVA`; nunca se usó; mucho código). Se conservan los Recorridos con ofertas a alumnos (cuidado: su filtro «Ruta» usa la tabla de la escalera). Relevamiento y pasos en `docs/plan_web_liviana.md` §10 ter. **No hacer antes; con OK de Juan.**
- [ ] **Turnstile — EN REVISIÓN, sin configurar (13/11/2026):** es el cuadrito anti-bots de Cloudflare en registro, login y recuperar. Juan no configuró nada y no sabía qué era; se explica y se decide más adelante. Dato verificado en `src/datos/turnstile.ts`: si falta la clave secreta, hoy **deja pasar todo**.
- [ ] **Métricas con Google Analytics (13/11/2026): código de la 1.ª etapa (páginas públicas) escrito y probado en local, SIN PUBLICAR.** ID `G-6R0318B569`. Falta de Juan: desactivar «Cambios de página basados en eventos del historial» en Google Analytics, cargar `NEXT_PUBLIC_GA_ID` en Vercel, publicar y probar en «Tiempo real» (guía: `docs/guia_google_analytics.md`). 2.ª etapa: cuentas con sesión (panel del alumno y comunidad). Después: apagar `/api/medir` y Vercel Analytics, con OK de Juan. Antes, configurar todo para que el seguimiento salga del navegador del visitante hacia Google, no por `/api/medir` de Vercel. Antes de construir, ver en `docs/plan_bajar_cpu_vercel.md` qué se pierde y qué conviene conservar en la base (alta, mail, pago y membresía).
- [ ] **Google Analytics: lo que falta enlazar (Juan, 13/11/2026: «ver lo que se puede enlazar a Google Analytics que no se haga»; para el futuro, no se hace ahora).** Regla de código ya activa (`medicionSoloGoogle.test.ts`). Candidatos, **a evaluar uno por uno con Juan** (marcado qué es verificado y qué hay que comprobar):
  - **Hecho 13/11:** clics de todo botón con `data-analitica` → evento `clic_boton` (`etiqueta`). **A comprobar:** que aparezca en «Tiempo real» y registrar `etiqueta` como dimensión personalizada en Google.
  - **Eventos de compra reales:** `purchase` cuando se confirma un pago (membresía, cohorte). Ojo: lo confirma el servidor (webhook), no el navegador; opción sin CPU extra: mandarlo desde la página de «gracias» con el monto, o usar el *Measurement Protocol* de Google (suma una llamada del servidor: pesarlo antes).
  - **Registro y alta:** `sign_up` al crear la cuenta; `generate_lead` al dejar el mail (lista de espera, regalo, mini-curso) — hoy solo se cuenta el clic a WhatsApp.
  - **Embudo del mini-curso y del reproductor:** `video_start` / `video_progress` / `video_complete` desde el navegador (hoy lo mide la tubería vieja apagada: `VideoPasoRegalo`, `CierreMinicurso`, `ReproductorGrabacion`).
  - **Áreas con sesión (2.ª etapa):** panel del alumno y comunidad, hoy excluidos a propósito por privacidad (`PREFIJOS_SIN_GOOGLE`). Si se miden: solo eventos agregados, sin mails ni IDs de persona.
  - **Identificar tipo de visitante** (miembro / gratis / sin cuenta) como propiedad de usuario, sin datos personales.
  - **Unir con Meta Pixel / Google Ads / Search Console:** vincular Search Console y, si se hacen anuncios, importar conversiones; el Pixel ya existe.
  - **Reemplazar los widgets viejos** (Métricas, «quiénes se quedaron en cada clase», tarjetas de bienvenida): hoy muestran datos congelados; decidir cuáles se retiran y cuáles se reemplazan por un panel mínimo propio (plan §4).
  - **Pasar a Google lo que hoy guarda `registrarEvento`** en el servidor (mails abiertos, seguridad): decidir qué es negocio (queda en la base) y qué es medición (se va a Google).
  - **Banner de cookies y Privacidad** deben nombrar a Google Analytics (texto de Juan).
- [ ] **Vivos y calendario de la comunidad (13/11/2026):** hecho (archivo con acceso Gratis/Membresía, «Agregar a mi calendario», Vivos desde el archivo; migración 0116 corrida y push hecho). Falta probar Importar real y que el video de Drive se vea embebido.
- [ ] **Informe para Claude (Métricas):** construido el 30/10/2026 (botón arriba de Métricas, junto al período). Falta que Juan lo pruebe con datos reales, lo pegue en un chat y diga qué le falta o sobra.
- [ ] **En pausa (decisión de Juan, 13/11/2026):** las **cohortes** (costó venderlas por internet; el enfoque ahora es membresía y clases 1 a 1), lo que cuelga de ellas (mails de cohorte con `{{link_inscripcion}}` fijo al EGC, lista de espera, Ritmos) y los **mails automáticos** (todavía no se configuran). No se borran: cuando se retomen, el detalle está en la bitácora y en `plan_mails_automaticos.md`.
- [ ] **Sobre Juan con videos** (26/10/2026): publicado. Falta que Juan cargue sus videos en Contenido web → Sobre Juan y decida el título de la sección (hoy «Videos», como el Centro).
- [ ] **Web de rutas y subrutas, mapa y landings** (25 y 26/10/2026): publicado; migraciones 0091 a 0093 corridas y precios de Armonía cargados. Falta que Juan: (1) pruebe en el **celular** el mapa (dos dedos acercan, un dedo recorre) y las landings; (2) elija el **nivel** de cada ruta y subruta (sus Datos) y el de EGC y Ritmos (Configuración → Productos): sin elegir, no se muestra; (3) borre las rutas de plantilla `[seed]` con «Borrar definitivamente» y apague `acceso_libre`; (4) pruebe con una **cuenta de prueba**: el reproductor sin compra (candado + «Comprar»), completar clase, el PDF, dejar una duda (llega a Mensajes) y la compra en **modo prueba** de Mercado Pago, para pasar a «Real» después; (5) pruebe la pestaña **Personas** de una ruta (sumar a alguien por mail y quitar acceso); (6) cargue la subruta de Armonía con «Crear una subruta con lo que ya tiene la ruta» y los textos de su landing. **Decisiones de Juan:** Meta para las compras de rutas, la marca de escalera 💡 para rutas y subrutas, si el admin ve rutas ocultas en la landing, y si los heros de EGC y Ritmos también llevan video (no se tocaron). **Esperan su ok, no se hicieron:** buscador global y «¿Por dónde empiezo?».
- [ ] **Medir el camino completo** (de que llega a que compra, dónde se pierde la gente): plan original en `../ARCHIVO/JNGUITARRA_V2/docs/plan_camino.md` (solo una idea, nada construido). Es lo que se desarrolla primero.
- [ ] **Plan EdTech (implementado el 24/10/2026):** queda probar un cobro a mano y el enlace de Google Calendar (`../ARCHIVO/JNGUITARRA_V2/docs/plan_obra_edtech.md`).
- [ ] **Campanita del admin y espacio «Destacado» (25/10/2026):** hecho. Falta que Juan lo mire con su cuenta: que cada aviso lleve a su pantalla, que abrir la campanita baje el número y que tocar uno lo deje leído, y el «Destacado» con una cuenta de alumno. Si algún aviso molesta, se saca.
- [ ] **Avisar la cohorte de Ritmos** en redes y WhatsApp (si no se hizo) y el contenido de la sección D.
- [ ] **Material extra:** grabar y cargar los videos de rasgueo de chacarera y zamba (Cohortes → Ritmos → Contenido → «Material extra»).
- [ ] **DNS, política del DMARC:** quedó `p=quarantine`; Juan no pudo editarlo en Porkbun. Cambiar a `p=none` o verificar que pase.
- [ ] **Resend:** confirmar con un mail real que el seguimiento de clics llega (`email.clicked` → `mails_eventos`).
- [ ] **Mails, 2.ª y 3.ª tanda** (`../ARCHIVO/JNGUITARRA_V2/docs/auditoria_mails.md`): campañas guardadas (duplicar, plantillas), cola para envíos grandes con reintento, reporte por campaña; después editor visual, segmentos guardados y por comportamiento, programar envíos y exclusión automática de compradores.
- [ ] **Bandeja de avisos, ideas:** programar un aviso, retirarlo desde la pantalla, audiencias más finas, mail de rescate con pantalla propia (el código está, sin pantalla). Ver `docs/bandeja_avisos.md`.
- [ ] **Auditorías móviles del 15/10** (`../ARCHIVO/JNGUITARRA_V2/docs/auditoria_movilopencode.md` y `auditoria_movilcopilot.md`, solo diagnóstico): hay un desborde conocido en `/regalo` y controles táctiles chicos. El 26/10 se revisó el mapa y las landings en celular; falta confirmar qué hallazgos de esas auditorías siguen vigentes en el resto del sitio.
- [ ] **Ideas sin empezar:** el escalón entre el Libro y el EGC (lo cubre la ruta Armonía; `../ARCHIVO/JNGUITARRA_V2/docs/plan_escalon_armonia.md`) y la biblioteca de recursos gratuitos (la cubrió `/centro`; `../ARCHIVO/JNGUITARRA_V2/docs/plan_biblioteca_recursos_gratuitos.md`). Retomarlas solo si Juan lo pide.
- [ ] Copy de «Clases 1 a 1» en `contenido/ofertas-panel.ts`: es un borrador; el texto de venta es de Juan.

## B. Probar con sesión (no se pudo ver funcionando el 18/10)

Todo esto compila y tiene pruebas de lógica, pero se probó solo lo que se puede sin entrar al panel. Probar con la cuenta de Juan (y una cuenta de prueba para lo de alumno):

- [ ] **Marketing → Envíos** (está en la barra): elegir «Regalo (mini-curso)»; filtrar «Les falta algún mail», «Ya recibieron el mail 3», «Todavía NO recibió» una promoción; «Copiar» y «Escribirles a N» (los lleva a Redactar). Probar también una lista de espera.
- [ ] **Cohorte → Lista de espera:** sin editor de mails, solo la tabla y el formulario para anotar; el aviso lleva a Marketing → Envíos.
- [ ] **Métricas en «últimos 7 / 30 días» (19/10):** abrir las 4 pestañas por pregunta y las de producto; los números, rankings y gráficos tienen que mostrar la ventana móvil (no cero un lunes). Las pantallas ya personalizadas no reciben solos los widgets de fábrica nuevos: «Restaurar» donde se quiera. Cotejar contra la base un número de cada tipo (mails nuevos del último mes, ventas del EGC y de Ritmos por separado).
- [ ] **Métricas:** el semáforo del mini-curso ya está en Regalo (agregado a mano); sumar «Quién dejó su mail, por puerta» donde convenga (se agrega con «Agregar widget», grupo «Gente nueva»). Las pantallas que Juan ya personalizó **no reciben solas** los widgets nuevos de fábrica.
- [ ] **Formulario de alta sin teléfono** (`/inscripcion/completar` y `/onboarding`): inscribirse con un mail propio y completar sin nombre ni teléfono. Tiene que entrar al panel, no volver a mostrar el formulario y mandar **un solo** mail «Acceso a tu curso». *(Área crítica: flujo de cohorte.)*
- [ ] **Restablecer contraseña con una cuenta de alumno:** tiene que terminar en `/dashboard` (o en su cohorte), no en `/mi-cuenta`. *(Área crítica: login.)* Las pantallas «Revisá tu mail» (registro y recuperar) en un celular.
- [ ] **Nuevo del 19/10 (Juan lo revisa a ojo):** cajón de avisos, «Mi progreso» (Personalizar y que se acuerde el orden), «Mis compras» (sin compras no figura nada; con libro, cohorte y 1 a 1), `/comunidad/admin/metricas`, mail «Enviar por mail» en anuncios, que la `0058` esté corrida (widget de juegos).
- [ ] **Celular real:** la landing de Ritmos (barra fija «Inscribirme», el abanico deslizable) y el bombo en un iPhone, con y sin modo silencio; que el audio se corte al salir de la página.

## C. Decisiones de Juan

- [ ] **«Próxima clase» en Hoy:** hoy quedó (arriba del tablero). ¿Se saca también?
- [ ] **Etiqueta de las tarjetas «Venta nueva»:** cualquier venta de cohorte se rotula «EGC» (no existe la etiqueta de Ritmos). ¿Se agrega «Ritmos» a las etiquetas?
- [ ] **Texto de «hay lugar»:** el editor de aviso de cupo se borró de la cohorte (con su texto armado). ¿Se deja ese texto como plantilla en Redactar?
- [ ] **Mails en borrador** (3 de lanzamiento, 2 recordatorios de pago, 1 de reconfirmación): ¿se usan o se archivan?
- [ ] Decisiones abiertas de `ARCHIVO/JNGUITARRA_V2/docs/paneladmincambios.md` §5: umbrales de los pendientes, suscripción por rutas, moneda de ingresos, umbral de «alumno activo», marca «círculo», **meta semanal de mails nuevos** (con 4 semanas de datos limpios; las cuentas sin medir cargadas: verificar).
- [ ] Copy de la web que Juan debe revisar: `PlanesSection.tsx` y `PlanesView.tsx` dicen «Las herramientas de siempre, sin cuenta» (ya no es cierto desde el 12/10).

## D. Contenido de Juan para Ritmos (la landing sale igual sin esto)

- [x] **Video de presentación:** el ID de Bunny va en `VIDEO_LANDING_RITMOSFOLK` (`src/contenido/video-landing.ts`) (21/10/2026). Sección debajo del hero, con portada nueva.
- [ ] **Video de YouTube del ejercicio de chacarera:** `YOUTUBE_EJERCICIO_CHACARERA` existe pero **todavía no hay un componente que lo use**; armarlo cuando haya video.
- [ ] **Testimonios** (en video y en capturas): `TESTIMONIOS_VIDEO_RITMOSFOLK` y `TESTIMONIOS_TEXTO_RITMOSFOLK`; las secciones aparecen solas.
- [ ] **Garantía o compromiso:** `RITMOSFOLK_GARANTIA` (hoy vacía = no se muestra).
- [ ] **Reescribir el copy borrador** de la landing (`src/contenido/ritmosfolk-landing.ts`) y el de la tarjeta de la home (`src/contenido/aprende-guitarra.ts`).
- [ ] **Foto para la imagen de compartir** (hoy es solo texto: `opengraph-image.tsx`).
- [ ] Fases 2 a 6 de `ARCHIVO/JNGUITARRA_V2/docs/plan_folk.md` (muro de videos de alumnos, subida a Bunny, objetivos, notificaciones, curaduría): **no empezadas y no se prometen en la landing**.

## E. Deuda técnica

- [ ] **Otros cálculos de «día» con la hora del servidor.** El 18/10 se arregló Métricas (`dominio/analitica/horaArgentina.ts`); no se revisó el resto (recordatorios, cron, «Hoy» del resumen, «Próxima clase», exportes). Vercel está en UTC (3 h adelantado): buscar `setHours`, `getDay`, `new Date('…T00:00:00')` fuera de Métricas.
- [ ] **Widgets nuevos en pantallas ya personalizadas:** hoy no aparecen solos (la pantalla guardada manda). Evaluar un mecanismo de «novedades de fábrica» o dejar la nota en la bitácora cada vez que se sume un widget.
- [ ] **Tarjetas automáticas «eliminadas»:** se archivan poniéndoles `actualizado_en` en el año 2000 (para que no se vuelvan a crear). Si crecen, evaluar una columna `archivada` (migración).
- [ ] **`lista_espera_cohorte.cupo_avisado_en`** quedó sin uso (nada la escribe ni la lee). Dejarla o borrarla en una migración.
- [ ] **Marketing → Envíos:** «Mis mails» agrupa por asunto tal como salió (si el asunto lleva el nombre de cada persona, cada uno cuenta como un mail distinto); tope de 5.000 personas por lista y de 40 mails para elegir. Sin la migración 0055 no hay registro.
- [ ] **Métricas, revisar con datos reales:** Resumen → «Pagos» (pantalla guardada en Configuración) cuenta todas las cohortes juntas (el camino del producto y el widget Ventas ya están separados por producto desde el 19/10); el conteo de lista de espera del Resumen es general; **guardar el monto real** de cada venta (hoy el widget Ventas multiplica pagos × precio actual de la cohorte, así que los ingresos son aproximados). *Juan: cuando haya más ventas.*; conciliar con las consultas de solo lectura de `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_metricasclaude.md` §4.
- [ ] **Compras con id distinto al esperado:** el reparador de productos cubre Ritmos y EGC (`OTROS_IDS` en `dominio/cohortes/cursos.ts`). Un curso nuevo con pago necesita una entrada en `CURSOS` **y** su landing; hoy el formulario de Productos no deja elegir el id (sale del nombre).

## F. Backlog con su propio documento

| Qué | Dónde | Estado |
|---|---|---|
| Limpieza de la web (sacar «Seguimiento completo» y los espacios de Drive, Legales y Accesos rápidos solo en Configuración, «Guardado para después») | `ARCHIVO/JNGUITARRA_V2/docs/paneladmincambios.md` §0 «Limpieza de la web» | Sin verificar qué se hizo; revisar con inventario antes de borrar |
| Reordenamiento de la home y el menú | `../ARCHIVO/JNGUITARRA_V2/docs/reordenamiento-web-jnguitarra.md` (7/10) | Parte hecha; revisar qué secciones faltan |
| Comunidad: moderación (Fase 2, migración 0049), actividades y entregas | `ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md`, `docs/comunidad/`, `docs/mas-adelante/comunidad-fases-2-a-5-pantallas.md` | Fase 1 abierta; Fase 2 cuando Juan lo pida |
| Machete Modal: F2 (migración 0046) y F2b (mástil de escalas) | `ARCHIVO/JNGUITARRA_V2/docs/plan_machetemodal.md` | Abierto |
| Sistema de microentregas / misión por cohorte | `docs/mas-adelante/plan panel usuario entrega mision.md`, `docs/mas-adelante/sistema_microentregas_cohortes_revisar.md` | Idea, sin empezar |
| Skill de teoría / importación de temas | `docs/mas-adelante/plan_skillteoria.md` | Idea, sin diseño |
| Backlog general (operación, seguridad, calidad) | `../ARCHIVO/JNGUITARRA_V2/docs/plan_mejora.md` | **Cerrado por decisión de Juan (26/10/2026)**: archivado, sin migrar sus casillas |

---

### Qué se archivó el 18/10/2026
- `ARCHIVO/JNGUITARRA_V2/docs/archivo/`: `auditoria_metricas`, `auditoria_metricasop`, `plan_metricasclaude`, `PLAN_REDISENO_PANEL_ADMIN`, `IDEAS_VISUALIZACION_METRICAS`, `plan_embudo`, `pruebas_embudo` y la bitácora del 1 al 15/10 (`bitacora-2026-10.md`).
- `docs/mas-adelante/`: `sistema_microentregas_cohortes_revisar`, `plan_skillteoria`.
- Todas las rutas que citaban esos documentos (comentarios del código y otros `.md`) se actualizaron al nuevo lugar.

### Qué se archivó el 26/10/2026
- Todo lo cerrado se movió a `../ARCHIVO/JNGUITARRA_V2/` (planes ya implementados, guías, auditorías, prototipos, `refes`, `TUTORIALES`, `apps-script`, `ARCHIVO/JNGUITARRA_V2/docs/archivo/` completo). El detalle está en `ARCHIVO/LEEME.md` y en `docs/bitacora.md`.

## Panel, Tutoriales, Canciones, test y Contenido web (09/12/2026, sin push)
Retomar en `docs/plan_construccion_panel_test_tutoriales.md` §17: correr 0127→0137 (no 0036/0107/0113), probar en pantalla, push; publicar el test cuando Juan pase sus correcciones; Rutas y módulos con fila replegable; Recorrido pendiente de revisión; definir carga de Desafíos.
