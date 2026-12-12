# 🚀 Guía de Inicio Rápido: Extractor de PDFs para Juan

Hola Juan. Esta guía es para que no tengas que recordar comandos complicados. Cada vez que quieras procesar tus PDFs de partituras, sigue estos pasos exactamente en este orden.

---

## 📋 Paso 1: Abrir la Terminal en la carpeta correcta
1. Abre tu editor de código (VS Code) o la terminal de Windows.
2. Asegúrate de estar en la carpeta del proyecto. La ruta debe verse así:
   `C:\Users\dell\Desktop\ESCUELA DE GUITARRA\CLAUDE\JNGUITARRA\APPS\MOTOR_TEORIA`

## 🔌 Paso 2: Activar el "Entorno Virtual" (.venv)
El entorno virtual es como una "caja de herramientas" donde están instaladas todas las librerías (Ollama, pdf2image, etc.). Si no lo activas, el programa dirá que "no encuentra el módulo".

Ejecuta este comando:
```powershell
.venv\Scripts\activate
```
*Sabrás que funcionó porque verás que al principio de la línea dice `(.venv)`.*

## 🤖 Paso 3: Encender el "Cerebro" (Ollama)
Antes de lanzar el script, la IA debe estar despierta:
1. Busca el icono de **Ollama** en tu computadora y ábrelo.
2. Asegúrate de que el icono de la "llave/llama" esté visible en la barra de tareas (abajo a la derecha junto al reloj).

## 📂 Paso 4: Entrar a la carpeta del Extractor
El programa no está en la raíz, sino en una carpeta específica. Escribe esto:
```powershell
cd importpdf/pipeline
```

## 🚀 Paso 5: Ejecutar el programa
Ahora sí, lanza el extractor:
```powershell
python extractor.py
```

---

## 🛠️ Solución de Problemas Rápidos (Si algo falla)

| Si ves este error... | Significa que... | Solución |
| :--- | :--- | :--- |
| `ModuleNotFoundError: No module named '...'` | No activaste el entorno virtual. | Vuelve al **Paso 2**. |
| `Unable to locate poppler` | El programa no encuentra Poppler. | Revisa que la carpeta de Poppler esté en el lugar correcto. |
| `ConnectionError` o similar de Ollama | Ollama está cerrado. | Vuelve al **Paso 3**. |

---
**💡 Consejo para Juan:** Si alguna vez te pierdes, simplemente cierra la terminal, abre una nueva y empieza desde el **Paso 1**.


Para saber exactamente dónde cae el archivo, necesito mirar el "mapa" interno del programa (el código de extractor.py). Pero basándome en cómo funcionan estos pipelines de importación, esto es lo que sucede:

1. ¿Qué hace el programa internamente?
Cuando ejecutas python extractor.py, el programa hace este proceso:
1. Lee el PDF que le indicaste (o el que esté en la carpeta de entrada).
2. Lo convierte en imágenes (usando Poppler).
3. Le envía las imágenes a la IA (Llava) y le pregunta: "¿Qué notas y acordes ves aquí?".
4. La IA responde con texto (generalmente en formato Markdown, que es como un texto simple organizado).

2. ¿Dónde se guarda el resultado?
Normalmente, el resultado no se guarda en la misma carpeta donde está el código, sino en una carpeta de "salida" (output). 

Para confirmártelo al 100%, voy a leer el archivo extractor.py ahora mismo.

Read importpdf\pipeline\extractor.py

◆︎ Para que no tengas que buscar en carpetas complicadas, te lo explico simple:

El programa extractor.py no guarda el archivo en cualquier lugar, sino que sigue las instrucciones de un archivo llamado `config.json` (que es como el manual de configuración del programa).

¿Qué sucede exactamente?
Una vez que el programa termina de procesar el PDF, genera un archivo con extensión `.md` (Markdown). Un archivo .md es básicamente un archivo de texto que puedes abrir con cualquier bloc de notas o con el mismo VS Code.

¿Dónde encontrar el archivo resultante?
El archivo se guarda en la carpeta que esté configurada como `temp_md_dir` en el archivo config.json. 

Si quieres saber la ruta exacta ahora mismo, haz lo siguiente:
1. Busca en tu carpeta de proyecto el archivo llamado `config.json` (probablemente esté dentro de 
importpdf/pipeline/).
2. Mira donde dice "temp_md_dir". Esa es la carpeta donde el programa "escupe" los resultados.

En resumen:
- Entrada: Un archivo .pdf (la partitura).
- Proceso: PDF → Imágenes → IA → Texto.
- Resultado: Un archivo .md con la grilla de acordes ya extraída.
