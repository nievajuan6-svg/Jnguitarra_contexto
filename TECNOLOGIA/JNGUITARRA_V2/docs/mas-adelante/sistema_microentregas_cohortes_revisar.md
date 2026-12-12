> **PARA MÁS ADELANTE el 18/10/2026:** idea para revisar más adelante, sin fecha. Pendientes vigentes: `docs/pendientes.md`.

# Sistema semanal de microentregas para cohortes

## Objetivo

Crear un sistema de aprendizaje para cursos en vivo que reduzca la fricción para el alumno y permita escalar el seguimiento del profesor.

La idea central es que el alumno no tenga que navegar constantemente una plataforma educativa. WhatsApp funciona como interfaz principal, mientras que la plataforma propia funciona como cerebro administrativo.

## Ciclo semanal

**CLASE → MISIÓN → PRÁCTICA → MICROENTREGA → FEEDBACK → SIGUIENTE CLASE**

### 1. Clase en vivo

Al finalizar la clase se define **una única misión principal** para la semana.

La misión debe ser concreta, pequeña y observable.

Ejemplo:

> 🎸 MISIÓN 03 — La canción del Jangadero
>
> Objetivo: poder tocar Dangadero con triadas en las ultimas 3 cuerdas.
>
> Material de apoyo mínimo: 1 hoja + video corto que se vea en el panel usuario.
>
> Misión: practicar 5–10 minutos y enviar un video de hasta 30 segundos a Google drive mediante un link sencillo.
>
> No se busca perfección; se busca observar el proceso.

### 2. WhatsApp

Después de la clase se envía un mensaje simple:

> Terminamos la clase. Ya está disponible tu misión de esta semana.
>
> 👉 VER MISIÓN

El enlace puede llevar a la misión dentro de la plataforma, pero el alumno no debería estar obligado a recorrer la plataforma para cumplir.

### 3. Durante la semana

El sistema puede enviar recordatorios suaves.

- **Lunes:** misión disponible.
- **Miércoles:** recordatorio si todavía no entregó.
- **Jueves:** segundo recordatorio opcional.
- **Viernes:** cierre o marcado como pendiente.

Los mensajes deben evitar la sensación de obligación o persecución.

### 4. Microentrega

La entrega puede ser:

- video breve;
- audio;
- foto;
- respuesta;
- pequeño cuestionario;
- reflexión sobre una dificultad.

No todas las misiones tienen que requerir un video.

### 5. Feedback del profesor

El profesor revisa principalmente las entregas que requieren intervención humana.

Ejemplo:

> Muy bien el pulso. En el segundo compás el bajo se adelanta un poco. Probalo nuevamente y mandame solamente esos dos compases.

El objetivo es cerrar el ciclo:

**misión → entrega → feedback → nueva tentativa**

### 6. Panel del profesor

La plataforma debería mostrar solamente lo que requiere atención.

| Alumno | Misión | Estado |
|---|---|---|
| Carlos | 03 | 🟢 Revisada |
| Marta | 03 | 🟡 Entregó |
| Luis | 03 | 🔴 Sin entregar |
| Ana | 03 | 🟢 Revisada |

El profesor no debería tener que recordar quién hizo qué. El sistema debe convertir esa información en una lista de acciones.

### 7. Siguiente clase

Antes de la siguiente clase, el profesor puede observar patrones:

- quién entregó;
- quién no;
- qué ejercicios generaron dificultades;
- qué errores se repitieron;
- qué alumnos necesitan atención.

La siguiente clase comienza conectando con la misión anterior.

Ejemplo:

> Varios tuvieron dificultades con el segundo compás del bordoneo. Vamos a trabajar eso primero.

## Escalabilidad

El sistema debería permitir varias cohortes simultáneamente.

La plataforma administra:

**Cohorte → semana → misión → entregas → feedback → progreso**

El profesor interviene principalmente en las excepciones y en el feedback pedagógico.

## Principio de diseño

No construir otro Skool.

Construir solamente lo necesario para resolver el cuello de botella:

> **WhatsApp = interfaz del alumno**
>
> **Plataforma = cerebro administrativo**
>
> **Automatización = recordatorios y seguimiento**
>
> **Profesor = feedback pedagógico**

## MVP inicial

Antes de automatizar todo, probar manualmente el sistema con una cohorte pequeña durante 2 semanas.

Medir:

- porcentaje que realiza la misión;
- porcentaje que entrega;
- tiempo que tarda cada alumno;
- cantidad de recordatorios necesarios;
- cantidad de videos que requieren feedback;
- porcentaje que repite después del feedback;
- continuidad hacia la siguiente misión.

El objetivo del MVP es descubrir qué parte realmente necesita automatización antes de programarla.
