# Spec Delta: add-cross-filtered-dashboard

## ADDED Requirements

### Requirement: Shared Filter State
El visor SHALL mantener un único objeto `state.filters` como fuente de verdad de la visibilidad de capas y de las selecciones de región, rubro y tratamiento, y SHALL notificar cada cambio mediante un único evento `filters:change`.

#### Scenario: Layer visibility lives in the shared state
- **WHEN** el usuario alterna un checkbox en `#layer-list`
- **THEN** se actualiza `state.filters.visibleLayerIds` mediante `applyFilters()` y no se muta directamente `LAYERS_CONFIG[i].visible`

#### Scenario: One change notifies every consumer
- **WHEN** `applyFilters()` cambia cualquier filtro
- **THEN** un único evento `filters:change` actualiza el mapa, los tres gráficos, el contador de exportación y los controles de buffer

#### Scenario: Feature selection has a single definition
- **WHEN** se consultan las entidades filtradas
- **THEN** `getFilteredFeatures()` es el único selector usado por exportación, buffer con alcance `Filtradas` y gráficos, sin lógica de filtrado duplicada

#### Scenario: Complete buffer scope stays independent
- **WHEN** el buffer usa el alcance `Todas`
- **THEN** continúa empleando `getAllReadyFeatures()` e ignora `state.filters`

#### Scenario: Region names are normalized once
- **WHEN** se agrega o filtra por `region`
- **THEN** se aplica la función `normalizeRegion()` con la tabla `REGION_ALIASES` compartida, sin mutar `state.layers`, los datasets ni las propiedades exportadas

#### Scenario: Reset clears every filter
- **WHEN** el usuario pulsa `#reset-filters-btn`
- **THEN** `applyFilters()` devuelve todas las capas a visibles y fija `region`, `rubro` y `tratamiento` en `null`, recalculando mapa, gráficos, exportación y buffer en un solo ciclo

#### Scenario: Reset stays accessible and self-disabled
- **WHEN** no hay filtros activos o el usuario colapsa los gráficos
- **THEN** `#reset-filters-btn` está deshabilitado en el primer caso y permanece visible en el segundo porque solo se oculta `#dashboard-charts`

---

### Requirement: Analytical Charts
El visor SHALL mostrar exactamente tres gráficos aprobados que respondan preguntas agregadas sobre las entidades filtradas.

#### Scenario: Wetland area by region
- **WHEN** el panel analítico se renderiza con datos disponibles
- **THEN** se muestra una barra horizontal por región con `SUM(ha)` de humedales y `COUNT` de humedales en el tooltip

#### Scenario: Establishments by rubro
- **WHEN** el panel analítico se renderiza con datos disponibles
- **THEN** se muestra un ranking de los 10 rubros con más establecimientos por `COUNT(id_vu)`, agrupando el resto como "Otros" y mostrando `SUM(toneladas_totales)` en el tooltip

#### Scenario: Tonnage by treatment
- **WHEN** el panel analítico se renderiza con datos disponibles
- **THEN** se muestra un doughnut con `SUM(toneladas_totales)` por `tratamiento_principal` y su `COUNT`

#### Scenario: No filtered data shows an explicit state
- **WHEN** `getFilteredFeatures()` devuelve un array vacío
- **THEN** los gráficos se limpian y muestran `Sin datos para el filtro actual` en lugar de ejes vacíos

#### Scenario: Aggregation is shared
- **WHEN** un gráfico necesita agrupar datos
- **THEN** usa `aggregateBy()` con su configuración declarada y no implementa su propio bucle de filtrado o agregación

#### Scenario: Aggregated "Otros" is not selectable
- **WHEN** el usuario hace clic en la barra `Otros` del ranking de rubros
- **THEN** no se fija ningún filtro porque esa categoría representa varios rubros y no es un valor de `rubro`

---

### Requirement: Chart-to-Map Interaction
El visor SHALL permitir que la interacción con los gráficos actualice el mapa y el resto del dashboard mediante `applyFilters()`.

#### Scenario: Clicking a bar or segment sets a filter
- **WHEN** el usuario hace clic en una barra de región, una barra de rubro o un segmento de tratamiento
- **THEN** se fija el filtro correspondiente en `state.filters` y se resaltan o encuadran en el mapa las entidades coincidentes

#### Scenario: Region click fits the map
- **WHEN** el usuario hace clic en una barra del gráfico de humedales por región
- **THEN** el mapa ejecuta `fitBounds()` sobre la extensión de los humedales de esa región

#### Scenario: Other charts recompute from the same state
- **WHEN** un gráfico fija un filtro
- **THEN** los otros dos gráficos se recalculan a partir del mismo `getFilteredFeatures()`, sin consultar un estado privado del gráfico

#### Scenario: Clicking again clears the selection
- **WHEN** el usuario vuelve a hacer clic en la misma barra o segmento seleccionado
- **THEN** el filtro vuelve a `null`, se restaura la visibilidad anterior y los tres gráficos vuelven a su estado completo

#### Scenario: Map filters derive from the shared state
- **WHEN** `state.filters` cambia
- **THEN** `syncMapFilters()` deriva las expresiones de MapLibre desde `FILTER_FIELDS` y las compone con el filtro `geometry-type` existente mediante `["all", ...]`

#### Scenario: Map filter survives basemap fallback
- **WHEN** el mapa cambia de estilo por fallback y ya hay filtros activos
- **THEN** `syncMapFilters()` vuelve a aplicar las expresiones sobre las subcapas recreadas

---

### Requirement: Client-Side Dependency and Map Primacy
El visor SHALL cargar Chart.js como dependencia UMD fijada y SHALL mantener el mapa como elemento visual principal.

#### Scenario: Single pinned Chart.js dependency
- **WHEN** se inspeccionan las dependencias del visor
- **THEN** se carga únicamente `chart.js@4.4.7` desde `https://unpkg.com/chart.js@4.4.7/dist/chart.umd.js`, exponiendo el global `Chart`, sin build ni módulos adicionales

#### Scenario: Chart.js is unavailable
- **WHEN** `window.Chart` no existe porque el CDN no cargó
- **THEN** `#dashboard-panel` se oculta con `Panel analítico no disponible (verifica conexión)` y el mapa, el buffer y las exportaciones siguen funcionando

#### Scenario: Dashboard is subordinate to the map
- **WHEN** se abre o cierra el panel analítico
- **THEN** el área de `#map` no se reduce, no aparecen barras de desplazamiento de página y los controles existentes conservan su posición

#### Scenario: No backend is involved
- **WHEN** se actualizan los gráficos o se agrega información
- **THEN** todo ocurre en el navegador sobre las features ya cargadas, sin peticiones a servicios externos distintos de los scripts CDN

#### Scenario: Source data is untouched
- **WHEN** se normalizan regiones o se calculan agregaciones
- **THEN** los datasets originales y sus archivos `data.js` permanecen sin modificaciones
