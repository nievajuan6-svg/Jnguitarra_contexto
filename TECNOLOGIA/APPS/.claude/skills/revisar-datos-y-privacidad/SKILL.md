---
name: revisar-datos-y-privacidad
description: Revisa qué datos guarda una app o herramienta del repo APPS, si el trabajo no regenerable está respaldado en Git, y la procedencia de contenido de terceros (autor citado, fuente anotada). Usar antes de Beta, ante cambios de esquema o formato, y en la revisión trimestral. No corrige.
---

# Revisar datos y privacidad

## Entradas
- Carpeta de la app y etapa objetivo.

## Pasos
1. Leer `ESTADO.md` y `estandares/checklist-profesional.md` §5.3.
2. Inventariar los datos: dónde se guardan (archivos, `localStorage`, Supabase, JSON del repo), si hay datos personales, si hay pagos. Para Supabase: leer las migraciones y las políticas de acceso que haya en el repo (`_comun/web-referencia/*.sql` y similares).
3. **Trabajo no regenerable:** listar lo que no se puede reconstruir (correcciones del revisor en `MOTOR_TEORIA/herramientas/lector-partituras/salida/*/json`, `_notas/`, `catalogo.json`) y comprobar con `git ls-files` / `git check-ignore` que está versionado y no ignorado. Comprobar que el último commit no es de hace mucho si hay cambios pendientes (`git status`).
4. **Formatos versionados:** verificar que cada formato de datos tenga número de versión y que lo nuevo sea aditivo (ver `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`).
5. **Contenido de terceros:** comprobar que cada tema/obra nombra a su autor y anota su fuente (`origen`); que solo se usan los acordes del autor original y no la edición ni la impresión del libro. Si el uso pasa de personal a público, avisar que conviene consultar a un profesional (no es consejo legal).
6. Informe en `docs/revisiones/AAAA-MM-DD_<app>_datos.md`.

## Reglas
- No modificar nada. Marcar «no verificable» lo que requiera acceso a paneles externos (Supabase, hosting) y pedir la evidencia.
