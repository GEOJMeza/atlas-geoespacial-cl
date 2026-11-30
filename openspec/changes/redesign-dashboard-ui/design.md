# Design: redesign-dashboard-ui

## Context

El visor funciona y sus specs funcionales están completas. Este cambio aplica **Claymorphism**:
- Cada tarjeta, botón y control tiene su propio relleno **pastel claro** independiente (nunca igual al fondo `#eef2ff`), evitando el neumorfismo.
- Receta clay: sombra exterior suave + sombra interior clara superior + sombra interior oscura inferior.
- Esquinas sobredimensionadas (`26px` en paneles y botones redondeados, `18px` en filas) y tipografía amigable y robusta.
- Contraste ≥ 4.5:1 en todos los textos, estados hover/pressed que profundizan las sombras interiores y foco visible.

## Goals / Non-Goals

- Goals: aplicar Claymorphism a fondo, panel, leyenda, popup, filas de capas y controles MapLibre; contraste ≥ 4.5:1; estados hover/pressed/focus visibles.
- Non-Goals: cambiar comportamiento, modificar funciones JavaScript, alterar lógica MapLibre, renombrar o eliminar `id`, añadir dependencias externas o cambiar datos.

## Inventario exacto de modificaciones

**Único archivo de código modificado:** `C:\APP_OT\index.html`.

| # | Ubicación en `index.html` | Modificación | Tipo |
|---|---|---|---|
| 1 | `<head>` → `<style>` | Reemplazar tokens y reglas por diseño **Claymorphism** (tipografía amigable, fondo `#eef2ff`, receta de doble sombra interior + sombra exterior suave, pasteles independientes, radios sobredimensionados, hover/pressed profundos y `:focus-visible`) | Solo estilos |
| 2 | `<body class="...">` | Fondo suave `#eef2ff` y tinta `#0f172a` | Solo clases |
| 3 | `<aside id="layer-panel">` | Radio sobredimensionado (`rounded-[26px]`) con pastel cielo `#e0f2fe` | Solo clases |
| 4 | Cabecera del panel | Borde inferior sutil y tipografía robusta (`font-bold`) | Solo clases |
| 5 | `#toggle-panel-btn` | Botón pastel durazno `#ffedd5` con radio píldora (`rounded-full`) y `font-bold` | Solo clases |
| 6 | `#process-legend` y título | Radio `rounded-[26px]` con pastel menta `#dcfce7` y tipografía `font-bold` | Solo clases |
| 7 | Nodos generados por JS (`#layer-list > label`, checkbox, `Cargando...`/`Error`, `.maplibregl-popup-content`, badge `.inline-flex`, `.maplibregl-popup-close-button`) | Estilados mediante selectores CSS en `<style>` **sin tocar `<script>`** | Solo estilos |
| 8 | Controles nativos MapLibre (`.maplibregl-ctrl-group`, `.maplibregl-ctrl-attrib`) | Pasteles independientes con receta clay y foco visible vía CSS | Solo estilos |

**Explícitamente NO modificados:** bloque `<script>` completo, todos los `id` (`map`, `layer-panel`, `basemap-status`, `toggle-panel-btn`, `layer-list-wrapper`, `layer-list`, `process-legend`), `LAYERS_CONFIG`, expresiones de color, eventos, fallback de estilo, `Humedales_Urbanos.geojson`, `Humedales_Urbanos.data.js` y `openspec/specs/viewer/spec.md`.

## Decisions

- **Paleta pastel independiente (no neumorfismo):**
  - Fondo `body`: `#eef2ff`
  - `#layer-panel`: `#e0f2fe` (cielo pastel)
  - `#toggle-panel-btn`: `#ffedd5` (durazno pastel)
  - `#layer-list > label`: `#ede9fe` (lavanda pastel)
  - `#process-legend`: `#dcfce7` (menta pastel)
  - `.maplibregl-popup-content`: `#fef3c7` (crema pastel)
  - `.maplibregl-popup-content .inline-flex`: `#dbeafe` (azul pastel)
  - `.maplibregl-ctrl-group` / `.maplibregl-ctrl-attrib`: `#e0e7ff` (índigo pastel)
- **Contraste ≥ 4.5:1:** tinta `#0f172a` (> 12:1 sobre todos los pasteles), tinta secundaria `#334155` (> 7:1), error `#b91c1c` (> 5.5:1).
- **Hover/Pressed:** intensifican las sombras interiores (`inset 0 -10px 18px ...`, `inset 0 10px 18px ...`) en lugar de eliminarlas.

## Criterios de aceptación

- [ ] Tarjetas, botones, filas y controles usan la receta clay (2 sombras interiores + 1 sombra exterior suave), radios sobredimensionados y colores pastel independientes.
- [ ] Todos los `id` del visor siguen presentes y el bloque `<script>` permanece intacto.
- [ ] Contraste ≥ 4.5:1 en todos los textos visibles, incluidos `#basemap-status`, `Cargando...`, `Error` y popup.
- [ ] Estados `:hover`, `:active` (profundizando sombras interiores) y `:focus-visible` claramente visibles.
- [ ] Todas las specs funcionales vigentes siguen funcionando sin errores.
