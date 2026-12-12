# Modelo de datos de la comunidad (boceto para las migraciones)

**Es un boceto de diseño, no SQL final.** Las migraciones se escriben al empezar cada fase, con las convenciones del repo
(`docs/reglas/backend.md` §migraciones). Nada de esto existe todavía en la base.

## Convenciones que hay que respetar

- **Numeración:** la última migración es la `0047_embudo`. La `0046` está **reservada** para `temas_usuario` de Machete Modal
  (rama sin unir a `main`). Las de la comunidad arrancan en la **`0048`**; **confirmar el número libre al empezar** (`ls supabase/migrations`).
- **Cada migración** es idempotente y aditiva, con encabezado en español que explica el porqué y cómo revertirla, y termina con
  `insert into public.registro_migraciones (id) …`. Se corre **a mano** en el SQL Editor de Supabase.
- **Al agregar una migración, siempre:** sumarla a `MIGRACIONES_CONOCIDAS` (`src/dominio/sistema/estado.ts`; hay un test que
  compara con la carpeta), sumar sus chequeos a `supabase/verificar_migraciones.sql` y anotarla en `docs/bitacora.md`.
- **RLS activada en todas las tablas.** Etapa A (fases 1 a 5): sin políticas para `authenticated`; solo `service_role` desde
  `src/datos/`. Etapa B (fase 6): políticas reales. Ver `acceso-y-permisos.md` §10.
- **Sin modificar** `cohortes`, `cohorte_inscripciones`, `enrollments`, `subscriptions`, `contactos`, `profiles` ni `routes`: solo se **leen**.
  Las referencias a esas tablas son `foreign key` de una sola dirección (`on delete set null`), nunca columnas nuevas en ellas.
- Funciones `security definer`: cerrarlas con `revoke … from public, anon, authenticated` y reotorgar a `service_role`
  (`docs/reglas/seguridad.md` §5.1).
- Identificadores `bigint generated always as identity`, como el resto del repo; personas como `uuid references auth.users`.

## Migración 0048 — núcleo (Fase 1)

| Tabla | Para qué | Columnas clave |
|---|---|---|
| `comunidad_espacios` | Lo que el prototipo llama "grupo": Inicio, Juegos y exámenes, cada ruta, cada cohorte, categorías propias | `nombre`, `tipo` (`global`/`ruta`/`cohorte`/`libro`), `vinculo_ruta_id` → `routes` (opcional), `vinculo_cohorte_id` → `cohortes` (obligatorio si `tipo = 'cohorte'`), `icono` (id del catálogo de `iconos-rutas.ts`), `orden`, `visible`, `archivado`, `creado_en` |
| `comunidad_canales` | Canales dentro de un espacio | `espacio_id` (cascade), `nombre` (único dentro del espacio), `tipo` (`charla`/`anuncio`/`tareas`/`entregas`/`envivo`/`material`/`juegos`/`historial`/`reglas`), `orden`, `protegido` |
| `comunidad_mensajes` | Mensajes de charla y anuncios | `canal_id`, `autor_id`, `texto` (largo máximo), `respuesta_a` (auto-referencia), `estado` (`visible`/`retenido`/`eliminado`), `motivo_retencion`, `fijado`, `eliminado_por`, `eliminado_en`, `creado_en` |
| `comunidad_lecturas` | Lo último que cada persona vio de cada canal | PK `(user_id, canal_id)`, `ultimo_mensaje_id`, `actualizado_en` |
| `comunidad_avisos` | La campanita | `user_id`, `tipo` (`respuesta`/`devolucion`/`moderacion`/`borrado`), `texto`, `canal_id`, `mensaje_id`, `leido`, `creado_en` |
| `comunidad_miembros_manuales` | Excepciones que carga Juan (becas, pruebas) | PK `(espacio_id, user_id)`, `nota`, `creado_por`, `creado_en` |
| `comunidad_reglas` | Texto del canal `reglas` (una sola fila) | `texto`, `actualizado_por`, `actualizado_en` |

Notas:
- **Canales que no se guardan:** `hoy` y el panel de administración **no** son canales; son pantallas del admin.
- **Mensaje eliminado:** se conserva la fila con `estado = 'eliminado'` y el texto vacío (quién, cuándo); la pantalla muestra
  "Mensaje eliminado por moderación".
- **Mensaje retenido** (antispam): `estado = 'retenido'`; lo ven solo su autor y el admin.
- **Sin leer** = mensajes con `id > ultimo_mensaje_id`, de otra persona, visibles para esa persona. Un índice
  `(canal_id, id)` en `comunidad_mensajes` alcanza.
- **Avisos:** la persona solo lee y marca leídos los suyos; los crea siempre el servidor.
- **Archivar una cohorte** es `archivado = true` en `comunidad_espacios`; no se toca `cohortes.estado`.
- **Íconos:** `icono` guarda un id del catálogo (`ICONOS_RUTAS`/`esIconoValido`), nunca una URL libre.
- **Espacio Libro:** `tipo = 'libro'`; pertenece quien tiene la categoría LIBRO (se lee de `contactos.compro_libro` por el mail verificado de la cuenta; ver
  `acceso-y-permisos.md` §12) o está en la lista manual. Semilla: canales `anuncios`, `dudas`, `videos-del-libro` y `material`.
- **Semilla (0048):** el espacio «Inicio» con `bienvenida`, `reglas` (protegido), `anuncios`, `general` y `presentate`; y el espacio «Libro» con `anuncios` y `dudas`. No hay canales públicos: todo `/comunidad/*` pide sesión. «Juegos y exámenes» (`biblioteca` y `mis-actividades-hechas`) entra con la migración de actividades (Fase 3), y los canales de tipo `tareas`, `entregas`, `envivo` y `material` en las fases que les dan contenido.

## Migración 0049 — moderación (Fase 2)

| Tabla | Para qué | Columnas clave |
|---|---|---|
| `comunidad_sanciones` | Advertencias, silencios, bloqueos y pausas preventivas | `user_id`, `tipo` (`advertencia`/`silencio`/`bloqueo`/`preventivo`), `motivo`, `duracion` (texto: "24 horas"/"7 días"), `vence_el`, `revisada_en`, `levantada_en`, `levantada_por`, `creado_por`, `creado_en`. **Vigente = `levantada_en is null`** |
| `comunidad_reportes` | Reportes de mensajes | `mensaje_id`, `reportado_por`, `estado` (`pendiente`/`resuelto`/`descartado`), `resuelto_por`, `creado_en` |
| `comunidad_eventos_antispam` | Qué frenó el antispam | `mensaje_id`, `user_id`, `regla`, `estado` (`pendiente`/`liberado`/`sancionado`), `resuelto_por`, `creado_en`, `resuelto_en` |
| `comunidad_antispam_config` | Reglas y umbral (una fila) | `enlaces`, `rafaga`, `repetido`, `umbral` (3 a 10) |
| `comunidad_registro_moderacion` | Auditoría append-only | `accion`, `usuario_id`, `motivo`, `detalle`, `hecho_por`, `creado_en` |
| `comunidad_respuestas_rapidas` | Textos guardados de Juan | `texto` (único), `orden` |

Notas:
- **Plazo cumplido = `vence_el <= ahora` y `levantada_en` y `revisada_en` vacíos.** Nunca se levanta solo: solo aparece en Hoy.
- El registro es **append-only** (nunca `update` ni `delete`).
- Una sola sanción vigente por tipo y persona; un bloqueo gana sobre un silencio.

## Migración 0050 — actividades (Fase 3)

| Tabla | Para qué | Columnas clave |
|---|---|---|
| `actividades` | Catálogo reutilizable | `tipo` (`quiz`/`app`/`video`), `titulo`, `estado` (`borrador`/`publicada`), `biblioteca`, `app_id` (de una lista permitida), `enlace_video` |
| `actividad_preguntas` | Preguntas de un examen | `actividad_id`, `texto`, `explicacion`, `orden` |
| `actividad_opciones` | Opciones **sin** la respuesta | `pregunta_id`, `texto`, `orden` |
| `actividad_claves` | **Cuál es la correcta** | `pregunta_id` → `opcion_id`. **Solo `service_role`**: la respuesta correcta nunca viaja al navegador antes de contestar |
| `actividad_asignaciones` | Dónde aparece (el canal de tareas de un espacio) | `actividad_id`, `canal_id`, `orden` |
| `actividad_intentos` | Historial por persona | `user_id`, `actividad_id`, `puntaje`, `total`, `respuestas` (jsonb), `creado_en` |

Notas:
- **La corrección se hace en el servidor**; el cliente recibe puntaje y explicación recién después de responder.
- Si se edita un examen, los puntajes viejos **no se recalculan**.
- El tipo `app` solo carga apps de una **lista permitida** (id → dirección), dentro de un `iframe` con `sandbox`; el resultado vuelve
  por `postMessage` y el servidor lo valida y verifica el origen. Una app de la lista debe emitir `{ tipo: 'resultado', app, puntaje, total }`.

## Migración 0051 — entregas de video (Fase 4)

| Tabla | Para qué | Columnas clave |
|---|---|---|
| `comunidad_entregas` | Un video de un alumno en una semana de su cohorte | `user_id`, `canal_id`, `semana`, `bunny_video_id` (se vacía al borrar), `consentimiento_en` (**obligatorio**), `borrar_en`, `borrado_en`, `conservar`, `conservar_permiso_en`, `devolucion_texto`, `devolucion_por`, `devolucion_en`, `creado_en` |
| `comunidad_entregas_borrado` | Auditoría del borrado | `entrega_id`, `motivo` (`automatico`/`manual`/`alumno`), `resultado`, `hecho_por`, `creado_en` |

Reglas de borrado:
- `borrar_en = fin de la cohorte + 30 días`, calculado cuando la cohorte pasa a `finalizada`; **7 días antes** se avisa en la campanita
  con el botón de descarga.
- El borrado llama a Bunny `DELETE` y **recién después** marca `borrado_en` y vacía `bunny_video_id`. Un `404` cuenta como "ya
  estaba borrado" (idempotente). Si Bunny falla no se marca nada, se registra el error y se reintenta al día siguiente.
- Queda la **devolución escrita** y el puntaje; se pierde solo el video.
- **Cron:** `vercel.json` ya tiene dos crons diarios; el plan gratis de Vercel limita la cantidad. Proponer correr el borrado
  dentro de `src/app/api/cron/recordatorios-cohorte/route.ts` (protegido con `CRON_SECRET`) en vez de sumar uno. **Verificar el plan.**
- Una entrega "conservada" solo con permiso aparte del alumno, registrado.

## Almacenamiento y servicios

- **Imágenes** de la comunidad: no hay (los usuarios gratis no suben archivos). Si hiciera falta, un bucket **privado** con
  URLs firmadas (los buckets actuales, `portadas` y `materiales`, son de lectura pública).
- **Video de entregas:** **biblioteca de Bunny aparte** de las clases. El alumno sube **directo del navegador a Bunny** con una
  firma que genera una Server Action tras validar la sesión y la inscripción (si pasara por Vercel chocaría con el límite de
  tamaño del cuerpo). Topes sugeridos: 60–90 s, 200 MB, mp4/mov.
- `src/datos/bunny.ts` hoy solo firma la reproducción (`tokenBunny`, `urlDeReproduccion`): hay que sumarle la subida firmada y `borrarVideo()`.
  El envoltorio de un servicio externo es **un solo archivo**.
- **Variables de entorno nuevas** (solo nombres; los valores van en Vercel, nunca en el chat ni en el repo): clave de API y
  id de la biblioteca de entregas. Sumarlas a la lista de `src/dominio/sistema/estado.ts`.

## Consultas que conviene tener resueltas desde el principio

1. Menú de una persona: espacios visibles + sus canales + contador de sin leer, **en una sola consulta por pantalla** (patrón de
   `datos/pantallasAdmin.ts` y `datos/mapa/juntarPartes.ts`, que existen para evitar varios viajes).
2. Pertenencia: un solo cálculo por pedido con inscripciones confirmadas, compras vigentes, suscripción y lista manual de la persona.
3. Mensajes de un canal: paginados (últimos N y "ver anteriores"); nunca traer todo.
