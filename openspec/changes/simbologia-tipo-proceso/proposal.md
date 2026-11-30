# Proposal: simbologia-tipo-proceso

## Why

El análisis de `Humedales_Urbanos.geojson` muestra que `proceso_humedal_urbano` es una dimensión ideal para visualizar: solo dos valores (`Municipal` 74, `de Oficio` 33), sin nulos y coherente con la familia de URL de `url_simbio`. Hoy el visor pinta cada capa con un color fijo definido en `LAYERS_CONFIG`, por lo que no se puede distinguir el tipo de proceso. Se descarta explícitamente usar el año de `resolucion` para filtros o simbología.

## What Changes

- Registrar la capa `Humedales_Urbanos.geojson` en `LAYERS_CONFIG`, con nombre visible y configuración de color por categoría.
- Extender el renderizado de subcapas GeoJSON para admitir un mapeo de colores declarativo basado en `proceso_humedal_urbano`, conservando las subcapas `fill`, `line` y `circle` y su control de visibilidad.
- Añadir una leyenda flotante que muestre las dos categorías con sus colores, sin modificar el panel lateral ni reducir el área del mapa.
- Mantener el color fijo como comportamiento por defecto para capas que no declaren mapeo de categorías.
- Cargar los humedales desde `Humedales_Urbanos.data.js` (variable global) para que la capa también funcione al abrir `index.html` con `file://`, donde `fetch` está bloqueado por CORS; `fetch` se conserva como fallback.
- No usar el año de `resolucion` en filtros ni en simbología; queda únicamente como dato informativo.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: nueva simbología categórica por tipo de proceso, leyenda asociada y registro de la capa de humedales urbanos.

## Impact

- Código: `index.html` (entrada de `LAYERS_CONFIG`, función de subcapas y nuevo elemento de leyenda). Sin cambios en el mapa base, los controles de navegación ni la lógica de fallback.
- Datos: se consume `Humedales_Urbanos.geojson` sin modificarlo; se genera `Humedales_Urbanos.data.js` como copia embebida en una variable global. No se normalizan sus valores.
- Specs: delta en `openspec/changes/simbologia-tipo-proceso/specs/viewer/spec.md` sobre `openspec/specs/viewer/spec.md`.
- Dependencias: ninguna nueva; se mantiene el enfoque *Zero-Server* y MapLibre GL JS v4.7.1.
- Relación: esta change asume que `instanciando-base-map` está implementada (base oscura), pero no depende de que ya esté archivada.
