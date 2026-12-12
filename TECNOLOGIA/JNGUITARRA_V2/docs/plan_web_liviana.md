# Plan: web liviana + trabajo en la PC (13/11/2026)

**Estado (13/11/2026): EN PAUSA hasta la primera venta** (decisión de Juan: foco único en vender «algo»; lo hecho hasta hoy —Google Analytics, medición propia apagada, subrutas, Tablero, escalera apagada— queda; lo que falta no se arma todavía). Además, Vercel Hobby no permite uso comercial: ver `docs/evaluacion_hosting.md`; con un plan que lo permita y CPU holgada, buena parte de este plan deja de ser urgente. Borrador para que Juan elija y corrija. **No hay código escrito de esto** (lo único construido es Google Analytics, sin publicar: `docs/bitacora.md` 13/11). Lo escrito acá son notas, no decisiones; las marcas son **[Juan dijo]** (13/11), **[verificado]** (leí el código), **[comprobar]** (sin verificar) y **[opinión]** (mía).

Contexto: `docs/plan_bajar_cpu_vercel.md` (posibilidades), `docs/guia_google_analytics.md` (Google Analytics).

## 0. La idea en una frase
**[Juan dijo]** La web queda liviana: solo lo que necesita sesión, pago o tiempo real (login, pagos, comunidad como red social, reproductor con acceso, gestión de personas). Todo lo que sea trabajo de Juan (armar cursos, calendario, kanban, métricas, análisis) pasa a su PC, y se sube a mano con un botón **Sincronizar**. Está bien que sea manual al principio y que algo se rompa.

## 1. Qué decidió Juan el 13/11/2026 (resumen)
- **Calendario:** el editor sigue en la web con un botón **Sincronizar**; además, una versión local con servidor propio que **guarda en su PC** (por si se cierra o sigue otro día) y después se sube con Sincronizar. *(Ver pregunta A de §6: hay dos lecturas posibles.)*
- **Servidor local:** sí. **Carpeta:** ~~`TECNOLOGIA/CALENDARIO_LOCAL/`~~ → el 16/11/2026 se eliminó y pasó a `MARKETING/EDITOR_IA/publicar` (Calendario de EDITOR_IA).
- **Kanban («Hoy», Tareas, Sprint):** no lo usa más en la web. Lo arma en la PC, simple, sin Sprint y sin datos sincronizados con la web (ayuda mental). Pidió sugerencia sobre qué controles de usuarios conviene dejar (§4).
- **Plataforma de trabajo en la PC:** idea grande, anotada en `DIRECCION/IDEAS_A_FUTURO.md`. Por ahora lo básico.
- **Cursos:** la idea es armarlos en la PC (ids de Bunny incluidos) y subirlos con Sincronizar.
- **Métricas:** lo mínimo y liviano; refresco cada 24 h está bien. Se quiere ver «cómo viene hoy» (usuarios que entraron, mensajes de la comunidad). El resto, en Google Analytics.
- **Comunidad:** los mensajes tienen que ser **instantáneos** (es una red social).
- **Cohortes:** la que está en marcha sigue. Las futuras se cierran para que no se muestren; hay que decidir entre ocultar la landing o mostrar un botón **AVISARME** (lista de espera).
- **Subrutas:** se borra `/subruta/[id]` (ya están armadas como módulos).

## 2. Orden propuesto (opinión; Juan lo cambia)
| # | Etapa | Quién | Riesgo | Ahorro estimado de CPU |
|---|---|---|---|---|
| 1 | **Publicar Google Analytics** (variable en Vercel, desactivar «cambios de página del historial», push, probar en «Tiempo real») | Juan | Bajo | — (prepara la 2) |
| 2 | **Apagar el sistema propio de medición:** `/api/medir`, `Rastreador`/`enviarUso`, Vercel Analytics. Borrar `/subruta/[id]` y `/comprar/subruta/[id]`. | Claude: **hecho el 13/11, falta el push de Juan** (la medición propia y el Informe para Claude están apagados; subrutas borradas) | Bajo | Alto |
| 3 | **Panel mínimo de métricas** (§3), cacheado 24 h | Claude | Bajo | Bajo, es solo para Juan |
| 4 | **Cohortes futuras cerradas** + «AVISARME» (§5) | Claude + Juan | Medio (toca la venta) | Bajo |
| 5 | **Calendario:** botón Sincronizar + calendario local con servidor (§7) | Claude | Medio | Alto (la comunidad y Google dejan de consultar la base) |
| 6 | **Kanban fuera de la web** → primera pieza de la plataforma de la PC (§8) | Claude | Bajo | Bajo |
| 7 | **Chat instantáneo y liviano** (§9) | Claude, diseño de seguridad primero | **Alto** (acceso a mensajes) | Medio |
| 8 | **Armar cursos en la PC** + Sincronizar (§10) | Claude | Alto | A comprobar, probablemente bajo |
| 9 | **Marketing desde la PC** (§10 bis): opción 1 o 2 según elija Juan | Claude | Medio | Bajo (lo usa solo Juan) |
| 10 | **Limpieza final: la «Escalera de valor»** y el código que sobra (§10 ter). **Pedido de Juan: al final, no hacerla antes** | Claude, con OK | Medio (hay que cuidar los Recorridos) | Bajo; es orden y menos código |
| — | Cambios chicos de la web: `revalidate` en 60 s → al guardar, y limitar la recarga al volver a la pestaña (`plan_bajar_cpu_vercel.md` §C y §D) | Claude | Bajo | Medio |

**[opinión]** Las etapas 2 y 5 son las que más bajan CPU. Armar cursos en la PC (8) ordena el trabajo de Juan, pero el gasto grande de Vercel es la lectura de muchos visitantes, no que Juan edite: conviene dejarla para el final.

## 3. Métricas mínimas (etapa 3)
**Qué es «candidato»:** un número que podría mostrarse. Propuesta para elegir, todos de la propia base, excluyendo las cuentas de Juan (`docs/reglas/metricas.md`):
| Número | Frescura | [comprobar] |
|---|---|---|
| Cuentas nuevas (hoy, 7 y 30 días) | 24 h | tabla `profiles` o similar |
| Mails confirmados / contactos nuevos | 24 h | origen de la tabla |
| Membresías activas y nuevas | 24 h | `subscriptions` |
| Pagos aprobados del período | 24 h | webhook de pagos |
| Mensajes de la comunidad por día | 24 h | `comunidad_mensajes` |
| Personas que entraron hoy | 24 h | si existe «último ingreso» por cuenta |
| **Usuarios conectados ahora** (opcional) | instantáneo | Supabase Realtime «Presence», **cada conexión cuenta contra el límite del plan de Supabase** (a comprobar cuánto) |

- **Cómo:** una consulta que cuenta en la base (no trae filas), guardada en caché por 24 h, con un botón «Actualizar» para Juan. Una sola pantalla, sin widgets configurables. El panel viejo (`PantallaMetricas`, Lienzo, EdTech) queda sin uso; se borra después de estar seguros.
- **Lo demás** (visitas, de dónde llegan, qué clic, embudo) se ve en **Google Analytics**; los informes de Meta y YouTube, importados a mano en la PC (§8).
- **El cruce visita → mail → cuenta se pierde.** Alternativa más adelante: pasar el ID de usuario a Google (a comprobar privacidad).

## 4. Qué se queda en la web y qué se va (sugerencia)
**[verificado]** Hoy el panel admin tiene: actividad, alumnos, calendario, cohortes, configuración, contactos, contenido, ideas, individuales, kanban, legales, marketing, mensajes, métricas, personas y semana.

**Se queda en la web [opinión]**: lo que necesita sesión, pago o a los alumnos.
- **Personas:** buscar, ver membresía y vencimiento, dar o quitar acceso a mano, reabrir accesos.
- **Mensajes y contactos** de los alumnos (responder).
- **Moderación de la comunidad:** canales, mensajes, avisos.
- **Anuncios** y mensajes al panel.
- **Cohorte en marcha:** inscriptos y lista de espera.
- **Una tarjeta «Para atender hoy»** (idea mía, no pedida): mensajes sin responder, pagos por confirmar, membresías por vencer, personas nuevas. Un solo bloque, cacheado, con botón «Actualizar». **Es lo único del kanban que tiene sentido dejar en la web**, porque depende de datos de la web.

**Se va a la PC [Juan dijo / opinión]:** calendario (editor y copia), kanban y notas, ideas, semana, redactar mails y contenido en borrador, armado de cursos, métricas importadas.

**Ocurrencias para una web más liviana (no pedidas, a evaluar):**
- Estructura de cursos y rutas en caché con etiqueta, que se renueva solo al sincronizar.
- Descargas con enlaces firmados directos a Storage, sin pasar por una función (a comprobar cómo están hoy).
- Pasar a archivos estáticos lo que cambia poco: temas del Machete (`/api/temas`), menú de cursos.
- Contadores de la comunidad (campanita, globos): que vengan del mismo pedido de la pantalla, no uno aparte.
- Un tope de tamaño a lo que suben los alumnos (fotos, videos de Desafíos).

## 5. Cohortes futuras: cerrar sin mostrarlas
- **[verificado]** Una cohorte tiene estado `abierta`, `cerrada` o `finalizada`; cada landing muestra «la cohorte abierta más cercana» de su producto. Las landings de EGC, Ritmos y Club del Rasgueo ya incluyen el componente de **lista de espera** (`ListaEsperaCohorte`), y el admin tiene el panel de espera (`PanelEsperaCohorte`).
- **[verificado 13/11/2026, leyendo el código]** Qué pasa hoy cuando no hay cohorte abierta (`estado = 'abierta'`) o no queda cupo:
  - **Ritmos Folclóricos:** ya cambia solo. El botón principal pasa a «Avisame del próximo grupo» y lleva a la lista de espera (`accionPrincipal` en `SeccionesRitmosFolk.tsx`).
  - **EGC:** a medias. El renglón del hero dice «Pronto abrimos el próximo grupo · anotate en la lista de espera», pero el botón del hero («Ver precios e inscribirme»), la tarjeta de precios y la barra fija «Inscribirme» siguen llevando a `/cursos/egc/inscripcion`, que responde «La inscripción no está abierta» y ofrece WhatsApp (un callejón sin salida). El formulario de lista de espera está siempre abajo.
  - **Cómo se «cierra» una cohorte futura:** poniéndola en estado `cerrada` en el admin de cohortes; la landing lo lee sola (se actualiza cada minuto). No hace falta código para cerrar, sí para que EGC cambie sus botones a «AVISARME», igual que Ritmos.
  - **Propuesta pendiente de OK de Juan:** que EGC haga lo mismo que Ritmos, reutilizando el texto que ya existe («Avisame del próximo grupo»). Los textos de venta se aprueban en tabla (regla de `CLAUDE.md`).
- **[comprobar]** Que el mail de aviso a la lista de espera siga funcionando cuando se abra la próxima cohorte (hoy los mails automáticos están sin configurar).
- **Opciones (Juan elige):**
  | Opción | Qué ve el visitante |
  |---|---|
  | A. Landing con «AVISARME» (lista de espera) | La página sigue, el botón de pago desaparece y se pide el mail |
  | B. Landing oculta | `/cursos/egc` no existe (404) o redirige a Membresía |
  | C. Mezcla: la landing sigue con «AVISARME» y se saca de la home | Solo quien llega por un enlace directo la ve |
- **[opinión]** A o C sirven para medir interés sin vender. B pierde las visitas que llegan por enlaces antiguos de redes.

## 6. Preguntas abiertas que cambian el plan
- **A. Calendario, dos lecturas.** Juan escribió «dejá el editor en la web, con botón Sincronizar, que persista en mi PC por las dudas…» y también «calendario local con el servidor». O sea:
  1. **Lectura 1:** el editor de la web sigue siendo donde se edita, y la PC solo guarda una copia de seguridad que se va actualizando.
  2. **Lectura 2:** se edita en la herramienta local (guarda en la PC); la web recibe lo que se sincroniza, y el editor de la web queda de respaldo.
  - **Hay que elegir una sola fuente por vez**: si se edita en los dos lados, Sincronizar pisa lo del otro.
- **B. Calendario de la comunidad.** Con un archivo estático no se puede mostrar a cada persona solo sus cohortes. Propuesta: la comunidad ve un calendario general (clases abiertas, vivos); las clases de una cohorte se ven en el panel de esa cohorte (pocas personas, desde la base). Sin notas, sin alumnos y sin clases 1 a 1, como hoy.
- **C. «Qué incluye Sincronizar».** Un archivo con todo lo del calendario que debe ver la web (sin datos privados).
- **D. Quién es la fuente de los cursos** (§10).

## 7. Calendario: Sincronizar y calendario local (etapa 5) — **HECHO el 13/11/2026**: calendario en la PC (primero `CALENDARIO_LOCAL/`, desde el 16/11/2026 dentro de EDITOR_IA → Calendario), la web solo con el de la comunidad + «Importar»; ver `bitacora.md`
**Hoy [verificado]:** el editor vive en `/admin/calendario` (14 archivos, ~2.100 líneas de React, más ~1.100 de reglas y ~1.600 de acceso a datos). Datos en `calendario_eventos`, `calendario_ajustes`, `calendario_bandeja`, `calendario_categorias` y `calendario_enlace`. La comunidad lo lee en `/comunidad/calendario` consultando la base en cada visita y Google lo lee por `/api/calendario/<token>.ics` con `no-store`.

**Diseño propuesto [opinión], en dos pedazos:**
1. **Pedazo web (chico):** un botón **«Sincronizar»** en el admin del calendario que arma un **archivo ya listo** (`calendario.json` y el `.ics`) solo con lo público y lo guarda en un lugar que sirve archivos sin ejecutar código (Supabase Storage). La comunidad y Google leen ese archivo directo: cero CPU de función en cada visita. Se ejecuta **solo cuando Juan toca el botón**.
2. **Pedazo PC (grande):** `TECNOLOGIA/CALENDARIO_LOCAL/`, un servidor local (node, como `APPS/servidor-apps.mjs`) que sirve una página con el mismo editor (semana, mes, bandeja, ficha) y **guarda todo en un archivo en la PC** (un JSON, con copia diaria por si se corrompe). Una pantalla `Exportar` genera el archivo para subir.
- **Cómo llega el archivo a la web sin poner una clave en la PC [opinión]:** en el admin web, un botón «Importar calendario» donde Juan sube el archivo con su sesión de admin. Un paso manual, pero la PC no guarda ninguna clave de la web. Más adelante, si hace falta, un token que solo permita publicar el calendario.
- **Regla en conflicto:** `docs/reglas/servidores.md` §3 regla 3 (las claves de producción no existen en la máquina de nadie). El camino «subir el archivo desde el admin» la respeta.
- **[comprobar]** Lo que hoy depende del calendario y habría que reconectar o retirar: la ventana «Hoy», agendar desde idea o misión (`BotonesFicha`, `AgendaDesdeFicha`), asistencia de cohorte, «Publicar en la comunidad», Vivos y el cron `recordatorios-cohorte`.
- **Puerto sugerido:** 4400 (ya se usan 4200, 4300, 3210 y 8765).

## 8. Kanban y la «plataforma de trabajo» en la PC (etapa 6) — **Tablero SACADO de la web el 13/11/2026**
- **Hecho:** el Tablero (kanban, Hoy, Sprint, Campañas, Ideas de contenido) se quitó de la web y se desenchufó todo lo que colgaba de él; `/admin` abre Métricas. Copia del front, solo para mirar: `_ARCHIVO/MARKETING_TABLERO_RESPALDO/`. Sin respaldo de datos (Juan: usó poco). Tablas sin tocar. Detalle en `bitacora.md`.
- **Idea de Juan (13/11/2026, NO se construye todavía):** un kanban semanal compacto y mejor encaminado, armado con Claude a partir de archivos `.md`, de las métricas propias y de las APIs de Meta y Google Analytics, con enlaces a Canva y similares; para campañas. Opinión: por la regla «PC primero» conviene que viva en la PC, no en Vercel.
- **Las ideas de contenido** Juan las trabaja directo con Claude en el Editor IA (por eso salieron del Tablero).

## 9. Chat de la comunidad instantáneo y liviano (etapa 7)
- **[Juan dijo]** Tiene que ser instantáneo: es una red social.
- **Hoy [verificado]:** los mensajes se envían por una acción de servidor (`acciones/comunidad.ts`) y se leen con la clave de servicio (`datos/comunidadMensajes.ts`). En `ChatCanal.tsx`, al volver a la pestaña o al enviar, se hace `router.refresh()`, que **vuelve a armar la página entera en Vercel**. En el código no hay Supabase Realtime.
- **Idea [opinión]:** que los mensajes nuevos **lleguen solos por Supabase Realtime** (conexión directa navegador ↔ Supabase, sin pasar por Vercel) y se agreguen a la lista sin recargar la página. Resultado: instantáneo y sin `router.refresh()`.
- **Lo delicado [comprobar]:** para que cada persona reciba solo lo suyo, las tablas de la comunidad necesitan reglas de acceso (RLS). **[verificado]** en `0048_comunidad_nucleo.sql` las tablas tienen RLS activada y no vi políticas de lectura en ese archivo (puede haberlas en otra migración). Es zona de acceso: diseño aparte, con pruebas y OK de Juan, y tocar una regla mal puede dejar a alguien leyendo canales privados.
- **Límite [comprobar]:** Supabase tiene un tope de conexiones simultáneas de Realtime según el plan.
- **Escritura:** puede seguir por la acción de servidor (una ejecución corta por mensaje). Mover también el envío al navegador es posible pero exige RLS de escritura.

## 10. Armar cursos en la PC y sincronizar (etapa 8, la más grande)
- **Hoy [verificado]:** el editor de cursos de la web tiene 22 archivos (`componentesmapa/editor2/`, con `CargaMasivaBunny`), y los ids de Bunny se leen y escriben en `datos/mapa/contenidoAdmin*.ts`. No leí el modelo de tablas.
- **Idea [Juan dijo]:** armar rutas, módulos, clases y ids de Bunny en la PC y subirlos con Sincronizar.
- **[opinión]** Es el trabajo más grande y el menos urgente: la CPU que gasta Juan editando es poca comparada con la de los alumnos leyendo. Lo que sí gana: orden, trabajar sin conexión y poder versionar el contenido. **Riesgo:** dos lugares con el mismo contenido que se desfasan; la clave es que **la PC sea la fuente** y Sincronizar **reemplace** lo de la web (con vista previa de las diferencias y un respaldo antes de cada sincronización).
- **Antes de decidir:** leer el modelo de datos de rutas, módulos y clases, y qué más cuelga de ellos (progreso, accesos, compras).

## 10 bis. Marketing desde la PC (pregunta de Juan, 13/11/2026)
**Respuesta corta:** sí, la mayor parte del trabajo de Marketing se puede hacer en la PC. Lo que **no** puede salir de la web es lo que reacciona a personas y a eventos reales (enviar, dar de baja, registrar un alta). Notas: son ideas, no decisiones; nada está construido.

**[verificado]** El Marketing de la web tiene ~30 pantallas en `componentesmapa/admin/marketing/` (redactor, plantillas, listas, destinatarios, historial, automatizaciones, links para redes, cuestionarios, mensajes al panel, exportar respuestas) y trabaja con las tablas `contactos`, `plantillas_mail`, `envios_programados`, `envios_mail*`, `mails_enviados`, `mails_clics`, `mails_eventos`, `lista_espera_cohorte`, `automatizaciones_estado`. Los mails salen de Resend (`datos/resend.ts`), por un cron diario (`/api/cron/envios`) y una ruta que recibe de Resend los rebotes y spam (`/api/webhooks/resend`).

| Qué | ¿Dónde? | Por qué |
|---|---|---|
| Redactar y diseñar mails, plantillas, asuntos, vista previa | **PC** | Es escritura de Juan; no necesita datos en vivo. Las reglas de armado (`dominio/marketing/`: formato, HTML de mail, plantillas, segmentos) son código puro, sin internet ni base: se pueden reutilizar tal cual en una herramienta local **[comprobar]** |
| Planificar campañas, calendario de publicaciones, copy de landings y de redes | **PC** | Es trabajo de organización (se cruza con `EDITOR_IA` y el calendario local) |
| **Links para redes con `utm`** (`LinksParaRedes`) | **PC** | Es solo armar enlaces con parámetros; no necesita la base |
| Analizar resultados (aperturas, clics, altas, ventas) | **PC** | Con archivos exportados y Google Analytics; sin consultas en vivo |
| Definir cuestionarios, mensajes al panel, textos de bienvenida | **PC (borrador)** → se suben | Se escriben local; el alumno los ve en la web |
| **Enviar los mails** y el motor de automatizaciones | **Web** | Mira qué hizo cada persona (retomó un curso, terminó, no entró) y respeta consentimiento, bajas y exclusiones |
| **Rebotes, spam y bajas** (`/api/webhooks/resend`, `/api/baja`) | **Web** | Resend avisa a esa dirección pública; no se puede recibir en una PC apagada |
| **Altas y lista de espera** (formularios públicos), contactos, consentimiento | **Web** | Es la fuente de verdad de las personas |
| Mensajes que ve el alumno en su panel / comunidad | **Web** | Se muestran dentro de la web con sesión |
| Publicar en Instagram, Facebook, YouTube, TikTok | **PC** | Ya es el rumbo de `EDITOR_IA` y de `_ARCHIVO/MARKETING_publicadorgithub` (idea del 11/11), siempre con el OK de Juan |

**Tres maneras de trabajarlo (Juan elige):**
| Opción | Cómo funciona | Qué gana | Qué riesgo tiene |
|---|---|---|---|
| **1. Mínima** | El Marketing de la web queda como está. Solo se mudan a la PC los links con `utm` y los borradores | Cero trabajo nuevo | La web sigue cargando las ~30 pantallas, pero solo Juan las usa: el ahorro de CPU es bajo **[opinión]** |
| **2. Híbrida (recomendada [opinión])** | La PC arma el **paquete de campaña** (textos, asuntos, plantillas, a quién va) y se sube con «Sincronizar» (importar en el admin web). El envío lo sigue haciendo la web con su cron diario | El trabajo pesado y la complejidad salen de la web; se conservan consentimiento, bajas y registro | Hay que construir la importación en el admin y decidir qué pasa si el mismo mail se edita en los dos lados |
| **3. Todo en la PC** | La PC manda los mails directo por Resend; la web solo recibe los avisos de rebote | La web queda casi sin Marketing | Exige guardar la clave de Resend en la PC (choca con `servidores.md` §3); hay que exportar los contactos y **las bajas** antes de cada envío (si se desactualiza, se le escribe a quien se dio de baja); se pierde el vínculo envío ↔ registro y las automatizaciones por comportamiento. **No la recomiendo al principio** |

- **Los mails automáticos** (retomar un curso, terminar un curso gratis, bienvenida) siguen en la web en cualquiera de las opciones, y por ahora están sin configurar (decisión de Juan, 13/11/2026).
- **Datos de personas en la PC:** si se exportan contactos o respuestas, el archivo tiene datos personales (Ley 25.326): fuera de GitHub, en una carpeta con respaldo propio, y los modelos gratuitos de IA no deben recibirlos (regla de `IDEAS_A_FUTURO.md`, Mini-Juan).
- **[comprobar]** Los límites de envío del plan de Resend (diarios y mensuales), para saber cuántos mails entran por día con el cron actual.

## 10 ter. Limpieza final: retirar la «Escalera de valor» (pedido de Juan, 13/11/2026)
**Pedido:** la escalera de valor nunca se usó; se hizo «para ver algunas cosas». Hay que retirarla de todos lados (cohortes, Configuración, Métricas) porque es mucho código que no se usa. **Hacerla al final, con OK de Juan.** **Hoy no se tocó nada.**

**Lo que se conserva [Juan dijo]:** los **Recorridos con las ofertas a los alumnos** (qué se le ofrece a cada persona al terminar un curso o un video). Juan los va ajustando y probablemente los arme en la PC y los suba, igual que cursos y calendario (se suma a la etapa 8 del plan).

**Relevamiento (solo lectura, 13/11/2026) [verificado por búsqueda en el código, no probado]:**
| Dónde | Qué hay | Qué hacer |
|---|---|---|
| Base de datos | tabla `escalera_items` (migración `0080_escalera_de_valor.sql`); la `0079` solo la nombra en un comentario de `ventas.producto` | Sacar el uso; **borrar la tabla es un paso aparte de Juan en el SQL**, reversible mientras no se borre |
| Cohortes y Configuración | `editor/SeccionEscalera.tsx`, usada en `admin/cohorte/PanelDatos.tsx` (cohortes), `admin/configuracion/SeccionProductos.tsx` (Productos), `editor/TarjetaCurso.tsx`, `EditorRegalo.tsx`, `EditorLibro.tsx` | Sacar la sección de cada pantalla |
| Datos y acciones | `datos/edtech/escalera.ts`, `acciones/edtechEscalera.ts`, `datos/sprint/senales.ts` | Borrar o sacar la parte de escalera |
| Reglas | `dominio/analitica/escalera.ts` y su test | Borrar |
| Métricas EdTech | `admin/metricas/edtech/VistaEscalera.tsx`, `VistaPasos.tsx`, `VistaParan.tsx`, `PantallaEdtech.tsx`, `widgets/graficos/GraficoPasos.tsx`, `widgets/CuerpoWidget.tsx`, `editor2/MetricasAtajo.tsx`, `dominio/analitica/catalogo.ts` y `seccionesMetricas.ts` | Ya está pausada la pantalla de Métricas: se saca la escalera y se evalúa borrar **todo** el código muerto de EdTech junto |
| Otros | `dominio/ventas/cobroManual.ts` (solo comentarios: cobros a mano **se conservan**), `dominio/sistema/estado.ts` (lista de migraciones conocidas), docs viejas | Ajustar comentarios y la lista |

**⚠ Cuidado, dependencia que se puede romper:** `datos/mapa/siguientePasoAdmin.ts` (el editor de los **Recorridos**, que se conserva) lee `escalera_items` para armar el filtro «Ruta» (la temática de cada curso o producto). Si se saca la escalera, hay que **reemplazar ese filtro** (por ejemplo con la ruta a la que pertenece el curso) o quitarlo, o el editor de Recorridos se rompe.

**Pasos propuestos [opinión]:**
1. Leer cómo usa el editor de Recorridos esa temática y decidir con Juan el reemplazo.
2. Sacar la escalera de las pantallas (cohortes, Productos, curso, regalo, libro) y de Métricas.
3. Borrar el código sin uso (reglas, datos, acciones, tests) y ajustar `estado.ts`.
4. `typecheck`, pruebas y `build`.
5. Aparte, con OK de Juan: migración nueva que borra `escalera_items` (Juan la corre; antes, respaldo).
6. Documentar en la bitácora y sacar la escalera de `pendientes.md` y de los planes (`plan_escalera_cursos.md`, que ya era un plan de contenido de cursos gratis, distinto del código de escalera de Métricas).

## 11. Pasos de Juan, ya mismo
1. Google Analytics: desactivar «Cambios de página del historial», cargar `NEXT_PUBLIC_GA_ID` en Vercel, push, probar en «Tiempo real».
2. Responder las preguntas de §6 y elegir la opción de §5.
3. Avisar cuando el último informe de Métricas ya esté guardado y confirmar que Google ya recibe datos: ahí Claude propone apagar el sistema propio de medición (etapa 2).
