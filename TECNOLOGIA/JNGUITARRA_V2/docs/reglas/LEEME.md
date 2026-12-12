# docs/reglas/ — cómo se construye este proyecto, sin excepción

**Estos documentos no son sugerencias.** Lo que está acá se decidió una vez, con su porqué, para no
tener que volver a discutirlo en cada sesión de trabajo. Si una regla molesta, se cambia **acá** y se
deja anotado por qué cambió — no se saltea en silencio.

Escritos el 31/08/2026, a pedido de Juan, **antes** de escribir el backend. Ese orden es deliberado:
retocar una regla en un documento es gratis; retocarla cuando ya hay código y usuarios reales cuesta
caro, y a veces ya no se puede.

## Qué documento responde qué

| Archivo | Responde | Se lee antes de |
|---|---|---|
| `seguridad.md` | Qué es secreto, quién puede ver qué, cómo se guardan las contraseñas y los datos de las personas | Tocar cuentas, sesiones, permisos o cualquier clave |
| `servidores.md` | **§0: regla «PC primero, web liviana, sin gastar CPU de Vercel» (Juan, 13/11/2026).** Dónde corre cada cosa y por qué ahí. Entornos, deploy, límites, backups | **Empezar cualquier proyecto o función nueva**, agregar una página dinámica, un servicio nuevo o cambiar el deploy |
| `backend.md` | Cómo se escribe el backend para que no se pudra: capas, errores, migraciones, tests | Escribir cualquier endpoint o función de servidor |
| `integraciones.md` | Cómo se habla con servicios de afuera: Supabase, Stripe, Mercado Pago, PayPal, Bunny, email | Conectar cualquier servicio de terceros |
| `areas-criticas.md` | Qué archivos de pagos, mail y login no se tocan sin cuidado extra, y contra qué punto de retorno compararlos | Tocar Mercado Pago, Resend o Supabase Auth |
| `metricas.md` | Cómo se agrega un número o un cable de medición sin que mienta: etiqueta en el catálogo, excluir cuentas propias, caso en la prueba contra la base | Agregar o cambiar un widget, un clic medido o una consulta de Métricas |
| `ayuda-guiada.md` | Cómo se suma la ayuda por paneles iluminados (botón «?» / «Ayuda», tarjeta, 4–5 pasos) a una herramienta gratis o a una app en iframe, con el checklist paso a paso | Agregar o cambiar la ayuda de una herramienta |

## Dónde encaja esto con el resto de la documentación

El repo ya tenía una división clara y **estos documentos no la cambian, la completan**:

| Documento | Para qué |
|---|---|
| `CLAUDE.md` de cada proyecto | Qué es el negocio, el tono de voz, qué no se negocia del producto |
| `AGENTS.md` / `LEEME.md` por carpeta | Qué hace cada archivo de código, hoy |
| `docs/plan*.md` | Qué falta y en qué orden |
| **`docs/reglas/`** | **Cómo se construye, valga para el proyecto que valga** |

La diferencia con `CLAUDE.md`: ahí vive *qué* hacemos (vender cursos, con este tono, sin inventar
copy). Acá vive *cómo* lo construimos (dónde va una clave, cómo se valida un pago). Una regla de
negocio va allá; una regla técnica, acá.

## Alcance

**Todo el repo**, incluido lo ya construido: el sitio Astro, la plataforma, QUINT y lo que venga
(decisión de Juan, 31/08/2026). Lo que ya existe y no cumple está anotado en cada documento en su
sección "Lo que hoy no cumple" — anotado, no necesariamente arreglado ya. Sirve para saber dónde
estamos parados, no para generar culpa.

## Cómo se mantienen

1. Una regla nueva se agrega **acá**, nunca dentro de un plan. Los planes caducan; las reglas no.
2. **Toda regla lleva su porqué** y la consecuencia concreta de romperla. Una regla sin porqué se
   desobedece la primera vez que estorba.
3. Lo que se descarta **no se borra**: se tacha con fecha y motivo, como en todo el resto del repo.
4. Si una regla entra en conflicto con otra, gana la de `seguridad.md`.

## Qué NO va acá

- **Planes de trabajo ni fases.** Eso era `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (incluido su Anexo — antes un archivo
  aparte, `plan_inicio.md`, unificado ahí el 01/09/2026); archivado en `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` el
  02/09/2026. El registro de trabajo vigente es `docs/bitacora.md`.
- **Reglas de negocio, precios, tono de voz o copy.** Eso es el `CLAUDE.md` de cada proyecto.
- **Documentación de qué hace cada archivo.** Eso es el `AGENTS.md` o `LEEME.md` de esa carpeta.
- **Tutoriales.** Estos documentos dicen qué hacer y por qué, no enseñan a programar.
