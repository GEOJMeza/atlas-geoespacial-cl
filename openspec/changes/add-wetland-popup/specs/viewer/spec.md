# Spec Delta: add-wetland-popup

## ADDED Requirements

### Requirement: Wetland Selection Popup
El visor SHALL abrir un popup al seleccionar un humedal y mostrar únicamente los atributos territoriales aprobados, en una jerarquía visual definida.

#### Scenario: Click on a wetland opens the popup
- **WHEN** el usuario hace clic sobre un humedal
- **THEN** se abre un popup anclado en el punto seleccionado con `nombre_humedal` como título, la ubicación `comuna` · `region`, la superficie `ha` y la etiqueta `proceso_humedal_urbano`, en ese orden

#### Scenario: Surface area is formatted for analysis
- **WHEN** el popup muestra la superficie de un humedal
- **THEN** `ha` se presenta con formato `es-CL`, hasta dos decimales y el sufijo `ha` (por ejemplo, `21,91 ha`)

#### Scenario: Selecting another feature replaces the popup
- **WHEN** el usuario hace clic sobre otro humedal mientras hay un popup abierto
- **THEN** el popup anterior se cierra y se abre uno nuevo con los datos del humedal seleccionado

#### Scenario: Clicking outside a feature
- **WHEN** el usuario hace clic en un área sin humedales
- **THEN** el popup abierto se cierra sin afectar el mapa ni los componentes existentes

#### Scenario: Popup survives basemap fallback
- **WHEN** el estilo del mapa cambia a un respaldo y las capas se remontan
- **THEN** al hacer clic en un humedal se sigue abriendo el popup con los cinco atributos aprobados

---

### Requirement: Popup Content and Visual Integration
El visor SHALL integrar el popup con la estética actual y excluir campos técnicos o de baja utilidad territorial.

#### Scenario: Technical fields are not displayed
- **WHEN** se abre un popup de humedal
- **THEN** no se muestran `objectid`, `cod_humedal`, `srid`, `resolucion`, `url_res_bcn` ni `url_simbio`

#### Scenario: Visual language matches the viewer
- **WHEN** el usuario selecciona un humedal
- **THEN** el popup usa fondo claro semitransparente, esquinas redondeadas, sombra y tipografía equivalentes al panel flotante, sin añadir dependencias externas

#### Scenario: Existing components keep their layout and behavior
- **WHEN** el popup está abierto
- **THEN** el panel de capas y la leyenda permanecen en su posición, colapsables y visibles según su estado, sin barras de desplazamiento

#### Scenario: Popup stays inside the viewport after resize
- **WHEN** cambia el tamaño de la ventana con un popup abierto
- **THEN** el popup permanece dentro del viewport o se cierra sin desbordar ni generar scroll
