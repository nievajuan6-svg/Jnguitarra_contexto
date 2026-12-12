# Teoría musical, datos y herramientas de partituras

- **Etapa:** Beta (documentación) / Prototipo (herramientas)
- **Perfil:** interna
- **Última actualización:** 2026-11-10
- **Decisión de triage:** Avanzar

## Qué es
La teoría de QUINT explicada en prosa y JSON, más los datos (repertorio de 1.410 temas, importados) y las herramientas que convierten libros en temas: el importador OCR y el lector/revisor/exportador con Claude.

## Para quién es
Juan y las apps del repo.

## Datos que maneja
- Trabajo no regenerable: correcciones del revisor (JSON), `docs/`. Los PDF de `TRABAJO/LIBROS/` están fuera de Git.

## Stack
Markdown + JSON; Python (importador, entorno `.venv`); Node (lector, revisor, exportador).

## Dónde vive y qué se publica
No se publica. Ver `CLAUDE.md` de la carpeta.

## Lo abierto ahora (2026-11-10): los dos árboles y el canon vivo
- **Árboles Folclore (LEMPA) y Jazz (Berklee)** × pilares Teoría, Audiopercepción, Técnica y Ensamble (con Repertorio), Tecnología reservada y Filosofía: **64 fichas esqueleto** en `biblioteca/conceptos/` y un visor editable con guardado automático (`ABRIR_VISOR_ARBOLES.bat`). Claude parte del árbol con `/motor <tema>` y `/curso <tema>`. Detalle: `docs/bitacora.md` (10/11/2026).
- **Canon vivo (10/11/2026):** `canon/LEEME.md` + `canon/vivo/` (filosofía, notación, sistemas, herramientas de guion, molde de curso, registro de cambios, comparación con tus clases, libros y OPI) + `canon/fuentes/` (incluye la referencia del curso **OPI 2.0**, de donde sale el PAT). El CANON de junio quedó en `canon/archivo/` y **no manda**. **Juan confirmó las P1 a P10** el 10/11 (III = «tónica», CAGED siempre, «cadena de dominantes», «primero el resultado», «10/10/80»). Regla: ante un choque, se le pregunta a Juan de la sesión. Se actualiza con `/aprenderdemi`.
- **Pendiente principal:** que Juan confirme el **dominio** de cada ficha del árbol y actualice `PERFILES_DE_ALUMNOS`. Abiertos: la **«Triple D»** de OPI (falta el video), el Canvas de video, la escasez en guiones. Otros (programas de la LEMPA y Berklee-guitarra, OCR, `TRABAJO/LIBROS/nuevos`, Obsidian): misma entrada de la bitácora.

## Lo abierto ahora (2026-11-08): fuentes a Markdown
- **Notas de Gemini (401 clases):** convertidas a Markdown **anonimizado y categorizado** (por sesión, temática, preguntas, tareas y canciones): `datos/importados/notas-gemini/` ([LEEME](datos/importados/notas-gemini/LEEME.md)). Borrador: **Juan revisa** la anonimización, las temáticas y qué va a la biblioteca.
- **PDF → Markdown (un archivo por PDF):** herramienta `herramientas/pdf-a-markdown/`; inventario en `datos/importados/libros-md/INVENTARIO.md`. **Convertidos (2026-11-08):** Herrera Vol. 1 y Vol. II (OCR), **Armonía en Capas 1 y 2**, **Cajita de música argentina** (Falú, OCR), La guitarra en el folclore, el **libro de Juan** (V1 con texto, V2 por OCR con 174 gráficos recortados), 8 libros más con texto y 35 PDF de material de clases. **Aguilar «Aprender a escuchar música»** (OCR de hojas dobles; 21 gráficos recortados: planillas de análisis de audición y fragmentos de partitura). **Pendientes de OCR:** 36 libros y 34 PDF de material de clases escaneados; cancioneros (partituras) sin tocar. Los gráficos se guardan como imágenes (`_figuras/`); recrear los clave en Python es un paso aparte por figura.
- **Transcripciones de las clases grabadas:** cuando terminen, mismo tratamiento (`TRABAJO/TRANSCRIPCIONES/`).

## Próximo paso concreto
- **Próxima sesión (fresca, anotado por Juan 2026-11-08):** piloto de la biblioteca (*dominantes secundarios* y *sustitutos tritonales*: fichas + mapa de Obsidian con alias + 10 preguntas multiple choice con fuentes), **planilla de audición en Python** (Aguilar) y **extractor de cifrados + machete modal (SVG), empezando por folklore**. Detalle y orden: `../TECNOLOGIA/APPS/ideas/planilla-audicion-y-extractor-machete/IDEA.md`.
- **Juan:** leer 5 notas individuales y 2 grupales de `notas-gemini/sesiones/` y confirmar anonimización y temáticas; elegir el siguiente libro después de Herrera.
- **Claude:** convertir los PDF con texto (14 libros, 39 de material de clases); OCR de los escaneados por prioridad; proponer fichas de `biblioteca/` (dudas, clases, conceptos, canciones) **para aprobar**.

## Próximo paso (anterior)
Ver `docs/PROXIMOS_PASOS.md` (raíz de `APPS`) para el orden de trabajo y `../docs/cerrados/plan_orden.md` para cómo se ordenó esta carpeta.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
| 2026-11-10 | Exploración | Posibilidades y brechas entre la especificación del MOTOR y el código común de las apps; sin aprobar ni incorporar código o datos | `herramientas/github/posibilidades.md` |
