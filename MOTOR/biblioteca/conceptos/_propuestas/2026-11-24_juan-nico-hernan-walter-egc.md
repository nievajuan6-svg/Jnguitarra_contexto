---
tipo: propuesta-de-fichas
area: motor
estado: propuesta (Juan aprueba; nada se copió a las fichas ni a data/)
actualizado: 2026-11-24
fuentes:
  - "Clases Nico 02, Hernan 03, Walter 04 y EGC 08 (OBS), transcripciones en MARKETING/EDITOR_IA/reels/trabajo/"
---
# Propuesta para las fichas: notas guía, arreglos, oído y método (voz de Juan)

> Las máquinas proponen, Juan decide. Cada bloque dice a qué ficha va y de qué minuto sale. «✓» = dato calculado con `MARKETING/EDITOR_IA/guion/devolucion-clases-2/verificar_clases2.py` (lee `MOTOR/data/`). Principios de Juan (24/11): la tercera da mayor/menor; el disminuido es menor con quinta disminuida; la tríada es T35, no una forma. Sin nombres.

## → [[Notas guía y arpegios sobre acordes]]
- **Shell voicing = quitar y dejar lo importante: tónica, tercera y séptima.** «La primera nota que se va es la quinta, porque es la más redundante.» (*EGC 08, 04:32*) ✓ (Sol Maj7: SOL SI FA#).
- **La quinta se agrega solo en el séptimo grado**, porque es lo que lo diferencia: el II (m7) y el VII (m7b5) solo cambian en la quinta. (*05:04*) ✓
- «La tríada son dos díadas superpuestas; la cuatríada, tres.» (*02:05*) ✓
- Las notas guía son lo que usan los guitarristas de jazz que «mueven el dedito apenas». (*11:01*)
- Arpegio de séptima: «dentro del arpegio está todo». (*Hernan 03, 07:31 y 10:47*) Arpegio de dominante + novena → ver hueco del motor abajo. ✓

## → [[Sustitutos y disminuidos]]
- Un dominante y su sustituto tritonal comparten la 3ª y la 7ª (tritono). «Cambio una nota sola.» (*EGC, 14:17 y 24:22*) ✓ (SOL7 y REb7: FA y SI).
- **Acorde de la puerta de atrás (backdoor) = bVII7 de la tonalidad** (en Do, SIb7), «el que lleva al primero». (*Hernan, 16:46 y 19:33*) ✓

## → [[Modos sobre acordes]]
- En el blues el primer grado es 7 (mixolidio), «te cambia la lógica de todo». (*Hernan, 19:33 y 48:15*) ✓
- El IV7 admite la cuarta aumentada: es un **lidio dominante** (en Sol: DO RE MI FA# SOL LA SIb). (*29:09 y 32:00*) ✓ en `scale-catalog.json` («Lidio dominante»).
- «Volvé a la fuente: pensalo lo más sencillo que puedas: la escala mayor, y lo único que cambiás es la séptima.» (*51:36*)

## → [[Arreglo de canciones]]
- **Primero el bajo con la melodía**: «olvidate de la armonía completa, solo la tónica de los acordes». (*Nico 02, 02:22 y 07:23*)
- **Aprender la melodía en muchos lugares**, con la digitación que permita tocar los bajos; priorizar las tríadas más cercanas. (*01:59, 06:01 y 12:42*)
- **Conducción de bajos por las notas de las tríadas**, no solo la tónica. (*12:42–13:16*)
- **Tríadas abiertas** («tenés las tres inversiones cerquita»). (*24:04–27:50*)
- **Expandir una idea**: dejar una nota como pedal y replicar el movimiento por la escala; «una identidad para la intro; si no, arreglos sueltos». (*29:09–32:15*)
- **Movimiento contrario** (una voz baja, otra sube). (*20:56*)

## → [[Sacar canciones de oído]] y [[Oído melódico]]
- Método (*Walter 04*): 1) desglosar el acorde y **cantar cada nota** (14:34); 2) identificar la **primera nota de la melodía** y cantarla sobre el acorde (24:04) ✓ (sobre La menor, MI = quinta); 3) por sectores, «una nota a la vez», diciendo el nombre de la nota sin letra (36:02); 4) «un trabajito de hormiga» (28:14); 5) «escribí grande la palabra atentamente» (35:12).
- «Cuando estábamos en el medio, que es un sector conocido, la agarraste rápido: es cuestión de que ya pasaste por ahí.» (*32:30*)

## → [[Letras, cifrados y partituras]] / formas folclóricas (a verificar con el motor)
- La estrofa de samba en 12 compases (4+4+4), repetida; estribillo aparte. (*Walter, 03:59 y 10:02*) → **comprobar contra `formas-folcloricas`** antes de usarla.

## → [[Postura y relajación]]
- «Levantá un poco la guitarra: si te inclinás hacia el instrumento, después te duele la mano.» (*Nico, 27:02*)

## → [[Oído de los géneros argentinos]] / [[Rasgueos y chasquidos]]
- «Sentir el ritmo es más importante que la técnica; escuchá mucha música.» Cada uno rasguea distinto la chacarera (*Nico, 36:29 y 41:17*); el taquirari: «dos veces para abajo, dedo gordo» (*42:31*). Tu propia frase aclara que no sos especialista en ritmos del norte.

## → Método y práctica (ficha general, a definir)
- La bicicleta: «pasar muchas cosas por la mano para que vaya sola» (*EGC 03:41 y 59:59*). La escalera (*56:03*). «Estamos jugando, para eso es la música» (*02:39*). La flecha (*Nico, 46:34*). 10 minutos por día (*47:17*). Objetivo chiquito que ya sabés que vas a cumplir (*EGC 83:15*). «Pasar por el error como parte del proceso» (*57:30*).

## ⚠ HUECO DEL MOTOR (para tu revisión; `data/` no se tocó)
- **Pentatónica dominante (1 2 3 5 b7)** — «a ese arpegio le agrego la novena» (*Hernan 03, 12:12 y 20:22*). No está en `MOTOR/data/scale-catalog.json` (sí están pentatónica mayor y menor, Lidio dominante y Mixolidio). ✓ Fórmula calculada: SOL LA SI RE FA. Según la norma del motor, se agrega **en el motor** (como borrador para tu revisión), no en una herramienta.

## Para dejar afuera
Anécdotas personales, logística, soporte de la web (Walter 36:00–75:00) y el anuncio de la plataforma y de tus apps (EGC 74:00–90:00; Nico 48:00–55:00), que dijiste que no querés promocionar todavía.
