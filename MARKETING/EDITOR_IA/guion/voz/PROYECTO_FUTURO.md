# Proyecto futuro: que GUION aprenda de los videos de Juan

Anotado el 2026-11-06 a pedido de Juan. **Hoy está hecha la base** (`FUENTES.md`, `VOZ_Y_ESTILO.md`, `AVATAR.md`, `analizar_voz.py`). Lo de abajo se hace de a poco, con el OK de Juan en cada paso.

## Idea
Con cada curso, reel o video terminado, el sistema **lee los subtítulos corregidos** (lo que realmente quedó), actualiza el perfil de cómo enseña y habla, y **propone** mejoras de plantillas de guion y textos. Juan aprueba; nada cambia solo. El mismo perfil sirve para jnguitarra.com (landing, FAQ, descripciones, mails).

## Ciclo por cada curso (módulo)
1. Juan termina el video en DaVinci y exporta el `.srt` corregido (*Timeline > Export > Subtitle*) a `CRUDOS/<curso>/`.
2. `python guion\voz\analizar_voz.py <srt> --md guion\voz\ULTIMO_ANALISIS.md` (0 tokens).
3. Claude compara con `VOZ_Y_ESTILO.md`, **propone** qué cambió (muletillas, largo de frases, ganchos, estructura de las clases) y qué ajustar en la plantilla de guion «Clase de armonía».
4. Juan aprueba → se actualiza el perfil y la plantilla. El curso de Armonía tiene **6 módulos**: es el momento ideal para empezar (módulo 1 ya hecho).

## Mejoras posibles (por orden de valor)
1. **Más fuentes solas de Juan:** módulos 2 a 6, los reels publicados, el curso gratis. Subir de ~5 800 a decenas de miles de palabras.
2. ~~Separar quién habla~~ **Hecho (2026-11-06):** las notas de Gemini traen quién habla; `extraer_voz_juan.py` saca la voz de Juan de 345 clases. Falta lo mismo para las clases grabadas por OBS en `CRUDOS/` (sin etiquetas de voz).
3. **Categorizar temáticas** (primera versión hecha en `TEMAS_Y_DUDAS.md` con 22 temas por palabras clave; falta afinarla con Juan y por fragmento): etiquetar cada fragmento por tema (grados, tríadas, ritmo, chacarera, escuchar, práctica, miedo a la teoría…) y por función (gancho, explicación, tocá con vos, tarea, cierre). Sirve para buscar «cómo expliqué X» y reutilizarlo.
4. **Banco de frases y analogías** propias («golpecito imaginario», «enseñarle a la mano»), con minuto y video de origen.
5. **FAQ y objeciones reales** (dudas detectadas en `TEMAS_Y_DUDAS.md`; falta redactar las respuestas en su voz y revisarlas con Juan): extraer las preguntas que hacen los alumnos y cómo las responde Juan → FAQ de la web y guiones de reel.
6. **Glosario de su vocabulario** (cómo nombra cada concepto) para que Claude no cambie los términos (alineado con el CANON).
7. **Muletillas en el tiempo:** contar «¿no?», «¿tamo?», «¿ok?» por video y mostrar si bajan (objetivo de su guía de oratoria).
8. **Qué funciona:** cruzar con métricas (`METRICAS`): qué ganchos y qué títulos trajeron más clics/mails, para que el aprendizaje no sea solo de estilo.
9. **Modo propuesta en el editor** (ver `docs/PLAN_EDITOR_IA_V2.md`): títulos y textos sugeridos en la voz de Juan, pendientes hasta que él acepte.

## Reglas
- Solo textos de **Juan hablando**; no mezclar voces de alumnos. No copiar datos personales ni groserías a textos públicos ni al repositorio.
- El perfil **propone, no impone**; los textos de venta, precios y fechas los pone Juan.
- La teoría musical sale del CANON, no del perfil de voz.

## Relación con el generador viejo
`APPS/GENERADOR_CONTENIDO` (panel local, `localhost:3210`) ya tiene `notes.json` con 161 notas de alumnos estructuradas (tema, dificultad, pregunta, próximo paso) y una pantalla de ideas con evidencia. Lo que se hizo acá es más grande (345 clases, la voz de Juan aparte). A decidir con Juan: regenerar `notes.json` con todo el material nuevo y que las ideas del panel salgan de ahí, o dejar el panel como está y que este sistema alimente solo a GUION y a la web.
