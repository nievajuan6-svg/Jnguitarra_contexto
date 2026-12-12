# Formato de tema v2 (con estructura)

Versión 0.1 · 13/10/2026 · Contrato entre el revisor (`herramientas/lector-partituras/`), el exportador (`exportar.mjs`) y Machete Modal.
Hoy no toca Supabase: lo consume el servidor local (`servidor-apps.mjs`) y Machete Modal (`hoja.js`, `dibujo.js`).

## Idea
Un tema v2 es un tema v1 (el de la tabla `temas`, migración 0045) **más** lo que la hoja antes tenía que deducir. Los campos de v1 no cambian ni de significado ni de forma, así que todo lo que ya funciona con ellos (transposición, grados, escalas por acorde, buscador) anda igual con los temas nuevos. Un tema sin `estructura` se arma como siempre.

## Campos
| Campo | v1 | v2 | Notas |
|---|---|---|---|
| `titulo`, `compositor`, `estilo`, `tonalidad`, `compas`, `tempo`, `origen` | ✓ | ✓ | `compositor` con varios autores: `«A / B»` (con estructura se dibujan uno por línea) |
| `compas_alt` (opcional) | — | ✓ | Birritmia del folclore argentino: segundo compás superpuesto, p. ej. `compas: «6/8»` + `compas_alt: «3/4»`. Se dibuja `6/8 (3/4)`; la rejilla de los acordes sale solo de `compas` |
| `variante` (opcional) | — | ✓ | Estilo madre en `estilo` (Chacarera, Zamba, Chamamé…) y **una sola** variante aparte (Trunca, Carpera, Tucumana, Santiagueña, Canción, Maceta, Aire de zamba…). Una chacarera no trunca no lleva variante. Sin tempo. Se dibuja `Chacarera · Trunca` |
| `cifrado[]` | ✓ | ✓ | Un elemento por compás, acordes REALES en notación del corpus (`-7`, `^7`, `h7`). **Un compás con `%` guarda el acorde que repite**: el `%` es notación, la armonía es dato |
| `secciones[]` | ✓ | ✓ | Una letra por compás. En v2 es una **propuesta** (letra nueva tras una barra doble) |
| `formato_version` | 1 | 2 | |
| `subtitulo`, `autores[]`, `armadura` | — | opcional | `armadura`: `{tipo:'none'\|'flats'\|'sharps', cantidad}` |
| `estructura[]` | — | opcional | Mismo largo que `cifrado`; si no coincide, Machete la ignora |
| `clave` | — | solo en el paquete | `libro#pNNN#k`: identifica el tema para volver a cargarlo sin duplicar |

La anacrusa no entra: es melodía antes de la armonía y el machete es de cifrado.

## `estructura[i]` (un objeto por compás, todos los campos opcionales salvo `renglon` y `barra`)
- `renglon` (entero desde 1): renglón de la hoja original. Con «Auto» Machete respeta estos renglones; con 4/6/8 por renglón usa su reparto y conserva el resto de la estructura.
- `barra`: la del final del compás — `simple`, `doble`, `final` (fina + gruesa) o `cierra_ritornelo` (`:|`).
- `abre_ritornelo` (bool): el compás empieza con `|:`.
- `casilla` (texto): `1.`, `2.`, `1.2.`, `3.` — todos los compases que cubre.
- `marcas[]`: textos de forma sobre el compás (`Fine`, `D.C.`, `D.S.`, `Coda`, `x3`…).
- `repite` (bool): se dibuja `%` (con la opción «repetición» apagada se dibujan los acordes).
- `pos[]`: posición de cada acorde en la rejilla del compás, base 1, en el orden de `cifrado[i]`. El exportador siempre las completa.
- `rejilla` (entero): cuántas posiciones tiene el compás; si falta, sale de `compas` (4/4 → 4 tiempos, 3/4 → 3, 6/8 → 6 corcheas, 12/8 → 12).

Rejilla: en x/4 la posición es el tiempo; en x/8 es la corchea (acorde cada 3 = negra con puntillo; un 6/8 sentido en 3/4 → posiciones 1, 3, 5). Reparto parejo si no se movió: `1 + floor(i · rejilla / n)` (4/4 con 2 acordes → 1 y 3; 6/8 con 2 → 1 y 4; 3/4 con 2 → 1 y 2).

## Flujo
`salida/<libro>/json/pNNN.json` (revisor) → solo `revisada` → `exportar.mjs` (simulación por defecto; `--escribir` genera `datos/repertorio/temas-folklore-v2.json`) → servidor local → Machete. Supabase: pendiente de decisión (ver la propuesta de migración aditiva con `formato_version = 2` y columnas opcionales).

## Qué cambia en Machete Modal
- `hoja.js`: acepta `opciones.estructura`, `opciones.compas`, `opciones.subtitulo`; devuelve `casillas` por renglón, `marcas` por compás y `tamano` por acorde; barras nuevas (`final`, `ritornelo_ini`, `ritornelo_fin`, `ritornelo_ambos`). Sin estructura devuelve exactamente lo de antes (comprobado contra los 1.410 temas × 4 modos de renglón).
- `dibujo.js`: dibuja esas barras, las casillas, las marcas, el subtítulo y los autores en varias líneas.
- `machete-modal.js`: pasa `tema.estructura`, `tema.compas` y `tema.subtitulo`.
- `servidor-apps.mjs`: mezcla `datos/repertorio/temas-folklore-v2.json` (si existe) con los de jazz, ids desde 100001.
- Pendiente del lado de la web (no se tocó): `temas.ts` (`COLUMNAS_DETALLE`) y la migración SQL.
