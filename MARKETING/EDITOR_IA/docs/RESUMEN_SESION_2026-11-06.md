# Resumen de la sesión del 2026-11-06 (para retomar en otra sesión)

Leer esto primero si se continúa el trabajo. Todo lo de abajo está además en `BITACORA.md`, en los `CLAUDE.md` correspondientes y en los planes. **No se movió ni se borró nada que Juan estuviera usando.** Hay cambios **sin commit** (de hoy y de sesiones anteriores): conviene hacer commit antes de reordenar el repo.

## 1. Qué se hizo hoy

### A. Plan para ordenar toda la empresa (solo documento)
- `PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` (raíz de ESCUELA DE GUITARRA) reescrito: áreas (DIRECCION, PRODUCTO, MARKETING, TECNOLOGIA, METRICAS, SOPORTE, ADMIN, ARCHIVO), máximo 3 niveles, árbol de `CLAUDE.md`, scripts por área, protocolo de respaldo de videos, fases 0 a 7 con OK de Juan.
- Hecho a partir de un inventario de solo lectura de todo el escritorio. Decisiones de Juan: `04_CODIGO/otros/*` → `C:\Users\dell\Desktop\JUAN\PROYECTOS IA`; lo pesado y terminado → Drive/disco externo.
- La sección 8 («Desarrollo con IA») quedó **vacía a propósito**: falta auditar lo ya hecho y buscar afuera solo lo que no se conoce.

### B. Editor de imágenes (`editor/`)
- Plantilla **«En blanco»** = lámina realmente vacía.
- Botón **Exportar** junto a «Guardar componente» + ítem «Componente seleccionado…» en el menú Exportar: diálogo (nombre, duración, ¿reutilizable o de un proyecto?), **Descargar PNG** y **Copiar pedido para Claude**. `compSolo(b)` exporta el componente solo pero en el mismo lugar que en la lámina.
- Casilla **«Reutilizable»** al guardar un componente; la Biblioteca los muestra primero; la ficha Videos le indica a Claude que los renderice solos.
- `?prueba=todo` → **541 comprobaciones, 0 fallas**.
- Archivos tocados: `editor/js/editor.js`, `plantillas.js`, `pruebas.js`, `css/editor.css`, `editor/CLAUDE.md`, `video/video.html`, `video/CLAUDE.md`.
- Nuevo `video/herramientas/exportar_componente.py` (un comando: PNG si es fijo, `.mov` ProRes 4444 si se mueve; reutilizable → `EXPORT/DAVINCI/_reutilizables` + `video/componentes/INDICE.md`; proyecto → `EXPORT/DAVINCI/<proyecto>/graficos/`; reconoce `YA_EXISTE` y `PARECIDO`). Probado de punta a punta en una carpeta temporal.
- **Se va a adaptar** (el editor nuevo hace los componentes solo en PNG).

### C. Plan del editor de video propio: `docs/PLAN_EDITOR_IA_V2.md`
- Tres pantallas: **GUION · VIDEOS (editor con línea de tiempo + Mástil + componentes) · IMÁGENES (sin animación)**. DaVinci queda para el ajuste final y el render.
- Revisión de pesos y formatos: el problema del `.mov` largo es que **nadie calcula la duración**; la solución es partir en fases (PNG fijo + `.mov` cortos solo de lo que se mueve). Detalle en §12.
- Se analizó el `.fcpxml` real que Juan exportó de DaVinci (`CRUDOS/ARMONIA 01/Armonia Aplicada 100 Modulo 1 v2.fcpxml`): ver §12.1. Hallazgo clave: DaVinci **importa PNG fijos** y **exporta sus animaciones como fotogramas clave**; no exporta marcadores ni subtítulos.

### D. GUION que aprende: voz, avatar, temas y dudas (`guion/voz/`)
- `AVATAR.md` (cómo escribir como Juan: landing, FAQ, descripciones; **voseo**), `VOZ_Y_ESTILO.md` v1, `TEMAS_Y_DUDAS.md`, `FUENTES.md`, `PROYECTO_FUTURO.md`.
- Scripts (0 tokens): `analizar_voz.py`, `extraer_voz_juan.py`, `analizar_temas.py`.
- Fuente grande: `guion/notas gemini/` (401 `.docx` de Meet). De ahí salieron **2,36 millones de palabras de Juan** en 345 clases, más sus dudas y los resúmenes por clase, sin nombres. Resultado en `guion/voz/corpus/` (**fuera de git**).
- `.gitignore` ahora excluye `guion/notas gemini/` y `guion/voz/corpus/` (datos de alumnos).
- Enlazado desde `CLAUDE.md` raíz (regla: «textos en la voz de Juan → leer `AVATAR.md`») y desde `guion/CLAUDE.md`.

## 2. Decisiones de Juan (vigentes)
- Voseo, nunca tuteo, en sus textos.
- Editor propio; DaVinci solo para el final. Servidor local sí (liviano, solo para esto).
- El proyecto de cada video vive en `CRUDOS/<curso>/`; `EXPORT/` es solo para lo que sale de DaVinci.
- Componentes solo PNG; animaciones en DaVinci o como fotogramas clave del `.fcpxml`; acordes como `.mov` cortos.
- Gráficos de guitarra también en IMÁGENES y carruseles.
- Los archivos del curso de Armonía **no se mueven** hasta que él lo diga; sirven como caso de prueba.
- Reglas permanentes: no agregar nada que no pidió; explicar paso a paso; acciones en redes solo con su OK.

## 3. Qué tener en cuenta al reordenar el repo
- **Rutas absolutas** que se rompen al mover: el `.fcpxml` v1 y el `v2` (`file://localhost/C:/Users/dell/…`), proyectos de DaVinci, `exportar_componente.py` (usa `EXPORT/DAVINCI` por la ruta del repo), `analizar_voz.py` (lista `SOLO_JUAN`) y `FUENTES.md`. Ver las 13 + 18 + 17 rutas listadas en el plan de ordenar.
- **Carpetas nuevas de hoy:** `guion/voz/` (versionada, salvo `corpus/`), `guion/notas gemini/` (ignorada). La ruta `guion/notas gemini/` tiene datos personales: moverla a un lugar privado al reordenar (`SOPORTE/` o fuera del repo).
- `CRUDOS/ARMONIA 01/` contiene guiones, transcripciones, subtítulos, `v2.fcpxml` y un `.py`: no es solo grabaciones. Al ordenar, sacarlos de `CRUDOS/` (a `PRODUCTO/` o al proyecto del curso) sin romper las rutas de arriba.
- Rutas citadas que ya no existen en `CLAUDE.md` raíz: `_basura_revisar`, CSV de contraseñas en `01_NEGOCIO`, `_archivo/JNGUITARRA_V1`.
- Hacer commit antes de mover nada (5 repos/carpetas con cambios sin respaldo; ver plan de ordenar).

## 4. Qué sigue (en orden)
1. **Reordenar el repo** (otra sesión, con el plan de ordenar, fase por fase).
2. **Etapa 0 del editor:** `.fcpxml` mínimo para probar en DaVinci (PNG con fotogramas clave + `.mov` corto con alfa), ~30 min.
3. **Etapas 1 a 4 y 7 del editor:** leer la v1/v2, línea de tiempo, reproducir, editar cortes, capas PNG + presets, exportar `.fcpxml`. Luego acordes (5) y subtítulos (6). Meta: terminar un módulo del curso con el flujo completo.
4. **Voz y temas:** Juan confirma sus temas fuertes y las dudas (`TEMAS_Y_DUDAS.md` §5); convertirlas en FAQ, reels «X vs. Y» y ejercicios; sumar módulos 2-6 y reels al perfil.
5. **Decisiones pendientes:** qué hacer con la lista de tamaños del menú Exportar de IMÁGENES; dónde van los gráficos de guitarra en carruseles; regenerar o no el `notes.json` del generador viejo con todo el material nuevo.

## 5. Cómo retomar
- Leer: este archivo → `docs/PLAN_EDITOR_IA_V2.md` (§10b, §12) → `guion/voz/AVATAR.md` si hay textos → `PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md` si se reordena.
- Probar el editor de imágenes: `editor/editor.html?prueba=todo` (debe terminar en `RESULTADO: OK`).
- Probar los scripts de voz (cuando se sumen notas): `python guion\voz\extraer_voz_juan.py` y luego `analizar_temas.py`.

## 6. Actualización (noche): el editor de video ya está construido
`edicion/` (ficha Videos): B0 a B9 del plan hechos. Se abre con `INICIAR_EDITOR.bat`; guía en `edicion/LEEME.md`, ficha técnica en `edicion/CLAUDE.md`. El proyecto del módulo 1 ya está importado de su v2: `CRUDOS/ARMONIA 01/proyecto.json` (29:13:10). IMÁGENES quedó sin animación y con un solo Exportar. **Antes de usarlo la primera vez:** pasar los datos del modo archivo con `migrar_datos.html`. **Sin verificar:** reproducción real con audio, cómo importa DaVinci los fotogramas clave y los `.mov` generados, y los atajos marcados «?». Sigue pendiente (por separado): reordenar el repo y la sección 8 del plan de ordenar (desarrollo con IA).

