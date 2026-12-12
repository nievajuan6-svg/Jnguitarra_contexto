---
name: triage-idea
description: Evalúa una idea o proyecto del repo APPS (carpeta con idea, boceto o prototipo) y propone una decisión Avanzar / Pausar / Descartar / Fusionar con otra. Usar al inventariar lo existente o cuando aparece una idea nueva. No modifica nada salvo el informe.
---

# Triage de una idea

## Entradas
- La carpeta de la idea (o su nombre en `catalogo.json`).

## Pasos
1. Leer su `CLAUDE.md`/`ESTADO.md` (si existen) y los archivos de la carpeta; ver su fila en `catalogo.json`.
2. Responder, **solo con lo que se ve en los archivos** (lo demás, «sin verificar»): qué es, para quién, qué problema resuelve, qué datos maneja (¿personales? ¿pagos?), alcance mínimo, riesgos, esfuerzo estimado, y con qué otra cosa del repo se solapa o podría fusionarse (la visión es una super app integrada).
3. Proponer una decisión con su motivo: **Avanzar / Pausar / Descartar / Fusionar con X**.
4. Escribir el informe en `docs/revisiones/AAAA-MM-DD_<carpeta>_triage.md` con la plantilla `estandares/plantillas/informe-revision.md`.

## Reglas
- No inventar: si algo no se puede comprobar leyendo archivos, marcar «sin verificar» y decir qué haría falta.
- No mover, renombrar ni borrar nada. Proponer, no decidir: la decisión es de Juan.
- Terminar con un resumen de una línea: decisión propuesta y motivo.
