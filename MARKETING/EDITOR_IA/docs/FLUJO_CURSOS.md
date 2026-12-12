# Flujo de un curso corto gratis: del guion a la plataforma

> **Versión simple y vigente, paso a paso: `COMO_HACER_UN_CURSO.md`.** Este documento queda como referencia de lo que falta decidir.

Para Juan. Un curso a la vez. El guion se arma en la ficha **GUION** de `EDITOR_IA.html` (plantilla "Guion para curso").

## Los pasos
1. **Guion.** Plantilla "Guion para curso": gancho (hasta 0:15) → victoria rápida (antes de 1:30) → observación → concepto mínimo → aplicación → ejercicio → puente. Clase de 3 a 6 minutos. El checklist de la plantilla marca el avance de cada clase.
2. **Grabar en OBS.** Una escena fija, 16:9, 1080p. Una clase = un archivo. Si te equivocás, repetí la frase y seguí: se corta al editar.
3. **Pasar a `CRUDOS/`.** Nombre sin espacios y con la fecha primero: `AAAA-MM-DD_curso_NN.mp4`. Los originales no se tocan.
4. **Transcribir (opcional).** Pedile a Claude "Transcribí la clase 1 de CRUDOS" (faster-whisper, local y gratis): sirve para ubicar cortes y chequear que dijiste lo guionado.
5. **Editar** en DaVinci (cortes, LUT, un título simple) o recortar con Kinocut.
6. **Exportar a `EXPORT/LARGOS/`.** MP4 H.264 con audio AAC, 16:9, 1080p. Nombre `NN-nombre-de-la-clase.mp4`. **La numeración manda**: la carga masiva de la web asigna los IDs en orden.
7. **Portada** del curso: `editor/` → formato "Portada de curso" (16:9). Título y textos en tabla para aprobar.
8. **Subir a Bunny** (biblioteca de cursos, a mano), en orden.
9. **Cargar en la web:** admin → el curso → carga masiva de Bunny, IDs uno por línea en el mismo orden. Según el plan de la web, en chacarera van todas las clases abiertas y la cuenta se pide solo para lo extra (PDF, guardar avance, clase siguiente).
10. **Mirar una clase en el celular** (lo hace Juan).
11. **Promocionar** con reels (sistema `reels/`, palabra clave CHACARERA).
12. **Medir** a las 3 o 4 semanas en Métricas → "Dónde paran". El plan decide con unas 10 personas que terminen el curso.

## Lo que falta armar o decidir
| Qué | Estado |
|---|---|
| Tonalidad y acordes de la estrofa de La Flor Azul | Decide Juan (define la clase 4) |
| Con qué se practica la estrofa: leguero a 85 bpm o pista propia | Decidir |
| Cómo le llega el curso a quien comenta CHACARERA | Decidir (no está escrito) |
| Cómo convive con "Chacarera YA" y el curso de rasgueo actual (`plan_escalera_cursos.md` de la web) | Decidir |
| Nombre del curso y de las clases | Se aprueban en tabla |
| Intro, cierre y número de clase animados | Falta (Remotion, Fase 4) |
| Material extra con cuenta: PDF o partitura de la estrofa | Falta (acordes y estructura; sin la letra completa) |
| Subtítulos para clases largas | Falta, opcional (hoy el sistema es para reels 1:1) |

## En qué se apoya la plantilla de curso
- Canon pedagógico: escucha → observación → concepto mínimo → aplicación → **ejercicio concreto siempre**; ritmo en capas; poca teoría.
- Datos de la web: los cursos gratis largos no los termina casi nadie y la clase 1 de chacarera retiene bien; el plan fija 4 a 5 clases de 3 a 6 minutos y un solo paso siguiente.
- Investigación: tope de 6 minutos por video (Guo, Kim y Rubin, 2014, edX, 6,9 millones de sesiones; https://doi.org/10.1145/2556325.2566239). El resto (victoria rápida, terminar con un paso concreto) viene de blogs de empresas: dirección, no cifras.
