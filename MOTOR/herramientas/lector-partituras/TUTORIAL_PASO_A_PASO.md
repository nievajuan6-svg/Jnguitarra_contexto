# Tutorial paso a paso: de un PDF a SVG editables en Machete Modal

Escrito para alguien que recién empieza a programar. No hace falta entender el código: hace falta saber **qué botón apretar y qué tendría que pasar** después de cada paso. Si algo no pasa como dice acá, andá directo a la sección «Si algo falla» (al final).

---

## El recorrido completo, en una mirada

```
PDF del libro                     ┌───────────────────────────────────────────────┐
(carpeta entrada)  ──►  1. LEER  ─►│ Claude mira cada página y escribe un JSON     │
                                   └───────────────────────────────────────────────┘
                                                     │
                                   ┌─────────────────▼─────────────────────────────┐
                                   │ 2. REVISAR: vos comparás la página con el SVG, │
                                   │ corregís y marcás «aprobada»                   │
                                   └─────────────────┬─────────────────────────────┘
                                                     │
                                   ┌─────────────────▼─────────────────────────────┐
                                   │ 3. EXPORTAR: los aprobados pasan al            │
                                   │ paquete que lee Machete Modal                  │
                                   └─────────────────┬─────────────────────────────┘
                                                     │
                                   ┌─────────────────▼─────────────────────────────┐
                                   │ 4. VER en Machete Modal (INICIAR_APPS.bat)     │
                                   └───────────────────────────────────────────────┘
```

Cada paso tiene **un archivo `.bat`**: un acceso directo que se abre con doble clic. No hace falta escribir comandos; pero si querés (o si un `.bat` falla), el **Anexo A** explica la terminal desde cero y trae una tabla con **el código exacto para abrir cada aplicación** del repo.

Todos estos archivos están en la carpeta `MOTOR/herramientas/lector-partituras/`.

---

## Paso 0 — Palabras que vas a ver (2 minutos)

| Palabra | Qué es, en criollo |
|---|---|
| **Terminal** | Una ventana negra donde se escriben órdenes en vez de hacer clic. En VS Code: menú *Terminal → Nueva terminal*. |
| **Ruta** | La dirección de un archivo, como `C:\Users\dell\Desktop\...`. |
| **`.bat`** | Un archivo que guarda varias órdenes para ejecutarlas con doble clic. |
| **`.py`** | Un programa escrito en Python. Se ejecuta con `python archivo.py`. |
| **`.mjs`** | Un programa escrito en JavaScript, se ejecuta con `node archivo.mjs`. |
| **Entorno virtual (`.venv`)** | Una carpeta con Python y las bibliotecas que necesita este proyecto. Está en `MOTOR_TEORIA/.venv`. No se toca. |
| **JSON** | Un archivo de texto con datos ordenados (como una planilla escrita a mano). |
| **Servidor local** | Un programa que corre en tu compu y se abre en el navegador, en una dirección como `http://localhost:4300`. Si cerrás su ventana negra, se apaga. |
| **Commit** | Una foto guardada del proyecto en Git. Si algo sale mal, se vuelve a una foto anterior. |

---

## Paso 1 — Una sola vez: comprobar que todo está instalado

Abrí una terminal en VS Code y escribí estas tres líneas, **una por una** (apretá Enter después de cada una):

```
node --version
claude --version
dir MOTOR_TEORIA\.venv\Scripts\python.exe
```

(La tercera la escribís parado en la carpeta `APPS`. Si la terminal dice otra carpeta, escribí `cd "C:\Users\dell\Desktop\ESCUELA DE GUITARRA\TECNOLOGIA\APPS"` y Enter.)

Qué tendría que pasar:
- `node --version` muestra un número (por ejemplo `v24.18.0`). Si dice «no se reconoce», instalá Node desde https://nodejs.org.
- `claude --version` muestra un número (por ejemplo `2.1.296`). Si dice «no se reconoce», falta Claude Code.
- `dir ...python.exe` muestra el archivo. Si dice «no se encuentra», falta el entorno de Python; mirá la sección «Si algo falla».

**Importante:** Claude Code tiene que tener **la sesión abierta** (haber iniciado sesión con tu cuenta). Si abriste Claude Code en VS Code alguna vez y funciona, está bien.

---

## Paso 2 — Leer el libro con Claude

1. **Probá primero con pocas páginas.** Un libro entero son muchas llamadas; empezá con 5 o 10.
2. Abrí la carpeta `MOTOR_TEORIA\herramientas\lector-partituras` en el Explorador de Windows.
3. Hacé **doble clic en `extraer_libro.bat`**.
   - *Atajo:* también podés **arrastrar el PDF encima del `.bat`**. Así no hace falta copiar el libro a `entrada/` (el libro de folclore pesa 27 MB y no conviene duplicarlo).
   - Si no arrastraste nada, el `.bat` busca los PDF que haya en la carpeta `entrada/`.
4. Aparece una ventana negra que pregunta **«Paginas:»**. Escribí por ejemplo `41-50` y Enter. (Son los números de página **del PDF**, contando desde 1, no los impresos al pie.)
5. Esperá. Cada página tarda unos 30 segundos y se leen **3 a la vez**. Vas a ver líneas así:
   ```
   p.41: 1 tema(s) · 32.2 s · US$ 0.0044
   p.42: 0 tema(s) · 5.8 s · US$ 0.0013
   ```
   - «1 tema(s)» = encontró una partitura. «0 tema(s)» = la página no tiene (es una página de letra, portada, en blanco…). Es normal.
   - `US$ 0.0044` es lo que gastó esa página. Un libro entero de 225 páginas cuesta del orden de 1 dólar.
6. Al terminar dice **«Listo»** y la ventana espera una tecla. Apretá cualquier tecla para cerrarla.

**Qué se creó:** una carpeta `salida\<nombre-del-libro>\` con:
- `paginas\` — una imagen de cada página.
- `json\` — lo que leyó Claude (un archivo por página).
- `svg\` — los SVG ya dibujados.
- `revision.html` — una vista rápida de solo lectura.

**No hace falta repetir:** si volvés a correrlo con las mismas páginas, las que ya están leídas se saltean y no gastan nada.

**Si se acaba el límite de tu plan de Claude:** el programa se frena solo y avisa. Lo leído queda guardado. Esperá a que se reinicie el límite y corré de nuevo: sigue donde quedó.

---

## Paso 3 — Revisar y corregir (el paso importante)

1. Doble clic en **`iniciar_revisor.bat`**. Se abre el navegador en `http://localhost:4300`. **Dejá abierta la ventana negra** mientras trabajás (si la cerrás, la página deja de funcionar).
2. A la izquierda ves la **lista de páginas**. Arriba, los filtros: *Por revisar*, *Aprobadas*, *Sin partitura*, *Todas*.
3. Hacé clic en una página. En el centro ves **la página original** y **el SVG** lado a lado. Comparalos.
4. A la derecha está el panel de edición:
   - **Datos del tema:** los campos en **rojo** son los que Claude no leyó y que **no se inventan** (estilo, tonalidad…). Elegilos vos.
   - **Compás:** hacé clic en un compás del SVG y editá sus acordes, dónde cae cada acorde, ritornelos, casillas (1., 2.), sección, etc.
   - **Compases:** una lista corta para saltar de uno a otro. Los que tienen duda (`?`) salen en rojo.
5. Los cambios **se guardan solos**. Arriba a la derecha dice «Guardado ✓».
6. Cuando un tema está bien, apretá **✓ Aprobar**. El botón solo se habilita si no queda nada en rojo (te dice qué falta). Pasa a la pestaña *Aprobadas* y salta al siguiente.
7. **Solo las aprobadas pasan a Machete Modal.** Si querés cambiar algo de una aprobada, apretá **Reabrir**.

Atajos útiles: `Ctrl+S` guarda, `Ctrl+Z` deshace (fuera de los campos de texto), `Alt+←/→` va al compás anterior/siguiente, `Alt+↑/↓` cambia de página.

Si te equivocás, hay **Deshacer**. Si querés volver a lo que leyó Claude originalmente, está guardado en `json\_original\` (se crea la primera vez que corregís una página).

---

## Paso 4 — Exportar a Machete Modal

1. Doble clic en **`exportar_a_machete.bat`**.
2. Primero muestra una **simulación** (no escribe nada): qué temas entrarían y cuáles no, con el motivo:
   - `✓` entra.
   - `✗` no entra (falta tonalidad, queda una duda, un acorde no se reconoce…). Volvé al revisor y corregilo.
3. Pregunta **«Escribir el paquete? (S/N)»**. Escribí `S` y Enter. Se crea `MOTOR_TEORIA\repertorio\temas-folklore-v2.json`.

## Paso 5 — Verlo en Machete Modal

1. Doble clic en `APPS\INICIAR_APPS.bat`. Se abre `http://localhost:4200`.
2. Abrí **Machete Modal** y escribí el nombre del tema en el buscador. Los temas de folclore aparecen mezclados con los de jazz.

---

## Si querés entender qué pasa por detrás (opcional)

Los `.bat` solo ejecutan estas órdenes. Podés escribirlas vos en la terminal (parado en la carpeta `herramientas/lector-partituras`):

| Para… | Orden | Qué significa |
|---|---|---|
| Leer páginas 41 a 50 | `..\..\.venv\Scripts\python.exe -I extraer.py ..\..\datos\libros\LIB_FOLKLORE_FOLCLOREISHON.pdf --paginas 41-50` | «Usá el Python de este proyecto (`..\..\.venv\Scripts\python.exe`), corré el programa `extraer.py`, con este PDF, solo estas páginas». `-I` aísla Python de cosas raras de la compu. |
| Leer todo lo de `entrada/` | `..\..\.venv\Scripts\python.exe -I extraer.py` | Igual, sin PDF ni páginas: toma todo. |
| Releer páginas ya leídas | agregar `--rehacer` | Las vuelve a pedir a Claude. Gasta de nuevo. |
| Regenerar SVG sin gastar | agregar `--solo-svg` | No llama a Claude; solo redibuja con los JSON. |
| Abrir el revisor | `cd editor` y luego `node servidor.mjs` | `node` ejecuta programas de JavaScript. |
| Simular la exportación | `node exportar.mjs` | Muestra qué entraría. |
| Exportar de verdad | `node exportar.mjs --escribir` | Escribe el paquete. |

Una regla para leer una orden: **el primer pedazo es el programa** (`python`, `node`), **el segundo es el archivo** que se ejecuta, y lo que sigue son **opciones** que empiezan con `--`.

---

## Anexo A — Cómo ejecutar las aplicaciones del repo (la terminal, desde cero)

Casi todo se puede abrir con **doble clic en un `.bat`**. Pero a veces hace falta escribir un código en la **terminal**, por ejemplo cuando un `.bat` no existe o falla y querés ver el mensaje de error. Esta sección te explica cómo, sin dar nada por sabido.

### A.1 Qué es la terminal y cómo se abre
La terminal es una ventana donde en vez de hacer clic **escribís una orden y apretás Enter**. Cada orden se ejecuta **en una carpeta**: la terminal siempre está «parada» en alguna.

**Para abrirla en VS Code:**
1. Menú **Terminal → Nueva terminal** (arriba). Aparece un panel abajo.
2. Mirá la línea donde escribís: muestra en qué carpeta estás, por ejemplo `PS C:\Users\dell\Desktop\ESCUELA DE GUITARRA\TECNOLOGIA\APPS>`. Ahí estás parado.

**Atajo para abrirla ya parada en la carpeta que querés:** en el panel de archivos de VS Code (a la izquierda), hacé **clic derecho sobre la carpeta → «Abrir en terminal integrada»**.

### A.2 Las 4 órdenes básicas que necesitás
| Orden | Qué hace | Ejemplo |
|---|---|---|
| `cd carpeta` | **Entrar** a una carpeta (cambiar de lugar) | `cd MOTOR_TEORIA\herramientas\lector-partituras` |
| `cd ..` | **Subir** una carpeta | `cd ..` |
| `dir` | **Ver** qué hay en la carpeta donde estás | `dir` |
| `cls` | **Limpiar** la pantalla | `cls` |

Trucos que ahorran mucho:
- **Tab** autocompleta nombres: escribí `cd MOTOR` y apretá Tab.
- **Flecha ↑** trae la orden anterior, para repetirla sin escribirla de nuevo.
- Si una ruta tiene **espacios**, va entre comillas: `cd "C:\Users\dell\Desktop\ESCUELA DE GUITARRA"`.
- En esta terminal (PowerShell), para ejecutar un archivo que está **en la carpeta donde estás** hay que escribir `.\` antes: `.\iniciar_revisor.bat`.

### A.3 Qué significa «levantar un servidor»
Varias apps de este repo (el índice, el revisor, el importador, el panel) son **servidores locales**: programas que, al ejecutarlos, se quedan **corriendo en esa terminal** y se usan desde el navegador en una dirección como `http://localhost:4300`.

Por eso:
- Mientras esté corriendo, **la terminal queda ocupada** (no vuelve a aparecer la línea para escribir). Es normal.
- **Para apagarlo:** hacé clic en la terminal y apretá **Ctrl+C** (o cerrá esa terminal con el tachito 🗑).
- Si querés usar **dos apps a la vez**, abrí una **segunda terminal** con el botón **+** del panel.

### A.4 Tabla de todas: qué escribir y a dónde entrar
Todas las órdenes de abajo se escriben **parado en la carpeta `APPS`** salvo que diga lo contrario. («Doble clic» = el atajo sin terminal.)

| Quiero abrir… | Doble clic | O escribí en la terminal | Se abre en |
|---|---|---|---|
| **El índice y las apps** (QUINT, Machete Modal, bombo…) | `INICIAR_APPS.bat` | `node servidor-apps.mjs` | http://localhost:4200 |
| **El revisor de partituras** (el editor de SVG) | `MOTOR_TEORIA\herramientas\lector-partituras\iniciar_revisor.bat` | `node MOTOR_TEORIA\herramientas\lector-partituras\editor\servidor.mjs` | http://localhost:4300 |
| **Leer un libro con Claude** | `MOTOR_TEORIA\herramientas\lector-partituras\extraer_libro.bat` | primero `cd MOTOR_TEORIA\herramientas\lector-partituras` y luego `..\..\.venv\Scripts\python.exe -I extraer.py RUTA-DEL-PDF --paginas 41-50` | (no abre nada: escribe en `salida\`) |
| **Exportar a Machete Modal** | `MOTOR_TEORIA\herramientas\lector-partituras\exportar_a_machete.bat` | primero `cd MOTOR_TEORIA\herramientas\lector-partituras` y luego `node exportar.mjs` (simulación) o `node exportar.mjs --escribir` | (genera un archivo) |
| **El importador de libros** (OCR) | `MOTOR_TEORIA\herramientas\importador-ocr\iniciar.bat` | `cd MOTOR_TEORIA\herramientas\importador-ocr` y luego `..\..\.venv\Scripts\python.exe servidor.py` | http://127.0.0.1:8765 |
| **El panel de contenido** | `GENERADOR_CONTENIDO\panel-guitarra\INICIAR.bat` | `cd GENERADOR_CONTENIDO\panel-guitarra` y luego `npm start` (la primera vez, antes: `npm install` y `npm run build`) | http://localhost:3210 |
| **Ver qué cambiaría al publicar en la web** | — | `node publicar-en-web.mjs MACHETE_MODAL` | (solo muestra una lista; **no escribe nada**) |

> ⚠️ **Publicar en la web:** la orden de la última fila solo muestra una **vista previa**. Lo que realmente cambia la web lleva `--aplicar` al final: **no lo uses sin leer antes `PUBLICAR_EN_WEB.md`**.

### A.5 Ejemplo completo, paso a paso: abrir el revisor desde la terminal
1. Abrí VS Code con la carpeta `APPS`.
2. Menú **Terminal → Nueva terminal**.
3. Escribí exactamente esto y apretá **Enter**:
   ```
   node MOTOR_TEORIA\herramientas\lector-partituras\editor\servidor.mjs
   ```
4. Tiene que aparecer una sola línea: `Revisor de partituras: http://localhost:4300` y la terminal queda «colgada». Está bien.
5. Abrí el navegador y entrá a **http://localhost:4300**.
6. Cuando termines, volvé a la terminal y apretá **Ctrl+C**.

Leelo así: `node` = «ejecutá un programa de JavaScript»; lo que sigue es **la ruta del programa**. El revisor funciona aunque estés parado en `APPS`, porque la ruta le dice dónde está.

### A.6 El panel del índice te dice si están encendidos
En el índice (`http://localhost:4200`), las tarjetas de las herramientas que corren aparte (importador, **revisor de partituras**, panel de contenido) muestran una etiqueta **Encendido** (verde) o **Apagado** (ámbar). Si dice Apagado, abrilas con la tabla de arriba y recargá la página del índice o volvé a la pestaña (se actualiza sola al volver).

### A.7 Errores típicos de la terminal
| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| `'node' no se reconoce…` / `no se reconoce el término 'node'` | Node.js no está instalado o la terminal no lo ve. | Instalá Node desde https://nodejs.org, cerrá VS Code y abrilo de nuevo. |
| `Cannot find module…` / `no se encuentra la ruta` | Estás parado en otra carpeta o escribiste mal el nombre. | Escribí `dir` para ver dónde estás y usá `cd` para ir a la carpeta correcta. Usá **Tab** para no equivocarte. |
| `EADDRINUSE` / `address already in use` | Ese programa **ya está corriendo** (otra terminal o ventana negra). | Cerrá la otra ventana, o buscá qué lo usa: `netstat -ano \| findstr :4300` (cambiá 4300 por el puerto) y, con el número de la última columna (PID): `taskkill /PID ESE-NUMERO /F`. |
| `no se pudo cargar el archivo … porque la ejecución de scripts está deshabilitada` | Windows bloquea algunos scripts de PowerShell. | Usá el `.bat` con doble clic, o escribí `cmd` y Enter (abre otro tipo de terminal) y probá la orden ahí. |
| La terminal «se colgó» | No está colgada: **el servidor está corriendo**. | Es normal. Para apagarlo, **Ctrl+C**. |

## Si algo falla

| Qué ves | Qué pasa | Qué hacer |
|---|---|---|
| `No encuentro el entorno de Python` | Falta la carpeta `MOTOR_TEORIA\.venv` (no se sube a Git; en otra compu hay que crearla). | En la terminal, parado en `MOTOR_TEORIA`: `python -m venv .venv` y luego `.venv\Scripts\pip install pymupdf`. |
| `No encuentro el comando "claude"` | Claude Code no está instalado o la terminal no lo ve. | Cerrá y volvé a abrir VS Code. Si sigue, reinstalá Claude Code. |
| `No hay ningun PDF en la carpeta "entrada"` | No copiaste el libro ni lo arrastraste. | Arrastrá el PDF encima de `extraer_libro.bat`. |
| `claude devolvió error: …` en una página | Esa página falló (a veces pasa). | Volvé a correr: las páginas que fallaron se reintentan; las buenas se saltean. |
| `Parece el límite del plan` | Se acabó el cupo de Claude por ahora. | Esperá el reinicio del límite y corré de nuevo; sigue donde quedó. |
| El revisor dice `EADDRINUSE` o no abre | El puerto 4300 ya está en uso (otra ventana del revisor abierta). | Cerrá la otra ventana negra del revisor y probá de nuevo. |
| En el revisor no aparece ningún libro | Todavía no leíste ninguno. | Hacé el Paso 2 primero. |
| El botón «Aprobar» está apagado | Queda algo sin resolver. | Mirá la lista roja debajo del botón: dice exactamente qué falta. |
| En la simulación, un tema sale con `✗` | No cumple lo que pide Machete (tonalidad, dudas, acordes). | Corregilo en el revisor y volvé a exportar. |
| No sé qué pasó | — | Copiá el mensaje de error de la ventana negra y pegáselo a Claude Code en VS Code diciendo qué paso estabas haciendo. |

---

## Antes de cerrar la jornada (30 segundos)

En Git, guardá una «foto» de tu trabajo. En la terminal de VS Code, parado en `APPS`:

```
git status
git add -A
git commit -m "Reviso páginas 41 a 60 del libro de folclore"
```

`git status` te muestra qué cambió. `git add -A` marca todo para guardar. `git commit -m "…"` guarda la foto con un mensaje que explica qué hiciste. Si Claude Code está abierto, podés pedirle: «hacé el commit de lo de hoy».
