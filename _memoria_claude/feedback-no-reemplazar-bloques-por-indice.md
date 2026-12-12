---
name: feedback-no-reemplazar-bloques-por-indice
description: Al editar archivos grandes con python, nunca reemplazar el tramo entre dos marcadores sin comprobar que están cerca; borré ~450 líneas de seleccion.js y costó muchísimos tokens
metadata:
  type: feedback
---

22/11/2026: en `seleccion.js` reemplacé con `s[:a]+nuevo+s[b:]` el tramo entre `function ubicarReloj` y `function ponerOpciones`, creyendo que estaban pegadas; estaban ~450 líneas separadas y se borró todo lo del medio (Misiones, el reloj, el diapasón de Cascadas). Ningún modo arrancaba y la reconstrucción desde git le costó a Juan muchos tokens («un mocasón»).

**Why:** un reemplazo por índices en un archivo de más de mil líneas borra en silencio lo que haya entre los marcadores.

**How to apply:** para editar usar reemplazos exactos de una sola ocurrencia (`str.replace` con `count==1`) sobre el texto que se quiere cambiar, o la herramienta Edit; si hace falta reemplazar un tramo, comprobar antes que `b-a` sea chico o que el largo del archivo no baje (`wc -l` antes y después). Después de cada edición grande: `node --check` Y arrancar el juego de verdad. Tener `git` limpio ayuda: se puede recuperar de HEAD. Relacionado: [[feedback-probar-de-punta-a-punta]], [[feedback-hacer-solo-lo-pedido]].
