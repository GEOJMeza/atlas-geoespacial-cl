# Spec Delta: simbologia-tipo-proceso

## ADDED Requirements

### Requirement: Categorical Symbology by Process Type
El visor SHALL aplicar colores por categoría según `proceso_humedal_urbano` en las capas GeoJSON que declaren un mapeo de colores, conservando las subcapas de polígono, línea y punto y su visibilidad.

#### Scenario: Registered process colors are applied
- **WHEN** se carga una capa con mapeo `Municipal -> #22d3ee` y `de Oficio -> #fbbf24`
- **THEN** las features `Municipal` y `de Oficio` se dibujan con esos colores en relleno y borde, con opacidad y grosor equivalentes a los de una capa sin mapeo

#### Scenario: Unmapped process value
- **WHEN** una feature contiene un valor de proceso no declarado en el mapeo
- **THEN** se dibuja con el color neutro `#94a3b8` sin provocar errores

#### Scenario: Layer without color mapping
- **WHEN** se configura una capa GeoJSON sin mapeo de colores
- **THEN** se mantiene el color fijo actual de la configuración

#### Scenario: Visibility toggle preserves symbology
- **WHEN** el usuario alterna el checkbox de una capa con mapeo de colores
- **THEN** las tres subcapas cambian de visibilidad sin perder sus colores por proceso

---

### Requirement: Process Symbology Legend
El visor SHALL mostrar una leyenda de las categorías de proceso con sus colores, sin alterar el panel de capas ni reducir el área utilizable del mapa.

#### Scenario: Legend matches active symbology
- **WHEN** la capa de humedales está visible
- **THEN** la leyenda muestra `Municipal` en `#22d3ee` y `de Oficio` en `#fbbf24`, con los mismos colores que el mapa

#### Scenario: Legend follows layer visibility
- **WHEN** el usuario oculta o muestra la capa de humedales
- **THEN** la leyenda se oculta o se muestra en consecuencia

#### Scenario: Legend stays inside the viewport
- **WHEN** cambia el tamaño de la ventana
- **THEN** la leyenda permanece dentro del viewport, sin generar barras de desplazamiento ni desplazar el panel flotante de capas

---

### Requirement: Humedales Urbanos Layer Registration
El visor SHALL registrar `Humedales_Urbanos.geojson` como capa GeoJSON visible por defecto, con simbología por tipo de proceso.

#### Scenario: Layer appears in the panel
- **WHEN** se abre el visor
- **THEN** el panel de capas lista `Humedales Urbanos` con su checkbox activo

#### Scenario: Layer is mounted and fitted
- **WHEN** el GeoJSON de humedales se carga correctamente
- **THEN** se crean las subcapas correspondientes y se aplica el ajuste de límites existente, pudiendo reemplazar la vista inicial de Chile

#### Scenario: Resolution year is not used for styling or filtering
- **WHEN** se configura la simbología y el panel de capas
- **THEN** el año de `resolucion` no interviene en colores, filtros ni leyenda
