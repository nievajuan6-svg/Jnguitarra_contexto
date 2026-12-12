# REMOTION_STUDIO — guía corta para Juan

**Para qué sirve:** armar videos y animaciones con código, verlos y editarlos antes de renderizar.
Se usa para tres cosas: poner **gráficos y plantillas sobre un video** que ya editaste, hacer **un video entero** (el primero: venta del libro) y hacer **piezas sueltas**. Sale `.mov` con transparencia (para DaVinci) o `.mp4`.

## Cómo se usa
1. Doble clic en **`INICIAR_STUDIO.bat`** → se abre el Studio en el navegador (`localhost:3000`). Cerrar la ventana negra lo apaga.
2. A la izquierda elegís la composición; en el medio ves la animación; abajo, la línea de tiempo; a la derecha, los campos para cambiar textos y valores.
3. **Renderizar** solo cuando vos lo pidas.

## Carpetas
| Carpeta | Qué hay |
|---|---|
| `src/` | El código de las composiciones (lo toca Claude) |
| `proyectos/` | Un archivo `.json` por video (textos, tiempos, imágenes). *Se crea al usarla* |
| `entradas/` | Videos exportados de DaVinci sin gráficos, para ponerles gráficos encima. *No va a git* |
| `salidas/` | Lo renderizado. *No va a git* |

## Estado (2026-11-15)
Recién mudado desde `EDITOR_IA/remotion`. Todavía no hay plantillas hechas: lo próximo es la **prueba técnica**, la **ficha REMOTION** dentro de EDITOR_IA y la **plantilla de venta del libro**. Detalle en `CLAUDE.md`.
