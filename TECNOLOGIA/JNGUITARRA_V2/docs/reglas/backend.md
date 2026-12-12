# backend.md — cómo se escribe el backend para que no se pudra

**"Serverless" no significa "sin backend".** Hay reglas de negocio, permisos, avisos de pago y
accesos que otorgar: eso es un backend, y se escribe con el mismo orden que si corriera en un
servidor propio. Lo único que cambia es dónde se ejecuta.

Escrito el 31/08/2026. La mayoría de estas reglas **no son nuevas**: salen de leer el backend que
Juan ya tiene en `JNGUITARRA_MAPA/backend`, que está bien hecho. Acá se fijan como estándar.

---

## 1. Las capas, y qué va en cada una

Tres capas, siempre en este orden. Nunca se saltea una.

```
Endpoint   →  recibe el pedido y devuelve la respuesta. NO decide nada.
Servicio   →  la regla de negocio. Acá vive el "por qué".
Modelo     →  la tabla y sus relaciones.
```

**Regla 1 — El endpoint delega, el servicio decide.**
Un endpoint hace exactamente tres cosas: validar que lo que llegó tenga forma, llamar a un servicio,
y traducir el resultado a una respuesta HTTP. **Cero lógica de negocio.**

*El modelo a copiar ya existe*: `JNGUITARRA_MAPA/backend/app/routers/pagos.py` son **50 líneas** para
tres endpoints. Cada uno valida que exista lo que le pasaron, llama a `acceso_service`, y traduce un
`None` a un error. Ni una fecha, ni un `timedelta`, ni una escritura en la base.

*El contraejemplo también existe, en el mismo repo*: `app/routers/cursos.py` tiene un endpoint de
**66 líneas** y otro de **70**, con cálculo de niveles, comparaciones de progreso y armado de
respuesta adentro del endpoint. Eso pertenece a `services/progreso.py`. **Al portarlo, se corrige.**

**Por qué importa:** la lógica que vive dentro de un endpoint no se puede probar sin levantar todo el
sistema, no se puede reusar desde el panel de admin, y no se puede mover a otro lado. La que vive en
un servicio, sí.

**Regla 2 — Los servicios no saben que existe internet.**
Un servicio recibe datos y devuelve datos. No sabe qué es una petición HTTP, ni una cookie, ni
el hosting.
**Por qué:** es lo que hace que la decisión "serverless" sea reversible. El día que quieras mover
esto a un servidor propio, los servicios se mudan tal cual. Si la lógica está pegada al hosting, ese
día hay que reescribir todo.

**Regla 3 — Archivos chicos.**
Un archivo, una responsabilidad. Si pasa las ~200 líneas o mezcla dos temas, se parte.
Es la regla 5 de `APPS/CIRCULOS/CLAUDE.md`, extendida al backend.
⚠️ En el piloto hay un archivo de **567 líneas** (`admin_contenido.py`) que ya pide partirse en
cuatro: rutas, cursos, clases, materiales.

---

## 2. Reglas duras de escritura

1. **Nada de un archivo monolítico.** Regla ya escrita en `JNGUITARRA_MAPA/CLAUDE.md`, estándar 6:
   *"organizado en módulos por categoría — nunca un único archivo monolítico"*.
2. **Las constantes de negocio viven en un solo archivo**, cada una con un comentario que diga de
   qué decisión sale.
   *El modelo existe*: `app/constants.py`, donde `DIAS_ENROLLMENT = 90` lleva la aclaración *"días
   fijos, nunca meses calendario"* — que es exactamente la ambigüedad que después genera una
   discusión con un alumno. Y `SUSCRIPCION_PRECIO_USD` aclara que **no se usa para cobrar**, para que
   nadie la use por error.
   **Por qué:** un número mágico repartido en cinco archivos es un número que el día que cambie va a
   quedar cambiado en cuatro.
3. **Todas las fechas se guardan en UTC.** Se convierten solo al mostrarlas.
   *El modelo existe*: `app/time_utils.py`, una sola función `utcnow_naive()`, y **ningún** módulo
   llama a la hora del sistema por su cuenta.
   **Por qué:** mezclar horarios es como se produce el clásico "se me venció un día antes", que con
   accesos pagos es un reclamo.
4. **Toda pregunta sobre acceso se responde con una sola función.**
   *El modelo existe*: `tiene_acceso_a_ruta()` en `app/services/acceso.py` es una línea: la
   suscripción activa **o** la compra vigente. Se lee igual que la regla de negocio escrita en
   castellano.
5. **Simplicidad ante todo.** Regla ya escrita en `JNGUITARRA_MAPA/CLAUDE.md`, estándar 2: *"nunca
   sobre-ingeniería, nunca programación defensiva innecesaria"*.
   ⚠️ Ejemplo de lo que **no** hay que hacer, del propio piloto: `cursos.py` pregunta dos veces si un
   objeto tiene un campo que siempre tiene. Es resto de una migración vieja y confunde a quien lee.
6. **El identificador del usuario sale de la sesión, nunca del pedido.** Ver `seguridad.md` §5.4.
7. **Todo link que carga el admin pasa por la misma regla, en el servidor, antes de guardarse** (21/09/2026).
   Vive en `src/dominio/mapa/enlaces.ts`: `normalizarEnlaceWeb` (completa `https://` si falta; rechaza
   `javascript:`, `data:` y texto suelto), `normalizarLinkMeet` (además acepta el código suelto
   `abc-defg-hij` y arma `https://meet.google.com/...`) y `normalizarVideo` (`src/dominio/mapa/bunny.ts`: ID/link
   de Bunny → `bunny:<id>`, o un link web). Aplica a: link de Meet, grabación, material y portada de una
   cohorte, video y links de una clase, y accesos rápidos del admin. **Un campo de link nuevo = pasa por acá;
   nunca `esEnlaceValido` a secas ni guardar lo que llega.** Y lo ya guardado se normaliza también **al leer**
   (`datos/cohortes.ts`, `datos/mapa/curso.ts`): si no se entiende, no se muestra en vez de mostrar un link roto.
   **Por qué:** el admin pegó solo el código de Meet (`kxg-dgbw-svm`); se guardó tal cual y en el panel del
   alumno el navegador lo trató como una dirección del propio sitio → 404. Y `material_url`/`portada_url` se
   guardaban sin validar nada: un `javascript:` iba directo a un `href`.

---

## 3. Errores

1. **Un solo formato de error** en toda la API: un código y un mensaje en castellano, escrito para
   una persona.
2. **El detalle interno nunca sale al usuario.** El usuario lee *"No pudimos procesar el pago,
   probá de nuevo en un rato"*; el detalle queda del lado del servidor.
3. **Un error esperado no es una excepción.** Que un email ya exista no es un error del sistema: es
   una respuesta prevista, con su mensaje.
4. **Nunca se traga un error en silencio.** Si algo falla y no se puede resolver, se registra.
   ⚠️ Hoy el piloto **no registra nada**: ni un log. Cualquier error queda sin traza.
5. **Qué se registra y qué no** está en `seguridad.md` §8. Resumen: contraseñas y tokens, **nunca**.

---

## 4. La base de datos

1. **Todo cambio de la base es una migración numerada.** Nunca se toca una tabla a mano en el panel
   de Supabase.
   *El modelo existe*: el piloto tiene 8 migraciones, en orden, cada una con su nombre.
   **Por qué:** sin migraciones, la base de tu máquina y la de producción se separan sin que nadie se
   entere, y un día el código que anda en local se rompe publicado.
   **Se corren a mano en el SQL Editor y se anotan en la libreta** (`public.registro_migraciones`,
   `0030_registro_migraciones.sql`): el SQL Editor no registra nada por sí solo, y el nombre que se le
   pone a una query ahí es solo una etiqueta. Toda migración nueva **termina** con
   `insert into public.registro_migraciones (id) values ('00NN_nombre_del_archivo') on conflict do nothing;`.
   Para ver qué corrió: `select id, aplicada_en from public.registro_migraciones order by id;`.
   **Cada migración nueva también se suma a `MIGRACIONES_CONOCIDAS`** (`src/dominio/sistema/estado.ts`): con esa lista
   el «Estado del sistema» de `/admin/configuracion` avisa cuáles faltan correr. Un test compara la lista con la carpeta,
   así que se olvida una y falla. Para
   auditar contra los archivos del repo: `supabase/verificar_migraciones.sql` (solo lee; una fila
   OK/FALTA por migración). Al sumar una migración, también se suman sus chequeos a ese archivo.
2. **Antes de una migración que borre o transforme datos, se exporta la base.** Ver `servidores.md` §6.
3. **Las tablas de compras y suscripciones se crean desde el día uno**, aunque queden vacías
   (`ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) §4bis.3).
4. **Se prefiere vencer a borrar.**
   *El modelo existe*: al revocar un acceso, el piloto le pone fecha de vencimiento en vez de borrar
   la fila. Así queda el historial de qué compró cada persona.
5. **Row Level Security activada en todas las tablas.** Sin excepción. Ver `seguridad.md` §5.

---

## 5. Tests

No hace falta testear todo. Hace falta testear **lo que cuesta plata o reputación si falla**.

**Se testea sí o sí:**

1. **Los permisos.** Por cada endpoint protegido, dos pruebas: sin sesión da 401, y con la sesión
   equivocada da 403.
   *El modelo existe*: el piloto tiene 25 pruebas de ese tipo repartidas en 8 archivos. Es la parte
   mejor cubierta y hay que conservarla.
2. **Las reglas de acceso**: que una compra vencida no dé acceso, que cancelar corte al instante, que
   el Centro se vea con cualquier cuenta.
3. **Los avisos de pago**: que uno con firma inválida se rechace, y que el mismo aviso dos veces **no**
   dé acceso doble. Ver `integraciones.md` §3.

**Reglas:**

- **Cada prueba usa su propia base**, creada y descartada en el momento. Nunca la de desarrollo.
  *El modelo existe*: el piloto arma la aplicación con la base como parámetro, y por eso sus 131
  pruebas no se pisan entre sí. Ese diseño no es un detalle de los tests: es lo que los hace posibles.
- **Un error que apareció una vez se convierte en una prueba** antes de arreglarlo.
  **Por qué:** es la única forma de que no vuelva.

---

## 6. Subida de archivos

Portadas y materiales. Reglas, con lo que el piloto ya hace bien y lo que no:

1. **El nombre del archivo lo pone el servidor, nunca el usuario.**
   *El modelo existe y es la forma correcta*: el piloto genera un nombre al azar y le pega la
   extensión que sale de su propia lista. Así, un nombre trucho no puede escapar de la carpeta ni
   colarse con doble extensión. **No se cambia.**
2. **Lista blanca de tipos permitidos.** Lo que no está en la lista se rechaza.
3. **Límite de tamaño, verificado ANTES de cargar el archivo.**
   ⚠️ Acá el piloto se equivoca: mide el tamaño **después** de leer el archivo entero en memoria
   (`app/media.py:51-52`). Alguien puede mandar un archivo de 2 GB diciendo que es una foto y la
   función se queda sin memoria antes de rechazarlo. **Al portar, se corrige.**
4. **Nunca se confía en lo que el navegador dice que es el archivo.** Ese dato lo elige quien sube.
5. Los archivos van a Supabase Storage. **Nunca al disco de una función**, que no tiene disco
   (`servidores.md` §7).

---

## 7. Documentación del código

1. **Cada carpeta de código lleva su `.md`**: qué contiene, qué expone, qué **no** le corresponde.
   Es la regla 6 de `APPS/CIRCULOS/CLAUDE.md` y el estándar 6 de `JNGUITARRA_MAPA/CLAUDE.md`. Es lo
   mejor que tiene este repo y se conserva.
2. **Los comentarios explican el porqué, no el qué.** El "qué" ya está en el código.
   *El modelo existe*: `backend/AGENTS.md` explica **por qué no** se usó la solución obvia para
   servir la aplicación, con la prueba que lo confirmó. Ese patrón —"por qué NO X"— vale oro: es lo
   que evita que alguien "arregle" en seis meses algo que estaba bien.
3. **Las decisiones de Juan se anotan con fecha y a nombre de quién.**
   *El modelo existe*: *"a pedido explícito de Juan (2026-08-14) el admin nunca da de alta un acceso
   sin que el alumno pase por el pago"*. Sin esa nota, alguien agrega el botón que falta creyendo que
   es un olvido.
4. **Cuando el código y el documento no coinciden, gana el código, y el documento se corrige el mismo
   día.**
   ⚠️ Pasa hoy: el `CLAUDE.md` del piloto dice que no hay registro de usuarios, y el registro existe
   y funciona.

---

## 8. Qué se porta del backend actual y qué no

Decisión D8: el servidor propio se deja, pero **el trabajo hecho no se tira**.

| Del piloto | ¿Se porta? |
|---|---|
| El esquema de la base y sus reglas de negocio | **Sí, tal cual.** Está bien pensado y probado |
| La separación endpoint / servicio / modelo | **Sí**, como estándar |
| `constants.py` y la fuente única de tiempo | **Sí** |
| Las pruebas de permisos | **Sí**, como criterio de cobertura |
| Los 31 endpoints del editor de contenido | **Sí**, por partes, siguiendo la prioridad |
| El servidor FastAPI, Docker y SQLite | **No.** Ver `servidores.md` |
| El manejo de contraseñas y sesiones propio | **No.** Lo resuelve Supabase (`seguridad.md` §3) |

---

## Qué NO le corresponde a este documento

- **Dónde corre el código y con qué límites** → `servidores.md`.
- **Qué es secreto y cómo se protegen las cuentas** → `seguridad.md`.
- **Cómo se habla con Supabase, Stripe o Mercado Pago** → `integraciones.md`.
- **Qué se construye y en qué orden** → `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) §8.
