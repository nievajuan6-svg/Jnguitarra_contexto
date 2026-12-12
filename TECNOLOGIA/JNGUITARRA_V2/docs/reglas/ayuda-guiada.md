# Ayuda guiada de las herramientas (panel iluminado + tarjeta)

Al tocar «?», la pantalla se oscurece, un foco con resplandor naranja ilumina un panel y una tarjeta
explica qué hace esa sección. Siguiente / Anterior / Saltar ayuda / ✕ / Esc / tocar lo oscuro.
Solo se abre con el botón (no hay aviso de primera visita). Se apaga con `prefers-reduced-motion`.

## Piezas (comunes: no se copian por herramienta)

| Pieza | Archivo |
|---|---|
| Motor (vanilla JS, sin dependencias) | `public/herramientas/comun/ayuda-guiada.js` |
| Estilos (clases `.jng-ayuda-*`) | `src/estilos/herramientas/ayuda-guiada.css` (lo importa `src/ui/Herramienta.tsx`) |
| Tipos del contenido | `src/herramientas/ayuda.ts` (`AyudaHerramienta`, `PasoAyuda`) |
| Molde | `src/ui/Herramienta.tsx`: prop opcional `ayuda`; sin ella la herramienta no cambia |

## Cómo sumarla a otra herramienta (bombo, hojas-de-arreglos…)

1. **Marcado** (`src/herramientas/<id>/marcado.ts`): poné `data-ayuda="clave"` en cada panel a
   iluminar y `data-ayuda-iniciar` en el botón «?». No se renombra ningún id.
2. **Contenido**: creá `src/herramientas/<id>/ayuda.ts` exportando `AYUDA: AyudaHerramienta`. Cada
   paso: `{ objetivo, titulo, texto }` (título corto, 1–2 frases que expliquen qué hace la sección
   en conjunto). Si el panel solo existe en otra pestaña/modo: `clic: '#idDelBoton'` y, para no
   pisar lo que el usuario ya eligió, `clicSiOculto: true`. Al cerrar, el motor devuelve la pestaña
   que estaba activa (la que tiene `.on` entre sus hermanas).
3. **Página**: `<Herramienta id="…" marcado={MARCADO} ayuda={AYUDA} />`.
4. **Retirar** el modal/lista de instrucciones viejo y su código en el `.js` de la herramienta.
5. **Test**: copiá `src/herramientas/diagramas-mastil/ayuda.test.ts` (cada `objetivo` y `clic`
   existen en el marcado).
6. Probar el recorrido en Chrome y anotar en `docs/bitacora.md`.

## Variantes (29/09/2026)

- **Botón flotante** (herramientas sin lugar propio para el botón): `<Herramienta ayuda={AYUDA} ayudaBoton />`.
  Sale un botón naranja grande arriba a la derecha, a la izquierda de «Comentarios». Usado en bombo.
- **App en iframe (QUINT)**: `<AppEmbed ayuda={AYUDA_QUINT} />`. El iframe lleva `data-ayuda="app"` y cada paso
  ilumina una **zona** del iframe con `zona: { izq, arriba, ancho, alto }` (número = %, o `[%, px]`).
  Las zonas de QUINT están en `src/herramientas/quint-ayuda.ts`, calculadas del armazón de
  `APPS/CIRCULOS/.../AppShell.tsx`: si QUINT cambia su diseño, hay que ajustarlas.
- La pieza común es `src/ui/AyudaGuiada.tsx` (JSON + motor + botón opcional).

## Límites conocidos
- La ayuda de QUINT **no se pudo probar en pantalla** (la página pide sesión): las zonas son las del armazón.
- Celular: la tarjeta va abajo a lo ancho, pero **no se probó en un teléfono real**; los paneles
  plegados (acordeones) se iluminan cerrados, no se abren solos.
- Un objetivo oculto y sin `clic` deja la pantalla oscura con la tarjeta al centro.
