# Proposal: instanciando-base-map

## Why

El visor ya carga MapLibre GL JS v4.7.1 por CDN y crea la instancia sobre `#map`, pero la vista inicial apunta a Ciudad de México (`[-99.1332, 19.4326]`, zoom 5) con el estilo claro `OpenFreeMap positron`. Se requiere una vista inicial enfocada en Chile con mapa base oscuro, sin tocar el panel lateral ni los componentes existentes.

## What Changes

- Mantener la carga de MapLibre GL JS v4.7.1 y la instancia existente sobre el contenedor `#map`.
- Cambiar el estilo base principal de `OpenFreeMap positron` a `OpenFreeMap dark` (`https://tiles.openfreemap.org/styles/dark`), sin API key.
- Ajustar la vista inicial a centro `[-71.5430, -35.6751]` (Chile) y zoom `4`.
- Confirmar que `#map` sigue ocupando todo el viewport disponible y que el canvas responde al redimensionamiento.
- Conservar sin cambios el panel flotante de capas, el catálogo `LAYERS_CONFIG`, los controles de navegación, las subcapas GeoJSON y la cadena de fallback del mapa base.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: estilo base principal oscuro, vista inicial de Chile con zoom 4 y uso del contenedor `#map` a todo el viewport.

## Impact

- Código: `index.html` (únicamente las constantes `PRIMARY_STYLE_URL` e `INITIAL_VIEW`; sin cambios de markup ni de lógica de capas).
- Specs: delta en `openspec/changes/instanciando-base-map/specs/viewer/spec.md` sobre `openspec/specs/viewer/spec.md`.
- Dependencias: ninguna nueva. Se mantiene el CDN fijado de MapLibre GL JS v4.7.1 y el enfoque *Zero-Server*.
- Datos: sin cambios en `Humedales_Urbanos.geojson` ni en la configuración de capas.
