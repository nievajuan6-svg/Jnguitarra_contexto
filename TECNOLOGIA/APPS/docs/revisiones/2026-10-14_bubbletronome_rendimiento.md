# Informe de revisión: rendimiento — bubbletronome (`BUBBLETRONOME/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web) · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-rendimiento) + validación de Juan
- **Método:** archivos pesados con `wc`/`gzip -9`; carga y fluidez medidas en un navegador de pruebas (Chromium) por el servidor local; «celular medio» simulado como Lighthouse (CPU 4× más lenta, 1,6 Mbps de bajada, 150 ms de latencia). **Es un navegador que dibuja por software: sirve para comparar y para detectar problemas, no como valor absoluto de un celular real.** No se corrió Lighthouse completo.
- **Umbrales vigentes** (web.dev, «Core Web Vitals», página actualizada el 31/10/2024, percentil 75): **LCP ≤ 2,5 s · INP ≤ 200 ms · CLS ≤ 0,1**.

## Resumen
**Es liviana (121 KB, 43 KB con gzip, 11 pedidos) y carga rápido incluso en un celular medio simulado (LCP 1,24 s, CLS 0).** El punto débil es la **fluidez de la pantalla ancha**: con calidad máxima y la CPU 4× más lenta baja a **28 fps** y el sistema adaptativo tarda unos 9 s en bajar la calidad. En celular (diseño apilado, menos de 820 px) va a **60 fps** en el mismo escenario. **0 críticos, 1 medio, 3 bajos.** **¿Se supera la puerta? Sí, con una mejora recomendada** (arrancar liviano en equipos modestos).

## Peso y pedidos
| Archivo | Bytes | gzip | Se publica |
|---|---:|---:|---|
| `metronomo.js` | 46.341 | 16.309 | Sí |
| `estilos.css` | 29.791 | 8.443 | Sí |
| `universo.js` | 14.682 | 5.698 | Sí |
| `linea-tiempo.js` | 8.746 | 3.497 | Sí |
| `sonidos.js` | 7.259 | 2.791 | Sí |
| `index.html` | 3.859 | 1.426 | Sí |
| `travieso.js` | 3.640 | 1.774 | Sí |
| `mezclador.js` | 3.354 | 1.423 | Sí |
| `rendimiento.js` | 2.061 | 1.027 | Sí |
| `marca.js` | 1.072 | 550 | Sí |
| **Total que viaja** | **120.805** | **42.938** | **11 pedidos** (1 HTML, 1 CSS, 8 JS, + el favicon automático del navegador) |
| `metronomo_refe.webp` | 47.086 | — | **No debe viajar** (captura de referencia; el HTML no la usa) |

Sin imágenes ni audio en el camino de carga (sonidos sintetizados, íconos SVG en línea): nada que optimizar ahí.

## Mediciones
| Escenario | FCP | LCP | CLS | Carga completa |
|---|---:|---:|---:|---:|
| Escritorio 1280×720, localhost | 284 ms | 284 ms | 0,0002 | 60 ms |
| **Celular medio simulado** 390×844 (CPU 4×, 1,6 Mbps) | 976 ms | **1.240 ms** | **0** | 1.230 ms |
| Umbral «bueno» | — | ≤ 2.500 ms | ≤ 0,1 | — |

| Fluidez (4 s con el metrónomo tocando, 3 burbujas) | CPU normal | CPU 4× más lenta |
|---|---:|---:|
| Pantalla ancha, calidad 0 (completa) | 60 fps | **28 fps** (27 % de cuadros lentos) |
| Pantalla ancha, calidad 1 | 60 fps | 57 fps |
| Pantalla ancha, calidad 2 | 60 fps | 55 fps |
| Pantalla ancha, **automática** (arranca en 0) | 60 fps | 41 fps promedio; terminó en calidad 1 |
| **Celular 390×844** (diseño apilado), automática y calidad 2 | 60 fps | **60 fps** |

**Respuesta a toques (equivalente a INP, Event Timing con CPU 4×):** pantalla ancha: peor evento **200 ms** (justo en el límite de 200); celular: **120 ms**. Incluye eventos de pasar el mouse; es una cota, no un INP de campo.

## Hallazgos
| # | Severidad | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|
| 1 | Medio | **La calidad máxima es demasiado para un equipo modesto en pantalla ancha** (PC lenta o tablet en horizontal, ≥ 820 px): 28 fps con CPU 4×. El control adaptativo existe y funciona (`rendimiento.js`: baja tras 3 s por debajo de 38 fps, pero **ignora los primeros 6 s**), así que la persona sufre ~9 s antes de que mejore. En celular (<820 px) no pasa. | Tabla de fluidez; `rendimiento.js:14-24` | Arrancar en calidad 1 si el equipo parece modesto (`navigator.hardwareConcurrency <= 4`, o pantalla táctil ancha) y/o bajar la ventana inicial de 6 s a 2 s. Se puede probar con `?calidad=1` en la dirección del iframe. |
| 2 | Bajo | Ocho `<script>` sin `defer`: se piden y ejecutan en serie. No bloquea el primer dibujo (están al final del `<body>`), pero `defer` permite descargarlos en paralelo. Total chico (43 KB gzip), así que gana poco. | `index.html:56-63` | `defer` en los 8 (conservando el orden). |
| 3 | Bajo | Los archivos no llevan hash en el nombre (`metronomo.js`): después de publicar un cambio, quien ya lo visitó puede ver la versión vieja hasta revalidar. Ya pasa con Quint (recordatorio de Ctrl+F5 en `PUBLICAR_EN_WEB.md`). | `PUBLICAR_EN_WEB.md` (sección QUINT) | Aceptable; si molesta, `?v=` en las URLs de los scripts al publicar. |
| 4 | Bajo | `metronomo_refe.webp` (47 KB) y `.vscode/` están en la carpeta: **no deben copiarse a la web** (el `app.json` solo debe listar los archivos de la app). | `ls` de la carpeta | Verificar la lista `publicar` del `app.json`. |

## Checklist (§5.5)
| Punto | Resultado | Evidencia |
|---|---|---|
| Lighthouse/PageSpeed corridos y guardados | ❔ | No se corrió Lighthouse; se midieron FCP/LCP/CLS directamente (tabla). Falta correr Lighthouse sobre la URL real publicada. |
| Imágenes optimizadas y carga diferida | ✅ / ➖ | La app no carga imágenes. |
| Core Web Vitals contra los umbrales vigentes | ✅ (sintético) | LCP 1,24 s (≤ 2,5), CLS 0 (≤ 0,1), respuesta ≈ 120–200 ms (≤ 200, ajustado en pantalla ancha). Es medición de laboratorio, no de campo (percentil 75). |
| Compresión y caché en el hosting | ❔ | Vercel suele comprimir y servir con ETag; no verificable hasta publicar (revisar `content-encoding` en la respuesta). |
| Fluidez en el equipo más modesto previsto | ⚠️ | Hallazgo 1. |

## Lo que no se pudo verificar
- **Un celular o una PC lenta reales:** el navegador de pruebas dibuja por software y la frenada de CPU es una simulación.
- **La escena más pesada** (los 5 cometas separados, 17 burbujas): la ficha de la app mide 38 fps con la mínima y CPU 4×; no se repitió acá.
- **Compresión, caché y tiempos reales** en `jnguitarra.com`: hasta publicar.

## Decisión
**Se aprueba.** La mejora de más valor es el hallazgo 1 (arranque liviano en equipos modestos). Requiere la aprobación de Juan antes de tocar código.
