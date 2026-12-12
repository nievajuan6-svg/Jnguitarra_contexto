---
tipo: concepto
arbol: [jazz]
pilares: [teoria, audiopercepcion]
tema: Afinación
nivel: intermedio
requiere: [Intervalos y grados]
dominio: por-confirmar
peso: 0
peso_tipo: libro de Okazaki (sin medir)
fuentes:
  - "Okazaki, Fundamentals of Guitar, págs. PDF 7-19"
material:
  - "datos/importados/okazaki/okazaki-textos.json"
estado: borrador
---
# Afinación y temperamento

> Esqueleto creado el 28/11/2026 desde el libro de Okazaki (texto y páginas en el visor, modo «Libro grande»). Está en mis palabras; **Juan lo completa y lo aprueba** (`estado: aprobada`).

## Se apoya en
- [[Intervalos y grados]]

## Dónde aparece (fuentes)
- Okazaki, Fundamentals of Guitar, págs. PDF 7-19

## Material (archivos)
- `datos/importados/okazaki/okazaki-textos.json`

## Qué es
La cuerda vibra en partes (parciales: 1.º = cuerda entera, 2.º = mitad, 3.º = un tercio…). Los armónicos salen apoyando suave en esos puntos. Pisar la cuerda cambia su largo: mitad = octava, 2/3 = quinta justa (razón 3/2). Entonación justa (razones de números enteros) frente a temperamento igual (la octava en 12 partes iguales): la quinta temperada queda unos 2 cents baja y la tercera mayor unos 14 cents alta; 12 quintas justas no cierran (coma de 81/80, unos 22 cents), y en la guitarra eso se nota entre las cuerdas Sol y Si. Ejercicio: afinar de oído por armónicos y después «temperar» ±2 cents.

## Para el motor
El motor no tiene razones ni cents. Propuesta: tabla de afinación con parcial → razón → diferencia en cents con el temperamento igual (ya calculada en las págs. 9, 13 y 15). Sirve para BUBBLETUNER.
