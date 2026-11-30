# Proposal: export-filtered-features

## Why

El visor permite analizar el dataset de humedales sobre el mapa base, pero no ofrece ninguna forma de llevarse el subconjunto que el usuario está viendo. Hoy el único estado de filtrado disponible es la **visibilidad de capas** (`LAYERS_CONFIG[].visible`, controlada por el checkbox del panel): no hay filtros de atributos ni UI de filtrado. Por decisión de alcance, esta change trata “entidades filtradas” como **las features de las capas visibles**, y concentra ese criterio en un único selector `getFilteredFeatures()`, de modo que futuros filtros de atributos solo tendrán que alimentar ese selector.

El usuario necesita descargar ese subconjunto en dos formatos: GeoJSON y Shapefile comprimido en ZIP, con feedback visible durante la generación y con los botones deshabilitados cuando no haya resultados. Todo debe resolverse en el navegador, sin backend y sin paso de compilación.

## What Changes

- Añadir un módulo de exportación dentro del `<script>` existente de `index.html` (se mantiene el despliegue de un único archivo).
- Incorporar `getFilteredFeatures()`, que devuelve únicamente las features de las capas visibles con datos listos; el estado se recalcula al cargar la capa y al alternar su visibilidad.
- Exportar GeoJSON nativamente con `Blob` + `URL.createObjectURL`, sin dependencias adicionales.
- Exportar Shapefile ZIP con una única dependencia client-side: `@mapbox/shp-write@0.4.3` cargado por CDN (detalle y alternativas evaluadas en `design.md`).
- Normalizar los nombres de campo a ≤10 caracteres para el DBF del Shapefile mediante un mapa de alias, sin modificar las propiedades del GeoJSON exportado.
- Añadir un pequeño panel de exportación dentro de `#layer-panel`, con estado de resultados, dos botones, mensajes de progreso/error y deshabilitación automática cuando no haya features.
- Mantener el funcionamiento actual del mapa, el panel plegable, la leyenda, el popup y el fallback del mapa base.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: exportación client-side del subconjunto filtrado en GeoJSON y Shapefile ZIP, con feedback y control de disponibilidad.

## Impact

- Código: `index.html` (nuevo bloque de exportación, selector de features filtradas, elementos de UI y estilos clay asociados).
- Dependencias: una nueva librería CDN fijada en `@mapbox/shp-write@0.4.3`; no se añaden `jszip` ni `file-saver` por separado.
- Datos: sin cambios en `Humedales_Urbanos.geojson` ni en `Humedales_Urbanos.data.js`; la exportación no muta el `FeatureCollection` cargado.
- UI: nuevo bloque dentro del panel de capas existente; no se alteran los `id` actuales ni el comportamiento de colapso.
- Backend: ninguno; descarga mediante `Blob` y URL de objeto, ejecutándose todo en el navegador.
- Relación: asume aplicada la change `add-secondary-spatial-layer`, de la que reutiliza `LAYERS_CONFIG` y `state.layers`.
- Specs: delta en `openspec/changes/export-filtered-features/specs/viewer/spec.md`.
