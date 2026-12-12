# Plan: mails automáticos y panel de Marketing (30/10/2026)

**Estado (30/10/2026):** Juan aprobó el prototipo y el orden del panel. **Fases 1 a 4 construidas** (menú nuevo, motor con interruptor, las tres automatizaciones nuevas, widget de mails en Métricas y duración desde Bunny). Falta correr la migración 0106 y escribir los textos de los mails. Decisiones de Juan en §9. Prototipo navegable (versión 2, dentro del panel admin): `docs/prototipos/prototipo-marketing-mails-automaticos.html` (en la carpeta de trabajo de la sesión; si se aprueba, se guarda en `docs/prototipos/`).

**Pedido de Juan (30/10/2026):** que los mails automáticos sean un proyecto central: que él los controle, que se ordenen de forma simple, que se automaticen según lo que hace cada persona (reutilizable para todos los usuarios), que el panel de Marketing se replantee alrededor de eso, con un editor completo (como Proton), previsualizador al costado y «Enviar prueba» fundamental. Lo que más le importa medir hoy: **cada curso gratis**.

## 1. Qué hay hoy (verificado en el código)

- **Cola de mails:** `envios_programados` (clave única por mail: nadie recibe dos veces), `plantillas_mail` (con `borrador`) y `contactos`. El cron diario `/api/cron/envios` (10:00 de Argentina) manda lo vencido y respeta bajas.
- **Lo automático que existe:** mini-curso (2 mails), recordatorio de pago (24 h y 72 h), lanzamiento de cohorte, reconfirmación de la base, rescate de avisos. Cada uno vive en código distinto (`secuencias.ts`, `carritos.ts`, `lanzamiento.ts`…).
- **Lo que no existe:** ningún mail depende de lo que la persona *hace* dentro de un curso gratis. Hoy se pierde a quien abandona en la clase 3 y a quien termina y se va.
- **El panel de Marketing** tiene 7 secciones sueltas (Redactar, Mails automáticos, Botones, Cuestionarios, Variables, Links, Historial). Los mails automáticos son una lista de plantillas, sin la idea de «cuándo» ni «a quién».
- **Datos de comportamiento disponibles:** `lesson_progress` (clase completada y cuándo), `profiles.ultima_leccion_id`, eventos de uso (clics, candado, avance de video por hitos), orígenes por `utm`. Compras: `enrollments`, `subruta_enrollments`, `cohorte_inscripciones`, `ventas`, compradores del libro.

## 2. La idea: una «automatización» = cuándo + a quién + qué mails

Una automatización es una receta reutilizable:

| Parte | Qué es | Ejemplo |
|---|---|---|
| **Cuándo empieza** | un hecho de la persona | deja de avanzar 3 días en un curso gratis |
| **A quién** | filtros | con cuenta, mail aceptado, sin comprar lo que se ofrece |
| **Qué pasa** | pasos: espera + mail (+ «solo si sigue sin avanzar») | día 3: «Retomá donde quedaste»; día 7: «¿Te ayudo a seguir?» |
| **Termina cuando** | salidas | vuelve a avanzar, se da de baja, compra |

**Reglas globales** (valen para todas): nunca a quien se dio de baja («el que no quiere recibir, se baja»), nunca a quien ya compró lo que se ofrece, nunca a las cuentas de Juan, salida a las 10:00. **Sin tope de mails por persona por ahora** (decisión de Juan): hay avisos importantes a una cohorte, a un alumno 1 a 1 o a alguien en particular que no pueden esperar; si más adelante hace falta un tope, tendrá excepciones.

**Dos estados por automatización: Apagada y Prendida** (decisión de Juan: el «Modo prueba» sobra, alcanza con «Enviar prueba» dentro de cada mail). Un mail en borrador nunca sale (regla actual).

Los **disparadores** (la lista crece sumando una entrada):
1. Dejó su mail en el regalo (existe).
2. Creó su cuenta gratis (bienvenida).
3. Empezó un curso gratis.
4. **Dejó de avanzar N días** en un curso gratis (retomar).
5. **Terminó** un curso gratis (puente, y la oferta a los 7–10 días).
6. **Llegó a un candado** y no compró.
7. Empezó a pagar y no terminó (existe: carrito).
8. Compró un curso, ruta o el libro (post-compra; sirve para probar con las 2 compras de Mercado Pago y los del libro).
9. Respondió un cuestionario (p. ej. MAGIA, para los 1 a 1).
10. Abre una cohorte (existe: lanzamiento).
11. **Invitaciones periódicas a quien no tiene cuenta** (ver §8 bis).

## 3. Cómo queda el panel de Marketing (ajustado el 30/10/2026)

Menú propio de Marketing (como hoy, dentro del panel admin): **Automatizaciones · Mails · Enviar · Historial · Ajustes**. La pantalla de entrada es Automatizaciones. No se agrega nada de métricas ni de personas acá: eso vive en Métricas y en Personas.

- **Automatizaciones:** lista con un **interruptor** (Apagada / Prendida), cuántas personas hay dentro y cuántas recibieron. Cada una se abre en una receta vertical: cuándo → a quién → pasos → termina cuando. Cuántos volvieron a avanzar o compraron no se muestra acá: lleva a Métricas.
- **Mails:** biblioteca única de textos; cada mail dice en qué automatización se usa.
- **Editor de mail (completo):** asunto, texto previo (preheader), barra con negrita, cursiva, enlace, título, lista, línea, imagen, botón y menú de variables; **previsualizador a la derecha** con vista computadora/celular y datos de ejemplo; **«Enviar prueba»** arriba; Guardar y Publicar. Reúne lo que hoy hacen `CampoMensaje`, `EditorPlantilla` y `VistaPreviaPlantilla`, con preheader y vista celular de más.
- **Enviar:** es el «Redactar» de hoy, sin cambios, con el nombre «Enviar». **Historial:** el de hoy.
- **Ajustes:** Mail para las pruebas, Botones, Cuestionarios, Variables y Links para redes (lo que hoy está suelto en Marketing).
- **Se saca «Personas y listas»:** se duplicaba con Personas del panel principal y con el «Para» de Enviar.

## 4. Medir cada curso gratis: en Métricas, reutilizando lo que hay

Juan pidió no sumar métricas nuevas en Marketing. Lo que ya existe en **Métricas → EdTech** cubre casi todo:

| Lo que se quiere ver | Ya existe | Qué se suma |
|---|---|---|
| Dónde dejan cada curso gratis | **«Dónde paran»** (personas que llegan a cada clase, con el tramo más flojo marcado y el avance de cada video de Bunny) | La **duración de cada clase** (de Bunny) al lado del nombre |
| Quiénes pararon ahí | Personas + «Escribirle» (mail o WhatsApp) | Una lista **«Quiénes pararon en esta parte»** dentro de «Dónde paran», con «Escribirle» |
| El camino de un curso (landing → login → cuenta → empezó → terminó → «Lo próximo» → compró) | **Por producto → Centro**: widget «Camino hasta la compra» (embudo) | Un widget nuevo **«Camino de un curso gratis»** (con selector de curso), que suma los pasos que hoy no se ven: la pantalla de login y «Lo próximo». Sale de clics que ya se miden |
| Cuántos entran y cuántos terminan, por palabra de Instagram | «De dónde vienen» y los orígenes por `utm` | Nada nuevo: se filtra el camino nuevo por `utm_campaign` |
| Cómo le va a una automatización (volvieron, compraron) | — | Un widget **«Automatizaciones»** (personas dentro, recibieron, volvieron a avanzar, compraron) en **Por producto** o **Por pregunta → ¿Siguen activos?** |

Todo en **personas, nunca porcentajes**, y cada widget reutilizable (se agrega con «Agregar widget», grupo «Recorridos» o «Gente que sigue»).

Sobre CHACARERA (landing sin login que después pide login): el camino nuevo muestra cuántos llegan a la pantalla de login y cuántos crean la cuenta. Con esa cifra se puede probar después una variante (pedir la cuenta tras la clase 2, explicando para qué sirve). No se cambia nada hasta tener el número.

## 5. Duración automática con Bunny

Hoy `duracion_min` se carga a mano. Propuesta: al guardar el ID del video de una clase, el servidor le pregunta a Bunny la duración y completa el campo; un botón «Sincronizar con Bunny» pone al día los cursos existentes; el editor muestra la duración total del curso y de cada clase como dato, **sin alarmas** (una clase mucho más larga que las demás se ve en gris, no en rojo).
**Requisito de Juan:** cargar en Vercel la API key de la biblioteca principal de Bunny (hoy solo está la de Desafíos).

## 6. Informe para Claude (en Métricas)

Un botón **«Informe para Claude»** arriba de Métricas (junto al período): arma un **informe general** en Markdown del período, con cursos gratis, mails y automatizaciones, ventas y comunidad, con «Copiar» y «Bajar .md». Es la ampliación del «Informe» por persona que ya existe en EdTech (`BotonInforme`, `informePersona.ts`). Solo exporta lo que ya se mide.

## 7. Fases

| Fase | Qué se hace | Riesgo |
|---|---|---|
| **0** | Juan revisa el prototipo y responde las decisiones de §9. | — |
| **1. Ordenar** | Nuevo menú de Marketing (Automatizaciones, Mails, Enviar, Historial, Ajustes); Mails con el editor completo (preheader, vista celular, Enviar prueba arriba). Las automatizaciones que ya existen se muestran con su interruptor de 3 estados, **sin cambiar cómo salen**. | Bajo. Sin migración. |
| **2. Motor** | Tablas nuevas `automatizaciones`, `automatizacion_pasos` y `automatizacion_personas` (migración 0106); el cron evalúa disparadores, aplica las reglas globales y programa con claves únicas. Modo prueba. | **Alto: área crítica de mail.** Bitácora, pruebas con casilla real, comparar con el tag estable. |
| **3. Comportamiento** | Disparadores 2 a 6 y 8, con sus mails. Empezar por «Retomar» y «Terminó». | Medio. |
| **4. Métricas de cursos gratis** | En Métricas: duración por clase en «Dónde paran» (desde Bunny), «Quiénes pararon en esta parte», widgets «Camino de un curso gratis» y «Automatizaciones». | Bajo. |
| **5. Informe** | Botón «Informe para Claude» en Métricas. | Bajo. |
| **6. Probar con compras reales** | Excluir compradores y post-compra con las 2 compras de Mercado Pago y los del libro. | Medio. |

Cada fase se publica por separado y se revisa a ojo antes de la siguiente. Los textos de los mails los escribe Juan; Claude arma la estructura y los ejemplos marcados como tales.

## 8. Recomendaciones sobre Meta Ads (MAGIA, REGALO, CHACARERA)

1. Que cada palabra clave lleve su propio `utm_campaign` (`magia`, `regalo`, `chacarera`) en el link que manda ManyChat: Métricas ya separa por origen y así se compara cuál rinde.
2. REGALO ya tiene su camino medido; falta un mail de cierre cuando termina el mini-curso (disparador 5).
3. MAGIA: el cuestionario puede disparar una automatización («Respondió el cuestionario»): confirmación y siguiente paso para los 1 a 1 (disparador 9).
4. CHACARERA: ver §4.

## 8 bis. Mails para quien no tiene cuenta (pedido de Juan, 30/10/2026)

Hay gente que dejó su mail (regalo, libro, lista de espera) y nunca creó una cuenta. Propuesta de una automatización **«Invitaciones periódicas»**: cada 15 días le llega a esa persona UN mail, rotando entre tres tipos:
1. **Invitación a la comunidad y a crear la cuenta gratis.**
2. **Invitación a ver un curso gratis** (chacarera, zamba…).
3. **Una oferta** (curso, ruta o el libro, a elección de Juan).

Termina sola cuando la persona crea su cuenta, compra o se da de baja. Para no cansar: después de 3 vueltas (unos 45 días sin respuesta) pausa por 60 días. Los tres textos los escribe Juan. Se construye con el motor (fase 2); antes hace falta confirmar los tipos de mail y el ritmo.

## 9. Decisiones de Juan (30/10/2026)

- **Estados:** solo Apagada y Prendida; dentro de cada mail ya está «Enviar prueba».
- **Tope de mails por persona:** no se pone todavía. Debe poder haber excepciones para avisos importantes (cohorte, alumno 1 a 1, mail específico). El que no quiere recibir, se baja.
- **«Dejó de avanzar»:** un mail a los **7 días**.
- **Después de terminar un curso gratis:** **2 mails** (la oferta al terminar y otro a los 7 días). *A confirmar con Juan:* qué dice cada uno y si el primero sale al terminar o unos días después.
- **Cuentas que nunca aceptaron mails** (`sin_respuesta`): **sí reciben** estos mails (solo se excluye a quien se dio de baja).
- **Mails de la comunidad vs. los demás:** los de la comunidad salen blancos y los demás (automáticos y de Marketing) oscuros; es una regla de Juan para diferenciarlos y **no se toca**.
- **Métricas:** no se reordena. Solo se suman widgets nuevos en lugares útiles que hablen de los mails (mails que salieron, personas dentro de cada automatización, quiénes pararon en una clase), reutilizando lo que hay.
- **Informe para Claude:** es un proyecto aparte, **solo en Métricas**, lo más completo posible y en un formato fácil de leer para un modelo (Markdown). No es parte de este plan; ver `docs/pendientes.md`.
- **Bunny:** cuando llegue la fase de duraciones, Juan carga `BUNNY_API_KEY` en Vercel (puede que ya esté).

## 10. Qué se construyó en la fase 1 (30/10/2026)

Menú de Marketing: **Automatizaciones · Mails · Enviar · Historial · Ajustes**. «Redactar» pasó a llamarse **Enviar**; «Mails automáticos» es **Mails**; Botones, Cuestionarios, Variables y Links para redes (y el mail para las pruebas) se juntaron en **Ajustes**. Los links viejos siguen funcionando. **Automatizaciones** muestra las tres que ya existen (mini-curso, recordatorio de pago, lanzamiento) con si están prendidas, según si sus mails están publicados. Cómo salen los mails **no cambió**. Archivos: `dominio/marketing/{secciones,automatizaciones}.ts`, `admin/marketing/{ListaAutomatizaciones,AjustesMarketing}.tsx`, `AdminMarketing.tsx`.

## 11. Qué se construyó después (30/10/2026): el motor y las automatizaciones nuevas

- **Interruptor real Apagada / Prendida** por automatización (`automatizaciones_estado`, migración **0106**). Sin fila: las tres que ya existían (mini-curso, recordatorio de pago, lanzamiento) siguen prendidas; las nuevas arrancan apagadas. Apagada, sus mails esperan en la cola como un borrador y no salen (`datos/envios.ts`). Un mail en borrador nunca sale, esté como esté el interruptor.
- **Tres automatizaciones nuevas**, detectadas por un motor que corre en el cron diario antes de mandar la cola (`datos/motorAutomatizaciones.ts`; reglas puras con pruebas en `dominio/marketing/motorAutomatizaciones.ts`):
  1. **Retomar un curso gratis:** 1 mail a quien completó al menos una clase de un curso gratis y lleva 7 a 21 días sin completar otra. Cuenta con la clase donde quedó y un link directo a ella.
  2. **Después de terminar un curso gratis:** 2 mails, apenas completa todas las clases (en las últimas 2 semanas) y 7 días después. No sale a quien ya compró; se vuelve a mirar al momento de mandar.
  3. **Invitaciones a quien no tiene cuenta:** un mail cada 15 días a quien dejó su mail y no creó cuenta ni compró, rotando comunidad → curso gratis → oferta; tras 3 seguidos, 60 días de pausa. Máximo 150 por corrida para no mandar a toda la base de golpe al prenderla. Se cancela si entre tanto crea su cuenta o compra.
- **Reglas que se aplican igual que a todos los mails:** nunca a quien se dio de baja; quien nunca aceptó mails sí recibe (decisión de Juan); sin tope de mails por persona.
- **Variables nuevas** para los mails: `{{curso_nombre}}`, `{{clase_actual}}`, `{{link_curso}}` (con su ayuda y vista previa de ejemplo).
- **Mails:** los 6 mails nuevos viven en Marketing → Mails, en borrador con texto de ejemplo; hay que escribirlos y publicarlos antes de prender cada automatización.
- **Métricas (sin reordenarla):** widget nuevo **«Mails automáticos que salieron»** (personas distintas por mail), en «¿Siguen activos?» y disponible en «Agregar widget».
- **Duración desde Bunny:** al guardar una clase con video de Bunny que no tiene duración, el servidor se la pregunta a Bunny y la completa. Botón **«Leer duraciones de Bunny»** en el editor de clases de cada curso, que muestra la duración total. Necesita `BUNNY_API_KEY` en Vercel (y `BUNNY_API_KEY_<biblioteca>` para otra biblioteca).
- **Lo que sigue sin hacer:** «Quiénes pararon en esta parte», el widget «Camino de un curso gratis» (con el paso de login) y el informe para Claude (proyecto aparte, solo Métricas).

## 12. Segunda tanda (30/10/2026)

- **Automatizaciones sumadas** (migración 0107, apagadas de fábrica, mails en borrador): bienvenida a la cuenta, llegó a un candado (cuenta con una clase bloqueada de una ruta o subruta, sin compra) y después de comprar (ruta o subruta; la cohorte conserva su flujo propio).
- **Métricas (sin reordenarla):** «Dónde paran» muestra la duración de cada clase y quiénes se quedaron en cada una, con «Escribirles»; el camino de cada curso gratis suma los pasos de «Lo próximo».
- **Informe para Claude:** botón en Métricas (copiar o bajar `.md`), lo más completo posible, sin datos personales.
- **Sigue sin construir:** el chatbot de DM de Instagram, el tope de mails con excepciones (Juan lo pidió para más adelante) y medir cuándo una persona que creó su cuenta se vincula a la visita que la trajo.

## 13. Estado al 30/10/2026 (cierre del día)

Juan corrió las migraciones 0106 y 0107 y redactó la mayoría de los mails. **Faltan los de las rutas** («Llegó a un candado» y «Después de comprar»). Esos dos mails son hoy uno solo para todas las rutas y subrutas: si Juan los quiere distintos según la ruta, hay que sumar una variable `{{ruta_nombre}}` (y el nombre al dato del envío) o un mail por ruta.
