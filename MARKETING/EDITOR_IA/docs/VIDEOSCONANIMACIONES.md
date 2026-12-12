Arquitectura de Producción: Videos Explicativos de Guitarra con Remotion y Claude Code

Este documento contiene la guía técnica completa para integrar @remotion/player dentro de una aplicación web local, permitiendo previsualizar, editar parámetros de teoría musical en tiempo real y renderizar videos finales desde la terminal utilizando Claude Code.

1. Arquitectura del Flujo de Trabajo

El sistema se divide en tres capas desacopladas para garantizar precisión teórica y velocidad de producción:

Capa de Datos (timeline.json): Define los eventos, tiempos en fotogramas (frames), acordes, posiciones de trastes/cuerdas y estados de visualización (niebla/revelado).

Capa de Interfaz y Validación (Tu App Local + @remotion/player): Permite visualizar la composición en tiempo real sin renderizar y modificar los datos teóricos mediante controles visuales.

Capa de Renderizado (Remotion CLI + Claude Code): Ejecuta la compilación final del archivo .mp4 aplicando tu paleta de colores y estética definida.

2. Configuración del Entorno

Instalación de dependencias

Dentro de la raíz de tu aplicación web local (React / Vite / Next.js), instala el núcleo de Remotion y el reproductor embebible:

npm install remotion @remotion/player @remotion/cli


Estructura de carpetas recomendada

Organiza tus archivos dentro de tu proyecto para que Claude Code pueda leer y modificar los componentes sin interferir con el resto de tu aplicación:

src/
├── remotion/
│   ├── compositions/
│   │   └── FretboardTutorial.tsx   # Composición principal del video
│   ├── components/
│   │   ├── FretboardSVG.tsx        # Dibujo vectorial del mástil y notas
│   │   └── FogOverlay.tsx          # Capa de nubes / niebla dinámica
│   ├── data/
│   │   └── timeline.json           # Datos teóricos editables
│   ├── index.ts                    # Punto de entrada para Remotion CLI
│   └── Root.tsx                    # Registro de composiciones
└── components/
    └── VideoEditorTab.tsx          # Pestaña de tu app con el Player y controles


3. Esquema de Datos Teóricos (timeline.json)

Este archivo actúa como la única fuente de verdad. Al estar separado de la lógica visual, puedes editarlo manualmente, desde tu interfaz o pedirle a Claude Code que lo genere a partir de la transcripción de tu video ya cortado.

{
  "fps": 30,
  "durationInFrames": 450,
  "theme": {
    "backgroundColor": "#f4f1ea",
    "inkColor": "#111111",
    "accentColor": "#b8332a",
    "fontFamily": "Courier New, monospace"
  },
  "scenes": [
    {
      "id": "escena-1",
      "startFrame": 0,
      "endFrame": 150,
      "title": "Acordes Abiertos (El Techo)",
      "fogCoverage": {
        "fromFret": 4,
        "toFret": 12,
        "opacity": 0.85
      },
      "notes": [
        { "string": 5, "fret": 3, "label": "C", "role": "root" },
        { "string": 4, "fret": 2, "label": "E", "role": "third" },
        { "string": 3, "fret": 0, "label": "G", "role": "fifth" }
      ]
    },
    {
      "id": "escena-2",
      "startFrame": 151,
      "endFrame": 300,
      "title": "Desbloqueo de Octavas",
      "fogCoverage": {
        "fromFret": 8,
        "toFret": 12,
        "opacity": 0.85
      },
      "notes": [
        { "string": 5, "fret": 3, "label": "C", "role": "root" },
        { "string": 3, "fret": 5, "label": "C", "role": "octave" }
      ]
    },
    {
      "id": "escena-3",
      "startFrame": 301,
      "endFrame": 450,
      "title": "Tríadas e Inversiones",
      "fogCoverage": {
        "fromFret": 12,
        "toFret": 12,
        "opacity": 0
      },
      "notes": [
        { "string": 4, "fret": 10, "label": "C", "role": "root" },
        { "string": 3, "fret": 9, "label": "E", "role": "third" },
        { "string": 2, "fret": 8, "label": "G", "role": "fifth" }
      ]
    }
  ]
}


4. Componentes de Remotion

A. Punto de entrada (src/remotion/index.ts)

Necesario para que la terminal y Claude Code puedan ejecutar el renderizado del archivo .mp4:

import { registerRoot } from "remotion";
import { RemotionRoot } from "./Root";

registerRoot(RemotionRoot);


B. Registro de Composición (src/remotion/Root.tsx)

import React from "react";
import { Composition } from "remotion";
import { FretboardTutorial } from "./compositions/FretboardTutorial";
import defaultTimeline from "./data/timeline.json";

export const RemotionRoot: React.FC = () => {
  return (
    <Composition
      id="FretboardTutorial"
      component={FretboardTutorial}
      durationInFrames={defaultTimeline.durationInFrames}
      fps={defaultTimeline.fps}
      width={1080}
      height={1920}
      defaultProps={{
        timelineData: defaultTimeline,
        videoSrc: "" // Ruta opcional a tu video base recortado
      }}
    />
  );
};


C. Composición Visual (src/remotion/compositions/FretboardTutorial.tsx)

import React from "react";
import { AbsoluteFill, useCurrentFrame, interpolate, OffthreadVideo } from "remotion";

export const FretboardTutorial: React.FC<{ timelineData: any; videoSrc?: string }> = ({
  timelineData,
  videoSrc,
}) => {
  const frame = useCurrentFrame();
  const { theme, scenes } = timelineData;

  // Determinar la escena activa según el fotograma actual
  const currentScene =
    scenes.find((s: any) => frame >= s.startFrame && frame <= s.endFrame) || scenes[0];

  // Cálculo de dimensiones del diapasón SVG
  const totalFrets = 12;
  const fretWidth = 80;
  const stringSpacing = 45;
  const boardWidth = totalFrets * fretWidth;
  const boardHeight = 5 * stringSpacing;

  // Interpolación suave para la niebla (Fog of War)
  const fogStartX = currentScene.fogCoverage.fromFret * fretWidth;
  const fogWidth = (currentScene.fogCoverage.toFret - currentScene.fogCoverage.fromFret) * fretWidth;

  return (
    <AbsoluteFill
      style={{
        backgroundColor: theme.backgroundColor,
        fontFamily: theme.fontFamily,
        color: theme.inkColor,
        padding: 40,
        display: "flex",
        flexDirection: "column",
        justifyContent: "space-between",
      }}
    >
      {/* 1. Video Base del Instructor (Superior) */}
      <div
        style={{
          width: "100%",
          height: "45%",
          border: `3px solid ${theme.inkColor}`,
          overflow: "hidden",
          position: "relative",
          backgroundColor: "#e5e0d5",
        }}
      >
        {videoSrc ? (
          <OffthreadVideo src={videoSrc} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
        ) : (
          <div style={{ display: "flex", height: "100%", alignItems: "center", justifyContent: "center" }}>
            [Capa de Video Base]
          </div>
        )}
      </div>

      {/* 2. Título del Concepto Teórico */}
      <div
        style={{
          border: `2px solid ${theme.inkColor}`,
          padding: "12px 24px",
          backgroundColor: "#ffffff",
          alignSelf: "flex-start",
          boxShadow: `4px 4px 0px ${theme.inkColor}`,
        }}
      >
        <span style={{ fontSize: 36, fontWeight: "bold" }}>{currentScene.title}</span>
      </div>

      {/* 3. Diapasón Interactivo Vectorial (Inferior) */}
      <div
        style={{
          width: "100%",
          height: "42%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          border: `3px solid ${theme.inkColor}`,
          backgroundColor: "#faf8f5",
          position: "relative",
        }}
      >
        <svg viewBox={`-40 -40 ${boardWidth + 80} ${boardHeight + 80}`} style={{ width: "95%", height: "auto" }}>
          {/* Cejuela */}
          <line x1={0} y1={0} x2={0} y2={boardHeight} stroke={theme.inkColor} strokeWidth={8} />

          {/* Trastes */}
          {Array.from({ length: totalFrets }).map((_, i) => (
            <g key={`fret-${i}`}>
              <line
                x1={(i + 1) * fretWidth}
                y1={0}
                x2={(i + 1) * fretWidth}
                y2={boardHeight}
                stroke={theme.inkColor}
                strokeWidth={2}
              />
              <text
                x={i * fretWidth + fretWidth / 2}
                y={boardHeight + 30}
                textAnchor="middle"
                fontSize={18}
                fill={theme.inkColor}
              >
                {i + 1}
              </text>
            </g>
          ))}

          {/* Cuerdas (1 arriba, 6 abajo) */}
          {Array.from({ length: 6 }).map((_, i) => (
            <line
              key={`string-${i}`}
              x1={0}
              y1={i * stringSpacing}
              x2={boardWidth}
              y2={i * stringSpacing}
              stroke={theme.inkColor}
              strokeWidth={1 + i * 0.4}
            />
          ))}

          {/* Notas Activas */}
          {currentScene.notes.map((note: any, idx: number) => {
            const cx = note.fret === 0 ? -18 : (note.fret - 0.5) * fretWidth;
            const cy = (note.string - 1) * stringSpacing;
            const isRoot = note.role === "root";

            return (
              <g key={`note-${idx}`}>
                <circle
                  cx={cx}
                  cy={cy}
                  r={18}
                  fill={isRoot ? theme.accentColor : theme.inkColor}
                  stroke={theme.backgroundColor}
                  strokeWidth={2}
                />
                <text
                  x={cx}
                  y={cy + 6}
                  textAnchor="middle"
                  fill="#ffffff"
                  fontSize={16}
                  fontWeight="bold"
                >
                  {note.label}
                </text>
              </g>
            );
          })}

          {/* Capa de Niebla (Fog of War) */}
          {fogWidth > 0 && (
            <rect
              x={fogStartX}
              y={-15}
              width={fogWidth}
              height={boardHeight + 30}
              fill="#d8d2c5"
              opacity={currentScene.fogCoverage.opacity}
              rx={8}
            />
          )}
        </svg>
      </div>
    </AbsoluteFill>
  );
};


5. Integración en tu App Local (VideoEditorTab.tsx)

Este componente embebe el <Player /> de Remotion en tu interfaz y te permite editar las notas o títulos en vivo antes de exportar el archivo final.

import React, { useState } from "react";
import { Player } from "@remotion/player";
import { FretboardTutorial } from "../remotion/compositions/FretboardTutorial";
import initialTimeline from "../remotion/data/timeline.json";

export const VideoEditorTab: React.FC = () => {
  const [timeline, setTimeline] = useState(initialTimeline);
  const [selectedSceneIndex, setSelectedSceneIndex] = useState(0);

  const activeScene = timeline.scenes[selectedSceneIndex];

  // Actualizar el título de la escena seleccionada
  const handleTitleChange = (newTitle: string) => {
    const updatedScenes = [...timeline.scenes];
    updatedScenes[selectedSceneIndex] = { ...activeScene, title: newTitle };
    setTimeline({ ...timeline, scenes: updatedScenes });
  };

  // Actualizar una nota específica (cuerda, traste o etiqueta)
  const handleNoteChange = (noteIdx: number, field: string, value: any) => {
    const updatedNotes = [...activeScene.notes];
    updatedNotes[noteIdx] = { ...updatedNotes[noteIdx], [field]: value };

    const updatedScenes = [...timeline.scenes];
    updatedScenes[selectedSceneIndex] = { ...activeScene, notes: updatedNotes };
    setTimeline({ ...timeline, scenes: updatedScenes });
  };

  // Exportar JSON validado para que Claude Code lo renderice
  const handleExportJSON = () => {
    const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(timeline, null, 2));
    const downloadAnchor = document.createElement("a");
    downloadAnchor.setAttribute("href", dataStr);
    downloadAnchor.setAttribute("download", "timeline.json");
    document.body.appendChild(downloadAnchor);
    downloadAnchor.click();
    downloadAnchor.remove();
  };

  return (
    <div style={{ display: "flex", gap: 24, padding: 24, height: "100vh", backgroundColor: "#18181b", color: "#fff" }}>
      {/* Columna Izquierda: Previsualización en tiempo real */}
      <div style={{ flex: 1, display: "flex", justifyContent: "center", alignItems: "center" }}>
        <Player
          component={FretboardTutorial}
          inputProps={{ timelineData: timeline }}
          durationInFrames={timeline.durationInFrames}
          compositionWidth={1080}
          compositionHeight={1920}
          fps={timeline.fps}
          controls
          style={{
            height: "85vh",
            aspectRatio: "9 / 16",
            borderRadius: 12,
            overflow: "hidden",
            boxShadow: "0 10px 30px rgba(0,0,0,0.5)",
          }}
        />
      </div>

      {/* Columna Derecha: Inspector de Teoría Musical */}
      <div style={{ width: 420, backgroundColor: "#27272a", padding: 20, borderRadius: 12, overflowY: "auto" }}>
        <h2 style={{ marginTop: 0 }}>Inspector Teórico</h2>

        {/* Selector de Escena */}
        <label style={{ display: "block", marginBottom: 8 }}>Escena Activa:</label>
        <select
          value={selectedSceneIndex}
          onChange={(e) => setSelectedSceneIndex(Number(e.target.value))}
          style={{ width: "100%", padding: 8, marginBottom: 16, backgroundColor: "#3f3f46", color: "#fff", border: "none" }}
        >
          {timeline.scenes.map((scene, idx) => (
            <option key={scene.id} value={idx}>
              {scene.id} ({scene.startFrame}f - {scene.endFrame}f)
            </option>
          ))}
        </select>

        {/* Edición de Título */}
        <label style={{ display: "block", marginBottom: 8 }}>Título en Pantalla:</label>
        <input
          type="text"
          value={activeScene.title}
          onChange={(e) => handleTitleChange(e.target.value)}
          style={{ width: "100%", padding: 8, marginBottom: 20, backgroundColor: "#3f3f46", color: "#fff", border: "none" }}
        />

        {/* Edición de Notas y Posiciones */}
        <h4>Notas en el Diapasón</h4>
        {activeScene.notes.map((note, idx) => (
          <div key={idx} style={{ display: "flex", gap: 8, marginBottom: 10 }}>
            <input
              type="number"
              min={1}
              max={6}
              value={note.string}
              onChange={(e) => handleNoteChange(idx, "string", Number(e.target.value))}
              title="Cuerda"
              style={{ width: 60, padding: 6, backgroundColor: "#3f3f46", color: "#fff", border: "none" }}
            />
            <input
              type="number"
              min={0}
              max={12}
              value={note.fret}
              onChange={(e) => handleNoteChange(idx, "fret", Number(e.target.value))}
              title="Traste"
              style={{ width: 60, padding: 6, backgroundColor: "#3f3f46", color: "#fff", border: "none" }}
            />
            <input
              type="text"
              value={note.label}
              onChange={(e) => handleNoteChange(idx, "label", e.target.value)}
              title="Nombre de Nota"
              style={{ flex: 1, padding: 6, backgroundColor: "#3f3f46", color: "#fff", border: "none" }}
            />
          </div>
        ))}

        <button
          onClick={handleExportJSON}
          style={{
            marginTop: 24,
            width: "100%",
            padding: 12,
            backgroundColor: "#10b981",
            color: "#000",
            fontWeight: "bold",
            border: "none",
            borderRadius: 6,
            cursor: "pointer",
          }}
        >
          Guardar JSON Validado
        </button>
      </div>
    </div>
  );
};


6. Protocolo de Ejecución con Claude Code (Terminal)

Una vez creados los archivos base, tu flujo diario en la terminal sigue esta secuencia exacta:

Paso A: Generación inicial del prototipo

Abre tu terminal en la carpeta del proyecto, inicia Claude Code (claude) y pídele que integre tu paleta de colores y estética sobre la estructura creada:

"Lee los archivos en src/remotion/. Aplica mi paleta de colores del proyecto actual, agrega un filtro SVG de textura de papel al fondo y mejora la capa de niebla (FogOverlay) para que tenga bordes orgánicos tipo nube que se disipan con interpolate en cada cambio de escena."

Paso B: Planificación sobre tu video ya cortado

Después de transcribir y cortar tu video maestro sin animaciones, pásale el texto con marcas de tiempo a Claude Code:

"Aquí tienes la transcripción con tiempos exactos de mi video cortado. Actualiza src/remotion/data/timeline.json calculando los startFrame y endFrame a 30 fps para cada concepto teórico que menciono."

Paso C: Validación visual en tu App

Abre tu aplicación web local en la pestaña VideoEditorTab.

Reproduce el video en el <Player /> y verifica que cada acorde, inversión y octava coincida con tu explicación.

Si hay algún error teórico, corrígelo directamente en los campos de cuerda, traste o etiqueta y haz clic en Guardar JSON Validado (sobrescribiendo src/remotion/data/timeline.json).

Paso D: Renderizado Final

Con el archivo timeline.json validado y guardado en tu disco, ejecuta el renderizado desde la terminal (o pídele a Claude Code que lo lance):

npx remotion render src/remotion/index.ts FretboardTutorial out/video_final.mp4 --props=./src/remotion/data/timeline.json


(Opcional) Si deseas abrir el estudio visual independiente de Remotion para inspeccionar fotogramas aislados:

npx remotion studio src/remotion/index.ts
