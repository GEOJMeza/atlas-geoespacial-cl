# Tasks

## 1. Exploración y dependencia

- [x] 1.1 Inspeccionar la arquitectura actual y el dataset: 107 `MultiPolygon` de humedales (~79.391 vértices, 3,69 MB) y, tras la integración SINADER, 9.101 `Point` adicionales (9.208 entidades en total).
- [x] 1.2 Medir buffer y dissolve en navegador con Turf 7.4.0 sobre la capa de humedales y documentar los tiempos en `design.md`; posteriormente validar el flujo real con las 9.208 entidades.
- [x] 1.3 Confirmar que `turf.dissolve` rechaza `MultiPolygon` y documentar `turf.flatten()` previo como optimización necesaria por corrección.
- [x] 1.4 Evaluar Web Workers, simplificación y caché; documentar que no son necesarios porque el procesamiento por lotes ya cede el hilo y el análisis es bajo demanda.

## 2. UI y controles

- [x] 2.1 Añadir `#buffer-panel` dentro de `#layer-panel`, tras `#export-panel`, con `#buffer-distance-input`, `#buffer-scope-select`, `#buffer-dissolve-checkbox`, `#run-buffer-btn`, `#clear-buffer-btn`, `#buffer-status` y `#export-buffer-btn`.
- [x] 2.2 Aplicar estilo clay propio y `:focus-visible` sin alterar los `id` existentes ni el colapso `Ocultar`/`Capas`. Verificado: sin barras de desplazamiento de página.
- [x] 2.3 Implementar validación de distancia finita positiva y deshabilitar ejecutar/exportar/limpiar cuando no haya features, Turf no esté disponible o haya una operación en curso.

## 3. Motor de análisis

- [x] 3.1 Cargar `https://unpkg.com/@turf/turf@7.4.0/turf.min.js` con versión fijada y proteger el acceso con `window.turf?.buffer`.
- [x] 3.2 Implementar `getAllReadyFeatures()` desde `state.layers`, ignorando visibilidad pero exigiendo `status === "ready"`.
- [x] 3.3 Implementar `runBufferAnalysis()` con `turf.buffer(feature, distance, { units: "meters", steps: 16 })` por entidad, en lotes de 15 con `yieldToMain()`.
- [x] 3.4 Implementar `dissolve` opcional con `flattenPolygonsForDissolve()` (`turf.flatten`) y `turf.dissolve(flat)`, sin `propertyName`.
- [x] 3.5 Guardar `state.bufferResult` como `FeatureCollection`, fuera de `LAYERS_CONFIG` y `state.layers`, con `buffer_m` en cada feature y `dissolved: true` cuando corresponde.

## 4. Visualización y ciclo de vida

- [x] 4.1 Añadir `mountBufferLayerOnMap()` con `source-buffer-result` y las subcapas `buffer-result-fill` / `buffer-result-line` (relleno cian y línea discontinua), sin tocar las capas originales.
- [x] 4.2 Exigir `state.mapReady && map.isStyleLoaded()` y reutilizar `setData()` si el source ya existe. Verificado: un solo `addSource` tras dos ejecuciones.
- [x] 4.3 Implementar `clearBufferResult()` eliminando las dos subcapas y el source. Verificado: `removeLayer=2`, `removeSource=1`.
- [x] 4.4 Invocar `mountBufferLayerOnMap()` desde el manejador `style.load` existente para recuperar la capa tras fallback.

## 5. Feedback y exportación

- [x] 5.1 Mostrar `Calculando buffer: X / N…`, marcar `aria-busy` y deshabilitar controles antes de ceder un frame con `requestAnimationFrame`. Verificado: 617 actualizaciones de progreso en la corrida de 9.208 entidades.
- [x] 5.2 Mostrar `Aplicando dissolve…` y, al terminar, `Buffer listo: N área(s) (X m)` o `Error en buffer: …`, rehabilitando los controles. Verificado: 2.545 áreas tras dissolve sobre 9.208 buffers, sin errores en consola.
- [x] 5.3 Implementar `exportBufferGeoJson()` con `downloadBlob(..., "buffer_resultado.geojson")`, deshabilitado sin resultado. Verificado: archivo de 29.013.293 bytes, `FeatureCollection` con 9.208 features y propiedades originales más `buffer_m`.

## 6. Validación final

- [x] 6.1 Validar la estructura de la change manualmente (no hay CLI de OpenSpec instalada).
- [x] 6.2 Pasada real en Microsoft Edge headless sobre `file:///C:/APP_OT/index.html`: distancia inválida, alcances filtrado/todas, dissolve, visualización, recálculo sin duplicados, limpieza, exportación y ausencia de errores/barras de desplazamiento.
- [x] 6.3 Confirmar que los datasets no se modifican y que la exportación filtrada previa sigue intacta (9.208 entidades listas para exportar).

> Evidencia: `buffer_resultado.geojson` con 9.208 features (9.204 `Polygon` + 4 `MultiPolygon`), 11 propiedades originales más `buffer_m: 500`, 29.013.293 bytes. La capa visible/oculta se respeta en el alcance `Filtradas` y se ignora en `Todas`. Los datasets no se modificaron.
