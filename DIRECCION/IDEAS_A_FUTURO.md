# Ideas a futuro (anotadas, sin construir)

Ideas que Juan quiere tener a mano para más adelante. **No son tareas:** se retoman solo cuando él lo pida. Cada una dice qué es, por qué sirve y qué haría falta.

## Libro nuevo + Machete Modal + curso: un sistema simbiótico para arreglar cualquier canción (2026-11-26) ★ idea de Juan, NO construido
- **Qué:** vender un **libro nuevo**, distinto del actual, basado en el libro que ya existe y en Machete Modal. Un libro **genérico, transversal a todas las canciones**, que enseñe un sistema para **arreglar (rearmar) cualquier canción**. Empezar por **folclore** y después abrir a todas las que hoy están en Machete Modal.
- **App en paralelo:** Machete Modal trabaja **junto al libro** (el libro explica el sistema, la app lo aplica a cada canción).
- **Curso:** basado en el libro y en la **cohorte EGC**.
- **Meta:** un sistema **simbiótico** (libro + app + curso) con **seguimiento** y **adaptable a cada usuario**.
- **Se apoya en:** el libro actual (`TRABAJO/MI_LIBRO`), Machete Modal (`TECNOLOGIA/APPS`), el motor (`MOTOR/`) y la cohorte (`SOPORTE/`).
- **Sin decidir todavía:** cómo se hace el seguimiento (qué se mide y dónde queda), cómo se adapta a cada usuario, y si el libro actual sigue vendiéndose aparte.
- **Para vender el año que viene (idea de Juan):** «entender la guitarra arreglando canciones, CUALQUIER canción», para cualquier persona; el libro es la entrada y de ahí a Machete Modal, la membresía y las cohortes.
- **Cuidados (charla 2026-11-26):**
  - «Cualquier canción» es promesa grande: empezar prometiendo folclore y abrir cuando la prueba lo respalde.
  - Seguimiento y adaptación son lo más caro: el año que viene la adaptación puede ser humana (devoluciones en cohorte y membresía); la app registra lo mínimo (qué canciones arregló cada uno).
  - No va delante de la primera venta de «ALGO»; sí sirve ya como relato de marketing.
  - **Prueba barata antes de escribir el libro:** 3 canciones de folclore con 5-10 alumnos de la cohorte usando Machete Modal + explicaciones; ver qué sirve y qué falta; quedan testimonios.
- **Escalera de valor (charla 2026-11-26, sin precios):**
  - 0 Atraer (gratis): reels/Stories con la promesa «entendé la guitarra arreglando cualquier canción».
  - 1 Probar (gratis): Machete Modal limitado (3 canciones), vivo gratis, PDF gratis.
  - 2 Entrar (pago chico): libro nuevo, el único escalón que se vende solo.
  - 3 Practicar (recurrente): membresía = apps completas + vivos.
  - 4 Acompañar (premium): cohorte EGC + curso basado en el libro + seguimiento.
  - Recorrido: reel → app gratis → arregla una canción → quiere entender (libro) → quiere seguir (membresía) → quiere corrección (cohorte). El escalón 1 necesita un límite claro, si no nadie pasa al 2 o 3.
- **Escalón 1 con cuentas gratuitas de la web (idea, 2026-11-26):** ofrecer a las cuentas gratuitas Machete Modal con 3 canciones de folclore; el resto con membresía.
- **Comunidad y puntajes dentro de la app (idea de Juan, 2026-11-26, para desarrollar el año que viene):**
  - **Compartir arreglo con la comunidad** desde la app.
  - **Lista visible de canciones** ya cargadas.
  - **Puntajes de usuario** que suman por cursos vistos, mensajes en la comunidad, arreglos hechos y otras actividades a definir.
  - Algo que **gestione la membresía** (el puntaje y el seguimiento ayudan a eso).
  - **No se construye nada todavía:** primero se testean reels e Historias para ver si el flujo «arreglar cualquier canción» llama la atención.
  - **A verificar antes de construir:** derechos de autor de las canciones y arreglos compartidos (SADAIC y autores de folclore); que los puntajes premien hacer y no solo participar; que la comunidad y la web de hoy puedan guardar los puntos sin gastar CPU de Vercel.
- **Arreglo automático por niveles desde el motor (idea de Juan, 2026-11-26) — PENDIENTE, buena idea:**
  - El motor tiene una **batería de acordes y recursos** y, con parámetros que Juan define, **arma un arreglo casi hecho** sobre la canción, por cálculo.
  - **Niveles:** intermedio = solo tríadas y sus inversiones; avanzado = acordes drop 2 / drop 3, quitando ciertas notas. Más niveles a definir.
  - **Fuente:** el libro de Ted Greene (pasar a JSON, con diagramas en código). Plan ya escrito: `MOTOR/docs/PLAN_BIBLIOTECA_ACORDES_TED_GREENE.md`.
  - **Decisión de Juan:** pasar el libro de Ted Greene **completo** a código; el criterio («qué usar y cuándo») es de Juan. Juan entiende que el libro se distribuye gratis en la web, que los acordes son como la teoría (transversales) y que alcanza con decir «basado en ese libro».
  - **A verificar antes de vender con eso:** la **licencia** de donde se distribuye gratis (gratis para leer no siempre es libre para reutilizar en un producto de pago); hacerlo con acordes, nombres y estructura, **sin copiar el texto** del libro; lo que se calcula (inversiones, drop 2/3, omit) sale del motor por fórmula. Un mail a quien administra su obra lo aclara.
- **Web como sistema de venta (idea de Juan, 2026-11-26, cercano):**
  - Las puertas de entrada de la web casi no reciben clics: Juan las va a cambiar y dejar **solo la entrada Membresía**.
  - **Index** convertido en un sistema de ventas, junto con la **hoja de Membresía** y la **hoja del Libro**.
  - **Paddle** configurado (Juan quizás lo arma el 2026-11-27) para vender el **libro solo en su web** y la oferta **LIBRO + 1 año de membresía como «socio fundador»** (o **LIBRO + 3 meses**, a decidir). Juan la prefiere barata antes que tener gente en la web sin pagar.
  - **Antes de cobrar:** resolver dónde vive la web (Vercel Hobby es no comercial) y la consulta a Paddle sobre libro y membresía como acceso a plataforma → `memory.md` (líneas [WEB]).
  - **Hosting (2026-11-26):** Juan paga TiendUp USD 9/mes por el libro; pagar **Vercel Pro (USD 20/mes)** le conviene. Cuando Paddle venda el libro en la web, TiendUp se puede cancelar (no antes de probar un cobro real). Detalle: `TECNOLOGIA/JNGUITARRA_V2/docs/evaluacion_hosting.md`.
  - **Modelo de referencia: Tus Clases de Guitarra (investigación 2026-11-27)** `tusclasesdeguitarra.com`: **pago único por un período, sin renovación automática** (ej. «4 años por el precio de 1»), tarjeta, Mercado Pago o PayPal «según país», garantía de 7 días, acceso que se puede activar a nombre de otra persona. Es el más parecido a lo que Juan quiere y la web ya funciona así (Mercado Pago, pago único). No encontré el precio, si hay vivos, ni quién figura como vendedor (falta leer su «Condiciones de Contratación»).
  - **Otras escuelas parecidas:** GuitarLions (Stripe, euros/dólares), Guitarsimple (Hotmart, dólares), Guitarra Sin Límites (Thinkific, 29 €/mes o 228 €/año), Clases Guitarra Online (Teachable, 29 €/mes, vivo semanal por Zoom), Guitarraviva (25 €/mes), Spanish Guitar Academy (15 €/mes). Ninguna usa Paddle ni plataformas que se encargan de impuestos; casi todas están en Europa y usan Stripe. La mayoría ofrece prueba o garantía de 7 a 15 días.
  - **Libro:** entregarlo como PDF dentro de la membresía (descargable o por mail); así deja de hacer falta una plataforma de impuestos solo para vender el libro afuera.
  - **Pendiente: cobrar afuera.** Opciones: PayPal (a verificar si se puede incrustar en la web con cuenta argentina y cómo quedan los impuestos, consultar al contador), Paddle/Dodo/Creem (preguntar si pagan a Argentina y si aceptan membresía de plataforma), o flujo manual con PayPal. Alternativas comparadas en esta misma conversación; nota de arranque en la memoria de Claude (`proyecto-paddle-arranque`).
  - **DECISIÓN de Juan (2026-11-27): no apurar Paddle ni sobreingenierizar hasta las primeras 20-30 membresías.** Hasta entonces: Mercado Pago como hoy; afuera, PayPal a mano (formulario con mail + número de transacción y botón «Habilitar acceso» en el admin); libro como PDF dentro de la membresía; lo único «en regla» que hace falta es Vercel Pro al empezar a cobrar de verdad, contador (Factura E), textos legales y garantía revisados, y respaldo de la base. Revisar automatizar (Paddle, Dodo, Creem o PayPal con webhook) cuando se llegue a ese número o el trabajo manual pese.
  - **Cuidados:** el cupo y la fecha de «socio fundador» tienen que ser reales; dejar claro el precio de renovación al terminar el año.
- **Apps en paralelo (2026-11-26):** afinar **Machete Modal**, **hoja de arreglos** y **diagramas de mástil** para que trabajen juntas. Un usuario dijo que trabaja los arreglos con **dos ventanas abiertas** (señal real de uso). Posible **mega app** con los mismos elementos. Sin decidir si es una sola app o apps sincronizadas; todo lo musical sale del motor.

## Planilla de audición en Python + extractor de cifrados con machete modal (2026-11-08) ★ a retomar en una sesión fresca
- **Qué:** dibujar «mapas de audición» de una obra desde datos (inspirado en Aguilar); unir el extractor de cifrados con el machete modal y su SVG, empezando por folklore; y usar la biblioteca como fuente para escribir libros, clases, cursos, carruseles y publicaciones, y para alimentar al avatar y las apps.
- **Detalle y cómo arrancar:** `../TECNOLOGIA/APPS/ideas/planilla-audicion-y-extractor-machete/IDEA.md`

## Plataforma de trabajo en la PC: el panel de mando de Juan (2026-11-13) ★ idea de Juan, por ahora solo lo básico
- **Qué:** una aplicación grande **en este repositorio, corriendo en la PC de Juan**, que sea su lugar de trabajo: un **kanban** simple (notas y cosas por hacer, solo como ayuda mental, sin Sprint) y **botones** que llevan a cada parte: **Métricas**, **EDITOR WEB** (EDITOR_IA), **APPS**, calendario, etc. Funciona **en paralelo** a la web, no es una copia de la web.
- **Por qué:** que la web (Vercel) quede liviana y solo haga de red social y gestión de personas conectadas; todo el trabajo de Juan se hace en su PC y se sube a mano con un botón **Sincronizar** cuando hace falta. No importa que al principio sea manual.
- **De dónde saca los datos:** archivos que Juan descarga a mano (Google Analytics, las APIs de Meta y YouTube, lo que se pueda exportar de la web) y los carga en la plataforma. Sin conexión en vivo con la web.
- **Primeras piezas (ya conversadas):** el **calendario local** (hoy dentro de EDITOR_IA → Calendario; la carpeta `TECNOLOGIA/CALENDARIO_LOCAL/` se eliminó el 16/11/2026) y un **kanban simple**; después, métricas importadas y armado de cursos.
- **Se ata con:** los MCP locales y Mini-Juan (más abajo), que podrían ser sus «manos» y su cara.
- **Plan y orden de etapas:** `../TECNOLOGIA/JNGUITARRA_V2/docs/plan_web_liviana.md` (§7 calendario, §8 kanban y plataforma).
- **Todavía no se construye nada de esto:** falta definir la tecnología (como `APPS/servidor-apps.mjs`, un servidor local en node con páginas HTML) y qué se migra primero.

## MCP locales en la PC: la empresa como un conjunto de herramientas (2026-11-08) ★ prioridad de Juan
- **Qué:** programas chicos (servidores MCP) que corren **en la PC de Juan** y le dan a Claude herramientas concretas sobre la empresa: métricas, conocimiento, contenido, campañas. Claude las llama cuando hacen falta; lo que no está en la lista, Claude no lo puede tocar.
- **Por qué:** trabajar más automatizado sin perder el control. Juan quiere **entender qué pasa en cada momento**: cada herramienta tiene nombre, descripción y qué devuelve, a la vista.
- **Ejemplos de herramientas:**
  - **Métricas:** `informe(dias)`, `resultados_por_pieza(campaña)`, `donde_paran(curso)`, `ventas(periodo)`. Reutilizan los cálculos de Métricas de la web, así los números son los mismos del panel.
  - **Conocimiento:** `buscar_concepto("inversiones")` → ficha de la biblioteca, clase y minuto; `dudas_frecuentes(tema)`.
  - **Contenido:** `aprendizajes_confirmados()`, `campañas_activas()`, `voz()`.
  - **Acciones**, más adelante y con cuidado: `guardar_idea(texto)` en el panel.
- **Cómo se construye:**
  - SDK oficial de MCP en Python o TypeScript: cada herramienta es una función con nombre, descripción y parámetros.
  - Se conecta a Claude Code con `claude mcp add …`.
  - Corre local: lo arranca Claude Code cuando lo necesita, y puede leer los archivos de la PC.
- **Reglas:**
  - Empezar **solo con lectura**.
  - Nunca datos personales (cifras y nombres de cursos o campañas, no mails ni alumnos).
  - Excluir las cuentas y mails de prueba.
  - Claves en `.env` local, nunca en el chat.
  - Cada herramienta documentada en el `CLAUDE.md` de su área.
- **Primer paso sugerido:** un MCP de solo lectura con `informe(dias)`, `aprendizajes_confirmados()` y `campañas_activas()`. Así la revisión semanal del sistema que aprende pasa a ser «Claude, ¿cómo vamos?».
- **Ligado al orden de carpetas:** ver `DIRECCION/PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` → «Principio rector: carpetas pensadas para herramientas (MCP locales)».
- Idea anterior relacionada: `METRICAS/IDEA_MCP_ANALITICA.md`.

## Mini-Juan: asistente de escritorio para Juan (2026-11-08) — para jugar, solo para él
- **Qué:** un Juan chiquito, animado y friki-ñoño, siempre abajo a la derecha de la pantalla (doble clic en un ícono y aparece). Juan le habla o le escribe. **Anota cosas** que le dicta (ideas, ganchos, pendientes) y le **contesta con datos de su biblioteca personal**. Es para uso propio, no para alumnos.
- **Cómo se ve:**
  - Ventana sin bordes, fondo transparente, siempre encima.
  - 4 estados en loop: **quieto** (respira, mueve el pie, toma mate), **escuchando** (mano en la oreja), **pensando** (corcheas flotando) y **hablando** (globito de texto, con la boca que sigue el volumen de la voz).
  - Clic en él: chat chiquito. Modo concentración: se duerme.
- **Piezas:**
  - **Ventana:** una página HTML/JS sin build en Electron o pywebview.
  - **Animación:** loops con transparencia (el sistema ya renderiza `.mov` con alfa) o dibujos en capas.
  - **Oído:** Whisper local, ya instalado; se habla manteniendo una tecla (ej. F9).
  - **Voz:** voces de Windows al principio; más adelante, voz clonada (paga) o una voz caricaturesca.
  - **Cerebro:** OpenRouter con un modelo gratis (Juan lo usó en un curso para un clon suyo con su historia musical). Clave en `.env`.
- **Lo que sabe (biblioteca chica para empezar):**
  - `MARKETING/EDITOR_IA/guion/voz/AVATAR.md` (cómo habla).
  - `TRABAJO/APRENDER/APRENDIZAJES.md`.
  - `guion/venta-libro/MAPA_DEL_LIBRO.md`.
  - Un resumen del CANON.
  - `METRICAS/campanas/LANZAMIENTO_ARMONIA.md`.
  - Lo que anota va a un archivo propio (ej. `NOTAS_MINI_JUAN.md`).
- **Ideas de uso:**
  - Guardar ideas al paso.
  - Quizzes de teoría para probar la biblioteca.
  - «¿Qué me falta del lanzamiento?».
  - Ejercicios de práctica con el método P.A.T. / M.M.M. del libro.
- **Más adelante:** conectarle los **MCP locales** (de arriba) como «manos»: métricas, campañas, biblioteca completa.
- **Ya había un plan parecido:** `TECNOLOGIA/APPS/ideas/avatar-profe/plan_de_desarrollo_avatar_profe_de_guitarra.md` (RAG con ChromaDB + OpenRouter + ventana flotante en Python). Sirve de punto de partida; al principio alcanza con la biblioteca chica, sin base vectorial.
- **Cuidados:**
  - Con modelo gratis puede tardar o saturarse (la animación de «pensando» lo disimula).
  - No mandarle datos de alumnos: algunos modelos gratis guardan lo que reciben.
- **Versión 1 (un par de sesiones):** ventana + Juan dibujado con sus 4 estados → chat con OpenRouter y la biblioteca chica → hablarle con F9 (Whisper) y que conteste con voz de Windows.
- **Primer boceto visual (Gemini, 2026-11-08):** `DIRECCION/ideas_a_futuro/mini-juan/minijuanidea.jpg`. Los archivos de cada idea (imágenes, bocetos) van en `DIRECCION/ideas_a_futuro/<idea>/`. Pixel art chibi: camisa azul, guitarra criolla, mate, poncho, ventanas estilo Windows 95.

  ![Mini-Juan, boceto de Gemini](DIRECCION/ideas_a_futuro/mini-juan/minijuanidea.jpg)

  **Qué pose sirve para cada estado:**
  - Quieto: la 1.ª, con la guitarra.
  - Mate: la del mate con burbujitas.
  - Pensando: «…?», con la mano en el mentón.
  - Hablando: «Aha!» y la que señala.
  - Aparecer: la que saluda.
  - Festejar: brazos arriba.
  - Dormido: sentado contra la guitarra.

  **Para llevarlo a animación hace falta:**
  1. **Fondo transparente**, no blanco.
  2. **Mismo tamaño de cuadro** para todos (ej. 128×128) y el personaje **en el mismo lugar**.
  3. **2 a 4 cuadros por estado** para que se mueva (respirar, rasguear, boca abierta y cerrada para hablar), no una sola pose.
  4. **Poses que faltan:** escuchando (mano en la oreja) y dormido con «zzz».
  5. Las filas 3 y 4 casi se repiten.
  6. Revisar si van las de guitarra eléctrica roja («ROCK!», «SOLO!»), según la identidad que quiera Juan.

## Minimejoras tomadas de Lab10 (2026-11-08)
Del análisis de lab10.ai, que vende un programa de IA con retos gratis → diagnóstico → oferta con fecha. **RETO, DIAGNÓSTICO y DESAFÍO pasaron a la lista del lanzamiento** (`METRICAS/campanas/LANZAMIENTO_ARMONIA.md`, bloque F). Quedan para más adelante:
- **«Regalá la membresía» o «invitá a un amigo»:** quien compra invita a otros (en Lab10, los cupos múltiples son un canal de venta). Es código nuevo en la zona de pagos; después del lanzamiento.
- **Profesores o talleres** que usen el material con sus alumnos (el equivalente a «empresas»). Idea lejana.
- **No copiar:** precios altos con promesas grandes, ni fechas viejas en la web (revisar las propias antes de lanzar).

**Material encontrado en `TECNOLOGIA/APPS/ideas/`:**
- `tests-sueltos/test-de-nivel.html`: test de 4 preguntas sin mail, 3 niveles; base para el diagnóstico. Manda a Skool, que ya no existe.
- `tests-sueltos/porque la mayoria se traba.html`: 3 perfiles de alumno (el «Cuenta pendiente» de 50 a 70+, el «Sin tiempo» de 30 a 48, el «Bucle de YouTube» de 18 a 29). Sirven para ganchos y preguntas. **Sus porcentajes (85 %, 78 %, 92 %) no tienen fuente: no usarlos.**
- `avatar-profe/plan_de_desarrollo_avatar_profe_de_guitarra.md`: un plan anterior de avatar profe con OpenRouter, búsqueda en el material propio (RAG) y ventana flotante. **Es la misma idea que Mini-Juan:** retomarlo de ahí.

## n8n como herramienta de automatizaciones (2026-11-08)
- **Qué:** como Zapier (conecta apps con flujos visuales: disparador → pasos → acciones), pero de código abierto. Se instala en un servidor propio, **sin pagar por tarea**, y los datos quedan con Juan. Tiene nodos de IA (Claude), un nodo para cualquier API (Meta, la web) y se puede usar con MCP (a comprobar en la versión).
- **Para qué:** el resumen semanal de métricas (web + Meta) por mail, y avisos del tipo «un reel trajo más de 10 cuentas en un día».
- **Lo que pide:** un lugar donde correr siempre (servidor chico, unos pocos USD por mes, o n8n Cloud pago) y mantenimiento.
- **Cuándo conviene:** cuando haya 2 o 3 automatizaciones claras que necesiten correr solas con la PC apagada. Lo que se hace trabajando con Claude en la PC va mejor con los MCP locales.

## Zapier (referencia, 2026-11-08)
- Ya se usa para unir Tiendup con la web (ventas del libro).
- Su MCP deja que Claude use acciones de apps (Gmail, Sheets, Drive, Calendar) y cobra por tarea.
- **No hace falta por ahora:** lo central (web, métricas, mails, cobro) ya lo hace el sistema propio.

## Ver también
- `TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md`: el sistema que se automejora (fases e ideas por área).
- `DIRECCION/PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md`: el orden de la empresa.

## Tablero semanal armado con Claude (idea de Juan, 13/11/2026) — NO construido
El Tablero de la web se sacó (copia del front en `_ARCHIVO/MARKETING_TABLERO_RESPALDO/`). La idea para el reemplazo: un kanban **semanal**, compacto y mejor encaminado, que se arme con Claude a partir de archivos `.md`, de las métricas propias (el panel de la web baja un `.md` con «Para Claude») y de las APIs de Meta y Google Analytics, con enlaces a Canva y similares, para ayudar a armar campañas. Opinión (no decidido): que viva en la PC, dentro de la «plataforma de trabajo» (ver arriba), y que la web no gaste CPU en esto.

## Panel de publicación con utm automático en EDITOR_IA (idea de Juan, 13/11/2026) — NO construido, a verificar
Un panel en el Editor IA que arme solo el link de cada pieza (campaña + `utm_content`) y publique desde la PC con un botón «Publicar», para medir el recorrido completo de cada publicación sin etiquetar a mano. **A comprobar antes de nada:** que la API de Meta permita publicar reels con su tipo de cuenta y qué permisos pide (en la prueba anterior faltaba el permiso de métricas de Instagram). Ya existe en la web «Marketing → Links para redes» con el campo «Pieza». Publicar siempre con el OK explícito de Juan. Meta se rehace de cero (ver `METRICAS/ESTADO.md`).
