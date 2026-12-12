# metricas/ — pestaña MÉTRICAS de EDITOR_IA (MVP, 16/11/2026)

Pedido de Juan: **algo simple, minimalista, con barras y líneas**, para ver rápido si lo que hace funciona (recorrido del cliente, reels, contenido), más allá de lo que Claude le sugiera. Primero la pestaña (previsualizar); **después** se muda la carpeta `METRICAS/` a EDITOR_IA (aún no: la pestaña lee `METRICAS/` donde está).

## Qué muestra (de arriba abajo)
1. **5 números**: reels publicados en Instagram, vistas de esos reels, vistas en Facebook, seguidores IG y FB — últimos 7 días contra los 7 anteriores (▲ verde / ▼ rojo).
2. **Alcance**: columnas = vistas de los reels publicados cada semana (IG, 12 semanas); línea = vistas por día de la Página de Facebook (60 días).
3. **Reels**: últimos 12 de Instagram y últimos videos de Facebook (siempre juntos: regla 9), y los 5 con más vistas en 90 días (los viejos virales no entran).
4. **Audiencia**: edad en Instagram (seguidores / interactuaron). Facebook no la da la API (nota con las capturas de Juan del 16/11).
5. **Recorrido del cliente, semana a semana**: Vistas (Meta) → Visitas web (**Google Analytics, automático**) → Mails → Cuentas → Compras, con el % de cada paso respecto del anterior. **Mails, cuentas y compras las carga Juan una vez por semana** (formulario; se guardan en `METRICAS/datos/web/semanal.json`, que solo escribe este panel). Si Juan escribe un número en «Visitas a la web», ese manda sobre el de Analytics.
6. **¿De dónde llega la gente a la web?** Barras por origen (utm) de los últimos 28 días, de Google Analytics.

## Reglas de lectura
- Las vistas de un reel de Instagram son las **acumuladas hoy** de los reels publicados en esa semana (no las ocurridas esa semana). Las de Facebook (`page_media_view`) sí son por día.
- **Alcance ≠ venta** (el embudo lo muestra paso a paso, sin deducir ventas del alcance).
- Los datos de Meta son una **foto** (`datos/meta/*.json`, bajada con `METRICAS/scripts/meta_descargar.py`). Si tienen más de 2 días, la pantalla avisa. El botón «Actualizar» **no existe** (no se pidió): hoy lo corre Claude.
- Fechas del archivo de Facebook: **MES/DÍA/AÑO** (viene en inglés; hay fechas como 10/31/2026).

## Archivos
`metricas_api.py` (lee `METRICAS/datos/meta/` y Google Analytics, resume y guarda la semana; rutas `GET /api/metricas/resumen`, `POST /api/metricas/semana`), `metricas.html`, `css/metricas.css`, `js/graficos.js` (barras, columnas y línea, sin librerías), `js/metricas.js`. Pruebas: `python -I -m unittest discover metricas/tests` (13) y `metricas.html?prueba=todo`. Tras cambiar un `.py`, reiniciar `INICIAR_EDITOR.bat`.

## Google Analytics (enlazado el 16/11/2026) — SOLO LECTURA
La PC lee la **API de datos de GA4** con una cuenta de servicio (`[cuenta-de-servicio]`, rol **Lector** en la propiedad). La clave está en `METRICAS/ga-clave.json` (secreta, ignorada por git: **nunca** abrirla, mostrarla ni subirla) y el ID de la propiedad en `METRICAS/.env` (`GA4_PROPERTY_ID`). Librería instalada: `google-analytics-data` (pip, sistema). Lee **sesiones** por día (84 días, agrupadas por semana) y por `sessionSourceMedium` (28 días); caché de 15 min; si falla, la pantalla sigue andando y avisa el motivo (sin mostrar el ID). Analytics tiene datos **desde ~9/11/2026**; las visitas incluyen las del propio Juan. Para pedir más (páginas, eventos, campañas) se agrega otra consulta en `_consultar_ga`.

## Falta (no construido)
- **Datos de la base de la web** (mails nuevos, cuentas nuevas, compras): hoy los **tipea Juan** desde el panelcito de la web (`/admin/metricas`, **funciona**: sus widgets de base propia —mails nuevos, cuentas nuevas, ventas, respuestas, comunidad, mails automáticos— andan). Verificado en el código el 16/11/2026: lo único apagado es la pantalla grande vieja (`PANEL_COMPLETO_ACTIVO = false`) y los widgets de **visitas y clics** (`WIDGETS_DE_USO`, porque la medición propia se apagó el 13/11 y eso se mira en Google Analytics, que esta pestaña ya lee). La PC **no puede leer** esos números sola (hace falta la sesión de admin; un endpoint sumaría CPU en Vercel, contra «PC primero»). El «Para Claude (.md)» es un informe de personas, no una serie semanal: no sirve para importar. Si Juan lo pide: un botón en la web que baje un `.json` semanal chico.
- Medir **cada reel hasta la venta** (utm por pieza).
