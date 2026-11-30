# Design: add-secondary-spatial-layer

## Context

El visor actual (`index.html`) funciona *Zero-Server* (`file://` y GitHub Pages) usando `LAYERS_CONFIG`, `Humedales_Urbanos.data.js`, `addGeometryAgnosticLayers`, `buildColorExpression`, `renderLayerList`, `syncProcessLegend` y `wetlandPopup`.
El nuevo archivo [`gi-sinader-2024-ckan (1).xlsx`](file:///c:/APP_OT/gi-sinader-2024-ckan%20(1).xlsx) pesa 43,49 MB (334 MB XML) y contiene 241.687 filas de declaraciones repetidas por establecimiento (`id_vu`).

## Goals / Non-Goals

- **Goals:**
  - Convertir offline el `.xlsx` en un GeoJSON de puntos compacto agregado por `id_vu` (`SINADER_Establecimientos.geojson` + `SINADER_Establecimientos.data.js`).
  - Cargar la capa secundaria exclusivamente tras `map.on("load")` mediante `LAYERS_CONFIG`.
  - Mantener datos y simbología desacoplados (`colorProperty: "rol_establecimiento"`, `colorMap` declarativo).
  - Integrar la capa con el panel `#layer-panel`, el toggle de visibilidad, la leyenda y el popup sin romper `Humedales Urbanos`, el fallback de mapa base ni los IDs/estilos existentes.
- **Non-Goals:**
  - Parsear archivos `.xlsx` de 43 MB en el navegador en tiempo de ejecución.
  - Introducir backend, bundlers o dependencias npm en runtime.
  - Alterar `Humedales_Urbanos.geojson`, `Humedales_Urbanos.data.js` o las capacidades existentes.

## Decisions

- **Pre-agregación por `id_vu` (estabilidad y rendimiento client-side):**
  - En lugar de emitir 241.687 puntos superpuestos, se agrupa por `id_vu` (conservando coordenadas válidas WGS84 `[longitud, latitud]`), sumando `cantidad_toneladas` (`toneladas_totales`), contando declaraciones (`total_declaraciones`) y conservando `nombre_establecimiento`, `razon_social`, `comuna`, `region`, `rubro`, `rol_establecimiento` y `tratamiento_principal`.
  - Registros con `latitud`/`longitud` nulas, vacías o no numéricas se descartan durante la generación.
- **Compatibilidad `file://` y GitHub Pages:**
  - Igual que con `Humedales_Urbanos.data.js`, se genera `SINADER_Establecimientos.data.js` exponiendo `window.SINADER_GEOJSON` y `SINADER_Establecimientos.geojson` para `fetch`.
- **Control de `fitBounds` inicial:**
  - Mantener el encuadre inicial sobre la capa principal (`Humedales Urbanos`) o respetar `state.hasFittedBounds` para no desplazar inesperadamente la vista de humedales cuando se monte la segunda capa.
- **Simbología y Leyenda:**
  - `rol_establecimiento` (`Generador Industrial`, `Generador Municipal`, `I.R.A.R.`, `Destinatario Final`) con paleta diferenciada respecto a los humedales (`#22d3ee` / `#fbbf24`), manteniendo la separación entre datos y `colorMap`.
- **Popup multi-capa:**
  - `buildPopupHtml(properties)` detecta si `properties` corresponde a un humedal (`nombre_humedal`) o a un establecimiento SINADER (`nombre_establecimiento`) para mostrar los atributos correctos sin romper el popup de humedales.

## Risks / Trade-offs

- [Miles de puntos únicos pueden saturar el renderizado si todos son visibles de golpe] → Agregación por `id_vu` reduce ~241k filas a unos pocos miles de establecimientos únicos; además puede configurarse `visible: false` por defecto o radio compacto en `circle-radius` para mantener fluidez.
- [El `.xlsx` tiene 334 MB de XML] → El script de conversión debe usar lectura en streaming (`XmlReader`) para no agotar memoria.
