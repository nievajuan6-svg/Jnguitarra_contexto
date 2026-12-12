# Guía de Auditoría de Código para GitHub Copilot (Optimización Vercel Free)

Este documento contiene las instrucciones exactas para que GitHub Copilot en Visual Studio Code analice tu proyecto, diagnostique por qué se consumieron las 4 horas de **Fluid Active CPU** de Vercel y te entregue un informe detallado antes de hacer cambios.

---

## Paso 1: Abrir Copilot en VS Code

1. Abre tu proyecto en **Visual Studio Code**.
2. Abre la ventana de **GitHub Copilot Chat**:
   - Presiona `Ctrl + Alt + I` (en Windows) o `Cmd + Option + I` (en Mac).
   - O haz clic en el icono de diálogo de Copilot en la barra lateral izquierda.

---

## Paso 2: Copiar y enviar el Prompt a Copilot

Copia el bloque de texto que está dentro de las comillas triples de abajo, pégalo en el chat de Copilot y presiona **Enter**:

```text
@workspace Necesito auditar todo mi proyecto porque me consumí el 100% de la cuota de "Fluid Active CPU" en Vercel y mi sitio corre riesgo de ser suspendido hoy. No soy programador, por lo que necesito un informe técnico detallado pero fácil de entender.

Analiza el código y respóndeme con la siguiente estructura:

1. 🔍 DIAGNÓSTICO DE CONSUMO DE CPU
   - Identifica todas las rutas de API (/api/...) o Server Actions que reciban peticiones recurrentes (especialmente llamadas automáticas de métricas, clics de seguimiento, pings de estado o peticiones por cada usuario).
   - Revisa si hay llamadas `fetch` o consultas a base de datos que se ejecuten en cada visita a la página sin ningún tipo de almacenamiento en caché (SSR / Renderizado en Servidor).
   - Identifica componentes en el cliente que tengan `setInterval`, `useEffect` o eventos de clic enviando datos constantemente al servidor.

2. ⚠️ MATRIZ DE IMPACTO (¿Qué se puede romper?)
   - Para cada punto crítico encontrado, explícame qué función cumple actualmente en mi web.
   - Si cambiamos o eliminamos ese código, ¿qué parte de la experiencia del usuario o de mis datos se vería afectada o dejaría de funcionar?

3. 🛠️ PLAN DE ACCIÓN Y SOLUCIONES PASO A PASO
   - Dame las soluciones exactas en código (usando `revalidate`, cambiando a rutas estáticas, agregando headers de caché o moviendo el tracking a cliente) para reducir el consumo de CPU de Vercel a cerca de cero.
   - Indícame qué archivos debo modificar y qué líneas debo cambiar.
```

---

## Paso 3: Qué hacer con el informe de Copilot

Una vez que Copilot te devuelva el informe:

1. **Revisa la sección "Qué se puede romper":** Asegúrate de que las métricas o funciones que cambie no sean vitales para el funcionamiento de tus alumnos/usuarios.
2. **Pídele que aplique los cambios:** Si estás de acuerdo con las recomendaciones de Copilot, simplemente respóndele en el mismo chat:
   > *"Por favor, apliquemos las soluciones sugeridas punto por punto para evitar que Vercel consuma CPU en cada petición."*
3. **Guarda y Despliega:**
   - Guarda los archivos modificados (`Ctrl + S` o `Cmd + S`).
   - Sube los cambios a tu repositorio de GitHub (haciendo `commit` y `push`) para que Vercel compile la nueva versión optimizada antes de que venza el plazo.