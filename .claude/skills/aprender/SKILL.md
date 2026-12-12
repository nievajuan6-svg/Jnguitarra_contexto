---
name: aprender
disable-model-invocation: true
description: "Procesa resultados de lo publicado (CSV, informe, «la semana del…») y pasa a APRENDIZAJES.md lo que confirmo o descarto. Usar con «confirmo», «descartá esa» o «anotá lo que aprendiste de mí». No usar para armar guiones ni contenido nuevo."
---
Trabajás en `C:\Users\dell\Desktop\ESCUELA DE GUITARRA`. Leé `METRICAS/CLAUDE.md` y `TRABAJO/APRENDER/APRENDIZAJES.md` (reglas y plantilla de tarjeta) si es una sesión nueva.

## Reglas duras
- **Contar personas, no porcentajes.** Con pocas personas **no se confirma nada**: queda «probando».
- **Juan decide** qué pasa a «confirmado» o «descartado». Vos proponés.
- **Una cosa por vez**: si dos cosas cambiaron juntas, decilo y no atribuyas el resultado a una sola.
- **Nunca datos de alumnos** ni nombres de seguidores; no descargues comentarios.
- Python con `python -I`.
- Cada dato de Meta: **confirmado** o **a comprobar**. (Línea de base: 13/11/2026; lo anterior sirve solo para buscar pistas.)
- Seguí las **reglas de aprendizaje aprobadas el 16/11/2026** (`TRABAJO/APRENDER/SISTEMA_QUE_APRENDE.md`): niveles pista/probando/confirmado, juzgar cada pieza por la métrica de su función, alcance no es venta, y **siempre la tabla comparativa Instagram + Facebook** (aunque Juan hable de una sola).

## Pasos
## Modo A — resultados nuevos (CSV, informe, semana)
1. **Ubicar los datos.** La fuente es la **API de Meta** (reconectada el 16/11/2026): corré `python -I METRICAS\scripts\meta_diagnostico.py` y `python -I METRICAS\scripts\meta_descargar.py` (solo leen; tarda varios minutos, correrlo en segundo plano) → `METRICAS/datos/meta/` (`publicaciones.json` con vistas, alcance, guardados, compartidos por pieza de Instagram; `facebook_videos.json` con los videos de Facebook del CSV de Business Suite). Un CSV de Business Suite (`METRICAS/datos/`) solo completa lo que la API no da (`meta_importar_csv.py`). Si es el «Informe para Claude» de la web, usá lo pegado. Decí qué período cubre.
2. **Unir con las piezas.** Cada pieza se identifica por su **ID de Meta + la etiqueta de Juan**; no se adivina por fecha o descripción. Completá su fila en `METRICAS/campanas/<clave>.md` y, si existe, en `MARKETING/CONTENIDO/<slug>/PLAN.md` («Resultados»). **Siempre armá la tabla comparativa Instagram + Facebook** de la misma pieza (Facebook mide reproducciones de 3 s y de 1 min; Instagram, vistas: rotulalas). Si una pieza solo existe en una red, decilo. Se mide por pieza **alcance, vistas/reproducciones, guardados, compartidos, comentarios y seguidores nuevos**; **las visitas a la web no se pueden atribuir a un reel**, solo a la campaña entera: marcalo «señal débil, a comprobar». Si algo no se puede unir con seguridad, preguntale a Juan.
3. **Comparar con lo esperado.** La propuesta de el skill `contenido` decía «qué se mide» y la hipótesis de cada pieza: ¿se cumplió? Escribilo en una línea por pieza, con **personas** (no %).
4. **Proponer tarjetas** en `TRABAJO/APRENDER/PROPUESTAS.md`, con la plantilla de ese archivo: prueba con códigos y números, estado **probando**, y «qué hacer con esto». Si una tarjeta existente cambia de estado o se contradice, proponelo (no lo apliques solo): Juan confirma.
5. **Señales para elegir formatos.** Si el resultado cambia cómo conviene elegir formatos, proponé la línea para `TRABAJO/APRENDER/CRITERIOS.md` (sección «Señales aprendidas»), también para que Juan apruebe.
6. **Resumen para Juan en 5 líneas:** qué funcionó, qué no, qué probar, qué grabar, qué falta medir. Después, en `BITACORA.md` de `METRICAS/` (o la de EDITOR_IA si afecta al contenido), 2–3 líneas.

## Modo B — Juan confirma, ajusta o descarta propuestas
Lo que confirma pasa de `PROPUESTAS.md` a `TRABAJO/APRENDER/APRENDIZAJES.md` (tarjeta con su prueba, estado **confirmado**, fecha); lo que descarta queda en «Descartado» con el motivo (no se borra). Solo Juan decide; sin su palabra no se mueve nada.

## Modo C — lo que esta sesión aprendió de cómo enseña y decide
Leé y seguí `canon.md` (en esta misma carpeta): anota propuestas en el canon vivo (`MOTOR/canon/vivo/`); Juan las confirma en Obsidian.

## Cierre
Mostrá la lista de cambios propuestos (tarjetas nuevas, cambios de estado, filas actualizadas). Lo único que escribiste «firme» son los **resultados** de las fichas de campaña; las tarjetas y criterios quedan «para confirmar».
