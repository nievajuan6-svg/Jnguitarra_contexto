# bubbletuner

- **Etapa:** Beta (lista para publicar en la web con sesión; todavía sin publicar)
- **Perfil:** pública
- **Última actualización:** 2026-10-14
- **Decisión de triage:** Avanzar

## Qué es
Afinador de guitarra con tubo de ensayo y burbuja, estética bubbletronome. Detección YIN en el navegador.

## Para quién es
Alumnos de la escuela de guitarra de Juan Nieva (cuenta gratuita de la web).

## Datos que maneja
- ¿Guarda datos personales? No. El audio no se graba ni sale del navegador. Solo guarda en `localStorage` el La 4 y el clavijero elegido, con prefijo `bubbletuner:v1:` (ver `docs/revisiones/2026-10-14_bubbletuner_datos.md`).
- ¿Hay pagos? No
- ¿Hay trabajo que no se puede regenerar? No (`clavijeros.js` se regenera de las fotos, que están en Git).

## Stack
HTML/CSS/JS plano (scripts clásicos con `defer`), Web Audio API (micrófono), sin dependencias.

## Dónde vive y qué se publica
`BUBBLETUNER/`. En la web irá a `/herramientas/bubbletuner` (con sesión, acceso «gratis») dentro de un iframe con permiso de micrófono (`allow="microphone"` solo para esta página; el resto del sitio lo sigue prohibiendo). Viajan solo: `index.html`, `estilos.css`, `afinador.js`, `deteccion.js`, `suavizado.js`, `clavijeros.js`. **No viajan:** `prueba.js` (modo de calibración, solo en la compu de Juan), las fotos del clavijero ni la imagen del rack.

## Límites conocidos
- **Sin probar con guitarra real en celular** (Android/iPhone): el detector se probó con señales sintéticas y en la PC.
- Procedencia de las fotos `CLAVIJERO *.jpg` y del rack Korg (`afinador_rack_refe.png`) sin anotar: no viajan a la web, pero hay que anotarla (pendiente de Juan).
- Sin lector de pantalla real probado: se anuncia cuerda y estado (afinada/alta/baja) en una región `aria-live`.

## Próximo paso concreto
Publicarlo en la rama de la web y probarlo en la vista previa con micrófono, en PC y en celular (ver `docs/planes/publicacion-en-la-web.md`).

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
| 2026-10-14 | Seguridad | Condicionada → modos `?debug/?prueba` solo en localhost, `innerHTML` con datos externos quitado, claves con prefijo | `docs/revisiones/2026-10-14_bubbletuner_seguridad.md` |
| 2026-10-14 | Datos y privacidad | Condicionada → procedencia de fotos pendiente | `docs/revisiones/2026-10-14_bubbletuner_datos.md` |
| 2026-10-14 | Accesibilidad | Condicionada → contraste, controles ≥ 24 px, estado para lectores | `docs/revisiones/2026-10-14_bubbletuner_accesibilidad.md` |
| 2026-10-14 | Rendimiento | Aprobada | `docs/revisiones/2026-10-14_bubbletuner_rendimiento.md` |
| 2026-10-14 | Listo para producción | Beta sí; Producción cuando haya seguimiento de errores y una reversión probada | `docs/revisiones/2026-10-14_bubbletuner_produccion.md` |
