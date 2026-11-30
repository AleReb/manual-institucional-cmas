# Tipografía

Las dos familias son **gratuitas y de código abierto** (licencia SIL Open Font License 1.1). Se pueden usar, incrustar y distribuir sin costo, también en piezas comerciales. La licencia de cada una está junto a sus archivos.

| Familia | Uso | Archivos |
|---|---|---|
| **Nunito** | **Web: siempre.** Sitios, plataformas de datos, aplicaciones y piezas HTML | [`fuentes/nunito/`](fuentes/nunito/) |
| **Plus Jakarta Sans** | Piezas impresas y PDF: brochures, guías, láminas y presentaciones | [`fuentes/plus-jakarta-sans/`](fuentes/plus-jakarta-sans/) |

Ambas vienen como **fuentes variables**: un solo archivo cubre todos los pesos, de ExtraLight (200) a 1000 en Nunito y de ExtraLight (200) a ExtraBold (800) en Plus Jakarta Sans. Cada familia incluye además su versión itálica.

## Uso en web

```css
@font-face {
  font-family: "Nunito";
  src: url("fuentes/nunito/Nunito-VariableFont_wght.ttf") format("truetype");
  font-weight: 200 1000;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: "Nunito";
  src: url("fuentes/nunito/Nunito-Italic-VariableFont_wght.ttf") format("truetype");
  font-weight: 200 1000;
  font-style: italic;
  font-display: swap;
}

body { font-family: "Nunito", system-ui, sans-serif; }
```

Otra opción es cargarla desde Google Fonts:
`https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,200..1000;1,200..1000&display=swap`

## Origen de los archivos

- Nunito: copiada desde `referentes/fonts/`.
- Plus Jakarta Sans: descargada del repositorio oficial de Google Fonts (`google/fonts`, carpeta `ofl/plusjakartasans`).
