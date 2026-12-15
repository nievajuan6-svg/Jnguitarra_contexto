---
estado: vigente (contrato entre piezas del Desafío de nivel v3)
actualizado: 2026-12-14
---
# CONTRATO — Desafío de nivel v3 (carpeta `desafio-nivel-v2`)

Diseño pedagógico: `DISENO.md` (revisado; las correcciones están en `DECISIONES.md`, que manda sobre el diseño).
Carpeta: `TECNOLOGIA/APPS/Juegos/desafio-nivel-v2/`. El original (`Juegos/desafio-nivel/` y `ideas/tests-sueltos/`) **no se toca**.

## Reglas que valen para TODO el código y los textos
- Texto de cara a la persona: español rioplatense, voseo, directo. **Prohibido** escribir: «paso a paso», «a tu tiempo», «en vivo», «reales». Acordes sin «^» ni «-» (Bbmaj7(9), Em7, Am7b5); en pantalla ♯ y ♭ solo como símbolo si el motor ya los da.
- Teoría musical: sale del motor (`MOTOR/data/*.json`, borradores en `MOTOR/datos/importados/*-borrador.json`, y `_comun/motor/teoria.js`). Nada de tablas de teoría escritas a mano en la app. Lo que falte se agrega al motor como borrador (JSON con `estado: "borrador"`, fuente y fecha).
- Sin dependencias externas, sin red salvo el guardado (módulo `registro.js`). Liviano: el `index.html` final con todo adentro tiene que pesar < 350 KB sin imágenes.
- Módulos con patrón UMD: `(function(r,f){const m=f(); if(typeof module!=='undefined'&&module.exports) module.exports=m; else (r.DN=r.DN||{}).NOMBRE=m;})(typeof self!=='undefined'?self:this,function(){ ... return {...}; });`. Así corren en Node (pruebas con `node --test`) y en el navegador (el build los concatena). Un módulo que necesite a otro usa `const X = (typeof require!=='undefined') ? require('./x.js') : self.DN.x;`.
- Funciones puras y deterministas: todo azar viene de un `rng()` (0..1) que se inyecta (`util.rngSemilla(n)`).
- Pruebas: `node --test TECNOLOGIA/APPS/Juegos/desafio-nivel-v2/` (archivos `*.test.js`). Terminado = pruebas pasando.

## Dimensiones (códigos fijos)
| Código | Dimensión |
|---|---|
| D1 | Pulso (ya no se mide; solo queda en datos viejos y en el banco `d1.js`) |
| D2 | Ritmo folclórico (bombo: chacarera, zamba, vidala…). Solo si marcó folclore |
| D3 | Lectura rítmica (figuras escritas) |
| D4 | Mástil |
| D5 | Acordes y cifrado |
| D6 | Armonía funcional |
| D7 | Oído armónico |
Niveles del banco 1 a 4; el desafío pregunta 1 a 3. Estados: 0 sin medir · 1 inicial · 2 en camino · 3 sólido.

## Ítem (lo que produce el banco)
`Banco.generar(dim, nivel, rng, usados)` → `Item` (nunca repite un `id` de `usados`, un arreglo de ids; si no hay más, repite con otros parámetros pero id distinto).
```
{
  id: 'D6.3.tonalidad.7a2f',      // dimensión.nivel.tipo.hash-de-parámetros (estable para el mismo contenido)
  dim: 'D6', nivel: 3,
  formato: 'E' | 'P',             // Elegir | Producir
  tipo: 'opciones' | 'pulso' | 'grilla' | 'mastil' | 'armador' | 'oido-opciones' | 'ritmo-figuras' | 'ritmo-cubos',
  enunciado: 'texto de la pregunta',
  ayuda: 'texto corto opcional',
  // E: opciones y correcta
  opciones: [{id:'a', texto:'...'}], correcta: 'b',
  // datos para dibujar/sonar (el UI sabe leerlos por `tipo`)
  datos: { ... },
  audio: null | { descripcion, eventos:[{t, tipo, nota?, freq?, dur}], bpm },  // Web Audio simple; t en beats
  requiereAudio: bool,            // si true y no hay sonido, el UI ofrece «Pasar» y no cuenta
  corregir(resp) -> 'ok' | 'error' // pura; resp según tipo (ver abajo). 'nose' y 'pasada' los decide el UI, no corregir.
}
```
`resp` por tipo: opciones → id elegido · pulso → `{toques:[ms...], clics:[ms...], bpm}` (tiempos relativos al inicio) · grilla → `[0|1|2,...]` (celdas) · mastil → `[{cuerda:1..6, traste:0..15},...]` · armador → `{raiz:'C', calidad:'maj'}` (códigos de `datos.calidades`) · ritmo-figuras/ritmo-cubos → id elegido o `[0|1,...]`.
Cada ítem expone además `item.explica` (1 línea, qué enseña; se muestra tras responder) y **no** incluye teoría hardcodeada: todo derivado de `DN_DATOS` + `Teoria`.

## DN_DATOS (datos del motor que se inyectan; mismo formato en Node y en navegador)
`src/datos.js` exporta `cargar()` → objeto:
`{ escalas (scale-catalog.json), acordes (chord-formulas.json), intervalos, progresiones (progression-grammar.json), triadas (triadas-juego.json), ritmos (ritmos-folcloricos-borrador.json), figuras (figuras-ritmicas-borrador.json), cadencias (cadencias-borrador.json), herrera (herrera-borrador.json) }`. Los cuatro `*-borrador.json` viven en `MOTOR/datos/importados/` y los crean los agentes del banco.

## Escalera / Sesión (núcleo v3, `src/nucleo.js`)
Cambio de 2026-12-14 (Juan: el desafío era muy largo): sin preguntas de tocar con tiempo → **D1 ya no se mide**. Dimensiones medidas: D3, D4, D5, D6, D7 y **D2 solo si marcó folclore explícito** (`necesidades.obj` con `OBJ_FOLCLORE` o `necesidades.estilos` con `EST_FOLCLORE`; ninguna otra respuesta la activa). Niveles de pregunta 1 a 3. Un `D1` que llegue de datos viejos se guarda y no mide nada.
```
Nucleo.crearSesion({ rng, necesidades, auto, ahora })   // auto: {global:{a:0..3}} (0 = «no sé»); también el formato viejo por dimensión {D4:{a,q}}
s.plan()                      // [{dim, motivo:'siempre'|'folclore'}] en orden D4 D5 D6 D7 D3 (D2 al final, solo con folclore)
s.siguiente()                 // → {dim, nivel, escalon:1..6, formato:'E'} | null si terminó (se pide el ítem al Banco)
s.registrar({dim, nivel, item:id, formato, opciones, r:'ok'|'error'|'nose'|'pasada', ms})
s.setAuto({global:{a}})       // a = 1..3 (A3 y A4 → 3), 0 = «no sé»; antes de la primera respuesta; setAuto('D4',{a,q}) del formato viejo
s.estado()                    // {D2..D7: 0..3}      s.nivelD() {D2..D7: 0..3}
s.resumen()                   // {estado, nivelD, auto:{global:{a|null}}, necesidades, plan:[dims], items, hechos, dur, completo, medidas}
s.progreso()                  // 0..1 (preguntas hechas / previstas)
```
Reglas: por dimensión, **2 preguntas** (búsqueda binaria). Arranca en el nivel 2 (en el 1 si la autopercepción es A1, `a = 1`). Acierta → la 2.ª es un nivel más; falla (error o «no sé») → un nivel menos. Desde el 2: acierto+acierto = nivelD 3 (sólido) · acierto+falla = 2 (en camino) · falla+acierto = 1 · falla+falla = 0. Desde el 1: acierto+acierto = 2 · acierto+falla = 1 · falla+acierto = 1 · falla+falla = 0 (con A1 no se llega a sólido). **Tercera pregunta** (nivel 2) solo si arrancó en el 2, hubo acierto+falla o falla+acierto y `total + 2 × (dimensiones sin empezar) + 1 ≤ 12`: acierta → nivelD 2, falla → nivelD 1. Estado: 0 sin medir · 1 inicial (nivelD 0 o 1) · 2 en camino · 3 sólido. `pasada` («Pasar»): se reemplaza por otra pregunta del mismo nivel, 1 vez por dimensión; la siguiente deja la dimensión sin medir (estado 0, salvo que ya tuviera 2 respuestas). Tope duro: 12 preguntas (10 base sin D2, hasta 12 con terceras; con D2 son 12 y no entran terceras).

## Resultado (`src/resultado.js`)
`Resultado.armar(resumen)` → `{ dims:[{dim, nombre, estado, palabra, frase, nivelD, cree, quiere, brecha}], hallazgos:[{tipo, dim, texto, brecha?}], pasos:[{dim, texto, destino:{etq, ruta}}], nivelOferta, hueco, paraRegistro:{estado, nivelD, brecha, nivel_oferta} }`.
- `dims` = solo las dimensiones del `plan` (no hay D1; D2 solo si estaba en el plan). `quiere` es siempre `false` (ya no hay estrella).
- **Brecha global**: M = estado más repetido entre las dimensiones medidas (empate: el más bajo). g = lo que cree (`auto.global.a`: A1 = inicial 1, A2 = en camino 2, A3 y A4 = sólido 3). g = 0 («no sé») o sin respuesta: sin brecha. M > g → `subestima` («Sabés más de lo que pensás»); g − M ≥ 2 → `falta_llevarlo` («Lo conocés, pero en el desafío no salió…»); si no → `coincide` (sin hallazgo ni texto: coincide o un escalón abajo). Un solo hallazgo `{tipo:'brecha', dim, brecha}`; en `dims[].brecha` (y en `paraRegistro.brecha`) la brecha va en la dimensión más lejana de g y las demás quedan `coincide` (`null` si no se midieron); `cree` = g en todas.
- `pasos`: máx. 3, el hueco primero; D2 manda al curso de Ritmos Folclóricos solo si se midió.
- `nivelOferta`: G = promedio redondeado de `nivelD` de las medidas (1 a 3; el 0 cuenta 1): `inicial` si G = 1, `intermedio` si G = 2, `avanzado` si G = 3 y ninguna dimensión en estado 1.
- `Textos.ORIENTACION` es el encabezado del resultado («Esto es una orientación de 2 preguntas por tema, no un examen…»).
Textos de devolución en `src/textos.js`; preguntas de pantalla (qué querés lograr `obj`, estilos `estilos`, qué te frena hoy `trabas`, hasta 2) y `AUTO_GLOBAL` en `src/necesidades.js`. Opciones con `oculta: true` (OBJ_COMPONER, TRB_CANTAR) se aceptan pero no se muestran. `validar` sigue aceptando vacíos `obs`, `toca`, `exp` y `libre` (el registro los guarda opcionales).

## Registro de la sesión (lo que se guarda y exporta)
```
{ v:'v3.0', sid:'uuid', ini:'ISO', dur:seg, origen:'bio_ig|reel|regalo|mail|youtube|whatsapp|web|otro', dispositivo:'movil|pc',
  necesidades:{ obj:[...], trabas:[...], estilos:[...], toca:'TOC_*', exp:'EXP_*', obs:'OBS_*', libre:'' },
  auto:{ D4:{a:0..4, q:false}, ... },   // a = opción elegida: 1 recién empiezo · 2 acordes · 3 entiendo por qué · 4 arreglo o toco con otros (0 = no sé); misma en cada dimensión del plan
  items:[{n, dim, item, nivel, e:1..6 (escalón fino: dos por nivel), f:'E|P', r:'ok|error|nose|pasada', ms}],
  resultado:{ estado:{D1:0..3,...}, nivelD:{D1:0..4,...}, brecha:{D1:'subestima|falta_llevarlo|profundizar|coincide|null',...}, nivel_oferta, completo:true|false },
  eventos:[{t, e:'inicio|bloque|fin|oferta_clic|util', v:''}] }
```
No hay nombre, mail, IP ni textos de opciones: solo códigos. `libre` ≤ 200 caracteres.

## Tipos de ítem que suma el banco D1, D2, D3 y D7 (2026-12-14)
Estos tipos y formas de `resp` se suman al contrato sin cambiar los anteriores. Todo `audio.eventos` usa `t` y `dur` **en beats** (el UI los convierte con `audio.bpm`). Tipos de evento: `clic`, `clic-acento` (freq), `aro`, `aro-acento`, `parche`, `parche-acento` (bombo) y `nota` (freq, `vol` opcional 0..1). Los eventos de acorde llevan `acorde: k` (número de acorde dentro de la secuencia).
`Banco.generar` pasa un 5.º parámetro opcional a los módulos: `generar(nivel, rng, usados, datos, formato)` con `formato` = `'E'` | `'P'` (hoy solo D3 niveles 2 y 3 lo usan; si falta, elige al azar).

| tipo | dim | resp | corrección |
|---|---|---|---|
| `pulso` (D1) | D1 | `{toques:[ms], clics:[ms], bpm}`; `clics` = `item.datos.clicsMs` (la grilla a marcar, en ms desde el inicio del audio; si falta, el ítem usa la suya) | resta el retraso medio (mediana), mide el desvío de los toques (RMS, ms), pulsos perdidos y toques de más; N2 mide también la deriva del tempo sin clic. `item.corregirDetalle(resp)` → `{ok, dispersionMs, perdidos, derivaPct, lagMs, sobrantes}` para el registro. Los toques anteriores a la cuenta o posteriores al final se ignoran |
| `grilla` (D2 N2) | D2 | arreglo de 24 celdas: 12 del aro (`datos.filas[0]`) y 12 del parche; cada una `0` o `>0` (1 golpe, 2 acento; el acento no se exige) | igual a la fila del motor (`datos.ritmos`). También acepta `{agudo:[12], grave:[12]}` |
| `golpes` (D2 N3, D3 N2 y N3) | D2, D3 | `{toques:[ms]}` desde el inicio del audio (la cuenta cuenta) | cada golpe esperado se lleva al toque más cercano, ya sin retraso, con tolerancia 70 ms; aprueba con ≥ 85 % y como mucho 1 toque de más. `item.corregirDetalle(resp)` → `{golpes, total, pct, sobrantes, lagMs, dispersionMs}` |
| `oido-opciones` (D7 N2, formato P) | D7 | `{toques:[ms]}` desde el inicio del audio: un toque por cambio de acorde | cada cambio vale con un toque entre 300 ms antes y 700 ms después; como mucho 1 toque de más |
| `opciones` con `audio` (D2 N1 y N4, D7 N1, N3 y N4) | D2, D7 | id elegido | `requiereAudio:true`: sin sonido el UI ofrece «Pasar» |
| `ritmo-cubos`, `ritmo-figuras` (D3) | D3 | id elegido | `datos.beats` = ids de figuras de `DN_DATOS.figuras` para dibujar el ritmo escrito |
Los ítems P de tiempo (`pulso`, `golpes`, `oido-opciones`) necesitan que el UI guarde cada toque con `AudioContext.currentTime` relativo al inicio del audio.


## Anfitrión (la web) — versión 2, 15/12/2026
`?anfitrion=1` dentro de un iframe del mismo sitio. test → web `{fuente:'desafio-nivel', version:2, tipo:'listo'}` (se repite cada 0,3 s hasta que contesta) → web responde `{fuente:'anfitrion', tipo:'config', supabaseUrl, supabaseKey, whatsapp, accessToken?, usuarioId?}` (la sesión solo viene completa, con las dos cosas). test → web `{tipo:'metrica', evento}` con `test_inicio | test_fin | oferta_clic`, y `{tipo:'resultado', datos}` con `{nivel, estilos, trabas, camino, preguntas, aciertos, porTema}` (forma de `sanearResultadoDesafio` de la web). Solo se atienden mensajes de la ventana de afuera y del mismo origen. Código: `src/anfitrion.js` (prueba: `src/anfitrion.test.js`).
