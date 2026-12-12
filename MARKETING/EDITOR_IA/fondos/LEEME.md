# Fondos de imagen para cursos, flyers e intros (guía de Juan)

Sirve para tener **fondos con la estética de tu marca** (oscuro, azul noche, brillo naranja) y con **espacio libre para escribir el título encima**. Los generás en Gemini (o donde quieras); estos scripts arman el prompt y ordenan las imágenes.

## Paso a paso
1. **Pedir el prompt.** En una terminal parada en `MARKETING/EDITOR_IA`:
   `python -I fondos\prompt.py cursos --formato 16:9 --espacio izquierda --variante 1`
   Te lo muestra y **ya queda copiado** para pegar. (`--lista` muestra todos los temas y variantes.)
2. **Pegarlo en Gemini** y generar. Si Gemini te deja elegir la proporción (AI Studio la tiene), elegí la misma del prompt (16:9, 9:16…). Probá varias veces: cada vez sale distinto.
3. **Bajar las que te gusten** y guardarlas en `fondos\entrada\`.
4. **Ingresarlas:**
   `C:\Users\dell\tools\whisper\.venv\Scripts\python.exe -I fondos\ingresar.py cursos --variante 1`
   Las recorta a **16:9, 9:16, 1:1 y 4:5** (también `--formatos 16:9,9:16` si querés menos) y las deja en `fondos\listos\`. El original queda en `fondos\listos\originales\` y todo anotado en `fondos\registro.json` (tema, fecha, prompt).
5. **Que aparezcan en Medios del editor:** agregá `--a-medios` y `--titulos "Título 1|Título 2"` al paso 4 (en el orden en que las generaste) y después corré `editor\ACTUALIZAR_RECURSOS.bat`. Quedan en la pestaña **Medios** (buscá «fondos»). También podés usar el botón **＋ Agregar carpeta…** de Medios para cargar una carpeta cualquiera, sin pasar por el script.
6. **Usarlas:** en `editor/` como **foto de fondo de una lámina** (pestaña Medios), o como fondo de una escena de video.

## Opciones del prompt
- **Tema:** `cursos`, `venta` (flyers y reels de venta), `intro` (intros de video) y `madera` (la boca de la guitarra, vetas y reflejos en primer plano: ahí sí puede verse la guitarra).
- **Espacio libre:** `izquierda`, `derecha`, `centro`, `arriba`, `abajo` o `ninguno`.
- **Formato:** `16:9`, `9:16`, `1:1`, `4:5`.
- Las variantes y la estética de marca están en `recetas.json`: se editan ahí.

## Lo que hay que saber
- Si la imagen que bajás no tiene la proporción pedida, el script **avisa** cuánto recorta; si es mucho, volvé a pedirla en el formato correcto.
- Gemini suele entregar imágenes de 1024 px: para pantalla completa se **amplían**; en fondos suaves casi no se nota.
- Los prompts piden **sin texto y sin personas**, y **sin instrumentos** salvo el tema `madera`, que muestra la guitarra solo en primer plano (la boca, las vetas). La IA falla con manos y guitarras enteras: para mostrarte tocando usás tus fotos y videos.
- Nada de esto se sube a git: las imágenes están excluidas; solo viaja el registro de texto.
