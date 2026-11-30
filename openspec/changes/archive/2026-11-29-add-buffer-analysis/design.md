# Design: add-buffer-analysis

## Context

El visor ya separa datos (`LAYERS_CONFIG`) de simbología (`SYMBOLOGY_CONFIG`), mantiene las cargas en `state.layers`, dispone de `getFilteredFeatures()` para exportar solo capas visibles y descarga archivos con `downloadBlob()`. Todo vive en un único `index.html` sin build.

Tras la integración de la capa secundaria, el visor expone 9.208 entidades listas: 107 `MultiPolygon` de `Humedales Urbanos` (~79.391 vértices, 3,69 MB) y 9.101 `Point` de `Establecimientos SINADER 2024`. Turf 7.4.0 resuelve el análisis en el cliente; una limitación importante verificada es que `turf.dissolve` solo acepta `FeatureCollection<Polygon>` y rechaza `MultiPolygon`, por lo que el flujo con dissolve debe pasar primero por `turf.flatten()`.

## Goals / Non-Goals

- Goals:
  - Permitir una distancia positiva en metros.
  - Ejecutar el buffer sobre todas las entidades listas o solo sobre las filtradas.
  - Ofrecer `dissolve` opcional.
  - Visualizar el resultado sobre el mapa base sin romper las capas originales.
  - Exportar el resultado como GeoJSON.
  - Mostrar progreso y deshabilitar controles durante el cálculo.
- Non-Goals:
  - Añadir backend, PostGIS ni servicios remotos.
  - Modificar los datasets fuente ni los `data.js`.
  - Exportar el resultado a Shapefile (la exportación SHP existente sigue siendo para las capas originales).
  - Implementar un algoritmo de buffer propio.
  - Añadir Web Workers, simplificación previa ni caché persistente (ver sección de optimizaciones).

## Dependencia

| Opción | Qué aporta | Coste / riesgo | Veredicto |
|---|---|---|---|
| `@turf/turf@7.4.0` UMD (`turf.min.js`) | `buffer`, `flatten`, `dissolve` bajo un global `turf` | 547.400 bytes minificados; licencia MIT | **Elegida** |
| `@turf/buffer` + `@turf/dissolve` sueltos | Solo lo necesario | Publican ESM/CJS, **no bundle UMD**; exigiría `type="module"`, module loader o build, rompiendo el patrón de script global del visor | Descartada |
| Buffer artesanal | Sin dependencias | Proyección geodésica, offsets y auto-intersecciones; alto riesgo de geometrías inválidas | Descartada |
| PostGIS / servicio | Mejor rendimiento masivo | Rompe requisito client-side | Descartada |

**Decisión:** cargar únicamente `https://unpkg.com/@turf/turf@7.4.0/turf.min.js` con versión fijada, antes del script principal. Se usa el bundle completo porque es la única forma de tener `buffer`, `flatten` y `dissolve` con el patrón actual de `<script>` global y sin añadir build. Su tamaño es comparable al de `shpwrite.js` (~0,55 MB) y no requiere dependencias adicionales en el HTML.

Si el CDN falla o `window.turf?.buffer` no existe, `#run-buffer-btn` queda deshabilitado con el mensaje `Turf.js no disponible (verifica conexión)`; el resto del visor sigue funcionando.

## Análisis de rendimiento real

### Micro-benchmark inicial (solo humedales, 107 features)

Mediciones en Microsoft Edge headless con Turf 7.4.0 sobre el dataset original de 107 `MultiPolygon`:

| Operación | Entidades | Tiempo | Vértices de salida |
|---|---:|---:|---:|
| Buffer 100 m | 107 | 740 ms | 67.954 |
| Buffer 500 m | 107 | 1.944 ms | 27.042 |
| Buffer 5.000 m | 107 | 1.441 ms | 10.994 |
| Buffer 500 m (mitad filtrada) | 53 | 836 ms | 11.834 |
| `flatten + dissolve` tras 500 m | 107 → 111 → 83 | 459 ms | 24.937 |
| `flatten + dissolve` tras 5.000 m | 107 → 107 → 53 | 174 ms | 7.185 |

Este análisis descartó Web Workers: el peor caso era ~2,4 s y mover Turf al worker exigiría serializar 3,69 MB sin beneficio perceptible.

### Validación con el dataset completo (9.208 features)

La integración posterior de SINADER elevó el volumen a 9.208 entidades, por lo que el algoritmo se ejecuta feature por feature en lotes de 15 y cede el hilo entre lotes. Medición real en Edge headless sobre `file:///C:/APP_OT/index.html`, a 500 m con alcance `Todas`:

| Operación | Entidades de entrada | Resultado | Tiempo medido | Observación |
|---|---:|---:|---:|---|
| Buffer 500 m | 9.208 | 9.208 áreas | 5.913 ms | 617 actualizaciones de progreso; una sola fuente creada |
| Recálculo 500 m | 9.208 | 9.208 áreas | 6.495 ms | Sin nuevas fuentes ni subcapas |
| Buffer 500 m + `flatten + dissolve` | 9.208 | 2.545 áreas | 46.666 ms | La unión concentra ~40 s en una sola llamada sincrónica |
| Exportación GeoJSON | 9.208 | 29.013.293 bytes | — | 9.204 `Polygon` + 4 `MultiPolygon` |

> Nota: la fase de buffer ya no bloquea la interfaz porque cede el hilo entre lotes y muestra progreso real. La fase de `dissolve` sí es una llamada sincrónica de ~40 s: el mensaje `Aplicando dissolve…` se pinta antes, pero el hilo queda ocupado hasta terminar. Se acepta por ser una acción explícita y bajo demanda; si el dissolve se volviera un flujo frecuente, el siguiente paso sería mover **solo esa fase** a un Web Worker.

## Optimizaciones realmente necesarias

| Optimización | ¿Necesaria? | Motivo |
|---|---|---|
| `turf.flatten()` antes de `dissolve()` | **Sí** | Corrección, no rendimiento: `dissolve` rechaza `MultiPolygon` y las geometrías de entrada lo son |
| Procesar en lotes de 15 con `yieldToMain()` | **Sí** | Con 9.208 entidades permite pintar el progreso y mantener la UI responsive sin mover Turf a otro hilo |
| Reutilizar `source-buffer-result` con `setData()` | **Sí** | Evita duplicar fuentes/subcapas al recalcular y tras `style.load` |
| Ceder un frame con `requestAnimationFrame` | **Sí** | UX: permite pintar `Calculando buffer…` antes del primer lote |
| Fijar versión del CDN | **Sí** | Reproducibilidad; Turf cambia API entre versiones |
| Web Worker | No (fase de buffer sí se resuelve con lotes) | El buffer cede el hilo cada 15 entidades; el dissolve bloquea ~40 s pero es bajo demanda. Serializar ~30 MB y duplicar Turf en un worker no compensa hoy |
| Simplificación previa | No | Turf/JSTS ya reduce vértices en distancias medianas/grandes y simplificar antes alteraría la precisión |
| IndexedDB / caché persistente | No | El análisis es bajo demanda; no hay recálculos automáticos |
| CDN de paquetes sueltos | No | No ofrecen UMD; añadiría complejidad de módulos sin ahorro relevante frente a 547 KB |

## Decisions

1. **Distancia y unidades.** Campo numérico `#buffer-distance-input` en metros, `min="1"`, `step="50"`, valor inicial `500`. Se valida `Number.isFinite(distance) && distance > 0`; se invoca `turf.buffer(feature, distance, { units: "meters", steps: 16 })` por entidad. No se impone un techo arbitrario.

2. **Alcance.** `Filtradas` reutiliza `getFilteredFeatures()`. `Todas` recorre `LAYERS_CONFIG` y toma `entry.data.features` de toda entrada con `status === "ready"` mediante `getAllReadyFeatures()`, ignorando `visible`. Si el alcance elegido no tiene features, `#run-buffer-btn` se deshabilita y se muestra `Sin entidades disponibles para buffer`.

3. **Dissolve.** Si está activo, se aplica `flattenPolygonsForDissolve(resultCollection)` (usa `turf.flatten()` y filtra a `Polygon`) y luego `turf.dissolve(flat)` sin `propertyName`. La salida disuelta no conserva los atributos individuales; cada feature lleva `buffer_m` y `dissolved: true`. Sin dissolve, cada feature conserva sus propiedades originales más `buffer_m`.

4. **Estado del resultado.** Se guarda en `state.bufferResult` como un `FeatureCollection` derivado, fuera de `LAYERS_CONFIG` y de `state.layers`. Así la exportación filtrada existente no empieza a exportar buffers y el panel de capas original no cambia.

5. **Simbología.** Se crean directamente `buffer-result-fill` (relleno `#06b6d4`, opacidad 0,22) y `buffer-result-line` (línea `#0e7490`, ancho 2, guion `[3, 2]`) sobre `source-buffer-result`. No se añade una entrada a `SYMBOLOGY_CONFIG` porque es una capa derivada, no una capa declarada en el catálogo de datos.

6. **Ciclo de vida.** `mountBufferLayerOnMap()` exige `state.mapReady && map.isStyleLoaded()`. Si `source-buffer-result` ya existe, usa `setData(state.bufferResult)`; si no, crea el source y las subcapas. `clearBufferResult()` elimina subcapas y source, y vacía el estado. El manejador `style.load` existente llama a `mountBufferLayerOnMap()` para recuperar la capa tras cualquier fallback del mapa base.

7. **Feedback.** `runBufferAnalysis()` deshabilita ejecutar/exportar/limpiar, marca `aria-busy="true"` y muestra `Calculando buffer: 0 / N…` antes de ceder un frame con `waitForPaint()`. Cada lote actualiza el contador y cede con `yieldToMain()`. Con dissolve se muestra `Aplicando dissolve…`. Al terminar muestra `Buffer listo: N área(s) (X m)`; los errores se muestran como `Error en buffer: …` sin romper el mapa.

8. **Exportación.** `exportBufferGeoJson()` serializa `state.bufferResult` con `Blob` y reutiliza `downloadBlob(..., "buffer_resultado.geojson")`. El botón permanece deshabilitado mientras no haya resultado o haya una operación en curso.

9. **UI.** `#buffer-panel` dentro de `#layer-panel`, después de `#export-panel`, con estilos clay en cian y `:focus-visible`, sin tocar los `id` existentes ni el colapso `Ocultar`/`Capas`.

## Risks / Trade-offs

- [El volumen pasó de 107 a 9.208 entidades] → procesamiento por lotes con progreso real (~6 s) → se acepta para una acción explícita del usuario.
- [El dissolve bloquea el hilo ~40 s] → mensaje `Aplicando dissolve…` pintado antes de la unión → se acepta por ser opcional y bajo demanda; se documenta como limitación conocida.
- [El CDN de Turf puede fallar] → botón de ejecución deshabilitado con mensaje → el resto del visor y la exportación previa siguen funcionando.
- [El dissolve elimina atributos] → se documenta en el estado de cada feature → se considera comportamiento esperado de una unión.
- [Buffers de distancias grandes pueden degradar precisión en latitudes altas] → se documenta como limitación de Turf → no se añade reproyección propia.
- [La capa derivada no entra en `state.layers`] → requiere un `mountBufferLayerOnMap()` explícito en `style.load` → se acepta para no alterar la exportación filtrada existente.

## Criterios de aceptación

- [x] A 500 m con alcance filtrado, se generan 9.208 features con todas las capas visibles.
- [x] Con alcance `Todas`, se generan 9.208 features aunque la capa de humedales esté oculta.
- [x] Una distancia inválida (0) muestra `Ingresa una distancia válida (> 0 m)` y no ejecuta Turf.
- [x] Sin dissolve, la salida conserva propiedades y se visualiza sobre el mapa base.
- [x] Con dissolve, la salida se fusiona en 2.545 polígonos pese a que la entrada es `MultiPolygon`/`Point`.
- [x] Recalcular no duplica `source-buffer-result` ni subcapas.
- [x] La limpieza elimina dos subcapas y el source, y deshabilita los controles.
- [x] El botón de exportación está deshabilitado sin resultado y descarga `buffer_resultado.geojson` con 9.208 features y `buffer_m`.
- [x] Durante el cálculo se muestra progreso por lotes y los controles están deshabilitados.
- [x] No se modifica ningún dataset ni `data.js`.
- [x] El panel plegable, la leyenda, el popup y la exportación previa siguen funcionando sin errores en consola ni barras de desplazamiento.

## Migration Plan

Sin migración de datos. Rollback: retirar el script CDN de Turf, `#buffer-panel`, el módulo de análisis, `state.bufferResult` y las llamadas a `mountBufferLayerOnMap()` en `style.load`. Puede archivarse de forma independiente.

## Open Questions

Ninguna.
