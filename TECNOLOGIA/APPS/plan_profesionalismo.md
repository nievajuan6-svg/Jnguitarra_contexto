# Plan de profesionalismo — Proyecto APPS

> Documento vivo. Vive en la raíz del repositorio `APPS` y se edita junto con Claude Code en VS Code.
> Última actualización: 2026-10-12
> Estado: **borrador v0.1**: la Fase 0 (inventario) todavía no se hizo, así que nada de lo que hay en las carpetas está evaluado.

---

## 1. Propósito

Pasar de "armar apps que andan" a **desarrollar apps que funcionan bien de forma sostenida**, con un proceso ordenado, sin presión y con tiempo para hacerlo bien.

Este plan no es una lista de deadlines. Es un marco para decidir **qué se hace, en qué orden y qué significa "terminado"**, y para tener un sistema de revisiones repetible en lugar de depender de la memoria o del ánimo del día.

## 2. Principios de trabajo

1. **Calidad antes que cantidad.** Mejor una app chica y sólida que cinco a medias.
2. **Una app activa a la vez** (máximo dos). El resto queda en estado "idea" o "pausada" sin culpa.
3. **Sin fechas de entrega impuestas por mí mismo.** Se usan *fechas de revisión* (cuándo miro cómo va), no fechas límite.
4. **Todo cambio pasa por Git.** Nada de "después lo subo".
5. **Una app no pasa de etapa si no cumple los criterios de la etapa** (ver sección 6).
6. **Las decisiones se dejan escritas** (ADR), para no rehacer discusiones conmigo mismo.
7. **Lo que no se puede verificar, no se afirma.** Los informes de revisión distinguen "verificado", "no verificado" y "no aplica".

## 3. Estructura propuesta del repositorio

> Es una propuesta **aditiva**: no mueve ni renombra las carpetas de ideas existentes. Lo que ya está en `APPS` se conserva como está hasta que la Fase 0 decida qué hacer con cada una.

```
APPS/
├── plan_profesionalismo.md        ← este documento
├── CLAUDE.md                      ← instrucciones permanentes para Claude Code (sección 8)
├── README.md                      ← qué es este repo y cómo moverse
├── INVENTARIO.md                  ← tabla de todas las apps/ideas y su estado (Fase 0)
├── .claude/
│   └── skills/                    ← sistema de revisiones (sección 7)
│       ├── triage-idea/
│       ├── revisar-seguridad/
│       ├── revisar-accesibilidad/
│       ├── revisar-rendimiento/
│       ├── revisar-datos-y-privacidad/
│       ├── revisar-pwa/
│       └── revisar-listo-para-produccion/
├── estandares/                    ← criterios que usan las revisiones
│   ├── checklist-profesional.md
│   ├── definicion-de-terminado.md
│   └── plantillas/
│       ├── ESTADO.md              ← una por app
│       ├── ADR.md                 ← registro de decisiones
│       └── informe-revision.md
├── docs/
│   ├── decisiones/                ← ADRs (una por decisión)
│   └── revisiones/                ← informes generados por las skills
└── <carpetas de ideas existentes>/  ← sin tocar hasta la Fase 0
    └── ESTADO.md                  ← se agrega una por cada app
```

**Decisión pendiente D1:** ¿monorepo (todas las apps dentro de `APPS`) o repo propio por app cuando una pase a desarrollo real? Recomendación inicial: **`APPS` queda como repo de ideas, planificación y estándares; cada app que pase a "Prototipo" se mueve a su propio repo.** Así cada app tiene su historial, su despliegue y sus secretos aislados. Se decide en la Fase 1.

## 4. Fases del plan

El orden importa; los tiempos no. Cada fase termina cuando se cumplen sus criterios de salida, no cuando se acaba una fecha.

### Fase 0 — Inventario y triage de lo que ya existe
**Objetivo:** saber exactamente qué hay antes de planificar nada más.

- [ ] Claude Code recorre las carpetas de `APPS` y arma `INVENTARIO.md` con: nombre, qué es (según lo que haya escrito en la carpeta), qué archivos tiene, y qué estado aparente tiene (idea / boceto / prototipo funcional).
- [ ] Para cada app se crea un `ESTADO.md` con la plantilla (sección 9.1), **marcando como "sin verificar" todo lo que no se pueda confirmar leyendo los archivos**.
- [ ] Juan revisa el inventario y completa lo que Claude no puede saber (para quién es, si hay alguien esperándola, si cobra, si guarda datos de personas).
- [ ] Se aplica la skill `triage-idea` a cada una y se decide: **Avanzar / Pausar / Descartar / Fusionar**.
- [ ] Se elige **una** app piloto para la Fase 3.

**Criterio de salida:** `INVENTARIO.md` completo, todas las apps con `ESTADO.md`, una app piloto elegida.

### Fase 1 — Fundamentos del repo
**Objetivo:** que el repo sea un lugar profesional donde trabajar.

- [ ] Git con remoto (GitHub o similar) y `.gitignore` correcto.
- [ ] `README.md` y `CLAUDE.md` escritos (sección 8).
- [ ] Decisión D1 (monorepo vs. repo por app) tomada y registrada como ADR.
- [ ] Carpeta `estandares/` con la checklist profesional y la definición de terminado (secciones 5 y 6 de este documento como punto de partida).
- [ ] Política de secretos: nada de claves en el repo; `.env.example` por app.
- [ ] Skills de revisión creadas en `.claude/skills/` (sección 7), aunque sea en versión mínima.

**Criterio de salida:** una persona (o Claude en una sesión nueva) puede abrir el repo, leer README y CLAUDE.md, y entender cómo se trabaja.

### Fase 2 — Estándares mínimos y plantilla de app
**Objetivo:** que arrancar una app nueva no empiece de cero cada vez.

- [ ] Definir el **stack base** para apps nuevas (D2, ver abajo) y registrarlo como ADR.
- [ ] Armar una **plantilla de proyecto** con: linter, formateador, TypeScript (si se decide), estructura de carpetas, un test de ejemplo, CI mínimo y `.env.example`.
- [ ] Documentar cómo se despliega (staging y producción) en un `DESPLIEGUE.md`.

**Decisión pendiente D2:** stack base. Se decide **a partir de lo que ya usa Juan en sus apps actuales** (la Fase 0 lo va a relevar), no desde cero.

**Criterio de salida:** se puede crear una app nueva desde la plantilla y que pase las revisiones básicas desde el día uno.

### Fase 3 — App piloto de punta a punta
**Objetivo:** probar el proceso completo con **una** app real.

- [ ] La app piloto recorre las etapas de la sección 6 (Idea → Diseño → Prototipo → Beta → Producción).
- [ ] En cada puerta se corren las skills de revisión que correspondan y se guardan los informes en `docs/revisiones/`.
- [ ] Al final se hace una **retrospectiva**: qué costó, qué sobró, qué ajustar en el proceso.

**Criterio de salida:** una app en producción (o en beta cerrada) que pasó todas las puertas, más un proceso ajustado por la experiencia real.

### Fase 4 — Ritmo sostenible
**Objetivo:** que esto funcione en el tiempo sin agotar a nadie.

- [ ] Definir bloques de trabajo recurrentes y realistas (ver sección 10).
- [ ] Revisión mensual del `INVENTARIO.md`.
- [ ] Revisión trimestral de dependencias y seguridad de las apps en producción.

## 5. Checklist profesional por app

Es la base que las skills de revisión usan para evaluar. Se divide por áreas. **Ninguna casilla se marca sin evidencia** (un archivo, un resultado de comando, una captura).

### 5.1 Código y proyecto
- [ ] Repositorio en Git con remoto; commits con mensajes claros.
- [ ] README con: qué hace, cómo instalar, cómo correr, variables de entorno.
- [ ] Linter y formateador configurados y sin errores.
- [ ] Tipado (TypeScript) o equivalente, si el stack lo permite.
- [ ] Tests para la lógica crítica (login, cobros, acceso a contenido pago, cálculos importantes).
- [ ] CI que corre linter, tipos y tests en cada cambio.

### 5.2 Seguridad (referencia: OWASP Top 10:2025)
- [ ] **Control de acceso** verificado en el servidor, no solo ocultando botones en el frontend. *(A01, sigue primero en la lista 2025)*
- [ ] **Configuración segura**: sin credenciales por defecto, sin modo debug en producción, cabeceras de seguridad. *(A02)*
- [ ] **Cadena de suministro**: dependencias auditadas, lockfile versionado, sin paquetes innecesarios. *(A03, categoría nueva en 2025)*
- [ ] **Criptografía**: HTTPS en todo, contraseñas nunca guardadas en claro. *(A04)*
- [ ] **Inyección**: entradas validadas en el servidor y consultas parametrizadas. *(A05)*
- [ ] **Diseño inseguro**: se pensó qué puede salir mal antes de construir. *(A06)*
- [ ] **Autenticación**: proveedor probado, no autenticación hecha a mano. *(A07)*
- [ ] **Integridad** de software y datos: despliegues desde fuentes confiables. *(A08)*
- [ ] **Registro y alertas**: hay logs útiles y alguien se entera si algo falla. *(A09)*
- [ ] **Manejo de errores**: los fallos no filtran información interna ni dejan la app en estado inconsistente. *(A10, categoría nueva en 2025)*

### 5.3 Datos y privacidad
- [ ] Esquema de base de datos con **migraciones versionadas** en Git.
- [ ] **Backups automáticos** y **restauración probada** al menos una vez.
- [ ] Se sabe qué datos personales guarda la app y por qué.
- [ ] Política de privacidad y términos de uso publicados (si hay usuarios).
- [ ] Pagos delegados a un procesador; la app no guarda datos de tarjeta.
- [ ] Obligaciones legales relevadas con un profesional (ley argentina de datos personales y, si hay usuarios en Europa, RGPD). *Nota: no verificado en este documento; requiere validación profesional.*

### 5.4 Accesibilidad (referencia: WCAG 2.2, nivel AA)
- [ ] HTML semántico y estructura de títulos coherente.
- [ ] Todo operable con teclado, con foco visible.
- [ ] Contraste suficiente.
- [ ] Formularios con etiquetas y mensajes de error claros.
- [ ] Imágenes con texto alternativo cuando aportan información.

### 5.5 Rendimiento
- [ ] Lighthouse y/o PageSpeed Insights corridos y guardados como evidencia.
- [ ] Imágenes optimizadas; carga diferida de lo pesado.
- [ ] Revisados los Core Web Vitals contra los umbrales **vigentes** en web.dev (los umbrales se consultan al momento de la revisión, no se asumen).

### 5.6 PWA (si aplica)
- [ ] Manifest completo e íconos.
- [ ] Service worker con estrategia de caché definida y estrategia de actualización de versión.
- [ ] Probada la instalación y el modo sin conexión en Android e iOS **reales**.

### 5.7 Operación
- [ ] Entornos separados: local, staging y producción.
- [ ] Plan de reversión documentado (cómo volver a la versión anterior).
- [ ] Seguimiento de errores y monitoreo de disponibilidad activos.
- [ ] `DESPLIEGUE.md` y "qué hago si se cae" escritos.
- [ ] Inventario de servicios y cuentas asociados (hosting, dominio, base, pagos, correo), con costos y renovaciones.

## 6. Puertas de calidad (etapas de una app)

Cada app tiene un estado en su `ESTADO.md`. Para pasar de una etapa a la siguiente tiene que superar la puerta.

| Etapa | Qué significa | Puerta para pasar a la siguiente |
|---|---|---|
| **Idea** | Un concepto en una carpeta | `triage-idea` aplicado: problema claro, para quién es, decisión Avanzar |
| **Diseño** | Se define qué hace y cómo, sin código | Alcance mínimo escrito, datos que maneja identificados, ADR del stack |
| **Prototipo** | Funciona lo central, solo para uso propio o pruebas | Repo propio, README, linter, `.env.example`, sin secretos en el repo |
| **Beta** | Lo usan unas pocas personas conocidas | Revisión de seguridad, datos y accesibilidad sin hallazgos críticos; backups; seguimiento de errores |
| **Producción** | Lo usa gente real, posiblemente pagando | `revisar-listo-para-produccion` aprobada; plan de reversión; monitoreo; política de privacidad |
| **Mantenimiento** | En uso estable | Revisión trimestral de dependencias y seguridad |

Un estado **Pausada** o **Descartada** es legítimo y no tiene costo: se registra el motivo en el `ESTADO.md`.

## 7. Sistema de revisiones con Claude Code (skills)

### 7.1 Cómo funciona

Claude Code permite definir *skills*: carpetas con un archivo `SKILL.md` que describe cuándo usarla y qué pasos seguir. Se guardan en `.claude/skills/<nombre>/SKILL.md` dentro del repo, así que se versionan con Git y cualquier sesión de Claude Code en este repo las tiene disponibles.

Cada skill de revisión sigue la **misma lógica**:

1. Lee `ESTADO.md` de la app y los criterios de `estandares/checklist-profesional.md`.
2. Inspecciona los archivos reales del proyecto y, cuando se puede, **corre comandos** (linter, tests, `npm audit`, build) en lugar de suponer.
3. Para cada punto de la checklist registra un resultado: ✅ Verificado / ❌ Falla / ⚠️ Riesgo / ❔ No verificable con lo que hay / ➖ No aplica, **siempre con la evidencia** (archivo y línea, o salida del comando).
4. Clasifica los hallazgos por severidad: **Crítico** (bloquea la etapa), **Alto**, **Medio**, **Bajo**.
5. Escribe un informe en `docs/revisiones/AAAA-MM-DD_<app>_<tipo>.md` con la plantilla de la sección 9.3.
6. **No corrige nada por su cuenta.** Propone correcciones y espera aprobación. Revisar y modificar son pasos separados.

Regla central de todas las skills: **no inventar**. Si algo no se puede comprobar, se informa "no verificable" y se explica qué haría falta para comprobarlo.

### 7.2 Skills propuestas

| Skill | Cuándo se usa | Qué revisa | Evidencia típica |
|---|---|---|---|
| `triage-idea` | Fase 0 y cada idea nueva | Problema, destinatario, alcance mínimo, riesgos, esfuerzo estimado, datos sensibles | Lectura de la carpeta de la idea |
| `revisar-seguridad` | Puerta Beta y Producción, y trimestral | Sección 5.2 (OWASP 2025), secretos en el repo, dependencias, políticas de acceso | `npm audit`, búsqueda de secretos, lectura de reglas de acceso |
| `revisar-accesibilidad` | Puerta Beta y Producción | Sección 5.4 (WCAG 2.2 AA) | Lectura de HTML/componentes; Lighthouse; revisión manual indicada a Juan |
| `revisar-rendimiento` | Puerta Beta y Producción | Sección 5.5 | Lighthouse, tamaño del build |
| `revisar-datos-y-privacidad` | Antes de Beta y ante cambios de esquema | Sección 5.3 | Migraciones, esquema, qué datos se almacenan |
| `revisar-pwa` | Apps que sean PWA | Sección 5.6 | Manifest, service worker, estrategia de caché |
| `revisar-listo-para-produccion` | Puerta final | Sección 5.7 + resumen de todas las demás | Informes previos más la checklist de operación |

### 7.3 Ejemplo de `SKILL.md` (punto de partida para `revisar-seguridad`)

```markdown
---
name: revisar-seguridad
description: Revisa la seguridad de una app del repo APPS contra OWASP Top 10:2025 y la checklist de estandares/. Usar antes de pasar una app a Beta o Producción, o en la revisión trimestral. No corrige nada: genera un informe con evidencia.
---

# Revisar seguridad

## Entradas
- Nombre de la app (carpeta dentro de este repo o repo propio).
- Etapa objetivo (Beta, Producción o Mantenimiento).

## Pasos
1. Leer `ESTADO.md` de la app y la sección 5.2 de `estandares/checklist-profesional.md`.
2. Buscar secretos expuestos (claves, tokens, contraseñas) en el árbol de archivos y en el historial reciente de Git.
3. Verificar que exista `.env.example` y que `.env` esté en `.gitignore`.
4. Ejecutar la auditoría de dependencias del gestor de paquetes que use el proyecto y registrar la salida.
5. Revisar cómo se controla el acceso a los datos en el servidor (no solo en el frontend).
6. Revisar autenticación, validación de entradas, manejo de errores y logs.
7. Para cada punto de la checklist, asignar: Verificado / Falla / Riesgo / No verificable / No aplica, con evidencia (archivo y línea o salida de comando).
8. Escribir el informe en `docs/revisiones/AAAA-MM-DD_<app>_seguridad.md` con la plantilla `estandares/plantillas/informe-revision.md`.

## Reglas
- No modificar archivos del proyecto revisado. Solo crear el informe.
- No afirmar nada que no se haya comprobado. Si algo requiere acceso a un panel externo (hosting, base de datos), marcarlo "No verificable" y pedirle a Juan que aporte la evidencia.
- Mostrar un resumen de hallazgos críticos al final de la respuesta.
```

Las demás skills se arman con la misma estructura, cambiando los pasos y la sección de la checklist que usan.

## 8. Contenido propuesto para `CLAUDE.md` (raíz del repo)

```markdown
# Proyecto APPS — instrucciones para Claude Code

## Qué es este repo
Colección de ideas y proyectos de aplicaciones web de Juan, con un plan de profesionalización
(ver plan_profesionalismo.md) y un sistema de revisiones por skills (ver .claude/skills/).

## Cómo trabajar acá
- Antes de proponer cambios, leer plan_profesionalismo.md y el ESTADO.md de la app en cuestión.
- No mover, renombrar ni borrar carpetas de ideas sin aprobación explícita.
- No inventar información sobre el estado de una app: si no se puede verificar leyendo archivos o corriendo comandos, decirlo.
- No escribir secretos en archivos; usar variables de entorno y .env.example.
- Las revisiones generan informes en docs/revisiones/ y no modifican el código revisado.
- Las decisiones de arquitectura se registran en docs/decisiones/ usando la plantilla de ADR.
- Una app activa a la vez (máximo dos). Respetar el estado declarado en cada ESTADO.md.

## Estilo de colaboración
- Explicaciones precisas y con detalle; no hace falta ser breve.
- Trato entre pares profesionales; sin felicitaciones ni halagos.
- Cuando haya una decisión concreta que tomar, plantearla con alternativas y su justificación.
```

## 9. Plantillas

### 9.1 `ESTADO.md` (una por app)

```markdown
# <Nombre de la app>

- **Etapa:** Idea | Diseño | Prototipo | Beta | Producción | Mantenimiento | Pausada | Descartada
- **Última actualización:** AAAA-MM-DD
- **Decisión de triage:** Avanzar | Pausar | Descartar | Fusionar con <otra app>

## Qué es
(2 a 4 líneas.)

## Para quién es
(Usuario concreto. Si es solo para uso propio, decirlo.)

## Problema que resuelve
(Qué pasa hoy sin esta app.)

## Datos que maneja
- ¿Guarda datos personales? Sí / No / Sin verificar
- ¿Hay pagos? Sí / No / Sin verificar

## Stack
(Qué usa hoy. "Sin verificar" si no se confirmó.)

## Qué hay en la carpeta
(Resumen de archivos relevantes.)

## Próximo paso concreto
(Una sola cosa.)

## Fecha de próxima revisión
(Fecha tentativa, no límite.)

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
```

### 9.2 `ADR.md` (registro de decisión)

```markdown
# ADR-NNN: <título corto de la decisión>

- **Fecha:** AAAA-MM-DD
- **Estado:** Propuesta | Aceptada | Reemplazada por ADR-NNN

## Contexto
(Qué problema o necesidad hay.)

## Opciones consideradas
1. Opción A: ventajas / desventajas
2. Opción B: ventajas / desventajas
3. Opción C: ventajas / desventajas

## Decisión
(Qué se eligió.)

## Consecuencias
(Qué implica a futuro, qué se gana, qué se resigna.)
```

### 9.3 `informe-revision.md`

```markdown
# Informe de revisión: <tipo> — <app>

- **Fecha:** AAAA-MM-DD
- **Etapa objetivo:** <etapa>
- **Revisado por:** Claude Code (skill <nombre>) + validación de Juan

## Resumen
(3 a 5 líneas. Cantidad de hallazgos por severidad. ¿Se supera la puerta? Sí / No.)

## Hallazgos
| # | Severidad | Área | Descripción | Evidencia | Corrección propuesta |
|---|---|---|---|---|---|

## Checklist
| Punto | Resultado | Evidencia |
|---|---|---|
(✅ Verificado / ❌ Falla / ⚠️ Riesgo / ❔ No verificable / ➖ No aplica)

## Lo que no se pudo verificar
(Y qué haría falta para verificarlo.)

## Decisión
(¿Se aprueba la puerta? ¿Qué hay que corregir antes de revisar de nuevo?)
```

## 10. Ritmo sin presión

> A completar con Juan en la Fase 4. Principios de partida:

- **Bloques fijos y cortos mejor que maratones.** Por ejemplo, uno o dos bloques semanales para desarrollo de la app activa, y un bloque mensual para el inventario y las revisiones. *Los días y duraciones reales se deciden con la agenda de Juan, que tiene clases y cursos.*
- **Cada bloque termina dejando el siguiente paso escrito** en el `ESTADO.md`, para retomar sin esfuerzo.
- **Si un bloque se saltea, no se acumula deuda.** Se retoma en el siguiente.
- **Las revisiones son momentos separados del desarrollo**, para evaluar con la cabeza fría.

## 11. Decisiones abiertas

| ID | Decisión | Se resuelve en |
|---|---|---|
| D1 | Monorepo vs. repo por app | Fase 1 |
| D2 | Stack base para apps nuevas | Fase 2 (a partir del relevamiento de la Fase 0) |
| D3 | Plataforma de hosting y despliegue estándar | Fase 2 |
| D4 | Herramienta de seguimiento de errores y monitoreo | Fase 2 |
| D5 | Cuáles de las apps existentes avanzan | Fase 0 (triage) |
| D6 | Bloques de trabajo concretos | Fase 4 |

## 12. Primera sesión con Claude Code

Cuando se abra este repo en VS Code con Claude Code, el orden sugerido es:

1. Leer este documento.
2. Crear `README.md` y `CLAUDE.md` (sección 8) y hacer el primer commit.
3. Ejecutar la Fase 0: recorrer las carpetas de ideas y generar `INVENTARIO.md` y los `ESTADO.md`, **sin modificar ni mover nada existente**.
4. Revisar juntos el inventario, completar los datos que solo Juan conoce, y decidir el triage.
5. Crear `estandares/` y las skills de `.claude/skills/` en versión mínima.

## 13. Fuentes de referencia

Verificadas al redactar este documento:

- OWASP Top 10:2025: https://owasp.org/Top10/2025/ (edición 2025 publicada en noviembre de 2025; categorías nuevas: cadena de suministro de software y manejo de condiciones excepcionales).
- WCAG 2.2 (Recomendación del W3C desde el 5 de octubre de 2023): https://www.w3.org/TR/WCAG22/

Mencionadas desde conocimiento general y **a verificar al momento de usarlas**:

- Core Web Vitals y umbrales vigentes: https://web.dev/vitals/
- The Twelve-Factor App (gestión de configuración y entornos): https://12factor.net/
- Documentación de Claude Code sobre skills: https://docs.claude.com/ (confirmar allí el formato vigente de `SKILL.md` antes de crear las skills definitivas).
- Normativa de protección de datos aplicable (Argentina y, si corresponde, UE): consultar con un profesional.
