# servidores.md — dónde corre cada cosa y por qué ahí

**No hay ningún servidor propio, y es una decisión, no una carencia.** Nadie mantiene un servidor
prendido, nadie aplica parches de seguridad los domingos, y la factura es cero. A cambio hay reglas
sobre dónde puede vivir cada pedazo de código.

Escrito el 31/08/2026, sobre la decisión D8 de `ARCHIVO/JNGUITARRA_V2/docs/archivo/plan.md` (Anexo) (backend serverless: Supabase +
funciones serverless en un hosting tipo Netlify/Vercel).

---

## 0. Regla de prioridad: primero la PC, la web liviana (Juan, 13/11/2026)

**Todo proyecto o función nueva parte de esta pregunta: ¿se puede hacer en la PC de Juan o en el navegador de la persona? Si sí, va ahí. A Vercel solo va lo que es imprescindible.** Motivo: el plan gratuito de Vercel tiene un tope de CPU y, si se pasa, la web se frena. La web tiene que ser liviana, fluida para quien la usa, y hacer solo de red social y de gestión de personas.

1. **Primero, el flujo de trabajo en la PC.** Armar, redactar, planificar, analizar y preparar (cursos, calendario, kanban, mails, métricas, contenido) se hace en la PC de Juan, con su servidor local o sus archivos. Lo que la web necesita se sube **a mano**, con un botón «Sincronizar» o una importación en el admin. Que sea manual al principio está bien.
2. **En Vercel solo entra lo imprescindible:** el login y la sesión, los pagos y sus avisos (webhooks), lo que decide quién puede ver qué, la comunidad como red social y lo que reacciona a una persona o a un evento real. Cualquier otra cosa necesita justificarse por escrito («por qué no puede ir a la PC ni al navegador») antes de construirse.
3. **Medir sin gastar CPU:** la medición sale directo del navegador a un servicio externo gratuito (Google Analytics), nunca por una ruta propia de la web. Nada de `setInterval` ni de pedidos periódicos (ver §5).
4. **Páginas estáticas por defecto** y que se rearmen solo al guardar un cambio, no cada tantos segundos. Lo que cambia poco va como archivo (JSON, `.ics`) en un lugar que sirve archivos sin ejecutar código.
5. **Antes de construir algo nuevo en la web**, anotar en su plan: qué consumo suma (pedidos por visita, páginas dinámicas, funciones nuevas) y por qué no puede ir a la PC. Juan lo ve antes de aprobar.
6. **Excepciones:** pagos, mails transaccionales, login y seguridad no se mueven por este motivo (ver `areas-criticas.md`).

Plan por etapas de cómo se lleva la web actual a este criterio: `docs/plan_web_liviana.md` (**en pausa hasta la primera venta**, 13/11/2026).

**Aviso (13/11/2026):** el plan gratuito **Hobby** de Vercel es solo para **uso no comercial** (fair use de Vercel). Para cobrar hace falta un plan que lo permita: ver `docs/evaluacion_hosting.md`.

---

## 1. Los cuatro lugares donde corre código

Todo lo que se escriba en este proyecto corre en uno de estos cuatro lugares. Antes de escribir algo,
hay que saber en cuál.

| Dónde | Cuándo corre | Qué puede hacer | Qué **no** puede hacer | ¿Ve secretos? |
|---|---|---|---|---|
| **Navegador del visitante** | Todo el tiempo, en su máquina | Dibujar, animar, validar un formulario por comodidad, hablar con Supabase con la clave `anon` | Guardar nada de confianza. Decidir permisos | **No.** Nunca |
| **Build del hosting** | Una sola vez, al publicar | Generar las páginas estáticas, optimizar imágenes | Saber quién es el visitante (todavía no existe) | Sí, pero lo que use queda **congelado** en el HTML |
| **Función serverless del hosting** | Por cada pedido que la necesite | Leer la sesión, consultar la base, verificar un pago, hablar con servicios externos | Tardar más de 10 segundos. Guardar archivos en disco | **Sí.** Es el único lugar del sitio donde vive un secreto |
| **Supabase** | Por cada consulta | Guardar datos, manejar cuentas, aplicar los permisos de RLS | Lógica de negocio complicada | Es donde están los datos |

### La trampa del build

Lo que se resuelve **en el build** se resuelve una sola vez y queda escrito en el HTML de todos.
Si en el build leés "cuántos alumnos hay", ese número queda congelado hasta la próxima publicación.

**Regla:** en el build solo entran datos que no cambian entre publicación y publicación: el catálogo
de cursos, los textos, las imágenes. **Nunca** datos de una persona.

---

## 2. La regla que ordena todo

> **Una página es estática por defecto. Se vuelve dinámica solo si necesita saber quién es el
> usuario.**

Estáticas: la home, el catálogo, las landings, `/sobre-juan`, las tres herramientas gratis.
Dinámicas: `/login`, `/registro`, `/mi-cuenta`, las páginas con contenido bajo llave, el panel de
admin, y las funciones que reciben avisos de pago.

**Por qué, con el número medido:** al migrar a Astro, la home pasó de **16.301 KB a 428 KB** y el
tiempo de carga de **6,9 a 3,2 segundos** (`JNGUITARRA_V1/docs/archivo/plan.md`, Parte 8). Tu público llega
de Instagram, con datos móviles. Esa diferencia **es** la venta. Volver dinámica una página que no lo
necesita la saca del caché y la hace más lenta para todo el mundo, a cambio de nada.

**Regla práctica:** si la página se ve exactamente igual para dos personas distintas, es estática.

---

## 3. Los tres entornos

| Entorno | Dónde | Qué base usa |
|---|---|---|
| **Local** | Tu máquina, `npm run dev` | Un proyecto de Supabase aparte, **de prueba** |
| **Preview | Vercel, al abrir un PR | El mismo de prueba |
| **Producción** | jnguitarra.com, rama `main` | El proyecto de Supabase real |

**Reglas duras:**

1. **Nunca se desarrolla contra la base de producción.**
   **Por qué:** una prueba que borra una tabla en local es una anécdota; en producción es la lista de
   alumnos. No hay forma de deshacerlo.
2. **Los datos de prueba nunca son datos reales de personas.** Nada de copiar la base de producción a
   la de prueba "para probar con datos de verdad".
3. **Las claves de producción no existen en la máquina de nadie.** Viven solo en el panel de variables de entorno del hosting (Vercel).
4. **Las pasarelas de pago se prueban siempre en modo sandbox.** La clave de producción entra
   únicamente cuando el circuito completo ya funcionó con la de prueba.

---

## 4. Deploy

**Lo que ya funciona y no se cambia:** `git push` a `main` → Vercel corre `npm run build` → publica.
Sin ningún paso manual. Está así desde el 21/8/2026 y anda bien.

**Qué NO se hace nunca:**

- **Subir archivos a mano** al panel de Vercel.
- **Editar una variable de entorno sin anotarlo** en el `.env.example`.
- **Publicar un viernes a la tarde** algo que toque cuentas o pagos.
  **Por qué:** si se rompe, se rompe cuando no hay nadie mirando.

**Qué sí se hace:**

- Todo cambio que toque cuentas, permisos o pagos se mira primero en el **preview de la rama**.
- Si algo sale mal, **se vuelve a la publicación anterior** desde el panel de Vercel. Eso es un
  botón: es la razón para no arreglar en caliente.

---

## 5. Límites, y qué pasa cuando se chocan

Todo esto es de los planes gratuitos. Conviene saber dónde está el techo **antes** de darse contra él.

⚠️ **Fila de tráfico y de duración de función sin verificar (04/09/2026):** esta tabla se escribió
para Netlify (300 créditos/mes ≈ 15 GB, funciones de 10 segundos); el deploy real pasó a Vercel
(issue #7) y esos números son los del plan gratuito de Netlify, no necesariamente los de Vercel —
quedan tachados hasta confirmarlos contra el plan real de Vercel, en vez de adivinar un valor nuevo.

| Límite | Cuál es | Qué pasa al chocarlo | Señal de alarma |
|---|---|---|---|
| Tráfico del hosting (Vercel) | ~~300 créditos/mes ≈ 15 GB (Netlify)~~ — **por confirmar** | **El sitio deja de servirse**, o se factura de más, según el plan | Ver el panel de uso de Vercel antes de que sea sorpresa |
| Base de Supabase | 500 MB | No se puede escribir más | Pasar de 300 MB |
| Cuentas | 50.000 personas activas por mes | Muy lejos | — |
| Pausa de Supabase | 7 días sin ninguna consulta | El proyecto se pausa; se despierta con un clic, sin perder datos | Semanas sin tocar el proyecto |
| Duración de una función | ~~10 segundos (Netlify)~~ — **por confirmar en Vercel** | El pedido se corta a la mitad | Cualquier cosa que tarde más de 2 segundos ya está mal |

**Consecuencia directa sobre el peso de las páginas, con los números viejos de Netlify (a
confirmar contra Vercel):** con 15 GB de tráfico, una home de 428 KB aguanta unas 35.000 visitas
por mes. La misma home a 16 MB aguantaría **900**. Sea cual sea el número real del hosting actual,
la razón no cambia: el trabajo de optimización de imágenes (Parte 8) no es estético, es lo que hace
que el plan gratuito alcance.

**Regla de pedidos (08/10/2026, pedido de Juan): nada de «polling».** Ninguna pantalla pide datos con un reloj
(`setInterval`, «cada 30 s»): manda pedidos todo el tiempo aunque no pase nada y ralentiza la web. Los datos se piden
**al abrir** la pantalla y, a lo sumo, **al volver a la pestaña** (`useRecargarAlVolver`, que ya no tiene reloj). Los
contadores de la comunidad (globos, campanita) y la burbuja del panel del alumno siguen esa regla. Si algún día hace
falta tiempo real, va por la vía de la Fase 6 de la comunidad (Supabase Realtime), no por un reloj.

---

## 6. Backups

**Hoy no hay ninguno automático** (13/11/2026): Supabase gratis no hace copias; el único camino es el `pg_dump` manual, explicado paso a paso en `docs/guia_respaldos_y_monitor.md`. Mientras no haya usuarios reales no importa. **El día que los haya, es el
riesgo más grande de todo el proyecto**: si se pierde la base, se perdieron los alumnos, sus compras
y su progreso. El código está en GitHub y se recupera; los datos de las personas, no.

**Reglas, a aplicar desde el día en que se abra el registro:**

1. **Exportar la base una vez por semana** y guardarla fuera de Supabase (tu disco y algún lugar en
   la nube). Es un comando, tarda segundos.
2. **Antes de cualquier migración que borre o transforme datos, se exporta.** Sin excepción.
3. **Probar la restauración una vez.** Un backup que nunca se restauró no es un backup: es un archivo
   del que suponemos cosas.
4. Los archivos subidos (portadas, materiales) entran en el mismo régimen.

---

## 7. Qué NO le corresponde a esta arquitectura

- **No hay servidor propio, VPS ni Docker en producción** mientras rija el presupuesto cero.
  Si algún día hace falta, es una decisión a tomar a propósito, con su costo mensual sobre la mesa —
  no algo que se cuele porque era más cómodo.
- **No se guardan archivos en el disco del servidor.** Una función serverless del hosting no tiene disco propio:
  lo que escriba desaparece. Los archivos van a Supabase Storage; los videos, a un servicio de video.
- **Tareas programadas**: desde el 08/09/2026 hay una — `vercel.json` (`crons`) dispara
  `/api/cron/recordatorios-cohorte` una vez por día, protegida con `CRON_SECRET` (Vercel la manda
  sola en `Authorization: Bearer $CRON_SECRET` cuando esa variable existe en el proyecto). Antes de
  esa fecha no había ninguna — si hace falta otra en el futuro, mismo patrón: una ruta en
  `src/app/api/cron/*`, una entrada en `vercel.json`, y la ruta excluida del middleware
  (`src/middleware.ts`, mismo criterio que `api/webhooks`).
- **Cómo se organiza el código que corre en esas funciones** → `backend.md`.
- **Qué claves puede ver cada lugar** → `seguridad.md` §2.
