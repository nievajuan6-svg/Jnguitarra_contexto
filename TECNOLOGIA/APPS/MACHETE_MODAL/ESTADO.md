# Machete Modal

- **Etapa:** Beta (declarado por Juan el 13/10/2026; no verificado app por app)
- **Perfil:** pública
- **Última actualización:** 2026-11-22
- **Decisión de triage:** Avanzar

## Qué es
Elegís un standard (1.410 temas de jazz, más los de folclore que se vayan sumando) y lo estudiás con su machete: cifrado, compases, escalas por acorde y exportación a PNG/PDF. Desde el 13/10/2026 entiende temas con estructura (ritornelos, casillas, `%`, posición de acordes: `MOTOR_TEORIA/docs/contrato/formato_tema_v2.md`).

## Para quién es
Alumnos con cuenta gratis.

## Datos que maneja
- Los temas vienen de Supabase en la web; acá, de `MOTOR_TEORIA/datos/repertorio/`.
- Trabajo no regenerable: el código y los temas v2 que salgan del revisor (versionados).

## Stack
JavaScript plano + marcado en TypeScript (se entrega tal cual a la web, que usa Next.js).

## Dónde vive y qué se publica
Se edita acá; llega a la web con `node publicar-en-web.mjs MACHETE_MODAL`. URL: `/apps/machete-modal`. Los cambios de `hoja.js`/`dibujo.js` **todavía no se publicaron a la web**.

## Qué quedó hecho el 22/11/2026
Hoja nueva (acordes adentro del compás, grados arriba de la línea, banda de anotaciones, rótulo en caja), apertura con AUTUMN LEAVES, buscador solo con nombres y lista por estilo, tres modos, panel izquierdo solo de íconos, arpegios, modo Progresiones (96 progresiones, analizar), editor de cifrado (plantilla de 24 compases, agregar/eliminar compás con el renglón que se reparte solo, copiar/pegar, repeticiones, casillas, D.C./D.S./Fine/coda/segno, rótulos, texto libre, anotaciones de lista, guardar/abrir .json, deshacer) y exportar PNG / PNG transparente / SVG / PDF con capas. Pruebas: 63 en verde (corridas en una copia temporal con la forma de la web).

## DÓNDE QUEDAMOS (22/11/2026, para retomar)
- Juan probó el editor: **no le gusta alternar «escribir / seleccionar» con la tecla N** (Ctrl+N es ventana nueva en Chrome y no se puede usar). **Propuesta mía, esperando su OK:** sacar los modos; un clic elige el compás (Shift+clic tramo, Ctrl+clic suma, arrastrar también), doble clic o tipear escribe los acordes (Enter pasa al siguiente), **Insert** agrega compás, **Supr** elimina, Ctrl+C/V copia y pega, y **clic derecho** abre un menú con las acciones del compás (agregar, eliminar, copiar, pegar, repetición, casilla…). Los íconos de la izquierda siguen; desaparecen «escribir» y «seleccionar». Alternativa más chica: cambiar N por la barra espaciadora.
- Ya hechos a pedido suyo ese día: arpegios = mástiles de cada arpegio distinto de la canción (sin texto en la hoja); «Agregar compás» y «Eliminar compás» (el renglón se reparte solo; se sacó el sistema de «lugares»).
- Sin publicar nada. Siguen sin probar celular y PDF.

## Próximo paso concreto
Que Juan lo pruebe y diga cómo quedó (ajustes de lo visual). **Publicación pendiente, todo junto:** hay 3 CONFLICTOS en la vista previa del publicador (`marcado.ts`, `machete-modal.css`, `hoja.test.ts`): en la web cambió una línea de comentario del encabezado (ruta del plan) y el test es el viejo; se resuelve tomando la versión de acá (ver `PUBLICAR_EN_WEB.md`). Antes de publicar: correr las pruebas en el repo de la web y mirar la vista previa. Sin probar todavía: en un celular (no se optimizó, pedido de Juan), con cuenta real en la web y la impresión a PDF.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
