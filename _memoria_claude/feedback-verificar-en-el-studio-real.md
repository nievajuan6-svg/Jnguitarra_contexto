---
name: feedback-verificar-en-el-studio-real
description: Remotion/EDITOR_IA: probar en el Studio real con Chrome, no solo con imágenes fijas; lo que Juan ve mal casi siempre es real (19/11/2026)
metadata:
  type: feedback
---

Cuando Juan dice que algo «está roto» en el Studio de Remotion, **reproducirlo en el Studio real** (abrir `localhost:3000` con las herramientas de Chrome, saltar al minuto, mirar el DOM) antes de proponer arreglos. Las imágenes fijas (`remotion still`) pueden verse bien y el Studio mal.

**Why:** el 19/11 el «2:46 roto» no era el ritmo de la animación sino ids de máscara SVG repetidos (el Studio monta la nube dos veces): tardé varias vueltas por mirar solo stills y cambiar lo que Juan no pidió. Juan: «lo que estaba roto no era la animación, volvé a como estaba antes».
**How to apply:** (1) arreglar solo lo que describe; (2) ids únicos con `useId()` en SVG con máscaras; (3) si algo es lento en su PC (sin placa de video), unir videos en un solo mp4 liviano y evitar filtros pesados por cuadro (feTurbulence → imagen horneada). Ver [[feedback-subtitulos-remotion]] y [[proyecto-video-libro]].
