# Desafío de nivel v3 (carpeta `desafio-nivel-v2`)
estado: borrador sin publicar · actualizado: 2026-12-14

Versión corta: 10 a 12 preguntas, 2 por dimensión (mástil, acordes, armonía funcional, oído, lectura rítmica; ritmo folclórico solo si marca folclore). Antes pregunta qué busca, qué le frena y cómo toca hoy. Anónimo, sin registro. El original (`../desafio-nivel/` y `../../ideas/tests-sueltos/`) no se toca.

## Qué leer
`ANALISIS_PREGUNTAS_V3.md` §4 (recorrido corto, vigente) → `DISENO.md` (diseño pedagógico) → `DECISIONES.md` (lo que pisa al diseño) → `CONTRATO.md` (forma de los datos entre piezas) → `PENDIENTES_MOTOR.md` (teoría escrita a mano que falta pasar al motor).

## Comandos (desde esta carpeta)
| Qué | Comando |
|---|---|
| Armar `index.html` (un solo archivo, tope 350 KB) | `node construir.mjs --check` |
| Pruebas | `node --test "src/*.test.js" "src/banco/*.test.js" "informe/*.test.js" "datos/*.test.js"` |
| Cuatro alumnos simulados en navegador (capturas en `pruebas/capturas/`, sesiones en `pruebas/salida/`) | `node pruebas/recorrido.mjs [lucia martin diego sofia]` |
| Informe para Juan con las sesiones | `node informe/informe.mjs <archivo.json o carpeta> --salida informe.html` |

`?semilla=N` repite el mismo recorrido. `#exportar` muestra las sesiones guardadas en el navegador.

## Reglas de esta app
- La teoría sale del motor (`MOTOR/data/`, `_comun/motor/teoria.js`). Si falta algo, va al motor como borrador.
- Textos en la voz de Juan: cortos, sin ayudas ni pistas, sin repetir un dato en dos lugares. Frases prohibidas en el `CLAUDE.md` de la raíz.
- Los distractores no pueden delatar la correcta (ni por forma ni por parecerse a las demás).
- Guardado: `JNGUITARRA_V2/supabase/migrations/0139_desafio_anonimo.sql` (único lugar del SQL) está escrito y **sin ejecutar**. Sin `DN_CONFIG` los datos quedan en el navegador.
- Antes de publicar: probar el SQL, revisar el contrato con la página `/desafio` de la web (hoy oculta) y los eventos `data-analitica`.
