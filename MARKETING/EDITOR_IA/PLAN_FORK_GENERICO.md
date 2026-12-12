# Plan: una copia genérica de EDITOR_IA para pasarle a otra persona

**Para qué:** que un amigo, un hermano o cualquier persona pueda hacer **reels, flyers y carruseles** con este sistema, pero sin nada de la marca de Juan: ni el logo JNG, ni el naranja, ni sus fotos, ni su voz, ni sus cursos.
**Estado:** solo plan (2026-11-06). Todavía no se hizo nada.
Lo marcado ✅ está comprobado en el código; lo marcado 🔎 hay que comprobarlo cuando se haga.

---

## 1. La idea en simple

Hay dos caminos:

| Camino | Qué es | Ventaja | Problema |
|---|---|---|---|
| **A. "Fork" de GitHub** | Botón *Fork* del repo `EDITOR_IA` | Un clic | Se lleva **todo el historial**: cualquier versión vieja con datos, textos o rutas de Juan queda adentro, aunque después se borre. **No conviene.** |
| **B. Copia limpia (recomendado)** | Copiar la carpeta, sacar lo personal, cambiar la marca por una genérica y empezar un **repo nuevo sin historial** | Queda limpio y es fácil de entender para otro | Hay que hacer la limpieza una vez |

**Recomendación: camino B**, en dos tandas:
1. **Tanda 1 – "la marca en un solo lugar":** hoy el nombre, los colores y la web de Juan están repetidos en varios archivos. Se juntan en **un único archivo de marca**. Esto también le sirve a Juan (si un día cambia el naranja, se cambia en un solo lugar).
2. **Tanda 2 – armar la copia:** se copia la carpeta, se borra lo personal, se pone una marca neutra y se entrega.

---

## 2. Dónde está hoy la marca de Juan (lo que hay que neutralizar) ✅

| Qué | Dónde aparece |
|---|---|
| **Paleta (naranja `#FF7A1A`, fondos oscuros)** | `editor/js/util.js` (línea 6, `U.C`, "única fuente de colores del editor"), pero también suelto en `editor/js/render.js`, `EDITOR_IA.html`, `mastil/js/app.js`, `mastil/js/dibujo.js`, `mastil/css/mastil.css`, `edicion/css/edicion.css`, `edicion/js/linea.js`, `edicion/js/parametros.js`, `guion/guion.html`, `video/video.html`, `migrar_datos.html`, `editor/css/editor.css`, `reels/scripts/estilo.json` |
| **Monograma "JNG"** | `editor/js/util.js` (se dibuja con texto, línea ~193) |
| **"JUAN NIEVA • ESCUELA DE GUITARRA", `@juan.nieva.guitarrista`, `jnguitarra.com`** | `editor/js/plantillas.js` (línea 10), `editor/js/editor.js` (~1136), `mastil/js/lamina.js` (74), `editor/js/bloques.js` (pastilla y marquesina), `video/componentes/*.json` |
| **Títulos de ventana "· Juan Nieva"** | `editor/editor.html`, `EDITOR_IA.html`, `edicion/js/comandos.js` |
| **Tipografías** | Montserrat en `editor/fuentes/` (es libre, puede quedar). Los reels usan Calibri, Segoe UI y Verdana de Windows (`reels/scripts/estilo.json`): andan solo en Windows |
| **Vocabulario de guitarra para Whisper** | `reels/scripts/vocabulario.txt` |
| **Hashtags por defecto (#chacarera…)** | `reels/DESCRIPCIONES.md`, `reels/scripts/textos.py` 🔎 |
| **Rutas absolutas de la PC de Juan** (`C:\Users\dell\...`) | `editor/ACTUALIZAR_RECURSOS.bat`, `editor/herramientas/construir.py`, `editor/js/editor.js`, `editor/js/plantillas.js`, `mastil/js/lamina.js`, `fondos/ingresar.py`, `fondos/recetas.json`, `fondos/registro.json` |

Para volver a encontrar todo antes de entregar (desde la carpeta de la copia):
```
grep -rniE "FF7A1A|FF9B33|jnguitarra|juan|nieva|JNG|chacarera|Users.dell" . --exclude-dir=node_modules
```
Tiene que dar **cero resultados** (salvo lo que se decida dejar a propósito).

---

## 3. Tanda 1: juntar la marca en un solo archivo (se hace en el repo de Juan)

1. Crear **`marca.js`** en la raíz (y su gemelo **`marca.json`** para los scripts de Python), con todo lo que hoy está repetido:
   ```js
   window.MARCA = {
     nombre: 'JUAN NIEVA  •  ESCUELA DE GUITARRA',   // cabecera de las láminas
     monograma: 'JNG',                               // letras del logo cuadrado (o ruta a un logo SVG)
     usuario: '@juan.nieva.guitarrista',
     web: 'jnguitarra.com',
     marquesina: 'JNGuitarra.com',
     deslizar: 'DESLIZA',
     colores: { acento: '#FF7A1A', acento2: '#FF9B33', fondo: '#0B0F19', fondo2: '#121826',
                superficie: '#1B1F2B', suave: '#23202A', texto: '#F5F5F5', texto2: '#A0A7B4' },
     fuentes: { titulos: 'Montserrat', apoyo: 'Calibri' },
     hashtags: '#chacarera #guitarra #clasesdeguitarra'
   };
   ```
2. Cambiar cada archivo de la tabla del §2 para que **lea de `MARCA`** en vez de tener el valor escrito:
   - `editor/js/util.js` → `U.C` se arma desde `MARCA.colores`; el monograma desde `MARCA.monograma`.
   - `plantillas.js`, `editor.js`, `lamina.js`, `bloques.js` → nombre, usuario, web y marquesina desde `MARCA`.
   - CSS (`editor.css`, `mastil.css`, `edicion.css`, `EDITOR_IA.html`…) → usar variables (`var(--acento)`) que se cargan desde `MARCA` al abrir la página.
   - `reels/scripts/estilo.json` y los `.py` → leer colores y hashtags de `marca.json`.
3. Cambiar las **rutas absolutas** por rutas relativas a la carpeta del proyecto (en Python: `Path(__file__).parent`; en los `.bat`: `%~dp0`, como ya hace `INICIAR_EDITOR.bat`).
4. **Probar que para Juan no cambió nada:** `editor/editor.html?prueba=todo`, `mastil/mastil.html?prueba=todo` y las pruebas de `edicion/` (ver su `CLAUDE.md`) tienen que seguir pasando, y las piezas tienen que verse idénticas.

Con esto hecho, hacer la copia genérica es casi solo **cambiar un archivo**.

---

## 4. Tanda 2: armar la copia genérica

### 4.1 Copiar
Copiar `MARKETING/EDITOR_IA` a una carpeta nueva, por ejemplo `Desktop\EDITOR_GENERICO`, **sin** estas carpetas (no copiarlas, no hace falta borrarlas después):
`.git`, `node_modules`, `CRUDOS`, `EXPORT`, `__pycache__`, `.venv`, `remotion/node_modules`.

### 4.2 Qué se borra, qué se vacía y qué queda

| Carpeta / archivo | Qué hacer | Por qué |
|---|---|---|
| `editor/fotos/*.jpg, *.webp` | **Borrar todas** (dejar la carpeta vacía) | Son fotos de Juan |
| `editor/fotos/catalogo.json`, `CATALOGO_FOTOS.md` | Dejar vacíos (`[]` / plantilla) | Describen las fotos de Juan |
| `editor/datos/fotos-base.js` | Borrar; se rehace con `ACTUALIZAR_RECURSOS.bat` con las fotos del nuevo dueño | Tiene las fotos adentro en base64 |
| `editor/proyectos/` | Vaciar 🔎 (dejar 1 ejemplo neutro si hace falta) | Piezas de Juan |
| `marca/` | **Borrar entera** | Logos, referencias y miniaturas de Juan |
| `MARCA.md` | Reemplazar por una **plantilla en blanco** ("completá tu marca") | Es el kit de marca de Juan |
| `guion/voz/` (AVATAR, VOZ_Y_ESTILO, corpus, scripts `extraer_voz_juan.py`…) | **Borrar el contenido**; dejar solo una plantilla de `AVATAR.md` vacía | Es la voz y las clases de Juan |
| `guion/notas gemini/` | **Borrar entera** | Notas de clases y **datos de alumnos** |
| `reels/trabajo/` | **Borrar entera** | Transcripciones de los videos de Juan |
| `reels/CAMPANAS.md`, `reels/DESCRIPCIONES.md` | Dejar como plantilla con un ejemplo neutro | Son las campañas de Juan |
| `reels/scripts/vocabulario.txt` | Vaciar (o dejar 3 palabras de ejemplo) | Vocabulario de guitarra |
| `video/planes/`, `video/componentes/curso-*.json` | Borrar los de Juan; dejar `reel-vertical-generico.json` ya neutralizado | Cursos de Juan |
| `video/CRITERIOS.md`, `docs/GUIA_CURSOS.md`, `docs/COMO_HACER_UN_CURSO.md`, `docs/FLUJO_CURSOS.md` | Borrar o reescribir genérico | Hablan de los cursos y de Bunny de Juan |
| `fondos/entrada`, `fondos/listos`, `registro.json`, `ultimo_prompt.txt` | Vaciar | Fondos generados para Juan |
| `fondos/recetas.json`, `fondos/prompt.py` | Cambiar los prompts para que no digan "guitarra / naranja": que tomen el tema y los colores de `marca.json` | Hoy están pensados para la marca de Juan |
| `edicion/_datos/` | Vaciar | Exportaciones de prueba de cursos de Juan |
| `mastil/` (animador de acordes) | **Decisión de Juan** (ver §7): sirve solo para guitarra | Si el amigo no es músico, sobra |
| `remotion/*.png` (`CTA referencia.png`, `REFERENCIA TITULO VIDEOS.png`) | Borrar | Referencias de Juan |
| `BITACORA.md`, `docs/RESUMEN_SESION_*`, `docs/PLAN_*`, `docs/PROMPT_*`, `docs/IDEA_*` | Borrar (o dejar 1 bitácora nueva vacía) | Historia del proyecto de Juan |
| `migrar_datos.html` | Borrar 🔎 (es una migración de datos de Juan) | — |
| `CLAUDE.md` de la raíz y de cada carpeta | **Reescribir genérico** (ver 4.4) | Hablan de Juan, sus reglas y sus carpetas |
| `.claude/commands/video.md` | Dejar, quitando lo de cursos de Juan y DaVinci si el amigo no lo usa | Es el comando `/video`, útil para cualquiera |
| `ABRIR_CLAUDE.bat`, `INICIAR_EDITOR.bat`, `PROCESAR_CURSO.bat`, `ARMAR_DAVINCI.bat` | Quedan (ya usan rutas relativas ✅) | — |
| Todo el código de `editor/`, `edicion/`, `video/herramientas/`, `reels/scripts/`, `remotion/src` | **Queda** | Es el sistema en sí |

### 4.3 Poner la marca neutra
En la copia, `marca.js` / `marca.json` quedan así (el nuevo dueño los cambia después):
```js
window.MARCA = {
  nombre: 'TU NOMBRE  •  TU PROYECTO', monograma: 'TN', usuario: '@tuusuario', web: 'tuweb.com',
  marquesina: 'tuweb.com', deslizar: 'DESLIZA',
  colores: { acento: '#4F8CFF', acento2: '#7AA8FF', fondo: '#0E1116', fondo2: '#151A21',
             superficie: '#1C222B', suave: '#242B35', texto: '#F2F4F7', texto2: '#9AA3AF' },
  fuentes: { titulos: 'Montserrat', apoyo: 'Arial' },
  hashtags: ''
};
```
(Un azul neutro como ejemplo; cualquier color sirve. La idea es que **no** sea el naranja de Juan.)

Además, en `editor/js/temas.js`: revisar que el "Estilo A" (cuadrícula y brillo) se vea bien con otro color; el diseño en sí no es marca registrada, pero si Juan quiere que no se parezca a sus piezas, se puede dejar solo el **Estilo B** (minimal) como estilo por defecto. 🔎

### 4.4 Documentación para el nuevo dueño
Reescribir, cortos y sin Juan:
- `CLAUDE.md` (raíz): qué es, estructura, reglas básicas (no subir videos/fotos, no agregar lo que no se pidió, mostrar textos en tabla para aprobar).
- `LEEME.md` (raíz): **guía de 1 página para la persona**: instalar, abrir, hacer el primer carrusel, el primer reel.
- `editor/LEEME.md`, `edicion/LEEME.md`, `reels/GUIA_REELS.md`: sacar los ejemplos de Juan (chacarera, EGC, Bunny) y poner ejemplos neutros.

### 4.5 Repo nuevo
```
cd Desktop\EDITOR_GENERICO
git init
git add .          (antes: git status y revisar que no haya fotos ni videos)
git commit -m "Versión genérica de EDITOR_IA"
```
Y subirlo como **repo nuevo y privado** (no como fork) en la cuenta de Juan o directamente en la del amigo. Otra opción más simple: entregarlo en un **.zip**.

---

## 5. Qué tiene que instalar la otra persona

| Programa | Para qué | Obligatorio |
|---|---|---|
| **Windows** | Los `.bat` y las fuentes de los reels están pensados para Windows | Sí (en Mac/Linux habría que adaptar) 🔎 |
| **Python 3.10+** | Servidor del editor de video, reels, transcripción | Sí |
| **ffmpeg** (en el PATH) | Cortar, subtitular y exportar video | Sí, para reels y video |
| **faster-whisper** (`pip install faster-whisper`) | Transcripción local de los videos (subtítulos) | Sí, para reels |
| **Google Chrome** | Abrir el editor y renderizar capas sin ventana | Sí |
| **Node.js + `npm install` en `remotion/`** | Animaciones con Remotion | Solo si usa Remotion |
| **DaVinci Resolve** (gratis) | Abrir los `.fcpxml` y exportar el video final | Solo para videos largos |
| **Claude Code** (con su propia cuenta) | El comando `/video` y que Claude lo ayude como a Juan | Recomendado |

**Para solo hacer flyers y carruseles alcanza con Chrome**: se abre `editor/editor.html` con doble clic. 🔎 (confirmar que el editor de imágenes no necesita el servidor).

---

## 6. Prueba final antes de entregar (checklist)

- [ ] El `grep` del §2 da cero resultados.
- [ ] No hay ninguna foto, video, audio ni `.env` en la carpeta (`git status` limpio de eso).
- [ ] `editor/editor.html?prueba=todo` pasa.
- [ ] `mastil/mastil.html?prueba=todo` pasa (si se deja el mástil).
- [ ] Las pruebas de `edicion/` pasan (ver `edicion/CLAUDE.md`).
- [ ] Se arma un carrusel y un flyer de prueba con una foto cualquiera: sale con la marca neutra, sin "JNG" ni naranja.
- [ ] Se arma un reel de prueba con un video cualquiera (`/video "<archivo>" reels`): subtítulos, CTA y marquesina con los datos de `marca.json`.
- [ ] Probarlo en **otra PC** (o en otra carpeta y otro usuario de Windows) para descubrir rutas que quedaron fijas.

---

## 7. Decisiones que tiene que tomar Juan

1. **¿Primero la tanda 1 (marca en un solo archivo) en tu repo, o directamente una copia limpiada a mano?** Recomiendo la tanda 1: sirve para tu sistema y hace que las copias futuras sean de 10 minutos.
2. **¿El animador de mástil (acordes de guitarra) va en la copia?** Para un músico sí; para otro rubro, no.
3. **¿Remotion y el flujo de DaVinci/cursos van?** Si el amigo solo quiere reels y flyers, se puede entregar solo `editor/`, `edicion/`, `reels/`, `video/herramientas/` y `fondos/`.
4. **¿Querés que tus mejoras le lleguen después?** Si sí, conviene que tu repo tenga la marca separada (tanda 1); así él copia el código nuevo sin pisar su `marca.js`. Si no, se entrega una vez y listo.
5. **¿El "Estilo A" (tu look negro con cuadrícula y brillo) queda o solo el minimal?**
6. **¿Repo privado en GitHub o .zip?**

---

## 8. Cómo pasarle mejoras después (si se elige en la decisión 4)

- Juan sigue trabajando en su repo como siempre.
- Cuando hay algo nuevo que sirve, se copian **solo los archivos de código** que cambiaron (nunca `marca.js`, `marca.json`, fotos, `guion/voz/`, `CLAUDE.md`).
- Se puede pedir a Claude: *"pasá al EDITOR_GENERICO los cambios de `editor/js` desde la última vez, sin tocar la marca"*. Claude compara las dos carpetas y copia lo que corresponde.
