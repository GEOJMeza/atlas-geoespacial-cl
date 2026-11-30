# Spec Delta: export-filtered-features

## ADDED Requirements

### Requirement: Filtered Feature Export
El visor SHALL exportar únicamente las features pertenecientes a las capas visibles y con datos listos, determinadas por `getFilteredFeatures()`, sin mutar el dataset cargado.

#### Scenario: Visible layer produces exportable features
- **WHEN** una capa con datos listos está visible
- **THEN** `getFilteredFeatures()` devuelve sus features y los botones de exportación están habilitados, mostrando el número correcto de entidades

#### Scenario: Hidden layer is excluded
- **WHEN** el usuario oculta una capa
- **THEN** sus features no aparecen en el GeoJSON ni en el Shapefile exportados y el contador de resultados se actualiza

#### Scenario: No results disables export
- **WHEN** no hay capas visibles con datos listos
- **THEN** ambos botones de exportación están deshabilitados y el estado indica que no hay resultados para exportar

#### Scenario: GeoJSON keeps the original fields
- **WHEN** se descarga el GeoJSON filtrado
- **THEN** el archivo es un `FeatureCollection` con las features visibles y conserva la geometría y las 11 propiedades originales, sin renombrarlas

#### Scenario: Export runs entirely client-side
- **WHEN** el usuario descarga cualquiera de los dos formatos
- **THEN** el archivo se construye en el navegador y se entrega mediante un `Blob` y una URL de objeto, sin peticiones a un backend

---

### Requirement: Export Feedback and Controls
El visor SHALL mostrar el estado de la generación y SHALL deshabilitar los controles de exportación cuando no haya resultados o haya una generación en curso.

#### Scenario: GeoJSON generation shows progress
- **WHEN** el usuario pulsa `GeoJSON`
- **THEN** el estado muestra `Generando GeoJSON…`, ambos botones se deshabilitan y, al finalizar, se muestra `Descarga lista` y se restablece su disponibilidad según los resultados

#### Scenario: Shapefile generation shows progress
- **WHEN** el usuario pulsa `Shapefile (.zip)`
- **THEN** el estado muestra `Generando Shapefile ZIP…`, ambos botones se deshabilitan y, al finalizar, se muestra `Descarga lista` o el error correspondiente

#### Scenario: Controls cannot be reused during generation
- **WHEN** una descarga está en curso
- **THEN** un segundo clic en cualquiera de los botones no inicia una nueva generación

#### Scenario: Shapefile dependency is unavailable
- **WHEN** `window.shpwrite` no existe porque el CDN no cargó
- **THEN** el botón de Shapefile está deshabilitado con un mensaje explicativo y la exportación GeoJSON sigue funcionando

#### Scenario: Existing viewer components are unaffected
- **WHEN** se usa el panel de exportación
- **THEN** el mapa, su fallback, los controles de navegación, el colapso del panel, la leyenda y el popup conservan su comportamiento, sin errores en consola ni barras de desplazamiento

---

### Requirement: Shapefile Dependency and DBF Compatibility
El visor SHALL emplear una única dependencia client-side fijada para generar el Shapefile y SHALL adaptar los nombres de campo a las limitaciones del formato DBF.

#### Scenario: Single pinned dependency
- **WHEN** se inspeccionan las dependencias añadidas por esta change
- **THEN** se carga únicamente `@mapbox/shp-write@0.4.3` desde CDN y no se cargan `jszip`, `file-saver` ni `proj4` por separado

#### Scenario: ZIP contains a complete shapefile
- **WHEN** se descomprime el ZIP descargado
- **THEN** contiene `.shp`, `.shx`, `.dbf` y `.prj`, con las features visibles convertidas en geometrías polígonas

#### Scenario: MultiPolygon features are preserved
- **WHEN** se exportan las 107 features `MultiPolygon` del dataset actual
- **THEN** el Shapefile resultante conserva esas geometrías como polígonos sin pérdida de features

#### Scenario: DBF field names are short and unique
- **WHEN** se inspecciona la tabla de atributos del DBF
- **THEN** todos los nombres de campo tienen 10 caracteres o menos, son únicos y corresponden a los alias declarados, mientras el GeoJSON exportado mantiene los nombres originales

#### Scenario: Spatial reference is WGS84
- **WHEN** se inspecciona el archivo `.prj`
- **THEN** define `EPSG:4326` / `GCS_WGS_1984`, coherente con el `srid` del dataset
