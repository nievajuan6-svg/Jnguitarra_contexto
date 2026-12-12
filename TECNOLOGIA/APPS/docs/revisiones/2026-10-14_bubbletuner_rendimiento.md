# Informe de revisión: rendimiento — bubbletuner (`BUBBLETUNER/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web) · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-rendimiento) + validación de Juan
- **Método:** igual que en bubbletronome (archivos con `wc`/`gzip -9`; carga y fluidez en Chromium de pruebas por el servidor local; «celular medio» = CPU 4× más lenta, 1,6 Mbps, 150 ms). Medido con `?demo` (el navegador de pruebas no tiene micrófono). **No se corrió Lighthouse completo.**
- **Umbrales vigentes** (web.dev, página actualizada el 31/10/2024, percentil 75): **LCP ≤ 2,5 s · INP ≤ 200 ms · CLS ≤ 0,1**.

## Resumen
**Es muy liviana (52 KB, 21 KB con gzip, 8 pedidos), carga en 1,2 s en un celular medio simulado y se mueve a 58–60 fps con la CPU frenada 4×.** Lo único sin medir es el costo del **detector de altura con micrófono real** (cálculo cada 33 ms), que necesita una prueba en un teléfono. **0 críticos ni medios; 3 bajos.** **¿Se supera la puerta? Sí.**

## Peso y pedidos
| Archivo | Bytes | gzip | Se publica |
|---|---:|---:|---|
| `afinador.js` | 20.481 | 7.855 | Sí |
| `estilos.css` | 10.947 | 3.714 | Sí |
| `clavijeros.js` (generado) | 8.795 | 3.887 | Sí |
| `deteccion.js` (YIN) | 5.385 | 2.397 | Sí |
| `index.html` | 3.511 | 1.501 | Sí |
| `suavizado.js` | 2.582 | 1.265 | Sí |
| **Total que viaja (sin `prueba.js`)** | **51.701** | **20.619** | **7 pedidos + favicon automático** |
| `prueba.js` (panel de calibración) | 10.743 | 4.229 | **No** (solo desarrollo; ver el informe de seguridad) |
| `afinador_rack_refe.png` | 195.660 | 192.446 | **No debe viajar** (foto de un afinador Korg, referencia) |
| `CLAVIJERO ACUSTICA.jpg` / `ELECTRICA.jpg` | 43.180 / 25.024 | 42.126 / 23.057 | **No** (las fotos de origen; lo que viaja es `clavijeros.js`) |

Sin imágenes en la carga: el clavijero es SVG dibujado por código; nada que optimizar. Si se publicaran por error las 4 imágenes, sumarían **264 KB** sin que la app las use.

## Mediciones
| Escenario | FCP | LCP | CLS | Carga completa |
|---|---:|---:|---:|---:|
| Escritorio 1280×720, localhost | 560 ms | 580 ms | 0,0001 | 47 ms |
| **Celular medio simulado** 390×844 (CPU 4×, 1,6 Mbps) | 704 ms | **1.204 ms** | **0,0018** | 764 ms |
| Umbral «bueno» | — | ≤ 2.500 ms | ≤ 0,1 | — |

| Fluidez (4 s con la cuerda simulada, `?demo`) | CPU normal | CPU 4× más lenta |
|---|---:|---:|
| 1280×720 | 60 fps | 58 fps (1 % lentos) |
| 390×844 | 60 fps | 59 fps (1 % lentos) |

**Respuesta a toques (Event Timing, CPU 4×, 390×844):** peor evento **104 ms**, percentil 75 de 88 ms (≤ 200 ms ✅).

## Hallazgos
| # | Severidad | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|
| 1 | Bajo | `prueba.js` (10,7 KB) se carga siempre aunque solo se use con `?prueba`. Si se publica la carpeta tal cual, todos descargan código de desarrollo. | `index.html:52` | No publicarlo (ya recomendado por seguridad) y quitar la línea del HTML publicado. |
| 2 | Bajo | Cinco `<script>` sin `defer` (en serie). No bloquea el primer dibujo (están al final del `<body>`). | `index.html:49-53` | `defer` conservando el orden. |
| 3 | Bajo | Los cuatro archivos de imagen de la carpeta (264 KB en total) **no deben copiarse** a la web. | tabla de pesos | Que el `app.json` liste solo los 7 archivos de la app. |

## Checklist (§5.5)
| Punto | Resultado | Evidencia |
|---|---|---|
| Lighthouse/PageSpeed corridos y guardados | ❔ | No corrido; se midieron FCP/LCP/CLS directamente. Falta sobre la URL publicada. |
| Imágenes optimizadas y carga diferida | ➖ | La app no carga imágenes. |
| Core Web Vitals contra los umbrales vigentes | ✅ (sintético) | LCP 1,2 s, CLS 0,0018, respuesta ≈ 104 ms. Laboratorio, no de campo. |
| Costo del detector con micrófono real | ❔ | `CLAUDE.md` de la app: «≈ 3 ms por lectura» a ~30 lecturas/s (≈ 9 % de un núcleo; unas 4× más con la CPU frenada). No se pudo medir con micrófono. Probar en un celular real (calor y batería tras 5 min). |
| Compresión y caché en el hosting | ❔ | Hasta publicar (ver `content-encoding`). |

## Lo que no se pudo verificar
- **El afinador funcionando con micrófono y guitarra** (carga de CPU del YIN, batería, calentamiento): hace falta un teléfono real.
- **Lighthouse completo** y tiempos en `jnguitarra.com`.

## Decisión
**Se aprueba.** Pendiente la prueba de uso real con micrófono en un celular.
