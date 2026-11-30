# Design: add-cross-filtered-dashboard

## Context

El visor es un único `index.html` sin build. La visibilidad de capas vive hoy en `LAYERS_CONFIG[i].visible`, el estado de carga en `state.layers` (`Map` de `id -> { config, data, sublayerIds, status }`), y `getFilteredFeatures()` recorre `LAYERS_CONFIG` para devolver las features de las capas visibles y listas. Esa misma función alimenta la exportación GeoJSON/Shapefile y el alcance `Filtradas` del buffer. `getAllReadyFeatures()` ignora visibilidad y solo la usa el alcance `Todas` del buffer.

Con 9.208 entidades (107 humedales `MultiPolygon` y 9.101 puntos SINADER), añadir tres gráficos sin centralizar produciría tres conjuntos de features distintos: el mapa mostraría una cosa, los gráficos contarían otra y la exportación una tercera. El objetivo de esta change es que **exista una sola definición de "features filtradas"** y que todos los consumidores reaccionen a un mismo cambio de estado.

Los atributos analíticos disponibles son `ha` y `proceso_humedal_urbano` (Humedales), y `rubro`, `tratamiento_principal`, `toneladas_totales`, `total_declaraciones` y `region` (SINADER). `rol_establecimiento` es constante y `srid` también; se excluyen de agregaciones. Los nombres de región no coinciden entre datasets: `"Aysén del General Carlos Ibáñez del Campo"` frente a `"Aysén del Gral. Carlos Ibañez del Campo"`, e igual con `"Libertador General Bernardo O'Higgins"` / `"Libertador Gral. Bernardo O'Higgins"`; además SINADER incluye `Maule`. Sin normalización, un gráfico por región duplicaría categorías.

## Goals / Non-Goals

- Goals:
  - Un único estado de filtros compartido por mapa, gráficos, exportación y buffer.
  - Tres gráficos aprobados que respondan preguntas agregadas reales.
  - Interacción gráfico → mapa y mapa/filtros → gráficos sin lógica duplicada.
  - Funcionamiento 100 % client-side, con el mapa como elemento visual principal.
- Non-Goals:
  - Añadir backend, base de datos ni servicios de agregación.
  - Modificar los datasets o los `data.js`.
  - Añadir UI de filtros de atributos independiente de los gráficos (los filtros de atributo se activan desde el gráfico; la visibilidad de capas sigue en `#layer-panel`).
  - Reemplazar `getFilteredFeatures()` por implementaciones paralelas en los gráficos.
  - Cambiar la simbología, el popup o el fallback del mapa base.
  - Implementar los gráficos en esta change (solo diseño).

## Dependencia

| Opción | Qué aporta | Coste / riesgo | Veredicto |
|---|---|---|---|
| `chart.js@4.4.7` UMD (`dist/chart.umd.js`) | Gráficos declarativos, global `Chart`, sin build | 205.615 bytes; licencia MIT; verificado en unpkg | **Elegida** |
| Chart.js ESM (`auto/auto.js`) | Menor tamaño | Exige `type="module"` e `import`, rompe el patrón de scripts globales del visor | Descartada |
| Canvas artesanal | Sin dependencias | Tooltips, ejes, leyendas y escalas a mano; alto coste y riesgo | Descartada |
| D3 / Plotly | Más flexibilidad | Mucho mayor peso y complejidad para tres gráficos básicos | Descartada |

**Decisión:** cargar `https://unpkg.com/chart.js@4.4.7/dist/chart.umd.js` con versión fijada, antes del script principal. Si `window.Chart` no existe, `#dashboard-panel` se oculta y muestra `Panel analítico no disponible (verifica conexión)`; el resto del visor continúa igual.

## Estado centralizado (clave del diseño)

### Un único objeto de verdad

`state.filters` será la única fuente de verdad:

```js
state.filters = {
  visibleLayerIds: new Set(LAYERS_CONFIG.filter(c => c.visible !== false).map(c => c.id)),
  region: null,       // null = sin filtro de región
  rubro: null,        // null = sin filtro de rubro
  tratamiento: null   // null = sin filtro de tratamiento principal
};
```

`LAYERS_CONFIG[i].visible` deja de leerse en los handlers: se usa solo como valor inicial. El checkbox de `#layer-list` pasa a ser una vista de `visibleLayerIds`, no el estado.

### Un único selector de datos

`getFilteredFeatures()` se convierte en el **selector único**. Lee `state.filters`, aplica los predicates declarados en `FILTER_FIELDS` y devuelve un array de features. No habrá filtrado dentro de los módulos de gráficos:

- Exportación GeoJSON/Shapefile → `getFilteredFeatures()` (sin cambios de API).
- Buffer con alcance `Filtradas` → `getFilteredFeatures()` (sin cambios de API).
- Gráficos → `getFilteredFeatures()` a través de un único agregador `refreshCharts()`.
- Buffer con alcance `Todas` → `getAllReadyFeatures()`, que sigue ignorando `state.filters` por definición.

### Un único punto de mutación

Toda mutación pasa por `applyFilters(patch)`:

1. Normaliza y valida `patch` (valores `null` liberan el filtro).
2. Actualiza `state.filters` (reemplaza `Set` de visibilidad cuando corresponda).
3. Emite un único evento `filters:change` con una instantánea inmutable.
4. Los suscriptores reaccionan:
   - `syncLayerVisibility()` → aplica visibilidad a las subcapas del mapa.
   - `renderLayerList()` → sincroniza checkboxes.
   - `renderExportControls()` y `renderBufferControls()` → actualizan contadores y botones.
   - `syncMapFilters()` → deriva expresiones MapLibre y aplica `map.setFilter()`.
   - `refreshCharts()` → recalcula agregaciones y llama a `chart.update("none")`.

No se llama a estos suscriptores desde los handlers de gráficos ni de checkboxes: todos los handlers llaman solo a `applyFilters()`. Así una acción en un gráfico actualiza mapa, otros gráficos y controles en un solo ciclo.

### Predicates compartidos y normalización

`FILTER_FIELDS` define, por clave de filtro, el campo GeoJSON y la forma de derivar la expresión de MapLibre:

| Clave de filtro | Campo | Expresión MapLibre |
|---|---|---|
| `region` | `region` (normalizada) | `["==", ["get", "region"], valor]` |
| `rubro` | `rubro` | `["==", ["get", "rubro"], valor]` |
| `tratamiento` | `tratamiento_principal` | `["==", ["get", "tratamiento_principal"], valor]` |

La normalización de región se aplica **una sola vez por llamada**, mediante `normalizeRegion()` y `REGION_ALIASES`, dentro del selector y del agregador; nunca se mutan las features ni `state.layers`. No se añade una propiedad derivada a las features devueltas: la exportación filtrada debe conservar sus 11 campos originales. `syncMapFilters()` usa `regionSourceValues()` para construir una expresión `in` con el valor canónico y sus alias, de modo que un gráfico y el mapa nunca discrepan sobre qué es "Los Lagos" o "Aysén".

`syncMapFilters()` compone la expresión con el filtro de `geometry-type` ya existente en cada subcapa usando `["all", ...]`, sin sobrescribirlo. Cuando un filtro es `null`, se restaura el filtro original de la subcapa.

### Agregación única

`aggregateBy(features, { groupBy, valueField, operation })` es la única función de agregación. Los tres gráficos se declaran como configuración (no como código duplicado):

```js
const DASHBOARD_CHARTS = [
  { id: "humedales-region", source: "humedales", groupBy: "region", normalized: true,
    valueField: "ha", operation: "sum", count: true, type: "bar" },
  { id: "sinader-rubro", source: "sinader", groupBy: "rubro",
    valueField: null, operation: "count", top: 10, type: "bar" },
  { id: "sinader-tratamiento", source: "sinader", groupBy: "tratamiento_principal",
    valueField: "toneladas_totales", operation: "sum", count: true, type: "doughnut" }
];
```

`source` solo declara de qué capa se esperan filas; las features ya vienen filtradas por `getFilteredFeatures()`. El agregador devuelve `{ labels, values, counts }` y formatea los ejes con `Intl.NumberFormat("es-CL")`.

## Interacción gráfico → mapa

Cada gráfico registra un único handler de clic que llama a `applyFilters()` con la clave correspondiente:

- Barra de región → `applyFilters({ region: etiqueta })`; al hacer clic de nuevo en la misma barra, `region: null`. Además ejecuta `map.fitBounds()` sobre la extensión de las features de esa región.
- Barra de rubro → `applyFilters({ rubro: etiqueta })` (toggle) y resaltado de puntos.
- Segmento de tratamiento → `applyFilters({ tratamiento: etiqueta })` (toggle) y resaltado de puntos.

El énfasis en el mapa se implementa como filtrado sobre las propias subcapas: `syncMapFilters()` deriva `["all", filtroDeGeometría, ...atributos]` desde `FILTER_FIELDS` y lo aplica con `map.setFilter()`. Las entidades que no coinciden desaparecen y las coincidentes quedan resaltadas por contraste; en el gráfico de región se añade `map.fitBounds()` sobre la extensión de las features seleccionadas. No se usa `setFeatureState`: exigiría `promoteId` y tocar los `paint` de todas las subcapas, mientras que el filtro derivado sale del mismo `state.filters`. **La misma llamada a `applyFilters()`** produce el cambio en el mapa y el recálculo de los otros gráficos.

Se marcan visualmente las selecciones activas (color del bar o segmento) leyendo `state.filters`, nunca leyendo un estado privado del gráfico. La categoría agregada "Otros" del top 10 no es seleccionable porque representa varios rubros a la vez.

### Restablecimiento

`#reset-filters-btn` llama a `applyFilters()` con todas las capas visibles y `region`, `rubro` y `tratamiento` en `null`. Permite salir de cualquier combinación en un solo clic, incluso con los gráficos colapsados porque la cabecera del panel permanece visible. `renderFilterResetControl()`, suscrito a `filters:change`, deshabilita el botón cuando no hay filtros activos.

## Ciclo de vida y resiliencia

- Los gráficos se crean después de `map.on("load")` y de que `state.layers` tenga al menos una entrada `ready`; hasta entonces el panel muestra `Cargando datos…`.
- Tras `style.load` (fallback del mapa base), `syncMapFilters()` vuelve a aplicar las expresiones sobre las subcapas recreadas; los gráficos no se recrean porque no dependen del estilo.
- Si no hay features filtradas, los gráficos se limpian y muestran `Sin datos para el filtro actual`; no se renderizan ejes vacíos engañosos.
- Si Chart.js no carga, se oculta el panel y se registra un `console.warn`; no se lanza error que detenga el IIFE principal.
- Agregación y `chart.update("none")` ocurren una vez por `filters:change`; no se recalculan en cada frame ni en cada hover. Los tooltips son nativos de Chart.js.

## Decisions

1. **Tres gráficos, no más.** Se priorizan preguntas con variables de cardinalidad manejable y agregaciones honestas. Se descarta `rol_establecimiento` por constante, `srid` por constante y `comuna` por exceso de categorías en el panel inicial.
2. **Doughnut solo para el tratamiento.** Tres categorías (`Eliminación`, `Valorización`, `Recepción y Almacenamiento`) son legibles como proporción de tonelaje; las barras se reservan para rankings.
3. **Top 10 + "Otros" en rubros.** 19 categorías con cola larga; agrupar el resto evita una barra ilegible sin perder el total.
4. **Región normalizada al vuelo.** `normalizeRegion()` se aplica al filtrar y al agregar, sin añadir campos a las features ni tocar los datasets o sus `data.js`; así la exportación conserva sus 11 propiedades originales.
5. **Suscripción, no peticiones dispersas.** Un solo `filters:change` notifica a todos los consumidores. Esto evita el bug clásico de actualizar el mapa pero no los contadores de exportación.
6. **El mapa manda en tamaño.** El panel de gráficos es plegable, se sitúa fuera del contenedor `#map` y nunca reduce su área; Chart.js usa `maintainAspectRatio: false` dentro de un contenedor de altura fija.
7. **Sin backend ni build.** Chart.js se carga como UMD global, al igual que `shpwrite.js` y `turf.min.js`.

## Risks / Trade-offs

- [9.101 puntos SINADER hacen costoso agregar en cada clic] → agregación única sobre el array ya filtrado y `update("none")` → se acepta; es una operación bajo demanda, no continua.
- [Los nombres de región difieren entre capas] → `REGION_ALIASES` compartido en el selector y en el mapa → se documenta para futuras capas.
- [El resaltado por `setFeatureState` exigiría `promoteId` y cambios en los paint] → se usa un `filter` derivado del mismo estado → no se duplica lógica de filtrado.
- [Los filtros de atributo podían quedar "pegados" sin una salida evidente] → botón `Restablecer filtros` siempre visible en la cabecera → se verifica que vuelve a 9.208 entidades y se deshabilita solo.
- [Chart.js puede fallar en `file://` sin conexión] → panel oculto con mensaje → mapa, buffer y exportación intactos.
- [Más UI puede desplazar el mapa] → panel plegable y contenedor de altura fija → se verifica ausencia de scrollbars.

## Criterios de aceptación

- [x] El panel contiene exactamente tres gráficos: humedales por región (`SUM(ha)`), establecimientos por rubro (`COUNT`) y tonelaje por tratamiento (`SUM`).
- [x] `state.filters` es la única fuente de verdad; no existe lógica de filtrado duplicada en los módulos de gráficos.
- [x] `getFilteredFeatures()` es usado por exportación, buffer `Filtradas` y gráficos; `getAllReadyFeatures()` sigue siendo usado solo por buffer `Todas`.
- [x] Ocultar una capa en `#layer-panel` actualiza los tres gráficos y el mapa en un solo `filters:change`.
- [x] Hacer clic en una barra o segmento fija el filtro, resalta/encuadra entidades en el mapa y recalcula los otros dos gráficos.
- [x] Volver a hacer clic en la misma selección la libera (`null`) y restaura el estado anterior.
- [x] Las regiones se normalizan con un alias compartido; no aparecen categorías duplicadas por ortografía.
- [x] Si Chart.js no carga, el panel se oculta con mensaje y el resto del visor funciona.
- [x] Sin features filtradas, los gráficos muestran `Sin datos para el filtro actual`.
- [x] `#reset-filters-btn` restablece capas y atributos en un clic y se deshabilita automáticamente cuando no hay filtros.
- [x] El mapa conserva su tamaño y preeminencia; no hay barras de desplazamiento de página ni errores en consola.
- [x] Los datasets y `data.js` no se modifican.

## Migration Plan

Sin migración de datos. Durante la implementación, `LAYERS_CONFIG[i].visible` se conserva como valor inicial de `state.filters.visibleLayerIds`, de modo que la primera carga es idéntica a la actual. Rollback: retirar el script de Chart.js, `#dashboard-panel`, `state.filters`, `applyFilters()`, las suscripciones y `syncMapFilters()`. Puede archivarse de forma independiente.

## Open Questions

- Resuelto durante la implementación: el filtro de región se aplica a todas las capas. Si la región no existe en una de ellas (por ejemplo, `Maule` en humedales), ese gráfico muestra `Sin datos para el filtro actual` y el mapa oculta sus polígonos; `Restablecer filtros` devuelve el estado completo.
