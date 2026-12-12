# Fuentes de la voz de Juan (dónde están y cuáles sirven)

Actualizado 2026-11-06. Los archivos **no se movieron**: acá solo se indica dónde están. Si se reordenan las carpetas (plan en `../../PROYECTO_FUTURO_ORDENAR_LA_EMPRESA.md`), corregir estas rutas y `SOLO_JUAN` en `analizar_voz.py`.

## A. Solo habla Juan (se usan en el análisis automático)
| Fuente | Ruta (desde `MARKETING/EDITOR_IA/`) | Qué es | Palabras aprox. |
|---|---|---|---|
| Armonía Aplicada 100 % · módulo 1 | `CRUDOS/ARMONIA 01/Subtítulo Armonia 01.srt` | Subtítulos **corregidos por Juan** del montaje final (9 clases). La mejor fuente: es lo que realmente quedó. | 3 351 |
| Curso gratis de chacarera | `reels/trabajo/curso-rasgueo-de-chacarera-gratis/transcripcion_small.txt` | Transcripción cruda (Whisper) del curso gratis. | 2 469 |
| Reels ya publicados | `reels/trabajo/reels-existentes/*/transcripcion_small.txt` | Textos muy cortos (algunos vacíos). | pocas |

Total hoy: **≈ 5 800 palabras**. Es poco: sirve para una primera foto, no para conclusiones firmes.

## A2. Clases en vivo con alumnos: las «Notas de Gemini» (la fuente grande)
`guion/notas gemini/` (401 `.docx` de Google Meet, abril a octubre de 2026: EGC 1.ª edición, EGC julio/septiembre y 344 clases individuales). Cada nota trae un **resumen/detalles de Gemini** y la **transcripción con quién habla** («Juan Nieva: …»), así que se puede separar la voz de Juan de la de los alumnos.
- `extraer_voz_juan.py` saca solo lo de Juan (**2,36 millones de palabras**), las dudas de los alumnos y los resúmenes por clase, sin nombres ni correos, a `guion/voz/corpus/` (**fuera de git**, igual que la carpeta de notas).
- `analizar_voz.py --solo-tipo …` y `analizar_temas.py` los analizan. Resultado: `VOZ_Y_ESTILO.md` (2b) y `TEMAS_Y_DUDAS.md`.
- **Privacidad:** son notas de alumnos (nombres, correos). `.gitignore` las excluye. No copiar a textos públicos.
- Parte de estas notas ya se usó para armar el generador viejo: `TECNOLOGIA/APPS/GENERADOR_CONTENIDO/panel-guitarra/data/notes.json` (161 notas, con campos `temas`, `dificultad`, `pregunta`, `proximo_paso`). Es un subconjunto estructurado; no se tocó.

## B. Hablan Juan **y** otra persona (sin separar)
Whisper no separa quién habla; mezclar estas fuentes llenaría el perfil con la voz de los alumnos.
| Fuente | Ruta | Nota |
|---|---|---|
| Clases en vivo 1:1 (clases 1 a 3) | `reels/trabajo/armonia-01/clase-a|b|c/transcripcion_small.txt` (copias en `CRUDOS/ARMONIA 01/TRANSCRIPCION_clase-1..3.txt`) | Charla con alumnos, con datos personales y lenguaje de confianza. |
| Clase 4 con Marco | `reels/trabajo/marco-04/…` (= `TRANSCRIPCION_clase-4.txt`) | Marco habla mucho. |
| Clase con Miguel Escobedo | `reels/trabajo/miguel-escobedo-04/…` | Idem. |
| Otras en `CRUDOS/` | `Luis Guardiola 03`, `Nico Cristilli 04`, `Walter rios 2` | Sin transcribir; presumiblemente clases en vivo. |
Estas son las grabadas con OBS (sin etiquetas de voz). Las mismas clases en vivo, vistas por Meet, **sí** están separadas en la sección A2.

## C. Lo que Juan ya escribió sobre sí mismo (muy valioso)
| Fuente | Ruta |
|---|---|
| **Guía de oratoria «Alumbrar»** (8 págs.: respiración, pausa, síntesis, muletillas, frase de precio, presentación del curso) | `MOTOR/canon/fuentes/GUIA_GUIA-ORATORIA-JUAN-NIEVA.pdf` (y su versión `.md`) |
| Canon vivo de Juan (cómo enseña; **no es una ley**) · el de junio quedó en `archivo/` | `MOTOR/canon/LEEME.md` |
| Instrucciones permanentes de junio (cómo trabajar con Juan; era Google Drive) | `MOTOR/canon/archivo/INSTRUCCIONES_CLAUDE.md` (lo vigente está en `vivo/FILOSOFIA.md` §4) |
| Plan de contenido, temáticas centrales, briefing, curso OPI 2.0 (referencia de oratoria) | `DIRECCION/estrategia_junio_2026/`, `MOTOR/canon/fuentes/` y `MOTOR/canon/fuentes/OPI_2.0_REFERENCIA.md` (ya convertidos a Markdown) |

## D. Cuidados al usar estas fuentes
- **Whisper y Meet escriben mal términos propios** («CAGED» sale como *Kaget*) y a veces normalizan a tuteo: el conteo voseo/tuteo del texto **no decide** (Juan eligió voseo).
- Los textos de clases en vivo (los `TRANSCRIPCION_clase-*` de `CRUDOS/ARMONIA 01/`) traen **groserías y datos personales** de alumnos: no copiarlos a textos públicos ni al repositorio.
- El módulo 1 es mucha música dicha en voz alta («do re mi», «un dos tres y»): ensucia las estadísticas de palabras. `analizar_voz.py` solo cuenta; la lectura va en `VOZ_Y_ESTILO.md`.
