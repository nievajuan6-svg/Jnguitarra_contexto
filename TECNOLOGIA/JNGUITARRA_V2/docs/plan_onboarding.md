---
estado: plan (nada construido todavía; el prototipo está en docs/prototipos/panel-cliente.html)
actualizado: 2026-12-09
---

# Plan del panel, la entrada a la membresía y las métricas de membresía

Pedido de Juan (09/12/2026). **Norte de la semana:** (1) buena primera impresión y un objetivo claro en los primeros pasos; (2) un panel de **cuenta gratis** y otro de **miembro**, distintos; (3) herramientas de **retención**; (4) **medir** la membresía (bajas, retención, permanencia, cuándo se van, crecimiento) y dejar todo listo para medirlo hacia adelante. **La cohorte queda afuera** (es esporádica). Los textos de bienvenida, anuncios, desafíos y venta son de Juan; acá va la estructura.

## Regla fundamental: nada de lo que ve la persona tiene principio ni fin

El diseño para que el alumno se quede **no tiene principio ni final**. La persona **nunca ve** «90 días», etapas, «día N de…», «completaste» ni un plan que termina (un plan con final es una invitación a irse cuando termina). Los **90 días** y los **anillos del círculo de valor** son solo de Juan: sirven para **diseñar el recorrido y medir** (ventanas de 30, 60 y 90 días en las métricas), no para mostrar. Lo que ve la persona: una meta clara que **siempre se renueva**, un progreso que **solo suma** y un camino que sigue.

## Pregunta norte de la membresía (solo para el desarrollo; no se escribe en ninguna pantalla)

**«¿Qué hace que seguir siendo parte de esto continúe siendo valioso?»** Es la regla para decidir todo lo que se desarrolle: que la persona logre objetivos **a corto plazo** y que su experiencia **a largo plazo** mejore. El texto no aparece en la web ni en mails: se nota en cómo funciona.

Documentos relacionados: `docs/PLAN_MEMBRESIA.md` (§3 y §5; algunas líneas con prueba gratis de 15 días son anteriores al modelo del 09/11 y no valen), `docs/plan_mails_automaticos.md`, `docs/sistemas-de-venta.md`, `DIRECCION/de_0_a_800_suscriptoras.pdf` (§8) y `TECNOLOGIA/APPS/ideas/tests-sueltos/PLAN.md` (Desafío de nivel).

## 1. El panel actual (revisado en el código el 09/12/2026)

`/dashboard/progreso` («Mi panel») arma, de arriba hacia abajo: la **franja del próximo vivo**, la **tarjeta de Bienvenida** y los **widgets** que cada persona ordena y oculta a su gusto (`dominio/panel/widgets.ts`): **Anuncios** (el muro), Mi avance general, Próximos eventos, Mis rutas, Cursos gratis, Mis juegos, y —ocultos de fábrica— Seguir donde quedé y Racha de práctica.

| Lo que hay | Lo que Juan quiere | Brecha |
|---|---|---|
| **Un solo panel para todos.** Gratis y miembro ven lo mismo; solo cambia qué vivo se muestra y si hay link de sala | Un panel de gratis y otro de miembro, y el de miembro **más personalizado** | Dos paneles con orden y contenido propios |
| **Anuncios:** ya van primero para todos y salen del canal de anuncios de la comunidad; Juan los **fija y desfija** (lo fijado queda arriba) | Prioritarios en el panel gratis; en el de miembro, **visibles pero después de su camino**. Nunca dejados de lado | La persona hoy **puede ocultar** el widget de Anuncios y queda oculto. Decidir si se bloquea. En el miembro hay que cambiar el orden |
| **Bienvenida:** un solo video, solo para cuentas nuevas, desaparece con «Entendido» | **Un video para gratis y otro para miembros**, con caminos claros y el cuestionario de nivel | Dos videos, caminos y el Desafío de nivel; que no desaparezca para siempre |
| **Camino/progreso:** «Mis rutas», «Seguir donde quedé» (oculto) y «Racha» (oculto) | El camino y el progreso del miembro, **prioritarios** | Mostrarlos de entrada al miembro; progreso que solo suma |
| **Niveles:** el nivel de un curso se calcula por su orden (básico/intermedio/avanzado) y **no existe en videos ni vivos**; los vivos solo tienen categoría gratis/membresía | **Todo video y todo vivo calificado** Inicial · Intermedio · Avanzado | Guardar el nivel en cada video y vivo; unificar «básico» con «Inicial» |
| Desafíos: solo los de la comunidad y el Desafío de nivel en prototipo | Sección de Desafíos reutilizables (video, app o interactivos) | Sección nueva |
| No hay sesión 1 a 1 en el panel | Se ve bien y tiene dos caminos: **hablar con Juan** o **pagar y agendar** | Sección y agenda automática al pagar |

Datos de membresía que ya se guardan: `suscripciones_mp` (mensual: `estado`, `cobros`, `proximo_cobro`, `creada_en`, `cancelada_en`) y `subscriptions.expires_at`. **No se guarda:** motivo ni tipo de baja, historial de eventos (las tablas de estado se pisan), última actividad ni hitos. *(A verificar: qué guarda hoy `ventas`/`pedidos` para 3 meses y 1 año.)*

## 2. El círculo de valor (solo para Juan)

Fuente: `MAPA_V2` → vista **Anillos**: **Gancho → Método → Experiencia → 1 a 1**, foco en **la primera venta de la membresía**. Es la herramienta de Juan para ordenar el negocio; **el cliente nunca ve anillos**.

| Anillo | Qué hay ahí |
|---|---|
| **Gancho** | Flor azul, mini-curso, cuenta gratis y **el libro** |
| **Método** | Armonía graficada y aplicada (**rutas sueltas**) y la membresía |
| **Experiencia** | La membresía y las cohortes (**cohorte fuera de este plan**) |
| **1 a 1** | Clases 1 a 1 |

**Cliente es quien pagó algo.** Libro solo y ruta suelta son clientes, no cuentas gratis; nunca se les vende lo que ya tienen. Los tipos de persona son cuatro (cuenta gratis, cliente del libro, cliente de ruta suelta, miembro); **esta ronda define los paneles de cuenta gratis y de miembro**; los de libro y ruta suelta vienen después (el camino de la ruta suelta todavía no está armado).

## 3. Los dos paneles (prototipo `panel-cliente-juan.html`)

> **Ajustes de Juan del 09/12/2026 (vigentes; mandan sobre las listas de abajo):**
> - **Anuncios:** columna a la **derecha de todo el panel**, en los dos paneles (transversal); los fijados arriba.
> - **Video de bienvenida + a su derecha el test de nivel** (o el link): es lo más importante para determinar el camino. Hecho el test, el recuadro muestra su nivel y una recomendación (ej.: nivel inicial + le interesa el folclore → curso de rasgueo de chacarera).
> - **Sin «acciones para arrancar» ni «caminos por nivel».** Se reemplazan por **Desafíos: tres ventanitas separadas** debajo del video, que **se renuevan**: al completar uno entra el siguiente, nunca son siempre los mismos (tipo: reto, juego educativo, presentate, video, app). Falta definir cómo se elige el próximo según el nivel y el avance.
> - **Miembro:** el progreso usa **el círculo del panel original** (`Anillo`, `piezasWidgets.tsx`), no uno nuevo. A cuidar: el círculo muestra un % del camino actual, no un total de la membresía; así no marca un final.
> - **Cuenta gratis NO ve los cursos** (ni la lista «Para ver»): en su lugar hay una **invitación con dos caminos: la membresía o el encuentro individual con Juan**. Sí ve anuncios, video de bienvenida, test de nivel y desafíos gratis. *(Supuesto a confirmar: qué pasa con el mini-curso y los vivos gratis; hoy no aparecen en el panel gratis.)*
> - **El panel de miembro es el personalizado:** su nivel y lo que dijo que le interesa (test) deciden la recomendación, los desafíos que entran y su camino. Juan: «va queriendo» (vía aprobada).
> - **1 a 1:** «Encuentro individual» con **WhatsApp** y **Más información** (con el pago queda confirmada); sin duración, formato ni precio en el panel.


**Panel de cuenta gratis — primero los anuncios de Juan**

1. **Anuncios de Juan** (los fijados van arriba; los fija y desfija él desde la comunidad).
2. **Video de bienvenida** (el de cuentas gratis) con el botón **«Hacer el Desafío de nivel (2 min)»**.
3. **Elegí tu camino:** tres caminos por nivel, cada uno con su propuesta. *Inicial:* Ritmos Folclóricos + vivos gratis · *Intermedio:* Armonía graficada o aplicada dentro de la membresía · *Avanzado:* sesión 1 a 1 + membresía. El Desafío de nivel dice cuál es el suyo.
4. **Acciones para arrancar** (3 pasos que se tildan solos, barra de avance, un botón).
5. **Para ver** (lista de videos con «Siguiente», visto y en curso, filtros).
6. **Desafíos.**

**Panel de miembro — primero su camino y su progreso, y los anuncios siguen a la vista**

1. **Video de bienvenida de miembros** y **Tu camino**: su nivel (calculado por el Desafío) y lo que sigue para ese nivel, con un botón.
2. **Acciones para arrancar** y **Tu progreso** (números que solo suman: clases vistas, desafíos hechos, vivos, días de práctica; nunca «X de Y»).
3. **Anuncios de Juan**, justo debajo.
4. **Para ver** y **Desafíos.**
5. **Sesión 1 a 1** (tarjeta grande con foto de Juan) con **dos caminos**: **hablar directamente con Juan**, o **pagar y agendar** (con el pago, la sesión queda agendada sola).

**Niveles en todo:** cada video y cada vivo lleva **Inicial, Intermedio o Avanzado** (los mismos tres del Desafío de nivel). El nivel sirve para mostrar primero lo que le corresponde a cada persona y para medir qué niveles se ven.

**Aprobado por Juan:** Desafíos, «Para ver» y «Acciones para arrancar». **Quitado:** el plan de 90 días y «Esta semana».

## 4. Entrada a la membresía

- Al confirmarse el pago, el miembro cae en su panel con el **video de bienvenida de miembros**, su **camino** y las **acciones para arrancar** (propuesta de `PLAN_MEMBRESIA.md` §3: presentarse, un ejercicio o video, un vivo con pregunta).
- Si todavía no hizo el **Desafío de nivel**, el primer paso es hacerlo: con eso se personaliza el camino.
- **Mail de bienvenida de membresía** el mismo día, con un solo botón (hoy no existe).
- Cuando completa las acciones para arrancar, **se renuevan** con la siguiente meta; no hay pantalla de «terminaste». El progreso solo suma.
- Reconocimientos por antigüedad («ya llevás X meses con nosotros»), siempre sin dar a entender que algo termina. *(A definir con Juan.)*

## 5. Herramientas de retención

| Herramienta | Qué es | Se apoya en |
|---|---|---|
| **Camino y progreso sin fin** | Meta que se renueva; progreso que solo suma | §3 |
| **Anuncios de Juan fijados** | Lo primero en gratis; visible en miembro | Muro del panel y comunidad |
| **Mails por comportamiento** | Sin entrar en 7 días · no completó las acciones para arrancar · cobro fallido · renovación próxima | `plan_mails_automaticos.md`; apagadas por defecto, textos de Juan |
| **Aviso de renovación con resumen** | Para 3 meses y 1 año: 10 días antes, «esto hiciste, esto sigue» + botón | `subscriptions.expires_at` |
| **Protocolo de bajas** | Distinguir baja voluntaria de cobro fallido y responder distinto a cada una | §6 |
| **Lista «Quiénes se están enfriando»** | Para Juan: miembros sin actividad, con «Escribirle» (mail o WhatsApp) | Métricas EdTech / Personas |
| **Pregunta al cancelar** | Una pregunta de motivo. No frena la baja | Pantalla de cancelación (`dashboard/compras`) |
| **Desafíos reutilizables** | Retos en video, app o interactivos, sin fecha | Desafíos y Desafío de nivel |
| **Sesión 1 a 1** | Valor que no es solo contenido: hablar con Juan o reservar | §3 |

## 6. Métricas de membresía

**Objetivo:** responder con números, sin intuición, cuántos entran, cuántos se van, cuándo, por qué, cuántos se recuperan y cuánto crece la base de verdad. **Se arma ahora para medir hacia adelante:** desde el primer miembro se registra todo, aunque nadie lo mire todavía. **Por ahora se muestran personas, no porcentajes** (decisión de Juan del 09/12/2026).

### 6.1 Qué se mide

| Métrica | Qué responde | Cómo se cuenta (en personas) |
|---|---|---|
| **Altas** | ¿Cuántos entran? | Personas que empezaron la membresía en el mes, por tipo de acceso (mensual · 3 meses · 1 año), por puerta de origen y por nivel |
| **Bajas** | ¿Cuántos se van? | Personas cuyo acceso terminó en el mes: **voluntarias** (cancelaron o no renovaron) y **forzadas** (cobro fallido sin recuperar) |
| **Recuperadas** | ¿Cuántos vuelven? | Bajas por cobro fallido o cancelación que se revierten en un plazo; no cuentan como alta nueva |
| **Retención** | ¿Cuántos se quedan? | De las personas que entraron en un mes, cuántas siguen activas a los 30, 60, 90, 180 y 365 días |
| **Permanencia** | ¿Cuánto dura un miembro? | Días entre alta y baja (mediana y promedio) y cuántos pasaron los 90 días; para los activos, días hasta hoy |
| **Cuándo se van** | ¿Dónde se rompe la experiencia? | Bajas por tramo desde el alta: 0-30, 31-60, 61-90, 91-180, 181+ días |
| **Qué hicieron antes de irse** | ¿Qué patrón se repite? | Si completaron las acciones para arrancar, días sin entrar, nivel del Desafío, tipo de acceso, puerta |
| **Por qué se van** | ¿Qué arreglar primero? | Motivo de la pregunta al cancelar y tipo de baja |
| **Crecimiento neto** | ¿Crece de verdad? | Altas − bajas del mes (recuperadas aparte); activos al inicio y al cierre |
| **Crecimiento en ingresos** | ¿Cuánto entra? | Ingreso del mes por tipo de acceso; ingreso recurrente del mensual |
| **Renovación (3 meses y 1 año)** | ¿Vuelven a comprar? | De los accesos que vencían en el mes, cuántos renovaron |
| **Cobros (mensual)** | ¿Se cobra bien? | Cobros exitosos, fallidos y recuperados |
| **Escalera** | ¿Suben? | Personas que pasan de cuenta gratis a cliente y de cliente a miembro, y en cuántos días |
| **Uso del panel** | ¿Sirve lo que armamos? | Anuncios vistos y con clic (y cuáles estaban fijados); video de bienvenida (play, avance, final) de gratis y de miembros; Desafío de nivel (empieza, termina, nivel); camino elegido; acciones para arrancar tildadas; desafíos hechos por tipo; videos vistos **por nivel**; sesión 1 a 1 (cuántos escriben a Juan y cuántos agendan y pagan) |

Hay tres caminos de baja: el mensual (cancela o falla el cobro) y los de 3 meses y 1 año (**vence y renueva o no**). El día 90 es el momento de renovación del acceso de 3 meses; los tramos de 90 días son solo para medir.

### 6.2 Qué hay que registrar desde el día 1

Las tablas actuales muestran solo el estado de hoy y se pisan. Hace falta un **registro de eventos que solo agrega** (propuesta; requiere migración):

| Evento | Datos |
|---|---|
| Alta | persona, fecha, tipo de acceso, puerta de origen, nivel del Desafío (si lo hizo) |
| Renovación / cobro exitoso | fecha, tipo de acceso |
| Cobro fallido y cobro recuperado | fecha |
| Cancelación | fecha, **motivo** |
| Vencimiento sin renovar | fecha, tipo de acceso |
| Reactivación | fecha |
| Hitos | acciones para arrancar completas, última actividad |
| Uso del panel | los eventos de la fila «Uso del panel» de §6.1 (se miden con `data-analitica`) |

El origen de la venta ya está planeado en `PLAN_MEMBRESIA.md` Fase 7. *Esto toca el cobro y el webhook (área crítica): bitácora, pruebas con casilla real y comparación contra el punto de retorno estable.*

### 6.3 Dónde se ve

Un tablero **«Membresía»** dentro de Métricas EdTech, mes a mes. Semáforo de bajas: más adelante, cuando haya base (el documento de §7 usa 1-5 % verde, 6-10 % amarillo, más de 10 % rojo; lo decide Juan). Reglas de siempre (`docs/reglas/metricas.md`): etiqueta en el catálogo, cuentas propias excluidas, hora de Argentina, caso en `supabase/pruebas_metricas.sql`.

## 7. Lo que aporta «De 0 a +800 suscriptoras» (Mili Piazzano)

Guía de otra creadora (de captación de su propia mentoría). Se toman las **ideas**; sus números son de una membresía de arte y **no son referencia para esta escuela**; se descartan sus ofertas.

| Del documento | En este plan |
|---|---|
| Los primeros 90 días se diseñan; un mail y un video no son onboarding | Se diseña así, pero **sin mostrar plazos**: los 90 días son solo para medir |
| Que entienda qué hacer, hacia dónde avanzar y encuentre valor rápido; demasiado contenido abruma | Un solo siguiente paso, meta corta, lista con «Siguiente» |
| Permanencia = progreso, pertenencia, valor y reactivación | Progreso que suma, comunidad y presentación, camino por nivel, lista de enfriados y mails |
| El valor no es solo contenido | Sesión 1 a 1, desafíos con devolución |
| No se dificulta la salida | La pregunta al cancelar no frena la baja |
| **Suma:** bajas voluntarias vs. forzadas, **recuperación**, **crecimiento neto**, mirar dónde se rompe la experiencia (93 % de sus bajas antes del mes 4), test de 15 preguntas como lista de control | §5 y §6 |

Cuidados: sus tasas no son metas para Juan; la guía asume membresía mensual y acá hay tres accesos; y la primera venta todavía no ocurrió.

## 8. Qué hay que construir, en orden

Cada fase se publica y se revisa a ojo antes de la siguiente. Nada se publica sin el OK de Juan.

### Fase 1 — Definir
- [x] Prototipo editable de los paneles de cuenta gratis y de miembro (`docs/prototipos/panel-cliente.html`). Juan lo edita y guarda como `panel-cliente-juan.html`; esa copia manda.
- [ ] Decisiones de Juan (§9).

### Fase 2 — Registro de eventos de membresía (base de las métricas)
- [ ] Verificar qué guardan hoy `subscriptions`, `suscripciones_mp`, `ventas` y `pedidos` para los tres accesos.
- [ ] Registro de eventos que solo agrega (§6.2) y origen de la venta. *(Área crítica: pagos y webhook.)*

### Fase 3 — Nivel en todo el contenido
- [ ] Guardar Inicial · Intermedio · Avanzado en cada video, vivo y desafío; unificar «básico» con «Inicial»; cargarlo desde el editor de contenido.

### Fase 4 — Panel de cuenta gratis
- [ ] Orden con Anuncios primero, video de bienvenida de gratis, caminos por nivel, acciones para arrancar, videos y desafíos.
- [ ] Desafío de nivel publicado (`/desafio`), con el nivel guardado en la cuenta (del navegador a Supabase con RLS, sin CPU de Vercel).

### Fase 5 — Panel de miembro
- [ ] Detectar «miembro» (membresía activa). Camino y progreso primero, anuncios debajo, video de bienvenida de miembros.
- [ ] Acciones para arrancar con tilde automático: primero ver **qué se registra hoy** (clase vista, mensaje en Comunidad, asistencia a un vivo); lo que no se registre no puede tildarse solo.
- [ ] Mail de bienvenida de membresía. *(Área crítica: mail.)*
- [ ] Sesión 1 a 1: escribir a Juan y **agenda automática al pagar**. *(Área crítica: pagos.)*

### Fase 6 — Retención
- [ ] Mails de comportamiento y de renovación. *(Área crítica: mail; textos de Juan.)*
- [ ] Pregunta al cancelar, protocolo de bajas y lista «Quiénes se están enfriando».

### Fase 7 — Tablero «Membresía» en Métricas
- [ ] Las métricas del §6.1 y el uso del panel.

## 9. Decisiones de Juan (antes de construir)

1. **Anuncios:** hoy la persona puede ocultar el widget. ¿Se bloquea para que nadie lo oculte, en gratis y en miembro?
2. **Los 3 pasos de «Acciones para arrancar»** de cada panel y qué viene cuando los completa (cómo se renuevan las metas).
3. **Los 3 caminos por nivel** de la cuenta gratis: el texto y la propuesta de cada uno.
4. **Sesión 1 a 1:** duración, formato, precio y cómo se agenda (horarios libres de Juan). ¿La ven solo los miembros?
5. **Nivel en todo:** ¿también los desafíos? ¿Se muestra primero lo que corresponde al nivel de la persona?
6. **Al cancelar:** ¿pregunta de motivo? ¿algo más?
7. **Reconocimientos por antigüedad** (sin dar a entender que algo termina): ¿sí o no?
8. **Vivo semanal fijo:** ¿se arma? Día y hora.
9. **¿Se guarda el nivel del Desafío en la cuenta?** (recomendado: sí, solo con sesión; nunca mail obligatorio para jugar)
10. **Textos:** bienvenidas (dos videos), anuncios, desafíos y mails (en tabla para aprobar).

## 10. Reglas que se mantienen

- **PC primero, web liviana** (`docs/reglas/servidores.md` §0): el Desafío es estático, la sesión se lee en el navegador, el guardado va a Supabase directo; lo que se pueda calcular en la PC va a la PC con «Sincronizar».
- **Todo link o botón nuevo se mide** y se suma a `LINKS_MEDIDOS` (`docs/reglas/metricas.md`).
- **Las apps se editan solo en `APPS/`** y se llevan con `publicar-en-web.mjs`. **Teoría del Desafío: del motor.**
- **Pagos, mails y login son áreas críticas:** bitácora y comparación contra el punto de retorno estable. **Nunca se da acceso sin cobro comprobado.**
- Lo que sale o avisa es lo que Juan elige, con control visible y avisos opcionales.

## 11. Estado de las pruebas

Salió de leer el código, los documentos y el PDF. **No se probó el recorrido en pantalla** ni se revisó el mail de confirmación. El prototipo se probó en el navegador (los dos paneles: orden, niveles, sin plazos visibles, tildes, videos, modo EDITAR y GUARDAR con selector simulado, celular). **Sin probar:** la foto de Juan en la tarjeta 1 a 1 (en la vista previa no carga; con doble clic en el archivo debería verse) y GUARDAR con el selector real de Chrome o Edge.

## 12. Para retomar (sesión siguiente, en la terminal / CLI) — escrito el 09/12/2026

**Dónde quedó:** todo es diseño y prototipo; **no se tocó `src/`** ni la base. Prototipo vigente: `docs/prototipos/panel-cliente-juan.html` (la copia de Juan manda; no pisarla con `panel-cliente.html`, que es una versión vieja de partida). Se edita con EDITAR/GUARDAR (regla en `docs/prototipos/REGLA_PROTOTIPOS_EDITABLES.md`).

**Diseño aprobado (resumen de los paneles):**

| | Cuenta gratis | Miembro |
|---|---|---|
| Arriba | Saludo | Saludo |
| Fila 1 | Video de bienvenida (de gratis) + **test de nivel** a la derecha | Video de bienvenida (de miembros) + **test de nivel** (perfecciona su camino) |
| Fila 2 | **Desafíos**: 3 ventanitas que se renuevan | Ídem, más personalizados (nivel e interés) |
| Fila 3 | **Invitación: membresía o encuentro individual** (no ve cursos) | **Progreso** (círculo del panel original + números que suman) |
| Fila 4 | — | **Para ver** (videos con nivel) |
| Fila 5 | — | **Encuentro individual** (WhatsApp o más información) |
| Columna derecha (ambos) | **Anuncios de Juan** (fijados arriba; los fija/desfija él en la comunidad) | ídem |

Reglas que no se discuten: sin principio ni fin (nada de 90 días, etapas ni «terminaste»); la pregunta norte no se escribe en pantallas; todo video/vivo/desafío lleva nivel Inicial·Intermedio·Avanzado; se muestran personas, no porcentajes (el círculo de progreso es la excepción pedida por Juan: muestra el camino actual); todo botón con `data-analitica` y en `LINKS_MEDIDOS`; PC primero, sin CPU de Vercel.

**Lo que hay que hacer (en orden, cada paso lo aprueba Juan antes de seguir):**
1. **Leer** este plan, `docs/reglas/metricas.md`, `docs/reglas/servidores.md` §0 y `docs/reglas/areas-criticas.md`; abrir el prototipo en el navegador.
2. **Verificar en el código** (sin cambiar nada): qué widgets/páginas conforman hoy `/dashboard/progreso` (`src/app/(plataforma)/dashboard/progreso/page.tsx`, `src/dominio/panel/widgets.ts`, `src/componentesmapa/dashboard/`); cómo se decide «miembro» (`esMiembro`); cómo se leen los mensajes fijados (`src/datos/comunidadMensajes.ts`, `MuroAnuncios.tsx`); si el widget Anuncios se puede ocultar; qué se registra hoy de cada persona (clases vistas, vivos, mensajes) para tildar desafíos solos.
3. **Proponer a Juan el orden de construcción** (propuesta: a. nivel en videos/vivos; b. panel gratis; c. panel miembro; d. desafíos que se renuevan; e. test de nivel publicado y guardado en la cuenta; f. registro de eventos y tablero Membresía). Mostrar en tabla y esperar el OK.
4. Construir de a una fase (fases del §8), con tests (`npm run typecheck && npx vitest run`), bitácora y avisando antes de tocar pagos, mails o login.
5. Pedirle a Juan que revise a ojo en el navegador **antes** de seguir (su regla).

**Decisiones de Juan que siguen abiertas (§9 + nuevas):** ¿se bloquea ocultar el widget de Anuncios?; **cómo se elige el próximo desafío** (por nivel del test, por lo hecho o a mano); qué ve la cuenta gratis de mini-curso y vivos gratis; los textos de las dos bienvenidas y de la invitación; las tres «recomendaciones por nivel e interés» del test (ej.: inicial + folclore → curso de rasgueo de chacarera); datos del encuentro individual (duración, formato, precio, agenda al pagar); pregunta al cancelar; reconocimientos por antigüedad.

**Prompt para la próxima sesión (copiar y pegar en la terminal):**

> Continuamos el rediseño del panel de usuario de JNGUITARRA_V2 y el plan de membresía. Leé primero `TECNOLOGIA/JNGUITARRA_V2/docs/plan_onboarding.md` completo (sobre todo §3 «Ajustes de Juan» y §12 «Para retomar») y abrí `docs/prototipos/panel-cliente-juan.html` (la copia de Juan manda). Reglas: hablame simple (no soy programador), hacé solo lo que pido y preguntá antes de sumar o sacar, la cuenta gratis NO ve los cursos (se la invita a membresía o encuentro individual), nada del alumno tiene principio ni fin (ni «90 días»), la pregunta norte «¿Qué hace que seguir siendo parte de esto continúe siendo valioso?» guía las decisiones pero no se escribe en ninguna pantalla, todo con nivel Inicial/Intermedio/Avanzado, personas y no porcentajes, PC primero y sin CPU de Vercel, y pagos/mail/login son áreas críticas (bitácora y comparar contra el tag estable). Empezá por el paso 2 de §12: revisar en el código cómo es hoy `/dashboard/progreso` sin modificar nada, y traeme en una tabla el orden de construcción propuesto y las decisiones abiertas para que yo elija. No toques `src/` hasta que yo apruebe.
