# Plan: Membresía (Club del Rasgueo + Armonía)

**Escrito el 04/11/2026**, a pedido de Juan, para ajustar detalles antes de construir. **No se construyó nada todavía.** Absorbe el lado Argentina del plan de pasarela internacional, hoy archivado (los extranjeros quedan para la etapa 2). Lo marcado **«a verificar»** no está confirmado contra la documentación oficial de Mercado Pago y se valida antes de escribir código.

## 1. Qué se quiere (decisiones de Juan)

- **Una sola membresía mensual, igual para todos.** Incluye: vivos, cursos, rutas, una sección exclusiva de la comunidad, acompañamiento personalizado, clases grupales y materiales. Se pueden sumar cosas más adelante.
- **Dos puertas de entrada a la misma membresía:** el **Club del Rasgueo** (camino del regalo/curso de chacarera «La Flor Azul») y **Armonía** (camino de las Tríadas). A nivel cobro e infraestructura es lo mismo; lo único distinto es la oferta que se muestra y que el sistema detecte **qué puerta convierte más**.
- **Cobro solo por Mercado Pago, solo Argentina.** Extranjeros: más adelante (a evaluar).
- **Débito automático mensual**, con la prueba gratis nativa de Mercado Pago.
- **Precio:** arranca en **$ 15.000 por mes**. Lo carga Juan y se actualiza solo en todos los lugares donde aparezca.
- **Prueba gratis de unos 15 días** para personas nuevas (alcanza para 2 o 3 vivos) y después deciden.
- **Calendario:** todo gratis hasta fin de año, con un mail de Juan a la base actual. Después, lo que hoy es gratis queda bloqueado y se accede con **membresía** o **comprando las rutas** (que Juan sube pronto).
- **Cuentas gratis (desde la fecha de corte):** solo pueden escribir en **una** sección de la comunidad y **no ven los vivos**.
- **Invitación en los últimos videos de los cursos:** más vistosa, que se entienda que es membresía y que ya hay que pagar. Va solo en las tarjetas de fin de curso y de aviso de pago, no en más lugares.
- **Mi panel (hoy «Mi progreso») es la primera pantalla de todos al entrar**, con un muro tipo red social (anuncios, actividad, lo de la campanita) más su progreso, juegos y cursos gratis. Para quien compra la membresía el muro ofrece más cosas.
- **Combo «Libro + Membresía el primer mes»:** **segunda etapa** (el libro se cobra en Tiendup y la membresía en Mercado Pago).
- **Mi panel primero para todos** cambia la regla del 21/09 de que quien tiene cohorte entra directo a su cohorte. La cohorte pasa a ser un acceso destacado dentro de Mi panel.

### Supuestos a confirmar por Juan

1. «Gratis hasta fin de año» = hasta el **31/12/2026** todo sigue abierto, incluidos los vivos. Las restricciones (gratis escribe en una sola sección, sin vivos) rigen **desde la fecha de corte**, que se carga en el panel.
2. Quienes ya compraron la suscripción de 30 días: ¿pasan a la membresía nueva al vencer, o se respetan sus 30 días y después se les ofrece la nueva?
3. Si el precio cambia, los suscriptores que ya están pagando **conservan el monto anterior**: en Mercado Pago el monto queda fijado en cada suscripción. Actualizarlos exige un proceso aparte. ¿Alcanza con que el cambio rija para altas nuevas?
4. Las cohortes en vivo (EGC, Ritmos) y las clases 1 a 1 quedan **fuera** de la membresía. ¿Se confirma?
5. Qué son exactamente «acompañamiento personalizado» y «clases grupales»: hoy no existe nada de eso en la plataforma. Para el lanzamiento se sugiere ofrecerlos como parte de los vivos y decidir la forma más adelante.

### Ajuste del modelo (04/11/2026, mismo día, pedido de Juan) — MANDA SOBRE LO ANTERIOR

El MVP queda así. Donde choca con las secciones de abajo (débito automático, prueba con Mercado Pago), **manda este bloque**:

1. **Cuenta nueva = 15 días de prueba «como si fuera suscripción», sin tarjeta.** La prueba la cuenta la plataforma (desde que se creó la cuenta), no Mercado Pago. Pasados los 15 días, lo de membresía se bloquea hasta que pague.
2. **Cobro = débito automático de Mercado Pago, desde ya** (decisión final de Juan, 04/11/2026; reemplaza la idea del pago de 30 días con recordatorio). Lo cobra Mercado Pago cada mes, el mismo día, como cualquier suscripción; nosotros re-consultamos y reflejamos. Hecho: ver «Estado de construcción» y `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md`.
3. **Cuentas que ya existen = «socios fundadores».** Reciben un aviso. Hasta la **fecha de corte (1 de enero)** siguen con vivos y la sección de miembros abiertos; desde esa fecha esos sectores pasan a membresía. Prioridad y un **descuento el primer mes** (precio de fundador, editable).
4. **Qué se bloquea desde la fecha de corte:** rutas, vivos y la **sección nueva de la comunidad para suscriptores**. Los cursos gratis se van bloqueando de a uno con el interruptor `acceso_libre` de cada ruta (ya existe). Mientras tanto Juan sigue probando con gente nueva que pasa por la prueba y paga.
5. **Un interruptor general** («Membresía activa») y las fechas se cargan en el panel. Apagado, la web se comporta **exactamente como hoy**.
6. **Supuesto (a confirmar):** durante la prueba, la persona nueva accede a rutas, vivos y sección de miembros; los fundadores, hasta el corte, a vivos y sección de miembros (**no** a las rutas de pago, para no regalar lo que se va a vender).
7. **Tutorial de Mercado Pago:** se escribe cuando llegue el momento de abrir la venta (modo «Real»).
8. **Todo botón, link y pieza nueva lleva su etiqueta de Métricas**, con su caso en `supabase/pruebas_metricas.sql`.
9. La landing del Club se ajusta lo mejor posible; **las fotos y los textos finales los pone Juan**.

### Modelo SIMPLIFICADO (09/11/2026, pedido de Juan) — manda sobre todo lo de abajo

Se sacaron las cuentas «fundadoras», el «lanzamiento» y la «prueba para cuentas existentes». Ahora es igual para cuentas viejas y nuevas. El panel (Contenido web → Mapa de cursos → Membresía) tiene el interruptor y **cuatro campos**:

| Campo | Qué hace |
|---|---|
| Días de prueba | Quien crea una cuenta tiene todo abierto (rutas incluidas) esos días, desde que la crea |
| Vivos y comunidad abiertos para todos hasta | Hasta esa fecha todas las cuentas tienen vivos y comunidad; después, quien no paga los pierde. Vacío: no se cierran nunca |
| Oferta del primer mes (precio) | Precio del primer mes para quien se suscriba por primera vez |
| La oferta vale hasta | Fecha límite (incluye ese día entero). Vacío: sin límite |

Estados (`dominio/membresia/membresia.ts`): `miembro` (pagó, todo) · `prueba` (todo) · `gracia` (antes de la fecha: vivos y comunidad, sin rutas; antes se llamaba `fundador`) · `gratis` (bloqueado) · `abierto` (interruptor apagado) · `admin`. Las rutas se venden aparte (Ruta única) y no dependen de la membresía. Lo guardado con el modelo anterior (`lanzamiento`, `pruebaExistentesDesde`, `diasPruebaExistentes`) se ignora; el precio de la oferta se sigue guardando en `precioFundadorArs` (nombre viejo, a propósito). Los mails automáticos conservan sus claves (`fundador_1`, `{precio_fundador}`, `{fecha_corte}`) pero sus textos ya no hablan de «socios fundadores». No hay «modo prueba» propio de la membresía: se prende y listo.

### Estado de construcción (al 04/11/2026)

**Todo está apagado de fábrica:** con el interruptor de la membresía apagado, la web se comporta como antes. Tipos, lint y 2132 tests en verde. Lo que sigue es qué hay, qué falta y qué le toca a Juan.

**Hecho**

| Qué | Dónde está |
|---|---|
| Reglas: prueba de 15 días, socios fundadores, fecha de corte, precio de fundador, puertas | `dominio/membresia/membresia.ts` |
| Interruptor, fechas, precio de fundador y precio mensual | Contenido web → Mapa de cursos → Membresía (`componentesmapa/editor2/ConfigMembresia.tsx`) |
| Acceso: la prueba abre rutas «como suscripción»; vivos y calendario cerrados a quien no es miembro; espacio de comunidad «Miembros» | `datos/mapa/acceso.ts`, `dominio/comunidad/permisos.ts`, migración 0111 |
| **Cobro: débito automático de Mercado Pago** (lo cobra Mercado Pago cada mes; nosotros re-consultamos). Cancelar conserva lo pagado. Precio de fundador el primer mes | `datos/suscripcionesMp.ts` 🔒, `datos/mercadopago.ts`, migración 0112, webhook, cron `/api/cron/suscripciones` |
| **Tres landings clon** (`/membresia`, `/club-del-rasgueo`, `/armonia`): misma pasarela de pago, ninguna lleva a otra | `componentesmapa/membresia/LandingMembresia.tsx`, `contenido/membresia.ts` (borrador de Juan) |
| Botón «Comunidad» del menú: a la landing si no tiene la membresía, a la comunidad si sí | `ui/Header.tsx`, `dominio/membresia → destinoComunidad` |
| «Lo próximo» al terminar un curso: lleva a la membresía (los cursos que apuntaban al Club la toman solos); todas las invitaciones a pantalla completa | `componentesmapa/curso/CartelSiguiente.tsx`, `datos/mapa/siguientePaso.ts` |
| «Mi progreso» → **«Mi panel»**, con el widget **«Anuncios»** (muro) primero y visible para todos | `componentesmapa/dashboard/MuroAnuncios.tsx`, `datos/comunidadMuro.ts` |
| Métricas: **«Qué puerta vende más la membresía»**, solo ventas con recorrido | `datos/widgetsPuertasMembresia.ts`, `dominio/analitica/puertasMembresia.ts` |
| Mails de miembro **en borrador**: «Tu prueba termina pronto» y «Se acerca la fecha de corte» | migración 0113, `datos/motorAutomatizaciones.ts` |
| Orden de los cinco sistemas de venta, textos corregidos, «Modo prueba» fuera de las ventas reales | `docs/sistemas-de-venta.md` |

**Dato de Juan (09/11/2026):** en la última apertura de una cohorte, **2 personas pagaron por Mercado Pago** y todo anduvo bien. Eso confirma el cobro de **pago único** (Checkout Pro + webhook de pagos). **No** confirma el débito automático de la membresía (suscripción `preapproval`), que es otra parte de la API y sigue sin probarse en real.

**Falta**
1. **Comprobar el cobro con una compra de prueba** (hay tres datos de la API de Mercado Pago que no se pudieron verificar sin una cuenta real): `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md`. **No abrir «Modo real» antes.**
2. **El aviso a la base** (fecha de corte, socios fundadores): lo escribe y lo manda Juan desde Marketing → Redactar.
3. **Bienvenida a la membresía editable:** al pagar sale hoy el mail de compra genérico. Hacerla editable toca el flujo de cobro.
4. La invitación de fin de curso y la membresía en las **tarjetas de aviso de pago**.
5. **Tutorial/Etapa 2:** extranjeros (a evaluar), combo Libro + Membresía.
6. Pendientes del orden de los sistemas (idempotencia de `pedidosConfirmar`, tests de `acceso.ts`, cohortes sin vencimiento): ver `docs/sistemas-de-venta.md`.

**Pasos de Juan, en orden**
1. ✅ **Hecho por Juan (09/11/2026):** las migraciones `0111`, `0112` y `0113` ya están corridas. (Original: correrlas en el SQL Editor y `supabase/verificar_migraciones.sql`.)
2. Correr `supabase/pruebas_metricas.sql` (tiene que terminar en «PRUEBAS OK: los 10 casos»).
3. ✅ **Hecho por Juan (09/11/2026):** «Planes y suscripciones» ya está tildado en los Webhooks de Mercado Pago.
4. Cargar el precio y, si quiere, el precio de fundador y las fechas. Crear un espacio «Miembros» **oculto** en la comunidad.
5. Prender la membresía con un lanzamiento futuro y probar con una cuenta nueva y con una vieja.
6. La compra de prueba con el checklist del tutorial. Recién ahí, «Modo real».
7. Revisar y cargar el material de las landings (`contenido/membresia.ts`: video, testimonios, fotos, textos) y los dos mails en borrador (Marketing → Mails), y prenderlos cuando quiera.

> Las secciones de abajo conservan el razonamiento original (auditoría inicial, fases, riesgos). Donde chocan con este bloque o con el «Ajuste del modelo», **mandan estos dos**: por ejemplo, el cobro quedó como débito automático desde ya y no como pago de 30 días.

## 2. Dónde estábamos antes de construir (auditado el 04/11/2026)

| Paso del recorrido | Hoy |
|---|---|
| **Descubrimiento** | Parcial. El mecanismo «Lo próximo» (`siguiente_paso`) ya puede mandar al Club al terminar un curso, pero la invitación es una franja chica y la landing `/club-del-rasgueo` dice «Próximamente» y solo junta mails. |
| **Entrada** | No existe como membresía. La «suscripción» es un pago único que da 30 días (`DIAS_SUSCRIPCION`), sin cobro recurrente. `/suscripcion` redirige al mapa; `/comprar/suscripcion` existe pero sin activar. |
| **Primeros pasos** | Parcial. Hay tarjeta de bienvenida para cuentas gratis y el mail de bienvenida de la cuenta (encendido). Nada para el miembro: **falta la bienvenida de membresía**. |
| **Rutina** | Parcial. Hay calendario de la comunidad, Vivos grabados y Desafíos. Falta definir el vivo semanal fijo. |
| **Retención** | No existe. Sin cobro recurrente no hay baja ni renovación; los avisos de vencimiento están propuestos, no construidos. |

**Acceso hoy:** quien tiene suscripción activa entra a todas las rutas y subrutas y escribe en los espacios de ruta de la comunidad. Los **Vivos los ve cualquier cuenta** con la comunidad abierta (`/comunidad/vivos` solo exige sesión). No hay sección exclusiva de miembros ni fecha de corte para el acceso libre (`acceso_libre` es un interruptor por ruta).

### Revisión del mail de bienvenida de la cuenta

Verificado leyendo el código. El contenido real del mail y el estado del interruptor viven en la base y no se pudieron ver.

- **Llega a:** cuentas creadas en los últimos 3 días (`VENTANA_RECIENTE_DIAS`). Las cuentas viejas **nunca** lo reciben por esta vía; para ellas sirve Marketing → Redactar.
- **Cuándo sale:** el cron corre una vez al día (13:00 UTC = 10:00 en Argentina). Quien se registra después de esa hora espera casi 24 h.
- **Una sola vez por persona** (clave única por contacto). Un envío cancelado (vencido o sin consentimiento) no se reintenta.
- **Consentimiento:** cuenta como «novedades»: no llega a quien eligió «solo avisos de cohortes». Decidir si es lo que se quiere para una bienvenida.
- **Variables:** funcionan `nombre`, `link_preferencias`, `link_descuento`, `link_inscripcion`, `link_libro`; la ayuda del editor (`contenido/ayudaMails.ts`) lista menos. No hay variable para el link a la comunidad ni al panel: van como link fijo.
- **Medición:** el widget «Mails automáticos que salieron» cuenta cuántos salieron; no mide aperturas ni clics de este mail.
- **Para comprobar que anda:** crear una cuenta de prueba y mirar el historial de Marketing y la ficha de la persona al día siguiente del cron.

## 3. Primera semana del miembro (propuesta)

Lo que más predice que alguien se quede es que **haga algo en la primera semana**. Propuesta, para que Juan ajuste:

- **Día 1:** entra a *Mi panel*, se presenta en la sección de miembros (una tarea de 1 minuto) y ve cuándo es el próximo vivo.
- **Días 2-3:** mira la primera clase de su puerta (Club: rasgueo base; Armonía: tríadas) y sube un video corto al Desafío de la semana.
- **Días 4-7:** asiste al primer vivo y hace una pregunta.
- **Meta medible:** 3 acciones en 7 días (presentación, un video o ejercicio, un vivo). Quien no llega a 2 recibe un mail y un aviso en el muro.

**Rutina que hace volver:** un vivo semanal en horario fijo (domingo o una tarde, lo define Juan cuando esté todo armado), un Desafío semanal y una pregunta fija en la sección de miembros.

## 4. Fases de construcción

Orden recomendado: documento y decisiones → 1 y 2 sin abrir al público → 3 → 4 y 5 → 6 → 7 → salida. La fase 6 (muro) puede ir en paralelo con la 2. **El mail con la fecha de corte sale antes de bloquear nada.**

### Fase 1 — Cimientos y precio único
Migración `0111` (la próxima libre; se suma a `MIGRACIONES_CONOCIDAS` en `src/dominio/sistema/estado.ts`, a su test y a `supabase/verificar_migraciones.sql`).
- **Precio editable en un solo lugar:** se reutiliza `precios_venta` con clave `suscripcion` (`src/dominio/ventas/precios.ts`, `src/datos/productoVenta.ts`, editor `PanelSuscripcion.tsx` y `PrecioAcceso.tsx` en Contenido web → Mapa de cursos). Todo lugar que muestre precio lo lee de ahí, y el monto de la suscripción en Mercado Pago también.
- **Fecha de corte global:** se guarda en `admin_preferencias` (evita columnas nuevas en `routes`) y se evalúa en `src/datos/mapa/curso.ts`, `src/datos/mapa/acceso.ts` y donde se usa `acceso_libre` (`centroPublico.ts`, `menuCursos.ts`, `cursosGratisProductos.ts`). No hace falta ningún cron: se compara con la fecha en cada lectura.

### Fase 2 — Cobro recurrente con Mercado Pago (área crítica)
Seguir `docs/reglas/areas-criticas.md` e `integraciones.md`: tests `mercadopago.test.ts`, `webhooks/mercadopago/route.test.ts` y `pedidosConfirmar.test.ts`, entrada en esta bitácora y segunda lectura humana.
- **`src/datos/mercadopago.ts`:** crear, consultar y cancelar una suscripción (`preapproval`) mensual en ARS con prueba gratis de 15 días. Hoy solo existen `crearPreferencia` y `consultarPago`. **A verificar:** si la cuenta tiene suscripciones habilitadas, tarjetas aceptadas, qué pasa si falla un cobro, nombres exactos de los avisos.
- **Webhook** (`src/app/api/webhooks/mercadopago/route.ts`): hoy ignora todo salvo `payment`. Debe aceptar los avisos de suscripción y de cobro de suscripción, con firma válida, re-consulta del estado real a la API, idempotencia y guardado de todo aviso. El acceso lo da **solo el aviso verificado**, nunca la vuelta del navegador.
- **Base:** `subscriptions` suma `mp_preapproval_id`, `trial_hasta`, `proximo_cobro` y estados `trial` y `past_due`. El acceso sigue decidiéndose por `expires_at`. Cada cobro lo extiende; un cobro fallido da unos días de gracia en vez de cortar de golpe. El acceso de prueba se otorga al autorizarse la suscripción (el día 1 no hay pago aprobado).
- **Cancelar de verdad:** hoy `cancelarSuscripcion` (`src/datos/mapa/publico.ts`) solo cambia la base y no frena el cobro en Mercado Pago. Tiene que llamar a su API. La persona conserva el acceso hasta el fin de lo ya pagado.
- Cada cobro se registra con `registrarVenta()` (`src/datos/ventas.ts`). Se respeta el interruptor «Modo prueba». El flujo de compra es `iniciarCompra` (`src/acciones/compras.ts`).
- **Pruebas** (sandbox y una compra real mínima antes de abrir): alta con prueba, primer cobro, renovación, cobro rechazado, baja con acceso hasta fin de período, aviso repetido (no duplica), firma inválida, aviso fuera de orden, una persona con dos suscripciones (no se cobra dos veces).
- **Previo de Juan:** que su cuenta de Mercado Pago tenga habilitadas las suscripciones.

### Fase 3 — Acceso por tipo de cuenta
- **Vivos solo para miembros** (y quien está en prueba): `src/app/(plataforma)/comunidad/vivos/page.tsx` y `leerVivos()` (`src/datos/calendario/lecturaVivos.ts`). La comprobación va **antes** de firmar el link del video. Revisar también `VentanaEvento.tsx`, `avisoClaseGrabada.ts` y `src/acciones/vivos.ts` para que no se filtre por otro camino. En `MenuComunidad.tsx` el enlace «Vivos» se muestra con candado.
- **Sección exclusiva de miembros:** hoy no existe. Se agrega un tipo de espacio `miembros` (`TIPOS_ESPACIO` en `src/dominio/comunidad/tipos.ts`, el `check` en la migración y el `switch` de `src/dominio/comunidad/permisos.ts`, que es el único punto de decisión). Una sola sección queda abierta a escribir para cuentas gratis. Se suman los casos a `docs/comunidad/pruebas.md` y `acceso-y-permisos.md`.
- Durante la prueba gratis, `trial` cuenta como miembro.

### Fase 4 — Ofertas y puertas de entrada
- **Tarjeta vistosa de membresía** con precio dinámico (componente nuevo en `src/ui/`, reutilizando `TarjetaPrecio.tsx`). Reemplaza la invitación tímida de `CartelSiguiente.tsx` («Lo próximo», `src/dominio/mapa/siguientePaso.ts`) y `CtaComunidad.tsx` al terminar el último video. Nuevo destino `membresia` en `DestinoTipo` y `hrefDeDestino`, con la puerta (club o armonía) como dato.
- **Páginas:** `/suscripcion` deja de redirigir al mapa, detrás de un interruptor. La landing `src/contenido/club-rasgueo-landing.ts` pasa de «Próximamente» a la oferta real, y se arma la puerta de Armonía/Tríadas. **El copy de venta lo escribe Juan**; en el código queda como borrador.
- Etiquetas de clic nuevas, literales (`ETIQUETAS_CRITICAS`), con su caso en `supabase/pruebas_metricas.sql`.

### Fase 5 — Mails del miembro (copy de Juan)
- Nuevas automatizaciones, apagadas por defecto (`src/dominio/marketing/automatizaciones.ts`): **bienvenida de membresía** (hoy falta), «tu prueba termina pronto», cobro fallido, renovación y primera semana.
- **Mail a la base** con la fecha de corte: Marketing → Redactar, o mensaje al panel (Mail + Panel).
- Arreglos a la bienvenida de cuenta (ver sección 2): variable de link a comunidad/panel, ayuda del editor completa, y decidir el consentimiento.

### Fase 6 — Mi panel y el muro
- **Renombrar «Mi progreso» → «Mi panel»:** `AlumnoShell.tsx` (menú), `EditorBienvenida.tsx`, `dominio/analitica/etiquetasHumanas.ts` (y su test), `eventosUsuarios.ts`, `recorridos.ts`. **No** se renombran las etiquetas históricas `progreso_*` (cortaría el historial). Ojo: `CuentaDashboard.tsx` ya menciona un «Mi panel» que se eliminó el 19/10; revisar que no queden dos cosas con el mismo nombre.
- **`/dashboard`** (`src/app/(plataforma)/dashboard/page.tsx`) lleva siempre a Mi panel; la cohorte se muestra como acceso destacado.
- **Widget «Muro»:** nuevo id en `src/dominio/panel/widgets.ts`, su dibujo en `vistasWidgets.tsx` y su nombre en `etiquetasHumanas.ts`. Feed vertical, estilo celular, con: anuncios de la comunidad (`obtenerMensajes` en `datos/comunidadMensajes.ts`, con tope y permiso por canal), avisos de la campanita (`datos/comunidadAvisos.ts`, `ItemAviso.tsx`), mensajes de Juan (`datos/mapa/mensajesPanelAlumno.ts`), próximo vivo y Desafío. Se reutilizan `AdjuntosMensaje`, `VideoMensaje` y `Avatar` sin traer el chat. Es el primer widget y está visible para todos (los paneles ya guardados lo ocultarían: hay que forzarlo). Para miembros suma bloques exclusivos.
- **Primero un prototipo HTML** (como los de `docs/prototipos/`) para que Juan lo mire antes de codificar.

### Fase 7 — Medición de puerta
- Columna de puerta/origen en `ventas` (migración), llenada en `registrarVenta`.
- Intereses y campañas (`utm`) para Armonía y Tríadas en `src/dominio/marketing/intereses.ts` y `LINKS_MEDIDOS` (`src/dominio/analitica/origen.ts`); hoy solo existe el Club.
- Atribución cruzando `contactos` (fuente y `utm`) con `contacto_visitantes`. Decidir si se atribuye a la **primera** o a la **última** puerta, y documentarlo. Límites: el origen vive en `sessionStorage` y se pierde si la persona vuelve otro día sin `utm`.
- Widget «Qué puerta convierte más» en Métricas, siguiendo `docs/reglas/metricas.md` (catálogo, cuentas propias excluidas, caso en `supabase/pruebas_metricas.sql`, **personas y no porcentajes**).

### Etapa 2 (fuera de este lanzamiento)
Extranjeros (a evaluar), combo Libro + Membresía, y acompañamiento personalizado y clases grupales como productos propios.

## 5. Retención
Se mide cuántos miembros participan por mes y cuántos cancelan (la baja es la métrica que más importa). Avisos: prueba por terminar, cobro fallido y renovación (fase 5). Los miembros inactivos ven un empujón en el muro y reciben un mail. Los números se miran con los widgets existentes de Métricas EdTech: personas con membresía activa, altas, bajas y renovaciones.

## 6. Lo que tiene que hacer Juan

1. Confirmar los supuestos de la sección 1.
2. Habilitar las suscripciones en su cuenta de Mercado Pago.
3. Escribir el copy: tarjeta de membresía, landing del Club y de Armonía, y los mails (bienvenida de membresía, prueba por terminar, cobro fallido, renovación y el mail a la base con la fecha de corte).
4. Definir el vivo semanal (día y hora) y el Desafío de la semana.
5. Subir las rutas y cargar sus precios.
6. Elegir la sección de la comunidad donde las cuentas gratis pueden escribir.

## 7. Riesgos

- **Pagos:** es el cambio más delicado del proyecto. Va detrás de un interruptor, en modo prueba, con tests y una compra real mínima antes de abrir.
- **Bloquear lo gratis** corta el acceso de gente que hoy entra. Por eso el mail a la base sale primero y la fecha de corte es visible y editable.
- **Cambiar la primera pantalla** de quienes tienen cohorte altera un comportamiento que Juan decidió el 21/09. Está confirmado, pero conviene mirarlo con una cuenta de cohorte.
- **Precio fijado en Mercado Pago:** cambiar el precio no actualiza a quienes ya pagan.

## 8. Verificación (cuando se construya)

`npm run typecheck`, `npm run test` (incluye MP, pedidos y etiquetas), pruebas de la fase 2 en el sandbox, `supabase/verificar_migraciones.sql`, y una cuenta gratis contra una cuenta miembro (vivos bloqueados, sección exclusiva, escritura limitada). La revisión visual en el navegador se hace solo al final y con el OK de Juan.
