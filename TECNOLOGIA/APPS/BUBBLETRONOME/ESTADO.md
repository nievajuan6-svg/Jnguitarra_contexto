# bubbletronome

- **Etapa:** Beta (lista para publicar en la web con sesión; todavía sin publicar)
- **Perfil:** pública
- **Última actualización:** 2026-10-14
- **Decisión de triage:** Avanzar

## Qué es
Metrónomo de burbujas-célula que flotan y chocan, con hasta 5 cometas de luz (cada uno con su compás, color y sonido) y un «sol» que acelera el universo. Estética de terminal, todo orgánico. Se sintetiza todo el sonido en el navegador.

## Para quién es
Alumnos de la escuela de guitarra de Juan Nieva (cuenta gratuita de la web). También sirve para estudiar polirritmias (3 contra 4, 5 contra 4…).

## Datos que maneja
- ¿Guarda datos personales? No. No guarda nada: ni `localStorage` ni red (ver `docs/revisiones/2026-10-14_bubbletronome_datos.md`).
- ¿Hay pagos? No
- ¿Hay trabajo que no se puede regenerar? No (todo es código, versionado en Git).

## Stack
HTML, CSS y JS plano (scripts clásicos con `defer`, sin módulos ni dependencias), Web Audio, canvas, un Worker (`reloj-worker.js`).

## Dónde vive y qué se publica
`BUBBLETRONOME/`. En la web irá a `/herramientas/bubbletronome` (con sesión, acceso «gratis») dentro de un iframe; los archivos van a `public/herramientas/bubbletronome/`. El `app.json` lista **solo** los archivos que viajan: `metronomo_refe.webp` (captura de otra app, solo referencia) **no se publica**.

## Límites conocidos
- **Pantalla ancha con muchas burbujas:** la escena se achica para que entren todas (hasta 0,4×) y los botones de los anillos de los editores quedan menores de 24 px (WCAG 2.2, 2.5.8). Se compensó el área de toque de lo principal (mezclador, tap); los anillos de los editores no se pueden agrandar sin que se pisen. En celular (menos de 820 px) el diseño es apilado y todo mide ≥ 24 px.
- Sin probar en un celular real ni con un lector de pantalla real.
- La calidad arranca en 1 (adornos reducidos) en equipos de 4 núcleos o menos y sube sola si la máquina sobra.

## Próximo paso concreto
Publicarla en la rama de la web y probarla en la vista previa y en un celular (ver `docs/planes/publicacion-en-la-web.md`).

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
| 2026-10-14 | Seguridad | Aprobada condicionada → Worker pasado a archivo propio | `docs/revisiones/2026-10-14_bubbletronome_seguridad.md` |
| 2026-10-14 | Datos y privacidad | Aprobada | `docs/revisiones/2026-10-14_bubbletronome_datos.md` |
| 2026-10-14 | Accesibilidad | Aprobada condicionada → símbolos con mejor contraste, controles agrandados (límite documentado arriba) | `docs/revisiones/2026-10-14_bubbletronome_accesibilidad.md` |
| 2026-10-14 | Rendimiento | Aprobada → arranque liviano en equipos modestos, `defer` | `docs/revisiones/2026-10-14_bubbletronome_rendimiento.md` |
| 2026-10-14 | Listo para producción | Beta sí; Producción cuando haya seguimiento de errores y una reversión probada | `docs/revisiones/2026-10-14_bubbletronome_produccion.md` |
