---
name: referencia-bunny-bibliotecas
description: "Videos de Bunny: la biblioteca de Armonía (765485) se guarda como bunny:765485/<id>; sin prefijo usa la principal; el cartel «no desbloqueada» engaña cuando no se arma el enlace"
metadata:
  type: reference
---

- Hay dos bibliotecas de Bunny en uso: la **principal** (clases guardadas como `bunny:<id>`: Centro, Chacarera, Zamba; variables `BUNNY_LIBRARY_ID` + `BUNNY_TOKEN_KEY`) y la de **Armonía = 765485** (`bunny:765485/<id>`; clave `BUNNY_TOKEN_KEY_765485`). Juan quiere las rutas de Armonía en su biblioteca, sin mezclar.
- Si un video subido a Armonía se guarda sin el prefijo, la web lo pide a la biblioteca principal y Bunny da **404** (pasó con el curso 53, módulo 2 de Chacarera, 12/12/2026; se arregló con un `update` en SQL Editor). Vale también para Canciones y Tutoriales.
- «Esta clase todavía no está desbloqueada» sale para cualquier clase habilitada cuyo enlace de video llega vacío (clave o `BUNNY_LIBRARY_ID` ausente, o servidor sin reiniciar tras cambiar el `.env.local`); no es un problema de acceso. Ofrecí cambiar el cartel y Juan no respondió.
- La conexión de Supabase que usa Claude es de solo lectura: los `update` los corre Juan en el SQL Editor.
