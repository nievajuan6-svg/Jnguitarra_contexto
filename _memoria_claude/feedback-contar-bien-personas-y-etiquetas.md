---
name: feedback-contar-bien-personas-y-etiquetas
description: Una persona = un mail distinto; abrir las tablas antes de dar un número; toda persona que entra a la base lleva etiqueta de origen y producto
metadata:
  node_type: memory
  type: feedback
  originSessionId: 5e4bca24-876b-4485-a048-481aecae4397
  modified: 2026-12-15T17:37:10.028Z
---

Una persona = un mail distinto. Antes de dar un número de compradores, inscriptos, activos o miembros hay que abrir las tablas que lo definen (pagos, inscripciones, asistencia, contactos), decir qué se contó (filas o personas) y de qué tabla salió. Si dos fuentes no cuadran, investigar antes de informar.

**Why:** el 15/12/2026 conté 16 inscripciones de la cohorte del 26/09 como 16 personas («16 de 17 lugares»). Eran 7 mails distintos y 5 asistentes. Juan lo marcó como error mío de armar sin mirar. Además, las personas que se anotan en listas de espera u otros formularios quedan en la tabla general sin etiqueta clara.

**How to apply:** regla 14h del `CLAUDE.md` raíz. Contar por mail, cruzar con asistencia y pagos, y avisar el criterio. Un formulario o aviso de venta nuevo no se suma sin etiqueta de origen y producto (ej.: el aviso de Tiendup marca todo lo que no es libro como `fuente='cohorte'`: un taller quedaría mal etiquetado). Ver [[feedback-hacer-solo-lo-pedido]].
