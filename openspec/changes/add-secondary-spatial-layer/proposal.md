# Proposal: add-secondary-spatial-layer

## Why

El visor geoespacial actualmente solo muestra la capa de `Humedales Urbanos`. En el proyecto se incorporó el dataset tabular [`gi-sinader-2024-ckan (1).xlsx`](file:///c:/APP_OT/gi-sinader-2024-ckan%20(1).xlsx) (SINADER 2024, 43,49 MB, 241.687 registros de declaraciones de residuos con coordenadas `latitud`/`longitud` de establecimientos). Se necesita integrar este dataset como una segunda capa espacial de puntos en el visor client-side sin romper el mapa base, la capa de humedales, los controles de visibilidad, la simbología ni el popup existente.

## Inspection Summary (`gi-sinader-2024-ckan (1).xlsx`)

- **Formato y tamaño:** Libro Excel `.xlsx` de ~43,49 MB comprimidos (`xl/worksheets/sheet1.xml` de ~334 MB sin comprimir), hoja `Datos` con rango `A1:AN241688` (241.687 filas de datos + 1 fila de encabezados) y hoja `Resumen` con diccionario de 40 columnas.
- **Tipo de geometría:** Puntos (`Point`) derivados de las columnas numéricas WGS84 `longitud` (`R`) y `latitud` (`Q`). En el muestreo inicial de 20.000 filas se observaron 20.000 coordenadas válidas dentro de Chile (`latitud` ~ `-18.46`, `longitud` ~ `-70.29`) correspondientes a **450 establecimientos únicos** (`id_vu`), ya que cada establecimiento repite su coordenada por cada declaración mensual/residuo LER.
- **Atributos principales (40 columnas):** identificación (`id_vu`, `razon_social`, `rut_razon_social`, `nombre_establecimiento`, `rubro`, `ciiu4`, `ciiu6`), territorio (`region`, `provincia`, `comuna`, `codigo_unico_territorial`, `latitud`, `longitud`), declaración (`rol_establecimiento`, `declaracion_id`, `tipo_recepcion`, `cantidad_toneladas`, `tratamiento_n1_name`, `tratamiento_n2_name`, `tratamiento_n3_name`, `LER`, `LER_capitulo`, `LER_subcapitulo`) y trazabilidad (`trazabilidad__*`).
- **Posibles valores nulos:** Aunque en las primeras 20.000 filas `latitud`, `longitud`, `id_vu` y `rol_establecimiento` no presentaron nulos, en el total de 241.687 filas y en campos opcionales (`trazabilidad__pais`, tratamientos o coordenadas faltantes/no numéricas) pueden existir valores vacíos o nulos, por lo que se requiere validación defensiva al transformar a GeoJSON.
- **Compatibilidad con la arquitectura actual:** MapLibre GL JS y la arquitectura *Zero-Server* (`LAYERS_CONFIG` + `dataGlobal` para `file://`) consumen **GeoJSON**, no `.xlsx` de 43 MB en tiempo de ejecución. Por ello, es necesario derivar previamente un artefacto GeoJSON de puntos agregado por establecimiento (`id_vu`) y su correspondiente `.data.js` para mantener la ejecución 100 % client-side, ligera y compatible con `file://` y GitHub Pages.

## What Changes

- Derivar desde `gi-sinader-2024-ckan (1).xlsx` un GeoJSON de puntos agregado por establecimiento (`id_vu`) con validación de coordenadas (`SINADER_Establecimientos.geojson` y `SINADER_Establecimientos.data.js`).
- Registrar la nueva capa secundaria en `LAYERS_CONFIG` dentro de `index.html`, cargándose únicamente cuando MapLibre dispare `map.on("load")` (sin alterar la inicialización del mapa base ni los fallbacks).
- Mantener separada la definición de datos (`LAYERS_CONFIG` / `loadLayerData`) de la simbología (`colorProperty`, `colorMap`, `buildColorExpression`, `addGeometryAgnosticLayers`).
- Integrar la capa secundaria con el panel de capas (`#layer-panel`), el toggle de visibilidad, la leyenda/filtros categóricos y el popup de selección al hacer clic, preservando intactas las capacidades de `Humedales Urbanos`.

## Capabilities

### New Capabilities

- `secondary-spatial-layer`: Carga client-side post-inicialización de MapLibre de una capa secundaria de puntos (`Point`) agregada desde SINADER 2024, con simbología categórica desacoplada, control de visibilidad y popup informativo.

### Modified Capabilities

- `viewer`: Extiende el soporte de capas en `LAYERS_CONFIG`, leyenda/filtros y popup para convivir con múltiples capas heterogéneas (`Polygon` + `Point`) sin afectar `Humedales Urbanos`.

## Impact

- Datos derivados: `SINADER_Establecimientos.geojson` y `SINADER_Establecimientos.data.js` (generados a partir de `gi-sinader-2024-ckan (1).xlsx`, sin modificar el `.xlsx` original ni `Humedales_Urbanos.*`).
- Código: `index.html` (registro en `LAYERS_CONFIG`, carga de `<script src="./SINADER_Establecimientos.data.js">`, soporte de leyenda/popup por capa y preservación de estilos e IDs).
- Dependencias: sin nuevas librerías externas en runtime; ejecución 100 % client-side compatible con `file://` y GitHub Pages.
