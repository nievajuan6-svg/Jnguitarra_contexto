# Informe de revisión: accesibilidad (WCAG 2.2 AA) — bubbletronome (`BUBBLETRONOME/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web) · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-accesibilidad) + validación de Juan
- **Método:** lectura del código + medición en un navegador (patchright/Chromium) a 1280×720 y 390×844: tamaño de cada control, nombre accesible, recorrido completo con Tab, y contraste calculado (color del texto con su opacidad acumulada sobre el fondo compuesto; los fondos de las burbujas son pseudo-elementos semitransparentes y se aproximaron con el fondo de la página `#0B0F19`).

## Resumen
La app está **bien construida por dentro**: idioma y título, nombres en todos los controles, estados con `aria-pressed`, dos controles tipo `slider` con teclado y valores, `prefers-reduced-motion` respetado, zoom permitido y **todo alcanzable con Tab con foco visible** (contorno de 2 px, 9,1:1). Los problemas son de **tamaño de los controles** y de **un color de texto**. **1 hallazgo Medio** (objetivos táctiles menores de 24 px, criterio nuevo de WCAG 2.2), **2 Bajos** y varios **no verificables** (lector de pantalla real). **¿Se supera la puerta? Condicionada** a agrandar los controles chicos y al color de los símbolos.

## Hallazgos
| # | Severidad | Criterio | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|
| 1 | Medio | 2.5.8 Tamaño del objetivo (mínimo) | Varios controles miden menos de 24 px por lado. **Escritorio (1280×720):** botones de arranque «Volúmenes» y «Tocar» 21,8×21,8 px; «Silenciar» del mezclador 18,4×11,8 px (y 14,8×11,8 el del cometa 1); faders de 18,5 px de ancho; «tap» 53×23 px. **Celular (390×844):** «Silenciar» 24,9×16 y 19,9×16 px; chips de compás 33×23 px (a 1 px del mínimo) y de subdivisión 18–20×25 px. La excepción de «espacio suficiente alrededor» no se calculó, así que se marca como falla probable. | Medición en el navegador (`getBoundingClientRect`); CSS `estilos.css` (`.separar`, `.nombre` del mezclador, `.chip`) | Mínimo 24×24 px (idealmente 32+ en celular) con `min-width/min-height` o un área de toque ampliada con `::after`, sin cambiar el dibujo. El botón de silenciar es el más urgente: su rótulo mide 8,5 px y el objetivo 12 px de alto. |
| 2 | Bajo | 1.4.3 Contraste (mínimo) | Los símbolos que rotulan cada anillo del editor (`¾`, `÷`, `⇄`, `∿`, `>`) usan `--texto-3` `#5B6478` sobre `#0B0F19`: **3,23:1** (se piden 4,5:1 para texto de 13 px). Tienen `title`, pero el símbolo es lo único visible. Los demás textos medidos **pasan** (`--texto-2` `#8B93A5` = 6,21:1; foco `#FF9B33` = 9,11:1). | Cálculo propio sobre `getComputedStyle`; `estilos.css:12` (`--texto-3`) | Usar `--texto-2` en `.sim`. |
| 3 | Bajo | 1.4.4 / legibilidad | Mucho texto de **8,5 a 11 px** (`.etiqueta`, `.unidad`, `.chip`, `.tap-btn`, rótulos del mezclador). No es un incumplimiento por sí mismo (el zoom funciona y no se bloquea), pero en un celular es difícil de leer. | `estilos.css:42,45,104,161`; `zoomBloqueado: false` (meta viewport) | Subir a 12 px como mínimo en celular. |
| 4 | Bajo | 2.1.4 Atajos de teclado / 1.3.1 | **Espacio** inicia/detiene globalmente (cuando el foco no está en un botón) y **las flechas** cambian el tempo y el compás desde cualquier elemento que no sea un fader o la línea del tiempo, aunque el foco esté en un chip. Pueden sorprender a quien navega con teclado o lector. Además la página no tiene `<h1>` (el nombre es un `<span>`). | `metronomo.js:689-697`; `index.html:13` | Limitar las flechas a cuando el foco esté en `body`; agregar una forma de desactivar los atajos; `<h1>` visualmente igual. |

## Checklist (§5.4)
| Punto | Resultado | Evidencia |
|---|---|---|
| HTML semántico, títulos coherentes | ⚠️ | `lang="es"`, `<title>`, `<header>`, `<main>` ✅; sin `<h1>` (hallazgo 4). |
| Todo operable con teclado, foco visible | ✅ | Recorrido con Tab: 33 de 33 controles en celular y 35 de 35 en escritorio alcanzados, ninguno sin contorno (`outline: 2px solid #FF9B33`). `Editor` deja de ser tabulable una vez usado (se oculta, esperado). |
| Contraste suficiente | ⚠️ | 14 textos medidos, falla solo `--texto-3` (hallazgo 2); `minRatio` real visible 3,23:1. |
| Objetivos táctiles (2.5.8) | ❌ | Hallazgo 1. |
| Nombre accesible en todo control | ✅ | 0 controles sin nombre (`aria-label` o `title`); íconos `aria-hidden`. |
| Valores y estados de controles | ✅ | `aria-pressed` en botones de estado; faders y línea con `role=slider`, `aria-valuenow/min/max` y flechas (`mezclador.js:13-36`, `linea-tiempo.js:24-47`). |
| Movimiento: `prefers-reduced-motion` | ✅ | `estilos.css:274,386`; `universo.js:26`, `travieso.js:14`, `marca.js:9`. |
| Zoom / reflow | ⚠️ | `meta viewport` sin `user-scalable=no` ✅; a ≤819 px cambia al diseño apilado ✅. El comportamiento al 200 %/400 % de zoom **no se probó**. |
| Arrastrar no es lo único (2.5.7) | ❔ | La línea del tempo tiene `+`/`−` y flechas ✅; los faders del mezclador tienen flechas, pero no se verificó una alternativa con clic simple para quien no puede arrastrar. |
| Contenido no textual | ✅ | Los canvas tienen `role="img"` y `aria-label`; el número de tempo está en HTML (`#bpmVal`). |

## Lo que no se pudo verificar
- **Lector de pantalla real** (NVDA/VoiceOver/TalkBack): cómo se anuncian los editores circulares con muchas burbujas. Probar a mano: recorrer con Tab y escuchar el orden y los nombres.
- **Zoom 200 %/400 %** y **orientación**: probar en un celular real.
- **Contraste sobre las burbujas texturadas** (fondo aproximado).

## Decisión
**Se aprueba condicionada:** agrandar los controles menores de 24 px (hallazgo 1) y usar un color más claro en los símbolos (hallazgo 2). Los demás son recomendaciones. Requiere aprobación de Juan antes de tocar código.
