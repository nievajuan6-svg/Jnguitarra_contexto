# Plan de Ejecución e Instrucciones para Claude: Sistema de Marketing y Conversión de Infoproductos

Este documento sirve como hoja de ruta técnica y como archivo de contexto (*prompting*) para interactuar con modelos de IA (Claude Code, Claude 3.5 Sonnet o GPT-4o) durante el desarrollo y la implementación del sistema de marketing.

---

## 1. Contexto del Proyecto y Arquitectura Comercial

* **Perfil del Creador:** Educador musical con validación previa de mercado (3 cohortes vendidas), infraestructura propia con métricas e integración de email marketing, y audiencia en crecimiento (Instagram +10k, Facebook +8k, YouTube).
* **Objetivo:** Automatizar la captación, cualificación y conversión de prospectos para pasar de la venta manual por mensajes directos a un sistema escalable (*evergreen* + cohortes).
* **Pila Tecnológica Deseada:**
  * **Frontend / Captación:** Instagram / Facebook Meta API + ManyChat / Webhooks.
  * **Orquestación:** Make (Integromat) o scripts personalizados en Node.js/Python con la API de Anthropic.
  * **Plataforma Propietaria:** Sistema propio con gestión de listas, pasarela de pago y hosting de contenido.
  * **Modelos de IA:** Anthropic API (Claude 3.5 Sonnet para procesamiento de conversaciones e intenciones).

---

## 2. Definición de la Escalera de Valor

Reorganización de los contenidos actuales para optimizar la conversión según el nivel de conciencia del estudiante:

```
                  ┌─────────────────────────────────────────┐
                  │          COHORTE / COMUNIDAD            │
                  │   (Alto Valor / Acompañamiento Vivo)    │
                  └────────────────────▲────────────────────┘
                                       │
                  ┌────────────────────┴────────────────────┐
                  │         CURSO CORE EVERGREEN            │
                  │   (Precio Medio / Acceso Asincrónico)   │
                  └────────────────────▲────────────────────┘
                                       │
                  ┌────────────────────┴────────────────────┐
                  │    TRIPWIRE / MICRO-CURSO GRATUITO      │
                  │ (Bajo Costo / Captación de Datos-Leads) │
                  └─────────────────────────────────────────┘
```

1. **Nivel 1 (Lead Magnet / Tripwire):** Modulo corto, directo y práctico extraído del material de armonía (ej: "Resolución de progresiones complejas en 15 minutos").
2. **Nivel 2 (Curso Core Evergreen):** Curso de Armonía Completo estructurado en lecciones atómicas (5-10 minutos por video).
3. **Nivel 3 (Cohorte / Mentoría):** Programa en vivo con revisiones de ejercicios y acompañamiento para un cupo limitado de alumnos.

---

## 3. Instrucciones Paso a Paso para Claude (Prompts de Trabajo)

Copia y pega las siguientes instrucciones en Claude Code o la interfaz de Claude según el módulo que estés construyendo en tu repositorio.

---

### MÓDULO 1: Reestructuración y Atomización del Curso

```text
PROMPT PARA CLAUDE:
Actúa como un Diseñador Instruccional Senior para cursos de música en línea. 
Tengo grabado el 50% de un curso extenso de Armonía Musical y necesito reestructurarlo para aumentar la tasa de finalización y facilitar la venta.

Instrucciones:
1. Analiza el temario que te proporcionaré a continuación.
2. Divide los conceptos extensos en lecciones atómicas que no superen los 7 a 10 minutos de explicación.
3. Asigna a cada lección:
   - Un título orientado a la acción o beneficio directo.
   - La idea central a explicar en los primeros 60 segundos.
   - Un ejercicio práctico o tarea de 5 minutos para el alumno.
4. Diseña a partir de este temario 1 recurso de entrada gratuito (Lead Magnet) que resuelva un problema técnico específico y urgente de un estudiante de armonía.

[INSERTAR AQUÍ EL TEMARIO O LA TRANSCRIPCIÓN DEL CURSO]
```

---

### MÓDULO 2: Sistema Conversacional de Ventas (Instagram DM / Webhooks)

```text
PROMPT PARA CLAUDE:
Actúa como un Desarrollador Backend experto en Integraciones con APIs y LLMs.
Necesito diseñar la lógica para un webhook que procesará mensajes privados entrantes de Instagram enviados a través de Make (Integromat) o un servidor Node.js/Python.

Requerimientos del sistema:
1. El script debe recibir el texto del mensaje enviado por el usuario.
2. Debe evaluar la intención del usuario usando la API de Claude mediante una llamada estructurada en JSON.
3. Clasifica la intención en una de estas categorías:
   - "LEAD_INTEREST": Pregunta sobre un curso, precio o temario.
   - "OBJECTION_PRICE": Indica que es muy caro o busca descuentos.
   - "TECHNICAL_QUESTION": Pregunta específica sobre teoría o armonía.
   - "OTHER": Saludos o mensajes fuera de contexto.
4. Genera una respuesta corta (máximo 280 caracteres), empática, con tono de educador musical profesional pero cercano, incluyendo un llamado a la acción (CTA) con enlace a la página de pago correspondiente.
5. Devuelve la respuesta en formato JSON limpio con los campos: { "intent": string, "response_text": string, "next_action": string }.

Genera la función en [Python/Node.js] utilizando la SDK oficial de @anthropic-ai/sdk.
```

---

### MÓDULO 3: Copywriting para la Secuencia de Emails Evergreen

```text
PROMPT PARA CLAUDE:
Actúa como un Copywriter especializado en infoproductos educativos. 
Necesito escribir una secuencia automatizada de 5 correos electrónicos para nutrir y convertir a prospectos que descargaron el micro-curso gratuito de Armonía y aún no han comprado el Curso Core Evergreen.

Estructura de la secuencia:
- Email 1 (Inmediato): Entrega del recurso + historia personal breve sobre el error más común al estudiar armonía.
- Email 2 (Día 1): Demostración práctica de un concepto clave (Valor puro, sin venta explícita).
- Email 3 (Día 2): Derribar objeción: "No tengo suficiente tiempo" o "La armonía es muy teórica y poco práctica".
- Email 4 (Día 3): Caso de estudio o transformación de un estudiante previo de las cohortes.
- Email 5 (Día 4): Oferta directa al Curso Core Evergreen con sentido de urgencia o bonificación especial por tiempo limitado.

Reglas de estilo:
- Tono directo, conversacional y personal.
- Evita el lenguaje corporativo o agresivamente publicitario.
- Párrafos cortos y legibles desde dispositivos móviles.
- Incluye 2 opciones de asunto (Subject Line) con alta tasa de apertura para cada email.
```

---

### MÓDULO 4: Generador de Variaciones de Anuncios (Meta Ads)

```text
PROMPT PARA CLAUDE:
Actúa como Especialista en Trafico Pago (Media Buyer) y Copywriter para Meta Ads.
Necesito generar variaciones de texto publicitario para promocionar el curso de armonía a una audiencia de músicos intermedios que ya siguen mi cuenta de Instagram/Facebook (Tráfico Calificado/Retargeting).

Genera 3 ángulos publicitarios distintos:
1. Ángulo por Frustración / Punto de Dolor: Sentirse estancado al componer o improvisar por falta de bases teóricas.
2. Ángulo por Eficiencia / Velocidad: Aprender la lógica de la armonía sin perder años estudiando teoría aburrida.
3. Ángulo de Demostración Social: Enfocado en los resultados obtenidos por alumnos en las cohortes anteriores.

Para cada ángulo proporciona:
- 3 opciones de Gancho (Hook) inicial.
- Cuerpo del anuncio (Cuerpo principal, máximo 150 palabras).
- Llamado a la acción (CTA).
- Indicación del formato de video/imagen recomendado para acompañar el texto.
```

---

## 4. Hoja de Ruta de Implementación (Roadmap)

```
SEMANA 1: Estructura del Producto
├── Ejecutar Módulo 1 en Claude para segmentar el curso de armonía.
└── Configurar la infraestructura del Lead Magnet en la plataforma propia.

SEMANA 2: Flujo Conversacional
├── Configurar Make / Zapier para captura de eventos en Meta API.
├── Integrar el prompt del Módulo 2 con la API de Anthropic.
└── Probar el bot de cualificación con mensajes de prueba.

SEMANA 3: Email Marketing
├── Generar los correos usando el Módulo 3.
├── Subir la secuencia a la plataforma de email marketing.
└── Configurar los gatillos (triggers) de envío automático.

SEMANA 4: Tráfico y Optimización
├── Crear los anuncios basados en el Módulo 4.
├── Encender campañas de retargeting con presupuesto bajo en Meta Ads.
└── Analizar métricas de conversión y ajustar mensajes.
```