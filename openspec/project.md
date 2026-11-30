# Project: APP_OT — Visor Web Geoespacial Zero-Server

## Purpose
Visor web geoespacial ligero, sin backend (*Zero-Server*), diseñado para desplegarse directamente en GitHub Pages a partir de un único archivo `index.html`.

## Tech Stack & Constraints
- **HTML5**: Documento único (`index.html`), sin paso de compilación (*build*).
- **Tailwind CSS**: Vía CDN para estilos de interfaz.
- **Vanilla JavaScript**: Lógica modular encapsulada sin frameworks adicionales.
- **MapLibre GL JS**: Motor de renderizado WebGL (`v4.7.1`).
- **Principio KISS**: Mantener la arquitectura mínima y extensible sin sobreingeniería.

## Architecture Conventions
- **Catálogo declarativo (`LAYERS_CONFIG`)**: Registro centralizado de capas GeoJSON.
- **Soporte agnóstico a geometrías**: Cada capa GeoJSON se monta con subcapas para `Polygon`, `LineString` y `Point`.
- **Resiliencia de mapa base**: Estilo vectorial principal con fallback automático a OSM raster y a fondo neutro.
