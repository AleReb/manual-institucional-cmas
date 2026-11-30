# Directrices de color

La paleta se obtuvo de las piezas que ya circulan, guardadas en `referentes/manuales/`: las guías de inicio rápido (AUCA, Eolo Express, Estación Calidad de Aire, Suelo, HIRI Mini y HIRI Pro), los brochures técnicos (Agua y Línea Base) y la lámina de proyectos. Los valores HEX se extrajeron directamente de los PDF vectoriales y de la imagen de la lámina, así que reflejan los colores que realmente se usan, no aproximaciones a ojo.

> La institución no trabaja con Pantone. Los valores CMYK son una **conversión aproximada** desde RGB; antes de imprimir piezas de tiraje, valídalos con una prueba de color de la imprenta.

---

## 1. Colores principales

Estos dos colores son la base de la identidad. Toda pieza debe usar al menos uno de ellos.

| Muestra | Nombre | HEX | RGB | CMYK aprox. | Uso |
|---|---|---|---|---|---|
| ![](https://placehold.co/48x24/72C593/72C593.png) | **Verde C+** | `#72C593` | 114, 197, 147 | 42, 0, 25, 23 | Color de marca. Titulares sobre fondo oscuro, bandas, fondos de portada, íconos, viñetas |
| ![](https://placehold.co/48x24/1D2540/1D2540.png) | **Azul Marino** | `#1D2540` | 29, 37, 64 | 55, 42, 0, 75 | Texto principal, logotipo sobre fondo claro, ilustraciones lineales |

## 2. Colores de apoyo

| Muestra | Nombre | HEX | RGB | CMYK aprox. | Uso |
|---|---|---|---|---|---|
| ![](https://placehold.co/48x24/3D465B/3D465B.png) | **Pizarra** | `#3D465B` | 61, 70, 91 | 33, 23, 0, 64 | Fondos de portada oscuros, títulos de sección en brochures |
| ![](https://placehold.co/48x24/EEF7F1/EEF7F1.png) | **Verde Niebla** | `#EEF7F1` | 238, 247, 241 | 4, 0, 2, 3 | Fondos suaves y tramas del isotipo en portadas claras |
| ![](https://placehold.co/48x24/585C5D/585C5D.png) | **Gris Texto** | `#585C5D` | 88, 92, 93 | 5, 1, 0, 64 | Texto secundario, notas al pie, leyendas |
| ![](https://placehold.co/48x24/FFFFFF/FFFFFF.png) | **Blanco** | `#FFFFFF` | 255, 255, 255 | 0, 0, 0, 0 | Fondo base; logotipo sobre fondos oscuros |
| ![](https://placehold.co/48x24/347D51/347D51.png) | **Verde Texto** | `#347D51` | 52, 125, 81 | 58, 0, 35, 51 | Texto verde de cualquier tamaño sobre fondo claro; bandas y botones con texto blanco |
| ![](https://placehold.co/48x24/419D66/419D66.png) | **Verde Titular** | `#419D66` | 65, 157, 102 | 59, 0, 35, 38 | Solo titulares grandes (24 px o más, o 19 px en negrita) sobre fondo claro |

El Verde Texto y el Verde Titular tienen **el mismo tono y la misma saturación que el Verde C+**; solo son más oscuros. Son las variantes más cercanas a `#72C593` que cumplen el contraste mínimo (ver sección 5).

## 3. Colores de acento (piezas digitales y láminas de proyecto)

Vienen de la lámina de proyectos. Sirven para etiquetas, botones y categorías. **No sustituyen** a los colores principales.

| Muestra | Nombre | HEX | RGB | Uso |
|---|---|---|---|---|
| ![](https://placehold.co/48x24/54F29E/54F29E.png) | **Verde Menta** | `#54F29E` | 84, 242, 158 | Titulares y viñetas de gran tamaño en pantalla, siempre sobre fondo oscuro o como relleno |
| ![](https://placehold.co/48x24/3DAB6C/3DAB6C.png) | **Verde Bosque** | `#3DAB6C` | 61, 171, 108 | Etiquetas de componentes y categoría «Comercial» |
| ![](https://placehold.co/48x24/8552C9/8552C9.png) | **Violeta** | `#8552C9` | 133, 82, 201 | Etiquetas de componentes y categoría «Diseño C+» |

## 4. Colores de producto

Cada dispositivo puede tener un color propio que lo identifica en su guía de inicio rápido. El color de producto reemplaza al Verde C+ dentro de esa guía, pero el Azul Marino se mantiene para el texto.

| Producto | Color | HEX |
|---|---|---|
| AUCA, Eolo Express, Estación Calidad de Aire, Estación Humedad de Suelo | Verde C+ | `#72C593` |
| HIRI Mini | Naranja HIRI | `#F4762A` |
| HIRI Pro | Gris HIRI | `#8C8E90` |

Cuando se cree un producto nuevo, se le asignará el color aquí antes de diseñar su guía.

---

## 5. Contraste y accesibilidad

Ratios calculados según WCAG 2.1. Para texto normal se exige al menos **4,5:1** y para texto grande (desde 24 px, o desde 19 px en negrita) al menos **3:1**.

| Color | Sobre Blanco | Sobre Azul Marino |
|---|---|---|
| Azul Marino `#1D2540` | **15,1** ✅ | — |
| Pizarra `#3D465B` | **9,4** ✅ | 1,6 ❌ |
| Gris Texto `#585C5D` | **6,8** ✅ | 2,2 ❌ |
| Violeta `#8552C9` | **5,2** ✅ | 2,9 ❌ |
| Verde Texto `#347D51` | **5,0** ✅ | 3,0 (solo texto grande) |
| Verde Titular `#419D66` | **3,4** ✅ solo texto grande | 4,49 (solo texto grande; prefiere Verde C+) |
| Verde C+ `#72C593` | 2,1 ❌ | **7,3** ✅ |
| Verde Bosque `#3DAB6C` | 2,9 ❌ | **5,2** ✅ |
| Verde Menta `#54F29E` | 1,4 ❌ | **10,5** ✅ |
| Naranja HIRI `#F4762A` | 2,8 ❌ | **5,4** ✅ |

**Consecuencia importante:** en las piezas actuales hay titulares en Verde C+ sobre fondo blanco, por ejemplo la portada del brochure de Agua y los subtítulos de Línea Base. Esa combinación **no alcanza el contraste mínimo**, ni siquiera para texto grande. De aquí en adelante:

- En fondo **blanco o claro**, el Verde C+ se usa en rellenos, íconos, viñetas y tramas, no en texto.
- **Titulares verdes sobre fondo claro** (portadas, subtítulos de sección): usa **Verde Titular `#419D66`** (3,4:1 sobre blanco y 3,1:1 sobre Verde Niebla). Es la opción más parecida visualmente al Verde C+.
- **Texto verde de tamaño normal** sobre fondo claro (datos, nombres de sensor, enlaces): usa **Verde Texto `#347D51`** (5,0:1 sobre blanco y 4,6:1 sobre Verde Niebla).
- **Bandas y botones verdes con texto blanco** (como los índices de los brochures): el relleno pasa a **Verde Texto `#347D51`**, que da 5,0:1 con blanco. Si prefieres mantener el relleno Verde C+, el texto encima va en Azul Marino (7,3:1).
- En fondo **Azul Marino**, el Verde C+, el Verde Menta y el naranja son válidos para texto de cualquier tamaño.

## 6. Proporción de uso

Como referencia para una pieza típica:

- **60 %** Blanco o Verde Niebla (fondo)
- **25 %** Azul Marino o Pizarra (texto y bloques)
- **10 %** Verde C+ (marca y énfasis)
- **5 %** acentos o color de producto

## 7. Combinaciones no permitidas

- Texto Verde C+, Verde Menta o Naranja sobre fondo blanco.
- Texto blanco sobre Verde C+, Verde Menta o Naranja HIRI.
- Verde y violeta en grandes superficies contiguas; el violeta es solo para etiquetas.
- Degradados entre colores de la paleta, salvo que el área de comunicaciones lo apruebe.
- Colores fuera de esta paleta. Las excepciones son los logos de instituciones socias, que conservan sus propios colores.

## 8. Archivos

- [`tokens.css`](tokens.css): variables CSS para web y presentaciones HTML.
- [`paleta.json`](paleta.json): la misma paleta en formato de datos, para herramientas y scripts.
