# docs/comunidad/ — la comunidad dentro de la plataforma (Fase 1 abierta; Fases 2 a 5 por hacer)

**Estado (26/10/2026):** la **Fase 1 (núcleo) está implementada y abierta desde el 07/10/2026**; esta carpeta sigue siendo la especificación de las **Fases 2 a 5** (moderación, actividades, entregas) y del prototipo visual, por eso se conserva. (Antes, 06/10: solo prototipo y especificación.) El plan, las fases y las
preguntas abiertas están en `../../../ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md` (archivado). Empezá por ahí.

## Qué hay en esta carpeta

| Archivo | Responde |
|---|---|
| [`acceso-y-permisos.md`](acceso-y-permisos.md) | Quién ve qué, quién escribe dónde, cómo se asigna cada persona a su espacio según lo que compró, moderación, antispam, sin leer, avisos y "Ver como" |
| [`modelo-de-datos.md`](modelo-de-datos.md) | Tablas propuestas por migración (0048 en adelante), reglas de borrado de videos, almacenamiento y variables de entorno |
| [`pantallas-y-codigo.md`](pantallas-y-codigo.md) | Rutas, capas y componentes propuestos, y el mapa archivo por archivo del prototipo al repo |
| [`pruebas.md`](pruebas.md) | Criterios de aceptación y tests que la versión real tiene que cumplir |
| `cierre-de-skool.md` | **Archivado** (Skool ya se cerró): `../../../ARCHIVO/JNGUITARRA_V2/docs/comunidad/cierre-de-skool.md` |
| [`prototipo/`](prototipo/) | El prototipo navegable (HTML, CSS y JS sueltos): la referencia **visual** |
| [`../mas-adelante/comunidad-fases-2-a-5-pantallas.md`](../mas-adelante/comunidad-fases-2-a-5-pantallas.md) | El comportamiento de cada pantalla de las Fases 2 a 5, escrito (antes solo estaba en el JS del prototipo) |

## El prototipo

- **Abrirlo:** doble clic en `prototipo/index.html`. No necesita servidor ni instalar nada. Las tipografías de la marca se bajan de
  Google Fonts (sin conexión se usa la del sistema). Los íconos se leen de `public/imagenes/iconos-rutas/`, por eso la carpeta
  tiene que quedar en `docs/comunidad/prototipo/`.
- **Qué es:** la **especificación visual y de comportamiento**. Los datos son de ejemplo y todo vive en memoria (al recargar se pierde).
  "Sesión (demo)" simula el login y **no existe en la web**; "Ver como" sí (solo admin).
- **Qué no es:** código para copiar. Es JavaScript global sin módulos ni tipos; se **reescribe** en TypeScript siguiendo las capas del
  repo (`pantallas-y-codigo.md` §3).
- **No se despliega:** vive en `docs/`, fuera de `public/` y de `src/`. ESLint lo ignora (`eslint.config.mjs`), TypeScript no lo
  mira (`allowJs: false`) y Vitest no lo recorre.
- **Origen:** nació en `TECNOLOGIA/APPS/_ideas/comunidad-prototipo/` (fuera de este repo, con una copia de los íconos). **La
  copia de acá es la que vale**; si cambia el comportamiento, se actualiza acá y en estos documentos.

## Orden de lectura recomendado para una sesión nueva

1. `../../../ARCHIVO/JNGUITARRA_V2/docs/plan_comunidad.md` (archivado; decisiones, fases, preguntas abiertas).
2. Abrir el prototipo y recorrerlo con cada "Ver como".
3. `acceso-y-permisos.md` → `modelo-de-datos.md` → `pantallas-y-codigo.md` → `pruebas.md`.

## Mantenimiento de esta documentación

- Una regla técnica nueva (cómo se construye) va en `docs/reglas/`, no acá. Cuando la comunidad se implemente, sus reglas
  duraderas (permisos, borrado de videos, "sin mails") se **promueven a `docs/reglas/`** y este plan se archiva en `ARCHIVO/JNGUITARRA_V2/docs/archivo/`.
- Lo que se descarta no se borra: se tacha con fecha y motivo.
- Al implementar cada fase: marcar su estado en `plan_comunidad.md` §4 y dejar entrada en `docs/bitacora.md`.
