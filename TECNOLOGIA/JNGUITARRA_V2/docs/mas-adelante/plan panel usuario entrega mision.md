# Plan de Desarrollo: Sistema Automatizado de Microentregas para Cohortes

## 1. Objetivo del Sistema
Construir un módulo escalable e integrado en la plataforma propia que administre las misiones semanales de múltiples cohortes. El sistema debe mantener una fricción casi nula para el alumno (notificaciones directas y subida de archivos simple) y centralizar la revisión en un panel administrativo optimizado para el profesor.

## 2. Arquitectura de Integración
El sistema se apoya en la infraestructura actual del backend y utiliza integraciones por API para el almacenamiento y las notificaciones.

*   **Almacenamiento (Backend -> Google Drive):** Uso de la **API de Google Drive con una Service Account**. El alumno no interactúa con Google ni necesita loguearse; el backend recibe el archivo en el request y lo sube directamente a una carpeta designada en Drive.
*   **Notificaciones (Cron Jobs -> Email/WhatsApp):** Un sistema de tareas programadas (Cron) verifica las fechas de inicio de semana de cada cohorte y dispara los avisos a través del proveedor de email (ej. SendGrid, Resend) o API de WhatsApp (ej. Meta API, Twilio).

## 3. Base de Datos: Entidades Principales (Propuesta)

| Entidad | Campos Clave | Descripción |
| :--- | :--- | :--- |
| **Cohorte** | `id`, `nombre`, `fecha_inicio`, `estado` | Agrupa a los alumnos y dicta el calendario de misiones. |
| **Misión** | `id`, `titulo`, `descripcion`, `semana_num` | La tarea específica a realizar. |
| **Entrega** | `id`, `alumno_id`, `mision_id`, `drive_url`, `estado`, `fecha` | El registro de la microentrega. Estados: `Pendiente`, `Revisada`. |
| **Feedback** | `id`, `entrega_id`, `comentario`, `fecha` | La devolución del profesor sobre una entrega específica. |

## 4. Flujo de Usuario (Alumno)
1.  **Notificación:** Recibe un aviso (Email/WhatsApp) indicando que la nueva misión está disponible, con un enlace directo a su panel.
2.  **Visualización:** Ingresa al panel (donde ya consume las clases grabadas). Ve la misión activa de la semana con las instrucciones claras.
3.  **Acción (Microentrega):** Graba su video de hasta 30 segundos y presiona el botón "Subir Entrega" directamente en la plataforma.
4.  **Confirmación:** El panel muestra un estado de "Entrega enviada, esperando revisión".
5.  **Recepción de Feedback:** Recibe una nueva notificación cuando el profesor evalúa la tarea. Al entrar al panel, ve el comentario del profesor junto a su video original.

## 5. Flujo del Administrador (Profesor)
1.  **Panel de Pendientes:** Al ingresar al panel admin, visualiza una tabla filtrada exclusivamente por las entregas en estado `Pendiente`.
2.  **Revisión:** Hace clic en una fila. El sistema renderiza el video (incrustado desde Google Drive o mediante enlace directo) y muestra un área de texto para el feedback.
3.  **Devolución:** Escribe el comentario pedagógico y presiona "Enviar".
4.  **Automatización:** El sistema cambia el estado de la entrega a `Revisada`, oculta la fila del panel de pendientes y dispara la notificación al alumno.

## 6. Fases de Implementación (MVP Técnico)

*   **Fase 1: Backend y Almacenamiento**
    *   Configurar Google Cloud Console y generar credenciales de Service Account.
    *   Programar el endpoint en el backend para recibir archivos multipart/form-data y enviarlos a la API de Drive.
    *   Crear las tablas/colecciones en la base de datos (`Entregas`, `Feedback`).
*   **Fase 2: Interfaz de Usuario (UI)**
    *   Agregar la sección "Misión Semanal" en el panel de alumno existente.
    *   Crear el formulario de subida de video con indicador de progreso de carga.
    *   Desarrollar la vista de administrador con la tabla de entregas pendientes.
*   **Fase 3: Automatización de Notificaciones**
    *   Configurar los Cron Jobs en el servidor para habilitar misiones según el calendario de la cohorte.
    *   Integrar los webhooks o llamadas a la API para enviar correos o mensajes de WhatsApp tras los eventos clave (Misión disponible, Feedback enviado).