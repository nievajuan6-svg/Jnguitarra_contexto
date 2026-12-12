---
name: feedback-no-editar-json-con-revisor-abierto
description: El revisor de partituras autoguarda desde memoria y pisa ediciones externas a los JSON; no tocar pNNN.json con el revisor abierto y probar sobre una copia
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4dafa8da-7422-4806-b382-b1800e62bf06
  modified: 2026-11-23T16:26:59.023Z
---

Con el revisor (`iniciar_revisor.bat`, puerto 4300) abierto, un cambio hecho desde afuera a `salida/<libro>/json/pNNN.json` se pierde en el próximo autoguardado (me pasó con `time_signature_alt` en 5 de 7 páginas, 23/11/2026). Tampoco abrir esas páginas en un navegador de prueba: el revisor guarda al abrirlas (p. ej. pone la tonalidad por defecto).

**Why:** el revisor guarda lo que tiene en memoria; además Juan trabaja ahí a mano y es trabajo que no se regenera.
**How to apply:** antes de tocar un JSON, ver si el puerto 4300 está escuchando; si lo está, no escribir y avisarle. Para probar código, copiar `editor/`, `nucleo/` y `salida/` a la carpeta de pruebas y levantar con `PUERTO_REVISOR=4390`. Después de cambiar `editor.js` o `editor.css`, avisar que recargue con Ctrl+F5. Tampoco sumar botones, estados ni fichas que no pidió (me lo corrigió con «revisada»): ver [[feedback-hacer-solo-lo-pedido]].
