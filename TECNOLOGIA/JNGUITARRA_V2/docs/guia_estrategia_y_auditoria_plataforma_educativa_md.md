# Guía Integral de Estrategia, Negocio y Auditoría de Código (EdTech 2027)
> **Propósito:** Documento de contexto estratégico y prompt ejecutable para que **Claude Code** (o cualquier agente de IA con acceso al código fuente) audite, evalúe y determine los desarrollos faltantes en la plataforma.

---

## PARTE 1: La Estrategia de Negocio y Modelo de Monetización

### 1. Diagnóstico del Mercado Digital
- **La saturación del contenido:** El mercado ya no paga solo por información en video pregrabado (abunda de forma gratuita).
- **El verdadero valor:** Los usuarios pagan por **claridad, estructura, contexto, dirección y acompañamiento experto**.
- **La solución de bajo costo:** Pasar de intentar vender en frío cursos/cohortes caras (ej: $200 USD) a un modelo de membresía o programa de acompañamiento directo de bajo costo (**$20 USD/mes**) que genera caja constante y comunidad activa, actuando como incubadora para futuros productos de mayor valor.

### 2. El Embudo de Conversión de Fricción Mínima (El Flujo Ideal)
```
[ Redes Sociales (Instagram) ]
       │
       ▼ (Automatización por DM / Comentarios en Reels)
[ Captación de Lead (Mail) ]
       │
       ▼ (Acceso con Fecha de Caducidad / Reto de 72h - 5 días)
[ Curso Gratis Corto dentro de la Web (Tríadas / Chacarera) ]
       │
       ├─► Etiquetas de nivel por video (Principiante / Intermedio).
       ├─► Reto express: Subir un video cortísimo a la comunidad.
       ▼
[ Comunidad Activa en la Plataforma ]
       │
       ▼ (Cierre natural + CTA sutil en la interfaz)
[ Oferta de Acompañamiento en Vivo + Q&A + Comunidad ($20 USD) ]
       │
       ▼ (Alumnos fidelizados)
[ Escalera de Valor: Cohorte Premium o Mentoría ($200 USD) ]
```

### 3. Rutina Semanal Sugerida (Solopreneur / Creador Solo)
- **Lunes (Producción en Lote):** Guionado y grabación de Reels/Shorts + configuración de automatizaciones de respuesta por DM.
- **Martes (Docencia y Feedback):** Revisión de entregables de alumnos en la comunidad y sesión de Q&A en vivo.
- **Miércoles (Ventas y Conversión):** Redacción de emails a la lista y atención a mensajes directos (DMs) calificados.
- **Jueves (Producto y Materiales):** Actualización de lecciones, PDFs, tablaturas y material de apoyo.
- **Viernes (Métricas y Retención):** Análisis de conversión web/pagos, interacción de cierre en la comunidad y desconexión.

---

## PARTE 2: Prompt de Auditoría para Claude Code

> **Instrucciones para Claude Code:** 
> Actúa como un Arquitecto de Software Full-Stack, UX/UI Designer senior y Estratega de Producto EdTech. Analiza la base de código, la base de datos y la arquitectura de esta aplicación para verificar si cumple con las reglas estratégicas descritas a continuación y genera una lista de los desarrollos pendientes requeridos para completarlas.

### Checklist de Evaluación del Código

#### A. Acceso, Expiración y Fricción (Funnel Integrado)
- [ ] **Muro de Login Progresivo / Freemium:** ¿La plataforma permite ver lecciones de prueba y solicitar el registro/login para continuar viendo el resto del curso gratis?
- [ ] **Acceso Temporal / Expiración de Cursos:** ¿Existe lógica en backend/DB para otorgar acceso temporal (ej: 72 horas o 5 días desde la inscripción) a un curso gratuito o minicurso, y redirigir a la oferta de pago una vez caducado?
- [ ] **Etiquetado de Nivel:** ¿Los videos/lecciones soportan metadatos visuales como etiquetas de nivel (Principiante, Intermedio, Avanzado)?
- [ ] **Integración de Pasarelas de Pago:** ¿Están implementadas correctamente las integraciones con **Mercado Pago** para cobros únicos o recurrentes (suscripciones de $20 USD)?

#### B. Comunidad, Gamificación y Carga de Archivos (Efecto Red)
- [ ] **Subida y Visualización de Video/Audio:** ¿Los alumnos tienen la capacidad de subir, adjuntar o incrustar videos (vía YouTube, Loom, o carga directa) dentro de la comunidad para recibir correcciones?
- [ ] **Módulos de Retos / Desafíos:** ¿La base de datos y la interfaz cuentan con una sección de "Desafíos / Juegos / Retos" dentro de la comunidad donde se agrupen los entregables de los usuarios?
- [ ] **Feed Social e Interacción:** ¿Existen funcionalidades de comentarios, reacciones/likes, hilos de discusión y notificaciones (in-app, email) para fomentar el acompañamiento y respuestas del profesor?

#### C. Cohortes y Acompañamiento en Vivo (Híbrido)
- [ ] **Estructura de Cohortes / Fechas:** ¿El modelo de datos soporta la creación de Cohortes asociadas a cursos (fechas de inicio/fin, cupos, inscripciones por grupo)?
- [ ] **Integración de Eventos / Q&A en Vivo:** ¿Existe un módulo o panel para publicar los enlaces/fechas de las sesiones en vivo de Preguntas y Respuestas (Q&A) semanales/quincenales para la membresía o cohorte?

#### D. Interfaz y Experiencia de Usuario (UX/UI no intrusiva)
- [ ] **Call-To-Action (CTA) Contextual:** ¿El reproductor de video o la barra lateral (*sidebar*) incluye tarjetas/banners elegantes no intrusivos que inviten a sumarse a la membresía de $20 USD sin interrumpir la clase?
- [ ] **Dashboard del Estudiante:** ¿El usuario dispone de una vista clara de su progreso, tiempo restante del curso gratis, próximos eventos en vivo y sus participaciones en la comunidad?

---

## PARTE 3: Formato del Informe de Auditoría Esperado

Tras auditar la base de código, **Claude Code debe entregar el siguiente reporte estructurado**:

### 1. Estado de Cumplimiento Actual (Puntaje 1 al 10)
- Diagnóstico general de la plataforma frente a los requisitos.

### 2. Módulos Cumplidos (Lo que ya está listo)
- Detalle de la funcionalidad y componentes existentes que cumplen con la estrategia.

### 3. Gap Analysis: Lo que FALTA por Desarrollar
- Brechas identificadas divididas en:
  - **Base de Datos / Backend:** (Ej: tablas de expiración de accesos, soporte de suscripciones, almacenamiento de entregas de video).
  - **Frontend / UX:** (Ej: banners laterales de conversión, tarjetas de nivel en videos, interfaz de retos en la comunidad).
  - **Automatizaciones / Integraciones:** (Ej: webhooks de Mercado Pago, emails de bienvenida/expiración).

### 4. Roadmap de Desarrollo Priorizado (Plan de Acción Paso a Paso)
- Lista ordenada de tareas de programación (*tickets*) desde la más crítica (para poder lanzar el embudo) hasta las optimizaciones secundarias.