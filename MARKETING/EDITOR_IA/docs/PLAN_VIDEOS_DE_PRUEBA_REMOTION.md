# Plan paso a paso: videos de prueba con Remotion

Para retomar en una sesión nueva sin explicar nada. Escrito el 2026-11-01.
Contexto y reglas: `MARKETING/REMOTION_STUDIO/CLAUDE.md` · Qué se puede hacer: `MARKETING/REMOTION_STUDIO/GUIA_REMOTION.md` · Fases y catálogo: `MARKETING/REMOTION_STUDIO/HOJA_DE_RUTA.md` · Enlace con las apps: `MARKETING/REMOTION_STUDIO/INTEGRACION_APPS.md`.

## Cómo arrancar la próxima sesión
**Juan pega esto (o algo parecido):**
> "Retomamos Remotion. Leé `docs/PLAN_VIDEOS_DE_PRUEBA_REMOTION.md` y empezamos por la Sesión A."

**Claude hace, en este orden:**
1. Lee este plan, `MARKETING/REMOTION_STUDIO/CLAUDE.md` y `HOJA_DE_RUTA.md` (estado y decisiones pendientes).
2. Carga la skill `remotion-best-practices` (y la que cada paso indique).
3. Muestra a Juan el **estado** (qué pruebas están hechas) y el **checklist de arranque** de abajo.
4. Trabaja **una prueba por vez**: tabla de aprobación → Studio → ajustes → render (solo a pedido) → comparación → registro.

## Reglas que valen para todos los pasos
- **Antes de poner cualquier texto en un video, tabla de aprobación para Juan** (títulos, etiquetas, CTA, subtítulos, textos de las animaciones). Sin OK no entra.
- **Primero Studio, después render.** Se renderiza solo si Juan lo pide ("renderizá", "exportá").
- **No agregar nada que Juan no pidió:** sin música, sin efectos de sonido, sin logos ni textos extra.
- **No tocar:** `CRUDOS/` (originales), `EXPORT/REELS/` existentes y `SUBIDOS/`, `APPS/` (incluido QUINT), `JNGUITARRA_V2/`.
- **La teoría musical solo sale de `MOTOR_TEORIA/data`** (copia en `MARKETING/REMOTION_STUDIO/datos/motor/`). No se inventan acordes ni notas.
- Crear carpetas **cuando se usan**. Sin espacios en carpetas nuevas. Nada de "copia" ni "final2".
- Cada comando va con rutas **entre comillas** (hay espacios y acentos en `ESCUELA DE GUITARRA`).
- Al terminar cada prueba: `npm run lint` sin errores, y anotar el resultado en el **Registro** de `HOJA_DE_RUTA.md` (tiempo de render, peso del archivo, qué aprobó Juan).
- Sin música/sonido propios en las pruebas. El audio que aparezca es el **original del clip** (P2).
- Los renders de prueba van a `MARKETING/REMOTION_STUDIO/out/` (fuera de git). Nada a `EXPORT/REELS/` sin que Juan lo apruebe.

## Checklist de arranque (una sola vez, antes de la primera prueba)
Todos los pasos se hacen **con permiso de Juan**, porque hay descargas.

| # | Paso | Cómo | Listo cuando |
|---|---|---|---|
| 0.1 | Decisiones por defecto | Si Juan no decidió, usar los **valores por defecto**: tipografías de los reels actuales (Segoe UI Bold para el título, Verdana Bold para CTA y marquesina, Calibri Bold para subtítulos); paleta jnguitarra; sin sonido | Juan confirma o cambia |
| 0.2 | ~~Descargar Chrome~~ **HECHO el 2026-11-01** | Se bajó con `npx remotion browser ensure` (120 MB de descarga, 282 MB en disco). Quedó en `remotion\node_modules\.remotion\chrome-headless-shell\`. Si algún día se borra `node_modules`, hay que volver a correr ese comando (avisar a Juan antes: conexión lenta) | Ya está |
| 0.3 | Abrir el Studio | En `MARKETING/REMOTION_STUDIO`: `npx remotion studio` (si no hay navegador automático: `--no-open` y abrir la URL que imprime, normalmente `http://localhost:3000`) | El Studio carga con `MyComposition` |
| 0.4 | Verificar el proyecto | `npm run lint` | Sale sin errores |
| 0.5 | Fuentes locales | Copiar a `MARKETING/REMOTION_STUDIO/public/fuentes/` los archivos `segoeuib.ttf`, `verdanab.ttf`, `calibrib.ttf` desde `C:\Windows\Fonts\` y cargarlos con la guía `remotion-markup/local-fonts.md` | Las 3 tipografías se ven en el Studio |
| 0.6 | Crear el tema | `src/marca/tema.ts` con la paleta (`#0B0F19`, `#121826`, `#1B1F2B`, `#23202A`, `#FF7A1A`, `#FF9B33`, `#F5F5F5`, `#A0A7B4`), las tres fuentes y las medidas del lienzo cuadrado (1080×1080, barras de 236 px arriba y abajo, video centrado de 1080×608) | Ninguna plantilla define colores propios |
| 0.7 | Instalar lo básico | `npx remotion add zod @remotion/zod-types` | `package.json` actualizado y `npm run lint` ok |
| 0.8 | Script de sincronización de datos | Ver **Anexo A** | `datos/motor/` creado con los JSON y `_origen.json` |

---

# SESIÓN A — Marca y campo armónico (P1 y P3)

## P1 · Título, CTA y marquesina (marca)
**Objetivo:** que Remotion iguale el diseño que hoy sale de `reels` y comprobar el render y la capa transparente.
**Compara contra:** el reel `EXPORT/REELS/Los 3 acordes más importantes.mp4` y los valores de `reels/scripts/estilo.json`.

### Tabla de aprobación (mostrar a Juan antes de armar)
| Elemento | Texto de la prueba |
|---|---|
| Etiqueta (caja naranja) | Armonía |
| Título (caja oscura) | Los 3 acordes más importantes |
| CTA línea 1 / 2 | Por un curso gratis de Armonía / Comenta REGALO |
| Marquesina | JNGuitarra.com |

### Pasos
1. Crear `src/componentes/Titulo.tsx`: etiqueta con caja naranja `#FF7A1A` y debajo caja oscura `#23202A`, texto `#F5F5F5` en Segoe UI Bold. Etiqueta 38 px; título 60 px que **se achica solo hasta 38 px** para entrar en 900 px de ancho. Alineado a la izquierda, `x = 40`, centrado verticalmente en la barra de arriba (236 px). Esquinas redondeadas de 6 px. Props con **Zod**: `etiqueta`, `titulo`.
2. Animación del título: **entra deslizando desde la izquierda en 0,5 s** (curva suave de salida), **dura 4,2 s en total** y **se desvanece en 0,5 s**. Todo con `interpolate()` + `Easing` (sin CSS).
3. Crear `src/componentes/Cta.tsx`: dos líneas, Verdana Bold, **44 px que se achica hasta 28 px** para entrar en 960 px, **letras separadas 3 px** (tracking), color `#F5F5F5`, líneas alineadas a la izquierda y el **bloque centrado** en el lienzo, en la barra de arriba. Aparece con **fundido de 0,35 s** y queda hasta el final. Props: `lineas: string[]`, `segundos` (por defecto 3).
4. Crear `src/componentes/Marquesina.tsx`: **caja blanca `#F5F5F5` con el texto vaciado (transparente)** en Verdana Bold 30 px, tracking 3 px, relleno de 24×11 px, **abajo a la izquierda** (`x = 60`, a 20 px del borde de abajo). Para el texto vaciado usar una máscara (`mask`) de SVG/CSS que recorte las letras. Prop: `texto`.
5. Crear `src/plantillas/P1Marca.tsx` que combine las tres piezas sobre fondo **transparente**. Registrar en `Root.tsx` dentro de `<Folder name="Pruebas">`: `id="P1-Marca"`, 1080×1080, 30 fps, **270 frames (9 s)**: título 0–4,2 s; CTA los **últimos 3 s**; marquesina todo el tiempo. `defaultProps` **inline**.
6. **Abrir el Studio y mostrar a Juan.** Ajustar con sus comentarios.
7. Comparar con el reel existente: extraer un fotograma del reel (`ffmpeg -ss 1.5 -i "..\EXPORT\REELS\Los 3 acordes más importantes.mp4" -frames:v 1 comparacion-titulo.png`) y otro en el último segundo, y mirar al lado del Studio en los mismos instantes (1,5 s y 8 s).
8. **Solo si Juan lo pide**, render de pruebas:
   - Imagen fija: `npx remotion still P1-Marca out/p1-titulo.png --frame=45` y `--frame=240`.
   - Capa transparente para DaVinci: `npx remotion render --image-format=png --pixel-format=yuva444p10le --codec=prores --prores-profile=4444 P1-Marca out/overlays/p1-marca.mov`.
   - Anotar tiempo de render y peso.
9. Si Juan quiere probarla en DaVinci: importar `out/overlays/p1-marca.mov` sobre un clip y confirmar que **el fondo es transparente**.

**Aprobada cuando:** Juan acepta que se ve igual o mejor que el reel de `reels`; `npm run lint` ok; la capa `.mov` (si se renderizó) tiene transparencia.
**Archivos nuevos:** `src/marca/tema.ts`, `src/componentes/{Titulo,Cta,Marquesina}.tsx`, `src/plantillas/P1Marca.tsx`, `src/Root.tsx` (editado), `public/fuentes/*`.

## P3 · Campo armónico de Do mayor
**Objetivo:** primera animación **dirigida por datos del motor de teoría**. Acompaña al reel "Los 3 acordes más importantes".
**Datos:** `datos/motor/triadas-juego.json` → `tonalidades["C-mayor"].campoArmonico` y `solfeo`. **No escribir ningún acorde a mano.**
**Aviso:** `triadas-juego.json` está **en borrador pendiente de revisión de Juan**: avisarle y marcar la prueba como "de prueba".

### Tabla de aprobación
| Momento | Texto |
|---|---|
| Título inicial | Campo armónico de Do mayor |
| Cada acorde | Número romano (I, ii, iii, IV, V, vi, vii°) + nombre en solfeo (Do, Re m, Mi m, Fa, Sol, La m, Si°) + notas en solfeo (Do · Mi · Sol …) |
| Resaltado final | "I · IV · V" con los tres acordes iluminados |
| Pie (opcional) | *(sin texto extra: Juan decide)* |

### Pasos
1. Crear `src/utilidades/motor.ts` que lea `datos/motor/triadas-juego.json` (importación estática) y exponga `campoArmonico(tonalidad)` devolviendo grado, romano, nombre, calidad, notas **ya traducidas a solfeo con el mapa `solfeo` del mismo archivo**.
2. Crear `src/componentes/CampoArmonico.tsx`: una fila (o rejilla 4+3) de 7 tarjetas `#1B1F2B` con borde sutil; cada tarjeta muestra romano grande, nombre y las tres notas. Colores: tarjeta normal `#1B1F2B`; acorde activo borde y número en `#FF7A1A`; texto `#F5F5F5`; notas `#A0A7B4`. Fondo del video `#0B0F19`. Props Zod: `tonalidad` (por defecto `"C-mayor"`), `resaltar: number[]` (grados).
3. Guion de tiempos (30 fps, **540 frames = 18 s**):
   - 0–1,5 s: título entra con fundido.
   - 1,5–12,7 s: los 7 acordes aparecen **uno cada 1,6 s** (entran con `spring`, el activo se enciende).
   - 12,7–16,7 s: se apagan los demás y se **iluminan I, IV y V** con una línea que los une.
   - 16,7–18 s: queda quieto.
4. Registrar `id="P3-CampoArmonico"` en la carpeta `Pruebas`, 1080×1080, 540 frames.
5. **Studio → mostrar a Juan.** Probar cambiando `tonalidad` a `"G-mayor"` y `"D-mayor"` **desde el panel de parámetros** para comprobar que la plantilla sirve para las 12 tonalidades. Si hay sostenidos o bemoles, verificar que se vean bien ("F#").
6. Render solo a pedido: `npx remotion render P3-CampoArmonico out/p3-campo-armonico.mp4`. Anotar tiempo y peso.

**Aprobada cuando:** Juan aprueba el diseño; cambiar la tonalidad actualiza toda la animación sin tocar código; no hay ninguna nota escrita a mano; `npm run lint` ok.

**Cierre de la Sesión A:** actualizar `HOJA_DE_RUTA.md` (Fase 1 piezas `Titulo`, `Cta`, `Marquesina` y `CampoArmonico`; Registro con tiempos).

---

# SESIÓN B — Reel con subtítulos y mástil (P2 y P4)

## P2 · Reel con subtítulos animados (palabra resaltada)
**Objetivo:** que Remotion haga un reel completo con **subtítulos de 2–3 palabras y la palabra dicha resaltada**, y medir el render por CPU.
**Material:** vivo 1, tramo 442,0–473,1 s (clip 1, 31,1 s). Transcripción: `reels/trabajo/vivo-1/transcripcion_small_clips.json`. Plan: `reels/trabajo/vivo-1/planes/1_acordes-importantes.json` (con sus `reemplazos`).

### Tabla de aprobación
| Elemento | Valor |
|---|---|
| Título | Los 3 acordes más importantes (etiqueta Armonía) |
| CTA | Por un curso gratis de Armonía / Comenta REGALO |
| Marquesina | Sí |
| Subtítulos | Los de la transcripción con las correcciones del plan; palabra activa en naranja `#FF7A1A`, resto `#F5F5F5` |
| Sin subtítulos | Durante la marquesina final no hay subtítulos (igual que en `reels`) |

### Pasos
1. **Instalar:** `npx remotion add @remotion/media @remotion/captions`.
2. **Cortar el clip** (no se usa el video largo de 1,3 GB):
   `ffmpeg -ss 442.0 -t 31.1 -i "..\CRUDOS\vivo 1.mp4" -c:v libx264 -crf 18 -c:a aac -b:a 192k public/clips/vivo1-acordes.mp4`
   (carpeta `public/clips/`: crearla al usarla).
3. **Convertir la transcripción:** crear `scripts/transcripcion-a-captions.mjs` (ver **Anexo B**) que lea el JSON de `faster-whisper`, tome las palabras entre 442,0 y 473,1 s, aplique los `reemplazos` del plan, **reste 442,0 s** y guarde `datos/subtitulos/vivo1-acordes.json` en el formato de Remotion (`text` con espacio inicial, `startMs`, `endMs`, `timestampMs`, `confidence: null`).
4. Crear `src/componentes/Subtitulos.tsx` (puede partir del elemento "Basic Captions" de la skill `remotion-captions`, **leyendo antes `display-captions.md`**): agrupa en bloques de 2–3 palabras con las **mismas reglas de `reels`** (máx. 3 palabras, corte con pausas de más de 0,5 s, no terminar en "de/en/que…", puntuación de frase), Calibri Bold 100 px, centrado en la barra de abajo (centro a ~43 % de la barra; 28 % si hay marquesina), y **resalta la palabra activa**.
   - Si `@remotion/captions` ofrece una función de paginado ("TikTok style"), usarla y **verificar** en la documentación de la skill; si no, reutilizar la lógica de agrupación de `reels/scripts/render_reel.py` (`agrupar`) portada a TypeScript.
5. Crear `src/plantillas/Reel.tsx`: lienzo 1080×1080 negro, `<Video>` de `@remotion/media` **centrado y a 1080×608** (sin recortar), más `Titulo`, `Subtitulos`, `Cta` y `Marquesina`. Props Zod: `clip`, `subtitulos`, `titulo`, `etiqueta`, `cta`, `marquesina`. **Duración con `calculateMetadata`** leyendo la duración real del clip (skill `remotion-multimedia`, `get-video-duration.md`).
6. Registrar `id="P2-ReelSubtitulos"` en `Pruebas`.
7. **Studio → mostrar a Juan**, mirándolo junto al reel que ya existe.
8. Render a pedido: `npx remotion render P2-ReelSubtitulos out/p2-reel.mp4`. **Anotar el tiempo** (clave: 31 s de video en CPU sin GPU).
9. **Comparar lado a lado** con `EXPORT/REELS/Los 3 acordes más importantes.mp4`: texto de los subtítulos, sincronía (Juan la juzga al verlo), nitidez, peso, tiempo de render frente a ffmpeg (que tarda segundos).

**Aprobada cuando:** subtítulos con palabra resaltada que Juan aprueba, audio e imagen intactos, el reel se ve igual o mejor que el de `reels` y el tiempo de render es aceptable. **Decisión que sale de esta prueba:** ¿Remotion pasa a producir los reels, o solo las capas/animaciones y ffmpeg sigue con el corte y el montaje?

## P4 · Tríada en el mástil
**Objetivo:** componente `Mastil` reutilizable y animación de las tres posiciones de Do mayor (como en el pizarrón de Juan: "T 3 5 / 3 5 T / 5 T 3").
**Datos:** notas de Do mayor del motor (`C`, `E`, `G`). La **geometría del mástil** (cuerda + traste → nota) es del instrumento y se calcula en el componente.

### Preparación con Juan (antes de codificar)
1. **Mirar su pizarrón:** el fotograma del clip (`reels/trabajo/vivo-1/revision/…` o el video) muestra las posiciones dibujadas. Pedirle que confirme **en qué cuerdas y trastes** va cada una de las posiciones de Do mayor que quiere mostrar (en la clase, "Do mayor acá, acá, acá abajo y acá arriba": tónica en las cuerdas 6, 5, 4 y 3).
2. **Calcular y mostrar en una tabla de aprobación** (Claude calcula, Juan confirma): afinación `E A D G B E` (cuerdas 6→1, notas 4, 9, 2, 7, 11, 4 en semitonos), traste = (nota − cuerda al aire) módulo 12 (y +12 si hace falta otra octava).

| Posición | Cuerdas | Notas (T · 3 · 5) | Trastes |
|---|---|---|---|
| Tónica en cuerda 6 | 6-5-4 | *Claude calcula* | *Claude calcula* |
| Tónica en cuerda 5 | 5-4-3 | *Claude calcula* | *Claude calcula* |
| Tónica en cuerda 4 | 4-3-2 | *Claude calcula* | *Claude calcula* |
| Tónica en cuerda 3 | 3-2-1 | *Claude calcula* | *Claude calcula* |

3. **Contrastar con `DIAGRAMAS_MASTIL`:** abrir la app (`APPS/INICIAR_APPS.bat` → `http://localhost:4200/herramientas/diagramas-mastil`) **solo si Juan lo pide**, y comprobar que las posiciones coinciden con las que dibuja la app. Si discrepan, gana la app: avisar a Juan.

### Pasos
1. Crear `src/utilidades/mastil.ts`: `notaEnTraste(cuerda, traste)` y `trasteDe(nota, cuerda, octava)` con la afinación estándar; pruebas rápidas con casos conocidos (cuerda 6 traste 8 = Do).
2. Crear `src/componentes/Mastil.tsx` en SVG: mástil horizontal con 6 cuerdas, ~12 trastes, marcas de posición (3, 5, 7, 9, 12), puntos redondos naranja `#FF7A1A` con la etiqueta **T**, **3** o **5** adentro en `#F5F5F5`; nombre de la nota opcional al lado en solfeo. Fondo `#1B1F2B`, cuerdas `#A0A7B4`. Props Zod: `puntos: {cuerda, traste, rol}[]`.
3. Crear `src/plantillas/P4Triada.tsx`: título "Do mayor" (texto a aprobar), el mástil, y la secuencia de las 4 posiciones: los puntos **aparecen en orden T → 3 → 5**, quedan 2 s y **se desplazan con `spring`** a la posición siguiente.
4. Registrar `id="P4-TriadaMastil"`, 1080×1080 (o 1920×1080 si el mástil horizontal queda mejor: **mostrarle a Juan las dos**), ~20 s.
5. **Studio → mostrar a Juan.** Revisar legibilidad en pantalla de celular (puntos y etiquetas grandes).
6. Render a pedido: `npx remotion render P4-TriadaMastil out/p4-triada-mastil.mp4`.

**Aprobada cuando:** las posiciones coinciden con la app y con el pizarrón de Juan, se entienden en celular y el componente acepta otras tríadas cambiando solo los datos.

**Cierre de la Sesión B:** actualizar `HOJA_DE_RUTA.md` (Fase 1 `Subtitulos`, Fase 2 `Reel`, Fase 4 `Mastil`) y anotar la **decisión sobre quién produce los reels**.

---

# SESIÓN C — Blues, círculo de quintas y carrusel (P5, P6, P7)

## P5 · Blues de 12 compases con cursor
**Objetivo:** animación sincronizada con el tiempo y transponible.
**Datos:** la forma de 12 compases que Juan enseña (clip *Improvisar un Blues*): **C · F · C · C / F · F · C · C / G · F · C · G**. Verificar en `progression-grammar.json` / `top-progressions.json` cómo se escriben los grados (I · IV · V) y **tomar los grados de ahí**; los nombres de los acordes en otra tonalidad salen del campo armónico del motor (`triadas-juego.json`, función de P3).

### Tabla de aprobación
| Elemento | Valor |
|---|---|
| Título | Blues de 12 compases en Do |
| Cuadrícula | 12 casillas en 3 filas de 4 con el acorde de cada compás |
| Tempo | **100 bpm, 4/4** → 2,4 s por compás → **28,8 s** (864 frames) |
| Cursor | Casilla activa en naranja; avanza compás a compás |
| Sonido | **Ninguno** (a menos que Juan pida un clic) |

### Pasos
1. Crear `src/utilidades/blues.ts` con la forma en **grados** `[I, I, I, I, IV, IV, I, I, V, IV, I, V]` **verificada contra los datos del motor** (mostrarle la diferencia a Juan si su forma enseñada difiere de la del corpus, por ejemplo el compás 12).
2. Crear `src/componentes/Compases.tsx`: rejilla de casillas `#1B1F2B`, número de compás pequeño, acorde grande; activo borde y fondo en `#FF7A1A`.
3. Plantilla `P5Blues` con props Zod: `tonalidad`, `bpm`, `compasesPorFila`. `durationInFrames` calculada de `bpm` en `calculateMetadata` (12 compases × 4 pulsos × 60/bpm × 30).
4. Registrar `id="P5-Blues12"`. **Studio:** probar `tonalidad = "G-mayor"` y `bpm = 80` desde el panel.
5. Render a pedido: `npx remotion render P5-Blues12 out/p5-blues12.mp4`.

**Aprobada cuando:** la forma coincide con la que enseña Juan, el cursor va al tempo exacto y cambiar tonalidad/tempo no requiere tocar código.

## P6 · Círculo de quintas (I con sus vecinos IV y V)
**Objetivo:** mostrar "por qué 1-4-5": en el círculo, el IV queda a un lado y el V al otro.
**Datos:** las 12 tonalidades de `triadas-juego.json` (**confirmar el orden de las claves** y ordenar por quintas: C G D A E B F#/Gb Db Ab Eb Bb F). **Referencia visual:** QUINT (`/apps/quint`); **no se modifica ni se copia su código** (no hay fuente). Si hace falta ver cómo se ve, **pedirle a Juan una captura** o su permiso para abrir la app.

### Tabla de aprobación
| Elemento | Valor |
|---|---|
| Título | Por qué 1-4-5 *(ejemplo, Juan decide)* |
| Anillo | 12 tonalidades en solfeo (Do, Sol, Re, La, Mi, Si, Fa♯/Sol♭, Re♭, La♭, Mi♭, Si♭, Fa) |
| Resaltado | Do en naranja; a su izquierda IV (Fa), a su derecha V (Sol), con flechas |
| Variante | Probar con otra tonalidad cambiando un parámetro |

### Pasos
1. `src/utilidades/circulo.ts`: ordena las claves por quintas leyendo el motor.
2. `src/componentes/CirculoQuintas.tsx`: 12 nodos en círculo con SVG, rotación suave del resaltado. Props: `tonalidad`.
3. Plantilla `P6Circulo`, `id="P6-CirculoQuintas"`, ~18 s. Guion: aparece el anillo → se ilumina la tónica → se encienden IV y V con flechas → se muestran los tres nombres.
4. **Studio → Juan.** Render a pedido.

**Aprobada cuando:** Juan la reconoce como "su" círculo de quintas y el cambio de tonalidad gira todo bien.

## P7 · Carrusel de Instagram (imágenes fijas)
**Objetivo:** que `<Still>` genere diapositivas 1080×1350 con la estética de las plantillas de marketing.
**Referencia:** `MARCA.md` y el editor `EDITOR_IA` (los carruseles hoy se arman allí; esta prueba es opcional).

### Tabla de aprobación
| Diapositiva | Texto |
|---|---|
| 1 | Los 3 acordes más importantes |
| 2 | I · IV · V  (Do · Fa · Sol) |
| 3 | Comenta REGALO / Por un curso gratis de Armonía |
*(Juan puede cambiar cualquier texto.)*

### Pasos
1. `src/plantillas/Carrusel.tsx` con props Zod `{ numero, titulo, texto }` y diseño con la paleta; registrar **3** `<Still id="P7-Carrusel-1…3" width={1080} height={1350}>`.
2. **Studio → Juan.**
3. Render a pedido: `npx remotion still P7-Carrusel-1 out/stills/p7-1.png` (y 2, 3).
4. **No guardar nada en `FLYERS_CARROUSELES`** sin aprobación.

**Aprobada cuando:** las 3 imágenes se ven bien en celular y son editables desde el panel de parámetros.

**Cierre de la Sesión C:** actualizar `HOJA_DE_RUTA.md` (`Blues12`, `CirculoQuintas`, `Carrusel`) y el Registro.

---

# SESIÓN D — Rasgueo de chacarera y siguientes pasos (P8)

## P8 · Patrón de rasgueo de chacarera
**Bloqueo conocido:** los patrones de golpes viven **dentro de `APPS/BOMBO/bombo.js`**, no en un JSON, y la chacarera alterna 6/8 y 3/4. Primero se define el dato.

### Pasos
1. **Leer** `APPS/BOMBO/bombo.js` y `APPS/BOMBO/CLAUDE.md` (solo lectura) para ver cómo representa chacarera y zamba (agudo / grave, acentos).
2. **Preguntar a Juan** qué patrón quiere mostrar. En los reels 9 y 10 dice "**agudo, grave, grave** / abajo, abajo, arriba", contando tres.
3. **Proponer un formato** `datos/patrones/chacarera.json` (versión 1) con compás, pulsos y golpes `{ pulso, tipo: "agudo" | "grave", direccion: "abajo" | "arriba" }`, y **mostrárselo a Juan para aprobar** (tabla). No se modifica la app.
4. Componente `PatronRasgueo`: rejilla de 3 (o 6) tiempos con círculos agudo (azul/naranja suave) y grave (naranja fuerte), flechas abajo/arriba, **cursor que recorre al tempo**; props `patron`, `bpm`. Plantilla `P8-RasgueoChacarera`, ~20 s a 85 bpm (el tempo que usa Juan en el reel 10).
5. Studio → Juan; render a pedido.

**Aprobada cuando:** el patrón mostrado es el que enseña Juan.

## Después de las pruebas (decisiones que salen de ellas)
- **¿Quién produce los reels?** (resultado de P2). Si Remotion: pasar a la **Fase 2** de la hoja de ruta (plan JSON → reel, render en lote).
- **Nivel 2 de integración:** proponerle a Juan el botón "Exportar para video" en `DIAGRAMAS_MASTIL` (borrador del formato en `INTEGRACION_APPS.md`) y esperar su aprobación **antes** de tocar una app.
- Intros/outros y transiciones (**Fase 3**) cuando Juan pase el **logo**.
- Respaldo de `MARKETING/REMOTION_STUDIO` en un repo privado de GitHub (si Juan lo decide).

---

# SESIÓN E — App de marcas y primera animación sincronizada (decidida el 2026-11-01)

**Contexto:** el sistema no reconoce lo que Juan toca; hay que declararlo. Juan va a armar **una app lo más sencilla posible, solo para marcar los momentos** sobre el clip y exportar un JSON. Detalle y borrador del formato: `MARKETING/REMOTION_STUDIO/INTEGRACION_APPS.md` (sección "La app de marcas").
**Requisitos:** haber hecho al menos P1 y P3 (Sesión A) y P4 (Sesión B), porque se reutilizan `CampoArmonico`, `Mastil` y el tema de marca.

## E1 · Definir el formato (con Juan)
1. Mostrar el JSON de la **línea de tiempo versión 1** (ver Anexo E) y **aprobarlo en tabla**: qué campos, tipos de marca (`acorde`, `animacion`), formato del tiempo (segundos relativos al clip).
2. Decidir **dónde vive la app**: propuesta `MARKETING/REMOTION_STUDIO/herramientas/marcador/` (crear la carpeta al usarla). Pasarla a `APPS/` solo si Juan lo pide.
3. Elegir las **teclas** (propuesta: espacio = reproducir/pausar; 1 a 7 = grados del campo armónico; `M` = marca de animación; `Retroceso` = deshacer; flechas = ±1 s).

## E2 · Construir la app mínima
Una sola página (HTML + JS, sin dependencias ni internet, sin subir el video a ningún lado).
1. Elegir el clip desde la PC y reproducirlo (control de velocidad 0,5× / 0,75× / 1×).
2. Botones y teclas para marcar **acordes** (los de la tonalidad elegida, tomados de `datos/motor/triadas-juego.json`) y **marcas de animación**.
3. Lista de marcas **editable** (tiempo, acorde, borrar) y clic para saltar a esa marca.
4. **Guardar** el JSON en `MARKETING/REMOTION_STUDIO/datos/lineas-de-tiempo/<video>.json`.
5. Probarla con Juan: **marcar el clip 1** (vivo 1, 07:22–07:53). Medir cuánto tarda marcar un clip de 30 s.
6. **Aprobada cuando:** Juan marca un clip en pocos minutos y el JSON sale como lo acordado. Ninguna app ni la web se tocó.
*(Opcional, después: "pre-marcación" desde las palabras que Juan dice en voz alta, usando la transcripción.)*

## E3 · Primera animación sincronizada ("cosas lindas")
1. **Brief de estilo (se aprueba antes de animar):** mostrar a Juan una tabla con las ideas de animación y que **elija** cuáles quiere. Ideas: acorde que se **ilumina** con un resplandor naranja `#FF7A1A`; nombre del acorde que entra con suavidad; **puntos del mástil que se desplazan** de una posición a la siguiente con `spring`; número de grado (I, IV, V) que aparece al ritmo; trazo dibujado a mano para señalar una nota (rough-notation); transición suave entre un acorde y otro. **Sin sonido.** Nada de esto entra sin su aprobación.
2. Crear `src/plantillas/AcordesSincronizados.tsx` que **lee la línea de tiempo**, ubica el acorde activo en cada momento y muestra los gráficos (reutiliza `Mastil` y `CampoArmonico`). Las notas salen del motor.
3. Registrar `id="E3-AcordesSincronizados"`, 1080×1080, duración con `calculateMetadata` según el clip.
4. **Studio → Juan**, con el clip debajo para juzgar la sincronía **mirándolo** (yo no puedo escuchar el audio).
5. Ajustar tiempos desde la app de marcas o a mano en el JSON, y repetir hasta que se vea bien.
6. Render a pedido, en dos versiones: **dentro del reel** y **capa transparente** (ProRes 4444) para DaVinci.

## E4 · Escalar
- **Todos los reels** de un video (lote): un JSON por reel.
- **Videos de cursos más largos:** una línea de tiempo con muchas marcas dividida en tramos; evaluar pre-marcar con la voz o con la guía de la clase para no marcar 20 minutos a mano. Antes de arrancar, medir tiempo de render por CPU en un tramo y estimar el total.
- Registrar en `HOJA_DE_RUTA.md` (Fase 4b) y actualizar el catálogo.

---

# Anexos

## Anexo E · Línea de tiempo de acordes (versión 1, borrador)
```json
{
  "version": 1,
  "video": "vivo 1.mp4",
  "inicio": "07:22.0",
  "tonalidad": "C-mayor",
  "marcas": [
    { "t": 2.4, "tipo": "acorde", "acorde": "C", "forma": "tonica-cuerda-5" },
    { "t": 5.0, "tipo": "acorde", "acorde": "F", "forma": "tonica-cuerda-4" },
    { "t": 7.4, "tipo": "animacion", "nombre": "mostrar-mastil" }
  ]
}
```
- `t`: segundos desde el inicio del clip. `acorde`: nombre en cifrado americano, como el motor. `forma`: la posición que muestra el mástil (se aprueba en tabla). Las **notas no se guardan**: salen de `MOTOR_TEORIA`.
- Formato **versionado**: si cambia, sube `version`.

## Anexo A · Sincronizar datos del motor (solo lectura)
`scripts/sincronizar-datos.mjs`:
- **Origen:** `..\..\MOTOR\data\` (relativo a `MARKETING/REMOTION_STUDIO`).
- **Archivos a copiar:** `chord-formulas.json`, `chord-shapes.json`, `intervals.json`, `scale-catalog.json`, `progression-grammar.json`, `top-progressions.json`, `triadas-juego.json`.
- **Destino:** `datos/motor/` (crear al usarla).
- Escribir `datos/motor/_origen.json` con la **fecha**, la ruta de origen y el **hash SHA-256** de cada archivo; avisar a Juan si cambió alguno desde la última copia.
- **Nunca editar** los archivos copiados; si hay algo que corregir, es en `MOTOR_TEORIA`, con su proceso de chequeo.
- Ejecutar con `node scripts/sincronizar-datos.mjs`.

## Anexo B · Conversor de transcripción a subtítulos de Remotion
`scripts/transcripcion-a-captions.mjs <transcripcion.json> <inicio_s> <fin_s> <salida.json> [plan.json]`
- Entrada: JSON de `faster-whisper` (`segments[].words[] = {w, start, end}`, tiempos en segundos del video original).
- Selecciona palabras con `start ≥ inicio − 0,05` y `end ≤ fin + 0,15` (mismo criterio que `render_reel.py`).
- Aplica los `reemplazos` del plan (palabra o frase → texto final).
- **Resta `inicio`** para que los tiempos sean relativos al clip recortado.
- Salida: arreglo de `{ text: " palabra", startMs, endMs, timestampMs, confidence: null }` (**el espacio inicial es obligatorio**).

## Anexo C · Medidas de la marca para el lienzo 1:1 (de `reels/scripts/estilo.json`)
| Concepto | Valor |
|---|---|
| Lienzo | 1080×1080; video 16:9 de 1080×608 centrado; barras de 236 px |
| Título | etiqueta 38 px; título 60→38 px, máx. 900 px; `x=40`; duración 4,2 s; entra 0,5 s; sale 0,5 s |
| CTA | Verdana Bold 44→28 px, tracking 3, máx. 960 px, centrado; últimos 3 s; fundido 0,35 s |
| Marquesina | Verdana Bold 30 px, tracking 3, relleno 24×11, `x=60`, 20 px del borde inferior, caja `#F5F5F5` con texto vaciado |
| Subtítulos | Calibri Bold 100 px, `#F5F5F5`, máx. 3 palabras, ancho máx. 1000 px, centro a 43 % de la barra (28 % con marquesina), sombra suave |
| Paleta | `#0B0F19` `#121826` `#1B1F2B` `#23202A` `#FF7A1A` `#FF9B33` `#F5F5F5` `#A0A7B4` |

## Anexo D · Comandos útiles
```
cd "C:\Users\dell\Desktop\ESCUELA DE GUITARRA\MARKETING\REMOTION_STUDIO"
npx remotion studio                       # vista previa
npm run lint                              # eslint + tsc
npx remotion add <paquete>                # instalar con la versión correcta
npx remotion still <Id> <png> --frame=N   # una imagen fija (solo a pedido)
npx remotion render <Id> <salida>         # video (solo a pedido)
node scripts/sincronizar-datos.mjs        # copia de datos del motor
```

## Registro de este plan
- 2026-11-01 · Plan escrito. Ninguna prueba hecha todavía. Pendientes de Juan: tipografía, logo, respaldo en GitHub, sonido, LUT, orden de las pruebas (se proponen valores por defecto en el checklist de arranque).
