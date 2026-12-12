# AGENTS.md — reglas para trabajar en este repo

Corto e imperativo a propósito (issue #4): esto es la capa de "qué hace cada archivo,
hoy" no existe todavía como AGENTS.md por carpeta — cuando exista, gana el más
específico. Las decisiones de negocio (tono, precios, qué no se toca del copy) están en
`CLAUDE.md`; el **cómo** técnico completo, con su porqué, está en `docs/reglas/` — leelo
antes de tocar cuentas, sesiones, servidores o integraciones.

## Reglas que no se negocian

1. **Todo en español** — código, comentarios, nombres de variables, mensajes de commit.
   Los agentes tienden a escribir en inglés por default: no en este repo.
2. **La autorización real vive siempre en el servidor**, nunca en el navegador
   (`docs/reglas/seguridad.md`).
3. **Ninguna clave secreta toca el navegador.** Nunca, ni para probar.
4. **El copy lo escribe Juan.** No se agrega ni se "mejora" texto de la web sin que él lo
   pida. Todo botón de compra sin un cobro real detrás dice exactamente `REVISION`.
5. **`app/` solo rutea y compone pantalla — nada de reglas de negocio ahí.** Una regla de
   negocio va en `src/dominio/` (puro, sin Supabase); lo que habla con Supabase va en
   `src/datos/`; los Server Actions en `src/acciones/` reciben el formulario y delegan.
6. **Cada cambio deja una entrada en `docs/bitacora.md`**: arriba de todo, fecha, qué
   cambió, por qué (solo si no es obvio).
7. **Hacer exactamente lo que Juan pide, nada más (REGLA DE ORO, 13/11/2026).** No sumar, quitar ni reemplazar nada por iniciativa propia; si algo conviene, avisar y preguntar antes y esperar la respuesta. Una consulta no autoriza a construir. La versión más chica que cumple lo pedido.

## Verificar antes de dar por terminado

```bash
npm run typecheck && npm run lint && npm test
```

`npm run build` solo cuando el cambio toca configuración, rutas o algo que el typecheck
no cubre (variables de entorno, `next.config.ts`). `npm run medidas` cuando se agrega o
cambia una imagen del sitio (regenera sus medidas para `next/image`).

Cuando una decisión dependa de una librería, framework, API o servicio externo, validar contra
[Context7](https://context7.com/) si aplica, usando la versión correspondiente y dejando la
referencia en la documentación cuando sea relevante. Criterio ampliado en `../ARCHIVO/JNGUITARRA_V2/docs/plan_mejora.md` §5 (archivado).

## Patrones del repo que hay que conocer antes de tocar código

- **Los errores de servidor a cliente viajan con un prefijo**: `ErrorDespacho`
  (`src/datos/mapa/errorDespacho.ts`) codifica el `status` HTTP adentro del `.message`
  porque React Server Components no preserva la clase al cruzar ese límite. Del lado
  cliente, `ApiError`/`leerErrorDespacho()` en `src/componentesmapa/tipos/api.ts` lo
  reconoce. No asumas que `instanceof ErrorDespacho` funciona después de un `await` a
  una función `'use server'`.
- **`src/componentesmapa/` es la plataforma portada de `JNGUITARRA_MAPA`, casi sin
  tocar** — ver el comentario largo en `JNGUITARRA_V2/LEEME.md` §Estructura. No se
  reescribe el JSX de ahí a mano salvo que el cambio lo pida explícitamente.
- **Las 3 herramientas gratis** (`src/herramientas/*/marcado.ts`) son HTML crudo
  (`String.raw`, `dangerouslySetInnerHTML`), copiado verbatim del sitio Astro original —
  el script de `public/herramientas/*.js` busca elementos por `id`. No se reescribe el
  marcado a mano salvo que el cambio lo pida explícitamente, y si se toca, se verifica
  que ningún `id` que el script usa haya cambiado.
- **Los 4 roles** (`gratis`/`ruta`/`suscriptor`/`admin`, `src/dominio/cuentas/roles.ts`)
  deciden acceso — nunca hardcodear una lista de roles en otro lado.
- **Pagos, mail y login son áreas críticas** con reglas propias de
  verificación antes de mergear (tests a correr, punto de retorno en
  GitHub) — ver `docs/reglas/areas-criticas.md` antes de tocar Mercado Pago,
  Resend o Supabase Auth.

## Skills del proyecto

- `/bitacora` — genera la entrada de `docs/bitacora.md` con el formato de la casa a
  partir del diff de la rama actual.
- `/qa` — genera la sección QA de un PR (pasos por área + esperado) a partir del diff.
- `/auditar-repo` — audita archivos largos, código muerto, CSS sin uso, fichas de documentación faltantes y
  coautoría de Claude (que siempre se borra); primero reporta, después arregla de a un tema.

Ver `.claude/settings.json` para los comandos preaprobados (typecheck, lint, build,
test, medidas, git de lectura).

## Qué no cargar salvo que haga falta

`../ARCHIVO/JNGUITARRA_V2/` (carpeta hermana del repo, con su `LEEME.md` de índice) es historia cerrada: planes,
auditorías y prototipos ya implementados, y la migración a Next.js + Supabase día a día — no se lee en trabajo
diario, solo cuando se investiga el porqué histórico puntual de una decisión, y solo la sección citada. Los
comentarios del código que citan `ARCHIVO/JNGUITARRA_V2/docs/...` apuntan ahí. Un documento que se cierra se mueve
allí con su misma ruta, y lo que quedó pendiente de él se anota en `docs/pendientes.md`.

Cada `docs/plan_*.md` arranca con un bloque `> **Estado: ...**` (✅ cerrado / 🟡
abierto o parcial, con qué falta si algo falta) — revisado por última vez el
11/09/2026. Mirar ese bloque antes de leer el documento entero: si dice cerrado, alcanza
con esa línea salvo que haga falta el porqué de una decisión puntual; si dice parcial,
va directo a la sección que el bloque señala. Si se retoma o se cierra un plan, actualizar
su bloque de estado en el momento.
