# Marca personal: Juan Nieva · Escuela de Guitarra (jnguitarra)

Kit de marca para videos, reels, carruseles, flyers y miniaturas. **Se va completando de a poco**; lo que figura como *pendiente* todavía no está decidido.
Los textos y el tono los escribe Juan: acá solo se ordenan las decisiones visuales.

## Lo decidido
| Elemento | Decisión | Fuente |
|---|---|---|
| **Logo** | Monograma **JNG**: cuadrado naranja redondeado `#FF7A1A` con letras `#0A0E1A`. Simple, sin diseñador gráfico todavía. | `JNGUITARRA_V2/public/favicon.svg` |
| **Color de acento** | **Naranja `#FF7A1A`** (no el amarillo de las miniaturas viejas) | Juan, 2026-11-01 |
| **Paleta** | `#0B0F19` fondo · `#121826` fondo 2 · `#1B1F2B` superficie · `#23202A` suave · `#FF7A1A` naranja · `#FF9B33` naranja 2 · `#F5F5F5` texto · `#A0A7B4` texto 2 | `paletajnguitarra.png` |
| **Fotos de Juan** | `TECNOLOGIA/JNGUITARRA_V2/public/imagenes/juan/` (9 webp de estudio, **fondo blanco**) | Juan |
| **Estilo de las piezas** | Fondo negro con cuadrícula tenue y brillo naranja, cabecera con el monograma JNG y "JUAN NIEVA • ESCUELA DE GUITARRA", foto en tarjeta redondeada con borde naranja (`EDITOR_IA`). Es el **Estilo A**. El **Estilo B** (minimal: oscuro, sin bordes, translúcido, casi sin naranja; mismas funciones, otra estética) está en revisión de Juan. | Juan, 2026-11-01 |
| **Web** | `jnguitarra.com` · Instagram/YouTube: `@juan.nieva.guitarrista` | Juan |
| **Piezas de video** | Etiqueta naranja + caja oscura, CTA con palabra clave, marquesina de la web | `reels` |

## Tipografía
- **Decidido por Juan (2026-11-01):** **Montserrat** (la de la web) en negrita para títulos y **Calibri** (la que Juan ya usa) para textos de apoyo y subtítulos.
- Los reels usan hoy Calibri (subtítulos), Segoe UI (títulos) y Verdana (CTA y marquesina).
- Calibri es de Microsoft: sirve para imágenes hechas en la PC de Juan, no para la web.

## Estructura de una pieza (aprendida de una referencia de otro profesor, **solo como estructura**, no como identidad)
1. **Foto de Juan** con la guitarra, bien recortada y con buena luz.
2. **Titular grande, blanco, con una sola frase resaltada en naranja.**
3. **Una línea de apoyo** más chica.
4. **Pie fijo** en cada lámina: contador "01 / 07" y una invitación en naranja ("DESLIZA →").
5. **Cabecera de marca:** monograma JNG + "JUAN NIEVA • ESCUELA DE GUITARRA".
6. **Cierre** con la palabra clave (REGALO, CHACARERA, MAGIA) y la pastilla de la web.

## Fotos: lo que hay que saber
- Las de la web son de estudio con **fondo blanco**: un fondo negro a pantalla completa no combina. Se resuelve con una **tarjeta redondeada con borde naranja**.
- Resolución: 1600×900 (3 fotos), 900×1599, 800×450, 720×1279, 640×853, 640×1137 y 1280×720. Son versiones **comprimidas para la web**: para flyers o impresión conviene pedir los originales.
- Las miniaturas de YouTube usan fotos del propio video (ej. `CAGED.png`, 1920×1080).

## Formatos previstos (cada uno con plantilla en Remotion, ver `MARKETING/REMOTION_STUDIO/HOJA_DE_RUTA.md`)
Reel 1:1 (hecho) · Carrusel de Instagram (4:5 1080×1350 o 1:1) · Flyer · Miniatura de YouTube 1280×720 · Historia / reel 1080×1920 · Portada de curso (16:9, el editor la hace a 1600×900; la web la muestra a 800×450) · Portada de libro vertical · Imagen para compartir el link 1200×630 · Intro y cierre de video. **Todos los tamaños de imagen están en `EDITOR_IA`** (`js/formatos.js`).

## Proceso: 2 carruseles y flyers por video o serie
Para **cada video largo o serie de reels**, Claude propone **2 carruseles y 2 flyers** con el tema de ese video:
1. Leer la transcripción y elegir los temas (como en los reels).
2. Armar la **tabla de aprobación** (láminas, titular, apoyo, visual, de dónde sale cada dato) y mostrar un **boceto de portada**.
3. Juan aprueba o corrige; recién ahí se arma en Remotion.
4. Se exporta solo si Juan lo pide. Nada de fechas, precios ni ofertas inventadas.
Ejemplo hecho: `reels/trabajo/vivo-1/carruseles-y-flyers.md`.

## Herramienta y miniaturas viejas
- Las piezas se arman con **`editor/`** (HTML en la PC de Juan, con los mismos componentes y estilos siempre; Biblioteca de láminas guardadas, plantillas por categoría, deshacer con Ctrl+Z). Guía: `editor/LEEME.md`.
- **Fotos de Juan catalogadas:** 47 (9 de la web + 38 de sus videos) con título, etiquetas y el tema original del archivo. `editor/fotos/CATALOGO_FOTOS.md`.
- **Miniaturas anteriores:** Juan dijo que **algunas no le gustan** y confirmó que **"El machete armónico" no**. No se toman de referencia de estilo hasta que diga cuáles sí (las 6 miniaturas ya diseñadas quedaron marcadas en `catalogo.json`).
- **Segundo estilo descartado (2026-11-01):** Juan descartó el estilo de fondo claro con marco de papel ("no me gusta nada, es difícil de incorporar con mi estilo actual"). No proponerlo de nuevo. A pedido suyo se armó un **nuevo Estilo B, claro con naranja**, con los mismos elementos que el A (misma paleta, monograma, tarjetas y tipografía; sin texturas ni marcos), para que lo revise.

## Pendiente
- [x] Formato **4:5** (2026-11-01). Estilo A aprobado (negro y naranja).
- [ ] **Revisar el Estilo B** (minimal: rehecho el 2026-11-01 con componentes propios, tras dos intentos que no le gustaron) y decidir si queda, se ajusta o se descarta.
- [x] Tipografía: Montserrat + Calibri (2026-11-01).
- [ ] Bloque "JUAN NIEVA • ESCUELA DE GUITARRA" como archivo (SVG/PNG) y reglas de uso del monograma.
- [ ] Originales de las fotos en alta resolución.
- [ ] Identidad: a quién le habla, promesa y tono (7 preguntas, a escribir por Juan).
- [ ] Reglas de qué sí y qué no.
