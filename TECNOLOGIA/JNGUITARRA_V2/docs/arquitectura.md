# Arquitectura — el mapa del repo, carpeta por carpeta

Esto vivía en `LEEME.md` (issue #4: un archivo mezclaba cinco roles distintos — el mapa
del repo era uno de ellos, y el único que no tenía dueño aparte). Acá queda solo, para
que envejezca a su propio ritmo en vez de arrastrar un noticiero fechado encima.

## Qué hay hecho

| | |
|---|---|
| Registro, login, recuperar contraseña, verificación de email | ✅ |
| Límite de intentos y registro de actividad | ✅ por IP, en la base (`0002_seguridad.sql`) |
| Cloudflare Turnstile en el registro | ⚙️ el código está; falta que Juan cree el widget y cargue las claves |
| Middleware: `/apps/quint`, `/apps/machete-modal`, `/mi-cuenta`, `/admin`, `/dashboard` piden sesión — el hub `/apps` solo es público | ✅ |
| Row Level Security en todas las tablas nuevas | ✅ (ninguna abierta a lectura pública todavía — ver más abajo) |
| QUINT en `/apps/quint`, con el header/footer del sitio y su propio build en un `<iframe>` | ✅ |
| El hub `/apps` (botón "Apps" en el header, público), con QUINT y Machete Modal destacados arriba de la grilla, las dos `acceso: 'gratis'` | ✅ |
| Machete Modal en `/apps/machete-modal` — HTML de referencia (no la reconstrucción en React de `APPS/MACHETE_MODAL/plan.md`) | ✅ — ⚠️ sigue siendo el HTML de referencia |
| Íconos de ruta propios (`public/imagenes/iconos-rutas/`) con selector tipo "elegir emoji" en el editor de contenido | ✅ |
| Panel de admin: personas y roles (`/admin`), alumnos y métricas (`/admin/alumnos`), editor de contenido (`/admin/contenido`), páginas legales (`/admin/legales`), bandeja de consultas (`/admin/mensajes`) | ✅ |
| `/mi-cuenta`: dashboard completo para los 4 roles (progreso, accesos, compras, datos de cuenta, consultas/sugerencias) con la estética de `/admin` | ✅ |
| Vista previa de rol desde `/admin` (ver el sitio como Gratis/Rutas/Mapas sin crear cuentas de prueba) | ✅ |
| El mapa interactivo público, con nodos y huellitas (`/mapa`, link en el header) | ✅ |
| Landings de ruta y de Centro (`/ruta?id=N`, `/centro`) | ✅ públicas |
| El reproductor con bloqueo progresivo por nivel real (`/curso?id=N`) | ✅ |
| Checkout simulado (`/checkout/*` → `/compra-ejecutar` → `/compra-ok`) | ❌ **borrado el 15/10/2026**: daba la ruta o la suscripción gratis a cualquier cuenta (`ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_metricasclaude.md` N2). La venta real de rutas y suscripción está por hacerse; cuando exista, cada cobro se anota con `registrarVenta` (`docs/reglas/integraciones.md`) |
| Panel de alumno (`/dashboard` es una **puerta**: con cohorte va a su panel, si no a `/dashboard/cuenta`; más progreso, perfil, privacidad, compras). En celular el menú lateral se pliega en una barra de íconos con ☰. **Logros se eliminó** (21/09/2026): ahora vive en Mi progreso | ✅ |
| Página del sitio público portado desde Astro (home, cursos, herramientas, sobre Juan) | ✅ |
| Botón "Panel" en el header con sesión (a `/admin` o `/dashboard` según el rol) | ✅ |
| Subir materiales como archivo en el editor de contenido | ❌ Quitado: desde el 27/09/2026 hay un solo link de materiales por curso (`courses.material_drive_url`); las funciones de materiales por clase se borraron el 09/10/2026. El bucket `materiales` lo siguen usando cohortes y el regalo |
| **Cohortes en vivo (EGC)**: compra con Mercado Pago (Checkout Pro), cupo real, formulario de inscripción, panel del alumno con cronograma, links de Meet, material descargable (arriba de todo) y grabaciones; gestión completa en `/admin/cohortes` (sesiones, materiales, asistencia, inscriptos, invitaciones, avisos) | ✅ |
| **Mails del sistema (Resend)**: 1) confirmación de pago con el link al formulario, 2) «Acceso a tu curso» (botón permanente al panel + pasos; se manda al completar el formulario y el admin lo reenvía a mano, con registro de a quién le llegó), recordatorio de clase (cron) y avisos del admin | ✅ |
| Home = landing de venta de la cohorte: video primero (portada liviana; al tocar carga el video de **Bunny Stream** con enlace firmado, con respaldo de YouTube), hero, foto de Juan al costado del texto, módulos, testimonios, precios, FAQ | ✅ probado en producción |
| Panel de admin ampliado: cohortes, marketing, kanban, analytics, actividad, configuración y accesos rápidos, resumen HOY | ✅ |
| **Kanban = seguimiento de cohorte e individuales** (`/admin/kanban`, selector de modo): cohorte en Para revisar / Revisadas (trabaja sobre las notas que llegan, sin «Próximas»; se puede desmarcar, eliminar una nota o reiniciar la cohorte; migración `0037`); individuales (sin cuenta en la web, identificados por nombre) en Sin asignar / Para revisar / Revisadas. Las notas de Gemini de cada clase las manda un único Apps Script (`ARCHIVO/JNGUITARRA_V2/docs/apps-script/seguimiento-cohorte.gs`) a `/api/webhooks/meet-notas`, que despacha por el prefijo del título (`EGC |` / `IND |`, `src/datos/notasEntrantes.ts`). Reemplaza al tablero de 4 columnas y al tablero genérico `/admin/tableros` (retirados el 22/09/2026) — `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_seguimiento_cohorte.md`, `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_seguimiento_individual.md` | ⚙️ código listo; falta correr `0034`+`0035`, cargar `MEET_NOTAS_SECRET` y pegar el script |
| Libreta de migraciones (`registro_migraciones`, 0030) y verificador (`supabase/verificar_migraciones.sql`) | ✅ corridos en Supabase (21/09/2026) |
| Permisos endurecidos (Supabase Advisors): funciones `SECURITY DEFINER` cerradas y buckets públicos sin listado — `0031_endurecer_permisos.sql` | ✅ corrida en Supabase (21/09/2026) |
| Excel «Compras y pagos» (botón en `/admin/personas`): todos los mails y qué compró cada uno (cohortes, rutas, suscripción; listo para sumar PDFs y membresías), con su estado y pagos; sirve también de resguardo de personas y compras | ✅ |
| Panel HOY completo, seguimiento de clases individuales con Google y editor de la home | ⏸ aparcado, proyecto aparte — ver `ARCHIVO/JNGUITARRA_V2/docs/archivo/panel-hoy-kanban.md` y `ARCHIVO/JNGUITARRA_V2/docs/archivo/seguimiento.md` (el kanban multi-tablero se descartó el 22/09/2026) |
| Meta Pixel con aviso de cookies (`PageView`, `Lead`, `InitiateCheckout`) | ⚙️ código listo y probado; falta cargar `NEXT_PUBLIC_META_PIXEL_ID` en Vercel y publicar |
| Meta Conversions API (`Purchase` desde el servidor, solo con cookies aceptadas) | ⚙️ código listo y conexión probada; falta correr la migración 0032 y probar una compra real |
| **Libro con link personal** (versiones, «qué cambió», tope de 3 descargas, métricas por persona) | ⚙️ código listo (09/10/2026); falta correr la migración `0050` y subir la primera versión en Contenido → Libro. Mail: `{{link_libro_personal}}` y `{{novedades_libro}}` |
| **Descargas por módulo de cohorte** (PDFs privados que se abren solos al terminar la clase N, aviso por mail, copiar a cohortes nuevas) | ⚙️ código listo (09/10/2026); falta correr la migración `0051` y cargar los PDFs en Gestionar cohorte → «Descargas por módulo» |
| **Comunidad dentro de la plataforma** (espacios por ruta y cohorte estilo Discord, avisos en el panel, moderación, actividades, entregas con video) | ✅ **Fase 1 (núcleo) abierta desde el 07/10/2026** (`COMUNIDAD_ABIERTA`; actualizado el 09/10/2026 — decía «apagada»): migración `0048`, `src/dominio/comunidad/`, `src/datos/comunidad*.ts`, `src/acciones/comunidad*.ts`, `src/componentesmapa/comunidad/`, rutas `/comunidad` y `/comunidad/admin/panel`. Especificación en `docs/comunidad/`, plan en `ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md` |
| **Ritmos Folclóricos** (curso de entrada, una cohorte en paralelo al EGC) | ⚙️ publicado el 17–18/10/2026: landing `/cursos/ritmosfolk` con el bombo para jugar y la barra fija, página de pago por curso (`dominio/cohortes/cursos.ts`), lista de espera por cohorte y Métricas por producto. **Falta** corregir el precio de la cohorte (15000 → 150000) y abrirla, más el contenido de Juan: `docs/pendientes.md` |
| **Panel admin nuevo** (16–18/10/2026) | ✅ Hoy = próxima clase + tablero de tarjetas (se ordenan y las resueltas se eliminan con confirmación); Métricas por pregunta y por producto con widgets (incluye el semáforo de los 5 mails del mini-curso y las listas de mails por puerta); Marketing → Envíos (quién recibió qué, filtros por mini-curso y por mails tuyos). Faltan las pruebas con sesión: `docs/pendientes.md` |
| Métricas en **hora de Argentina** | ✅ 18/10/2026: las semanas van de lunes 00:00 a lunes 00:00 de Argentina (UTC−3), no del servidor (`dominio/analitica/horaArgentina.ts`) |
| Cuestionarios de alta (`/inscripcion/completar`, `/onboarding`) | ✅ 18/10/2026: solo el nivel y hace cuánto toca son obligatorios (y la contraseña); nombre y teléfono son opcionales. «Inscripción pendiente» = sin teléfono Y sin experiencia (área crítica: flujo de cohorte) |

## Estructura

**La regla que la ordena: `app/` solo rutea, la lógica vive afuera.** Si un archivo de `app/` tiene
una regla de negocio, está en el lugar equivocado. Detalle en `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md`, Anexo §7.3bis.

| Carpeta | Qué es | Puede saber de… |
|---|---|---|
| `src/app/` | **Solo ruteo y composición de pantalla.** Nada de reglas | de todo lo de abajo |
| `src/dominio/` | **Las reglas de negocio.** No sabe que existe internet | de nada |
| `src/datos/` | El **único** lugar que habla con Supabase, cabeceras HTTP y servicios externos (Turnstile) | de `dominio/` |
| `src/acciones/` | Server Actions: reciben el formulario y delegan | de `dominio/` y `datos/` |
| `src/herramientas/` | **La lógica de las apps**, separada de sus páginas | de `dominio/` |
| `src/componentesmapa/` | La plataforma de rutas/cursos/clases portada de `JNGUITARRA_MAPA`, casi sin tocar — ver más abajo | de `datos/mapa/` |
| `src/ui/`, `src/estilos/`, `src/contenido/` | Componentes visuales, estilos y textos/datos del sitio público | de nada |

Los grupos entre paréntesis de `app/` —`(marketing)`, `(acceso)`, `(herramientas)`, `(plataforma)`—
**no aparecen en la dirección**: `(marketing)/page.tsx` sigue siendo `/`. Sirven para que el sitio de
venta y la plataforma convivan con layouts distintos sin ensuciar ninguna URL.

QUINT es un caso aparte, aunque tiene una página en `src/app/apps/quint/page.tsx` (para que se vea
el header del sitio y se pueda navegar desde ahí). Esa página hereda `<Header/>`/`<Footer/>` del
layout raíz como cualquier otra, y adentro carga QUINT en un `<iframe>` apuntando a
`/apps/quint/embed`. Lo que sigue sin tocarse es el build en sí: es el propio de su proyecto de
Vite, copiado tal cual a `public/apps/quint/`, y `next.config.ts` reescribe `/apps/quint/embed`
(no `/apps/quint`, que es la página) a su `index.html` — corre con su **propio** HTML y su propio
React, adentro del iframe, sin mezclarse con Tailwind ni con el React del sitio. Sigue protegido:
`/apps/quint` está en `RUTAS_PROTEGIDAS` (el hub `/apps` solo no) y el middleware corre antes que
la página y que la reescritura.

**Cómo se actualiza QUINT** (corregido el 09/10/2026: este párrafo decía que se compila `APPS/CIRCULOS` con
`npm run build`, pero **el código fuente TypeScript se borró** — ver `APPS/CIRCULOS/LEEME.md`). Hoy no hay compilación:
se edita `APPS/CIRCULOS/recuperado/index.formateado.js` y se publica copiándolo a `public/apps/quint/assets/` con el nombre
que referencia el `index.html` (para el nombre del acorde: `node publicarNombreAcorde.mjs --copiar`). No editar a mano el JS
minificado de `public/apps/quint/`. Ficha: `APPS/CIRCULOS/CLAUDE.md`. La pantalla de verificación de teoría vive en
`MOTOR/verificacion-quint/`.
La ayuda guiada de QUINT (`src/herramientas/quint-ayuda.ts`) ilumina zonas del iframe calculadas de su armazón:
si QUINT cambia su diseño, se ajustan ahí.

### `src/componentesmapa/` — la plataforma portada de JNGUITARRA_MAPA

**No es una reescritura, es una copia.** Los componentes reales de
`JNGUITARRA_MAPA/frontend/src/components/` (`EcosistemaMapa`, `EditorRuta`, `EditorLecciones`,
`AdminShell`, `AlumnoShell`, `AdminAlumnos`, `AdminLegales`, `RutaView`, `CentroView`, `CursoView`,
`CheckoutSimulado`, etc.) están acá **casi sin tocar** — el JSX y la lógica son los mismos, solo
cambiaron los imports. Usan **Tailwind v4**, contenido a un contenedor `.plataforma`
(`src/estilos/plataforma.css`) para no mezclarse con el CSS a mano del resto del sitio — ver el
comentario largo al principio de ese archivo sobre por qué no se usa el *preflight* global de
Tailwind.

Lo único que se reescribió es la capa de datos:

| Archivo | Qué es |
|---|---|
| `src/componentesmapa/tipos/api.ts` | Reemplazaba a `lib/api.ts` del original. La capa de emulación HTTP (`apiFetch`/`apiGet`/`apiPost`/...) se eliminó al cerrar el issue #2 (ver `docs/bitacora.md`); lo que queda es lo que sobrevivió sin relación con ese túnel: `ApiError` (semántica 401/403/404, la usa `useAccion.ts`), `mediaUrl` y `cerrarSesion` |
| `src/datos/mapa/contenido.ts` | Arma el árbol `ContenidoAdmin` completo (rutas → cursos → clases → materiales) |
| `src/datos/mapa/contenidoAdmin.ts` · `contenidoAdminCursos.ts` · `contenidoAdminLecciones.ts` (`'use server'`) · `contenidoAdminComun.ts` (`server-only`) | Las Server Actions del editor de contenido, divididas el 09/10/2026: Centro, rutas y settings · cursos y aviso de impacto · clases · piezas compartidas (refresco del catálogo, subir/quitar imagen, ícono), que a propósito no son alcanzables desde el navegador. Cada acción devuelve el árbol `ContenidoAdmin` completo |
| `src/datos/mapa/mapaCursos.ts` · `vitrinaDeLaHome.ts` | Lo que se dibuja del mapa público (nodos, íconos, descripciones) y lo que la home muestra de lo cargado (rutas y cursos gratis); ambos salen del editor de contenido, sin tocar código |
| `src/dominio/mapa/lienzoNodos.ts` · `vistaMapa.ts` | Cómo se acomodan los nodos del mapa, el encuadre que entra en pantalla, las líneas, el camino de un nodo y los filtros que apagan (puro, con tests) |
| `src/datos/mapa/publico.ts` | El mapa público, acceso, progreso, historial de compras — lo que ve cualquiera o un alumno sobre su propia cuenta |
| `src/datos/mapa/curso.ts` | El reproductor: detalle de un curso, marcar vista, marcar completada, con el bloqueo por nivel aplicado |
| `src/datos/mapa/pagos.ts` | El checkout simulado: comprar una ruta, activar la suscripción |
| `src/datos/mapa/admin.ts` | Lista de alumnos, revocar acceso, cancelar suscripción, métricas |
| `src/datos/mapa/perfil.ts` | Información personal y cambio de contraseña (reautentica antes de cambiarla) |
| `src/datos/mapa/paginas.ts` | Páginas legales, públicas y desde el admin |
| `src/datos/mapa/contacto.ts` | Consultas y sugerencias desde `/mi-cuenta`, leídas por el admin |
| `src/datos/mapa/acceso.ts` | (a la carta vigente) OR (suscripción activa) — la regla de acceso, en TypeScript, no en RLS todavía |
| `src/datos/mapa/ordenamiento.ts` | El patrón de `orden` contiguo (1..n), compartido por rutas/cursos/clases/materiales |
| `src/dominio/mapa/niveles.ts`, `progreso.ts`, `impacto.ts` | Puro: nivel de un curso, ángulo de una ruta, bloqueo progresivo, el modal de "esto cambia el nivel de N cursos" — sin Supabase, todo testeable sin levantar nada. Cubierto por tests — issue #6 |
| `src/dominio/mapa/geometria.ts` | Copiado tal cual de `lib/mapa.ts` del original: la geometría del mapa (`polar()`, huellitas), sin cambios |
| `src/dominio/mapa/estado.ts` | Los tres estados de una ruta (`disponible`/`proximamente`/`oculta`) y qué decide cada uno |

### Rutas de la plataforma

| Ruta | Qué es | Pide sesión |
|---|---|---|
| `/` | La landing de venta de la cohorte EGC (`(marketing)/page.tsx`) | No |
| `/mapa` | El mapa interactivo | No |
| `/ruta?id=N`, `/centro` | Landings de una ruta / de Centro | No |
| `/cursos/ritmosfolk`, `/cursos/ritmosfolk/inscripcion` | Landing y pago de Ritmos Folclóricos (curso `ritmosfolk`); misma pantalla de pago que el EGC (`PaginaInscripcion`) | No |
| `/planes` (`?ruta=<id>` opcional) | A dónde cae quien intenta entrar a una ruta que no es gratis: qué existe y qué cuesta. Pública a propósito. Vista: `componentesmapa/PlanesView` | No |
| `/curso?id=N` | El reproductor | Lo pide la función de datos, no el middleware (igual que el original) |
| `/inscripcion/completar`, `/inscripcion/gracias` | Formulario de inscripción tras el pago (elige contraseña + datos) y su cierre | Sesión temporal del link |
| `/dashboard` | **Puerta**: 1 cohorte → `/dashboard/cohortes/[id]`; varias → `/dashboard/cohortes`; ninguna → `/dashboard/cuenta` | Sí |
| `/dashboard/cohortes`, `/dashboard/cohortes/[id]` | El panel de la cohorte del alumno (material, próxima clase, cronograma) | Sí |
| `/dashboard/cuenta`, `/progreso`, `/perfil`, `/privacidad`, `/compras` | Resto del panel de alumno | Sí |
| `/mi-cuenta` | El dashboard de cuenta sin el panel lateral (vía del admin real) | Sí |
| `/onboarding` | El cuestionario del primer login | Sí |
| `/admin`, `/admin/personas`(+`/[id]`), `/alumnos`, `/cohortes`(+`/[id]`), `/contenido`, `/marketing`, `/mensajes`, `/legales`, `/analytics`, `/actividad`, `/kanban`, `/configuracion`(+`/accesos`) | El panel de admin | Sí (y `esAdmin()` en cada página) |
| `/api/webhooks/mercadopago`, `/api/webhooks/tiendup-sale` | Avisos de pago (firma + re-consulta, idempotentes) | No (firma) |
| `/api/cron/recordatorios-cohorte` | Recordatorio de clase 24 hs antes | `CRON_SECRET` |
| `/api/cohorte/certificado` | Certificado al terminar la cohorte | Sí |
| `/auth/confirm` | Canjea el link de invitación/recuperación de Supabase | No |
| `/legal/*`, `/reglas` | Páginas de solo texto | No |

## Migraciones y archivos clave

| Archivo | Qué es |
|---|---|
| `supabase/migrations/0001_profiles.sql` | Tabla `profiles`, alta automática, rol por defecto, RLS |
| `supabase/migrations/0002_seguridad.sql` | Límite de intentos (`intentos_acceso`) y registro de actividad (`eventos_seguridad`) |
| `supabase/migrations/0003_mapa.sql` | El esquema de rutas/cursos/clases/materiales/compras/progreso. Sin RLS abierta: solo el panel de admin las toca, con `service_role` |
| `supabase/migrations/0004_portadas.sql` | Columnas de imagen (portadas, íconos) y el bucket de Storage `portadas`, público de lectura |
| `supabase/migrations/0005_paginas.sql` | El texto placeholder de las 4 páginas legales |
| `supabase/migrations/0006_materiales.sql` | El bucket `materiales` (PDF/imagen, 20 MB) para los materiales de clase — aparte de `portadas` |
| `supabase/migrations/0007_endurecimiento.sql` | Filtros de publicación (rutas ocultas, cursos/clases sin publicar no salen al público) |
| `supabase/migrations/0008_acceso_libre.sql` | La marca `acceso_libre` por ruta: la de bienvenida, gratis para cualquier logueado |
| `supabase/migrations/0009_mensajes_contacto.sql` | La tabla `mensajes_contacto`: consultas/sugerencias mandadas desde `/mi-cuenta` |
| `supabase/migrations/0010_auth_extendido.sql` | Amplía los `CHECK` de `intentos_acceso.tipo` (magic link) y `eventos_seguridad.tipo` (invitar usuario, cambio de email) |
| `supabase/migrations/0011_eventos_uso.sql` | La tabla `eventos_uso` (telemetría de producto). Escribe solo el servidor con `service_role`; lee solo un admin. Sus 3 funciones de agregación quedaron sin uso desde que se retiró el Embudo «Avanzado» (15/10/2026) |
| `supabase/migrations/0060_metricas_confiables.sql` | `contactos_altas` (cada vez que alguien deja su mail), `ventas` (cada venta real) y las funciones `metricas_*` que cuentan en la base (sin el tope de 1.000 filas de la API) y descartan las visitas de las cuentas de Juan |
| `supabase/migrations/0055_mails_enviados.sql` | `mails_enviados`: el registro de TODOS los mails que salen (sistema, automáticos, los tuyos de Redactar, pruebas): a quién, asunto, si Resend lo aceptó |
| `supabase/migrations/0056_individual_clases.sql` | Clases grabadas y material de los alumnos 1 a 1 en su panel |
| `supabase/migrations/0057_lista_espera_cohorte.sql` | `lista_espera_cohorte`: la lista de espera cargada a mano, por cohorte (la columna `cupo_avisado_en` quedó sin uso desde el 18/10/2026) |
| `supabase/migrations/0058_juegos_y_apps_nuevas.sql` | bubbletronome, bubbletuner y triadfall |
| `supabase/migrations/0059_comunidad_adjuntos.sql` | Fotos, botones y archivos en los mensajes de Juan en la comunidad |
| `supabase/migrations/0061_panel_nuevo.sql` | El panel admin nuevo: `admin_tarjetas` (tablero de Hoy), ideas de contenido, cuestionarios, `productos` y el vínculo visita-contacto |
| `supabase/migrations/0062_productos_rutas_centro.sql` | Los productos «Rutas» y «Centro» para Métricas por producto |
| `supabase/migrations/0063_cohortes_producto.sql` | `cohortes.producto`: a qué curso pertenece cada cohorte (EGC, Ritmos Folclóricos…) |
| `supabase/migrations/0064_producto_ritmosfolk.sql` | **Datos, no estructura (18/10/2026):** deja el producto de Ritmos con su id `ritmosfolk` y su página `/cursos/ritmosfolk` (el formulario de Productos lo había guardado como `ritmos-folcloricos`). Hay que corregir antes el precio de la cohorte. Ver `docs/pendientes.md` |
| `supabase/migrations/0012_leccion_detalle.sql` | `lessons.descripcion` y `lessons.duracion_min`: lo que el reproductor muestra debajo del video y al lado del número de clase. Las dos nulables |
| `supabase/migrations/0013_preguntas_clase.sql` | La tabla `preguntas_clase`: preguntas de alumnos debajo de cada video. Una pregunta se vuelve visible para el resto **solo cuando Juan la responde** — la moderación está en la política de RLS, no en un paso aparte |
| `supabase/migrations/0014_cohortes.sql` | Cohortes, sesiones, inscripciones y `webhooks_mercadopago` |
| `supabase/migrations/0015_cohorte_onboarding.sql` | Teléfono, experiencia, nivel y objetivo en la inscripción |
| `supabase/migrations/0016_onboarding_general.sql` | El mismo cuestionario en `profiles` + `onboarding_completo` |
| `supabase/migrations/0017_cohorte_material.sql` | `cohortes.material_url` (link viejo de material / Drive alternativo) |
| `supabase/migrations/0018_cohorte_asistencia_y_recordatorios.sql` | Asistencia por clase y marca de recordatorio enviado |
| `supabase/migrations/0019_cohorte_inscripcion_manual.sql` | `nota` de las altas manuales / invitaciones |
| `supabase/migrations/0020_cohorte_panel_alumno.sql` | Portada de la cohorte y tabla `cohorte_materiales` |
| `supabase/migrations/0021_cohorte_materiales_tipo.sql` | `tipo` del material: archivo subido o link |
| `supabase/migrations/0022_admin_configuracion.sql` | Accesos rápidos, preferencias y tareas del admin |
| `supabase/migrations/0023_admin_enlaces_seed.sql` | Primer acceso rápido (planilla de ventas) |
| `supabase/migrations/0024_kanban_mercadopago.sql` | Origen `mercadopago` en las tareas del tablero |
| `supabase/migrations/0025_app_feedback.sql` | Botón de comentarios/bugs de las apps |
| `supabase/migrations/0026_admin_tareas_ancla.sql` | «Anclar» una tarjeta |
| `supabase/migrations/0027_mensajes_contacto_respuesta.sql` | Respuesta del admin a una consulta |
| `supabase/migrations/0028_tableros_kanban.sql` | Modelo genérico `tableros`/`columnas`/`tarjetas` (kanban P0). **Sin uso desde el 22/09/2026**: el código que la leía se retiró; las tablas quedan en la base |
| `supabase/migrations/0029_cohorte_mail_acceso.sql` | `acceso_enviado_en` / `acceso_error`: a quién le llegó el mail «Acceso a tu curso» |
| `supabase/migrations/0030_registro_migraciones.sql` | La libreta `registro_migraciones` (qué migraciones corrieron y cuándo) |
| `supabase/migrations/0032_meta_conversiones.sql` | `meta_*` en `cohorte_inscripciones`: consentimiento, `_fbp`/`_fbc`, IP y navegador de la visita, y cuándo Meta aceptó el `Purchase` |
| `supabase/migrations/0033_textos_legales.sql` | Texto definitivo de las 4 páginas legales (Pixel, Conversions API, IP/navegador con consentimiento) |
| `supabase/migrations/0034_cohorte_notas_meet.sql` | `cohorte_notas_meet` (nota de Gemini por clase, solo admin) y `cohorte_sesiones.revisada_en` |
| `supabase/migrations/0035_alumnos_individuales.sql` | `alumnos_individuales`, `alumnos_individuales_alias` (resuelve nombres ambiguos) y `individual_notas_meet` (nota de Gemini por clase 1 a 1, `alumno_id` nullable hasta asignar) |
| `supabase/migrations/0031_endurecer_permisos.sql` | Cierra funciones `SECURITY DEFINER` a `public`/`anon`/`authenticated` y saca el listado de los buckets públicos |
| `supabase/verificar_migraciones.sql` | **Solo lectura**: una fila OK/FALTA por migración. Correr antes de dudar y antes de la 0030 |
| **Todas se ejecutan a mano**, en orden, en el SQL Editor de Supabase, y cada una termina anotándose en `registro_migraciones` (desde la 0030) | |
| `src/middleware.ts` | La puerta. Corre antes que cualquier página |
| `src/dominio/acceso/rutas.ts` | **La única lista** de qué pide sesión y qué no. Se toca solo acá |
| `src/dominio/acceso/rutas.ts` → `RUTAS_PROTEGIDAS` | `/apps/quint`, `/apps/machete-modal`, `/mi-cuenta`, `/admin`, `/dashboard`, `/onboarding` — el hub `/apps` solo es público |
| `src/dominio/constantes.ts` | Los números del negocio: 90 días, 30 días, largo de contraseña, límites de intentos |
| `src/dominio/cuentas/roles.ts` | Roles válidos, `esAdmin()`, y los roles previsualizables con su etiqueta de venta (`suscriptor` se muestra como "Mapas") |
| `src/datos/vistaPrevia.ts` | La cookie de vista previa (nunca toca `profiles.role`) |
| `src/datos/supabase/sesionNav.ts` | Lo que necesita el header para el botón "Panel" — se pide después de hidratar, no en el servidor, para no perder el prerenderizado del sitio |
| `src/datos/supabase/admin.ts` | Cliente con la clave `service_role`. Es el único archivo del repo que la usa directamente |
| `src/datos/supabase/storage.ts` | Sube imágenes al bucket `portadas`: valida tipo y tamaño **antes** de subir |
| `src/datos/supabase/storageLibro.ts` · `subidaDirecta.ts` | Bucket **privado** `libro` (0050): permiso de subida firmado por el servidor, el navegador sube directo (un PDF de libro no entra en una Server Action) y link de descarga firmado de 60 s |
| `src/dominio/libro/libro.ts` | El libro con link personal: tope de 3 descargas por persona y versión, reinicio, código del link, métricas. Puro, con tests |
| `src/datos/libro.ts` (`server-only`) · `src/datos/mapa/libroAdmin.ts` (`'use server'`) | Versiones, eventos y códigos del libro · acciones de la ficha **Contenido → Libro** (subir versión y borrar la vieja, novedades, apagar link, dar descargas) |
| `src/dominio/cohortes/descargables.ts` | Descargas por módulo de una cohorte: «se abre al terminar la clase N» (día siguiente, hora de Argentina), reparto cada N clases, no-aviso retroactivo. Puro, con tests |
| `src/datos/descargablesCohorte.ts` (`server-only`) · `descargablesAviso.ts` · `datos/mapa/descargablesAdmin.ts` (`'use server'`) | Leer lo del alumno, entregar el PDF (sesión + inscripción + módulo abierto), copiar entre cohortes · mail «ya podés descargar» (lo llama el cron) · acciones del panel Gestionar cohorte |
| `src/datos/supabase/storagePrivado.ts` · `storageDescargables.ts` | Lo común de los buckets privados (permiso de subida, link firmado de 60 s, copiar, borrar) y el bucket `materiales-cohorte` |
| `src/app/(plataforma)/dashboard/descargas/[id]/route.ts` | GET: revisa sesión, inscripción a esa cohorte y que el módulo esté abierto; redirige al link firmado |
| `src/app/(marketing)/libro/[codigo]/` | Página personal del comprador y `descargar/route.ts` (POST: revisa código y tope, anota y redirige al link firmado). Pública, `noindex` |
| `src/acciones/auth.ts` | Entrar, registrarse, salir, recuperar y restablecer contraseña |
| `src/acciones/admin.ts` | `cambiarRol`: la única forma de asignar un rol sin pasar por una compra |
| `src/herramientas/registro.ts` | El catálogo de apps con su nivel de acceso mínimo |
| `public/herramientas/hojas-de-arreglos.js` | Hojas de arreglos, en dos bloques: modelo puro (diagramas, huecos anclados, copiar/pegar, limpiar a medida, barras, partes, normalizar el .json v2, historial de deshacer; se prueba con `createRequire`) y la interfaz SVG |
| `src/herramientas/hojas-de-arreglos/{marcado,ayuda}.ts`, `modelo.test.ts`, `ayuda.test.ts` | Marcado (panel izquierdo de iconos con globos `data-tip`), ayuda guiada y pruebas de la herramienta |
| `src/herramientas/ayuda.ts` | Tipos del contenido de la ayuda guiada (`AyudaHerramienta`, `PasoAyuda`, `ZonaAyuda`). Cada herramienta escribe sus pasos en `src/herramientas/<id>/ayuda.ts` (mástil, bombo, hojas de arreglos) y QUINT en `src/herramientas/quint-ayuda.ts` |
| `src/ui/AyudaGuiada.tsx` | Pieza común de la ayuda guiada: emite el JSON de pasos, carga el motor `public/herramientas/comun/ayuda-guiada.js` y, con `boton`, el botón naranja flotante. La usan `Herramienta.tsx` (prop `ayuda`/`ayudaBoton`) y `AppEmbed.tsx` (prop `ayuda`, ilumina zonas del iframe). Estilos: `src/estilos/herramientas/ayuda-guiada.css`. Cómo sumarla a otra herramienta: `docs/reglas/ayuda-guiada.md` |
| `src/herramientas/diagramas-mastil/motor.test.ts`, `ayuda.test.ts` | Tests de la teoría de Diagramas de mástil (extraída del script real, incluye el nombrador de acordes `simboloAcorde`) y de que cada paso de ayuda apunte a un panel que existe |
| `src/contenido/iconos-rutas.ts` | Los 12 íconos de ruta preseteados (`ICONOS_RUTAS`) — única lista, la usan el selector del admin y `despachar.ts` para validar |
| `src/componentesmapa/SelectorIconoPreset.tsx` | El desplegable de íconos del editor de contenido, junto a `PortadaUploader` |
| `src/componentesmapa/admin/AdminSidebar.tsx` + `adminLinks.tsx` + `VistaPreviaMenu.tsx` | El menú del panel de admin: el componente · la lista de secciones (nombre, ícono, grupo, orden; la usa también `/admin/configuracion`) · el desplegable «Vista previa». Divididos el 09/10/2026 |
| `src/componentesmapa/AdminMarketing.tsx` + `admin/marketing/` | `/admin/marketing` (rediseñado el 10/10/2026): barra lateral propia plegable (`?seccion=`: Automatizaciones · Mails · Enviar · Historial · Ajustes; reordenado el 30/10/2026, `docs/plan_mails_automaticos.md`). **Automatizaciones** = `ListaAutomatizaciones` (interruptor en `datos/automatizacionesAdmin.ts` + `automatizacionesEstado.ts`, migración 0106; reglas en `dominio/marketing/automatizaciones.ts`; el motor del cron en `datos/motorAutomatizaciones.ts` con reglas puras en `dominio/marketing/motorAutomatizaciones.ts`); informe general de Métricas: `dominio/analitica/informeGeneral.ts` + `acciones/informeMetricas.ts` + `metricas/BotonInformeGeneral.tsx`; **Ajustes** = `AjustesMarketing` (botones, cuestionarios, variables, links y el mail para las pruebas). **Enviar** (antes Redactar) = `Redactor` → `SelectorPara` (campo «Para» con chips) + `MenuPara` (segmentos incluir/excluir, `ExclusionesMarketing`, `PersonasPara`) + `ListaDestinatarios` («Ver a quiénes») + `FormularioEnvio` (asunto, `CampoMensaje` que crece solo, vista previa al costado con `MarcoVistaPrevia`). Editor de **Mails** (antes «Mails automáticos»): `EditorPlantilla` + `VistaPreviaPlantilla`. Reglas del «Para»: `dominio/marketing/para.ts`; secciones: `dominio/marketing/secciones.ts` |
| `src/componentesmapa/admin/AdminContactos.tsx` + `admin/contactos/` | `/admin/contactos` (rediseñado el 10/10/2026): tira de contadores (`ResumenContactos`), filtros en menús con chips (`BarraFiltros`), tabla densa que ordena (`TablaContactos`), `Paginador`, ficha en panel lateral (`PanelPersona`) y CSV (`contactosCsv.ts`). La vista (filtros, orden, página) vive en la URL: `dominio/marketing/contactosVista.ts`. Importar y reconfirmar: `ContactosAcciones` |
| `src/datos/marketingBase.ts` · `contactosBase.ts` | `mandarA`: el envío de Redactar (mails nuevos «solo personal», botones, libro de regalo); la marca `solo_personal` (0053) se lee y escribe aparte de `COLUMNAS_CONTACTO` para no romper nada si falta la migración |
| `src/datos/metricasClave.ts` · `metricasBase.ts` · `regaloLanzamiento.ts` + `admin/hoy/DatosClave.tsx` · `admin/embudo/{PanelRegalo,LugaresVisitados}.tsx` | Datos clave de la gente (visitas sin las cuentas de Juan, mails por motivo, pagos de Mercado Pago; Hoy y Embudo), panel del Regalo y `lanzarRegalo`. `metricasBase.ts` es la base común de TODA la sección Métricas: cuentas excluidas (admin + Configuración → Cuentas sin medir), lectura completa por páginas y conteo en la base. Reglas puras en `dominio/analitica/{metricasClave,pagos,altas,cuentasSinMedir}.ts`. El navegador del admin no mide (`Rastreador.tsx` + `AdminShell.tsx`) |
| `src/datos/variablesMail.ts` · `variablesMailBase.ts` + `admin/marketing/EditorVariables.tsx` · `VariablesPropias.tsx` | Variables propias de los mails (migración 0052): acciones de admin (`'use server'`) y lectura para armar mails (`server-only`, no lanza); pantalla Marketing → Variables |
| `src/datos/marketing.ts` · `marketingPara.ts` · `marketingBase.ts` · `marketingLibro.ts` · `pruebaLibro.ts` | Lecturas e historial (`'use server'`) · el envío con «Para»: conteo, lista y `enviarMailPara` (`'use server'`) · lo que comparten (`server-only`: `personasMarketing`, `limpiarFiltro`, `mandarA`) · actualización del libro · link real del libro para «Mandarme una prueba» (`server-only`) |
| `src/acciones/cohortes.ts` | Iniciar inscripción (Mercado Pago) y `completarInscripcion` (contraseña + datos → panel → mail 2) |
| `src/datos/cohortes.ts` | Tipos de cohorte, la cohorte abierta de la landing, lo del alumno (`obtenerMisCohortes`) y alta/edición/borrado/portada de cohortes (`'use server'`) |
| `src/componentesmapa/dashboard/AjustesCuenta.tsx` + `AjustesCuentaPagina.tsx` + `FilaAjuste` / `CambiarNombre` / `CambiarEmailEnLinea` / `CambiarPassword` · `app/(plataforma)/dashboard/ajustes` · `app/(plataforma)/mi-cuenta/ajustes` | «Ajustes de cuenta» (10/10/2026): nombre, email y contraseña en una sola pantalla, para el alumno y para el admin. `/dashboard/perfil` y `/dashboard/privacidad` redirigen |
| `src/componentesmapa/admin/GestionCohorte.tsx` + `admin/cohorte/{EncabezadoCohorte,MenuCohorte,ResumenCohorte}.tsx` · `src/dominio/cohortes/secciones.ts` | La gestión de una cohorte por secciones (Resumen, Clases, Contenido, Alumnos, Comunicación, Ajustes) con encabezado y «Qué falta» (10/10/2026). `ui/TextareaAuto.tsx` + `tipos/useAltoAutomatico.ts`: cuadros de texto que crecen solos |
| `src/datos/cohortesClases.ts` (`'use server'`) · `src/dominio/cohortes/grabacion.ts` | «Clases grabadas» del alumno (`/dashboard/cohortes/[id]/clases`, `componentesmapa/dashboard/ClasesGrabadas.tsx`): firma el video de Bunny solo para inscriptos confirmados, arma el `/preview` de Drive y guarda qué clases vio cada alumno (`cohorte_clases_vistas`, migración 0054). Lo puro (ID de Bunny suelto → `bunny:<biblioteca>/<id>`, tipo de grabación, embed de Drive) vive en el dominio (10/10/2026) |
| `src/datos/cohortesSesiones.ts` · `cohortesMateriales.ts` · `cohortesDuplicar.ts` · `cohortesInscriptos.ts` · `cohortesAvisos.ts` (`'use server'`) | Lo del admin por tema: sesiones, Meet, grabaciones y asistencia · materiales · duplicar una cohorte · inscriptos, invitaciones, reenvío del mail 2 y recordatorio de pago · aviso a la cohorte, aviso de grabación y funnel de pago. Dividido de `cohortes.ts` el 09/10/2026 |
| `src/datos/cohortesComun.ts` (`server-only`, sin `'use server'`) | `inscripcionesCrudasDe`, ayudante interno de varios archivos; no puede ser Server Action porque se podría llamar desde el navegador |
| `src/componentesmapa/admin/GestionCohorte.tsx` + `admin/cohorte/` | La pantalla `/admin/cohortes/[id]`: el archivo arma la página y cada panel (métricas, datos y portada, materiales, aviso, sesiones y asistencia, inscriptos, alta manual, mail de acceso) vive en su archivo |
| `src/datos/accesoCurso.ts` | Envía el mail «Acceso a tu curso» a UNA inscripción y registra el resultado. `server-only`, no es `'use server'` a propósito |
| `src/datos/reporteCompras.ts` + `src/dominio/compras/reporteCompras.ts` | El Excel de compras y pagos: una fila por compra o acceso (Producto: Cohorte / Ruta / Suscripción) o por cuenta que nunca compró. Las reglas de estado son puras y testeadas; el CSV usa `;` para abrir bien en Excel en español. Producto nuevo = una fuente más en `datos/` y un `estadoDe...` en `dominio/` |
| `src/datos/inscripcionesCohorte.ts` | `yaInscriptoConfirmado`: evita crear una segunda inscripción al invitar dos veces |
| `src/datos/resend.ts` | Los mails del sistema (nunca lanzan, devuelven `boolean`) |
| `src/datos/mercadopago.ts` | Checkout Pro: crea la preferencia y consulta el pago real |
| `src/componentesmapa/AlumnoShell.tsx` | Panel lateral del alumno; plegable en celular (barra de íconos + ☰), íconos en `dashboard/IconosPanel.tsx` |
| `src/componentesmapa/tipos/useRecargarAlVolver.ts` | Vuelve a pedir datos al volver a la pestaña (sin reloj, 08/10/2026): el alumno ve lo que el admin cambia sin recargar |
| `src/datos/meta.ts` | Manda el `Purchase` a Meta (Conversions API) al final del webhook de pagos; nunca puede afectar la compra |
| `src/dominio/marketing/meta.ts` + `src/componentesmapa/marketing/MetaPixel.tsx` + `src/ui/BannerCookies.tsx` | Pixel de Meta: reglas puras (consentimiento, rutas donde no se mide), carga condicionada y eventos, aviso de cookies (botón «Cookies» en el pie para retirarlo) |
| `src/dominio/cohortes/cursos.ts` | Lista corta de los cursos que se pueden pagar (`egc`, `ritmosfolk`): el `producto` que llega del formulario se valida acá; lo desconocido es `egc` |
| `src/ui/LegueroDemo.tsx` | El bombo legüero como juguete de la landing de Ritmos Folclóricos; marcado y estilos vienen de `APPS/BOMBO` (`marcado-demo.ts`, `estilos-demo.css`) |
| `src/datos/listaEsperaCurso.ts` | Anota en la cohorte del curso a quien dejó su mail en la lista de espera de esa landing (nunca lanza) |
| `src/ui/VideoLanding.tsx` + `src/datos/videoLanding.ts` | Video de la landing: portada + play; al tocar pide el enlace firmado de Bunny (respaldo: YouTube). Landing más rápida para tráfico de anuncios |
| `src/datos/bunny.ts` + `src/dominio/mapa/bunny.ts` | Videos de las clases en Bunny Stream: el dominio reconoce/normaliza (`bunny:<id>`), el servidor firma el enlace después del chequeo de acceso. `componentesmapa/curso/PlayerBunny.tsx` los reproduce |
| `src/dominio/analitica/{edtech,edtechArmado,edtechParan,escalera}.ts` · `src/datos/edtech/{lecturas,personas,escalera,cobros}.ts` · `src/acciones/{edtech,edtechEscalera}.ts` · `componentesmapa/admin/metricas/edtech/` | Métricas → **EdTech** (24/10/2026, modo principal de Métricas): personas (no porcentajes), etapas hasta la compra y después, escalera de valor por temáticas, dónde paran y pasos entre escalones. `edtechArmado` arma cada persona desde filas crudas (descarta lo de Juan en la primera línea); `datos/edtech/` lee con `leerTodo`/`enTramos`. Migraciones 0078 (actividad diaria), 0079 (cobros a mano) y 0080 (`escalera_items`). La sección «Escalera de valor» de los editores es `editor/SeccionEscalera.tsx` |
| `src/dominio/ventas/{cobroManual,ultimosCobros}.ts` · `src/datos/ventasManual.ts` 🔒 · `edtech/ModalCobro.tsx` | «Registrar cobro»: lo que Juan cobra por fuera de la plataforma, enlazado a la persona por mail. No usa `registrarVenta` ni toca Mercado Pago |
| `src/dominio/sprint/` · `src/datos/sprint/` · `src/acciones/sprint.ts` · `componentesmapa/admin/hoy/TableroUnificado.tsx` · `componentesmapa/admin/sprint/` · `widgets/Ficha*.tsx` + `BotonesFicha.tsx` | **Tareas y Sprint son un solo tablero** (17/11/2026, migración 0100): las misiones son tarjetas de `admin_tarjetas` con sprint, campaña y tipo opcionales; la franja del sprint se edita, elimina y cierra (cierre opcional); `?modo=sprint` abre Tareas. Ideas queda aparte (`TableroModos.tsx`) |
| `src/dominio/calendario/` · `src/datos/calendario/` · `src/acciones/calendario.ts` · `componentesmapa/admin/calendario/` · `app/api/calendario/[token]/route.ts` | El **Calendario** (`/admin/calendario`, migraciones 0082 y 0083): bloques que no se pisan (regla en `solapamiento.ts`, comprobada otra vez en el servidor), clases 1 a 1 y de cohorte (estas salen de `cohorte_sesiones`), bandeja, categorías y el enlace `.ics` de solo lectura para Google (token con hash, revocable) |
| `supabase/migrations/0085_subrutas.sql` · `0086_pedidos.sql` · `0087_siguiente_paso.sql` | Subrutas (`subrutas`, `subruta_cursos`, `subruta_enrollments` con 1 año de acceso), precios de venta de subrutas/rutas/suscripción (`precios_venta`), landings editables (`landings_venta`), pedidos pagados por Mercado Pago (`pedidos`) y la oferta «lo próximo» (`siguiente_paso`). Ninguna toca tablas existentes: sin correrlas, el sitio sigue igual |
| `src/dominio/mapa/{subrutas,landingVenta}.ts` · `src/datos/mapa/{subrutas,subrutasAdmin,subrutasContenido,grupoCurso,landingVentaDatos}.ts` · `componentesmapa/admin/AccesoSubrutas.tsx` | Subrutas: acceso por curso (suscripción, ruta o la subruta que lo contiene), candado por nivel dentro de la subruta (`grupoDelCurso`), editor y asignación a mano desde Personas. `leerSubrutas` y compañía son tolerantes a la migración sin correr |
| `src/dominio/membresia/{membresia,suscripcionMp}.ts` · `src/datos/{membresiaBase,membresiaAdmin,membresiaOferta,suscripcionesMp}.ts` 🔒 · `src/acciones/compras.ts` · `src/app/api/cron/suscripciones/` · `componentesmapa/editor2/ConfigMembresia.tsx` | **La membresía** (04/11/2026, `docs/PLAN_MEMBRESIA.md`): reglas puras (prueba de 15 días, socios fundadores, fecha de corte, puertas, a dónde lleva «Comunidad»), configuración en `admin_preferencias` (clave `membresia`), y el **débito automático de Mercado Pago** (`suscripciones_mp`, 0112): se re-consulta la suscripción a la API y el acceso se deja al día; `subscriptions.expires_at` sigue decidiendo el acceso. Apagada de fábrica. Tutorial: `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md` |
| `src/app/(marketing)/{membresia,armonia,club-del-rasgueo}/` · `componentesmapa/membresia/` · `contenido/membresia.ts` | Las tres landings clon de la membresía (`LandingMembresia`, una por puerta; `/club-del-rasgueo` es la landing de interés si la membresía está apagada). Los textos son un borrador de Juan en `contenido/membresia.ts` |
| `src/dominio/panel/muro.ts` · `src/datos/comunidadMuro.ts` · `componentesmapa/dashboard/MuroAnuncios.tsx` | El widget «Anuncios» de Mi panel (muro de los anuncios de la comunidad que cada persona puede leer) |
| `src/dominio/analitica/puertasMembresia.ts` · `src/datos/widgetsPuertasMembresia.ts` | Métricas: «Qué puerta vende más la membresía» (solo ventas con recorrido) |
| `src/acciones/compras.ts` · `src/datos/{pedidos,pedidosConfirmar,productoVenta,ventasAbiertas}.ts` · `src/dominio/ventas/{precios,pedidos,mensajes}.ts` · `componentesmapa/compra/PaginaCompra.tsx` · `app/(marketing)/comprar/` 🔒 | Cobro de subrutas, rutas y suscripción: reutiliza `PagoInscripcion` y el webhook (rama `pedido-<id>`). Ver `docs/reglas/areas-criticas.md` |
| `src/datos/regaloMinicurso.ts` · `regaloReapertura.ts` · `regaloEnvios.ts` · `src/dominio/regalo/regalo.ts` · `src/ui/{ReproductorMinicurso,CierreMinicurso,PedirLinkMinicurso,CtaComunidad}.tsx` · `componentesmapa/editor/VistaPreviaMinicurso.tsx` | **Mini-curso en una página** (0095): acceso por código personal y plazo de 72 h, reapertura de una persona (sin tabla: un envío `minicurso_reapertura:…`), mails de bienvenida y cierre, vista previa en Contenido → Regalo |
| `src/dominio/marketing/mensajesPanel.ts` · `src/datos/{mensajesPanelAdmin,mensajesPanelHistorial}.ts` · `src/datos/mapa/{mensajesPanelAlumno,mensajesPanelRespuestas}.ts` · `componentesmapa/admin/marketing/{SelectorCanal,MensajesDelPanel}.tsx` · `src/datos/mensajesPanelAviso.ts` · `src/dominio/mensajes/lista.ts` · `componentesmapa/dashboard/{MensajesPanel,TarjetaMensaje,MensajeDeJuanItem,ConsultaItem,CuestionarioDeMensaje,useMensajesNuevos}.tsx` | **Mensajes de Juan al panel** (0096): canal Mail · Panel · Ambos en Redactar, cuestionario embebido, hilo de respuestas, aviso en la campanita y número en el menú; la pantalla Mensajes es una lista con fichas (5 a la vista, el resto en Historial) |
| `src/dominio/comunidad/video.ts` · `src/datos/bunnyDesafios.ts` · `src/acciones/comunidadVideo.ts` · `componentesmapa/comunidad/{SubidaVideo,subirATus,VideoMensaje}.tsx` | **Desafíos con video** (0098): subida directa a Bunny (TUS firmada por el servidor), duración medida por Bunny, consentimiento, `Responder con video` |
| `src/dominio/calendario/{comunidad,vistaComunidad}.ts` · `src/datos/calendario/{lecturaComunidad,publicacion}.ts` · `src/acciones/calendarioComunidad.ts` · `app/(plataforma)/comunidad/calendario/page.tsx` · `componentesmapa/comunidad/calendario/` · `componentesmapa/admin/calendario/{PublicarEnComunidad,CohorteEnComunidad}.tsx` | **Calendario de la comunidad** (0099): vistas semana y mes de solo lectura, lo que Juan agrega desde su calendario y las cohortes que no oculta (ajuste `cohortes_ocultas_comunidad`). Al tocar un día se abre `VentanaEvento` con «Ir a la clase» / «Ver clase» (`botonDeClase`) |
| `src/datos/calendario/lecturaVivos.ts` · `app/(plataforma)/comunidad/vivos/page.tsx` | **Vivos** (0101, `calendario_eventos.video_url`): las clases en vivo grabadas, solo para ver; el enlace de Bunny se firma en el servidor (`datos/bunny.ts`). El ID se carga en `DetalleBloque` del Calendario del admin |
| `src/dominio/analitica/ventaRutas.ts` | Las etiquetas de medición de rutas, subrutas, mapa y «lo próximo» (`ruta-5_comprar_completa`, `subruta-3_hero_comprar`, `mapa_filtro_nivel`, `curso-12_siguiente_paso_ir`) |
| `src/estilos/tokens.css`, `global.css` | La paleta y el sistema visual real, portados de `JNGUITARRA_V1` |
| `src/estilos/plataforma.css` | Tailwind v4 + los tokens de `JNGUITARRA_MAPA`, contenido a `.plataforma` |

## Qué NO va acá (ni en ningún otro lado del repo)

- **El sitio publicado.** Eso es `JNGUITARRA_V1` hasta que esto lo reemplace.
- **Claves secretas.** Ninguna en el código ni commiteada. `service_role` y el secreto de Turnstile
  van a `.env.local` en desarrollo y al panel de Vercel en producción.
- **Contraseñas de otras personas.** Nada del rate limiting ni del panel de admin necesita leerlas:
  Supabase las hashea y no las expone en ninguna consulta.
- **Reglas de negocio nuevas.** Se portan desde el inventario de `ARCHIVO/JNGUITARRA_V2/docs/archivo/inventario-backend.md`, no se
  inventan.
