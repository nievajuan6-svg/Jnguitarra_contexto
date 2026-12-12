# Plan: Extractor de cifrados con Claude

Versión 0.1 · 12/10/2026 · Borrador para ajustar.
Reemplaza el enfoque de `plan_extractor_motor_propio.md` (motor de reconocimiento propio) por uno más chico: Claude lee los cifrados y el sistema propio solo organiza, controla y revisa.

Convención: **[Verificado]** = respaldado por fuente citada al final. **[Propuesta]** = criterio técnico mío, sin probar. **[Pendiente]** = falta un dato o una decisión tuya.

---

## 1. Idea en una línea

Un prompt fijo, más un script chico que le pasa las páginas a Claude Code, más una página de revisión para comparar imagen contra lectura. El JSON sale con tus convenciones y lo consume tu web.

## 2. Por qué cambió el plan

- El paso más difícil del plan anterior era reconocer el cifrado (manuscrito o impreso). Un modelo de visión general ya lo hace razonablemente con texto y símbolos. **[Verificado]** En el benchmark MusiXQA, GPT-4o rindió mucho mejor en la parte de texto (incluye nombres de acordes escritos) que en leer notas.
- **[Verificado]** La lectura de la notación musical (notas, ritmo) sigue siendo mala en modelos generales. Tu caso no la necesita: solo armonía.
- **[Verificado]** No encontré ningún benchmark de Claude leyendo cifrados. La precisión real con tus páginas hay que medirla vos.

## 3. Qué incluye el plan Pro (verificado)

- El plan Pro **no** incluye la API: se paga aparte desde la Console.
- El plan Pro **sí** incluye Claude Code, con límites compartidos con Claude.ai. Al llegar al tope: esperar el reinicio, activar uso extra pago o pasar a la API.
- Claude Code se puede ejecutar desde un script: `claude -p "instrucción"`.
  - `--output-format json --json-schema esquema.json` devuelve la respuesta en el campo `structured_output`, ajustada al esquema.
  - `--allowedTools "Read"` le permite leer archivos (incluidas imágenes) sin pedir permiso.
  - En modo normal usa tu sesión (tu plan). El modo `--bare` no usa la suscripción y exige clave de API.
  - Cada `claude -p` normal carga el mismo contexto que una sesión interactiva (`CLAUDE.md`, skills, servidores MCP).
- **Uso personal sí, alumnos no.** Anthropic no permite que terceros ofrezcan el login de claude.ai en sus productos; deben usar clave de API. Si el detector lo usan tus alumnos, tiene que ir por API. **[Pendiente]** si tenés dudas sobre tu caso, revisar los términos de uso.

## 4. Riesgos conocidos y cómo se cubren

| Riesgo | Por qué importa | Cobertura **[Propuesta]** |
|---|---|---|
| Error plausible | Ante la duda, el modelo tiende a escribir el acorde que "tiene sentido" musical. No salta a la vista. | El prompt exige transcribir lo que se ve y marcar la duda en lugar de adivinar. El revisor muestra imagen contra lectura. |
| Conocimiento previo | En canciones famosas, la lectura puede venir de conocer el tema y no de la imagen. | Probar con obras poco conocidas. Opcional en fases siguientes: mandar recortes sin título ni autor. |
| Posiciones aproximadas | **[Verificado]** La documentación de Claude dice que coordenadas y conteos son aproximados. | No pedir recuadros exactos en la Fase 0. Si hacen falta, la geometría la calcula el script (Fase 3). |
| Inconsistencia entre sesiones | Sin esquema fijo, el formato varía. | Esquema JSON fijo y prompt guardado (skill). |
| Contexto innecesario | Gasta límite del plan en cada llamada. | Ejecutar `claude -p` desde una carpeta vacía dedicada. |

## 5. Fases

### Fase 0: prueba con prompt, sin código (ahora)

1. Elegir 3 a 5 páginas: tu Real Book (Autumn Leaves ya tiene referencia), una obra argentina poco conocida y una mal escaneada.
2. Pasarlas una por una con el prompt de §6, en Claude Code (VS Code) o en el chat.
3. Comparar cada lectura contra la partitura. Anotar los errores: cuántos, de qué tipo (raíz, alteración, calidad, extensión, compás equivocado, símbolo omitido).
4. **Criterio para seguir [Pendiente]:** lo fijás vos al ver los resultados. Sugerencia: si los errores son pocos y siempre del mismo tipo, se pasa a la Fase 1; si son muchos o variados, se ajusta el prompt y se repite.

### Fase 1: script con `claude -p` (libro de 10 hojas)

- Python local:
  1. PDF a una imagen por página (PyMuPDF o similar), a resolución fija.
  2. Por cada página, `claude -p` con el prompt, `--json-schema` y `--allowedTools "Read"`, desde la carpeta dedicada.
  3. Guarda `structured_output` en `salida/pagina_NNN.json`.
  4. **Caché:** una página ya leída no se vuelve a pedir.
  5. **Límite del plan:** si la respuesta indica que se agotó, guarda el progreso y se detiene. Al relanzarlo, sigue donde quedó.
- Una página por llamada, no un recorte por llamada, para no gastar límite en contexto repetido.

### Fase 2: revisor local

- Página HTML local: imagen de la página a la izquierda, lectura a la derecha.
- Primero lo marcado con duda. Botones para confirmar o corregir.
- Exporta el JSON confirmado para tu web.
- Las correcciones se guardan: sirven para ajustar el prompt (y, si algún día hace falta, para entrenar un lector propio).

### Fase 3: solo si hace falta

Se activa cada pieza únicamente si la Fase 0–2 muestra el problema que resuelve:

- **Recortes por renglón** (si la página completa pierde detalle): el script detecta renglones y manda franjas.
- **Doble lectura** (si aparecen errores plausibles): dos lecturas independientes y revisión solo donde no coinciden.
- **API u OpenRouter** (si el límite del Pro no alcanza, o para alumnos).
- **Lector local** (si querés independizarte de la nube): clasificador propio entrenado con tus correcciones.

## 6. Prompt de lectura (borrador)

Los nombres de campos y las convenciones de salida se reemplazan por los de tu sistema **[Pendiente]**.

```
Sos un transcriptor de armonía. En la imagen hay una partitura con cifrados de acordes.
Tu tarea es transcribir SOLO lo que se ve. No uses conocimiento previo de la canción.

Reglas:
1. Recorré renglón por renglón y compás por compás, de izquierda a derecha.
2. Para cada compás registrá los cifrados en el orden en que aparecen,
   tal como están escritos (campo "raw"), y su forma normalizada según las
   convenciones indicadas abajo.
3. Si un compás no tiene cifrado y tiene el símbolo de repetición (%), registralo como repetición.
   Si no tiene nada, dejalo vacío.
4. Registrá barras dobles, repeticiones, casillas 1./2. y textos como Fine, D.C., D.S., Coda.
5. Encabezado: título, autor, estilo/tempo y armadura tal como aparecen escritos.
   No asignes roles (compositor/letrista) ni deduzcas tonalidad.
6. Si un símbolo es dudoso, NO adivines: escribí tu mejor lectura, marcá
   "dudoso": true y explicá la duda en "nota". Es preferible marcar de más.
7. No corrijas acordes "raros": si está escrito así, transcribilo así.

Convenciones de normalización: [PEGAR LAS DE TU SISTEMA]
Formato de salida: [ESQUEMA JSON DE TU SISTEMA]
```

## 7. Esquema JSON

**[Pendiente]** Se usa el de tu web, con campos extra opcionales:

- Por cifrado: `raw`, `dudoso`, `nota`.
- Por página: `fuente` (libro, archivo), `pagina`.
- Por obra: título y autor tal como se leyeron.

Referencia: `../archivo/autumn_leaves_realbook_p36.v01.json` (esquema provisorio v0.1, superado); el ejemplo vigente (v0.2) está en `herramientas/lector-partituras/ejemplos/`.

## 8. Métricas

- Cifrados correctos sobre el total, por página.
- Errores no marcados como dudosos (los más peligrosos).
- Tiempo de revisión por página.
- Páginas procesadas por ventana de límite del plan Pro **[Pendiente]**: la documentación no da una cifra fija; se mide.

## 9. Pendientes

1. Tus convenciones de salida y esquema JSON (los pegás en el prompt cuando quieras).
2. Las 3 a 5 páginas de prueba de la Fase 0.
3. Criterio para pasar de la Fase 0 a la Fase 1.
4. Confirmar si las marcas pequeñas del Real Book son `%`.

## 10. Fuentes

- Soporte Anthropic: plan pago y API se facturan por separado. https://support.claude.com/en/articles/9876003
- Soporte Anthropic: Claude Code con plan Pro o Max. https://support.claude.com/en/articles/11145838
- Claude Code: ejecución programática (`claude -p`). https://code.claude.com/docs/en/headless
- Agent SDK: autenticación y uso del login de claude.ai. https://code.claude.com/docs/en/agent-sdk/overview
- Claude Code: costos y límites. https://code.claude.com/docs/en/costs
- Claude: Vision (límites y precisión). https://platform.claude.com/docs/en/build-with-claude/vision
- Claude: Coordenadas y recuadros. https://platform.claude.com/docs/en/build-with-claude/vision-coordinates
- MusiXQA (2025). https://arxiv.org/html/2506.23009v1
- LEGATO 2 (2026). https://arxiv.org/pdf/2607.05769
- Optical Music Recognition of Jazz Lead Sheets (2025). https://arxiv.org/pdf/2509.05329
