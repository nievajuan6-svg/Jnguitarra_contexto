---
name: revisar-seguridad
description: Revisa la seguridad de una app o herramienta del repo APPS contra OWASP Top 10:2025 y estandares/checklist-profesional.md (sección 5.2). Usar antes de pasar a Beta o Producción, o en la revisión trimestral. Con perfil interno aplica solo lo esencial. Genera un informe con evidencia; no corrige.
---

# Revisar seguridad

## Entradas
- Carpeta de la app y etapa objetivo (Beta, Producción, Mantenimiento).

## Pasos
1. Leer `ESTADO.md` (perfil: pública o interna) y `estandares/checklist-profesional.md` §5.2.
2. **Siempre (también interno):** buscar secretos en el árbol y en el historial reciente de Git (`.env`, claves, tokens); comprobar que `.env*` está en `.gitignore`; en servidores locales, comprobar que las rutas de archivos no permiten salir de su carpeta (`..`) y que escuchan solo en `127.0.0.1`.
3. **Perfil pública:** auditoría de dependencias del gestor que use (`npm audit` u otro) y registrar la salida; control de acceso en el servidor; autenticación; validación de entradas; manejo de errores y logs.
4. Asignar a cada punto ✅ ❌ ⚠️ ❔ ➖ con evidencia (archivo y línea o salida del comando) y severidad (Crítico, Alto, Medio, Bajo).
5. Informe en `docs/revisiones/AAAA-MM-DD_<app>_seguridad.md` con `estandares/plantillas/informe-revision.md`.

## Reglas
- No modificar archivos del proyecto: solo crear el informe. Proponer correcciones y esperar aprobación.
- No afirmar lo que no se comprobó; si requiere un panel externo (hosting, base de datos), marcar «no verificable» y pedir la evidencia.
- Perfil interno: las secciones que no corresponden van como «➖ no aplica», no se omiten.
- Terminar con los hallazgos críticos y altos en pocas líneas.
