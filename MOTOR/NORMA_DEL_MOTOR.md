# NORMA DEL MOTOR — cómo se trabaja en `MOTOR/` (todas las carpetas, todas las sesiones)
estado: vigente · actualizado: 2026-11-23 · pedido de Juan (2026-11-23)

**Se lee al empezar cualquier sesión que toque `MOTOR/`** (herramientas, datos, biblioteca, lector, importador, apps que lean teoría). Es la única norma de este tema: las demás fichas la enlazan, no la repiten.

## 0. El flujo (así funciona todas las veces)
```
LIBROS / cancioneros / clases ──► IMPORTADORES (lector de partituras, importador-ocr, notas-gemini…)
        │                              │ cada hallazgo de notación, compás, estilo o forma lleva su fuente (libro, página)
        ▼                              ▼
   MOTOR MADRE  ◄── se AGREGA ACÁ: una fila en la tabla (datos/importados/notacion-cifrados.json, estilos-folcloricos.json, formas-…) ──► revisión de Juan ──► data/
        │
        ├─ node MOTOR/herramientas/generar-teoria/generar-teoria.mjs   → escribe el bloque GENERADO de teoria.js (no se edita a mano)
        ├─ pruebas de guardia (APPS/_comun/tests/notacion.test.ts)     → fallan si teoria.js y la tabla no coinciden, o si algo que ya se entendía deja de entenderse
        ▼
   APPS (Machete Modal, juegos, web…): cada app nueva MIRA el motor y toma lo que necesita; lo que cambia el motor llega por CAMBIOS_PARA_LA_WEB.md
```
- **Alimentar el motor con un libro** = agregar filas con su fuente en la tabla que corresponda y correr el generador. Nada más.
- **Las herramientas no guardan teoría:** si una herramienta necesita algo que el motor no tiene, no lo resuelve: lo pide agregando la fila.
- **La primera pregunta, siempre:** «¿esto ya está en el motor?».

## 0a. El comando que mantiene todo al día
`node MOTOR/herramientas/sincronizar-motor.mjs` (con `--verificar` solo comprueba): (1) regenera `teoria.js` desde la tabla de notación y los **catálogos de escalas y acordes** de Diagramas de mástil y Machete Modal desde `MOTOR/data/`; (2) corre las pruebas de las apps que leen el motor; (3) avisa si alguna app trae **teoría escrita a mano** (motor hijo). `publicar-en-web.mjs` lo corre solo antes de subir y **no publica si las apps no están al día**.
Cómo se agrega algo: se agrega al motor (tabla o `data/`), se corre `sincronizar-motor.mjs`, y las apps se actualizan. **El extractor de reglas** (`herramientas/extractor-reglas/`, plan y uso en `docs/planes/PLAN_EXTRACTOR_DE_REGLAS.md`) lee cualquier `.md` (libro, clase, apuntes), compara con el motor y arma la cola para Juan (`datos/importados/extractor/COLA_PARA_JUAN.md`); las reglas y sus choques quedan en `datos/importados/reglas-propuestas.json`. **Nombres de escalas:** la misma escala recibe nombres distintos según el lugar o el libro: se ponen ambos (uno entre paréntesis) y nunca se reemplaza uno por otro (`datos/importados/escalas-nombres.json`).

## 0b. Los acordes son ECUACIONES, no una lista (Juan, 2026-11-23)
Un acorde se calcula sobre las **12 notas** a partir de **grados**: prefijo (mayor, menor, °, ø, +) + número + alteraciones + tensiones entre paréntesis. Cada pieza agrega, quita o cambia grados; el motor devuelve las notas, el nombre y el grado. `Bm7b5(#11)(b13)` se entiende sin agregar ninguna fila.
**Reglas de grados que el motor respeta** (detalle en `reglas_de_grados` de `datos/importados/notacion-cifrados.json`):
- **UN NÚMERO ES LA TRÍADA CON ESA NOTA, SIN SÉPTIMA:** `C9` = 1 3 5 9, `C11` = 1 3 5 11, `C13` = 1 3 5 13, `C6` = 1 3 5 6. La séptima solo si se escribe: `C7(9)` = 1 3 5 b7 9, `Cmaj7(13)` = 1 3 5 7 13. Las notas de en medio solo escritas: `C(9,11,13)`. Vale para todos los acordes. **Aquí no importa lo que diga Herrera ni iReal: en nuestros motores es así.**
- **2 y 4:** `C2` = `Cadd2` y `C4` = `Cadd4` (agregan la nota y conservan la tercera); `Csus2` y `Csus4` reemplazan la tercera.
- **Equivalencia de octava:** 9 = 2, 11 = 4, 13 = 6: la misma nota. **No existen los grados 8, 10, 12 ni 14.**
- Grados distintos pueden caer en la misma nota (#11 = b5, b13 = #5): se cuenta una. La séptima tiene tres formas: 7, b7 y bb7. `h` (semidisminuido) ya trae su séptima y solo va con 7 o 9; `h11` no existe.
- **El corpus de jazz (iReal) usa otro dialecto** («C9» = con séptima). Se convirtió UNA vez a la notación del motor con `Teoria.deIReal` (`C9` → `C7(9)`, `C13` → `C7(9,13)`, `C^` → `C^7`, `Co` → `Co7`): el sonido no cambia (comprobado en los 1.057 acordes). Para llevar otro corpus iReal: `node herramientas/generar-teoria/convertir-corpus-ireal.mjs`.
- Las reglas se ajustan hasta que quedan bien: cada ajuste suma su prueba en `notacion.test.ts`.

## 1. UN MOTOR SOLO
El **motor madre** es: `motor-teoria-musical.md` + `data/` (las tablas) + el código que las ejecuta, `../TECNOLOGIA/APPS/_comun/motor/teoria.js`.
- **No existen submotores ni «motores hijos».** Ninguna herramienta ni app (lector de partituras, Machete Modal, juegos, web, importador…) tiene «su propio motor». Si algo parece «el motor del lector», es un error de ubicación: se mueve al motor madre.
- Lo que una herramienta **calcula, valida o reconoce** en música (acordes, calidades, tensiones, escalas, tonalidades, estilos, formas, compases, transposición, grados) **sale del motor, nunca de memoria** y nunca de una tabla o regla escrita en la herramienta.
- Las apps **no se parchean**: se actualizan en base a lo que se agrega al motor (`CAMBIOS_PARA_LA_WEB.md`, tests de guardia).
- **Prohibido decirle a Juan** «Machete (o el lector, o la web) tiene su propio motor»: hay UNO.

## 2. Procedimiento obligatorio (antes de tocar teoría)
1. **Buscar en el motor madre**: `data/*.json`, `motor-teoria-musical.md`, `datos/importados/` (borradores), `biblioteca/conceptos/` (árbol de fichas), `teoria.js`. Leer, no suponer.
2. **Si está**: usarlo. La herramienta lo **lee** (o lo recibe generado: `generar-*.mjs` → módulo en la herramienta, que no se edita a mano).
3. **Si falta**: se **agrega al motor madre**, no a la herramienta:
   - dato/tabla → `datos/importados/` como **borrador** con su fuente, y un `generar-*.mjs` que lo lleve a quien lo use;
   - regla de código → `teoria.js`, comentada `BORRADOR a revisar`;
   - en ambos casos: entrada en `docs/bitacora.md` y aviso a Juan para su **revisión** (`data/` y `motor-teoria-musical.md` son impolutos: nada pasa sin su visto bueno).
4. **Probar contra el corpus antes de cerrar** (ej.: comparar `teoria.js` viejo y nuevo sobre los acordes de `datos/repertorio/temas-v1.json`: cero diferencias en lo que ya funcionaba).
5. **Avisar a las apps**: fila nueva en `../TECNOLOGIA/APPS/CAMBIOS_PARA_LA_WEB.md`.

## 3. Qué SÍ puede vivir en una herramienta
Solo lo que **no decide qué es válido en música**: pantallas, archivos, formato de entrada/salida, y **normalizar la grafía** de lo leído (símbolos `△ ø º`, `♭ ♯`) **sin cambiar el significado**. Duda → es del motor.

## 4. Revisión (al cerrar toda sesión que tocó `MOTOR/`)
Responder y, si alguna es «sí», corregir antes de cerrar (el skill `cerrar` la pide):
- [ ] ¿Escribí en una herramienta una lista, tabla o regla de acordes, escalas, estilos, formas, compases o tensiones? → moverla al motor.
- [ ] ¿Algo que dije o hice depende de «lo que sé» de teoría y no de un archivo del motor? → buscarlo en el motor o crearlo ahí (borrador).
- [ ] ¿Cada dato que una herramienta usa tiene su origen en el motor (archivo o módulo generado)?
- [ ] ¿Quedó anotado en `docs/bitacora.md` y en `CAMBIOS_PARA_LA_WEB.md`?
- [ ] ¿Le avisé a Juan qué entró como borrador y espera su revisión?

## 5. Deuda conocida (2026-11-23)
**Resuelto el mismo día:** equivalencias y grafía de notación, regla de mostrar tensiones y familia de acorde viven en `teoria.js`; `teoria.js` se genera desde `notacion-cifrados.json`; **`escalas.js` ya no tiene teoría propia** (notas del acorde desde el motor, familia de escalas derivada de la estructura del acorde, catálogo de escalas generado desde `data/scale-catalog.json`); **los catálogos de Diagramas de mástil se generan desde `data/`** (idénticos a los de antes); las pruebas de las 4 apps corren (285 pasan).

Pendiente (de a una, con aviso a Juan):
| Dónde | Qué es | Destino |
|---|---|---|
| `lector-partituras/APRENDIZAJES.md` | reglas del lector que puedan ser teoría o notación | revisar fila por fila y llevarlas a las tablas del motor cuando aparezcan en un libro |
| `lector-partituras/nucleo/formas.mjs`, `verificacion.mjs` | criterios de estructura | ya leen `formas-folcloricas-cajita.json` generado; revisar que no haya números a mano |
| Todo `teoria.js` y las tablas `datos/importados/*` marcadas `borrador` | lo agregado el 2026-11-23 | revisión de Juan; después pasa a `data/` |

## 6. Hecho que dio origen a esta norma (2026-11-23)
El lector de partituras no reconocía `B7(11)`, `Bm7b5(11)`, `C#mb5(6)`. Se resolvió primero con una regla escrita **dentro del lector** («su propio motor»). Juan lo corrigió: se movió al motor madre (`teoria.js`: `TENSION` entre paréntesis y `-b5`/`-b57`/`-b5b7`; **borrador a revisar**) y el lector solo pregunta al motor con dos grafías.

## Dónde mirar después
`CLAUDE.md` (mapa de `MOTOR/`) · `docs/bitacora.md` · `docs/contrato/GUIA_MOTOR.md` · `../TECNOLOGIA/APPS/_comun/REGLAS_MOTOR.md` (reglas de las apps que consumen el motor).
