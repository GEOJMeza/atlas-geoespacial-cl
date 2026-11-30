# Specification: Geospatial Viewer (`viewer`)

## Overview
Define el comportamiento mínimo del visor geoespacial Zero-Server en `index.html`.

---

## Requirements

### Requirement: Basemap Rendering with Automatic Fallback
El visor SHALL renderizar un mapa base libre sin API key y degradar de forma automática si el proveedor falla.

#### Scenario: Primary vector basemap loads
- **WHEN** el usuario abre `index.html` con conexión a internet
- **THEN** el mapa carga el estilo vectorial principal (`OpenFreeMap positron`) y muestra el estado `Mapa base: Vectorial`

#### Scenario: Primary basemap fails and falls back
- **WHEN** falla la carga del estilo principal
- **THEN** el visor cambia automáticamente al estilo raster de respaldo (`OSM`) y actualiza el indicador de estado

---

### Requirement: Navigation Controls
El visor SHALL permitir hacer zoom in y zoom out mediante controles visibles.

#### Scenario: User zooms in and out
- **WHEN** el usuario interactúa con el control de navegación (`NavigationControl`)
- **THEN** el nivel de zoom del mapa aumenta o disminuye sin errores en consola

---

### Requirement: Layer Panel & Visibility Toggle
El visor SHALL mostrar un panel flotante colapsable para gestionar la visibilidad de capas GeoJSON.

#### Scenario: No GeoJSON layers configured yet
- **WHEN** `LAYERS_CONFIG` está vacío
- **THEN** el panel muestra el mensaje de estado vacío sin lanzar errores

#### Scenario: User collapses and expands layer panel
- **WHEN** el usuario pulsa el botón `Ocultar` / `Capas`
- **THEN** la lista de capas se oculta o se muestra correctamente

#### Scenario: Geometry-agnostic GeoJSON layer rendering
- **WHEN** se configura una capa GeoJSON válida en `LAYERS_CONFIG`
- **THEN** se crean subcapas para `Polygon`, `LineString` y `Point`, y el checkbox alterna la visibilidad de todas ellas

---

### Requirement: Buffer Analysis Controls
El visor SHALL permitir ingresar una distancia positiva en metros, elegir el alcance del análisis entre entidades filtradas y todas, y ejecutar el buffer únicamente cuando existan entidades para procesar.

#### Scenario: Valid distance runs the analysis
- **WHEN** el usuario ingresa una distancia finita mayor que cero en `#buffer-distance-input` y pulsa `#run-buffer-btn`
- **THEN** el visor calcula un buffer por entidad con `units: "meters"` y `steps: 16` sobre el alcance elegido

#### Scenario: Invalid distance is rejected
- **WHEN** la distancia es cero, negativa, no numérica o está vacía
- **THEN** el visor muestra `Ingresa una distancia válida (> 0 m)`, no ejecuta Turf y mantiene el resultado anterior

#### Scenario: Filtered scope uses current filtered features
- **WHEN** el usuario elige el alcance `Filtradas` (`buffer-scope-select = "filtered"`)
- **THEN** el análisis utiliza exactamente las features devueltas por `getFilteredFeatures()`

#### Scenario: Complete scope ignores layer visibility
- **WHEN** el usuario elige el alcance `Todas` (`buffer-scope-select = "all"`) y una capa está oculta
- **THEN** el análisis utiliza también las features de esa capa mediante `getAllReadyFeatures()`, siempre que su estado sea `ready`

#### Scenario: No features prevents execution
- **WHEN** el alcance elegido no contiene features listas
- **THEN** `#run-buffer-btn` está deshabilitado y el estado indica `Sin entidades disponibles para buffer`

#### Scenario: Turf dependency is unavailable
- **WHEN** `window.turf?.buffer` no existe porque el CDN no cargó
- **THEN** `#run-buffer-btn` está deshabilitado, el estado indica `Turf.js no disponible (verifica conexión)` y el resto del visor continúa funcionando

---

### Requirement: Optional Dissolve
El visor SHALL permitir fusionar las geometrías resultantes del buffer cuando el usuario active `#buffer-dissolve-checkbox`, aplicando `flatten` previamente para cumplir con la restricción de geometría de Turf.

#### Scenario: Buffers remain individual by default
- **WHEN** `dissolve` está desactivado
- **THEN** el resultado conserva una feature por cada entidad de entrada, con sus propiedades originales más `buffer_m`

#### Scenario: Dissolve merges overlapping buffers
- **WHEN** `dissolve` está activado y las geometrías se solapan
- **THEN** el visor aplica `turf.flatten()` y luego `turf.dissolve()`, obteniendo menos polígonos fusionados sin duplicar fuentes ni capas

#### Scenario: Dissolve output limitation is explicit
- **WHEN** el usuario activa `dissolve`
- **THEN** la geometría fusionada no conserva los atributos individuales y cada feature resultante lleva `buffer_m` y `dissolved: true`

---

### Requirement: Buffer Result Visualization and Lifecycle
El visor SHALL mostrar el resultado del análisis como una capa derivada sobre el mapa base y SHALL gestionar su ciclo de vida sin duplicar recursos ni afectar las capas originales.

#### Scenario: Result overlays the basemap
- **WHEN** el análisis termina correctamente
- **THEN** se crea o actualiza `source-buffer-result` y se muestran `buffer-result-fill` y `buffer-result-line` con simbología cian sobre el mapa base

#### Scenario: Recalculation updates in place
- **WHEN** el usuario ejecuta un segundo análisis
- **THEN** se reutiliza `source-buffer-result` mediante `setData()` y no se añaden nuevas fuentes ni subcapas

#### Scenario: Basemap fallback remounts the result
- **WHEN** el mapa cambia de estilo por fallback y ya existe un resultado
- **THEN** el manejador `style.load` vuelve a montar la capa derivada conservando su geometría

#### Scenario: Clear removes the derived layer
- **WHEN** el usuario pulsa `#clear-buffer-btn`
- **THEN** se eliminan `buffer-result-line`, `buffer-result-fill` y `source-buffer-result`, y se deshabilitan limpiar y exportar

#### Scenario: Original viewer components are unaffected
- **WHEN** se usa el panel de buffer
- **THEN** el panel plegable, la leyenda, el popup, la exportación filtrada y el fallback del mapa base conservan su comportamiento, sin errores en consola ni barras de desplazamiento

---

### Requirement: Buffer Result Export and Feedback
El visor SHALL mostrar el progreso del cálculo, deshabilitar los controles durante la operación y permitir exportar el resultado en GeoJSON cuando exista.

#### Scenario: Progress is shown before calculation
- **WHEN** el usuario ejecuta el análisis
- **THEN** el estado muestra `Calculando buffer: 0 / N…`, `aria-busy` es `true` y los controles quedan deshabilitados antes de iniciar el cálculo

#### Scenario: Progress advances in batches
- **WHEN** el cálculo procesa las entidades
- **THEN** el estado se actualiza cada 15 entidades con `Calculando buffer: X / N…` y se cede el hilo entre lotes para mantener la interfaz responsive

#### Scenario: Dissolve progress is shown
- **WHEN** todas las entidades fueron buffereadas y `dissolve` está activo
- **THEN** el estado muestra `Aplicando dissolve…` antes de la unión

#### Scenario: Result state is reported
- **WHEN** el cálculo finaliza correctamente
- **THEN** el estado muestra `Buffer listo: N área(s) (X m)` y se rehabilitan los controles

#### Scenario: Errors are recoverable
- **WHEN** Turf lanza un error durante el análisis
- **THEN** el estado muestra `Error en buffer: …`, los controles se rehabilitan y el mapa sigue utilizable

#### Scenario: Result export is client-side
- **WHEN** el usuario pulsa `#export-buffer-btn` con un buffer calculado
- **THEN** se descarga `buffer_resultado.geojson` construido con `Blob` y `URL.createObjectURL`, sin peticiones a un backend

#### Scenario: Export is disabled without result
- **WHEN** no existe resultado de buffer o hay una operación en curso
- **THEN** `#export-buffer-btn` está deshabilitado
