# Tasks

## 1. Exploración analítica (completada en la propuesta)

- [x] 1.1 Inventariar atributos de `Humedales_Urbanos.geojson` (107 features) y `SINADER_Establecimientos.geojson` (9.101 features), documentando cardinalidad, nulos y rangos.
- [x] 1.2 Descartar variables sin valor agregado (`rol_establecimiento` y `srid` constantes; identificadores y URLs de alta cardinalidad).
- [x] 1.3 Detectar la discrepancia de nombres de región entre capas y proponer normalización centralizada.
- [x] 1.4 Proponer exactamente tres visualizaciones con pregunta, variable, agregación, gráfico e interacción con el mapa; aprobarlas en `proposal.md`.

## 2. Dependencia y UI

- [x] 2.1 Cargar `https://unpkg.com/chart.js@4.4.7/dist/chart.umd.js` con versión fijada, antes del script principal, sin añadir módulos ni build.
- [x] 2.2 Añadir `#dashboard-panel` plegable, subordinado a `#map`, con tres contenedores de altura fija y sin reducir el área del mapa ni generar scrollbars.
- [x] 2.3 Implementar fallback: si `window.Chart` no existe, ocultar el panel con `Panel analítico no disponible (verifica conexión)` y dejar el resto del visor intacto.

## 3. Estado centralizado

- [x] 3.1 Crear `state.filters` con `visibleLayerIds`, `region`, `rubro` y `tratamiento`, inicializado desde `LAYERS_CONFIG[i].visible`.
- [x] 3.2 Implementar `applyFilters(patch)` como único punto de mutación, con emisión de un evento `filters:change` y snapshot inmutable.
- [x] 3.3 Migrar el toggle de `#layer-list` para que llame a `applyFilters({ visibleLayerIds })` en lugar de mutar `config.visible` directamente.
- [x] 3.4 Convertir `getFilteredFeatures()` en el selector único, leyendo `state.filters`; verificar que exportación y buffer `Filtradas` conservan su API y su conteo de 9.208 entidades.
- [x] 3.5 Definir `FILTER_FIELDS` y `REGION_ALIASES`, y añadir `region_normalizada` solo en copias derivadas, sin mutar `state.layers` ni los datasets.

## 4. Agregación y gráficos

- [x] 4.1 Implementar `aggregateBy(features, { groupBy, valueField, operation, top })` como única función de agregación, con formato `es-CL`.
- [x] 4.2 Declarar los tres gráficos en `DASHBOARD_CHARTS`: humedales por región (`SUM(ha)` + `COUNT`), establecimientos por rubro (`COUNT` top 10 + "Otros" con `SUM(toneladas_totales)` en tooltip) y tonelaje por tratamiento (`SUM(toneladas_totales)` doughnut + `COUNT`).
- [x] 4.3 Implementar `refreshCharts()` suscrito a `filters:change`, usando `chart.update("none")` y `Sin datos para el filtro actual` cuando el conjunto esté vacío.
- [x] 4.4 Marcar visualmente las selecciones activas leyendo `state.filters`, no un estado privado de Chart.js.

## 5. Interacción con el mapa

- [x] 5.1 Registrar un único handler de clic por gráfico que llame a `applyFilters()` con `region`, `rubro` o `tratamiento`, con toggle a `null` al repetir la selección.
- [x] 5.2 Implementar `syncMapFilters()` suscrito a `filters:change`, derivando expresiones MapLibre desde `FILTER_FIELDS` y componiéndolas con el filtro `geometry-type` existente mediante `["all", ...]`.
- [x] 5.3 Resaltar/encuadrar las entidades seleccionadas (`setFeatureState` o filtro derivado del mismo estado) y ejecutar `map.fitBounds()` en el gráfico de región.
- [x] 5.4 Volver a aplicar `syncMapFilters()` tras `style.load` para sobrevivir al fallback del mapa base.

## 6. Validación final (pendiente; esta change no se implementa todavía)

- [x] 6.1 Verificar que una ocultación de capa actualiza mapa, tres gráficos, contador de exportación y controles de buffer en un solo `filters:change`.
- [x] 6.2 Verificar que un clic en cada gráfico actualiza el mapa y recalcula los otros dos, y que el segundo clic libera el filtro.
- [x] 6.3 Verificar la normalización de región: sin categorías duplicadas y con `Maule` presente solo en SINADER.
- [x] 6.4 Verificar fallback sin Chart.js, ausencia de errores en consola y de barras de desplazamiento.
- [x] 6.5 Confirmar que los datasets y `data.js` no se modifican y que la exportación y el buffer siguen operando con 9.208 entidades.
- [x] 6.6 Verificar `#reset-filters-btn`: restaura 9.208 entidades, deshabilita el botón cuando no hay filtros y sigue accesible con los gráficos colapsados.
- [x] 6.7 Verificar el montaje diferido de la capa SINADER: `ensureLayerMounted()` reintenta en `idle` si el estilo aún se estabilizaba al cargar la primera capa; 9.101 puntos renderizados y dos fuentes GeoJSON activas.
- [x] 6.8 Verificar colores por rubro: `RUBRO_COLORS` compartido por la expresión `match` de MapLibre, la leyenda y el gráfico; 21 entradas con colores distintos y 11 colores en el ranking (10 rubros + `Otros`).
- [x] 6.9 Verificar presentación vertical de los tres gráficos: una sola columna, panel angosto, desplazamiento interno del panel y ausencia de barras de desplazamiento en la página.

> Evidencia (Edge headless, `file:///C:/APP_OT/index.html`): 15 regiones / 11.606,56 ha; 11 barras de rubro (top 10 + "Otros") / 9.101 establecimientos; 3 segmentos de tratamiento / 11.517.611,74 t. Ocultar humedales → 9.101 entidades y gráfico de región vacío; restablecer → 9.208. Clic en `Metropolitana de Santiago` → 4.262 entidades, 4.251 establecimientos en el gráfico de rubro y expresión `["all", ...]` aplicada al mapa; segundo clic → 9.208. Clic en rubro `Otras actividades` → 1.968 entidades y gráfico de región vacío. Buffer bajo ese filtro → 1.968 áreas a 100 m. Sin errores en consola ni scrollbars.
