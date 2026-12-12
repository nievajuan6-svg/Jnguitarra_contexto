# TABLATURA (editor de tablatura)

- **Etapa:** Prototipo en prueba de uso (menú completo, cifrado con Ctrl+K, modos escritura/selección, exportación fija); falta el primer uso real de Juan y el script para Remotion
- **Perfil:** interna
- **Última actualización:** 2026-11-18
- **Decisión de triage:** Avanzar

## Qué es
Editor de tablatura para guitarra en el navegador, propio de Juan: estética de sus apps, todo en español, para todo tipo de contenido y, a corto plazo, integrado con Remotion.

## Para quién es
Juan (clases, tareas, carruseles, videos). Después, quizá los alumnos.

## Datos que maneja
- ¿Guarda datos personales? No.
- ¿Hay pagos? No.
- ¿Hay trabajo que no se puede regenerar? Las tablaturas se guardan en el navegador (borrador) y en archivos `.tablatura.json`: **pendiente decidir dónde se respaldan** (ej. `TRABAJO/MATERIAL/`).

## Stack
TypeScript + Vite + SCSS, sin framework; pruebas con Jest (1053). Node 24.

## Dónde vive y qué se publica
`TECNOLOGIA/APPS/TABLATURA/`. Se abre con `INICIAR_TABLATURA.bat`. Sin `app.json`: no se publica en la web.

## Decisiones de Juan (18/11/2026, tarde)
- Números de las notas **grandes como en los minitips** (`noteFontScale` 1,7); cifra de compás (4/4) **chica y fina**, serif, apilada; letras T A B juntas y apartadas del dibujo; **mostrar/ocultar «TAB», cifra de compás y tempo** desde el menú Ver.
- Barra de compás **simple**; doble o final **solo si él lo elige** (Compás > Barra de cierre).
- **Menú arriba** (Archivo, Edición, Nota, Técnicas, Compás, Cifrado, Ver, Ayuda) con **desplegables**; panel derecho **solo de exportar**; **Ctrl+K** pone el cifrado de la nota; **Ctrl+N / F2** alterna escritura y selección; **una sola guitarra** (sin pistas).
- **Exportar no depende del ancho de la pantalla** (hoja fija de 1200 px) ni de si el panel está abierto.
- Barra de reproducción compacta con **VOLUMEN** rotulado y el **tempo junto al play**.
- Pendiente de Juan: lista de atajos de **Sibelius** (pasar captura de Archivo > Preferencias > Teclado) y el **script para Remotion** (al final).

## Decisiones de Juan (anteriores)
- 18/11/2026: se llama **TABLATURA**; **todo en español**; sin referencias al código original (queda su licencia MIT en `LICENSE`).
- Estética: parecida a Diagramas de mástil / Hojas de arreglos; **cuerdas nunca punteadas**; aspecto profesional tipo Sibelius (referencias en `CLAUDE.md`).
- Exportación: PNG, PNG con fondo transparente con dibujo **negro o blanco**, SVG.
- Importante para después: **ancho de compases ajustable** (flyers, carruseles, videos), **cifrado arriba**, **cuadrículas con imán**.

## Avance del 18/11/2026
- **Hecho (todo lo pedido salvo Remotion):** cifrado con superíndice y tipografía imprenta/serif/manuscrita, marcas de ensayo, número de compás, barra final, ritmo arriba, compases por línea y ancho de compás, export por rango de compases con cierre limpio, tamaños de flyer/carrusel/historia/video, **«Armar lámina» con cuadrícula de 3 niveles e imán**, tempo opcional, panel plegable. 1051 pruebas pasan.
- **Falta:** el script para Remotion (Juan lo pidió «al final»).
- Se usa desde **APPS.bat** (ficha «Tablatura»; `app/dist` se arma solo).

## Próximo paso concreto
Primer uso de Juan (APPS.bat): cargar una tablatura suya, escribir cifrados, exportar 2 y 4 compases y marcar qué se ve distinto de Sibelius. Después, el script para Remotion.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
| 2026-11-18 | Alta de la app | Base traída, renombrada, traducida, con estética y exportación PNG | — |
