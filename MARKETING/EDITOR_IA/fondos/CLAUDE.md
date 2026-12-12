# fondos/ — fondos de imagen con la marca (prompts + recorte)

## Qué es
Sistema chico para generar **fondos** (cursos, flyers, reels de venta, intros) con un generador externo (por ahora **Gemini**, a mano) y dejarlos listos para el editor y los videos. Guía de Juan: `LEEME.md`. Propuesta de fondo: `docs/PLAN_VIDEOS_VENTA_E_INTROS.md`.

## Qué hay
| Archivo | Responsabilidad |
|---|---|
| `recetas.json` | Estética de marca (`MARCA.md`), lo que **nunca** debe aparecer, formatos (px), zonas de espacio libre y **temas con variantes**. Se edita ahí, no en el código. |
| `prompt.py` | Arma el prompt (`tema` + `--formato` + `--espacio` + `--variante`), lo guarda en `ultimo_prompt.txt` (UTF-8) y lo copia al portapapeles. Solo biblioteca estándar: `python -I`. |
| `ingresar.py` | Toma `entrada/*` (png/jpg/webp), recorta a cada formato (`ImageOps.fit`, `--foco`) y guarda PNG en `listos/`; mueve el original a `listos/originales/`; anota en `registro.json` (con el prompt). Necesita Pillow: **Python del venv de Whisper con `-I`** (`C:\Users\dell\tools\whisper\.venv\Scripts\python.exe`). `--a-medios` (+ `--titulos "a|b|c"`) además copia cada imagen como JPEG a `editor/fotos/fondo-<título>.jpg`, la anota en `editor/fotos/catalogo.json` (`tema:"Fondos"`, etiquetas, `texto:"izquierda"`) y avisa que hay que correr `editor/herramientas/construir.py`. Las imágenes se procesan en el orden en que se generaron. `--base` solo para pruebas. |
| `entrada/`, `listos/`, `registro.json` | Se crean al usarlo. Las imágenes no van a git (`.gitignore` ya excluye png/jpg/webp); el registro es texto. |

## Reglas
- Los fondos **no llevan texto, personas, manos ni instrumentos** (la IA los hace mal), **salvo el tema `madera`** (pedido de Juan, 2026-11-05: la boca de la guitarra y el veteado en primer plano, con su propia lista `nunca` en `recetas.json`); lo que muestra a Juan tocando son **sus fotos y videos**.
- Estética: la de `MARCA.md` (negro azulado `#0B0F19`, naranja `#FF7A1A`/`#FF9B33`). No proponer fondos claros ni de papel.
- Cada imagen que entra a una pieza la **aprueba Juan**. No agregar temas ni variantes sin preguntarle.
- Si algún día se usa Cloudflare Workers AI (FLUX schnell, gratis con límite): **el token va solo en un `.env` de Juan**, nunca en el chat ni en git; el mismo `prompt.py` alimenta ese camino.
- Mirar cada imagen antes de dársela como lista: Claude puede ver las de `listos/`, pero **la aprobación visual es de Juan**.

## Cómo probar
`python -I fondos\prompt.py --lista` y un ingreso de prueba con `--base <carpeta temporal>` (ver `LEEME.md`). Sin pruebas automáticas todavía.
