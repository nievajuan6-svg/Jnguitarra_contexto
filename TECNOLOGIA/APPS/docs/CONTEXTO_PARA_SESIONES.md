# Contexto para sesiones nuevas (personas y LLMs)

Léelo **antes de tocar nada** y después abrí `LEEME.md` (el índice de toda la documentación). Escrito el 13/10/2026; si algo de acá no coincide con el repo, **gana el repo**: corregí este documento.

## 1. Quién y qué
- **Juan Nieva**, profesor de guitarra (escuela de guitarra, jnguitarra.com). Idioma de trabajo: **español rioplatense** (voseo). Quiere aprender el oficio de programar: explicale las cosas paso a paso, sin dar nada por sabido, y dejá todo por escrito.
- **Este repo (`APPS`)**: taller y respaldo de sus apps de música. La web es otro repo (`JNGUITARRA_V2`). **Visión:** una *super app* integrada con muchas funciones, armada de a poco; primero para uso propio, después compartida si resulta buena.
- Mapa del escritorio completo: `../../../CLAUDE.md` (carpeta madre `ESCUELA DE GUITARRA/`, no está en ningún repo).

## 2. Lo primero que tenés que saber
1. **QUINT no se toca por ahora** (la app más delicada: su código fuente original se perdió, solo existe el build y una versión recuperada editable). No lo edites, no lo muevas, no le agregues archivos.
2. **Nada se inventa.** Datos que el lector no vio (estilo, tonalidad…) quedan vacíos y en rojo; lo dudoso se marca `?`; un acorde que `teoria.js` no reconoce no se «arregla» en silencio.
3. **Propuesta antes de mover o borrar.** Juan pidió ver el plan antes de renombrar carpetas, de tocar la base (Supabase) o de publicar. Ningún `--aplicar` ni cambio en la base sin que él lo confirme.
4. **No renombrar** apps, `_comun/`, `MOTOR_TEORIA/` ni `GENERADOR_CONTENIDO/` (los `app.json` y los documentos las nombran).
5. **Commits:** Juan los hace a mano. Las sesiones previas hicieron commits solo cuando él lo pidió. Si no lo pidió, dejá el trabajo sin commitear (el panel lo muestra como «N sin commit»).
6. **Nunca leer ni mostrar** `.env*` ni `ADMIN/` (claves). Tampoco abrir videos ni PDF grandes: trabajar con nombre y metadatos (la excepción fueron las páginas sueltas del libro de folclore, que Juan dio para este proyecto).

## 3. Mapa rápido del repo
```
APPS/
├─ index.html · catalogo.json · servidor-apps.mjs · INICIAR_APPS.bat   panel + bitácora + servidor local (4200)
├─ publicar-en-web.mjs · PUBLICAR_EN_WEB.md · _publicacion/            llevar una app a la web (siempre vista previa primero)
├─ QUINT/ MACHETE_MODAL/ BOMBO/ DIAGRAMAS_MASTIL/ HOJAS_ARREGLOS/     las 5 apps (cada una con CLAUDE.md, ESTADO.md y app.json)
├─ _comun/                  núcleo compartido (teoría, mástil, escalas, ayuda guiada, base visual)
├─ MOTOR_TEORIA/            teoría (md + data/) · datos/ · herramientas/ (lector-partituras, importador-ocr, verificacion-quint) · docs/
├─ GENERADOR_CONTENIDO/     panel de contenido de la escuela (3210)
├─ ideas/                   bocetos, tests sueltos, tonnetz-plano, metrónomo circular
├─ estandares/              checklist, definición de terminado, plantillas y tres verificadores (.mjs)
├─ .claude/skills/          7 skills de revisión (triage, seguridad, accesibilidad, rendimiento, datos, PWA, producción)
└─ docs/                    este índice, decisiones (ADR), informes de revisión, planes, historia
```
Lo movido y renombrado el 13/10/2026: `RENOMBRES.md`. Marca de Git antes del orden: `antes-del-orden`.

## 4. El sistema de partituras (lo más reciente y lo más trabajado)
Objetivo de Juan: meter un PDF de partituras en una carpeta y obtener SVG hermosos y editables; que los temas de folclore (y después los 1.410 de jazz) lleguen a Machete Modal con ritornelos, casillas, `%` y posición de acordes.

Cadena: **PDF → `extraer.py`** (llama a `claude -p` con Haiku, una página por vez, con esquema JSON fijo) → **JSON por página** (`salida/<libro>/json/`) → **revisor** (`editor/`, puerto 4300: original y SVG lado a lado, edición de acordes, posiciones, ritornelos, casillas, secciones; estados pendiente → en revisión → aprobada → revisada) → **`exportar.mjs`** (solo revisados → `datos/repertorio/temas-folklore-v2.json`) → **`servidor-apps.mjs`** los mezcla con los de jazz → **Machete Modal** (`hoja.js` + `dibujo.js` entienden `tema.estructura`).

Decisiones (ADR-002): Haiku como lector (~US$ 0,0045 por página); el cifrado real es la fuente de verdad y el `%` es notación (el cifrado del compás con `%` guarda el acorde que repite); a Machete solo pasan los revisados; jazz y folclore se mezclan en el buscador; se cita al autor y se toman solo los acordes del autor original.
Formato: `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`. Guía de uso para quien recién empieza: `MOTOR_TEORIA/herramientas/lector-partituras/TUTORIAL_PASO_A_PASO.md`.

Cosas que aprendimos probándolo:
- **El lector es no determinista:** la misma página dio en una corrida un `%` como compás repetido y en otra como texto en `marks`. Por eso existe el revisor. El prompt ya dice que el `%` nunca va en `marks`; no se re-comprobó.
- **Una pestaña vieja del revisor puede pisar datos:** al cerrar o recargar guarda lo que tiene en memoria. Antes de restaurar archivos de `salida/`, cerrá el servidor y las pestañas del revisor.
- El primer guardado de una página copia lo que escribió el modelo a `json/_original/` (sirve para medir al lector).
- Los campos que el modelo no escribe y pone el revisor: `chord_pos`, `grid`, `section` por compás y `key` por tema.

## 5. Convenciones de trabajo
- **Código y comentarios en español; los comentarios explican el porqué.** Un archivo, una responsabilidad. Núcleo puro (sin pantalla ni disco) + capa fina (ver `aprender_oficio.md`).
- **Nombres nuevos:** minúsculas con guiones, sin espacios ni tildes; fechas `AAAA-MM-DD`; nada de «copia» o «final2» (para eso está Git).
- **Cada carpeta de código** lleva `CLAUDE.md` (qué es / dónde vive y qué se publica / qué NO tocar / cómo probar) y `ESTADO.md` (etapa, perfil, próximo paso; plantilla en `estandares/plantillas/`). Sumar algo al panel: una entrada en `catalogo.json` (no hay que tocar el HTML).
- **Aditivo y versionado:** agregar campos opcionales y subir `formato_version`, no romper lo existente. Antes de cambiar algo que anda, **comparar contra la versión anterior** (así se comprobó `hoja.js` en los 1.410 temas).
- **Simulación antes de escribir** (`exportar.mjs` sin `--escribir`, `publicar-en-web.mjs` sin `--aplicar`).
- **Lo que no se puede regenerar se versiona** (JSON del revisor, notas, bitácora); imágenes, SVG y `.venv` no.
- **Convención de estado:** en los planes, `[Verificado]` = comprobado en archivos o con un comando; `[Propuesta]` = criterio sin probar; `[Pendiente]` = decide Juan. Lo no verificable se dice.
- Perfiles para el checklist (`estandares/checklist-profesional.md`): **pública** o **interna**. Varias apps están en Beta; el checklist lo corre el LLM con las skills y deja informes en `docs/revisiones/`.

## 6. Verificar antes de dar algo por hecho
```
node estandares/verificar-repo.mjs --guardar foto.json    # antes de mover o cambiar algo
node estandares/verificar-repo.mjs --comparar foto.json   # después: tiene que dar «Todo bien»
node estandares/verificar-docs.mjs                        # las rutas de los documentos existen
node publicar-en-web.mjs                                  # vista previa: no debe aparecer nada inesperado
```
El panel (`http://localhost:4200`, pestaña Bitácora) muestra los commits y lo que está sin guardar.

## 7. Trampas del entorno (Windows 11)
- **Terminal:** PowerShell para el usuario; la herramienta Bash es Git Bash. En Git Bash, un *heredoc* con comillas simples dentro suele romperse: escribí los scripts a un archivo y ejecutalo. En PowerShell, un `.bat` de la carpeta actual se llama `.\archivo.bat`.
- **Finales de línea:** Python en Windows escribe `\r\n`; usá `open(..., newline='')` para no cambiar los archivos. Git avisa «LF will be replaced by CRLF»: es inofensivo.
- **Rutas con espacios** (`ESCUELA DE GUITARRA`): siempre entre comillas.
- **Renombrar una carpeta puede fallar** («Permission denied») si algo la tiene abierta (el IDE, una vista previa): mover los archivos de a uno funciona.
- **Los servidores locales quedan corriendo** si no se apagan: puertos 4200 (apps), 4300 (revisor), 8765 (importador), 3210 (panel), 4299 (verificador). `netstat -ano | findstr :4300` y `taskkill /PID <n> /F`.
- Node ≥ 22 sin dependencias; Python 3.14 con `pymupdf` en `MOTOR_TEORIA/.venv`.
- Para probar con datos de mentira, armá carpetas **fuera del repo** (la carpeta temporal de la sesión), no en `salida/`.

## 8. Qué sigue
Ver `PROXIMOS_PASOS.md` (estado por sistema, orden recomendado y pendientes de Juan). Resumen: guardar en Git y subir al respaldo; leer y revisar el libro de folclore por tandas; pruebas automáticas del núcleo; unificar el dibujo (revisor ↔ Machete); correr las revisiones; recién después, publicar a la web y pensar la base de datos.

## 9. Cuando termines una sesión
1. Actualizá `PROXIMOS_PASOS.md` (estado y siguiente paso) y el `ESTADO.md` de lo que tocaste; si hubo una decisión, un ADR en `decisiones/`.
2. Si moviste o renombraste algo: `RENOMBRES.md`, y corré los verificadores de §6.
3. Si agregaste algo al panel: `catalogo.json` y `node estandares/generar-inventario.mjs`.
4. Dejá dicho qué quedó sin commitear.
