# Proposal: add-cross-filtered-dashboard

## Why

El visor ya carga dos capas con 9.208 entidades, permite alternar su visibilidad, calcular buffers y exportar el subconjunto visible. Sin embargo, hoy solo ofrece lectura literal: recorrer el popup entidad por entidad. No responde preguntas agregadas que surgen de forma natural al ver el mapa: dónde se concentra la superficie de humedales, qué rubros industriales dominan o qué destino recibe el tonelaje declarado.

La exploración de atributos confirmó que existen campos con valor analítico real (`ha`, `rubro`, `tratamiento_principal`, `toneladas_totales`, `region`) y otros que son identificadores o constantes (por ejemplo, `rol_establecimiento` tiene un único valor en todo el dataset, por lo que no sirve para agrupar). También detectó una trampa de datos: los nombres de región difieren entre capas, de modo que agrupar sin normalizar produciría categorías duplicadas.

## What Changes

- Añadir un panel analítico plegable con tres gráficos aprobados, alimentados por Chart.js 4.4.7 cargado desde CDN con versión fijada.
- Centralizar el estado de filtros en un único objeto en `state`, con visibilidad de capas y selecciones de región/rubro/tratamiento.
- Convertir `getFilteredFeatures()` en el selector único: exportación, buffer con alcance `Filtradas` y gráficos leerán exactamente el mismo conjunto.
- Definir un único punto de mutación (`applyFilters`) que notifica por suscripción al mapa, a los gráficos y a los controles existentes, evitando lógica de filtrado duplicada en cada handler.
- Normalizar `region` una sola vez mediante un mapa de alias compartido, de modo que humedales y SINADER usen la misma categoría.
- Permitir que los gráficos actualicen el mapa: al hacer clic en una barra o segmento se activa el filtro correspondiente, se resaltan/encuadran las entidades y se recalculan los otros dos gráficos.
- Derivar los filtros del mapa (MapLibre `setFilter` sobre las subcapas existentes) desde el mismo objeto de estado, sin escribir predicates distintos.
- Mantener el mapa como elemento visual principal: el panel de gráficos es secundario, plegable y no desplaza ni reduce el lienzo del mapa.
- Si Chart.js no carga, ocultar el panel con un mensaje; el mapa, el buffer y las exportaciones siguen funcionando.

### Exploración analítica y visualizaciones aprobadas

| # | Pregunta | Variable | Agregación | Gráfico recomendado | Interacción posible con el mapa |
|---|---|---|---|---|---|
| 1 | ¿Dónde se concentra la superficie de humedales urbanos? | `region` + `ha` (Humedales) | `SUM(ha)` por región, `COUNT` de humedales en tooltip | Barra horizontal ordenada (15 regiones) | Clic en barra → `fitBounds` a la extensión de esa región y resaltar sus polígonos; actualiza los otros gráficos |
| 2 | ¿Qué rubros concentran la actividad industrial declarada? | `rubro` (SINADER) | `COUNT(id_vu)` por rubro, tooltip con `SUM(toneladas_totales)` | Barra horizontal del top 10 más "Otros" | Clic en barra → resaltar/filtrar los puntos de ese rubro; recalcula el resto del dashboard |
| 3 | ¿Qué destino recibe la mayor masa de residuos declarada? | `tratamiento_principal` + `toneladas_totales` | `SUM(toneladas_totales)` por tratamiento, con `COUNT` | Doughnut de 3 segmentos | Clic en segmento → resaltar puntos por tratamiento y fijar el filtro compartido |

### Variables evaluadas y descartadas

- `rol_establecimiento`: 9.101 de 9.101 features tienen el mismo valor ("Generador Industrial"). Agrupar por él produciría un solo sector; se mantiene en el popup, no en gráficos.
- `srid`: constante (`EPSG: 4326`).
- `objectid`, `cod_humedal`, `nombre_humedal`, `resolucion`, `id_vu`, `nombre_establecimiento`, `razon_social`, URLs: alta cardinalidad o texto libre; útiles como búsqueda, no como ejes de agregación.
- `comuna` (65 y 315 valores): candidata futura, pero con 9.101 puntos generaría gráficos ilegibles; se prefiere `region` para el panel inicial.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: panel analítico cross-filtrado, estado de filtros compartido e interacción gráfico → mapa.

## Impact

- Código: `index.html` (script de Chart.js, `#dashboard-panel`, state de filtros, selector único, suscripciones, agregadores y montaje de gráficos).
- Dependencias: una nueva librería CDN fijada en `chart.js@4.4.7` (`dist/chart.umd.js`, 205.615 bytes, global `Chart`). Se conservan `shp-write@0.4.3` y `@turf/turf@7.4.0`.
- Datos: sin cambios en `Humedales_Urbanos.*` ni `SINADER_Establecimientos.*`; los agregadores trabajan sobre copias derivadas del conjunto filtrado.
- UI: panel plegable adicional, subordinado al mapa; sin alterar los `id` existentes ni el colapso `Ocultar`/`Capas`.
- Backend: ninguno; agregación, render y filtrado ocurren en el navegador.
- Relación: asume aplicadas las changes `add-secondary-spatial-layer`, `export-filtered-features` y `add-buffer-analysis`.
- Specs: delta en `openspec/changes/add-cross-filtered-dashboard/specs/viewer/spec.md`.
