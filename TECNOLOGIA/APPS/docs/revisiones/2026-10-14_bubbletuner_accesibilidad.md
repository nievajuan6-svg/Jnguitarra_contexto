# Informe de revisión: accesibilidad (WCAG 2.2 AA) — bubbletuner (`BUBBLETUNER/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web) · **Perfil:** pública (hoy declarado «interna»: se corrige al publicar)
- **Revisado por:** Claude Code (skill revisar-accesibilidad) + validación de Juan
- **Método:** lectura del código + medición en un navegador (patchright/Chromium) a 1280×720 y 390×844, con y sin `?demo`: tamaño de cada control, nombre accesible, recorrido con Tab y contraste calculado sobre el fondo `#000`.

## Resumen
Es una app **muy simple de operar** (5 controles, todos con nombre, alcanzables con Tab y con foco visible de 8,6:1), con idioma, título, `role="meter"` con valor y `prefers-reduced-motion`. Pero **el control principal tiene poco contraste** (el botón «activar micrófono» y la calibración del La 4 usan un gris de 3,5:1) y, sobre todo, **lo que dice el afinador (qué nota es y cuánto desvía) no llega a un lector de pantalla**. **1 hallazgo Alto, 2 Medios, 3 Bajos.** **¿Se supera la puerta? Condicionada.**

## Hallazgos
| # | Severidad | Criterio | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|
| 1 | Alto | 1.4.3 Contraste (mínimo) | Los controles de la barra (`.ctl`) —**«activar micrófono»** (la acción principal), `−`, `A 440` y `+`— usan `--texto-3` `#5B6478` sobre negro: **3,54:1** (se piden 4,5:1 para texto de 12–15 px). Los mensajes de ayuda y error (`.msg`, 11 px, también `--texto-3`) caen en lo mismo: ahí aparecen «no llega señal…» y los errores del micrófono. | Medición en el navegador (4 textos fallan de 7 en el estado real); `estilos.css:4` (`--texto-3`), `:75` (`.msg`) | Pasar `.ctl` y `.msg` a `--texto-2` `#8B93A5` (**6,81:1** sobre negro). No cambia el diseño. |
| 2 | Medio | 4.1.3 Mensajes de estado / 1.3.1 | La nota detectada (`#nota`) es `aria-hidden` y los Hz (`#hz`) y el mensaje (`#cents`) no están en una región viva: **un lector de pantalla no anuncia la cuerda ni si está alta o baja**. El `role="meter"` se actualiza ~30 veces por segundo con un número suelto (`aria-valuenow`), sin `aria-valuetext`; se oye como ruido o no se oye. Una app visual no puede ser 100 % accesible a una persona ciega, pero el texto del estado sí debe estar disponible. | `index.html:23,27,42`; `afinador.js:175` (`setAttribute('aria-valuenow'…)`) | Una región `aria-live="polite"` (oculta a la vista) que diga, **cuando la nota se estabiliza**, p. ej. «Mi, 6ª cuerda, 12 cents bajo» / «afinada»; `aria-valuetext` en el meter. Actualizar poco (no a 30 Hz). |
| 3 | Medio | 2.5.8 Tamaño del objetivo (mínimo) | `#mic` mide 127×19 px y `−`/`+` 20,8×19 px: la altura queda en 19 px (<24). Las flechas del clavijero (32×56 px en celular) están bien. | Medición (`getBoundingClientRect`); `estilos.css` (`.ctl`) | `min-height: 32px` (y `min-width` en `−`/`+`). |
| 4 | Bajo | 1.3.1 / 2.4.1 | Sin `<main>` ni `<h1>` (solo `<header>`). Dentro del iframe el título lo da `AppEmbed`, así que el impacto es chico. | `index.html` (landmarks: main 0, h1 0) | Envolver la escena en `<main>`. |
| 5 | Bajo | 1.4.1 Uso del color | «Afinada» se comunica con el cambio de la burbuja a verde **y** con su posición en el centro del tubo (no depende solo del color) ✅; pero para quien no distingue colores no hay marca textual. Con la mejora del hallazgo 2 queda cubierto. | `CLAUDE.md` de la app («la burbuja se ilumina en verde») | Cubierto por el texto de estado. |
| 6 | Bajo | Modos de prueba | `?prueba` agrega un panel con botones de 11 px que no están pensados para producción (ver el informe de seguridad). | `prueba.js`, `estilos.css:128-132` | No publicarlo. |

## Checklist (§5.4)
| Punto | Resultado | Evidencia |
|---|---|---|
| HTML semántico, títulos coherentes | ⚠️ | `lang="es"` y `<title>` ✅; sin `<main>`/`<h1>` (hallazgo 4). |
| Todo operable con teclado, foco visible | ✅ | Recorrido con Tab: 5 de 5 controles (más 4 del panel de prueba cuando está abierto), sin trampa de foco, `outline: 2px solid #06B6D4` (**8,65:1** sobre negro). |
| Contraste suficiente | ❌ | Hallazgo 1. Los textos principales pasan (`--texto` `#F5F5F5`; `--texto-2` 6,81:1). |
| Objetivos táctiles (2.5.8) | ❌ | Hallazgo 3. |
| Nombre accesible en todo control | ✅ | 0 sin nombre: `aria-label` en `−`, `+`, `entrada`, flechas, `meter`; los íconos SVG son `aria-hidden`. |
| Estados anunciados (4.1.3) | ❌ | Hallazgo 2. |
| Movimiento: `prefers-reduced-motion` | ✅ | `estilos.css:146` (`.cursor`, `.agua`, `.clavija .cuerpo`). La burbuja se mueve con un resorte por JS porque ese movimiento **es** la información. |
| Zoom / reflow | ⚠️ | `meta viewport` sin `user-scalable=no` ✅. Zoom 200 %/400 % no probado. |
| Contenido no textual | ✅ | El clavijero es decorativo (`aria-hidden`), con el control real en las flechas con nombre. |

## Lo que no se pudo verificar
- **Lector de pantalla real** (VoiceOver/TalkBack/NVDA): confirmar lo que se oye con el afinador funcionando.
- **Con micrófono real**: mi medición usó `?demo` y el estado sin micrófono; el estado «afinando» con guitarra no se midió con una persona.
- **Zoom 200 %/400 %**, orientación horizontal en celular real.

## Decisión
**Se aprueba condicionada:** (1) subir el contraste de `.ctl` y `.msg` a `--texto-2`; (2) agregar el mensaje de estado para lectores de pantalla; (3) agrandar los controles de la barra. Son cambios chicos y localizados. Requiere aprobación de Juan antes de tocar código.
