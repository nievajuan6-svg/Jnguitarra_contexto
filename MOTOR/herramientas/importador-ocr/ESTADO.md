# Importador de partituras (OCR)

- **Etapa:** Prototipo en uso local
- **Perfil:** interna
- **Última actualización:** 2026-10-13
- **Decisión de triage:** Avanzar

## Qué es
Servidor local en Python con siete pestañas para importar libros, catalogar, buscar y revisar. Convive con el lector con Claude, que lo reemplaza para partituras.

## Para quién es
Juan.

## Datos que maneja
- Trabajo no regenerable: `datos/importados/` (borradores y revisiones).

## Stack
Python (sin dependencias externas en el servidor), OCR y Ollama opcionales.

## Dónde vive y qué se publica
No se publica. Se arranca con `iniciar.bat` (puerto 8765).

## Próximo paso concreto
Decidir si se archiva o se conserva solo para libros de teoría.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
