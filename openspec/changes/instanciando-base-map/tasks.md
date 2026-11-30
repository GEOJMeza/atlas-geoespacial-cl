# Tasks

## 1. Configuración inicial del mapa

- [x] 1.1 Reemplazar `PRIMARY_STYLE_URL` por `https://tiles.openfreemap.org/styles/dark` en `index.html`; verificar que `RASTER_FALLBACK_STYLE`, `BLANK_FALLBACK_STYLE` y `switchToFallbackStyle` permanecen sin cambios.
- [x] 1.2 Actualizar `INITIAL_VIEW` a `center: [-71.5430, -35.6751]` y `zoom: 4`; verificar que la instancia de `maplibregl.Map` sigue creándose con `container: "map"`.
- [x] 1.3 Confirmar que `#map` conserva `class="h-full w-full"` y `body` conserva `h-dvh w-screen overflow-hidden`, sin contenedores nuevos; verificar que no se modifican `#layer-panel`, `#toggle-panel-btn`, `#basemap-status`, `LAYERS_CONFIG` ni la lógica de capas.

## 2. Verificación integrada

- [x] 2.1 Abrir `index.html` y comprobar que carga el estilo oscuro de OpenFreeMap sin API key, con estado `Mapa base: Vectorial` y sin errores en consola.
- [x] 2.2 Comprobar en consola que `map.getCenter()` es aproximadamente `[-71.5430, -35.6751]` y que `map.getZoom()` es `4` con `LAYERS_CONFIG` vacío.
- [x] 2.3 Redimensionar la ventana y confirmar que el canvas cubre el viewport sin barras de desplazamiento y que el panel sigue en la misma posición y colapsable.
- [x] 2.4 Simular el fallo del estilo principal y confirmar la degradación automática a OSM raster y luego a fondo neutro, con sus estados actualizados.
- [x] 2.5 Probar una capa GeoJSON temporal en `LAYERS_CONFIG`, verificar que se montan las subcapas, que el checkbox alterna la visibilidad y que `fitBounds` sigue funcionando; retirar la capa temporal al finalizar.
