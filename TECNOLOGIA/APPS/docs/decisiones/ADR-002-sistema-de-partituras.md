# ADR-002: Reglas del sistema de partituras (lector, revisor, exportador)

- **Fecha:** 2026-10-13
- **Estado:** Aceptada
- **Decide:** Juan

## Contexto
Se armó un sistema para pasar libros de partituras con cifrados a SVG editables y a temas de Machete Modal: Claude lee las páginas, una persona revisa en el revisor y lo revisado se exporta (`MOTOR_TEORIA/herramientas/lector-partituras/`, formato en `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`).

## Decisión
1. **Lector:** Claude con un modelo barato (Haiku) vía `claude -p`, página por página. Solo transcribe lo impreso; ante la duda marca `?`, no inventa. La tonalidad, el estilo y el subtítulo no se deducen: los completa la persona.
2. **Fuente de verdad:** el cifrado real. El `%` es notación, no dato: en el cifrado de un compás con `%` se guarda el acorde que repite.
3. **Publicación gradual:** a Machete Modal pasan **solo los temas revisados** (dos revisiones humanas). Supabase no se toca hasta nueva decisión.
4. **Jazz y folclore se mezclan** en el buscador de Machete Modal; los 1.410 temas de jazz se revisarán más adelante con el mismo sistema (`MOTOR_TEORIA/docs/planes/plan_1410.md`), sin tirar lo ya cargado.
5. **Derechos y autoría:** de cada tema se nombra al autor; del libro se toman solo los acordes del autor original, no la edición ni la impresión; la fuente queda anotada en `origen`. Uso personal y de la escuela; si cambia, se consulta a un profesional.
6. **Respaldo del trabajo humano:** las correcciones del revisor (los JSON) se versionan en Git; imágenes y SVG se regeneran y no.

## Consecuencias
- La calidad del lector se mide comparando su lectura original con la corrección humana (se conserva en `json/_original/`).
- Cambiar el modelo o el prompt se registra y se mide antes de aplicarlo a un libro entero.
