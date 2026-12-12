---
estado: implementado el 09/12/2026 (commits locales, sin push); migraciones 0127–0137 sin correr; ver §17 para retomar
actualizado: 2026-12-09
---

# Plan de construcción: nivel y tema en toda la web, Tutoriales, Canciones, Desafío de nivel y paneles de usuario

Pedido de Juan (09/12/2026). Este plan **construye** lo diseñado en `docs/plan_onboarding.md` (paneles, retención, métricas; no se repite acá) más lo decidido en la sesión del 09/12. Todo lo de esta página está **verificado en el código** (se cita el archivo); lo que no se pudo verificar dice «a verificar». Revisado una vez por un agente Opus contra el código (v1 → v2).

## 0. Reglas de ejecución (valen para quien implemente)

1. **Se hace un commit al terminar y NO se hace push** (lo revisa Juan antes). **No se corre ninguna migración** (Juan las pega a mano en el SQL Editor y las anota). Cada migración nueva es un archivo `supabase/migrations/NNNN_*.sql` idempotente, con RLS, `insert into public.registro_migraciones`, bloque de verificación y reverso. **Además** se suma: (a) al final de `MIGRACIONES_CONOCIDAS` en `src/dominio/sistema/estado.ts`; (b) a la lista fija escrita a mano en `src/dominio/sistema/estado.test.ts` (el test «devuelve las que faltan, en orden», que hoy llega a `'0126_recorridos'`); (c) una fila en `supabase/verificar_migraciones.sql` (hoy llega a 0124; sumar la que corresponda sin tocar lo ajeno).
2. **Todo tolera que la migración no esté corrida**: si la tabla no existe, la pantalla pública no muestra la sección y el editor avisa «¿Está corrida la migración NNNN?» (patrón de `datos/mapa/videosSobreJuan.ts` y `faltaTabla` de `acciones/miPanel.ts`). El sitio sigue igual que hoy.
3. **Áreas críticas fuera de alcance**: pagos (`datos/mercadopago.ts`, `suscripcionesMp.ts`, webhooks), mails (`datos/resend.ts`) y login (`acciones/auth.ts`, middleware). No se tocan. Hay cambios ajenos sin guardar en `datos/pedidosConfirmar.ts`, `datos/pedidosConfirmar.test.ts`, `docs/bitacora.md` y `docs/pendientes.md`: **no se modifican las líneas ajenas** (en bitácora y pendientes solo se **agregan** entradas) y **en el commit final se incluyen solo los archivos de este trabajo** (`git add` por ruta; nunca `git add -A`), dejando los ajenos sin commitear.
4. **Sin CPU de Vercel** (`docs/reglas/servidores.md` §0): lo que reacciona a la persona (guardar el resultado del test, marcar un tutorial como visto) va **del navegador a Supabase con RLS** (patrón `datos/juegos/progresoNavegador.ts`, migración 0119, **incluido** `revoke all … from anon; grant … to authenticated`). Lo que se lee para todos va con caché (`revalidateTag`, patrón `sobre-juan`).
5. **Medición** (`docs/reglas/metricas.md`): todo `<Link>/<a>/<button>` nuevo lleva `data-analitica` (también los links del menú de la comunidad: `comunidad_menu_canciones`, `comunidad_menu_tutoriales`; `linksMedidos.test.ts` los busca en los `.tsx` y ya hay pendientes en `MenuComunidad.tsx`). Cada prefijo nuevo (`desafio_`, `comunidad_tutorial_`, `comunidad_cancion_`, `panel_`) se nombra en `LUGAR_DEL_PREFIJO` y en `clicHumano` (`src/dominio/analitica/etiquetasHumanas.ts`); las etiquetas de venta (Ver membresía y WhatsApp 1 a 1 del panel, ofertas del test) van a `ETIQUETAS_CRITICAS` (`src/dominio/analitica/etiquetas.ts`). **`LINKS_MEDIDOS` (`dominio/analitica/origen.ts`) es solo para links con utm que vienen de afuera**: no se toca salvo que `/desafio` se comparta en redes con utm. Hora de Argentina (`dominio/analitica/horaArgentina.ts`); cuentas propias excluidas.
6. **Textos de Juan**: no se inventa copy. Donde haga falta un rótulo mínimo (botón, título de sección) se usa uno neutro y corto y se anota en la bitácora como «texto a confirmar por Juan». Nada de frases explicativas extra.
7. **Un solo motor**: la teoría del test sale de `MOTOR/data/` (ya lo hace `generar-proto-1.py`); no se escribe teoría a mano.
8. Cada fase termina con `npm run typecheck && npx vitest run`, una entrada en `docs/bitacora.md` y una nota en `docs/pendientes.md`. Si algo falla, se informa; no se cierra como terminado. Lo que no se pudo probar en pantalla se dice «sin probar».
9. Cambios quirúrgicos: reemplazos exactos, sin reformatear lo ajeno. Si se ve algo roto ajeno, se anota, no se arregla. Archivos de ~200 líneas como tope (partir componentes).
10. **Consumo nuevo en Vercel (anotado por regla de `servidores.md` §0.5):** `/comunidad/tutoriales`, `/comunidad/canciones` y sus `[id]` son páginas dinámicas (sesión + una lectura cacheada + el nivel de la persona: 2 consultas); `/desafio` es estática; el guardado del test y el «visto» van del navegador a Supabase; el panel suma la lectura del catálogo (cacheada) y la del último test (navegador). No hay funciones nuevas en Vercel salvo las páginas de comunidad.

## 1. Hechos verificados que condicionan el diseño

| Hecho | Dónde |
|---|---|
| El Contenido web tiene pestañas (`Mapa de cursos · Recorrido · Centro · Sobre Juan · Regalo · Libro`) en un `Modo` y un `BotonModo` | `src/componentesmapa/AdminContenidoTablero.tsx` |
| Molde de un editor simple con lista, alta, edición, subir/bajar y borrar: **Sobre Juan** (acciones `'use server'` con `exigirAdmin`, `zod`, `registrarAccionAdmin`, `revalidateTag`; dominio puro; lectura pública cacheada aparte; tabla `sobre_juan_videos`, migración 0094). **No tiene portada ni «publicado» y valida YouTube** (no Bunny): de él se copia la estructura, no esos detalles | `componentesmapa/editor/EditorVideosSobreJuan.tsx`, `datos/mapa/videosSobreJuan.ts`, `datos/mapa/videosSobreJuanPublico.ts`, `dominio/mapa/videosSobreJuan.ts` |
| Portadas: `PortadaUploader<T>` (caja 16:9; recibe `subirAccion(FormData) → Promise<T>` y `quitarAccion() → Promise<T>` y `onCambio(T)`: cada acción **devuelve la lista completa** que el editor muestra) y `subirImagen(archivo, carpeta)` / `borrarImagen(url)` del bucket `portadas` (WEBP/JPG/PNG, máx. 5 MB). `carpeta` es hoy `'rutas' \| 'cursos' \| 'iconos' \| 'cohortes' \| 'mails'`. Modelo de las acciones de portada: las de rutas y cursos en `datos/mapa/contenidoAdmin*.ts` | `componentesmapa/PortadaUploader.tsx`, `datos/supabase/storage.ts` |
| Video exclusivo: `normalizarVideo` guarda `bunny:<id>` o `bunny:<biblioteca>/<id>` (si el link trae la biblioteca) o un link web cualquiera; `urlDeReproduccion` firma el enlace de Bunny en el servidor (6 h) y **no comprueba acceso** (lo comprueba quien la llama); lo que no es de Bunny lo devuelve sin cambios; devuelve `null` si falta la clave | `dominio/mapa/bunny.ts` (líneas ~80-116), `datos/bunny.ts` (~línea 42) |
| La comunidad: menú con `Calendario` y `Vivos` fijos (`MenuComunidad.tsx`, íconos en `ui/IconoSeccionComunidad.tsx`, tipo `Seccion = 'calendario' \| 'vivos'`); `/comunidad` está en las rutas protegidas (`dominio/acceso/rutas.ts`, con `rutas.test.ts`) | ídem |
| Patrón «la cuenta gratis ve pero no entra»: `Vivos` hace `contextoAbierto()` (si es `null` → `notFound()`), comprueba `perfil.premium \|\| perfil.admin` **antes** de leer o firmar nada y, si no, muestra bloqueo con botón a `rutaMembresia('directo')` y `data-analitica` | `app/(plataforma)/comunidad/vivos/page.tsx` |
| «Miembro» = `contexto.perfil.premium \|\| .admin` (`premium = membresia.comunidad`; con la membresía **apagada** es `true` para todos). Quien compró una ruta suelta o una cohorte tiene `perfil.rutas` / `perfil.cohortes` pero `premium = false` | `datos/comunidadPerfil.ts:94-97`, `datos/membresiaBase.ts:63-86` |
| `subscriptions` tiene RLS sin policies: el navegador **no puede** saber si la cuenta es miembro; eso solo se calcula en el servidor | `supabase/migrations/0003_mapa.sql` |
| Nivel hoy tiene **dos vocabularios**: `inicial/intermedio/avanzado` (`profiles.nivel`, 0016; `contenido/aprende-guitarra.ts`) y `basico/intermedio/avanzado` (`dominio/mapa/niveles.ts`, `courses.nivel` 0041, `niveles_venta` 0093; `basico` se muestra «Inicial»). Los dos módulos exportan `Nivel` y `NIVELES` | los archivos citados |
| Las rutas/subrutas/vivos guardan el nivel en una **tabla aparte** (`niveles_venta`) «a propósito»; el selector es un `<select>` simple. `nivelesVentaAdmin.ts` **no** hace `revalidateTag` | `0093_nivel_cursos_en_vivo.sql`, `datos/mapa/nivelesVenta.ts`, `datos/nivelesVentaAdmin.ts`, `admin/configuracion/SelectorNivelVenta.tsx` |
| Una clase (`lessons`) tiene `titulo`, `orden`, `video_url`, `descripcion`, `duracion_min`, `publicado`, `abierta` (0074); **no** nivel, tema ni portada. El editor: `EditorLecciones.tsx` (221 líneas) dibuja cada clase con `editor/FilaLeccion.tsx`; acciones en `datos/mapa/contenidoAdminLecciones.ts`. `leerContenido` (`datos/mapa/contenidoInterno.ts`) también lo usan las lecturas públicas (`publico.ts:65`, `contenido.ts:17`): **no se le suman consultas** | migraciones 0003, 0012, 0074 |
| `obtenerProgreso` ya lee `lesson_progress` (ids de clases vistas); la URL de una clase es `/curso?id=<curso>&leccion=<clase>` | `datos/mapa/publico.ts` (~línea 187), `app/curso/page.tsx:9`, `ContinuarCard.tsx:10` |
| El panel actual: `FranjaVivo` + `BienvenidaTarjeta` + `ProgresoWidgets` (8 widgets, orden por persona en `panel_preferencias`); el widget Anuncios (`MuroAnuncios`) se puede ocultar y **sí** tiene «Visto» en lo no fijado | `app/(plataforma)/dashboard/progreso/page.tsx`, `componentesmapa/dashboard/ProgresoWidgets.tsx`, `MuroAnuncios.tsx:16-31` |
| La **bienvenida** hoy es **una sola fila** `mensajes_panel` con `es_bienvenida = true` (`bienvenidaAlumno.ts:31` usa `.maybeSingle()`), la ve solo una cuenta nueva y desaparece con «Entendido» (`dominio/bienvenida/bienvenida.ts:42-47`). Su editor está en **Marketing**: `componentesmapa/admin/marketing/EditorBienvenida.tsx` + `datos/bienvenidaAdmin.ts` | los archivos citados |
| Un juego/app estático se publica en `public/…` y se envuelve en un iframe del mismo origen (`AppEmbed`), con un «puente» React que guarda en Supabase directo por `postMessage` y valida origen y `ev.source`; manda métricas con una **lista cerrada** (`sanearEventoJuego`). Los clics **dentro** del iframe no los ve el Rastreador | `app/juegos/triadfall/page.tsx`, `ui/PuenteProgresoJuego.tsx`, `ui/AppEmbed.tsx`, `componentesmapa/analitica/medirClic.ts` |
| WhatsApp: `urlWhatsapp(numero, texto)` (`dominio/negocio.ts`); el número sale de `datosDelNegocio()` (`datos/negocioBase.ts:26`, caché con etiqueta `negocio`), no de `obtenerNegocioAdmin` (solo admin) | uso en `MisComprasPanel.tsx` |
| Los Desafíos de la comunidad: canales con `comunidad_canales.videos = true` (migración 0098; **puede haber varios**); los videos de 30 s los **suben los alumnos** y se firman con la biblioteca de desafíos | `0098_comunidad_desafios.sql`, `datos/bunnyDesafios.ts`, `acciones/comunidadVideo.ts` |
| Migraciones: la última es `0126_recorridos.sql` → las nuevas arrancan en **0127** | `supabase/migrations/` |
| Ya existe `centro_videos` («VIDEO TUTORIALES de /centro», YouTube, público, niveles `basico/…`). **No es lo mismo** que los Tutoriales de comunidad; todo lo nuevo se llama `…_comunidad` | `datos/mapa/videosCentro.ts`, migración 0044 |
| «Tema» ya significa «canción» en el repo (`dominio/temas/busqueda.ts`, `formato_tema_v2`): en el código nuevo se llama **`tema de contenido`** | — |
| Variables de color de nivel de la web: `--nivel-entrada`, `--nivel-cero`, `--nivel-intermedio`, `--nivel-avanzado` | `src/estilos/global.css:1186-1189` |
| El test vive en `APPS/ideas/tests-sueltos/test-de-nivel-proto-1.html` (motor inyectado por `generar-proto-1.py`; mapa editable `mapa-test-de-nivel.html`). Las ediciones del mapa se guardan en el `localStorage` **del navegador de Juan** y el test las lee al cargar (bloque cerca de las últimas líneas) | `APPS/ideas/tests-sueltos/CLAUDE.md` |

## 2. Decisiones de Juan que mandan (no se discuten)

- **Tutoriales ≠ rutas.** Sección de comunidad, igual que Canciones: videos cortos y exclusivos en Bunny. Nada de rutas, subrutas ni secciones «Tutoriales».
- **Cada tarjeta (tutorial o canción) lleva una lista de videos adentro** (varios videos por canción y por tutorial).
- Datos mínimos de un tutorial: **título, portada (la sube Juan), nivel (pastilla del color de la web) y tema**; de cada uno de sus videos: título, id de Bunny (siempre la misma biblioteca; hay 3 cargadas y andan), duración y orden. Nada más.
- **Nivel y tema también en cada video de las rutas** (Juan los listará).
- Todo se carga desde **Contenido web** (pestañas nuevas **Canciones** y **Tutoriales**), con el mismo sistema de portada que el resto.
- **Cuenta gratis ve la grilla de Canciones y Tutoriales; al tocar, la página la manda a membresía** (como Vivos).
- El test de nivel manda al tutorial según el tema; el panel del miembro sugiere tutoriales y clases de ruta según nivel y tema. Sin principio ni fin (nunca «terminaste»).
- El panel: dos paneles (gratis / miembro), **sin personalizar widgets** (Juan los arma y quedan), Anuncios a la derecha en ambos, video de bienvenida + test de nivel, 3 desafíos, invitación (gratis) con «Ver membresía» y WhatsApp «Hola Juan, quiero consultar por la sesión 1 a 1»; miembro con progreso (el `Anillo` original), «Para ver» y encuentro individual.
- **Test de nivel**: sin preguntas auditivas (el sonido es una ayuda con botón ESCUCHAR y PASAR TEST); Inicial → Armonía Aplicada; Intermedio y Avanzado → 1 a 1; sin precios (el precio vive solo en las landings); sin «Día 1…7»; si no hay recomendación → 1 a 1. Quien lo hace sin cuenta es invitado a crear una gratis; gratis → membresía; miembro → elige su camino.
- Juan quiere **ver exactamente qué responde la gente** (estilos y trabas) para decidir qué videos grabar.
- No se adelanta el registro de eventos de membresía (`plan_onboarding.md` §6.2).

## 3. Vocabulario único de nivel y tema — FASE 1

Módulo puro nuevo `src/dominio/contenido/clasificacion.ts` (+ `clasificacion.test.ts`). **`dominio/` no importa de `contenido/` ni de `componentesmapa/`** (arquitectura del repo): los niveles se **declaran** acá y una prueba comprueba que coinciden con `NIVELES` de `contenido/aprende-guitarra.ts`, que no se toca.
- `NIVELES_CONTENIDO = ['inicial','intermedio','avanzado']`, `NivelContenido`, `NOMBRE_NIVEL_CONTENIDO`, `comoNivelContenido(valor)`.
- `TEMAS_CONTENIDO = ['diapason','acordes','escalas','armonia','cifrado','ritmo']`, `TemaContenido`, `NOMBRE_TEMA_CONTENIDO` (Diapasón, Acordes, Escalas, Armonía, Cifrado, Ritmo), `comoTemaContenido(valor)`. Son los temas del test.
- `nivelDeNivelMapa(n: NivelMapa)` y `nivelMapaDeContenido(n)`: `basico ↔ inicial` (importa `Nivel as NivelMapa` de `dominio/mapa/niveles.ts`, que sí es de dominio). **Todo dato nuevo guarda `inicial`**; solo se convierte en el borde con `niveles.ts`.
- `ordenarPorNivelDePersona(items, nivelPersona)`: lo que corresponde a su nivel primero, después el resto en el orden natural; sin nivel → orden natural. (Solo para Tutoriales y el catálogo; **Canciones no tiene nivel** y va en orden natural.)
- Color de la pastilla: `var(--nivel-cero)` para inicial, `--nivel-intermedio` y `--nivel-avanzado` (confirmar con Juan si prefiere `--nivel-entrada` para inicial; se deja en una constante).
- Pruebas: válidos e inválidos, mapeo en los dos sentidos, orden estable, coincidencia con `aprende-guitarra`.

## 4. Nivel y tema en las clases de las rutas — FASE 2

**Migración `0127_clasificacion_clases.sql`** (tabla aparte, criterio de 0093): `public.clases_clasificacion (lesson_id bigint primary key references public.lessons(id) on delete cascade, nivel text check (nivel in ('inicial','intermedio','avanzado')), tema text check (tema in ('diapason','acordes','escalas','armonia','cifrado','ritmo')), actualizado_en timestamptz not null default now())`. Ambos campos pueden ser `null`. RLS activada **sin policies** (solo `service_role`). Registro, verificación y reverso.

**Código:**
1. `src/datos/mapa/clasificacionClases.ts` (lectura de todas las filas, tolerante a tabla inexistente) y `src/datos/clasificacionClasesAdmin.ts` (`'use server'`): `obtenerClasificacionClases() → { mapa, disponible }` (patrón `obtenerNivelesVenta`) y `guardarClasificacionClase(lessonId, {nivel, tema})` con `exigirAdmin`, `zod` (listas cerradas), upsert, borra la fila si ambos son `null`, `registrarAccionAdmin`, `revalidateTag('catalogo')`.
2. **`leerContenido`, `LeccionAdmin` y las lecturas públicas NO cambian.**
3. Componente nuevo `componentesmapa/editor/SelectorClasificacionClase.tsx` (dos `<select>` como `SelectorNivelVenta.tsx`: Nivel, Tema), usado dentro de `editor/FilaLeccion.tsx` (no en `EditorLecciones.tsx`, que ya supera el tope de líneas). Los valores se cargan una vez con `obtenerClasificacionClases()` desde el editor y se pasan por prop; guarda al cambiar.
4. Pruebas: dominio (validación), acción (rechaza fuera de lista; sin admin no escribe).

**Aceptación:** en Contenido web → Mapa de cursos una clase se marca con nivel y tema; recargar lo mantiene; sin la tabla el editor avisa y el resto sigue.

## 5. Tutoriales y Canciones — FASE 3

### 5.1 Datos (cada tarjeta tiene su lista de videos)
**Migración `0128_tutoriales_comunidad.sql`:**
- `public.tutoriales_comunidad (id bigint generated always as identity primary key, titulo text not null check (length(titulo) between 1 and 120), portada_url text, nivel text not null check (…3 valores…), tema text not null check (…6 valores…), orden int not null default 0, publicado boolean not null default false, creado_en timestamptz not null default now())`.
- `public.tutoriales_comunidad_videos (id bigint generated always as identity primary key, tutorial_id bigint not null references public.tutoriales_comunidad(id) on delete cascade, titulo text not null check (length(titulo) between 1 and 120), video text not null check (length(video) <= 300), duracion_seg int check (duracion_seg between 1 and 36000), orden int not null default 0)`; índice `(tutorial_id, orden, id)`.
- RLS sin policies (solo servidor) en las dos.

**Migración `0129_canciones_comunidad.sql`:** `public.canciones_comunidad (id …, titulo, portada_url, estilo text, tonalidad text, orden, publicado, creado_en)` y `public.canciones_comunidad_videos (id, cancion_id references … on delete cascade, titulo, video, duracion_seg, orden)`. RLS sin policies. **El cifrado con transposición del prototipo NO entra en esta fase** (depende del formato de tema v2 del Machete, `APPS/MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`; se planifica aparte): la primera versión de Canciones es tarjeta con portada + lista de videos.

**Reglas de datos:**
- La **duración de la tarjeta** no se guarda: es la suma de `duracion_seg` de sus videos, mostrada en `m:ss`/`h:mm:ss`.
- Una tarjeta **sin ningún video no aparece en la grilla** aunque esté publicada (no hay tarjetas muertas).
- `video` guarda lo que devuelve `normalizarVideo` y **solo se acepta Bunny** (`esVideoBunny`); si no, error «Pegá el id o el link de Bunny». **A verificar con Juan al probar**: que la biblioteca de esos videos sea la de `BUNNY_LIBRARY_ID`; si no, hace falta la variable `BUNNY_TOKEN_KEY_<biblioteca>` en Vercel y guardar `bunny:<biblioteca>/<id>`.

### 5.2 Dominio y acciones (modelo: Sobre Juan, con las diferencias del §1)
- `src/dominio/mapa/tutorialesComunidad.ts` y `cancionesComunidad.ts` (tipos, `ordenar`, `reordenar`, `duracionTotal`, `tarjetaVisible`), con pruebas. El reordenamiento reusa la lógica de `reordenarVideosSobreJuan` **extrayendo una función genérica solo si hace falta**, sin cambiar el comportamiento de Sobre Juan (sus pruebas siguen en verde).
- `src/datos/mapa/tutorialesComunidad.ts` (`'use server'`): `listar…Admin` (tarjetas con sus videos), `crear…`, `editar…`, `mover…`, `eliminar…`, `fijarPublicado…`, `subirPortada…(id, FormData)` y `quitarPortada…(id)` (**devuelven la lista completa**, como espera `PortadaUploader`), y para los videos: `agregarVideo…`, `editarVideo…`, `moverVideo…`, `eliminarVideo…`. Todas con `exigirAdmin`, `zod`, `registrarAccionAdmin`, `revalidateTag('tutoriales')`. Igual para canciones (`revalidateTag('canciones')`).
- Lectura pública cacheada de **tarjetas publicadas con al menos un video**, **sin** el campo `video`: `tutorialesComunidadPublico.ts` / `cancionesComunidadPublico.ts`. Los videos de una tarjeta se leen **solo** en la página de detalle y después de comprobar el acceso.
- `storage.ts`: sumar `'tutoriales' | 'canciones'` al tipo `carpeta` de `subirImagen` (cambio mínimo).

### 5.3 Editor (Contenido web)
- `AdminContenidoTablero.tsx`: `Modo` suma `"tutoriales" | "canciones"`, dos `BotonModo` («Tutoriales», «Canciones») y los dos renders.
- `componentesmapa/editor/EditorTutoriales.tsx` y `EditorCanciones.tsx` (+ un componente chico de lista de videos compartido, `ListaVideosTarjeta.tsx`, para no pasar de ~200 líneas). Por tarjeta: Título · `PortadaUploader` (16:9) · Nivel y Tema (tutoriales) / Estilo y Tonalidad (canciones) · Publicado (casilla) · ↑ ↓ · Eliminar (`ConfirmDialog`) · y su **lista de videos**: por video Título · «Id o link de Bunny» · Duración (m:ss) · ↑ ↓ · Eliminar, más «+ Agregar video». Ayuda de una línea.

### 5.4 Páginas en la comunidad
- `MenuComunidad.tsx`: dos `Link` fijos debajo de «Vivos» (`Canciones`, `Tutoriales`) con `enlaceFijo`, `usePathname` y `aria-current`, **con `data-analitica`**. `IconoSeccionComunidad.tsx`: ampliar `Seccion` con `'canciones' | 'tutoriales'`, un color y un SVG sencillo cada uno (cajita suave).
- `app/(plataforma)/comunidad/tutoriales/page.tsx`: `contextoAbierto()` (si es `null` → `notFound()`); lee la lista cacheada, la ordena con `ordenarPorNivelDePersona` (§7) y dibuja la **grilla de tarjetas con portada** (CSS de `docs/prototipos/canciones-miembros-juan2.html`: `repeat(auto-fill,minmax(250px,1fr))`, pastilla de nivel arriba a la izquierda, duración total abajo a la derecha, título, tema y cantidad de videos). **Miembro/admin**: cada tarjeta es un `Link` a `/comunidad/tutoriales/<id>` (`comunidad_tutorial_abrir`). **Cuenta gratis**: cada tarjeta es un `Link` a `rutaMembresia('directo')` (`comunidad_tutorial_membresia`); la página **no lee ni firma ningún video**.
- `app/(plataforma)/comunidad/tutoriales/[id]/page.tsx`: primero `contextoAbierto()` (`null` → `notFound()`), después el control `premium || admin` (si no, `redirect(rutaMembresia('directo'))`). El `id` se valida con `z.coerce.number().int().positive()`. Se lee la tarjeta con `.eq('id', id)` y, si no es admin, `.eq('publicado', true)`; sin fila → `notFound()`. Con acceso: lista de videos de la tarjeta (en orden) y el reproductor del video elegido (`?v=<id de video>`, el primero por defecto), firmado con `urlDeReproduccion`; reusa `ReproductorVivo` (recibe `enlace` y `titulo`) o su pieza interna; «← Tutoriales». Al abrir, el navegador marca el tutorial como visto (§9.3).
- Lo mismo para `app/(plataforma)/comunidad/canciones/…` (sin nivel ni «visto»).
- Con la membresía apagada `premium` es `true` para todos (así funciona hoy Vivos).

**Aceptación:** Juan carga un tutorial con dos videos desde Contenido web (portada, nivel, tema, ids de Bunny), lo publica y aparece en la grilla; un miembro entra a la lista de videos y los reproduce; una cuenta gratis ve la tarjeta y al tocarla llega a membresía sin que se genere ningún enlace de video; un id de tarjeta oculta o inexistente da 404.

## 6. Desafío de nivel en la web (`/desafio`) y guardado en la cuenta — FASE 4

### 6.1 Cerrar el test (en `APPS/`)
En `APPS/ideas/tests-sueltos/test-de-nivel-proto-1.html` (ya con los cambios del 09/12: ofertas, sin «Día N», sin oído, ritmo visual, ESCUCHAR y PASAR TEST):
1. **Antes de quitar el bloque de `localStorage`** (correcciones del mapa), **Juan aprieta «Descargar mis correcciones»** en `mapa-test-de-nivel.html`; se aplican al archivo y se regenera con `generar-mapa.mjs`. **Si ese JSON no está, el bloque no se quita** y la fase 4 sigue sin publicar el test (se deja todo lo demás armado y se anota).
2. Con `?anfitrion=1` (iframe de la web): (a) los botones de oferta usan **rutas relativas** (`/membresia`; hoy `https://jnguitarra.com/armonia` y `/armonia` es solo una redirección a `/membresia`, `next.config.ts:154`) y `target="_top"`; (b) el **número de WhatsApp lo recibe de la página** por `postMessage` (`{fuente:'anfitrion', tipo:'config', whatsapp}`), leído en el servidor con `datosDelNegocio()` (caché `negocio`; la página sigue estática por el iframe) en vez de tenerlo escrito a mano; (c) sin los atajos `#camino=` / `#ir=resultado` (solo con `localhost`, receta 4 de `APPS/PUBLICAR_EN_WEB.md`); (d) sin el panel «medición» ni la leyenda «Prototipo 1 / borrador» (el panel solo si no hay `anfitrion`).
3. **Claves de tema**: el test usa nombres con tilde (`'Diapasón'`, `'Armonía'`…): al armar el resultado se convierten a las claves de §3 con un **mapa fijo** (`Diapasón→diapason`, `Acordes→acordes`, `Escalas→escalas`, `Armonía→armonia`, `Cifrado→cifrado`, `Ritmo→ritmo`).
4. El resultado final: `{nivel, estilos, trabas, camino, preguntas, aciertos, porTema: {clave: {aciertos, total}}, temasFlojos: [clave,…]}`; al terminar, con `anfitrion`, `window.parent.postMessage({fuente:'desafio-nivel', version:1, tipo:'resultado', datos}, location.origin)`.
5. **Medición**: el `medir()` del test hoy solo escribe en su panel local y los clics dentro del iframe no los ve el Rastreador. Con `anfitrion`, el test manda `{fuente:'desafio-nivel', tipo:'metrica', evento}` **solo** para una lista cerrada (`test_inicio`, `test_fin`, `oferta_clic`) definida en `src/dominio/desafio/eventos.ts`; el puente la limpia y llama a `medirClic('desafio_' + evento)`.
6. **Carpeta de publicación:** **copiar** (no mover) a `APPS/Juegos/desafio-nivel/` con `app.json` (mapeo a `public/juegos/desafio-nivel/`) siguiendo `APPS/Juegos/triadfall/app.json` y `APPS/PUBLICAR_EN_WEB.md`; incluir `foto-juan-test.webp`. Anotar en `APPS/CAMBIOS_PARA_LA_WEB.md`. Publicar con `node publicar-en-web.mjs Juegos/desafio-nivel` (vista previa y después `--aplicar --verificar`).
7. **No lo revisa Claude** y se deja anotado para Juan: el contenido de las preguntas de Herrera, y los textos «Tu primera semana» y los de cada nivel (son suyos; no se tocan). **El test no se enlaza en ningún menú** hasta su OK.

### 6.2 Tabla y guardado (sin Vercel)
**Migración `0130_desafio_nivel.sql`:** `public.desafio_nivel (id bigint generated always as identity primary key, user_id uuid not null references auth.users(id) on delete cascade, nivel text not null check (nivel in ('inicial','intermedio','avanzado')), estilos text[] not null default '{}', trabas text[] not null default '{}', camino text check (length(camino) <= 40), preguntas int not null check (preguntas between 0 and 40), aciertos int not null check (aciertos between 0 and 40), por_tema jsonb not null default '{}', temas_flojos text[] not null default '{}', creado_en timestamptz not null default now())` con además: `check (aciertos <= preguntas)`, `check (cardinality(estilos) <= 12 and length(array_to_string(estilos,'|')) <= 600)` (igual `trabas`), `check (temas_flojos <@ array['diapason','acordes','escalas','armonia','cifrado','ritmo'] and cardinality(temas_flojos) <= 6)`, `check (jsonb_typeof(por_tema) = 'object' and pg_column_size(por_tema) <= 2048)`. Índice `(user_id, creado_en desc)`. **RLS:** `revoke all on public.desafio_nivel from anon; grant select, insert on public.desafio_nivel to authenticated;` y policies **solo** `insert` (`with check (user_id = auth.uid())`) y `select` (`using (user_id = auth.uid())`); sin `update`/`delete`. **Tope de intentos:** trigger `before insert` que rechaza más de 20 filas por usuario por día (hora de Argentina). Cada intento suma una fila (historial); el panel usa la última. Reverso: drop de trigger, policies y tabla.
- Las listas `estilos` y `trabas` se guardan como texto tal como las eligió la persona (opciones del test), limpiadas en el cliente por `sanearResultadoDesafio` (dominio, con pruebas: recorta largos, descarta temas fuera de lista, cuenta coherente).

### 6.3 Páginas y puente
- `src/dominio/desafio/resultado.ts` y `eventos.ts` (+ tests): tipos, `sanearResultadoDesafio`, `temasFlojosDe(porTema)`, lista cerrada de eventos.
- `src/datos/desafio/desafioNavegador.ts` (modelo: `datos/juegos/progresoNavegador.ts`): `guardarResultadoDirecto(r)`, `ultimoResultadoDirecto()`. No lanzan; devuelven `ok:false`.
- `src/ui/PuenteDesafioNivel.tsx` (modelo: `PuenteProgresoJuego.tsx`, mismas validaciones de `ev.source` y origen; clave `localStorage` **`desafio-nivel:pendiente:v1`**). **El puente solo distingue sin sesión de con sesión** (no puede saber si es miembro: `subscriptions` solo se lee en el servidor): **sin sesión** → deja el resultado en `localStorage` y muestra «Crear mi cuenta» (`/registro`, con `data-analitica`); **con sesión** → guarda la fila y muestra «Ir a mi panel» (`/dashboard/progreso`). Lo que cambia entre gratis y miembro (ver la membresía o elegir camino) lo decide el `RecuadroNivel` del panel (§8), que sí lo sabe en el servidor. **Cambio respecto de lo pedido por Juan (se le avisa en una línea al cierre):** gratis→membresía y miembro→camino ocurren en el panel, no en la pantalla del test. Al abrir el panel, si hay un resultado pendiente y ya hay sesión, se guarda una sola vez y se borra del `localStorage`.
- `src/app/desafio/page.tsx`: **pública** (no está en `rutas.ts`; se agrega una prueba en `rutas.test.ts` que lo confirme), `AppEmbed src="/juegos/desafio-nivel/index.html?anfitrion=1"`, el puente y metadata sobria. (a verificar al probar: que la cabecera `Permissions-Policy` global deje sonar el audio del iframe y que quien llega a `/registro` desde ahí vuelva a `/desafio`.)

**Aceptación:** una persona con sesión hace el test y se crea una fila suya en `desafio_nivel`; otra persona no puede leerla; sin sesión no se pierde el resultado y se ofrece crear la cuenta; los eventos `desafio_*` llegan a Analytics.

## 7. Nivel de la persona: de dónde sale

Lector único (`src/datos/desafio/nivelDeLaPersona.ts` para el navegador y su gemelo de servidor para páginas dinámicas): **1.º** el último `desafio_nivel`; **2.º** `profiles.nivel` (onboarding, ya existe); **3.º** nada (orden natural). La grilla de Tutoriales y el panel usan este orden. En el servidor se filtra por el usuario de la **sesión** (nunca un id que llegue del navegador).

## 8. Panel de usuario (gratis y miembro) — FASE 5

Base: `docs/plan_onboarding.md` §3 y §12 y el prototipo `docs/prototipos/panel-cliente-juan.html` (la copia de Juan manda).

1. **Quién ve cuál.** `app/(plataforma)/dashboard/progreso/page.tsx`, tras `contextoComunidad()`: **miembro** = `premium || admin` → `PanelMiembro`. **Gratis** = `!premium && !admin && perfil.rutas.size === 0 && perfil.cohortes.size === 0` → `PanelGratis`. **Quien pagó una ruta suelta o una cohorte** (no es miembro pero tampoco gratis) **sigue con el panel actual** (`ProgresoWidgets`, sin cambios) hasta que se diseñe su panel (`plan_onboarding.md` §2: los paneles de libro y ruta suelta vienen después). **Aviso para Juan:** con la membresía **apagada** `premium` es `true` para todos, así que todos verían el panel de miembro. `FranjaVivo` se mantiene arriba.
2. **Sin personalizar:** los dos paneles nuevos son composición fija. `ProgresoWidgets.tsx`, `dominio/panel/widgets.ts` y `acciones/miPanel.ts` **no se borran** (los usa el panel de quien pagó una ruta o cohorte); `panel_preferencias` sigue igual.
3. **Columna derecha de Anuncios** en ambos: reusa `MuroAnuncios` **tal cual** (con su «Visto» en lo no fijado; los fijados arriba) y `obtenerMuro`; no se puede ocultar. En celular el muro baja.
4. **Fila 1 — Video de bienvenida + recuadro del test.**
   - **Migración `0131_bienvenida_dos_videos.sql`:** columna `audiencia text check (audiencia in ('gratis','miembro'))` en `mensajes_panel` (nullable) e índice único parcial `(audiencia) where es_bienvenida` (no pisa la bienvenida actual de `es_bienvenida = true` con `audiencia is null`). `bienvenidaAlumno.ts` / `bienvenidaDeEstaPersona()` filtra por audiencia (si no hay fila de esa audiencia, usa la actual). **En los paneles nuevos no se usa `debeVerBienvenida` ni «Entendido»** (la tarjeta vieja queda igual para el panel de quien pagó una ruta o cohorte). El editor es `EditorBienvenida.tsx` en **Marketing** (+ `datos/bienvenidaAdmin.ts`): se le suma la elección gratis/miembro. Sin la migración se muestra el video actual a los dos.
   - `RecuadroNivel` (componente nuevo): sin resultado → botón «Hacer el Desafío de nivel» a `/desafio`; con resultado (último `desafio_nivel` leído **desde el navegador**) → su nivel y su recomendación (§8.1). Recibe del servidor un booleano `esMiembro` para decidir el destino.
5. **Fila 2 — Desafíos (3 ventanitas).** Los Desafíos son canales de la comunidad con `videos = true` (puede haber varios) y sus videos los **suben los alumnos**. **Supuesto a confirmar por Juan:** v1 muestra los 3 más recientes **solo de mensajes con video cuyo autor es admin**, de canales con `videos = true` que la persona puede leer (misma regla de permisos que `leerAnunciosDelMuro`, `datos/comunidadMuro.ts`); cada video se firma en el servidor con `urlDeReproduccion` (biblioteca de desafíos); **nunca** videos de otros alumnos. «Se renuevan» cuando Juan publica uno nuevo; **sin** seguimiento de «completado» ni elección por nivel (decisión abierta en `plan_onboarding.md` §12). Sin mensajes elegibles, la fila no se dibuja.
6. **Gratis — invitación:** una tarjeta con «Ver membresía» (`rutaMembresia('directo')`) y el encuentro individual: **WhatsApp** con el texto exacto **«Hola Juan, quiero consultar por la sesión 1 a 1»** (`urlWhatsapp(datos.whatsapp, texto)`; número de `datosDelNegocio()`) y **«Más información»** (`plan_onboarding.md:58`; destino: el mismo WhatsApp con ese texto si no hay página; a confirmar). **Sin precios, sin cursos, sin lista «Para ver».** Sí: anuncios, video, test, desafíos.
7. **Miembro — filas 3 a 5:** *Progreso* con el `Anillo` original (`componentesmapa/dashboard/piezasWidgets.tsx`) mostrando el **camino actual** (no un total) y números que solo suman (clases vistas, días de práctica; ya en `obtenerProgreso` / `obtenerPractica`); *Para ver* = las sugerencias de §9; *Encuentro individual*: igual que en gratis.
8. Pastilla de nivel y tema con la misma pieza de §3. Medición según §0.5. Casos en `supabase/pruebas_metricas.sql` solo si se suman cuentas medidas por SQL.
9. **No se toca**: login, pagos, mails, `FranjaVivo` (salvo ubicarla), `obtenerMuro`.
10. Pruebas: dominio de la recomendación; prueba de composición de que `PanelGratis` no importa ni dibuja rutas ni cursos; typecheck.

### 8.1 Recomendación del recuadro del test
`src/dominio/desafio/recomendacion.ts` (puro): `(nivel, estilos, esMiembro) → {destino}`: Inicial → Armonía Aplicada; Intermedio y Avanzado → 1 a 1 (WhatsApp); sin resultado → ninguna. **Gratis**: el botón de Armonía Aplicada va a la landing (`/membresia`; `/armonia` solo redirige a `/membresia`). **Miembro**: el destino es el curso dentro de la plataforma (a verificar: cómo se identifica «Armonía Aplicada» en `routes`/`courses`; si no se puede resolver con certeza, se usa la landing hasta que Juan lo indique). Las recomendaciones por estilo (videos que Juan grabe) quedan para después de ver las respuestas (§10).

## 9. Sugerencias «Para ver» en el panel del miembro — FASE 6

1. **Catálogo** (`src/datos/mapa/catalogoSugerencias.ts`, cacheado, etiquetas `catalogo` y `tutoriales`): una sola lectura de (a) tutoriales publicados con al menos un video (`id, titulo, portada, nivel, tema, duración total`) y (b) clases con clasificación que pertenecen a una ruta/curso (`id, titulo, curso, route_id, nivel, tema`). **Nunca incluye un link de video.** `progreso/page.tsx` (ya dinámica) lo lee y se lo pasa como **prop** al componente de cliente.
2. **Cálculo puro** `src/dominio/contenido/sugerencias.ts` (+ tests). Entrada: nivel de la persona, temas flojos (del último test; si no hay, ninguno), catálogo, vistos (clases vistas + tutoriales vistos con `ultima_vez`), y `rutasConAcceso: ReadonlySet<number>` (lo calcula quien llama; **`dominio/` no importa `tieneAlgoDeLaRuta` de `componentesmapa/`**). Reglas: tema más flojo primero; mismo nivel; excluir lo visto; solo clases de rutas con acceso; mezclar tutoriales y clases; si se agotó el tema pasa al siguiente y luego al nivel de arriba; **nunca** devuelve «terminaste»: si no hay nada nuevo, repite lo menos reciente (`ultima_vez` más vieja). Máximo 6.
3. **Vistos.** Clases: ids de `lesson_progress` (se agrega un arreglo **opcional** de ids al resultado de `obtenerProgreso`, sin cambiar lo demás; a verificar el tipo `Progreso` en `componentesmapa/dashboard/types`). Tutoriales: **migración `0132_tutoriales_vistos.sql`** — `public.tutoriales_vistos (user_id uuid not null references auth.users(id) on delete cascade, tutorial_id bigint not null references public.tutoriales_comunidad(id) on delete cascade, primera_vez timestamptz not null default now(), ultima_vez timestamptz not null default now(), veces int not null default 1 check (veces between 1 and 100000), primary key (user_id, tutorial_id))`; `revoke all … from anon; grant select, insert, update to authenticated;` policies de `select/insert/update` solo de su propia fila (`user_id = auth.uid()`); sin `delete`. Se escribe **desde el navegador** al abrir el reproductor (`marcarTutorialVistoDirecto`, upsert); un navegador tramposo puede subir `veces` hasta el tope (aceptado: solo afecta su fila).
4. **Dibujo:** `SugeridoParaVos` (cliente) con tarjetas como la grilla (portada, pastilla de nivel, tema); cada tarjeta a `/comunidad/tutoriales/<id>` o a `/curso?id=<curso>&leccion=<clase>`; `data-analitica` por tipo.
5. La cuenta gratis **no** ve sugerencias (ve su invitación).

## 10. Que Juan vea qué responde la gente — FASE 7

- Nueva vista en **Métricas EdTech** («Desafío de nivel»; patrón en `componentesmapa/admin/metricas/edtech/` — `PantallaEdtech.tsx`, `VistaEscalera.tsx` — y acciones en `acciones/edtech*.ts`): **personas, no porcentajes**, con: personas que hicieron el test (filas de `desafio_nivel`), por nivel, **por estilo elegido y por traba elegida** (lista exacta con cantidades), por tema más flojo y por camino; y, de los eventos `desafio_test_inicio` / `desafio_test_fin` / `desafio_oferta_clic` (§6.1.5), cuántos empezaron, terminaron y tocaron una oferta. **Aviso a Juan:** los estilos y trabas de quien hace el test **sin cuenta** no quedan guardados en `desafio_nivel` (solo se guardan cuando esa persona crea la cuenta y el resultado pendiente se sube). Excluye cuentas propias; hora de Argentina; lectura con `clienteAdmin` en acción con `exigirAdmin`.
- Pruebas: funciones puras de conteo (con casos) y el caso en `supabase/pruebas_metricas.sql` si hay SQL.

## 11. Orden de implementación y dependencias

| Fase | Qué | Depende de | Migración |
|---|---|---|---|
| 1 | Vocabulario (§3) | — | — |
| 2 | Nivel y tema en clases (§4) | 1 | 0127 |
| 3 | Tutoriales y Canciones con lista de videos (§5) | 1 | 0128, 0129 |
| 4 | `/desafio` + guardado (§6, §7) | 1 | 0130 |
| 5 | Paneles gratis y miembro (§8) | 3, 4 | 0131 |
| 6 | Sugerencias (§9) | 2, 3, 4, 5 | 0132 |
| 7 | Vista de respuestas en Métricas (§10) | 4 | — |
| 8 | Documentación y commit (§12) | todas | — |

Las fases 2, 3 y 4 son independientes entre sí. Cada una se implementa, se prueba y se anota antes de seguir.

## 12. Documentación y cierre

`docs/bitacora.md` (una entrada por fase, con archivos tocados y qué falta probar en pantalla; **solo se agrega**), `docs/pendientes.md` (idem), `docs/arquitectura.md` (rutas nuevas), este plan marcado con lo hecho, `docs/plan_onboarding.md` §8/§12 (enlace a este plan y estado), `APPS/CAMBIOS_PARA_LA_WEB.md` (publicación del test), `memory.md` y `TABLERO.md` (skill `cerrar`, solo agregando). Al final: **un commit** con solo los archivos de este trabajo (§0.3), mensaje en español que explique qué y para qué, con la línea `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`; **sin push**.

## 13. Fuera de alcance de esta ronda (queda anotado)

- Pagos, mails (incluido el mail de bienvenida de la membresía), login, agenda automática de la sesión 1 a 1 y el registro de eventos de membresía (`plan_onboarding.md` §6.2).
- El cifrado con transposición de Canciones (formato de tema v2) y «Enviar a Canciones» desde el Machete Modal.
- El visor de fichas del libro de Herrera en el motor (`MOTOR/visor-arboles.html`) y la revisión de las preguntas de Herrera.
- Textos: bienvenidas (dos videos), recomendaciones por estilo, desafíos, mails, «Tu primera semana».
- Cómo se elige el próximo desafío por nivel y avance (decisión abierta); paneles de quien pagó libro o ruta suelta.
- Publicar o enlazar `/desafio`, Tutoriales y Canciones en la web real y hacer push: lo decide Juan.

## 14. Riesgos y cómo se cubren

| Riesgo | Cobertura |
|---|---|
| Migración sin correr | Toda lectura tolera tabla inexistente; los editores avisan; `estado.test.ts` actualizado |
| Link de video llegando a una cuenta gratis | Grilla sin los videos; el detalle comprueba `premium\|admin` **antes** de leer y firmar; `publicado` y `id` validados |
| Dos vocabularios de nivel | Un solo módulo con mapeo `basico↔inicial` (§3) y una prueba de coincidencia |
| `linksMedidos.test.ts` en rojo por links nuevos | `data-analitica` en cada link nuevo, incluidos los del menú |
| Un navegador tramposo escribe en `desafio_nivel` / `tutoriales_vistos` | RLS `user_id = auth.uid()`, `revoke` a `anon`, topes y `check` en la base, tope de intentos |
| Quien pagó una ruta/cohorte pierde acceso a su panel | `PanelGratis` solo si no tiene rutas ni cohortes (§8.1) |
| Se pierden las correcciones del mapa de Juan | No se quita el bloque de `localStorage` sin el JSON descargado (§6.1.1) |
| Cambios ajenos sin guardar en el repo | No se tocan; commit solo con rutas propias |

## 15. Correcciones de la 2.ª revisión de Opus (MANDAN sobre lo escrito arriba si hay choque)

1. **Bienvenida (§8.4, migración 0131):** ya existe `create unique index mensajes_panel_bienvenida_idx on mensajes_panel (es_bienvenida) where es_bienvenida` (`0108_bienvenida_panel.sql:27`). 0131 = `drop index if exists public.mensajes_panel_bienvenida_idx; alter table public.mensajes_panel add column if not exists audiencia text check (audiencia in ('gratis','miembro')); create unique index if not exists mensajes_panel_bienvenida_audiencia_idx on public.mensajes_panel ((coalesce(audiencia,''))) where es_bienvenida;` (reverso: recrear el viejo solo si queda una fila). A los 4 lectores `.eq('es_bienvenida', true).maybeSingle()` (`datos/bienvenidaAdmin.ts:39` y `:85`, `datos/mapa/bienvenidaAlumno.ts:27`, `datos/widgetsBienvenida.ts:25`) se les suma `.is('audiencia', null)`. Lectura nueva `datos/mapa/bienvenidaPanel.ts` (`import 'server-only'`, sin `debeVerBienvenida`): la audiencia la calcula el servidor (nunca un parámetro del navegador); busca la fila de esa audiencia y si no, la de `audiencia is null`, y firma el video. `bienvenidaAdmin.ts` (guardar) hace upsert por audiencia.
2. **Commit (§0.3, §12):** `docs/bitacora.md` y `docs/pendientes.md` tienen cambios ajenos: se escriben las entradas pero **esos dos archivos NO entran en el commit** (se avisa a Juan). `docs/plan_onboarding.md` y `docs/prototipos/*.html` no se tocan ni se commitean (se quita `plan_onboarding.md` del §12). Este plan sí entra. Antes de commitear: `git status --short` y `git diff --cached --stat`, comprobando que no aparece `pedidosConfirmar*`. Atribución: la línea que indique el sistema.
3. **Lectura de videos del detalle:** en `datos/mapa/tutorialesComunidadDetalle.ts` con `import 'server-only'`, **sin** `'use server'`; solo la llama `[id]/page.tsx` tras el control de acceso. Igual canciones. (Un `'use server'` expone sus exports al navegador.)
4. **`?v=`:** `z.coerce.number().int().positive().optional()`; se busca solo entre los videos de esa tarjeta (orden `orden,id`); si no coincide, el primero; nunca se firma un video de otra tarjeta.
5. **Tipos y acciones (§5.2):** `TutorialAdmin = { id, titulo, portadaUrl, nivel, tema, orden, publicado, videos: VideoTarjeta[] }`. **Todas** las acciones (también las de videos) devuelven `TutorialAdmin[]` leído con `select('*, tutoriales_comunidad_videos(*)')`, ordenado en el dominio en los dos niveles. `PortadaUploader<TutorialAdmin[]>` con `subirAccion={(fd)=>subirPortadaTutorial(t.id, fd)}` y `onCambio={setLista}`. `moverVideo` reordena solo dentro de su tarjeta con `reordenarPorOrden<T extends {id:number;orden:number}>` extraído de `dominio/mapa/videosSobreJuan.ts:20` (Sobre Juan lo reusa). Portada con `subirYReemplazar`/`quitarImagen` de `datos/mapa/contenidoAdminComun.ts:65-94`: sumar `'tutoriales'|'canciones'` a su `carpeta` y a `storage.ts:21`; `eliminar…` borra la portada con `borrarImagen`. Lectura pública: `select('id,titulo,portada_url,nivel,tema,orden, tutoriales_comunidad_videos(duracion_seg)')`, calcula `cantidadVideos` y `duracionTotal`, filtra con `tarjetaVisible`, `unstable_cache(…, {tags:['tutoriales'], revalidate:300})`.
6. **§4.3:** `SelectorClasificacionClase` recibe solo `lessonId` y carga una vez por página con una promesa a nivel de módulo que llama `obtenerClasificacionClases()`; al guardar actualiza su estado local. No se toca `EditorLecciones` (lo usan `editor2/PanelSeccion.tsx` y `EditorRuta.tsx`); se inserta en `editor/FilaLeccion.tsx`. Etiqueta de caché propia `clasificacion` (no `catalogo`), sumada a las de `catalogoSugerencias`.
7. **«Visto» (0132):** triggers `before insert` (`ultima_vez := now()`) y `before update` (`new.veces := least(old.veces+1,100000); new.primera_vez := old.primera_vez; new.ultima_vez := now()`), con `set search_path = ''`. El navegador hace `upsert({user_id, tutorial_id},{onConflict:'user_id,tutorial_id'})` desde `componentesmapa/comunidad/MarcarTutorialVisto.tsx` (`useEffect`, una vez por montaje). `user_id` con `default auth.uid()`; igual en `desafio_nivel` y sus funciones/trigger con `set search_path = ''`.
8. **Gratis (§8.1):** `contexto && !premium && !admin && perfil.rutas.size===0 && perfil.cohortes.size===0 && !perfil.libro` (`comunidadPerfil.ts:96-99`); `contexto === null` → panel actual.
9. **Resultado pendiente:** `progreso/page.tsx` (dinámica) lee el último `desafio_nivel` en el servidor y lo pasa por prop; `RecuadroNivel` (cliente) solo sube el pendiente de `desafio-nivel:pendiente:v1` si hay sesión, lo borra y hace `router.refresh()`. (§7: el lector de navegador queda solo para esa subida.)
10. **Medición:** el prefijo es la palabra antes del primer `_`; `comunidad` y `panel` ya existen; solo se suma `desafio: 'el Desafío de nivel'` a `LUGAR_DEL_PREFIJO`.
11. **WhatsApp en el test:** el test, con `anfitrion`, manda `{fuente:'desafio-nivel', tipo:'listo'}`; el puente responde `{fuente:'anfitrion', tipo:'config', whatsapp}` a `ev.source` con `location.origin`. Sin respuesta no se muestran los botones 1 a 1.
12. Rutas completas: `src/componentesmapa/EditorLecciones.tsx`, `src/componentesmapa/comunidad/MenuComunidad.tsx`, `ReproductorVivo` en `componentesmapa/comunidad/`. Referencia «§8.1» del §14 = §8 punto 1.

## 16. Editor de Contenido web unificado (pedido de Juan, 09/12/2026, después del relevamiento)

**Lenguaje:** todo conjunto de videos es una **Playlist** (ruta → módulos; un módulo, un curso de Centro, un tutorial, una canción y el minicurso del Regalo son playlists). Cada elemento es un **Video**. Los rótulos del editor usan esas palabras.

**Campos (y nada más):**
| Qué | Campos |
|---|---|
| Ruta | Título · Portada · **Ícono** (solo las rutas) · Tema · Nivel · Publicado/No publicado |
| Playlist (módulo, curso de Centro, tutorial, canción, regalo) | Título · Portada · Tema · Nivel · Publicado/No publicado · **Material**: PDF **o** link de Drive (uno por playlist) |
| Video (clase, video de tutorial/canción/regalo, video de Centro, video de Sobre Juan) | Título · Tema · Nivel · Publicado/No publicado · Video (id de Bunny **o** link de YouTube, mismo campo y mismo normalizador en todas las pestañas). Sin portada. Duración: automática desde Bunny (nunca a mano; con YouTube no hay). Nivel y tema del video, por defecto los de su playlist |
| Clases de Centro | además, «Abierta sin cuenta» **queda como está** |

**Se quita del editor:** Subrutas (**se migran a módulos**, no se borran: la tabla queda como respaldo; regla «nada se borra si tiene datos»); Objetivo y Resultado esperado (ruta y Centro); Subtítulo/objetivo/resultado del Centro; subtítulo de los videos de Centro; texto bajo el video del Regalo; descripción de clase; PDF por clase y recursos por paso (pasan a Material de la playlist, sin perder lo cargado); sección Escalera; duración a mano (Regalo y tarjetas). «Estado disponible/oculta» + «publicado» → un solo Publicado/No publicado.

**Se mantiene igual:** landings de venta (se ajustan aparte), precio de la membresía, Recorrido, Libro, carga masiva de videos.

**Reglas de implementación:** quitar un campo del editor NO borra su columna (las lecturas viejas siguen andando), salvo subrutas. Antes de borrar subrutas, buscar toda referencia (`subruta`, `niveles_venta` con clave `subruta:`, compras, accesos, checkout, recorrido, catálogo, mapa web); en áreas críticas (pagos, mails, login, accesos comprados) **no se toca nada** y se informa: si hay compras o accesos que dependan de subrutas, la migración que borra la tabla se escribe con una guarda que aborta si hay filas referenciadas. Tema y nivel nuevos van en **una sola tabla aparte** `clasificacion_contenido (clave text primary key, nivel, tema)` con claves `ruta:<id>`, `curso:<id>`, `regalo`, `centro_video:<id>`, `sobre_juan:<id>`, `cancion:<id>` (las clases siguen en `clases_clasificacion` y los tutoriales en sus columnas); Publicado nuevo (videos de Centro y de Sobre Juan, videos de tarjetas) como columna con `default true`. Un vocabulario: `dominio/contenido/clasificacion.ts`.

**Diseño del editor (pedido de Juan, 09/12/2026):** más sencillo. Arriba de cada pestaña, un formulario corto «+ Nueva playlist» / «+ Nuevo video». Lo cargado aparece **replegado** (una fila: portada chica si es playlist, título, pastillas de tema y nivel, Publicado/No publicado) y se despliega al tocarlo. **Lo nuevo arriba** en el editor (por fecha de creación); el orden manual que ve el alumno se edita dentro de la playlist desplegada. Pestañas: Rutas y módulos · Centro · Tutoriales · Canciones · Regalo · Sobre Juan · Recorrido · Libro, con la misma fila replegable (un componente común). Sin textos de ayuda largos.

## 17. Para retomar (estado al cierre del 09/12/2026)

**Hecho (commits locales en `main`, SIN push por decisión de Juan):** fases 1–7, temas nuevos (0133), Canciones sin estilo/tonalidad, Contenido web unificado partes 1 y 2 (0134–0136), subrutas fuera del editor y migradas a módulos (0135, nada borrado), pestañas RUTAS · TUTORIALES · CANCIONES · CENTRO · REGALO · LIBRO · SOBRE JUAN · RECORRIDO, Recorrido simple solo Centro → lo pago (0137), Regalo sin nivel/tema, Tutoriales y Canciones en el desplegable Miembros del menú de arriba, candado para la cuenta gratis, Vivos con títulos bloqueados para la cuenta gratis, botón Entendido en la bienvenida, panel compacto, `/desafio` con 404 hasta publicar (`dominio/desafio/publicado.ts`), Armonía Aplicada → su ruta (por nombre), tests en verde (2297) y `verificar_migraciones.sql` completo.

**Juan:** correr 0127 → 0137 en orden (NO 0036, 0107, 0113: lo que creaban se retiró a propósito), verificar con `verificar_migraciones.sql`, probar en pantalla, push.

**Pendiente de código:** Rutas y módulos con fila replegable y «lo nuevo arriba»; pastillas de tema/nivel en las filas replegadas; «leer duraciones» para videos ya cargados de Tutoriales/Canciones; Escalera sigue en Regalo/Libro/productos; lecturas de subrutas en acceso/pagos quedan como respaldo (no se tocan).

**Publicar el test:** Juan descarga «mis correcciones» del mapa (viven en su navegador) y aprueba las preguntas de Herrera → aplicar correcciones → `node publicar-en-web.mjs Juegos/desafio-nivel` (vista previa y `--aplicar --verificar`) → `DESAFIO_PUBLICADO = true` → probar con `npm run dev`.

**Decidido por Juan:** panel resuelto (no se toca); Desafíos = suyos, exclusivos de la comunidad, cargados a mano (ver un video y hacer una tarea), por definir cómo se cargan; Recorrido pendiente de revisión (queda como está); cifrado dentro de Armonía; textos y botones los revisa él con los días; Centro y Sobre Juan solo YouTube; Regalo solo para leads.
