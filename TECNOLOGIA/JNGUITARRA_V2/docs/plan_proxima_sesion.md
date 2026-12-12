# Plan para la próxima sesión (28/10/2026)

Sale de la revisión de `ARCHIVO/` del 28/10/2026 y de lo que Juan decidió después. **Nada de esto está construido.** Lo que quedó por hacer también está resumido en `docs/pendientes.md` (sección A, «Para la próxima sesión»). Regla de Juan: no agregar nada que no pidió; el copy de venta lo escribe él (acá solo se lo guía).

Orden sugerido: **1 → 2 → 3 → 4**. Los pasos 1 y 2 los hace Juan en su cuenta (no se pueden hacer desde el código).

---

## 1. Turnstile (anti-bots del registro) — lo hace Juan, 10 minutos
**Qué hay:** el código está listo (`src/datos/turnstile.ts`, usado en registro, login y recuperar). Faltan las claves.
**Pasos:**
1. Cuenta en Cloudflare (gratis) → **Turnstile** → crear un widget para `jnguitarra.com` (y `localhost` si se quiere probar en local).
2. Cargar en Vercel (Production y Preview) `NEXT_PUBLIC_TURNSTILE_SITE_KEY` y `TURNSTILE_SECRET_KEY`. **Las claves no se pegan en el chat.**
3. Redeploy.
4. Probar: registrarse con un mail propio (tiene que aparecer el widget y dejar pasar), y comprobar que sin el widget no deja.
**Decisión para después (con Claude):** hoy `turnstile.ts` **deja pasar todo si falta la clave secreta**. Una vez cargadas las claves, cambiarlo a «falla cerrado» en producción (que sin clave rechace). Es un cambio chico en un área crítica (login): diff contra el punto de retorno y entrada en la bitácora.
**No incluye:** Cloudflare como proxy, CDN o WAF delante de Vercel (innecesario con este tráfico; Vercel ya lo cubre).

## 2. Backups y monitor — lo hace Juan, fuera del código
- **Backups (base y Storage):** hoy no hay ninguno propio (`docs/reglas/servidores.md` §6). Juan lo resuelve por su cuenta. Lo mínimo: revisar si su plan de Supabase trae backups diarios, un volcado (`pg_dump`) semanal a un lugar fuera de Supabase, y **probar una restauración** en un proyecto de prueba. Cuando lo tenga, anotarlo en `servidores.md` §6.
- **Monitor de caídas:** UptimeRobot (gratis), un monitor HTTP a `https://jnguitarra.com` con aviso por mail. Opcional: un segundo monitor a una página con base de datos (por ejemplo `/centro`). Anotarlo en `servidores.md` §6.

## 3. Métricas: conversión y widgets nuevos — con Claude (primero prototipo, después código)
**Contexto:** todavía no hay ventas; Juan va a subir reels nuevos. La idea es dejar la medición lista y comprobar que funciona con lo que llegue (visitas, mails, cuentas), no esperar a las compras.
**Punto a decidir antes de nada:** la regla de Métricas EdTech es *«mira personas, nunca porcentajes»* (`docs/reglas/metricas.md`). Juan pide **porcentaje de conversión**. Propuesta: mostrar siempre **la cantidad de personas al lado del porcentaje** (`3 de 120 · 2,5 %`), con aviso de «muestra chica» por debajo de un mínimo, y ponerlo en las vistas «Por pregunta»/«Por producto» o en un widget marcado; no cambiar la regla de EdTech sin su ok.
**Pasos:**
1. **Inventario** (solo lectura): qué widgets y etiquetas ya existen (camino del producto, Escalera, Personas/Etapas), qué eventos y `utm` se guardan hoy, y qué falta para unir a una misma persona (visita → mail → cuenta → compra). Ver `ARCHIVO/JNGUITARRA_V2/docs/plan_camino.md`.
2. **Definir con Juan los pasos del camino** y qué widgets quiere: tabla de conversión por etapa (personas y %), de dónde llegó (por `utm_source` y por link de «Links para redes»), mail → cuenta → compra.
3. **Prototipo HTML** antes de tocar el panel (como en `docs/prototipos`).
4. **Guardar el monto real de cada venta** (hoy los ingresos son «pagos × precio actual»): columna nueva por migración y `registrarVenta`. Área crítica (pagos): diff contra el punto de retorno, bitácora y compararlo con Mercado Pago.
5. **Construir los widgets**, cada número con su etiqueta en el catálogo, excluyendo las cuentas propias y con un caso nuevo en `supabase/pruebas_metricas.sql` (`docs/reglas/metricas.md`).
6. **Probar con los reels:** que cada link de redes con `utm` cuente la visita y que un mail dejado se vea en el camino. Con 0 ventas, el widget tiene que mostrar «sin datos todavía», no 0 %.

## 4. Mails: no ofertar a quien ya compró, y «abrió y no compró» — con Claude, rápido
- **Exclusión automática de compradores** en los envíos de Marketing (Redactar/Envíos): quien ya compró ese producto no recibe la oferta. Es lo más barato y evita el error más feo.
- **Segmento «abrió y no compró»:** los mails ya guardan aperturas y clics (`mails_eventos`, 0069). Un filtro nuevo en Envíos.
- Antes de armarlo: leer `src/datos/` de Marketing y `docs/reglas/` de mails. Área crítica (mail): prueba con una casilla real y entrada en la bitácora.
- Confirmar de paso que el seguimiento de clics de Resend llega (`email.clicked` → `mails_eventos`), que ya está en pendientes.

## 5. Contenido de Juan — Claude lo guía, **no lo escribe**
**Mini-curso (lo que desbloquea el embudo):**
- **Dónde:** Marketing → Mails automáticos → *Mail 1 · Bienvenida* y *Mail 2 · Cierre* (hoy en borrador); Contenido → Regalo → los 4 videos (ID de Bunny); `src/contenido/cta-comunidad.ts` (copy del CTA a la comunidad).
- **Mail 1 (bienvenida):** quién sos en una línea, qué va a ver en los 4 videos, el botón al mini-curso y **cuánto dura el acceso (72 h)**. Corto, un solo botón.
- **Mail 2 (cierre, a los 3 días):** que el acceso terminó, un resumen de lo aprendido y **un solo** próximo paso (la comunidad o el curso que corresponda).
- **Videos:** títulos que prometan un resultado, duración corta y la misma frase de cierre.
**Testimonios y garantía (Ritmos y EGC):**
- Elegir 3 a 5 alumnos que sí estén en contexto y mandarles por WhatsApp tres preguntas: *¿qué no podías hacer antes?, ¿qué lograste?, ¿a quién se lo recomendarías?* Pedir audio o video corto y **permiso escrito** para publicarlo con su nombre.
- Dónde van: `TESTIMONIOS_VIDEO_RITMOSFOLK` y `TESTIMONIOS_TEXTO_RITMOSFOLK` (`src/contenido/ritmosfolk-landing.ts`); la garantía en `RITMOSFOLK_GARANTIA` (vacía = no se muestra). La sección aparece sola cuando se cargan.
- Ritmos: por ahora Juan no tiene material; sin apuro.

## Decisiones ya tomadas (para no volver a discutir)
- **Avisos de Vivos:** todo manual desde **Anuncios**, sin automatizar hasta ver si funciona (sin recordatorios ni mensaje fijado por ahora).
- **Home estilo JustinGuitar:** ya está; no se hace.
- **Canciones:** van como **subruta** dentro de la ruta Armonía; Juan está armando el contenido (videos) y lo hará él.
- **Ritmos (Fases 2 a 6):** esperan a que haya contenido.
- **Tiendup:** no se desarrolla nada más; el exterior se atiende a mano (PayPal por WhatsApp) y el flujo actual queda como está.
- **Móvil (auditorías del 15/10):** se revisa en otra sesión, con el celular en la mano.
- **Migraciones:** Juan dice que corrió todas. Verificarlas igual con `supabase/verificar_migraciones.sql` (en especial la `0101`, de Vivos, que es de hoy).
