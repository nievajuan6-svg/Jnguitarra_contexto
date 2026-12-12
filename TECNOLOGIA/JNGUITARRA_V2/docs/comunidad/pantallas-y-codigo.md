# Pantallas y código: del prototipo a este repo

Cómo se traduce cada pieza del prototipo (`docs/comunidad/prototipo/`) a la arquitectura de `JNGUITARRA_V2`
(`docs/arquitectura.md`): **`app/` solo rutea, la lógica vive en `dominio/`, solo `datos/` habla con Supabase y servicios
externos, las Server Actions delegan, y cada archivo hace una cosa (~200 líneas de tope)**. Los nombres son propuestas.

## 1. Rutas

| URL | Qué es | Dónde | Notas |
|---|---|---|---|
| `/comunidad` | **La entrada y la nueva casa de la comunidad** (hoy es la landing de venta, que se borra entera el día de la apertura) | Hoy `src/app/(marketing)/comunidad/page.tsx` (se borra). Después `src/app/(plataforma)/comunidad/page.tsx` | Solo redirige: sin sesión el middleware manda al login (`volverA`); con sesión, a `/comunidad/general`. El botón «Comunidad» del menú (`nav.json`) no cambia |
| `/comunidad/[canal]` | La comunidad (menú + canal) | `src/app/(plataforma)/comunidad/…` — nueva, con `layout.tsx` propio (`ComunidadShell`) | **Dinámica** (necesita saber quién es). Se agrega `'/comunidad'` a `RUTAS_PROTEGIDAS` |
| `/comunidad/admin/hoy` | Pendientes de la comunidad (solo Juan) | `src/app/(plataforma)/comunidad/admin/hoy/page.tsx` — nueva | **Dentro de la comunidad, no en `/admin`.** Llama a `esAdmin()` y responde `notFound()` a quien no lo es |
| `/comunidad/admin/panel` | Panel de administración (solo Juan) | `src/app/(plataforma)/comunidad/admin/panel/page.tsx` — nueva | Pestañas por parámetro (`?pestana=`); mismo resguardo. Se agrega `'/comunidad/admin'` a `RUTAS_PROTEGIDAS` |

- **`/admin` no recibe nada** (decisión de Juan, 06/10/2026): ni entrada en `AdminSidebar`, ni pantallas, ni alertas en su Hoy. Los accesos de administración aparecen en el menú de la comunidad, como un grupo "Administración" que solo ve Juan.
- `RUTAS_PROTEGIDAS`: hasta la apertura, `'/comunidad'` y `'/comunidad/admin'` (la landing sigue pública); el día de la apertura se reemplazan por **`'/comunidad'`**, que cubre todo. Así un visitante va al login y **vuelve** a la comunidad (`volverA`; la acción de login solo lo respeta para rutas protegidas).
- **Interruptor `COMUNIDAD_ABIERTA`** (`src/contenido/comunidad.ts`): apagado, la comunidad responde «no encontrado» a todos menos al admin y el panel del alumno no muestra el enlace. Se enciende el día de la apertura.
- `src/dominio/acceso/rutas.ts` compara **por segmento** (`/comunidad` no atrapa `/comunidad/contacto`). Es la **única** lista de rutas protegidas.
- Dos grupos de rutas pueden aportar al mismo segmento `/comunidad` (landing en `(marketing)`, app en `(plataforma)`) mientras ninguna URL
  final tenga dos páginas. Pasar de un grupo al otro es una carga completa si tienen layouts raíz distintos: es lo esperado.
- **Un solo `AlumnoShell`:** el panel del alumno ya tiene su barra inferior en celular. La comunidad usa su **propio** `ComunidadShell` (con la
  suya) para no tener dos barras ni tocar `AlumnoShell` más que para **un link "Comunidad"** y la **campanita**.


## 2. Capas


| Capa | Archivos propuestos | Qué hace |
|---|---|---|
| `src/dominio/comunidad/` (puro, con tests) | `permisos.ts`, `categorias.ts`, `antispam.ts`, `sanciones.ts`, `noLeidos.ts`, `agruparMensajes.ts`, `plantillaReglas.ts`, `actividades/*.ts` (corrección de examen, estados de intento), `entregas/*.ts` (fechas de borrado) | Todas las reglas de `acceso-y-permisos.md`. **Sin internet ni Supabase.** |
| `src/datos/` (`server-only`) | `comunidad.ts`, `comunidadModeracion.ts`, `comunidadAvisos.ts`, `comunidadActividades.ts`, `comunidadEntregas.ts`; `bunny.ts` gana subida firmada y `borrarVideo()` | Único lugar que habla con Supabase/Bunny. Arma la pertenencia leyendo `cohorte_inscripciones`, `enrollments`, `subscriptions` (reutilizar `tieneAccesoARuta` de `datos/mapa/acceso.ts`) |
| `src/acciones/comunidad.ts` (y por área) | Server Actions | Validan con `zod`, **toman el id de la sesión**, verifican la sesión por su cuenta (el middleware no revalida los POST de Server Actions), aplican límite de pedidos (`src/datos/supabase/seguridad.ts`) y delegan |
| `src/contenido/comunidad.ts` | Constantes | Plantillas de canales de una ruta o cohorte, motivos de moderación, duraciones, texto base de las reglas (la semilla) |
| `src/componentesmapa/comunidad/` | Componentes | Ver §3 |
| `src/estilos/` | `comunidad-panel.css` (o clases Tailwind v4 dentro de `.plataforma`) | Estilos de la comunidad; no mezclar con `comunidad.css` (landing) |

Agregar un servicio externo (Bunny) = **un solo archivo** de envoltorio. Los errores esperados no son excepciones; el detalle interno no sale al
usuario (`docs/reglas/backend.md` §3). Para varias lecturas por pantalla, un solo pedido en paralelo en el servidor
(patrón `datos/pantallasAdmin.ts` + `datos/mapa/juntarPartes.ts`).

## 3. Del prototipo a la web, archivo por archivo

| Prototipo | Qué hace | En la web |
|---|---|---|
| `datos.js` | Datos de ejemplo, roles, plantillas de canales, reglas, usuarios | Semilla SQL de la migración + `src/contenido/comunidad.ts`. **Los datos de ejemplo no pasan** |
| `permisos.js`, `categorias.js` | Quién lee, escribe, y la categoría de cada persona | `dominio/comunidad/permisos.ts` y `categorias.ts` (con tests) |
| `app.js` | Estado, menú generado, plegado, "Ver como" | `ComunidadShell` + `MenuComunidad.tsx` (cliente) + estado en el servidor; "Ver como" por parámetro validado en servidor |
| `chat.js` | Mensajes: avatar, agrupar por autor y día, responder, fijar, retenidos | `Chat.tsx`, `Mensaje.tsx`, `Compositor.tsx`; agrupación pura en `dominio/comunidad/agruparMensajes.ts` |
| `noleidos.js` | Contador y aviso emergente | `dominio/comunidad/noLeidos.ts` + `comunidad_lecturas` + un componente de avisos emergentes |
| `avisos.js` | Campanita y aviso emergente | `CampanaAvisos.tsx` (en `AlumnoShell` y en `ComunidadShell`) + `datos/comunidadAvisos.ts`. Seguir el patrón de la burbuja de mensajes (`cantidadMensajesNuevos`, `textoBurbuja`) |
| `moderacion.js`, `antispam.js` | Sanciones, reportes, antispam | `dominio/comunidad/sanciones.ts`, `antispam.ts` + `datos/comunidadModeracion.ts` + acciones |
| `hoy.js` | Pendientes de la comunidad | Pantalla `/comunidad/admin/hoy`, **dentro de la comunidad**. **No** se suma al Hoy de `/admin` ni a `alertasHoy.ts` |
| `canales.js`, `panel.js` | Editor de espacios y canales; pestañas | `/comunidad/admin/panel`: pestañas Espacios, Actividades, Moderación, Antispam, Analytics, Respuestas rápidas. Se pueden importar `ConfirmDialog.tsx`, `AdminEmptyState.tsx`, `AdminDataTable.tsx` (están en `componentesmapa/admin/`) |
| `analitica.js` | Cifras y gráficos | Pestaña Analytics con `GraficoBarras.tsx` y `AdminStatCard.tsx` ya existentes; datos reales de las tablas y de `eventos_uso` |
| `actividades.js`, `editor-actividades.js` | Examen, juego, video; editor | Fase 3 |
| `entregas.js` | Entregas, clases en vivo, material | Fase 4. **Clases en vivo y material se leen** de lo que ya carga Juan en `cohorte_sesiones` y `cohorte_materiales` |
| `reglas.js` | Canal de reglas y plantilla | Canal `reglas` **dentro** de la comunidad (lo lee todo el que entra; lo edita Juan en el panel); la plantilla es la semilla. **No hay página pública de reglas** |
| `inferior.js` | Barra inferior en celular | `BarraInferior.tsx` dentro de `ComunidadShell` |
| `iconos.js` | Íconos de trazo propios + íconos de marca | `src/ui/IconoCanal.tsx` (los trazos de `TRAZOS` van tal cual) + `src/contenido/iconos-rutas.ts` para los de marca |
| `tema.js` | Tema claro/oscuro | Fase 5, solo si Juan lo confirma (el sitio hoy es oscuro) |

## 4. Íconos y marca

- **Íconos de rutas y categorías:** los **mismos** del mapa, de `src/contenido/iconos-rutas.ts` (`public/imagenes/iconos-rutas/`); el
  prototipo los lee de ahí. Asignación: cada ruta, su ícono; los cinco "sobrantes" (flecha, onda, rama, rayo, reloj de arena) para lo
  demás: **Inicio = rama, Juegos y exámenes = rayo, cohortes = reloj de arena, Administración = onda, categorías nuevas = flecha**.
  `esIconoValido` evita guardar cualquier texto como ícono.
- **Íconos de canal y botones:** SVG de trazo propios, sin emojis (se ven distinto en cada sistema). `iconos.js` → `TRAZOS`.
- **Colores y formas:** `src/estilos/tokens.css` (naranja `#FF7A1A`, `--naranja-2`, fondos `--bg-1/2/3`, `--texto`, `--texto-2`, niveles de
  curso) y la **forma firma** `--radio-firma` (esquina superior izquierda recta, la púa). En `.plataforma` los equivalentes son los de
  `src/estilos/plataforma.css` (`--color-naranja`, `--color-bg-principal`, `--color-texto-1`…). Tipografías: Montserrat (títulos) e Inter (texto), ya cargadas con `next/font`.
- **Categorías de persona:** colores de nivel (cohorte naranja, ruta azul, suscriptor violeta, **libro dorado** —`--estado-destacado`—, gratis gris); el texto usa las variantes claras.
  El rojo es **solo para errores**.
- **Imágenes:** `next/image` con medidas reales (`npm run medidas`) y `loading="lazy"`.

## 5. Comportamientos de pantalla a reproducir

**Menú:** categorías → espacios → canales; los espacios propios arrancan abiertos y el resto plegado; **lo que se abre queda abierto hasta
que la persona lo cierre** (entrar a un canal deja abierto su grupo); candado en cohortes ajenas; encabezados "Rutas" y "Cohortes"; contador
de sin leer por canal y, si el grupo está plegado, en el grupo.

**Chat:** avatar con iniciales (colores de la marca; el de Juan, la púa), mensajes seguidos del mismo autor se juntan, separadores por día
("Hoy", "Ayer"), acciones al pasar el mouse (siempre visibles en pantallas táctiles), citas al responder, fijados arriba, mensajes eliminados con
aviso, borrar/sancionar con **confirmación en dos pasos**, respuestas rápidas para Juan, y a Juan se le muestra la categoría de cada autor.

**Celular (≤ 700 px):** barra inferior con Inicio, Tareas (o Juegos), Avisos y Espacios; el menú abre como cajón; sin desborde horizontal; las acciones
de cada mensaje siempre a la vista.

**Administración (dentro de la comunidad, solo Juan):** pestañas con número de pendientes (Moderación, Antispam); espacios con orden por flechas (también canales), ícono elegible, "Visible" en rutas,
ciclo de cohorte (Finalizar → Archivar → Restaurar), alta con formularios que aparecen solo al pedirlos; respuestas rápidas con **botón Guardar** ("Sin
guardar" mientras haya cambios, Enter guarda, Escape vuelve).

**Accesibilidad:** controles con `aria-label`, foco visible, contraste del texto secundario, `prefers-reduced-motion`, y `[hidden]` que **siempre**
oculta (una regla de `display` no puede pisarlo).

## 6. Qué se reutiliza y qué no se reescribe

- Se **reutiliza**: `tieneAccesoARuta` y el criterio de `acceso.ts`; `esAdmin()`/`perfilActual()`/`usuarioActual()`; `ConfirmDialog`, `AdminEmptyState`,
  `AdminDataTable`, `AdminStatCard`, `GraficoBarras`/`GraficoLinea`; `useRecargarAlVolver`; `iconos-rutas.ts`; Resend **no** (no hay mails).
- **No se toca:** el JSX de `componentesmapa/` portado, los archivos de pagos/mail/login, `datos/cohortes.ts`, las tablas de cohortes/pagos/perfiles.
- **Cada acción de moderación** escribe su registro; **cada migración** pasa por el checklist de `modelo-de-datos.md`.
