---
tipo: canon
nombre: Notas de aprendizaje de las sesiones
creado: 2026-11-09
actualizado: 2026-11-17
estado: borrador-vivo
responsable: Juan Nieva
etiquetas: [canon, autohackeo, voz, forma-de-trabajo, sesiones-con-llms]
---

# Notas de aprendizaje de las sesiones

> **Para qué sirve.** Un lugar donde queda anotado lo que las sesiones con los LLMs (Claude, Gemini y otros) van aprendiendo de **cómo hablás, cómo decidís y cómo trabajás**. La idea madre: un sistema de **autohackeo**. Cada sesión deja notas, vos las revisás en Obsidian y las ajustás, y lo confirmado se usa para que la próxima sesión ya te conozca mejor.
>
> **Regla de oro (la misma del motor): las máquinas proponen, Juan aprueba.** Todo lo que escribe un LLM acá entra como **propuesta**. Lo que vos confirmás, corregís o descartás es lo que vale. Si algo de acá no te representa, se corrige o se borra; no se discute.

## Cómo se usa

1. **Al cerrar una sesión**, el LLM agrega notas nuevas en «Registro de sesiones» (abajo) y, si corresponde, propone sumarlas a las secciones de arriba. Cada nota lleva **fecha, de dónde sale y qué tan seguro está**.
2. **Vos revisás en Obsidian** y cambiás el **estado** de cada nota: `propuesta` → `confirmada`, `ajustada` o `descartada`. Podés reescribirla con tus palabras.
3. **Al empezar una sesión**, el LLM puede leer las notas `confirmada` y `ajustada` como contexto (no las `propuesta`, que son hipótesis).
4. **Qué no entra:** datos sensibles (claves, ADMIN, plata personal), nombres de alumnos, ni nada que no hayas dicho o hecho en una sesión. Si dudás de si algo tiene que quedar, no queda.

**Estados:** `propuesta` (hipótesis del LLM) · `confirmada` (Juan dijo que sí) · `ajustada` (Juan la reescribió) · `descartada` (no es así; se deja tachada un tiempo para no volver a proponerla).
**Confianza:** `alta` (lo dijiste con esas palabras) · `media` (se ve en varias cosas que hiciste) · `baja` (una sola vez o una interpretación mía).

> **Cómo se llena:** con el comando **`/aprenderdemi`** (todo junto, sin guiones), que al cerrar una sesión propone las notas nuevas en «Registro de sesiones». Ver `.claude/commands/aprenderdemi.md`. **Falta construir:** que el LLM lea las notas `confirmada` y `ajustada` solo al abrir una sesión (hoy hay que pedírselo).

---

## 1. Cómo hablás y qué esperás de cómo te hablan

| Nota | Estado | Confianza | Fuente |
|---|---|---|---|
| Hablás en español rioplatense, con voseo y directo. Preferís respuestas simples, paso a paso: te presentás como profe, no como programador. | propuesta | alta | `CLAUDE.md` raíz («explicarle todo en simple») y toda la sesión del 09/11/2026 |
| Querés que se te explique **cómo se hace y todo lo que se puede hacer** con una herramienta, marcando qué está confirmado y qué hay que comprobar. Aprendés de a poco. | propuesta | alta | `CLAUDE.md` raíz |
| Usás mensajes largos y mensajes cortos mientras se trabaja; los cortos suelen **cambiar el rumbo** y se esperan incorporados en el momento. | propuesta | media | Sesión 09/11/2026 (mensaje del débito automático, del «85», de los mails) |
| Tus textos de venta y tu voz son tuyos: cuando hay un texto tuyo, se usa **exacto**, no se «mejora». | propuesta | alta | «recordá utilizar estos textos exactos» (09/11/2026) |

## 2. Cómo decidís

| Nota | Estado | Confianza | Fuente |
|---|---|---|---|
| Decidís con **números y comparaciones de otros rubros**, no con tus propios precios como referencia. | propuesta | alta | «mis precios no los tomes como referencia, tomá los de otros rubros» (09/11/2026) |
| Querés **testear lo que ve la gente y mejorar**, no acertar a la primera. Una oferta simple te deja medir mejor. | propuesta | alta | «así voy a poder testear mejor qué ve la gente e ir mejorando» (09/11/2026) |
| Valorás el **orden y la simplicidad** por encima de tener muchas opciones. Cuando algo se simplifica, avanzás más rápido. | propuesta | alta | «poder trabajar ordenado, y esto se ve más ordenado que todo lo anterior» (09/11/2026) |
| Dejás los valores **«anclados» pero ajustables**: un valor por defecto razonable que podés cambiar después. | propuesta | media | «ponelo por defecto en la web, que yo lo pueda ajustar, pero por las dudas dejalo todo anclado» |
| Decidís de a una cosa y volvés sobre lo ya decidido solo si aparece un dato nuevo. | propuesta | baja | Sesión 09/11/2026 (interpretación) |

## 3. Qué corregís (y por eso conviene evitar)

| Nota | Estado | Confianza | Fuente |
|---|---|---|---|
| **Mezclar lo probado con lo no probado.** Pago único por Mercado Pago está probado con cohortes; el débito automático no. Hay que distinguirlo siempre. | propuesta | alta | Corrección del 09/11/2026 («¿no lo anotaste?») |
| **Cambiar componentes cuando lo que pediste eran textos.** «Los componentes no los cambies, solo los textos.» | propuesta | alta | Corrección del 09/11/2026 |
| **Agregar cosas que no pediste**, aunque parezcan útiles: se pregunta primero. | propuesta | alta | `CLAUDE.md` raíz («nunca agregar nada que Juan no pidió») |
| **Frases que no te gustan** («Todo / en un solo lugar» se sacó). Si una frase de venta no te suena, se saca sin discutir. | propuesta | media | Sesión 09/11/2026 |
| **Fechas equivocadas** (se había puesto 10/11 cuando era 09/11): conviene verificar la fecha del día. | propuesta | media | Sesión 09/11/2026 |

## 4. Cómo trabajás con las herramientas

| Nota | Estado | Confianza | Fuente |
|---|---|---|---|
| **Cerrás vos el último paso** de lo que toca producción: commit, push y migraciones los hacés a mano. El LLM deja todo listo y te dice qué correr. | propuesta | alta | «ajustá la página web, así luego hago un commit manual y un push» |
| **Antes de abrir ventas, se prueba el cobro real.** Lo crítico (pagos, mails, login) se documenta en la bitácora y se prueba aparte. | propuesta | media | Reglas del proyecto + sesión 09/11/2026 |
| Revisás las pantallas de la web **cuando vos querés**: el LLM pregunta antes de abrir el navegador. | propuesta | alta | `CLAUDE.md` raíz |
| Querés poder **editar vos** lo que se propone (prototipos con botón EDITAR; notas en Obsidian). | propuesta | alta | Regla de prototipos editables y este mismo archivo |
| Acciones en redes (publicar, programar, responder, anuncios) **solo con tu OK explícito, cada vez**. | propuesta | alta | `CLAUDE.md` raíz |

## 5. Hipótesis para confirmar con Juan

> Estas son interpretaciones mías que no sé si son ciertas. Marcá `confirmada` o `descartada`.

- ¿Preferís que se te muestre primero **un prototipo o un borrador** antes de tocar la web real? (Se vio en los prototipos de landing, pero no lo dijiste con esas palabras.)
- ¿Querés que cada sesión termine con un **resumen corto de qué falta probar y qué tenés que correr vos**? (Funcionó bien el 09/11/2026.)
- ¿Te sirve que el LLM **diga con claridad cuando no sabe** algo (por ejemplo, si una pasarela de pago cobra en Argentina) en vez de arriesgar una respuesta?
- ¿Hay temas que **no querés que se anoten** acá (personales, de plata, de otras personas)? Si sí, los listamos como límites.

---

## Registro de sesiones

> Una entrada por sesión, la más nueva arriba. Cada una dice qué se hizo y qué se aprendió de vos (en una o dos líneas por tema). Lo que se repite en varias sesiones sube a las secciones de arriba.

### 2026-11-17 — Vivo «Mano Derecha», mails y tablero
- **Qué se hizo:** la página /vivo y sus mails, el tope de 90 mails por día, el aviso a quienes terminaron un curso gratis, y el tablero que se abre solo desde el servidor local.
- **Qué se aprendió de vos:**
  - Querés que las cosas **anden solas y no estar pendiente**: lo pediste del tablero y de la cola de mails. | `propuesta` · alta | «porque tengo que tocar yo tablero conectado?, no puede venir conectado por defecto y listo?» · «no quiero estar tan pendiente quiero que eso ande solo»
  - Querés **un solo lugar para todo**, en vez de varias cosas por separado. | `propuesta` · media | «porque no se abre todo junto desde un servidor?»
  - **Ordenás por jerarquías** (lo instantáneo primero, la propaganda en cola; cuentas antes que anotados sin cuenta; los más activos primero) y querés que se categorice bien antes de construir. | `propuesta` · alta | «los que son de anuncios o propagandas podrian ponerse en una cola automatica»
  - Frenás el código cuando es mucho y lo **dejás anotado para después**, con prioridad. | `propuesta` · alta | «Por ahora no hace falta, tanto codigo» · «deja anotado el proyecto con prioridad MEDIA»
  - Para cuidar a la gente, el trato es **igual para todos** (mismos mails, con o sin cuenta) y lo que da acceso **no se publica** (el link de Meet solo va por mail). | `propuesta` · alta | «que sean ambiguos con respecto a si tiene cuenta o no» · «no quiero publicar el link de meet en /vivo»
  - Usás los datos para **hablarle a las personas**, no solo para mirarlos: con la lista de quienes terminaron un curso mandaste mails personales. | `propuesta` · media | «buenisimo que pude hacerlo, esta consulta fue muy util»
- **Para pasar a las secciones de arriba (si lo confirmás):** «que ande solo, sin estar pendiente» (sección 2) y «se anota para después lo que es mucho código» (sección 2).

### 2026-11-10 — Web (anuncios y rutas), los dos árboles y el canon vivo
- **Qué se hizo:** el botón Fijar en los anuncios y el acceso a rutas hasta el corte en la web; los dos árboles de fichas (Folclore/LEMPA y Jazz/Berklee) con su visor editable; y el canon vivo (`canon/vivo`, `fuentes`, `archivo`), con la comparación contra tus 335 clases, tus libros y OPI 2.0.
- **Qué se aprendió de vos:**
  - El árbol de fichas no es un dibujo: es **la forma en que Claude tiene que trabajar los archivos** cuando pedís una temática. | `propuesta` · alta | «es una forma de trabajo con claude en los ficheros, se entiende?»
  - **El Juan del presente tiene la última palabra:** si lo que pedís choca con el canon, no manda uno ni otro: se te pregunta. | `propuesta` · alta | «siempre el juan del presente tiene la ultima palabra… se pregunta a juan de la sesión»
  - Cuando una idea no te cierra, la **corregís por el criterio, no por el detalle**: «los pasos no están bien, algunas cosas se estudian transversales». | `propuesta` · alta | Sesión 10/11 (fichas y recategorización de géneros)
  - Usás las referencias de otros **como forma de trabajo, no como contenido**: de OPI te gustó cómo está armado el material («profesional, ordenado y metódico»), y el PAT lo adaptaste a la guitarra. | `propuesta` · alta | «PAT lo saqué de ahí, es mi referencia»
  - Preferís **empezar con algo imperfecto y ajustar** antes que esperar la versión perfecta. | `propuesta` · alta | «siempre se puede volver a ajustar, así que con algo hay que empezar»
  - **Cerrás vos el commit:** pedís el trabajo terminado y commiteás a mano. | `propuesta` · alta | «haz lo que falta para terminarlo sin commit, eso lo hago yo»
- **Notas relacionadas:** [[FILOSOFIA]] · [[REGISTRO_DE_CAMBIOS]] · `../fuentes/OPI_2.0_REFERENCIA.md` · `herramientas/visor-arboles/CLAUDE.md`.
- **Para pasar a las secciones de arriba (si lo confirmás):** «las referencias se usan como forma, no como contenido» (sección 1 o 4) y «empezar imperfecto y ajustar» (sección 2).

### 2026-11-09 — Oferta de la membresía (web JNGUITARRA_V2)
- **Qué se hizo:** una sola membresía en tres accesos (mensual, 3 meses, 1 año), sin Ruta única ni prueba gratis; textos exactos de tu prototipo; contador de lecciones automático; cuentas nuevas sin avisos de corte; mails ajustados; acceso a mano por plazo.
- **Qué se aprendió de vos:**
  - Cambiás de opinión con datos nuevos y lo decís en el momento (mensual solo para Argentina, el «85», los mails).
  - Pedís limpiar lo viejo, no solo sumar lo nuevo («que nada apunte a cobros de rutas»).
  - Te importa que lo nuevo se vea ordenado y se pueda medir.
  - Valorás que se aclaren las dudas: «me aclaré muchas dudas».
- **Notas relacionadas:** [[FILOSOFIA]] · memoria del proyecto (`oferta B de la membresía`, `cómo trabaja Juan en la web`).
- **Para pasar a las secciones de arriba (si lo confirmás):** nada nuevo; todo ya está en las secciones 1 a 4.

---

## Cómo se conecta con el resto

- **Pedagogía y voz:** este archivo es de **forma de trabajo y de hablar**. La voz para guiones sigue en `MARKETING/EDITOR_IA/guion/voz/AVATAR.md`; la forma de enseñar, en el canon vivo ([[FILOSOFIA]], [[NOTACION_Y_NOMBRES]], [[SISTEMAS_PROPIOS]]) y los cambios en [[REGISTRO_DE_CAMBIOS]]. El CANON de junio ([[CANON_pedagogico_Juan_Nieva]]) quedó en `../archivo/` y ya no manda.
- **Obsidian:** la carpeta de la empresa es una bóveda (`ADMIN/` y `SOPORTE/` excluidos). Este archivo se ve y se edita ahí.
- **Git:** `MOTOR/` tiene repo propio **sin remoto**: estas notas no se suben a ningún lado salvo que decidas lo contrario.
- **Privacidad:** son notas sobre vos. Si algún día se sube el repo o se comparte la bóveda, **revisá este archivo antes**.
