# METRICAS — medir el camino del cliente, de la red social a la venta

## Qué es / dónde vive
Sistema de Juan para medir qué funciona (la web con Google Analytics y su base; Meta cuando se rehaga), planificar contenido y aprender de lo publicado. **Reiniciado el 13/11/2026** (la línea de base empieza ese día). **Meta reconectada el 16/11/2026** con tokens nuevos y métricas de Instagram funcionando. El contenido sigue el plan de 90 días de la membresía (`../MARKETING/docs/Membresia-90-Dias.pdf`). Estado: `ESTADO.md`.

**Sistema que aprende:** `../TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md` y `../TRABAJO/APRENDER/APRENDIZAJES.md`. Cada vez que Juan pasa un informe: actualizar `campanas/` y proponer tarjetas; él decide qué se confirma. Las tarjetas anteriores al 13/11/2026 son del período de prueba.

## Qué NO tocar
- `.env` (token y App Secret): no leerlo, no mostrarlo, no copiarlo a ningún archivo ni al chat. Los scripts enmascaran los tokens.
- `MARKETING/EDITOR_IA/reels/`, `EXPORT/`, `APPS/GENERADOR_CONTENIDO/panel-guitarra/data`, `ANALISIS_OFERTA/entradas`: solo lectura.
- La web (`JNGUITARRA_V2`) solo con aprobación de Juan, siguiendo `docs/reglas/metricas.md`; nunca pagos, mail ni login.
- No se descargan comentarios ni nombres de seguidores.

## Reglas de esta área
- **Hacer exactamente lo que Juan pide.** Si algo conviene sumar o sacar, se le **avisa y se le pregunta antes**; no se arma «por las dudas» (regla de oro del `CLAUDE.md` raíz).
- **Siempre explicarle a Juan cómo se hace** y qué se puede hacer (aprende de a poco); cada dato marcado **confirmado** o **a comprobar**.
- Publicar, programar, responder o cualquier acción en las redes: **solo con OK explícito de Juan, cada vez**. **Reels (Juan, 13/11/2026):** Claude arma la plantilla de envíos (archivo, texto, hashtags, palabra a responder, fecha) y **Juan revisa y aprueba cada reel, cada día, antes de que salga** (desde el panel de EDITOR_IA) o lo sube a mano; nada sale sin esa revisión del día y Claude nunca publica por su cuenta. Comentarios, mensajes, anuncios y cualquier otra acción en redes: OK explícito de Juan, cada vez.
- Español en código y comentarios.

## Antes de crear contenido o tomar métricas
**Leer `LO_APRENDIDO_METRICAS.md`** (01/12/2026): qué fuente se toma cómo (Google Analytics YA está enlazado), qué aprendimos de YouTube, web y Tiendup, y cómo actuar en el próximo contenido.

## Medir historias y tandas de venta
**Seguir `FLUJO_MEDICION_HISTORIAS.md`** (receta del 20/11/2026: qué anotar antes de subir, cuándo correr `MEDIR_HISTORIAS.bat`, el prompt para Meta AI, ventas de Tiendup, cómo se cierra y la línea de base del libro). No volver a preguntarle a Juan lo que ya está resuelto ahí.

## Herramientas de esta área (registro completo: `../HERRAMIENTAS.md`)
Los scripts **siguen** y la conexión con Meta ya está rehecha (16/11/2026). Todos en `scripts/`, solo leen, Python con `python -I`. Variables del `.env`: `META_ACCESS_TOKEN`, `PAGE_ID`, `INSTAGRAM_BUSINESS_ACCOUNT_ID`, `GRAPH_API_VERSION`.
- `meta_diagnostico.py`: qué funciona hoy → `datos/capacidades.json`.
- `meta_descargar.py`: publicaciones, seguidores, métricas de página y **audiencia de Instagram** (edad, género, país: `audiencia.json`) → `datos/meta/`. No baja texto de comentarios ni nombres. Facebook no entrega la edad por la API.
- `meta_historias.py` (20/11/2026): lee las historias VIVAS de Instagram (alcance, vistas, respuestas, compartidos, toques adelante/atrás/salir) y guarda una foto por corrida en `datos/meta/historias.json`. **Hay que correrlo mientras duran (24 h)**: `python -I scripts/meta_historias.py`. No da clics del sticker de link ni votos de la encuesta (sacar captura en la app).
- `tiendup_ventas.py` (20/11/2026): lee los pedidos de Tiendup por su API pública (`X-API-Key`; clave y URL en `.env`: `TIENDUP_API_KEY`, `TIENDUP_API_URL`) y guarda un resumen SIN nombres ni mails en `datos/meta/tiendup_pedidos.json`. Entrega ventas, no visitas. Doble clic en `VER_VENTAS_TIENDUP.bat`.
- `meta_importar_csv.py`: suma los CSV de Meta Business Suite (`datos/*.csv`) sobre las publicaciones, por ID.
- `ga4_descargar.py` (01/12/2026): lee Google Analytics 4 con la cuenta de servicio (rol Lector). Clave en `METRICAS/ga-clave.json` (git la ignora; no abrirla) y `GA4_PROPERTY_ID` en `.env`. Guarda fuentes, páginas, eventos, dispositivos, campañas y páginas de venta en `datos/ga4/` y una copia fechada en `datos/ga4/historial/`. Firma con el `openssl` de Git (sin instalar nada). `python -I scripts/ga4_descargar.py [--dias 30] [--diagnostico]`. Línea de base: `LINEA_DE_BASE_2026-12-01.md`.
- La web baja «Para Claude (.md)» desde Métricas.

## Cómo probar
`python -I -m unittest discover scripts` (pruebas con respuestas falsas de Meta) y buscar que el token no aparezca en ningún archivo (`datos/` no debe contener `EAA` ni `IGAA`).
