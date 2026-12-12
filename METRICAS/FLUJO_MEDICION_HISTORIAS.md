---
tipo: guia
area: metricas
estado: vigente
creado: 2026-11-20
actualizado: 2026-11-20
---
# Cómo se mide una tanda de historias (el flujo que armamos el 20/11/2026)

**Para qué sirve:** la primera tanda de historias del libro (5 historias, 19/11/2026 22:42) fue la primera medición completa. Esta guía deja ese recorrido listo para **repetirlo igual** en la próxima tanda y comparar. Lo usan `/semana`, `/aprender` y cualquier sesión que mida historias. Los resultados de cada tanda van en la ficha de su campaña (`campanas/<clave>.md`); el ejemplo completo es `campanas/libro.md` → «Primera prueba».

## 1. Antes de subir (si no se anota ahora, después no se puede reconstruir)
- **Código de pieza** de cada historia: `<campaña>-historia-NN` (ej. `libro-historia-01`), en el orden en que se suben.
- **Hora exacta de subida** y si se suben todas juntas (el 19/11 se subieron entre las 22:42:51 y las 22:42:55).
- **Qué lleva cada una:** sticker de link (a dónde: Tiendup directo o `/libros` con origen «historia» y código de pieza), encuesta, palabra clave (dicha **explícita**, en voz y en texto).
- **Decisión de link:** Tiendup directo no deja medir origen en la web ni en Tiendup (`attribution_type` = `none` en todas las ventas). Con el link de la web (`Marketing → Links para redes`, red Instagram, medio historia, pieza) se miden visitas y toques en «Comprar» por historia. Lo decide Juan, sabiendo ese costo.

## 2. Durante las 24 horas (las historias solo se leen vivas por la API)
- Correr **`METRICAS/MEDIR_HISTORIAS.bat`** (doble clic) **2 o 3 veces**: a la mañana, a la tarde y unos minutos antes del vencimiento. Cada corrida guarda una foto en `datos/meta/historias.json` (alcance, vistas, respuestas, compartidos, seguidores nuevos, visitas al perfil, toques adelante/atrás/salir). También se le puede pedir a Claude: «medí historias».
- **Los números siguen subiendo despacio hasta el vencimiento**: no se consideran estables a las pocas horas.
- La API lista las historias **de la más nueva a la más vieja**: el orden de subida es el inverso. Se confirma comparando con la tabla de Meta AI (que trae la hora de subida de cada una).

## 3. Al vencer o al día siguiente: la tabla exacta con Meta AI
Meta AI **sí ve las estadísticas de la cuenta** (confirmado el 20/11: coincide con la API en alcance, vistas y respuestas). Da lo que la API no entrega: **toques en el sticker de enlace** y el total de navegación. **No** da votos de encuesta ni el desglose adelante/atrás/salida. Cuando una cifra no viene registrada la pone en **0**: esos ceros pueden ser «sin dato».
**Prompt fijo** (pegarlo en Meta AI, ajustando fecha y hora):
```
Pasame las N historias de [fecha] (subidas a las [hora], hora de Argentina), una por fila y en el orden en que se publicaron, con estas columnas: hora de subida, alcance, vistas, toques en el sticker de enlace, votos de la encuesta (si tiene), respuestas, compartidos, toques adelante, atrás y salidas. No resumas ni elijas las mejores: quiero todas completas. Si una cifra no está disponible, decime "no disponible" en vez de poner 0. Si algo es "me gusta" y no un toque o una respuesta, aclaralo.
```
Si no ve los datos, pedirle la ruta exacta en la app (Archivo de historias → ícono de gráfico, o Estadísticas → Contenido que compartiste → Historias) y sacar capturas.

## 4. Ventas, conversaciones y votos
- **Ventas del libro:** `METRICAS/VER_VENTAS_TIENDUP.bat` (API de Tiendup; clave en `.env`: `TIENDUP_API_KEY`, `TIENDUP_API_URL`). Entrega ventas (fecha, monto, producto), **no visitas** ni origen. Se compara con la hora de las historias. Complemento: en la web `/admin` → Qué hacer hoy, las tareas de venta (Zapier).
- **Conversaciones por mensaje:** las cuenta Juan: cuántas con la palabra clave y cuántas manuales («INFO», etc.). **No se sabe de qué historia salió cada una.**
- **Votos de la encuesta:** los dice Juan (se ven en la app deslizando hacia arriba en esa historia).

## 5. Cómo se cierra una medición
1. Tabla por historia en `campanas/<clave>.md` (como en `libro.md`): orden de subida, alcance, vistas, toques en el link, respuestas, navegación, salidas.
2. Embudo: alcance → toques → conversaciones → ventas. Con pocos toques no se concluye por qué falló: se dice.
3. Lo aprendido va a `TRABAJO/APRENDER/PROPUESTAS.md` como **pista** (Juan confirma o descarta). **No se escribe en `memory.md`.**
4. Siempre decir qué es dato y qué es hipótesis, y qué no se pudo leer.

## 6. Línea de base del libro (para comparar la próxima tanda)
Tanda del 19/11/2026: **alcance de 58 a 90 por historia** (0,54 % a 0,84 % de 10.661 seguidores; baja de la 1.ª a la 5.ª, −36 %), **3 toques en el link** (mínimo, ver ceros), **2 respuestas**, **1 conversación manual («INFO»)**, **0 mensajes con «LIBRO»**, **0 votos de encuesta**, **0 ventas** en Tiendup. Historial de ventas del libro en Tiendup: ago 5, sep 4, oct 1, nov 0.
**Qué se mira en la próxima tanda** (aunque no haya ventas): toques en el link, respuestas, mensajes con la palabra clave dicha explícito, conversaciones, y el alcance de cada historia de la secuencia. Si mejoran, ya es una señal aunque no se venda.

## 7. Límites conocidos
- La API de Meta no da clics del sticker de link ni votos de encuesta; los toques los da Meta AI (a confirmar en la app).
- Tiendup no informa visitas ni origen de la venta.
- Si cambian dos cosas a la vez (palabra clave, hora, cantidad de ganchos), no se sabe cuál movió el número: avisar y anotar qué cambió.
- Los números de historias vencidas dejan de leerse por la API; en la app quedan por un tiempo limitado.
