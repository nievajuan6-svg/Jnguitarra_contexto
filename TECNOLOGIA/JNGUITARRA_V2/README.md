# jnguitarra.com

El sitio de la Escuela de Guitarra Juan Nieva: página de venta de cursos, herramientas gratis para
guitarristas, y la plataforma de alumnos. Next.js + Supabase, publicado en Vercel.

**Este es el repositorio del proyecto.** Reemplaza a `JNGUITARRA_V1` (Astro) y a `JNGUITARRA_MAPA`
(el piloto en FastAPI), que quedan como referencia y **no se borran** hasta que la migración termine.

## Levantarlo

```bash
npm install
cp .env.example .env.local     # completar con los datos de Supabase
npm run dev                    # http://localhost:3000
```

Antes de que el login funcione hacen falta tres cosas, y las tiene que hacer Juan porque van con su
cuenta:

1. Crear un proyecto en [supabase.com](https://supabase.com) (plan gratuito).
2. **SQL Editor** → pegar y ejecutar, en orden, las migraciones de `supabase/migrations/`
   (`0001` a `0035`, una por una; cada una termina anotándose en `registro_migraciones`).
   Para saber cuáles ya corrieron: `supabase/verificar_migraciones.sql` (solo lee; una fila
   OK/FALTA por migración) o `select * from public.registro_migraciones order by id;`.
3. *Project Settings → API*: copiar la URL, la clave `anon` y la clave `service_role` al
   `.env.local`. Y en *Authentication → URL Configuration*, agregar
   `http://localhost:3000/auth/confirm`.

Setup completo, con cuentas de prueba y el tour de 10 minutos: `docs/onboarding.md`.

Para hacerte admin, después de registrarte, desde el SQL Editor:

```sql
update public.profiles set role = 'admin' where email = 'TU-EMAIL';
```

Desde la aplicación no se puede: `0007_endurecimiento.sql` le saca a `authenticated` el permiso de
tocar la columna `role` (además del disparador, que hasta esa migración no protegía nada — ver
`docs/bitacora.md`).

## Comandos

| | |
|---|---|
| `npm run dev` | Levanta el sitio en `localhost:3000` |
| `npm run build` | Compila para publicar |
| `npm run typecheck` | Revisa los tipos sin compilar |
| `npm run medidas` | Regenera el ancho y alto de las imágenes. **Correr al agregar una imagen** |
| `npm test` | Corre los tests unitarios (vitest) |

## Documentación técnica externa

Cuando una decisión dependa de una librería, framework, API o servicio externo, validar contra
[Context7](https://context7.com/) si aplica, para revisar el contexto y la versión correspondiente
contra esa fuente. El criterio ampliado está en `../ARCHIVO/JNGUITARRA_V2/docs/plan_mejora.md` §5 (archivado).

## Cómo se publica

Vercel sigue la rama `main`, corre `npm run build` y publica. Cada `git push` a `main` actualiza
jnguitarra.com solo, sin ningún paso manual.

Las claves van en el panel de Vercel, marcadas como sensibles. **Ninguna en el código.**

## Dónde está cada cosa

| | |
|---|---|
| `docs/arquitectura.md` | El mapa del repo, carpeta por carpeta, y qué hay hecho |
| `docs/onboarding.md` | Setup completo, cuentas de prueba, QA de protecciones |
| `AGENTS.md` | Reglas para trabajar en el código, cortas e imperativas |
| `CONTRIBUTING.md` | Flujo de trabajo: ramas, PRs, quién decide qué |
| `docs/bitacora.md` | **El registro vigente.** Qué se agrega, qué se corrige, qué queda pendiente, en esta etapa |
| `docs/pendientes.md` | **Lo que falta hacer**, para retomar en la próxima sesión |
| `../ARCHIVO/JNGUITARRA_V2/` | **Archivo histórico, fuera del repo** (carpeta hermana, `_ARCHIVO/TECNOLOGIA_ARCHIVO`). Todo documento, prototipo o script cerrado o fuera de uso se conserva ahí con su misma ruta; su `LEEME.md` es el índice |
| `docs/reglas/` | **Cómo se construye.** Seguridad, servidores, backend, integraciones |
| `ARCHIVO/JNGUITARRA_V2/docs/TUTORIALES/` | **Tutoriales para Juan**, paso a paso: flujo de clases, seguimiento de cohorte y de alumnos individuales (el diseño técnico de esos sistemas está en `ARCHIVO/JNGUITARRA_V2/docs/archivo/`) |
| `supabase/verificar_migraciones.sql` | Auditoría de solo lectura: qué migraciones están de verdad en la base |

**Regla para documentación histórica:** si hace falta consultar un archivo pasado,
cerrado o que ya no forma parte del trabajo activo, buscarlo dentro de
`ARCHIVO/JNGUITARRA_V2/docs/archivo/`. No se mantienen referencias a planes cerrados en este README.

## Las tres reglas que no se negocian

1. **La autorización real vive siempre en el servidor**, nunca en el navegador
   (`docs/reglas/seguridad.md`).
2. **Ninguna clave secreta toca el navegador.** Nunca, ni para probar.
3. **El copy lo escribe Juan.** No se agrega ni se "mejora" texto de la web sin que él lo pida.
   Y todo botón de compra sin un cobro real detrás dice exactamente `REVISION`.
   ⚠️ **Excepción abierta, sin cerrar todavía:** el checkout simulado portado de `JNGUITARRA_MAPA`
   (`/checkout/*`) contradice esto a propósito — pedido explícito de Juan, 31/08/2026. Ver
   Las decisiones históricas y los planes cerrados se conservan en `ARCHIVO/JNGUITARRA_V2/docs/archivo/`.

El resto de las reglas —técnicas, no de negocio— están en `AGENTS.md`.
