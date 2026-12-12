# Proyecto: Avatar Digital - Profesor de Guitarra (RAG + OpenRouter)

## 🎯 Resumen del Proyecto
Crear un asistente virtual interactivo (avatar) que viva primero de forma local en tu PC y luego en tu página web. Su función exclusiva será responder preguntas sobre teoría musical aplicada a la guitarra, utilizando un motor de conocimiento propio (tus apuntes y clases) mediante una arquitectura RAG (Retrieval-Augmented Generation) gestionada a través de OpenRouter.

## 🏗️ Arquitectura Técnica Sugerida
*   **Lenguaje Principal:** Python (ideal para IA y RAG).
*   **Gestor de LLMs:** OpenRouter (para usar modelos como Claude 3.5 Sonnet o Llama 3).
*   **Orquestador RAG:** LangChain o LlamaIndex.
*   **Base de Datos Vectorial (Memoria):** ChromaDB (funciona excelente de forma local).
*   **Interfaz Local:** PyQt5 o CustomTkinter (para una ventana flotante con tu avatar en Windows/Mac).
*   **Interfaz Web (Fase final):** FastAPI (Backend Python) + HTML/JS/CSS simple (Frontend).

---

## 🚀 Plan Paso a Paso para VS Code con Claude

*Nota: No le pidas a Claude que haga todo de golpe. Trabaja por fases ("sprints"). Utiliza la extensión de Claude/Cline en VS Code y dale los siguientes prompts en orden.*

### Fase 0: Configuración del Entorno
Antes de empezar a codificar, necesitas preparar tu espacio de trabajo.

**Tu instrucción para Claude en VS Code:**
> "Crea un archivo `requirements.txt` y un entorno virtual de Python. Necesitaré instalar `langchain`, `langchain-openai` (o `langchain-community` para OpenRouter), `chromadb`, `python-dotenv`, y `tiktoken`. Escribe un pequeño script de bash o las instrucciones para activarlo e instalar las dependencias."

### Fase 1: Ingesta de Datos (Tu Motor Teórico)
Aquí es donde conviertes tus documentos de texto, PDFs o notas de clases en un formato que la IA pueda "entender" y buscar. 

**Tu instrucción para Claude en VS Code:**
> "Quiero crear el script `ingest.py`. Este script debe leer archivos de texto (`.txt` o `.md`) de una carpeta local llamada `/datos_teoria`. Debe usar LangChain para dividir los textos en fragmentos (chunks) usando `RecursiveCharacterTextSplitter`. Luego, debe convertir estos fragmentos en embeddings (usa un modelo de embeddings gratuito como `HuggingFaceEmbeddings` o el de OpenAI si lo configuro) y guardarlos en una base de datos vectorial local usando `ChromaDB` en la carpeta `/chroma_db`."

### Fase 2: El Cerebro RAG (Lógica de Respuesta)
Este es el núcleo. Aquí conectas tu base de datos (Chroma) con OpenRouter para generar la respuesta.

**Tu instrucción para Claude en VS Code:**
> "Crea el script `rag_chain.py`. Este script debe:
> 1. Cargar la base de datos vectorial `Chroma` existente en `/chroma_db`.
> 2. Configurar un LLM usando OpenRouter (necesitará leer la API key desde un archivo `.env` mediante `python-dotenv`). Usa un modelo como 'anthropic/claude-3.5-sonnet' como ejemplo.
> 3. Crear un System Prompt muy estricto que diga: 'Eres un avatar digital de un profesor de guitarra. SOLO puedes responder preguntas de teoría musical en la guitarra basándote EXCLUSIVAMENTE en el contexto proporcionado. Si la pregunta se sale del tema o de la guitarra, responde amablemente que solo hablas de teoría de guitarra.'
> 4. Crear una función `responder_pregunta(pregunta)` que haga la búsqueda de similitud en Chroma, le pase el contexto al LLM y devuelva la respuesta."

### Fase 3: La Interfaz de Escritorio (El Avatar en tu PC)
Para que el avatar "viva" en tu PC como una aplicación gráfica.

**Tu instrucción para Claude en VS Code:**
> "Crea un script `app_local.py` usando `CustomTkinter` (o `PyQt5`). Quiero una ventana pequeña que actúe como un widget de escritorio.
> Debe tener:
> - Una imagen estática de mi avatar en la parte superior (usa un placeholder `avatar.png`).
> - Un área de texto con scroll para mostrar el historial de chat.
> - Un campo de entrada (input) en la parte inferior para que yo escriba la pregunta.
> - Un botón 'Enviar' que conecte con la función `responder_pregunta` de `rag_chain.py`.
> Asegúrate de que la UI no se congele mientras el LLM piensa (usa threads/hilos o asincronismo)."

### Fase 4: Migración a la Web (El Futuro)
Cuando el sistema funcione perfecto en tu PC, lo llevaremos a tu página web de clases.

**Instrucciones para Claude en futuras sesiones:**
1.  **Backend API:** "Convierte nuestro archivo `rag_chain.py` en una API REST usando `FastAPI`. Crea un endpoint `/chat` que reciba una pregunta y devuelva la respuesta del LLM."
2.  **Frontend Widget:** "Crea un archivo HTML/CSS/JS (Vanilla o React) que se vea como un widget de chat de soporte. Debe hacer peticiones `fetch` a nuestro endpoint de FastAPI y mostrar la imagen del avatar."

---

## 📌 Consejos para gestionar tus datos
Para que el modelo funcione bien, ve armando tu motor teórico con esta estructura clara en archivos Markdown (`.md`):

*   **Usa títulos claros:** `# Construcción de Acordes Mayores`
*   **Contexto explícito:** En lugar de poner "se forma con 1, 3, 5", escribe "Un acorde mayor en la guitarra se forma con los intervalos de Tónica (1), Tercera Mayor (3) y Quinta Justa (5)".
*   **Separación:** Usa un archivo distinto por tema (ej. `escalas.md`, `armonia_funcional.md`, `tecnica_pua.md`).