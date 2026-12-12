---
tipo: propuesta-de-fichas
area: motor
estado: propuesta (Juan aprueba; nada se copió a las fichas existentes ni a data/)
actualizado: 2026-11-26
fuentes:
  - "VIVO 04 (clase gratuita, shell voicings) y clase individual 02 (alumno omitido), transcripciones en MARKETING/EDITOR_IA/reels/trabajo/"
---
# Propuesta para las fichas existentes: shell voicings y turn around (voz de Juan)

> Las máquinas proponen, Juan decide. «✓» = calculado con `MARKETING/EDITOR_IA/guion/vivo-04-shell-voicings/verificar_vivo04.py` (lee `MOTOR/data/`, 30 comprobaciones, todo OK). Las **fichas nuevas** ya están creadas en borrador: [[Shell voicings]], [[Drop 3 y combinaciones de drops]], [[Acordes relativos]], [[Economía de movimiento]], [[Aproximación cromática]], [[Acordes ambiguos y clústeres]], [[Turn around y regiones armónicas]], [[ii–V hacia menor]], [[Gráficos de acordes de Juan]], [[Práctica diaria y objetivos]] y las clases [[VIVO 04 - Shell voicings]] y [[Clase individual 02 - Juan Panadero en cualquier tonalidad]]. Esto es lo que se sumaría a las que ya existían.

## → [[Voicings de tétradas (Drop 2 e inversiones)]]
- **Drop 2 = la segunda nota más aguda baja una octava** (la quinta, en la posición fundamental): resulta quinta, tónica, tercera, séptima. (*VIVO 04, 07:11–07:49*) ✓ (Sol Maj7: RE SOL SI FA#).
- **Las inversiones: cada nota pasa a «la siguiente nota del acorde» en la misma cuerda**: la tónica a la tercera, la quinta a la séptima, la séptima a la tónica, la tercera a la quinta. «Acá hay una confusión siempre: la quinta no va a la tónica, va a la séptima.» (*08:29–09:11*) ✓ las 4 inversiones: 5 1 3 7 · 7 3 5 1 · 1 5 7 3 · 3 7 1 5 (= bajar la 2.ª nota más aguda de cada inversión de la posición cerrada).
- **Numeración de inversiones:** «inversión 0 es la de la tónica; la primera, desde la tercera; la segunda, desde la quinta; la tercera, desde la séptima.» (*08:02–08:15*) **Pregunta para Juan:** el acorde Drop 2 de la posición fundamental (5 1 3 7) se llama en clase «segunda inversión»: ¿se nombra por la nota de la posición cerrada de la que sale o por el bajo? Mientras tanto la tabla del motor las identifica por el bajo.
- «Hay que estudiar Drop 2, no para tocar todos los acordes, sino para entender cómo funcionan y después quitarles notas.» (*24:29*)

## → [[Notas guía y arpegios sobre acordes]]
- **Notas guía = shell voicing**: tónica, tercera y séptima; la quinta se va primero porque es la misma en todos los grados menos en el VII ✓ (*11:25–13:12*). Ver la ficha [[Shell voicings]].
- Las notas guía «se utilizan para hacer sonar acordes que no necesariamente son las notas internas del acorde». (*04:17*) — ya dicho en EGC 08; no se repite en dos fichas.

## → [[Transposición]]
- **Pensar en números**: «yo lo veo en números». (*clase individual 02, 13:41–14:28 y 48:28–49:00*) Pasar Juan Panadero de Do a La: ii–V–I Rem–Sol–Do → Sim–Mi–La ✓. Atajos: el IV está «en el medio», el relativo menor es el sexto (un tono y medio abajo ✓).
- Frase de oficio: «A mí me contrataban para acompañar cantantes porque cambiaba rápido la tonalidad en el momento.» (*48:28*)

## → [[Modos sobre acordes]] / [[Armonía modal avanzada]]
- **Dos tonalidades en paralelo**: La menor eólico y La menor dórico; La dórico = las notas de Sol mayor (es el segundo grado de Sol) ✓. «Tu cabeza se tiene que transformar en la escala de Sol mayor.» (*clase individual 02, 06:16–06:56*)
- «La escala dórica … esa cosa más abierta, como que abre un poco más el panorama»; el folklore argentino y otras músicas del mundo la tienen «intrínseca en la mentalidad humana». (*08:20–08:42*) **Sin verificar:** la afirmación (de Juan) de que sea «la única» escala de ese tipo: la transcripción no deja claro el enunciado.
- Analogía: **escala = barrio, comunas = las otras escalas, manzanas = los acordes** (*09:01–09:22*).

## → [[Dominantes secundarios]]
- En la progresión de práctica de Sol, **E7 es el «quinto del segundo»** (V/ii) ✓ (*VIVO 04, 26:27–26:43*). Ver [[Turn around y regiones armónicas]].

## → [[Bordoneos y bajos]]
- **Conducción de bajos con flechitas** entre acordes en shell (*VIVO 04, 42:59–43:08*); «caminitos» con notas graves o agudas sobre una sola cuerda (*38:22–38:43*). Ver [[Aproximación cromática]].

## → [[Tríadas]] y [[Mástil y CAGED]]
- **«El cimiento es la tríada.»** Si sabés dónde está la tónica, una nota atrás está la séptima; con la tercera ubicás cuarta y novena; con la quinta, sexta y cuarta (oncena y trecena). (*VIVO 04, 40:41–41:27*)
- **Sistema C = mapa visual**: «no es toco todo así: todo conocimiento hay que expandirlo.» (*31:00–31:25*)

## → [[Acompañar cantantes]] / [[Dos guitarras rítmica y líder]]
- Si una guitarra hace D–G, la otra puede tocar Am sin chocar (tres tríadas: Am, D, G); en el jazz, sobre un acorde estático (So What) el que improvisa hace «cuarto, quinto o sexto de la armonía → primero» y da movimiento. (*clase individual 02, 44:21–47:00*)
- Cambiar la tonalidad para el cantante: «Pepe canta más agudo» (*12:36–15:10*): ejemplo de por qué conviene pensar en grados.

## Huecos del motor (se crearon como borrador, no entraron a `data/`)
| Hueco | Dónde quedó |
|---|---|
| Tabla de voicings (Drop 2, Drop 3, shell sobre Drop 2) | `datos/importados/voicings-borrador.json` (en grados; falta tu revisión) |
| «Relativos» entre acordes (I–iii–vi): solo se verificaron las notas (Em7 = G6; Bm7 = Gmaj9 sin tónica) | ficha [[Acordes relativos]] |
| Aproximación cromática, clúster, región armónica, turn around | solo fichas (sin tabla): decidir si el motor necesita entradas |
| «Triada cuartal T47» (*VIVO 04, 16:59*) | **sin verificar**: Juan la deja para otra clase |

## Choques con lo ya anotado
- Ninguno detectado con las fichas de `_propuestas/` del 24/11 (EGC 08 ya dice «tónica, tercera y séptima; la quinta es lo primero que se va»). No hay choque con `data/` ni con Herrera en lo verificado.
