# Design: simbologia-tipo-proceso

## Context

`addGeometryAgnosticLayers` crea hoy `fill`, `line` y `circle` con un color fijo tomado de `LAYERS_CONFIG`, y `LAYERS_CONFIG` está vacía. El GeoJSON de humedales tiene 107 features `MultiPolygon` y el campo `proceso_humedal_urbano` con dos valores sin nulos: `Municipal` (74) y `de Oficio` (33). El mapa base ya es oscuro. Ver `proposal.md` para la motivación.

## Goals / Non-Goals

- Goals: colorear los humedales por tipo de proceso, hacer visible esa categoría en el visor y explicarla con una leyenda.
- Non-Goals: simbología por año de resolución, filtros por año, modificar el GeoJSON, añadir clustering, cambiar el mapa base ni alterar el panel de capas existente.

## Decisions

- **Expresión de color:** usar una expresión `match` de MapLibre sobre `["get", "proceso_humedal_urbano"]` dentro de `fill-color`, `line-color` y `circle-color`, con color por defecto `#94a3b8` para valores no mapeados. Se conservan `fill-opacity: 0.3`, `line-width: 2` y el estilo de círculo actual. Alternativa descartada: crear una capa por proceso (duplica fuentes y rompe el patrón agnóstico a la geometría).
- **Configuración declarativa:** ampliar las entradas de `LAYERS_CONFIG` con `colorProperty` y `colorMap` opcionales. Si no están presentes, se mantiene el color fijo `color`. Alternativa descartada: endurecer los dos valores en la función de renderizado; pierde extensibilidad y contradice el catálogo declarativo del proyecto.
- **Paleta:** `Municipal -> #22d3ee` (celeste) y `de Oficio -> #fbbf24` (ámbar), con fallback neutro `#94a3b8`. Contraste suficiente sobre el base oscuro y distinción clara entre las dos clases. Se descarta reproducir los colores claros del panel para no perder lectura sobre el mapa.
- **Leyenda:** nuevo elemento flotante en `bottom-left`, independiente de `#layer-panel`, con una fila por categoría. Se muestra u oculta junto con la capa de humedales. Alternativa descartada: insertarla dentro del panel, que alteraría un componente existente y su comportamiento de colapso.
- **Registro de capa:** añadir una entrada única con `url: "./Humedales_Urbanos.geojson"`, `name: "Humedales Urbanos"`, `visible: true` y el mapeo anterior. El `fitBounds` existente puede reemplazar la vista inicial de Chile; está documentado en la spec vigente y no se modifica.
- **Carga de datos:** generar `Humedales_Urbanos.data.js` con `window.HUMEDALES_GEOJSON = {...}` y cargarlo con `<script src>`; la capa declara `dataGlobal: "HUMEDALES_GEOJSON"` y `loadLayerData` usa esa variable antes de intentar `fetch`. Alternativa descartada: depender solo de `fetch`, que falla con `file://` por CORS (origen `null`) al abrir el HTML desde disco. Se acepta la duplicación del GeoJSON (~3,7 MB) como coste de que funcione tanto en local como en GitHub Pages.

## Risks / Trade-offs

- [GeoJSON de 3,7 MB y ~79k vértices] → puede afectar el renderizado inicial → se mantiene una sola fuente GeoJSON y las tres subcapas actuales, sin añadir capas por categoría.
- [El `fitBounds` aleja la vista de Chile al cargar la capa] → comportamiento ya previsto → se documenta en la spec; no se altera.
- [Colores saturados sobre base oscuro] → el relleno mantiene opacidad 0,3 y el borde define el contorno → se verifica visualmente.
- [Copia duplicada del GeoJSON en `data.js`] → puede quedar desactualizada si cambia el `.geojson` → regenerar `Humedales_Urbanos.data.js` desde el GeoJSON cuando este cambie.

## Migration Plan

Sin migración de datos. Rollback: retirar la entrada de `LAYERS_CONFIG`, el elemento de leyenda y la rama de mapeo en `addGeometryAgnosticLayers`, volviendo al color fijo. La change puede archivarse de forma independiente de `instanciando-base-map`.
