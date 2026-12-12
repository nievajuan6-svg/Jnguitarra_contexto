# Acceso y permisos de la comunidad

Especificación de **quién ve qué, quién escribe dónde y qué le pasa a quien rompe las reglas**. La referencia
ejecutable es el prototipo (`prototipo/permisos.js`, `categorias.js`, `moderacion.js`, `antispam.js`, `noleidos.js`).
En la web, estas reglas viven como **funciones puras en `src/dominio/comunidad/`, con tests**, y el servidor las usa
para decidir; el navegador nunca decide.

## 1. Quién es cada persona

La categoría **no se carga a mano**: se calcula de las mismas tablas que ya deciden el acceso en el resto del sitio.

| Categoría | De dónde sale | Dato |
|---|---|---|
| Visitante | Sin sesión | — (en la web no ve nada: se lo redirige al login) |
| Gratis | Con sesión y sin nada de lo de abajo vigente | cuenta de `profiles` |
| Cohorte | Inscripción **confirmada** en esa cohorte | `cohorte_inscripciones` (`estado = 'confirmada'`, `user_id` = la persona) |
| Ruta | Compra vigente de esa ruta | `enrollments` (`expires_at > ahora`) — la lógica ya existe en `src/datos/mapa/acceso.ts` |
| Suscriptor | Suscripción activa | `subscriptions` (`status = 'active'` y `expires_at > ahora`) |
| Libro | Compró el libro | `contactos.compro_libro` (lo marca la venta de Tiendup o la importación de Contactos), **unido por el mail verificado de la cuenta**: ver §12 |
| Admin | Rol admin | `profiles.role` (`src/dominio/cuentas/roles.ts`) |

- Una persona puede ser varias a la vez (por ejemplo, cohorte **y** ruta). Se muestran todas; la principal, en este
  orden: cohorte, suscriptor, ruta, **libro**, gratis.
- **No usar `profiles.role` solo** para decidir (`gratis`/`ruta`/`suscriptor`): se calcula de las tablas de compra.
- La regla "compra vigente **o** suscripción activa" es la de `acceso.ts` (`tieneAccesoARuta`): cancelar o vencer una
  nunca apaga la otra. La comunidad la reutiliza tal cual.

## 2. Cómo se asigna a un espacio

No hay "asignar usuarios": la pertenencia se **calcula** al pedir cada pantalla.

| Tipo de espacio | Pertenece quien… |
|---|---|
| Global (Inicio, Juegos y exámenes, categorías propias) | tiene sesión |
| Cohorte | tiene inscripción confirmada en la cohorte **vinculada** al espacio (`vinculo_cohorte_id`) |
| Ruta | tiene la ruta vinculada comprada y vigente **o** suscripción activa; si el espacio no está vinculado a una ruta, solo por la lista manual |
| Libro (el espacio del libro) | tiene la categoría **Libro** (§12) |
| Cualquiera | está en la **lista manual** del espacio (`comunidad_miembros_manuales`): becas, pruebas, excepciones que carga Juan por email |

- Al pagar, el webhook de Mercado Pago ya escribe la inscripción; la comunidad solo la lee. **No se toca el código de pagos.**
- Al vencer una compra de ruta, la persona **pierde el permiso de escribir** y conserva el de leer (queda como Gratis).
- **Inscripción sin cuenta asociada** (`user_id` nulo): el webhook crea o vincula la cuenta al aprobar el pago, así que es
  raro y suele ser una cuenta borrada. Esa persona **cuenta como Gratis** hasta que haya una cuenta. Acción manual
  prevista: "vincular por email" en la pestaña Miembros.
- Aviso: `cohorte_inscripciones.user_id` es nulable (`on delete set null`); el cálculo de pertenencia debe filtrar por
  `user_id = la persona` y no por email.

## 3. Reglas de lectura y escritura

Orden de evaluación: **bloqueo > admin > cohorte archivada > canal público > sesión > pertenencia**.

**Leer** un canal:
1. Admin: todo.
2. Cohorte **archivada**: nadie más que el admin (no se muestra ni en el menú; un pedido directo da "no encontrado").
3. Cuenta **bloqueada**: solo el canal `reglas` (para saber qué incumplió).
4. **No hay canales públicos en la web** (decisión del 06/10/2026): todo `/comunidad/*` pide sesión. El prototipo deja leer a los visitantes `bienvenida`, `reglas` y `anuncios` y ver la estructura con candados; en la web eso no existe.
5. Sin sesión: nada; se redirige al login.
6. Con sesión: espacios globales y **todos los de ruta** (solo lectura si no pertenece); espacios de cohorte, solo sus miembros; el espacio **Libro**, solo quien tiene la categoría LIBRO (los demás ven la estructura con candado).

**Escribir** en un canal:
1. Admin: en todos menos `reglas` y los de una cohorte archivada.
2. Nunca en los canales de solo lectura: `anuncio`, `juegos`, `reglas`, `historial`, `envivo`, `material`.
3. Nunca sin sesión, ni con cuenta **bloqueada**, **silenciada** o en **pausa preventiva**.
4. El resto: solo si pertenece al espacio (global: cualquier cuenta con sesión; ruta y cohorte: sus miembros).

**Toda persona con sesión ve la estructura**: el menú muestra cohortes y rutas aunque no pertenezcan (con candado en las cohortes ajenas),
porque eso invita a comprar. El **contenido** sigue las reglas de arriba.

**Un canal siempre existe para quien no puede leerlo** salvo la cohorte archivada, que desaparece.

## 4. Ciclo de vida de una cohorte en la comunidad

`abierta` → `finalizada` → `archivada`.

| Estado | Quién la ve | Qué pasa |
|---|---|---|
| abierta | Sus miembros (y el menú, con candado, a los demás) | Normal |
| finalizada | Igual | Sigue visible; se calcula la fecha de borrado de los videos de entrega (fin + 30 días) |
| archivada | **Solo el admin** (en solo lectura, marcada) | Desaparece para todos; se puede restaurar |

`cohortes.estado` ya admite `abierta`, `cerrada` y `finalizada`. **`archivada` es un concepto de la comunidad**: se guarda en la
tabla de espacios (`archivado`), no se agrega a `cohortes`.

## 5. Moderación (siempre manual, siempre con aviso)

| Medida | Efecto | Quién la aplica |
|---|---|---|
| Advertencia | Aviso en la campanita de la persona | Juan |
| Silencio 24 h / 7 días | Puede leer, no escribir | Juan |
| Bloqueo | Solo puede leer las reglas | Juan |
| Pausa preventiva | Cuenta pausada o mensaje retenido, **hasta que Juan lo revise** | El antispam (solo frena) |

- **Los silencios no se levantan solos.** Al cumplirse el plazo aparecen en Hoy ("Sanciones con el plazo cumplido") y Juan
  elige **Levantar** o **Mantener**. El plazo sirve para avisarle, no para actuar. Se guarda `vence_el` y un `revisada_en`.
- **Eliminar un mensaje** deja el aviso "Mensaje eliminado por moderación" y se guarda quién y cuándo; el texto se vacía.
- **Reportes:** cualquier persona con sesión puede reportar un mensaje ajeno; llega a Hoy y a la pestaña Moderación.
- **Registro:** cada acción (advertir, silenciar, bloquear, liberar, eliminar, vaciar un chat, cambiar reglas, renombrar o
  borrar un canal, archivar una cohorte) queda en un registro append-only.
- **Motivo:** se elige de una lista (Spam o promoción, Falta de respeto, Contenido inapropiado, Otro) y se guarda.
- La persona sancionada recibe un aviso en la campanita; **nunca un mail**.

## 6. Antispam preventivo

Solo **frena y avisa**; la decisión es de Juan. Se configura en la pestaña Antispam (cada regla se enciende o apaga).

| Regla | Se activa cuando… | Qué hace |
|---|---|---|
| Enlaces de cuentas gratis | El mensaje tiene una dirección web (`http(s)://`, `www.`, `algo.com/.net/.org/.ar`) y la cuenta es **Gratis** | Retiene el mensaje: lo ven solo su autor ("En revisión") y el admin ("Retenido: motivo") |
| Muchos mensajes seguidos | `N` mensajes en 30 s (por defecto 5, ajustable de 3 a 10) | Retiene el mensaje y **pausa la cuenta** |
| Mensaje repetido | El mismo texto 3 veces seguidas | Retiene el mensaje y **pausa la cuenta** |

- No se aplica a Juan. La regla de enlaces **no** se aplica a quien ya es de ruta, cohorte, suscriptor o **libro** (todas son compras).
- En Hoy aparece cada caso con tres acciones: **Liberar** (devuelve el mensaje y levanta la pausa), **Eliminar y silenciar
  24 h**, o **Bloquear** (con confirmación en dos pasos). El autor recibe su aviso en la campanita.
- Solo se evalúa en canales de charla.
- En el prototipo "Vos" es un único autor para todas las cuentas de prueba; en la web cada persona va separada.

## 7. Mensajes sin leer

- Cada persona tiene su propio "visto" por canal. Un mensaje es **nuevo** si es de otra persona, no está eliminado, la
  persona puede verlo (un retenido no cuenta para los demás) y llegó después de lo último que vio.
- **Contador** en el menú por canal (y en el grupo si está plegado; en celular, suma en el botón "Espacios").
- **Aviso emergente** cuando llega un mensaje a un canal que la persona **no está mirando**: se agrupan en uno solo por canal
  ("3 mensajes nuevos en #general"), máximo 3 a la vez, no se apagan solos, se cierran con la ✕ o **al abrir el canal**.
- Abrir un canal lo deja leído y apaga su aviso.
- Implementación sugerida: una fila por (persona, canal) con el id del último mensaje visto; sin leer = mensajes con id mayor
  de otras personas. Primera versión web: se actualiza al volver a la pestaña y cada 60 s; tiempo real en la Fase 6.

## 8. Avisos (la campanita)

Sin mails. Cada aviso es una fila para **una sola persona** (solo ella la ve).

| Tipo | Cuándo se crea |
|---|---|
| `respuesta` | Alguien responde a un mensaje suyo ("Juan te contestó en #general") |
| `devolucion` | Juan da la devolución de una entrega |
| `moderacion` | Advertencia, silencio, mensaje eliminado, mensaje retenido o pausa, sanción levantada, mensaje liberado |
| `borrado` | Termina su cohorte (con la fecha de borrado y el botón de descarga) y cuando se borran sus videos |

- Se ve en el panel del alumno (`AlumnoShell`) y en la comunidad; al tocar un aviso, lleva al canal y se marca leído.
- **A Juan no se le avisa por la campanita:** usa la pantalla Hoy.

## 9. "Ver como" (solo admin)

- Permite al admin mirar la comunidad como Gratis, Ruta, Cohorte o Libro (el Visitante, en la web, solo ve el login) para comprobar que nada se filtra.
- **Se resuelve en el servidor:** el admin pide la pantalla indicando el perfil simulado; el servidor verifica que quien pide es
  admin y calcula los permisos con las mismas funciones puras sobre un perfil armado (sin usar sus datos reales). No cambia
  la sesión ni ejecuta acciones a nombre de nadie.
- Mientras se usa, un cartel fijo lo avisa ("Estás viendo como: …") con un botón para volver. En esa vista desaparece todo lo de
  administración.
- Un usuario que no es admin **nunca** ve este control, en ningún ancho de pantalla (en el prototipo falló en celular por una
  regla de CSS que pisaba el atributo `hidden`; ver `pruebas.md`).
- "Sesión (demo)" del prototipo **no existe en la web**: es solo el reemplazo del login.

## 10. Dónde se resuelve el permiso (dos etapas)

- **Etapa A (Fases 1 a 5):** las tablas quedan **cerradas** para `authenticated` (RLS activada, sin políticas, como
  `enrollments` y `subscriptions`); todo pasa por `datos/comunidad.ts` con `clienteAdmin()` **después** de que
  `dominio/comunidad/permisos.ts` decida. Es el mismo criterio que `acceso.ts`.
- **Etapa B (Fase 6, tiempo real):** Supabase Realtime necesita políticas RLS reales. Se crea una función
  `security definer` de pertenencia, **cerrada con `revoke … from public, anon, authenticated` y reotorgada a `service_role`**
  (`docs/reglas/seguridad.md` §5.1), y políticas por tabla. La regla de TypeScript y la de SQL deben dar el mismo resultado:
  hay que probarlo con un test que recorra cada categoría contra cada canal.

## 11. Pantallas de administración

- Son **solo para Juan** y viven **dentro de la comunidad** (`/comunidad/admin/hoy` y `/comunidad/admin/panel`), como un grupo
  "Administración" del menú que nadie más ve. **No hay nada en `/admin`**: ni entrada, ni pantallas, ni alertas en su Hoy (decisión del 06/10/2026).
- Cada página verifica `esAdmin()` en el servidor y responde `notFound()` a quien no lo es (no "sin permiso": ni siquiera confirma que existen).
- El **Hoy de la comunidad** es independiente del Hoy de `/admin`; Juan lo mira dentro de la comunidad. Sin mails ni avisos fuera de ella.
- Ver `pantallas-y-codigo.md` §1 para las URLs y el resguardo en `RUTAS_PROTEGIDAS`.

## 12. Categoría LIBRO

**Qué es:** quien compró el libro. Decisión de Juan del 06/10/2026: la comunidad del libro tiene **acceso a más contenido**, así que es una categoría
propia de usuario (reemplaza la promesa vieja de «acceso gratis a la comunidad de Skool»).

**Qué da:**
- Un **espacio propio, «Libro»** (`comunidad_espacios.tipo = 'libro'`), con más contenido: propuesta de canales `anuncios`, `dudas`,
  `videos-del-libro` (actividades de video asignadas a ese canal, Fase 3) y `material`. Lo ven con candado quienes no son LIBRO.
- Todo lo de una cuenta con sesión: escribe en **General** y lee las rutas (sin escribir), igual que un usuario Gratis. **No** entra a cohortes.
- Es una **compra**: no pasa por la regla de enlaces del antispam. **El libro no vence**, así que el acceso no caduca.
- Figura con su categoría (etiqueta **dorada**, el color «destacado/libro» de `tokens.css`) dentro de la comunidad, solo para Juan (chat, reportes, lista de usuarios y filtro por categoría).

**Cómo se calcula (distinto de cohorte y ruta):**
- **El sistema del libro no cambia** (decisión de Juan, 06/10/2026): hoy se compra por **Tiendup**, y el webhook (`src/app/api/webhooks/tiendup-sale/route.ts`) marca `contactos.compro_libro` cuando el producto es el libro o el cuaderno. La marca también se puede cargar importando mails en Contactos con la casilla «compró el libro». No hay `user_id` ligado a la compra: se une con la cuenta **por el mail**. Reutilizar la unión por mail que ya hace `src/datos/personas.ts`.
- **Exigir el mail verificado** (`email_confirmed_at` de Auth) y comparar **sin distinguir mayúsculas**. Sin esto, alguien podría registrarse con el
  mail de otra persona y quedar como LIBRO.
- Si la persona compró con **otro mail** o fuera de Tiendup: Juan carga ese mail en Contactos con «compró el libro» (ya existe) o la suma a mano en «Miembros» del espacio Libro.
- No se agrega ninguna columna a `contactos`: solo se lee.

**Cómo entra la persona:** Juan **invita a la gente del libro** con la invitación que ya existe (`invitarUsuario` en `src/acciones/admin.ts`, sin cohorte): la cuenta nace con ese mail y LIBRO se calcula solo. Quien se registra por su cuenta también lo recibe si usa el mail de la compra; el texto de venta (copy de Juan) lo explica. La comunidad **no manda mails**.

**Alcance (decisión de Juan, 06/10/2026):** LIBRO es solo **un sector nuevo de la comunidad**. No agrega nada al panel admin de la web (ni etiqueta ni filtro en Personas), ni al panel de usuario, ni un rol nuevo: `roles.ts`, `profiles_role_valido` y `proteger_role` no se tocan y no hay migración.

## 13. Antes de la apertura

Mientras `COMUNIDAD_ABIERTA` (`src/contenido/comunidad.ts`) esté apagado, **toda la comunidad responde «no encontrado» a cualquiera que no sea admin**, aunque tenga
sesión y conozca la URL, y el panel del alumno no muestra el enlace. Así se construye y se prueba (Juan, con «Ver como») sin que nadie la vea a medio hacer. Se enciende
el día de la apertura, junto con el borrado de la landing (`cierre-de-skool.md` §2).

