# Design: instanciando-base-map

## Context

`index.html` ya incluye MapLibre GL JS v4.7.1 vía CDN, el CSS del motor, un contenedor `#map` con `h-full w-full`, `NavigationControl`, un catálogo `LAYERS_CONFIG` vacío y una cadena de fallback de estilos (vectorial → OSM raster → fondo neutro). La instancia se crea con `PRIMARY_STYLE_URL` (`positron`) e `INITIAL_VIEW` (Ciudad de México, zoom 5). Ver `proposal.md` para la motivación.

## Goals / Non-Goals

- Goals: definir el estilo oscuro, la vista inicial de Chile y la ocupación del viewport como comportamientos verificables.
- Non-Goals: crear una nueva instancia de MapLibre, añadir dependencias, modificar el panel de capas, alterar la lógica de capas GeoJSON ni cambiar los estilos de respaldo.

## Decisions

- **Estilo base oscuro:** usar `https://tiles.openfreemap.org/styles/dark`. Mantiene el mismo proveedor sin API key que el estilo actual y preserva la cadena de fallback existente. Alternativa descartada: CARTO dark-matter (introduce un proveedor nuevo y otra superficie de fallo); descartado también un estilo local (rompe el principio *Zero-Server* y el documento único).
- **Vista inicial:** fijar centro `[-71.5430, -35.6751]` y zoom `4` en la configuración existente. Alternativa descartada: calcular el centro desde los límites del GeoJSON, que dependería de la capa y no garantizaría Chile con el catálogo vacío.
- **Interacción con capas:** no tocar el `fitBounds` existente. Si se configura una capa, su ajuste de límites puede reemplazar la vista inicial; queda documentado en la spec.
- **Contenedor:** reutilizar `#map` con sus clases actuales dentro de `body h-dvh w-screen overflow-hidden`. Alternativa descartada: envolver el mapa en un contenedor nuevo, que añadiría layout innecesario y podría desplazar el panel flotante.
- **Panel lateral:** sin cambios de markup, IDs, clases ni controladores. El texto de estado se mantiene como `Mapa base: Vectorial`, que sigue siendo válido para un estilo vectorial oscuro.

## Risks / Trade-offs

- [El estilo oscuro no carga por red o proveedor] → se conserva el fallback automático a OSM raster y luego a fondo neutro; el contraste puede cambiar temporalmente a claro.
- [Una capa configurada desplaza la vista de Chile] → comportamiento existente y cubierto por un escenario de la spec; no se modifica.
- [Zoom 4 puede resultar amplio en pantallas pequeñas] → es el valor solicitado y el usuario puede ajustarlo con los controles existentes.

## Migration Plan

Sin migración de datos ni de despliegue: se editan dos constantes en `index.html` y se publica el archivo único en GitHub Pages. Rollback: restaurar los valores anteriores de `PRIMARY_STYLE_URL` e `INITIAL_VIEW`.
