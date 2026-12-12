# Paleta de colores --- JNGuitarra.com

Documento de referencia de la identidad visual de la web, elaborado a
partir de las capturas compartidas.

## 1. Paleta actual

  -----------------------------------------------------------------------
  Color                   Código HEX              Uso indicado
  ----------------------- ----------------------- -----------------------
  Fondo principal         `#0B0F19`               Fondo principal

  Fondo secundario        `#121826`               Fondo secundario

  Tarjetas / superficies  `#1B1F2B`               Tarjetas y superficies

  Degradado / acento      `#23202A`               Degradado o acento
  suave                                           suave

  Acento principal        `#FF7A1A`               Botones, enlaces
                                                  destacados y acentos
                                                  principales

  Acento secundario       `#FF9B33`               Acentos secundarios

  Texto principal         `#F5F5F5`               Texto principal sobre
                                                  fondos oscuros

  Texto secundario        `#A0A7B4`               Texto secundario y
                                                  metadatos
  -----------------------------------------------------------------------

### Variables CSS sugeridas

``` css
:root {
  --color-fondo-principal: #0B0F19;
  --color-fondo-secundario: #121826;
  --color-superficie: #1B1F2B;
  --color-degradado-suave: #23202A;
  --color-acento-principal: #FF7A1A;
  --color-acento-secundario: #FF9B33;
  --color-texto-principal: #F5F5F5;
  --color-texto-secundario: #A0A7B4;
}
```

## 2. Colores alternativos sugeridos

Estos colores aparecen en la lámina como opciones complementarias; no
forman parte de la paleta actual por defecto.

### Azules

  Código HEX   Uso posible
  ------------ ---------------
  `#1E3A8A`    Azul profundo
  `#2563EB`    Azul intenso
  `#06B6D4`    Cian

### Verdes

  Código HEX   Uso posible
  ------------ --------------
  `#14532D`    Verde oscuro
  `#22C55E`    Verde vivo
  `#34D399`    Verde menta

### Púrpuras

  Código HEX   Uso posible
  ------------ -----------------
  `#4C1D95`    Púrpura oscuro
  `#7C3AED`    Violeta intenso
  `#A78BFA`    Lavanda

### Amarillos / dorados

  Código HEX   Uso posible
  ------------ -----------------
  `#F59E0B`    Ámbar
  `#FBBF24`    Amarillo dorado
  `#FCD34D`    Amarillo claro

### Neutros cálidos

  Código HEX   Uso posible
  ------------ -----------------
  `#3A2F2A`    Marrón oscuro
  `#574D47`    Marrón grisáceo
  `#A89F91`    Beige grisáceo

### Acentos especiales

  Código HEX   Uso posible
  ------------ ---------------
  `#EF4444`    Rojo
  `#FB7185`    Rosa coral
  `#0D9488`    Verde azulado

## 3. Criterios de uso recomendados

-   Mantener los ocho colores de la **paleta actual** como base de la
    identidad visual.
-   Reservar `#FF7A1A` para acciones y elementos destacados importantes.
-   Usar `#FF9B33` como variación del naranja principal, evitando que
    ambos compitan en un mismo componente sin una jerarquía clara.
-   Usar `#0B0F19` y `#121826` para separar el fondo general de las
    zonas secundarias.
-   Usar `#1B1F2B` para tarjetas, paneles y superficies que necesiten
    distinguirse del fondo.
-   Mantener `#F5F5F5` para el texto principal y `#A0A7B4` para
    información secundaria.
-   Incorporar los colores alternativos solo cuando una sección necesite
    una codificación visual específica; no reemplazar la paleta
    principal sin una decisión de diseño.

## 4. Nota sobre las capturas

Los códigos HEX de la paleta actual y de los colores alternativos se
transcribieron de la lámina de referencia. La captura de la web se
utilizó como contexto visual. El documento no pretende medir píxeles de
la captura de la web ni confirmar que cada componente implementado use
actualmente esos valores.
