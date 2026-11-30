# Proposal: redesign-dashboard-ui

## Why

Se desea aplicar el lenguaje visual **Claymorphism** a la interfaz del visor: superficies táctiles con «receta clay» (dos sombras interiores —clara arriba y más oscura abajo— más una sombra exterior suave), radios de esquina sobredimensionados (`22px`–`28px`), cada elemento con su propio color pastel claro flotando sobre un fondo suavemente teñido (sin derivar en neumorfismo), y tipografía amigable y robusta, preservando contraste ≥ 4.5:1, estados hover/pressed que profundizan las sombras interiores y anillos de foco visibles.

## What Changes

- Reemplazar el bloque `<style>` en `index.html` por tokens y reglas **Claymorphism**:
  - Tipografía amigable y gruesa (`"Nunito", "Segoe UI Rounded", "Trebuchet MS", system-ui, sans-serif`).
  - Fondo suavemente teñido (`#eef2ff`) distinto al color propio de cada tarjeta/control.
  - Receta de sombra clay en paneles, filas, botones, popup y controles MapLibre (`0 20px 36px rgba(...)`, `inset 0 -8px 14px rgba(...)`, `inset 0 8px 14px rgba(255,255,255,0.7)`).
  - Colores pastel independientes por elemento (cielo pastel para `#layer-panel`, menta pastel para `#process-legend`, lavanda pastel para filas `#layer-list > label`, durazno pastel para `#toggle-panel-btn`, crema pastel para `.maplibregl-popup-content`, índigo pastel para controles).
  - Estados `:hover` y `:active` que profundizan las sombras interiores sin eliminarlas, y `:focus-visible` con anillo de foco claro.
- Ajustar únicamente las clases de utilidad en el HTML estático (`body`, `#layer-panel`, cabecera, `#basemap-status`, `#toggle-panel-btn`, `#process-legend` y título) para acompañar los radios sobredimensionados y el contraste ≥ 4.5:1.
- Conservar al 100 % el bloque `<script>`: no se modifica ninguna función JavaScript, ni la lógica MapLibre, ni ninguno de los `id` existentes.
- Verificar que todas las specs funcionales vigentes sigan cumpliéndose.

El inventario exacto de elementos modificados está en `design.md`.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

_Ninguna._ El cambio es exclusivamente visual; no hay deltas en `openspec/specs/viewer/spec.md` (ver `skip_specs: true` en `.openspec.yaml`).

## Impact

- Código: solo `index.html` (bloque `<style>` y atributos `class` del HTML estático).
- Datos: sin cambios (`Humedales_Urbanos.geojson` y `Humedales_Urbanos.data.js` intactos).
- Dependencias: sin cambios (se mantienen Tailwind CDN y MapLibre GL 4.7.1).
- Accesibilidad: contraste ≥ 4.5:1 sobre rellenos pastel con tinta `#0f172a` / `#334155`, foco visible y sombras interiores preservadas en hover/pressed.
