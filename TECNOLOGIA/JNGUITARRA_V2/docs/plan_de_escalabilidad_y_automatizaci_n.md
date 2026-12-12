# Plan Maestro de Arquitectura y Automatización para Creador Digital
**Objetivo:** Crear un ecosistema escalable impulsado por métricas, alimentado por una base de conocimiento modular (clases de guitarra, teoría, metodologías) y distribuido mediante APIs propias sin costos recurrentes de infraestructura.

---

## 1. Núcleo de Conocimiento y Producción (Brain Vault)

Transformar el material existente (libros, transcripciones de Gemini, notas de clases) en un sistema atómico tipo Zettelkasten / Obsidian en archivos Markdown local.

### 1.1. Estructura de la Base de Conocimiento (Markdown Local)
```text
/brain-vault
  /01-teoria-musical
    ├── escalas-pentatonicas.md
    ├── modos-griegos.md
    └── triadas-acordes.md
  /02-tecnica
    ├── alternate-picking.md
    └── legato.md
  /03-reels-hooks
    ├── ganchos-alto-retencion.md
    └── plantillas-descripciones.md
  /04-cursos-modulos
    └── curso-armonia-avanzada.md
```

### 1.2. Flujo de Generación con IA y Filtro Humano
1. **Ingestión:** Claude Code lee la base de notas (`/brain-vault`) para armar escaletas de videos largos o módulos de cursos.
2. **Grabación & Edición:** Grabas el video máster $\rightarrow$ Claude vía MCP genera el archivo `.fcpxml` $\rightarrow$ Edición y revisión final en DaVinci Resolve.
3. **Exportación:** Guarda los Reels exportados en `/Exportaciones_Reels/` con nomenclatura limpia (`YY-MM-DD_nombre-del-reel.mp4`).

---

## 2. Automatización de Distribución Multi-Plataforma (APIs)

Eliminar la carga manual utilizando un script ejecutable en la terminal de VS Code (`npm run publish-all` o `python publish.py`).

```text
[Google Sheet / JSON Local] ──> [Script Local en Terminal] ──┬──> [Meta Graph API] ──> IG Reels / FB Reels
                                                             ├──> [YouTube Data API] ──> YT Shorts
                                                             └──> [TikTok API / Webhook] ──> TikTok
```

### 2.1. Configuración por Plataforma

#### A. Meta Graph API (Instagram Reels + Facebook Reels)
* **Requisitos:** Cuenta de Creador vinculada a Página de Facebook + App en Meta Developers + Token de Larga Duración (60 días).
* **Endpoints principales:**
  1. `POST /v21.0/{ig-account-id}/media` (Creación de contenedor con `media_type=REELS` y `video_url`).
  2. `POST /v21.0/{ig-account-id}/media_publish` (Publicación oficial).
* **Misma llamada para Facebook:** Reutiliza los parámetros hacia `POST /v21.0/{page-id}/video_reels`.

#### B. YouTube Data API v3 (YouTube Shorts)
* **Requisitos:** Proyecto en Google Cloud Console + Habilitación de YouTube Data API v3 + Credenciales OAuth 2.0.
* **Endpoint:** `POST https://www.googleapis.com/upload/youtube/v3/videos?part=snippet,status`.
* **Configuración:** Vídeos verticales $< 60s$ marcados como públicos y tag `#Shorts` en el título/descripción.

#### C. TikTok Content Posting API
* **Requisitos:** Registro en TikTok for Developers (App de tipo Direct Post).
* **Endpoint:** API de subida en 2 pasos (obtención de `upload_url` y posterior confirmación de publicación).

---

## 3. Arquitectura de Métricas y Telemetría (Data-Driven Content)

Medir sin consumir recursos de CPU en tu servidor web ni gastar tiempo navegando tableros individuales.

```text
                  ┌──> [Meta Insights API] ───────┐
                  ├──> [YouTube Analytics API] ───┼──> [Script Consolidador] ──> [Tablero CLI / Sheet]
[Audiencia] ──────┼──> [Google Analytics 4 API] ──┘
                  └──> [Pixel / Conversion API]
```

### 3.1. Métricas Web (Google Analytics 4 Client-Side)
* Migrar el tracking a **GA4 Tag nativo en el cliente** (browser) para reducir la carga de CPU en Vercel a cero.
* **Eventos personalizados a medir:**
  * `click_landing_curso`: Clics provenientes de enlaces en redes.
  * `iniciar_checkout`: Intención real de compra.
  * `engagement_clase_demo`: Permanencia en video de venta/clase gratuita.

### 3.2. Script Consolidador de Rendimiento (CLI Metrics Tool)
Un script local que consulta semanalmente los endpoints de analítica de las plataformas:
* **Meta Insights API:** Retención media, guardados, compartidos, alcance de no-seguidores.
* **YouTube Analytics API:** Porcentaje que vio vs. deslizó (View vs. Swiped away).
* **Resultado:** Imprime en terminal un resumen cuantitativo:
  ```text
  [REEL ID]                      [VISTAS]   [RETENCIÓN]   [GUARDADOS]   [SCORE IMPACTO]
  2026-11-01_escala-pentatonica   45,200        72%           1,840         9.4 / 10
  ```

---

## 4. El Bucle de Retroalimentación (Feedback Loop)

Integrar los datos de rendimiento para alimentar la creación de nuevos cursos y Reels sin trabajar en vano.

```text
[Métricas de Alto Impacto (Score > 8.0)]
               │
               ▼
   [Identificación de Temática] ──> (Ej. "Intercalado de Pentatónicas")
               │
               ▼
 [Consulta a /brain-vault] ───> Claude extrae notas avanzadas del tema
               │
               ▼
┌──────────────────────────────┬──────────────────────────────┐
│  Formato Corto (Reels/Shorts)│   Formato Largo / Cursos     │
│  - Nuevos ángulos y ganchos  │   - Módulo completo de curso │
│  - Ejercicios específicos    │   - Masterclass / Lead Magnet│
└──────────────────────────────┴──────────────────────────────┘
```

1. **Detección Automática de Ganadores:** El script detecta qué Reel o Short supera en $+50\%$ el promedio de guardados y retención.
2. **Generación de Cursos Basada en Demanda Comprobada:** Si un Reel sobre "Acordes Suspendidos" explota en métricas, el sistema te marca esa nota en el `/brain-vault` como candidata prioritaria para grabar un módulo completo o un curso temático.
3. **Reutilización Atómica:** Claude Code toma la estructura del Reel exitoso y redacta 3 variaciones de ganchos (hooks) para grabar la siguiente tanda.

---

## 5. Hoja de Ruta de Implementación (Roadmap por Fases)

### Fase 1: Consolidación de Conocimiento (Semana 1)
- [ ] Estructurar la carpeta `/brain-vault` en Markdown local con las notas estructuradas por carpetas (Escalas, Técnica, Armonía).
- [ ] Definir la plantilla estándar de metadata para planificación (Google Sheet o archivo `reels-queue.json`).

### Fase 2: Conexión de API Meta y Script Local (Semana 2)
- [ ] Generar Token de Larga Duración en Meta Developers con permiso `instagram_content_publish`.
- [ ] Construir script `publish-reels.js` ejecutado desde terminal para procesar publicaciones en lote a Instagram y Facebook.

### Fase 3: Expansión Multi-plataforma (Semana 3)
- [ ] Configurar proyecto en Google Cloud y vincular `youtube-upload-script`.
- [ ] Probar flujo unificado de publicación simultánea (Reels + Shorts).

### Fase 4: Telemetría y Bucle de Datos (Semana 4)
- [ ] Instalar snippet liviano de GA4 en la web (reemplazando procesamiento en servidor).
- [ ] Crear script `fetch-analytics.js` para extraer métricas de la API de Meta y GA4.
- [ ] Vincular el score de métricas con las recomendaciones de creación en `/brain-vault`.