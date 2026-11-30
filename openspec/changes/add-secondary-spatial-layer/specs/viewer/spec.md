# Delta Specification: `viewer` (`add-secondary-spatial-layer`)

## ADDED Requirements

### Requirement: Secondary Point Layer Post-Load Initialization
El visor SHALL cargar la capa espacial secundaria (establecimientos SINADER 2024 en formato GeoJSON `Point`) únicamente después de que MapLibre haya inicializado el mapa (`map.on("load")`), manteniendo la ejecución 100 % client-side.

#### Scenario: Secondary layer loads after MapLibre is ready
- **WHEN** el mapa base completa su inicialización (`load`)
- **THEN** el visor carga los datos de la capa secundaria desde `LAYERS_CONFIG` (vía `dataGlobal` o `fetch` relativo) y monta la subcapa `circle` sin bloquear ni alterar la carga de `Humedales Urbanos`

#### Scenario: Invalid or null coordinates are excluded safely
- **WHEN** un registro del dataset origen carece de `latitud` o `longitud` numéricas válidas
- **THEN** el artefacto GeoJSON excluye ese registro y el visor renderiza los puntos válidos sin errores en consola

---

### Requirement: Separation of Data and Symbology
El visor SHALL mantener desacoplada la configuración de datos de la capa secundaria respecto a su simbología categórica.

#### Scenario: Symbology derives declaratively from layer config
- **WHEN** se registra la capa secundaria en `LAYERS_CONFIG` con `colorProperty` y `colorMap`
- **THEN** `buildColorExpression` genera la expresión de color de MapLibre sin incrustar reglas de estilo dentro del GeoJSON

---

### Requirement: Integration with Existing Layer Toggle, Legend, and Popup
El visor SHALL integrar la capa secundaria en el panel de capas, la simbología/leyenda y el popup de inspección sin romper las capacidades existentes de `Humedales Urbanos`.

#### Scenario: User toggles secondary layer visibility
- **WHEN** el usuario activa o desactiva el checkbox de la capa secundaria en `#layer-panel`
- **THEN** la visibilidad de sus subcapas en MapLibre se actualiza inmediatamente sin afectar la visibilidad de `Humedales Urbanos`

#### Scenario: User clicks a secondary layer point feature
- **WHEN** el usuario hace clic sobre un establecimiento de la capa secundaria
- **THEN** el popup muestra los atributos clave del establecimiento (nombre, razón social, comuna/región, rol y toneladas totales) mientras los clics sobre humedales conservan su formato original
