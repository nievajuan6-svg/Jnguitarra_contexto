# Onboarding — el día uno

El setup completo, para cualquier perfil (persona nueva o sesión de agente que arranca
de cero). Las reglas técnicas están en `AGENTS.md` y `docs/reglas/`; el mapa del repo
está en `docs/arquitectura.md`.

## 1. Levantar el entorno

1. Crear un proyecto en [supabase.com](https://supabase.com) (plan gratuito).
2. **SQL Editor** → pegar y ejecutar, **en orden**, las 32 migraciones de
   `supabase/migrations/` (`0001` a `0035` — ver `docs/arquitectura.md` para qué hace
   cada una). Desde la `0030` cada migración se anota en `registro_migraciones`;
   `supabase/verificar_migraciones.sql` (solo lectura) te dice cuáles ya están.
3. `cp .env.example .env.local` y completar con los datos de *Project Settings → API*
   (URL, clave `anon` y clave `service_role`). Turnstile es opcional para desarrollar.
4. En Supabase, *Authentication → URL Configuration*: agregar
   `http://localhost:3000/auth/confirm` a las Redirect URLs.
5. `npm install` y `npm run dev`. Abrí `http://localhost:3000`.

El paso 2 se resume a correr `supabase/seed.sql` después de las migraciones (issue
#10) — trae rutas, cursos y datos de ejemplo ya armados.

## 2. Crear cuentas de prueba

**Cuenta alumno**: registrate normal desde `/registro`. Arranca en rol `gratis`.

**Cuenta admin**: registrate igual, y después, desde el SQL Editor:

```sql
update public.profiles set role = 'admin' where email = 'TU-EMAIL';
```

Desde la aplicación no se puede: hay un disparador que lo impide a propósito. Una vez
admin, `/admin` deja cambiarle el rol a cualquier otra persona sin volver al SQL Editor.

Para probar los otros dos roles (`ruta`, `suscriptor`) sin crear una cuenta por cada
uno, un admin puede usar **Vista previa** desde `/admin` (o el sidebar) — ver el sitio
como lo vería esa cuenta, sin tocar `profiles.role` de verdad.

## 3. El tour de 10 minutos

1. `/mapa` — el mapa público, sin sesión.
2. `/registro` → crear una cuenta → cae en `/dashboard` (o `/admin` si ya es admin).
   `/dashboard` es una puerta: con una cohorte confirmada va a su panel; si no, a `/dashboard/cuenta`.
3. `/dashboard/cuenta` (y `/mi-cuenta`) — el dashboard de cuenta (progreso, accesos, compras, datos,
   consultas). En celular el menú lateral se pliega en una barra de íconos con ☰.
4. Como admin: `/admin/contenido` — el editor de rutas/cursos/clases.
5. Como admin: `/admin/alumnos` — métricas y gestión de accesos.
6. `/herramientas/*` — las 3 herramientas gratis, sin sesión.

## 4. Probar que la protección funciona

No alcanza con que "se vea bien". Se prueba intentando entrar:

1. Sin sesión, abrir `/apps/quint`, `/dashboard` o `/admin` → al login, con `volverA`
   de vuelta.
2. Con sesión, abrir `/login` → al panel del rol (`/dashboard` o `/admin`, según cómo se
   llegó — ver `docs/arquitectura.md`).
3. En ventana de incógnito, cualquiera de las de arriba → al login.
4. Con la sesión de un usuario `gratis`, intentar en el navegador
   `update profiles set role='admin'` → tiene que fallar, y abrir `/admin` te manda a
   `/mi-cuenta`.
5. Fallar el login 9 veces seguidas (el límite es 8 cada 15 minutos) → "Demasiados
   intentos".
6. Como admin, entrar a `/admin/contenido`, agregar un curso a una ruta que ya tiene
   cursos → tiene que aparecer el modal de "esto cambia el nivel de N cursos" antes de
   ejecutar.
7. Sin comprar nada, abrir `/ruta?id=1` → los cursos se ven, pero ninguno linkea a
   `/curso` (no hay acceso). Comprar esa ruta desde `/checkout/ruta?id=1` (con sesión)
   → ahora sí linkean.
8. Cancelar la suscripción desde `/dashboard/compras` → el acceso a las rutas por esa
   vía se corta al instante (verificable en `/api/acceso`, o mirando
   `subscriptions.status` en la base).

Los pasos 1-4 y 7 corren solos en CI (`e2e/proteccion.spec.ts`, job `e2e` no
bloqueante, issue #12) siempre que estén cargados los secrets `E2E_SUPABASE_URL` /
`E2E_SUPABASE_ANON_KEY` en Settings → Secrets del repo — si faltan, el job se
saltea solo. El resto de los pasos (login de alumno, compra simulada) también tiene
tests escritos (bloque `con la cuenta de alumno` del mismo archivo), pero solo corren
si además están cargados `E2E_ALUMNO_EMAIL`/`E2E_ALUMNO_PASSWORD` (una cuenta de
prueba fija, creada como en §2, contra la base del seed) — sin esos dos, ese bloque
se saltea solo (`test.skip`), sin romper el resto del job.

## Resetear el entorno

Si algo se rompió probando: borrar las filas de las tablas de contenido/cuentas desde
el SQL Editor (o el proyecto de Supabase entero, y volver al paso 1) y correr de nuevo
migraciones + seed. **El seed es solo para desarrollo — nunca se corre contra la base
de producción.**
