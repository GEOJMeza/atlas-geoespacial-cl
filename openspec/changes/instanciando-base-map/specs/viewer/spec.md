# Spec Delta: instanciando-base-map

## MODIFIED Requirements

### Requirement: Basemap Rendering with Automatic Fallback
El visor SHALL renderizar un mapa base libre sin API key y degradar de forma automática si el proveedor falla.

#### Scenario: Primary vector basemap loads
- **WHEN** el usuario abre `index.html` con conexión a internet
- **THEN** el mapa carga el estilo vectorial oscuro principal (`OpenFreeMap dark`) y muestra el estado `Mapa base: Vectorial`

#### Scenario: Primary basemap fails and falls back
- **WHEN** falla la carga del estilo principal
- **THEN** el visor cambia automáticamente al estilo raster de respaldo (`OSM`) y actualiza el indicador de estado

---

## ADDED Requirements

### Requirement: Initial View Centered on Chile
El visor SHALL inicializar la vista del mapa centrada en Chile con zoom 4 al abrirse, sin re-centrarla automáticamente tras la interacción del usuario.

#### Scenario: Viewer opens with no configured layers
- **WHEN** se abre `index.html` con `LAYERS_CONFIG` vacío
- **THEN** el centro del mapa es `[-71.5430, -35.6751]` y el nivel de zoom es `4`

#### Scenario: User interaction preserves chosen view
- **WHEN** el usuario desplaza o aplica zoom al mapa después de la carga
- **THEN** el visor no restaura automáticamente el centro ni el zoom iniciales

#### Scenario: Configured layer still fits its bounds
- **WHEN** se configura una capa GeoJSON válida y se monta correctamente
- **THEN** se aplica el ajuste de límites existente, que puede reemplazar la vista inicial de Chile

---

### Requirement: Full-Viewport Map Container
El visor SHALL utilizar el contenedor `#map` existente para la instancia del mapa y ocupar todo el espacio disponible del viewport sin modificar el panel lateral.

#### Scenario: Existing container is reused
- **WHEN** se inicializa el visor
- **THEN** la instancia del mapa se crea sobre `#map`, sin insertar un contenedor adicional

#### Scenario: Map fills the viewport
- **WHEN** el usuario abre `index.html` en cualquier tamaño de ventana
- **THEN** el mapa ocupa el ancho y alto completos del viewport y la página no muestra barras de desplazamiento

#### Scenario: Viewport resize
- **WHEN** cambia el tamaño de la ventana del navegador
- **THEN** el canvas del mapa se ajusta al nuevo tamaño de `#map` sin desbordar ni dejar áreas sin cubrir

#### Scenario: Side panel remains unchanged
- **WHEN** se aplica este change
- **THEN** el panel de capas conserva su posición, estructura, identificadores y comportamiento de colapso/expansión, y los componentes existentes no se modifican
