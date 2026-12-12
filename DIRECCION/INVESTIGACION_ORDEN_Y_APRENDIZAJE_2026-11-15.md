---
tipo: plan
area: direccion
estado: propuesta
actualizado: 2026-11-15
---
# Orden del repo, búsquedas y aprendizaje automático (investigación del 2026-11-15)

**Pedido de Juan (15/11/2026), tres cosas:**
1. Las **transcripciones de clases** (`.md`) se respaldan, quitando **solo los nombres de alumnos** (sirven para sacar temáticas y consultas de alumnos). Las **notas de Gemini** también: revisar si ya están todas pasadas a `.md`. *Dejarlo anotado para otra sesión.*
2. **Volver a ordenar todo el repo** para que Claude encuentre mejor las cosas: investigar qué se necesita para mejorar las búsquedas y las reglas.
3. **Retroalimentación:** que Claude **aprenda anotando solo** lo que sale de las transcripciones nuevas, sin depender de que Juan se acuerde de pedirlo en cada sesión («guardá esta transcripción para mejorar el próximo guion»).

> **Nada de esto está construido.** Este documento junta lo encontrado y lo que se propone. Las reglas nuevas las aprueba Juan antes de escribirse (`REGLAS_DEL_CEREBRO.md` §3). Para retomar: leer este archivo y las «Decisiones» del final.

---

## 1. Lo que se encontró hoy (verificado)

### El repo
- 492 archivos `.md` en el repo (sin contar las skills de Remotion). **187 tienen cabecera** (`tipo/area/estado/actualizado`) y **107 tienen `estado`**.
  | Zona | `.md` | con cabecera |
  |---|---|---|
  | TECNOLOGIA/APPS | 110 | 22 |
  | MOTOR/datos | 89 | 83 |
  | TECNOLOGIA/ARCHIVO | 73 | **0** |
  | MARKETING/EDITOR_IA | 64 | **4** |
  | MOTOR/biblioteca | 36 | 36 |
  | MOTOR/canon | 21 | 18 |
  | METRICAS | 19 | **0** |
  | DIRECCION | 8 | 3 |
  | MARKETING/REMOTION_STUDIO | 7 | **0** |
- `CLAUDE.md` muy largos (más de 15 KB): `MOTOR/CLAUDE.md` (20 KB), `EDITOR_IA/editor` (20), `EDITOR_IA/mastil` (18), la web (17), `EDITOR_IA/edicion` (17), `EDITOR_IA/video` (16). Claude los carga enteros al tocar esa carpeta.
- **Raíz con restos:** `05_EDITOR_IA/` y `06_EDICION/` (nombres viejos, casi vacíos), `RESPALDO_2026-11-13.zip` (563 MB), `MAPA.html`, `desktop.ini`.
- **`INDICE.md`** se escribió a mano el 8/11; dice que «la próxima la genera un script» y ese script **no existe**. `PROYECTOS.md` tiene 67 líneas.

### El cerebro que ya existe (se aprovecha, no se rehace)
`CEREBRO.md` (entrada) · `REGLAS_DEL_CEREBRO.md` (4 pisos, ritual de empezar y cerrar sesión) · `PLAN_CEREBRO_DE_CONTENIDO.md` (brechas G1–G18) · `METRICAS/SISTEMA_QUE_APRENDE.md` · comandos `/contenido`, `/aprender`, `/aprenderdemi` (en `.claude/commands/`). Es la versión **v0, sin probar de punta a punta**. Sus brechas «A» (G1–G4: probarlo, publicar con código de pieza, pasar el CSV, confirmar tarjetas) **dependen del hábito de Juan**.

### Por qué hoy depende de la memoria de Juan
- **No hay ningún automatismo:** no existe `.claude/settings.json` en el repo y la configuración global no tiene *hooks*. Todo lo que se hace «al empezar» o «al cerrar» una sesión ocurre solo si Juan lo pide.
- Los comandos de EDITOR_IA (`/video`, `/reels-curso`) viven en `MARKETING/EDITOR_IA/.claude/commands/`: **solo existen si Claude se abre en esa carpeta**. Los de la raíz (`/contenido`, `/aprender`…) solo si se abre en la raíz.
- **La memoria automática de Claude** (17 archivos: reglas y preferencias de Juan) está en `C:\Users\dell\.claude\projects\…\memory`, **fuera del repo**: si se pierde la PC, se pierde.

### Transcripciones (353 `.md` en `MOTOR/datos/transcripciones/`)
- `gemini/` (335): **323 ya tienen «[alumno]»** en lugar del nombre; **12 no** (revisar). Tienen cabecera (`tipo`, `fuente`, `id`, `fecha`, `estado: borrador`).
- `videos-2026-11/` (18): 13 crudas, 4 subtítulos, 1 LEEME. Son las transcripciones de los videos de clase.
- **Nombres que aparecen en el texto:** «Walter» en 27 archivos y «Marco» en 4 (a revisar si son alumnos); «Guardiola», «Escobedo» y «Cristilli» en 0. Los nombres también están en **nombres de archivo y carpetas** de otras zonas (`reels/trabajo/…`, `CRUDOS/`, `video/planes/`).
- Hoy están **fuera de git** (líneas en el `.gitignore` de la raíz y en el de `MOTOR/`).
- **Comprobado:** la búsqueda de Claude (Grep) **sí encuentra** archivos aunque estén en `.gitignore` cuando se le indica la carpeta. *A comprobar:* buscando en todo el repo sin indicar carpeta.
- **Notas de Gemini** (`MOTOR/datos/importados/notas-gemini/`, ~5 MB, fuera de git): sin revisar si todas están pasadas a `.md`.

---

## 2. Pendiente A — transcripciones y notas de Gemini (para otra sesión)
1. **Sacar solo los nombres de alumnos** de los 353 `.md` (texto, nombres de archivo y cabeceras). Reemplazo uniforme, por ejemplo `[alumno]`. Para no escribir los nombres a mano, hace falta una **lista de nombres que viva solo en la PC** (por ejemplo en `SOPORTE/` o `ADMIN/`, fuera de git); la saca Juan o se arma desde las cohortes.
2. Revisar **a ojo una muestra** después del reemplazo (apodos, nombres de pila sueltos, nombres de familiares).
3. Recién entonces: sacar `datos/transcripciones/` del `.gitignore` (**dos** archivos: el de la raíz y `MOTOR/.gitignore`) y respaldarlas.
4. **Notas de Gemini:** revisar que cada una tenga su `.md`; las que falten, convertirlas (regla de MOTOR: toda fuente termina en `.md`/`.json`/`.py`).
5. Después de esto, las transcripciones pasan a ser **fuente de temáticas y de consultas de alumnos** (ver §4).

---

## 3. Qué se necesita para que Claude encuentre mejor las cosas (propuestas)
| # | Qué | Para qué |
|---|---|---|
| S1 | **Cabecera estándar** en todo `.md` importante: `tipo`, `area`, `estado` (`vigente`/`histórico`/`borrador`), `actualizado`, `tags`. Empezar por METRICAS (0 de 19), EDITOR_IA (4 de 64), REMOTION_STUDIO y TECNOLOGIA/ARCHIVO (0 de 73). | Claude filtra por estado y fecha en vez de abrir todo |
| S2 | **Marcar lo viejo como `histórico`** (ARCHIVO, planes superados), sin mover ni borrar. | Saber qué **no** leer |
| S3 | **`INDICE.md` generado por un script** (una línea por carpeta, sacada de su ficha) + chequeo de rutas rotas y de que cada proyecto tenga `ESTADO.md` (ya previsto en `REGLAS_DEL_CEREBRO.md` §8.4). | Un índice que no se desactualiza |
| S4 | **Achicar los `CLAUDE.md` de más de 10 KB** (los seis de arriba): mapa + reglas en menos de ~150 líneas y el detalle a `docs/` con enlace. | Menos contexto gastado, reglas más claras |
| S5 | **Índice de transcripciones** (`INDICE_TRANSCRIPCIONES.md` o `.json`): por archivo, fecha, tipo (clase, vivo, 1 a 1), curso/módulo, **temas** y **preguntas de alumnos** (sin nombres). | Buscar temáticas sin abrir 353 archivos |
| S6 | **Limpiar la raíz:** decidir qué hacer con `05_EDITOR_IA/`, `06_EDICION/`, `RESPALDO_2026-11-13.zip`, `MAPA.html`. | Menos ruido |
| S7 | **Un dato, un lugar:** reglas repetidas → un enlace (ya es regla). Revisar duplicados entre los `CLAUDE.md`. | Menos contradicciones |
| S8 | **Nombres estables:** fecha `AAAA-MM-DD`, sin espacios en carpetas nuevas (ya es regla); listar las excepciones. | Encontrar por nombre |

---

## 4. Aprendizaje automático sin depender de la memoria de Juan (diseño propuesto)
**Principio (ya escrito en el plan del cerebro):** Claude no recuerda entre sesiones; **lo que sabe es lo que queda escrito**. Para que mejore sin que Juan se acuerde, hay que **hacer automático el paso de escribir**. Lo que se propone:

| # | Pieza | Qué hace | Quién la dispara |
|---|---|---|---|
| P1 | **Bandeja de entrada única** (por ejemplo `MOTOR/datos/transcripciones/_entrada/`) | Todo material nuevo (clase, vivo, nota de Gemini) cae ahí. Juan solo deja el archivo (o el script de Whisper lo deja solo). | Juan, una vez |
| P2 | **Procesador local** (script de Python, sin Claude) | Anonimiza con la lista de nombres de la PC, agrega la cabecera, lo mueve a su carpeta, actualiza el índice (S5) y escribe `pendientes_de_aprender.md`. Usa lo que ya existe: `reels/scripts/transcribir.py` (Whisper), `guion/voz/analizar_voz.py` y `analizar_temas.py`. | Automático |
| P3 | **Hooks de Claude Code** en `.claude/settings.json` del repo | **Al abrir la sesión:** mostrar qué hay en la bandeja y los pendientes de `memory.md`. **Al terminar una respuesta:** si hay material sin procesar o se cambiaron archivos sin actualizar `ESTADO.md`/bitácora/`memory.md`, que Claude lo haga antes de cerrar (el ritual de cierre, solo). Opcional: si Juan menciona «transcripción», «clase» o «vivo», recordar la bandeja. | Claude Code, solo |
| P4 | **Un comando único de aprendizaje** (ampliar `/aprender` o uno nuevo) | Lee la bandeja y hace los tres ciclos: (a) voz y estilo (`/aprenderdemi` + `analizar_voz.py`), (b) **temáticas y dudas de alumnos** → `TEMAS_Y_DUDAS.md` y `APRENDIZAJES.md` («Ideas de contenido»), (c) ideas para el próximo guion. Todo entra como **`propuesta`** y Juan confirma en Obsidian. | Hook o Juan |
| P5 | **Tarea programada de Windows** | Corre el procesador (P2) cada noche o cada semana: transcribe los videos nuevos de `CRUDOS` y deja la bandeja lista. No necesita Claude abierto. | El sistema |
| P6 | **Respaldo de la memoria de Claude** | Copiar los 17 archivos de memoria al repo (por ejemplo `DIRECCION/memoria_claude/`) cada tanto, o enlazarla. | Hook o tarea |

**Reglas nuevas que se proponen (las aprueba Juan; en tabla):**
| # | Regla propuesta |
|---|---|
| R1 | Todo material nuevo entra por la bandeja; al abrir una sesión Claude lo procesa **sin preguntar** y avisa en 3 líneas lo que encontró. |
| R2 | Al cerrar una sesión, Claude **siempre** actualiza `ESTADO.md`, bitácora y `memory.md` (hoy es «si Juan lo pide»). |
| R3 | Toda transcripción se **anonimiza antes** de entrar al repo. |
| R4 | Lo que Claude aprende queda en estado `propuesta`; solo Juan lo pasa a `confirmada` (ya vigente en `/aprenderdemi`). |

---

## 5. Lo que NO resuelve (para no esperar de más)
- **Claude no aprende solo:** mejora si el ciclo se cierra (material → bandeja → procesado → tarjeta propuesta → **Juan confirma**). La confirmación sigue siendo suya.
- **Lo de las métricas** (publicar con código de pieza, pasar el CSV, G2/G3) sigue siendo un hábito de Juan mientras Meta no permita leer los datos solo.
- **Los hooks solo corren si Claude Code se abre en esta carpeta** (`ABRIR_CLAUDE.bat`). Los comandos de EDITOR_IA solo existen abriendo Claude en su carpeta.
- **Un hook que obliga a seguir trabajando puede entrar en bucle:** hay que ponerle un tope y probarlo.

---

## 6. Qué está confirmado y qué hay que comprobar
**Confirmado hoy:** los conteos de `.md`, de cabeceras y de transcripciones; que no hay hooks ni `settings.json` en el repo; que los `CLAUDE.md` son largos; que la búsqueda encuentra archivos ignorados por git cuando se indica la carpeta; que la memoria automática está fuera del repo.
**A comprobar antes de construir:** qué eventos de hooks admite exactamente la versión de Claude Code de Juan y cómo se ven en pantalla; el comportamiento del hook de cierre sin bucles; si la tarea programada de Windows puede correr Whisper sin ventana en esta PC (sin placa de video); si la búsqueda en todo el repo sin indicar carpeta encuentra lo ignorado; cuántos nombres sueltos quedan en las transcripciones después del reemplazo.

---

## 7. Orden sugerido (cada fase con OK de Juan)
| Fase | Qué | «Listo» cuando… |
|---|---|---|
| 0 | Decidir lo de §8 y limpiar la raíz (S6) | Juan respondió |
| 1 | **Pendiente A** (§2): anonimizar, revisar y respaldar transcripciones; revisar notas de Gemini | están en el repo, sin nombres |
| 2 | S1–S5: cabeceras, marcar histórico, índices, achicar `CLAUDE.md` | Claude encuentra por `estado` y por índice |
| 3 | P1–P2: bandeja y procesador | un video nuevo sale transcrito, anonimizado e indexado solo |
| 4 | P3: hooks (primero el de abrir sesión; después el de cierre) | probado sin bucles |
| 5 | P4–P5: comando único y tarea programada | el aprendizaje de una clase nueva queda propuesto sin pedirlo |
| 6 | P6: respaldo de la memoria de Claude | la memoria está en el repo |

## 8. Decisiones que necesito de Juan
1. **Lista de nombres de alumnos:** ¿la armás vos, o la armo desde `SOPORTE/` (sin salir de la PC)?
2. **Bandeja de entrada:** ¿en `MOTOR/datos/transcripciones/_entrada/` o en otro lugar que te resulte cómodo?
3. **Aprender solo:** ¿te sirve que Claude procese lo que haya en la bandeja **al abrir cada sesión sin preguntar** (R1) y que cierre siempre la sesión actualizando los archivos (R2)?
4. **Raíz:** `05_EDITOR_IA`, `06_EDICION`, `RESPALDO_2026-11-13.zip` (563 MB), `MAPA.html`: ¿qué se borra y qué se queda?
5. **Dónde se abre Claude** de ahora en más: ¿siempre en la raíz del repo (para que los hooks y los comandos de la raíz anden) o a veces en `EDITOR_IA`?
6. **Tarea programada:** ¿transcribir de noche los videos nuevos de `CRUDOS` te sirve, o preferís hacerlo a pedido?
