# Proposal: add-buffer-analysis

## Why

El visor ya permite seleccionar capas visibles, exportar ese subconjunto y hacerlo todo en el navegador, pero todavía no puede generar áreas de influencia a partir de las entidades que el usuario está analizando. El usuario necesita definir una distancia en metros, elegir si trabaja con todo el dataset o solo con las entidades filtradas, decidir si las áreas se fusionan, ver el resultado sobre el mapa base y descargarlo.

La arquitectura actual expone dos capas listas en `LAYERS_CONFIG`: `Humedales Urbanos` (107 `MultiPolygon`) y `Establecimientos SINADER 2024` (9.101 `Point`), 9.208 entidades en total. La exploración previa confirmó que Turf.js resuelve el análisis en el cliente, que no se requiere backend y que el procesamiento por lotes mantiene la interfaz responsive incluso con el volumen completo.

## What Changes

- Cargar `@turf/turf@7.4.0` desde CDN con versión fijada (`turf.min.js`, ~547 KB), exponiendo el global `turf`.
- Añadir un módulo de análisis dentro del IIFE existente de `index.html`, reutilizando `getFilteredFeatures()` para el alcance filtrado y `getAllReadyFeatures()` para el alcance completo.
- Incorporar un panel de buffer dentro de `#layer-panel`, después de `#export-panel`, con distancia en metros, selector de alcance (`Filtradas` / `Todas`), opción de `dissolve`, ejecutar, limpiar, estado y exportar.
- Calcular el buffer **feature por feature** en lotes de 15 con `units: "meters"` y `steps: 16`, cediendo el hilo entre lotes para pintar el progreso. Esto admite geometrías mixtas (`Polygon` y `Point`) sin reproyección propia.
- Aplicar `turf.flatten()` antes de `turf.dissolve()` porque las geometrías de entrada y la salida de buffer son `MultiPolygon` y `dissolve` solo acepta `Polygon`.
- Generar la capa derivada sobre el mapa base mediante `source-buffer-result` y las subcapas `buffer-result-fill` / `buffer-result-line`, con simbología propia y re-montaje seguro tras `style.load`.
- Exportar la geometría resultante como GeoJSON con `downloadBlob(..., "buffer_resultado.geojson")`.
- Mantener intactos los datasets, las capas originales, la leyenda, el popup, el fallback del mapa base y la exportación previa.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: análisis de áreas de influencia client-side sobre entidades completas o filtradas, con visualización y exportación del resultado.

## Impact

- Código: `index.html` (nuevo bloque de UI, módulo de análisis, simbología de la capa derivada y manejo del ciclo de vida de la capa).
- Dependencias: una nueva librería CDN fijada en `@turf/turf@7.4.0`; se conserva `@mapbox/shp-write@0.4.3` para la exportación Shapefile existente.
- Datos: sin cambios en `Humedales_Urbanos.geojson`, `Humedales_Urbanos.data.js`, `SINADER_Establecimientos.geojson` ni `SINADER_Establecimientos.data.js`; el análisis trabaja sobre copias producidas por Turf.
- UI: nuevo `#buffer-panel` dentro de `#layer-panel`, sin alterar los `id` existentes ni el comportamiento del panel plegable.
- Backend: ninguno; todo el cálculo y la descarga ocurren en el navegador.
- Relación: asume aplicadas las changes `add-secondary-spatial-layer` y `export-filtered-features`.
- Specs: delta en `openspec/changes/add-buffer-analysis/specs/viewer/spec.md`.
