---
name: proyecto-lector-folcloreishon
description: "Lector de partituras (MOTOR/herramientas/lector-partituras) con el libro Folcloreishon — reglas de Juan para tonalidad, %, birritmia, paréntesis, estilo+variante y una sola ficha «aprobada»"
metadata:
  node_type: memory
  type: project
  originSessionId: 4dafa8da-7422-4806-b382-b1800e62bf06
  modified: 2026-11-23T16:26:54.889Z
---

Primera tirada del lector con *El libro de Folclore* (Folcloreishon), 9 temas, revisados por Juan el 23/11/2026. El detalle y la lista «qué revisar en cada libro» está en `MOTOR/herramientas/lector-partituras/APRENDIZAJES.md` (leerlo antes de empezar otro libro).

Reglas de Juan: tonalidad sugerida por % de acordes (con 100 % sin empate se pone sola); el `%` es un acorde que repite (no es duda); birritmia `6/8 (3/4)` en campo `time_signature_alt`; tensiones sobre la 7ª entre paréntesis `C7(13)` (pendiente llevarlo a `teoria.js`); estilo madre + UNA variante sin tiempo (Chacarera trunca → `Chacarera` + `Trunca`); solo existe «aprobada» (sin «revisada»).

**Why:** Juan corrige a mano cada página y quiere que el sistema aprenda de cada libro (cada uno trae sus costumbres: en este el subtítulo es el estilo).
**How to apply:** al leer un libro nuevo, repasar la lista de APRENDIZAJES.md, probar el prompt en unas pocas páginas y medir contra `json/_original/` antes de lanzar todo. Pendiente: perfil por libro (estilo/subtítulo) y paréntesis en el motor. Ver [[feedback-hacer-solo-lo-pedido]].
