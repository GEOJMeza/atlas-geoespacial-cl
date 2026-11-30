# Tasks

## 1. Simbología y capa de humedales

- [x] 1.1 Añadir la entrada de `Humedales Urbanos` en `LAYERS_CONFIG` con `url: "./Humedales_Urbanos.geojson"`, `visible: true`, `colorProperty: "proceso_humedal_urbano"` y `colorMap` (`Municipal: #22d3ee`, `de Oficio: #fbbf24`); verificar que el panel lista la capa con checkbox activo.
- [x] 1.2 Extender `addGeometryAgnosticLayers` para usar una expresión `match` en `fill-color`, `line-color` y `circle-color` cuando exista `colorProperty`/`colorMap`, con fallback `#94a3b8`; verificar con `getPaintProperty` que las subcapas contienen la expresión y que las capas sin mapeo siguen usando `color`.
- [x] 1.3 Añadir la leyenda flotante en `bottom-left` con las dos categorías y sus colores, sin tocar `#layer-panel`; verificar que no genera scroll y que inicialmente es visible junto con la capa.
- [x] 1.4 Generar `Humedales_Urbanos.data.js` con `window.HUMEDALES_GEOJSON`, cargarlo con `<script src>` y declarar `dataGlobal` en la capa; verificar que se abre con `file://` sin errores de `fetch`.

## 2. Verificación integrada

- [x] 2.1 Abrir el visor y comprobar que la capa carga, muestra ambos colores en el mapa y la leyenda coincide; verificar ausencia de errores en consola.
- [x] 2.2 Alternar el checkbox de la capa y confirmar que las tres subcapas cambian de visibilidad, que la leyenda se oculta/muestra y que los colores por proceso se conservan.
- [x] 2.3 Verificar con un feature de prueba que un valor de proceso no mapeado cae en `#94a3b8` sin errores; retirar el feature de prueba al finalizar.
- [x] 2.4 Redimensionar la ventana y confirmar que la leyenda permanece en el viewport, el panel de capas sigue intacto y no aparecen barras de desplazamiento.
- [x] 2.5 Confirmar que `resolucion` no interviene en expresiones de color, filtros ni leyenda, y que el mapa base oscuro y su fallback siguen funcionando.
- [x] 2.6 Abrir `index.html` directamente con `file://` y confirmar que la capa se monta, el panel muestra `Humedales Urbanos` sin `Error` y no aparece `Failed to fetch` en consola.
