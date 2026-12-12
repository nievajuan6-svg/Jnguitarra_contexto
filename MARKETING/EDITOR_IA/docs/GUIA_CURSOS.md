# Guía: de la grabación de una clase a Bunny y a la plataforma

Los cursos se alojan en **Bunny Stream** y la web (`JNGUITARRA_V2`) los reproduce con un enlace firmado que se arma en el servidor. Detalle técnico en `TECNOLOGIA/JNGUITARRA_V2/docs/reglas/integraciones.md` (sección Bunny Stream). Esta guía solo cubre el lado de producción.

## Lo que ya está resuelto en la web (no se toca desde acá)
- Tres bibliotecas de Bunny: **cursos** (la principal), **cohortes** (clases grabadas de las cohortes y de los alumnos) y **desafíos** (videos de hasta 30 s que suben los alumnos).
- En el admin se pega **solo el ID** del video (o un link del panel de Bunny): la web lo guarda como `bunny:<id>`. Las claves de Bunny son secretas y **nunca** van en este repo ni en el chat.
- **Carga masiva:** se pegan varios IDs de una vez (hasta 100, uno por línea) y se asignan **en orden** a las clases que todavía tienen el video de relleno. No pisa las clases que ya tienen video; los IDs que sobran piden clases nuevas al final.

## Por qué importa el orden
Como la carga masiva asigna por orden, **la numeración de las clases es la que manda**: `01-`, `02-`, `03-`… Si subís las clases en otro orden, los IDs quedan cruzados con las clases.

## Carpetas (simples, un proyecto a la vez)
| Qué | Dónde |
|---|---|
| Grabaciones de OBS (originales, no se modifican) | `CRUDOS/` |
| Clase terminada (no va a git) | `EXPORT/LARGOS/NN-nombre.mp4` |
| Portada del curso (16:9, 1600×900) | se arma en `editor/` (formato "Portada de curso") |

Los guiones los ordena Juan a su manera; no hay carpeta de contenido ni tabla de IDs obligatoria. Si hay más de un curso a la vez, el nombre del archivo lleva el curso (`triadas-01-que-es.mp4`).

## Flujo por clase
1. **Grabar** (OBS) → el original queda en `CRUDOS/`.
2. **Editar** en DaVinci (o recortar con Kinocut). Exportar a `EXPORT/LARGOS/NN-nombre.mp4`. *Sugerencia (no es un requisito de Bunny): MP4 H.264 con audio AAC, 16:9, 1080p; Bunny lo recodifica solo.*
3. **Subir a la biblioteca de cursos de Bunny** (panel de Bunny, a mano, **en el orden de las clases**).
4. **Cargar en la plataforma:** admin → el curso → carga masiva de Bunny → pegar los IDs en el mismo orden.
5. Revisar una clase en la plataforma (lo mira Juan; no se abre el navegador sin su permiso).

## Clases de una cohorte
En Cohortes → Sesiones se pega **solo el ID** del video (va a la biblioteca de cohortes).

## Pendiente de definir con Juan
- Duración y estructura de una clase tipo (intro, cierre, número de clase): se resuelve con las plantillas de `MARKETING/REMOTION_STUDIO/` (Fase 4 de `docs/PLAN_REMOTION.md`).
