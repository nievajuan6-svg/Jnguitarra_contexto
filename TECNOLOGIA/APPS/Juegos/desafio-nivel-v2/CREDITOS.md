# Créditos de los sonidos
estado: vigente · actualizado: 2026-12-15

Las muestras viven en `recursos/` (fuera de git) y `construir.mjs` las embebe en `index.html`. Los originales sin tocar están en `recursos/descargas/`. Si se publica la app, estos créditos tienen que figurar en la web (CC BY exige atribución).

## Piano — Salamander Grand Piano (Yamaha C5)
- Autor: Alexander Holm.
- Licencia: Creative Commons Atribución 3.0 (CC BY 3.0), https://creativecommons.org/licenses/by/3.0/ (dice «Licence: CC-by» en el README de la colección).
- Origen: https://tonejs.github.io/audio/salamander/ (repo https://github.com/Tonejs/audio, carpeta `salamander`).
- Notas usadas: Fs2, C3, Fs3, C4, Fs4, C5 (archivos `recursos/piano-*.mp3`).
- Cambios: recortadas a 1,3 s, mono, 24 kHz, MP3 de 32 kbps, volumen parejo y fundido final.

## Guitarra de nylon — «ClassicalGuitar-multisampled»
- Autor original: quartertone (Freesound), pack https://freesound.org/people/quartertone/packs/11573/
- Licencia: Creative Commons Atribución (CC BY). Freesound muestra CC BY 4.0 en cada sonido del pack (revisado en el sonido 183089); el repo que las distribuye las declara CC BY 3.0.
- Copia usada: https://github.com/nbrosowsky/tonejs-instruments, carpeta `samples/guitar-nylon` (código MIT, muestras CC BY; su `sample-source-info.txt` cita ese pack de Freesound).
- Notas usadas: E2, A2, D3, G3, B3, E4, B4 (archivos `recursos/guitarra-*.mp3`).
- Cambios: recortadas a 1,3 s, mono, 24 kHz, MP3 de 32 kbps, volumen parejo y fundido final.

## Bombo legüero
- Grabaciones de Juan Nieva (`bombo-agudo.mp3`, `bombo-grave.mp3`), las mismas de la app BOMBO.

## Respaldo sintetizado
- Si una muestra no carga, `src/ui/audio.js` genera el sonido (guitarra tipo cuerda pulsada Karplus–Strong, piano por parciales). Código propio, sin terceros.
