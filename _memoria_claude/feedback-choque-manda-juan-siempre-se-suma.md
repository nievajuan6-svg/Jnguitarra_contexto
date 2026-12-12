---
name: feedback-choque-manda-juan-siempre-se-suma
description: Cuando una fuente choca con el motor manda lo que dice Juan (su tabla revisada); y todo lo nuevo se suma como ficha teórica Y ecuación, nunca una o la otra
metadata:
  type: feedback
---

**Cuando algo choca manda lo que dice Juan** (su tabla revisada en `MOTOR/data/`): «si no es un lío toda la teoría». La otra postura (libro, clase, app vieja) queda registrada en la ficha con su cita, sin cambiar el motor. Si Juan se equivoca se le avisa con la cita y la prueba, pero decide él. **Todo lo nuevo se suma: ficha teórica Y ecuación/regla (cuando se puede), nunca una o la otra.**

**Why:** el 2026-11-23, con el extractor de reglas, le pregunté si lo nuevo iba como ecuación o como ficha, y si el 13 lleva el 11 (su tabla dice que sí; Machete lo omitía). Contestó: «lo que choca va lo que digo yo» y «nunca una o la otra, siempre se suma». También: la misma escala con distintos nombres lleva ambos (uno entre paréntesis), y la palabra a usar es REVISIÓN, no «superchequeo».

**How to apply:** en el extractor (`MOTOR/herramientas/extractor-reglas/`, `aplicar.mjs --todo`) no preguntar «¿ecuación o ficha?»: hacer las dos. Ante un choque con su tabla revisada, dejar el motor como está y registrar la otra postura. Ver [[feedback-un-solo-motor]].

**Notación de números (2026-11-23):** un número es la TRÍADA con esa nota, sin séptima: C9 = 1 3 5 9, C11, C13 igual; con séptima se escribe C7(9); Cmaj7(13) = 1 3 5 7 13. «Aquí no importa lo que diga Herrera»: en nuestros motores es así. El corpus iReal (C9 = con séptima) se convirtió con `Teoria.deIReal`; falta resembrar la base de la web antes de publicar Machete.
