# Informe de revisión: listo para producción — bubbletronome (`BUBBLETRONOME/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción en `jnguitarra.com` (iframe, con sesión, acceso «gratis») · **Perfil:** pública
- **Revisado por:** Claude Code (skill revisar-listo-para-produccion) + validación de Juan

## Resumen
**Ningún hallazgo crítico ni alto abierto** en las cuatro revisiones. Queda **1 medio por revisión** (seguridad: Worker/CSP; accesibilidad: controles menores de 24 px; rendimiento: calidad inicial en pantalla ancha) y varios bajos. Lo que impide llamarla «Producción» hoy no es el código sino la **operación**: no hay seguimiento de errores, la reversión solo está probada con tests, y todavía no tiene `app.json`, `ESTADO.md` ni está fuera de `ideas/`. **Decisión: apta para publicarse como Beta (usuarios con sesión) después de tres correcciones chicas; pasa a Producción cuando haya monitoreo y se haya probado un ciclo de publicar/revertir real.**

## Resumen de las revisiones previas (no repetidas)
| Revisión | Informe | Críticos / Altos | Medios | Bajos | Puerta |
|---|---|---:|---:|---:|---|
| Seguridad | `2026-10-14_bubbletronome_seguridad.md` | 0 / 0 | 1 (Worker desde `Blob` bajo la CSP) | 2 | ✅ condicionada |
| Datos y privacidad | `…_datos.md` | 0 / 0 | 0 | 2 (falta `ESTADO.md`; captura de referencia) | ✅ |
| Accesibilidad (WCAG 2.2 AA) | `…_accesibilidad.md` | 0 / 0 | 1 (objetivos < 24 px) | 3 | ✅ condicionada |
| Rendimiento | `…_rendimiento.md` | 0 / 0 | 1 (28 fps a CPU 4× en pantalla ancha) | 3 | ✅ |
| PWA | — | — | — | — | ➖ no se declara PWA |

## Operación (§5.7)
| Punto | Resultado | Evidencia |
|---|---|---|
| Entornos separados (local / staging / producción) | ✅ (de la web) | `JNGUITARRA_V2/docs/reglas/servidores.md` §3: local, Preview de Vercel por PR, y Producción en `main`. La app no tiene entorno propio: usa el de la web. |
| Plan de reversión | ⚠️ | `publicar-en-web.mjs --revertir <sello>` existe y su lógica pasa 15 pruebas automáticas (`node --test _publicacion/nucleo.test.mjs`). **«Respaldos para revertir: ninguno»**: nunca se revirtió una publicación real. Además, `git revert` en la web. |
| Seguimiento de errores en producción | ❌ | `JNGUITARRA_V2/package.json` solo tiene `@vercel/analytics` (visitas), sin herramienta de errores. La app no reporta nada; un fallo del metrónomo en el celular de un alumno no se vería. |
| `PUBLICAR_EN_WEB.md` al día | ⚠️ | Documenta herramientas con `marcado.ts` y QUINT; **no describe las apps de página completa en iframe** ni la zona `public/…` que hay que habilitar; tampoco tiene un apartado «qué hago si se cae en producción». |
| Inventario de servicios, costos y renovaciones | ❔ | En el repo de la web existen los documentos «cuentas y accesos» y «servidores» (carpeta `docs` de `JNGUITARRA_V2`); no se verificó su contenido. |
| Tests automáticos del núcleo | ⚠️ | No hay archivos de prueba en la carpeta. La ficha de la app documenta mediciones manuales (fps, comprobaciones con navegador), pero no hay un test de humo repetible. |

## Lo que se corrió
- `node publicar-en-web.mjs --estado`: web en `main`, limpia, sin respaldos.
- `node publicar-en-web.mjs BOMBO` (vista previa, solo lectura): el sistema anda; hay **4 archivos de MACHETE_MODAL pendientes de publicar** (no relacionados con esta app).
- El archivo `app.json` de la carpeta del metrónomo: **no existe** todavía.
- No se ejecutó nunca `--aplicar`.

## Qué falta antes de publicar (en orden)
1. Moverla fuera de `ideas/` con `ESTADO.md` (perfil pública) y `app.json`; corregir las fichas desfasadas.
2. Mover el Worker a un archivo propio (seguridad #1) y agrandar los controles de menos de 24 px (accesibilidad #1).
3. Arrancar en calidad 1 en equipos modestos (rendimiento #1).
4. Un test de humo automático (carga sin errores, el metrónomo suena y agenda golpes) guardado en el repo.
5. En la web: la página, el permiso en `rutas.ts` y el registro (ver el plan de publicación).

## Decisión
- **Beta: sí**, una vez hechas las correcciones 1 a 3 y la parte web.
- **Producción: todavía no.** Falta seguimiento de errores y un ciclo de reversión real probado (se puede hacer con la primera publicación: aplicar, mirar, revertir una vez).
