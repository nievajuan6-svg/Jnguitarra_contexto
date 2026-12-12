---
name: revisar-rendimiento
description: Revisa el rendimiento de una app pública del repo APPS según estandares/checklist-profesional.md §5.5 (peso de archivos, imágenes, carga, Core Web Vitals contra los umbrales vigentes). Usar antes de Beta o Producción. No corrige.
---

# Revisar rendimiento

## Entradas
- Carpeta de la app y, si se puede, su dirección local (`INICIAR_APPS.bat` → `http://localhost:4200/...`).

## Pasos
1. Leer `ESTADO.md`; perfil interna → «➖ no aplica» y terminar.
2. Medir lo que se pueda con comandos: tamaño de cada archivo servido (JS, CSS, imágenes, audio), imágenes sin optimizar (formato, dimensiones), scripts bloqueantes, carga diferida de lo pesado.
3. Si hay navegador disponible, correr Lighthouse o medir tiempos de carga y guardar la salida como evidencia.
4. Core Web Vitals: **consultar los umbrales vigentes en https://web.dev/vitals/ en el momento** (no asumirlos) y comparar.
5. Informe en `docs/revisiones/AAAA-MM-DD_<app>_rendimiento.md` con tabla de tamaños y mediciones.

## Reglas
- No modificar la app. Distinguir lo medido de lo estimado. Lo que no se pudo medir: «no verificable» y por qué.
