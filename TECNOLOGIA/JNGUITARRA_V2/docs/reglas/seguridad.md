# seguridad.md — qué es secreto, quién puede ver qué, y qué hacer cuando algo sale mal

**La seguridad no es una fase.** No se agrega al final: se decide antes de escribir el primer
endpoint. Este documento existe porque a partir de ahora va a haber **datos de otras personas** en el
sistema — emails, contraseñas, y más adelante pagos. Eso cambia el nivel de responsabilidad.

Escrito el 31/08/2026. Alcance: todo el repo.

---

## 1. Las tres reglas de oro

Si todo lo demás se olvida, estas tres no.

1. **La autorización real vive siempre en el servidor, nunca en el front.**
   Esta regla ya existe en el repo y se conserva **textual** porque está repetida en cuatro archivos
   (`JNGUITARRA_MAPA/CLAUDE.md`, `backend/AGENTS.md`, `frontend/AGENTS.md`, `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md`):
   *"El front nunca es la barrera de seguridad: aunque alguien vea una pantalla que no le
   corresponde, la API no le devuelve los datos."*
   **Por qué:** esconder un botón no protege nada. Cualquiera abre las herramientas del navegador y
   ve la dirección que ese botón iba a llamar. Si la barrera no está del lado del servidor, no hay
   barrera.

2. **Ninguna clave secreta toca el navegador. Nunca.**
   Todo secreto vive en variables de entorno del servidor y **nunca se sube al repositorio**.
   **Por qué:** todo lo que llega al navegador es público, sin excepción. No hay forma de "ocultarlo
   un poco". Si una clave llegó al navegador, esa clave está quemada.

3. **Todo lo que manda un usuario es hostil hasta que el servidor lo valida.**
   Un email, un nombre, un archivo, un aviso de pago: se valida **en el servidor**, aunque ya se haya
   validado en el formulario.
   **Por qué:** la validación del formulario es una comodidad para el usuario, no una defensa. Se
   saltea con dos clics.

   ⚠️ Convención desde el 07/09/2026 (auditoría de sesión, checklist "Media"): los endpoints y server
   actions **existentes** validan a mano (funciones en `dominio/*/validaciones.ts` + checks inline) y
   eso queda tal cual, no se reescribe por reescribir. Todo endpoint o server action **nuevo** valida
   su input con `zod` (ya está en `package.json`) en vez de sumar otro validador manual — un solo
   patrón hace que cada endpoint nuevo no reinvente la suya.

---

## 2. Secretos y variables de entorno

### 2.1 Qué es público y qué no

Esta es la distinción que más equivocaciones causa, y conviene tenerla clara antes de tocar Supabase:

| Clave | ¿Puede ir al navegador? | Por qué |
|---|---|---|
| URL del proyecto de Supabase | **Sí** | Es una dirección, no un permiso |
| Clave `anon` de Supabase | **Sí** | Está diseñada para eso: pasa por las reglas de permisos (RLS) igual que cualquier visitante |
| Clave `service_role` de Supabase | **NUNCA** | **Saltea todas las reglas de permisos.** Quien la tiene puede leer, cambiar y borrar cualquier fila de cualquier tabla |
| Claves de Stripe, Mercado Pago, PayPal (las secretas) | **NUNCA** | Permiten mover plata |
| Secreto de firma de webhooks | **NUNCA** | Sin él, cualquiera puede fingir un pago |
| Clave de la API de Bunny | **NUNCA** | Permite subir, borrar y firmar accesos a los videos |

**Regla dura:** una clave secreta **nunca** va en una variable de entorno con prefijo `PUBLIC_`,
`VITE_` ni `NEXT_PUBLIC_`.
**Por qué:** esos prefijos son una instrucción explícita para meter el valor dentro del archivo que
se descarga el navegador. No es una convención de nombres: es lo que hace la herramienta.

### 2.2 Reglas

1. Los secretos viven **solo** en el panel de variables de entorno de Vercel. **Nunca** en el
   código, **nunca** en un `.env` commiteado.
2. Todo proyecto tiene un **`.env.example`** con los nombres de las variables, **sin los valores**,
   y con un comentario que explique para qué sirve cada una.
   Modelo a copiar: el `.env.example` de la raíz de `JNGUITARRA_MAPA`, que además incluye el comando
   para generar el valor y advierte que cambiarlo cierra las sesiones abiertas. Ese es el estándar.
   ⚠️ El de `backend/.env.example` tiene una sola línea vacía: no sirve de modelo.
3. En Vercel, las variables sensibles se **marcan como secretas**. Eso activa el escaneo, que falla
   el deploy si la clave aparece en los archivos publicados.
   **Por qué:** es la única red que avisa antes de que la clave llegue a internet, no después.
4. **Si el código no encuentra un secreto obligatorio, no arranca.** Nunca cae en un valor por
   defecto.
   **Por qué, con un caso real de este repo:** `JNGUITARRA_MAPA/backend/app/security.py` línea 21
   usa `"dev-secret-inseguro"` cuando falta la clave. Esa clave es la que firma las sesiones: quien
   la conoce puede fabricarse una sesión de admin. Está mitigado en Docker (`docker-compose.yml`
   línea 22 aborta el arranque si falta), pero **no** si alguien levanta el backend fuera de Docker.
   El fail-fast tiene que estar en el código, no solo en el despliegue.
5. **Rotación:** las claves se cambian una vez por año, y **de inmediato** ante cualquier sospecha de
   filtración.

---

## 3. Contraseñas

1. **Una contraseña nunca se guarda como se escribió.** Se guarda su hash con bcrypt o argon2.
   Con Supabase esto viene resuelto y **no hay que escribir nada** — es una de las razones para
   usarlo.
2. **Una contraseña nunca se registra en un log, ni se manda por email, ni aparece en un mensaje de
   error.** Tampoco los tokens de sesión.
3. **Largo mínimo: 8 caracteres.** Sin exigir mayúsculas, números ni símbolos.
   **Por qué:** las reglas complicadas producen contraseñas peores (la misma de siempre con un `1` al
   final) y anotadas en un papel. El largo importa más que la variedad.
   ✅ V2 lo cumple: `PASSWORD_MIN = 8` (`dominio/constantes.ts`), validado en
   `validarPassword()` (`dominio/cuentas/validaciones.ts`) antes de llegar a Supabase Auth, en los
   tres formularios que piden contraseña (`/registro`, `/inscripcion/completar`, `/onboarding`).
4. **Largo máximo: 72 caracteres**, y se valida antes de hashear.
   **Por qué:** bcrypt no acepta más de 72 bytes. En las versiones nuevas eso **lanza un error**, así
   que una contraseña larga hoy produce un error 500 en el registro en vez de un mensaje claro.
   ✅ V2 lo cumple: `PASSWORD_MAX = 72` en el mismo `validarPassword()`.
5. **Recuperar contraseña nunca revela si el email existe.** La respuesta es siempre la misma: *"Si
   ese email tiene una cuenta, te mandamos un enlace."*
   **Por qué:** si no, el formulario de recuperación se convierte en una máquina de averiguar quién
   es cliente tuyo.
6. **Cambiar la contraseña cierra las demás sesiones.**
   **Por qué:** si alguien cambia su contraseña es, muchas veces, porque sospecha que se la robaron.
   Si las sesiones viejas siguen abiertas, el cambio no sirvió de nada.
   ✅ V2 lo cumple: `cambiarPassword()` (`datos/mapa/perfil.ts`) llama
   `supabase.auth.signOut({ scope: 'others' })` justo después de actualizar la contraseña. Mismo
   criterio en `restablecerPassword()` (`acciones/auth.ts`, el flujo de "olvidé mi contraseña").

---

## 4. Sesiones

1. La cookie de sesión es **`httpOnly`** (el JavaScript de la página no la puede leer),
   **`Secure`** (solo viaja por HTTPS) y **`SameSite=Lax`** — el ideal para una cookie de sesión
   clásica, firmada por el propio backend.
   ⚠️ **V2 no usa ese modelo, y vale la pena que quede anotado por qué**: la sesión la maneja
   `@supabase/ssr` (`createServerClient`, `datos/supabase/servidor.ts`), el paquete oficial de
   Supabase para Next.js. Sus cookies por defecto (`DEFAULT_COOKIE_OPTIONS`,
   `node_modules/@supabase/ssr/.../constants.js`) tienen `sameSite: "lax"` pero **`httpOnly: false`
   y sin `secure` explícito** — a propósito del lado de Supabase: el cliente de navegador
   (`createBrowserClient`) necesita poder leer esa cookie para hidratar la sesión sin un viaje extra
   al servidor. No es un descuido de este repo, es cómo está diseñado el paquete oficial.
   **Mitigado en la práctica**, no eliminado: Vercel sirve todo por HTTPS y `next.config.ts` ya manda
   `Strict-Transport-Security`, así que en producción la cookie nunca viaja por HTTP una vez que el
   navegador vio la primera respuesta con ese header. El hueco teórico es la primerísima visita antes
   de que HSTS se aplique — mandar el dominio a `hstspreload.org` (ver `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_dominio.md`) lo
   cierra del todo, porque ahí el navegador ya sabe forzar HTTPS antes de la primera conexión.
2. **La sesión se guarda en una cookie, nunca en `localStorage`.**
   **Por qué:** cualquier script que se cuele en la página puede leer `localStorage`. Una cookie,
   aunque no sea `httpOnly` en este stack (ver arriba), sigue sin ser accesible por un script de un
   origen distinto — la protección real contra XSS de terceros sigue siendo la CSP (`next.config.ts`).
3. **Duración**: la maneja Supabase Auth (token de acceso corto + refresh token), renovada
   automáticamente por `actualizarSesion()` (`datos/supabase/middleware.ts`) en cada pedido.
4. **Cerrar sesión borra la cookie del lado del servidor**, no solo del navegador — `salir()`
   (`acciones/auth.ts`) llama `supabase.auth.signOut()`.

---

## 5. Permisos: quién ve qué

1. **Row Level Security activada en todas las tablas, sin excepción.**
   **Por qué:** en Supabase, una tabla sin RLS es una tabla **pública**: cualquiera con la dirección
   del proyecto y la clave `anon` — que está en el navegador de todo el mundo — la puede leer entera.
   No es una capa extra de protección: es *la* protección.
2. **La regla de acceso se escribe una sola vez.** Es la de `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) §4bis.1: *un
   usuario ve un contenido si es libre, o si tiene una compra vigente de esa ruta, o si tiene una
   suscripción activa.* Vive en la base como política de RLS, no repetida en cada página.
   **Por qué:** una regla repetida en quince lugares es una regla que en el decimosexto se olvidó.
3. **La clave `service_role` se usa lo menos posible**, y solo en el servidor: para lo que el admin
   hace y ninguna regla de RLS puede expresar.
4. **El identificador del usuario sale siempre de la sesión, nunca de lo que mande el navegador.**
   **Por qué:** si el usuario a modificar viene en el pedido, cualquiera cambia ese número y opera
   sobre la cuenta de otro. El piloto ya lo hace bien: lo saca siempre de la sesión.
5. **Un endpoint de admin se protege a nivel de grupo, no uno por uno.**
   El piloto ya lo hace bien y conviene conservarlo (`app/routers/admin_contenido.py` línea 47:
   `APIRouter(dependencies=[Depends(require_admin)])`, que cubre ~30 endpoints de una).
   **Por qué:** protegiendo de a uno, el día que agregás el endpoint número 31 te lo olvidás.

---

## 6. Datos de las personas

1. **No se pide un dato que no se va a usar.** Para la cuenta gratuita alcanza con email y
   contraseña. Nombre, teléfono, país y fecha de nacimiento: **no**, hasta que haya una razón
   concreta.
   **Por qué:** todo dato guardado es un dato que hay que proteger, que hay que borrar si lo piden, y
   que se filtra si algo sale mal. El dato más seguro es el que no se pidió.
2. **Se dice qué se guarda y para qué**, en la página de privacidad, en castellano y sin letra chica.
   Hoy la plataforma ya tiene esas páginas editables desde el panel; hay que ponerlas al día **antes**
   de abrir el registro público, no después.
3. **Una persona puede pedir ver, corregir o borrar sus datos**, y se le responde. En Argentina esto
   no es cortesía: la Ley 25.326 lo exige, con plazos.
4. **Borrar una cuenta borra los datos personales de verdad.** Lo que se conserva (por ejemplo, que
   hubo una compra) se conserva sin el email.
5. ⚠️ **Pendiente antes de abrir el registro público:** la Ley 25.326 obliga a **inscribir la base de
   datos en el Registro Nacional de Bases de Datos Personales** de la AAIP, con su finalidad y sus
   medidas de seguridad. Las multas van de $1.000 a $100.000. **No es asesoría legal** — es un
   pendiente a consultar con alguien que sepa antes de la Fase 6. Ver `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) §9.

---

## 7. El registro gratuito es una puerta pública

Hasta ahora el sistema no tenía puerta. Ahora sí, y las puertas públicas se golpean.

1. **Verificación de email obligatoria antes de dar acceso.** Nadie entra a QUINT ni al curso del
   Centro sin confirmar que el email es suyo.
   **Por qué:** sin esto, la lista de emails —que es el activo que estás construyendo— se llena de
   direcciones inventadas y no sirve para nada.
2. **Límite de intentos** en registro, login y recuperación de contraseña: unos pocos por minuto por
   dirección IP.
   **Por qué:** sin límite, el formulario de login admite prueba y error infinita de contraseñas.
   ✅ V2 lo cumple: `intentoPermitido()` (`datos/supabase/seguridad.ts`, tabla de
   `0002_seguridad.sql`) aplicado en `entrar()`/`registrarse()` (`acciones/auth.ts`), identificando
   por IP con `identificadorPedido()` (`datos/identificador.ts`, que lee
   `x-vercel-forwarded-for`/`x-real-ip` en Vercel).
3. **Cloudflare Turnstile en el formulario de registro.** Es gratis, funciona aunque el sitio no esté
   en Cloudflare, y en la mayoría de los casos el visitante ni lo ve.
4. **El token de Turnstile se valida en el servidor.**
   **Por qué:** mostrar el cuadrito y no verificarlo del lado del servidor no protege nada: el bot
   manda el formulario directo, sin pasar por la página.
5. **Se rechazan los emails descartables** de los servicios de correo temporal.

---

## 8. Registro de lo que pasa

✅ V2 lo cumple: `registrarEvento()` (`datos/supabase/seguridad.ts`) se llama en cada acción sensible
— `login_fallido`, `alta_cuenta`, `cambio_rol`, `invitar_usuario`, `accion_admin` (otorgar/revocar
acceso, eliminar usuario, aviso a una cohorte), y el webhook de Mercado Pago guarda el aviso completo
en `webhooks_mercadopago` **siempre**, se procese o se descarte (regla de oro #6,
`docs/reglas/integraciones.md`).

1. **Se registran**: logins fallidos, altas de cuenta, cambios de acceso, acciones de admin, avisos de
   pago recibidos, y errores del servidor.
2. **Nunca se registran**: contraseñas, tokens de sesión, claves, ni el contenido completo de un
   aviso de pago.
3. **Un error nunca le muestra el detalle interno al usuario.** El usuario ve un mensaje claro; el
   detalle queda del lado del servidor.
   **Por qué:** un mensaje de error detallado le cuenta a un atacante cómo está hecho el sistema.

---

## 9. Si se filtra una clave

Escrito ahora que hay calma, porque cuando pase no va a haberla.

1. **Revocar y regenerar la clave** en el panel del servicio. Primero eso; el análisis viene después.
2. **Cargar la nueva** en las variables de entorno de Vercel y volver a publicar.
3. **Mirar qué pasó mientras estuvo expuesta**: en Supabase, los registros de acceso; en la pasarela,
   los movimientos.
4. **Anotarlo** en este documento, con fecha y qué se cambió para que no se repita.

Y algo que conviene decir de una: **borrar el commit no alcanza.** Si la clave estuvo en GitHub, hay
que asumir que alguien la copió. Se revoca igual.

---

### 5.1 Funciones `SECURITY DEFINER` (lección del 21/09/2026)

`revoke execute on function f() from anon, authenticated;` **no alcanza**: una función nueva nace con
permiso para el pseudo-rol `public`, que `anon` y `authenticated` heredan. Para cerrarla hay que revocar
también de `public` (`revoke ... from public, anon, authenticated`) y, si el servidor la usa, re-otorgarla
a `service_role`. Las migraciones 0007 y 0011 lo hicieron a medias y el revisor «Advisors» de Supabase lo
marcó; se corrigió en `0031_endurecer_permisos.sql`. **Regla:** toda función nueva que solo debe llamar el
servidor se cierra así en la misma migración, y se revisa Advisors (Security → Warnings) después de cada
migración que crea funciones. Igual con Storage: un bucket público no necesita una política `select` en
`storage.objects` (solo sirve para poder *listar* los archivos).

## 10. Lo que hoy no cumple

**Reescrita el 08/09/2026** contra el código real de V2 (Next.js + Supabase) — la versión anterior de
esta tabla describía el backend FastAPI del piloto original (`backend/app/...`), que ya no existe en
este repo: se migró entero a Next.js + Supabase (`ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md`). Casi todos los puntos de
aquella lista ya están resueltos por la arquitectura nueva, no por un arreglo puntual — quedan
anotados abajo, con dónde verificarlo, para no tener que auditar todo de nuevo cada vez.

| # | Qué decía la lista vieja | Estado real en V2 |
|---|---|---|
| 1 | Clave de firma de sesión insegura por defecto | ✅ No aplica: la sesión la firma Supabase Auth, no una clave propia de este repo |
| 2 | Cookie de sesión sin `Secure` | ⚠️ Matizado, no resuelto del todo — ver §4.1: el paquete oficial de Supabase no la marca `Secure`/`httpOnly` a propósito, mitigado por HTTPS+HSTS de Vercel. Pendiente real: mandar el dominio a `hstspreload.org` una vez estable |
| 3 | Sin límite de intentos | ✅ Resuelto — ver §7.2 (`intentoPermitido()`) |
| 4 | Usuarios de prueba con contraseña débil, registro público abierto | ✅ No aplica — `supabase/seed.sql` no crea ninguna cuenta de `auth.users` (las cuentas de prueba se registran a mano, ver `docs/onboarding.md`) |
| 5 | Contraseña mínima de 4, máximo produce error 500 | ✅ Resuelto — ver §3.3-3.4 |
| 6 | Cambiar contraseña no cierra otras sesiones | ✅ Resuelto — ver §3.6 |
| 7 | Tamaño de archivo validado después de cargarlo entero en memoria | ✅ Resuelto: `datos/supabase/storage.ts` compara `archivo.size` contra `TAMANO_MAXIMO`/`TAMANO_MAXIMO_MATERIAL` antes de subir, usando la propiedad del `File`, sin leer el contenido |
| 8 | El contenedor corre como root | ✅ No aplica — sin Docker en producción (`docs/reglas/servidores.md` §7) |
| 9 | Validación de email mínima (`@` solamente) | ✅ Resuelto, a propósito acotada: `validarEmail()` (`dominio/cuentas/validaciones.ts`) usa una regex razonable, no más estricta — el mail de confirmación real es la validación de verdad (ver el comentario en el propio archivo) |
| 10 | Sin registro de actividad | ✅ Resuelto — ver §8 |
| 11 | CORS escrito a mano | ✅ No aplica — Next.js sirve API y frontend del mismo origen, sin necesidad de configurar CORS |

**Pendientes reales, no heredados de la lista vieja** (para el lanzamiento a `jnguitarra.com` con
pagos reales — detalle paso a paso en `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_dominio.md`):

- Backups de Supabase — hoy no hay ninguno (`docs/reglas/servidores.md` §6).
- Monitoreo de errores/caídas — hoy no hay ninguno.
- CSP en modo `Report-Only` — pasar a exigida después de unos días de uso real sin avisos
  inesperados (`next.config.ts`, ya documentado ahí).
- Inscripción de la base de datos en el Registro Nacional de Bases de Datos Personales (Ley 25.326,
  §6.5) — sigue sin resolver, no es asesoría legal de este documento.
- Separar las claves de Mercado Pago de prueba/producción por entorno en Vercel antes del cutover
  (`ARCHIVO/JNGUITARRA_V2/docs/archivo/plan_dominio.md`).

**Lo que se revisó y está limpio**, para que quede dicho: RLS activa en todas las tablas
(`supabase/migrations/*.sql`), sin CORS abierto, sin secretos commiteados (`.env.local` en
`.gitignore`), y ningún endpoint deja operar sobre la cuenta de otro — el identificador de usuario
siempre sale de la sesión (`usuarioActual()`), nunca de un dato que mande el navegador.

---

## Qué NO le corresponde a este documento

- **Dónde corre cada cosa, entornos y deploy** → `servidores.md`.
- **Cómo se organiza el código del backend** → `backend.md`.
- **Cómo se verifica un pago o se habla con un servicio externo** → `integraciones.md`.
- **Qué datos pide el negocio y con qué palabras** → el `CLAUDE.md` de cada proyecto. Acá solo se
  dice cuáles se pueden guardar y cómo se cuidan.
