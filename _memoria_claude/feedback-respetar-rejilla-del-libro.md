---
name: feedback-respetar-rejilla-del-libro
description: Al pasar libros de diagramas, respetar renglones y casilleros por renglón y dejar los diagramas vacíos como en el original (Juan, 29/11/2026)
metadata:
  type: feedback
---

Al pasar un libro de diagramas (Ted Greene y los que vengan), la hoja digital tiene **los mismos renglones y la misma cantidad de casilleros por renglón que el libro**, y **los diagramas vacíos quedan como en el original**.

**Why:** Juan vio que en las hojas 17-24 yo había cortado todo de a 5 por renglón y había acordes «fuera de lugar»; dijo «no se van a entender luego» y «dejá diagramas vacíos igual que en el original, así me oriento».
**How to apply:** en `integrar_greene.py` poner `"rejilla": true` en la lectura de la página; el visor dibuja la rejilla completa. La hoja 16 todavía está en 5 por renglón. Ver [[proyecto-okazaki-motor]] (misma herramienta) y [[feedback-notacion-ted-greene]].
