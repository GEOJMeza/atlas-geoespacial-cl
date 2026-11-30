# Proposal: add-wetland-popup

## Why

El visor ya permite ver los humedales y distinguir su tipo de proceso por color, pero al seleccionar un humedal no hay forma de consultar su información territorial. Los atributos útiles para análisis son `nombre_humedal`, `comuna`, `region`, `ha` y `proceso_humedal_urbano`; el resto son identificadores técnicos, URLs operativas o referencias legales de poco valor analítico (y el año de resolución se descartó explícitamente).

## What Changes

- Mostrar un popup de MapLibre al hacer clic sobre un humedal.
- Presentar exactamente los cinco atributos aprobados, con esta jerarquía visual: título (`nombre_humedal`), ubicación (`comuna` · `region`), métrica (`ha`) y etiqueta de categoría (`proceso_humedal_urbano`).
- Formatear `ha` en español de Chile con hasta dos decimales y sufijo `ha`.
- Mantener el lenguaje visual actual del visor: fondo claro semitransparente, esquinas redondeadas, sombra y tipografía acorde al panel flotante.
- No mostrar `objectid`, `cod_humedal`, `srid`, `resolucion`, `url_res_bcn` ni `url_simbio`.
- Conservar el panel lateral y la leyenda sin cambios; el popup no desplaza ni bloquea los componentes existentes.

## Capabilities

### New Capabilities

_Ninguna._

### Modified Capabilities

- `viewer`: interacción de selección de humedales con popup de atributos territoriales.

## Impact

- Código: `index.html` (nuevo contenido de popup y manejadores de clic sobre las subcapas de humedales).
- Datos: sin cambios; se consumen las propiedades ya presentes en `Humedales_Urbanos.geojson` / `Humedales_Urbanos.data.js`.
- Estilos: se reutilizan las clases Tailwind ya cargadas por CDN; no se añaden dependencias.
- Specs: delta en `openspec/changes/add-wetland-popup/specs/viewer/spec.md` sobre `openspec/specs/viewer/spec.md`.
