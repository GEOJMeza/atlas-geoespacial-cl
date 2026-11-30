# Tasks: add-secondary-spatial-layer

## 1. Preparación de datos client-side (offline)

- [x] 1.1 Procesar en streaming `gi-sinader-2024-ckan (1).xlsx` (hoja `Datos`) validando `latitud`/`longitud` no nulas y dentro de rango WGS84 válido.
- [x] 1.2 Agregar los registros por establecimiento (`id_vu`) calculando `toneladas_totales` y `total_declaraciones`, y generar `SINADER_Establecimientos.geojson` + `SINADER_Establecimientos.data.js` (`window.SINADER_GEOJSON`).

## 2. Integración en el visor (`index.html`)

- [x] 2.1 Incluir `<script src="./SINADER_Establecimientos.data.js"></script>` y registrar la capa secundaria en `LAYERS_CONFIG` con `colorProperty` y `colorMap` desacoplados de los datos.
- [x] 2.2 Verificar que la capa se cargue únicamente dentro de `map.on("load")` mediante `loadLayerData(config)` sin alterar la inicialización de MapLibre ni el `fitBounds` de `Humedales Urbanos`.
- [x] 2.3 Integrar la capa secundaria con el panel de capas (`#layer-panel`), toggle de visibilidad, leyenda de simbología y `buildPopupHtml(properties)` para establecimientos SINADER sin afectar los popups de humedales.

## 3. Verificación funcional

- [x] 3.1 Abrir `index.html` y verificar carga de ambas capas, simbología separada de datos, toggle independiente, popup en puntos SINADER y popup en polígonos de humedales sin errores en consola.
- [x] 3.2 Verificar que el fallback del mapa base (`OSM` / `blank`) y todos los `id` y estilos existentes siguen funcionando correctamente.
