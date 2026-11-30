# Design: export-filtered-features

## Context

Tras `add-secondary-spatial-layer`, el visor mantiene el dataset en `state.layers` y separa datos (`LAYERS_CONFIG`) de simbología (`SYMBOLOGY_CONFIG`). No hay filtros de atributos ni UI de filtrado: el único estado que hoy representa “lo que el usuario está analizando” es `LAYERS_CONFIG[].visible`, reflejado en el checkbox del panel. Por decisión confirmada, esta change define *filtradas* como **las features de las capas visibles** y concentra ese criterio en `getFilteredFeatures()`.

El dataset tiene 107 features `MultiPolygon`, 11 atributos y ~79.391 vértices. La exportación debe producir un GeoJSON fiel y un Shapefile ZIP equivalente, sin enviar datos a ningún servidor. Ver `proposal.md` para la motivación.

## Goals / Non-Goals

- Goals:
  - Exportar solo las features de capas visibles y con datos listos.
  - Descargar GeoJSON y Shapefile ZIP sin backend.
  - Dar feedback claro mientras se genera cada archivo y deshabilitar los botones cuando no haya resultados o haya una generación en curso.
  - Reutilizar `LAYERS_CONFIG`/`state.layers` sin mutarlos.
  - Mantener el despliegue de un único `index.html` y el comportamiento visual existente.
- Non-Goals:
  - Añadir filtros de atributos, selección por geometría dibujada ni clustering.
  - Modificar el GeoJSON fuente ni el `data.js`.
  - Implementar un escritor de Shapefile propio.
  - Añadir `file-saver`, `jszip` o `proj4` como dependencias independientes.
  - Cambiar el mapa base, la leyenda, el popup ni el colapso del panel.

## Dependencia mínima para Shapefile

| Opción | Qué hace | Coste / riesgo | Veredicto |
|---|---|---|---|
| `shpjs` | Parsea Shapefile/ZIP → GeoJSON | 3 dependencias; **no escribe** Shapefile | Descartada: resuelve la dirección contraria |
| Escritor propio (SHP + SHX + DBF + PRJ + ZIP) | Escribe todo | Requiere implementar formatos binarios y ZIP; alto riesgo de errores de offsets/endianness | Descartada: más código y mantenimiento que una librería probada |
| `jszip` + writer artesanal | Escribe pero depende de JSZip | Sigue requiriendo código binario propio | Descartada por el mismo motivo |
| `@mapbox/shp-write@0.4.3` (bundle UMD) | GeoJSON → ZIP con `.shp`, `.shx`, `.dbf` y `.prj` | Un `<script>` CDN (~0,5 MB sin minificar); empaqueta `dbf@0.2.0`, `jszip@^3.10.1` y `file-saver@2.0.5`; licencia BSD-2-Clause | **Elegida** |

**Decisión:** cargar únicamente `https://unpkg.com/@mapbox/shp-write@0.4.3/shpwrite.js`, con versión fijada para reproducibilidad, antes del script principal. No se cargan `jszip` ni `file-saver` por separado: se invoca `shpwrite.zip(geojson, { outputType: "blob", ... })` y la descarga se dispara con `URL.createObjectURL` + un `<a download>` nativo. Así se añade **una sola dependencia nueva** y se evita `shpwrite.download()`, marcado como obsoleto por la librería.

Si el CDN falla o `window.shpwrite` no existe, el botón de Shapefile queda deshabilitado con un mensaje explícito; la exportación GeoJSON sigue funcionando porque no depende de la librería.

## Decisions

1. **Selector único de filtro.** `getFilteredFeatures()` itera `LAYERS_CONFIG`, omite capas con `visible === false` y feature collections sin `status === "ready"`, y devuelve un arreglo plano de features. Se recalcula al terminar `loadLayerData()` y en `toggleLayerVisibility()`. Futuros filtros de atributos solo deberán alimentar este selector; la exportación no cambia.

2. **Módulo lógico, no archivo nuevo.** El código de exportación vive en un bloque delimitado dentro del IIFE existente de `index.html`. Alternativa descartada: un `export.js` externo, que rompería la convención de despliegue de un solo archivo del `project.md` sin aportar build ni test adicional.

3. **Dos rutas de descarga distintas.** GeoJSON usa `new Blob([JSON.stringify(featureCollection)])` con tipo `application/geo+json`. Shapefile usa el bundle UMD y su salida `blob`. Ambas comparten `downloadBlob(blob, filename)`, que crea y revoca la URL del objeto. No se usa `file-saver`.

4. **Normalización de campos DBF.** El estándar DBF limita nombres a 10 caracteres. Se define `SHP_FIELD_ALIASES` para proyectar las propiedades solo en la copia que se envía a `shpwrite.zip`; el GeoJSON exportado conserva los nombres originales. Alias previstos: `objectid→OBJECTID`, `region→REGION`, `comuna→COMUNA`, `cod_humedal→COD_HUM`, `nombre_humedal→NOMBRE`, `ha→HA`, `proceso_humedal_urbano→PROCESO`, `resolucion→RESOLUCION`, `url_res_bcn→URL_BCN`, `url_simbio→URL_SIMB`, `srid→SRID`. Todos son únicos y ≤10 caracteres, evitando truncamientos silenciosos.

5. **Referencia espacial explícita.** Se pasa un `.prj` WKT fijo para `EPSG:4326` (GCS_WGS_1984), coherente con `srid` del dataset y con GeoJSON. El ZIP incluirá `.shp`, `.shx`, `.dbf` y `.prj` bajo la carpeta `visor_export`, con base `humedales` para el shapefile.

6. **Feedback y concurrencia.** `renderExportControls()` muestra el número de entidades y habilita/deshabilita ambos botones. Al pulsar, se deshabilitan los dos botones, se marca `aria-busy="true"` y se actualiza `#export-status` con `Generando GeoJSON…` o `Generando Shapefile ZIP…`. Se cede un frame con `requestAnimationFrame` antes de la fase pesada para que el navegador pinte el mensaje. Al terminar se muestra `Descarga lista` o el error, y se restablecen los botones según el número de resultados.

7. **UI dentro del panel existente.** Nuevo bloque `#export-panel` después de `#layer-list-wrapper`, dentro de `#layer-panel`, con `#export-status` y los botones `#export-geojson-btn` y `#export-shp-btn`. Se estila con Tailwind y la misma receta clay (pastel propio, doble sombra interior + sombra exterior, radios amplios y `:focus-visible`), sin cambiar los `id` existentes ni el comportamiento del botón `Ocultar`/`Capas`.

8. **Nombres de salida.** `entidades_filtradas.geojson` y `entidades_filtradas.zip`, genéricos para no asumir una sola capa en el futuro.

## Risks / Trade-offs

- [El bundle UMD es ~0,5 MB] → se carga por CDN y solo una vez → se acepta por ser la única dependencia que escribe Shapefile; se fija la versión.
- [DBF no soporta nombres largos ni tipos complejos] → alias ≤10 caracteres y solo propiedades primitivas → se verifica el contenido del ZIP.
- [Acentos en DBF] → se conservan los valores originales → se verifica la apertura en QGIS; si la librería codifica distinto, se documenta como limitación sin mutar el dato de entrada.
- [Generación sincrónica bloquea el hilo] → Se cede un frame antes de `shpwrite.zip()` → el mensaje de progreso se pinta antes de la operación pesada; no se promete barra de progreso real.
- [CDN no disponible en `file://` sin red] → botón SHP deshabilitado con mensaje → GeoJSON sigue funcionando.
- [Regresión del panel o del popup] → el nuevo bloque no toca `map`, `layer-list`, leyenda ni manejadores → se verifican los escenarios existentes.

## Criterios de aceptación

- [ ] Con la capa visible, ambos botones están habilitados y `#export-status` muestra el número correcto de entidades (107 con el dataset actual).
- [ ] Al ocultar la capa, ambos botones se deshabilitan y el estado indica que no hay resultados.
- [ ] El GeoJSON descargado es un `FeatureCollection` con exactamente las features visibles y con las 11 propiedades originales sin renaming.
- [ ] El ZIP descargado contiene `.shp`, `.shx`, `.dbf` y `.prj`, con 107 polígonos y un `.prj` WGS84.
- [ ] Los campos DBF usan alias de ≤10 caracteres y no hay colisiones.
- [ ] Durante cada generación se muestra el mensaje de progreso y los botones permanecen deshabilitados; al finalizar se rehabilitan o se muestra el error.
- [ ] Si `shpwrite` no está disponible, el botón SHP está deshabilitado y GeoJSON funciona.
- [ ] No se modifica `Humedales_Urbanos.geojson` ni `Humedales_Urbanos.data.js`.
- [ ] El mapa, el fallback, `NavigationControl`, el panel plegable, la leyenda y el popup siguen funcionando sin errores en consola ni barras de desplazamiento.

## Migration Plan

Sin migración de datos. Rollback: retirar el bloque `#export-panel`, el script CDN, `getFilteredFeatures()` y las funciones de descarga, dejando el visor como tras `add-secondary-spatial-layer`. Puede archivarse de forma independiente.

## Open Questions

- ¿Se prefiere un único archivo ZIP con todas las geometrías (decisión actual) o ZIPs separados por tipo de geometría? El dataset es 100% `MultiPolygon`, por lo que no hay diferencia práctica hoy.
- ¿Debe el `.dbf` conservar acentos o transliterarlos? La propuesta conserva los valores originales y deja la verificación en QGIS como criterio de aceptación.
