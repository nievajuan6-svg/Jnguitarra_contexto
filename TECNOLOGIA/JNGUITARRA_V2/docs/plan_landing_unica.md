# Plan: landing única de rutas y puertas de membresía (decisiones de Juan, 09/11/2026)

**Estado (09/11/2026, al final del día): IMPLEMENTADO en el código** (typecheck, 2136 tests y `npm run mapa` en verde; entrada en `docs/bitacora.md`). **Falta de Juan:** mirarlo en el navegador, correr `supabase/mirar_subrutas.sql` y después `supabase/retirar_subrutas.sql`, cargar portadas y textos clave de cada ruta, y subir el curso nuevo. Lo que no se hizo aparece en la sección 6. Prototipo vigente: `docs/prototipos/landing-ruta-unificada-juan.html` (su copia manda; reglas en `docs/prototipos/REGLA_PROTOTIPOS_EDITABLES.md`). Cada punto marcado **a comprobar** no está verificado.

## 1. Decisiones de Juan
1. **Estructura:** Ruta → **Módulo** → clases (videos). Se acaba la subruta como nivel. Lo que hoy se llama «Sección» (tabla `courses`) pasa a llamarse **«Módulo»** en la web (solo las etiquetas que hablan de las secciones de un curso del mapa; no las secciones del menú del admin ni de Configuración).
2. **Nivel por módulo** (Inicial, Intermedio, Avanzado): es solo una etiqueta (`courses.nivel`, ya existe). **Se elimina el candado por nivel:** quien compra la ruta accede a todo.
3. **Subrutas:** nunca se vendieron. Se borran. Hay que cuidar el **progreso** de las personas ya logueadas y los **IDs de video** ya subidos.
4. **`/mapa` queda como está** y se actualiza solo con lo cargado. Al tocar el nodo de una ruta se abre su landing.
5. **Landing de ruta** (`/ruta/[id]`, igual para todas las rutas): portada grande (16:9), mapa fijo de módulos con cantidad de clases, y **dos opciones de compra: Ruta única y Membresía**. Sin video por ahora (el de la primera clase trabaja por sí mismo). La venta de cohortes sí lleva video.
6. **Primera clase de todas las rutas: gratis y sin login.** Las demás clases muestran el título y están bloqueadas; cada una lleva a comprar **directo** (Membresía o Ruta única). Es una prueba para medir cuántos interesados hay. Al terminar la primera clase se vuelve a la landing.
7. **Puertas de la membresía** (todas la misma plantilla, con algunos extras de atractivo para probar cuál convierte más): `/membresia` (general, botón «Comunidad»), `/club-del-rasgueo` (**se mantiene su landing con bombo legüero**) y `/armonia` (puerta con foco en armonía; puede llevar imágenes del Machete Modal). `/armonia` **no es una ruta**.
8. **Armonía:** hoy hay dos rutas distintas, **Armonía Graficada** (la anterior, teórica con gráficos) y **Armonía Aplicada** (la nueva, con canciones). Se complementan y pronto habrá muchas más: el criterio tiene que servir para cualquier ruta.
9. **Cohortes y libro: acceso manual**, sin código. Cohorte → se le da Membresía. Libro → la marca `compro_libro` en Contactos da el espacio de comunidad «libro».
10. **Dar acceso a mano:** en el desplegable que usa Juan se suma **Membresía**, con **duración a elegir**, y **todas las opciones** de acceso. Es solo interno: **sin Mercado Pago**.
11. **Ya hecho por Juan:** migraciones 0111, 0112 y 0113 de la membresía, y el aviso «Planes y suscripciones» de Mercado Pago. (Documentos actualizados.)
12. **Lenguaje:** «Unirme» en todos los botones; Q&A; Ruta única.
13. **Primera clase gratis:** **se abre sola** en toda ruta, nueva o existente (queda por defecto, sin marcar nada ni tocar código). La marca clase por clase (`lessons.abierta`) se usa solo en **cursos gratis** del Centro.
14. **Al crear una ruta nueva se crea su landing**, clon de la plantilla, con la portada ya cargada y los **textos clave editables**. Todo lo demás viene **preestablecido de fábrica** (cómo funciona, panel, comunidad, tabla, preguntas). Es lo que hace hoy y sigue igual: no hay que hacer código por cada ruta.
15. **En `/mapa`,** al tocar una ruta se abre su landing.
17. **Mapa de cursos (`/mapa`):** hoy tiene subrutas en sus nodos. **La subruta pasa a ser el Módulo en ese mapa** y el mapa **no se puede romper**: ver la revisión de la sección 3.2.
18. **Pagos y exterior:** se **reutiliza `/inscripcion`** (`PaginaInscripcion` y `PagoInscripcion`, la pantalla de cobro ya bien armada, que también usan las compras de ruta y membresía) y **se mantiene el apartado de PayPal**. En las landings se sumó «Pago desde el exterior: hablá con Juan» (WhatsApp; el 27/11/2026 ese aviso se sacó de las landings porque lo explica la pantalla de pago) y Juan da el acceso **a mano**, con los accesos manuales de la tarea 7. Para quienes pagan desde el exterior, **recordatorios de renovación manuales**. **La pasarela internacional queda para más adelante**; cuando dos o tres personas empiecen a pagar, Juan contrata un servicio de Tiendup que permita membresías. Con tan poco flujo y público casi todo nacional, por ahora alcanza.
19. **Mapa `/mapa`: los módulos se muestran siempre** (así el mapa se ve grande con lo que hay hoy). Cuando haya muchos más cursos se vuelve a ver.
20. **Menú de arriba: «Comunidad» pasa a llamarse «Miembros».** Sin sesión lleva a la landing de la **Membresía**. Con sesión se abre un **desplegable** con tres links: **Calendario**, **Vivos** y **Comunidad** (el panel general). Es para llegar más cómodo.
21. **Inicio (home):** se suman a las tarjetas **CLUB DEL RASGUEO** y **ARMONÍA EN COMUNIDAD**; la membresía tiene un **sector importante**; y todo lo que hoy dice «Cuenta gratis» **lleva a la landing nueva de la membresía** (ver sección 3.5).
16. **En la landing de ruta, el camino (mapa fijo de módulos y clases) va justo debajo de la portada**, antes de las herramientas y del resto, para que se vea todo el recorrido.

## 2. Qué hay hoy (verificado en el código, 09/11/2026)
- **Portadas:** no son obligatorias. Las cajas de subida están en ruta, subruta, curso/sección y cohorte. La landing de ruta muestra la portada a la derecha del título (`AperturaVenta`, `.lv-portada`). La caja del admin ya es 16:9 (cambio del 09/11).
- **Clase abierta (`lessons.abierta`, migración 0074):** solo vale en cursos del Centro. En un curso de ruta se ignora (`datos/mapa/curso.ts`, `abierta = esCentro && …`). Un visitante sin cuenta puede abrir un curso de ruta, pero con todas las clases bloqueadas.
- **Candado de compra:** lleva a la subruta o a la ruta (`curso.compra`, `AvisosRuta.tsx`), no directo al pago.
- **Landing de ruta:** ofrece ruta o subruta (`PreciosRutaVenta`, `opcionesDeCompra`); **no ofrece la membresía**. El mapa es una lista de tarjetas por subruta (`MapaRutaVenta`).
- **Candado por nivel:** el nivel sale de la posición dentro del grupo (subruta o ruta) si `courses.nivel` no está elegido (`grupoCurso.ts`, `nivelDelCurso`), y se persiste en `route_unlocks`.
- **Acceso:** `tieneAccesoARuta` = membresía (suscripción o prueba) o compra de ruta vigente (`datos/mapa/acceso.ts`). Sin tests (pendiente de `sistemas-de-venta.md`).
- **Dar acceso a mano:** ficha de la persona (`PanelAcceso.tsx`): bloque «Membresía → Activar» (30 días, `activarSuscripcion`) y desplegable «Elegir ruta… Otorgar». La pestaña «Personas» de una ruta (`PersonasConAcceso.tsx`) da acceso por mail con duración «1 año» o «siempre».
- **Subrutas en la base:** `subrutas`, `subruta_cursos`, `subruta_enrollments` (en cascada desde `subrutas`; **no borran cursos, clases ni progreso**). Sin clave foránea: `precios_venta`, `landings_venta` y `niveles_venta` (claves `subruta:N`), `pedidos.producto_tipo`, `siguiente_paso.destino_tipo`.
- **Club del Rasgueo:** con la membresía encendida, `/club-del-rasgueo` **cambia su landing linda por el clon de `/membresia`** (`club-del-rasgueo/page.tsx`). Juan quiere mantener la del bombo: hay que conservarla (`AperturaClub`, `LegueroDemo`) dentro de la plantilla nueva.

## 3. Tareas (en este orden; cada una con `typecheck` + tests y entrada en la bitácora)
**A. Pantalla, sin tocar acceso ni pagos**
1. Renombrar «Sección» → «Módulo» en las etiquetas del mapa de cursos (unos 10 a 15 archivos; **a comprobar** la lista exacta).
2. Sacar las cajas de portada de subruta y de curso/módulo (dejar la de ruta; **a comprobar** si los cursos gratis del Centro la siguen usando: sin portada dibujan un arte automático).
3. Landing de ruta: portada grande a ancho completo; **debajo de la portada, el mapa fijo de módulos** (reemplaza `MapaRutaVenta`; `/mapa` no se toca); dos tarjetas (Ruta única y Membresía, con `ofertaMembresia()`); botón «Unirme» fijo en celular; textos desde el prototipo.
4. Retirar `/subruta/[id]` y `LandingSubruta` (redirigir a la ruta) y dejar de ofrecer la compra de subrutas.
5. Puertas: `/membresia`, `/club-del-rasgueo` y `/armonia` con la misma plantilla; Club conserva el bombo; Armonía suma imágenes del Machete Modal (`public/imagenes/home/herramientas/machete-modal.webp`).
6. **Revisión y ajuste del mapa `/mapa`** (sección 3.2): la subruta pasa a ser el módulo, sin romper nada, con tests y mirada final con datos reales.
6a. **Menú «Miembros»** (sección 3.4) e **inicio** (sección 3.5).
6b. **Pago desde el exterior en las landings** (sección 3.3): botón «hablá con Juan» y reutilización de `/inscripcion`.
6c. Medición: cada botón y link nuevo con `data-analitica` y en `LINKS_MEDIDOS` (`docs/reglas/metricas.md`); eventos para ver la primera clase y los clics en candado → membresía / ruta.

**B. Acceso manual (interno)**
7. En la ficha de la persona (`PanelAcceso`), sumar «Membresía» al desplegable, con **tres duraciones: 30 días, 1 año o sin vencimiento**, y nada más (decisión de Juan). Hoy `activarSuscripcion` fija 30 días. **A comprobar:** que el repaso diario de Mercado Pago (`reconciliarTodas`) no toque estos accesos manuales.

**C. Reproductor** (toca la barrera del video: con tests)
8. **La primera clase de cada ruta se abre sola:** la primera clase publicada del primer módulo publicado, sin marca (`curso.ts`). La marca `abierta` por clase sigue solo en cursos gratis del Centro. **A comprobar:** cómo se define «primero» cuando se reordenan módulos y clases.
9. Candado → comprar directo con dos botones (Membresía / Ruta única). **A comprobar:** si el checkout permite comprar sin cuenta.
10. Quitar el candado por nivel: no desbloquear por progreso (`nivelesDesbloqueados`, `faltante`) en rutas; el nivel queda solo como etiqueta. Al terminar la primera clase, volver a la landing (**a comprobar** si «siguiente paso» alcanza, `siguientePaso.ts`, migración 0087).

**D. Base de datos (lo corre Juan en el SQL Editor; Claude solo prepara el SQL)**
11. **Antes:** fijar a mano el nivel de los cursos existentes, o sacar el candado (tarea 10), para que al desaparecer las subrutas ningún nivel cambie y bloquee a alguien.
12. SQL de solo mirar: cuántas subrutas, compras, pedidos, avisos «siguiente paso» que apuntan a subruta y cursos sin nivel.
13. SQL de borrado de subrutas (con sus enlaces) y limpieza de las claves `subruta:N` de `precios_venta`, `landings_venta` y `niveles_venta`. Las restricciones que aceptan el valor «subruta» se pueden dejar.

**E. Contenido**
14. Subir el curso nuevo (ya está listo). **A decidir:** en qué ruta va y si ya tiene los IDs de Bunny; existe la carga masiva (`CargaMasivaBunny`).

## 3.1 Contrato de medición (condición de Juan, 09/11/2026: «seguro seguro»)
**Una tarea no se da por terminada si algún botón, link o lugar de clic nuevo no cumple esto.** Se apoya en el sistema que ya existe (`docs/reglas/metricas.md`): botón con `data-analitica` → `/api/medir` → `eventos_uso` (con `user_id` si hay sesión y `visitante_id` del navegador) → Métricas, que une lo anterior y posterior de cada persona cuando deja su mail o crea la cuenta.

1. **Etiqueta en todo.** Cada `<Link>`, `<a>` y `<button>` de las pantallas nuevas lleva `data-analitica="<lugar>_<acción>"`. En la landing de una ruta el prefijo es `ruta-<id>_` (así se juntan todos los clics de esa ruta). Las puertas de membresía usan su prefijo (a comprobar el actual en `LandingMembresia`). Sin excepciones: lo hace cumplir `dominio/analitica/linksMedidos.test.ts`.
2. **Acciones nuevas escritas en un solo lugar:** se suman a `ACCIONES_RUTA` (`dominio/analitica/ventaRutas.ts`) y se sacan las de subruta. Se piensan, como mínimo: ver el camino, tocar un módulo, ver la primera clase, tarjeta Ruta única, tarjeta Membresía, «Unirme» (portada, barra fija del celular y final), clic en un candado hacia la Membresía, clic en un candado hacia la Ruta única, abrir cada pregunta de la FAQ, y volver a la landing al terminar la primera clase.
3. **Nombre humano de cada una** en `etiquetasHumanas.ts` y el prefijo en `LUGAR_DEL_PREFIJO`, para que Métricas y el informe digan «Tocó «Unirme» en la landing de Armonía Aplicada» y no una etiqueta técnica. Las decisiones de compra se suman a `ETIQUETAS_CRITICAS` (`etiquetas.ts`); `etiquetas.test.ts` cruza botones con recorridos.
4. **Primera clase sin cuenta:** el visitante sin login queda con su `visitante_id`; si después deja su mail o crea la cuenta, Métricas le une esa visita (`edtechArmado.ts`). **A comprobar:** que el reproductor mida en una clase abierta sin sesión (play, 25/50/75 % y final por Bunny; `useEventosBunny`).
5. **De dónde llegó:** las páginas y campañas nuevas suman sus filas en `LINKS_MEDIDOS` (`dominio/analitica/origen.ts`) con `utm_source`, `utm_medium` y `utm_campaign`: la landing de cada ruta y las tres puertas.
6. **El recorrido de compra se ve completo:** landing → primera clase → candado → pago → compra. Se suman estos pasos a los recorridos (`recorridos.ts`) para que «Qué puerta vende más» y el informe los usen.
7. **Prueba de punta a punta:** un caso nuevo en `supabase/pruebas_metricas.sql` (con una cuenta excluida, como pide la regla) y una revisión en el navegador de que cada clic nuevo aparezca en `eventos_uso` con su etiqueta, antes de entregar.
8. **Privacidad (diseño actual, a confirmar con Juan):** el «Informe para Claude» cuenta personas y pasos, **sin mails ni nombres** (`informeCruces.ts`). El detalle «tal persona tocó tal botón» se ve en el **panel** de Métricas (Personas), con nombres humanos de cada clic.

## 3.2 Revisión del mapa de cursos (`/mapa`) — «que no se rompa»
Verificado hoy: el mapa se arma en `dominio/mapa/mapaCursos.ts` (puro) con `datos/mapa/mapaCursos.ts`, y se dibuja con `LienzoNodos`, `FichaNodoMapa`, `FiltrosMapaCursos` y `vistaMapa.ts`. Hoy los nodos son: curso gratis, **ruta**, **subruta** (fila 2; con cantidad de secciones, precio, nivel y link a `/subruta/N`), **sección** (fila 3, solo al filtrar una ruta), curso en vivo y listas. Líneas «forma parte de» y «siguiente paso». Lo que hay que revisar y ajustar:
1. **De dónde salen los nodos de nivel 2:** sin subrutas, salen de los **módulos** (hoy «secciones», tabla `courses`) de cada ruta. El tipo `subruta` se convierte en `módulo`, con nivel de `courses.nivel`, sin precio propio y con el link a la landing de la ruta (no a `/subruta/N`). El tipo `seccion` (fila 3) se elimina o se fusiona.
2. **Rótulos:** `NOMBRE_TIPO` y `FichaNodoMapa` dicen «Subruta» y «Sección»: pasan a «Módulo». El nodo de la ruta dice «N subrutas»: pasa a «N módulos».
3. **«Siguiente paso»:** las líneas naranjas pueden apuntar a una subruta (`pasosDeOfertas`, migración 0087). Si existe alguna, hay que moverla a la ruta o al módulo antes de borrar las subrutas (verificar con el SQL de solo mirar).
4. **Filtros:** `vistaMapa.ts` agrupa «rutas» como `['ruta', 'subruta']`: se actualiza.
5. **Cantidad de nodos:** decidido por Juan (09/11): **módulos siempre visibles**. Revisar cómo se ve con lo cargado hoy y cuando haya más cursos (el mapa es de una sola pantalla).
6. **Medición del mapa** (`ACCIONES_MAPA`): revisar que las etiquetas sigan valiendo y sumar las del módulo.
7. **Pruebas:** hay tests de geometría, lienzo y vista del mapa (`dominio/mapa/*.test.ts`); se actualizan y se suman casos: una ruta con 1, 5 y 0 módulos, una ruta sin portada, un curso gratis con «siguiente paso» a una ruta.
8. **Con datos reales:** mirar el mapa en el navegador **con tu OK** después del cambio y también **antes** de borrar las subrutas en la base, para que una cosa no tape la otra.

## 3.3 Pagos, `/inscripcion` y el exterior
Verificado: `PaginaInscripcion` y `PagoInscripcion` (`componentesmapa/cohorte/inscripcion/`) son la pantalla de cobro de las cohortes (EGC y Ritmos) y la usan también las compras de ruta y membresía (`PaginaCompra`, `comprar/ruta|subruta|suscripcion`): Mercado Pago, cuotas, y un bloque «desde el exterior» con PayPal y un mensaje de WhatsApp. El bloque del exterior se muestra si el producto tiene **precio en dólares** cargado (`conExterior`). La FAQ de la membresía dice hoy «por ahora, solo desde Argentina».
1. **No se rehace nada:** se reutiliza tal cual y se mantiene el apartado de PayPal.
2. **Landings (ruta y puertas):** sumar una línea y un botón «Pago desde el exterior: hablá con Juan» a WhatsApp, con el mensaje armado (nombre de la ruta o de la membresía). Con su etiqueta de medición (contrato 3.1).
3. **Acceso del exterior: manual** (tarea 7: Membresía con 30 días, 1 año o sin vencimiento; o la ruta desde la pestaña «Personas»).
4. **Recordatorios manuales de renovación** para quienes pagan desde el exterior. **A decidir cómo:** por ejemplo una lista «accesos manuales por vencer» en el panel y una plantilla de mail para mandar a mano desde Marketing → Redactar. No se arma nada hasta que Juan lo pida.
5. **En evaluación:** pasarela internacional (el plan anterior está archivado). **Más adelante:** servicio de Tiendup con membresías, cuando dos o tres personas paguen.

## 3.4 Menú de arriba: «Miembros» con desplegable
Verificado hoy: el menú sale de `contenido/nav.json` (ítem «Comunidad», `href: /comunidad`) y se dibuja en `ui/Header.tsx`. `conComunidad` cambia ese link según `destinoComunidad` (`dominio/membresia/membresia.ts`): con la membresía **apagada** va a `/comunidad`; **sin sesión** va a `/membresia`; con sesión, a `/comunidad` si es miembro, prueba, fundador o admin, y a `/membresia` si no lo es. El menú ya sabe armar desplegables (Herramientas y Juegos usan `fuente`, y hay desplegable simple como Explorar), y **ya existen** las páginas `/comunidad`, `/comunidad/calendario` y `/comunidad/vivos`.
1. **Nombre:** «Comunidad» → «**Miembros**» en `nav.json` (es un texto editable).
2. **Sin sesión:** el botón lleva a `/membresia` y no abre desplegable (ya lo hace `destinoComunidad`).
3. **Con sesión:** el botón abre el desplegable **Calendario · Vivos · Comunidad**. Se arma como los otros desplegables (una `fuente` nueva en `nav.json` y su armado en `Header.tsx`), en la versión de escritorio y en la del celular (`vista` del menú móvil).
4. **A decidir (mi propuesta, no decidido):** quien tiene sesión pero **no** es miembro (cuenta gratis que ya pasó su prueba) hoy va a la landing de la membresía. Con el desplegable para toda cuenta con sesión, vería los tres links: Vivos le muestra la tarjeta «Los vivos son para miembros» (`MEMBRESIA_BLOQUEO_VIVOS`) y la comunidad le muestra su sección gratis. ¿Querés eso, o que la cuenta gratis siga yendo a la landing?
5. **Medición:** cada link del desplegable con `data-analitica` (prefijo `nav_`, por ejemplo `nav_miembros_calendario`, `nav_miembros_vivos`, `nav_miembros_comunidad`) y su nombre en palabras (contrato 3.1).
6. **Pruebas:** casos de `destinoComunidad` con la membresía apagada, sin sesión, miembro, prueba, fundador y cuenta gratis; y mirar el menú en escritorio y celular con tu OK.

## 3.5 Inicio (home): tarjetas y sector de la membresía
Verificado hoy (`app/(marketing)/page.tsx` y `contenido/catalogo-home.ts`): la home tiene un hero con foto y el botón «**Cuenta gratis**» (`/registro`, `home_hero_cuenta_gratis`); la franja de números; el catálogo «Todo lo que hay en la escuela» con tarjetas fijas (cuenta gratis, mini-curso, Ritmos, EGC, libro, comunidad) y las que salen de lo cargado (cursos gratis y rutas); herramientas; secciones por producto, entre ellas «**Comunidad · Con cuenta gratis**» con botón «Sumarme gratis» (`/registro`); Sobre Juan; el cierre «¿Listo para comenzar?» con otro «Cuenta gratis»; y una barra fija «Empezar gratis» (`/registro`).
1. **Tarjetas nuevas** en el catálogo: **Club del Rasgueo** (`/club-del-rasgueo`) y **Armonía en Comunidad** (`/armonia`). Son puertas de la membresía; hace falta un tipo/color propio (hoy hay gratis, en vivo, ruta, libro y comunidad) y su regla en los filtros de precio y nivel. **A comprobar** cómo las muestran los filtros.
2. **La tarjeta «Cuenta gratis»** del catálogo pasa a llevar a la landing de la membresía.
3. **Sector importante de la membresía:** un bloque grande que muestre las puertas (membresía general, Club y Armonía) y lleve a «Unirme». Reemplaza a la sección «Comunidad · Con cuenta gratis», para no duplicar. **A decidir dónde va** (mi propuesta: justo después de la franja de números, antes del catálogo, para que sea lo primero que se ve).
4. **«Cuenta gratis» → membresía** en los cinco lugares: el botón del hero, la tarjeta del catálogo, el botón de la sección de comunidad, el botón del cierre y la barra fija. Texto «Unirme». **A decidir:** si queda un link chico secundario «Crear cuenta gratis» o solo el menú de arriba y la prueba de la membresía (la membresía da 15 días sin cargo con una cuenta nueva).
5. **Medición** (contrato 3.1): etiquetas **nuevas** para los destinos nuevos (por ejemplo `home_hero_unirme`, `home_final_unirme`, `home_barra_unirme`, `home_tarjeta_club`, `home_tarjeta_armonia_comunidad`, `home_membresia_<puerta>`), sin reusar las viejas de «cuenta gratis», para no mezclar historias. Revisar `dominio/analitica/recorridos.ts` (el paso «Hicieron clic en un botón (botones de la home)») y `etiquetasHumanas.ts`, y los tests de la home (`vistasHome.test.ts`).
6. **Pruebas:** que la home renderice con 0 rutas, con rutas y con cursos gratis cargados; y mirarla en escritorio y celular con tu OK.

## 4. Riesgos
- Cambiar `curso.ts` es tocar la barrera del video: tests antes y después.
- Quitar subrutas sin fijar niveles puede bloquear a alguien que ya avanzó (tarea 11).
- Clase abierta sin login = esa clase se puede compartir. Es lo buscado; solo la primera.
- Pagos, mails y login: solo con pedido explícito y siguiendo `docs/reglas/areas-criticas.md`.

## 5. Preguntas abiertas
Ninguna por ahora (09/11/2026). Lo único **a comprobar** está marcado en las tareas: lista exacta de archivos para «Sección» → «Módulo», qué hace el repaso de Mercado Pago con los accesos manuales, el checkout sin cuenta, y la definición de «primera clase».

## 6. Lo que quedó sin hacer o a comprobar (cierre del 09/11/2026)
- **Navegador:** nada de esto se miró en pantalla (regla: solo con OK de Juan). Mirar en escritorio y celular: landing de ruta (portada, camino, panel, planes), reproductor (primera clase sin cuenta, candado, «Ver toda la ruta»), `/mapa`, home, menú «Miembros» (con y sin sesión) y las tres puertas.
- **Base de datos:** `supabase/mirar_subrutas.sql` y `supabase/retirar_subrutas.sql` están escritos, **no corridos**. Mientras no se corran, las tablas de subrutas siguen existiendo pero el sitio las ignora.
- **Niveles:** ya no hay candado, así que no hizo falta fijar el nivel a mano. El nivel de un módulo sigue siendo etiqueta (`courses.nivel`, o por posición si no se eligió).
- **Primera clase gratis:** se abre sola. A comprobar con datos reales cómo la elige cuando se reordenan módulos o clases (primera clase publicada del primer módulo publicado).
- **Reproductor sin cuenta:** a comprobar que la medición (play, 25/50/75 % y final) quede guardada para un visitante sin sesión, y que el checkout de la Ruta única permita comprar sin cuenta (pide un mail).
- **Pago desde el exterior:** la landing de ruta y las puertas muestran «hablá con Juan» (WhatsApp). La pantalla de pago (`/inscripcion`, `PagoInscripcion`) no se tocó; muestra su bloque del exterior si la ruta tiene **precio en dólares**. Cargarlo si querés ese bloque.
- **Recordatorios manuales de renovación** (accesos manuales por vencer): no se armaron (no se pidieron todavía).
- **Club del Rasgueo:** con la membresía encendida usa la plantilla de las puertas con el bombo como extra; la landing de «lista de espera» de siempre queda para cuando la membresía está apagada.
- **Texto legal:** `0088_politica_reembolsos` nombra «rutas y subrutas»; revisarlo desde Configuración.
- **Código muerto que se puede borrar cuando se retiren las tablas:** `datos/mapa/subrutas*.ts`, `dominio/mapa/subrutas.ts`, lo de subrutas en `vistaVenta.ts`/`vistaVentaDatos.ts`, `ACCIONES_SUBRUTA`.
