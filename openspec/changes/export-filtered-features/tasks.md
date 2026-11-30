# Tasks: export-filtered-features

## 1. Dependencia y contrato de filtrado

- [x] 1.1 Incorporar `@mapbox/shp-write` (versión fijada vía CDN) en `index.html` con verificación defensiva de disponibilidad.
- [x] 1.2 Implementar el selector/estado de entidades filtradas (`getFilteredFeatures()`) sincronizado con las capas visibles y filtros activos del visor.

## 2. Interfaz y módulo de exportación client-side

- [x] 2.1 Añadir los botones de exportación (`Exportar GeoJSON` y `Exportar Shapefile (.zip)`) y el indicador de feedback (`#export-status`, `aria-live="polite"`) integrados con el diseño actual del panel.
- [x] 2.2 Implementar la descarga nativa de GeoJSON (`Blob` + `URL.createObjectURL`) usando exclusivamente las entidades filtradas.
- [x] 2.3 Implementar la generación y descarga de Shapefile ZIP con `shpwrite.zip(...)` previa sanitización de propiedades para DBF.
- [x] 2.4 Sincronizar el estado `disabled` / `aria-disabled` de ambos botones cuando el conteo filtrado sea `0` y mostrar feedback de progreso durante la generación.

## 3. Verificación funcional

- [x] 3.1 Comprobar que la descarga GeoJSON y Shapefile ZIP contienen únicamente las entidades filtradas (y excluyen capas ocultas o filtradas).
- [x] 3.2 Comprobar que los botones quedan deshabilitados con `0` resultados y muestran feedback durante la generación sin errores en consola.
