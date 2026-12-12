---
name: feedback-ted-greene-aprendido-de-correcciones
description: Antes de detectar más diagramas de Ted Greene (hoja 25+) leer lo aprendido de las correcciones de Juan en las hojas 16-24
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7be4d84d-76e3-4b72-a5ec-fab6f899aee2
  modified: 2026-12-02T00:18:20.251Z
---

Juan corrigió 167 de 430 acordes (hojas 16-24). Errores principales de la detección: punto leído como X (93), X inventada (85), casillero 5 falso (~61), círculos sin pintar no vistos (50), cuerdas al aire sin leer.

**Why:** las hojas 17-24 se pasaron sin el clasificador entrenado (solo aprendió de la 16) y «ok» del sistema no garantiza que el diagrama esté bien (Juan corrigió 25 % de los «ok»).

**How to apply:** antes de la hoja 25 leer `MOTOR/datos/importados/ted-greene/LEEME.md` § «Lo que aprendimos de las correcciones de las hojas 16 a 24»; reentrenar con las 9 páginas (pedir OK a Juan), ignorar casillero 5 salvo diagramas de 5 casilleros, mostrar la imagen para revisar. Ver [[feedback-notacion-ted-greene]] y [[feedback-respetar-rejilla-del-libro]].

**Reglas de Juan para nombrar (01/12/2026):** solo cuentan los puntos negros (X y círculos pueden ser notas de paso); el bajo se escribe (Em7 → Em7/B); «9/11/13» de Greene llevan 7.ª y los puntos dicen si es 7 o maj7; la octava no importa (13 = 6, 11 = 4, 9 = 2: cualquiera de los dos nombres está bien). Son reglas solo de Ted Greene: no van al motor. Detalle en el LEEME de Ted Greene.

Un rojo se da por correcto tocando el cartel en la vista Comparación (`aprobado: true` en `ediciones-pNN.json`): Greene simplifica nombres a propósito. No re-marcar ni «corregir» esos acordes.

**Reentrenado el 01/12/2026:** clasificador con las 9 hojas (hojas nuevas: 94,8 % → 98,0 %; X 2 → 34 de 52; círculos 0 → 18 de 31). Ya lo usa `extraer_acordes.py` por defecto y `integrar_greene.py` guarda los círculos como `melodia`. Para el capítulo VI (PDF 25+) seguir los pasos del LEEME de Ted Greene y volver a correr `reentrenar_ted_greene.py` cuando Juan lo corrija.
