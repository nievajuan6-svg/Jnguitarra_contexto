# Informe de revisión: datos y privacidad — bubbletuner (`BUBBLETUNER/`)

- **Fecha:** 2026-10-14
- **Etapa objetivo:** Producción (iframe en la web, con sesión) · **Perfil:** pública (hoy declarado «interna» en su `ESTADO.md`)
- **Revisado por:** Claude Code (skill revisar-datos-y-privacidad) + validación de Juan

## Resumen
**El audio del micrófono no se graba ni sale del dispositivo** (confirmado en el informe de seguridad: ninguna API de red en el código) y no hay datos personales ni pagos. Lo único que se guarda son 3 valores en `localStorage`. Los hallazgos son de **procedencia y de higiene**: **1 medio** (las fotos del clavijero y la imagen del rack Korg no tienen procedencia anotada), **3 bajos**. **¿Se supera la puerta? Sí, condicionada** a que Juan confirme de dónde salen las fotos y a corregir el perfil declarado.

## Inventario de datos
| Dato | Dónde | Personal | Regenerable | Evidencia |
|---|---|---|---|---|
| `la4` — La 4 de referencia (430–450 Hz) | `localStorage` del sitio | No | Sí (se vuelve a elegir) | `afinador.js:39,312` |
| `clavijero` — `'acustica'` o `'electrica'` | `localStorage` | No | Sí | `afinador.js:80,319` |
| `bubbletuner-prueba` — mediciones del modo `?prueba` (cuerdas, Hz, cents) | `localStorage` | No | **No** (son mediciones con tu guitarra; hoy solo viven en esa compu) | `prueba.js:11,16-17` |
| **Audio del micrófono** | solo memoria, procesado en vivo; el flujo se detiene al cerrar (`track.stop()` + `ctx.close()`) | Potencialmente sí (es voz/ambiente) pero **no se guarda ni se envía** | — | `afinador.js:248-254,286-291`; sin `fetch/XHR/WebSocket/sendBeacon` en la app |
| Pagos / Supabase | — | — | ➖ | La app no habla con ningún servidor. |

## Hallazgos
| # | Severidad | Área | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|
| 1 | Medio | Contenido de terceros / procedencia | `CLAVIJERO ACUSTICA.jpg` y `CLAVIJERO ELECTRICA.jpg` (creados el 2026-10-14) son las fotos de las que se segmentó el contorno que viaja en `clavijeros.js`; `afinador_rack_refe.png` (2026-08-21) es la foto de un afinador Korg. **Ninguna tiene autor, fuente ni licencia anotados.** Si las fotos del clavijero son tuyas (tus guitarras), no hay problema; si son de internet, lo que se publica (las siluetas simplificadas) es una obra derivada y conviene saberlo. La imagen del rack Korg es de un tercero: solo de referencia. | `CLAUDE.md` de la app («Salen de las fotos…»; «referencia original (rack Korg)»); `git ls-files` las incluye; búsqueda de «autor/fuente/licencia» sin resultados | **Juan confirma el origen** y se anota en `ESTADO.md`. Publicar solo `clavijeros.js` (nunca las fotos ni el rack). Si hay dudas sobre las fotos, consultar a un profesional (no es consejo legal). |
| 2 | Bajo | Perfil / proceso | `ESTADO.md` declara **perfil interno** y «No se publica todavía»; para producción el perfil es **pública** (todo el checklist aplica, incluida accesibilidad y rendimiento). | `BUBBLETUNER/ESTADO.md` (líneas 4 y 26) | Actualizar a perfil pública y etapa Beta al moverla fuera de `ideas/`. |
| 3 | Bajo | Formatos versionados | Los valores guardados no llevan versión ni prefijo del producto (`la4`, `clavijero`; solo la prueba tiene prefijo). Con el almacenamiento compartido por todo el sitio, una app futura puede pisarlos y un cambio de formato no se distinguiría. | `afinador.js:39,80,312`; `prueba.js:11` | Prefijo y versión: `bubbletuner:v1:la4`, `bubbletuner:v1:clavijero`; al leer, validar tipo y rango. Migrar los valores viejos una vez. |
| 4 | Bajo | Privacidad / transparencia | La web usa el micrófono a través de esta app. Para un usuario, «el sitio pide micrófono» puede inquietar. El aviso de privacidad de la web existe (`src/app/legal/privacidad/page.tsx`) pero **no lo leí ni mide si menciona el micrófono**. | `ls src/app/legal/privacidad/page.tsx`; búsqueda de «micrófono» en `src/` sin coincidencias en esa página | Agregar una línea: «El afinador usa el micrófono solo en tu dispositivo para detectar la nota; el audio no se graba ni se envía». El texto legal lo aprueba Juan. |

## Checklist (§5.3)
| Punto | Resultado | Evidencia |
|---|---|---|
| Esquema con migraciones versionadas en Git | ➖ | Sin base de datos. |
| Backups y restauración probada | ✅ / ❔ | Está en `APPS_BACKUP` (privado); último commit `298a623` (2026-10-14), sin cambios pendientes. Restauración probada: ❔. |
| Se sabe qué datos personales se guardan | ✅ | Ninguno persistente; el audio no se guarda (inventario). |
| Lo que no se puede regenerar se versiona | ⚠️ | Las mediciones de `?prueba` solo viven en el `localStorage` de esa compu (no está en Git ni se exporta automático; hay «copiar resumen»/«copiar datos crudos» manual). Hoy es prototipo. Si el modo prueba sigue, exportarlas a un archivo en `docs/`. |
| Pagos delegados | ➖ | Sin pagos. |
| Contenido de terceros: autor y fuente | ❌ | Hallazgo 1. La parte de «temas y acordes» ➖ (no hay repertorio). |
| Formatos de datos con versión | ⚠️ | Hallazgo 3. |

## Lo que no se pudo verificar
- **El origen de las fotos del clavijero** y de la imagen del Korg: solo Juan lo sabe.
- **El texto actual de `/legal/privacidad`** y si menciona el micrófono (no se leyó el contenido).
- **Restauración desde `APPS_BACKUP`.**

## Decisión
**Se aprueba condicionada:** (1) Juan confirma y deja anotada la procedencia de las fotos; solo se publica `clavijeros.js`. (2) Se actualiza el perfil a pública. (3) Se prefijan y versionan las claves de `localStorage`. (4) Se agrega el aviso del micrófono al texto de privacidad (lo aprueba Juan).
