---
tipo: guia
area: motor
estado: vivo
actualizado: 2026-11-10
---
# Canon de Juan — cómo leerlo (no es una verdad estricta)

> **Qué es.** Tu **forma de enseñar, hoy**: tu filosofía, tus sistemas, tus convenciones y cómo trabajás. **Puede cambiar y mutar.** No es una ley ni una «fuente de verdad»: es lo más actualizado que sabemos de cómo enseñás, con su fecha, su evidencia y su estado. El CANON viejo de junio de 2026 era estático; **ya no manda** y quedó como archivo.

## Reglas para leerlo (Claude y vos)
1. **El Juan de hoy siempre tiene la última palabra.** Si lo que pedís choca con lo que dice acá, **se te pregunta**: no manda el canon ni manda una versión anterior, decidís vos en esa sesión. Lo anotado es contexto, no una orden.
2. **Citar con fecha y estado.** Nunca «el canon dice…»: «en `FILOSOFIA.md` (10/11/2026, *propuesta*) dice…».
3. **Los estados mandan:** `confirmada` / `ajustada` (Juan dijo que sí) → se usan; `propuesta` → se usa avisando que es una hipótesis; `descartada` → no se vuelve a proponer.
4. **Si algo choca** (el canon con lo que pedís, dos fuentes entre sí, un libro con tu clase), se muestran las dos y **se le pregunta a Juan de la sesión**. Su respuesta vale para esa sesión; si es un cambio de criterio, se anota en `vivo/REGISTRO_DE_CAMBIOS.md`.
5. **Lo que se calcula** (notas, intervalos, escalas, acordes) **sale del motor** (`MOTOR/data/`), no de acá.
6. **La voz** para escribir en tu nombre está en `MARKETING/EDITOR_IA/guion/voz/AVATAR.md`.

## Qué leer según lo que se haga

| Si se va a… | Leer |
|---|---|
| Armar un **guion** (reel, clase, video) | `vivo/HERRAMIENTAS_DE_GUION.md` + `vivo/FILOSOFIA.md` + la voz (`AVATAR.md`) |
| Armar un **curso o material** | `/curso <tema>` (parte del árbol de fichas) + `vivo/MOLDE_DE_MATERIAL_DE_CURSO.md` + `vivo/FILOSOFIA.md` |
| Escribir **notación o nombres** (Maj7, grados, CAGED…) | `vivo/NOTACION_Y_NOMBRES.md` |
| Nombrar un **sistema propio** (machete, capas…) | `vivo/SISTEMAS_PROPIOS.md` |
| Pensar en un **alumno** | `vivo/PERFILES_DE_ALUMNOS.md` |
| **Trabajar con Juan** (cómo habla, decide, corrige) | `vivo/NOTAS_DE_APRENDIZAJE_DE_SESIONES.md` |
| Ver **qué cambió y qué espera confirmación** | `vivo/REGISTRO_DE_CAMBIOS.md` |
| Ver **la evidencia** detrás de todo | `vivo/COMPARACION_2026-11-10.md` |

## Las carpetas

| Carpeta | Qué hay | Cómo se trata |
|---|---|---|
| `vivo/` | Lo que Claude lee: filosofía, notación, sistemas, herramientas de guion, molde de curso, perfiles, notas de sesiones, registro de cambios, la comparación | Se actualiza. Cada ítem con estado, fecha y evidencia |
| `fuentes/` | De dónde sale: guías pedagógicas (en PDF y en Markdown), temáticas centrales, núcleos pedagógicos, **referencia del curso OPI 2.0** | Material de consulta. Fotos de un momento: pueden estar desactualizadas |
| `archivo/` | Lo de junio de 2026: el CANON estático, las instrucciones y el prompt de la era Google Drive, el briefing, los perfiles originales, un duplicado de la planilla | Solo antecedente. **No manda.** No se borra |

## Cómo se actualiza
1. Al cerrar una sesión, **`/aprenderdemi`** anota lo que aprendió de cómo enseñás, hablás y decidís. Entra como **propuesta** en `vivo/REGISTRO_DE_CAMBIOS.md` y en `vivo/NOTAS_DE_APRENDIZAJE_DE_SESIONES.md`.
2. Vos lo revisás en Obsidian: `confirmada`, `ajustada` o `descartada`.
3. Lo confirmado se pasa al archivo que corresponde, con fecha. Lo reemplazado queda tachado, con el rastro.
4. Los guiones y los materiales que se arman después **leen lo confirmado y lo propuesto (avisando)**.

## Privacidad
- **No se anotan nombres de alumnos ni datos sensibles.** La planilla original de núcleos (`fuentes/Nucleos_pedagogicos_Juan_Nieva.xlsx`) tiene nombres: está solo para vos; la versión en Markdown **no los trae**. Hay un duplicado exacto en `archivo/`.
- El curso OPI es de Franco Pisso (© 2026): se resume como referencia, no se copia.

## Lo que se movió el 10/11/2026 (de → a)

| Archivo | Ahora está en |
|---|---|
| `CANON_pedagogico_Juan_Nieva.md`, `INSTRUCCIONES_CLAUDE.md`, `PROMPT_inicio_de_chat_Claude.md`, `PERFILES PEDAGOGICOS.txt`, Briefing de sesión, planilla duplicada | `archivo/` |
| Guías (iniciación, repertorio, oratoria, rasgueo por capas), temáticas centrales, núcleos pedagógicos | `fuentes/` (con versión en Markdown) |
| `NOTAS_DE_APRENDIZAJE_DE_SESIONES.md` | `vivo/` |
| «Investigación: escalar sin vender tiempo» y «Plan de contenido» (son estrategia de negocio, no pedagogía) | `DIRECCION/estrategia_junio_2026/` |

## Pendientes

Las **P1 a P10** quedaron **confirmadas** el 10/11/2026 (historial en `vivo/REGISTRO_DE_CAMBIOS.md`). Falta: que Juan actualice `vivo/PERFILES_DE_ALUMNOS.md`, leer la **«Triple D»** de OPI (falta el video de la Unidad 2, clase 6), probar el Canvas de video y decidir si la escasez entra en los guiones. El resto, en `MOTOR/docs/bitacora.md`.
