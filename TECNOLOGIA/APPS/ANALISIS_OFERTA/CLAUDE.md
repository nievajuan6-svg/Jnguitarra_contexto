# ANALISIS_OFERTA/ — analizar lo que sabemos de los alumnos para decidir los próximos cursos

## Qué es
El proyecto de Juan (30/10/2026) para ordenar la **oferta**: juntar en un solo lugar lo que dicen y hacen los alumnos (notas de sus clases, respuestas del cuestionario de ingreso, métricas de la web, capturas de Instagram, Facebook y YouTube) y, con eso y los 20 años de oficio de Juan, decidir las dos temáticas de los próximos cursos gratis y los dos pagos de la escalera de valor. **Local: no se publica ni se sube a ningún lado.**

## Dónde vive cada cosa
| Qué | Dónde |
|---|---|
| Lo que Juan deja para analizar | `entradas/web/` (export de la web y de Métricas), `entradas/redes/` (capturas de Instagram, Facebook, YouTube) |
| Lo que sale del análisis | `salidas/` (por ejemplo `notas_pedagogicas.md`) |
| Scripts | `analisis/` (`extraer_notas.py`: lee las notas de `GENERADOR_CONTENIDO` y arma el resumen sin nombres) |

## Qué NO tocar
- `entradas/` y `salidas/` están en el `.gitignore` **a propósito**: tienen datos de alumnos y de la web. Nunca sacarlos del `.gitignore`, copiarlos a otro repo ni pegarlos enteros en un chat.
- Las notas originales viven en `../GENERADOR_CONTENIDO/panel-guitarra/data/notes.json` y no se modifican. Todo lo que sale de acá va **sin nombres** (se reemplazan por `[alumno]`).
- Las decisiones pedagógicas y el texto de venta son de Juan (el canon vivo de Juan, `MOTOR/canon/LEEME.md`, es su forma de enseñar actualizada, no una verdad estricta); esta carpeta propone, no decide.

## Cómo usarla
1. `python analisis/extraer_notas.py` → crea `salidas/notas_pedagogicas.md`.
2. Poner los exports en `entradas/` y pedirle a Claude que los cruce con `salidas/`.
