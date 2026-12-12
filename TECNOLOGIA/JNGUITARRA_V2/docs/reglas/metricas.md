# Métricas — cómo se agrega un número sin que mienta

> **⚠ Desde el 13/11/2026 la medición propia está APAGADA** (`dominio/analitica/medicionPropia.ts`): las visitas y los clics los mide **Google Analytics** desde el navegador (`componentesmapa/analitica/GoogleAnalytics.tsx`, `docs/guia_google_analytics.md`). El navegador ya no manda eventos a `/api/medir` y el «Informe para Claude» está desactivado. **Lo que sigue escrito abajo describe el sistema anterior** (útil si se vuelve a encender). Las etiquetas `data-analitica` se siguen pidiendo en los botones nuevos y **viajan a Google Analytics** como evento `clic_boton` con el parámetro `etiqueta` (13/11/2026; en Google hay que registrar `etiqueta` como «dimensión personalizada» para verlo en los informes).
>
> **REGLA (Juan, 13/11/2026): toda medición nueva va por Google Analytics, nunca por Vercel** (ni `/api/medir`, ni `eventos_uso`, ni Vercel Analytics). La hace cumplir `dominio/analitica/medicionSoloGoogle.test.ts`: los archivos que nombran la tubería vieja y los que guardan eventos están en listas congeladas; uno nuevo falla. Para medir algo nuevo: un evento `gtag` en `GoogleAnalytics.tsx` o, si es un botón, solo `data-analitica`. Lo que se podría enviar a Google y todavía no se hace: `docs/pendientes.md` § «Google Analytics: lo que falta enlazar».

Regla escrita el 23/10/2026 (paso 1.8 del plan de obra EdTech), después de la auditoría `ARCHIVO/JNGUITARRA_V2/docs/auditoria_metricas_2026-10-23.md`. Un número de Métricas es una cadena: **botón o evento → `/api/medir` → `eventos_uso` → función SQL → widget**. Si un eslabón falla, el número miente sin avisar. Estas reglas cierran los eslabones.

## Todo cable nuevo, tres cosas

1. **Etiqueta en el catálogo.** Una etiqueta de clic nueva se escribe en un solo lugar (`data-analitica="..."` o `medirClic(...)`) y, si es una decisión de compra, se suma a `ETIQUETAS_CRITICAS` en `src/dominio/analitica/etiquetas.ts`. La prueba `etiquetas.test.ts` cruza botones contra recorridos: renombrar un botón rompe el test, no el número.
2. **Excluye las cuentas propias.** Toda consulta nueva aplica la exclusión (cuentas por `user_id`, mails por `ex.emails`, navegadores por `visitante_id`; en SQL, `p_excluir`). Los eventos de tus cuentas se **guardan** y se descartan **al leer**, así que la exclusión depende de que cada consulta la aplique.
3. **Un caso en `supabase/pruebas_metricas.sql`.** Inserta datos de prueba (incluida una cuenta excluida), compara con el número esperado y revierte todo. Se corre después de cada tanda de migraciones; tiene que terminar en «PRUEBAS OK».

## Todo link nuevo, medido (regla de Juan, 07/11/2026)

«Cada vez que se arma una cosa nueva en la web, hay que etiquetar los links y generar métricas con ellos, anclados a los mails que consigamos.» Por eso:

1. **Todo `<Link>`, `<a>` y `<button>` que ve un visitante o un alumno lleva `data-analitica="lugar_accion"`** (prefijo = dónde está: `nav_`, `pie_`, `acceso_`, `panel_`, `libro_`, `curso-<id>_`…). Si sale de una lista, la etiqueta se arma con `marcaDeTexto(texto)` (`dominio/analitica/etiquetas.ts`). La excepción es explícita: `data-sin-medir="por qué"` (mostrar la contraseña, algo que solo ve Juan). El admin y los editores no se miden.
2. **La prueba `dominio/analitica/linksMedidos.test.ts` lo hace cumplir:** falla si un archivo suma un botón sin marca. Lo viejo sin marcar está en su lista `PENDIENTES`, que solo puede bajar.
3. **El prefijo nuevo se nombra** en `LUGAR_DEL_PREFIJO` (`etiquetasHumanas.ts`), así el informe dice «Tocó «x» en el menú de arriba» y no la etiqueta técnica.
4. **Unido al mail:** no hay que hacer nada más. Cada clic guarda el navegador (`visitante_id`); cuando esa persona deja su mail o crea la cuenta, Métricas une lo que hizo antes y después con ella (`contacto_visitantes`, `edtechArmado.ts`). Las cuentas y los mails de prueba que Juan carga en Configuración quedan afuera al leer.
5. **Links hacia la web desde afuera (redes, mails):** cada página o campaña nueva suma sus filas en `LINKS_MEDIDOS` (`dominio/analitica/origen.ts`) con `utm_source` / `utm_medium` / `utm_campaign`, para que el panel los dé listos para copiar. Una publicación que se quiere comparar (un gancho, un cierre) lleva su propia `utm_campaign` (ej. `libro-g1`). El «Informe para Claude» las muestra en «Campañas».

## Todo nombre, en palabras

- Un widget, ranking o tabla **nunca** muestra una etiqueta técnica (`curso 12 play 1`, `video 1`, `ruta 5`): dice de QUÉ es («Clase 1 del curso «Rasgueo de chacarera»»). Usar `etiquetaDeBoton` / `clicHumano` (`dominio/analitica/etiquetasHumanas.ts`) y `nombresDeIds` (`datos/nombresDeIds.ts`); un id que ya no existe se dice, no se muestra el número solo.
- Un período nuevo o un widget nuevo con período respeta el filtro de arriba de Métricas (`Lienzo` → `conRango`); uno que no tiene período (de estado, como «Se enfriaron») se marca `sinPeriodo` en el catálogo.

## Reglas de lectura

- Los eventos se cuentan **en la base** (funciones de la 0060/0076), nunca trayendo filas y contándolas: la API corta en 1.000.
- Las tablas chicas se leen enteras con `leerTodo` / `enTramos`. Prohibido `.limit(n)` silencioso.
- Un error **no** se convierte en cero: lanza y la pantalla lo dice. Si falta una migración, avisa cuál.
- Días y semanas: hora de Argentina (`dominio/analitica/horaArgentina.ts`).
- «Visitas» son pestañas, no personas. Para EdTech se cuentan **personas** (cuenta o mail).

## Reglas de emisión

- El navegador manda eventos **solo** por `enviarUso`: acumula hasta 20 eventos o 12 segundos y los manda juntos a `/api/medir` con `fetch` y `keepalive`; al salir de la página vacía lo pendiente. El servidor también acepta un evento individual por compatibilidad.
- El servidor es la fuente de verdad: valida el tipo, recorta la etiqueta, descarta bots y limita el ritmo. El usuario sale de la sesión, nunca de lo que manda el navegador.
- Nada se mide en desarrollo ni desde un navegador marcado como «sin medir».
- Video: Bunny mide play, avance 25/50/75 % y final (`useEventosBunny`); YouTube solo play y final.

## Qué NO se mide (a propósito)

- Mails: solo lectura del seguimiento de Resend; no se automatiza nada.
- Cuentas creadas por el admin antes de la migración 0077: no se pueden reconstruir.
