# CLAUDE.md — manual general del proyecto

Manual general de `JNGUITARRA_V2`. Información verificada en el repo el 15/09/2026; herramientas y ayuda guiada actualizadas el 29/09/2026; migraciones, panel admin y Ritmos Folclóricos al 18/10/2026; Métricas EdTech, Sprint y Calendario al 24/10/2026.
Para el **cómo** técnico detallado, la fuente de verdad es `docs/reglas/`; para las
reglas de trabajo con agents, `AGENTS.md`; esto es el mapa de qué es el proyecto.

## Stack real

| | |
|---|---|
| Framework | Next.js 15 (App Router, React 19, React Server Components) |
| Lenguaje | TypeScript 5.9 (`tsc --noEmit` via `npm run typecheck`) |
| Base de datos | Supabase (Postgres): Auth + Storage + Row Level Security |
| Cliente Supabase | `@supabase/ssr` (sesión en cookies) |
| CSS | Tailwind CSS v4 (solo en `.plataforma`, ver `src/estilos/plataforma.css`) + CSS a mano en `src/estilos/` |
| Pasarela de pago | Mercado Pago — Checkout Pro (`src/datos/mercadopago.ts` + webhook) |
| Email | Resend (`src/datos/resend.ts`) |
| Anti-bots | Cloudflare Turnstile (registro, validación en servidor) |
| Hosting | Vercel (deploy automático desde `main`, funciones serverless, cron) |
| Tests | Vitest (unit/integration) + Playwright E2E (`e2e/proteccion.spec.ts`) |

Scripts: `npm run dev|build|start|lint|typecheck|test|test:watch|test:e2e|medidas`
(`medidas` regenera ancho/alto de imágenes en `src/contenido/medidas-imagenes.ts`;
`prebuild` lo corre solo antes de cada build).

## Arquitectura

La regla que ordena todo: **`app/` solo rutea y compone pantalla. La lógica vive afuera.**

| Carpeta | Qué es | Puede saber de… |
|---|---|---|
| `src/app/` | Solo ruteo y composición (grupos `(marketing)`, `(acceso)`, `(herramientas)`, `(plataforma)` — no aparecen en la URL) | de todo lo de abajo |
| `src/dominio/` | Reglas de negocio, puro, sin internet ni Supabase | de nada |
| `src/datos/` | El único lugar que habla con Supabase, servicios externos y cabeceras HTTP | de `dominio/` |
| `src/acciones/` | Server Actions: reciben el formulario y delegan | de `dominio/` y `datos/` |
| `src/componentesmapa/` | Plataforma de rutas/cursos/clases **portada** de `JNGUITARRA_MAPA`, casi sin tocar | de `datos/mapa/` |
| `src/herramientas/` | Las 3 herramientas gratis (`marcado.ts`, HTML crudo verbatim) + el contenido de su ayuda guiada (`ayuda.ts`; motor común en `public/herramientas/comun/`, ver `docs/reglas/ayuda-guiada.md`) | de `dominio/` |
| `src/ui/`, `src/estilos/`, `src/contenido/` | Componentes visuales, estilos, textos/datos del sitio público | de nada |

Detalle por carpeta y archivo: `docs/arquitectura.md`.

### Dónde vive cada cosa

- **Lógica de negocio →** `src/dominio/` (roles, niveles, acceso, usando YouTube, cohortes, seguridad).
- **Componentes →** `src/ui/` (sitio público), `src/componentesmapa/` (plataforma portada) y `src/app/**/*.tsx`.
- **APIs →** Server Actions en `src/acciones/` y API routes en `src/app/api/` (webhooks, cron, certificado).
- **Supabase →** `src/datos/supabase/` (`servidor.ts`, `admin.ts`, `middleware.ts`, `sesionNav.ts`, `seguridad.ts`, `storage.ts`) + datos de la plataforma en `src/datos/mapa/`.
- **Servicios externos →** `src/datos/mercadopago.ts`, `src/datos/resend.ts`, `src/datos/turnstile.ts`.
- **Migraciones de la base →** `supabase/migrations/` (0001…0101, numeradas, se ejecutan a mano en el SQL Editor y se anotan en `registro_migraciones`; auditoría en `supabase/verificar_migraciones.sql`; el «Estado del sistema» del panel lista las pendientes; cada migración nueva se suma a `MIGRACIONES_CONOCIDAS` en `dominio/sistema/estado.ts`).
- **La puerta del sitio →** `src/middleware.ts` delega en `src/datos/supabase/middleware.ts`; la **única** lista de rutas protegidas es `src/dominio/acceso/rutas.ts`.

## Convenciones

- **Todo en español**: código, comentarios, commits. Los comentarios explican el **porqué**, no el qué.
- **Capas**: una server action nueva valida su input con `zod` y delega; el envoltorio de un servicio externo es un solo archivo.
- **Errores servidor→cliente**: prefijo `ErrorDespacho` en `src/datos/mapa/errorDespacho.ts` codifica el `status` en el `.message` (RSC no preserva clases). Del lado cliente se lee con `ApiError`/`leerErrorDespacho()` en `src/componentesmapa/tipos/api.ts`. **No** `instanceof` del lado cliente.
- **Links que carga el admin** (Meet, grabación, material, video, accesos rápidos...): siempre por `normalizarEnlaceWeb` / `normalizarLinkMeet` / `normalizarVideo` (`src/dominio/mapa/`) antes de guardar, y también al leer. Nunca guardar lo que llega tal cual. Ver `docs/reglas/backend.md` §2.7.
- **Roles**: los 4 roles (`gratis`/`ruta`/`suscriptor`/`admin`) viven en `src/dominio/cuentas/roles.ts`. No se hardcodea una lista de roles en otro lado.
- **El identificador del usuario sale de la sesión, nunca de lo que manda el navegador.**
- **Archivos chicos**: un archivo, una responsabilidad (~200 líneas tope).
- **Días y semanas de Métricas: hora de Argentina**, nunca la del servidor (Vercel está en UTC, 3 h adelantado): usar `src/dominio/analitica/horaArgentina.ts`. Los tests de fechas usan instantes con `-03:00` explícito.
- **Regla de oro de los errores**: un error esperado no es excepción; nunca se traga un error en silencio; el detalle interno nunca sale al usuario.
- **imágenes**: `next/image` con medidas reales de `src/contenido/medidas-imagenes.ts` y `sizes`; `loading="lazy"` salvo LCP.
- **Regla de una página**: estática por defecto; dinámica solo si necesita saber quién es el usuario.
- **No reescribir lo portado**: el JSX de `componentesmapa/` y el marcado de `herramientas/*/marcado.ts` (busca por `id` el script de `public/herramientas/*.js`) solo se tocan si el cambio lo pide explícitamente.

## Panel de admin (24/10/2026)

- **Regla de Juan (07/11/2026): todo link y botón nuevo que ve la gente se mide** (`data-analitica`, o `data-sin-medir="motivo"`), y toda página o campaña nueva suma sus links con utm en `LINKS_MEDIDOS`. Lo hace cumplir `dominio/analitica/linksMedidos.test.ts`; detalle en `docs/reglas/metricas.md` § «Todo link nuevo, medido».
- **Métricas abre en EdTech** (`?modo=edtech`, por defecto): mira personas, nunca porcentajes; «Por pregunta» y «Por producto» siguen como siempre. Regla para todo número nuevo: `docs/reglas/metricas.md` (etiqueta en el catálogo, excluir las cuentas propias, caso en `supabase/pruebas_metricas.sql`).
- **Tablero con modos** (`/admin?modo=tareas|ideas`): Ideas se mudó adentro. **Tareas y Sprint son un solo tablero** (17/11/2026): las misiones son las tarjetas de Tareas (`admin_tarjetas`), y el sprint y las campañas de color son una capa encima que filtra el tablero.
- **Calendario** (`/admin/calendario`) editable y sin eventos que se pisen; Google lo lee por un enlace `.ics` de solo lectura.
- **Ficha única 💡🎯📅** (`widgets/BotonesFicha.tsx`): una idea, una misión del Sprint o un bloque del Calendario, cada uno con el dato de origen.

## Comunidad y embudo gratis (17/11/2026)

- **Mini-curso** (`/regalo/minicurso/[código]`): UNA página con los 4 videos (reproductor único), visible 72 h desde que la persona dejó su mail (`accesoMinicurso`); 2 mails (bienvenida y cierre a los 3 días). Un admin entra siempre; «Reabrir el mini-curso» (ficha de la persona) le da otro plazo a UNA persona. Se previsualiza en Contenido → Regalo → «Ver el reproductor».
- **Mensajes de Juan al panel** (Marketing → Redactar: Mail · Panel · Ambos, con cuestionario opcional): tablas `mensajes_panel*` (0096); el alumno los ve y responde en `/dashboard/mensajes`. La baja de mails **no** corta el panel.
- **Comunidad:** «Se puede comentar» por canal (0097); **Desafíos** = un canal con «Videos» prendido, video de hasta 30 s subido directo a Bunny (biblioteca propia, `datos/bunnyDesafios.ts`; la duración la mide Bunny en el servidor); se pueden corregir las fotos, el botón y los archivos de un mensaje.
- **Calendario de la comunidad** (`/comunidad/calendario`, semana y mes): muestra lo que Juan **agrega** desde su calendario (👥 Comunidad: agregar, confirmar, sacar; avisos de campanita y mail como **opciones**) y las clases de las cohortes (una tilde por cohorte). Consulta aparte (`lecturaComunidad.ts`): jamás llegan notas, alumnos ni clases 1 a 1.
- **Regla de Juan para todo esto:** lo que figura o avisa es lo que él elige, con un control **visible** y avisos **opcionales** (nada sale solo sin una casilla).

## Membresía (04/11/2026)

Una sola membresía en tres accesos (09/11/2026, opción B): **mensual con débito automático de Mercado Pago** (solo Argentina) y **3 meses / 1 año de pago único** por Checkout Pro. Sin prueba gratis ni «Ruta única»; las cuentas anteriores a «cuentas nuevas desde» tienen acceso a la membresía (rutas, vivos y comunidad) hasta la fecha de corte; sin fecha cargada no queda nada abierto (10/11/2026). **Apagada de fábrica**: con el interruptor apagado la web se comporta como antes. Plan, estado y pasos: `docs/PLAN_MEMBRESIA.md`; qué hacer en Mercado Pago y cómo comprobar el cobro: `docs/TUTORIAL_MERCADOPAGO_SUSCRIPCIONES.md`; el mapa de los cinco sistemas de venta (rutas, subrutas, membresía, libro, cohortes): `docs/sistemas-de-venta.md`.
- Las reglas viven en `src/dominio/membresia/` (puro); el cobro en `src/datos/suscripcionesMp.ts` 🔒 (zona de pagos: se re-consulta la API, **nunca se da acceso sin un cobro comprobado**); el acceso lo sigue decidiendo `subscriptions.expires_at`.
- Hay **tres landings clon** (`/membresia`, `/club-del-rasgueo`, `/armonia`) más cada `/ruta/[id]`: todas muestran las mismas tres tarjetas (`landingventa/PlanesAcceso.tsx`) y llevan a la misma pasarela. Su copy es de Juan (`contenido/landing-ruta.ts` y `contenido/membresia.ts`).
- «Mi progreso» se llama **«Mi panel»** (la ruta `/dashboard/progreso` y las etiquetas `progreso_*` no cambian). Un precio se carga en un solo lugar: Contenido web → Mapa de cursos → Membresía.

## Integraciones críticas

Estas tres áreas mueven dinero, acceso y mails. Cualquier cambio se documenta en
`docs/bitacora.md` **aunque el motivo parezca obvio**, y se compara contra el punto
de retorno `v-estable-pagos-mail-login-2026-09-14` (tag `v-estable-pagos-mail-login-2026-09-14`,
rama `backup/pagos-mail-login-2026-09-14`). Detalle completo: `docs/reglas/areas-criticas.md`.

- **Autenticación / usuarios / sesión**: Supabase Auth vía `@supabase/ssr`. Server Actions en
  `src/acciones/auth.ts` con rate-limiting por IP (`src/datos/supabase/seguridad.ts`) y Turnstile.
  El middleware renueva la sesión en cada pedido; cookies gestionadas por Supabase (mitigado por
  HTTPS + HSTS de Vercel). Cobertura real: E2E (`npm run test:e2e`), sin test unitario.
- **Acceso al contenido**: RLS en todas las tablas + `src/datos/mapa/acceso.ts` (a la carta vigente
  O suscripción activa). Roles: `src/dominio/cuentas/roles.ts`.
- **Flujo de una cohorte (dos mails)**: pago (Mercado Pago) → mail 1 con el link al formulario → el alumno
  completa `/inscripcion/completar` y entra a su panel → mail 2 «Acceso a tu curso» (botón permanente +
  instrucciones), enviado por `src/datos/accesoCurso.ts`, que registra a quién le llegó
  (`acceso_enviado_en`, migración 0029); el admin lo reenvía desde `/admin/cohortes/[id]`. Al entrar a
  `/dashboard`, quien tiene cohorte va directo a su panel. Sin links a plataformas externas en panel ni mails.
- **Cohortes**: `src/acciones/cohortes.ts` (flujo de compra e inscripción), `src/datos/cohortes.ts`,
  panel en `/admin/cohortes` y alumno en `/dashboard/cohortes`. Cron diario de recordatorios
  (`src/app/api/cron/recordatorios-cohorte/route.ts`, protegido con `CRON_SECRET`).
- **Pagos / Mercado Pago**: Checkout Pro en `src/datos/mercadopago.ts`; webhook en
  `src/app/api/webhooks/mercadopago/route.ts` (valida firma HMAC, guarda **todo** aviso, nunca
  habilita acceso solo por el aviso: re-consulta el estado real del pago). Idempotencia obligatoria.
  Otra vía: `webhooks/tiendup-sale/route.ts`. Tests: `mercadopago.test.ts` +
  `webhooks/mercadopago/route.test.ts`.
- **Webhooks**: formato **nuevo** (webhook, query `data.id`, firma verificable) y **IPN** (viejo,
  query `id`, su `x-signature` NO se puede validar) — se distingue mirando `data.id`, no el header.
- **Email / Resend**: `src/datos/resend.ts` nunca lanza (devuelve `boolean`). Confirmación de
  pago, recordatorio de clase, avisos del admin. Sin test todavía → prueba manual contra casilla
  real, anotada en la bitácora.
- **Supabase**: RLS activa en todas las tablas; `service_role` solo del lado servidor, lo usa
  únicamente `src/datos/supabase/admin.ts`; clientes server-side centralizados en `src/datos/supabase/`.

## Principios

1. Reutilizar lo que ya existe antes de crear algo nuevo; no duplicar.
2. No modificar arquitectura sin justificarlo (y anotar el porqué).
3. La autorización real vive en el servidor; ninguna clave secreta toca el navegador.
4. Verificá el impacto antes de tocar integraciones críticas (pagos/mail/login): diff contra el punto de retorno.
5. Mantener compatibilidad: no romper contratos, patrones ni comportamiento existente "de paso".
6. Un cambio deja su huella: entrada en `docs/bitacora.md`, y si toca reglas, el cambio va a `docs/reglas/`.
7. Decisión de librería externa → validar contra Context7 con la versión correspondiente y dejar la referencia.
8. Los arreglos y las auditorías van separados: primero se reporta y se prioriza, después se arregla.
9. **PC primero, web liviana (Juan, 13/11/2026):** todo proyecto o función nueva prioriza el flujo de trabajo en la PC (con «Sincronizar» a mano) y no gasta CPU de Vercel salvo que sea imprescindible (login, pagos, comunidad, lo que reacciona a personas). Antes de construir algo en la web hay que decir qué consumo suma y por qué no puede ir a la PC. Regla completa: `docs/reglas/servidores.md` §0.
10. **Hacer EXACTAMENTE lo que Juan pide (REGLA DE ORO, 13/11/2026).** Nada de sumar, quitar o reemplazar por iniciativa propia (pantallas, botones, opciones, scripts, documentos): si algo conviene, se **avisa y se pregunta antes** y se espera. La versión más chica que cumple lo pedido. Una consulta o explicación no autoriza a construir. Es sobreingeniería que Juan después tiene que pedir que se saque. Regla completa en el `CLAUDE.md` raíz.

## Fuentes (y fuente de verdad)

- `docs/reglas/` → **cómo** se construye (seguridad, servidores, backend, integraciones, áreas críticas). Si una regla nueva aparece, se escribe ahí, no en un plan.
- No duplicar acá lo que ya está documentado en `docs/reglas/` ni en `AGENTS.md`: este archivo referencia, no repite.
- `docs/arquitectura.md` → mapa del repo. `docs/bitacora.md` → registro de cambios vigente (lo anterior al 16/10 está en `../ARCHIVO/JNGUITARRA_V2/docs/archivo/`; todo lo cerrado vive en esa carpeta hermana del repo, con su `LEEME.md` de índice). El antiguo backlog general (`plan_mejora.md`) se dio por cerrado el 26/10/2026 y está en el archivo. **`docs/pendientes.md` → lo que quedó por hacer, para retomar en la próxima sesión: leerlo primero.**
- Medir el camino completo (de que llega a que compra) es **lo próximo a desarrollar**: ver `docs/pendientes.md` (el plan original está en el archivo). `docs/bandeja_avisos.md` → campanita, popups y avisos.
- `docs/comunidad/` (el plan `plan_comunidad.md` está en el archivo) → la comunidad dentro de la plataforma (estilo Discord): **Fase 1 implementada y abierta desde el 07/10/2026** (cuentas gratis y cohortes; moderación, actividades y entregas son fases siguientes). Prototipo navegable en `docs/comunidad/prototipo/index.html`; leer `docs/comunidad/LEEME.md` y el plan archivado antes de tocar nada de comunidad. Decisiones clave: sin mails, moderación manual, independiente de las rutas del mapa, la administración vive dentro de la comunidad (nada nuevo en `/admin`), Skool ya se cerró y se quitó de la web (`ARCHIVO/JNGUITARRA_V2/docs/comunidad/cierre-de-skool.md`), no toca pagos/mail/login.
- Copy de venta: lo escribe Juan. No se agrega ni "mejora" texto de la web sin su pedido.
- **Prototipos de pantallas y landings** (`docs/prototipos/`, regla de Juan del 09/11/2026): todo prototipo HTML nuevo lleva modo **EDITAR** (Juan escribe sus textos y guarda en el mismo archivo). Su copia `<nombre>-juan.html` es la fuente de verdad. Cómo se arma y cómo se revisa: `docs/prototipos/REGLA_PROTOTIPOS_EDITABLES.md`. Prototipo vigente: `landing-ruta-unificada-juan.html`.

## Propuestas (no son reglas todavía)

Ninguna validada todavía. Candidatas a evaluar:
- Registrar `CLAUDE.md` y `.opencode/rules/` en `opencode.json` (`instructions`) para que las sesiones de OpenCode los carguen automáticamente; decidir antes si eso suma contexto útil o ruido en cada sesión.
- Unificar la salida de las auditorías del skill `project-audit` en una carpeta `_audit/` por fecha (propuesta aceptada en `project-audit/SKILL.md`, verificar que no molesta al flujo de git).