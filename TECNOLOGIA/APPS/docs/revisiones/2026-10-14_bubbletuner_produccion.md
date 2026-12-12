# Informe de revisión: listo para producción — bubbletuner (`BUBBLETUNER/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción en `jnguitarra.com` (iframe, con sesión, acceso «gratis») · **Perfil:** pública (hoy declarado «interna» en su `ESTADO.md`)
- **Revisado por:** Claude Code (skill revisar-listo-para-produccion) + validación de Juan

## Resumen
Sin hallazgos críticos. **Hay 1 alto** (contraste del botón principal y de los mensajes, accesibilidad) y **un bloqueo de funcionamiento** que no es un fallo del código sino de la web: **hoy el sitio prohíbe el micrófono** (`Permissions-Policy: microphone=()` y el `<iframe>` sin `allow="microphone"`), así que el afinador no puede andar sin cambiar esos dos puntos del repo de la web. Además, **procedencia sin anotar** de las fotos del clavijero y del rack, 2 medios de entradas y la falta de una prueba con guitarra real. **Decisión: no se publica todavía; es la segunda en la fila, después de bubbletronome.** Con las correcciones de abajo pasa a Beta.

## Resumen de las revisiones previas (no repetidas)
| Revisión | Informe | Críticos / Altos | Medios | Bajos | Puerta |
|---|---|---:|---:|---:|---|
| Seguridad | `2026-10-14_bubbletuner_seguridad.md` | 0 / **1 (funcional: micrófono prohibido por la web)** | 2 (`innerHTML` con nombres de dispositivo y con `localStorage`) | 3 | ✅ condicionada |
| Datos y privacidad | `…_datos.md` | 0 / 0 | 1 (procedencia de fotos y del rack Korg) | 3 | ✅ condicionada |
| Accesibilidad (WCAG 2.2 AA) | `…_accesibilidad.md` | 0 / **1 (contraste 3,54:1 en `.ctl` y `.msg`)** | 2 (estado no anunciado; objetivos < 24 px) | 3 | ✅ condicionada |
| Rendimiento | `…_rendimiento.md` | 0 / 0 | 0 | 3 | ✅ |
| PWA | — | — | — | — | ➖ no se declara PWA |

## Operación (§5.7)
| Punto | Resultado | Evidencia |
|---|---|---|
| Entornos separados | ✅ (de la web) | `servidores.md` §3 (local, Preview, Producción). |
| Plan de reversión | ⚠️ | `--revertir <sello>` existe y su lógica pasa 15 pruebas; «Respaldos para revertir: ninguno» (nunca se usó en la web real). Además `git revert`. **Esta app toca cabeceras de seguridad** (`next.config.ts`): su reversión es un cambio en el repo de la web, no solo copiar archivos. |
| Seguimiento de errores en producción | ❌ | Solo `@vercel/analytics`. Un error del micrófono en el celular de un alumno no se vería (la app muestra un mensaje al usuario, pero no lo reporta). |
| `PUBLICAR_EN_WEB.md` al día | ⚠️ | No cubre apps de página completa en iframe ni cambios de permisos del navegador. |
| Inventario de servicios | ❔ | No verificado (ver el informe de bubbletronome). |
| Tests automáticos del núcleo | ⚠️ | No hay archivos de prueba; el detector YIN y el suavizado son **puros** (sin DOM) y la ficha dice que se probaron con señales sintéticas: conviene dejar esas pruebas en el repo. |
| Prueba con guitarra real y en celular | ❌ | Pendiente según su propia ficha («Falta: probar con guitarra real y en celular»). El costo del detector con micrófono tampoco se midió. |

## Lo que se corrió
- Todo lo mismo que en bubbletronome (`--estado`, vista previa de solo lectura, pruebas del sistema de publicación). El archivo `app.json` de la carpeta del afinador: **no existe todavía**. No se ejecutó `--aplicar`.

## Qué falta antes de publicar (en orden)
1. **Juan:** confirmar de dónde salen las fotos del clavijero y del rack (datos #1) y probar el afinador con una guitarra real y en un celular.
2. Contraste (`--texto-2` en `.ctl`/`.msg`), tamaño de los controles y mensaje de estado para lectores de pantalla (accesibilidad #1–#3).
3. Reemplazar los dos `innerHTML` con datos externos; dejar `?prueba` y `?debug` fuera de producción; prefijar y versionar las claves de `localStorage` (seguridad #2–#6, datos #3).
4. Moverla fuera de `ideas/` con `ESTADO.md` (perfil pública) y `app.json` que **solo** liste los 7 archivos que viajan (sin fotos ni `prueba.js`).
5. **En la web** (zona crítica, con bitácora): `microphone=(self)` solo para la ruta del afinador y `allow="microphone"` en su `AppEmbed`; el aviso del micrófono en `/legal/privacidad` (texto de Juan).
6. Pruebas del detector (YIN y suavizado) guardadas en el repo.

## Decisión
- **Beta: sí, cuando se cumplan 1 a 5.** **Producción:** además, seguimiento de errores y un ciclo de reversión probado.
- **Orden de publicación:** después de bubbletronome, porque abre un permiso de seguridad que conviene hacer con el camino de publicación ya probado.
