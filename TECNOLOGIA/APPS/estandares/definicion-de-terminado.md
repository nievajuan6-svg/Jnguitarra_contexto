# Definición de «terminado» y puertas de calidad

Cada app o herramienta tiene una etapa en su `ESTADO.md`. Para pasar a la siguiente tiene que superar su puerta. Una etapa **Pausada** o **Descartada** es legítima y no tiene costo: se anota el motivo.

| Etapa | Qué significa | Puerta para pasar a la siguiente |
|---|---|---|
| **Idea** | Un concepto en una carpeta | `triage-idea` aplicado: problema claro, para quién es, decisión Avanzar / Pausar / Descartar / Fusionar |
| **Diseño** | Se define qué hace y cómo, sin código | Alcance mínimo escrito, datos que maneja, decisiones en `docs/decisiones/` |
| **Prototipo** | Funciona lo central, uso propio | Carpeta con `CLAUDE.md` y `ESTADO.md`, cómo probar, sin secretos, en el catálogo (`catalogo.json`) |
| **Beta** | Lo usan pocas personas o ya está publicado con uso real | Tests del núcleo, revisión de datos (no se pierde trabajo), revisiones de seguridad y accesibilidad **si es pública** sin hallazgos críticos |
| **Producción** | Lo usa gente real | `revisar-listo-para-produccion` aprobada; reversión probada; monitoreo |
| **Mantenimiento** | Uso estable | Revisión trimestral de dependencias |

## Reglas que valen para todas
1. **Una cosa no pasa de etapa si no cumple su puerta.** La puerta la verifica una skill y deja un informe en `docs/revisiones/`.
2. **Lo que no se puede verificar, no se afirma.** Los informes distinguen verificado / falla / riesgo / no verificable / no aplica.
3. **Revisar y modificar son pasos separados.** Las skills proponen; no corrigen por su cuenta.
4. **Una decisión importante se escribe** (ADR) antes de olvidarla.
5. **El repo es un monorepo de módulos.** La visión de Juan es una super app integrada: cada app es un módulo que puede publicarse sola mientras tanto, y `_comun/` es el núcleo compartido. No se separan en repos propios.
6. **Cambios aditivos:** agregar sin romper lo existente; versionar los formatos (`formato_version`).

## Estado actual declarado por Juan (13/10/2026)
Varias apps ya están en **Beta**. El checklist completo lo corre el LLM con las skills; Juan revisa los informes.
